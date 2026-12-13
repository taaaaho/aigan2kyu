# aigan2kyu

iOS アプリ「愛玩動物2級」(愛玩動物飼養管理士2級の認定試験に向けた学習アプリ)の公開情報(サポート・プライバシーポリシー・利用規約)。GitHub Pages(公開リポジトリ taaaaho/aigan2kyu の `main` ブランチの `/docs`)で公開している(2026-12-13 公開)。

- サポート: https://taaaaho.github.io/aigan2kyu/
- プライバシーポリシー: https://taaaaho.github.io/aigan2kyu/privacy.html
- 利用規約: https://taaaaho.github.io/aigan2kyu/terms.html

アプリ本体は `../aigan`。アプリの設定画面はこの3つの URL を開く(`aigan/Nikukyu/Settings/PrefsScreen.swift`)。

## 直すとき

- ページは手書きの HTML(`docs/*.html`)と `docs/style.css`。ビルドは要らない。`docs/icon.png` はアプリのアイコンを 256px に縮めたもの(`aigan/Scripts/make_icon.py` を直したら作り直す)
- アプリが App Store で公開されたら、`docs/index.html` の `APP_STORE_ID` を **6846581001**(App Store Connect のアプリ ID)に2か所置き換える(スマートアプリバナーのコメントを外す・`APP_STORE_LINK` の行をボタンにする)。公開前はストアのページが開けないので「配信の準備中」のままにする
- 価格(¥800)・問題数(600問)・無料の範囲(75問など)を変えたら、`docs/index.html` の冒頭・表・FAQ(本文と JSON-LD の両方)と `aigan/app_store_listing.md` を直す
- 「試験の基本」の表は、試験のたびに実施団体のページ(https://www.jpc.or.jp/kanrishi/)で確かめて書き換える。次の試験日は 2027-02-28・2027-11-28・2028-02-27
- 実施団体の名前は「試験の基本」の出典リンクにだけ置く。アプリの名前・見出しには使わない(`aigan/app_store_listing.md` 0章)

本アプリは個人が制作した非公式の学習アプリで、試験の実施団体とは関係がなく、その承認や推奨を受けたものではありません。
