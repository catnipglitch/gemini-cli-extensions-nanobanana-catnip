

# 基本設計、開発方針

このワークスペースはgoogle の機能拡張をフォークしたもの。

2025/12/4時点では nano bananaの機能が十分に活用できない。
今後の同期を十分に保ちながら機能追加する。
https://github.com/gemini-cli-extensions/nanobanana

nanobanana pro 前提であり、2.5 flashは考慮しない。

- `gemini-2.5-flash-image` コードでは考慮しない
- `gemini-3-pro-image-preview` (専用として追加する)
- 
## 追加機能

### 解像度、アスペクト比対応
すべての仕様に対応する
[text](docs/references/GEMINI_IMAGE_SPEC.md)

aspect_ratio = "16:9" # "1:1","2:3","3:2","3:4","4:3","4:5","5:4","9:16","16:9","21:9"
resolution = "2K" # "1K", "2K", "4K"

### マルチターン対応

docs\references\gemini_multi-turn_image_editing.md
に見られるようなマルチターンの使い方を出来るようにする。



## ユーザーからの指示方法のアイデア

今後のフォーク、同期を考えるともとの仕様を崩したくない。
フリーフォーマットの入力があったと思うので、そのなかで解像度やアスペクト比があれば抽出し、
最終的な gemini-3-pro-image-previewへ適切な引数を渡すのが良いと考える。

マルチターンについては現在の実装状況からアイデアがほしい。
もしかするとフリーフォーマット自体のコマンドを追加するのがいいかもしれない。


例
 `/nanobananapro` - 自然言語インターフェース 今回の追加。
 `/nanobananaprom` - 自然言語インターフェース 今回の追加。
 マルチターンの開始。


  