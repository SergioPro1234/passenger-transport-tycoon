# Passenger Transport Tycoon — Builds de prueba Android

Descarga directa de las compilaciones de prueba para **Android 64-bit (`arm64-v8a`)** (compatible con **Lenovo Tab M11** y **HONOR 400**).

## Última versión: v0.5.0 (code 6) — Etapas 5A/5B/5C: Piloto Talca ↔ Curicó (Godot 4.6.3)

- **[▶ Abrir página de descarga 1-toque v0.5 (225,3 MiB)](https://sergiopro1234.github.io/passenger-transport-tycoon/)**
  - Reconstruye automáticamente `PassengerTransportTycoon_Godot46_Etapa5ABC_v0.5_arm64.apk` en el navegador desde tres partes sin pérdida (`< 100 MiB` c/u, límite git de GitHub) y verifica el **SHA-256** antes de guardar el APK.
  - Tamaño exacto: `236222355` bytes (`225,3 MiB`).
  - SHA-256: `8fbcb4df5001da1dd48510aa06e1791ed4f677caba014c5a3f2cb1088727d28d`
  - Partes directas (alternativa manual):
    - [`downloads/v0.5_parts/ptt_v05_arm64.part1`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.5_parts/ptt_v05_arm64.part1) (`76,3 MiB`)
    - [`downloads/v0.5_parts/ptt_v05_arm64.part2`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.5_parts/ptt_v05_arm64.part2) (`76,3 MiB`)
    - [`downloads/v0.5_parts/ptt_v05_arm64.part3`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.5_parts/ptt_v05_arm64.part3) (`72,7 MiB`)
    - Unión manual: `cat ptt_v05_arm64.part1 ptt_v05_arm64.part2 ptt_v05_arm64.part3 > PassengerTransportTycoon_Godot46_Etapa5ABC_v0.5_arm64.apk` (Windows: `copy /b ptt_v05_arm64.part1+ptt_v05_arm64.part2+ptt_v05_arm64.part3 PassengerTransportTycoon_Godot46_Etapa5ABC_v0.5_arm64.apk`).
- **Cambios principales en v0.5**:
  - **Corredor piloto Talca ↔ Curicó (9,62 km físicos jugables)** estilo Bus Simulator Ultimate: 4 sectores prehorneados (`preset_talca_curico/000–003.scn`), salida urbana, transición industrial, enlaces curvos, paso superior y entrada a ciudad destino.
  - **Terminales multipista prehorneados**: edificios acristalados, andenes numerados, barrera de salida, pasajeros y 5 buses estacionados de empresas ficticias chilenas con modelos/libreas variadas.
  - **Red secundaria y calles bloqueadas**: 24 vías secundarias visuales (amarillas en GPS), 10 barreras físicas, marcas **X roja** sobre asfalto y señales de no entrar.
  - **Conducción libre real**: sin ETA ni multiplicadores temporales; cronómetro real 1:1 y cero generación en ruta.
  - Misma firma debug que `v0.1–v0.4` (se instala encima conservando partidas guardadas).

## Respaldo: v0.4 — Mundo precargado y estabilidad (Godot 4.6.3)

- Disponible en 1 toque desde la [página de descarga](https://sergiopro1234.github.io/passenger-transport-tycoon/) o vía partes manuales:
  - [`downloads/v0.4_parts/ptt_v04_arm64.part1`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.4_parts/ptt_v04_arm64.part1) (`64,65 MiB`)
  - [`downloads/v0.4_parts/ptt_v04_arm64.part2`](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/v0.4_parts/ptt_v04_arm64.part2) (`64,65 MiB`)
  - SHA-256: `46f7a6fd2c6d579a05510a860ae1d8e3f755a3bf70c705d12e69dade75d2994b`

## Respaldo histórico: Simulador v0.3 (Godot 4.6.3)

- **[Descargar PassengerTransportTycoon_Godot46_Simulador_v0.3_arm64.apk](https://github.com/SergioPro1234/passenger-transport-tycoon/raw/main/downloads/PassengerTransportTycoon_Godot46_Simulador_v0.3_arm64.apk)** (~82 MB)
