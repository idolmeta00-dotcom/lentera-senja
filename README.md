# Lentera Senja

![Lentera Senja](images/cover.jpg)

**A cozy 3D browser game.** Fly a pastel hot air balloon above a sea of clouds at dusk and collect 20 floating paper lanterns. Each lantern you touch rises into the sky and becomes a star, and the sky slowly turns from sunset to a starry night.

No enemies, no timer, no way to fail. A calm 3–5 minute flight.

**▶ Play:** https://idolmeta00-dotcom.github.io/lentera-senja/

Entry for the **Meshy Z-Axis Awards 2026**, Gaming track.

---

## How to play

| Action | Keyboard | Touch |
|---|---|---|
| Fly forward / turn | W A S D or arrow keys | Drag on the left side of the screen |
| Rise | Space or E | ▲ button (burner flame) |
| Descend | Shift or Q | ▼ button (sandbag) |

- The round compass at the top points to the nearest lantern. ↑ or ↓ means it is higher or lower than you.
- The garland of paper lanterns at the top lights up one lantern for every lantern you collect.
- Collect all 20 to fill the sky with stars.

Works in any modern browser on desktop, tablet and phone. Available in **English** and **Bahasa Indonesia** (⚙ Settings).

## Screenshots

| | |
|---|---|
| ![](images/screenshot-1.jpg) | ![](images/screenshot-2.jpg) |
| ![](images/screenshot-3.jpg) | ![](images/screenshot-4.jpg) |

## How it was made

**3D models — Meshy.** The hot air balloon, the paper lantern and the cloud were turned from concept images into 3D models with Meshy Image to 3D, then exported as GLB. The cloud is reused about 290 times to build the sea of clouds, and the lantern 20 times.

**Code — Claude + Three.js.** The game is a single HTML file built on Three.js r160. Claude wrote the flight controls, camera, dusk-to-night sky, lantern collecting, generated music and chimes, and the paper-themed interface.

**Problems solved along the way**

- The balloon exported as fully metallic and looked grey without an environment map. Its texture had also lost the pastel stripes, so the stripes and the wooden basket colour are restored with a shader.
- The lantern and cloud had no colour data, so their colours are set in code.
- The original models weighed about 9 MB. Textures were downsized and polygon counts reduced (the lantern from about 60,000 vertices to about 3,000) so the whole game loads in about 1 MB.
- The first simplification tore holes in the cloud, so it was simplified again in a way that keeps the surface closed.

## Files

```
index.html     The whole game. The three Meshy models are embedded inside it.
models/        The optimized Meshy models as separate GLB files, for reference.
images/        Cover and screenshots.
```

To run it locally, just open `index.html` in a browser (an internet connection is needed to load Three.js).

## Credits

- 3D models: [Meshy](https://www.meshy.ai)
- Code: [Claude](https://claude.ai) by Anthropic
- 3D engine: [Three.js](https://threejs.org)
- Fonts: Caprasimo and Nunito (Google Fonts)

---

## Bahasa Indonesia

**Lentera Senja** adalah game 3D santai di browser. Terbangkan balon udara pastel di atas lautan awan saat senja dan kumpulkan 20 lentera kertas yang mengambang. Setiap lentera yang kamu sentuh naik ke langit dan menjadi bintang, sampai langit senja berubah menjadi malam penuh bintang.

Tanpa musuh, tanpa batas waktu, dan tidak bisa kalah. Mainkan di: https://idolmeta00-dotcom.github.io/lentera-senja/

**Kontrol:** W A S D atau panah untuk terbang, Spasi untuk naik, Shift untuk turun. Di layar sentuh, geser di sisi kiri layar dan pakai tombol ▲ ▼.

Model 3D dibuat dengan Meshy, kodenya ditulis dengan Claude, dan mesin 3D-nya memakai Three.js.
