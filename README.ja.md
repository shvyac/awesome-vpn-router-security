# Awesome VPN・ルーター・ネットワークセキュリティ

[English](README.md)

ネットワークの構築と防御に使うオープンソースツールのキュレーションリストです。VPN、ルーター/ファイアウォール OS、スイッチング・SDN、侵入検知、パケット解析、監視、自動化を扱います。掲載する GitHub プロジェクトは無料で、最終更新時点で活発に保守されているものに限ります。アーカイブ済みのプロジェクトや、無料プロキシ節点の配布集は載せません。

バッジは GitHub の統計(⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット)を示し、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [VPN サーバー・構築スクリプト](#vpn-サーバー構築スクリプト)
- [VPN ソフトウェア・プロトコル](#vpn-ソフトウェアプロトコル)
- [WireGuard・メッシュ・ゼロトラスト](#wireguardメッシュゼロトラスト)
- [ルーター・ファイアウォール OS](#ルーターファイアウォール-os)
- [スイッチング・SDN・ネットワーク検証環境](#スイッチングsdnネットワーク検証環境)
- [ファイアウォール・アクセス制御](#ファイアウォールアクセス制御)
- [トンネル・NAT 越え](#トンネルnat-越え)
- [侵入検知・ネットワークセキュリティ監視](#侵入検知ネットワークセキュリティ監視)
- [パケットキャプチャ・通信解析](#パケットキャプチャ通信解析)
- [スキャン・偵察](#スキャン偵察)
- [監視・資産管理・DNS](#監視資産管理dns)
- [ネットワーク自動化・構成管理](#ネットワーク自動化構成管理)
- [関連リスト](#関連リスト)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## VPN サーバー・構築スクリプト

自前で運用する VPN サーバーと、ワンコマンドの構築スクリプト。

- [wg-easy](https://github.com/wg-easy/wg-easy) ![](https://shvyac.github.io/b/wg-easy/wg-easy.svg) - WireGuard VPN を Web 管理画面付きで動かす。Docker で手軽に導入できる。
- [wireguard-install](https://github.com/angristan/wireguard-install) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/angristan/wireguard-install.svg) - WireGuard サーバーを Linux に簡単に構築するインストーラー。クライアント管理付き。
- [openvpn-install](https://github.com/Nyr/openvpn-install) ![](https://shvyac.github.io/b/Nyr/openvpn-install.svg) - 主要な Linux ディストリビューション向けの OpenVPN サーバー構築スクリプト。
- [openvpn-install](https://github.com/angristan/openvpn-install) ![](https://shvyac.github.io/b/angristan/openvpn-install.svg) - 安全寄りの既定設定で OpenVPN サーバーを構築するスクリプト。
- [setup-ipsec-vpn](https://github.com/hwdsl2/setup-ipsec-vpn) ![](https://shvyac.github.io/b/hwdsl2/setup-ipsec-vpn.svg) - IPsec/L2TP・Cisco IPsec・IKEv2 サーバーを数分で構築。クライアント管理スクリプト付き。
- [openvpn-install](https://github.com/hwdsl2/openvpn-install) ![](https://shvyac.github.io/b/hwdsl2/openvpn-install.svg) - 対話式セットアップとクライアント管理を備えた OpenVPN 構築スクリプト。
- [algo](https://github.com/trailofbits/algo) ![](https://shvyac.github.io/b/trailofbits/algo.svg) - クラウド上に個人用 VPN(WireGuard・IKEv2)を Ansible で構築。セキュリティ重視。

## VPN ソフトウェア・プロトコル

VPN 本体の実装。

- [openvpn](https://github.com/OpenVPN/openvpn) ![](https://shvyac.github.io/b/OpenVPN/openvpn.svg) - OpenVPN 本体(デーモン)。
- [easy-rsa](https://github.com/OpenVPN/easy-rsa) ![](https://shvyac.github.io/b/OpenVPN/easy-rsa.svg) - OpenVPN の証明書発行に使うシェル製の簡易 CA ツール。
- [openvpn3](https://github.com/OpenVPN/openvpn3) ![](https://shvyac.github.io/b/OpenVPN/openvpn3.svg) - OpenVPN 2.x 互換の C++ クライアントライブラリ。
- [strongswan](https://github.com/strongswan/strongswan) ![](https://shvyac.github.io/b/strongswan/strongswan.svg) - IPsec(IKEv2)ベースの VPN。
- [SoftEtherVPN](https://github.com/SoftEtherVPN/SoftEtherVPN) ![](https://shvyac.github.io/b/SoftEtherVPN/SoftEtherVPN.svg) - マルチプロトコル対応のクロスプラットフォーム VPN(SSL-VPN・L2TP・OpenVPN・WireGuard など)。
- [amnezia-client](https://github.com/amnezia-vpn/amnezia-client) ![](https://shvyac.github.io/b/amnezia-vpn/amnezia-client.svg) - 難読化オプション付きのセルフホスト VPN クライアント(デスクトップ・モバイル)。
- [gluetun](https://github.com/passteque/gluetun) ![](https://shvyac.github.io/b/passteque/gluetun.svg) - 他のコンテナを VPN 経由にする軽量 Docker コンテナ(OpenVPN・WireGuard 対応)。

## WireGuard・メッシュ・ゼロトラスト

WireGuard などを使う、ID 連携型のオーバーレイネットワークとリモートアクセス。

- [tailscale](https://github.com/tailscale/tailscale) ![](https://shvyac.github.io/b/tailscale/tailscale.svg) - WireGuard ベースのメッシュ VPN。SSO・2FA 対応で、クライアントはオープンソース。
- [headscale](https://github.com/juanfont/headscale) ![](https://shvyac.github.io/b/juanfont/headscale.svg) - Tailscale コントロールサーバーのオープンソース・セルフホスト実装。
- [netbird](https://github.com/netbirdio/netbird) ![](https://shvyac.github.io/b/netbirdio/netbird.svg) - WireGuard 上のゼロトラスト P2P ネットワーク。管理プレーン付き。
- [netmaker](https://github.com/gravitl/netmaker) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/gravitl/netmaker.svg) - WireGuard ベースのゼロトラスト・ネットワーキング基盤。クラウドやデバイスをまたぐ仮想ネットワークを構築。
- [firezone](https://github.com/firezone/firezone) ![](https://shvyac.github.io/b/firezone/firezone.svg) - WireGuard ベースのリモートアクセス。ID ベースのポリシー制御。
- [pangolin](https://github.com/fosrl/pangolin) ![](https://shvyac.github.io/b/fosrl/pangolin.svg) - ID 連携のアクセス制御を持つセルフホスト型リバースプロキシ兼 VPN 代替。
- [ZeroTierOne](https://github.com/zerotier/ZeroTierOne) ![](https://shvyac.github.io/b/zerotier/ZeroTierOne.svg) - 地球規模のスマート・イーサネットスイッチ。SD-WAN と P2P の仮想 LAN。
- [nebula](https://github.com/slackhq/nebula) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/slackhq/nebula.svg) - 性能・シンプルさ・安全性を重視したスケーラブルなオーバーレイネットワーク。

## ルーター・ファイアウォール OS

ルーター・ゲートウェイ・ファイアウォール向けのオープンソース OS とディストリビューション。

- [openwrt](https://github.com/openwrt/openwrt) ![](https://shvyac.github.io/b/openwrt/openwrt.svg) - 組み込みルーター向け Linux ディストリビューション(GitHub ミラー)。
- [luci](https://github.com/openwrt/luci) ![](https://shvyac.github.io/b/openwrt/luci.svg) - OpenWrt の Web 設定画面 LuCI。
- [packages](https://github.com/openwrt/packages) ![](https://shvyac.github.io/b/openwrt/packages.svg) - コミュニティが保守する OpenWrt のパッケージフィード。
- [core](https://github.com/opnsense/core) ![](https://shvyac.github.io/b/opnsense/core.svg) - OPNsense(FreeBSD ベースのファイアウォール/ルーティング基盤)の GUI・API・バックエンド。
- [plugins](https://github.com/opnsense/plugins) ![](https://shvyac.github.io/b/opnsense/plugins.svg) - OPNsense のプラグイン集。
- [pfsense](https://github.com/pfsense/pfsense) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/pfsense/pfsense.svg) - FreeBSD ベースのオープンソース・ファイアウォール/ルーター基盤(メインリポジトリ)。
- [vyos-build](https://github.com/vyos/vyos-build) ![](https://shvyac.github.io/b/vyos/vyos-build.svg) - CLI で設定するルーター OS VyOS のイメージビルドスクリプト。
- [istoreos](https://github.com/istoreos/istoreos) ![](https://shvyac.github.io/b/istoreos/istoreos.svg) - OpenWrt ベースのルーター兼 NAS システム。分かりやすい UI を備える。
- [OpenClash](https://github.com/vernesong/OpenClash) ![](https://shvyac.github.io/b/vernesong/OpenClash.svg) - OpenWrt 向けの Clash クライアント(LuCI から管理)。

## スイッチング・SDN・ネットワーク検証環境

仮想スイッチ、SDN、トポロジーを試す検証環境ツール。

- [mininet](https://github.com/mininet/mininet) ![](https://shvyac.github.io/b/mininet/mininet.svg) - SDN(OpenFlow)を素早く試作するためのエミュレーター。
- [containerlab](https://github.com/srl-labs/containerlab) ![](https://shvyac.github.io/b/srl-labs/containerlab.svg) - 実ネットワーク OS をコンテナで動かす検証ラボ環境。
- [kube-ovn](https://github.com/kubeovn/kube-ovn) ![](https://shvyac.github.io/b/kubeovn/kube-ovn.svg) - OVN/OVS を使う Kubernetes ネットワーク(SDN 機能)。

## ファイアウォール・アクセス制御

ホスト/アプリケーションのファイアウォール、侵入防止、WAF、安全なアクセス基盤。

- [crowdsec](https://github.com/crowdsecurity/crowdsec) ![](https://shvyac.github.io/b/crowdsecurity/crowdsec.svg) - IDS/IPS と WAF のエンジン。クラウドソース型の悪性 IP ブロックリスト付き。
- [fail2ban](https://github.com/fail2ban/fail2ban) ![](https://shvyac.github.io/b/fail2ban/fail2ban.svg) - 認証失敗を繰り返すホストを自動的に遮断するデーモン。
- [opensnitch](https://github.com/evilsocket/opensnitch) ![](https://shvyac.github.io/b/evilsocket/opensnitch.svg) - GNU/Linux 向けの対話型アプリケーションファイアウォール。
- [portmaster](https://github.com/safing/portmaster) ![](https://shvyac.github.io/b/safing/portmaster.svg) - DNS フィルタリングとプライバシー機能を備えたアプリケーションファイアウォール。
- [simplewall](https://github.com/henrypp/simplewall) ![](https://shvyac.github.io/b/henrypp/simplewall.svg) - Windows Filtering Platform を簡単に設定するツール。
- [SafeLine](https://github.com/chaitin/SafeLine) ![](https://shvyac.github.io/b/chaitin/SafeLine.svg) - セルフホスト型の WAF 兼リバースプロキシ。
- [ufw-docker](https://github.com/chaifeng/ufw-docker) ![](https://shvyac.github.io/b/chaifeng/ufw-docker.svg) - iptables を無効にせずに Docker と UFW の衝突を解消する。
- [teleport](https://github.com/gravitational/teleport) ![](https://shvyac.github.io/b/gravitational/teleport.svg) - 短期証明書でサーバー・DB・クラスターへ安全にアクセスする基盤。

## トンネル・NAT 越え

NAT やファイアウォールの内側のサービスを公開したり、トンネルで通信を運ぶ。

- [frp](https://github.com/fatedier/frp) ![](https://shvyac.github.io/b/fatedier/frp.svg) - NAT の内側のサーバーを公開する高速リバースプロキシ。
- [rathole](https://github.com/rathole-org/rathole) ![](https://shvyac.github.io/b/rathole-org/rathole.svg) - Rust 製の軽量な NAT 越えリバースプロキシ。frp の代替。
- [nps](https://github.com/ehang-io/nps) ![](https://shvyac.github.io/b/ehang-io/nps.svg) - Web 管理画面付きの軽量な内部ネットワーク公開用プロキシサーバー。
- [Xray-core](https://github.com/XTLS/Xray-core) ![](https://shvyac.github.io/b/XTLS/Xray-core.svg) - プロキシ・トンネル構築基盤(XTLS・REALITY など)。

## 侵入検知・ネットワークセキュリティ監視

IDS/IPS エンジンとネットワークセキュリティ監視(NSM)基盤。

- [suricata](https://github.com/OISF/suricata) ![](https://shvyac.github.io/b/OISF/suricata.svg) - OISF による IDS/IPS/NSM エンジン。
- [zeek](https://github.com/zeek/zeek) ![](https://shvyac.github.io/b/zeek/zeek.svg) - 通信を構造化ログに変えるネットワーク解析フレームワーク。
- [snort3](https://github.com/snort3/snort3) ![](https://shvyac.github.io/b/snort3/snort3.svg) - 次世代の Snort IDS/IPS(Snort 3)。
- [maltrail](https://github.com/stamparm/maltrail) ![](https://shvyac.github.io/b/stamparm/maltrail.svg) - 公開ブロックリストを使う不正トラフィック検知システム。
- [arkime](https://github.com/arkime/arkime) ![](https://shvyac.github.io/b/arkime/arkime.svg) - 大規模なフルパケットキャプチャ・インデックス・検索システム。
- [tpotce](https://github.com/telekom-security/tpotce) ![](https://shvyac.github.io/b/telekom-security/tpotce.svg) - T-Pot。複数のハニーポットをまとめた統合プラットフォーム。
- [securityonion](https://github.com/Security-Onion-Solutions/securityonion) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/Security-Onion-Solutions/securityonion.svg) - 脅威ハンティング・ネットワークセキュリティ監視・ログ管理のためのオープンなプラットフォーム。Suricata・Zeek を同梱。

## パケットキャプチャ・通信解析

スニファー、プロトコル解析、通信の可視化ツール。

- [wireshark](https://github.com/wireshark/wireshark) ![](https://shvyac.github.io/b/wireshark/wireshark.svg) - 定番のネットワークプロトコルアナライザー(読み取り専用ミラー)。
- [scapy](https://github.com/secdev/scapy) ![](https://shvyac.github.io/b/secdev/scapy.svg) - パケットの作成・解析を行う Python ライブラリ兼対話ツール。
- [ecapture](https://github.com/gojue/ecapture) ![](https://shvyac.github.io/b/gojue/ecapture.svg) - eBPF で SSL/TLS の平文を取得。CA の導入が不要。
- [kubeshark](https://github.com/kubeshark/kubeshark) ![](https://shvyac.github.io/b/kubeshark/kubeshark.svg) - eBPF による Kubernetes のネットワーク可視化。
- [sniffnet](https://github.com/GyulyVGC/sniffnet) ![](https://shvyac.github.io/b/GyulyVGC/sniffnet.svg) - 通信を監視するクロスプラットフォームの GUI アプリ。
- [rustnet](https://github.com/domcyrus/rustnet) ![](https://shvyac.github.io/b/domcyrus/rustnet.svg) - どのアプリがどこへ接続しているかを表示するターミナル UI(DPI・eBPF)。
- [gping](https://github.com/orf/gping) ![](https://shvyac.github.io/b/orf/gping.svg) - グラフ表示付きの ping。

## スキャン・偵察

ネットワーク探索と攻撃対象領域の把握。許可を得たシステムにのみ使うこと。

- [nmap](https://github.com/nmap/nmap) ![](https://shvyac.github.io/b/nmap/nmap.svg) - ホスト発見・ポートスキャン・サービス検出を行う Nmap(GitHub ミラー)。
- [zmap](https://github.com/zmap/zmap) ![](https://shvyac.github.io/b/zmap/zmap.svg) - インターネット規模の調査向け高速スキャナー。
- [Smap](https://github.com/s0md3v/Smap) ![](https://shvyac.github.io/b/s0md3v/Smap.svg) - Shodan のデータを使う Nmap 互換スキャナー。
- [amass](https://github.com/owasp-amass/amass) ![](https://shvyac.github.io/b/owasp-amass/amass.svg) - 攻撃対象領域のマッピングと資産探索(OWASP)。
- [mitmproxy](https://github.com/mitmproxy/mitmproxy) ![](https://shvyac.github.io/b/mitmproxy/mitmproxy.svg) - TLS に対応した対話型の中間者 HTTP プロキシ。
- [bettercap](https://github.com/bettercap/bettercap) ![](https://shvyac.github.io/b/bettercap/bettercap.svg) - Wi-Fi・BLE・IP ネットワークの偵察と MITM 検証用の万能ツール。

## 監視・資産管理・DNS

ネットワーク上の機器を把握し、DNS を管理する。

- [zabbix](https://github.com/zabbix/zabbix) ![](https://shvyac.github.io/b/zabbix/zabbix.svg) - ネットワーク・サーバー・アプリを監視するエンタープライズ向けツール。
- [librenms](https://github.com/librenms/librenms) ![](https://shvyac.github.io/b/librenms/librenms.svg) - 自動検出を備えた SNMP ベースのネットワーク監視システム。
- [ntopng](https://github.com/ntop/ntopng) ![](https://shvyac.github.io/b/new.svg) ![](https://shvyac.github.io/b/ntop/ntopng.svg) - Web ベースの通信量・セキュリティ監視ツール(NetFlow・sFlow・eBPF 対応)。
- [NetAlertX](https://github.com/netalertx/NetAlertX) ![](https://shvyac.github.io/b/netalertx/NetAlertX.svg) - ネットワーク機器の検出と変化の通知。
- [WatchYourLAN](https://github.com/aceberg/WatchYourLAN) ![](https://shvyac.github.io/b/aceberg/WatchYourLAN.svg) - 通知と履歴を備えた軽量な LAN の IP スキャナー。
- [NETworkManager](https://github.com/BornToBeRoot/NETworkManager) ![](https://shvyac.github.io/b/BornToBeRoot/NETworkManager.svg) - ネットワーク管理とトラブルシューティング用の Windows ツール。
- [AdGuardHome](https://github.com/AdguardTeam/AdGuardHome) ![](https://shvyac.github.io/b/AdguardTeam/AdGuardHome.svg) - ネットワーク全体で広告・トラッカーを遮断する DNS サーバー(DoH/DoT/DoQ)。
- [pi-hole](https://github.com/pi-hole/pi-hole) ![](https://shvyac.github.io/b/pi-hole/pi-hole.svg) - DNS シンクホールによるネットワーク全体の広告遮断。
- [smartdns](https://github.com/smartdns/smartdns) ![](https://shvyac.github.io/b/smartdns/smartdns.svg) - 最速の応答 IP を選ぶローカル DNS サーバー(DoT・DoH・DoQ 対応)。

## ネットワーク自動化・構成管理

機器台帳、構成検証、ネットワーク機器の自動化。

- [netbox](https://github.com/netbox-community/netbox) ![](https://shvyac.github.io/b/netbox-community/netbox.svg) - ネットワーク基盤の正となる台帳(IPAM・DCIM)。
- [nautobot](https://github.com/nautobot/nautobot) ![](https://shvyac.github.io/b/nautobot/nautobot.svg) - ネットワークの台帳兼自動化プラットフォーム。
- [netmiko](https://github.com/ktbyers/netmiko) ![](https://shvyac.github.io/b/ktbyers/netmiko.svg) - ネットワーク機器向けのマルチベンダー SSH ライブラリ。
- [batfish](https://github.com/batfish/batfish) ![](https://shvyac.github.io/b/batfish/batfish.svg) - 導入前にネットワーク設定の不具合を検証する解析ツール。

## 関連リスト

- [awesome-network-automation](https://github.com/networktocode/awesome-network-automation) ![](https://shvyac.github.io/b/networktocode/awesome-network-automation.svg) - ネットワーク自動化のキュレーションリスト。
- [awesome-networking](https://github.com/facyber/awesome-networking) ![](https://shvyac.github.io/b/facyber/awesome-networking.svg) - ネットワークのコース・書籍・チュートリアル集。
- [awesome-network-stuff](https://github.com/alphaSeclab/awesome-network-stuff) ![](https://shvyac.github.io/b/alphaSeclab/awesome-network-stuff.svg) - プロキシ・トンネル・MITM・スニッフ・解析などのネットワークセキュリティツール集。
- [awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) ![](https://shvyac.github.io/b/awesome-selfhosted/awesome-selfhosted.svg) - セルフホストできるネットワークサービスと Web アプリの一覧。
- [Awesome-Hacking](https://github.com/Hack-with-Github/Awesome-Hacking) ![](https://shvyac.github.io/b/Hack-with-Github/Awesome-Hacking.svg) - セキュリティ研究者向け awesome リストのまとめ。

## コントリビュート

プルリクエスト歓迎です。次の基準を守ってください: 無料で使える、アーカイブされていない、直近6か月以内に push がある、VPN・ルーター・スイッチング・ネットワークセキュリティに関係する。該当する節に1行の説明付きで追加し、可能なら README.ja.md にも日本語の行を足してください。

これらのツールは、自分で所有する、または許可を得たネットワーク・システムにのみ使ってください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:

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