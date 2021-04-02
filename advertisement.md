Markdown.md

# test

## advertisement（広告カード）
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

## c_route_info（供給地点特定番号管理テーブル）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【PK】自動連番|
| locationId| | NO| varchar(32)| | | 【供給地点特定番号】託送供給に関わる電気を供給する地点を識別する番号|
| start| | NO| datetime| | | 【供給開始日】供給地点特定番号番号の有効開始日の0時0分|
| end| | YES| datetime| | | 【供給終了日】供給地点特定番号番号の有効終了日の0時0分|
| customerId| | NO| varchar(32)| MUL| | 【お客様番号】事業者がユーザを特定するためのID|
| groupId| | NO| varchar(32)| MUL| | 【事業者ID】ユーザが所属する事業者ID|
| customerIdInGroup| | YES| varchar(32)| | | 【事業者お客様番号】各事業者の内部仕様のお客様番号、未使用の場合はcustomerIdを同じ値|
| zipcode| | YES| varchar(7)| | | 【郵便番号】ミノス社から連携されたでんきIDに紐づく郵便番号|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_c_route_customerId| customerId| | |
| IDX_c_route_deletedAt| deletedAt| | |
| IDX_c_route_groupId_customerIdInGroup| groupId,customerIdInGroup| | |
| PRIMARY| id| UNIQUE| |
| U_IDX_c_route_customer_locationId| groupId,customerIdInGroup,locationId| UNIQUE| |

## contacts（ユーザ問い合わせ情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【問い合わせID】自動連番|
| no| | YES| varchar(16)| UNI| | 【問い合わせ番号】App側で問い合わせ登録後このIDを利用してお客様がCSと会話できるようにするIDで利用|
| userId| | NO| varchar(64)| MUL| | 【問い合わせユーザID】質問者のAWS CognitoのユーザID|
| siteId| | NO| varchar(32)| MUL| | 【サイトID】質問者のサイトID|
| kind| | YES| char(1)| | | 【問い合わせ種類】現在未使用|
| title| | NO| varchar(256)| | | 【問い合わせタイトル】お客さんが直接入力した内容|
| body| | NO| varchar(1024)| | | 【問い合わせ内容】お客さんが直接入力した内容|
| appInfo| | YES| json| | | 【APP情報】|
| answer| | YES| varchar(2048)| | | 【問い合わせ回答】|
| answerUserId| | YES| varchar(64)| MUL| | 【問い合わせ回答者ID】回答者のuserId|
| answeredAt| | YES| datetime| | | 【問い合わせ回答者日時】NULL：未回答|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_contacts_deletedAt| deletedAt| | |
| idx_contacts_siteId| siteId| | |
| idx_contacts_userId| userId| | |
| no_UNIQUE| no| UNIQUE| |
| PRIMARY| id| UNIQUE| |
| idx_contacts_answerUserId| answerUserId| | |

## device（device manergement table）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| varchar(32)| PRI| | |
| name| No name| YES| varchar(255)| | | |
| siteId| | NO| varchar(32)| MUL| | siteId to whitch this deivce belongs|
| parentId| | YES| varchar(32)| MUL| | deviceId of gateway to whitch this deivce belongs|
| model| | NO| varchar(32)| MUL| | model code|
| subModel| | YES| varchar(64)| | | 【サブモデル】メーカーのモデル名などを保存 |
| serialNumber| | YES| varchar(32)| | | serial number|
| macType| | NO| varchar(2)| MUL| | Type of Mac Address, eg. W:Wi-Fi, B:BLE|
| macAddress| | NO| varchar(32)| | | |
| timezone| Asia/Tokyo| NO| varchar(32)| | | |
| firmware| | YES| varchar(32)| | | Current firmware version|
| setting| | YES| json| | | Device setting information for shadow: uploadHHMM, requestFrimware, connectTimeRange|
| option| | YES| json| | | Device extension information|
| status| 0| YES| int(2)| MUL| | 0:Nomarl, 0 > status : Not activated|
| activatedAt| | YES| datetime| | | |
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_device_serialNumber| model,serialNumber| | |
| IDX_device_siteId| siteId| | |
| IDX_device_status| status| | |
| PRIMARY| id| UNIQUE| |
| idx_device_deletedAt| deletedAt| | |
| IDX_device_macAddress| macType,macAddress| | |
| IDX_device_parentId| parentId| | |

## dr_group（DR参加グループ情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| int(10) unsigned| PRI| auto_increment| |
| name| | NO| varchar(64)| | | 【名称】|
| groupId| | NO| varchar(32)| MUL| | 【事業者ID】|
| area| | NO| int(2)| | | 【対象エリアコード】該当地域の送配電事業者コード ( 1~10 )|
| option| | YES| json| | | 【追加情報】拡張領域|
| userId| | YES| varchar(64)| | | 【作成者userID】Cognito uuid|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_dr_group_groupId_area| groupId,area| | |
| IDX_dr_plan_deletedAt| deletedAt| | |
| PRIMARY| id| UNIQUE| |

