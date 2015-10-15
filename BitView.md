BitView は TypedArray に Bit.js の機能を付与したコンビニエントクラスです。

バイナリデータのヘッダ部分のように、雑多な情報が必要最小限のビット数に収まるように圧縮された状態のデータを、一方向に読み進めながらビットで切り出すコードをすっきりと書けるようになります。

## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

- [new BitView](#new bitview) - BitView インスタンスを生成します
- [BitView#subview](#bitviewprototypesubview) - sub view を生成します
- Read bytes
    - [BitView#r1](#bitviewprototyper) - カーソルの位置から 1byte を読み込み UINT32 の値を返します
    - [BitView#r2](#bitviewprototyper) - カーソルの位置から 2byte を読み込み UINT32 の値を返します
    - [BitView#r3](#bitviewprototyper) - カーソルの位置から 3byte を読み込み UINT32 の値を返します
    - [BitView#r4](#bitviewprototyper) - カーソルの位置から 4byte を読み込み UINT32 の値を返します
- Read bytes and bit split
    - [BitView#rs1](#bitviewprototypers) - [BitView#r1](#bitviewprototyper) で読み込んだ値を [Bit.split1](Bit#bitsplit) した結果を配列で返します
    - [BitView#rs2](#bitviewprototypers) - [BitView#r2](#bitviewprototyper) で読み込んだ値を [Bit.split2](Bit#bitsplit) した結果を配列で返します
    - [BitView#rs3](#bitviewprototypers) - [BitView#r3](#bitviewprototyper) で読み込んだ値を [Bit.split3](Bit#bitsplit) した結果を配列で返します
    - [BitView#rs4](#bitviewprototypers) - [BitView#r4](#bitviewprototyper) で読み込んだ値を [Bit.split4](Bit#bitsplit) した結果を配列で返します
- [BitView#length](#bitviewprototypelength) - BitViewが管理しているソースの長さを返します
- [BitView#source](#bitviewprototypesource) - BitViewが管理しているソースへの参照を返します
- [BitView#cursor](#bitviewprototypecursor) - BitViewが管理しているカーソルの値を取得し設定します

## new BitView

new BitView(**source**:TypedArray, **cursor**:UINT32 = 0):BitView はインスタンスを作成し返します。

**source** には、TypedArray(Uint8Arrayなど)を指定できます。

**cursor** にはカーソルの初期値を指定します。  
[BitView#r](#bitviewprototyper) や [BitView#rs](#bitviewprototypers) で読み込みを行うと、読み込んだbyte数だけ後ろに移動します。

```js
var source = new Uint8Array([0,1,2,3,4,5,6,7]);
var cursor = 0;
var view   = new BitView(source, cursor);

// 先頭から 4byte を読み込み Bit.split4 で分解する
var [, a, b, c, d] = view.r4s([8, 8, 8, 8]); // a = 0, b = 1, c = 2, d = 3

// 次の 4byte を読み込み Bit.split4 で分解する
var [, e, f, g, h] = view.r4s([8, 8, 8, 8]); // e = 4, f = 5, g = 6, h = 7
```

## BitView.prototype.subview

BitView#subview(**begin**:UINT32 = 0, **end**:UINT32 = source.length):BitView は、新しい BitView のインスタンスを生成し返します。

新しい subview は、`new BitView(source.subarray(begin, end), 0)` で生成します。

- **begin** には新しい BitView の開始位置を指定します
- **end** を指定すると、その要素の１つ前の要素までを含んだ BitView を生成します
    - `view.subview(0, 1)` は `[0, 1]` ではなく `[0]` だけになります
- **end** を省略すると、最後の要素まで含んだ新しい BitView を生成します

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

// 全ての要素を含んだ新しい BitView のインスタンスを生成します
view.subview().length // -> 4 = [0, 1, 2, 3].length

// 先頭の要素のみを含んだ新しい BitView のインスタンスを生成します
view.subview(0, 1).length // -> 1 = [0].length

// 2番目以降の要素を含んだ新しい BitView のインスタンスを生成します
view.subview(1).length // -> 3 = [1, 2, 3].length
```

## BitView.prototype.r

BitView#r*N*():UINT32 は、**source** の **cursor** の位置から *N* byte 読み込み、値を返します。

読み込んだbyte数だけ **cursor** を後ろに移動します。  
カーソルがオーバーランした部分(**source**の末尾よりも先に進んだ場合)は、0x00 として扱います。

| バリエーション | bytes |
|----------------|-------|
| BitView#r1     | 1     |
| BitView#r2     | 2     |
| BitView#r3     | 3     |
| BitView#r4     | 4     |

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.r4()   // -> 0x00010203
view.cursoe // -> 4
view.r4()   // -> 0x00000000 (over run)
view.cursor // -> 8
```

## BitView.prototype.rs

BitView#rs*N*([**bitPattern**](Bit#bitsplit):Uint8Array|UINT8Array):UINT32Array は、**source** の **cursor** の位置から *N* byte 読み込み、[Bit.split*N*](Bit#bitsplit) した結果を返します。

| バリエーション | bytes |
|----------------|-------|
| BitView#rs1    | 1     |
| BitView#rs2    | 2     |
| BitView#rs3    | 3     |
| BitView#rs4    | 4     |

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.rs4([8, 8, 8, 8]) // -> [0x00010203, 0x00, 0x01, 0x02, 0x03]
```





