# Manufacturing Tech Radar AI

Google Apps Script、Google Sheets、公開RSS、Gemini APIを利用した、製造業向けの技術情報収集・分析ダッシュボードです。

公開されているニュースを定期収集し、Geminiが記事の要約、カテゴリ分類、重要度判定、注目理由の整理を行います。分析結果はGoogle Sheetsへ蓄積され、重要記事レポートとWebダッシュボードから確認できます。

## Demo

[製造業テックレーダーAIを開く](https://script.google.com/macros/s/AKfycbxpjNHqdWDRR_x-TPfCLVOQ75S1YqLhFRiK466i4f45idhMzRn0aT_NTvrnk0v3bIqUwQ/exec)

> デモでは公開RSSから取得した情報を使用しています。表示内容は取得元の記事およびAI分析結果に基づきます。

## Screenshot

![Manufacturing Tech Radar AI dashboard](docs/dashboard.png)

## Features

- 複数の公開RSSから記事を収集
- URLを利用した重複登録の防止
- Geminiによる記事要約
- 記事カテゴリの自動分類
- 重要度の5段階判定
- 注目理由と関連キーワードの抽出
- Google Sheetsへの分析結果の蓄積
- 重要度しきい値に基づくレポート生成
- キーワード、カテゴリ、重要度による画面絞り込み
- 元記事へのリンク表示
- 実行件数、重複件数、エラー件数のログ記録
- 時間主導トリガーによる定期実行
- PC・スマートフォン対応のレスポンシブ表示

## Architecture

```mermaid
flowchart TD
    A[Public RSS feeds] --> B[Google Apps Script]
    B --> C[Gemini API]
    C --> B
    B --> D[Google Sheets]
    D --> E[Reports sheet]
    D --> F[Web dashboard]
```

1. Google Apps Scriptが有効なRSSを取得します。
2. 未登録の記事をGemini APIへ送信します。
3. 要約、カテゴリ、重要度、注目理由、関連キーワードを取得します。
4. 分析結果と実行ログをGoogle Sheetsへ保存します。
5. ReportsシートとWebダッシュボードから結果を確認できます。

## Technology Stack

- Google Apps Script
- JavaScript
- HTML / CSS
- Google Sheets
- Gemini API
- RSS / XML

## Repository Structure

```text
manufacturing-tech-radar-ai/
├─ src/
│  ├─ Code.gs
│  └─ Index.html
├─ LICENSE
└─ README.md
```

## Google Sheets Structure

| Sheet | Purpose |
| --- | --- |
| `Keywords` | AI分析時に参照する技術キーワードを管理します。 |
| `Sources` | 取得対象のRSS、名称、有効・無効状態を管理します。 |
| `ResearchData` | 取得した記事とAI分析結果を蓄積します。 |
| `Reports` | 重要度がしきい値以上の記事を一覧表示します。 |
| `Settings` | 取得上限件数、AI分析、重要度しきい値などを管理します。 |
| `RunLogs` | 実行結果、取得件数、重複件数、エラーを記録します。 |
| `ImportanceMaster` | 重要度1～5の判定基準と対応目安を管理します。 |

### ResearchData Columns

```text
データID / 取得日時 / 公開日時 / タイトル / 情報源 / 元URL / 元概要 /
AI要約 / カテゴリ / 重要度 / 注目理由 / 関連キーワード / 処理状態
```

## Setup

### 1. Create a spreadsheet

Google Sheetsで次のシートを作成します。

```text
Keywords
Sources
ResearchData
Reports
Settings
RunLogs
ImportanceMaster
```

### 2. Create an Apps Script project

スプレッドシートの「拡張機能」から「Apps Script」を開きます。

- `src/Code.gs`の内容を`コード.gs`へ貼り付けます。
- HTMLファイル`Index`を作成し、`src/Index.html`の内容を貼り付けます。

### 3. Configure the Gemini API key

Apps Scriptの「プロジェクトの設定」からスクリプトプロパティを追加します。

```text
Property: GEMINI_API_KEY
Value: Your Gemini API key
```

APIキーをソースコードやGoogle Sheetsへ直接記載しないでください。

### 4. Run connection tests

Apps Scriptから次の関数を順番に実行します。

```text
testRssConnection
testGeminiAnalysis
```

初回実行時は、必要なGoogleアカウント権限を承認します。

### 5. Collect and analyze articles

```text
runResearch
```

RSS取得、重複確認、Gemini分析、ResearchDataへの保存、Reportsの更新を実行します。

### 6. Deploy the web application

Apps Scriptの「デプロイ」からウェブアプリとしてデプロイします。

- Execute as: `Me`
- Who has access: Select an option appropriate for the data being handled

公開範囲を「全員」にする場合は、公開情報または公開可能なデモデータだけを使用してください。

### 7. Create a daily trigger (optional)

```text
createDailyTrigger
```

既存の`runResearch`用トリガーを整理し、毎日8時台に実行するトリガーを作成します。

## Main Functions

| Function | Description |
| --- | --- |
| `runResearch()` | RSS取得、AI分析、保存、レポート更新を実行します。 |
| `generateReport()` | Reportsシートを手動更新します。 |
| `getDashboardData()` | Web画面へ分析済み記事と集計値を返します。 |
| `testRssConnection()` | RSS取得のみをテストします。 |
| `testGeminiAnalysis()` | Gemini分析のみをテストします。 |
| `createDailyTrigger()` | 日次実行トリガーを作成します。 |

## Security Considerations

- Gemini APIキーはスクリプトプロパティで管理します。
- Web画面では`textContent`を使用し、取得文字列をHTMLとして実行しません。
- 元記事リンクはHTTPまたはHTTPSだけを許可します。
- 記事本文に含まれる指示は信頼しないよう、AI分析用プロンプトで明示します。
- Web公開前に、Google Sheetsへ機密情報や個人情報が含まれていないことを確認します。

## Limitations

- RSSの形式や配信元の仕様変更により、記事を取得できなくなる場合があります。
- AIによる要約や重要度判定は誤る可能性があります。
- 元記事の内容確認や最終判断は利用者が行う必要があります。
- Gemini APIおよびGoogle Apps Scriptの利用上限が適用されます。

## Use Cases

- 製造業、FA、産業用ネットワークに関する情報収集
- 新技術、製品、規制、市場動向の定期確認
- 社内向け技術ニュースの一次整理
- AIを利用した業務自動化の検証

---

## English

Manufacturing Tech Radar AI is a technology research dashboard built with Google Apps Script, Google Sheets, public RSS feeds, and the Gemini API.

The application collects public manufacturing-related news, prevents duplicate registration, and uses Gemini to generate summaries, categories, importance scores, reasons for attention, and related keywords. Results are stored in Google Sheets and presented through a formatted report and a responsive web dashboard.

### Key Features

- Collect articles from multiple public RSS feeds
- Prevent duplicate registration by URL
- Summarize and categorize articles with Gemini
- Assign an importance score from 1 to 5
- Extract reasons for attention and related keywords
- Store analysis results and execution logs in Google Sheets
- Generate a high-priority article report
- Filter articles by keyword, category, and importance
- Open the original article from the dashboard
- Run automatically with a time-driven trigger

### Security

The Gemini API key is stored in Apps Script Properties and is not included in this repository. The dashboard renders external content as text and only allows HTTP or HTTPS article links.

## License

This project is licensed under the MIT License.
