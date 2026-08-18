# Katsunori Sumiya

東京科学大学 工学院 情報通信系の学士課程に所属しています。

身近な不便や、実際に使う人の課題を起点にWebアプリを個人開発しています。特にReact・Next.jsを使ったフロントエンドと、操作の分かりやすさや利用場面から逆算したUI設計に関心があります。

個人開発では、要件整理、UI設計、フロントエンド、バックエンド、データベース、認証・認可、テスト、デプロイまで一通り担当しています。現在は、実際の開発チームで設計やコードレビューを経験し、よりよいプロダクトの作り方を学べる長期インターンを探しています。

## Skills

- **Frontend:** TypeScript / React / Next.js / Tailwind CSS
- **Backend:** Next.js Server Actions / Route Handlers / Node.js
- **Database・BaaS:** Supabase PostgreSQL / Supabase Realtime / Vercel KV
- **External Services:** Gemini API / Wikipedia API / LINE Messaging API / LIFF
- **Quality・Tools:** Vitest / Node.js test runner / ESLint / Git / Vercel

## Featured Projects

### 1. [StanParty](https://github.com/katsudontech/stanparty)

> テーマパークなどの待ち時間に、友人と複数のパーティーゲームを遊べるスマートフォン向けWebサービスです。

[デモ](https://stanparty.katsudon.app) / [リポジトリ](https://github.com/katsudontech/stanparty)

**使用技術:** Next.js / React / TypeScript / Tailwind CSS / Supabase PostgreSQL / Supabase Realtime / Supabase Auth / Vitest

- ルーム作成、参加者管理、待機画面、ゲーム選択を共通基盤として実装し、ゲーム固有の状態・ルール・画面を分離しました。
- ゲーム全体の状態と、描画・投票などの操作イベントを分けて保存し、複数端末へリアルタイムに同期しています。
- 匿名認証、RLS、PostgreSQL RPCを利用し、ルームへの所属、ホスト権限、フェーズ、手番に応じて操作を制御しています。
- 単独アプリとして開発したCoyote Online Foreheadを共通基盤へ移植し、ルール処理をUIから分離して単体テストを追加しました。

### 2. [ロックオン（Loqon）](https://github.com/katsudontech/loqon)

> ダンスの構成表と音源を時間軸で連動させ、構成確認とパート別の反復練習を一つの画面で行えるWebアプリです。

[デモ](https://loqon.katsudon.app) / [リポジトリ](https://github.com/katsudontech/loqon)

**使用技術:** Next.js / React / TypeScript / Tailwind CSS / Supabase PostgreSQL / Supabase Storage / react-pdf

- 音源を再生しながらページ切り替えとパート区切りを記録し、一つのタイムラインデータからPDFの自動切り替えと反復再生を実現しました。
- 再生速度変更、A-B区間指定、パート開始前から再生するリードインなど、実際の練習場面を想定した操作を実装しています。
- タイムラインの削除と登録をPostgreSQL RPC内のトランザクションにまとめ、保存途中の失敗によるデータ消失を防いでいます。
- Media Session APIを利用し、スマートフォンのロック画面から再生・一時停止・パート移動を操作できます。

### 3. [WikiTyping](https://github.com/katsudontech/wiki-typing)

> Wikipediaの記事をタイピング教材へ変換し、タイピング練習と知識のインプットを同時に行えるWebアプリです。

[デモ](https://wiki-typing.katsudon.app) / [リポジトリ](https://github.com/katsudontech/wiki-typing)

**使用技術:** Next.js / React / TypeScript / Tailwind CSS / Gemini API / Wikipedia API / Recharts

- Wikipediaの記事をGemini APIで要約し、本文と読み方を文節単位に対応させたJSONデータへ変換しています。
- 生成データの構造をタイピング画面から逆算し、入力済み・入力中・未入力の文節を元の文章上でリアルタイムに表示します。
- タイピング判定ライブラリの内部状態をReactのstateへ同期し、進捗、ミス数、ハイライト、スコアを一貫して更新しています。
- KPM、正確率、スコア、プレイ履歴を記録し、成績の推移をグラフで確認できます。

### 4. [Corps Frying](https://github.com/katsudontech/corps-frying)

> シフト予約サイトを定期的に確認し、新しく掲載された空き枠をLINEへ自動通知するシステムです。

[紹介ページ](https://corps-frying.vercel.app) / [リポジトリ](https://github.com/katsudontech/corps-frying)

**使用技術:** Next.js / TypeScript / Cheerio / LINE Messaging API / LINE Login / LIFF / Vercel KV / cron-job.org

- 10分ごとに直近3か月分のシフトを取得し、安定した識別子とVercel KVを使って新着だけを検出します。
- LINEへの自動通知、現在の空き枠の取得、利用者ごとの通知日設定を実装し、同じ仕事をする友人と実際に運用しています。
- 取得や通知に失敗した場合は前回データを更新せず、未通知のシフトが通知済みになることを防いでいます。
- Webhook署名、LIFF IDトークン、Cronシークレットの検証と、通知処理を含む8件の自動テストを実装しています。

## Development Approach

- 機能を作る前に、誰がどの場面で困っているのかを整理し、必要な操作からデータと画面を設計しています。
- 正常系だけでなく、通信失敗、保存途中の失敗、不正な操作を考慮して実装しています。
- 生成AIを設計案の比較、コードのたたき台、デバッグ、リファクタリング、テストケース作成、コードレビューに利用しています。要件と仕様の決定、提案を採用するかの判断、既存コードとの統合、変更差分の確認、最終的な動作確認は自分で行っています。

## Contact

[katsudon2005@gmail.com](mailto:katsudon2005@gmail.com)
