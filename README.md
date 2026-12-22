![Batuhan Tunç — Developer tools, graphics, backend and games. A wireframe fox becomes a pixel sprite.](assets/fox.svg)

I build developer tools in **Rust**, graphics pipelines in **Python**, backend services in **Java**, and games and VR in **C#**.

I’m a final-year Computer Engineering student at Manisa Celal Bayar University in Türkiye.

[LinkedIn](https://www.linkedin.com/in/batuhaanccs/) · [Email](mailto:batuhaanccs@gmail.com)

## Developer tools

**[context-kit](https://github.com/Batuhaanccs/claude-context-kit)** · Shared memory for Claude Code, Codex and Antigravity. A [shell hook](https://github.com/Batuhaanccs/claude-context-kit/blob/main/scripts/session-start.sh) starts each session with a handoff note, the files other agents are working on and what changed in `Git`.

**Rivr** · I’m designing a desktop workspace where Claude Code, Codex and Antigravity can work on the same project. I built a `Rust` bridge and tested it with all three.

## Graphics and animation

**Zotrope** · I’m turning animated 3D models into 2D sprite sheets with `Python`, `Blender`, `NumPy` and `Pydantic`. I wrote the rendering, pixel processing and atlas packing stages, plus an exporter for `PixiJS`.

**Kinforge** · Can a dwarf and an elf share the same walk cycle? I analyzed **24 GLB files and 173 animation clips** to design a common skeleton for characters with different proportions. I’m exploring how `glTF` joints map to `VRM` humanoid bones.

## Backend engineering

**[Study Room Reservation](https://github.com/MuhammedSalihYesilay/study-room-reservation)** · A booking API for study rooms and labs by a team of five, built with `Java 21`, `Spring Boot` and `PostgreSQL`. I’m the Product Owner and a developer. My [concurrency test](https://github.com/MuhammedSalihYesilay/study-room-reservation/commit/b7e7211cef9e61e489cf73da1f1b17358a4a4b94) caught the same slot being booked twice, and I paired with a teammate on the fix.

## Games and VR

**Force-feedback glove** · For my graduation project, I designed and simulated a five-finger glove that resists your grip when you grasp a virtual object. The design pairs an `ESP32` with `Unity` over `BLE`.

**[Son Kandil](son-kandil/README.md)** · Creatures from Anatolian and Turkic folklore roam 3D environments as animated 2D sprites. I built this solo first-person action game in `Unity 6.3` with `C#`, `URP` for rendering and `NavMesh` for pathfinding.

I built two tools for virtual archaeology in `Unity`. [DiggingSystem](https://github.com/Batuhaanccs/DiggingSystem) reshapes the ground with every scoop of a VR shovel. [Unity Cleaning System](https://github.com/Batuhaanccs/Unity-CleaningSystem) uses `Shader Graph` to let you brush dust off an artifact and scrape away caked mud.