## dr_plan（DR実施計画情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| |
| groupId| | NO| varchar(32)| MUL| | 【事業者ID】|
| area| | NO| int(2)| | | 【対象エリアコード】該当地域の送配電事業者コード ( 1~10 )|
| start| | NO| datetime| | | 【DR開始日時】|
| end| | NO| datetime| | | 【DR終了日時】|
| acceptDeadline| | NO| datetime| | | DR募集デットライン】未入力場合は `start` と同じ   |
| savingRate| | NO| int(11)| | | 【成功判断基準】100%=baseline, 100%未満は下げDR, 100%超過は上げDR, 100%は参加者全員成功|
| posiNega| 0| YES| int(2)| | | 【上げDRフラグ】default:0、 1:上げDR(posiwatt)、0:下げDR(negawatt)|
| pointType| | NO| char(1)| | | 【補修支払いタイプ】f: fixed 固定金額, l:linked saving kWh 節電量にpointPerUnitをかけた金額|
| pointPerUnit| 0| YES| float| | | 【節電容量の成功報酬比】報酬のkWh単価.　reward = pointPerUnit × (baseline - useage)|
| pointMax| | NO| int(11)| | | 【成功報酬の最大】参加によりもらえる最大ポイント数、 `pointType`=`f`の場合は `pointPerUnit`と同じ値 |
| displayMode| 0| YES| int(2)| | | 【表示モード】default:0, 1:高額募集表示|
| targetGroupIds| | NO| varchar(256)| | | 【DR対象のDRグループのIds】DRグループのIds（カンマ区切り）|
| prePush| 0| YES| int(1) unsigned| | | 【事前リマインドPushフラグ】0:なし、1:参加確認、2:ポイント強調|
| prePushTime| 0| YES| int(10) unsigned| | | 【事前リマインドPushタイミング】(開始n分前)、承認タイミングが遅れた場合は、承認タイミング|
| localNotiTs| | YES| datetime| | | 【直前リマインドPush日時】|
| localNotiTitle| | YES| varchar(64)| | | 【直前リマインドPushタイトル】|
| localNotiBody| | YES| varchar(256)| | | 【直前リマインドPushボディー】|
| localNotiPayload| | YES| json| | | 【直前リマインドPushペイロード】|
| resultPush| 0| YES| int(1) unsigned| | | 【結果通知フラグ】0:なし、1:結果通知|
| targetCount| | YES| int(10) unsigned| | | 【参加対象者数】|
| acceptedCount| | YES| int(10) unsigned| | | 【参加同意者数】|
| succeededCount| | YES| int(10) unsigned| | | 【成功者数】|
| usage| | YES| json| | | 【結果使用量】baselineとusageを all, accepted毎に集計|
| totalPoint| | YES| int(10) unsigned| | | 【支払いポイント総額】|
| userId| | YES| varchar(64)| | | 【作成者userID】Cognito uuid|
| approverId| | YES| varchar(64)| | | 【承認者userID】Cognito uuid|
| approvedAt| | YES| datetime| | | 【承認日時】|
| status| -30| YES| int(2)| MUL| | 【ステータスコード】-30:作成中, -20:却下, -10:承認待ち, 0:実施中, 10:集計完了|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_dr_plan_groupId_area_start| groupId,area,start| | |
| IDX_dr_plan_status| status| | |
| PRIMARY| id| UNIQUE| |
| IDX_dr_plan_deletedAt| deletedAt| | |

## dr_site（DRグループのサイト情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| |
| drGroupId| | NO| int(10) unsigned| MUL| | 【DR参加グループID】|
| siteId| | NO| varchar(32)| | | 【サイトID】|
| userId| | YES| varchar(64)| | | 【作成者userID】Cognito uuid|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_dr_plan_deletedAt| deletedAt| | |
| IDX_dr_site_drGroupId| drGroupId| | |
| PRIMARY| id| UNIQUE| |
| UNIQUE_dr_site_drGroupId_siteId| drGroupId,siteId| UNIQUE| |

## external_service（外部API連携サービス利用情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| pk|
| siteId| | NO| varchar(32)| MUL| | 【サイトID】サービスが所属するサイトのID|
| serviceId| | NO| varchar(32)| | | 【サービスID】外部連携サービスを示すキー|
| authKey| | NO| bigint(20) unsigned| | | 【認証キー】認証トークを探すためのキー(証明書テーブルのrange key)|
| name| | YES| varchar(128)| | | 【表示名】サービス表示名|
| setting| | YES| json| | | 【設定情報】システム用設定情報|
| option| | YES| json| | | 【オプション情報】アプリケーション用拡張領域、表示情報の保管用|
| userId| | NO| varchar(64)| | | 【設定者ユーザID】サービス登録者のAWS CognitoのユーザID|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| | | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |
| IDX_external_service_siteId| siteId| | |

