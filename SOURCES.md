# 拾光圣诞 × Christmas v17.6

Reference project: https://github.com/Hwescon/christmas-tree-v17.6
Pinned commit: e9968a1248abb85768b45b501aed0e4c393501e7
Upstream title: Grand Luxury Tree v17.6.5
Upstream README records its source as a Feishu document. No explicit license was present in that repository at retrieval.
Original repository files are preserved under workspace vendor/christmas-tree-v17.6.

Adapted elements: spiral conical placement, metal spheres/boxes/candy canes, room environment lighting, Three.js bloom, gesture gather/scatter and photo interaction.
Integration: existing deep navy interface, six ornament colors, four shapes, local photo import, album, mouse and camera hand controls, quality controls, instanced rendering.

Bundled library: Three.js r160 / 0.160.0, https://github.com/mrdoob/three.js/tree/r160 (MIT; full license embedded in index.html and THREE-LICENSE.txt).
Postprocessing: EffectComposer, RenderPass, UnrealBloomPass, OutputPass; RoomEnvironment and required Three.js helpers.

The tree display and local album work without network access. Optional camera gestures load MediaPipe tasks-vision 0.10.22-rc.20250304 from unpkg/jsDelivr and the hand landmark model from Google Storage. Camera requires permission; HTTPS or localhost is recommended.
Photos are processed locally in memory, never sent to this static site's hosting server, and must be selected again after refresh.

Open index.html directly for the offline tree and album. For localhost camera access, run Start-Christmas.cmd from the full desktop package.
