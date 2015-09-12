## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [Bit.pick](#bitpick) - ビット列を指定された長さ分ピックアップします
- [Bit.popcnt](#bitpopcnt) - 1 のビットをカウントします
- [Bit.nlz](#bitnlz) - 先頭から 0 のビットが何個連続しているかカウントします
- [Bit.ntz](#bitntz) - 末尾から 0 のビットが何個連続しているかカウントします
- [Bit.toBinaryFormatString](#bittobinaryformatstring) - ビット文字列を取得します
- [Bit.toIEEE754FloatFormat](#bittoieee754floatformat) - IEEE754 単精度フォーマットにおける num の内部表現を取得します
- [Bit.toIEEE754DoubleFormat](#bittoieee754doubleformat) - IEEE754 倍精度フォーマットにおける num の内部表現を取得します

## Bit.pick

Bit.pick(**u32**:UINT32, **width**:UINT8, **pos**:UINT8 = 31):UINT32 は、**u32** の **pos** で指定した bit position から **width** で指定された長さの ビット列を unsigned な数値として取り出します。  

**width** に指定可能な値は 32〜1です。**pos** に指定可能な値は、31〜0です。  
**width** の値が **pos** + 1 よりも大きい場合は合は、 pos + 1 の値に補正(縮小)されます。

```
// bit position
MSB                                                                                           LSB
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
|31|30|29|28|27|26|25|24|23|22|21|20|19|18|17|16|15|14|13|12|11|10| 9| 8| 7| 6| 5| 4| 3| 2| 1| 0|
+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+--+
```

```js
Bit.toBinaryFormatString(0x1234, { comma: true })
// -> "0000,0000,0000,0000,0001,0010,0011,0100"

Bit.pick(0x1234, 4, 7) // -> 0x3 (4bit を bit7 から取り出す)
(0x1234 >>> 4) & 0x0f  // -> 0x3 (4bit 右にシフトしてから 0x0f でマスクする)
// "0000,0000,0000,0000,0001,0010,0011,0100"
//                                ~~~~      Bit.pick(0x1234, 4, 7)
//                                ~~~~      (0x1234 >>> 4) & 0x0f

Bit.pick(0b1000, 1, 3)    // -> 0b1    (pick up 1 bit from bitpos3)
Bit.pick(0b1000, 2, 3)    // -> 0b10   (pick up 2 bits from bitpos3)
Bit.pick(0b1000, 3, 3)    // -> 0b100  (pick up 3 bits from bitpos3)
Bit.pick(0b1000, 4, 3)    // -> 0b1000 (pick up 4 bits from bitpos3)
```

## Bit.popcnt

Bit.popcnt(**u32**:UINT32):UINT8 は、**u32** に存在する 1 のビットをカウントします。

```js
Bit.popcnt(0x6)    // -> 2
Bit.popcnt(0xff)   // -> 8
```

## Bit.nlz

Bit.nlz(**u32**:UINT32):UINT8 は、**u32** の先頭から、0 のビットが何個連続しているかカウントします。  
Bit.nlz(0) は 32, Bit.nlz(0xffffffff) は 0 になります。

```js
Bit.nlz(0x6) // -> 29
```

## Bit.ntz

Bit.ntz(**u32**:UINT32):UINT8 は、**u32** の末尾から、0 のビットが何個連続しているかカウントします。  
Bit.ntz(0) は 32, Bit.ntz(0xffffffff) は 0 になります。

```js
Bit.ntz(0x6) // -> 1
```

## Bit.toBinaryFormatString

Bit.toBinaryFormatString(**u32**:UINT32|Uint32Array|NumberArray, **options**:Object = {}):BinaryFormatString は、
**u32** のビット文字列を取得します。

| options       | function  |
|---------------|-----------|
| comma:Boolean = false | 4 bit 毎に カンマを挿入します | 
| joint:String = " "    | 配列の要素毎に挿入するセパレータを挿入します |
| width:UINT8 = 32      | ビット文字列の幅を指定します。<br>1〜32 の値を指定できます |

```js
Bit.toBinaryFormatString(0x10001000, { comma: true })
// -> "0001,0000,0000,0000,0001,0000,0000,0000"

Bit.toBinaryFormatString(0x10001000, { comma: true, width: 16 })
// ->                     "0001,0000,0000,0000"

Bit.toBinaryFormatString([0x1,0x2], { comma: true, width: 8, joint: " | " })
// ->                     "0000,0001 | 0000,0010"

```

## Bit.toIEEE754FloatFormat

Bit.toIEEE754FloatFormat(**num**:Number):UINT32 は、IEEE754 単精度フォーマットにおける **num** の内部表現を取得します。

```js
var r = Bit.toIEEE754FloatFormat(0.15625);
Bit.toBinaryFormatString(r, { comma: true })
// -> "0011,1110,0010,0000,0000,0000,0000,0000"
```


## Bit.toIEEE754DoubleFormat

Bit.toIEEE754DoubleFormat(**num**:Number):Uint32Array は、IEEE754 倍精度フォーマットにおける **num** の内部表現を取得します。  
戻り値は 上位32bit と 下位32bit を格納した Uint32Array([上位32, 下位32]) です。

```js
var r = Bit.toIEEE754FloatFormat(0.15625);
Bit.toIEEE754DoubleFormat(r, { comma: true })
// -> "0011,1110,0010,0000,0000,0000,0000,0000"
```

