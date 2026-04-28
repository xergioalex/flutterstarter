# Security

How to handle secrets, network traffic, secure storage, and dependency hygiene in this Flutter starter. Security is part of every PR's review surface — see [AGENTS.md](../AGENTS.md) for the master rules.

## Secrets (API keys, tokens)

### Never put secrets in `lib/`

Anything in `lib/` ships in the compiled app. Even after AOT compilation, strings are recoverable from the binary — assume any literal string in `lib/` is public.

**Bad:**

```dart
// lib/core/api_client.dart
const apiKey = 'sk-live-abc123';   // shipped to every user
```

**Good:** pass at build time via `--dart-define`:

```bash
flutter build apk --release --dart-define=API_KEY=$API_KEY
```

```dart
// lib/core/api_client.dart
const apiKey = String.fromEnvironment('API_KEY');
if (apiKey.isEmpty) throw StateError('Missing API_KEY at build time');
```

This still ships the value in the compiled app — `--dart-define` is **not** a substitute for keeping secrets server-side. It's only better than committing the literal because the value lives in your build environment / CI secrets, not in git history.

### What actually belongs server-side

Anything that grants privileged access — database creds, third-party admin keys, signing keys for tokens — must live behind a server you control. The mobile app authenticates as a user and the server authorizes the request.

Public-key cryptography keys (Firebase config, OAuth client IDs, Stripe publishable keys) are designed to be embedded in the client and are safe to ship via `--dart-define` or commit.

### CI secrets

GitHub Actions / GitLab CI / Bitrise / Codemagic all support encrypted secrets. Reference them in the build step:

```yaml
# Example GitHub Actions step
- run: flutter build apk --release --dart-define=API_KEY=${{ secrets.API_KEY }}
```

Never `echo` secrets in CI logs and never commit `.env` files. Add to `.gitignore`:

```
.env
.env.local
android/key.properties
```

## Secure storage on-device

For values that must persist on-device but be inaccessible to other apps and to a casual filesystem inspector, use `flutter_secure_storage`:

```yaml
# pubspec.yaml
dependencies:
  flutter_secure_storage: ^<current-version>
```

```dart
import 'package:flutter_secure_storage/flutter_secure_storage.dart';

const storage = FlutterSecureStorage();
await storage.write(key: 'authToken', value: token);
final token = await storage.read(key: 'authToken');
```

Backed by:

- Android — Keystore + EncryptedSharedPreferences
- iOS / macOS — Keychain
- Linux — Secret Service API (libsecret)
- Windows — Credential Manager / DPAPI
- Web — uses an encrypted localStorage fallback (less secure than native; treat as best-effort)

Don't put long-term auth tokens in `SharedPreferences` (`shared_preferences` package) — that storage is plaintext on Android and accessible from `~/Library/Preferences/` on iOS simulators.

## Network

### TLS everywhere

Flutter's HTTP libraries (`package:http`, `dart:io HttpClient`, `package:dio`) verify TLS certificates by default. **Never** override this:

**Bad:**

```dart
HttpOverrides.global = _DangerousOverride();   // disables cert validation
```

**Good:** if you genuinely need to talk to a self-signed dev server, scope it tightly to debug builds and a single hostname:

```dart
if (kDebugMode) {
  HttpOverrides.global = _DevOnlyOverride();
}
```

Even then, it's safer to ship the dev cert as a trusted root via `SecurityContext.useCertificateChain` — never disable validation wholesale.

### Android: `networkSecurityConfig`

By default, Android blocks cleartext HTTP. To allow specific dev hosts (and only in debug), add `android/app/src/debug/res/xml/network_security_config.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
  <domain-config cleartextTrafficPermitted="true">
    <domain includeSubdomains="false">10.0.2.2</domain>   <!-- Android emulator localhost -->
  </domain-config>
</network-security-config>
```

Reference it from `android/app/src/debug/AndroidManifest.xml`:

```xml
<application
    android:networkSecurityConfig="@xml/network_security_config" />
```

The release variant should never permit cleartext.

### iOS: `NSAppTransportSecurity`

iOS's ATS blocks cleartext by default. Don't add the wildcard exception (`NSAllowsArbitraryLoads`) unless you fully understand the trade-off. Domain-scoped exceptions are acceptable for legacy backends:

