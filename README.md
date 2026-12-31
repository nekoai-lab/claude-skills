# claude-skills

月ねこAI（[@nekoai-lab](https://github.com/nekoai-lab)）が実際に使っているClaude Code SKILL集です。

「呼び出したときだけ読み込まれる」設計なので、トークンを無駄に消費しません。
実務で育てたSKILLを順次追加していきます。

---

## SKILL一覧

| SKILL | 説明 | 呼び出し例 |
|-------|------|-----------|
| [security-review](./security-review/SKILL.md) | AIが生成・修正したコードをシニアセキュリティエンジニアの視点でレビュー。OWASP Top 10 / OWASP LLM Top 10 / CVSS準拠。GCP / Python / Next.js対応 | 「セキュリティレビューして」 |
| [agent-design-review](./agent-design-review/SKILL.md) | AIエージェントの仕様書・要件定義をレビュー。ハーネス設計・ツール分類・コンテキスト設計・マルチエージェント構成・陳腐化リスクの5軸で問題を検出 | 「仕様書を見て」「設計レビューして」 |
| [agent-ops-review](./agent-ops-review/SKILL.md) | 運用中・運用開始前のAIエージェントを「安全に運用できているか」の観点でレビュー。隔離・監視・早期兆候・停止権限・タスク設計・エージェント間通信・認証情報・人の監督・開示の9軸で実運用の事故ポイントを検出。設計側は agent-design-review | 「運用チェックして」「本番に出して大丈夫か見て」 |
| [information-design](./information-design/SKILL.md) | スライド・レポート・ダッシュボード・提案書の情報設計。わかりやすく・比較しやすく・誤解なく伝えるための設計原則を適用 | 「情報設計してレビューして」 |
| [public-dashboard-design](./public-dashboard-design/SKILL.md) | 公共ダッシュボードや説明責任が求められる資料に対して、誤解防止・比較しやすさ・信頼性確保を優先した設計ルールを適用 | 「公共向けのダッシュボードをレビューして」 |
| [astro-marketing-site-launch](./astro-marketing-site-launch/SKILL.md) | Astro等の静的マーケ/ブログ/LPを守り(SEO/AIO)・回遊・体験(モバイル/a11y)・信頼(ポリシー/外部送信/フォーム)・攻め(CWV/CRO/計測)・堅牢・運用の視点で作る/監査するチェックリスト。プライバシーポリシー12章立て・AI利用方針・外部送信規律の踏襲パターン含む | 「新しいサイト/LPを作る」「公開前チェックして」「SEO/モバイル/ポリシーを見て」 |
| [ai-release-readiness](./ai-release-readiness/README.md) | AIで作った画像・文章・広告・アプリ・エージェントを、公開・納品・業務利用の前にレビュー。法律やセキュリティが専門でない人に、なぜ危ないのか、最初にどこを確かめるのか、何がそろえば進めるのかを、判定の一覧・解説図・公的資料のリンクつきで解説する。[相談6件と回答の全文](./ai-release-readiness/BENCHMARK.md)つき | 「公開前レビューして」「この画像、商品に使って大丈夫？」 |

---

## 使い方

### Claude Codeへの登録

プロジェクトの `.claude/skills/` ディレクトリにコピーして使います。

```bash
# 例：security-reviewをプロジェクトに追加
mkdir -p your-project/.claude/skills/security-review
curl -o your-project/.claude/skills/security-review/SKILL.md \
  https://raw.githubusercontent.com/nekoai-lab/claude-skills/main/security-review/SKILL.md
```

### 呼び出し方

Claude Codeのチャットで自然に話しかけるだけで自動的に読み込まれます。

```
# セキュリティレビュー
セキュリティレビューして

# コードを指定してレビュー
このコードのセキュリティレビューして
[コードを貼る]

# エージェント設計レビュー
仕様書を見てレビューして
[仕様書を貼る]
```

---

## SKILLの設計思想

- **呼び出し型**：毎回コンテキストに入るCursorルールと違い、必要なときだけ読み込む
- **実務ベース**：教科書的なチェックリストではなく、実際のインシデントから逆算した観点
- **コード付き**：抽象的な指摘ではなく、具体的な修正案をコードで返す
- **AI固有のリスクを含む**：従来のセキュリティチェックリストにないプロンプトインジェクション・SSRFなどに対応

---

## 関連リポジトリ

- [nekoai-lab/agent-design-docs](https://github.com/nekoai-lab/agent-design-docs) — AIエージェント設計思想ドキュメント（Zenn Book付録）

---

## Author

**月ねこAI / nekoai-lab**

- GitHub: [@nekoai-lab](https://github.com/nekoai-lab)
- Zenn: [月ねこAI](https://zenn.dev/nekoai)
- note:「月ねこAIニュース」

---

## License

MIT
