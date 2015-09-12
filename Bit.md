## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [Bit.mask](#bitmask) - ビットマスクを行い unsigned な数値として取り出します
- [Bit.popcnt](#bitpopcnt) - 1 のビットをカウントします
- [Bit.nlz](#bitnlz) - 先頭から 0 のビットが何個連続しているかカウントします
- [Bit.ntz](#bitntz) - 末尾から 0 のビットが何個連続しているかカウントします
- [Bit.toBinaryFormatString](#bittobinaryformatstring) - ビット文字列を取得します
- [Bit.toIEEE754FloatFormat](#bittoieee754floatformat) - IEEE754 単精度フォーマットにおける num の内部表現を取得します
- [Bit.toIEEE754DoubleFormat](#bittoieee754doubleformat) - IEEE754 倍精度フォーマットにおける num の内部表現を取得します

## Bit.mask

Bit.mask(**u32**:UINT32, **shift**:UINT8, **width**:UINT8):UINT32 は、**u32** を右方向に **shift** 分だけシフトを行い、 **width** ビット分を取り出します。  
特定の場所にあるビット列を unsigned な数値として取り出せます。

```js
Bit.mask(0x1234, 4, 4) // -> 0x3

// これは以下のコードと等価です
(0x1234 >>> 4) & 0x0f  // -> 0x3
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

