## Set Key State message

The **Set Key State message** configures the color and behavior of a single LED / key.

The keyboard uses `SET_REPORT` and `GET_REPORT` messages (defined in the USB HID spec) to communicate with the keyboard. The "report ID" is always `1` (one).

### `SET_REPORT`

The message length is always 8 (eight) bytes. However, the first byte is always `0x01`, so 7 (seven) bytes of payload remain.

For example, the 14-byte message

    0xea  0x08  0x78  0x08  0x05  0x01  0x00 : 0x52  0xff  0x3b  0x00  0x00  0x00  0x00

is turned into two `SET_REPORT` messages:

```go
const reportID = 0x01
msg := []byte{0xea, 0x08, 0x78, 0x08, 0x05, 0x01, 0x00, 0x52, 0xff, 0x3b, 0x00, 0x00, 0x00, 0x00}
hid.SetReport(reportID, append([]byte{0x01}, msg[:7]...))
hid.SetReport(reportID, append([]byte{0x01}, msg[7:]...))
```

### `GET_REPORT`

The `GET_REPORT` calls contain a buffer size, which must also be set to 8 (eight). Some HID libraries use a larger buffer size by default, causing the keyboard to become unresponsive.

The data returned by the `GET_REPORT` calls does *not* contain a leading `0x01`. Other than that, the format appears to be similar: the second byte is the message length in bytes to follow, the last byte is a parity byte (XOR of all preceding bytes).

The content of the responses is not yet well understood. Often, the response is `0xed 0x03 0x78 0x00 0x96`, which appears to be a success message.

Sometimes the response is all zero bytes, which appears to be ignored. It appears that the response is not yet available.

Sometimes, the bytes following the parity byte are not zero. For example:

    0xed  0x03  0x78  0x00  0x96  0xed  0x03  0x78
    0x00  0x96  0x00  0x00  0x00  0x00  0x00  0x00

It appears that these are two success messages batched together. This seems to follow all-zero responses (see above), prompting the "not yet ready" interpretation. This is speculative at this point though.

## Message format

    SET_REPORT  0xEA  <LN>(0x0B)  0x78  0x03  <ID>  0x00  0x00 : 0x00  0x00  0x00  0x00  0x00  <CK>  0x00
    GET_REPORT  0xED  <LN>(0x03)  0x78  0x00  <CK>  0x00  0x00   0x00
    SET_REPORT  0xEA  <LN>(0x08)  0x78  0x08  <ID>  <EF>  <PR> : <PG>  <PB>  <CK>  0x00  0x00  0x00  0x00
    SET_REPORT  0xEA  <LN>(0x0B)  0x78  0x04  <ID>  <EF>  <AR> : <AG>  <AB>  <DY>  <?0>  <?1>  <CK>  0x00
    GET_REPORT  0xED  <LN>(0x03)  0x78  0x00  <CK>  0x00  0x00   0x00
    SET_REPORT  0xEA  <LN>(0x03)  0x78  0x0A  <CK>  0x00  0x00
    GET_REPORT  0xED  <LN>(0x03)  0x78  0x00  <CK>  0x00  0x00   0x00

**Legend:**

*   `<LN>`: Message length, i.e. number of bytes to follow. Does not include the length byte itself.
*   `<ID>`: LED ID. The IDs used on the wire differ from the "logical IDs" used by the REST API. The on-wire LED IDs seem to start at the left control key (ID 0x00), increase up (towards the escape key, `0x05`), then continue from the bottom (left Windows key, `0x06`). The maximum value is somewhere around 124 (`0x7c`), near the minus sign on the numpad.
*   `<CK>`: Parity byte. XOR of all preceding bytes; all following bytes are zero. `GET_REPORT` responses also (mostly) end in a parity byte.
*   `<PR>`, `<PG>`, `<PB>`: Passive red, green, and blue values.
*   `<AR>`, `<AG>`, `<AB>`: Active red, green, and blue values.
*   `<EF>`: Effect. Possible values:
    *   *Set Color:* `0x01` for "passive" color, `0x1E` for "active" color.
    *   *Breathe:* `0x08`
    *   *Color Cycle:* `0x14`
    *   *Blink:* `0x1F`
    *   other active effects to be determined: ripple, inverse ripple, laser
*   `<DY>`: Effect parameter. When `<EF>` is *Set Color* (`0x1E`), controls the time until the key reverts back to its passive state, in ~270&nbsp;ms increments.
*   `<?0>`, `<?1>`: Unknown. Like other effect parameters.