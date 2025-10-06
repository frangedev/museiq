# Museiq 🎶
*Ultra-fast, framework-free generative classical music (fullscreen, shader visuals, pro audio)*

---

## Philosophy
**Zero UI frameworks.** Minimal runtime. Everything is:
- **TypeScript + Custom Elements** (native Web Components)
- **WebAudio + AudioWorklet** (sample-accurate scheduling)
- **WebGPU (WGSL) shaders** for visuals (Canvas2D fallback)
- **ONNX Runtime Web** (WebGPU) for style/next-note inference
- **Rust → WASM** for DSP/voices (no heavy JS synth libs)
- **Workers** for generation so the main thread stays silky

---

## Tech Stack (lean + fast)
- **UI & State**: Custom Elements + tiny observable store (≤50 LOC)
- **Styling**: Pure CSS variables; no CSS framework
- **Build**: **esbuild** (single-file outputs, blazingly fast)  
- **Audio**: WebAudio, AudioWorklet, SharedArrayBuffer ring-buffer  
- **DSP**: Rust (axial filters, envelopes, oversampling) → WASM → Worklet  
- **Models**: ONNX Runtime Web (WebGPU accel; WebAssembly fallback)  
- **Visuals**: WebGPU (WGSL) staff + flying-dot + particles; RAF-locked 60/120 Hz  
- **Persistence**: localStorage (presets), OPFS (cached models)  
- **PWA**: Installable, WakeLock, Media Session  
- **Optional server** (only if needed): Rust **axum** micro-API for heavy models

---

## Features
- Era/genre (e.g., **Baroque 1685–1750**), composer inspiration (Bach, Mozart)
- Forms: fugue / aria / sonata; voice count caps; cadence planner
- Instruments: harpsichord/strings/winds/organ with **WASM DSP** voices
- Endless stream: bar look-ahead + crossfade, density & motif sliders
- Fullscreen dark “screensaver” with **flying dot over staff**, shader bloom
- Exports: **MIDI**, MusicXML, preset JSON; seed bookmarking
- Shortcuts: Space (Play/Pause), F (Fullscreen), ↑/↓ density, Shift+E export

---

## Repo Layout
```

museiq/
app/                    # index.html, bootstrap, PWA
src/
ui/                   # custom elements (knobs, toggles, transport)
state/                # tiny observable store
audio/                # routing, metronome, clock sync
worklet/              # AudioWorklet processor (compiled)
dsp/                  # Rust → WASM DSP engines
engine/               # counterpoint rules + planners + model glue
model/                # ONNX init, WebGPU provider, quant configs
visuals/              # WebGPU pipeline (WGSL), Canvas2D fallback
workers/              # generation & prefetch workers
public/                 # manifest, icons, worklet JS, model assets
scripts/                # build helpers (esbuild, wasm pack)

````

---

## Install
```bash
# Node 20+ and Rust toolchain required
npm i
npm run build:dsp       # build Rust → WASM
npm run build:worklet   # bundle AudioWorklet
npm run build           # esbuild app
npm run dev             # local server
````

### Scripts

```bash
npm run fmt           # format
npm run lint          # eslint/tsc
npm run build:onnx    # quantize & pack models for web
```

---

## Configuration

`app/.env.sample` → `.env`

```
VITE_DEFAULT_TEMPO=62
VITE_DEFAULT_KEY=C
VITE_MAX_VOICES=4
VITE_ONNX_WEBGPU=1
VITE_VISUALS_BLOOM=1
```

---

## Minimal Code (no frameworks)

### Custom Element (transport)

```ts
// src/ui/museiq-transport.ts
class MuseiqTransport extends HTMLElement {
  connectedCallback() {
    this.innerHTML = `
      <button id="play">▶</button>
      <input id="density" type="range" min="0" max="100" value="35"/>
    `;
    this.querySelector('#play')!.addEventListener('click', () => dispatch('play.toggle'));
    this.querySelector('#density')!.addEventListener('input', e =>
      setState({ density: (e.target as HTMLInputElement).valueAsNumber })
    );
  }
}
customElements.define('museiq-transport', MuseiqTransport);
```

