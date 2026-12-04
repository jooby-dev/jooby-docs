# GetOperatorParametersExtended

Request/response to get device operator extended parameters.

The command access level is [READ_ONLY](../basics.md#command-access-level).


## Request

### Format

| Size | Type    | Field               |
| ---- | ------- | ------------------- |
| `1`  | `uint8` | command id = `0x3f` |
| `1`  | `uint8` | command size = `0`  |

### Examples

| Field        | Value | Hex    |
| ------------ | ----- | ------ |
| command id   | `63`  | `0x3f` |
| command size | `0`   | `0x00` |

Message hex dump: `3f 00`


## Response

### Format

| Size | Type    | Field                                                                                                                  |
| ---- | ------- | ---------------------------------------------------------------------------------------------------------------------- |
| `1`  | `uint8` | command id = `0x3f`                                                                                                    |
| `1`  | `uint8` | command size = `9`                                                                                                     |
| `1`  | `uint8` | timeout for automatic relay activation based on `IMAX`, `PMAX`, `IDIFF`, `COSFI`, minutes                              |
| `1`  | `uint8` | [define 1](#define-1)                                                                                                  |
| `1`  | `uint8` | timeout for relay reactivation by button after deactivation due to `IMAX`, `PMAX`, `IDIFF`, or `COSFI` limits, seconds |
| `1`  | `uint8` | timeout for relay activation upon restoration of quality voltage, seconds                                              |
| `1`  | `uint8` | `timeoutOnPhaseDebounce`: phase-voltage restoration debounce, seconds                                                  |
| `1`  | `uint8` | `timeoutOffPhaseDebounce`: phase-voltage loss debounce, seconds                                                        |
| `1`  | `uint8` | `timeoutQualityVoltage`: voltage-quality event timeout, seconds                                                        |
| `1`  | `uint8` | `pushEventsConfig`: [push-event configuration](#push-event-configuration)                                              |
| `1`  | `uint8` | reserved (ignored on decode; written as `0x00`)                                                                        |

### Parameters

#### define 1

Bit mask:

| Name                        | Bit    | Description                                                                                   |
| --------------------------- | ------ | --------------------------------------------------------------------------------------------- |
| `RESET_DAY_MAX_POWER_KEY`   | `0`    | allow daily maximum power reset by button                                                     |
| `RESET_MONTH_MAX_POWER_KEY` | `1`    | allow monthly maximum power reset by button                                                   |
| `BLOCK_KEY_OPTOPORT`        | `2..3` | `false` - optoport is always unlocked<br>`true` - optoport is unlocked by pressing the button |
| `MAGNET_SCREEN_CONST`       | `5`    | `1` - constant magnetic influence screen                                                      |

Bit 7 (`ALLOW_BROWNOUT_INDICATION`) enables display indication in battery mode (since firmware `0.0.17`).

`BLOCK_KEY_OPTOPORT` is a boolean flag with mask `0x0c` (bits `2` and `3`).
When reading, either bit set (`0x04`, `0x08`, or `0x0c` after applying the mask) means `true`; both bits clear means `false`.
When setting parameters, `true` sets both bits and `false` clears both bits. This supports devices that use either bit.
With all other `define1` flags clear, the byte is `0x0c` for `true` and `0x00` for `false`.

#### Push-event configuration

The three timeout fields accept integer values `0..255` seconds and are documented from firmware `28.11.26.0.0.25`. They occupy bytes previously marked reserved; the body remains nine bytes. The codec defaults the three timeouts and configuration mask to zero. These are codec defaults, not a guarantee of device factory settings.

| Bit    | Name                        | Meaning when set                  |
| ------ | --------------------------- | --------------------------------- |
| `0`    | `PUSH_EVENT_ENABLE`         | Enable push events                |
| `1`    | `PUSH_RESET`                | Push reset events                 |
| `2`    | `PUSH_POWER_ON_OFF_EVENTS`  | Push phase-voltage on/off events  |
| `3`    | `PUSH_POWER_QUALITY_EVENTS` | Push voltage-quality events       |
| `4`    | `PUSH_CRITICAL_STATUS`      | Push critical-event statuses      |
| `5..7` | reserved                    | Ignored on decode; zero on encode |

Decoded configuration exposes all five flags as booleans. Use [GetPushEvents](./GetPushEvents.md) to read stored records.

### Examples

#### Optoport always unlocked

<table>
    <tr>
        <th>Field</th>
        <th>Value</th>
        <th>Hex</th>
    </tr>
    <tr>
        <td>command id</td>
        <td><code>63</code></td>
        <td><code>0x3f</code></td>
    </tr>
    <tr>
        <td>command size</td>
        <td><code>9</code></td>
        <td><code>0x09</code></td>
    </tr>
    <tr>
        <td>timeout for automatic relay activation based on <code>IMAX</code>, <code>PMAX</code>, <code>IDIFF</code>, <code>COSFI</code>, minutes</td>
        <td><code>1</code></td>
        <td><code>0x01</code></td>
    </tr>
    <tr>
        <td>
            <a href="#define-1">define 1</a>
        </td>
        <td>
            <code>RESET_DAY_MAX_POWER_KEY</code>: <code>false</code><br>
            <code>RESET_MONTH_MAX_POWER_KEY</code>: <code>false</code><br>
            <code>BLOCK_KEY_OPTOPORT</code>: <code>false</code><br>
            <code>MAGNET_SCREEN_CONST</code>: <code>false</code><br>
        </td>
        <td><code>0x00</code></td>
    </tr>
    <tr>
        <td>timeout for relay reactivation by button after deactivation due to <code>IMAX</code>, <code>PMAX</code>, <code>IDIFF</code>, or <code>COSFI</code> limits, seconds</td>
        <td><code>0</code></td>
        <td><code>0x00</code></td>
    </tr>
    <tr>
        <td>timeout for relay activation upon restoration of quality voltage, seconds</td>
        <td><code>5</code></td>
        <td><code>0x05</code></td>
    </tr>
    <tr>
        <td>three push-event timeouts, configuration, and reserved byte</td>
        <td><code>0</code></td>
        <td><code>0x0000000000</code></td>
    </tr>
</table>

Command hex dump: `3f 09 01 00 00 05 0000000000`

#### Optoport unlocked by button

With `BLOCK_KEY_OPTOPORT: true` and all other `define1` flags `false`, the `define1` byte is `0x0c`.
All other parameters are the same as in the previous example.

Command hex dump: `3f 09 01 0c 00 05 0000000000`


#### Push-event configuration example

Command hex dump: `3f 09 01 00 00 05 0203041500`

The three timeouts are 2, 3, and 4 seconds. Mask `0x15` enables push events, phase-voltage on/off events, and critical statuses; the reset and voltage-quality flags are clear.


## See also

* [Access level](../basics.md#command-access-level)

* [GetPushEvents](./GetPushEvents.md)
