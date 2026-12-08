# FarmManagement
# 🌱 農業用 施肥記録・気象データ連携システム (Farm Management App)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/2606APsuzuki/261206PythonTest/blob/main/farm_management.ipynb)

圃場（ほじょう）ごとの施肥記録を SQLite データベースで管理し、気象API「Open-Meteo」と連携して当時の気象データ（気温・降水量）を自動取得・分析するための Python プロジェクトです。また、Streamlit を用いた直感的な Web 入力フォームも備えています。

## 📌 主な機能

1. **施肥記録のデータベース管理 (SQLite)**
   * 実施日、圃場名、肥料名、施肥量 (kg)、位置情報（緯度・経度）、備考をローカルの SQLite (`farm_management.db`) に保存・管理します。
2. **過去の気象データの自動取得 (Open-Meteo API)**
   * 記録された「実施日」と「緯度・経度」をもとに、Open-Meteo Archive API からその日の最高気温・最低気温・降水量を自動で取得します。
3. **データの結合・分析 (Pandas)**
   * 施肥実績データと気象データを結合し、データ分析用のテーブル（DataFrame）を生成します。
4. **Web 入力フォームアプリ (Streamlit)**
   * ブラウザ上から簡単に新規の施肥記録を登録し、登録済みデータの一覧を確認できる UI を提供します。

## 🛠️ 使用技術・ライブラリ

* **言語**: Python 3.x
* **データベース**: SQLite3
* **データ処理**: Pandas
* **API通信**: Requests ([Open-Meteo Historical Weather API](https://open-meteo.com/))
* **Web UI**: Streamlit
* **実行環境**: Google Colaboratory / ローカル環境

## 🚀 使い方

### 1. Google Colab で実行する場合（推奨）
ページ上部の **「Open in Colab」** バッジをクリックすると、環境構築不要ですぐにノートブックを開いて実行できます。

### 2. ローカル環境で実行する場合

#### 必要パッケージのインストール
```bash
pip install pandas requests streamlit
```

#### Streamlit Webアプリの起動
ノートブック内のセルを実行して `app.py` を生成したあと、以下のコマンドでアプリを起動します。
```bash
streamlit run app.py
```

## 🗄️ データベース構造 (`fertilizer_records` テーブル)

| カラム名 | データ型 | 説明 |
| :--- | :--- | :--- |
| `id` | INTEGER | レコードID（自動採番・主キー） |
| `date` | TEXT | 施肥実施日 (`YYYY-MM-DD`) |
| `field_name` | TEXT | 圃場名（例：第一圃場、第二圃場、裏手畑） |
| `fertilizer_name` | TEXT | 使用した肥料名 |
| `amount_kg` | REAL | 施肥量 (kg) |
| `latitude` | REAL | 圃場の緯度（気象データ取得用） |
| `longitude` | REAL | 圃場の経度（気象データ取得用） |
| `notes` | TEXT | 作業内容や気づきなどの備考 |

## 📝 ライセンス

このプロジェクトは個人学習・テスト用途として作成されています。気象データの利用については [Open-Meteo の利用規約](https://open-meteo.com) に準拠します。