### Ultra-small State

```ts
// src/state/store.ts
type S = { running:boolean; density:number; };
let s:S = { running:false, density:35 }; const subs = new Set<(s:S)=>void>();
export const setState = (p:Partial<S>) => { s={...s,...p}; subs.forEach(f=>f(s)); };
export const subscribe = (f:(s:S)=>void) => (subs.add(f), () => subs.delete(f));
export const getState = () => s;
export const dispatch = (t:string, d?:any) => window.dispatchEvent(new CustomEvent(t, { detail:d }));
```

### Audio Bootstrap + Worklet

```ts
// src/audio/bootstrap.ts
export async function ensureAudio() {
  const ctx = new AudioContext({ latencyHint: 'interactive' });
  await ctx.audioWorklet.addModule('/worklet/dsp-voice.js');
  const node = new AudioWorkletNode(ctx, 'dsp-voice');
  node.connect(ctx.destination);
  return { ctx, node };
}
```

### WebGPU Visual Cursor (WGSL excerpt)

```wgsl
// src/visuals/cursor.wgsl
@group(0) @binding(0) var<uniform> uTime : f32;
@group(0) @binding(1) var<uniform> uY : f32;   // live staff Y
@vertex fn vs_main(@builtin(vertex_index) i:u32)->@builtin(position) vec4<f32>{
  var pos = array<vec2<f32>,6>(
    vec2(-0.01, -0.01), vec2(0.01, -0.01), vec2(-0.01, 0.01),
    vec2(-0.01, 0.01), vec2(0.01, -0.01), vec2(0.01, 0.01)
  );
  let p = pos[i];
  return vec4(p.x, p.y + uY, 0.0, 1.0);
}
@fragment fn fs_main()->@location(0) vec4<f32>{
  return vec4(1.0,1.0,1.0,1.0); // theme-tinted in pipeline
}
```

### Now-Playing Bus (UI ↔ visuals)

```ts
// src/engine/nowPlaying.ts
const ch = new MessageChannel();
export const nowOut = ch.port1;  // engine writes {y,pitch,bar,beat}
export const nowIn  = ch.port2;  // visuals consume
nowOut.start(); nowIn.start();
```

---

## Generation Engine

* **Constraint counterpoint** (species-inspired): consonance windows, voice-leading, leaps/steps, parallel checks.
* **Probabilistic continuation**: ONNX next-event under constraints; key-aware, cadence-biased.
* **Cadence planner**: PAC/IAC placement, phrase lengths aligned to focus timers.
* **Scheduler**: bar look-ahead; seamless crossfade between render buffers.

---

## Flying-Dot Visualizer (customizable)

`src/visuals/config.ts`

```ts
export const visuals = {
  staffLines: 5,
  cursor: { type:'dot', radius:6, trail:28, glow:0.85 },
  particles: { rate:12, size:[1,4], life:[380,1100] },
  bloom: { enabled:true, threshold:0.7, strength:0.8 },
  parallax: 0.02
};
```

Swap `cursor.type` to `'beam' | 'ribbon'` without code changes; Canvas2D fallback auto-engages if WebGPU is unavailable.

---

## Performance

* WebGPU path ≤1ms/frame GPU time on mid-range iGPUs
* AudioWorklet isolated; jitter-free transport tick via SharedArrayBuffer
* ONNX WebGPU with quantized models (fp16/int8) + OPFS cache
* No virtual-DOM, no CSS runtime, no hydration: **just the platform**

---

## PWA & Accessibility

* Fullscreen, cursor-auto-hide, WakeLock
* Reduced-motion toggle (disables particles/bloom)
* High-contrast theme (CSS variables)
* Media keys + Media Session artwork/metadata

---

## Roadmap

* Quantized diffusion-style ornamentation layer
* Convolution IRs of Baroque halls
* Score overlay (engraved staff) toggle
* Preset sharing via URL seeds

---

## License

MIT © 2025 Frange + Museiq contributors.
