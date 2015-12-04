BitView は ビット単位でデータを読み進める事ができる DataView です。

パケットや動画データのヘッダ部分のように、雑多な情報が必要最小限のビット数に収まるようにビット単位で調整・圧縮された状態のバイナリデータを、一方向に読み進めながらビット単位で情報を取り出すタイプのコード(parse header)をすっきりと書けるようになります。

## API

- [new BitView](#new bitview) - BitView インスタンスを生成します
- read next unsigned N bits (読み込むだけで、カーソルを移動しません)
    - [BitView#nu](#bitviewprototypnu) - カーソルの位置から 1〜23 bit を読み込み UINT32 の値を返します
    - [BitView#nu1](#bitviewprototypenu) - カーソルの位置から 1 bit 読み込み UINT8 の値を返します
    - [BitView#nu2](#bitviewprototypenu) - カーソルの位置から 2 bit 読み込み UINT8 の値を返します
    - [BitView#nu3](#bitviewprototypenu) - カーソルの位置から 3 bit 読み込み UINT8 の値を返します
    - [BitView#nu4](#bitviewprototypenu) - カーソルの位置から 4 bit 読み込み UINT8 の値を返します
    - [BitView#nu5](#bitviewprototypenu) - カーソルの位置から 5 bit 読み込み UINT8 の値を返します
    - [BitView#nu6](#bitviewprototypenu) - カーソルの位置から 6 bit 読み込み UINT8 の値を返します
    - [BitView#nu7](#bitviewprototypenu) - カーソルの位置から 7 bit 読み込み UINT8 の値を返します
    - [BitView#nu8](#bitviewprototypenu) - カーソルの位置から 8 bit 読み込み UINT8 の値を返します
    - [BitView#nu16](#bitviewprototypenu) - カーソルの位置から 16 bit 読み込み UINT16 の値を返します
    - [BitView#nu24](#bitviewprototypenu) - カーソルの位置から 24 bit 読み込み UINT24 の値を返します
    - [BitView#nu32](#bitviewprototypenu) - カーソルの位置から 32 bit 読み込み UINT32 の値を返します
- read unsigned N bits (読み込みと同時にカーソルを進めます)
    - [BitView#u](#bitviewprototypu) - カーソルの位置から 1〜23 bit を読み込み UINT32 の値を返します
    - [BitView#u1](#bitviewprototypeu) - カーソルの位置から 1 bit 読み込み UINT8 の値を返します
    - [BitView#u2](#bitviewprototypeu) - カーソルの位置から 2 bit 読み込み UINT8 の値を返します
    - [BitView#u3](#bitviewprototypeu) - カーソルの位置から 3 bit 読み込み UINT8 の値を返します
    - [BitView#u4](#bitviewprototypeu) - カーソルの位置から 4 bit 読み込み UINT8 の値を返します
    - [BitView#u5](#bitviewprototypeu) - カーソルの位置から 5 bit 読み込み UINT8 の値を返します
    - [BitView#u6](#bitviewprototypeu) - カーソルの位置から 6 bit 読み込み UINT8 の値を返します
    - [BitView#u7](#bitviewprototypeu) - カーソルの位置から 7 bit 読み込み UINT8 の値を返します
    - [BitView#u8](#bitviewprototypeu) - カーソルの位置から 8 bit 読み込み UINT8 の値を返します
    - [BitView#u16](#bitviewprototypeu) - カーソルの位置から 16 bit 読み込み UINT16 の値を返します
    - [BitView#u24](#bitviewprototypeu) - カーソルの位置から 24 bit 読み込み UINT24 の値を返します
    - [BitView#u32](#bitviewprototypeu) - カーソルの位置から 32 bit 読み込み UINT32 の値を返します
- read signed/unsigned ExpGolomb coded bits (読み込みと同時にカーソルを進めます)
    - [BitView#ug](#bitviewprototypeug) - カーソルの位置から ExpGolomb で符号化された数値を読み込み UINT32 の値を返します
    - [BitView#sg](#bitviewprototypesg) - カーソルの位置から ExpGolomb で符号化された数値を読み込み INT32 の値を返します
- accessor
    - [BitView#length](#bitviewprototypelength) - BitViewで管理している source.length を返します
    - [BitView#source](#bitviewprototypesource) - BitViewで管理している source を返します
    - [BitView#cursor](#bitviewprototypecursor) - BitViewで管理している cursor を返します。設定もできます
    - [BitView#bitCursor](#bitviewprototypebitCursor) - BitViewで管理している bitCursor を返します。設定もできます

## new BitView

new BitView(**source**:Uint8Array, **cursor**:UINT32 = 0, **bitCursor**:UINT8 = 7):BitView はインスタンスを作成し返します。

**cursor** にはカーソルの初期値を指定します。  
**bitCursor** にはBit単位のカーソルの初期値を指定します。7 が MSB, 0 が LSB になります。

[BitView#uN](#bitviewprototypeu) や [BitView#ug](#bitviewprototypeus), [BitView#sg](#bitviewprototypess) で読み込みを行うと、読み込んだ bit 分だけ bitCursor と cursor が後ろに移動します。

```js
var source = new Uint8Array([0,1,2,3,4,5,6,7]);
var cursor = 0;
var bv     = new BitView(source, cursor);

// 先頭から 32 bit を読み込み Bit.split32 で分解する
var [a, b, c, d] = Bit.split32(bv.u32, [8, 8, 8, 8]); // a = 0, b = 1, c = 2, d = 3

// 次の 32 bit を読み込み Bit.split32 で分解する
var [e, f, g, h] = Bit.split32(bv.u32, [8, 8, 8, 8]); // e = 4, f = 5, g = 6, h = 7
```

## BitView.prototype.nu

- BitView#nu(bits:UINT8):UINT32 は、**source** の **cursor** と **bitCursor**の位置から 1 〜 23 bit を読み込み、値を返します
- BitView#nu*N*:UINT8|UINT16|UINT24|UINT32 は、**source** の **cursor** と **bitCursor**の位置から *N* bit を読み込み、値を返します

読み込みを行いますが **cursor** と **bitCursor** は変化しません。  
カーソルがオーバーランした部分(**source** の末尾よりも先のデータが存在しない部分を読み込もうとした場合)は、0x00 として扱います。

| バリエーション   | bits  | Note       |
|------------------|-------|------------|
| BitView#nu(bits) | 1〜23 | 汎用的ですが低速です |
| BitView#nu1      | 1     |            |
| BitView#nu2      | 2     |            |
| BitView#nu3      | 3     |            |
| BitView#nu4      | 4     |            |
| BitView#nu5      | 5     |            |
| BitView#nu6      | 6     |            |
| BitView#nu7      | 7     |            |
| BitView#nu8      | 8     |            |
| BitView#nu16     | 16    |            |
| BitView#nu24     | 24    |            |
| BitView#nu32     | 32    |            |

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.nu32   // -> 0x00010203 (66051)
view.cursor // -> 0
view.nu32   // -> 0x00010203 (66051)
view.cursor // -> 0
```

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.nu(16)  // -> 0x0001 (1)
view.cursor  // -> 0
view.nu(16)  // -> 0x0001 (1)
view.cursor  // -> 0
```





## BitView.prototype.u

- BitView#u(bits:UINT8):UINT32 は、**source** の **cursor** と **bitCursor**の位置から 1 〜 23 bit を読み込み、値を返します
- BitView#u*N*:UINT8|UINT16|UINT24|UINT32 は、**source** の **cursor** と **bitCursor**の位置から *N* bit を読み込み、値を返します

読み込んだ bit数だけ **cursor** と **bitCursor** を後ろに移動します。  
カーソルがオーバーランした部分(**source**の末尾よりも先のデータが存在しない部分を読み込もうとした場合)は、0x00 として扱います。

| バリエーション   | bits  | Note       |
|------------------|-------|------------|
| BitView#u(bits)  | 1〜23 | 汎用的ですが低速です |
| BitView#u1       | 1     |            |
| BitView#u2       | 2     |            |
| BitView#u3       | 3     |            |
| BitView#u4       | 4     |            |
| BitView#u5       | 5     |            |
| BitView#u6       | 6     |            |
| BitView#u7       | 7     |            |
| BitView#u8       | 8     |            |
| BitView#u16      | 16    |            |
| BitView#u24      | 24    |            |
| BitView#u32      | 32    |            |

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.u32    // -> 0x00010203 (66051)
view.cursor // -> 4
view.u32    // -> 0x00000000 (over run)
view.cursor // -> 8
```

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.u(16)  // -> 0x0001 (1)
view.cursor // -> 2
view.u(16)  // -> 0x0203 (515)
view.cursor // -> 4
```

## BitView.prototype.ug

BitView#ug:UINT32 は、**source** の **cursor** と **bitCursor** の位置から Exponential-Golomb で符号化されたbitを読み込み値を返します。

読み込んだ bit数だけ **cursor** と **bitCursor** を後ろに移動します。  
カーソルがオーバーランした部分(**source**の末尾よりも先に進んだ場合)は、0x00 として扱います。

何ビット読み進めるかは、実際に読んで見るまでわかりません。

https://github.com/uupaa/ExpGolomb.js/wiki も参照してください。

```js
var source = new Uint8Array([0b00000000, 0b00000000, 0b10000000, 0b00000000, 0b10000000]); // ExpGolomb.encode(65536)
var bv = new BitView(source);

bv.ug // -> 65536
```


## BitView.prototype.sg

BitView#sg:INT32 は、BitView#ug の signed 版です


