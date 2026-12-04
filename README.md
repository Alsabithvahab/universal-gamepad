# Universal Gamepad

Turn your Android phone into a wireless **Xbox-style gamepad** for your PC.

Touch sticks, ABXY, D-pad, analog triggers, shoulder buttons and **gyro steering** - streamed as tiny UDP packets over your local Wi-Fi to a small Python receiver that injects them into Windows through the [ViGEmBus](https://vigem.org) driver. Any game then sees a **real Xbox 360 controller**.

> Inspired by [GyroPad](https://github.com/BilalShakoor/Gyropad) - rebuilt from scratch with an open protocol and a different look: the **Ember** theme (charcoal `#0B0D12` + ember orange `#FF5C38` + amber `#FFB84D`), instead of GyroPad's blue/cyan.

```
+----------------+   UDP 44-byte packets @ 60 Hz    +------------------------+
|  Phone app     | -------------------------------->|  PC receiver (Python)  |
|  (Flutter)     |   sticks - buttons - triggers    |  ViGEmBus driver       |
|  touch + gyro  | <--------------------------------|  virtual Xbox 360 pad  |
+----------------+   discovery / keepalive replies  +-----------+------------+
                                                                  |
                                                                  v
                                                     any PC game sees a real
                                                     Xbox 360 controller
```

## Features

- **Auto-discovery** - the app broadcasts on your Wi-Fi and lists running receivers; manual IP entry as fallback
- **60 Hz input streaming** - compact binary protocol (44 bytes/packet) with sequence numbers and checksums
- **Full Xbox layout** - dual sticks with deadzone + response curve, ABXY diamond, D-pad, analog trigger strips (drag down), LB/RB, Guide/View/Menu
- **Gyro steering** - tilt your phone like a steering wheel for racing games (yaw rate mapped to the left stick)
- **Tuning built in** - stick deadzone and gyro sensitivity sliders, persisted on the phone
- **Haptic feedback** on every press

## Repo layout

| Path | What it is |
| --- | --- |
| `phone/` | Flutter app - the controller (Android) |
| `pc/receiver.py` | Python receiver - runs on Windows, creates the virtual controller |
| `docs/PRIVACY_POLICY.md` | Privacy policy |

## Quick start - PC (Windows 10/11)

1. Install the **ViGEmBus driver** (one time): download the setup from
   [github.com/nefarius/ViGEmBus/releases](https://github.com/nefarius/ViGEmBus/releases) and run it.
2. Install the Python package:

   ```bat
   pip install -r pc/requirements.txt
   ```

3. Run the receiver:

   ```bat
   python pc/receiver.py
   ```

   It prints your PC IP addresses and waits on **UDP port 5555**.
4. Allow Python through Windows Firewall for **private networks** when asked (or open the port manually):

   ```bat
   netsh advfirewall firewall add rule name="Universal Gamepad" dir=in action=allow protocol=UDP localport=5555
   ```

Useful flags:

```bat
python pc/receiver.py --port 5555            # change UDP port
python pc/receiver.py --deadzone 0.08        # extra PC-side deadzone (phone already applies one)
python pc/receiver.py --no-invert-y          # only if sticks feel vertically inverted in a game
python pc/receiver.py --list-buttons         # print the bit -> button mapping
```

## Quick start - phone (Android)

```bash
cd phone
flutter pub get
flutter run            # or: flutter build apk --release
```

For release builds, make sure the Internet permission is present in
`phone/android/app/src/main/AndroidManifest.xml` (the debug manifest already includes it):

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

## Pairing

1. Phone and PC on the **same Wi-Fi network** (router must not have client isolation on).
2. Start `receiver.py` on the PC.
3. Open the app - discovered receivers appear automatically. Tap one, or type the PC IP manually and press **Connect & play**.
4. The controller screen opens; the game sees an Xbox 360 controller immediately.

## Controls

| Control | Action |
| --- | --- |
| Left stick (L) | Left analog stick |
| Right stick (R) | Right analog stick |
| ABXY diamond | Face buttons - Y top, A bottom, X left, B right (Xbox layout) |
| D-pad | Directional pad |
| LT / RT strips | Analog triggers - touch and **drag down** to pull |
| LB / RB | Shoulder buttons |
| Center: gamepad icon | Guide (home) |
| Center: crop / menu icons | View (Back) / Menu (Start) |
| Rotate icon (top right) | Toggle **gyro steering** - tilt the phone to steer |

## Protocol (phone -> PC, UDP)

44 bytes per packet, little endian:

| Bytes | Type | Field |
| --- | --- | --- |
| 0-3 | ASCII | Magic `UGP1` |
| 4-7 | u32 | Sequence number |
| 8-31 | 6 x f32 | LX, LY, RX, RY, LT, RT (+x = right, +y = up, triggers 0..1) |
| 32-33 | u16 | Buttons bitmask |
| 34-39 | 3 x i16 | Gyro z rate (deg/s x 100), reserved x2 |
| 40 | u8 | Flags (bit 0 = gyro steering active) |
| 41 | u8 | Reserved |
| 42-43 | u16 | Checksum: sum of bytes 0-41 mod 65536 |

Button bits: `0` A, `1` B, `2` X, `3` Y, `4` LB, `5` RB, `6` Back, `7` Start, `8` Guide, `9` L3, `10` R3, `11` D-Up, `12` D-Down, `13` D-Left, `14` D-Right.

Control packets (ASCII): `UGP-DISCOVER` -> `UGP-RECEIVER\|<hostname>\|<version>` (discovery reply), `UGP-HELLO` -> `UGP-WELCOME\|<hostname>` (handshake + 1 Hz keepalive).

## Troubleshooting

| Problem | Fix |
| --- | --- |
| No receivers found | Start `receiver.py`; allow it through the firewall; confirm both devices are on the same network; then use manual IP |
| Connect fails | Check IP/port; try `python receiver.py --port 5556` if 5555 is busy |
| Game sees no controller | ViGEmBus driver is not installed - see Quick start step 1 |
| Sticks inverted in a game | Run the receiver with `--no-invert-y` |
| Input lag | Move the router closer; 5 GHz Wi-Fi helps; keep the phone screen on |

## Roadmap

- L3/R3 stick clicks
- Rumble feedback (ViGEm -> phone)
- Per-game profiles and mapping presets
- USB-tethering mode (zero-latency fallback)
- GitHub Releases with an auto-updating landing page (GyroPad-style distribution)

## Privacy

No accounts, no servers, no analytics - input stays on your local network.
See [docs/PRIVACY_POLICY.md](docs/PRIVACY_POLICY.md).

## License

[MIT](LICENSE)
