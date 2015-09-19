Bit.js is a JavaScript library that supports the analysis of binary data. It aggregates the low-level bit manipulation functions.  
(Bit.js はバイナリデータのパースなど、低レベルなビット操作関数を集約したライブラリです)


```js
// make bit mask
Bit.mask(2)     // -> 0x03
Bit.mask(4)     // -> 0x0f

// bit split by bit-pattern
// Bit.split を使うとビットパターンを簡単に一括で切り出しできます
Bit.split(0xffff1234, [16,4,4,4,4])  // -> [0xffff,0x1,0x2,0x3,0x4]

// With ES6 Destructuring Assignment
// ES6 Destructuring Assignment と Bit.split を併用すると以下のように簡便に記述できます
var [u16, u8a, u8b] = Bit.split(0x00001234, [16, 8, 8]);

// population count (counting 1 bits)
Bit.popcnt(0x6) // -> 2

// Number of Leading Zero
Bit.nlz(0x6)    // -> 29

// Number of Training Zero
Bit.ntz(0x6)    // -> 1

// binary dump
Bit.bin(0x12345678, [4,4,8,4,4,8])
// -> "0001, 0010, 00110100, 0101, 0110, 01111000"

// binary(hex) dump
// Bit.dump を使うとビットパターンを簡単に分かりやすくダンプできます 
Bit.dump(0x12345678, [4,4,8,4,4,8]);
// -> "0001(1), 0010(2), 00110100(34), 0101(5), 0110(6), 01111000(78)"

// dump IEEE754 internal format
var doublePrecision = true;
var u32array = Bit.IEEE754(0.15625, doublePrecision);
Bit.bin(u32array[0], [1,11,20]) + Bit.bin(u32array[1], [32])
// -> "0, 01111111100, 0100000000000000000000000000000000000000000000000000"
```


## 開発フェーズと最適化について

実装速度が鍵となる、開発の初期段階では Bit.mask や Bit.split を使って手早く記述し、
速度の最適化が必要と判明した場合に、ビット演算を使った式で書き直すとよいでしょう。

```js
// 開発中のコード

var u16 = 0x1234;

// ES5
var transport_error_indicator    = u16 >>> 15 & Bit.mask(1);
var payload_unit_start_indicator = u16 >>> 14 & Bit.mask(1);
var transport_priority           = u16 >>> 13 & Bit.mask(1);
var PID                          = u16 >>>  0 & Bit.mask(13);
```

```js
// 最適化を施したコード
var u16 = 0x1234;

var transport_error_indicator    = u16 >>> 15 & 0x1;
var payload_unit_start_indicator = u16 >>> 14 & 0x1;
var transport_priority           = u16 >>> 13 & 0x1;
var PID                          = u16 >>>  0 & 0x1fff; 
```

### Bit.js と ES6
ES6 の Destructuring Assignment が使える環境では、以下のように Bit.split をさらに便利に使用できます。

パケットのヘッダ部分をパースする際などに有用です。

```js
var u32 = 0x0000ffee
var [, a, b, c, d] = Bit.split(u32, [16, 1, 1, 1, 13]); // 先頭の16bit を読み捨てる
// a = 1, b = 1, c = 1, d = 0x1fee
```
