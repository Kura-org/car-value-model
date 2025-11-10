# データディレクトリ

このディレクトリには分析に使用するデータファイルを保存します。

## 必要なデータ

### CarPrice.csv
- **出典**: [Kaggle - Car Price Prediction](https://www.kaggle.com/datasets/hellbuoy/car-price-prediction)
- **ファイルサイズ**: 約11KB
- **レコード数**: 205行
- **用途**: 車の価格予測モデルの学習・評価用データ

## データの取得方法

1. [Kaggle Dataset](https://www.kaggle.com/datasets/hellbuoy/car-price-prediction)にアクセス
2. 「Download」ボタンをクリック
3. ZIPファイルをダウンロードし、展開
4. `CarPrice_Assignment.csv`を`CarPrice.csv`にリネーム
5. このディレクトリに保存

## Google Colab使用時の注意

Google Colabで実行する場合は、以下の方法でデータをアップロードできます：

```python
from google.colab import files
uploaded = files.upload()
```

または、Google Driveにデータをアップロードしてマウントすることもできます：

```python
from google.colab import drive
drive.mount('/content/drive')
```

## データの詳細

このデータセットには以下の特徴量が含まれています：
- 車名 (CarName)
- 燃料タイプ (fueltype)
- 吸気方式 (aspiration) 
- ボディタイプ (carbody)
- 駆動方式 (drivewheel)
- エンジンサイズ (enginesize)
- 馬力 (horsepower)
- 燃費 (citympg, highwaympg)
- 価格 (price) - 目的変数