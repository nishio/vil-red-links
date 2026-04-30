# PLAN.md

## 現在の計画: 赤リンク議論の初期 ingest

`raw/` にある以下 3 ソースを ingest して `wiki/` を初期構築する。

1. `villagepump-光る言葉リンク問題（赤リンクの利点）.1hop.txt` — 18 ページ。本議論の中心。
2. `villagepump-赤リンクの数と長いタイトルを刻むページ.1hop.txt` — 6 ページ。続編・整理の試み。
3. `shokai-scrapboxで組織内の暗黙知を明文化する.1hop.txt` — 11 ページ。Scrapbox 設計思想の背景資料。

## 方針

- 主軸は villagepump 2 ソース。shokai はサポート資料として概念ページに引用するに留める。
- まず overview を書き、論点と立場の地図を作る。
- そのあと concepts / people / positions / threads / sources を書き分ける。
- 概念ページは公式定義（[赤リンク]ページ等）+ 本議論での争点、の二段構成。

## 次の予定

- ingest 完了後に lint パスを 1 回入れる（人物発言の取りこぼし、立場の矛盾チェック）。
- 残った疑問・未決事項を `wiki/threads/未決.md` か overview にまとめる。
