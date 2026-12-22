# Getting Started & Flashing 💾

## 1. Download the Image
1. Go to the **Releases** page (or the latest successful run under the **Actions** tab).
2. Download **`BasePi-Chromebook.zip`**.
3. Extract the archive to get **`BasePi.bin`**.

---

## 2. Flash to a microSD Card

### On ChromeOS (Chromebook)
1. Install the **Chromebook Recovery Utility** from the Chrome Web Store.
2. Insert your microSD card into your Chromebook.
3. Open the utility, click the **Gear icon** (top-right), and select **Use local image**.
4. Select `BasePi.bin`, choose your microSD card from the dropdown, and click **Create now**.

### On Windows, macOS, or Linux
1. Rename `BasePi.bin` to `BasePi.img` (if your flashing software requires a `.img` extension).
2. Flash it to your microSD card using **Raspberry Pi Imager** or **balenaEtcher**.

---

## 3. First Boot & Login
1. Insert the flashed microSD card into your **Raspberry Pi 3**.
2. Connect power (and optionally an HDMI monitor + keyboard, or an Ethernet cable).
3. Log in via console or SSH (`ssh pi@basepi.local`):
   * **Username:** `pi`
   * **Password:** `raspberry`
4. **Change your password immediately** by running:
   ```bash
   passwd
5. Run fastfetch to verify your system info!
