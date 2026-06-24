# Hi there! 👋 I'm Katsunori Sumiya

東京工業大学 情報理工学院 情報通信系 学士課程。
ユーザー体験（UX）から逆算したWebアプリ開発と、LLMを活用したプロダクト開発に関心があります。
日常の課題解決から、AIを用いた新しい体験の設計まで、フルスタックに手を動かして開発しています。

## 🛠 Tech Stack
- **Languages**: Python, TypeScript
- **Frontend / Backend**: Next.js, Node.js, Vue.js, Flask
- **Database / BaaS**: Supabase, Vercel KV
- **Others**: Gemini API, LINE Messaging API, Git

## 🚀 Featured Projects

### 1. WikiTyping (Wikipedia連動 LLMタイピングゲーム)
Wikipediaの記事をLLMで動的に要約・整形し、タイピング教材として遊べるWebアプリケーション。
- **Technologies**: Next.js / Gemini API
- **Highlights**: フロントエンドの描画（文節ごとのハイライト等）を最適化するため、Gemini APIに対して「文節と読みがなをペアにしたJSON配列」を出力するようFew-shotプロンプティングを設計。タイピングの妨げになる記号を除外するなど、UX向上に向けたLLMの構造化出力制御を実装しました。
- [🔗 リポジトリを見る](https://github.com/katsudontech/wiki-typing) / [🌐 アプリで遊ぶ](https://wiki-typing.vercel.app)

### 2. Coyote Online Forehead
スマホの画面を実際のカードに見立てて、対面でおでこに掲げながら遊ぶことができるWebアプリケーション。
- **Technologies**: Next.js / Supabase
- **Highlights**: Supabaseのリアルタイム機能を活用し、複数プレイヤー間の状態同期を実装。バックエンドのゲームロジック処理では、APIルート（Route Handlers）を無駄に増やさずNext.jsのServer Actionsを活用することで、セキュアかつ効率的なデータ更新処理を実現しています。
- [🔗 リポジトリを見る](https://github.com/katsudontech/coyote-online-forehead) / [🌐 アプリで遊ぶ](https://coyote-online-forehead.vercel.app)

### 3. 求人情報自動検出ツール (スクレイピング & 通知パイプライン)
特定のWebサイトを定期監視し、新着の求人情報を自動で検出してLINEにプッシュ通知するバックエンドツール。
- **Technologies**: TypeScript / Vercel KV / Cheerio / LINE Messaging API
- **Highlights**: Vercel KV（KVS）を用いて前回の取得状態を保持し、差分（新着情報）のみを正確に検知するロジックを実装。対象データのスクレイピングからLINE Botを通じたユーザーへの通知まで、一貫したバックエンドのデータ処理パイプラインを構築しました。
- [🔗 リポジトリを見る](https://github.com/katsudontech/corps-frying)

## 💡 Other Projects
- **Coyote Online**: ボードゲーム「コヨーテ」を完全オンラインで遊べるように開発したWebアプリケーション。
  - [🔗 リポジトリを見る](https://github.com/katsudontech/coyote-online)
- **あつまろっく！**: サークル運営における出欠管理の煩雑さを解消するために開発した、サークルの出欠席管理Webアプリ。
  - [🔗 リポジトリを見る](https://github.com/katsudontech/atsumalock-public)

## 📈 Activities & Interests
- **アルゴリズム・データ構造**: AtCoderにてPythonを用いて競技プログラミングに参加（BFS、DFS、DP、セグメント木などの実装経験）。
- **Others**: ストリートダンス（Lock）

---
💬 **Contact**: [katsudon2005@gmail.com](mailto:katsudon2005@gmail.com)
