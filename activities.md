# 活動実績

総合型選抜の志望理由書・活動報告書に書ける活動のまとめ。

## 専門分野

セキュリティ、形式検証

## 研究活動

- **CSS2026 ブロックチェーンワークショップ(BWS)**
  Ethereum のコンセンサス仕様に明示されない安全性の前提条件を調べた論文で筆頭著者を務めた

- **Nyx Foundation との共同研究 — SPECA**(Ethereum Foundation セキュリティグラント採択、プロトタイプ納品済み)
  AIエージェントを用いた仕様駆動セキュリティ監査フレームワーク。EIP・コンセンサス仕様の自然言語テキストからセキュリティプロパティを抽出し、複数のクライアント実装を横断監査する
  - 担当: Lean 4 連携基盤(speca-lean4-plugin)、CLI・Web UI、脆弱性データセットの構築
  - パイプライン: 仕様読解 → セキュリティプロパティ生成 → 実装箇所の特定 → LLM による3段階調査(対応付け・成立確認・自己検証) → Kurtosis devnet での再現確認。各段階の出力を残し、診断担当者が根拠をたどれる設計
  - 重大な性質から Lean 4 で形式化し、そこから派生するプロパティに優先順位を付ける手法で、40件の優先診断項目に整理
  - 監査実績: Ethereum の合意層6実装・実行層5実装の計11実装を監査し、最終報告書にまとめて納品
  - MIT ライセンスで公開。npm パッケージ `speca-cli`、ドキュメント: https://speca.pages.dev
  - 成果: Sherlock Ethereum Fusaka Audit Contest(10ターゲット・366投稿)の対象脆弱性15件すべてを検出(うち8件は全自動)、コンテスト未検出の暗号不変条件違反を含む4件の修正確定バグを追加発見。RepoAudit ベンチマークで precision 88.9% / recall 100%(F1=0.94)

## 論文

- "Beyond Code Reasoning: Specification-Anchored Auditing of Multi-Implementation Distributed Protocols"(共著、arXiv:2604.26495)。ICLR 2026 Agent Workshop 採択論文を複数実装横断の設定へ発展させたもの。NDSS'27 に投稿、ベースライン比較実験を追加して次のトップ会議へ再投稿予定
- Lean Atlas に関する技術論文(arXiv:2604.16347)

## 形式検証

- **gasper-lean4**: Gasper コンセンサスの3定理(Accountable Safety / Plausible Liveness / Slashable Bound)を Lean 4 で形式化。選択公理を排除した構成としては初(使用公理は Quot.sound と propext のみ)。外部ピアレビュー実施
- **speca-lean4-plugin**: Lean 4 の定理を SPECA の監査プロパティへ自動変換するブリッジ。各定理の証明状態を collectAxioms ベースで検証し、sorry-free・choice-free でないものを「証明済み」として出力しない設計
- **eth-total-supply-safety**: ETH 総供給量の安全性を有限支持の残高関数としてモデル化。3333定理すべて証明済み
- **ethereum-vuln-dataset**: Ethereum クライアントの公開された修正・アドバイザリ・CVEを集め、修正前後のコード・処理の種類・根本原因を整理した脆弱性データセット。実際のクライアント脆弱性66件(CRITICAL 3 / HIGH 63)を Lean 4 の命題として定式化し、115の検証義務・118プロパティを抽出。欠陥分類をプロンプトの「秘伝のタレ」として使い、抽象的なプロパティを「どの値を・いつ・何と比較するか」まで書いた具体的な診断項目へ具体化する材料にした

## ツール

- **Lean Atlas**: Lean 4 プロジェクトの依存グラフを可視化するツール。AI生成証明の「意味的ハルシネーション」(型は通るが意図した主張を表していない証明)を人間がレビューしやすくする。Lean Compass アルゴリズムがレビュー対象を27–99%削減。ライブデモ: https://lean-atlas.nyx.foundation/demo

## セキュリティ実務

- Web3 プロトコルのバグバウンティに向けた監査・PoC 検証
- 既存システム・オープンソースの脆弱性調査・修正

## 開発

- **DisLounge**(Discord 向け Web サービス): 機能開発・セキュリティ強化
- 個人制作: ゼロ知識証明を使った Webアプリ、ハードウェアの自作指令器 など

## 書類化するときのメモ

- 論文・発表はタイトル・共著者・URL を確認して正式に記載する
- 各活動で「何を問題と捉え、何を作り、何が分かったか」を1本のストーリーにすると志望理由書に繋げやすい
- 共同研究の未公表情報(個別クライアントの未修正脆弱性など、coordinated disclosure 中のもの)はこのリポジトリに書かない
