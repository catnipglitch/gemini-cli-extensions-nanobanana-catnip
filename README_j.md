> [!NOTE]
> Nano Banana Pro (`gemini-3-pro-image-preview`) はこの拡張機能 (v1.0.10 以降) でサポートされるようになりました！
>
> `NANOBANANA_MODEL` 環境変数を `gemini-3-pro-image-preview` に設定して使用してください。

# ナノバナナ - Gemini CLI 拡張機能

ナノバナナモデルを使用して画像を生成および操作するためのプロフェッショナルな Gemini CLI 拡張機能です。

## ✨ 機能

- **🎨 テキストから画像生成**: 記述的なプロンプトから見事な画像を生成
- **✏️ 画像編集**: 自然言語の指示で既存の画像を修正
- **🔧 画像復元**: 古い写真や損傷した写真を復元および強化
- **📁 スマートファイル管理**: 自動重複防止機能を備えたユーザーフレンドリーなファイル名

## 📋 前提条件

1. **Gemini CLI** がインストールされ、設定されていること
2. **Node.js 20 以降** と npm
3. **API キー**: 次のいずれかの環境変数を設定してください。
   - `NANOBANANA_GEMINI_API_KEY` (通常「Google でログイン」オプションを使用して Gemini CLI に認証する Gemini API キーユーザーにおすすめ)
   - `NANOBANANA_GOOGLE_API_KEY` (通常「Google でログイン」オプションを使用して Gemini CLI に認証する Vertex API キーユーザーにおすすめ)
   - `GEMINI_API_KEY` (フォールバック)
   - `GOOGLE_API_KEY` (フォールバック)

認証設定については、[公式 Gemini CLI ドキュメント](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/authentication.md) を参照してください。

### 主要コンポーネント

- **`index.ts`**: プロフェッショナルなプロトコル処理のための `@modelcontextprotocol/sdk` を使用した MCP サーバー
- **`imageGenerator.ts`**: すべての Gemini API インタラクションと応答処理を処理
- **`fileHandler.ts`**: ファイル I/O、スマートなファイル名生成、ファイル検索を管理
- **`types.ts`**: 型安全のための共有 TypeScript インターフェース

## 🍌 モデル選択

この拡張機能でサポートされているナノバナナモデルは 2 種類あります。

- `gemini-2.5-flash-image` (デフォルト)
- `gemini-3-pro-image-preview` (ナノバナナプロ)

`gemini-2.5-flash-image` モデルがデフォルトモデルです。

新しい Gemini 3 Pro を搭載したモデルを使用するには、`NANOBANANA_MODEL` 環境変数を `gemini-3-pro-image-preview` に設定します。

```bash
export NANOBANANA_MODEL=gemini-3-pro-image-preview
```

## 🚀 インストール

### 1. 拡張機能をインストール

`gemini extensions install` コマンドを使用して拡張機能をインストールします。

```bash
gemini extensions install https://github.com/gemini-cli-extensions/nanobanana
```

### 2. アクティブ化

Gemini CLI を再起動します。次のコマンドが利用可能になります。

- `/generate` - スタイル/バリエーションオプションによる単一または複数画像の生成
- `/edit` - 画像編集
- `/restore` - 画像復元
- `/icon` - アプリケーションアイコン、ファビコン、UI 要素を複数サイズで生成
- `/pattern` - 背景用のシームレスなパターンとテクスチャを生成
- `/story` - 視覚的なストーリーまたはプロセスを伝える一連の画像を生成
- `/diagram` - 技術的なダイアグラム、フローチャート、アーキテクチャモックアップを生成
- `/nanobanana` - 自然言語インターフェース

## 💡 使用方法

この拡張機能は、さまざまなユースケースに対応する複数のコマンドオプションを提供します。

### 🎯 特定のコマンド (推奨)

**画像を生成:**

```bash
# 単一画像
/generate "雪の森にいるキツネの水彩画"

# プレビュー付きの複数バリエーション
/generate "山に沈む夕日" --count=3 --preview

# スタイルのバリエーション
/generate "山の風景" --styles="watercolor,oil-painting" --count=4

# 自動プレビュー付きの特定のバリエーション
/generate "コーヒーショップのインテリア" --variations="lighting,mood" --preview
```

**画像を編集:**

```bash
/edit my_photo.png "人物にサングラスを追加"
/edit portrait.jpg "背景をビーチのシーンに変更" --preview
```

**画像を復元:**

```bash
/restore old_family_photo.jpg "傷を取り除き、鮮明度を向上"
/restore damaged_photo.png "色を強化し、破れを修正" --preview
```

