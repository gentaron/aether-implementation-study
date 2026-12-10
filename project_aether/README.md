# Aether 実装資料

## 対象

Python の計算例と、静的なブラウザー画面を収録する研究用の試作です。画面はフラクタルの描画とサンプル値の表示を行います。

## 構成

| ファイル | 内容 |
| --- | --- |
| [`core/aether_core.py`](core/aether_core.py) | 数値計算、推論処理、暗号処理の試作と実行例 |
| [`frontend/index.html`](frontend/index.html) | ブラウザーで確認する表示例 |
| [`requirements.txt`](requirements.txt) | Python の依存関係 |

## ローカル確認

リポジトリのルートから実行します。

```sh
cd project_aether
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python core/aether_core.py
```

画面は `frontend/index.html` をブラウザーで開いて確認できます。

## 検証範囲

暗号処理の名称と、デモが表示する状態値は実装内の識別・表示に用います。既存の資料には、暗号規格への適合、耐量子性、処理性能、表示上の評価値を実証する独立した検証結果が記載されていません。鍵や実データの保護には、適合性と保守状況が確認された実装を選定してください。

## ライセンス

[ライセンス](LICENSE)と[第三者の表示事項](NOTICES.md)を参照してください。
