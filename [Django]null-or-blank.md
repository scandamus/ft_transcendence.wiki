## null
* データベースの中身が空か
* 主に数値やForeignKey(※要は数値)で使用される

## blank
* フォームからの送信内容が空か
* 主に文字列で使用される（空文字はnot null）

default値は各フィールドmodelで`null=False, blank=False`らしい
null,falseを許容する場合は明示的に指定していくのがよさそう

## `null=True, blank=True`
空データ送信を許可。DBへのNULL格納も許可
必須ではない項目など。

## `null=False, blank=True`
空データ送信を許可。DBへのNULL格納は不許可

文字列を扱うフィールドでよく使われる。
空の文字列を送信すると、DBにはnullではなく空文字列が格納される。
`null=True`にしてしまうと、格納すべき文字がない場合のデータとして空文字、nullと2通りの可能性が出てきてしまう。
空文字に絞る意味でも`null=False`のままでよさそう

※ImageFieldなどでは、空データを送信するとDBにはnullが格納されるためnull=Falseにできない

## `null=True, blank=False`
空データ送信不許可。DBへのNULL格納は許可
ForeignKeyに対し削除時にNULL格納`on_delete=models.SET_NULL`する場合など。
(ForeignKeyがNULLになった後、API経由でupdateできない？)

https://qiita.com/ponponmaru1012/items/86107e2e76861fa97aad
https://ywatanabevltmathscilogic.hatenablog.com/entry/2023/02/15/021151