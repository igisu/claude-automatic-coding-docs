# Claude Code 開発テンプレート

人が業務上の正解を決め、Claudeが調査・実装・検証を担当するための日本語テンプレートです。Anthropicの公開資料を参考に独自に作成しました。社内ファイルの転載ではありません。

## まず試す

1. [配送先30件の例](examples/delivery.md)で、機能を分ける理由と判断の流れを確認します。
2. 導入先で [CLAUDE.md](CLAUDE.md) と [AGENTS.md](AGENTS.md) を既存の指示に統合し、[開発規約](docs/development-standards.md)・[構成](docs/architecture.md)・[テスト標準](docs/testing.md) に実際のパスとコマンドを記入します。既存ファイルは上書きしません。
3. [依頼文集](docs/prompts.md)から現在の段階だけを送ります。作業用文書は下表のひな形を複製します。山括弧内は記入項目であり、承認の証拠にはなりません。
4. [レビュー基準](REVIEW.md)と[PRひな形](.github/PULL_REQUEST_TEMPLATE.md)で、対象コミットの動作を確認します。

## 開発の順序

```mermaid
flowchart TD
 A[人とAIが目的と制約を整理] --> B[機能に分けて受入条件を決める]
 B --> C[既存コードを調査し業務規則と影響を抽出]
 C --> D[AIが実装案と検証方法を提示]
 D --> E{人が計画と実装方式を承認}
 E -->|見直し| C
 E -->|自律実装| F[承認範囲でテスト先行開発]
 E -->|共同実装| G[次の確認地点までテスト先行開発]
 F --> H{未承認の判断が必要か}
 G --> H
 H -->|はい| I[変更前に報告して終了]
 I -->|要件変更| B
 I -->|設計変更| C
 I -->|範囲を確認し再開| G
 H -->|いいえ・実装完了| J[自己検証と独立レビューとCI]
 J --> K{人が受入判定}
 K -->|差し戻し| D
 K -->|承認| L[マージ]
```

## 文書の置き場所

| 単位 | ひな形 | 保存先の例 | 決めること |
|---|---|---|---|
| 要望 | [intent.md](templates/intent.md) | work/REQ-001/intent.md | 誰のどんな問題を解くか |
| 要望 | [features.md](templates/features.md) | work/REQ-001/features.md | 機能分割・依存・暫定リスク |
| 機能 | [spec.md](templates/spec.md) | work/REQ-001/FEAT-001/spec.md | 正解・対象外・受入条件 |
| 機能 | [plan.md](templates/plan.md) | 同じ機能フォルダ | 変更範囲・順序・検証・実装方式 |
| 必要時 | [test-plan.md](templates/test-plan.md) | 同上 | 複雑な計算や例外の正解表 |
| 必要時 | [checkpoint.md](templates/checkpoint.md) | 同上の CP-001.md または対話 | 途中判断と再開範囲 |
| 継続時 | [progress.md](templates/progress.md) | 同上 | 別セッションへの引き継ぎ |

調査で新しい業務ルールが判明したら仕様に戻ります。小さな変更は機能一覧に計画と受入条件を併記しても構いません。重要なのは、会話を知らない担当者が正解と作業範囲を追えることです。

[導入時の確認と権限制御](docs/setup.md) ／ [参考資料と独自の運用の区別](docs/sources.md)
