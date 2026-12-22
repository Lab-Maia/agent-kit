---
name: cinematic-transitions
description: Custom GLSL slide transitions (fade, dissolve, wipe, zoom, flash, push) for a three.js or WebGL slide deck. Use when a deck needs a shader transition between two slides.
---
Source: https://github.com/cliu238/cinematic-deck at 78ecacc158a6cab692569c208870594042b847eb (MIT, see LICENSE). Only the transitions and their GLSL helpers are copied.

## Files
- `transitions.js`: `TRANSITIONS.<name> = { dur, frag, uniforms? }`.
- `glsl.js`: `COMMON`, the helpers the shaders call (`hash12`, `fbm`).

## Use
Render the outgoing and incoming slides to two render targets, then draw a full-screen quad with a `THREE.ShaderMaterial`:

```js
import { TRANSITIONS } from './transitions.js';
import { COMMON } from './glsl.js';
const def = TRANSITIONS.dissolve;
const uniforms = { tA: { value: null }, tB: { value: null }, p: { value: 0 }, uAspect: { value: 16 / 9 } };
for (const [k, v] of Object.entries(def.uniforms || {})) uniforms[k] = { value: Array.isArray(v) ? new THREE.Vector3(...v) : v };
const material = new THREE.ShaderMaterial({
  uniforms, depthTest: false, depthWrite: false,
  vertexShader: 'varying vec2 vUv; void main(){ vUv = uv; gl_Position = vec4(position.xy, 0., 1.); }',
  fragmentShader: `varying vec2 vUv;\n${COMMON}\n${def.frag}`,
});
```
Use a 2x2 plane. Animate `p` from 0 to 1 over `def.dur` seconds. Textures and output are sRGB.
Respect `prefers-reduced-motion`: fall back to `fade`.
