# Rubik's Cube

| Challenge Information | Details |
|---|---|
| Competition | Brunner CTF 2026 |
| Category | Forensics |
| Challenge Authors | Vincent |
| Difficulty | Medium |
| Tools | Wireshark, CyberChef, Microsoft Excel |

## Challenge Description

> Our coworker just got a new Rubik's Cube and it is driving everyone in the office crazy. But more importantly, it is decreasing their productivity and thereby shareholder value.
>
> Figure out what moves they executed and write them in standard notation separated by underscores and wrapped in `brunner{}`.
>
> **Example:** If the sequence was `R B B U F' F' D'`, the flag would be `brunner{R_B2_U_F2_D'}`.

![Brunner CTF 2026 Rubik's Cube challenge](./screenshots/01-challenge-description.png)

The challenge provides a `.pcapng` file containing recorded traffic from a smart Rubik's Cube. The objective is to identify the cube's moves from the captured communication and convert them into standard Rubik's Cube notation.


## 1. Start with the `.pcapng` File

The challenge provides a `.pcapng` file, which is a recording of network or device traffic.

The file is opened in Wireshark. The Protocol column is checked first to identify how the smart cube communicates. Since the device could use different communication methods, such as Bluetooth or Wi-Fi, checking the protocols helps narrow down the investigation.

![Initial packet capture](./screenshots/03-initial-packet-capture.png)


## 2. First Clue: Bluetooth and ATT

A large amount of Bluetooth-related traffic appears in the Protocol column. Within this traffic, ATT packets are particularly useful.

ATT stands for **Attribute Protocol**. It is used by Bluetooth Low Energy (BLE) devices to exchange data through attributes and characteristics.

The capture also contains packets such as `HCI_MON` and `HCI_EVT`. These mainly contain Bluetooth-level information, including connection events and device-management details. The investigation therefore focuses on `BTATT`, where BLE attribute data is exchanged.

![Bluetooth ATT traffic](./screenshots/06-att-notification-traffic.png)


## 3. Find the Busy Handle

BTATT packets contain different handles. A handle is an identifier for a particular BLE attribute.

One handle appears repeatedly:

```text
0x001a
```

The packets on this handle are identified as **Handle Value Notifications**.

A handle that repeatedly sends notifications while the cube is being used is a strong candidate for live cube-state information. The phone needs to receive updates when the cube's state changes, so this repeated notification stream is worth investigating.

![Handle value notifications](./screenshots/07-handle-value-notification.png)


## 4. Filter Down to the Interesting Packets

The relevant packets have these values:

| Field | Value |
|---|---|
| Opcode | `0x1b` |
| Handle | `0x001a` |

The following Wireshark display filter isolates the notifications:

```wireshark
btatt.opcode == 0x1b && btatt.handle == 0x001a
```

Applying the filter reduces the large capture to approximately **31 displayed packets**, making the relevant traffic easier to inspect.

![Wireshark display filter](./screenshots/08-wireshark-display-filter.png)


## 5. Find Out What Device Is Being Used

The Bluetooth information reveals the device name:

```text
QY-QYSC-S-0D1E
```

The associated Bluetooth address is:

```text
cc:a3:00:01:0d:1e
```

The `QY-QYSC` name suggests a QiYi Smart Cube. This identification is important because it provides a starting point for researching the device's Bluetooth communication protocol instead of trying to reverse-engineer an unknown device from scratch.

![Bluetooth device details](./screenshots/10-bluetooth-device-details.png)


## 6. The Data Looks Encrypted

The payload does not contain readable Rubik's Cube moves such as `R`, `U`, or `F`. Instead, it appears as a long hexadecimal string.

One inspected payload is 96 bytes long. AES uses a block size of 16 bytes, so:

\[
96 \div 16 = 6 \text{ blocks}
\]

This block structure makes AES worth investigating, although the length alone does not prove which encryption method is being used.

The next step is to check whether the known QiYi Smart Cube protocol uses encryption.

![Encrypted payload](./screenshots/12-qiyi-device-identification.png)


## 7. Search for the QiYi Protocol

Research into the QiYi Smart Cube protocol identifies the encryption method as **AES-128-ECB**.

The protocol reference also explains the BLE characteristic, packet format, message types, cube-state information, and move encoding.

Identifying the device earlier makes this step much easier: instead of testing encryption algorithms randomly, the known protocol can be used to decrypt a packet and check whether the result matches the expected QiYi packet structure.

![QiYi device search](./screenshots/11-qiyi-device-search.png)

![QiYi protocol reference](./screenshots/13-qiyi-protocol-reference.png)


## 8. Decrypt One Packet in CyberChef

CyberChef is used to decrypt one packet first. The AES Decrypt operation is configured with the QiYi AES key and the following settings:

| Setting | Value |
|---|---|
| Operation | AES Decrypt |
| Key | QiYi protocol key |
| Key format | Hex |
| Mode | ECB / NoPadding |
| Input | Hex |
| Output | Hex |
| IV | Not used |

After decryption, the output begins with:

```text
FE 5E 03
```

The QiYi packet format identifies `FE` as the packet marker and `03` as a **CubeState** message. The remaining bytes contain cube-state and move information.

A result matching the expected packet structure is evidence that the decryption settings are correct.

![CyberChef AES Decrypt settings and output](./screenshots/14-cyberchef-aes-decrypt.png)


## 9. Find the Move

The CubeState packet contains several fields, but the current move is stored at **byte offset 34**.

For the inspected decrypted packet, the value at offset 34 is:

```text
0A
```

The protocol's move mapping identifies `0A` as:

```text
F
```

Byte offset 34 uses zero-based counting. This means offset `34` refers to the 35th byte when counting from one.

The protocol implementation used for this analysis describes the CubeState message and its current-move field.

![CyberChef byte extraction](./screenshots/15-cyberchef-byte-extraction.png)


## 10. Extract the Moves from All 30 Packets

After confirming the extraction method with one packet, the same process is applied to the remaining move packets.

The filtered packets are exported from Wireshark using **File → Export Packet Dissections → As Plain Text**, with the displayed packets selected. This produces a text file containing the packet data needed for extraction.

![Export displayed packets from Wireshark](./screenshots/16-export-displayed-packets.png)

The exported hexadecimal payloads are then processed in CyberChef. The recipe uses the following operations:

1. **AES Decrypt** — decrypts the encrypted QiYi payload using AES-128-ECB.
2. **From Hex** — converts the hexadecimal input into bytes.
3. **Drop bytes** — removes the first 34 bytes, leaving the byte at offset 34 at the beginning.
4. **Take bytes** — keeps the first byte, which represents the current move.
5. **To Hex** — converts the extracted byte back into hexadecimal for mapping.

For the byte-extraction operations, the settings are:

| Operation | Setting | Value |
|---|---|---|
| Drop bytes | Start | `0` |
| Drop bytes | Length | `34` |
| Take bytes | Start | `0` |
| Take bytes | Length | `1` |
| To Hex | Delimiter | Space |

The first packet is excluded because it is a connection handshake rather than a cube move. The initial **CubeHello** message uses opcode `0x02`; the move updates use CubeState messages with opcode `0x03`.

![CyberChef move extraction recipe](./screenshots/17-cyberchef-move-extraction.png)

The filtered capture contains approximately 31 packets: one initial handshake and 30 relevant move notifications. The handshake is excluded, leaving the 30 move packets for decoding.


## 11. Translate the Move Numbers

The QiYi protocol provides the mapping between hexadecimal values and standard Rubik's Cube notation:

| Hexadecimal | Move | Hexadecimal | Move |
|---|---|---|---|
| `01` | `L'` | `02` | `L` |
| `03` | `R'` | `04` | `R` |
| `05` | `D'` | `06` | `D` |
| `07` | `U'` | `08` | `U` |
| `09` | `F'` | `0A` | `F` |
| `0B` | `B'` | `0C` | `B` |

For example:

```text
0A = F
```

There are several ways to perform this conversion, including a short script, CyberChef, or Excel. In this walkthrough, Excel's `VLOOKUP` function is used to match each extracted hexadecimal value with its corresponding move notation.

![Excel move mapping](./screenshots/19-excel-move-mapping.png)

The move notation reference is shown below.

![QiYi move notation reference](./screenshots/20-qiyi-move-notation-reference.png)


## 12. Clean Up the Sequence and Build the Flag

Once all 30 move values have been translated, the sequence must be formatted according to the challenge instructions.

The challenge reference explains how consecutive moves can be shortened. For example, two consecutive `B` moves can be written as `B2`. The same notation is applied to the recovered sequence.

Excel can be used to make the formatting easier:

- `SUBSTITUTE` replaces spaces with underscores.
- `TEXTJOIN` joins non-blank cells using an underscore as the separator. Setting the second argument to `TRUE` skips blank cells automatically.

The final sequence is then wrapped in `brunner{}`.

![Excel move sequence](./screenshots/21-excel-move-sequence.png)

![Final move notation](./screenshots/22-final-move-notation.png)

![Flag formatting](./screenshots/23-flag-formatting.png)


## Flag

```text
brunner{F2_U2_B'_R2_B'_L_D2_R_F2_U_B2_D_R2_B2_D'_B2_U_F2_U_B}
```

![Challenge cleared](./screenshots/24-challenge-cleared.png)


## Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Inspect the packet capture, identify Bluetooth ATT traffic, apply display filters, and export packets |
| CyberChef | Decrypt the QiYi payload and extract the move byte |
| Microsoft Excel | Map hexadecimal values to move notation, shorten the sequence, and format the flag |


## References

- [Brunner CTF 2026 – Rubik's Cube](https://global.brunnerctf.dk/challenges#Rubik's%20Cube-171)
- [QiYi Smart Cube protocol implementation](https://github.com/simonkellly/qysc-web/blob/main/src/protocol.ts)

