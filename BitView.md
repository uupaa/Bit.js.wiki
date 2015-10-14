## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [new BitView](#new bitview) - BitView インスタンスを生成します
- [BitView#subview](#bitviewprototypesubview) - sub view を生成します
- Read bytes
    - [BitView#r1](#bitviewprototyper1) - カーソルの位置から 1byte を読み込み UINT32 の値を返します
    - [BitView#r2](#bitviewprototyper2) - カーソルの位置から 2byte を読み込み UINT32 の値を返します
    - [BitView#r3](#bitviewprototyper3) - カーソルの位置から 3byte を読み込み UINT32 の値を返します
    - [BitView#r4](#bitviewprototyper3) - カーソルの位置から 4byte を読み込み UINT32 の値を返します
- Read bytes and bit split
    - [BitView#r1s](#bitviewprototyper1) - [BitView#r1](#bitviewprototyper1) で読み込んだ値を [Bit.split1](Bit#bitsplut) した結果を配列で返します
    - [BitView#r2s](#bitviewprototyper2) - [BitView#r1](#bitviewprototyper2) で読み込んだ値を [Bit.split2](Bit#bitsplut) した結果を配列で返します
    - [BitView#r3s](#bitviewprototyper3) - [BitView#r1](#bitviewprototyper3) で読み込んだ値を [Bit.split3](Bit#bitsplut) した結果を配列で返します
    - [BitView#r4s](#bitviewprototyper3) - [BitView#r1](#bitviewprototyper4) で読み込んだ値を [Bit.split4](Bit#bitsplut) した結果を配列で返します
- [BitView#length](#bitviewprototypelength) - BitViewが管理しているソースの長さを返します
- [BitView#source](#bitviewprototypesource) - BitViewが管理しているソースへの参照を返します
- [BitView#cursor](#bitviewprototypecursor) - BitViewが管理しているカーソルの値を取得し設定します

## new BitView

new BitView(**source**:TypedArray, **cursor**:UINT32 = 0):BitView はインスタンスを返します。

**source** には、TypedArray(Uint8Array等)が指定できます。

**cursor** にはカーソルの初期値を指定します。カーソルは、[BitView#r1](#bitviewprototyper1) や [BitView#r1s](#bitviewprototyper1) などで読み込みを行うと、読み込んだバイト数分だけ移動します。

```js
var source = new Uint8Array([0,1,2,3,4,5,6,7]);
var cursor = 0;
var view = new BitView(source, cursor);

var [, a, b, c, d] = view.r4s([8, 8, 8, 8]); // a = 0, b = 1, c = 2, d = 3
var [, e, f, g, h] = view.r4s([8, 8, 8, 8]); // e = 4, f = 5, g = 6, h = 7

```


TODO: 続き書く

