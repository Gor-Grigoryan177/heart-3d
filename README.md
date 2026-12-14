<div align="center">

# 🫀 Heart 3D — Interactive Anatomical Heart

**A beating, wet, glowing anatomical human heart rendered in real time in your browser.**
One HTML file. No build step. No 3D model files: the whole anatomy is generated procedurally.

[**▶ Live demo**](https://gor-grigoryan177.github.io/heart-3d/)

![Three.js](https://img.shields.io/badge/Three.js-r170-black?logo=three.js)
![WebGL2](https://img.shields.io/badge/WebGL-2.0-990000?logo=webgl)
![Single file](https://img.shields.io/badge/single%20file-~85%20KB-ff2d46)
![License: MIT](https://img.shields.io/badge/license-MIT-3d63ff)

<img src="preview.webp" alt="Beating 3D heart" width="480">

</div>

---

## ✨ Features

- **Anatomy**: ventricles, atria with auricles, aortic arch with its three branches, pulmonary trunk and arteries, superior and inferior vena cava, four pulmonary veins, with open cut vessel ends.
- **Coronary network**: the main arteries and veins follow the real grooves of the heart (LAD, circumflex, RCA, PDA, great cardiac vein, coronary sinus), plus hundreds of procedurally branching smaller vessels.
- **Wet living tissue**: clearcoat film, moisture droplets, triplanar micro-relief, fake subsurface scattering and rim translucency.
- **Realistic cardiac cycle**: the atria contract first, then the ventricles contract with a slight twist and relax with an elastic rebound ("lub-dub").
- **Blood flow**: a pulse wave runs through the arteries on every beat. Venous return flows back to the heart in sync.
- **Cinematic look**: volumetric light shafts, rim lighting, floating bokeh particles, bloom, vignette and film grain.
- **Controls**: 360° orbit (mouse or touch), zoom (wheel or pinch), heart-rate slider (30–160 BPM), vessel-glow slider, pause/play button and a live ECG trace.
- **Responsive**: works on desktop and mobile.

<img src="preview.png" alt="Interface with control panel" width="100%">

## 🚀 Run it

Open `index.html` in any modern browser (Chrome, Safari, Firefox or Edge). That's it.
Three.js loads from the jsDelivr CDN, so you need an internet connection.

To embed it on your own site, upload `index.html` as a page, or put it in an `<iframe>`.

## 🧠 How it works

| Step | What happens |
|---|---|
| 1. SDF anatomy | Chambers and vessels are described as signed distance fields (ellipsoids, round cones, cylinders) blended with smooth unions. |
| 2. Meshing | A *surface nets* pass turns the field into a mesh of about 160k triangles. Each vertex is projected exactly onto the surface and gets colour, ambient occlusion and flow data. |
| 3. Coronary vessels | The grooves between chambers are traced on the surface. Branches then grow by walking along the surface with meander and a pull toward the apex. |
| 4. Shaders | The `MeshPhysicalMaterial` is extended with a heartbeat vertex deformation, triplanar wet detail, subsurface glow and a flow-and-pulse emission. |
| 5. Post-processing | Unreal bloom, ACES tone mapping and a custom grade (vignette, chromatic fringe, grain). |

Everything is generated on load in about 1–2 seconds.

## 🎛 Customize

Search for these in `index.html`:

| What | Where |
|---|---|
| Starting heart rate | `value="60"` on the `#bpm` slider |
| Auto-rotation speed | `autoRotateSpeed = 0.55` (set to `0` to disable) |
| Overall brightness | `toneMappingExposure = 0.95` |
| Glow strength | `UnrealBloomPass(…, 0.55, 0.55, 0.86)` (strength, radius, threshold) |

## 🇷🇺 Коротко по-русски

Интерактивное 3D-сердце в одном HTML-файле: бьётся в реальном ритме, по артериям бежит пульсовая волна, а ткань выглядит влажной и живой. Сердце можно вращать на 360° и приближать. На панели меняется пульс (BPM) и яркость сосудов, есть кнопка паузы. Чтобы запустить, просто откройте `index.html` в браузере.

---

<div align="center">

Made by **Gor Grigoryan** · Yerevan · 2026
If you like it, give the repo a ⭐

</div>
