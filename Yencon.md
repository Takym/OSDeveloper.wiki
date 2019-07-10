Yencon Environment Configuration
================================
Copyright (C) 2019 Takym.

## Summary
Yencon is stands for "Yencon Environment Configuration" (recursive acronym).
You can write "Yencon environment configuration file".
The structure is similar to the initialization file and also saved with text and binary format.
This was developed to use for OSDeveloper.

* [日本語/Japanese](https://github.com/Takym/OSDeveloper/wiki/ヱンコン)

## Examples
Below is an example of the text format.
```Yencon
; Rough specification for Yencon environment configuration file
; This is a comment out.
; Identifiers (key names) can use alphanumeric characters, and an underscore only.
; Strings need to be surrounded by double-quotation.
Name="String Value"
; Hierarchical structures are represented by {}.
Root={
    ItemOfRoot="abcdef"
    SubKey={
        ; Numbers can be used at the beginning of key names.
        0=#05
        1=#16
        2=#27
        3=#38
        4=#49
    }
}
; Numbers need to be started with #.
Number=#123
; Boolean values are represented by T and F.
Positive=T
Negative=F
; Line breaks and quotation marks should be escaped.
EscapedText="\qHello, World!!\q\r\n\tBye! See \'you\' next time. \\\\"
; The empty section.
EmptySection={}
; Null-value.
NullValue=_
```

## Format
 * Yencon has 3 formats: the text format, the binary format, and the resource format.
	* **The Text Format** is used for setting files such can be edited by a user.
	* **The Binary Format** is a small volume format and used for setting files such cannot be edited by a user.
	* **The Resource Format** cannot be recognized the format such as **The Text Format** and **The Binary Format** by file extension.
 * All values called keys and there is a null-value, comment, section, string, number, and boolean.
	* Key names can use half-width (ASCII) alphanumeric characters (0-9, A-Z, a-z) and undersocres (_).
	* Also, key names can be started with numbers.

## The Text Format
In the text format, keys are notated like "Name=Value".
An equal sign must be half-width (ASCII).
```Yencon
Name="String Value"
```
A key can define 1 per a line.
One line can contain only one key.
First character at the value is called a "type specifier".
A value thet can be written in multiple line has a "type terminator" to indicate the end.
The recommended charset is UTF-16.
So, OSDeveloper can only read a UTF-16 encoded text file.

## The Binary Format
In the binary format, the header information is saved on the beginning of a file.
The header information contains below:

|Name               |Offset (Hex)|Size (Bytes)|Description                                                           |
|:------------------|-----------:|-----------:|:---------------------------------------------------------------------|
|Signature          |         +00|         4 B|For file recognition. The value must be "62 59 43 4E".                |
|Key Name Mode      |         +04|         1 B|Flags of the key name. Described later.                               |
|Version Information|         +05|         3 B|Representing the type of perser that wrote a file. Now is "00 00 00". |
|Reserved           |         +08|         4 B|Unused and recommended to fill whole fields with "0xFFh".             |
|Count of Keys      |         +0C|         4 B|Count of keys in the root section. This is not count of whole keys in |
|                   |            |            |the file. This value is un unsigned 32-bit integer.                   |

Key Name Mode contains below:

|Position from left|Contents                                                    |
|-----------------:|:-----------------------------------------------------------|
|               1-2|Size of the number representing the length of the key name. |
|                  |"00": 8-bit, "01": 16-bit, "10": 32-bit, "11": 64-bit.      |
|                  |But, 64-bit is not enabled now.                             |
|                 3|Charset of the key name.                                    |
|                  |"0": UTF-16, "1": ASCII                                     |
|               4-8|Unused.                                                     |

After the header, there is keys 
After the header information, there are keys as many as the "number of keys" specified in the header.
Key contains below:

|Name           |Offset (Hex)|Size (Bytes)|Description                                                       |
|:--------------|-----------:|-----------:|:-----------------------------------------------------------------|
|Size of Name   |         +00|         ? B|Size of key name. Size of this value is depends on Key Name Mode. |
|Name           |         +??|         ? B|Name of key. Encoding is depends on Key Name Mode.                |
|Type Identifier|         +??|         1 B|Type of key.                                                      |
|Value          |         +??|         ? B|Value of key. A different format for different types.             |

## Same Key Name
If there is a same key name in the same section, a key that defined later is prioritized.

## Type List
Describes types of keys of Yencon.

### Null Value
 * Type Identifier in The Binary Format: "0x00h"
 * Type Specifier  in The Text   Format: "_"
 * Type Terminator in The Text   Format: nothing
 * Represents null or empty value.

### コメント
 * バイナリ形式での型識別子: 「0xFFh」
 * テキスト形式での型指定子: 「;」
 * テキスト形式での型終了子: 改行
 * プログラムで参照されない値を表します。
 * キー名は省略する事ができます。
 * キー名が省略された場合、システム上では一時的なGUIDが割り当てられます。
 * バイナリ形式では以下の様に表します。これは文字列と同じ様な形式です。

|名前    |オフセット (16進数)|サイズ (バイト単位)|説明                                              |
|:-------|------------------:|------------------:|:-------------------------------------------------|
|大きさ  |                +00|                4 B|コメントの長さです。符号無し32ビットで指定します。|
|コメント|                +??|                ? B|コメントです。UTF-16で記述します。                |

### セクション
 * バイナリ形式での型識別子: 「0x01h」
 * テキスト形式での型指定子: 「{」
 * テキスト形式での型終了子: 「}」
 * キーの集まりを表します。
 * テキスト形式では波括弧の中にそのままキーを書きます。
 * バイナリ形式ではキーの数を符号無し32ビットで記述し、キーの数だけ子キーを書きます。

### 文字列
 * バイナリ形式での型識別子: 「0x02h」
 * テキスト形式での型指定子: 「"」
 * テキスト形式での型終了子: 「"」
 * 文字列を表します。
 * テキスト形式では以下の形式でエスケープされています。

|エスケープ文字|実際の文字|
|:------------:|:--------:|
|\y            |\         |
|\p            |'         |
|\q            |"         |
|\s            |(半角空白)|
|\S            |(全角空白)|
|\t            |(タブ)    |
|\n            |(改行, LF)|
|\r            |(改行, CR)|

 * バイナリ形式では以下の様に表します。

|名前  |オフセット (16進数)|サイズ (バイト単位)|説明                                            |
|:-----|------------------:|------------------:|:-----------------------------------------------|
|大きさ|                +00|                4 B|文字列の長さです。符号無し32ビットで指定します。|
|文字列|                +??|                ? B|文字列です。UTF-16で記述します。                |

### 数値
 * バイナリ形式での型識別子: 「0x03h」
 * テキスト形式での型指定子: 「#」
 * テキスト形式での型終了子: 無し
 * 符号無し64ビット整数値を表します。

### 論理値
 * 論理値は解析器の最適化の為、「真」と「偽」で型が変わります。
#### 真
 * バイナリ形式での型識別子: 「0x04h」
 * テキスト形式での型指定子: 「T」
 * テキスト形式での型終了子: 無し
 * 「真」の値を表します。
#### 偽
 * バイナリ形式での型識別子: 「0x05h」
 * テキスト形式での型指定子: 「F」
 * テキスト形式での型終了子: 無し
 * 「偽」の値を表します。

## 拡張子
 * テキスト形式の場合、拡張子は「.tycn」または「.ycn」になります。
 * バイナリ形式の場合、拡張子は「.bycn」または「.ycn」になります。
 * リソース形式の場合、拡張子は「.rycn」または「.ycn」になります。
 * OSDeveloperでは、テキスト形式に「.inix」、バイナリ形式に「.cfg」を利用しています。

## 今後追加予定の機能
これは追加予定の機能です。追加されない場合もあります。
 * オブジェクトの直列化機能
	* クラスをシリアル化/逆シリアル化する事で、読み込み/書き込み処理が短く書ける。
 * スキーマ機能
	* 自動的にヱンコンファイルの内容を検証できるようになる。
 * キー名モードに数字モードを追加する。
	* これにより、バイナリ形式で数字のキー名が少量になる。
 * 文字列値やコメントの文字列長を保持する値の大きさを変えれる様にする。
	* 「キー名モード」の「大きさ」の様な機能。
 * 文字列値やコメントの文字コードの種類を増やす。
	* これにより、バイナリ形式で文字列の表現の幅が増える。
 * テキスト形式でキー名を「==」「:=」「=:」「::」「:」でも区切れる様にする。
 * 数値の種類を追加する。
	* 0～255までの数値は少量で表現できる様になる。
	* 浮動小数点数値を表現できる様になり、文字列で小数を表現する必要が無くなる。
 * エラー情報に行番号を追加する。
 * 列挙文字列を追加して、文字列が有効か無効か確認できる様にする。
	* バイナリ形式では数値だけで保存できる様になる。
 * 日時専用の型
	* バイナリ形式では6バイトで保存できる様になり、長い文字列を保存する必要が無くなる。
