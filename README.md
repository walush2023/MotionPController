# Motion PController

![image](https://github.com/walush2023/MotionPController/blob/master/icon/logo.jpg)

Turn your phone into a wireless motion-sensing controller for your computer (Windows, macOS, Linux). Pair the `Motion PController` mobile app with this desktop companion to drive games, navigate Windows, and use the phone as a touchpad, air mouse, media remote, numeric keypad, or full Xbox 360 gamepad, all over your local Wi-Fi network.

No PC app at hand? On Android the mobile app also has an experimental **Bluetooth mode**: the phone pairs as a Bluetooth mouse, keyboard and media remote with Windows, macOS, iPad, Android tablets and TVs. See [Bluetooth mode](#bluetooth-mode-android-no-pc-app).

## Features

- **Virtual Xbox 360 gamepad**: emulated through [ViGEmBus](https://github.com/nefarius/ViGEmBus) using the [ViGEmClient](https://github.com/ViGEm/ViGEmClient) SDK, including rumble (large/small motor) feedback back to the phone.
- **Motion controllers**: motorcycle, flight yoke and flight stick, driven by the phone's gyroscope, accelerometer and magnetometer; the volume buttons work as clutch / brake / throttle.
- **Mouse control**: absolute and relative cursor movement, left/right click, drag, scroll wheel (vertical and horizontal).
- **Keyboard control**: any virtual key, plus built-in shortcuts for zoom, Action Center, Task View, app switching, virtual desktops, show desktop, and back navigation.
- **Media / launcher shortcuts**: play / pause, volume, and one-tap launch for YouTube, Netflix, and Disney+.
- **Text input**: send UTF-8 text from your phone directly to the focused window.
- **Pairing via QR code**: the desktop app shows a QR code with all of your PC's local IP addresses; the phone scans it to connect.
- **Multi-connection support**: up to 4 simultaneous controllers, each backed by its own virtual gamepad.
- **System tray integration**: minimize to tray, auto-launch at Windows startup, single-instance enforcement.

## Get started

### Installation

1. Download **Motion PController Desktop 3** from the [latest release](https://github.com/walush2023/MotionPController/releases/latest):
   - **Windows 10/11**: `…_x64-setup.exe`. If SmartScreen shows "Windows protected your PC", click **More info** and **Run anyway**. Gamepad and motion modes need the [ViGEmBus driver](https://github.com/nefarius/ViGEmBus/releases/latest); the app shows the link if it is missing.
   - **macOS 11+** (Apple silicon and Intel): `…_universal.dmg`, signed and notarized. Allow the app in *System Settings › Privacy & Security › Accessibility*. Gamepad and motion modes are not available on macOS yet.
   - **Linux**: `.deb` / `.rpm` (sets up `/dev/uinput` access; log out and in once) or the `.AppImage`.

   Version 3 is a rewrite in Rust + Tauri. The C# source in this repository is the previous Windows-only version (v2.0).
2. Install the **Motion PController** mobile app:
   - Android: [Google Play](https://play.google.com/store/apps/details?id=com.walush.motion_pcontroller)
   - iPhone / iPad: [App Store](https://apps.apple.com/app/id6447354433)

[<img src="https://github.com/walush2023/MotionPController/blob/master/icon/qr.png" width="180">](https://github.com/walush2023/MotionPController/releases/latest)

### Mobile usage (Wi-Fi)

1. Connect your phone and PC to the same network.
2. Launch `Motion PController` on your PC: a QR code with your PC's local IPs appears.
3. In the mobile app, tap **Scan QR code** and point the camera at the QR code.
4. Next time, tap **Connect to "<PC name>"** to reconnect without scanning.
5. Open the side menu and pick a mode. Each mode has a help page (**i**) with animated instructions.

> ⚠️ Use a phone strap for every motion control. A dropped or flung phone can break or hurt someone.

### Bluetooth mode (Android, no PC app, experimental)

1. In the mobile app, tap **Bluetooth mode**. The phone becomes visible for pairing and shows its Bluetooth name.
2. On the computer, tablet or TV, open Bluetooth settings and pair with that name.
3. Pick the computer type (**Windows** or **macOS / iPad**) so touchpad gestures send the matching shortcuts (Task View / Mission Control, show desktop, app switcher, virtual desktops / Spaces, zoom).

Touchpad, Air Mouse, Media and Numpad work over Bluetooth. Gamepad and the motion controllers need this desktop app over Wi-Fi. Requires Android 9 or later; some phone makers disable the Bluetooth HID profile. Bluetooth mode is experimental: behaviour can differ between phones and hosts.

## Modes

| Mode | Wi-Fi (this app) | Bluetooth (Android, experimental) |
| --- | --- | --- |
| Touchpad (gestures, keyboard input) | ✓ | ✓ |
| Air mouse | ✓ | ✓ |
| Media controller | ✓ | ✓ (app shortcuts: Wi-Fi only) |
| Numeric keypad | ✓ | ✓ |
| Xbox 360 gamepad | ✓ | |
| Motorcycle / racing | ✓ | |
| Flight Simulator yoke & stick | ✓ | |

## Network

| Protocol | Port  | Purpose                                                          |
| -------- | ----- | ---------------------------------------------------------------- |
| TCP      | 7063  | Pairing handshake, machine-name exchange, rumble feedback to phone |
| UDP      | 7064  | Real-time input events (mouse, keyboard, gamepad, system)         |

Allow these ports (or `MotionPController.exe`) through Windows Firewall and any antivirus for private networks.

## Build from source

Requirements:

- Visual Studio 2019 or later with the **.NET desktop development** workload
- .NET Framework 4.7.2

```
git clone https://github.com/walush2023/MotionPController.git
cd MotionPController
# open MotionPController.sln in Visual Studio and build, or:
msbuild MotionPController.sln /p:Configuration=Release
```

Key dependencies (restored via NuGet):

- [Nefarius.ViGEm.Client](https://www.nuget.org/packages/Nefarius.ViGEm.Client/): Xbox 360 controller emulation
- [QRCoder](https://www.nuget.org/packages/QRCoder/): QR code generation
- [Costura.Fody](https://www.nuget.org/packages/Costura.Fody/): single-file assembly packaging

## Support development

The mobile app is free with ads. The one-time **Pro** upgrade inside the app removes ads, unlocks the High sensor rate without ads, and remembers the rate setting, and helps fund maintenance and updates.

## License

Copyright (c) Walush. All rights reserved.

Licensed under the [GPL](LICENSE.txt) license.
