# kW panel with ESP8266, 8×32 WS2812B matrix and Home Assistant

[![kW panel with ESP8266, 8×32 WS2812B matrix and Home Assistant](images/cover.png)](https://www.emgi.it/en/2026/04/04/kw-panel-esp8266-ws2812b-matrix-home-assistant/)

A wall panel that shows the power your home is using, in watts, read live from **Home Assistant**. The colour changes with the load and a **buzzer** warns you above the threshold you set. Everything is configured from its own **web page**, with OTA updates. An ESPHome version for the same hardware is included.

## 📖 [Read the full article on eMGi.it](https://www.emgi.it/en/2026/04/04/kw-panel-esp8266-ws2812b-matrix-home-assistant/)

Parts list, costs, 3D printed parts, assembly guide and settings are all there, in one complete download.

## 📦 Download the electronics

**[kw-panel-electronics.zip](https://github.com/snckwf/kw-power-panel-esp8266-ws2812b-home-assistant/raw/main/kw-panel-electronics.zip)** (0.3 MB): the Arduino sketch, the alternative ESPHome configuration, the wiring diagram and the wiring guide (PDF).

**Hardware:** Wemos D1 mini (ESP8266), WS2812B 8×32 matrix, passive buzzer, 220–470 Ω resistor, 1000 µF capacitor, 5 V 2–3 A power supply.

⚠️ Power the matrix straight from the 5 V supply, never from the 5V pin of the board, and share the ground.

## License

Code: [MIT](LICENSE) · guides, diagrams and images: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)

**Massimiliano Sandrin** · [eMGi.it](https://www.emgi.it/en/)
