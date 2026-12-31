<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>I Love You - Lily Bouquet</title>
<meta name="claude:search" content="A romantic interactive 3D heart-shaped bouquet of lilies where every petal, leaf, stem and flower centre is built from the repeated words I love you. The lilies bloom open, sway, shimmer and glow on a dark purple background, and you can drag or pinch to rotate and zoom. It says I love you at the bottom, with two buttons to answer: I love you too, or I don't love you. Think Valentine's card, WebGL typography flower art.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&display=swap" rel="stylesheet">
<style>
:root{--rose:#ffc4d8;--gold:#f6c9a6}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
html,body{margin:0;height:100%;overflow:hidden;color:#fff;font-family:Georgia,serif;-webkit-user-select:none;user-select:none;-webkit-tap-highlight-color:transparent}
body{background:radial-gradient(ellipse at 50% 40%,#512277 0%,#2e1050 36%,#150727 74%,#0a0314 100%)}
</style>
</head>
<body>
<style>
#stage{position:fixed;inset:0;touch-action:none}
#stage canvas{display:block;width:100%;height:100%;touch-action:none;cursor:grab}
#stage canvas:active{cursor:grabbing}
#dark{position:fixed;inset:0;background:#04010a;opacity:0;pointer-events:none;transition:opacity .8s ease}
#dark.on{opacity:.92;transition:opacity 4s ease}
#vignette{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at 50% 45%,transparent 55%,rgba(8,2,18,.55) 100%)}
</style>
<div id="dark"></div>
<div id="stage"></div>
<div id="vignette"></div>

<style>
#msg{position:fixed;left:0;right:0;bottom:max(14px,env(safe-area-inset-bottom));text-align:center;pointer-events:none;padding:0 14px;z-index:3}
#msg h1{margin:0;font-family:'Playfair Display',Georgia,serif;font-weight:500;font-size:clamp(26px,5.6vw,58px);line-height:1.15;letter-spacing:.005em;
 background:linear-gradient(100deg,#ffd9e6 0%,#ffb0c8 25%,#f8cfae 50%,#ffb0d0 75%,#ffe4ee 100%);background-size:220% auto;
 -webkit-background-clip:text;background-clip:text;color:transparent;
 filter:drop-shadow(0 0 8px rgba(255,140,190,.6)) drop-shadow(0 0 26px rgba(255,110,185,.35));
 animation:sheen 7s linear infinite,glow 3.6s ease-in-out infinite alternate;opacity:0;transition:opacity 2s ease 1.2s}
#msg.on h1{opacity:1}
#choices,#again-wrap{display:flex;flex-wrap:wrap;gap:12px;justify-content:center;margin-top:10px;opacity:0;pointer-events:none;transition:opacity 1.4s ease 2s}
#again-wrap{position:absolute;left:0;right:0;transition:opacity 1s ease}
#msg.on #choices{opacity:1;pointer-events:auto}
#choices.hide{opacity:0!important;pointer-events:none!important;transition:opacity .5s ease 0s!important}
#again-wrap.show{opacity:1;pointer-events:auto}
#msg{pointer-events:none}
.btn{pointer-events:auto;font:700 clamp(15px,3.9vw,20px)/1 'Playfair Display',Georgia,serif;letter-spacing:.02em;padding:13px 26px;border-radius:999px;cursor:pointer;color:#fff;
 border:1px solid rgba(255,200,225,.5);background:rgba(255,190,220,.10);backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px);transition:transform .2s,box-shadow .3s,background .3s;min-width:0}
.btn:hover{transform:translateY(-2px) scale(1.04)}
.btn:active{transform:scale(.97)}
.btn.yes{background:linear-gradient(135deg,#ff8fb8,#ff5f9a 55%,#f6a07e);border-color:rgba(255,220,235,.8);box-shadow:0 0 18px rgba(255,100,160,.6),0 0 46px rgba(255,100,160,.3)}
.btn.yes:hover{box-shadow:0 0 26px rgba(255,120,175,.85),0 0 60px rgba(255,100,160,.45)}
.btn.no:hover{background:rgba(255,190,220,.2)}
@keyframes sheen{to{background-position:-220% center}}
@keyframes glow{from{transform:scale(1)}to{transform:scale(1.025)}}
</style>
<div id="msg"><h1 id="q">I love you</h1>
<div id="choices"><button id="yes" class="btn yes" type="button">I love you too</button><button id="no" class="btn no" type="button">I don't love you</button></div>
<div id="again-wrap"><button id="again" class="btn no" type="button">Bring the flowers back</button></div></div>

<style>
#replay{position:fixed;top:max(12px,env(safe-area-inset-top));right:12px;z-index:4;background:rgba(255,190,220,.12);border:1px solid rgba(255,200,225,.35);color:#ffd6e6;
 font:700 13px 'Playfair Display',Georgia,serif;padding:8px 14px;border-radius:999px;cursor:pointer;backdrop-filter:blur(6px);-webkit-backdrop-filter:blur(6px);opacity:0;transition:opacity 1s,background .2s}
#replay.on{opacity:1}
#replay:hover{background:rgba(255,190,220,.25)}
#loader{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;z-index:5;font:700 20px 'Playfair Display',Georgia,serif;color:#ffcfe3;letter-spacing:.12em;transition:opacity 1s;pointer-events:none}
#loader.off{opacity:0}
#fallback{display:none;position:fixed;inset:0;align-items:center;justify-content:center;text-align:center;padding:30px;z-index:6;font:20px/1.5 Georgia,serif;color:#ffcfe3}
</style>
<style>
#reason{position:fixed;z-index:4;left:50%;top:40%;transform:translate(-50%,-100%) scale(.92);width:max-content;max-width:min(80vw,330px);box-sizing:border-box;padding:14px 20px 12px;border-radius:20px;text-align:center;pointer-events:none;
 background:rgba(46,16,76,.78);border:1px solid rgba(255,200,225,.4);box-shadow:0 0 30px rgba(255,110,185,.35),0 8px 30px rgba(0,0,0,.35);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);
 opacity:0;transition:opacity .45s ease,transform .45s ease}
#reason.show{opacity:1;transform:translate(-50%,-100%) scale(1)}
#reason .rn{font:700 12px 'Playfair Display',Georgia,serif;letter-spacing:.2em;text-transform:uppercase;color:#ffb3cf}
#reason .rt{margin:6px 0 8px;font:700 clamp(17px,4.6vw,21px)/1.3 'Playfair Display',Georgia,serif;color:#fff0f6}
#reason .rc{font:700 11px 'Playfair Display',Georgia,serif;color:rgba(255,205,225,.65);letter-spacing:.08em}
</style>
<div id="reason" role="status" aria-live="polite"><div class="rn"></div><div class="rt"></div><div class="rc"></div></div>
<style>
#letter{position:fixed;inset:0;z-index:30;display:flex;align-items:center;justify-content:center;padding:18px;box-sizing:border-box;background:rgba(10,3,20,.78);backdrop-filter:blur(8px);-webkit-backdrop-filter:blur(8px);
 opacity:0;pointer-events:none;transition:opacity .6s ease}
#letter.show{opacity:1;pointer-events:auto}
#letter .paper{position:relative;width:min(94vw,580px);max-height:86vh;overflow-y:auto;box-sizing:border-box;padding:34px 30px 30px;border-radius:6px;-webkit-user-select:text;user-select:text;
 background:linear-gradient(170deg,#fff8ee,#f6e4d3);color:#3d2531;box-shadow:0 0 50px rgba(255,120,185,.35),0 18px 50px rgba(0,0,0,.5);
 font:500 clamp(16px,4vw,18.5px)/1.7 'Playfair Display',Georgia,serif;transform:translateY(40px) scale(.96);transition:transform .8s cubic-bezier(.2,.8,.2,1)}
#letter.show .paper{transform:none}
#letter .lt-time{font-weight:700;font-size:.8em;letter-spacing:.16em;color:#a2455f;margin-bottom:18px}
#letter .lt-body p{margin:0 0 1em}
#letter .lt-body p:first-child{font-weight:700;font-size:1.1em}
#letter .lt-body p:last-child{margin-bottom:0;font-weight:700;color:#8e2d4c}
#letterClose{position:absolute;top:max(14px,env(safe-area-inset-top));right:14px;width:42px;height:42px;border-radius:50%;border:1px solid rgba(255,210,230,.5);background:rgba(255,190,220,.14);color:#ffe3ee;font:700 26px/1 Georgia,serif;cursor:pointer}
#letterClose:hover{background:rgba(255,190,220,.3)}
</style>
<div id="letter" aria-hidden="true"><button id="letterClose" type="button" aria-label="Close">&times;</button><div class="paper" role="dialog" aria-label="A letter"><div class="lt-time"></div><div class="lt-body"></div></div></div>
<button id="replay" type="button">Start over</button>
<div id="loader">writing I love you...</div>
<div id="fallback">Your browser could not start WebGL, so the 3D bouquet cannot be shown here.</div>

<script src="https://cdn.jsdelivr.net/npm/three@0.152.2/build/three.min.js"></script>
<script>
'use strict';
/* Shared helpers: maths, text textures, geometry merging, text materials. */
const TAU = Math.PI * 2;
const PHRASE = 'I love you';
const clamp = (x, a, b) => Math.min(b, Math.max(a, x));
const smooth = x => { x = clamp(x, 0, 1); return x * x * (3 - 2 * x); };
const easeIO = x => { x = clamp(x, 0, 1); return x < .5 ? 4 * x * x * x : 1 - Math.pow(-2 * x + 2, 3) / 2; };
const lerp = (a, b, t) => a + (b - a) * t;
const Yaxis = new THREE.Vector3(0, 1, 0);
const uDust = { value: 0 };  /* the snap: 0 = whole bouquet, 1 = turned to dust */

/* Seeded random so the bouquet looks the same every visit. */
function rng(seed) {
  let s = seed >>> 0;
  return () => { s = (s + 0x6D2B79F5) >>> 0; let t = s; t = Math.imul(t ^ (t >>> 15), t | 1); t ^= t + Math.imul(t ^ (t >>> 7), t | 61); return ((t ^ (t >>> 14)) >>> 0) / 4294967296; };
}

/* Canvas texture filled with rows of the repeated words. Transparent background,
   so only the letters exist. Rows run along texture-x, which the geometry maps to
   the length of each petal, leaf or stem. The pattern tiles seamlessly. */
function makeTextTexture(o, aniso) {
  const c = document.createElement('canvas');
  c.width = o.w; c.height = o.h;
  const g = c.getContext('2d');
  const unit = o.w / o.reps, pitch = o.h / o.rows;
  let px = pitch * (o.fill || 0.8);
  const font = p => `700 ${p}px "Playfair Display", Georgia, "Times New Roman", serif`;
  g.font = font(px);
  let wd = g.measureText(PHRASE).width;
  if (wd > unit * 0.86) { px *= unit * 0.86 / wd; g.font = font(px); wd = g.measureText(PHRASE).width; }
  g.textAlign = 'left'; g.textBaseline = 'middle'; g.lineJoin = 'round';
  for (let r = 0; r < o.rows; r++) {
    const y = (r + 0.5) * pitch + px * 0.04, off = (r % 2) * unit * 0.5;
    for (let i = -1; i <= o.reps; i++) {
      const x = i * unit + off + (unit - wd) / 2;
      g.lineWidth = px * 0.17; g.strokeStyle = o.stroke || '#8c8c8c'; g.strokeText(PHRASE, x, y);
      g.fillStyle = '#ffffff'; g.fillText(PHRASE, x, y);
    }
  }
  const t = new THREE.CanvasTexture(c);
  t.colorSpace = THREE.SRGBColorSpace;
  t.wrapS = t.wrapT = THREE.RepeatWrapping;
  t.anisotropy = aniso;
  return t;
}

/* a plain opaque texture, for solid parts that still need to crumble to dust like the rest */
function makeSolidTexture() {
  const c = document.createElement('canvas'); c.width = c.height = 16;
  const g = c.getContext('2d'); g.fillStyle = '#fff'; g.fillRect(0, 0, 16, 16);
  const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace; t.wrapS = t.wrapT = THREE.RepeatWrapping;
  return t;
}

function scaleUV(geo, sx, sy) {
  const uv = geo.attributes.uv;
  for (let i = 0; i < uv.count; i++) uv.setXY(i, uv.getX(i) * sx, uv.getY(i) * sy);
  return geo;
}

function mergeGeos(list) {
  let nv = 0, ni = 0;
  for (const g of list) { nv += g.attributes.position.count; ni += g.index.count; }
  const P = new Float32Array(nv * 3), N = new Float32Array(nv * 3), U = new Float32Array(nv * 2), I = new Uint32Array(ni);
  const hasCol = !!list[0].attributes.color, Cc = hasCol ? new Float32Array(nv * 3) : null;
  let vo = 0, io = 0;
  for (const g of list) {
    P.set(g.attributes.position.array, vo * 3); N.set(g.attributes.normal.array, vo * 3); U.set(g.attributes.uv.array, vo * 2);
    if (hasCol) Cc.set(g.attributes.color.array, vo * 3);
    for (let i = 0; i < g.index.count; i++) I[io + i] = g.index.array[i] + vo;
    vo += g.attributes.position.count; io += g.index.count;
  }
  const out = new THREE.BufferGeometry();
  out.setAttribute('position', new THREE.BufferAttribute(P, 3));
  out.setAttribute('normal', new THREE.BufferAttribute(N, 3));
  out.setAttribute('uv', new THREE.BufferAttribute(U, 2));
  if (hasCol) out.setAttribute('color', new THREE.BufferAttribute(Cc, 3));
  out.setIndex(new THREE.BufferAttribute(I, 1));
  return out;
}

/* Material whose surface is only the letters (alpha-tested text texture).
   opts.pearl adds the moving pearlescent shimmer; opts.flip un-mirrors the
   words when a petal or leaf is seen from behind. */
function textMaterial(opts, uTime) {
  const m = new THREE.MeshStandardMaterial({
    map: opts.map, vertexColors: !!opts.vertexColors, color: opts.color || 0xffffff,
    emissive: opts.emissive || 0x000000, emissiveIntensity: opts.emissiveIntensity || 0,
    roughness: opts.roughness == null ? 0.5 : opts.roughness, metalness: opts.metalness || 0.05,
    side: THREE.DoubleSide, alphaTest: 0.42, alphaToCoverage: true
  });
  m.customProgramCacheKey = () => 'txt-' + (opts.pearl ? 'p' : '') + (opts.flip ? 'f' : '') + (opts.open ? 'o' : '') + (opts.noDust ? 'n' : '');
  m.onBeforeCompile = sh => {
    sh.uniforms.uTime = uTime; sh.uniforms.uDust = uDust;
    sh.fragmentShader = 'uniform float uTime; uniform float uDust; varying vec3 vDustPos;\n' + sh.fragmentShader;
    sh.vertexShader = 'varying vec3 vDustPos;\n' + sh.vertexShader.replace('#include <project_vertex>', `#include <project_vertex>
      {
        vec4 dp = vec4(transformed, 1.0);
        #ifdef USE_INSTANCING
          dp = instanceMatrix * dp;
        #endif
        vDustPos = (modelMatrix * dp).xyz;
      }`);
    /* the snap: a front sweeps across the bouquet; behind it the letters crumble away,
       just ahead of it they turn to grey ash first */
    if (opts.noDust) sh.fragmentShader = sh.fragmentShader.replace('#include <color_fragment>', '#include <color_fragment>\n float ashK = 0.0;');
    else sh.fragmentShader = sh.fragmentShader.replace('#include <color_fragment>', `#include <color_fragment>
      float ashK = 0.0;
      {
        float dd = clamp((vDustPos.x * 0.9 + vDustPos.y * 0.35 + 8.0) / 16.0, 0.0, 1.0);
        vec2 cell = floor(vMapUv * vec2(26.0, 14.0));
        float hh = fract(sin(dot(cell, vec2(12.9898, 78.233))) * 43758.5453);
        float vv = dd * 0.82 + hh * 0.18;
        if (uDust > vv) discard;
        ashK = smoothstep(vv - 0.12, vv, uDust);
        float lum = dot(diffuseColor.rgb, vec3(0.3, 0.59, 0.11));
        diffuseColor.rgb = mix(diffuseColor.rgb, vec3(0.5, 0.48, 0.47) * (0.5 + lum * 0.9), ashK);
      }`);
    if (opts.open) {   /* per-instance closed -> open blend, done on the GPU */
      sh.vertexShader = 'attribute vec3 aOpenPos; attribute vec3 aOpenNrm; attribute float aOpen;\n' + sh.vertexShader
        .replace('#include <beginnormal_vertex>', 'vec3 objectNormal = normalize(mix(normal, aOpenNrm, aOpen));')
        .replace('#include <begin_vertex>', 'vec3 transformed = mix(position, aOpenPos, aOpen);');
    }
    if (opts.flip) {
      sh.fragmentShader = sh.fragmentShader.replace('#include <map_fragment>',
        `vec2 tuv = vMapUv; if(!gl_FrontFacing) tuv.x = 1.0 - tuv.x;
         diffuseColor *= texture2D( map, tuv );`);
    }
    sh.fragmentShader = sh.fragmentShader.replace('#include <emissivemap_fragment>',
      '#include <emissivemap_fragment>\n PEARL_HOOK \n totalEmissiveRadiance *= 1.0 - 0.9 * ashK;');
    if (opts.pearl) {
      sh.fragmentShader = sh.fragmentShader.replace('PEARL_HOOK',
        `{
           vec3 Nn = normalize(vNormal); vec3 Vv = normalize(vViewPosition);
           float fr = pow(1.0 - abs(dot(Nn, Vv)), 2.0);
           float sh = 0.5 + 0.5 * sin(vMapUv.x * 9.0 - uTime * 1.3 + vMapUv.y * 3.0);
           float sweep = smoothstep(0.84, 1.0, sin(vMapUv.x * 4.0 + vMapUv.y * 2.5 - uTime * 0.9));
           vec3 pearl = mix(vec3(0.55, 0.75, 1.0), vec3(1.0, 0.62, 0.88), sh);
           totalEmissiveRadiance += pearl * fr * 0.5  + vec3(1.0, 0.86, 0.95) * sweep * 0.33 ;
         }`);
    } else sh.fragmentShader = sh.fragmentShader.replace('PEARL_HOOK', '');
  };
  return m;
}

</script>
<script>
'use strict';
/* Lily geometry. Petals and leaves are parametric surfaces: u runs along the
   length, v across the width. The UVs follow (u, v), so the rows of words run
   along the petal and bend with it. Closed and open shapes are two morph targets. */

const C = h => new THREE.Color(h);
const PETAL_STOPS = [[0, C('#8fd47f')], [0.15, C('#f6ecb4')], [0.38, C('#ffd9ea')], [0.72, C('#ffbcd9')], [1, C('#ff9ac6')]];
const LEAF_STOPS = [[0, C('#4f9f5c')], [0.5, C('#7fcf86')], [1, C('#b6ec9a')]];

function gradient(stops, u, out) {
  for (let i = 1; i < stops.length; i++) {
    if (u <= stops[i][0]) {
      const a = stops[i - 1], b = stops[i], t = (u - a[0]) / (b[0] - a[0]);
      return out.copy(a[1]).lerp(b[1], t);
    }
  }
  return out.copy(stops[stops.length - 1][1]);
}

function surface(spec, st) {
  const NU = spec.NU, NV = spec.NV, n = (NU + 1) * (NV + 1);
  const pos = new Float32Array(n * 3), uv = new Float32Array(n * 2), col = new Float32Array(n * 3);
  const A = [], R = [0], Y = [0], du = 1 / NU, tmp = new THREE.Color();
  for (let i = 0; i <= NU; i++) { const u = i * du; A[i] = st.a0 + st.curl * u * u; }
  for (let i = 0; i < NU; i++) {
    const am = (A[i] + A[i + 1]) / 2;
    R[i + 1] = R[i] + spec.L * du * Math.sin(am); Y[i + 1] = Y[i] + spec.L * du * Math.cos(am);
  }
  let k = 0;
  for (let i = 0; i <= NU; i++) {
    const u = i * du;
    const s = Math.pow(Math.max(0, Math.sin(Math.PI * Math.pow(u, spec.skew))), spec.pt);
    const w = spec.W * st.wScale * (s + spec.base * Math.max(0, 1 - u * 2.2));
    const nx = -Math.cos(A[i]), ny = Math.sin(A[i]);
    for (let j = 0; j <= NV; j++) {
      const v = -1 + 2 * j / NV, av = Math.abs(v);
      let off = (st.cup || 0) * w * v * v + (st.fold || 0) * w * av;
      off += (st.ruffle || 0) * w * Math.pow(av, 2.5) * Math.sin(u * Math.PI * 6 + (v > 0 ? 0 : 1.7));
      pos[k * 3] = R[i] + nx * off; pos[k * 3 + 1] = Y[i] + ny * off; pos[k * 3 + 2] = v * w;
      uv[k * 2] = u; uv[k * 2 + 1] = (v + 1) / 2;
      gradient(spec.stops, u, tmp);
      if (spec.kind === 'petal') {
        tmp.multiplyScalar(1 - 0.13 * Math.exp(-Math.pow(v * 3.2, 2)) + 0.07 * av);
        if (spec.inner) tmp.lerp(C('#ffffff'), 0.14);
      } else tmp.multiplyScalar(1 - 0.18 * Math.exp(-Math.pow(v * 4, 2)));
      col[k * 3] = tmp.r; col[k * 3 + 1] = tmp.g; col[k * 3 + 2] = tmp.b;
      k++;
    }
  }
  const idx = [];
  for (let i = 0; i < NU; i++) for (let j = 0; j < NV; j++) {
    const a = i * (NV + 1) + j, b = a + NV + 1;
    idx.push(a, b, a + 1, b, b + 1, a + 1);
  }
  const g = new THREE.BufferGeometry();
  g.setAttribute('position', new THREE.BufferAttribute(pos, 3));
  g.setAttribute('uv', new THREE.BufferAttribute(uv, 2));
  g.setAttribute('color', new THREE.BufferAttribute(col, 3));
  g.setIndex(idx);
  g.computeVertexNormals();
  return g;
}

function morphPair(spec, closed, open) {
  const g = surface(spec, closed), t = surface(spec, open);
  g.setAttribute('aOpenPos', t.attributes.position);
  g.setAttribute('aOpenNrm', t.attributes.normal);
  return g;
}

function buildPetalGeos() {
  const base = { NU: 26, NV: 10, skew: 0.75, pt: 0.7, base: 0.12, stops: PETAL_STOPS, kind: 'petal' };
  const outer = Object.assign({ L: 1.38, W: 0.30, inner: false }, base);
  const inner = Object.assign({ L: 1.26, W: 0.37, inner: true }, base);
  return {
    outer: morphPair(outer,
      { a0: 0.17, curl: -0.30, wScale: 0.72, cup: 0.75, ruffle: 0.02 },
      { a0: 1.00, curl: 0.88, wScale: 1.0, cup: 0.55, ruffle: 0.10 }),
    inner: morphPair(inner,
      { a0: 0.10, curl: -0.22, wScale: 0.70, cup: 0.80, ruffle: 0.02 },
      { a0: 0.80, curl: 0.98, wScale: 1.0, cup: 0.62, ruffle: 0.14 })
  };
}

function buildLeafGeo(L, W) {
  const spec = { NU: 22, NV: 8, L, W, skew: 0.62, pt: 0.8, base: 0.25, stops: LEAF_STOPS, kind: 'leaf' };
  return surface(spec, { a0: 0.35, curl: 1.15, wScale: 1, cup: 0, fold: 0.45, ruffle: 0.05 });
}

/* Anthers, filaments and the pistil: the warm glowing centre. */
function buildCenterGeo() {
  const parts = [], V3 = (x, y, z) => new THREE.Vector3(x, y, z);
  for (let k = 0; k < 6; k++) {
    const phi = k * Math.PI / 3 + Math.PI / 6, hx = Math.cos(phi), hz = Math.sin(phi);
    const pts = [V3(0, 0, 0), V3(hx * .07, .28, hz * .07), V3(hx * .22, .55, hz * .22), V3(hx * .36, .74, hz * .36)];
    const curve = new THREE.CatmullRomCurve3(pts);
    parts.push(scaleUV(new THREE.TubeGeometry(curve, 14, 0.026, 5, false), 1.6, 1));
    const tan = curve.getTangentAt(1), q = new THREE.Quaternion().setFromUnitVectors(Yaxis, tan);
    const m = new THREE.Matrix4().compose(pts[3].clone().addScaledVector(tan, 0.05), q, V3(0.055, 0.17, 0.055));
    const s = new THREE.SphereGeometry(1, 10, 8); s.applyMatrix4(m); parts.push(scaleUV(s, 3, 2));
  }
  const pc = new THREE.CatmullRomCurve3([V3(0, 0, 0), V3(0, .35, 0), V3(.05, .7, .02), V3(.09, .95, .04)]);
  parts.push(scaleUV(new THREE.TubeGeometry(pc, 16, 0.032, 5, false), 1.6, 1));
  const st = new THREE.SphereGeometry(1, 10, 8);
  st.applyMatrix4(new THREE.Matrix4().compose(V3(.1, .98, .045), new THREE.Quaternion(), V3(.075, .065, .075)));
  parts.push(scaleUV(st, 3, 2));
  return mergeGeos(parts);
}

function buildStemGeo(pts, radius) {
  const curve = new THREE.CatmullRomCurve3(pts, false, 'catmullrom', 0.5);
  const g = new THREE.TubeGeometry(curve, 56, radius, 6, false);
  return scaleUV(g, curve.getLength() / 1.9, 1);
}

function buildHandleGeo() {
  const g = new THREE.CylinderGeometry(0.52, 0.3, 1.5, 32, 1, false);
  return scaleUV(g, 3, 1);
}

/* Heart outline, evenly spaced by arc length, shrunk toward a centre. */
function heartRing(N, scale, k, centre, ph) {
  ph = ph || 0;
  const M = 900, xs = [], ys = [], cum = [0];
  for (let i = 0; i <= M; i++) {
    const t = i / M * TAU;
    xs.push(16 * Math.pow(Math.sin(t), 3) * k);
    ys.push((13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)) * k);
    if (i) cum.push(cum[i - 1] + Math.hypot(xs[i] - xs[i - 1], ys[i] - ys[i - 1]));
  }
  const total = cum[M], out = [];
  for (let n = 0; n < N; n++) {
    const target = (((n + 0.5 + ph) / N) % 1) * total;
    let i = 1; while (i < M && cum[i] < target) i++;
    const f = (target - cum[i - 1]) / (cum[i] - cum[i - 1] || 1);
    const x = lerp(xs[i - 1], xs[i], f), y = lerp(ys[i - 1], ys[i], f);
    out.push([centre[0] + (x - centre[0]) * scale, centre[1] + (y - centre[1]) * scale]);
  }
  return out;
}

