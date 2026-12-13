# Money Compass

お金のシミュレーター。漠然としたお金の不安を、手元で理論値を計算して小さくするための静的サイトです。ビルド不要、HTMLファイルだけで動きます。

- `index.html` … 住宅ローン編(土地・建物の変動金利ローン。5年ルール・125%ルール・未払利息・金利シナリオ)
- `overview.html` … 家計全体の航路図(試作版。教育費・車・投資・NISAを含む資産推移)

入力はブラウザの localStorage にだけ保存され、外部には送信されません。

## 公開(GitHub Pages)

Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` にすると公開されます。

## 手元で開く

`index.html` をブラウザで開くだけで動きます。
