# ZeroStack Host Protocol Extensions

ZeroStack coordinator firmware speaks standard TI Z-Stack UNPI (`0xFE` SOF / XOR FCS) out of the box. Hosts that understand ZeroStack can opt into COBS-Mux framing, pipe-lined SREQ's, per-frame RF/retry telemetry, per-source duplicate counters, zero-OTA topology dumps, and fast backup/restore.

All extensions are **opt-in**, **little-endian** on the wire, and **available over both standard UNPI and COBS-Mux** (only `CAPS_COBS_MUX` changes the wire framing). Hosts that never negotiate them see standard Z-Stack UNPI behavior.

---

## 1. Discovery & Capability Negotiation

### 1.1 `SYS_PING` (`0x21 0x01`) Gate
Before sending any ZeroStack-specific `SYS_ZS_*` command, check the `SYS_PING` SRSP (`0x61 0x01`, `u16 LE` capabilities bitmask):

- `MT_CAP_ZS = 0x2000` (bit 13): firmware supports `SYS_ZS_CAPS` (`0x21 0x73`).
- Never probe `0x21 0x73` unless `(capabilities & 0x2000) != 0`.

### 1.2 `SYS_ZS_CAPS` (`0x21 0x73`)

**SREQ (`0x21 0x73`)** — 3 bytes:

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0 | `u8` | `version` | Protocol version (`1`). |
| 1 | `u8` | `want` | Bitmask of requested `CAPS_*` features to enable on this session. |
| 2 | `u8` | `window` | Host COBS-Mux in-flight request window hint (e.g. `1` or `16`). |

**SRSP (`0x61 0x73`)** — 11 bytes:

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0 | `u8` | `status` | `0x00` (`Z_SUCCESS`) or `0x02` (`Z_INVALID_PARAMETER`). |
| 1 | `u8` | `version` | Firmware protocol version (`1`). |
| 2 | `u8` | `have` | Granted bitmask (`want & CAPS_SUPPORTED`). Active starting on the next frame. |
| 3..4 | `u16` | `rx_budget` | Profile-defined receive budget advertised to the host, in bytes (e.g. `254` on CC2652P/MG21, `766` on P7/P10+). Not a live buffer measurement or hardware FIFO size. |
| 5..7 | `u16` | `nodes` | Compiled device-table capacity `N` (e.g. `128`, `250`, `300`, `400`, `500`). |
| 7..11 | `u32` | `features` | Full firmware capability word: low byte `CAPS_SUPPORTED`, bits `8..10` compiled runtimes. |

### 1.3 Capability Bits (`want` / `have` features)

| Bit | Mask | Constant | Description |
| :--- | :--- | :--- | :--- |
| 0 | `0x01` | `CAPS_COBS_MUX` | Switch wire framing from standard UNPI (`0xFE`) to COBS-Mux (`0x00` delimiter, sequence byte, CRC-16/X-25). |
| 1 | `0x02` | `CAPS_EXT_CONFIRM` | Expand `AF_DATA_CONFIRM` (`0x44 0x80`) from 3 bytes to 10 bytes with retry/ACK RF telemetry. |
| 2 | `0x04` | `CAPS_EXT_INCOMING` | Emit `AF_INCOMING_MSG_ZS` (`0x44 0x84`) instead of `AF_INCOMING_MSG` (`0x44 0x81`) for short-addressed frames. |
| 3 | `0x08` | `CAPS_TOPOLOGY` | Firmware supports `SYS_ZS_TOPOLOGY_DUMP` (`0x21 0x72`). |
| 4 | `0x10` | `CAPS_FAST_BACKUP` | Firmware supports `SYS_ZS_BACKUP_EXPORT` (`0x21 0x70`) and `SYS_ZS_BACKUP_IMPORT` (`0x21 0x71`). |
| 5 | `0x20` | `CAPS_DUP_STATS` | Firmware supports `SYS_ZS_DUP_STATS` (`0x21 0x74`) per-source duplicate counters (v1.1+). |
| 8 | `0x0100` | `CAPS_RUNTIME_ZNP` | Read-only (`features`): ZNP coordinator runtime compiled into image. |
| 9 | `0x0200` | `CAPS_RUNTIME_OT_RCP` | Read-only (`features`): OpenThread RCP runtime compiled into image. |
| 10 | `0x0400` | `CAPS_RUNTIME_ZR` | Read-only (`features`): Zigbee Router runtime compiled into image. |

