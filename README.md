# 物理であそぶ

高校物理から大学物理まで、ブラウザで動くシミュレーションと解説で学べる教材サイトです。

🔗 https://mathandphysicslover.github.io/

## 教材

| 分野 | 教材 | 対象 |
|---|---|---|
| 力学 | [振り子の周期は本当に一定？](https://mathandphysicslover.github.io/pendulum.html) | 高校〜大学1年 |
| 力学 | [空気抵抗があると45°が最遠じゃない？](https://mathandphysicslover.github.io/projectile.html) | 高校〜大学1年 |
| 波動 | [2つの波源による干渉を目で見る](https://mathandphysicslover.github.io/interference.html) | 高校〜大学1年 |
| 電磁気 | [電場と磁場の中の荷電粒子：円運動とE×Bドリフト](https://mathandphysicslover.github.io/lorentz.html) | 高校〜大学2年 |

## ファイル構成

- `index.html` … トップページ（教材一覧）
- `style.css` … 全ページ共通のデザイン
- `*.html` … 各教材（シミュレーションと解説が1ファイルにまとまっています）
- `about.html` / `privacy.html` … サイトについて・プライバシーポリシー
- `sitemap.xml` / `robots.txt` … 検索エンジン向け

## 技術

- シミュレーションは素の JavaScript（Canvas）で書いています。ライブラリは使っていません。
- 数式の表示には [KaTeX](https://katex.org/) を使っています。
- GitHub Pages で公開しています。
