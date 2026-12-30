# 不動産価格予測の事前登録

国土交通省「不動産情報ライブラリ」が公表する取引価格をもとにした予測を、**公表の前に**固定して公開する場所です。最初のテーマは、中古マンションの㎡単価(市区町村×四半期の中央値)です。テーマは今後増えることがあり、各登録の文書に、何を予測したかと採否の基準を書いています。公表後に答え合わせをし、当たった予測も外れた予測も記録に残します。

## データの出典
出典：国土交通省　不動産情報ライブラリ（https://www.reinfolib.mlit.go.jp/）「不動産取引価格情報」をもとに作成者が加工して作成。取引価格÷面積で㎡単価を計算し、市区町村×四半期の中央値を集計したうえで予測している。予測は作成者によるもので、国土交通省が作成・公表したものではない。

このサービスは、国土交通省の不動産情報ライブラリのAPI機能を使用していますが、提供情報の最新性、正確性、完全性等が保証されたものではありません。

## 置いてあるもの
`<登録日>-<テーマID>-<短い名前>-<対象四半期>/` ごとに、次の2つ(最初の登録だけは `<登録日>-<モデル>-<対象四半期>/`)。
- `*.md`: 事前登録の文書(対象、学習に使ったデータ、比べる相手、採否の基準)
- `*.csv`: 予測(市区町村コード、年、四半期、予測した㎡単価)

## 公表前に固定されていたことの確かめ方
1. Internet Archive の魚拓(下の一覧)を開き、保存日時が対象四半期の公表日より前であることを確かめる。保存日時は Internet Archive が記録したもので、登録者は変更できない。
2. 魚拓の中身のハッシュ値が、`*.md` に書かれた sha256 と一致することを確かめる。魚拓のURLの日時の後ろに `id_` を付けると、保存した中身そのものが取れる。圧縮されて返ってくるので `--compressed` を付ける。
```
curl -s --compressed "https://web.archive.org/web/<保存日時>id_/<元のURL>" | shasum -a 256
```
gitのコミット日時やタグは登録者が変更できるため、証拠としては1と2を使ってください。

## 一覧
| 登録 | 対象 | 魚拓の保存日時(日本時間) | 魚拓 | 答え合わせ |
| --- | --- | --- | --- | --- |
| 20261117-m3-2026Q3 | 2026年第3四半期(488市区町村) | 2026-11-19 23:58 | [md](https://web.archive.org/web/20261119145850/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/bf69b2b8905b5fe06500dd081002e0b500f4d458/20261117-m3-2026Q3/20261117-m3-2026Q3.md) [csv](https://web.archive.org/web/20261119145857/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/bf69b2b8905b5fe06500dd081002e0b500f4d458/20261117-m3-2026Q3/20261117-m3-2026Q3.csv)(sha256 一致を確認済み) | 未 |
| 20261230-T-0003-house-blend-2026Q3 | 2026年第3四半期 | (保存日時を確認して記入。公開 2026-12-30) | [20261230-T-0003-house-blend-2026Q3.md](https://web.archive.org/web/*/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/bdc3e8a9d6b78922a759289eb07afefe169ac76e/20261230-T-0003-house-blend-2026Q3/20261230-T-0003-house-blend-2026Q3.md) [20261230-T-0003-house-blend-2026Q3.csv](https://web.archive.org/web/*/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/bdc3e8a9d6b78922a759289eb07afefe169ac76e/20261230-T-0003-house-blend-2026Q3/20261230-T-0003-house-blend-2026Q3.csv) | 未 |
| 20261230-T-0003-house-m3-2026Q3 | 2026年第3四半期 | (保存日時を確認して記入。公開 2026-12-30) | [20261230-T-0003-house-m3-2026Q3.md](https://web.archive.org/web/*/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/dd88cc54e9450604a4e36f6f41b47b8c9ca75713/20261230-T-0003-house-m3-2026Q3/20261230-T-0003-house-m3-2026Q3.md) [20261230-T-0003-house-m3-2026Q3.csv](https://web.archive.org/web/*/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/dd88cc54e9450604a4e36f6f41b47b8c9ca75713/20261230-T-0003-house-m3-2026Q3/20261230-T-0003-house-m3-2026Q3.csv) | 未 |
| 20261230-T-0003-house-pref-eb-2026Q3 | 2026年第3四半期 | (保存日時を確認して記入。公開 2026-12-30) | [20261230-T-0003-house-pref-eb-2026Q3.md](https://web.archive.org/web/*/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/93c8b041706e71abfcb4f8dd13d38b8ec71ad1aa/20261230-T-0003-house-pref-eb-2026Q3/20261230-T-0003-house-pref-eb-2026Q3.md) [20261230-T-0003-house-pref-eb-2026Q3.csv](https://web.archive.org/web/*/https://raw.githubusercontent.com/yoshinaga2015/reos-preregistrations/93c8b041706e71abfcb4f8dd13d38b8ec71ad1aa/20261230-T-0003-house-pref-eb-2026Q3/20261230-T-0003-house-pref-eb-2026Q3.csv) | 未 |
