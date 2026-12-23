# Wireless Networking and Wi-Fi Security

## 802.11 basics

Wi-Fi uses IEEE 802.11 radio links. A basic infrastructure network has stations, an access point (AP), a distribution system and a service set identifier (SSID). BSSID identifies a radio interface, often represented by a MAC address. Channels and bands (2.4 GHz, 5 GHz, 6 GHz depending on equipment/regulation) affect range, congestion and supported features. Roaming, channel width, antenna placement and interference influence performance.

## Authentication and encryption

- Open networks provide no link-layer encryption; captive portals do not create encryption by themselves.
- WPA2-Personal commonly uses a pre-shared passphrase and CCMP/AES.
- WPA2-Enterprise uses 802.1X/EAP with an authentication server, often RADIUS.
- WPA3-Personal uses SAE and improves resistance to offline dictionary attacks compared with legacy PSK handshake design.
- WPA3-Enterprise supports stronger enterprise security profiles.
- Protected Management Frames (802.11w/PMF) protect selected management frames and are required in WPA3 deployments.

Use long unique passphrases, modern WPA2/WPA3 modes, firmware updates, guest isolation, protected management frames and enterprise identity where practical. Disable WEP, WPA and TKIP. WPS PIN mechanisms can weaken security; disable WPS where not required.

## Threats

Evil-twin APs imitate legitimate SSIDs; rogue APs bypass managed controls; deauthentication abuse disrupts clients; weak PSKs can be guessed; captive portals can be spoofed; clients may auto-join unsafe networks; management interfaces may be exposed; and poorly isolated guest devices can reach internal systems.

## Defensive administration

Maintain AP inventory and approved configurations; use unique administrator credentials; secure controller management; segment guest/IoT/corporate networks; use 802.1X with certificate validation when appropriate; detect rogue APs; monitor association and authentication failures; update firmware; and review vendor advisories.

## Safe inspection commands

Linux:

```bash
nmcli device status
nmcli connection show
ip link
sudo iw dev
```

Windows:

```powershell
netsh wlan show interfaces
netsh wlan show drivers
netsh wlan show networks mode=bssid
```

These inspect the local system. Active wireless security testing must use your own AP and clients or an explicitly authorised lab. Do not capture, deauthenticate, crack or probe neighbours' or public Wi-Fi networks.