> All telemetry and management capabilities (`CAPS_EXT_CONFIRM`, `CAPS_EXT_INCOMING`, `CAPS_TOPOLOGY`, `CAPS_FAST_BACKUP`, `CAPS_DUP_STATS`) work identically over standard UNPI (`CAPS_COBS_MUX = 0`) and COBS-Mux (`CAPS_COBS_MUX = 1`). Only `CAPS_COBS_MUX` changes the wire framing.

### 1.4 COBS-Mux Framing and Pipelined SREQs

Request `CAPS_COBS_MUX` in `SYS_ZS_CAPS`. When negotiating over UNPI, the capability SRSP is still UNPI-framed; subsequent frames use COBS-Mux if the bit is granted.

```text
                   Fields before COBS encoding
  +--------+------+------+------+----------+-----------+------+
  | [0x00] | seq  | CMD0 | CMD1 | data     | CRC-16 LE | 0x00 |
  +--------+------+------+------+----------+-----------+------+
   optional|<------------- encoded together ---------->| delimiter
     1 B     1 B    1 B    1 B    variable      2 B       1 B
```

The adapter prefixes a COBS frame with `0x00` if it has not transmitted for at least 50 ms or has not transmitted before. CRC-16/X-25 covers `seq` through the end of `data`, before COBS encoding; there is no UNPI SOF, LEN or XOR FCS. For example, `SYS_PING` with sequence `0x01` is `06 01 21 01 72 B7 00` without the optional prefix.

The host assigns each outstanding SREQ a distinct nonzero sequence (`0x01..0xFF`). Its SRSP echoes that sequence, allowing responses to be matched even if they arrive out of order. AREQs use sequence `0`; an extended `AF_DATA_CONFIRM` can separately carry the originating request sequence in `req_seq`.

**Adapter limits:**

- **Request window:** Up to 16 SREQs may await an SRSP in COBS-Mux mode; legacy UNPI permits one. The `SYS_ZS_CAPS` `window` field is a host hint, not a negotiated limit; current coordinator firmware reads but does not enforce it.
- **Receive budget:** The adapter counts the encoded bytes sent for each SREQ until its SRSP arrives. Before sending another SREQ, it checks that the outstanding total plus `data` length + 8 bytes of framing fits within `rx_budget`. When no SREQ is outstanding, it allows one request even if that estimate exceeds the budget. This is host-side accounting, not the coordinator's current free-buffer space.
- **Request size:** COBS-Mux SREQ `data` is limited to 249 bytes for compatibility.

---

## 2. Extended TX Telemetry — `AF_DATA_CONFIRM` (`0x44 0x80`)

When `CAPS_EXT_CONFIRM` (`0x02`) is **off**, `AF_DATA_CONFIRM` is the standard 3-byte Z-Stack AREQ (`status`, `endpoint`, `trans_id`).

When `CAPS_EXT_CONFIRM` (`0x02`) is **on**, `AF_DATA_CONFIRM` is **10 bytes**:

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0 | `u8` | `status` | Z-Stack delivery status (`0x00` = success, `0xE9` = `MAC_NO_ACK`, `0xB7` = `APS_NO_ACK`, `0xCD` = `NWK_NO_ROUTE`, etc.). |
| 1 | `u8` | `endpoint` | Source endpoint from the `AF_DATA_REQUEST`. |
| 2 | `u8` | `trans_id` | Host transaction ID from the `AF_DATA_REQUEST`. |
| 3..5 | `u16` | `dst` | Target 16-bit NWK address (or group ID). |
| 5 | `u8` | `req_seq` | Originating COBS-Mux sequence number (`0` in standard UNPI). |
| 6 | `u8` | `mac_retries` | First-hop MAC retransmissions of the final transmission, before MAC ACK or failure (`0` if nothing was transmitted). |
| 7 | `i8` | `ack_rssi` | RSSI (dBm) of the first-hop MAC ACK to the final transmission. `0x7F` (`+127`) = no ACK received; measured values are clamped to `<= 126`. |
| 8 | `u8` | `ack_lqi` | LQI of the first-hop MAC ACK to the final transmission. Undefined when `ack_rssi == 0x7F`. |
| 9 | `u8` | `aps_retries` | End-to-end APS retransmissions used (`0` for unacked or first-try success). |

