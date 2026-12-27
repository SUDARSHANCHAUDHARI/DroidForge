---
description: Generate a new keystore for an Android app using your saved DroidForge conventions.
argument-hint: "[AppName]"
allowed-tools: Read
---

Generate a new keystore for an Android app following config-based conventions.

## Config loading

First, read `.claude-plugin-config.json` from the current directory.
- If found: load silently and proceed.
- If not found: stop immediately and output: "Run /droidforge:setup first."

## Steps

1. Ask for:
   - App name (used as keystore alias)
   - Derive alias as `[appname_lowercase]` (lowercase, no spaces or special characters)

2. Build the keytool command and show it to the user. Never run it yourself: it asks for a password, which belongs only in the user's own terminal.

```bash
keytool -genkeypair \
  -alias [appname_lowercase] \
  -keystore [appname_lowercase].jks \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -dname "CN={config.android.keystore_cn}, OU=Mobile, O={config.android.keystore_cn}, L={config.developer.city}, ST={config.developer.city}, C={config.android.keystore_country_code}"
```

3. Tell the user to run it in their own terminal, from the project folder. `keytool` asks for a new keystore password there and does not show it while they type. Never ask for the password in chat. Wait until they say it is done.

4. Check that `[appname_lowercase].jks` exists in the project folder. If it does not, ask what `keytool` printed (without the password) and stop. To see the certificate details, the user can run this in their own terminal:
```bash
keytool -list -v -keystore [appname_lowercase].jks
```

5. Make sure keystores can never be committed. Append `*.jks` and `*.keystore` to the project's `.gitignore` if either line is absent (creates the file if missing):
```bash
touch .gitignore
[ -n "$(tail -c1 .gitignore)" ] && echo >> .gitignore
for p in '*.jks' '*.keystore'; do grep -qxF "$p" .gitignore || printf '%s\n' "$p" >> .gitignore; done
```

6. Show the local.properties entries for signing, then tell the user to run `/droidforge:signing-config` to generate the `app/build.gradle.kts` block that reads them. Never put a password literal in `build.gradle.kts`.

```properties
# Add to local.properties yourself (never commit this file; never paste the password into chat)
KEYSTORE_PATH=[appname_lowercase].jks
KEYSTORE_PASSWORD=<your keystore password>
KEY_ALIAS=[appname_lowercase]
KEY_PASSWORD=<your keystore password>
```

7. Remind the user:
   ```
   KEYSTORE CREATED: [appname_lowercase].jks
   ──────────────────────────────────────────
   ✓  *.jks and *.keystore are in .gitignore — never commit keystores
   ⚠  Back up this file to secure cloud storage immediately
   ⚠  Losing this keystore = cannot update the app on Play Store
   ⚠  Save the keystore password in a password manager (DroidForge never sees it)
   ✓  Validity: 10000 days (~27 years)
   ```
