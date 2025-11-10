# 車の価格予測プロジェクト

このプロジェクトは、Kaggleの車の価格予測データセットを使用して機械学習の基本を学習するためのものです。

## データセット
- **出典**: [Kaggle - Car Price Prediction](https://www.kaggle.com/datasets/hellbuoy/car-price-prediction)
- **目的**: 車の特徴量から価格を予測する回帰問題

## プロジェクトの目標
1. **基本的な線形回帰モデルの実装**
   - データの読み込みと基本的な探索的データ分析 (EDA)
   - 簡単な前処理とモデル訓練
   - 性能評価指標の計算

2. **モデルの改善**
   - 特徴量エンジニアリング
   - データクリーニング
   - より高度なモデルの試行

3. **可視化**
   - データの分布と特徴量間の関係
   - モデルの性能と予測結果
   - 改善前後の比較

## プロジェクト構造
```
car-value-model/
├── README.md              # プロジェクトの説明
├── data/                  # データファイル
│   └── CarPrice.csv      # 車の価格データ（Kaggleからダウンロード）
├── notebooks/            # Jupyter notebooks
│   ├── 01_exploratory_data_analysis.ipynb    # 探索的データ分析
│   ├── 02_baseline_model.ipynb              # ベースラインモデル
│   └── 03_model_improvement.ipynb           # モデル改善
└── requirements.txt      # 必要なPythonパッケージ
```

## 環境セットアップ

### ローカル環境
```bash
pip install -r requirements.txt
```

### Google Colab
Google Colabで実行する場合は、以下のセルを最初に実行してください：

```python
# Google Colabでの環境セットアップ
!pip install -r https://raw.githubusercontent.com/Kura-org/car-value-model/main/requirements.txt

# GitHubからプロジェクトをクローン
!git clone https://github.com/Kura-org/car-value-model.git
%cd car-value-model

# または、以下のようにファイルを個別にダウンロード
!wget https://raw.githubusercontent.com/Kura-org/car-value-model/main/notebooks/01_exploratory_data_analysis.ipynb
```

### データの取得
1. [Kaggle](https://www.kaggle.com/datasets/hellbuoy/car-price-prediction)からデータセットをダウンロード
2. `data/`フォルダに`CarPrice.csv`として保存

**Google Colab使用時**：
```python
from google.colab import files
uploaded = files.upload()  # CarPrice.csvをアップロード
```

## 学習の進め方

### 1. 探索的データ分析 (EDA)
- `notebooks/01_exploratory_data_analysis.ipynb`を実行
- データの概要と基本統計量を確認
- 欠損値や異常値の確認
- 特徴量間の相関関係を可視化

### 2. ベースラインモデル
- `notebooks/02_baseline_model.ipynb`を実行
- 線形回帰を使った簡単なモデルを作成
- 基本的な前処理（エンコーディング、正規化）
- 性能評価（MAE, RMSE, R²スコア）

### 3. モデル改善
- `notebooks/03_model_improvement.ipynb`を実行
- 特徴量エンジニアリング
- 外れ値の処理
- より複雑なモデル（Random Forest等）の試行

## 初心者へのおすすめポイント

### なぜこのデータセットが初心者におすすめか？
1. **理解しやすいドメイン**: 車の特徴（エンジンサイズ、燃費等）と価格の関係は直感的
2. **適度なデータサイズ**: 大きすぎず小さすぎない、学習に適したサイズ
3. **多様な特徴量タイプ**: 数値・カテゴリカル両方の特徴量が含まれる
4. **明確な目的変数**: 価格という連続値の予測（回帰問題）
5. **実用性**: 実際のビジネス問題に近い設定

### 学習できること
- データの前処理手法
- 探索的データ分析の基本
- 線形回帰の理論と実装
- モデル評価指標の理解
- 特徴量エンジニアリングの基本
- 可視化技術

## 🚀 Google Colabクイックスタート

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Kura-org/car-value-model/blob/main/notebooks/01_exploratory_data_analysis.ipynb)

Google Colabで今すぐ始める場合は、上記のボタンをクリックしてください！

### Google Colabでの実行手順
1. 上記のColabリンクをクリック
2. 最初のセルで以下を実行してデータをアップロード：
```python
from google.colab import files
uploaded = files.upload()  # Kaggleからダウンロードした CarPrice.csv をアップロード
```
3. ノートブックを順番に実行

## ⚠️ セキュリティとプライバシーについて

このプロジェクトは教育目的で公開されています。以下の点にご注意ください：

- **個人情報**: このリポジトリには個人情報は含まれていません
- **データセット**: 使用するデータセットはKaggleの公開データセットです
- **実行環境**: Google ColabやローカルJupyterで安全に実行できます
- **APIキー**: 外部APIは使用しません

### 貢献について
プルリクエストや改善提案を歓迎します！機械学習の学習に役立つ内容であれば、どなたでも貢献していただけます。

## ライセンス
このプロジェクトはMITライセンスの下で公開されています。教育・学習目的での自由な使用を推奨します。

## 参考資料
- [scikit-learn documentation](https://scikit-learn.org/stable/)
- [pandas documentation](https://pandas.pydata.org/docs/)
- [matplotlib tutorials](https://matplotlib.org/stable/tutorials/index.html)
- [seaborn tutorials](https://seaborn.pydata.org/tutorial.html)
- [Kaggle Dataset](https://www.kaggle.com/datasets/hellbuoy/car-price-prediction)