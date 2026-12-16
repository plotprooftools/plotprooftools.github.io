# グラフ化ツール / CSV Graph Tool

![グラフ化ツールの画面](og.png)

CSV・Excel の測定データを、ブラウザだけでグラフにするツールです。インストール不要で、データはお使いの PC の中だけで処理されます。

**▶ 使ってみる： https://plotprooftools.github.io/**　（English: https://plotprooftools.github.io/en/ ）

## できること

- **自動でグラフ化**：見出しの行・横軸（日時または数値）・表示する項目を自動で選びます。数十万行でも拡大・縮小がなめらかです。
- **日ごとのファイルを結合**：複数のファイルを時刻の順に1本につなげます。列は見出しの名前で合わせ、重なった時刻や抜けた日も扱います。
- **データの間隔を変更**：1秒ごとのデータを10分ごとなどにまとめます（その時刻の値・平均・最大・最小）。
- **根拠をたどれる Excel 出力**：Excel のグラフとして保存し、グラフをクリックすると元のセル範囲が分かります。元のファイル名と行番号も残ります。
- **全行の照合**：[照合ツール](https://plotprooftools.github.io/%E7%85%A7%E5%90%88%E3%83%84%E3%83%BC%E3%83%AB.html) が、出力した Excel を元のファイルから計算し直して全行を突き合わせます。

7種類の見本データ（すべて乱数の模擬データ）で、ファイルがなくても試せます。詳しくは [使い方](https://plotprooftools.github.io/%E4%BD%BF%E3%81%84%E6%96%B9.html) をご覧ください。

紹介記事：[数十万行の測定CSVをブラウザだけでグラフ化し、Excelで「根拠の行」までたどれるツールを作った（Zenn）](https://zenn.dev/plotprooftools/articles/ae50142ba692f1)

## データの扱い

- 読み込んだデータは外部に送信しません。ブラウザの中だけで処理します。
- 公開ページでは、利用回数（開いた・使った・保存した）だけを [GoatCounter](https://www.goatcounter.com/) で匿名で数えています。ファイル名や中身は送りません。

## ご意見・不具合の報告

[Issues](https://github.com/plotprooftools/plotprooftools.github.io/issues) からお寄せください。データのファイルそのものは添付しないでください（形が分かる数行で十分です）。

---

## CSV Graph Tool (English)

Plot large CSV / Excel data right in your browser. Nothing to install; your data never leaves your PC.

**▶ Try it: https://plotprooftools.github.io/en/**

- **Automatic charts** – the header row, X axis (date/time or number) and series are picked automatically; smooth zooming with hundreds of thousands of rows.
- **Join daily files** – files are joined in time order, matching columns by header name and handling overlaps and missing days.
- **Resample** – turn 1-second data into 10-minute data (first value, average, maximum or minimum).
- **Traceable Excel export** – native Excel charts that point to their cells, with source file names and row numbers.
- **Verify every row** – the [Verify tool](https://plotprooftools.github.io/en/verify.html) recalculates every row of an exported workbook from the source files.

Try it with 7 built-in samples (random, made-up data). See the [guide](https://plotprooftools.github.io/en/guide.html). Introductory article (in Japanese): [Zenn](https://zenn.dev/plotprooftools/articles/ae50142ba692f1)

**Privacy** – data is processed only in your browser. On the public site, only anonymous usage counts (opened, used, saved) are recorded with GoatCounter; file names and contents are never sent.

**Feedback** – please use [Issues](https://github.com/plotprooftools/plotprooftools.github.io/issues). Do not attach data files.

---

使用ライブラリ / Libraries: [uPlot](https://github.com/leeoniya/uPlot) (MIT), [SheetJS Community Edition](https://sheetjs.com/) (Apache-2.0) – see [LICENSES.txt](LICENSES.txt).
