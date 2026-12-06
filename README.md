# lab-tutorials

研究室の解説動画で使う教材（練習用データと、各回の開始プロジェクト）を置くリポジトリです。教材は今後も追加します。

## 講座

| フォルダ | 内容 |
|---|---|
| [`qgis/`](qgis/) | QGIS（34 回、用語の説明と操作）。架空の InSAR・土地被覆・液状化ポリゴン・GNSS 点で QGIS の基本操作を練習する |
| [`word/`](word/) | Word（LWM01〜LWM44）。架空の論文原稿で、論文を書くための Word の操作を練習する（練習用ファイルと完成見本） |
| [`powerpoint/`](powerpoint/) | PowerPoint（LPM01〜LPM41）。架空の研究発表で、スライドとポスターを作る PowerPoint の操作を練習する（練習用ファイルと完成見本） |
| [`excel/`](excel/) | Excel（LEM01〜LEM40）。架空の実験データで、卒業論文の実験データを整理する Excel の操作を練習する（練習用ファイル） |

## まとめてダウンロード

Git を使わなくても、講座ごとの zip と全部入りの zip をダウンロードできます。リンクは常に最新のリリースを指します。

| 内容 | ダウンロード |
|---|---|
| QGIS | [`lab-tutorials_qgis.zip`](https://github.com/shiga-masa/lab-tutorials/releases/latest/download/lab-tutorials_qgis.zip) |
| Word | [`lab-tutorials_word.zip`](https://github.com/shiga-masa/lab-tutorials/releases/latest/download/lab-tutorials_word.zip) |
| PowerPoint | [`lab-tutorials_powerpoint.zip`](https://github.com/shiga-masa/lab-tutorials/releases/latest/download/lab-tutorials_powerpoint.zip) |
| Excel | [`lab-tutorials_excel.zip`](https://github.com/shiga-masa/lab-tutorials/releases/latest/download/lab-tutorials_excel.zip) |
| すべての講座 | [`lab-tutorials_all.zip`](https://github.com/shiga-masa/lab-tutorials/releases/latest/download/lab-tutorials_all.zip) |

展開すると、次のものが入っています。

| zip | 展開後の最上位フォルダ | 中身 |
|---|---|---|
| 講座ごと | `lab-tutorials_<講座>/` | その講座のフォルダの中身（講座の `README.md` を含む）、このページの `README_repository.md`、`LICENSE`、`LICENSE-CC-BY-4.0` |
| すべての講座 | `lab-tutorials/` | すべての講座のフォルダ、`README.md`、`LICENSE`、`LICENSE-CC-BY-4.0` |

## データはすべて架空です

QGIS の練習用データは、教材のために計算で作った架空のもので、実際の観測・測量・調査の結果ではありません。ファイル名の頭の `kaku_` は「架空」の意味です。

Word と PowerPoint の練習用ファイル・完成見本の論文やスライドの内容、人名・所属・学会の名前も架空です。

Excel の練習用ファイルの実験データと人名も架空で、実際の試験・測定の結果ではありません。

## ライセンス

| 対象 | ライセンス | ファイル |
|---|---|---|
| ソースコード（スクリプトなど。現時点ではありません） | MIT License | [`LICENSE`](LICENSE) |
| データと文書（GeoTIFF・GeoPackage・CSV・QGIS プロジェクト・Word と PowerPoint と Excel のファイル・画像・README などコード以外のすべて） | クリエイティブ・コモンズ 表示 4.0 国際（CC BY 4.0） | [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0) |

データや文書を使うときは、次のように出典を示してください。

```
出典: shiga-masa/lab-tutorials（https://github.com/shiga-masa/lab-tutorials）、CC BY 4.0
```

改変した場合は、改変したことも書いてください。

## お問い合わせ

お問い合わせは [Issues](https://github.com/shiga-masa/lab-tutorials/issues) へお願いします。

動画のアップロード用ツールの説明とプライバシー ポリシーは、[教材のページ](https://shiga-masa.github.io/lab-tutorials/) にあります。
