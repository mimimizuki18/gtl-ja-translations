# GregTech Leisure 1.4.5.4 日本語化パック（非公式）

GregTech Leisure（GTL）1.4.5.4 用の日本語化ファイル一式です。
クエストと、日本語訳のなかったアイテム・ブロック・UIを翻訳しています。
用語は [GTNH 日本語化パック](https://github.com/mimimizuki18/gtnh-ja-translations) の訳に揃えています（電気高炉、組立ライン、入力ハッチ／バス、粉砕した〜鉱石 など）。

## 対象バージョン

- GregTech Leisure **1.4.5.4**（gtlcore 1.2.3.3 / GTCEu 1.4.4）

## 内容

| 対象 | 内容 |
|---|---|
| クエストブック | 全チャプターのタイトル・説明・タスク・報酬（約3,200項目） |
| GTCEu（GTL 追加分） | GTL が追加・変更した機械、素材、ツールチップ、メッセージ |
| gtlcore / gtmthings / KubeJS | アイテム、ブロック、ツールチップ、設定画面、メッセージ |
| Re:Avaritia | アイテム、進捗、ツールチップ |
| その他のMOD | 日本語訳のなかった項目（FTB Quests/Chunks/Teams/Ultimine、AE2 追加分、FramedBlocks、LDLib、Building Gadgets 2、Construction Wand、Skyblock Builder、Modern UI、Chloride など） |

GTCEu にもともとある日本語訳は残したうえで、一部の用語を GTNH の言い方に置き換えています（「搬入ハッチ」→「入力ハッチ」、「工業用電気炉」→「電気高炉」など）。
機械名の Tier 表記（基本型／発展型／精鋭型／究極型／史上最高の／伝説の）は GTCEu の日本語訳に合わせています。

## 導入方法

1. ゲームを終了します。
2. このリポジトリの `minecraft` フォルダを、インスタンスの `minecraft`（または `.minecraft`）フォルダに上書きコピーします。
   - `resourcepacks/GTL-Japanese` … アイテム・UI の翻訳（リソースパック）
   - `config/ftbquests/quests/lang/ja_jp.json` … クエストの翻訳
3. ゲームを起動し、言語を「日本語」にします。
4. 「オプション → リソースパック」で **GTL-Japanese** を有効にします（一番上に置いてください）。

クエストの翻訳はリソースパックとは別に、gtlcore のクエスト翻訳機能で読み込まれます。言語を日本語にすれば自動で反映されます。

## 注意

- GTL のバージョンが違うと、キーのずれで一部が英語になったり、古い表記が残ったりします。
- GTL を更新すると、上書きされたクエストの言語ファイルが消えることがあります。その場合はもう一度コピーしてください。
- クエスト本文はゲーム内の表示名に合わせていますが、GTCEu 訳と GTNH 訳で名前が違うものは表記が揺れている場合があります。
- 数字や記号、タグ名だけの項目は原文のまま表示されます。
- 誤訳や抜けを見つけたら Issue で教えてください。

## ライセンス

GregTech Leisure は **CC BY-NC-SA 4.0** で配布されているため、その翻訳を含むこのパックも同じ **CC BY-NC-SA 4.0** で配布します（[LICENSE](LICENSE)）。
GregTech Leisure と各MODの名称や原文の権利は、それぞれの作者に帰属します。

翻訳の作成には AI（Claude）を利用しています。
