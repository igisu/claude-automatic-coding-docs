# 根拠と適用範囲

## Anthropicの公開事例

- [How Anthropic teams use Claude Code](https://assets.claude.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf#page=5) 5〜7頁。Claude Codeチームの試作・周辺機能と中核処理の使い分け、セキュリティ部門のMarkdown仕様とテスト先行の事例。
- [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) 変更のリスクに応じたPR確認。マージ前の承認と実装中の停止は別の工程。
- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) 機能を小さく分けて進捗を引き継ぐ実験。原例の機能一覧はJSON。本書では人が読める表に変更した。

## 推奨手順と製品ドキュメント

- [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) のPlan、Design、Build、Test、Deploy。intent.md、spec.md、plan.md、CLAUDE.md、REVIEW.mdの役割と検証方法を参考にした。
- [Claude Codeのベストプラクティス](https://code.claude.com/docs/ja/best-practices) 対話による仕様の明文化、実装前の調査、検証と独立レビュー。
- [Claude Codeの指示ファイル](https://code.claude.com/docs/en/memory) 共有指示の読み込み方法。
- [デジタル庁 DS-930](https://www.digital.go.jp/press/f6c7d91a-85ac-48ce-b5d8-c6dbb2495c79) 本文30〜32、44〜45、48〜53、59、62〜68頁。期待値の確定、停止条件、権限の分離を参照。

## このリポジトリでの選択

FEAT・AC・CP番号、調査後に方式を決める順序、ひな形の階層、承認文、全PRを人が最終確認する方針は独自の運用案。「自律実装」「共同実装」は人の関与の仕方を表す。Claude Codeの設定名でも、Anthropic全社の規程でもない。
