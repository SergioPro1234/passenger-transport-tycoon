# Passenger Transport Tycoon — Builds de prueba Android

Descarga directa de las compilaciones de prueba para **Android 64-bit (`arm64-v8a`)** (compatible con **Lenovo Tab M11** y **HONOR 400**).

## Última versión: v0.4 — Mundo precargado y estabilidad (Godot 4.6.3)

- **[▶ Abrir página de descarga 1-toque v0.4 (129,2 MiB)](https://sergiopro1234.github.io/passenger-transport-tycoon/)**
  - Reconstruye automáticamente `PassengerTransportTycoon_Godot46_Simulador_v0.4_arm64.apk` en el navegador desde dos partes sin pérdida (`< 100 MiB` c/u, límite git de GitHub) y verifica el **SHA-256** antes de guardar el APK.
  - SHA-256: `46f7a6fd2c6d579a05510a860ae1d8e3f755a3bf70c705d12e69dade75d2994b`
  - Partes directas (alternativa manual):
    - [`downloads/v0.4_parts/ptt_v04_arm64.part1`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.4_parts/ptt_v04_arm64.part1) (`64,65 MiB`)
    - [`downloads/v0.4_parts/ptt_v04_arm64.part2`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.4_parts/ptt_v04_arm64.part2) (`64,65 MiB`)
    - Unión manual: `cat ptt_v04_arm64.part1 ptt_v04_arm64.part2 > PassengerTransportTycoon_Godot46_Simulador_v0.4_arm64.apk` (Windows: `copy /b ptt_v04_arm64.part1+ptt_v04_arm64.part2 PassengerTransportTycoon_Godot46_Simulador_v0.4_arm64.apk`).
- **Cambios principales en v0.4**:
  - **Cero generación durante la conducción** (Arcade y Simulador): **546 sectores `.scn` precargados** (91/91 pares entre los 14 hubs del Maule), `39` materiales y `64` mallas compartidas, colisiones estáticas `RoadCollision`, `MultiMesh` barajado en CPU con escalado instantáneo `low → ultra` sin reconstruir.
  - **Horizonte estático excavado** (`maule_static_horizon.scn`, despeje mínimo `30,0 m` bajo toda la red): corrige el entierro de rutas en perfil *Bajo* (ej. `Longaví → Linares`).
  - **Carga asíncrona y estabilidad**: `ResourceLoader.load_threaded_request()`, compensación exacta de Floating Origin en cámara (`0,0000 m`), cámara relativa sin rezago en `×7`, rampa suave `×7 ↔ ×1` con histéresis de volante y sin sobrescribir `heading_rad`.
  - Misma firma debug que `v0.1–v0.3` (se instala encima conservando partidas guardadas).

## Respaldo: Simulador v0.3 (Godot 4.6.3)

- **[Descargar PassengerTransportTycoon_Godot46_Simulador_v0.3_arm64.apk](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/PassengerTransportTycoon_Godot46_Simulador_v0.3_arm64.apk)** (~82 MB)
