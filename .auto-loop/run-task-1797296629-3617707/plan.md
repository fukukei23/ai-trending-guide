🟡[GLM]

# 計画: NationalSecurityAgency/ghidra の評価（ai-eval・毎日1件必ず提示）

## 1. 概要
- **既存実測（重要）**: ghidra は **2026-12-04 に再評価済み**で verdict=skip が `30_RESEARCH/MCPサーバー/2026-06-24_GitHub急上昇AIリポジトリ10選評価.md` L951-959 に記録済み（Apache-2.0・102,043 stars・pushed 2026-12-02・「自環境にネイティブバイナリ解析の日常課題が実在しない」がskip根拠）。再評価トリガー=「`reverse-engineer-anything` スキルでネイティブバイナリ深解析の実例が発生した時」
- 本タスクは仕様 v1.2 G2「毎日1件必ず提示」由来の自動起票のため、**本日は「skip維持の再実測確認」を最小ゴール**とする：①pending/skipped状態の突合 ②12-04以降に再評価トリガー条件が変化していないかのSSOT検索 ③gh API最新実測（stars/pushed）を追記した評価更新+Liteレビュー ④pending/skipped書き戻し

## 2. 実装手順
1. **突合実測**: `00_SYSTEM/stats/ai-repo-watch.log` で ghidra の RESTORE/skip 復帰行を確認（2026-11-16 RESTORE C-composite の記録あり）
2. **トリガー条件の再確認**: SSOT検索（v2 `cli.py "reverse-engineer-anything ネイティブバイナリ 深解析 実例" --top 5`）で12-04以降に REA 深解析の実例が発生していないか確認（ゼロ件なら2回再検索を報告）
3. **ai-evalスキル発動**: gh API実測（stars・pushed日・license・アーカイブ状態）を当日時点で再取得し、`10選評価.md` のghidraセクションに「2026-12-15 再実測（skip維持確認）」を追記。triggers条件が変化していない場合は verdict=skip維持（根拠を当日実測に更新）・multi-llm-review-lite 1機でツッコミ取得
4. **書き戻し**: ai-eval の規定に従い pending/skipped 状態を書き戻し（skip維持なら skipped 行の実測日更新）
5. **記録**: ssot-record スキルで `01_DECISIONS/ai-trending/` 配下に評価記録+日記サマリー（コード変更ゼロのためバックログ該当行は[x]化提案をふくけいへ）

## 3. テスト方針
- **テスト区分: 対象外**（コードファイル変更なし・評価md執筆のみ。起票時宣言 choice=3 と一致）
- 検証は CLI 実測コマンドの exit code と出力引用で代替（jq/grep での md セクション実在確認・書き戻し後の state 突合）

## 4. 想定リスク
- **二重評価リスク**: 12-04評価が既に存在するため「新規評価mdを別途作成」すると真実のソースが増える → 既存セクションへの追記更新で対応（新規md作成はしない）
- **トリガー条件の見落とし**: 12-04以降に REA 実例が発生済みなら skip維持は誤り → 手順2のSSOT検索を skip 維持宣言の前提とする（実例ありなら評価を keep 方向へ再判定）
- **spec矛盾**: 毎日1件必須が「新規リポの初評価」を想定している場合、既eval済みリポの再実測で足りるかはふくけい判断が必要な可能性 → 報告時に明記

## 5. 受け入れ条件
- `30_RESEARCH/MCPサーバー/2026-06-24_GitHub急上昇AIリポジトリ10選評価.md` の ghidra セクションに 2026-12-15 実測日付の追記が存在（grep で確認・exit code 0 を添付）
- 当日の gh API 実測値（stars・pushed・license）が生ログ付きで記載されている
- 再評価トリガー条件（REA実例の有無）のSSOT検索結果（1回目N件→再検索M件）が報告されている
- pending/skipped 書き戻し後の状態突合コマンドの生 exit code を添付
- ssot-record による記録（01_DECISIONS+_INDEX+日記）が完了している
- **テスト区分: 対象外**（コード変更ゼロ・新規テストなし・coverage 指標なし=該当なし矛盾なし）

---
📋 あなたがやること: なし（自動実行）・skip維持の再実測で足りるかの判断は完了報告時に確認します。

📊 文脈: hook実測なし

🟡[GLM]