## firmwareVersion（ファームウエアの更新情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| |
| model| | NO| varchar(32)| MUL| | model code: connect | touch |
| version| | NO| varchar(32)| | | アップデータする機器のファームウエアバージョン、存在しない場合は defaultを返す|
| min| | NO| varchar(32)| | | 最低運用許可バージョン、min以下は強制更新対象|
| max| | NO| varchar(32)| | | 最新可能な最新バージョン|
| description| | YES| varchar(255)| | | 説明|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_firmwareVersion_model_version| model,version| | |
| PRIMARY| id| UNIQUE| |

## group（事業者定義）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| varchar(32)| PRI| | 【事業者ID】事業者こと任意の文字列発行|
| name| | YES| varchar(64)| | | 【事業者名】App/Web表示用途|
| prefix| | NO| varchar(3)| UNI| | 【ID先頭文字】事業者IDの先頭文字|
| parentId| | YES| varchar(32)| MUL| | 【上位事業者ID】事業者階層用途、現在未使用|
| kind| | YES| varchar(16)| MUL| | 【事業者種類】現在未使用|
| initialServicesCode| 1| YES| bigint(20)| | | 【利用可能サービスコード】初期導線で利用するサービス定義、bit単位|
| feature| | YES| json| | | 【事業者利用可能機能】現在未使用|
| option| | YES| json| | | 【事業者オプション】現在未使用|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_group_deletedAt| deletedAt| | |
| IDX_group_kind| kind| | |
| IDX_group_parentId| parentId| | |
| prefix| prefix| UNIQUE| |
| PRIMARY| id| UNIQUE| |

## invitation_guest
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【被招待者ID】自動連番|
| invitationHostId| | NO| bigint(20)| | | 【招待者ID】invittation-hostテーブルID|
| siteId| | YES| varchar(32)| | | 【サイト】|
| userId| | NO| varchar(64)| | | 【ユーザーID】|
| remark| | YES| varchar(45)| | | 手動処理などで、siteIdUserId代わりにキーを使った場合|
| rewardHost| | YES| int(11)| | | 【招待者】成功報酬（報酬なしは0）|
| rewardGuest| | YES| int(11)| | | 【被招待者】成功報酬|
| rewardedAt| | YES| datetime| | | 【報酬が発生された日付】|
| rewardResult| | YES| varchar(45)| | | 【報酬判断結果】例)hostRewardMaxに達したため、RewardHost=0|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|
| deletedAt| | YES| datetime| | | |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |

## invitation_host（キャンペーン（招待）招待者情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【招待者ID】自動連番|
| invitationMasterId| | NO| bigint(20)| MUL| | 【invitation_masterテーブルID】|
| invitationCode| | NO| varchar(10)| | | 【招待コード】10桁|
| siteId| | NO| varchar(32)| | | 【サイトテーブルID】|
| userId| | NO| varchar(64)| | | 【USERテーブルID】|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |
| U_IDX_invitaion_host_invitationId_invitationCode| invitationMasterId,invitationCode| UNIQUE| |

## invitation_master（キャンペーン（招待）マスター情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【招待マスターID】自動連番|
| title| | NO| varchar(45)| | | 【タイトル名】招待イベント名|
| description| | YES| varchar(256)| | | 【説明】|
| groupId| | NO| varchar(32)| | | 【対象グループID】|
| type| 0| YES| varchar(16)| | | 【招待種類】0:新規加入|
| start| | NO| datetime| | | 【キャンペーン対象期間】|
| end| | YES| datetime| | | 【キャンペーン対象期間】|
| landingPageUrl| | YES| varchar(45)| | | 【表示するPageURL】WebPageを表示するだけにした場合|
| urlPrefix| | YES| varchar(45)| | | 【招待URL】（URLがあればURL、なければコード)|
| invitationLimit| | YES| int(11)| | | 【招待可能な総人数】全体で発行できる招待人数|
| rewardHost| | YES| int(11)| | | 【招待者の報酬】招待した人の成功報酬|
| rewardHostMax| | YES| int(11)| | | 【報酬最大獲得可能金額】招待した人がもらえるマックス|
| rewardGuest| | YES| int(11)| | | 【被招待者の報酬】被招待者がもらえる報酬|
| rewardGuestInvitationMax| | YES| int(11)| | | 【最大招待可能人数】招待できる人の上限|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| createdBy| | YES| varchar(45)| | | 【作成者】|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【作成日時】DB自動|
| updatedBy| | YES| varchar(45)| | | 【更新者】|
| deletedAt| | YES| datetime| | | |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |

