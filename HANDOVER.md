# HANDOVER – Marlin-Konfiguration für Keramik-Pastendrucker

> Diese Datei fasst den kompletten Projektkontext zusammen. Sie kann in eine neue
> Unterhaltung (auch in einem anderen Account) kopiert werden, um dort direkt
> weiterzuarbeiten.

## Projekt

Custom-Konfiguration von **Marlin 2.1.3** (aktuelle stabile Version) für einen
selbstgebauten **Keramik-Pastendrucker**. Einzige geänderte Datei:
`Marlin/Configuration.h` (38 Zeilen). Die Firmware wurde erfolgreich kompiliert
(`pio run -e mega2560` → SUCCESS, RAM 40,1 %, Flash 33,5 %) und liegt
vorkompiliert unter `firmware/mega2560-firmware.hex`.

## Hardware-Spezifikation

| Komponente | Details |
|---|---|
| Kinematik | Kartesisch; X-Min links, Y-Min vorne, Z-Min unten |
| Bauraum | 300 × 300 × 300 mm |
| Board | Arduino Mega 2560 mit RAMPS 1.4/1.5 (`BOARD_RAMPS_14_EFB`) |
| Stepper-Treiber | 5 × DRV8825, 1/32 Microstepping per Hardware-Jumper (alle 3 MS-Jumper gesetzt) |
| Motoren | NEMA 17, Schrittwinkel 1,8° (200 Steps/rev) |
| X/Y-Antrieb | Riemen/Pulleys mit 5 µm Auflösung → 32 mm/Umdrehung → 200 Steps/mm |
| Z-Antrieb | Spindel, Steigung 2 mm, Getriebe 1:1 → 3200 Steps/mm |
| Endstops | 3 mechanische Schalter in **NC-Verdrahtung** an X-Min/Y-Min/Z-Min (Schalter zwischen Signal-Pin S und GND) |
| Paste-Förderung | 2 Schrittmotoren als Extruder: **E0 = Druckkopf**, **E1 = Fördertank** (Umschaltung per G-Code `T0`/`T1`) |
| Heizung | Keine – weder Druckkopf noch Bett, keinerlei Temperatursteuerung |
| Display | Reprap Discount Full Graphic Smart Controller (12864), Menüsprache Deutsch |

## Getroffene Config-Entscheidungen (Marlin/Configuration.h)

```c
#define X_DRIVER_TYPE  DRV8825          // statt A4988 (Zeile 171–173)
#define Y_DRIVER_TYPE  DRV8825
#define Z_DRIVER_TYPE  DRV8825
#define E0_DRIVER_TYPE DRV8825          // Zeile 185–186
#define E1_DRIVER_TYPE DRV8825          // wurde aktiviert
#define EXTRUDERS 2                     // Zeile 240
#define TEMP_SENSOR_0 0                 // Zeile 607 – keine Sensoren
#define TEMP_SENSOR_BED 0               // Zeile 615
//#define PIDTEMP                       // deaktiviert
//#define THERMAL_PROTECTION_HOTENDS    // deaktiviert
//#define THERMAL_PROTECTION_BED        // deaktiviert
//#define PREVENT_COLD_EXTRUSION        // deaktiviert – sonst blockiert die Kalt-Extrusions-Sperre (0 °C < 170 °C) jede Pasten-Förderung
#define EXTRUDE_MINTEMP 0              // Zeile 966 – Kalt-Extrusion erlaubt
#define EXTRUDE_MAXLENGTH 1000          // Zeile 973 – lange Pastenlinien in einem Zug
#define EEPROM_SETTINGS                 // Zeile 2580 – aktiviert, damit M500/M501 (Kalibrierung sichern) funktioniert
  #define EEPROM_AUTO_INIT              // EEPROM beim ersten Boot automatisch initialisieren
#define DEFAULT_AXIS_STEPS_PER_UNIT   { 200, 200, 3200, 6400 }  // Zeile 1395
#define DEFAULT_MAX_FEEDRATE          { 150, 150, 5, 25 }       // Zeile 1407
#define DEFAULT_MAX_ACCELERATION      { 1000, 1000, 100, 500 }  // Zeile 1420
#define X_BED_SIZE 300                  // Zeile 2007
#define Y_BED_SIZE 300
#define Z_MAX_POS 300                   // Zeile 2016
#define LCD_LANGUAGE de                 // Zeile 2846
#define REPRAP_DISCOUNT_FULL_GRAPHIC_SMART_CONTROLLER  // Zeile 3167, aktiviert
```

