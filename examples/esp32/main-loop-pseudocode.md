# ESP32 Main Loop Pseudocode

This is intentionally high-level and not copied from private firmware.

```text
setup:
  configure GPIO outputs
  start serial monitor
  connect to Wi-Fi
  initialize sensors
  initialize Firebase client
  set all devices off for startup safety

loop:
  if Wi-Fi or Firebase disconnected:
    update local status display
    retry connection

  every SENSOR_INTERVAL:
    read temperature/humidity
    read light value
    read or simulate pH
    write /sensor payload to Firebase

  every CONTROL_INTERVAL:
    read /control state from Firebase
    apply fan/pump/lamp outputs
    write confirmed state to /status

  every DISPLAY_INTERVAL:
    refresh LCD/OLED page
```
