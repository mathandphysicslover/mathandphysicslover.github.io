# 物理であそぶ

高校物理から大学物理まで、ブラウザで動くシミュレーションと解説で学べる教材サイトです。

🔗 https://mathandphysicslover.github.io/

## 教材

| 分野 | 教材 | 対象 |
|---|---|---|
| 力学 | [振り子の周期は本当に一定？](https://mathandphysicslover.github.io/pendulum.html) | 高校〜大学1年 |
| 力学 | [空気抵抗があると45°が最遠じゃない？](https://mathandphysicslover.github.io/projectile.html) | 高校〜大学1年 |
| 力学 | [惑星を指で投げる：ケプラー軌道と円・楕円・放物線・双曲線](https://mathandphysicslover.github.io/kepler.html) | 高校〜大学1年 |
| 波動 | [2つの波源による干渉を目で見る](https://mathandphysicslover.github.io/interference.html) | 高校〜大学1年 |
| 電磁気 | [電場と磁場の中の荷電粒子：円運動とE×Bドリフト](https://mathandphysicslover.github.io/lorentz.html) | 高校〜大学2年 |
| 電磁気 | [電磁場ラボ：電荷を揺らすと電磁波が生まれる](https://mathandphysicslover.github.io/emlab.html) | 大学1〜2年 |
| 相対論 | [光が遅い世界の新幹線](https://mathandphysicslover.github.io/relativity.html) | 高校発展〜大学 |
| Python | [Python 数値計算ドリル](https://mathandphysicslover.github.io/python/) | 高校〜大学 |

## ファイル構成

- `index.html` … トップページ（教材一覧）
- `style.css` … 全ページ共通のデザイン
- `*.html` … 各教材（シミュレーションと解説が1ファイルにまとまっています）
- `python/index.html` … Python 数値計算ドリル（Python の実行には [Pyodide](https://pyodide.org/) を jsDelivr から読み込んでいます）
- `about.html` / `privacy.html` … サイトについて・プライバシーポリシー
- `sitemap.xml` / `robots.txt` … 検索エンジン向け
- `ogp/` … SNSでシェアされたときに表示されるカード画像（1200×630）

## 技術

- シミュレーションは素の JavaScript（Canvas）で書いています。ライブラリは使っていません。
- 3D表示には [three.js](https://threejs.org/) と WebGL を使っています。
- 数式の表示には [KaTeX](https://katex.org/) を使っています。
- GitHub Pages で公開しています。
