# Riptide – The Infinitely Expandable Keyboard

### A Keycool84-style keyboard with I2C expansion ports built into the board.

Riptide is a custom keyboard built around an Orpheus Pico and QMK firmware. Alongside the keyboard matrix, rotary encoder, and 61 SK6812 Mini LEDs, it includes module ports intended to let the keyboard grow beyond its original layout.

Each module port carries 5 V, enable, ground, SDA, and SCL. A module can assert its enable line to identify itself to the controller, giving the keyboard a foundation for add-ons without turning the expansion system into a USB hub.

I built this keyboard for [Highway](https://highway.hackclub.com), a Hack Club YSWS project mainly run by [Alex Ren](https://github.com/qcoral). I helped review projects for the event and wanted to build something that was both useful and ambitious.

I chose to design custom expansion support so the keyboard could grow through purpose-built modules instead of treating expansion as an added USB hub.

> **Where this project is at:** The PCB, CAD, and firmware are done!

## Renders

<p align="center">
  <img src="./Assets/Riptide%20Render%20Front.png" alt="Front render of Riptide" width="100%" />
  <img src="./Assets/Riptide%20Render%20Top%20Close.png" alt="Top render of Riptide" width="100%" />
  <img src="./Assets/Riptide%20Render%20Front%20Low.png" alt="Low front render of Riptide" width="100%" />
  <img src="./Assets/Riptide%20Render%20Back.png" alt="Back render of Riptide" width="100%" />
  <img src="./Assets/Screenshots/Screenshot%202025-07-24%20110135.png" alt="Back PCB view" width="100%" />
  <img src="./Assets/Screenshots/Screenshot%202025-07-30%20192022.png" alt="Top PCB view" width="100%" />
  <img src="./Assets/Screenshots/Screenshot%202025-07-30%20225739.png" alt="Finished schematic" width="100%" />
</p>

## Hardware Specifications

| Specification | Details |
| :--- | :--- |
| Controller | Orpheus Pico |
| Layout | Keycool84-style layout |
| Firmware | QMK |
| Controls | Rotary encoder with push switch |
| LEDs | 61 SK6812 Mini addressable LEDs |
| Expansion | I2C module ports with 5 V, EN, GND, SDA, and SCL |
| Construction | Custom PCB, acrylic, and steel plate |

The complete bill of materials is available in [BOM.csv](./BOM.csv).

<p align="center">
  <img src="./Assets/Riptide%20Render%20Side.png" alt="Side render of Riptide" width="100%" />
</p>

## Firmware

The keyboard firmware is in [`Firmware/`](./Firmware/). The expansion protocol and module-specific behavior are still in development.

## Contributing

Want to make it better? Open a pull request, suggest a feature, or share an idea for an expansion module.

## Disclaimer

If it breaks or opens a black hole, that's on you.

## License

This project is released under the [MIT License](./LICENSE).

<p align="center">
  <img src="./Assets/Riptide%20Banner%20Bottom.png" alt="Riptide banner" width="100%" />
</p>
