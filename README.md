# USBWeasel

<p align="center">
  <img src="assets/logo.png" alt="USBWeasel logo" width="220">
</p>

USBWeasel transforms the LilyGO T-Dongle S3 (ESP32-S3) into a portable HID and BLE automation toolkit. Once flashed, the dongle spins up its own Wi-Fi access point and hosts a browser dashboard where you can launch keyboard payloads, move the mouse, trigger media keys, manage SD card files, and probe nearby BLE devices straight from your phone or laptop.

## What You Can Do
- **Live HID control**: Send keystrokes, combos, mouse moves, clicks, and scroll events through the TinyUSB stack.
- **Payload automation**: Run inline or stored DuckyScript payloads with support for media tokens and shorthand commands.
- **Curated macros**: Inject prebuilt Windows/macOS/Linux examples and tweak them before execution.
- **Media panel**: Fire consumer-control hotkeys for play/pause, track changes, and volume adjustments.
- **File manager**: Browse, upload, download, or delete payloads on the microSD card from the web UI.
- **Network & BLE tools**: Maintain the SoftAP while joining other Wi-Fi networks, scan BLE advertisements, and initiate connections with the correct address type.

## What’s Included
- `firmware/bootloader.bin`
- `firmware/partitions.bin`
- `firmware/firmware.bin`


## Flashing (Windows GUI)
1. **Install Espressif Flash Download Tool**  
   Download the latest zip from the [Espressif support page](https://www.espressif.com/en/support/download/other-tools), extract it, and launch `flash_download_tool.exe`.
2. **Choose the chip profile**  
   In the launcher select *ESP32* → *ESP32-S3* → *Develop* → *DownloadTool*.
3. **Put the dongle in download mode**  
   Connect the T-Dongle S3 via USB-C, hold **BOOT**, plug the device into your computer, then release **BOOT**. Note the new COM port (e.g., `COM7`).
4. **Load the binaries**  
   Tick three rows and point them to the files in `firmware/`:  
   - `0x1000` → `bootloader.bin`  
   - `0x8000` → `partitions.bin`  
   - `0x10000` → `firmware.bin`  
   Check **DoNotChgBin**, select the COM port, and set baud to `921600` (drop to `460800` if the link is unstable).
5. **Flash the board**  
   Click **START** and wait for the progress bar to finish.
6. **Boot USBWeasel**  
   Unplug the USBWeasel and plug it back in. The dongle immediately starts the `USBWeasel` Wi-Fi AP (password `usbweasel`). Browse to `http://192.168.4.1/` to open the control portal.

## Alternative CLI (macOS / Linux / Windows)
Install Espressif’s command-line tooling (`pip install esptool` or PlatformIO Core) and run:

```bash
esptool.py --chip esp32s3 --port <SERIAL_PORT> --baud 921600 write_flash -z \
  0x1000 firmware/bootloader.bin \
  0x8000 firmware/partitions.bin \
  0x10000 firmware/firmware.bin
```

Replace `<SERIAL_PORT>` with your port path (e.g., `/dev/ttyACM0`, `/dev/tty.usbmodem1101`, or `COM7`).

## After Flashing
1. Connect a device to the `USBWeasel` access point (password `usbweasel`).
2. Browse to `http://192.168.4.1/`.
3. Use the web portal to launch scripts, send HID events, explore BLE, or manage SD card files.

## License & Contributions
USBWeasel is released under the [PolyForm Noncommercial License 1.0.0](LICENSE), with the required notice documented in [`NOTICE`](NOTICE). You are welcome to file issues and submit pull requests; by contributing you agree that your changes are provided under the same license so they remain noncommercial for everyone. The project owners retain all commercial rights, including the option to ship devices with this firmware.


## Roadmap
1. I have one with a screen on the way. Once that gets here I will add screen functions. Things like flashing a big red "DO NOT REMOVE" label or displaying system stats.
2. More to come...

## Screenshots
![Main Dashboard](assets/screenshots/maindashboard.png)

![HID Controls](assets/screenshots/hid-controls.png)

![Wi-Fi Scanner](assets/screenshots/wifi-scanner.png)

![BLE Scanner](assets/screenshots/ble-scanner.png)

![Task Scheduling](assets/screenshots/tasks.png)

![SD Card Manager](assets/screenshots/sdcard.png)
