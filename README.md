# MeshRelay Gateway

Android app that bridges a land mobile radio to a [MeshRelay](https://github.com/RyanR3/MeshRelay) push-to-talk server. Audio from MeshRelay users keys the radio, and radio traffic goes to the MeshRelay channel.

**Latest release: [MeshRelay Gateway V1.8](https://github.com/RyanR3/MeshRelayGateway-Releases/releases/latest)** (file `MeshRelayGateway-V1.8-release.apk`), on the [Releases](https://github.com/RyanR3/MeshRelayGateway-Releases/releases) page.

Supported radios:

- BTech UV-PRO over Bluetooth (one or two channels with dual watch)
- Siyata SD7 Radio Bridge (the app runs on the SD7 itself)

<p>
  <img src="Screenshot/gateway-connection.png" alt="Status and connection" width="300">
  <img src="Screenshot/gateway-options.png" alt="Options and security" width="300">
</p>

## Requirements

- Android 8.0 or later.
- A [MeshRelay Server](https://github.com/RyanR3/MeshRelayServer), v4.7.0 or later, with a radio (LMR) bridge set up for the gateway on its dashboard.

## Install

1. Download the APK from the latest release and install it on the gateway phone (or on the SD7).
2. Pick the radio type.
3. Scan the gateway's QR code from the server dashboard, or import a config file.
4. Switch the gateway on.

## What's new in V1.8

- **Refused sign-in:** when the server refuses the login, the gateway tries again every 15 minutes instead of every 30 seconds, so a wrong or disabled login can no longer lock the site's address out of the server. Start, or a new QR code, tries at once.
- **Signed out by the server:** the gateway shows the reason and tries again by itself (after 60 seconds, then every 15 minutes) instead of staying down until it is restarted.
- **Paused bridge:** when the bridge is paused on the dashboard the gateway stays connected, passes no audio in either direction, and resumes when the bridge is turned back on.
- **Server messages** (callsign in use, a session limit, server full) are shown on the status line.
- **Extended radio channels:** bridge channels 15000-19999 are accepted as well as 100-149.
- **No audio without a bridge:** in server mode nothing is passed to the radio or to the server until the server has confirmed the gateway's bridge.
- **Encrypted sign-in only:** the old sign-in is no longer tried.
- **Android:** targets Android 16 (API level 36).

V1.8 has passed its unit tests and its screens were checked on Android 17. It has not yet been tested with a server and a radio, and the SD7 radio type has not been field-tested. Please report results.

## Licence

MeshRelay Gateway is closed source. It is free to use, and you may redistribute unmodified copies of the published APK (for example in an app catalogue or MDM) as long as the licence and third-party notices go with it and no fee is charged for the app. See [LICENSE](LICENSE) for the full terms, including the warranty disclaimer.

MeshRelay Gateway uses open-source components under their own licences. See [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

## Source

This repository holds the released app only. The source code is not published at this time.
