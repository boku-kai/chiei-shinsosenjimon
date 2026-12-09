# 真草千字文

智永　隋　楷書・草書（中国）

この作品の、パブリックドメインの画像を集めたものです。書のお手本として見たり、臨書や研究に使ったりできます。

## 画像

| ファイル | 説明 | 作者・所蔵 | 権利 | 出典 |
|---|---|---|---|---|
| [images/01.jpg](images/01.jpg) | One page of the album "Thousand Character clasic in formal and Cursive script" attributed to Zhi Yong(7th century, China | Zhi Yong(7th century, China) | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ZhiYong1000charcter.Color.jpg) |
| [images/02.jpg](images/02.jpg) |  | Ge Xisi | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E6%8F%AD%E5%82%92%E6%96%AF_%E4%B8%B4%E6%99%BA%E6%B0%B8%E7%9C%9F%E8%8D%89%E5%8D%83%E5%AD%97%E6%96%87%E5%8D%B7.jpg) |
| [images/03.jpg](images/03.jpg) | One page of the album "Thousand Character clasic in formal and Cursive script" attributed to Zhi Yong(7th century, China | Reiji Yamashina | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:ZhiYong1000charcter.jpg) |
| [images/04.jpg](images/04.jpg) |  | Zhao Mengfu | Public domain | [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:%E8%B5%B5%E5%AD%9F%E9%A0%AB_%E7%9C%9F%E8%8D%89%E5%8D%83%E5%AD%97%E6%96%87%E5%8D%B7.jpg) |

- `images/` は元の画像の解像度のままです。台・色見本・定規の写った撮影は作品の部分を切り抜き、meta.json の rect に元の画像のどこかを書いています。`thumbs/` は幅 500px のサムネイルです。

## 複製本 (国立国会図書館デジタルコレクション)

戦前などに出た複製本のうち、この作品の面です (表紙・奥付・解説や、同じ本に入っているほかの作品の面は入れていません)。画像は、コマから作品の部分を切り抜いて、向きを立てたものです。meta.json の rect は、元のコマ (原寸) のどこを切り抜いたか、rotate は切り抜いたあとに回した向き (時計回りの度数) です。

| フォルダ | 本 | 刊行年 | コマ数 | 出典 |
|---|---|---|---|---|
| [ndl/1104605/](ndl/1104605/) | 釈智永・真草千文 | 1941 | 68 | [国立国会図書館デジタルコレクション](https://dl.ndl.go.jp/pid/1104605) |

- `ndl/<番号>/images/` は、コマの原寸から作品の部分を切り抜いたもの (縮めていません)、`thumbs/` は幅 500px のサムネイルです。切り抜く前のコマは、出典のページから取れます。

## 字の切り抜き (glyphs/)

本の頁から、字を一字ずつ切り抜いたものです (1587 字)。`glyphs/glyphs.json` に、字ごとの字・書体・元の頁・切り抜いた範囲・元の画像 (IIIF) の URL をまとめています。

**字はすべて候補です。** 本文を頁の字の並びに順に当て、字の枠は自動で割り出したもので、一字ずつは確かめていません。ずれ・読みの誤りがあれば issue で知らせてください。

| 元の本 | 書体 | 字数 | 所蔵 | 出典 |
|---|---|---|---|---|
| 真草千字文 (1941 年の複製) | 楷書 719・草書 868 | 1587 | 国立国会図書館 | [元の本](https://dl.ndl.go.jp/pid/1104605) |

- 切り抜きは、元の頁の原寸のままです (縮めていません)。横倒しに撮られた頁の字は、立てて置いています。

## 書誌 (catalog.json)

作品の題・読み・別名 (aliases: 表記ゆれや通称。墨海の作品検索はこれでも探せます)・書家と書家の読み・書体・時代・国と、伝本や拓本の公開されているページへのリンク (witnesses) です。墨海の作品ページは、ここから書誌情報を出しています。誤りがあれば issue か pull request で知らせてください。

## 釈文 (shakumon/)

本の字を、句読点なしで本のとおりに書き起こしたものです ([shakumon/w024.txt](shakumon/w024.txt)・[shakumon/w024b.txt](shakumon/w024b.txt))。# で始まる行は、底本や書き起こし方の説明です。読み違いがあれば issue か pull request で知らせてください。

## 書き下しと現代語訳 (kundoku.json)

本文を段落ごとに分け、原文 (gen)・書き下し (kaki)・現代語訳 (yaku) を並べたものです。墨海で書いたもので、CC0 1.0 です。状態は「下校正済み」です。誤りがあれば issue で知らせてください。

- `meta.json` に、画像ごとの出典・作者・権利・元の画像の URL をまとめています。

## 権利

画像は、出典のページでパブリックドメイン (または CC0) とされているものだけです。
国立国会図書館の本は、国立国会図書館デジタルコレクションで「インターネット公開 (保護期間満了)」とされているものです。
このリポジトリは [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/deed.ja) です (LICENSE)。
使うときに「墨海」と、画像の所蔵先・出典を書いていただけると助かります。

## 誤りを見つけたら

別の作品の画像が入っている、字の読みや枠がずれている、権利の表示が違う、などに気づいたら、issue で知らせてください。

ほかの作品の画像は [github.com/boku-kai](https://github.com/boku-kai) にあります。
