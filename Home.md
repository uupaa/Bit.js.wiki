Bit.js は、低レベルなビット操作関数を集約したライブラリです。

```js
// make bit mask
Bit.mask(2)             // -> 0x03
Bit.mask(4)             // -> 0x0f

// bit split by bit-pattern
Bit.split(0xffff1234, [16,4,4,4,4])  // -> [0xffff,0x1,0x2,0x3,0x4]

// 0xffff1234
//   ~~~~     -> 16bit mask -> 0xfffff
//       ~    -> 4bit mask  -> 0x1
//        ~   -> 4bit mask  -> 0x2
//         ~  -> 4bit mask  -> 0x3
//          ~ -> 4bit mask  -> 0x4


// population count (counting 1 bits)
Bit.popcnt(0x6); // -> 2

// Number of Leading Zero
Bit.nlz(0x6); // -> 29

// Number of Training Zero
Bit.ntz(0x6); // -> 1

// バイナリ文字列化します
Bit.toBinaryFormatString(0x10001000, { comma: true, width: 16 })
// -> "0001,0000,0000,0000"
Bit.toBinaryFormatString(0x10001000, { comma: true })
// -> "0001,0000,0000,0000,0001,0000,0000,0000"

// IEEE754 単精度フォーマットの内部表現を取得します
Bit.toBinaryFormatString(Bit.toIEEE754FloatFormat(0.15625),  { comma: true })
// -> "0011,1110,0010,0000,0000,0000,0000,0000"

// IEEE754 倍精度フォーマットの内部表現を取得します
Bit.toBinaryFormatString(Bit.toIEEE754DoubleFormat(0.15625), { comma: true })
// -> "0011,1111,1100,0100,0000,0000,0000,0000 0000,0000,0000,0000,0000,0000,0000,0000"
```