## message（message）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【メッセージテンプレートID】timelineテーブルと紐づく|
| type| plain| NO| varchar(16)| MUL| | plain | survey | rule|
| title| | YES| varchar(256)| | | |
| content| | YES| json| | | |
| description| | YES| varchar(256)| | | |
| code| | YES| varchar(32)| MUL| | static code for system usage, if null for enterprise usage|
| searchCondition| | YES| json| | | |
| option| | YES| json| | | オプション情報：メッセージ内容外の情報　e.g. プッシュ情報など|
| point| | YES| int(11)| | | Connect Point|
| status| | YES| char(3)| | | |
| pushStatus| | YES| int(2)| | | PUSH状態|
| processName| | YES| varchar(45)| | | 実行するプロセス名|
| displayedAt| | YES| datetime| | | |
| expiredAt| | YES| datetime| | | アンケート回答期限|
| groupId| | YES| varchar(32)| | | |
| groupName| | YES| varchar(64)| | | |
| lang| ja| NO| char(3)| | | |
| sentCount| | YES| int(11)| | | メッセージ送信済みサイト数（timeline数）|
| linkClickedCount| | YES| int(11)| | | アプリからURLクリックされた数(一人一回)|
| ratingCount| | YES| int(11)| | | メッセージの評価された数|
| ratingTotal| | YES| int(11)| | | メッセージの合計点|
| answerCount| | YES| int(11)| | | アンケートの回答数|
| requestedBy| | YES| varchar(64)| | | 依頼者ID|
| requestedAt| | YES| datetime| | | 依頼日時|
| approvedBy| | YES| varchar(64)| | | 承認者ID|
| approvedAt| | YES| datetime| | | 承認日時|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |
| deletedAt| | YES| datetime| MUL| | |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_message_code_lang| code,lang| | |
| idx_message_deletedAt| deletedAt| | |
| IDX_message_type| type| | |
| PRIMARY| id| UNIQUE| |

## point（Connect Point管理）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| siteId| | NO| varchar(32)| PRI| | 【サイトID】ギフト件が発券されたサイト ID  |
| point| 0| YES| int(10) unsigned| | | 【PayPayギフト券金額】 ※PayPay社にて指定値|
| paypayGift| 0| YES| int(10) unsigned| | | 【PayPayギフト券金額】 ※PayPay社にて指定値|
| userId| | YES| varchar(64)| | | 【更新userID】ギフト件を発券したユーザ ID|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_dr_plan_deletedAt| deletedAt| | |
| PRIMARY| siteId| UNIQUE| |

## point_history（Connect Point履歴）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【ID】連番|
| siteId| | NO| varchar(32)| MUL| | 【サイトID】ギフト件が発券されたサイト ID  |
| type| | NO| varchar(32)| | | 【POINT発行元】dr | message|
| uniqueKey| | NO| bigint(20) unsigned| | | 【POINT発行のID】drPlanId | messageId|
| point| 0| YES| int(11)| | | 【Point券金額】 |
| userId| | NO| varchar(64)| | | 【ユーザID】AWS CognitoのユーザID|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |
| siteId| siteId,type,uniqueKey| UNIQUE| |

## point_paypay_gift（PayPayギフト券管理）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| |
| ownerId| | NO| int(10) unsigned| MUL| | 【ギフト券所有事業者ID】 ギフト件を購入した事業者のID, groupIdとは別管理する|
| url| | NO| varchar(256)| | | 【PayPayギフトURL】 ※PayPay社にて指定値|
| pGroupId| | NO| varchar(64)| | | 【PayPayギフトのグループID】 ※PayPay社にて指定値|
| contactNo| | NO| varchar(20)| MUL| | 【PayPayギフトの問い合わせ番号】 ※PayPay社にて指定値|
| cardNo| | NO| varchar(20)| | | 【PayPayギフト番号】 ※PayPay社にて指定値|
| expiredAt| | NO| datetime| | | 【PayPayギフト有効期限】 ※PayPay社にて指定値|
| amount| | NO| int(10) unsigned| | | 【PayPayギフト券金額】 ※PayPay社にて指定値|
| fileId| | NO| varchar(32)| | | 【ギフトカード番号をグルーピングしている単位に付与されているID】 ※PayPay社にて指定値|
| edition| | NO| int(10) unsigned| | | 【一括登録作業番号】一括登録を区別するための番号|
| ticketedAt| | YES| datetime| | | 【ギフト券発券日時】|
| ticketingReason| | YES| varchar(64)| | | 【ギフト発券理由】|
| uniqueControl| | YES| varchar(32)| UNI| | 【重複制御用】|
| siteId| | YES| varchar(32)| | | 【サイトID】ギフト件が発券されたサイト ID  |
| userId| | YES| varchar(64)| | | 【発券者userID】Cognito uuid ギフト件を発券したユーザ ID|
| status| 0| YES| int(2) unsigned| | | 【ステータスコード】0:未発券, 1:発券済み, 2:使用済み|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| UNIQ_point_paypay_gift_uniqueControl| uniqueControl| UNIQUE| |
| IDX_point_payapay_gift_onwerId_status_amount| ownerId,status,amount| | |
| IDX_point_paypay_gift_contactNo| contactNo| | |
| IDX_point_paypay_gift_deletedAt| deletedAt| | |
| PRIMARY| id| UNIQUE| |