**アイコンを生成:**

```bash
# 複数サイズのアプリアイコン
/icon "コーヒーカップのロゴ" --sizes="64,128,256" --type="app-icon" --preview

# ファビコンセット
/icon "会社のロゴ" --type="favicon" --sizes="16,32,64"

# UI 要素
/icon "設定ギアアイコン" --type="ui-element" --style="minimal"
```

**パターンを作成:**

```bash
# シームレスパターン
/pattern "幾何学的な三角形" --type="seamless" --style="geometric" --preview

# 背景テクスチャ
/pattern "木目調テクスチャ" --type="texture" --colors="mono"

# 壁紙パターン
/pattern "花の模様" --type="wallpaper" --density="sparse"
```

**ストーリーを生成:**

```bash
# 視覚的なストーリーシーケンス
/story "種が木に成長するまで" --steps=4 --type="process" --preview

# ステップバイステップのチュートリアル
/story "コーヒーの淹れ方" --steps=6 --type="tutorial"

# タイムラインの視覚化
/story "スマートフォンの進化" --steps=5 --type="timeline"
```

**ダイアグラムを作成:**

```bash
# システムフローチャート
/diagram "ユーザーログインプロセス" --type="flowchart" --style="professional" --preview

# アーキテクチャダイアグラム
/diagram "マイクロサービスアーキテクチャ" --type="architecture" --complexity="detailed"

# データベーススキーマ
/diagram "eコマースデータベース設計" --type="database" --layout="hierarchical"
```

### 🌟 自然言語コマンド (柔軟)

**自由形式のプロンプト:**

```bash
/nanobanana 私のテック系スタートアップのロゴを作成してください
/nanobanana さまざまなアートスタイルで猫のイラストを5種類作成してください
/nanobanana sunset.jpg のライティングを修正して、より鮮やかにしてください
```

## 🎨 高度な生成オプション

`/generate` コマンドは、さまざまなスタイルとパラメーターで複数のバリエーションを作成するための高度なオプションをサポートしています。

### 生成オプション

**`--count=N`** - バリエーションの数 (1-8、デフォルト: 1)
**`--styles="style1,style2"`** - コンマ区切りの芸術的スタイル
**`--variations="var1,var2"`** - 特定のバリエーションタイプ
**`--format=grid|separate`** - 出力形式 (デフォルト: separate)
**`--seed=123`** - 再現可能なバリエーションのためのシード
**`--preview`** - 生成された画像をデフォルトビューアで自動的に開く

### 利用可能なスタイル

- `photorealistic` - 写真品質の画像
- `watercolor` - 水彩画スタイル
- `oil-painting` - 油絵技法
- `sketch` - 手描きのスケッチスタイル
- `pixel-art` - レトロなピクセルアートスタイル
- `anime` - アニメ/漫画アートスタイル
- `vintage` - ヴィンテージ/レトロな美学
- `modern` - 現代的/モダンなスタイル
- `abstract` - 抽象アートスタイル
- `minimalist` - クリーンでミニマルなデザイン

### 利用可能なバリエーション

- `lighting` - さまざまな照明条件 (ドラマチック、ソフト)
- `angle` - さまざまな視点 (上から、クローズアップ)
- `color-palette` - さまざまな配色 (暖色系、寒色系)
- `composition` - さまざまなレイアウト (中央揃え、三分割法)
- `mood` - さまざまな感情的なトーン (陽気、ドラマチック)
- `season` - さまざまな季節 (春、冬)
- `time-of-day` - さまざまな時間帯 (日の出、日没)

### 高度な例

**スタイルのバリエーション:**

```bash
/generate "山の風景" --styles="watercolor,oil-painting,sketch,photorealistic"
# 同じ山のシーンを4種類の異なる芸術的スタイルで作成
```

**複数バリエーション:**

```bash
/generate "居心地の良いコーヒーショップ" --variations="lighting,mood" --count=4
# 生成されるもの: ドラマチックな照明、柔らかな照明、陽気なムード、ドラマチックなムードのバージョン
```

**組み合わせたオプション:**

```bash
/generate "フレンドリーなロボットキャラクター" --styles="anime,minimalist" --variations="color-palette"
# 異なるカラーパレットでアニメとミニマリストバージョンのキャラクターを作成
```

**簡単な複数生成:**

```bash
/generate "テック系スタートアップのロゴ" --count=6
# 同じプロンプトの6種類の異なる解釈を生成
```

## 🎯 アイコン生成

