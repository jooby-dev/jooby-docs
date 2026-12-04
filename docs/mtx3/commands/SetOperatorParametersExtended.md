# SetOperatorParametersExtended

Request/response to set device operator parameters.

The command access level is [READ_WRITE](../basics.md#command-access-level).


## Request

### Format

| Size | Type    | Field                                                                                                                  |
| ---- | ------- | ---------------------------------------------------------------------------------------------------------------------- |
| `1`  | `uint8` | command id = `0x40`                                                                                                    |
| `1`  | `uint8` | command size = `9`                                                                                                     |
| `1`  | `uint8` | timeout for automatic relay activation based on `IMAX`, `PMAX`, `IDIFF`, `COSFI`, minutes                              |
| `1`  | `uint8` | [define 1](./GetOperatorParametersExtended.md#define-1)                                                                |
| `1`  | `uint8` | timeout for relay reactivation by button after deactivation due to `IMAX`, `PMAX`, `IDIFF`, or `COSFI` limits, seconds |
| `1`  | `uint8` | timeout for relay activation upon restoration of quality voltage, seconds                                              |
| `1`  | `uint8` | `timeoutOnPhaseDebounce`: phase-voltage restoration debounce, seconds                                                  |
| `1`  | `uint8` | `timeoutOffPhaseDebounce`: phase-voltage loss debounce, seconds                                                        |
| `1`  | `uint8` | `timeoutQualityVoltage`: voltage-quality event timeout, seconds                                                        |
| `1`  | `uint8` | `pushEventsConfig`: [push-event configuration](./GetOperatorParametersExtended.md#push-event-configuration)            |
| `1`  | `uint8` | reserved (ignored on decode; written as `0x00`)                                                                        |

The three push-event timeouts accept integer values `0..255` seconds. When encoding with jooby-codec, omitted timeouts encode as zero, and omitted flags in `pushEventsConfig` encode as false. Omitting the entire mask writes zero; it does not preserve existing settings.

`BLOCK_KEY_OPTOPORT` in `define1` is a boolean flag.
Writing `true` sets both bits `2` and `3` (mask `0x0c`); writing `false` clears both bits.
Both bits are written to support devices that use either bit.
With all other `define1` flags clear, the byte is `0x0c` for `true` and `0x00` for `false`.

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
        <td><code>64</code></td>
        <td><code>0x40</code></td>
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
            <a href="./GetOperatorParametersExtended.md#define-1">define 1</a>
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

Command hex dump: `40 09 01 00 00 05 0000000000`

#### Optoport unlocked by button

With `BLOCK_KEY_OPTOPORT: true` and all other `define1` flags `false`, the `define1` byte is `0x0c`.
All other parameters are the same as in the previous example.

Command hex dump: `40 09 01 0c 00 05 0000000000`


#### Push-event configuration example

Command hex dump: `40 09 01 00 00 05 0203041500`

The three timeouts are 2, 3, and 4 seconds. Mask `0x15` enables push events, phase-voltage on/off events, and critical statuses; the reset and voltage-quality flags are clear.


## Response

### Format

| Size | Type    | Field               |
| ---- | ------- | ------------------- |
| `1`  | `uint8` | command id = `0x40` |
| `1`  | `uint8` | command size = `0`  |

### Examples

| Field        | Value | Hex    |
| ------------ | ----- | ------ |
| command id   | `64`  | `0x40` |
| command size | `0`   | `0x00` |

Command hex dump: `40 00`


## See also

* [Access level](../basics.md#command-access-level)

* [GetPushEvents](./GetPushEvents.md)
