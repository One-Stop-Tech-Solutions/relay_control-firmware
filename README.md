# relay_control-firmware
# RelayCtl: ESP32-S3 MQTT relay controller

Firmware for ESP-IDF v5.3. It drives 6 relay channels (more can be added from menuconfig), each with:

- manual ON/OFF
- timed ON (for example, 2 minutes)
- weekly or date-range schedules synchronized to network time

Control is over MQTT, so a phone can reach it over Wi-Fi or mobile data. Wi-Fi is provisioned with EspTouch, and firmware updates are done over the air.