- **No ACK:** `ack_rssi == 0x7F` is the only "no ACK received" indicator. While it is set, ignore `ack_lqi`: firmware sends `0x00` when the frame was transmitted but not acknowledged and `0xFF` when nothing was transmitted. Use `status` for the reason (`0xE9` = transmitted, no MAC ACK; `0xCD` = no route, nothing transmitted).
- **APS-acknowledged requests:** `mac_retries`, `ack_rssi` and `ack_lqi` describe the final (re)transmission only, not a total over all APS attempts. An `APS_NO_ACK` (`0xB7`) confirm with a valid `ack_rssi` means the first hop acknowledged and the failure lies further along the path or at the destination.

---

## 3. Extended RX Telemetry — `AF_INCOMING_MSG_ZS` (`0x44 0x84`)

### 3.1 Standard `AF_INCOMING_MSG` (`0x44 0x81`, UNPI Default)
Even without `CAPS_EXT_INCOMING`, `AF_INCOMING_MSG` (`0x44 0x81`, `17 + len + 3` bytes) includes:
- `timestamp` (offset `11..15`, `u32 LE`): radio receive timestamp in microseconds.
- `mac_src_addr` (offset `17 + len .. 19 + len`, `u16 LE`): 16-bit address of the immediate last-hop relay (or sender if 1-hop).
- `radius` (offset `19 + len`, `u8`): remaining NWK radius on arrival.

### 3.2 `AF_INCOMING_MSG_ZS` (`0x44 0x84`, `CAPS_EXT_INCOMING`)
When `CAPS_EXT_INCOMING` (`0x04`) is enabled, short-addressed incoming frames are delivered as `AF_INCOMING_MSG_ZS` (`0x44 0x84`, fixed 25-byte header + `data[len]` + 4-byte timestamp trailer):

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0..2 | `u16` | `group_id` | Group ID (`0x0000` for unicast/broadcast). |
| 2..4 | `u16` | `cluster_id` | APS cluster ID. |
| 4..6 | `u16` | `src_addr` | Originating 16-bit NWK address. |
| 6..14 | `u64` | `sender_ieee` | Originating 64-bit IEEE address (`0` if unknown; valid when `flags & 0x08 != 0`). |
| 14 | `u8` | `src_endpoint` | Source endpoint. |
| 15 | `u8` | `dst_endpoint` | Destination endpoint. |
| 16 | `u8` | `flags` | Bit 0: `was_broadcast`, Bit 1: `aps_secured`, Bit 2: `nwk_secured`, Bit 3: `has_sender_ieee`, Bit 4: `source_routed`. |
| 17 | `u8` | `link_quality` | LQI (`0..255`). |
| 18 | `i8` | `rssi` | Signed RSSI in dBm. |
| 19..21 | `u16` | `mac_src_addr` | Immediate last-hop 16-bit MAC source address. |
| 21 | `u8` | `radius` | Remaining NWK radius on arrival. |
| 22 | `u8` | `hops` | Hop count to coordinator (`1` = direct, `0` = unknown). |
| 23 | `u8` | `reserved` | Always `0`. |
| 24 | `u8` | `len` | ASDU payload length (`<= 220`). |
| `25..25+len` | `u8[len]` | `data` | APS ASDU bytes. |
| `25+len..29+len` | `u32` | `timestamp` | Radio RX timestamp in microseconds (`u32 LE`, standard from `v1.0.4+`; absent in `v1.0.0–1.0.3` where `payload.len() == 25 + len`). |

---

## 4. Per-Source Duplicate Counters — `SYS_ZS_DUP_STATS` (`0x21 0x74`) *(v1.1+)*

> **Requires ZeroStack `v1.1.x`+ firmware** (`features & CAPS_DUP_STATS (0x20) != 0`).

Tracks frames rejected as duplicates by the coordinator's NWK/APS duplicate tables, grouped by originating 16-bit NWK address.

**SREQ (`0x21 0x74`):**

