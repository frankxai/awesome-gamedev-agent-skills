---
name: desktop-game-publish
description: >
  Package, sign, auto-update, and distribute desktop games and companion studios across Windows,
  macOS, and Linux. Use for Electron, Tauri, NSIS installers, AppImage, or desktop store releases.
license: Apache-2.0
compatibility: Electron 33+ / electron-builder 25+, Tauri v2, Windows/macOS/Linux
metadata:
  engine: any
  category: workflows
  difficulty: intermediate
---

# Desktop Game & Studio Publishing

Package playable desktop builds cleanly across Windows, macOS, and Linux with verifiable release
artifacts, deterministic auto-update channels, and explicit signing/licensing gates.

## When to use / when not to use

- **Use** when packaging a web/WebGL/WebGPU game or companion desktop studio via Tauri v2 or
  Electron, wiring NSIS/DMG/AppImage targets, setting up GitHub Releases/R2 auto-updates, or
  planning offline-grace license checks.
- **Do not use** for Steamworks depot scripts (`steam-publish`), itch.io `butler` pushes
  (`itch-publish`), or Android/iOS mobile shells (`mobile-game-publish`).

## Core workflow

1. **Pick the right desktop shell:**
   - **Tauri v2:** Prefer for standalone HTML5/Canvas/WebGPU games (~5–15 MB installer, system
     WebView, minimal idle RAM).
   - **Electron:** Use when bundling Chromium/Node together (e.g., complex multi-pane studio
     cockpits or deterministic GPU shader targets across Windows/Linux).
2. **Ship first-run demo data + real onboarding:**
   - Never open a fresh install onto empty `0/0` metrics; bundle labelled fixture/demo data and a
     one-click path to connect or start a real profile.
3. **Pin Node/OS matrices and metadata before packaging:**
   - Ensure `package.json` declares maintainer email (`.deb` target fails without it), exact
     `engines.node`, and bundled local fonts (never rely on runtime Google Fonts fetches).
4. **Gate signing, notarization, and entitlement keys:**
   - Build unsigned dry-runs (`dist:dry`) in CI first; apply Authenticode/Apple notarization
     certificates and paid license endpoints only from encrypted CI secrets.

## Patterns / recipes

### Pattern 1: Cross-Platform `electron-builder.yml` Targets (Electron 33+)

```yaml
appId: com.starlight.cockpit
productName: Starlight Cockpit
directories:
  output: dist
files:
  - "main.js"
  - "dist-ui/**"
  - "fixtures/**"
win:
  target:
    - nsis
    - portable
linux:
  maintainer: "Release Engineering <ops@example.com>"
  target:
    - AppImage
publish:
  provider: github
```

### Pattern 2: Offline-Grace Entitlement Check (Tauri / Electron Client)

```typescript
export interface LicenseState {
  active: boolean;
  mode: "verified" | "offline-grace" | "unlicensed";
  expiresAt: string | null;
}

export function evaluateOfflineGrace(
  cachedVerifiedAtMs: number | null,
  nowMs = Date.now(),
  graceMs = 7 * 24 * 60 * 60 * 1000,
): LicenseState {
  if (!cachedVerifiedAtMs) {
    return { active: false, mode: "unlicensed", expiresAt: null };
  }
  const expiresMs = cachedVerifiedAtMs + graceMs;
  const active = nowMs <= expiresMs;
  return {
    active,
    mode: active ? "offline-grace" : "unlicensed",
    expiresAt: new Date(expiresMs).toISOString(),
  };
}
```

## Pitfalls & gotchas

- **Unconditional `--no-sandbox` in Electron:** Disabling Chromium sandboxing unconditionally weakens
  desktop security; restrict it strictly to documented Linux CI/container workarounds.
- **Unpacked Linux AppImage socket-path overflow:** Long temporary directories (`TMPDIR`) can exceed
  UNIX domain socket limits; test AppImage launch with short `/tmp` paths.
- **Missing Windows host verification:** Linux AppImage success does not prove NSIS installer or
  WebView2 behavior on Windows; run a dedicated Windows CI runner check before tagging a release.
- **Unlabelled sample data:** Always label bundled demo/fixture estates clearly so first-time users
  never confuse sample telemetry for their own account state.
