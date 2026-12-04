# GetPushEvents

Request/response to read stored MTX3 voltage push events. Configure event collection with [SetOperatorParametersExtended](./SetOperatorParametersExtended.md#request).

The command access level is [READ_ONLY](../basics.md#command-access-level). All multi-byte fields are big-endian.

## Request

| Size | Type     | Field                                                                                  |
| ---- | -------- | -------------------------------------------------------------------------------------- |
| `1`  | `uint8`  | command id = `0x7c`                                                                    |
| `1`  | `uint8`  | command size = `3`                                                                     |
| `2`  | `uint16` | `fromSequence`; `0` starts at the oldest available record. Other values are inclusive. |
| `1`  | `uint8`  | `maxCount`: maximum records requested, `1..8`                                          |

Request up to eight records from the oldest available: `7c 03 00 00 08`.

The codec does not establish firmware behavior at sequence rollover, after a reset, or when the requested records have been overwritten. Verify those cases for the target firmware before relying on pagination across them.

## Response

| Size         | Type    | Field                             |
| ------------ | ------- | --------------------------------- |
| `1`          | `uint8` | command id = `0x7c`               |
| `1`          | `uint8` | command size = `1 + 16 × count`   |
| `1`          | `uint8` | `count`: records returned, `0..8` |
| `16 × count` | records | Push-event records, in wire order |

The payload must contain exactly the number of records stated by `count`. Count `0` is a valid empty result: `7c 01 00`.

### Record format

Offsets are relative to the start of each record.

| Offset | Size | Type     | Field                                                                                                                               |
| ------ | ---- | -------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `0`    | `2`  | `uint16` | `sequence`: record sequence number                                                                                                  |
| `2`    | `4`  | `uint32` | `time2000`: seconds since 2000-01-01 00:00:00 UTC                                                                                   |
| `6`    | `1`  | `uint8`  | `event`: numeric [MTX3 event code](../events.md), not an MTX1 code                                                                  |
| `7`    | `2`  | `uint16` | `voltageA`                                                                                                                          |
| `9`    | `2`  | `uint16` | `voltageB`                                                                                                                          |
| `11`   | `2`  | `uint16` | `voltageC`                                                                                                                          |
| `13`   | `1`  | `uint8`  | [flags](#flags)                                                                                                                     |
| `14`   | `2`  | `uint16` | `eventStatus`: MTX event-status mask; [set 1](../../mtx1/commands/GetEventStatus.md) occupies bits 0–7 and set 2 occupies bits 8–14 |

Voltage values `0..65534` are in tenths of a volt. `0xffff` means the voltage is missing and decodes to `null`; `0x0000` means a measured 0 V. The codec preserves unknown numeric event codes but does not assign them an event name. Reserved status bit 15 is ignored when decoding and written as zero when encoding.

### Flags

| Bit    | Name      | Meaning when set                  |
| ------ | --------- | --------------------------------- |
| `0`    | `PHASE_A` | Phase A indicated                 |
| `1`    | `PHASE_B` | Phase B indicated                 |
| `2`    | `PHASE_C` | Phase C indicated                 |
| `3`    | `TIME_OK` | Timestamp valid                   |
| `4`    | `U_VALID` | Voltage data valid                |
| `5`    | `INITIAL` | Initial event                     |
| `6..7` | reserved  | Ignored on decode; zero on encode |

### Example

`7c 11 01 12 34 01 02 03 04 66 00 00 ff ff 08 fc 19 00 41`

One `POWER_A_ON` record with sequence `0x1234`. Phase A is measured at 0 V, phase B is missing, and phase C is 230.0 V. Flags `0x19` set `PHASE_A`, `TIME_OK`, and `U_VALID`. Event status `0x0041` sets `CASE_OPEN` and `TIME_SET`.

## Transport sizing

Eight records occupy 129 body bytes and produce a 146-byte standalone MTX `READ_ONLY` message including its framing, padding, and LRC, before any outer transport framing. For a 50-byte segment data limit, use [segmentation and reassembly](../../analog/commands/DataSegment.md) or request fewer records. The protocol maximum is still eight. Confirm support for this command on the target meter firmware; codec support alone does not establish the minimum firmware version.