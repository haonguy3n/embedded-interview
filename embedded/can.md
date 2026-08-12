# CAN / CAN FD / LIN (automotive & industrial)

## Q: Describe CAN
Differential two-wire (CAN_H/CAN_L), multi-master, message-oriented (no node addresses —
frames carry an **identifier** describing the *content*), broadcast, with CRC and automatic
retransmission. 120 Ω termination at **both** ends of the bus. Classic CAN: up to 1 Mbit/s
and 8 data bytes; CAN FD: up to 64 bytes with a faster data phase (2–8 Mbit/s).

Recessive = both lines at ~2.5 V (logical 1). Dominant = H high / L low (logical 0).
Dominant overrides recessive — that's the wired-AND that makes arbitration work.

## Q: Frame format
```
SOF | ID(11 or 29) | RTR/SRR | IDE | r0 | DLC(4) | DATA(0..8) | CRC(15)+del | ACK | EOF(7) | IFS(3)
```
Standard = 11-bit ID, extended = 29-bit. DLC gives length; in CAN FD DLC 9–15 map to
12,16,20,24,32,48,64 bytes.

## Q: How does arbitration work? Why is it "non-destructive"?
All nodes may start transmitting at the same time. Each monitors the bus while sending; a
node that sends recessive but reads dominant has lost and switches to receive **without
corrupting the frame**. **Lower ID = higher priority.** The winner's message is not delayed
at all — which is why CAN gives you calculable worst-case latency for the highest-priority
messages (this is the answer to "why CAN for safety-critical").

## Q: Bit timing / sample point
A bit is divided into time quanta: SYNC_SEG(1) + PROP_SEG + PHASE_SEG1 + PHASE_SEG2.
The sample point is between PHASE_SEG1 and PHASE_SEG2, typically at 75–87.5% of the bit.
Every node on the bus must agree on bit rate **and** be close on sample point; propagation
delay over the cable is what sets the distance limit (1 Mbit/s ≈ 40 m).
SJW (resynchronization jump width) lets receivers resync on recessive→dominant edges;
bit stuffing (insert an opposite bit after 5 identical) guarantees enough edges.

## Q: Error handling — error frames, TEC/REC, bus-off
Five error types: bit, stuff, CRC, form, ACK. Any node detecting an error transmits an
**error flag** (6 dominant bits), destroying the frame so everyone discards it, and the
transmitter retries. Counters:
- TEC/REC increase on errors (+8), decrease on success (−1).
- **Error active** (< 128) → **error passive** (≥ 128, sends passive flags) →
  **bus-off** (TEC ≥ 256, node disconnects itself).
This is how CAN removes a babbling node. Recovery requires 128 × 11 recessive bits or a
software restart (`can_restart` / `restart-ms` in Linux SocketCAN).

## Q: Common CAN failures in the field
No termination or only one 120 Ω → reflections. Both nodes at the same bit rate? Same
sample point? A single node powered off can still load the bus. Bus-off caused by a wrong
bit rate looks like "nothing works" — check the error counters, not just the traffic.
Wrong: connecting CAN_H/CAN_L swapped (usually still works at low rate, then fails).

## Q: Higher-layer protocols
- **CANopen** — industrial: object dictionary, PDO/SDO, NMT state machine, heartbeat.
- **J1939** — trucks: 29-bit IDs decomposed into PGN/SA/priority, transport protocol for
  > 8 bytes.
- **UDS (ISO 14229) / ISO-TP (ISO 15765-2)** — diagnostics and segmented transport
  (first frame / consecutive frame / flow control) — this is how a >8-byte message is sent.
- **OBD-II** — the standardized diagnostics subset every car has.
- **AUTOSAR** stack if you're in automotive tier-1 work.

## Q: SocketCAN on Linux (they will ask if the role is automotive Linux)
```bash
ip link set can0 type can bitrate 500000 [dbitrate 2000000 fd on] restart-ms 100
ip link set up can0
candump -ta can0            # from can-utils
cansend can0 123#DEADBEEF
```
```c
int s = socket(PF_CAN, SOCK_RAW, CAN_RAW);
struct sockaddr_can addr = { .can_family = AF_CAN, .can_ifindex = if_nametoindex("can0") };
bind(s, (struct sockaddr *)&addr, sizeof addr);
struct can_frame f; read(s, &f, sizeof f);
```
It's a normal network interface: filters via `setsockopt(CAN_RAW_FILTER)`, `vcan` for a
virtual bus in CI, `SO_TIMESTAMPING` for accurate timing, `CAN_BCM` for cyclic sending in
the kernel, `CAN_ISOTP` for segmented transport. Drivers live in `drivers/net/can/`.

## Q: LIN — when and why?
Single-wire, 1–20 kbit/s, one master polling slaves with a header (break + sync + PID) and
the slave supplying the response. Cheap (no transceiver pair, no crystal — slaves sync off
the master's sync byte). Used for mirrors, seats, window lifts where CAN is overkill.

## Q: CAN FD and CAN XL — what changed?
FD: up to 64 bytes, a second (faster) bit rate for the data phase after arbitration, better
CRC. Requires FD-capable transceivers and controllers; classic nodes must be off the bus or
in a partial-networking mode. CAN XL goes to 2048 bytes and 10 Mbit/s, targeting the
Ethernet boundary.

## Q: Automotive Ethernet — why is it replacing CAN for some traffic?
100BASE-T1/1000BASE-T1 over a single twisted pair, needed for cameras/ADAS/zonal
architectures, with TSN for determinism and SOME/IP for service-oriented comms. CAN stays
for low-rate control because of cost and proven behaviour.

See also: [bus-selection.md](bus-selection.md), [../linux/networking.md](../linux/networking.md)
