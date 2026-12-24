# Getting Started & Flashing 💾

## 1. Download the Image
1. Go to the [BasePi Releases Page](https://github.com/ChickenFilletRoll/BasePi/releases "BasePi Releases") [0.1.4].
2. Choose the latest release.
3. Under **Assets**, download **`BasePi-Chromebook.zip`** [0.1.4].
4. Extract the archive to get **`BasePi.bin`** [0.1.4].

---

## 2. Flash to a microSD Card

### On ChromeOS (Chromebook)
1. Install the **Chromebook Recovery Utility** from the Chrome Web Store.
2. Insert your microSD card into your Chromebook.
3. Open the utility, click the **Gear icon** (top-right), and select **Use local image** [0.1.4].
4. Select `BasePi.bin`, choose your microSD card from the dropdown, and click **Create now** [0.1.4].

### On Windows, macOS, or Linux
1. Rename `BasePi.bin` to `BasePi.img` (if your flashing software requires a `.img` extension) [0.1.4].
2. Flash it to your microSD card using **Raspberry Pi Imager** or **balenaEtcher** [0.1.4].

---

## 3. First Boot & Login
1. Insert the flashed microSD card into your **Raspberry Pi 3**.
2. Connect power (and optionally an HDMI monitor + keyboard, or an Ethernet cable).
3. Log in via console or SSH (`ssh pi@basepi.local`) [0.1.4]:
   * **Username:** `pi` [0.1.4]
   * **Password:** `raspberry` [0.1.4]
4. **Change your password immediately** by running [0.1.4]:
   ```bash
   passwd
5. Run fastfetch to verify your system info!