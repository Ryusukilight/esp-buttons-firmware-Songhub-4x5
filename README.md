# ESP Buttons – SongHub Karaoke Controller Firmware

Official compiled firmware for **ESP Buttons**, a custom hardware keypad and controller designed for the **SongHub** karaoke application.

You can install the firmware either through the **One-Click Web Flasher** or by manually flashing the pre-merged `.bin` binary starting at memory address `0x0`.

---

## ⚡ One-Click Web Flasher

You don't need to install Arduino IDE or local flashing tools to use this!

1. Plug your **ESP32** or **ESP32-C3** into your computer using a data-capable USB cable.
2. Open **Google Chrome** or **Microsoft Edge**.
3. Go to the Web Flasher page: [**Click Here to Flash**](https://github.com/Ryusukilight/esp-buttons-firmware-Songhub-4x5/blob/main/flash.html) *(replace with your link)*
4. Click the **CONNECT & INSTALL** button, select your board's COM port, and follow the on-screen prompt.
5. Once complete, press **RESET (`EN`)** on your board (or unplug and replug the USB cable).

---

## 📦 Manual `.bin` Download & Flashing

If you prefer to download and flash the compiled `.bin` file directly, each binary in this repository is a merged, all-in-one image (bootloader, partitions, and application combined) that flashes at offset `0x0`.

### Available Firmware Files
* **ESP32-C3 SuperMini:** `ESP32_C3_[filename].bin`
* **ESP32 DevKit (30-Pin / 38-Pin):** `ESP32_38_4x5DualMode01.bin`

### Flashing via Browser Tool (`0x0`)
1. Download the appropriate `.bin` file for your board from this repository.
2. Open **Google Chrome** or **Microsoft Edge** and go to [ESP Web Tool](https://espressif.github.io/esptool-js/).
3. Connect your board via USB, click **Connect**, and choose your COM port.
   > **ESP32-C3 Tip:** If the port doesn't respond, hold **BOOT**, press and release **RESET**, then release **BOOT**.
4. *(Optional)* Click **Erase Flash** for a clean install.
5. Set **Flash Address** to `0x0`, choose your `.bin` file, and click **Program**.
6. Reset or replug the board once programming reaches `100%`.

---

## 🔌 Hardware Pin Connections

### 1. ESP32 DevKit (30-Pin & 38-Pin)

| Component / Keypad Line | ESP32 GPIO Pin | Notes |
| :--- | :--- | :--- |
| **Keypad Row 1** | `GPIO [XX]` | |
| **Keypad Row 2** | `GPIO [XX]` | |
| **Keypad Row 3** | `GPIO [XX]` | |
| **Keypad Row 4** | `GPIO [XX]` | |
| **Keypad Col 1** | `GPIO [XX]` | |
| **Keypad Col 2** | `GPIO [XX]` | |
| **Keypad Col 3** | `GPIO [XX]` | |
| **Keypad Col 4** | `GPIO [XX]` | |
| **Keypad Col 5** *(if 4x5)* | `GPIO [XX]` | |
| **I2C LCD SDA** *(optional)* | `GPIO 21` | Default ESP32 I2C SDA |
| **I2C LCD SCL** *(optional)* | `GPIO 22` | Default ESP32 I2C SCL |
| **VCC / GND** | `3.3V / 5V & GND` | Power supply |

### 2. ESP32-C3 SuperMini

| Component / Keypad Line | ESP32-C3 GPIO Pin | Notes |
| :--- | :--- | :--- |
| **Keypad Row 1** | `GPIO [XX]` | |
| **Keypad Row 2** | `GPIO [XX]` | |
| **Keypad Row 3** | `GPIO [XX]` | |
| **Keypad Row 4** | `GPIO [XX]` | |
| **Keypad Col 1** | `GPIO [XX]` | |
| **Keypad Col 2** | `GPIO [XX]` | |
| **Keypad Col 3** | `GPIO [XX]` | |
| **Keypad Col 4** | `GPIO [XX]` | |
| **IR Receiver** *(if applicable)* | `GPIO [XX]` | |
| **VCC / GND** | `3.3V / 5V & GND` | Power supply |

---

## 🌐 Wi-Fi Setup & Navigation

1. **First-Time Boot (AP Mode):** Connect your phone or PC to the Wi-Fi hotspot broadcast by the board.
2. **Open the Web Portal:** A captive portal usually opens automatically; if not, visit `http://192.168.4.1` in your browser.
3. **Connect to Your Home Router:** Enter your home Wi-Fi **SSID** and **Password**, then save. After rebooting on your home network, you can access the controller interface from any device on the same Wi-Fi network to control SongHub.

---

## 🔑 How to Register Your Serial / Activation Key

1. Open the controller's web interface (`http://192.168.4.1` in AP mode, or its local IP on your router).
2. Go to the **Registration / Activation** section.
3. Copy your unique **Device Serial / Hardware ID**.
4. Send your Device Serial ID to the developer to get your activation key.
5. Paste the activation key into the registration field and save—it will remain stored in the board's flash memory.

---

## 📩 Getting an Activation Key

To purchase or request an activation key, message me directly on Facebook:

* **Developer:** AldenM
* **Facebook:** [Message AldenM on Facebook](https://www.facebook.com/Arneljreasybuild) *(replace with your link)*

---

## ⚠️ Disclaimer

* **Personal Use Only:** Compiled `.bin` files and web flasher builds are for personal use only. Do not sell, redistribute, or claim this firmware as your own.
* **Hardware Risk:** Flash at your own risk and verify your board type and wiring before powering on. The developer is not responsible for bricked devices or damaged hardware.
* **Anti-Tampering:** Bypassing activation, extracting source code, or modifying compiled firmware is strictly prohibited.