```xml
<!-- ios/Runner/Info.plist -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <key>legacy.example.com</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

Apple's review process scrutinizes ATS exceptions and may reject apps with overly broad ones.

### Certificate pinning

For high-value endpoints (payments, auth), pin the server's certificate or its public key. Use `dio` + `dio_certificate_pinning`, or roll your own `BadCertificateCallback` carefully. Ship multiple pins (current + next rotation) so a cert renewal doesn't brick the app.

## Authentication

- Use OAuth 2.0 / OpenID Connect for federated auth — `flutter_appauth` wraps the platform-correct flow.
- Store auth tokens in `flutter_secure_storage`, not `shared_preferences`.
- Refresh tokens are more sensitive than access tokens — refresh-rotate where the IdP supports it.
- Don't roll your own crypto. Use `cryptography` or platform crypto APIs.

## Permissions

The principle of least privilege:

- Request a permission only when it's needed for an active flow, not at app launch
- Provide a clear `Info.plist` purpose string (`NSCameraUsageDescription`, `NSLocationWhenInUseUsageDescription`, etc.) — Apple rejects builds with vague descriptions
- Provide an Android permission rationale via `shouldShowRequestPermissionRationale` before re-prompting

The `permission_handler` package wraps cross-platform permission requests cleanly.

## Dependency hygiene

A compromised dependency is a compromised app. Practices:

- **Pin via `^`** in `pubspec.yaml` — allows safe patches and minors but blocks unexpected majors
- **Read the changelog** of every bumped dep before merging — see [.claude/skills/bump-deps.md](../.claude/skills/bump-deps.md)
- **Audit `pub.dev`** — look at the package's score, maintenance activity, and recent issues
- **License check** — block GPL/AGPL by default unless legal has approved
- **`flutter pub outdated`** — periodic sweep for stale deps
- **`flutter pub deps`** — inspect the transitive graph; surprising packages are red flags

## Secrets in source control

If you accidentally commit a secret:

1. **Rotate it immediately** — assume it's been compromised the moment it landed in a public repo
2. Remove the file from git history with `git filter-repo` or `bfg-repo-cleaner`
3. Force-push with explicit confirmation from the team — destructive
4. Revoke any tokens / API keys that were leaked

Prevention:

- `.gitignore` covers `.env`, `android/key.properties`, `*.jks`, `*.p12`, `*.mobileprovision`, `xcuserdata/`
- Pre-commit hooks like `gitleaks` or `trufflehog` scan staged content for high-entropy strings

## Logging

- Never log secrets, auth tokens, PII, or full request bodies in production builds
- Use `dart:developer`'s `log()` rather than `print` so messages can be filtered out at build time
- Strip debug-only logs in release via `assert(() { ...; return true; }())` or `kReleaseMode` checks

```dart
if (!kReleaseMode) {
  log('Debug-only state: $value');
}
```

## Code obfuscation

Dart's AOT compiler doesn't obfuscate by default. For mobile releases:

```bash
flutter build apk --release --obfuscate --split-debug-info=build/debug-info
flutter build ipa --release --obfuscate --split-debug-info=build/debug-info
```

The `--split-debug-info` directory contains symbol files needed to deobfuscate stack traces — keep them in your release archive.

## Web-specific concerns

- **CORS** — your API server must explicitly allow your origin
- **CSP (Content Security Policy)** — set a strict CSP in your hosting config; Flutter Web works with `script-src 'self'`
- **Service worker** — Flutter Web bundles `flutter_service_worker.js`. Audit what it caches; sensitive responses should set `Cache-Control: no-store`
- **localStorage** — readable by any script on the same origin. Don't store auth tokens there; use HttpOnly cookies or in-memory tokens

## Verifying

- Run `flutter analyze` — catches `dart:io HttpClient` overrides flagged by lints
- Run `flutter pub deps` — review the transitive graph
- Run `gitleaks detect` periodically against the repo
- For mobile, install the release build on a device and run a network proxy (Charles, Proxyman) to confirm TLS is enforced
- For web, run a Lighthouse audit — flags HTTP-served resources, missing CSP, etc.

## See also

- [BUILD_DEPLOY.md](BUILD_DEPLOY.md) — signing key storage and release pipeline secrets
- [PLATFORMS.md](PLATFORMS.md) — per-platform manifest entries (`Info.plist`, `AndroidManifest.xml`)
- [.claude/skills/bump-deps.md](../.claude/skills/bump-deps.md) — dependency review process
