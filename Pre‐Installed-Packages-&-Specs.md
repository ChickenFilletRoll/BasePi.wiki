
```markdown
# Pre-Installed Packages & Specs 🛠️

## System Defaults
* **Base Release:** Debian 13 (Trixie) ARM64
* **Supported Hardware:** Raspberry Pi 3 (Model B / B+ / A+)
* **Hostname:** `basepi`
* **Default User:** `pi` / `raspberry`
* **SSH Server:** Enabled by default
* **Locale / Keymap:** `en_IE.UTF-8` / `gb` (`Europe/Dublin`)

---

## Included Packages (`stage-basepi`)

### Hardware & GPIO
* `python3-gpiozero` — High-level Python library for controlling GPIO pins, LEDs, buttons, and sensors.
* `python3-lgpio` — Low-level GPIO backend compatible with modern Debian/Raspberry Pi kernels.
* `gpiod` — Command-line tools (`gpiodetect`, `gpioinfo`, `gpioset`, `gpioget`) for inspecting GPIO lines.
* `i2c-tools` — Utilities (`i2cdetect`, `i2cget`, `i2cset`) for debugging I2C devices.
* `spi-tools` — Utilities for testing SPI hardware interfaces.

### System & CLI Utilities
* `fastfetch` — Fast system information tool for the terminal.
* `htop` — Interactive process and RAM/CPU monitor.
* `usbutils` & `pciutils` — Hardware inspection tools (`lsusb`, `lspci`).
* `nano` — Beginner-friendly terminal text editor.
* `curl`, `wget`, `unzip` — File transfer and archive utilities.