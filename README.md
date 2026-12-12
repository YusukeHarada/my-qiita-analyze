# my-qiita-analyze

Qiita の記事ごとのページビュー・いいね・ストック数を毎日自動収集し、インタラクティブな HTML レポートを生成するツールです。

## 機能

- **毎日自動収集** — GitHub Actions で Qiita API を叩き、スナップショットを SQLite に蓄積
- **PV ランキング表** — 全記事をページビュー順に一覧表示（いいね・ストック数付き）
- **合計 PV 推移グラフ** — 全記事の日別累計 PV 推移
- **上位 10 記事 PV 推移グラフ** — 記事ごとの推移を重ねて比較
- **記事別 PV 推移** — 任意の記事を検索またはランキング表の行クリックで選び、累計と日別増加を表示
  - Shift / Ctrl + クリックや検索からの追加で最大 5 記事まで重ねて比較
  - 指標（PV / いいね / ストック）、横軸（日付 / 投稿からの経過日数）、表示（累計 / 日別増加）を切り替え可能
  - 取得できなかった日をまたぐ増加分は 1 日あたりに均して表示（ツールチップに何日分かを表示）
  - 選択状態は URL（`index.html#article=<記事ID>,...`）に保存されるので、ブックマークや共有ができる
- **PVトレンド** — 週別の1日あたり平均PV（取得できなかった日は日数で均す）と、曜日別の平均PVを表示
- **期間フィルター** — CLI 引数またはグラフ上のボタン・スライダーで期間を絞り込み（デフォルト: 直近 2 年）

## セットアップ

### 1. Qiita アクセストークンを取得

[https://qiita.com/settings/tokens/new](https://qiita.com/settings/tokens/new) にアクセスし、スコープ `read_qiita` で発行する。

### 2. `.env` を作成

```bash
cp .env.example .env
# .env を開いて QIITA_TOKEN=<発行したトークン> を記入
```

### 3. 依存パッケージをインストール

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install .
```

### 4. GitHub Actions の Secret を設定

リポジトリの **Settings → Secrets and variables → Actions** で `QIITA_TOKEN` を登録する。

## 使い方

### データ収集

```bash
python collect.py
```

GitHub Actions により毎日 JST 07:00 に自動実行される。  
手動実行は Actions タブ → **Run workflow** から可能。

### レポート生成

```bash
# デフォルト（直近2年）
python report.py

# 開始日を指定
python report.py --start 2024-01-01

# 期間を両端指定
python report.py --start 2024-01-01 --end 2025-12-31
```

生成された `report/index.html` をブラウザで開くとレポートを閲覧できる。  
グラフ右上のボタン（1ヶ月 / 3ヶ月 / 6ヶ月 / 1年 / 2年 / 全期間）やスライダーでブラウザ上からも期間を変更できる。

## テスト

```bash
# テスト依存パッケージをインストール
pip install ".[test]"

# テスト実行
python -m pytest

# カバレッジ付き
python -m pytest --cov=. --cov-report=term-missing
```

プッシュ・プルリクエスト時に GitHub Actions（`test.yml`）が自動実行される。

## ファイル構成

```
my-qiita-analyze/
├── .github/
│   └── workflows/
│       ├── collect.yml   # 毎日データ収集・レポート生成
│       └── test.yml      # プッシュ時テスト自動実行
├── data/
│   └── qiita.db          # SQLite（スナップショット蓄積）
├── report/
│   └── index.html        # 生成された HTML レポート
├── tests/                # テストスイート
│   ├── conftest.py
│   ├── test_collect.py
│   ├── test_report.py
│   ├── test_seed_dummy.py
│   └── test_integration.py
├── collect.py            # データ収集スクリプト
├── report.py             # レポート生成スクリプト
├── pyproject.toml        # 依存管理・pytest 設定
├── .env.example
└── .gitignore
```

## 動作環境

- Python 3.12+
- GitHub Actions (ubuntu-latest)

## ライセンス

[MIT](LICENSE)
