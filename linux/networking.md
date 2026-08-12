# Networking for Embedded Linux

## Q: TCP vs UDP — and which for a device?
TCP: connection-oriented, reliable, ordered, flow + congestion control, byte **stream**
(no message boundaries — you must frame). UDP: datagram, unordered, unreliable, no
handshake, preserves message boundaries, multicast/broadcast capable.
Embedded picks: UDP for telemetry/discovery/real-time streams where late data is useless
(and you add your own sequence numbers), TCP for config/firmware transfer, MQTT (over TCP)
for IoT messaging, CoAP (over UDP) for constrained devices.

## Q: TCP three-way handshake and teardown
`SYN → SYN-ACK → ACK`. Close: `FIN → ACK → FIN → ACK`, with the initiator sitting in
**TIME_WAIT** for 2×MSL so stray duplicates die and the final ACK can be retransmitted.
Lots of TIME_WAIT sockets on a server → `SO_REUSEADDR` (and understand it's usually normal,
not a bug). Half-open connections need **keepalive** (`SO_KEEPALIVE` +
`TCP_KEEPIDLE/INTVL/CNT`) — essential on a device behind a NAT/flaky link, otherwise it
looks connected forever. `TCP_NODELAY` disables Nagle (small-packet latency).

## Q: The socket API, from memory
```c
/* server */
int s = socket(AF_INET, SOCK_STREAM, 0);
setsockopt(s, SOL_SOCKET, SO_REUSEADDR, &(int){1}, sizeof(int));
bind(s, (struct sockaddr*)&addr, sizeof addr);
listen(s, backlog);
int c = accept(s, NULL, NULL);
recv(c, buf, n, 0); send(c, buf, n, 0);
/* client */ connect(s, ...);
/* UDP */ sendto/recvfrom, no connect needed
```
Gotchas: `read`/`recv` can return **fewer bytes than requested** — always loop;
`send` can partially send; `htons/htonl` for byte order; check `EINTR`, `EAGAIN`;
`SIGPIPE` on writing to a closed socket (ignore it, handle `EPIPE`).

## Q: Message framing over TCP — how?
Length-prefix (4-byte network-order length + payload) or a delimiter with escaping.
"TCP is a stream, not messages" is the answer they're fishing for.

## Q: OSI/TCP-IP layers with an example each
L1 PHY (Ethernet PHY, RS-485 driver), L2 MAC/framing (Ethernet, CAN, 802.15.4, PPP),
L3 network (IP, routing), L4 transport (TCP/UDP), L7 application (HTTP, MQTT, DNS).
On an embedded board you'll deal with: the MAC in the SoC + an external PHY over
**MDIO/RMII/RGMII**, which is a favourite hardware-level question.

## Q: What is ARP / DHCP / DNS / NAT — in one line each?
ARP maps IP→MAC on a local segment. DHCP leases an IP/gateway/DNS. DNS maps names→IPs.
NAT rewrites addresses/ports so many devices share one public IP (and is why your device
needs keepalives or an outbound-initiated connection / MQTT broker).

## Q: How do you configure networking on a device?
```bash
ip addr add 192.168.1.10/24 dev eth0 ; ip link set eth0 up ; ip route add default via 192.168.1.1
ip -s link show eth0                 # counters: errors, dropped, overruns
ethtool eth0                         # link speed, duplex, autoneg
ethtool -S eth0                      # per-driver stats
```
Managers: systemd-networkd, NetworkManager, ConnMan, `/etc/network/interfaces`, or plain
scripts. `iproute2` (`ip`) replaced `ifconfig`/`route`/`netstat`; know both because embedded
boxes with BusyBox often only have the old ones.

## Q: Debugging a network problem on a device
1. Link up? `ip link`, `ethtool eth0` (speed/duplex, and check the PHY link LED).
2. Address/route? `ip addr`, `ip route`, `ping` the gateway.
3. Name resolution? `ping 8.8.8.8` vs `ping example.com` → DNS (`/etc/resolv.conf`).
4. Port reachable? `ss -tulpn` (who's listening), `nc -vz host port`.
5. Packets? **`tcpdump -i eth0 -nn -s0 -w cap.pcap`** then Wireshark on the host.
6. Firewall? `iptables -L -n -v` / `nft list ruleset`.
7. Drops/errors? `ip -s link`, `ethtool -S`, `/proc/net/dev`, `netstat -s`.
Naming `tcpdump` + Wireshark and reading a capture is what separates a real answer here.

## Q: Ethernet on an SoC — the hardware bits
MAC (in the SoC) ↔ **PHY** (external chip) over MII/RMII/RGMII for data plus **MDIO/MDC**
for management. In Linux: the MAC driver plus **phylib** (`phy-mode = "rgmii-id";` in DT,
`phy-handle`, MDIO bus node). Classic bring-up problems: wrong `phy-mode`, missing RGMII
clock delay (that's what `-id`/`-txid`/`-rxid` mean), wrong PHY address, missing reset GPIO
timing, no `phy-reset-duration`. `ethtool` and `mdio-tool` to poke registers.
Also know **DSA** (switch chips managed by Linux as separate netdevs) and PTP/1588 hardware
timestamping if the role mentions TSN.

## Q: Wireless / IoT stacks
Wi-Fi via `nl80211` + `wpa_supplicant`/`hostapd`; BLE via BlueZ (GATT services, `bluetoothctl`,
`btmon`), plus LoRaWAN, Zigbee/802.15.4, Thread/6LoWPAN, NB-IoT/LTE-M (a modem over
UART/USB with AT commands or QMI/MBIM, `ModemManager`, PPP or a raw IP interface).
Be ready to explain power vs range vs bandwidth trade-offs for the device you'd design.

## Q: MQTT — why is it the default for IoT?
Small header, publish/subscribe through a broker (so devices behind NAT only need an
outbound connection), QoS 0/1/2, retained messages, last-will-and-testament for
disconnect detection, and TLS. Alternatives: CoAP (UDP, REST-like, for constrained nodes),
HTTP/REST (heavy but universal), gRPC (fast but bigger), and SOME/IP in automotive.

## Q: TLS on a constrained device
mbedTLS/wolfSSL over OpenSSL for size; certificate storage in a secure element or TPM;
clock matters (certificate validity fails if the RTC is wrong after a battery-less reboot —
a classic field bug); consider PSK or mutual TLS with per-device certs provisioned in
manufacturing; and plan for certificate rotation.

## Q: Zero-copy / performance knobs
`sendfile`, `splice`, `SO_RCVBUF/SNDBUF`, `SO_BUSY_POLL`, NAPI (interrupt→poll under load),
GRO/GSO/checksum offload (`ethtool -k`), IRQ affinity and RPS/RSS to spread load.
For an embedded gateway, the usual bottleneck is a single-core softirq path — pin the NIC
IRQ and your app to different cores.

See also: [ipc.md](ipc.md), [../embedded/can.md](../embedded/can.md),
[linux-debugging.md](linux-debugging.md)
