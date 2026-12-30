# Awesome VPN, Router & Network Security

[日本語版はこちら / Japanese](README.ja.md)

A curated list of open-source tools for building and securing networks: VPNs, router and firewall operating systems, switching and SDN, intrusion detection, packet analysis, monitoring and automation. Every GitHub project is free and was actively maintained when the list was last refreshed. Archived projects and aggregators of free proxy nodes are not listed.

Badges show GitHub stats — ⭐ stars, latest release date (YYYY/MM/DD) and last commit — refreshed daily by [shvyac/b](https://github.com/shvyac/b).

## Contents

- [VPN Servers & Installers](#vpn-servers--installers)
- [VPN Software & Protocols](#vpn-software--protocols)
- [WireGuard, Mesh & Zero Trust](#wireguard-mesh--zero-trust)
- [Router & Firewall OS](#router--firewall-os)
- [Switching, SDN & Network Labs](#switching-sdn--network-labs)
- [Firewalls & Access Control](#firewalls--access-control)
- [Tunnels & NAT Traversal](#tunnels--nat-traversal)
- [Intrusion Detection & Network Security Monitoring](#intrusion-detection--network-security-monitoring)
- [Packet Capture & Traffic Analysis](#packet-capture--traffic-analysis)
- [Scanning & Reconnaissance](#scanning--reconnaissance)
- [Monitoring, Inventory & DNS](#monitoring-inventory--dns)
- [Network Automation & Source of Truth](#network-automation--source-of-truth)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [shvyac's awesome lists](#shvyacs-awesome-lists)

## VPN Servers & Installers

Self-hosted VPN servers and one-command installers.

- [wg-easy](https://github.com/wg-easy/wg-easy) ![](https://shvyac.github.io/b/wg-easy/wg-easy.svg) - WireGuard VPN with a web admin UI, easiest to run in Docker.
- [wireguard-install](https://github.com/angristan/wireguard-install) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/angristan/wireguard-install.svg) - WireGuard VPN server installer for Linux with simple client management.
- [openvpn-install](https://github.com/Nyr/openvpn-install) ![](https://shvyac.github.io/b/Nyr/openvpn-install.svg) - OpenVPN road-warrior installer for major Linux distributions.
- [openvpn-install](https://github.com/angristan/openvpn-install) ![](https://shvyac.github.io/b/angristan/openvpn-install.svg) - OpenVPN server installer with a hardened default configuration.
- [setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn) ![](https://shvyac.github.io/b/hwdsl2/setup-ipsec-vpn.svg) - IPsec/L2TP, Cisco IPsec and IKEv2 server in minutes, with client management scripts.
- [openvpn-install](https://github.com/hwdsl2/openvpn-install) ![](https://shvyac.github.io/b/hwdsl2/openvpn-install.svg) - OpenVPN installer with interactive setup and client management.
- [algo](https://github.com/trailofbits/algo) ![](https://shvyac.github.io/b/trailofbits/algo.svg) - Ansible-based personal VPN in the cloud (WireGuard and IKEv2), security-focused.

## VPN Software & Protocols

The VPN implementations themselves.

- [openvpn](https://github.com/OpenVPN/openvpn) ![](https://shvyac.github.io/b/OpenVPN/openvpn.svg) - The OpenVPN daemon.
- [easy-rsa](https://github.com/OpenVPN/easy-rsa) ![](https://shvyac.github.io/b/OpenVPN/easy-rsa.svg) - Simple shell-based CA utility for OpenVPN certificates.
- [openvpn3](https://github.com/OpenVPN/openvpn3) ![](https://shvyac.github.io/b/OpenVPN/openvpn3.svg) - C++ client library compatible with OpenVPN 2.x.
- [strongswan](https://github.com/strongswan/strongswan) ![](https://shvyac.github.io/b/strongswan/strongswan.svg) - IPsec-based VPN (IKEv2) for Linux and other platforms.
- [SoftEtherVPN](https://github.com/SoftEtherVPN/SoftEtherVPN) ![](https://shvyac.github.io/b/SoftEtherVPN/SoftEtherVPN.svg) - Cross-platform multi-protocol VPN (SSL-VPN, L2TP, OpenVPN, WireGuard and more).
- [amnezia-client](https://github.com/amnezia-vpn/amnezia-client) ![](https://shvyac.github.io/b/amnezia-vpn/amnezia-client.svg) - Self-hosted VPN client for desktop and mobile, with obfuscation options.
- [gluetun](https://github.com/passteque/gluetun) ![](https://shvyac.github.io/b/passteque/gluetun.svg) - Thin Docker container that routes other containers through a VPN client (OpenVPN/WireGuard).

## WireGuard, Mesh & Zero Trust

Identity-aware overlay networks and remote access built on WireGuard and similar tech.

- [tailscale](https://github.com/tailscale/tailscale) ![](https://shvyac.github.io/b/tailscale/tailscale.svg) - WireGuard-based mesh VPN with SSO and 2FA; the client is open source.
- [headscale](https://github.com/juanfont/headscale) ![](https://shvyac.github.io/b/juanfont/headscale.svg) - Open-source, self-hosted implementation of the Tailscale control server.
- [netbird](https://github.com/netbirdio/netbird) ![](https://shvyac.github.io/b/netbirdio/netbird.svg) - Zero-trust peer-to-peer network on WireGuard with a management plane.
- [netmaker](https://github.com/gravitl/netmaker) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/gravitl/netmaker.svg) - WireGuard-powered zero-trust networking platform for virtual networks across clouds, devices and infrastructure.
- [firezone](https://github.com/firezone/firezone) ![](https://shvyac.github.io/b/firezone/firezone.svg) - WireGuard-based remote access with identity-based policies.
- [pangolin](https://github.com/fosrl/pangolin) ![](https://shvyac.github.io/b/fosrl/pangolin.svg) - Self-hosted reverse proxy and VPN replacement with identity-aware access.
- [ZeroTierOne](https://github.com/zerotier/ZeroTierOne) ![](https://shvyac.github.io/b/zerotier/ZeroTierOne.svg) - Smart Ethernet switch for Earth: SD-WAN and peer-to-peer virtual LANs.
- [nebula](https://github.com/slackhq/nebula) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/slackhq/nebula.svg) - Scalable overlay networking tool focused on performance, simplicity and security.

## Router & Firewall OS

Open-source operating systems and distributions for routers, gateways and firewalls.

- [openwrt](https://github.com/openwrt/openwrt) ![](https://shvyac.github.io/b/openwrt/openwrt.svg) - Linux distribution for embedded routers (GitHub mirror).
- [luci](https://github.com/openwrt/luci) ![](https://shvyac.github.io/b/openwrt/luci.svg) - LuCI, the OpenWrt web configuration interface.
- [packages](https://github.com/openwrt/packages) ![](https://shvyac.github.io/b/openwrt/packages.svg) - Community-maintained package feed for OpenWrt.
- [core](https://github.com/opnsense/core) ![](https://shvyac.github.io/b/opnsense/core.svg) - OPNsense firewall and routing platform: GUI, API and backend.
- [plugins](https://github.com/opnsense/plugins) ![](https://shvyac.github.io/b/opnsense/plugins.svg) - Plugin collection for OPNsense.
- [pfsense](https://github.com/pfsense/pfsense) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/pfsense/pfsense.svg) - Open-source firewall and router platform based on FreeBSD (main repository).
- [vyos-build](https://github.com/vyos/vyos-build) ![](https://shvyac.github.io/b/vyos/vyos-build.svg) - Image build scripts for VyOS, a router OS configured from a CLI.
- [istoreos](https://github.com/istoreos/istoreos) ![](https://shvyac.github.io/b/istoreos/istoreos.svg) - OpenWrt-based router and NAS system with an easy UI.
- [OpenClash](https://github.com/vernesong/OpenClash) ![](https://shvyac.github.io/b/vernesong/OpenClash.svg) - Clash client for OpenWrt, managed from LuCI.

## Switching, SDN & Network Labs

Virtual switches, software-defined networking and lab tools for testing topologies.

- [mininet](https://github.com/mininet/mininet) ![](https://shvyac.github.io/b/mininet/mininet.svg) - Emulator for rapid prototyping of software-defined networks (OpenFlow).
- [containerlab](https://github.com/srl-labs/containerlab) ![](https://shvyac.github.io/b/srl-labs/containerlab.svg) - Container-based networking labs with real network operating systems.
- [kube-ovn](https://github.com/kubeovn/kube-ovn) ![](https://shvyac.github.io/b/kubeovn/kube-ovn.svg) - Kubernetes networking on OVN/OVS with SDN features.

## Firewalls & Access Control

Host and application firewalls, intrusion prevention, WAF and secure access gateways.

- [crowdsec](https://github.com/crowdsecurity/crowdsec) ![](https://shvyac.github.io/b/crowdsecurity/crowdsec.svg) - IDS/IPS and WAF engine with a crowdsourced IP blocklist.
- [fail2ban](https://github.com/fail2ban/fail2ban) ![](https://shvyac.github.io/b/fail2ban/fail2ban.svg) - Bans hosts that cause repeated authentication failures.
- [opensnitch](https://github.com/evilsocket/opensnitch) ![](https://shvyac.github.io/b/evilsocket/opensnitch.svg) - Interactive application firewall for GNU/Linux.
- [portmaster](https://github.com/safing/portmaster) ![](https://shvyac.github.io/b/safing/portmaster.svg) - Application firewall with DNS filtering and privacy features.
- [simplewall](https://github.com/henrypp/simplewall) ![](https://shvyac.github.io/b/henrypp/simplewall.svg) - Simple tool to configure the Windows Filtering Platform.
- [SafeLine](https://github.com/chaitin/SafeLine) ![](https://shvyac.github.io/b/chaitin/SafeLine.svg) - Self-hosted web application firewall and reverse proxy.
- [ufw-docker](https://github.com/chaifeng/ufw-docker) ![](https://shvyac.github.io/b/chaifeng/ufw-docker.svg) - Fixes the Docker and UFW firewall conflict without disabling iptables.
- [teleport](https://github.com/gravitational/teleport) ![](https://shvyac.github.io/b/gravitational/teleport.svg) - Secure access to servers, databases and clusters with short-lived certificates.

## Tunnels & NAT Traversal

Expose services behind NAT or a firewall and carry traffic through tunnels.

- [frp](https://github.com/fatedier/frp) ![](https://shvyac.github.io/b/fatedier/frp.svg) - Fast reverse proxy to expose local servers behind NAT.
- [rathole](https://github.com/rathole-org/rathole) ![](https://shvyac.github.io/b/rathole-org/rathole.svg) - Lightweight Rust reverse proxy for NAT traversal, an alternative to frp.
- [nps](https://github.com/ehang-io/nps) ![](https://shvyac.github.io/b/ehang-io/nps.svg) - Lightweight intranet-penetration proxy server with a web admin.
- [Xray-core](https://github.com/XTLS/Xray-core) ![](https://shvyac.github.io/b/XTLS/Xray-core.svg) - Platform for building proxies and tunnels (XTLS, REALITY and more).

## Intrusion Detection & Network Security Monitoring

IDS/IPS engines and network security monitoring (NSM) platforms.

- [suricata](https://github.com/OISF/suricata) ![](https://shvyac.github.io/b/OISF/suricata.svg) - IDS, IPS and NSM engine from the OISF.
- [zeek](https://github.com/zeek/zeek) ![](https://shvyac.github.io/b/zeek/zeek.svg) - Network analysis framework that turns traffic into structured logs.
- [snort3](https://github.com/snort3/snort3) ![](https://shvyac.github.io/b/snort3/snort3.svg) - Snort 3 (Snort++), the next-generation Snort IDS/IPS.
- [maltrail](https://github.com/stamparm/maltrail) ![](https://shvyac.github.io/b/stamparm/maltrail.svg) - Malicious traffic detection system using public blocklists.
- [arkime](https://github.com/arkime/arkime) ![](https://shvyac.github.io/b/arkime/arkime.svg) - Large-scale full packet capture, indexing and search.
- [tpotce](https://github.com/telekom-security/tpotce) ![](https://shvyac.github.io/b/telekom-security/tpotce.svg) - T-Pot: all-in-one multi-honeypot platform.
- [securityonion](https://github.com/Security-Onion-Solutions/securityonion) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Security-Onion-Solutions/securityonion.svg) - Free and open platform for threat hunting, network security monitoring and log management, bundling Suricata and Zeek.

## Packet Capture & Traffic Analysis

Sniffers, protocol analyzers and traffic visibility tools.

- [wireshark](https://github.com/wireshark/wireshark) ![](https://shvyac.github.io/b/wireshark/wireshark.svg) - The standard network protocol analyzer (read-only mirror).
- [scapy](https://github.com/secdev/scapy) ![](https://shvyac.github.io/b/secdev/scapy.svg) - Python library and interactive tool for packet crafting and analysis.
- [ecapture](https://github.com/gojue/ecapture) ![](https://shvyac.github.io/b/gojue/ecapture.svg) - Captures SSL/TLS plaintext with eBPF, no CA installation needed.
- [kubeshark](https://github.com/kubeshark/kubeshark) ![](https://shvyac.github.io/b/kubeshark/kubeshark.svg) - eBPF-based network observability for Kubernetes.
- [sniffnet](https://github.com/GyulyVGC/sniffnet) ![](https://shvyac.github.io/b/GyulyVGC/sniffnet.svg) - Cross-platform GUI app to monitor your network traffic.
- [rustnet](https://github.com/domcyrus/rustnet) ![](https://shvyac.github.io/b/domcyrus/rustnet.svg) - Terminal UI showing which apps connect where, with DPI and eBPF.
- [gping](https://github.com/orf/gping) ![](https://shvyac.github.io/b/orf/gping.svg) - Ping with a live graph in the terminal.

## Scanning & Reconnaissance

Network discovery and attack-surface mapping. Use only on systems you are authorized to test.

- [nmap](https://github.com/nmap/nmap) ![](https://shvyac.github.io/b/nmap/nmap.svg) - The Network Mapper: host discovery, port scanning and service detection.
- [zmap](https://github.com/zmap/zmap) ![](https://shvyac.github.io/b/zmap/zmap.svg) - Fast single-packet scanner for internet-wide surveys.
- [Smap](https://github.com/s0md3v/Smap) ![](https://shvyac.github.io/b/s0md3v/Smap.svg) - Nmap-compatible scanner powered by the Shodan database.
- [amass](https://github.com/owasp-amass/amass) ![](https://shvyac.github.io/b/owasp-amass/amass.svg) - Attack-surface mapping and asset discovery.
- [mitmproxy](https://github.com/mitmproxy/mitmproxy) ![](https://shvyac.github.io/b/mitmproxy/mitmproxy.svg) - Interactive TLS-capable intercepting HTTP proxy.
- [bettercap](https://github.com/bettercap/bettercap) ![](https://shvyac.github.io/b/bettercap/bettercap.svg) - Swiss Army knife for Wi-Fi, BLE and IP network reconnaissance and MITM testing.

## Monitoring, Inventory & DNS

Know what is on the network and keep DNS under control.

- [zabbix](https://github.com/zabbix/zabbix) ![](https://shvyac.github.io/b/zabbix/zabbix.svg) - Enterprise monitoring for networks, servers and applications.
- [librenms](https://github.com/librenms/librenms) ![](https://shvyac.github.io/b/librenms/librenms.svg) - SNMP-based network monitoring system with auto-discovery.
- [ntopng](https://github.com/ntop/ntopng) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/ntop/ntopng.svg) - Web-based traffic and cybersecurity network traffic monitoring (NetFlow, sFlow, eBPF).
- [NetAlertX](https://github.com/netalertx/NetAlertX) ![](https://shvyac.github.io/b/netalertx/NetAlertX.svg) - Network device discovery and change alerts.
- [WatchYourLAN](https://github.com/aceberg/WatchYourLAN) ![](https://shvyac.github.io/b/aceberg/WatchYourLAN.svg) - Lightweight LAN IP scanner with notifications and history.
- [NETworkManager](https://github.com/BornToBeRoot/NETworkManager) ![](https://shvyac.github.io/b/BornToBeRoot/NETworkManager.svg) - Windows tool for managing networks and troubleshooting.
- [AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) ![](https://shvyac.github.io/b/AdguardTeam/AdGuardHome.svg) - Network-wide ad and tracker blocking DNS server (DoH/DoT/DoQ).
- [pi-hole](https://github.com/pi-hole/pi-hole) ![](https://shvyac.github.io/b/pi-hole/pi-hole.svg) - Network-wide ad blocking through a DNS sinkhole.
- [smartdns](https://github.com/smartdns/smartdns) ![](https://shvyac.github.io/b/smartdns/smartdns.svg) - Local DNS server that picks the fastest upstream IP; supports DoT, DoH, DoQ.

## Network Automation & Source of Truth

Inventory, validation and automation for network devices.

- [netbox](https://github.com/netbox-community/netbox) ![](https://shvyac.github.io/b/netbox-community/netbox.svg) - Source of truth for network infrastructure: IPAM and DCIM.
- [nautobot](https://github.com/nautobot/nautobot) ![](https://shvyac.github.io/b/nautobot/nautobot.svg) - Network source of truth and automation platform.
- [netmiko](https://github.com/ktbyers/netmiko) ![](https://shvyac.github.io/b/ktbyers/netmiko.svg) - Multi-vendor SSH library for network devices.
- [batfish](https://github.com/batfish/batfish) ![](https://shvyac.github.io/b/batfish/batfish.svg) - Analyzes network configurations to find bugs before deployment.

## Related Lists

- [awesome-network-automation](https://github.com/networktocode/awesome-network-automation) ![](https://shvyac.github.io/b/networktocode/awesome-network-automation.svg) - Curated list about network automation.
- [awesome-networking](https://github.com/facyber/awesome-networking) ![](https://shvyac.github.io/b/facyber/awesome-networking.svg) - Courses, books and tutorials on networking.
- [awesome-network-stuff](https://github.com/alphaSeclab/awesome-network-stuff) ![](https://shvyac.github.io/b/alphaSeclab/awesome-network-stuff.svg) - Network security tools: proxy, tunnel, MITM, sniffing and analysis.
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - Self-hosted network services and web applications.
- [Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) ![](https://shvyac.github.io/b/Hack-with-Github/Awesome-Hacking.svg) - Collection of awesome lists for security researchers.

## Contributing

Pull requests are welcome. Please keep to these criteria: free to use, not archived, pushed within the last 6 months, and relevant to VPN, routers, switching or network security. Add the entry in the matching section with a one-line description, and add the Japanese line to README.ja.md if you can.

Use these tools only on networks and systems you own or are authorized to test.

## shvyac's awesome lists

All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-AI-Powered-Executive-Dashboards](https://github.com/shvyac/awesome-AI-Powered-Executive-Dashboards) ![](https://shvyac.github.io/b/_/awesome-AI-Powered-Executive-Dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-hpc](https://github.com/shvyac/awesome-hpc) ![](https://shvyac.github.io/b/_/awesome-hpc.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)