</script>
<script>
'use strict';
/* ---------------------------------------------------------------
   REASONS I LOVE YOU  -  edit these lines to make them yours.
   After "Yes", each bloom the viewer taps shows one of these.
   Keep each one short (about one sentence). Add or remove freely.
   --------------------------------------------------------------- */
const REASONS = [
  'Your laugh makes any room feel warmer.',
  'You make ordinary days feel like adventures.',
  'The way you light up when you talk about what you love.',
  'You are kind to everyone, even when nobody is watching.',
  'You make me want to be a better person.',
  'You really listen when I talk.',
  'Your smile is my favourite thing to see.',
  'You are my best friend and my favourite person.',
  'You make me feel at home wherever we are.',
  'You believe in me, even when I doubt myself.',
  'You are the first person I want to tell good news.',
  'You remember the little things about me.',
  'You are braver than you realise.',
  'Silence with you is never awkward.',
  'Your hugs fix almost everything.',
  'You make me laugh until it hurts.',
  'You care so deeply about the people you love.',
  'You are beautiful inside and out.',
  'You make the hard days softer.',
  'With you, everything feels possible.',
  'You are patient with me, even when I am a mess.',
  'You turn small moments into memories.',
  'You see the best in people.',
  'Because you are simply you, and that is my favourite thing.'
];

