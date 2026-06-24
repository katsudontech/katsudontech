# Hi there! 👋 I'm Katsunori Sumiya

東京工業大学 情報理工学院 情報通信系 学士課程。
ユーザー体験（UX）から逆算したWebアプリ開発と、LLMを活用したプロダクト開発に関心があります。
日常の課題解決から、AIを用いた新しい体験の設計まで、フルスタックに手を動かして開発しています。

## 🛠 Tech Stack
- **Languages**: Python, TypeScript, Go
- **Frontend / Backend**: Next.js, Node.js, Flask
- **Database / BaaS**: Supabase
- **Others**: Gemini API, Git, Verilog (ハードウェア記述言語)

## 🚀 Featured Projects

### 1. WikiTyping (Wikipedia連動 LLMタイピングゲーム)
Wikipediaの記事をLLMで動的に要約・整形し、タイピング教材として遊べるWebアプリケーション。
- **Technologies**: Next.js / Gemini API
- **Highlights**: フロントエンドの描画（文節ごとのハイライト等）を最適化するため、Gemini APIに対して「文節と読みがなをペアにしたJSON配列」を出力するようFew-shotプロンプティングを設計。タイピングの妨げになる記号を除外するなど、UX向上に向けたLLMの構造化出力制御を実装しました。
- [🔗 リポジトリを見る](URLをここにいれる) / [🌐 アプリで遊ぶ](URLをここにいれる)

### 2. Coyote Online (リアルタイム通信ボードゲーム)
人気ボードゲーム「コヨーテ」をオンラインおよび対面で遊べるようにしたWebアプリケーション。
- **Technologies**: Next.js / Supabase
- **Highlights**: Supabaseのリアルタイム機能を活用し、複数プレイヤー間の状態同期を実装。バックエンドのゲームロジック処理では、APIルート（Route Handlers）を無駄に増やさずNext.jsのServer Actionsを活用することで、セキュアかつ効率的なデータ更新処理を実現しています。
- [🔗 リポジトリを見る](URLをここにいれる) / [🌐 アプリで遊ぶ](URLをここにいれる)

## 💡 Other Projects
- **サークルの出欠席管理アプリ**: サークル運営における出欠管理の課題を解決するWebアプリ。
- **求人情報自動検出ツール**: 特定の求人情報をスクレイピング・自動処理するツール。
- **お絵かき人狼**: （現在開発中）

## 📈 Activities & Interests
- **アルゴリズム・データ構造**: AtCoderにてPythonを用いて競技プログラミングに参加（BFS、DFS、DP、セグメント木などの実装）。
- **ハードウェア**: Verilogを用いた回路設計・シミュレーションの経験があり、ソフトウェア領域にとどまらず低レイヤーの知見も広げています。
- **Others**: 競技ボードゲーム、ストリートダンス（Lock）

---
💬 **Contact**: [GitHubのリンクやメールアドレスなどを記載]
