---
name: mobile-game-publish
description: >
  Package and ship HTML5 or cross-platform games to Android and iOS using Capacitor 6, offline
  asset bundling, scale-to-zero Cloud Build, and ASO checks. Use for APK, AAB, or mobile store releases.
license: Apache-2.0
compatibility: Capacitor 6+, Vite 5/6+, Android SDK 34 / JDK 17+, Xcode 15+
metadata:
  engine: any
  category: workflows
  difficulty: intermediate
---

# Mobile Game Publishing (Android & iOS)

Ship fast web/canvas/hybrid games to Google Play and the Apple App Store with deterministic
offline bundles, verifiable build receipts, and strict human-gated store uploads.

## When to use / when not to use

- **Use** when wrapping a web/Canvas/Phaser/three.js game in Capacitor 6, setting up Android
  Gradle or iOS Xcode pipelines, or preparing ASO metadata and store compliance checks.
- **Do not use** for desktop builds (`desktop-game-publish`), Godot native exports (`godot-export`),
  or Unity Player/IL2CPP builds (`unity-build-pipeline`).

## Core workflow

1. **Bundle 100% locally for WebView origins:**
   - Web deployments often use a subpath (e.g., `base: '/games/'`) and CDN `<script>` tags.
   - Native shells serve from `https://localhost` (Android) or `capacitor://localhost` (iOS), so
     native builds **must** switch to relative `base: './'` and vendor any CDN CSS/JS into `dist/`.
2. **Validate mobile ergonomics before packaging:**
   - Enforce `>= 48dp` touch targets, `viewport-fit=cover` safe-area insets (`env(safe-area-inset-*)`),
     and zero external ad/tracking calls in kids titles.
3. **Offload heavy APK/AAB compiles off laptops:**
   - Run Gradle (`./gradlew assembleDebug` / `bundleRelease`) in scale-to-zero CI (e.g., GCP Cloud
     Build `E2_HIGHCPU_8` or GitHub Actions) and emit SHA-256 build receipts.
4. **Keep store uploads and signing keys fail-closed:**
   - Never commit `.keystore`, `.jks`, `.p12`, or service-account JSON files. Default Play/App Store
     uploads to disabled (`_UPLOAD_PLAY_INTERNAL=false`) until an operator explicitly approves.

## Patterns / recipes

### Pattern 1: Dual Web/Native Vite Config (`vite.config.ts`, Vite 6)

```typescript
import { defineConfig } from "vite";

export default defineConfig(({ mode }) => ({
  // Web deploys under /games/; Capacitor native shells serve from origin root
  base: mode === "native" ? "./" : "/games/",
  build: {
    outDir: "dist",
    emptyOutDir: true,
  },
}));
```

### Pattern 2: Fail-Closed Scale-to-Zero Android Cloud Build Gate (`cloudbuild.android.yaml`)

```yaml
substitutions:
  _BUILD_TYPE: "debug"
  _UPLOAD_PLAY_INTERNAL: "false"

steps:
  - id: "build-native-bundle"
    name: "node:20-bookworm"
    entrypoint: "bash"
    args:
      - "-ceu"
      - |
        npm ci --prefer-offline --no-audit
        npm run build:native
        npx cap sync android
  - id: "gradle-build"
    name: "ghcr.io/cirruslabs/android-sdk:34"
    entrypoint: "bash"
    args:
      - "-ceu"
      - |
        cd android && chmod +x gradlew
        if [ "${_BUILD_TYPE}" = "release" ]; then
          if [ -z "$${ANDROID_KEYSTORE_PATH:-}" ]; then
            echo "FAIL CLOSED: release AAB requires Secret Manager keystore" >&2
            exit 1
          fi
          ./gradlew bundleRelease --no-daemon
        else
          ./gradlew assembleDebug --no-daemon
        fi
  - id: "play-upload-gate"
    name: "node:20-bookworm"
    entrypoint: "bash"
    args:
      - "-ceu"
      - |
        if [ "${_UPLOAD_PLAY_INTERNAL}" != "true" ]; then
          echo "Play Console upload skipped (fail-closed human gate)."
          exit 0
        fi
        echo "Play Console internal track upload requires Secret-Manager publisher." >&2
        exit 1
```

## Pitfalls & gotchas

- **Absolute `/games/assets/` paths inside Capacitor:** Results in a blank white screen on device;
  always inspect `dist/index.html` after `build:native` to confirm `./assets/` relative URLs.
- **CDN Tailwind or Google Fonts in offline WebView:** Fails when the player has airplane mode on;
  vendor local assets or bundle CSS into `dist/` during native mode.
- **Changing `appId` after store registration:** Google Play and App Store Connect bind app history
  and IAP SKUs permanently to `appId`; lock it in `capacitor.config.ts` and `aso-metadata.json`.
- **Missing `gradlew` executable bit on Windows-created commits:** Run `git update-index --chmod=+x android/gradlew` or `chmod +x gradlew` in CI before invoking Gradle on Linux runners.
