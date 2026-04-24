# Electrical Handling Procedures

Procedures for working safely with the solar comparison study hardware.

This is a DC system operating at up to **51.41 V open-circuit and 14.19 A short-circuit**. DC at these levels is hazardous and requires proper precautions. Review this document before handling any live hardware.

---

## Key Electrical Parameters

| Parameter | Value |
|-----------|-------|
| Panel A Voc | 51.41 V DC |
| Panel A Isc | 14.19 A |
| Max power | 580 W |
| System voltage during operation | 30–48 V DC (MPPT input range) |

At 50 V and 14 A, contact with both conductors simultaneously is a serious electrocution risk. Treat this system with the same respect as mains AC.

---

## Rule 1 — Cover Panels Before Working on Wiring

A solar panel generates voltage whenever light falls on it. It cannot be "switched off" by a switch or fuse alone — the panel will continue producing voltage even with the load disconnected.

**Always cover both panels with an opaque tarpaulin or cardboard before:**
- Making or breaking any wiring connection
- Connecting or disconnecting the MPPT controller
- Working on fuse holders in the panel circuit
- Performing resistance or continuity checks on live circuits

Confirm panel is covered and voltage at the terminal is < 1 V (verified with multimeter) before touching any conductor.

---

## Rule 2 — Fuse the Positive Lead as Close to the Panel as Possible

Each panel's positive output lead must be fused within 300 mm of the panel junction box. The fuse protects the wiring from fault currents. Use DC-rated fuses only.

| Circuit | Fuse rating | Placement |
|---------|-------------|-----------|
| Panel A → MPPT A | 20 A | At panel terminal |
| Panel B → MPPT B | 20 A | At panel terminal |
| MPPT A → Pump A | 15 A | At MPPT output |
| MPPT B → Pump B | 15 A | At MPPT output |

**Use DC-rated fuses and fuse holders.** AC fuses are not rated for DC arc suppression and may fail to clear a DC fault safely.

---

## Rule 3 — Wire Ratings

Never use wire thinner than the minimum cross-section for each circuit. Use stranded wire rated for outdoor UV exposure on any external runs.

| Circuit | Minimum cross-section | Max current |
|---------|-----------------------|-------------|
| Panel leads | 2.5 mm² | 14.19 A (Isc) |
| MPPT output leads | 2.5 mm² | Per pump rating |
| Sensor signal lines | 0.5 mm² | <100 mA |

Inspect insulation for damage before and after field runs. Replace any conductor with cracked, abraded, or discoloured insulation.

---

## Rule 4 — Verify Polarity Before Connecting

Always check polarity with a multimeter before making connections. Reverse polarity can destroy MPPT controllers, sensors, and the ESP32. MPPT controllers have limited reverse-polarity protection at best.

Mark positive and negative conductors with colour coding (red/black) and maintain it consistently throughout the system.

---

## Rule 5 — One-Handed Rule Near Live Terminals

When measurements must be taken on a live circuit (e.g., confirming voltage before connection), use one hand only and keep the other hand behind your back or in a pocket. This prevents a current path across the chest through both hands.

---

## Rule 6 — Enclosure Before Field Deployment

All connections carrying panel voltage must be inside the IP65 enclosure or use weatherproof connectors rated for outdoor DC use (e.g., MC4 connectors) before field deployment. No bare terminal blocks may be exposed to weather.

---

## Rule 7 — Water Circuit Isolation

The pump circuits carry MPPT output voltage (up to 36 V DC). Ensure all pump wiring is fully insulated and waterproofed before submerging pumps. Any nick in pump cable insulation in contact with the water circuit creates a ground fault path.

---

## Rule 8 — Buck Converter Commissioning

Commission the buck converter (Panel A → ESP32) on the bench before field installation:
1. Set output voltage to 5.0 V with no load using a variable bench PSU
2. Verify output is stable under load (50–500 mA range)
3. Confirm input can accept 51 V without damage (check rated input voltage before applying panel voltage)
4. Only then connect to the ESP32 Vin pin

---

## Working Alone

Avoid working alone on live circuits. If working alone is unavoidable:
- Inform someone of your location and expected completion time
- Have a mobile phone accessible
- Do not work on live circuits when fatigued or distracted

---

## Emergency

If a person receives an electric shock:
1. Do not touch them directly if they are still in contact with the source
2. Break the circuit — cover the panel and/or remove the fuse
3. Then provide first aid / call emergency services

**Emergency number (South Africa):** 112 (all networks) or 10177 (ambulance)
