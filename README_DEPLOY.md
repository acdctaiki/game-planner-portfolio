# Tokura Game Planner Web — FINAL LOCK Candidate

## 構成
- `index.html` — ポートフォリオポータル
- `projects/unchosen/index.html` — UNCHOSEN
- `projects/linkshift/index.html` — LINKSHIFT
- `projects/unlearn/index.html` — UNLEARN
- `documents/` — ポートフォリオ / 各企画書 / 各仕様書 PDF（提出用の固定ファイル名）
- `assets/` — 共通CSS / JS

## documents の固定ファイル名
- `Taiki_Tokura_GamePlanner_Portfolio.pdf`
- `UNCHOSEN_Proposal.pdf`
- `UNCHOSEN_Specification.pdf`
- `LINKSHIFT_Proposal.pdf`
- `LINKSHIFT_Specification.pdf`
- `UNLEARN_Proposal.pdf`
- `UNLEARN_Specification.pdf`

## GitHub Pages への反映
このフォルダの**中身をリポジトリ直下へ置き換える**のが最も確実です。

```text
index.html
assets/
documents/
projects/
.nojekyll
README_DEPLOY.md
QA_CHECKLIST.md
```

既存リポジトリの `documents/` に旧ファイル名のPDFが残っている場合は、最終整理として削除してください。新しいHTMLは上記の固定ファイル名だけを参照します。

## 今回の最終修正
1. UNLEARNデモで、成功前に別解そのものを表示しないよう修正。
2. UNLEARNの候補理由・有効場面・資料名を日本語中心に統一。
3. LINKSHIFTの `ProducePattern` を採用向けWebでは「付与方法」に修正。
4. Web上のPDFリンクを提出用の固定ファイル名へ統一。
5. 3作品のブラウザタブタイトルを統一。
6. ポータルの「3 PROJECTSを見る」等を日本語中心へ統一。
7. documents/ のPDFを日本語最終版へ差し替え。

## 公開URL
`https://acdctaiki.github.io/game-planner-portfolio/`
