# Wireless Security, Wi-Fi Threat Models and Defensive Assessment

## Wireless attack surface

Wireless networks expose radio interfaces beyond a physical cable boundary. Threats include rogue/evil-twin APs, weak passphrases, legacy encryption, WPS weaknesses, deauthentication/disruption, client auto-join behaviour, insecure enterprise EAP configuration, management-plane exposure and guest-network bridging.

## WPA2/WPA3

WPA2-Personal commonly authenticates with a pre-shared key and uses CCMP/AES. WPA2-Enterprise uses 802.1X/EAP and an authentication server. WPA3-Personal uses SAE, improving resistance to offline password guessing in common deployments. WPA3 also requires protected management frames (PMF) under its certification profiles. Avoid WEP, WPA/TKIP and weak WPS configurations.

## 802.1X and EAP

802.1X controls network access at a port using supplicant, authenticator and authentication server. EAP methods differ in credential/certificate handling. Validate server certificates and trust chains; improper supplicant configuration can expose credentials to rogue infrastructure. RADIUS carries AAA exchanges; secure its shared secrets and network path.

## Rogue access point detection

Use managed controller logs, wireless IDS/WIPS, AP inventory, BSSID/channel monitoring and physical validation. A matching SSID does not prove an AP is legitimate. Investigate vendor, signal, authentication method, wired uplink, location and certificate identity.

## Safe wireless review

Document SSID, BSSID, encryption mode, channel, client isolation, guest access, management access, firmware, enterprise authentication and coverage. Test only your own equipment or a designated lab with your own credentials. Do not deauthenticate, capture handshakes, crack credentials or probe public/neighbouring networks.

## Operational controls

Unique admin credentials, MFA for controller/cloud console, firmware updates, WPA3 or properly configured WPA2-Enterprise, PMF, guest segmentation, client isolation, certificate validation, disable unused WPS, monitor association events and review network access policy.
