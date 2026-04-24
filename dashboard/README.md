# Dashboard

Live web dashboard served from the ESP32 over WiFi. Not yet built — this file describes the planned design.

---

## Planned Architecture

The dashboard is served directly from the ESP32 using `ESPAsyncWebServer`. Static assets (HTML, CSS, JS) are stored in the ESP32's flash filesystem (LittleFS or SPIFFS) and served as files. Sensor data is exposed via a lightweight JSON API endpoint polled by the browser.

**No cloud dependency.** The dashboard works on a local WiFi network with no internet connectivity — essential for a standalone field installation.

---

## Technology Choices

| Component | Choice | Reason |
|-----------|--------|--------|
| Web server | ESPAsyncWebServer | Non-blocking; works with FreeRTOS tasks |
| Frontend | Vanilla HTML + JavaScript | No build toolchain required; deployable to SPIFFS directly |
| Charting | Chart.js (CDN or bundled) | Lightweight, well-documented, no framework dependency |
| Styling | Plain CSS | Minimal footprint for SPIFFS constraints |
| Data format | JSON over HTTP polling | Simple; compatible with any browser |

---

## Planned API Endpoints

| Endpoint | Method | Response |
|----------|--------|---------|
| `/` | GET | Dashboard HTML page |
| `/api/latest` | GET | Latest sensor readings (JSON) |
| `/api/history?n=300` | GET | Last N readings as JSON array |
| `/api/status` | GET | System status: SD ok, RTC lock, uptime |

---

## Planned Dashboard Panels

1. **Live readings** — Panel A and B: V, I, W side-by-side
2. **Flow rate** — Live L/min for both systems, numeric + chart
3. **Power vs Flow** — Scatter of panel power vs flow rate (last 10 min)
4. **Daily totals** — Running Wh and total litres since midnight
5. **System status** — SD card OK, WiFi strength, uptime, last SD flush time

---

## SPIFFS Size Constraint

The ESP32 4 MB flash is partitioned between firmware and SPIFFS. Typical SPIFFS partition is 1.5 MB. The entire dashboard (HTML + JS + CSS) must fit comfortably within ~400 KB to leave room for other files. This rules out bundling large frameworks.

---

## Development

Dashboard HTML/JS lives in `dashboard/` in this repository and is uploaded to the ESP32 with:

```bash
pio run --target uploadfs
```

For local development, a mock data server (simple Python script) will be provided so the dashboard can be developed and tested without an ESP32 connected.
