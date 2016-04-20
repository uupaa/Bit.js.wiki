## Read TCP Header

```js
//  |aaaaaaaa|aaaaaaaa|bbbbbbbb|bbbbbbbb| a = source_port, b = destination_port
//  |cccccccc|cccccccc|cccccccc|cccccccc| c = sequence_number
//  |dddddddd|dddddddd|dddddddd|dddddddd| d = anknowledgment_nunber
//  |eeeeffff|ffgggggg|hhhhhhhh|hhhhhhhh| e = heade_length, f = reserved, g = code_bits, h = window_size
//  |iiiiiiii|iiiiiiii|jjjjjjjj|jjjjjjjj| i = checksum, j = urgent

function _readTCPHeader(source,   // @arg Uint8Array
                        cursor) { // @arg UINT32
    var view = { source: source, cursor: cursor };

    var source_port             = _read2(view);
    var destination_port        = _read2(view);
    var sequence_number         = _read4(view);
    var anknowledgment_nunber   = _read4(view);
    var heade_length            = Bit.n(_read1(view), 0b11110000); // 4 bits
    var code_bits               = Bit.n(_read1(view), 0b00111111); // 6 bits
    var URG                     = !!(code_bits & 0b100000);
    var ACK                     = !!(code_bits & 0b010000);
    var PSH                     = !!(code_bits & 0b001000);
    var RST                     = !!(code_bits & 0b000100);
    var SYN                     = !!(code_bits & 0b000010);
    var FIN                     = !!(code_bits & 0b000001);
    var window_size             = _read2(view);
    var checksum                = _read2(view);
    var urgent                  = _read2(view);
    var options                 = null;

    if (heade_length > 0) { // read options fields and filler bytes.
        options = view.source.subarray(view.cursor, view.cursor + heade_length);
    }

    return {
        source:             source,
        cursor:             cursor,
        source_port:        source_port,
        destination_port:   destination_port,
        sequence_number:    sequence_number,
        anknowledgment_nunber: anknowledgment_nunber,
        heade_length:       heade_length,
        URG:                URG,
        ACK:                ACK,
        PSH:                PSH,
        RST:                RST,
        SYN:                SYN,
        FIN:                FIN,
        window_size:        window_size,
        checksum:           checksum,
        urgent:             urgent,
        options:            options,
    };
}

function _read4(view) { // @ret UINT32
    return ((view.source[view.cursor++]  << 24) |
            (view.source[view.cursor++]  << 16) |
            (view.source[view.cursor++]  <<  8) |
             view.source[view.cursor++]) >>> 0;
}

function _read2(view) { // @ret UINT16
    return ((view.source[view.cursor++]  <<  8) |
             view.source[view.cursor++]) >>> 0;
}

function _read1(view) { // @ret UINT8
    return view.source[view.cursor++] >>> 0;
}
```
