# LOG

## 2026-05-01

### 初回 ingest 完了

- `raw/initial.txt` の意図（井戸端コミュニティの「赤リンク」議論を整理する）と `llm-wiki.md` のパターンに従って wiki 初期構築。
- 3 つのソースファイルを `raw/` から読み込み:
  - `villagepump-光る言葉リンク問題（赤リンクの利点）.1hop.txt`
  - `villagepump-赤リンクの数と長いタイトルを刻むページ.1hop.txt`
  - `shokai-scrapboxで組織内の暗黙知を明文化する.1hop.txt`
- ファイル作成:
  - `CLAUDE.md`（スキーマ）, `PLAN.md`, `LOG.md`
  - `wiki/` 配下に 5 軸（concepts, people, positions, threads, sources） + index/log/overview を作成
- 詳細は [wiki/log.md](wiki/log.md)。

### 次にやるとよいこと（提案）

- 議論が動いたら（特に [絶対に赤リンクを作る自由を守りたい](https://scrapbox.io/villagepump/絶対に赤リンクを作る自由を守りたい) や派生ページが更新されたら）追加 ingest。
- lint パス: 各 wiki ページの相互リンクが切れていないか確認。
- 不参加者だが言及される人物（`shokai` 等）への引用がもっと深掘りに値するなら、shokai 関連ソースから個別ページを切り出す。

## 2026-05-01（2 回目）

### 追加 ingest: 絶対に赤リンクを作る自由を守りたい（更新版）

新ソース `raw/villagepump-絶対に赤リンクを作る自由を守りたい.1hop.txt`（2026-04-30T18:09 時点のスナップショット）を取り込み。

主な変化は [nishio](wiki/people/nishio.md) が議論に本格参戦したこと:

- 3 つの投票すべてに参加（数の問題=1, 将来=1, 完全に理解できていない=同意）
- [YAGNI](wiki/concepts/YAGNI.md) を引用、「メンテナンス」用語のバイアス批判、抱き合わせ批判、片面リスク批判
- 「リンクサジェストに空ページが推薦される現象は **赤リンクのメリットを表す現象**」という解釈反転を提示

新規ページ 2 件、更新ページ 7 件。詳細は [wiki/log.md](wiki/log.md)。
