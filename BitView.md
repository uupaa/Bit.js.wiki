BitView は ビット単位でデータを読み進める事ができる [DataView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView) です。

BitView を使うと、動画データなどの雑多な情報が必要最小限のビット数に収まるようにビット単位で調整・圧縮された状態のバイナリデータから、必要な情報を取り出す処理をすっきりと書けるようになります。

## API

- [new BitView](#new-bitview) - BitView インスタンスを生成します
- [BitView#u](#bitviewprototypeu) - カーソルの位置から 1〜32 bit を**読み進め** UINT32 の値を返します
- [BitView#nu](#bitviewprototypenu) - カーソルの位置から 1〜32 bit を**読み込み** UINT32 の値を返します(カーソルは移動しません)
- [BitView#ug](#bitviewprototypeug) - カーソルの位置から ExpGolomb で符号化された数値を**読み進め** UINT32 の値を返します
- [BitView#sg](#bitviewprototypesg) - カーソルの位置から ExpGolomb で符号化された数値を**読み進め** INT32 の値を返します
- [BitView#byteAlign](#bitviewprototypebytealign) - カーソルをバイト境界にあわせます
- [BitView#byteAligned](#bitviewprototypebytealigned) - カーソルがバイト境界にあっていれば true を返します
- [BitView#remainBites](#bitviewprototyperemainbits) - 残りのビット数を返します
- [BitView#EOS](#bitviewprototypeeos) - カーソルが終端に達していると true になります
- [BitView#length](#bitviewprototypelength) - BitViewで管理している source.length を返します
- [BitView#source](#bitviewprototypesource) - BitViewで管理している source を返します
- [BitView#cursor](#bitviewprototypecursor) - BitViewで管理している cursor を返します。設定もできます
- [BitView#bitCursor](#bitviewprototypebitCursor) - BitViewで管理している bitCursor を返します。設定もできます

## new BitView

new BitView(**source**:Uint8Array, **cursor**:UINT32 = 0, **bitCursor**:UINT8 = 7):BitView はインスタンスを作成し返します。

**cursor** にはカーソルの初期値を指定します。  
**bitCursor** にはBit単位のカーソルの初期値を指定します。7 が MSB, 0 が LSB になります。

[BitView#u](#bitviewprototypeu) や [BitView#ug](#bitviewprototypeus), [BitView#sg](#bitviewprototypess) で読み込みを行うと、読み込んだ bit 分だけ bitCursor と cursor が後ろに移動します。

```js
var source = new Uint8Array([0,1,2,3,4,5,6,7]);
var cursor = 0;
var bv     = new BitView(source, cursor);

// 先頭から 32 bit を読み込み Bit.split32 で分解する
var [a, b, c, d] = Bit.split32(bv.u(32), [8, 8, 8, 8]); // a = 0, b = 1, c = 2, d = 3

// 次の 32 bit を読み込み Bit.split32 で分解する
var [e, f, g, h] = Bit.split32(bv.u(32), [8, 8, 8, 8]); // e = 4, f = 5, g = 6, h = 7
```


## BitView.prototype.u

- BitView#u(bits:UINT8):UINT32 は、**source** の **cursor** と **bitCursor**の位置から 1 〜 32 bit を読み込み、値を返します

読み込んだ bit数だけ **cursor** と **bitCursor** を後ろに移動します。  
カーソルがオーバーランした部分(**source**の末尾よりも先のデータが存在しない部分を読み込もうとした場合)は、0x00 として扱います。

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.u(32)  // -> 0x00010203 (66051)
view.cursor // -> 4
view.u(32)  // -> 0x00000000 (over run)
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





## BitView.prototype.nu

- BitView#nu(bits:UINT8):UINT32 は、**source** の **cursor** と **bitCursor**の位置から 1 〜 32 bit を読み込み、値を返します

読み込みを行いますが **cursor** と **bitCursor** は変化しません。  
カーソルがオーバーランした部分(**source** の末尾よりも先のデータが存在しない部分を読み込もうとした場合)は、0x00 として扱います。

```js
var source = new Uint8Array([0, 1, 2, 3]);
var view = new BitView(source, 0);

view.nu(32) // -> 0x00010203 (66051)
view.cursor // -> 0
view.nu(32) // -> 0x00010203 (66051)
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

## BitView.prototype.ug

BitView#ug():UINT32 は、**source** の **cursor** と **bitCursor** の位置から Exponential-Golomb で符号化されたbitを読み込み値を返します。

読み込んだ bit数だけ **cursor** と **bitCursor** を後ろに移動します。  
カーソルがオーバーランした部分(**source**の末尾よりも先に進んだ場合)は、0x00 として扱います。

https://github.com/uupaa/ExpGolomb.js/wiki も参照してください。

```js
var source = new Uint8Array([0b00000000, 0b00000000, 0b10000000, 0b00000000, 0b10000000]); // ExpGolomb.encode(65536)
var bv = new BitView(source);

bv.ug() // -> 65536
```


## BitView.prototype.sg

BitView#sg():INT32 は、BitView#ug の signed 版です

## BitView.prototype.remainBits

BitView#remainBits:UINT32 は残りのビット数を返します。  
EOS 状態で 0 を返します。

```js
var view = new BitView(new Uint8Array([0, 1]));

view.remainBits // 8 + 8 -> 16
view.u(7)
view.remainBits // 8 + 8 - 7 -> 9
view.u(9)
view.remainBits // 8 + 8 - 7 - 9 -> 0 (END OF STREAM)
view.u(1)
view.remainBits // 8 + 8 - 7 - 9 - 1 -> 0 (END OF STREAM)
view.EOS        // true
```

## BitView.prototype.EOS

BitView#EOS は、**cursor** >= **source**.length で true になります。

EOS は End Of Source の略です。



