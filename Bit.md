## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [Bit.mask](#bitmask) - ビットマスクを生成します
- [Bit.split](#bitsplit) - ビット列をビットパターンで切り出します
- [Bit.popcnt](#bitpopcnt) - 1 のビットをカウントします
- [Bit.nlz](#bitnlz) - 先頭から 0 のビットが何個連続しているかカウントします
- [Bit.ntz](#bitntz) - 末尾から 0 のビットが何個連続しているかカウントします
- [Bit.bin](#bitbin) - ビットパターンでビット列を切り出し、2進数文字列に変換します
- [Bit.dump](#bitdump) - ビットパターンでビット列を切り出し、2進数と16進数の文字列に変換します
- [Bit.IEEE754](#bitieee754) - IEEE754 における数値のビット表現を返します

## Bit.mask

Bit.mask(**width**:UINT8):UINT32 は、**width** で指定した幅のビットマスク値を返します。

```js
Bit.mask(0)  // -> 0x0000
Bit.mask(1)  // -> 0x0001
Bit.mask(2)  // -> 0x0003
Bit.mask(3)  // -> 0x0007
Bit.mask(4)  // -> 0x000f
Bit.mask(5)  // -> 0x001f
Bit.mask(6)  // -> 0x003f
Bit.mask(7)  // -> 0x007f
Bit.mask(8)  // -> 0x00ff
Bit.mask(9)  // -> 0x01ff
Bit.mask(10) // -> 0x03ff
Bit.mask(11) // -> 0x07ff
Bit.mask(12) // -> 0x0fff
Bit.mask(13) // -> 0x1fff
Bit.mask(14) // -> 0x3fff
Bit.mask(15) // -> 0x7fff
Bit.mask(16) // -> 0xffff
Bit.mask(31) // -> 0x7fffffff
Bit.mask(32) // -> 0xffffffff
```

### 最適化

開発の初期段階では Bit.mask や Bit.split を使って手早く記述し、
速度の最適化が必要となった場合は、ビット演算を使った式で書き直すのもよいでしょう。

```js
// before

var u16 = 0x1234;

// ES5
var transport_error_indicator    = u16 >>> 15 & Bit.mask(1);
var payload_unit_start_indicator = u16 >>> 14 & Bit.mask(1);
var transport_priority           = u16 >>> 13 & Bit.mask(1);
var PID                          = u16 >>>  0 & Bit.mask(13);

// ES6 Destructuring Assignment が使える環境では、以下のように Bit.split を利用できます
var [transport_error_indicator,
     payload_unit_start_indicator,
     transport_priority, PID] = Bit.split(u16, [16, 1, 1, 1, 13]);
```

```js
// after
var u16 = 0x1234;

var transport_error_indicator    = u16 >>> 15 & 0x1;
var payload_unit_start_indicator = u16 >>> 14 & 0x1;
var transport_priority           = u16 >>> 13 & 0x1;
var PID                          = u16 >>>  0 & 0x1fff; 
```

## Bit.split

Bit.split(**u32**:UINT32, **pattern**:UINT8Array|Uint8Array = null):UINT32Array は、**u32** を **pattern** で切り出した UINT32 の配列を返します。

**pattern** には、切り出すビット数 **width** を配列 `[` **width** `, ...]` の形で指定します。ビットの切り出しは左から右方向に行います。  
**width** には 0 〜 32 の値を指定します。**width** の合計が 32 を超える部分は無効になります。

**pattern** を省略すると **u32** を 1bit ずつ切り出した要素数32の配列を返します。

`Bit.split(0x12345678, [16,8,4,4])` は以下のように解釈します。

```js
Bit.split(0x12345678, [16,8,4,4])
//          ~~~~                 -> split 16 bits
//              ~~               -> split  8 bits
//                ~              -> split  4 bits
//                 ~             -> split  4 bits
// -> [0x1234, 0x56, 0x7, 0x8]
```

```js
// 8bitづつ切り出します
Bit.split(0x12345678, [8,8,8,8])
// -> [0x12, 0x34, 0x56, 0x78]

// 先頭の12bit(0x123)と残り20bit(0x45678)を切り出します
Bit.split(0x12345678, [12,20])
// -> [0x123, 0x45678]

// width に 0 を指定すると、戻り値に 0 を挿入する事ができます
Bit.split(0x12345678, [0,8,0,8,0,8,0,8])
// -> [0, 0x12, 0, 0x34, 0, 0x56, 0, 0x78]

// width の合計値は最大 32 です。32 を越えた部分は無効になります
// pattern に [4,8,32] を指定すると [4,8,20] と同じ結果になります
Bit.split(0x12345678, [4,8,32])
// -> [0x1, 0x23, 0x45678]

// 第二引数(pattern)を省略すると1bit ずつ切り出します
Bit.split(0x12345678)
// -> [0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 1, 1, 0, 1, 0, 0,
//     0, 1, 0, 1, 0, 1, 1, 0, 0, 1, 1, 1, 1, 0, 0, 0]

// Bit.split は u32 を常に 32bit で扱います
// 16bit に収まる値( 0x1234 )を指定しても、
// 32bit の 0x00001234 として扱います。ご注意ください
Bit.split(0x1234, [4,4,4,4])
// -> [0x1, 0x2, 0x3, 0x4] にはならず、[0x0, 0x0, 0x0, 0x0] になります

// 16bit の値を扱う場合は、先頭の 16bit を読み捨ててください
Bit.split(0x1234, [16,4,4,4,4])
// -> [0x0000, 0x1, 0x2, 0x3, 0x4]
```


### ES6 Destructuring Assignment と共に使用する

ES6 Destructuring Assignment と Bit.split を併用すると以下のように簡便に記述できます。

```js
var [u16, u8a, u8b] = Bit.split(0x00001234, [16, 8, 8]);
// u16 = 0x0000, u8a = 0x12, u8b = 0x34
```

## Bit.popcnt

Bit.popcnt(**u32**:UINT32):UINT8 は、**u32** に存在する 1 のビットをカウントします。

```js
Bit.popcnt(0x6)    // -> 2
Bit.popcnt(0xff)   // -> 8


Bit.dump(0x6,  [32]) // -> "00000000000000000000000000000110(6)"
                                                         ~~  -> 1 が 2 個

Bit.dump(0xff, [32]) // -> "00000000000000000000000011111111(ff)"
                                                    ~~~~~~~~ -> 1 が 8 個
```

## Bit.nlz

Bit.nlz(**u32**:UINT32):UINT8 は、**u32** の先頭からみて、0 のビットが何個連続しているかカウントします。  
Bit.nlz(0) は 32, Bit.nlz(0xffffffff) は 0 になります。

```js
Bit.nlz(0x6) // -> 29

Bit.dump(0x6, [32]) // -> "00000000000000000000000000000110(6)"
                           ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~    -> 0 が 29 個
```

## Bit.ntz

Bit.ntz(**u32**:UINT32):UINT8 は、**u32** の末尾からみて、0 のビットが何個連続しているかカウントします。  
Bit.ntz(0) は 32, Bit.ntz(0xffffffff) は 0 になります。

```js
Bit.ntz(0x6) // -> 1

Bit.dump(0x6, [32]) // -> "00000000000000000000000000000110(6)"
                                                          ~ -> 0 が 1 個
```

## Bit.bin

Bit.bin(**u32**:UINT32, **pattern**:UINT8Array|Uint8Array = null):String は、
Bit.split(**u32**, **pattern**)を実行した結果を、2進数の文字列に変換して返します。

**pattern** の書式は [Bit.split](#bitsplit) を参照してください。


```js
Bit.bin(0x12345678, [16,12,4])
// -> "0001001000110100, 010101100111, 1000"
       ~~~~~~~~~~~~~~~~                      -> 16 bits
                         ~~~~~~~~~~~~        -> 12 bits
                                       ~~~~  ->  4 bits
```

## Bit.dump

Bit.dump(**u32**:UINT32, **pattern**:UINT8Array|Uint8Array = null):String は、
Bit.split(**u32**, **pattern**)を実行した結果を、2進数と16進数の文字列に変換して返します。

**pattern** の書式は [Bit.split](#bitsplit) を参照してください。


```js
Bit.dump(0x12345678, [16,12,4])
// -> "0001001000110100(1234), 010101100111(567), 1000(8)",
       ~~~~~~~~~~~~~~~~                                   -> 16 bits
                               ~~~~~~~~~~~~               -> 12 bits
                                                  ~~~~    ->  4 bits
```

## Bit.IEEE754

Bit.IEEE754(**num**:Number, **doublePrecision**:Boolean = false):Uint32Array は、IEEE754 における **num** のビット表現を配列で返します。  
**doublePrecision** が true なら倍精度(Double-precision)に、false なら単精度(Single-precision)になります。

### Single-precision

単精度のビット表現です。戻り値は Uint32Array([IEEE754-Single-precision-format, 0x00]) になります。
配列の先頭要素にビット表現を格納し、次の32bitは0になります。

```
IEEE754 Single-precision floating-point format.

    sign exponent  fraction
     +-++--------++-----------------------+
     |0||00000000||00000000000000000000000|
     +-++--------++-----------------------+
      1      8               23 bits
      -  --------  -----------------------
      31 30    23  22                    0
```

```js
var u32Array = Bit.IEEE754(0.15625);

Bit.dump(u32Array[0], [1, 8, 23]);
// -> "0(0), 01111100(7c), 01000000000000000000000(200000)"

Bit.dump(u32Array[1], [32]);
// -> "00000000000000000000000000000000(0)"
```

### Double-precision

倍精度のビット表現です。戻り値は Uint32Array([上位32bit, 下位32bit]) になります。

IEEE754-Double-precision-format の上位32bit を配列の先頭要素に、下位32bit を次の要素に格納しています。

```
IEEE754 Double-precision floating-point format.

    sign exponent  fraction
     +-++--------++-----------------------+
     |0||0......0||0.....................0|
     +-++--------++-----------------------+
      1     11               52 bits
      -  --------  -----------------------
      63 62    52  51                    0
```

```js
var u32Array = Bit.IEEE754(0.15625, true);

Bit.dump(u32Array[0], [1, 11, 20]);
// -> "0(0), 01111111100(3fc), 01000000000000000000(40000)"

Bit.dump(u32Array[1], [32]);
// -> "00000000000000000000000000000000(0)"
```