## push_token（user device token for push notification）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| int(11)| PRI| auto_increment| |
| userId| | NO| varchar(64)| MUL| | userId, Cognito uuid|
| deviceUniqueId| | NO| varchar(36)| MUL| | unique id of mobile device|
| deviceToken| | NO| varchar(255)| MUL| | apns: device token, fcm: registration id|
| endpointArn| | NO| varchar(255)| | | target endpoint arn of AWS SNS|
| platform| | NO| varchar(36)| | | platform of AWS SNS : GCM, APNS, APNS_SANDBOX|
| appId| | NO| varchar(255)| | | jp.co.encored.connect|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_push_token_deviceToken| deviceToken,appId| | |
| IDX_push_token_deviceUniqueId| deviceUniqueId,appId| | |
| IDX_user_device_token_userId| userId| | |
| PRIMARY| id| UNIQUE| |

## remote_controller（家電リモコン）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【リモコンID】自動連番|
| siteId| | NO| varchar(32)| MUL| | 【サイトID】siteテーブルと紐づく|
| controlDeviceId| | NO| varchar(32)| MUL| | 【対象家電リモコンデバイスID】|
| name| No name| YES| varchar(128)| | | 【リモコン名】App/Web表示用途|
| category| | YES| varchar(256)| MUL| | 【家電カテゴリ】|
| maker| | YES| varchar(256)| MUL| | 【家電メーカー】|
| model| | YES| varchar(256)| MUL| | 【家電モデル】|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_remote_controller_maker| maker| | |
| idx_remote_controller_model| model| | |
| idx_remote_controller_siteId| siteId| | |
| PRIMARY| id| UNIQUE| |
| idx_remote_controller_category| category| | |
| idx_remote_controller_controlDeviceId| controlDeviceId| | |
| idx_remote_controller_deletedAt| deletedAt| | |

## remote_controller_history（家電リモコン履歴）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【リモコン操作ID】自動連番|
| remoteControllerId| | NO| varchar(32)| MUL| | 【リモコンID】remote_controllerテーブルと紐づく|
| control| | YES| json| | | 【リモコン操作内容】|
| result| | YES| json| | | 【リモコン操作結果】|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_remote_controller_history_remoteControllerId| remoteControllerId| | |
| PRIMARY| id| UNIQUE| |

## rule（rule item table）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20)| PRI| auto_increment| |
| name| No name| YES| varchar(128)| | | |
| templateId| | NO| varchar(32)| | | |
| version| 1| YES| int(11)| | | |
| siteId| | NO| varchar(32)| MUL| | |
| deviceId| | NO| varchar(32)| | | execute rule on device of deviceId|
| enable| 1| YES| tinyint(1)| | | 1:enable, 0:disable |
| lang| ja| NO| char(3)| | | |
| week| 0,1,2,3,4,5,6| YES| varchar(32)| | | Rule execute day: 0:Sun,1:Mon,2:Tue,3:Wed,4:Thur,5:Fri,6:Sat|
| start| 900| YES| int(4)| | | Rule execute start time. When setting for 24 hours, set as 0  format:hhmm. e.g. 900|
| end| 1800| YES| int(4)| | | Rule execute end time. When setting for 24 hours, set as 2400 format:hhmm. e.g. 1900|
| reversal| 0| YES| tinyint(1)| | | If start and end are reversed, 1 |
| variable| | YES| json| | | Variable definition|
| targetDevices| | NO| json| | | targetDevice id array|
| options| | YES| json| | | Options setting. e.g. sendMails|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |
| IDX_rule_deletedAT| deletedAt| | |
| IDX_rule_siteId| siteId| | |

## rule_status（rule status table）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| ruleId| | NO| bigint(20)| PRI| | foreign key of rule table|
| executedAt| | YES| datetime| | | Timestamp when rule was executed |
| app| | YES| json| | | for display app|
| options| | YES| json| | | Options setting. e.g. sendMails|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| ruleId| UNIQUE| |

