    SET_REPORT  0xEA  <LN>(0x0B)  0x78  0x03  <ID>  0x00  0x00  0x00  0x00  0x00  0x00  0x00  <CK>  0x00
    GET_REPORT  0x00  0x96 \
                0xED  <LN>(0x03)  0x78  0x00  <CK>(0x96)  0x00
    SET_REPORT  0xEA  <LN>(0x08)  0x78  0x08  <ID>  <EF>  <PR>  <PG>  <PB>  <CK>  0x00  0x00  0x00  0x00
    SET_REPORT  0xEA  <LN>(0x0B)  0x78  0x04  <ID>  <EF>  <AR>  <AG>  <AB>  <DY>  <?0>  <?1>  <CK>  0x00
    GET_REPORT
    SET_REPORT  0xEA  <LN>(0x03)  0x78  0x0A  <CK>  0x00  0x00
    GET_REPORT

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