### Bereits korrekt voreingestellt (keine Änderung nötig)

- `MOTHERBOARD BOARD_RAMPS_14_EFB`
- `ENDSTOPPULLUPS` (aktiv) + `*_ENDSTOP_HIT_STATE HIGH` – in Marlin 2.1.3 wurde
  das alte `*_ENDSTOP_INVERTING` durch `*_ENDSTOP_HIT_STATE` ersetzt. Für
  NC-Schalter (C→GND, NC→S) mit Pullup ist `HIGH` korrekt (unbetätigt = LOW,
  betätigt = HIGH). Zum Umschalten der Logik direkt im Endstop-Bereich der
  Configuration.h `HIGH` ↔ `LOW` bei `X/Y/Z_MIN_ENDSTOP_HIT_STATE` ändern
  (HIGH ≈ altes `true`, LOW ≈ altes `false`), danach mit `M119` prüfen.
- `USE_*_PLUG` ist in 2.1.3 entfallen – Min-Endstops werden automatisch
  aktiviert, sobald `*_HOME_DIR -1` gesetzt ist und der Pin existiert.
- `X_HOME_DIR -1`, `Y_HOME_DIR -1`, `Z_HOME_DIR -1`
- DRV8825-Timings (Pulsbreite ≥ 2 µs, max. 250 kHz Step-Rate) wendet Marlin
  automatisch an, sobald `*_DRIVER_TYPE DRV8825` gesetzt ist.
- Microstepping (`X_MICROSTEPS` etc.) gilt nur für TMC-Treiber, nicht für
  DRV8825 – die 1/32 werden ausschließlich per RAMPS-Jumper eingestellt.

## Offene To-dos / Kalibrierung

1. **Extruder-Kalibrierung (wichtig!):** Der E-Wert 6400 Steps/mm ist ein
   Platzhalter (200 Steps/rev × 32). Einmal per `M92 E<value>` einmessen und
   mit `M500` im EEPROM sichern (oder Wert in der Config anpassen).
2. **Motorenrichtung prüfen:** Fährt eine Achse falsch herum, `INVERT_X_DIR` /
   `INVERT_Y_DIR` / `INVERT_Z_DIR` / `INVERT_E0_DIR` / `INVERT_E1_DIR` in
   `Configuration.h` toggeln (oder per `M562`/Verdrahtung lösen).
3. **DRV8825-Strom einstellen:** Vref der 5 Treiber per Poti auf die
   NEMA-17-Stromstärke einstellen (typ. 0,8–1,2 A eff., Vref ≈ Strom × 0,825).
4. **Feedrates/Acceleration:** Die Werte (150/150/5 mm/s) sind konservative
   Startwerte für einen Pastendrucker – nach Bedarf anpassen.
5. **Paste-Workflow:** Fördertank (E1) wird über Toolchange `T1` angesteuert;
   alternativ M92/M221 für separates Verhältnis von Fördermenge zu Druckkopf.

## Build & Flash

- Kompilieren: `pio run -e mega2560` (PlatformIO, VSCode-Erweiterung „Auto Build Marlin“ funktioniert ebenfalls)
- **Wichtig nach dem Kalt-Extrusions-Update:** `firmware/mega2560-firmware.hex` neu bauen und flashen – die alte Hex-Datei enthält noch `PREVENT_COLD_EXTRUSION` und würde die Förderung blockieren!
- Vorkompilierte Datei: `firmware/mega2560-firmware.hex` → per Arduino IDE
  (Sketch → Hochladen mit Programmer), XLoader oder avrdude flashen
  (`avrdude -c stk500v2 -P <port> -b 115200 -p m2560 -U flash:w:firmware.hex:i`)

## Repository-Struktur

- Branch `vibe/marlin-pastendrucker-391bfe` → **PR #1** (Basis: `main`)
- `Marlin/Configuration.h` – die angepasste Datei
- `Marlin/Configuration_adv.h` – unverändert (Standard 2.1.3)
- `firmware/mega2560-firmware.hex` – fertiger Build für Mega 2560
- Alle übrigen Dateien: unveränderter Marlin-2.1.3-Quellcode
