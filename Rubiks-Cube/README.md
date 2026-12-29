# Rubik's Cube

| Challenge detail | Information |
|---|---|
| Competition | Brunner CTF 2026 |
| Category | Forensics |
| Difficulty | Medium |
| Tools | Wireshark, CyberChef, Microsoft Excel |

## Challenge Description

> Our coworker just got a new Rubik's Cube and it is driving everyone in the office crazy. But more importantly, it is decreasing their productivity and thereby shareholder value.
>
> Figure out what moves they executed and write them in standard notation separated by underscores and wrapped in `brunner{}`.
>
> **Example:** If the sequence was `R B B U F' F' D'`, the flag would be `brunner{R_B2_U_F2_D'}`.

The challenge provided a packet capture containing communication from a smart Rubik's Cube. The task was to recover the moves recorded in the Bluetooth traffic and format the sequence as the flag.

![Original challenge description](./screenshots/01-challenge-description.png)

## 1. Start with the PCAPNG file

The supplied `.pcapng` file contains a recording of device/network traffic. The first step is to open it in Wireshark and check the Protocol column.

Because the challenge involves a smart Rubik's Cube, the communication could use Bluetooth, Wi-Fi, USB, or another connection method. Checking the protocols first helps identify where to focus the investigation.

![Initial packet capture](./screenshots/02-capture-overview.png)

## 2. Look for Bluetooth ATT traffic

The capture contains a large amount of Bluetooth traffic. Among it are ATT packets.

ATT stands for Attribute Protocol. It is used by Bluetooth Low Energy (BLE) devices to exchange data through attributes and characteristics.

Not every Bluetooth packet contains the cube's move information. HCI packets, for example, often contain Bluetooth connection and device-management information. ATT traffic is a more useful place to look for data exchanged by the cube.

![Bluetooth ATT traffic](./screenshots/03-bluetooth-att-traffic.png)

## 3. Find the active handle

ATT packets use handles to identify particular attributes. One handle appeared repeatedly in the notification traffic:

```text
0x001a
```

The packets on this handle were identified as **Handle Value Notifications**. A repeated stream of notifications is a promising clue because the cube needs to send updates when its state changes.

![ATT handle details](./screenshots/04-handle-identification.png)

## 4. Filter the relevant packets

The relevant packets use:

- Opcode: `0x1b`
- Handle: `0x001a`

The following Wireshark display filter isolates those notifications:

```wireshark
btatt.opcode == 0x1b && btatt.handle == 0x001a
```

The filter reduces the large capture to approximately 31 packets.

![Wireshark display filter](./screenshots/05-wireshark-filter.png)

## 5. Identify the device

The Bluetooth information reveals the device name:

```text
QY-QYSC-S-0D1E
```

The name suggests that the device is a QiYi smart cube. This is an important clue because identifying the device makes it possible to look for documentation about its Bluetooth communication protocol.

![Bluetooth device information](./screenshots/06-device-identification.png)

## 6. Investigate the QiYi protocol

The packet payload appears as hexadecimal data rather than readable Rubik's Cube notation. There are no obvious moves such as `R`, `U`, or `F`.

![Encrypted ATT payload](./screenshots/08-encrypted-payload.png)

The original analysis identified an existing QiYi smart-cube protocol reference that describes AES-128-ECB encryption and the structure of the decrypted messages.

The 16-byte block pattern made AES worth investigating, but the packet structure alone was not enough to prove which encryption method was used. The device identification and protocol reference provided the basis for testing the decryption method.

![QiYi protocol research](./screenshots/07-qiyi-protocol-research.png)

> **Reference to add before publication:** Insert the exact URL of the QiYi protocol implementation/documentation used during the investigation. The reference should support the encryption method, packet format, and move-byte location described below.

## 7. Decrypt a packet

The captured payload is encrypted, so the move information cannot be read directly. CyberChef was used to apply the QiYi decryption method to a sample packet.

After decryption, the output begins with the expected packet marker:

```text
FE
```

The message type is:

```text
03
```

The QiYi protocol identifies this as a CubeState message. Receiving a structured packet with the expected marker and message type is a useful check that the decryption method is correct.

![Decryption workflow](./screenshots/09-decryption-workflow.png)

![Decrypted packet](./screenshots/10-decrypted-packet.png)

## 8. Extract the move value

A CubeState packet contains several pieces of information, but only one byte is needed to identify the current move.

According to the QiYi packet structure, the current move is stored at **byte offset 34** (counting from zero).

For the inspected packet, the value at that offset is:

```text
0A
```

The move mapping identifies `0A` as `F`.

## 9. Convert the values into Rubik's Cube notation

The same process is applied to the remaining relevant CubeState packets. The initial CubeHello packet is a connection/setup message, not a cube move, so it is excluded from the move sequence.

The move values are then translated using the QiYi mapping:

| Hex value | Move | Hex value | Move |
|---|---|---|---|
| `01` | `L'` | `02` | `L` |
| `03` | `R'` | `04` | `R` |
| `05` | `D'` | `06` | `D` |
| `07` | `U'` | `08` | `U` |
| `09` | `F'` | `0A` | `F` |
| `0B` | `B'` | `0C` | `B` |

CyberChef was used to help extract the move bytes, while Excel was used to map the hexadecimal values to their corresponding notation. This made it easier to process the sequence consistently.

![Move extraction and mapping](./screenshots/11-move-extraction-and-mapping.png)

## 10. Clean up the sequence and construct the flag

After the move values are translated, the sequence is cleaned up using the notation rules provided with the challenge. Consecutive moves are combined where appropriate, and the final moves are joined with underscores.

The final format follows the challenge requirement:

```text
brunner{MOVE_SEQUENCE}
```

The recovered flag is:

```text
brunner{F2_U2_B'_R2_B'_L_D2_R_F2_U_B2_D_R2_B2_D'_B2_U_F2_U_B}
```

![Final move sequence](./screenshots/12-move-sequence-cleanup.png)

![Final flag formatting](./screenshots/13-final-flag-format.png)

## Result

The Bluetooth packet capture was narrowed to the relevant ATT notifications, the QiYi smart-cube protocol was used to decrypt the payloads, and the move values were converted into standard Rubik's Cube notation to recover the flag.

![Challenge completion](./screenshots/14-challenge-completion.png)

## Tools Used

| Tool | Purpose |
|---|---|
| Wireshark | Inspect Bluetooth traffic and filter ATT notifications |
| CyberChef | Decrypt packet data and help extract move values |
| Microsoft Excel | Map hexadecimal values to move notation and organize the sequence |

## Key Takeaways

- Identify the device and communication protocol before attempting to decode its data.
- Use Wireshark filters to reduce large packet captures to relevant traffic.
- Validate decrypted data against the expected packet structure.
- Use documented field offsets and value mappings instead of guessing.
- Separate connection/setup messages from actual state updates.

## References

- [Brunner CTF – Rubik's Cube](https://global.brunnerctf.dk/challenges#Rubik's%20Cube-171)
- [QiYi smart-cube protocol documentation / implementation](https://github.com/simonkellly/qysc-web/blob/main/src/protocol.ts)