</script>
<script>
'use strict';
/* The letter hidden in the little envelope under the handle.
   Edit the words here. Each string in `paragraphs` becomes one paragraph. */
const LETTER = {
  time: '00:00 | 01 January 2027 \u2764\uFE0F',
  paragraphs: [
    'Dear Tshego,',
    'Happy New Year, my love. \u2764\uFE0F',
    'I don\u2019t think there\u2019s a better way to begin this year than by reminding you how much you mean to me.',
    'Looking back at everything we\u2019ve been through this year, I know I haven\u2019t always been the person you deserved. I hurt you, I broke your heart, and I gave you reasons to doubt things that should have never been questioned. And despite all of that, you found it in your heart to forgive me. I don\u2019t think I\u2019ll ever be able to fully explain how much that means to me.',
    'I know forgiveness doesn\u2019t automatically erase the hurt, and I don\u2019t expect a new year to magically make everything perfect. But I want you to know that I don\u2019t take your forgiveness, your patience or your presence in my life for granted.',
    'If there\u2019s one thing I genuinely want from 2027, it\u2019s us. I want us to love each other, choose each other, understand each other and grow together. I want to give you more reasons to smile than reasons to question whether you\u2019re loved. I want to be someone whose actions make you feel as loved as my words say you are.',
    'I don\u2019t want us to carry all the sadness, misunderstandings and mistakes from the previous year into this one. I want us to make new memories, experience new things and give each other the kind of love we both deserve.',
    'I\u2019m not promising that we\u2019ll never have difficult days. I\u2019m promising that I want to face them with you, rather than against you. I want to learn from the mistakes I\u2019ve made instead of repeating them.',
    'Thank you for giving me another chance, for forgiving me and for still allowing me a place in your heart.',
    'I love you, Tshego. And if there\u2019s anything I\u2019d love more than simply having you in my life this year, it\u2019s getting to love you properly throughout it.',
    'Here\u2019s to 2027, to new beginnings, to healing, to happiness, and hopefully, to a year filled with nothing but more reasons for us to fall in love with each other.',
    'Happy New Year, Tshego. I hope this year is ours. \u2764\uFE0F'
  ]
};

