# RootWay

[العربية](README.ar.md)

A proxy client for Android that works as a VPN, without root. It sends the traffic of the apps on the device through a server you choose, including an inspection proxy on your computer for testing your own apps.

<p>
  <img src="docs/images/home.png" width="260" alt="Home screen, connected (Arabic)">
  <img src="docs/images/settings.png" width="260" alt="Settings screen (Arabic)">
</p>

## Features

- **Protocols:** Shadowsocks (with simple-obfs and v2ray-plugin options), ShadowsocksR, SOCKS5, HTTP and HTTPS proxies
- **Import:** QR code (camera or image), clipboard, `ss://` and `ssr://` links, manual input
- **Subscriptions:** link lists, Base64 and SIP008 over HTTPS, with a daily refresh when the app opens
- **Routing:** custom domain and IP rules, plus smart routing that connects directly to sites in a chosen country
- **Custom DNS:** an IP address or a DNS-over-HTTPS URL
- **Status:** checks that the proxy really answers, and restarts the engine if it stops
- **Quick Settings tile** to connect and disconnect (Android 7 and newer)
- **Languages:** English and Arabic, light and dark themes
- **No ads or analytics.** Servers and passwords are stored encrypted with a key in the Android Keystore.

RootWay does not provide or sell proxy servers.

## Requirements

Android 6.0 (API 23) or newer, on ARM or Intel/AMD devices and emulators (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`).

## Install

1. Open the **Releases** page of this repository and download one file:
   - `RootWay-1.0.4-arm64.apk` (smaller) for most modern phones
   - `RootWay-1.0.4.apk` for every supported device, if you are not sure
2. Open it on the phone and allow installation from this source when Android asks.

## Usage

1. Open **Proxies**, tap **+** and add a server.
2. Select it, go to **Home** and tap the large button.
3. Accept Android's VPN request the first time.

If you change the server or the rules while connected, tap **Reconnect to apply changes**.

### Inspecting traffic with a proxy on your computer

Only inspect apps and devices that you own or are authorized to test.

1. On the computer, make your inspection proxy listen on its LAN address, not only on 127.0.0.1, for example on port `8080`.
2. In RootWay, type that address and port in the **Inspection proxy** card on the Home screen and tap **Connect to proxy**. Both devices must be on the same network. RootWay checks that the proxy answers before it connects.
3. Install the proxy's CA certificate on the device to read HTTPS content. Without it, turn off **Send HTTPS to the proxy**: apps keep working, and the proxy sees only unencrypted HTTP.

What to expect:

- Since Android 7, most apps do not trust certificates added by the user. Allow them in a debug build with a [network security configuration](https://developer.android.com/privacy-and-security/security-config), or use a rooted test device with the certificate in the system store.
- Apps that pin their certificates refuse the connection.
- HTTP proxies cannot carry UDP. RootWay blocks that traffic instead of letting it bypass the proxy.
- Local network servers are also reached through the inspection proxy. With other proxies they are reached directly, unless you add a custom rule.

## Testing status

| Area | Status |
|---|---|
| Shadowsocks, TCP and UDP | Tested on Android 14 (emulator) |
| HTTP proxy | Tested on Android 13 and 14 (emulators) |
| SOCKS5, TCP | Tested on Android 14 (emulator) |
| SOCKS5, UDP | Did not work in the test setup; not confirmed |
| ShadowsocksR | Configuration accepted by the engine; no live connection tested |
| Link and subscription parsing | Unit tests |
| Android 6 to 12, 15 and 16 | Supported, not tested |
| 32-bit and Intel/AMD devices | Supported, not tested |
| Subscription download, QR scanning | Not tested |

Reports from physical devices are welcome.

## Third-party components

| Component | License |
|---|---|
| [mihomo v1.19.35](https://github.com/MetaCubeX/mihomo/tree/v1.19.35) (unmodified, runs as a separate process) | [GPL-3.0](licenses/GPL-3.0.txt) |
| [meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) (`geoip.metadb`) | [GPL-3.0](licenses/GPL-3.0.txt) |
| [ZXing Android Embedded](https://github.com/journeyapps/zxing-android-embedded) | Apache-2.0 |
| AndroidX and Jetpack Compose | Apache-2.0 |
