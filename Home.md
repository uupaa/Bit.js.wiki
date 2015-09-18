Bit.js は、低レベルなビット操作関数を集約したライブラリです。

Bit.split を使うと、ビットパターンによる一括切り出しを簡単に記述することができます。

```js
// make bit mask
Bit.mask(2)             // -> 0x03
Bit.mask(4)             // -> 0x0f

// bit split by bit-pattern
Bit.split(0xffff1234, [16,4,4,4,2,1,1])  // -> [0xffff,0x1,0x2,0x3,0b01,0b0,0b0]

// 0xffff1234
//   ~~~~     -> 16bit mask -> 0xfffff
//       ~    -> 4bit mask  -> 0x1
//        ~   -> 4bit mask  -> 0x2
//         ~  -> 4bit mask  -> 0x3
//          ~ -> 2bit + 1bit + 1bit mask  -> 0b01 + 0b0 + 0b0


// population count (counting 1 bits)
Bit.popcnt(0x6); // -> 2

// Number of Leading Zero
Bit.nlz(0x6); // -> 29

// Number of Training Zero
Bit.ntz(0x6); // -> 1

// IEEE754 倍精度フォーマットの内部表現を取得します
var dbl = Bit.IEEE754(0.15625);
Bit.bin(dbl[0], [1,11,20]) + Bit.bin(dbl[1], [32]);
// -> "0,01111111100,0100000000000000000000000000000000000000000000000000"

// IEEE754 単精度フォーマットの内部表現を取得します
Bit.bin(Bit.IEEE754(0.15625, true), [1, 8, 23]);
// -> "0,01111100,01000000000000000000000"

// バイナリ文字列化します
Bit.bin(0x12345678, [4,4,8,4,4,8]);
// -> "0001,0010,00110100,0101,0110,01111000"

// 2進数(16進数)でダンプします
Bit.dump(0x12345678, [4,4,8,4,4,8]);
// -> "0001(1),0010(2),00110100(34),0101(5),0110(6),01111000(78)"
```