## rule_template（ルール定義（初期値定義含む））
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| varchar(32)| PRI| | 【ルールテンプレートID】’kanri001’：簡易セキュリティ、’kitaku002’：帰宅確認、’zaita003’：在宅/外出確認、’seika004’：生活見守り、’nechu005’：熱中症予防|
| group| | YES| varchar(32)| MUL| | 【ルールGroup定義】現在はconnectのみ|
| version| 1| YES| int(11)| | | 【ルールバージョン】APIでルールを更新すると自動に更新される。|
| week| 0,1,2,3,4,5,6| YES| varchar(32)| | | 【ルール実行曜日初期設定値】コンマ区切りで複数指定可能、0：日、1：月、2：火、3：水、4：木、5：金、6：土|
| start| 900| YES| int(4)| | | 【ルール実行開始時間初期設定値】hhmm、0は24時を意味、900は9時、18時30分は1830|
| end| 1800| YES| int(4)| | | 【ルール実行終了時間初期設定値】hhmm、0は24時を意味、900は9時、18時30分は1830|
| model| | NO| varchar(32)| MUL| | 【ルール利用に必要なデバイスモデル】|
| validations| | YES| json| | | 【入力整合性チェエク】チェエクルールを記入する|
| variable| | YES| json| | | 【ルール個別設定変数】|
| hidden| | YES| json| | | 【設定不可項目定義】’week’、’start’、’end’, ‘variable’ |
| sort| 99| YES| int(2)| | | 【表示順】低い数字が上位に表示される|
| messageCode| | NO| varchar(32)| | | 【メッセージコード】messageテーブルのcodeと紐づく|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_rule_template_deletedAt| deletedAt| | |
| IDX_rule_template_group| group| | |
| IDX_rule_template_model| model| | |
| PRIMARY| id| UNIQUE| |

## site（site information）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| varchar(32)| PRI| | |
| name| | YES| varchar(128)| | | |
| type| residential| YES| varchar(16)| MUL| | residential | commercial|
| groupId| connect| YES| varchar(32)| MUL| | |
| customerId| | NO| varchar(32)| | | 【お客様番号】事業者がユーザを特定するためのID|
| customerIdInGroup| | YES| varchar(32)| | | 【事業者お客様番号】各事業者の内部仕様のお客様番号、未使用の場合はcustomerIdを同じ値|
| usedServicesCode| 1| YES| bigint(20)| | | 利用しているサービス定義、bit単位|
| countryCode| JP| NO| char(2)| | | use ISO 3166-1 country code|
| timezone| Asia/Tokyo| NO| varchar(32)| | | |
| setting| | YES| json| | | setting information|
| option| | YES| json| | | extension information|
| optionGoalBill| | YES| int(11)| MUL| VIRTUAL GENERATED| |
| attribute| | YES| json| | | site attributes like address|
| latitude| | YES| decimal(10,7)| | | |
| longitude| | YES| decimal(10,7)| | | |
| description| | YES| varchar(1024)| | | Group固有情報|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| deletedAt| | YES| datetime| MUL| | |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_site_groupId| groupId| | |
| idx_site_option_goal_bill| optionGoalBill| | |
| IDX_site_type| type| | |
| PRIMARY| id| UNIQUE| |
| idx_site_deletedAt| deletedAt| | |
| idx_site_for_search_customerIdInGroup| groupId,customerIdInGroup| | |

## site_for_search（検索専用サイト情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| siteId| | NO| varchar(32)| PRI| | siteテーブル ID(FK)|
| groupId| | YES| varchar(32)| MUL| | groupテーブル ID(FK)|
| userId| | YES| varchar(64)| MUL| | ユーザID, Cognito uuid|
| customerId| | YES| varchar(32)| MUL| | 【お客様番号】事業者がユーザを特定するためのID|
| customerIdInGroup| | YES| varchar(32)| | | 【事業者お客様番号】各事業者の内部仕様のお客様番号、未使用の場合はcustomerIdを同じ値|
| houseType| | YES| varchar(32)| MUL| | siteテーブル attribute|
| householdSize| | YES| int(2)| MUL| | siteテーブル attribute|
| area| | YES| int(11)| MUL| | siteテーブル attribute|
| addressPref| | YES| varchar(32)| MUL| | siteテーブル attribute|
| addressCity| | YES| varchar(32)| | | siteテーブル attribute|
| zipcode| | YES| varchar(10)| MUL| | siteテーブル attribute|
| latitude| | YES| decimal(10,7)| | | siteテーブル latitude|
| longitude| | YES| decimal(10,7)| | | siteテーブル longitude|
| usedServicesCode| 1| YES| bigint(20)| MUL| | 利用しているサービス定義、bit単位|
| subscribeMail| 1| YES| tinyint(1)| | | recieve email(userId)|
| subscribeMessage| 1| YES| tinyint(1)| | | read message|
| subscribeAppPush| 1| YES| tinyint(1)| | | recieve Applicaition push|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| idx_site_for_search_houseType| houseType| | |
| idx_site_for_search_usedServicesCode| usedServicesCode| | |
| idx_site_for_search_userId| userId| | |
| idx_site_for_search_zipcode| zipcode| | |
| idx_site_for_search_addressPref_addressCity| addressPref,addressCity| | |
| idx_user_initial_customerId| customerId| | |
| idx_site_for_search_area| area| | |
| PRIMARY| siteId| UNIQUE| |
| IDX_site_for_search_groupId_customerIdInGroup| groupId,customerIdInGroup| | |
| idx_site_for_search_householdSize| householdSize| | |

