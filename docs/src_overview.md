# Sales Activity Analysis PoC src概要書

## 1. 文書の目的
本書は、[src/main.py](src/main.py) を中心とした営業活動分析PoCの実装内容を、保守・拡張しやすい形で整理した概要書です。

対象範囲:
- データ取り込みからレポート生成までの一連処理
- 各モジュールの責務と依存関係
- 入出力ファイルと主要設定値
- 現状実装の制約と改善余地

## 2. システム全体像
本PoCは「営業活動ログ（CSV/XLSX）」を入力し、以下を生成するバッチ型パイプラインです。

- 前処理済みデータ
- LLM抽出結果（JSONL）
- 取引先/案件サマリ
- クラスタ分析結果
- 開発示唆
- エグゼクティブレポート
- ダッシュボード向けJSON

実行オーケストレーションは [src/main.py](src/main.py) の `SalesAnalysisPipeline` が担います。

## 3. 処理フロー（11ステップ）
[SalesAnalysisPipeline.run](src/main.py) は次の順で処理します。

1. データロード
- [src/io_loader.py](src/io_loader.py) の `DataLoader` でCSV/XLSXを読み込み
- CSVはエンコーディング自動判定（chardet）
- 必須列検証と日英列名の標準化

2. データ妥当性確認
- レコード件数・列数の最低限チェック

3. 前処理
- [src/preprocess.py](src/preprocess.py) の `DataPreprocessor`
- 日時型変換
- テキスト正規化
- 取引先名/案件名の補助正規化
- 重複排除（action_id, start_datetime, account_id）
- `analysis_text` 生成（事前メモ + 実施結果）
- 除外フラグ付与（短文、日程のみ、挨拶のみ等）

4. ルールベースタグ付け
- [src/rule_based_tagging.py](src/rule_based_tagging.py) の `RuleBasedTagger`
- `action_type`（meeting/email/phone/other）
- `sentiment`（positive/neutral/negative/unknown）

5. 前処理済みデータ保存
- `cleaned_actions.csv`

6. LLM構造化抽出
- [src/llm_extractor.py](src/llm_extractor.py) の `LLMExtractor`
- 対象は `exclude_from_analysis == False`
- APIキー未設定時はフォールバックし、空テンプレートで継続
- 抽出後スキーマ検証
- JSONL出力

7. 取引先・案件サマリ生成
- [src/summarizer.py](src/summarizer.py) の `Summarizer`
- 頻出ニーズ/課題/要求/障壁を集約

8. 案件クラスタリング
- [src/clustering.py](src/clustering.py) の `OpportunityClustering`
- TF-IDF + KMeansでクラスタID付与
- 横展開候補（cross expansion）抽出

9. 開発示唆集約
- [src/development_insight.py](src/development_insight.py) の `DevelopmentInsightAggregator`
- 開発ヒント、導入障壁、決定要因などをランキング化

10. レポート生成
- [src/report_generator.py](src/report_generator.py) の `ReportGenerator`
- エグゼクティブ向けMarkdownレポート生成

11. 追加成果物出力
- データ品質レポートCSV
- ダッシュボード向けJSON

## 4. モジュール責務
### 4.1 設定管理
- [src/config.py](src/config.py)
- 役割:
  - .envロード
  - 各種パス解決（raw/processed/outputs/prompts）
  - LLM設定・閾値・クラスタ数
  - 必須列定義
  - ルールベース辞書（キーワード）
  - ロガー初期化

### 4.2 入力データ処理
- [src/io_loader.py](src/io_loader.py)
- 役割:
  - CSV/XLSX読み込み
  - 文字コード判定
  - 列検証と標準名へrename
  - データ品質サマリ作成

### 4.3 前処理
- [src/preprocess.py](src/preprocess.py)
- 役割:
  - 日時変換、文字正規化、重複排除
  - 分析本文 `analysis_text` 作成
  - 分析除外判定

### 4.4 ルールベース付与
- [src/rule_based_tagging.py](src/rule_based_tagging.py)
- 役割:
  - 活動種別推定
  - 感情傾向推定

### 4.5 LLM抽出
- [src/llm_extractor.py](src/llm_extractor.py)
- 役割:
  - プロンプト読込（prompts配下）
  - OpenAI/Anthropic API呼び出し
  - JSONパース補助（コードブロック対応）
  - 抽出結果バリデーション

### 4.6 サマリ
- [src/summarizer.py](src/summarizer.py)
- 役割:
  - 取引先単位、案件単位の集約
  - 頻出項目の上位抽出

### 4.7 クラスタ分析
- [src/clustering.py](src/clustering.py)
- 役割:
  - 案件特徴量のテキスト化
  - TF-IDFベクトル化
  - KMeansクラスタリング
  - 横展開候補抽出

### 4.8 開発示唆集約
- [src/development_insight.py](src/development_insight.py)
- 役割:
  - 開発観点の示唆ランキング
  - テーマ候補生成
  - ユースケース観点分析

### 4.9 レポート
- [src/report_generator.py](src/report_generator.py)
- 役割:
  - KPI、主要課題、導入障壁、開発テーマ、推奨アクションのMarkdown出力

## 5. 入力・出力
### 5.1 主入力
- 営業活動CSV/XLSX
- 必須列: [src/config.py](src/config.py) の `REQUIRED_COLUMNS`
- プロンプトテンプレート: [prompts](prompts)

### 5.2 主出力（data/outputs）
- cleaned_actions.csv
- llm_extracted_records.jsonl
- account_summary.csv
- opportunity_summary.csv
- cross_expansion_clusters.csv
- development_insights.csv
- data_quality_report.csv
- executive_report.md
- dashboard_data.json

## 6. エラーハンドリング方針
- パイプライン全体は例外をログ出力して再送出
- LLM抽出は失敗時に空テンプレートへフォールバックし継続
- APIキー不備時もパイプライン全体は停止せず、非LLM処理を完走

## 7. 非機能面の特徴
- ロギングは全モジュールで統一フォーマット
- ディレクトリ自動作成で初期実行時エラーを低減
- DataFrame中心の逐次バッチ処理

## 8. 現状の制約
- LLM抽出品質は入力テキスト品質とプロンプト品質に依存
- クラスタ数は固定値ベースで自動最適化なし
- 除外判定はキーワード中心で誤判定余地あり
- 大規模データ時の並列化・増分処理は未対応

## 9. 改善候補
- クラスタ数の自動推定（例: シルエット係数）
- 除外判定ロジックの学習ベース化
- 抽出結果スキーマの厳密化（Pydantic等）
- 出力スキーマのバージョン管理
- ジョブ実行メタデータ（実行ID、処理時間、失敗率）出力

## 10. 参照
- オーケストレーション: [src/main.py](src/main.py)
- 設定: [src/config.py](src/config.py)
- 前処理: [src/preprocess.py](src/preprocess.py)
- 抽出: [src/llm_extractor.py](src/llm_extractor.py)
- 集約: [src/summarizer.py](src/summarizer.py), [src/development_insight.py](src/development_insight.py)
- 分析: [src/clustering.py](src/clustering.py)
- レポート: [src/report_generator.py](src/report_generator.py)
