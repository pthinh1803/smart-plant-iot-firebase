# Features

## User Dashboard

- Realtime metric cards for temperature, humidity, light, pH, and AI prediction.
- Device control panel for fan, pump, and lamp.
- Manual and auto-mode UX concepts.
- Realtime charts and history table.
- CSV export for plant environment logs.
- Warning list for high temperature, low humidity, insufficient light, and pH out of range.
- Session timeout and guarded routes for authenticated users.

## Admin Portal

- View pending users.
- Approve, reject, revoke, or delete accounts.
- Configure invite-code based registration.
- View password reset requests.
- Track admin audit logs.
- Review latency logs from ESP32 to Firebase to web client.

## ESP32 Node

- Wi-Fi connection management.
- Sensor reads on timed loop.
- Firebase telemetry update.
- Remote control polling.
- Relay output control for fan/pump/lamp.
- LCD/local status display.
- Timestamp and sample ID generation for latency analysis.

## ESP32-CAM

- Local MJPEG camera stream.
- Optional Firebase relay frame upload.
- Health endpoint concept.
- Reconnect and retry logic.

## AI Workflow

- Image preprocessing notebook.
- Growth-stage classification concept.
- Latest prediction written back to Firebase for dashboard display.

## Public Showcase Boundary

The feature descriptions are complete enough for technical review, but the implementation source is intentionally private.
