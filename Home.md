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

実装速度が鍵となる、開発の初期段階では Bit.split や Bit.dump を使って素早く記述し、
デバッグが終わり、最適化が必要と判明した時に、改めてビット演算を使った式で書き直すとよいでしょう。

```js
// --- 開発中のコード ---
var u32 = 0x0000ffee;

var bits  = Bit.split(u32, [16, 1, 1, 1, 13]); // 先頭 16bit は捨てる
var a = bits[1]; // -> 1
var b = bits[2]; // -> 1
var c = bits[3]; // -> 1
var d = bits[4]; // -> 0x1fee


// --- 最適化を施したコード ---
var u32 = 0x0000ffee;

var a = u32 >>> 15 & 0x1;    // -> 1
var b = u32 >>> 14 & 0x1;    // -> 1
var c = u32 >>> 13 & 0x1;    // -> 1
var d = u32 >>>  0 & 0x1fff; // -> 0x1fee 
```

また、DevTools の watch式 やコンソールに Bit.bin や Bit.dump の結果を表示しつつ実装をすすめると良いでしょう。

![](https://gyazo.com/f64197968c362f527b9c8589d7e7099f.png)
![](https://gyazo.com/9b7c4c5e434cd09990cdddaf49303dcd.png)


### Bit.js と ES6
ES6 の Destructuring Assignment が使える環境では、以下のように Bit.split をさらに便利に使用できます。

パケットのヘッダ部分をパースする際などに有用です。

```js
var u32 = 0x0000ffee
var [, a, b, c, d] = Bit.split(u32, [16, 1, 1, 1, 13]); // 先頭 16bit は捨てる
// a = 1, b = 1, c = 1, d = 0x1fee
```
