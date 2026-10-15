# FINAL QA CHECKLIST

## 実施済み / 静的QA
- [x] HTML 4ファイルを解析
- [x] 内部相対リンク切れ 0件
- [x] Inline JavaScript syntax check 0件
- [x] PDFリンク 7件の実ファイル存在確認
- [x] PDFページ数確認：Portfolio 10 / UNCHOSEN 10+23 / LINKSHIFT 10+14 / UNLEARN 10+23
- [x] 3作品の `<title>` を `作品名 | Taiki Tokura Game Planner Portfolio` に統一
- [x] 旧PDFファイル名へのHTML参照 0件
- [x] LINKSHIFT Web表示の `ProducePattern` を「付与方法」に修正
- [x] UNLEARN候補理由を「最も強い癖 / 第二の癖 / プレイスタイル転換」に統一
- [x] UNLEARNデモの進行ボタンから具体的な別解を削除
- [x] UNLEARNは成功後のみ「学び直しの事実」を表示するJSへ変更

## ゲームロジック整合
- [x] UNCHOSEN：CHOOSE → LIVE → ENCOUNTER後に ACCEPT / REWRITE
- [x] LINKSHIFT：FINISH条件の既存ロジックは変更していない
- [x] UNLEARN：ANALYZE → UNLEARN → DISCOVERY → CONFIRMED → ADAPTED の状態進行を維持
- [x] UNLEARN：ゲーム本編では解法を事前提示しない旨をWebに明記

## 公開後に行う最終ライブQA
- [ ] Portal / UNCHOSEN / LINKSHIFT / UNLEARN をPCで表示
- [ ] スマホ幅で4ページを表示し横スクロール・文字切れを確認
- [ ] PDF 7件をクリックし正しい資料が開くことを確認
- [ ] UNCHOSENデモを1周操作
- [ ] LINKSHIFTで3人の順番を3パターン以上操作
- [ ] UNLEARNで3候補それぞれをUNLEARNし、成功後にのみ事実が出ることを確認
- [ ] 表紙QRから公開Portalへ到達することを確認