</script>
<script>
'use strict';
(async function () {
  const stage = document.getElementById('stage');
  let renderer;
  try {
    renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true, powerPreference: 'high-performance' });
  } catch (e) {
    document.getElementById('loader').style.display = 'none';
    document.getElementById('fallback').style.display = 'flex';
    return;
  }
  const coarse = matchMedia('(pointer:coarse)').matches;
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, coarse ? 1.75 : 2));
  renderer.setClearColor(0x000000, 0);
  stage.appendChild(renderer.domElement);

  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(38, 1, 0.04, 200);
  const TANH = Math.tan(THREE.MathUtils.degToRad(38 / 2));
  const MIN_ZOOM = 0.05, MAX_ZOOM = 1.5;
  const uTime = { value: 0 };

  /* ---------- fonts and text textures ---------- */
  try {
    await Promise.race([
      Promise.all([document.fonts.load('700 80px "Playfair Display"'), document.fonts.load('500 40px "Playfair Display"')]),
      new Promise(r => setTimeout(r, 2500))
    ]);
  } catch (e) { /* fall back to Georgia */ }

  const aniso = Math.min(8, renderer.capabilities.getMaxAnisotropy());
  const tex = {
    petal: makeTextTexture({ w: 2048, h: 1024, rows: 5, reps: 2 }, aniso),
    leaf: makeTextTexture({ w: 2048, h: 512, rows: 3, reps: 2 }, aniso),
    stem: makeTextTexture({ w: 2048, h: 512, rows: 4, reps: 4 }, aniso),
    center: makeTextTexture({ w: 1024, h: 512, rows: 3, reps: 2, stroke: '#a0a0a0' }, aniso),
    solid: makeSolidTexture()
  };
  const mats = {
    petal: textMaterial({ map: tex.petal, vertexColors: true, emissive: 0x8a2a5c, emissiveIntensity: 0.3, roughness: 0.48, pearl: true, flip: true, open: true }, uTime),
    leaf: textMaterial({ map: tex.leaf, vertexColors: true, emissive: 0x14501f, emissiveIntensity: 0.32, roughness: 0.55, flip: true }, uTime),
    stem: textMaterial({ map: tex.stem, color: 0x86d890, emissive: 0x1d5a2a, emissiveIntensity: 0.32, roughness: 0.6 }, uTime),
    center: textMaterial({ map: tex.center, color: 0xffd27a, emissive: 0xff9a30, emissiveIntensity: 0.85, roughness: 0.4 }, uTime),
    handle: textMaterial({ map: tex.solid, color: 0xe3a08c, emissive: 0x5a2418, emissiveIntensity: 0.3, roughness: 0.35, metalness: 0.12 }, uTime)
  };

  /* ---------- lights ---------- */
  const hemi = new THREE.HemisphereLight(0xffd6ec, 0x2a1245, 0.95);
  const key = new THREE.DirectionalLight(0xffc7ae, 1.5); key.position.set(-6, 9, 12);
  const rim = new THREE.DirectionalLight(0xff7fc6, 1.2); rim.position.set(7, 3, -9);
  const glowL = new THREE.PointLight(0xffa0d8, 1.4, 40, 1.2); glowL.position.set(0, 1, 8);
  const lavL = new THREE.PointLight(0xb89cff, 0.9, 40, 1.2); lavL.position.set(-6, -3, 6);
  const back = new THREE.DirectionalLight(0xffc9b8, 1.1); back.position.set(-6, 6, -12);
  scene.add(hemi, key, rim, back, glowL, lavL);

  /* ---------- the bouquet: a puffy 3D heart shell of lilies facing outward ---------- */
  const bouquet = new THREE.Group(); scene.add(bouquet);
  const rand = rng(20260214);
  const petalGeos = buildPetalGeos();
  const centerGeo = buildCenterGeo();
  const leafGeo = buildLeafGeo(1.45, 0.25), bigLeafGeo = buildLeafGeo(2.1, 0.30);

  const K = 0.30, DY = 0.75, hc = [0, -2.5 * K], DEPTH = 3.7, S0 = 0.92;
  /* rings of lilies, from the rim (z = 0) to a cap on the front and on the back */
  const rings = [
    { s: 0.92, N: 15, ph: 0.0, delay: 1.9 },
    { s: 0.80, N: 13, ph: 0.5, delay: 1.5 },
    { s: 0.60, N: 10, ph: 0.0, delay: 1.1 },
    { s: 0.35, N: 6, ph: 0.5, delay: 0.7 },
    { s: 0.00, N: 1, ph: 0.0, delay: 0.3, cap: true }
  ];
  const pts = [];
  rings.forEach((rg, ri) => {
    const z = DEPTH * Math.sqrt(Math.max(0, 1 - (rg.s / S0) * (rg.s / S0)));
    (z < 0.01 ? [1] : [1, -1]).forEach(sg => {
      if (rg.cap) { pts.push({ x: 0, y: 0.15, z: z * sg, ring: ri, delay: rg.delay }); return; }
      heartRing(rg.N, rg.s, K, hc, rg.ph + (sg < 0 ? 0.5 : 0)).forEach(p =>
        pts.push({ x: p[0], y: p[1] + DY, z: z * sg, ring: ri, delay: rg.delay }));
    });
  });
  const nF = pts.length;

  /* petals and centres are instanced: three draw calls for every flower in the bouquet */
  const outerMesh = new THREE.InstancedMesh(petalGeos.outer, mats.petal, nF * 3);
  const innerMesh = new THREE.InstancedMesh(petalGeos.inner, mats.petal, nF * 3);
  const centerMesh = new THREE.InstancedMesh(centerGeo, mats.center, nF);
  const aOpenO = new THREE.InstancedBufferAttribute(new Float32Array(nF * 3), 1);
  const aOpenI = new THREE.InstancedBufferAttribute(new Float32Array(nF * 3), 1);
  petalGeos.outer.setAttribute('aOpen', aOpenO); petalGeos.inner.setAttribute('aOpen', aOpenI);
  [aOpenO, aOpenI].forEach(a => a.setUsage(THREE.DynamicDrawUsage));
  [outerMesh, innerMesh, centerMesh].forEach(m => { m.instanceMatrix.setUsage(THREE.DynamicDrawUsage); m.frustumCulled = false; bouquet.add(m); });

  const G = new THREE.Vector3(0, -5.05, 0);
  const flowers = [], stemGeos = [], leafGeosOut = [];
  const gravity = new THREE.Vector3(0, -0.5, -0.85);
  const eul = new THREE.Euler(), qs = new THREE.Quaternion(), tq = new THREE.Quaternion();
  /* how far the snap front has to travel (0..1) before it reaches a point in space */
  function frontOf(x, y) { return Math.min(1, Math.max(0, (x * 0.9 + y * 0.35 + 8) / 16)); }
  const sc = new THREE.Vector3(), M = new THREE.Matrix4(), tm = new THREE.Matrix4(), cl = new THREE.Matrix4(), zero = new THREE.Vector3();

  function leafQuat(d) {
    const x = gravity.clone().addScaledVector(d, -gravity.dot(d)).normalize();
    const z = new THREE.Vector3().crossVectors(x, d);
    return new THREE.Quaternion().setFromRotationMatrix(new THREE.Matrix4().makeBasis(x, d, z));
  }
  function addLeaf(geo, pos, quat, scale) {
    const g = geo.clone(); g.applyMatrix4(new THREE.Matrix4().compose(pos, quat, new THREE.Vector3().setScalar(scale)));
    leafGeosOut.push(g);
  }

  pts.forEach((p, fi) => {
    const H = new THREE.Vector3(p.x, p.y, p.z);
    const n = new THREE.Vector3(p.x / 23 + (rand() - .5) * 0.08, p.y / 23 + (rand() - .5) * 0.08, p.z / 13 + (rand() - .5) * 0.08).normalize();
    const s = [0.95, 1.0, 1.04, 1.08, 1.12][p.ring] * (0.94 + rand() * 0.12);
    const q = new THREE.Quaternion().setFromUnitVectors(Yaxis, n);
    const spin = rand() * TAU, petals = [];
    for (let k = 0; k < 6; k++) {
      const inner = k % 2 === 1;
      const local = new THREE.Matrix4().compose(new THREE.Vector3(0, inner ? 0.03 : 0, 0),
        new THREE.Quaternion().setFromAxisAngle(Yaxis, spin + k * Math.PI / 3 + (rand() - .5) * 0.12),
        new THREE.Vector3().setScalar(0.94 + rand() * 0.11));
      petals.push({ local, inner, idx: fi * 3 + (k >> 1), pd: (inner ? 0.12 : 0) + rand() * 0.07, ph: rand() * TAU });
    }

    /* stem: from the flower base through the inside of the bouquet to the tied bundle */
    const jx = (rand() - .5) * 0.6, jz = (rand() - .5) * 0.6;
    const mid = H.clone().addScaledVector(n, -1.6).lerp(G, 0.5);
    const stemPts = [
      H.clone().addScaledVector(n, -0.1),
      H.clone().addScaledVector(n, -1.2),
      mid,
      new THREE.Vector3(G.x + jx, G.y + 1.1, G.z + jz),
      new THREE.Vector3(G.x + jx * 0.8, G.y - 0.2, G.z + jz * 0.8),
      new THREE.Vector3(G.x + jx * 0.6, G.y - 0.9, G.z + jz * 0.6)
    ];
    stemGeos.push(buildStemGeo(stemPts, 0.05 + rand() * 0.012));

    /* leaves peeking out around the rim */
    if (p.ring === 0) {
      const a = Math.atan2(p.y, p.x) + (rand() - .5) * 0.9;
      const d = new THREE.Vector3(Math.cos(a), Math.sin(a), (rand() - .5) * 0.7).normalize();
      addLeaf(leafGeo, H.clone().addScaledVector(n, -0.5), leafQuat(d), 0.9 + rand() * 0.2);
    }

    flowers.push({ q, spinQ: new THREE.Quaternion().setFromAxisAngle(Yaxis, spin), petals, s, n, H,
      uAx: new THREE.Vector3(1, 0, 0).applyQuaternion(q), vAx: new THREE.Vector3(0, 0, 1).applyQuaternion(q),
      ph: rand() * TAU, p: 0, dv: frontOf(H.x, H.y) * 0.82, delay: p.delay + rand() * 0.9, dur: 3.4, r: Array.from({ length: 6 }, rand) });
  });

  /* wrapped handle with big leaves fanning out of it */
  const handle = new THREE.Mesh(buildHandleGeo(), mats.handle);
  handle.position.set(0, -5.8, 0); bouquet.add(handle);
  const potRim = new THREE.Mesh(new THREE.TorusGeometry(0.54, 0.07, 12, 36), mats.handle);   /* the solid lip of the pot */
  potRim.rotation.x = Math.PI / 2; potRim.position.set(0, -5.05, 0); bouquet.add(potRim);
  [[-.85, -.1, .5], [.85, -.1, .5], [-.55, -.7, .45], [.55, -.7, .45], [-.9, .4, .1], [.9, .4, .1],
   [-.4, -.2, -.85], [.4, -.2, -.85], [-.8, -.5, -.4], [.8, -.5, -.4]].forEach((v, i) =>
    addLeaf(bigLeafGeo, new THREE.Vector3(v[0] * 0.25, -5.0, v[2] * 0.25), leafQuat(new THREE.Vector3(v[0], v[1], v[2]).normalize()), 0.85 + (i % 2) * 0.15));

  const stemMesh = new THREE.Mesh(mergeGeos(stemGeos), mats.stem); stemMesh.frustumCulled = false; bouquet.add(stemMesh);
  const leafMesh = new THREE.Mesh(mergeGeos(leafGeosOut), mats.leaf); leafMesh.frustumCulled = false; bouquet.add(leafMesh);

  /* ---------- a tiny solid envelope stuck to the underside of the pot, holding a letter ---------- */
  const envMat = textMaterial({ map: tex.solid, color: 0xfff0da, emissive: 0x6b4a3a, emissiveIntensity: 0.4, roughness: 0.6 }, uTime);
  const flapMat = textMaterial({ map: tex.solid, color: 0xf0cfb0, emissive: 0x6b4a3a, emissiveIntensity: 0.35, roughness: 0.6 }, uTime);
  const sealMat = textMaterial({ map: tex.solid, color: 0xd8284f, emissive: 0x5a0a1c, emissiveIntensity: 0.5, roughness: 0.4 }, uTime);
  const ENV_Y = -5.8 - 0.75 - 0.01;   /* pot bottom is at -6.55: the envelope sits flush against it, face down */
  const env = new THREE.Group();
  env.position.set(0, ENV_Y, 0); env.rotation.set(Math.PI / 2, 0, 0); env.scale.setScalar(0.4); bouquet.add(env);
  env.add(new THREE.Mesh(new THREE.BoxGeometry(1.1, 0.7, 0.05), envMat));
  const flapPivot = new THREE.Group(); flapPivot.position.set(0, 0.35, 0.03); env.add(flapPivot);
  const flapShape = new THREE.Shape(); flapShape.moveTo(-0.55, 0); flapShape.lineTo(0.55, 0); flapShape.lineTo(0, -0.4); flapShape.closePath();
  flapPivot.add(new THREE.Mesh(new THREE.ShapeGeometry(flapShape), flapMat));
  const seal = new THREE.Mesh(new THREE.SphereGeometry(0.085, 12, 8), sealMat);
  seal.scale.set(1, 1, 0.45); seal.position.set(0, -0.36, 0.03); flapPivot.add(seal);
  /* an invisible plate just under the envelope: only counts when nothing (like the pot) is in front of it */
  const envHit = new THREE.Mesh(new THREE.PlaneGeometry(1.25, 0.9), new THREE.MeshBasicMaterial({ visible: false, side: THREE.DoubleSide }));
  envHit.position.z = 0.1; env.add(envHit);
  let envOpenT = 0, envTarget = 0;


  /* ---------- sparkles ---------- */
  const pVert = `
    attribute float aSize; attribute float aPhase; attribute float aSpeed; attribute vec3 aColor;
    uniform float uTime; uniform float uScale; uniform float uDim; varying vec3 vC; varying float vA; varying float vSp; varying float vDimK;
    void main(){
      vec3 p = position;
      if (aSpeed > 0.0) { p.y = mod(p.y + uTime * aSpeed + 11.0, 22.0) - 11.0; p.x += sin(uTime * 0.3 + aPhase * 20.0) * 0.4; }
      vec4 mv = modelViewMatrix * vec4(p, 1.0);
      gl_Position = projectionMatrix * mv;
      float tw = 0.55 + 0.45 * sin(uTime * 2.0 + aPhase * 6.2831);
      gl_PointSize = max(1.0, aSize * uScale * (0.65 + 0.35 * tw) / -mv.z);
      vDimK = aSpeed > 0.0 ? uDim : 1.0; vC = aColor; vA = tw; vSp = aSpeed < -0.5 ? 0.0 : step(0.55, fract(aPhase * 7.0));
    }`;
  const pFrag = `
    varying vec3 vC; varying float vA; varying float vSp; varying float vDimK;
    void main(){
      vec2 q = gl_PointCoord - 0.5; float d = length(q);
      float core = smoothstep(0.5, 0.0, d); core *= core;
      float s1 = exp(-abs(q.x) * 26.0) * exp(-abs(q.y) * 3.2);
      float s2 = exp(-abs(q.y) * 26.0) * exp(-abs(q.x) * 3.2);
      float a = core + vSp * 0.9 * (s1 + s2);
      gl_FragColor = vec4(vC * a, a * (0.45 + 0.55 * vA)) * vDimK;
    }`;
  const pMat = new THREE.ShaderMaterial({
    uniforms: { uTime, uScale: { value: 800 }, uDim: { value: 1 } }, vertexShader: pVert, fragmentShader: pFrag,
    transparent: true, depthWrite: false, blending: THREE.AdditiveBlending
  });
  function points(n, fn) {
    const P = new Float32Array(n * 3), S = new Float32Array(n), Ph = new Float32Array(n), Sp = new Float32Array(n), Co = new Float32Array(n * 3);
    for (let i = 0; i < n; i++) fn(i, P, S, Ph, Sp, Co);
    const g = new THREE.BufferGeometry();
    g.setAttribute('position', new THREE.BufferAttribute(P, 3));
    g.setAttribute('aSize', new THREE.BufferAttribute(S, 1));
    g.setAttribute('aPhase', new THREE.BufferAttribute(Ph, 1));
    g.setAttribute('aSpeed', new THREE.BufferAttribute(Sp, 1));
    g.setAttribute('aColor', new THREE.BufferAttribute(Co, 3));
    const o = new THREE.Points(g, pMat); o.frustumCulled = false; return o;
  }
  const palette = [[1, .72, .86], [.82, .72, 1], [1, .85, .6], [1, .8, .9]];
  const dust = points(coarse ? 140 : 260, (i, P, S, Ph, Sp, Co) => {
    P[i * 3] = (rand() - .5) * 34; P[i * 3 + 1] = (rand() - .5) * 22; P[i * 3 + 2] = -10 + rand() * 18;
    S[i] = 0.08 + rand() * 0.24; Ph[i] = rand(); Sp[i] = 0.12 + rand() * 0.35;
    const c = palette[i % 4]; Co[i * 3] = c[0]; Co[i * 3 + 1] = c[1]; Co[i * 3 + 2] = c[2];
  });
  scene.add(dust);

  const PER = 7;  /* 1 warm glow + 6 orbiting sparks per flower */
  const fp = points(flowers.length * PER, (i, P, S, Ph, Sp, Co) => {
    const j = i % PER; Ph[i] = rand(); Sp[i] = 0;
    const c = j === 0 ? [1, .62, .3] : (j % 2 ? [1, .86, .55] : [1, .72, .88]);
    const k = j === 0 ? 0.55 : 1; Co[i * 3] = c[0] * k; Co[i * 3 + 1] = c[1] * k; Co[i * 3 + 2] = c[2] * k;
  });
  bouquet.add(fp);
  const fpPos = fp.geometry.attributes.position, fpSize = fp.geometry.attributes.aSize;
  const tmpV = new THREE.Vector3();

  /* ---------- framing ---------- */
  let baseDist = 22, lookY = -2.5, zoom = 1, zoomT = 1, panX = 0, panY = 0;
  let anchor = { x: 0, y: 0 };  /* screen point (-1..1) that zoom keeps fixed */
  const msgEl = document.getElementById('msg');
  function fit() {
    const w = window.innerWidth, h = window.innerHeight;
    renderer.setSize(w, h);
    camera.aspect = w / h;
    const off = Math.min(0.5, (msgEl.offsetHeight + 14) / h);
    const Hvis = Math.max(12.5 / (1 - off), 12.4 / camera.aspect);
    baseDist = (Hvis / 2) / Math.tan(THREE.MathUtils.degToRad(camera.fov / 2));
    lookY = -0.8 - off / 2 * Hvis;
    camera.updateProjectionMatrix();
    pMat.uniforms.uScale.value = h * renderer.getPixelRatio() / (2 * Math.tan(THREE.MathUtils.degToRad(camera.fov / 2)));
  }
  window.addEventListener('resize', fit); fit();
  if (window.ResizeObserver) new ResizeObserver(fit).observe(msgEl);

  /* ---------- interaction: drag / pinch / wheel ---------- */
  let rotY = 0, rotX = 0, velY = 0, dragging = false, panning = false, lastX = 0, lastY = 0;
  let pinch0 = 0, zoom0 = 1, midX = 0, midY = 0, resetting = false;
  const ptrs = new Map(), el = renderer.domElement;
  const used = () => {};
  const pts2 = () => [...ptrs.values()];
  const pdist = () => { const a = pts2(); return Math.hypot(a[0].x - a[1].x, a[0].y - a[1].y) || 1; };
  const setAnchor = (cx, cy) => { anchor = { x: cx / window.innerWidth * 2 - 1, y: -(cy / window.innerHeight * 2 - 1) }; };
  const panBy = (dx, dy) => {   /* drag content with the pointer */
    const wpp = 2 * baseDist * zoom * TANH / window.innerHeight;
    panX = clamp(panX - dx * wpp, -9, 9); panY = clamp(panY + dy * wpp, -10, 10);
  };
  el.addEventListener('contextmenu', e => e.preventDefault());
  el.addEventListener('pointerdown', e => {
    el.setPointerCapture(e.pointerId); ptrs.set(e.pointerId, { x: e.clientX, y: e.clientY });
    resetting = false;
    if (ptrs.size === 1) {
      panning = e.button === 2 || e.button === 1 || e.shiftKey; dragging = !panning;
      lastX = e.clientX; lastY = e.clientY; velY = 0;
    } else if (ptrs.size === 2) {
      dragging = false; panning = false; pinch0 = pdist(); zoom0 = zoomT;
      const a = pts2(); midX = (a[0].x + a[1].x) / 2; midY = (a[0].y + a[1].y) / 2;
    }
    used();
  });
  el.addEventListener('pointermove', e => {
    if (!ptrs.has(e.pointerId)) return;
    ptrs.set(e.pointerId, { x: e.clientX, y: e.clientY });
    if (ptrs.size === 2) {
      const a = pts2(), mx = (a[0].x + a[1].x) / 2, my = (a[0].y + a[1].y) / 2;
      panBy(mx - midX, my - midY); midX = mx; midY = my;
      setAnchor(mx, my); zoomT = clamp(zoom0 * pinch0 / pdist(), MIN_ZOOM, MAX_ZOOM);
    } else if (panning) {
      panBy(e.clientX - lastX, e.clientY - lastY); lastX = e.clientX; lastY = e.clientY;
    } else if (dragging) {
      const dx = e.clientX - lastX, dy = e.clientY - lastY; lastX = e.clientX; lastY = e.clientY;
      rotY += dx * 0.0085; velY = dx * 0.0085; rotX = clamp(rotX + dy * 0.006, -1.3, 1.3);
    }
  });
  const up = e => {
    ptrs.delete(e.pointerId);
    if (ptrs.size === 1) { const r = pts2()[0]; dragging = true; panning = false; lastX = r.x; lastY = r.y; velY = 0; }
    else if (ptrs.size === 0) { dragging = false; panning = false; }
  };
  el.addEventListener('pointerup', up); el.addEventListener('pointercancel', up);
  el.addEventListener('wheel', e => {
    e.preventDefault(); setAnchor(e.clientX, e.clientY);
    zoomT = clamp(zoomT * Math.exp(e.deltaY * 0.0015), MIN_ZOOM, MAX_ZOOM); used();
  }, { passive: false });
  el.addEventListener('dblclick', () => {
    resetting = true; rotY = ((rotY + Math.PI) % TAU + TAU) % TAU - Math.PI; zoomT = 1; anchor = { x: 0, y: 0 };
  });

  const replayBtn = document.getElementById('replay');
  let bloomStart = 1e9;   /* the lilies stay closed buds until she says yes */
  replayBtn.addEventListener('click', () => reset());

  /* ---------- fireworks (far behind the bouquet) ---------- */
  const FW_MAX = coarse ? 1100 : 1800;
  const fw = points(FW_MAX, () => {});
  const fwA = fw.geometry.attributes, fwP = fwA.position.array, fwS = fwA.aSize.array, fwC = fwA.aColor.array, fwPh = fwA.aPhase.array;
  const fwV = new Float32Array(FW_MAX * 3), fwL = new Float32Array(FW_MAX), fwM = new Float32Array(FW_MAX),
        fwB = new Float32Array(FW_MAX * 3), fwSz = new Float32Array(FW_MAX), fwG = new Float32Array(FW_MAX).fill(1);
  for (let i = 0; i < FW_MAX; i++) fwPh[i] = rand();
  let fwCursor = 0, fwAny = false, flash = 0;
  scene.add(fw);
  const rockets = [];
  const fwColors = [[1, .45, .72], [1, .82, .42], [.82, .62, 1], [1, 1, .92], [1, .52, .46], [.55, .92, 1]];

  function spawn(x, y, z, vx, vy, vz, life, c, size, grav) {
    const i = fwCursor; fwCursor = (fwCursor + 1) % FW_MAX;
    fwP[i * 3] = x; fwP[i * 3 + 1] = y; fwP[i * 3 + 2] = z;
    fwV[i * 3] = vx; fwV[i * 3 + 1] = vy; fwV[i * 3 + 2] = vz;
    fwL[i] = fwM[i] = life; fwSz[i] = size; fwG[i] = grav == null ? 1 : grav;
    fwB[i * 3] = c[0]; fwB[i * 3 + 1] = c[1]; fwB[i * 3 + 2] = c[2];
    fwAny = true;
  }

  /* a firework shaped like the heart-eyes emoji: round face, two heart eyes, a big smile */
  const emojiPts = (() => {
    const pts = [], face = [1, .82, .25], love = [1, .22, .48], mouth = [1, .42, .3];
    for (let i = 0; i < 64; i++) { const a = i / 64 * TAU; pts.push([Math.cos(a), Math.sin(a), face]); }
    [-1, 1].forEach(sx => {
      for (let i = 0; i < 20; i++) {
        const t = i / 20 * TAU, hx = Math.pow(Math.sin(t), 3), hy = (13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)) / 16;
        pts.push([sx * 0.4 + hx * 0.27, 0.27 + hy * 0.27, love]);
      }
      for (let i = 0; i < 6; i++) { const t = i / 6 * TAU, r = 0.1 * Math.random(); pts.push([sx * 0.4 + Math.cos(t) * r, 0.25 + Math.sin(t) * r, love]); }
    });
    for (let i = 0; i <= 30; i++) { const a = Math.PI + i / 30 * Math.PI; pts.push([Math.cos(a) * 0.52, -0.12 + Math.sin(a) * 0.5, mouth]); }
    for (let i = 0; i <= 12; i++) pts.push([-0.52 + i / 12 * 1.04, -0.12, mouth]);
    return pts;
  })();
  function explodeEmoji(x, y, z) {
    const sp = 4.4;
    emojiPts.forEach(p => spawn(x, y, z, p[0] * sp, p[1] * sp, (rand() - .5) * 0.2, 2.6 + rand() * 0.4, p[2], 0.34 + rand() * 0.08, 0.2));
    flash = 1.3;
  }

  /* a firework that writes "I love you" across the sky */
  const wordPts = (() => {
    const c = document.createElement('canvas'); c.width = 720; c.height = 170;
    const g = c.getContext('2d');
    g.font = '700 128px "Playfair Display", Georgia, serif'; g.textAlign = 'center'; g.textBaseline = 'middle';
    g.fillStyle = '#fff'; g.fillText('I love you', 360, 88);
    const d = g.getImageData(0, 0, 720, 170).data, out = [];
    for (let y = 0; y < 170; y += 6) for (let x = 0; x < 720; x += 6) if (d[(y * 720 + x) * 4 + 3] > 128) out.push([(x - 360) / 360, -(y - 88) / 360]);
    return out;
  })();
  function explodeWords(x, y, z) {
    const halfW = (baseDist * zoom + 10) * TANH * camera.aspect;
    const sp = Math.min(5.6, halfW * 0.8) * 1.35;
    const stops = [[1, .55, .8], [1, .86, .5], [.8, .66, 1]];
    wordPts.forEach(p => {
      const u = (p[0] + 1) / 2 * 2, i = Math.min(1, Math.floor(u)), f = u - i, a = stops[i], b = stops[i + 1];
      spawn(x, y, z, p[0] * sp, p[1] * sp, (rand() - .5) * 0.2, 3.0 + rand() * 0.4,
        [a[0] + (b[0] - a[0]) * f, a[1] + (b[1] - a[1]) * f, a[2] + (b[2] - a[2]) * f], 0.3 + rand() * 0.06, 0.15);
    });
    flash = 1.3;
  }
  function explode(x, y, z) {
    const c = fwColors[(rand() * fwColors.length) | 0], c2 = fwColors[(rand() * fwColors.length) | 0];
    const n = coarse ? 60 : 95, heart = rand() < 0.3, sp = 3 + rand() * 2.2;
    for (let i = 0; i < n; i++) {
      let vx, vy, vz;
      if (heart) {   /* a heart-shaped burst, facing the viewer */
        const t = i / n * TAU, hx = Math.pow(Math.sin(t), 3), hy = (13 * Math.cos(t) - 5 * Math.cos(2 * t) - 2 * Math.cos(3 * t) - Math.cos(4 * t)) / 16;
        vx = hx * sp * 1.25; vy = hy * sp * 1.25; vz = (rand() - .5) * 0.4;
      } else {
        const u = rand() * 2 - 1, a = rand() * TAU, r = Math.sqrt(1 - u * u), s2 = sp * (0.55 + rand() * 0.6);
        vx = r * Math.cos(a) * s2; vy = u * s2; vz = r * Math.sin(a) * s2;
      }
      spawn(x, y, z, vx, vy, vz, 1.5 + rand() * 1.1, i % 3 ? c : c2, 0.22 + rand() * 0.26);
    }
    flash = 1;
  }
  let launchCount = 0;
  function launch() {
    const halfW = (baseDist * zoom + 11) * TANH * camera.aspect * 0.8;
    const kind = launchCount++ % 6;
    if (kind === 5) { rockets.push({ x: 0, y: -9, z: -10, vy: 17, ty: 7.0, words: true }); return; }
    if (kind === 2) {   /* the heart-eyes emoji, off to one side */
      const side = rand() < 0.5 ? -1 : 1;
      rockets.push({ x: side * Math.min(halfW * 0.6, 6.5), y: -9, z: -10, vy: 16, ty: 3 + rand() * 2.5, emoji: true });
      return;
    }
    const x = (rand() * 2 - 1) * Math.min(11, halfW), z = -8 - rand() * 6;
    rockets.push({ x, y: -9, z, vy: 15 + rand() * 4, ty: 1 + rand() * 7.5 });
  }
  function updateFireworks(dt) {
    for (let k = rockets.length - 1; k >= 0; k--) {
      const r = rockets[k]; r.y += r.vy * dt;
      spawn(r.x + (rand() - .5) * 0.1, r.y, r.z, (rand() - .5) * 0.6, -1 - rand(), 0, 0.5, [1, .8, .55], 0.14);
      if (r.y >= r.ty) { (r.words ? explodeWords : r.emoji ? explodeEmoji : explode)(r.x, r.y, r.z); rockets.splice(k, 1); }
    }
    if (!fwAny) return;
    let any = false; const drag = Math.pow(0.5, dt * 1.6);
    for (let i = 0; i < FW_MAX; i++) {
      if (fwL[i] <= 0) { fwS[i] = 0; continue; }
      any = true; fwL[i] -= dt;
      fwV[i * 3] *= drag; fwV[i * 3 + 1] = fwV[i * 3 + 1] * drag - 2.6 * fwG[i] * dt; fwV[i * 3 + 2] *= drag;
      fwP[i * 3] += fwV[i * 3] * dt; fwP[i * 3 + 1] += fwV[i * 3 + 1] * dt; fwP[i * 3 + 2] += fwV[i * 3 + 2] * dt;
      const f = Math.max(0, fwL[i] / fwM[i]);
      fwS[i] = fwSz[i] * (0.4 + 0.6 * Math.min(1, f * 2.5));
      const k2 = f * f * 1.3; fwC[i * 3] = fwB[i * 3] * k2; fwC[i * 3 + 1] = fwB[i * 3 + 1] * k2; fwC[i * 3 + 2] = fwB[i * 3 + 2] * k2;
    }
    fwAny = any;
    fwA.position.needsUpdate = fwA.aSize.needsUpdate = fwA.aColor.needsUpdate = true;
  }
  function clearFireworks() { fwL.fill(0); fwS.fill(0); rockets.length = 0; fwAny = true; flash = 0; }

  /* ---------- the snap: the bouquet turns to ash and blows away ---------- */
  const ASH_MAX = coarse ? 2400 : 4600, DUST_DELAY = 1.0, DUST_DUR = 7.0;  /* starts 1 s after the click, takes 7 s */
  const ash = points(ASH_MAX, (i, P, S, Ph, Sp) => { Ph[i] = rand(); Sp[i] = -1; });   /* aSpeed -1: plain flakes, no sparkle */
  scene.add(ash);
  const asA = ash.geometry.attributes, asP = asA.position.array, asS = asA.aSize.array, asC = asA.aColor.array;
  const asV = new Float32Array(ASH_MAX * 3), asL = new Float32Array(ASH_MAX), asM = new Float32Array(ASH_MAX),
        asB = new Float32Array(ASH_MAX * 3), asSz = new Float32Array(ASH_MAX);
  let ashCursor = 0, ashAny = false, sources = [], srcIdx = 0;
  const GREY = [0.62, 0.6, 0.58];

  /* sample points on every part of the bouquet; each one turns into a flake when the front reaches it */
  function collectSources() {
    sources = []; srcIdx = 0;
    const keep = coarse ? 0.45 : 1, v3 = new THREE.Vector3(), m4 = new THREE.Matrix4();
    bouquet.updateMatrixWorld(true);
    const add = (x, y, z, col, petal) => {
      if (rand() > keep) return;
      sources.push({ x, y, z, col, petal, v: frontOf(x, y) * 0.82 + rand() * 0.18 });
    };
    const fromGeo = (geo, posArr, count, mat, fixedCol, colArr, petal) => {
      const n = posArr.length / 3;
      for (let k = 0; k < count; k++) {
        const i = (rand() * n) | 0; v3.set(posArr[i * 3], posArr[i * 3 + 1], posArr[i * 3 + 2]).applyMatrix4(mat);
        const c = fixedCol || [colArr[i * 3] ** 0.45, colArr[i * 3 + 1] ** 0.45, colArr[i * 3 + 2] ** 0.45];
        add(v3.x, v3.y, v3.z, c, petal);
      }
    };
    flowers.forEach(f => {
      f.petals.forEach(q => {
        const mesh = q.inner ? innerMesh : outerMesh, geo = q.inner ? petalGeos.inner : petalGeos.outer;
        const open = (q.inner ? aOpenI : aOpenO).getX(q.idx) > 0.5;
        mesh.getMatrixAt(q.idx, m4); m4.premultiply(bouquet.matrixWorld);
        fromGeo(geo, (open ? geo.attributes.aOpenPos : geo.attributes.position).array, 14, m4, null, geo.attributes.color.array, true);
      });
    });
    for (let i = 0; i < nF; i++) { centerMesh.getMatrixAt(i, m4); m4.premultiply(bouquet.matrixWorld); fromGeo(null, centerGeo.attributes.position.array, 6, m4, [1, .8, .45]); }
    const wm = bouquet.matrixWorld;
    fromGeo(null, stemMesh.geometry.attributes.position.array, 1500, wm, [.5, .8, .5]);
    fromGeo(null, leafMesh.geometry.attributes.position.array, 800, wm, null, leafMesh.geometry.attributes.color.array);
    m4.copy(handle.matrix).premultiply(wm);
    fromGeo(null, handle.geometry.attributes.position.array, 260, m4, [.95, .7, .6]);
    m4.copy(potRim.matrix).premultiply(wm);
    fromGeo(null, potRim.geometry.attributes.position.array, 60, m4, [.95, .7, .6]);
    sources.sort((a, b) => a.v - b.v);
  }
  function putAsh(x, y, z, col) {
    const i = ashCursor; ashCursor = (ashCursor + 1) % ASH_MAX;
    const k = 0.5 + rand();
    asP[i * 3] = x + (rand() - .5) * 0.12; asP[i * 3 + 1] = y + (rand() - .5) * 0.12; asP[i * 3 + 2] = z + (rand() - .5) * 0.12;
    asV[i * 3] = 1.5 * k + (rand() - .5) * 0.8; asV[i * 3 + 1] = 0.6 * k + (rand() - .5) * 0.9; asV[i * 3 + 2] = (rand() - .5) * 1.0;
    asL[i] = asM[i] = 1.8 + rand() * 1.4; asSz[i] = 0.16 + rand() * 0.24;
    for (let c = 0; c < 3; c++) asB[i * 3 + c] = (col[c] * 0.45 + GREY[c] * 0.55) * 0.62;
    ashAny = true;
  }
  function emitDust(P) {
    while (srcIdx < sources.length && sources[srcIdx].v <= P) {
      const s = sources[srcIdx++];
      putAsh(s.x, s.y, s.z, s.col);
      if (s.petal && rand() < 0.012) spawnScrap(s.x, s.y, s.z);   /* now and then a whole piece peels off instead */
    }
  }
  function updateAsh(dt, t) {
    if (!ashAny) return;
    let any = false; const drag = Math.pow(0.55, dt);
    for (let i = 0; i < ASH_MAX; i++) {
      if (asL[i] <= 0) { asS[i] = 0; continue; }
      any = true; asL[i] -= dt;
      asV[i * 3] = asV[i * 3] * drag + 1.8 * dt;                                   /* the wind that takes them */
      asV[i * 3 + 1] = asV[i * 3 + 1] * drag + (0.5 + Math.sin(t * 2.3 + i * 0.37) * 0.9) * dt;
      asV[i * 3 + 2] = asV[i * 3 + 2] * drag + Math.sin(t * 1.7 + i) * 0.35 * dt;
      asP[i * 3] += asV[i * 3] * dt; asP[i * 3 + 1] += asV[i * 3 + 1] * dt; asP[i * 3 + 2] += asV[i * 3 + 2] * dt;
      const f = Math.max(0, asL[i] / asM[i]), k = Math.min(1, f * 2.2);
      asS[i] = asSz[i] * (0.6 + 0.4 * f);
      asC[i * 3] = asB[i * 3] * k; asC[i * 3 + 1] = asB[i * 3 + 1] * k; asC[i * 3 + 2] = asB[i * 3 + 2] * k;
    }
    ashAny = any; asA.position.needsUpdate = asA.aSize.needsUpdate = asA.aColor.needsUpdate = true;
  }
  function clearAsh() { asL.fill(0); asS.fill(0); sources = []; srcIdx = 0; ashAny = true; }

  /* ---------- pieces that detach: scraps of petal peel away, tumble in the wind, then turn to ash ---------- */
  const SCRAP_MAX = coarse ? 40 : 90;
  const scrapGeo = surface({ NU: 8, NV: 4, L: 0.6, W: 0.17, skew: 0.75, pt: 0.7, base: 0.14, stops: PETAL_STOPS, kind: 'petal', inner: false },
    { a0: 0.5, curl: 0.9, wScale: 1, cup: 0.45, ruffle: 0.05 });
  const scrapMat = textMaterial({ map: tex.petal, vertexColors: true, emissive: 0x8a2a5c, emissiveIntensity: 0.3, roughness: 0.5, flip: true, noDust: true }, uTime);
  const scrapMesh = new THREE.InstancedMesh(scrapGeo, scrapMat, SCRAP_MAX);
  scrapMesh.instanceMatrix.setUsage(THREE.DynamicDrawUsage); scrapMesh.frustumCulled = false; scene.add(scrapMesh);
  const scraps = [], sM = new THREE.Matrix4(), sQ = new THREE.Quaternion(), sE = new THREE.Euler(), sP = new THREE.Vector3(), sS = new THREE.Vector3(), sCol = new THREE.Color();
  for (let i = 0; i < SCRAP_MAX; i++) {
    scraps.push({ on: false, pos: new THREE.Vector3(), vel: new THREE.Vector3(), rot: new THREE.Vector3(), rate: new THREE.Vector3(), life: 0, max: 1, s0: 1 });
    sM.makeScale(0, 0, 0); scrapMesh.setMatrixAt(i, sM); scrapMesh.setColorAt(i, sCol.setRGB(1, 1, 1));
  }
  let scrapCursor = 0;
  function spawnScrap(x, y, z) {
    for (let k = 0; k < SCRAP_MAX; k++) {
      const i = (scrapCursor + k) % SCRAP_MAX, c = scraps[i];
      if (c.on) continue;
      scrapCursor = (i + 1) % SCRAP_MAX; c.on = true;
      c.pos.set(x, y, z); c.vel.set(0.8 + rand() * 1.6, 0.3 + rand() * 1.0, (rand() - .5) * 0.9);
      c.rot.set(rand() * TAU, rand() * TAU, rand() * TAU); c.rate.set((rand() - .5) * 7, (rand() - .5) * 7, (rand() - .5) * 7);
      c.life = c.max = 2.2 + rand() * 1.3; c.s0 = 1.0 + rand() * 0.9;
      return;
    }
  }
  function updateScraps(dt) {
    let touched = false;
    for (let i = 0; i < SCRAP_MAX; i++) {
      const c = scraps[i]; if (!c.on) continue;
      touched = true; c.life -= dt;
      if (c.life <= 0) {
        c.on = false; sM.makeScale(0, 0, 0); scrapMesh.setMatrixAt(i, sM);
        for (let k = 0; k < 7; k++) putAsh(c.pos.x, c.pos.y, c.pos.z, [1, .7, .85]);   /* the piece itself crumbles to ash */
        continue;
      }
      const f = c.life / c.max;
      c.vel.x = c.vel.x * Math.pow(0.6, dt) + 1.6 * dt; c.vel.y = c.vel.y * Math.pow(0.6, dt) + 0.5 * dt - 0.25 * dt;
      c.pos.addScaledVector(c.vel, dt); c.rot.addScaledVector(c.rate, dt);
      sE.set(c.rot.x, c.rot.y, c.rot.z); sQ.setFromEuler(sE);
      sS.setScalar(c.s0 * Math.min(1, f / 0.3));
      sM.compose(c.pos, sQ, sS); scrapMesh.setMatrixAt(i, sM);
      const g = 0.5 + 0.5 * Math.min(1, f * 1.6);   /* fades from petal pink to grey as it turns to ash */
      scrapMesh.setColorAt(i, sCol.setRGB(g, g * 0.96, g * 0.94));
    }
    if (touched) { scrapMesh.instanceMatrix.needsUpdate = true; scrapMesh.instanceColor.needsUpdate = true; }
  }
  function clearScraps() { scraps.forEach((c, i) => { c.on = false; sM.makeScale(0, 0, 0); scrapMesh.setMatrixAt(i, sM); }); scrapMesh.instanceMatrix.needsUpdate = true; }

  /* ---------- the final empty moment: the glow fades and one last petal falls through the dark ---------- */
  const darkEl = document.getElementById('dark');
  const lonePetal = new THREE.Mesh(scrapGeo, scrapMat);
  lonePetal.scale.setScalar(2.6); lonePetal.visible = false; lonePetal.frustumCulled = false; scene.add(lonePetal);
  const petalLight = new THREE.PointLight(0xff9fc8, 0, 11, 1.3); scene.add(petalLight);
  let endStart = -1, petalGone = false;

  /* ---------- the question: yes -> fireworks, no -> the bouquet withers away ---------- */
  const qEl = document.getElementById('q'), choices = document.getElementById('choices');
  const againWrap = document.getElementById('again-wrap'), againBtn = document.getElementById('again');
  const QUESTION = qEl.textContent;
  let dustPending = false, state = 'ask', dustStart = -1, yesStart = -1, fwNext = 0, timers = [];
  const later = (fn, ms) => timers.push(setTimeout(fn, ms));
  function reset() {
    timers.forEach(clearTimeout); timers = [];
    state = 'ask'; dustStart = -1; dustPending = false; endStart = -1; petalGone = false; lonePetal.visible = false; petalLight.intensity = 0; darkEl.classList.remove('on'); clearScraps(); yesStart = -1; uDust.value = 0; clearAsh();
    hideReason(); found.clear(); clearFireworks(); qEl.textContent = QUESTION;
    choices.classList.remove('hide'); againWrap.classList.remove('show');
    bloomStart = 1e9;
  }
  document.getElementById('yes').addEventListener('click', () => {
    if (state !== 'ask') return;
    state = 'yes'; launchCount = 0; yesStart = clock.getElapsedTime(); fwNext = yesStart; bloomStart = yesStart + 0.3;
    choices.classList.add('hide'); qEl.textContent = 'You made my heart bloom';
    for (let k = 0; k < 4; k++) later(() => { if (state === 'yes') launch(); }, k * 260);
    againBtn.textContent = 'Play again'; later(() => againWrap.classList.add('show'), 7000);
  });
  document.getElementById('no').addEventListener('click', () => {
    if (state !== 'ask') return;
    state = 'no'; dustStart = clock.getElapsedTime() + DUST_DELAY; dustPending = true; choices.classList.add('hide');
    againBtn.textContent = 'Bring the flowers back';
    const endAt = DUST_DELAY + DUST_DUR + 1.5;   /* the bouquet is gone: let the glow die, one petal falls, then words */
    later(() => { endStart = clock.getElapsedTime(); darkEl.classList.add('on'); }, endAt * 1000);
    later(() => { qEl.textContent = 'Oh. Then I will let the flowers go.'; }, (endAt + 8.5) * 1000);
    later(() => againWrap.classList.add('show'), (endAt + 11) * 1000);
  });
  againBtn.addEventListener('click', reset);

  /* ---------- reasons I love you: tap a bloom to read one ---------- */
  const reasonEl = document.getElementById('reason');
  const rN = reasonEl.querySelector('.rn'), rT = reasonEl.querySelector('.rt'), rC = reasonEl.querySelector('.rc');
  const order = REASONS.map((_, i) => i);
  for (let i = order.length - 1; i > 0; i--) { const j = (rand() * (i + 1)) | 0; [order[i], order[j]] = [order[j], order[i]]; }
  flowers.forEach((f, i) => { f.reason = order[i % order.length]; f.pulse = 0; });
  const found = new Set(); let reasonTimer = 0;
  function hideReason() { clearTimeout(reasonTimer); reasonEl.classList.remove('show'); }
  function showReason(f, sx, sy) {
    const idx = f.reason; found.add(idx);
    rN.textContent = 'Reason ' + (idx + 1); rT.textContent = REASONS[idx];
    rC.textContent = found.size >= REASONS.length ? 'You found them all... and there are a thousand more.' : found.size + ' of ' + REASONS.length + ' found';
    reasonEl.classList.add('show');
    const cw = reasonEl.offsetWidth, ch = reasonEl.offsetHeight, w = window.innerWidth, h = window.innerHeight;
    const x = clamp(sx, cw / 2 + 10, w - cw / 2 - 10);
    let y = sy - 36; if (y - ch < 12) y = Math.min(sy + 60 + ch, h - 10);
    reasonEl.style.left = x + 'px'; reasonEl.style.top = y + 'px';
    f.pulse = 1;
    const wp = f.H.clone().addScaledVector(f.n, 0.6 * f.s); bouquet.localToWorld(wp);
    const nw = f.n.clone().applyQuaternion(bouquet.quaternion);
    for (let i = 0; i < 24; i++) {
      const u = rand() * 2 - 1, a = rand() * TAU, r = Math.sqrt(1 - u * u);
      spawn(wp.x, wp.y, wp.z, r * Math.cos(a) * 1.8 + nw.x * 1.6, u * 1.8 + nw.y * 1.6, r * Math.sin(a) * 1.8 + nw.z * 1.6,
        0.8 + rand() * 0.5, i % 2 ? [1, .85, .55] : [1, .7, .88], 0.14 + rand() * 0.1);
    }
    clearTimeout(reasonTimer); reasonTimer = setTimeout(hideReason, 6500);
  }
  function pickFlower(px, py) {
    const w = window.innerWidth, h = window.innerHeight, focal = h / (2 * TANH), v = new THREE.Vector3();
    camera.updateMatrixWorld(); bouquet.updateMatrixWorld();
    let best = null, bd = 1e9;
    for (const f of flowers) {
      if (f.p < 0.7) continue;
      v.copy(f.H).addScaledVector(f.n, 0.5 * f.s); bouquet.localToWorld(v); v.applyMatrix4(camera.matrixWorldInverse);
      const depth = -v.z; if (depth < 0.05) continue;
      const sx = w / 2 + v.x / depth * focal, sy = h / 2 - v.y / depth * focal, r = Math.max(16, 1.1 * f.s * focal / depth);
      if (Math.hypot(px - sx, py - sy) < r && depth < bd) { bd = depth; best = { f, sx, sy }; }
    }
    if (best) showReason(best.f, best.sx, best.sy); else hideReason();
  }
  /* ---------- the envelope: found by looking, opened by clicking ---------- */
  const letterEl = document.getElementById('letter'), ltTime = letterEl.querySelector('.lt-time'), ltBody = letterEl.querySelector('.lt-body');
  ltTime.textContent = LETTER.time;
  LETTER.paragraphs.forEach(t => { const p = document.createElement('p'); p.textContent = t; ltBody.appendChild(p); });
  let letterOpen = false, letterTimer = 0;
  const ray = new THREE.Raycaster(), ndc = new THREE.Vector2();
  function overEnvelope(cx, cy) {
    if (letterOpen || uDust.value > 0.5) return false;
    ndc.set(cx / window.innerWidth * 2 - 1, -(cy / window.innerHeight * 2 - 1));
    camera.updateMatrixWorld(); bouquet.updateMatrixWorld(true);
    ray.setFromCamera(ndc, camera);
    const hits = ray.intersectObjects([envHit, handle], false);   /* the pot hides it from every side but below */
    return hits.length > 0 && hits[0].object === envHit;
  }
  function openLetter() {
    letterOpen = true; envTarget = 1;
    const wp = new THREE.Vector3(); env.getWorldPosition(wp);
    for (let i = 0; i < 26; i++) {
      const u = rand() * 2 - 1, a = rand() * TAU, r = Math.sqrt(1 - u * u);
      spawn(wp.x, wp.y + 0.2, wp.z + 0.3, r * Math.cos(a) * 1.6, u * 1.6 + 0.6, r * Math.sin(a) * 1.6, 0.9 + rand() * 0.5, i % 2 ? [1, .85, .55] : [1, .7, .88], 0.14 + rand() * 0.1, 0.3);
    }
    letterTimer = setTimeout(() => {
      letterEl.classList.add('show'); letterEl.setAttribute('aria-hidden', 'false');
      letterEl.querySelector('.paper').scrollTop = 0;
    }, 800);
  }
  function closeLetter() {
    if (!letterOpen) return;
    clearTimeout(letterTimer); letterEl.classList.remove('show'); letterEl.setAttribute('aria-hidden', 'true');
    envTarget = 0; letterOpen = false;
  }
  document.getElementById('letterClose').addEventListener('click', closeLetter);
  letterEl.addEventListener('click', e => { if (e.target === letterEl) closeLetter(); });
  window.addEventListener('keydown', e => { if (e.key === 'Escape') closeLetter(); });
  el.addEventListener('pointermove', e => { if (e.buttons === 0) el.style.cursor = overEnvelope(e.clientX, e.clientY) ? 'pointer' : ''; });

  let tapStart = null;
  el.addEventListener('pointerdown', e => {
    tapStart = (ptrs.size === 1 && e.button === 0 && !e.shiftKey) ? { x: e.clientX, y: e.clientY, t: performance.now() } : null;
  });
  el.addEventListener('pointerup', e => {
    if (!tapStart) return;
    const d = Math.hypot(e.clientX - tapStart.x, e.clientY - tapStart.y), dt = performance.now() - tapStart.t; tapStart = null;
    if (d > 8 || dt > 450) return;
    if (overEnvelope(e.clientX, e.clientY)) { openLetter(); return; }
    if (state === 'yes') pickFlower(e.clientX, e.clientY);
  });

  /* ---------- animation ---------- */
  const clock = new THREE.Clock();
  const colA = new THREE.Color(0xffd6ec), colB = new THREE.Color(0xe3d0ff), colC = new THREE.Color();
  const reduce = matchMedia('(prefers-reduced-motion:reduce)').matches;
  let prevT = 0;

  function frame() {
    requestAnimationFrame(frame);
    const t = clock.getElapsedTime(), dt = Math.min(0.05, t - prevT); prevT = t;
    uTime.value = t;
    const mo = reduce ? 0.3 : 1;

    if (!dragging) { rotY += velY; velY *= 0.94; }
    if (resetting) {
      rotY *= 0.92; rotX *= 0.92; panX *= 0.92; panY *= 0.92;
      if (Math.abs(rotY) < 0.002 && Math.abs(rotX) < 0.002 && Math.abs(panX) + Math.abs(panY) < 0.01) resetting = false;
    }
    const z0 = zoom;
    zoom += (zoomT - zoom) * Math.min(1, dt * 7);
    if (!resetting) {   /* keep the point under the cursor / fingers fixed while zooming */
      const dd = (z0 - zoom) * baseDist * TANH;
      panX = clamp(panX + anchor.x * camera.aspect * dd, -9, 9); panY = clamp(panY + anchor.y * dd, -10, 10);
    }
    bouquet.rotation.y = rotY + Math.sin(t * 0.35) * 0.17 * mo;
    bouquet.rotation.x = rotX + Math.sin(t * 0.27 + 1) * 0.045 * mo;
    bouquet.rotation.z = Math.sin(t * 0.31 + 2) * 0.02 * mo;
    bouquet.position.y = Math.sin(t * 0.8) * 0.2 * mo;
    /* "yes": bouncy pop, glowing lights, fireworks. "no": everything withers. */
    let joy = 0;
    if (state === 'yes') {
      const yt = t - yesStart; joy = clamp(1 - yt / 14, 0, 1);
      bouquet.scale.setScalar(1 + 0.07 * Math.exp(-3 * yt) * Math.sin(yt * 11));
      if (t >= fwNext) { launch(); if (rand() < 0.4) launch(); fwNext = t + (yt < 14 ? 0.3 + rand() * 0.5 : 1.1 + rand() * 1.0); }
    } else bouquet.scale.setScalar(1);
    if (flash > 0) flash = Math.max(0, flash - dt * 3);
    updateFireworks(dt);
    uDust.value = dustStart >= 0 ? clamp((t - dustStart) / DUST_DUR, 0, 1) * 1.03 : 0;
    if (dustPending && t >= dustStart) { collectSources(); dustPending = false; }   /* the snap: sample the bouquet as it is now */
    if (dustStart >= 0 && !dustPending) emitDust(uDust.value);
    updateAsh(dt, t); updateScraps(dt);
    envOpenT += (envTarget - envOpenT) * Math.min(1, dt * 5);
    flapPivot.rotation.x = envOpenT * Math.PI * 0.9; env.position.y = ENV_Y - envOpenT * 0.2;
    const et = endStart >= 0 ? t - endStart : -1, endK = et >= 0 ? smooth(et / 3) : 0;
    pMat.uniforms.uDim.value = et >= 0 ? 1 - smooth(et / 3.5) : 1;
    if (et >= 1 && !petalGone) {   /* one last petal drifts down through the dark */
      const pt = et - 1, y = 7.2 - pt * 2.0;
      lonePetal.visible = true;
      lonePetal.position.set(Math.sin(pt * 1.25) * 1.3 + pt * 0.12, y, 1.5 + Math.sin(pt * 0.7));
      lonePetal.rotation.set(pt * 1.3, pt * 0.9, Math.sin(pt * 1.6) * 0.8);
      petalLight.position.copy(lonePetal.position); petalLight.position.z += 1.6; petalLight.intensity = 1.6;
      if (y < -5) {
        for (let k = 0; k < 18; k++) putAsh(lonePetal.position.x, y, lonePetal.position.z, [1, .7, .85]);
        lonePetal.visible = false; petalLight.intensity = 0; petalGone = true;
      }
    }
    camera.position.set(panX, lookY + panY, baseDist * zoom); camera.lookAt(panX, lookY + panY, 0);

    /* lighting transitions */
    const w = 0.5 + 0.5 * Math.sin(t * 0.25);
    colC.copy(colA).lerp(colB, w * 0.6); hemi.color.copy(colC);
    key.intensity = (1.5 + 0.25 * Math.sin(t * 0.6)) * (1 - 0.45 * uDust.value);
    hemi.intensity = 0.95 * (1 - 0.4 * uDust.value) + 0.25 * flash;
    const dimK = 1 - 0.85 * endK; hemi.intensity *= dimK; key.intensity *= dimK; rim.intensity = 1.2 * dimK; back.intensity = 1.1 * dimK; lavL.intensity = 0.9 * dimK;
    glowL.position.set(Math.sin(t * 0.5) * 9, 2 + Math.cos(t * 0.4) * 3, 8);
    glowL.intensity = (1.3 + 0.5 * Math.sin(t * 0.9)) * (1 - 0.6 * uDust.value) + joy * 1.3 * (0.5 + 0.5 * Math.sin(t * 6)) + flash * 0.8;
    glowL.intensity *= dimK;
    lavL.position.set(-Math.sin(t * 0.37) * 9, -3 + Math.sin(t * 0.5) * 2, 6);

    /* blooming, swaying and sparkles */
    const bt = t - bloomStart;
    for (let fi = 0; fi < flowers.length; fi++) {
      const f = flowers[fi];
      const p = clamp((bt - f.delay) / f.dur, 0, 1), e = easeIO(p); f.p = p;
      const sa = (0.35 + 0.65 * e) * mo;
      eul.set(Math.sin(t * 0.7 + f.ph) * 0.06 * sa, 0, Math.cos(t * 0.55 + f.ph * 1.3) * 0.06 * sa);
      qs.setFromEuler(eul);
      tq.copy(f.q);
      tq.multiply(qs);
      f.pulse = Math.max(0, f.pulse - dt * 1.8);
      sc.setScalar(f.s * (0.8 + 0.2 * e) * (1 + 0.14 * f.pulse));
      M.compose(f.H, tq, sc);
      for (const q of f.petals) {
        let v = easeIO(clamp((p - q.pd) / (1 - q.pd), 0, 1));
        if (p >= 1) v += 0.035 * Math.sin(t * 0.9 + q.ph) * mo;
        tm.multiplyMatrices(M, q.local);
        if (q.inner) { innerMesh.setMatrixAt(q.idx, tm); aOpenI.setX(q.idx, v); }
        else { outerMesh.setMatrixAt(q.idx, tm); aOpenO.setX(q.idx, v); }
      }
      sc.setScalar(0.45 + 0.55 * e); cl.compose(zero, f.spinQ, sc);
      tm.multiplyMatrices(M, cl);
      centerMesh.setMatrixAt(fi, tm);

      const base = fi * PER, vis = smooth((p - 0.25) / 0.75) * (1 - smooth((uDust.value - f.dv) / 0.08));
      tmpV.copy(f.H).addScaledVector(f.n, 0.55 * f.s);
      fpPos.setXYZ(base, tmpV.x, tmpV.y, tmpV.z);
      fpSize.setX(base, 1.25 * f.s * vis * (0.85 + 0.15 * Math.sin(t * 1.7 + f.ph)));
      for (let j = 1; j < PER; j++) {
        const r = f.r[j - 1], life = (t * 0.17 * (0.6 + r) + r * 7) % 1;
        const ang = r * TAU + t * 0.6 * (j % 2 ? 1 : -1), rad = (0.12 + 0.6 * life) * f.s, h = (0.25 + 1.05 * life) * f.s;
        const ca = Math.cos(ang) * rad, sa2 = Math.sin(ang) * rad;
        fpPos.setXYZ(base + j,
          f.H.x + f.uAx.x * ca + f.vAx.x * sa2 + f.n.x * h,
          f.H.y + f.uAx.y * ca + f.vAx.y * sa2 + f.n.y * h,
          f.H.z + f.uAx.z * ca + f.vAx.z * sa2 + f.n.z * h);
        fpSize.setX(base + j, (0.13 + r * 0.1) * Math.sin(life * Math.PI) * vis);
      }
    }
    outerMesh.instanceMatrix.needsUpdate = innerMesh.instanceMatrix.needsUpdate = centerMesh.instanceMatrix.needsUpdate = true;
    aOpenO.needsUpdate = aOpenI.needsUpdate = true;
    fpPos.needsUpdate = true; fpSize.needsUpdate = true;
    renderer.render(scene, camera);
  }

  document.getElementById('loader').classList.add('off');
  replayBtn.classList.add('on');
  setTimeout(() => document.getElementById('msg').classList.add('on'), 600);
  frame();
})();

</script>
</body>
</html>
