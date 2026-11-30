# ESP Buttons – SongHub Karaoke Controller Firmware (v9.12)

Official compiled firmware for **ESP Buttons**, a custom hardware keypad and controller designed for the **SongHub** karaoke application.

You can install the firmware either through the **One-Click Web Flasher** or by manually flashing the pre-merged `.bin` binary starting at memory address `0x0`.

---

## ⚡ One-Click Web Flasher

You don't need to install Arduino IDE or local flashing tools to use this!

1. Plug your **ESP32** or **ESP32-C3** into your computer using a data-capable USB cable.
2. Open **Google Chrome** or **Microsoft Edge**.
3. Go to the Web Flasher page: [**Click Here to Flash**](https://ryusukilight.github.io/esp-buttons-firmware-Songhub-4x5/flash.html)
4. Click the **CONNECT & INSTALL** button, select your board's COM port, and follow the on-screen prompt.
5. Once complete, press **RESET (`EN`)** on your board (or unplug and replug the USB cable).

---

## 📦 Manual `.bin` Download & Flashing

If you prefer to download and flash the compiled `.bin` file directly, each binary in this repository is a merged, all-in-one image (bootloader, partitions, and application combined) that flashes at offset `0x0`.

### Available Firmware Files
- **ESP32-C3 SuperMini:** `ESP32_C3_4x5DualMode01.bin`
- **ESP32 DevKit (30-Pin / 38-Pin):** `ESP32_38_4x5DualMode01.bin`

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

Both boards use a **4x5 matrix keypad** (`4` rows × `5` columns) and an optional **16x2 I2C LCD** (`0x27`).

### 1. ESP32 DevKit (30-Pin & 38-Pin)

| Component / Keypad Line | ESP32 GPIO Pin | Notes |
| :--- | :--- | :--- |
| **Keypad Row 1** | `GPIO 13` | |
| **Keypad Row 2** | `GPIO 14` | |
| **Keypad Row 3** | `GPIO 27` | |
| **Keypad Row 4** | `GPIO 26` | |
| **Keypad Col 1** | `GPIO 25` | |
| **Keypad Col 2** | `GPIO 33` | |
| **Keypad Col 3** | `GPIO 32` | |
| **Keypad Col 4** | `GPIO 18` | |
| **Keypad Col 5** | `GPIO 19` | |
| **I2C LCD SDA** *(optional)* | `GPIO 21` | Default ESP32 I2C SDA |
| **I2C LCD SCL** *(optional)* | `GPIO 22` | Default ESP32 I2C SCL |
| **VCC / GND** | `3.3V / 5V & GND` | Power supply |

### 2. ESP32-C3 SuperMini

| Component / Keypad Line | ESP32-C3 GPIO Pin | Notes |
| :--- | :--- | :--- |
| **Keypad Row 1** | `GPIO 0` | |
| **Keypad Row 2** | `GPIO 1` | |
| **Keypad Row 3** | `GPIO 3` | |
| **Keypad Row 4** | `GPIO 4` | |
| **Keypad Col 1** | `GPIO 5` | |
| **Keypad Col 2** | `GPIO 10` | |
| **Keypad Col 3** | `GPIO 20` | |
| **Keypad Col 4** | `GPIO 21` | |
| **Keypad Col 5** | `GPIO 2` | |
| **I2C LCD SDA** *(optional)* | `GPIO 6` | |
| **I2C LCD SCL** *(optional)* | `GPIO 7` | |
| **VCC / GND** | `3.3V / 5V & GND` | Power supply |

---

## 🌐 Wi-Fi Setup & Finding Your Device ID

The board always starts its local setup Wi-Fi hotspot on boot so you can open the web control panel and find your **Device ID (HWID)**:

1. **Power On the Board:** Plug in your ESP32 or ESP32-C3 via USB or your power supply and wait a few seconds for it to boot.
2. **Connect to the ESP Local Wi-Fi:**
   - Open **Wi-Fi Settings** on your phone, tablet, or PC.
   - Connect to Wi-Fi network: **`EBJRemote`**
   - Enter Wi-Fi password: **`EBJ12345`**
3. **Open the Setup Page:**
   - Open Chrome or Edge and go to:
     ```text
     [http://192.168.4.1](http://192.168.4.1)
     ```
4. **Find Your Device ID (HWID):**
   - If the device is not yet activated, the **Device Registration** screen appears automatically and shows your 16-character **Device ID (HWID)** (it is also shown on line 2 of the LCD when unactivated, or in Serial Monitor at `115200` baud).
   - If the modal is closed, click **Register** in the top bar to view your **Device ID (HWID)**.
5. **Connect to Your Home Router (for Wi-Fi / WebSocket Mode):**
   - Click **⚙ Settings** in the top bar.
   - Under **Home Wi-Fi**, click **📡 Scan Nearby Networks** (or type your **SSID** and **Password** manually), then click **Save & Connect (no reboot)**.
   - Once connected to your router, you can also open the board's assigned router IP address from any device on the same network.

---

## 🎮 Remote & Controller Setup (SongHub)

The controller supports two operating modes (**Wi-Fi Mode** via WebSocket to SongHub, and **Bluetooth Mode** via BLE Keyboard), which you can switch on the keypad during the 10-second boot prompt or inside **⚙ Settings**:

- **Press `0` during boot** (when LCD shows `0:Mode  9:BLE Sec`): Toggles between **Wi-Fi Mode** (`wifi`) and **Bluetooth Mode** (`ble`) and saves to flash.
- **Press `9` during boot**: Toggles BLE security between **Secured (PIN `123456`)** and **Unsecured (Just Works)** and saves to flash.

### A. Wi-Fi Mode (SongHub WebSocket)
1. Wire your 4x5 matrix keypad (and optional I2C LCD) using the pin table above with a common **GND**.
2. Connect the ESP board to your home Wi-Fi in **⚙ Settings > Home Wi-Fi**.
3. Under **⚙ Settings > SongHub Host**, enter:
   - **Host IP Address:** Your SongHub host PC/device IP (e.g., `192.168.1.5`)
   - **Port:** `48080` *(default)*
   - **WebSocket Path:** `/` *(default)*
   - Click **Save & Connect**.
4. *(Optional)* Under **Soundboard IDs (sb_play — Wi-Fi Mode)**, set the sound IDs (`1`–`99`) for `L`, `O`, `A`, and `I`, then click **Save Soundboard IDs**.
5. **Keypad & Web Key Map (Wi-Fi Mode):**
   - `0`–`9`: Enter song code (up to 6 digits)
   - `C`: Clear code / clear LCD message
   - `R`: Reserve entered song code
   - `P`: Insert entered code if typed, or Play/Pause if code is empty
   - `S`: Stop | `M`: Melody | `B`: BGV
   - `A` (Sound 1), `L` (Sound 2), `I` (Sound 3), `O` (Sound 4): Trigger configured soundboard IDs

### B. Bluetooth Mode (BLE Keyboard)
1. Switch mode to **Bluetooth Mode** (press `0` during boot or choose **Bluetooth Mode (BLE Keyboard)** in **⚙ Settings** and save).
2. Pair your PC/device to **`EBJRemote`** (or **`EBJRemote (Unact)`** before activation). If BLE security is enabled, enter PIN **`123456`**.
3. **Keypad & Web Key Map (BLE Mode):**
   - `0`–`9`: Types digits and updates the 6-digit display
   - `C`: Clears code and sends backspaces
   - `R`: Sends `ENTER` to reserve/confirm and clears code
   - `M`: Sends `F2` (Melody toggle) | `B`: Sends `F7` (Background toggle)
   - `P`: Media Play/Pause | `S`: Media Stop | `N`: Next Track | `V`: Prev Track
   - `+` / `-`: Volume Up / Volume Down

---

## 🔑 How to Register Your Serial / Activation Key

1. Connect to **`EBJRemote`** (`EBJ12345`) and open **`http://192.168.4.1`** (or open the board's home Wi-Fi IP).
2. Copy your **Device ID (HWID)** shown in the **Device Registration** box (or on the LCD when unactivated).
3. Send your **Device ID (HWID)** to the developer to get your `OK88-...` activation key.
4. Paste the key into the registration input, click **REGISTER DEVICE**, and wait for the board to reboot with activation saved in flash.

---

## 📩 Getting an Activation Key

To purchase or request an activation key, message me directly on Facebook:

- **Developer:** ArnelJr
- **Facebook:** [Electronicsbuilds by ArnelJr](https://www.facebook.com/Arneljreasybuild)
- **GitHub:** [Ryusukilight](https://github.com/Ryusukilight)

---

## ⚠️ Disclaimer

- **Personal Use Only:** Compiled `.bin` files and web flasher builds are for personal use only. Do not sell, redistribute, or claim this firmware as your own.
- **Hardware Risk:** Flash at your own risk and verify your board type and wiring before powering on. The developer is not responsible for bricked devices or damaged hardware.
- **Anti-Tampering:** Bypassing activation, extracting source code, or modifying compiled firmware is strictly prohibited.
