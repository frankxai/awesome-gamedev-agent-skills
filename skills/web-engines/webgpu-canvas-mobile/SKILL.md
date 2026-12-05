---
name: webgpu-canvas-mobile
description: >
  Build 60-120 FPS mobile and desktop web games on Canvas2D, WebGL2, or WebGPU with fixed
  timesteps, DPR clamping, object pools, and gesture audio unlock. Use for custom web game loops.
license: Apache-2.0
compatibility: Modern browsers, Capacitor WebView (Android/iOS), Tauri/Electron WebView
metadata:
  engine: web
  category: web-engines
  difficulty: intermediate
---

# WebGPU, WebGL2 & Canvas2D for Mobile & Desktop

Deliver locked-frame-pacing custom browser and WebView games without thermal throttling, GC
micro-stutters, or silent audio on iOS Safari and Android Chrome.

## When to use / when not to use

- **Use** when writing a custom `requestAnimationFrame` loop in Canvas2D, WebGL2, or WebGPU for
  mobile PWAs, Capacitor shells, or desktop WebViews.
- **Do not use** when the project already uses Phaser (`phaser-core`), PixiJS (`pixijs-rendering`),
  or three.js (`threejs-scene-setup`), which manage their own render loops.

## Core workflow

1. **Decouple physics from display refresh rate:**
   - Mobile screens range from 60 Hz to 120 Hz ProMotion; use a fixed-step accumulator (`1 / 60 s`)
     and clamp frame delta (`Math.min(dt, 0.05)`) to survive background tab switches.
2. **Clamp devicePixelRatio (`DPR`):**
   - High-DPI phones (`dpr = 3` or `4`) multiply fragment fill cost by 9x–16x. Clamp backing-store
     scaling to `Math.min(window.devicePixelRatio || 1, 2)`.
3. **Eliminate per-frame allocations:**
   - Pre-allocate particle/projectile pools and reuse typed arrays (`Float32Array`) instead of
     creating objects inside `update()`/`render()`.
4. **Unlock WebAudio cleanly and respect visibility:**
   - Resume `AudioContext` inside the first `pointerdown` handler and pause simulation timers on
     `document.visibilitychange`.

## Patterns / recipes

### Pattern 1: Fixed-Timestep Accumulator + DPR-Safe Canvas Resize

```javascript
export function resizeCanvas(canvas, ctx, maxDpr = 2) {
  const dpr = Math.min(window.devicePixelRatio || 1, maxDpr);
  const rect = canvas.getBoundingClientRect();
  canvas.width = Math.max(1, Math.floor(rect.width * dpr));
  canvas.height = Math.max(1, Math.floor(rect.height * dpr));
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
}

export function createFixedLoop(stepFn, renderFn, fixedDt = 1 / 60) {
  let last = performance.now();
  let acc = 0;
  let rafId = 0;
  let running = false;

  function frame(now) {
    if (!running) return;
    const dt = Math.min((now - last) / 1000, 0.05);
    last = now;
    acc += dt;
    while (running && acc >= fixedDt) {
      stepFn(fixedDt);
      acc -= fixedDt;
    }
    if (!running) return;
    renderFn(acc / fixedDt);
    if (running) rafId = requestAnimationFrame(frame);
  }

  return {
    start() {
      if (running) return;
      running = true;
      last = performance.now();
      rafId = requestAnimationFrame(frame);
    },
    stop() {
      running = false;
      cancelAnimationFrame(rafId);
    },
  };
}
```

### Pattern 2: Gesture-Safe WebAudio Unlock & Visibility Pause

```javascript
export function bindAudioAndVisibility(audioCtx, loop) {
  const unlock = async () => {
    if (audioCtx.state === "suspended") {
      await audioCtx.resume();
    }
  };
  window.addEventListener("pointerdown", unlock, { once: true, passive: true });
  document.addEventListener("visibilitychange", () => {
    if (document.hidden) loop.stop();
    else loop.start();
  });
}
```

## Pitfalls & gotchas

- **Uncapped `dpr = 3` fullscreen `ctx.shadowBlur`:** Canvas2D `shadowBlur` runs on CPU/compositor
  and tanks mobile frame rates; pre-bake glow sprites onto offscreen canvases instead.
- **Calling `new AudioContext()` before user gesture on iOS:** Leaves audio permanently muted until
  `audioCtx.resume()` runs synchronously/directly inside a user `pointerdown`/`touchend` event.
- **Blocking touch scrolling unintentionally or accidentally:** Set `touch-action: none` on the game
  `<canvas>` and `user-select: none` on HUD controls so swipes never trigger browser pull-to-refresh.
- **Assuming WebGPU is always available:** Older Android WebViews lack `navigator.gpu`; keep a
  WebGL2 or Canvas2D fallback path for universal reach.
