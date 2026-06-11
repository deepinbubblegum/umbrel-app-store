# Hyperzens Umbrel App Store

[ภาษาไทย (Thai)](README_TH.md) | [English](README.md)

A custom community app store for [Umbrel (umbrelOS)](https://umbrel.com) that provides specialized packages for trading and automation on ARM64 devices (like the Raspberry Pi 5).

---

## 🚀 How to Add the App Store to Umbrel

To add this community app store to your Umbrel:

1. Open your Umbrel dashboard in a web browser.
2. Go to the **App Store**.
3. Click on the **Settings** icon (or scroll to the bottom / click "Add app store" depending on your umbrelOS version).
4. Enter the following App Store URL:
   ```text
   https://github.com/deepinbubblegum/umbrel-app-store
   ```
5. Click **Add**. The Hyperzens App Store will now appear as an available source, allowing you to install **MetaTrader 5**.

---

## 📈 MetaTrader 5 App

This application runs the official Windows 64-bit MetaTrader 5 trading terminal directly on your Raspberry Pi (ARM64) inside a lightweight Docker container.

### Key Features
* **ARM64 Native-like Speed:** Uses **Hangover** (Wine + FEX-Emu emulator) to execute x64 Windows instructions on ARM64 processors.
* **Web GUI Access:** Access the fully functional MT5 desktop environment in any browser via **KasmVNC** (with low-latency screen rendering).
* **Python API Bridge:** Exposes MT5's Python API to your local network via `mt5linux` on port `18812`.
* **Data Persistence:** Your login credentials, custom Expert Advisors (EAs), custom indicators, and chart layouts persist across container restarts.

---

## ⚠️ Critical Prerequisites (Raspberry Pi 5)

> [!IMPORTANT]
> **This app requires a 4 KB page-size kernel.**
> By default, official Raspberry Pi OS / umbrelOS on the Raspberry Pi 5 boots a **16 KB page-size kernel** for performance optimization. However, Wine and FEX-Emu (used for translating x86_64 to ARM64) require 4 KB pages. You **must** switch to the 4 KB kernel, or the container will fail to start.

### How to Switch Raspberry Pi 5 to a 4 KB Kernel:

1. **SSH into your Umbrel:**
   ```bash
   ssh umbrel@umbrel.local
   ```
   *(Or replace `umbrel.local` with your Umbrel's IP address)*

2. **Open the boot configuration file:**
   ```bash
   sudo nano /boot/firmware/config.txt
   ```
   *(Note: On older installations, this file might be located at `/boot/config.txt`)*

3. **Modify the configuration:**
   Scroll to the end of the file or find the `[all]` section, and add the following line:
   ```text
   kernel=kernel8.img
   ```

4. **Save and Exit:**
   * Press `Ctrl + O` then `Enter` to save.
   * Press `Ctrl + X` to exit.

5. **Reboot your Raspberry Pi:**
   ```bash
   sudo reboot
   ```

6. **Verify the change:**
   After the system reboots, SSH back in and run:
   ```bash
   getconf PAGESIZE
   ```
   * If the output is **`4096`**, you have successfully switched to the 4 KB kernel.
   * If it is `16384`, it is still running on the 16 KB kernel. Double-check your `/boot/firmware/config.txt` edits.

---

## ⏱️ Initial Setup & First Run

* **Patience is required:** On the very first start, the container will automatically download and install MetaTrader 5 inside the Wine environment.
* **Timeframe:** This process takes approximately **10 minutes** to complete.
* **Note:** During this time, the web interface might show a black screen or the setup progress. Please do not restart the container or close the installer.

---

## 📂 Data & Directory Structure

To install custom **Expert Advisors (EAs)**, **Indicators**, or **Scripts**, you can copy them directly into the persisted Wine directory on your Umbrel host:

* **Host path:** `/home/umbrel/umbrel/app-data/hyperzens-metatrader-5/data/wine`
* **Equivalent Windows path inside the container:** `C:\Users\trader\AppData\Roaming\MetaQuotes\Terminal\...` (inside Wine's `drive_c`)

Simply copy your `.ex5` or `.mq5` files to the appropriate subfolder inside the host path and restart the app (or refresh the Navigator in MT5).

---

## 🐍 Python API Integration (`mt5linux`)

The app runs an `mt5linux` bridge on port `18812`. This allows you to write Python trading algorithms on your local computer (e.g., your laptop) and control the MT5 instance running on your Umbrel.

### 1. Client-Side Installation
Run the following commands on your client machine (your computer):
```bash
pip install mt5linux rpyc==5.2.3
```

> [!WARNING]
> **Strict Version Check:** You **must** install `rpyc==5.2.3`. Other versions of `rpyc` may fail to communicate with the container due to protocol mismatches.

### 2. Python Usage Example
```python
from mt5linux import MetaTrader5

# Connect to the MT5 bridge on your Umbrel
# Replace 'umbrel.local' with your Umbrel's IP or hostname if needed
mt5 = MetaTrader5(host='umbrel.local', port=18812)

# Initialize the connection
if mt5.initialize():
    print("Successfully connected to MetaTrader 5 on Umbrel!")
    
    # Get terminal configurations
    terminal_info = mt5.terminal_info()
    print(f"Terminal Build: {terminal_info.build}")
    
    # Get active account details
    account_info = mt5.account_info()
    if account_info is not None:
        print(f"Account Login: {account_info.login}")
        print(f"Balance: {account_info.balance} {account_info.currency}")
    else:
        print("No account logged in. Please log in using the Web GUI.")
        
    # Example: Copy the last 5 1-minute bars for EURUSD
    rates = mt5.copy_rates_from_pos("EURUSD", mt5.TIMEFRAME_M1, 0, 5)
    print("\nRecent EURUSD Rates:")
    for rate in rates:
        print(rate)
        
    # Always shutdown the connection when finished
    mt5.shutdown()
else:
    print("Connection failed, error code:", mt5.last_error())
```

---

## 🔒 Security Notice

> [!CAUTION]
> The Python API bridge on port **`18812`** does not have authentication enabled. Anyone on your local network (LAN) can send commands to control your MetaTrader 5 terminal, place trades, and access account balances.
> * **DO NOT** expose port `18812` to the public internet (do not port-forward it on your router).
> * Only run this on a trusted local network.
