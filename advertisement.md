## advertisement
（広告カード）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【ID】自動連番|
| groupId| | NO| varchar(32)| MUL| | 【groupId】広告カードを表示するグループ|
| type| web| NO| varchar(16)| | | 【コンテンツカードタイプ】 web:webpage&deeplink、 custom:取扱説明書など、Default=web|
| fixedContents| 0| NO| tinyint(1) unsigned| | | 【システムのみ編集有無】 0：Adminユーザー編集可、１：Systemユーザー編集可、Default=０ |
| title| | NO| varchar(256)| | | 【タイトル】カード管理のためのタイトル|
| description| | YES| varchar(512)| | | 【詳細】カード管理のための詳細|
| contents| | YES| json| | | 【コンテンツ】カードの表示およびアクション情報|
| start| CURRENT_TIMESTAMP| YES| datetime| MUL| DEFAULT_GENERATED| 【公開開始時間】カード公開開始日時|
| end| 2099-12-31 00:00:00| YES| datetime| | | 【公開終了時間】カード公開終了日時|
| priority| 5| NO| int(1)| | | 【表示優先度】 1（高い） ~ 9（低い）, Default=5 |
| display| 1| YES| tinyint(1)| | | 【公開有無】 1：公開、2：非公開、Default=1 |
| userId| | NO| varchar(64)| | | 【ユーザID】作成者のユーザID|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_contacts_start_end| start,end| | |
| PRIMARY| id| UNIQUE| |
| idx_advertisement_groupId| groupId| | |
| idx_contacts_deletedAt| deletedAt| | |