# Privacy Policy - Universal Gamepad

**Effective date:** 2026-12-05

Universal Gamepad is a local-network controller app. This policy explains what
data it handles. Short version: **we do not collect anything.**

## 1. No data collection

- No account or sign-up.
- No analytics, no crash reporting, no advertising SDKs.
- No telemetry is sent to the developer or to any third party.
- The app contains no trackers.

## 2. Where your input data goes

Touch and gyroscope input is packaged into small UDP packets and sent **only to
the PC receiver you explicitly connect to**, on your local Wi-Fi network. The
packets contain gamepad state only (stick positions, button states, trigger
values, gyroscope rate). They never leave your LAN and are not stored by the
app or the receiver.

## 3. Permissions used

| Permission | Why |
| --- | --- |
| `INTERNET` | UDP communication with the PC receiver on your local network |

The app does not request access to your contacts, storage, camera, microphone,
or location.

## 4. Settings stored on your device

Preferences such as the last PC IP address, port, stick deadzone and gyro
sensitivity are stored locally on the phone (shared preferences) and never
transmitted anywhere except inside the normal connection handshake on your LAN.

## 5. Children

The app does not knowingly collect any personal information from anyone,
including children under 13.

## 6. Changes

If this policy changes, the updated version will be published in this
repository with a new effective date.

## 7. Contact

Open an issue at <https://github.com/Alsabithvahab/universal-gamepad/issues>.