## site_share（site share satus）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| siteId| | NO| varchar(32)| PRI| | |
| userId| | NO| varchar(64)| PRI| | invited userId, Cognito uuid|
| type| owner| NO| varchar(16)| MUL| | e.g. owner | admin | member|
| siteName| | YES| varchar(64)| | | |
| confirm| 0| YES| int(2)| | | eg. 0:wait confirm, 1: confirmed, -1:refused|
| subscribeAppPush| 1| YES| tinyint(1)| MUL| | recieve Applicaition push|
| subscribeMail| 1| YES| tinyint(1)| MUL| | recieve email(userId)|
| subscribeMessage| 1| YES| tinyint(1)| MUL| | read message|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_site_share_subscribeMessage| subscribeMessage| | |
| IDX_site_share_type| type| | |
| IDX_site_share_userId| userId| | |
| PRIMARY| siteId,userId| UNIQUE| |
| IDX_site_share_subscribeAppPush| subscribeAppPush| | |
| IDX_site_share_subscribeMail| subscribeMail| | |

## tepcoep_device（(TEPCOEP)警報器情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| varchar(64)| PRI| | 【警報器ID】警報器製品番号(S/N)|
| tel| | NO| varchar(32)| MUL| | 【警報器電話番号】|
| imei| | NO| varchar(32)| | | 【警報器IMEI】|
| iccid| | NO| varchar(32)| | | 【警報器ICCID】|
| sysFwVersion| | NO| varchar(32)| | | 【F/Wバージョン】システム|
| voiceFwVersion| | NO| varchar(32)| | | 【F/Wバージョン】音声|
| addressId| | YES| varchar(32)| | | 【住所ID】警報器|
| lastAreaTeidenAt| | YES| datetime| | | 【最新地域停電発生日時】|
| lastNetwork| 0| NO| char(1)| | | 【最新情報ID】通信状態|
| lastStatus| 0| NO| char(1)| | | 【最新情報ID】警報機状態|
| lastGas| 0| NO| char(1)| | | 【最新情報ID】ガス警報|
| lastCo| 0| NO| char(1)| | | 【最新情報ID】CO警報|
| lastFire| 0| NO| char(1)| | | 【最新情報ID】火災警報|
| lastTeiden| 0| NO| char(1)| | | 【最新情報ID】ローカル停電|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_user_info_tel| tel| | |
| PRIMARY| id| UNIQUE| |

## tepcoep_user（(TEPCOEP)ユーザ情報）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| varchar(64)| PRI| | 【ユーザID】Cognito uuid|
| tel| | YES| varchar(32)| MUL| | 【ユーザ電話番号】|
| deviceId| | YES| varchar(32)| MUL| | 【警報器ID】警報器製品番号(S/N)|
| homeAddressId| | NO| varchar(32)| | | 【住所ID】自宅|
| locAddressId| | YES| varchar(32)| | | 【住所ID】現在地|
| termsVersion| | NO| varchar(32)| | | 【利用規約バージョン】|
| termsAgreedAt| | NO| datetime| | | 【利用規約同意日時】|
| mobileDeviceId| | NO| varchar(36)| | | 【端末ID】ユーザー端末(スマホ、タブレット)のID|
| mobileDevice| | NO| json| | | 【端末情報】ユーザー端末(スマホ、タブレット)|
| notiSetting| | NO| json| | | 【通知設定】ユーザー端末(スマホ、タブレット)|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| id| UNIQUE| |
| IDX_user_info_deviceId| deviceId| | |
| IDX_user_info_tel| tel| | |

## timeline（timeline）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| 【タイムラインID】自動連番|
| siteId| | YES| varchar(32)| | | |
| userId| | NO| varchar(64)| MUL| | invited userId, Cognito uuid|
| messageId| | NO| bigint(20) unsigned| MUL| | 【メッセージテンプレートID】messageテーブルと紐づく|
| parameters| | YES| json| | | |
| displayedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |
| readAt| | YES| datetime| | | 【メッセージ既読日時】メッセージ取得(初回)日時|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_timeline_messageId| messageId| | |
| IDX_timeline_userId| userId,displayedAt| | |
| PRIMARY| id| UNIQUE| |