`/icon` コマンドは、適切なサイズと形式でアプリのアイコン、ファビコン、UI 要素を作成することに特化しています。

### アイコンオプション

**`--sizes="16,32,64"`** - アイコンサイズのピクセル配列 (共通: 16, 32, 64, 128, 256, 512, 1024)
**`--type="app-icon|favicon|ui-element"`** - アイコンタイプ (デフォルト: app-icon)
**`--style="flat|skeuomorphic|minimal|modern"`** - 視覚スタイル (デフォルト: modern)
**`--format="png|jpeg"`** - 出力形式 (デフォルト: png)
**`--background="transparent|white|black|color"`** - 背景タイプ (デフォルト: transparent)
**`--corners="rounded|sharp"`** - アプリケーションアイコンの角のスタイル (デフォルト: rounded)

### アイコンの例

```bash
# 完全なアプリのアイコンセット
/icon "チェックリスト付きの生産性向上アプリ" --sizes="64,128,256,512" --corners="rounded"

# Webサイトのファビコンパッケージ
/icon "山のロゴ" --type="favicon" --sizes="16,32,64" --format="png"

# UI要素セット
/icon "通知ベル" --type="ui-element" --style="flat" --background="transparent"
```

## 🎨 パターンとテクスチャの生成

`/pattern` コマンドは、背景やデザイン要素に最適なシームレスなパターンとテクスチャを作成します。

### パターンオプション

**`--size="256x256"`** - パターンタイルのサイズ (共通: 128x128, 256x256, 512x512)
**`--type="seamless|texture|wallpaper"`** - パターンタイプ (デフォルト: seamless)
**`--style="geometric|organic|abstract|floral|tech"`** - パターンスタイル (デフォルト: abstract)
**`--density="sparse|medium|dense"`** - 要素密度 (デフォルト: medium)
**`--colors="mono|duotone|colorful"`** - 配色 (デフォルト: colorful)
**`--repeat="tile|mirror"`** - シームレスパターンのタイリング方法 (デフォルト: tile)

### パターンの例

```bash
# Webサイトの背景パターン
/pattern "微妙な幾何学模様の六角形" --type="seamless" --colors="duotone" --density="sparse"

# マテリアルテクスチャ
/pattern "つや消し金属表面" --type="texture" --style="tech" --colors="mono"

# 装飾的な壁紙
/pattern "アールデコのデザイン" --type="wallpaper" --style="geometric" --size="512x512"
```

## 📖 視覚的なストーリーテリング

`/story` コマンドは、視覚的なストーリーを伝えたり、ステップバイステップのプロセスをデモンストレーションしたりする一連の画像を生成します。

### ストーリーオプション

**`--steps=N`** - 連続する画像の数 (2-8、デフォルト: 4)
**`--type="story|process|tutorial|timeline"`** - シーケンスタイプ (デフォルト: story)
**`--style="consistent|evolving"`** - フレーム間の視覚的な一貫性 (デフォルト: consistent)
**`--layout="separate|grid|comic"`** - 出力レイアウト (デフォルト: separate)
**`--transition="smooth|dramatic|fade"`** - ステップ間のトランジションスタイル (デフォルト: smooth)
**`--format="storyboard|individual"`** - 出力形式 (デフォルト: individual)

### ストーリーの例

```bash
# 製品開発プロセス
/story "アイデアから製品リリースまで" --steps=5 --type="process" --style="consistent"

# 教育チュートリアル
/story "Gitワークフローチュートリアル" --steps=6 --type="tutorial" --layout="comic"

# ブランド進化タイムライン
/story "会社のロゴの進化" --steps=4 --type="timeline" --transition="smooth"
```

## 📊 技術的なダイアグラム

`/diagram` コマンドは、簡単なテキスト記述からプロフェッショナルな技術的なダイアグラム、フローチャート、アーキテクチャモックアップを生成します。

### ダイアグラムオプション

**`--type="flowchart|architecture|network|database|wireframe|mindmap|sequence"`** - ダイアグラムタイプ (デフォルト: flowchart)
**`--style="professional|clean|hand-drawn|technical"`** - 視覚スタイル (デフォルト: professional)
**`--layout="horizontal|vertical|hierarchical|circular"`** - レイアウト方向 (デフォルト: hierarchical)
**`--complexity="simple|detailed|comprehensive"`** - 詳細レベル (デフォルト: detailed)
**`--colors="mono|accent|categorical"`** - 配色 (デフォルト: accent)
**`--annotations="minimal|detailed"`** - ラベルと注釈レベル (デフォルト: detailed)

