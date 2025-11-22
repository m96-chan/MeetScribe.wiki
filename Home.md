Welcome to the MeetScribe wiki!

🎯 推奨される開始順序
第1フェーズ: 基盤構築（P1優先）
Infrastructure基盤 (#244, #245, #246) - CI/CD、Docker、依存関係管理
Testing基盤 (#242, #243) - Lint設定、サンプルデータ
Core強化 (#223, #224) - Meeting ID、設定検証
第2フェーズ: Basic Providers実装（P1）
INPUT層 (#206, #207, #208) - File、Zoom、Google Meet
CONVERT層 (#209, #210, #211) - Whisper API、faster-whisper、Gemini
OUTPUT層 (#212, #213, #214, #215, #216) - Markdown、JSON、PDF、Docs、Sheets
第3フェーズ: テスト整備（P1）
ユニットテスト (#236-#239) - 各層のテスト
統合テスト (#240, #241) - E2E、カバレッジ
第4フェーズ: Additional Providers（P2）
LLM拡張 (#219, #220, #221) - ChatGPT、Claude、Gemini
INPUT拡張 (#217, #218, #222) - OBS、WebRTC、Deepgram
第5フェーズ: 公開準備（P2）
ドキュメント (#231-#235) - API Ref、ユーザーガイド、チュートリアル
パッケージング (#249, #250) - Windows、PyPI