## timeline_feedback（各ユーザーからのフィードバックを保存する）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| timelineId| | NO| bigint(20) unsigned| PRI| | 【タイムラインID】timelineテーブルと紐づく|
| messageId| | NO| bigint(20) unsigned| MUL| | 【メッセージID】messageテーブルと紐づく|
| linkClicked| | YES| tinyint(1)| | | |
| rating| | YES| tinyint(1)| | | 【メッセージフィードバック】星の数（1〜5）|
| type1| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer1| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type2| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer2| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type3| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer3| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type4| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer4| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type5| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer5| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type6| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer6| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type7| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer7| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type8| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer8| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type9| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer9| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| type10| | YES| varchar(10)| | | 【アンケート回答タイプ】’1’：テキスト/’2’：単一選択 / ’3’：複数選択|
| answer10| | YES| varchar(1024)| | | 【アンケート回答内容】’0’：未選択、’1’：選択 or テキスト|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_timeline_feedback_messageId| messageId| | |
| PRIMARY| timelineId| UNIQUE| |

## user_initial（事業者のユーザの初期情報定義）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| id| | NO| bigint(20) unsigned| PRI| auto_increment| |
| groupId| | NO| varchar(32)| MUL| | 【事業者ID】ユーザが所属する事業者ID|
| edition| | NO| varchar(32)| | | 【版情報】ID発行単位未入力の場合はAPIからYYYYMMDDで作成する|
| userIdInGroup| | YES| varchar(32)| | | 各事業者の内部仕様のUserId|
| password| | YES| varchar(32)| | | 【初期ログインパスワード】事業者ユーザに渡す初期ログイン情報：パスワード|
| customerId| | NO| varchar(32)| MUL| | 【お客様番号】事業者がユーザを特定するためのID|
| customerIdInGroup| | YES| varchar(32)| | | 各事業者の内部仕様のお客様番号|
| uniqueControl| | YES| varchar(32)| UNI| | 【groupId+customerIdInGroup】事業者とその内部のお客様番号の組み合わせでテーブル内でユニークにするためのID|
| start| | YES| datetime| | | 【有効期限の開始日時】Nullの場合は制限なし|
| end| | YES| datetime| | | 【有効期限の終了日時】Nullの場合は制限なし|
| initialServicesCode| | YES| bigint(20)| | | 【利用可能サービスコード】初期導線で利用するサービス定義、bit単位|
| feature| | YES| json| | | 【ユーザが利用可能機能詳細】定義がない場合はgroupの設定を優先|
| service| | YES| json| | | 【利用するサービス】現在未使用|
| option| | YES| json| | | 【オプション】初期導線で表示す情報などを定義|
| memo| | YES| varchar(256)| | | 【メモ】メモ欄|
| userId| | YES| varchar(64)| | | 【CONNECTユーザID】システムのユーザ内部キー|
| activatedAt| | YES| datetime| | | 【CONNECTユーザ登録日時】|
| searchExpiredAt| | YES| datetime| | | 【検索サービス終了日時】エンタープライズ検索サービスの利用完了日時。この日時を基準で検索DBから該当サイトを削除する|
| createdAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED| 【作成日時】DB自動|
| deletedAt| | YES| datetime| MUL| | 【削除日時】NULL：利用、NULL以外：削除|
| updatedAt| CURRENT_TIMESTAMP| YES| datetime| | DEFAULT_GENERATED on update CURRENT_TIMESTAMP| 【更新日時】DB自動|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_user_initial_groupId_customerIdInGroup| groupId,customerIdInGroup| | |
| IDX_user_initial_groupId_edition| groupId,edition| | |
| IDX_user_initial_groupId_userIdInGroup| groupId,userIdInGroup| | |
| PRIMARY| id| UNIQUE| |
| U_IDX_user_initial_uniqueControl| uniqueControl| UNIQUE| |
| idx_user_initial_customerId| customerId| | |
| idx_user_initial_deletedAt| deletedAt| | |

## zipcode（having usable zipcode table name）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| tableName| | NO| char(9)| PRI| | |
| status| 0| NO| int(2)| | | 0:inactive, 1:active|

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| PRIMARY| tableName| UNIQUE| |

## zipcode_1（zipcode_1）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| zipcode| | YES| char(7)| MUL| | |
| prefKana| | YES| varchar(255)| | | |
| cityKana| | YES| varchar(255)| | | |
| streetKana| | YES| varchar(255)| | | |
| pref| | YES| varchar(255)| | | |
| city| | YES| varchar(255)| | | |
| street| | YES| varchar(255)| | | |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_zipcode_1_zipcode| zipcode| | |

## zipcode_2（zipcode_2）
### テーブル定義
| 列名 | デフォルト | NULL | 型 | キー | その他 | コメント 
|---|---|---|---|---|---|---|
| zipcode| | YES| char(7)| MUL| | |
| prefKana| | YES| varchar(255)| | | |
| cityKana| | YES| varchar(255)| | | |
| streetKana| | YES| varchar(255)| | | |
| pref| | YES| varchar(255)| | | |
| city| | YES| varchar(255)| | | |
| street| | YES| varchar(255)| | | |

### INDEX情報
| INDEX名 | INDEX列 | UNIQUE |コメント | 
|---|---|---|---|
| IDX_zipcode_2_zipcode| zipcode| | |