### ダイアグラムの種類とユースケース

- **flowchart**: プロセスフロー、意思決定ツリー、ワークフロー
- **architecture**: システムアーキテクチャ、マイクロサービス、インフラストラクチャ
- **network**: ネットワークトポロジ、サーバー構成
- **database**: データベーススキーマ、エンティティ関係
- **wireframe**: UI/UXモックアップ、ページレイアウト
- **mindmap**: コンセプトマップ、アイデア階層
- **sequence**: シーケンスダイアグラム、APIインタラクション

### ダイアグラムの例

```bash
# 開発ワークフロー
/diagram "テストステージを含むCI/CDパイプライン" --type="flowchart" --complexity="detailed"

# システム設計
/diagram "チャットアプリケーションアーキテクチャ" --type="architecture" --style="technical"

# APIドキュメント
/diagram "REST API認証フロー" --type="sequence" --layout="vertical"

# データベース設計
/diagram "ソーシャルメディアデータベーススキーマ" --type="database" --annotations="detailed"
```

## 📁 ファイル管理

### スマートファイル名生成

画像は、プロンプトに基づいてユーザーフレンドリーな名前で保存されます。

- `"山に沈む夕日"` → `sunset_over_mountains.png`
- `"抽象芸術作品"` → `abstract_art_piece.png`

### 自動重複防止

ファイルが既に存在する場合、カウンターが自動的に追加されます。

- `sunset_over_mountains.png`
- `sunset_over_mountains_1.png`
- `sunset_over_mountains_2.png`

### ファイル検索場所

編集/復元の場合、拡張機能は次の場所で入力画像を検索します。

1. 現在の作業ディレクトリ
2. `./images/` サブディレクトリ
3. `./input/` サブディレクトリ
4. `./nanobanana-output/` サブディレクトリ
5. `~/Downloads/`
6. `~/Desktop/`

### 出力ディレクトリ

生成された画像は、自動的に作成される `./nanobanana-output/` に保存されます。

## 🛠️ 開発

### ビルドコマンド

```bash
# MCPサーバーをビルド
npm run build

# MCPサーバーの依存関係をインストール
npm run install-deps

# ファイル監視付きの開発モード
npm run dev
```

### MCPサーバーコマンド

```bash
# MCPサーバーを直接ビルド
cd mcp-server && npm run build

# スタンドアロンサーバーを起動 (テスト用)
cd mcp-server && npm start

# TypeScript監視付きの開発モード
cd mcp-server && npm run dev
```

## 🔧 技術的な詳細

### MCPサーバープロトコル

この拡張機能は、堅牢なクライアント-サーバー通信のために公式の Model Context Protocol (MCP) SDK を使用しています。

- **プロトコル**: JSON-RPC over stdio
- **SDK**: `@modelcontextprotocol/sdk`
- **ツール**: `generate_image`、`edit_image`、`restore_image`

### API統合

- **モデル**: `gemini-2.5-flash-image`
- **SDK**: `@google/genai`
- **応答処理**: 画像データ検出のための複数のフォールバック場所

### エラー処理

- デバッグ情報を含む包括的なエラーメッセージ
- API応答解析の適切なフォールバック
- ファイル検証と検索パスのレポート

## 🐛 トラブルシューティング

### 一般的な問題

1. **「コマンドが認識されません」**: 拡張機能が `~/.gemini/extensions/nanobanana-extension/` にあり、Gemini CLI が再起動されていることを確認してください。

2. **「APIキーが見つかりません」**: `GEMINI_API_KEY` 環境変数を設定してください。

   ```bash
   export GEMINI_API_KEY="your-api-key-here"
   ```

3. **「ビルドに失敗しました」**: Node.js 18 以降がインストールされていることを確認し、以下を実行してください。

   ```bash
   npm run install-deps && npm run build
   ```

4. **「画像が見つかりません」**: 入力ファイルが検索対象ディレクトリのいずれかにあることを確認してください (上記の「ファイル検索場所」を参照)。

### デバッグモード

MCPサーバーには、問題の診断に役立つ詳細なデバッグログがGemini CLIコンソールに表示されます。

## 📄 法的情報

- **ライセンス**: [Apache License 2.0](LICENSE)
- **セキュリティ**: [セキュリティポリシー](SECURITY.md)

## 🤝 貢献

1. リポジトリをフォークする
2. 機能ブランチを作成する
3. モジュラーアーキテクチャで変更を加える
4. `npm run build` を実行してコンパイルを確認する
5. Gemini CLI でテストする
6. プルリクエストを送信する
