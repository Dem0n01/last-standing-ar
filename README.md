# Last Standing AR

A single-file multiplayer AR shooter featuring **full-body pose detection**, **hybrid MobileNetV2 visual Re-ID**, **exact skeleton hit-zones**, **Solo Practice mode**, **live lighting threshold tuning**, and a **black, glowing white, and red** UI with a local login gate.

## Live Demo (HTTPS)

**[https://dem0n01.github.io/last-standing-ar/](https://dem0n01.github.io/last-standing-ar/)**

> Camera access requires HTTPS and explicit browser permission. Play in a clear open space only with people who agree to be filmed.

## Features

- **Full-Body Detection & Exact Hit-Zones** — Powered by TensorFlow.js **MoveNet MultiPose Lightning** (with tracking & smoothing, plus **COCO-SSD** fallback). Shots test exact **head circle**, **torso quad**, and **arm/leg bone capsules**.
- **Hybrid Full-Body Recognition (Re-ID)** — Fuses 3-frame enrollment scans into a 3-zone color/saturation/luminance descriptor (`head`, `upper`, `lower`), body ratios, and a quantized **MobileNetV2 (`alpha: 0.50`)** embedding (~1.7 KB). Includes EMA smoothing, hysteresis locking, and one-to-one player assignment.
- **No Shirt-Color Picker** — Flip between front and rear cameras to scan your full body before creating or joining a room.
- **PeerJS Multiplayer (2–4 Players)** — Room-code WebRTC matchmaking with host-authoritative weapon damage validation & per-weapon rate limiting, live opponent PiP video feeds, full `roster` sync on join/leave/start, and lightweight HP-only `state` updates on hits.
- **Solo Practice, Drills & AR Tactical Drones** — Test **`Any`** or **`Profile`** lock-on without a second phone, cycle **`Bots`** (`Mixed`, `Moving`, `Long 55m` with `74m` target, `Off`) including hovering **3D AR Tactical Drones**, and cycle **`Drill`** modes (**`Free Range`**, **`30s Blitz`** with combo multipliers `×1–×5`, **`Headshot Only`** with metallic armor deflection, and **`Sniper Trials`** 45s auto-equipped with `SNIPER .338` + popping cover rhythm). Finishes with a ranked **Grade Card** (`S+`–`C`), accuracy %, max combo, longest shot, and local best-score tracking (`localStorage`). Adjust the **Re-ID Match Threshold** (`32%–78%`) live with presets (`Dim`, `Balanced`, `Bright`, `Strict`).
- **Long-Range Zoom, Night Mode & Vertical/Horizontal Play** — Fast `640×480` capture + `256px` MoveNet input with **`1.0x / 1.5x / 2.0x` Zoom** (hardware zoom or centered ROI crop), **hardware rear LED Torch** (plus front-cam screen fill) and **NV low-light boost**, and responsive **Portrait / Landscape** layout with orientation lock toggle.
- **Phone Gyroscope & AR World-Lock** — Orientation-aware **`deviceorientation`** + **`devicemotion`** `rotationRate` fallback with synchronous iOS **`requestPermission()`** on tap. Anchors virtual AR bots, hovering drones, the 3D range grid, and depth motes in room space with smooth inertial weapon/scope sway. Includes **`Gyro ON/Off`** and **`Recenter`** (`C` key) inside the balanced **3×4 Gear drawer**.
- **AKM 7.62 & Sniper .338 Switch + 3.0x Scope** — Toggle between the full-auto **AKM 7.62** (30-rd curved banana mag, walnut furniture, `34 / 16 / 9` DMG, `715 m/s`) and the bolt-action **SNIPER .338** (5-rd box mag, fluted barrel/suppressor, `100 / 68 / 36` DMG, `1120 m/s`, one-tap headshot). Sniper includes a full-screen **3.0x optical scope** with circular vignette, mil-dot windage ticks, `15m–60m` drop holdovers, live rangefinder, breathing sway, bolt-cycling status, and post-shot blink. Shortcuts: `1`/`2`/`Q` switch, `E`/`F`/right-click scope, `R` reload, `Space` fire.
- **Ballistics Physics, Bullet Tracking & Saturated Audio** — Live distance estimation in meters, gravity-drop projectile arcs, glowing white-hot + crimson/amber tracer streaks, impact sparks, and range/damage shot feedback (`24m • -34` / `30m MISS`). Layered Web Audio engine with WaveShaper saturation for authentic **AKM 7.62×39mm** bark + reciprocating bolt clack, thunderous **Sniper .338** boom + 4-part bolt-action cycle, weapon-specific reloads, and headshot confirms.
- **Procedural 3D Geometry & Instancing Engine** — Zero-GC, zero-`shadowBlur` typed-array SoA instancing pools rendering parametric 3D wireframe meshes (`octa`, `hexPrism`, `pylon`, `casing`, `ring`): tumbling 3D octahedral impact shards (96 cap), 3D hexagonal brass shell casings (24 cap), expanding muzzle/impact shockwave rings (16 cap), peripheral 3D depth motes with recoil parallax (32 cap), perspective ground range grid (`10m–40m`) with rotating hex pylons, and rotating 3D target lock-on halos. Toggle with **`3D Geo ON`** (or `G` key); live instance count displays in telemetry.
- **Procedural PBR Textures & Multi-Pass Emissive Bloom** — Tileable `64×64` **Albedo / Roughness / Height→Normal** maps baked at startup using a **Cook-Torrance GGX BRDF** (Fresnel-Schlick, Smith geometry, metallic energy conservation, micro-AO, filmic shoulder tonemap) for **brushed gunmetal steel**, **2×2 twill carbon fiber**, **oiled walnut wood grain**, and **turned brass**, plus dynamic recoil/torch specular rim sweeps on weapon receivers. High-energy emissives (muzzle blasts, tracers, shockwave rings, target lock-on halos, sniper reticle dot, locked crosshair, hitmarkers, headshot shards) route through a fast **2-mip bilinear offscreen emissive bloom pyramid** composited additively — zero `shadowBlur`. Toggle with **`Bloom ON`** (or `B` key).
- **Login / Create Account / Guest Gate** — Salted SHA-256 local authentication (via Web Crypto), password show/hide toggle, Remember Session, Log Out, and per-account persistence of your callsign, saved full-body scan, and Re-ID threshold. *(Accounts are stored locally in your browser; no passwords leave the device.)*

## Local Run

Because browsers restrict camera access (`getUserMedia`) to HTTPS or `localhost`, serve locally with:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` (or deploy over HTTPS with GitHub Pages).