| Payload | Behavior |
| :--- | :--- |
| `[]` or `[0x00]` | **Read and clear** — returns current table and resets entries + `overflow` to 0. |
| `[0x01]` | **Peek** — returns current table without clearing. |
| Any other payload | Returns `[0x02 (Z_INVALID_PARAMETER), 0, 0, 0]`. |

**SRSP (`0x61 0x74`):**

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0 | `u8` | `status` | `0x00` (`Z_SUCCESS`) or `0x02` (`Z_INVALID_PARAMETER`). |
| 1 | `u8` | `count` | Number of 4-byte entries following (`0..=32`). |
| 2..4 | `u16` | `overflow` | Count of duplicate events from additional unique sources that did not fit in the 32-slot table (saturating `u16`). |
| `4 + 4*i` | `u16` | `nwk` | Originating 16-bit NWK address. |
| `6 + 4*i` | `u8` | `aps_dups` | Saturating count of rejected APS duplicates (data, command, and post-delivery fragmented ACK retries). |
| `7 + 4*i` | `u8` | `nwk_dups` | Saturating count of rejected NWK duplicates (unsecured Rejoin retries, NWK multicast duplicates, and originator broadcast retries where `nwk.src == mac.src`). Normal neighbor broadcast rebroadcasts (`nwk.src != mac.src`) are **not** counted. |

---

## 5. Coordinator Topology Snapshot — `SYS_ZS_TOPOLOGY_DUMP` (`0x21 0x72`)

Returns a paged snapshot of the coordinator's local device table with zero over-the-air frames (coordinator-observed `last_hop`, `hops`, `rssi`/`lqi`, and `age_s`; does not query remote routers' neighbor tables). Exposed when `features & CAPS_TOPOLOGY (0x08) != 0`.

**SREQ (`0x21 0x72`)** — 2 bytes:

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0..2 | `u16` | `cursor` | Starting device-table slot index (`0` for the first page; pass previous `next` for subsequent pages). |

**SRSP (`0x61 0x72`)** — `6 + count * 18` bytes (up to `13` entries per page):

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0 | `u8` | `status` | `0x00` (`Z_SUCCESS`), `0x02` (`Z_INVALID_PARAMETER`), or `0x0A` (`NV_OPER_FAILED` if import busy). |
| 1..3 | `u16` | `generation` | Device-table generation counter (changes if the table mutated across pages). |
| 3..5 | `u16` | `next` | Cursor for the next page, or `0xFFFF` when this is the last page. |
| 5 | `u8` | `count` | Number of 18-byte entries in this page (`0..=13`). |

**Entry layout (18 bytes each, starting at offset `6`):**

| Offset | Type | Field | Description |
| :--- | :--- | :--- | :--- |
| 0..2 | `u16` | `nwk` | Device 16-bit NWK address. |
| 2..10 | `u64` | `ieee` | Device 64-bit IEEE address. |
| 10..12 | `u16` | `last_hop` | 16-bit NWK address of the immediate last-hop relay that last delivered a frame from this device (`== nwk` if 1-hop). |
| 12 | `i8` | `rssi` | Last observed RSSI in dBm at the coordinator. |
| 13 | `u8` | `lqi` | LQI of the link to `last_hop` (or device if 1-hop). |
| 14 | `u8` | `hops` | Hop count (`1` = direct, `0` = unknown). |
| 15 | `u8` | `hops_kind` | `0` = known source route, `1` = direct 1-hop, `2` = estimated from NWK radius, `0xFF` = unknown. |
| 16..18 | `u16` | `age_s` | Seconds since last authenticated frame heard (`0xFFFF` if never heard since boot). |

---

## 6. Fast Backup & Restore (`0x21 0x70` / `0x21 0x71`)

Exposed when `features & CAPS_FAST_BACKUP (0x10) != 0`:

- **`SYS_ZS_BACKUP_EXPORT` (`0x21 0x70`):** Paged, cursor-based bulk export of coordinator NIB, keys, frame counters, and device-table records in a handful of SREQs (replacing hundreds of individual `SYS_OSAL_NV_READ` calls). Carries a `generation` counter so the host can detect concurrent table changes.
- **`SYS_ZS_BACKUP_IMPORT` (`0x21 0x71`):** Atomic staged import (`BEGIN` → `CHUNK`* → `COMMIT`) with boot-time recovery if power is lost mid-import, completing full coordinator restores in under a second.
