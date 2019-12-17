# Salary-Graph-Generator (給与BIツール)

# 開発内容

## ＜プロジェクト概要＞

プロジェクト名＝Salary-Graph-Generator
略称＝sgg

給与明細を投げ入れると、自動でグラフを作ってくれる装置を作る。

実現方法はなんでもいいのだけれど、とりあえず給与明細をDBに取り込んで、それを自由にクエリできるようになるといいかもしれない。

弊社の給与明細はPDFで配信されている。ここからデータを取込しないとならない。以下参考になるかも。
https://www.soudegesu.com/post/python/extract-text-from-pdf-with-pypdf2/

表現方法はQuicksightでもいいのかもしれないが、[これ](https://dekiru.net/article/18789/)でもいいかもしれない。


## ＜仕様＞

### I/0データ種
**input**：給与明細 
**output**：過去の全てのデータを統合したcsvと、今回のインプット明細のみの値のcsv

### ファイルの命名規則

#### input
- income-yyyy-mm.pdf=給与明細 
- bonus-yyyy-mm.pdf=賞与

ローデータは以下のようになっている。
1-給与明細書-YYYYMMDD.pdf(YYYYMMDDは支給日)
例：1-給与明細書-20180625.pdf


#### output
- [income.csv, bonus.csv]=統合データ 
- [add_income_yyyy-mm.csv, add_bonus_yyyy-mm.csv]=差分データ

#### AWSリソース
以下の記事に準拠
[弊社で使っているAWSリソースの命名規則を紹介します](https://dev.classmethod.jp/cloud/aws/aws-name-rule/)

#### データ周り
- 基本的に[Postgresの命名規則](https://qiita.com/genzouw/items/35022fa96c120e67c637)に準拠する。
- 項目名の英訳は[こちらが参考になる](https://www.eriw-office.com/image/Paymentslip.samplefomat.pdf.pdf)。

## ＜AWSリソース＞

### Lambda
メイン処理用 **sgg-dev-lambda-process**

### S3
一つのバケットの中に、以下の場所を用意する。 1,2,4のうち、同じファイルは一つしか存在しない。

バケットは新たに作成：salary-gg(sggはすでに他AWSユーザーが使用中)

| Data | Path | Child Path |
| -------- | -------- | -------- |
| ローデータ(pdf)置き場     | raw/     |      |
| inputファイル(pdf)保存場   | input-storage     | ---     |
| outputファイル:統合データ(csv)置き場（子階層は給与と賞与で分岐）     | salary/     | income/ bonus/ |
| outputファイル:差分データ(csv)置き場（子階層は給与と賞与で分岐）     | salary/     | income/ bonus/ |
| エラーファイル(pdf)置き場  | error/     | ---    |

### SNS
**sgg-dev-sns-kicklambda**
S3のローデータ置き場にファイルのアップロードを感知して、Lambdaをキックする

### QuickSight
可視化用。正直Google データポータルとやらでも構わない。



## ＜メインの処理ロジック＞

スタート

#### 1. 給与明細のファイル名バリデーション

＝＞給与明細ルートか賞与ルートかを判定

＝＞ルール外ならエラー通知。（エラー１、命名規則外。ファイルエラーバケットへ）

#### 2. データ取得

＝＞帳票から値を取得する。

＝＞想定していない列項目が存在した場合、エラー（エラー２、想定外列項目。ファイルエラーバケットへ）

insertデータ生成：これがそのまま差分データ置き場へ置かれることとなる。

統合データをinsert

#### 3. S3より統合用ファイル取得

insert

挿入後ファイルを-insertedという語尾をファイル名につけてupload

元ファイルを削除

-insertedファイルの語尾を消去するリネーム

差分データをアップロード

#### 4. 事後処理（エラーの場合もやるやつ）

inputファイルをローデータ置き場から然るべき場所へmv

作業結果をSlack通知


## ＜input, output列項目＞

### Input

#### メタ情報
- 給与対象年月

#### 勤怠


| 項目 | 論理名 | 備考 |
| -------- | -------- | -------- |
| 1.0H     | Text     | ---     |
| 1.25H     | Text     | ---     |
| 1.5H     | Text     | ---     |
| others   | Text     | 1.6Hや法60超Hなどがあった場合     |

#### 支給


| 項目 | 論理名 | 備考 |
| -------- | -------- | -------- |
| 基本給     | base_salary     | Text     |
| 1.0手当     | Text     | Text     |
| 1.25手当     | Text     | Text     |
| 1.5手当     | Text     | Text     |
| 住宅手当     | housing_allowance  | Text     |
| 持ち株奨励金     | Text     | Text     |
| **総支給額**     | gross_payment | Text     |


#### 控除


| 項目 | 論理名 | 備考 |
| -------- | -------- | -------- |
| 雇用保険料     | unemployment_insurance_premium | Text     |
| 健康保険料| health_insurance_premium     | Text     |
| 厚生年金料     | welfare_pension_insurance_premium | Text     |
| 所得税     | income_tax     | Text     |
| 住民税     | inhabitant_tax | Text     |
| 持ち株拠出金   | Text     | Text     |
| 共済会費  | Text     | Text     |
| 組合費   | union_dues     | Text     |
| 労金   | Text     | Text     |
| **控除合計** | Text     | Text     |


#### 差し引き支給額
- 差し引き支給額

### Output



#### 給与

日付：yyyy-mm(Month型？？Date型？？)
基本給(int)



#### 賞与

日付：yyyy-mm(Month型？？Date型？？)
賞与額（int）

## ＜懸念事項＞
- insertデータのアップロード方式がこれでいいのか。
- BIツールにデータソースを直結させていた場合、同名ファイルとはいえリプレースが起こると結合がとけるのでは？

# 開発方式

リポジトリ：[sgg](https://github.com/mu-editech/sgg)

sgg-XYZ 
XYZはどれも数値。
Xが1＝設計、wiki執筆等。Xが0=コーディング系
YZ = 通し番号


# ＜感想＞
### 【1. pdf->csv変換の複雑性】
「pdfをただcsvのような行列テキストデータにさえ変換できればいい」と思っていたが、pdf->csv変換のライブラリを複数試してみるもどれも環境構築でかなり手こずってしまった。

今回は実験の末うまくいったcamelotライブラリを使用することにしたが、pipで関連するライブラリを調べてみると、pandas, numpy, pdfminer, PyPDF2, chardet, openpyxl, OpenCVなど単体でも複雑なライブラリがずらりと並んでいることがよくわかる。camelotライブラリ自体は、これらをうまく組み合わせてコマンド一発でpdf->csvをお手軽にできるようにしてくれるライブラリと捉えた方が良さそうである。

するとpipで管理できるライブラリだけで済むわけでなく、OSそのもののライブラリ管理システム（CentOSであればyum）においても必要なライブラリを探して取り揃える必要があり、その搜索に一人日を費やすこととなった。

結果AWS Lambdaで一発変換かける簡単なシステムになると思われたが、実際はDockerを使って構築する必要があると判断した。
