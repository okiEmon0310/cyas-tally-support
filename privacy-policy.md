---
title: CYAS Tally 개인정보 처리방침
permalink: /privacy-policy.html
---

# CYAS Tally 개인정보 처리방침

시행일 2026-11-29  
앱 운영자 Ahn.CYAS  
개인정보 문의 [bogey-locks-2m@icloud.com](mailto:bogey-locks-2m@icloud.com)

이 방침은 iPhone, iPad, Android용 CYAS Tally에 적용됩니다. 기기 가계부와 통장은 가입 없이 사용할 수 있습니다. 로그인하면 개인 가계부를 동기화하고 가족 가계부를 공유할 수 있습니다.

## 기기에 저장하는 정보

기기 가계부에 입력한 거래, 선택한 거래 장소, 저장한 월별 조회와 반복·할부 설정은 기기에 저장됩니다. **이 기기**를 저장 위치로 선택한 통장의 이름, 기초 잔액, 입출금과 메모, 반복 입출금 설정도 기기에 저장됩니다. 언어, 테마, 시작 조회 기간, 금액 표기와 내역 숨김 여부, 기준 통화와 환율 설정은 기기에 보관합니다. 기기 가계부 기록은 로그인 뒤에도 기기에 남습니다. 절약 비교에 입력한 국가와 성인·아동 수는 기기에 저장되며 분석은 공개 통계와 앱의 거래 기록을 사용합니다.

사용자가 파일 백업을 실행하면 기기 가계부와 통장 기록, 반복 설정, 저장한 월별 조회와 가구 설정을 암호화되지 않은 파일로 만들고 선택한 위치에 저장합니다. 클라우드 가계부와 공유 통장은 로그인 후 동기화됩니다. 사용자가 파일 저장 서비스를 선택하면 해당 서비스의 설정과 처리방침이 적용됩니다.

## 계정, 동기화 및 가족 공유

- Google 또는 Apple 로그인 시 Firebase Authentication이 계정 식별자, 로그인 제공업체와 로그인 과정에서 제공되는 이메일·표시 이름을 처리합니다. 계정에 Apple 로그인을 연결하려면 앱에서 동의합니다.
- Google 로그인 시 Google은 사용자의 로그인 승인 기록을 관리하기 위해 식별자를 처리하고, 부정 이용을 방지하기 위해 IP 주소에서 대략적인 위치를 추정할 수 있습니다. Firebase는 서비스 진단을 위해 앱과 SDK 정보를 처리할 수 있으며, 계정 삭제 함수를 호출할 때 함수 이름과 요청의 IP 주소를 처리합니다. [Google 로그인 데이터 안내](https://developers.google.com/identity/sign-in/ios/app-privacy), [Firebase 데이터 안내](https://firebase.google.com/docs/ios/app-store-data-collection)
- 로그인한 뒤 선택한 클라우드 가계부에는 거래의 상세 내역, 날짜와 시간, 카테고리, 금액, 통화와 사용자가 저장한 장소·좌표, 작성자 식별자와 표시 이름, 저장한 월별 조회, 반복·할부 설정이 도쿄 리전의 Firebase Cloud Firestore에 저장됩니다. 클라우드 가계부에 접속하는 기기 간에 이 데이터를 동기화합니다.
- 가족 가계부와 공유 통장에 사용할 작성자 프로필을 설정하면 표시 이름, 아이콘과 색상을 해당 가계부에 계정 식별자와 함께 저장하고 참여자에게 표시합니다. 개인 통장을 공유하도록 선택하면 잔액과 입출금, 반복 규칙의 사본을 선택한 가족 가계부에 저장합니다.
- 가족 가계부는 초대 코드를 통해 참여한 구성원이 거래와 저장 조회를 함께 볼 수 있습니다. 반복 거래 설정은 작성자 계정에서 관리하며 생성된 거래는 가족 가계부 참여자에게 표시됩니다. 가족 가계부 소유자에게는 소유권 이전 대상을 고를 때 기존 참여자의 표시 이름을 보여줍니다.
- 가족 가계부를 저장 위치로 선택한 통장은 통장 이름, 통화, 기초 잔액과 수동 입출금의 유형·금액·날짜·메모·작성자 계정 식별자·표시 이름을 같은 Firestore에 저장합니다. 반복 입출금 설정도 같은 Firestore에 저장되며 작성한 계정이 관리합니다. 해당 가계부 참여자는 내역을 조회·추가·편집할 수 있으며, 각 내역에는 작성자의 표시 이름 또는 식별용 코드가 표시됩니다. 잔액 그래프와 통장 검색은 앱에서 해당 내역을 사용해 계산합니다.

## 카메라, 사진 및 위치

- 영수증 자동 입력을 이용할 때 카메라로 촬영하거나 사진 보관함에서 이미지를 선택할 수 있습니다. 영수증 이미지의 문자 인식은 Google ML Kit로 기기 안에서 이루어집니다. 영수증 이미지와 인식된 전체 텍스트는 Google 서버로 전송되지 않으며 가계부 데이터베이스에도 저장되지 않습니다. 사용자가 확인하고 저장한 거래 입력값은 가계부에 남습니다. Google ML Kit는 기기·앱 정보와 설치 식별자, 성능·사용 지표를 Google에 전송할 수 있습니다. [Google ML Kit 개인정보 안내](https://developers.google.com/ml-kit/terms)
- 현재 위치 기능을 선택하면 앱 사용 중에 기기 위치를 확인합니다. 현재 위치는 거래 장소로 선택해 저장한 경우에 거래 내역에 포함됩니다. 주소 검색과 좌표 변환은 iOS의 위치 서비스를 이용합니다. 카메라, 사진, 위치 권한은 iOS 설정에서 변경할 수 있습니다.

## 인터넷 연결을 사용하는 기능

- 지도를 표시할 때 OpenStreetMap 서버에 표시 영역의 지도 타일을 요청합니다. 이 요청을 처리하는 서버는 접속 IP 주소와 요청 정보를 받을 수 있습니다. [OpenStreetMap Foundation 개인정보 처리방침](https://osmfoundation.org/wiki/Privacy_Policy)
- 자동 환율을 조회할 때 Frankfurter에 조회 날짜와 기준·대상 통화를 보냅니다. 거래 금액, 상세 내역과 영수증 이미지는 환율 요청에 포함되지 않습니다.

## 기록 삭제와 문의

앱에서 거래, 저장한 월별 조회, 반복 거래 설정과 통장 기록을 삭제할 수 있습니다. **설정 → 계정 → 계정 삭제**에서 로그인 정보, 개인 클라우드 가계부와 가족 가계부에 작성한 기록을 삭제할 수 있습니다. 다른 참여자가 있는 가족 가계부를 소유한 경우 전체 삭제 또는 기존 참여자에게 소유권 이전을 선택합니다. 이전 시 본인이 작성한 기록을 삭제하고 다른 참여자의 기록은 보존합니다. 탈퇴하는 가족 가계부의 작성자 프로필도 삭제합니다. 연결한 Apple 로그인 토큰은 삭제 과정에서 취소합니다.

기기에 저장된 가계부, 통장과 설정을 모두 지우려면 iOS에서 앱 삭제를 선택합니다. 기기 백업과 직접 저장한 파일 사본은 사용자가 각 저장 위치에서 관리할 수 있습니다.

개인정보 처리 또는 권한 사용에 관한 문의와 요청은 위의 지원 이메일 주소로 보낼 수 있습니다. 문의자가 제공한 이메일 주소와 문의 내용은 답변과 문제 해결에 사용합니다. 처리방침이 바뀌면 이 페이지에 새 내용과 시행일을 게시합니다.

---

# CYAS Tallyのプライバシーポリシー

適用開始日 2026-11-29  
アプリ運営者 Ahn.CYAS  
個人情報に関する窓口 [bogey-locks-2m@icloud.com](mailto:bogey-locks-2m@icloud.com)

本ポリシーは iPhone、iPad、Android 用の CYAS Tally に適用されます。端末用家計簿と口座は登録せずに利用できます。ログインすると個人家計簿の同期と家族家計簿の共有を利用できます。

## 端末に保存する情報

端末用家計簿に入力した取引、選択した場所、保存した月間表示、繰り返し取引・分割払いの設定は端末に保存されます。保存先として **この端末** を選択した口座の名前、開始残高、入出金とメモ、繰り返し入出金の設定も端末に保存されます。言語、テーマ、起動時の表示期間、金額の表記、履歴の表示・非表示、基準通貨、為替レートの設定も端末に保存されます。端末用家計簿の記録はログイン後も端末に残ります。支出比較に入力した国、大人と子どもの人数は端末に保存されます。分析には公的統計とアプリ内の取引記録を使用します。

ファイルでのバックアップを実行すると、端末の家計簿、口座、繰り返し設定、保存した月間表示、世帯設定を暗号化されていないファイルとして選択した場所に保存します。クラウド家計簿と共有口座はログイン後に同期されます。ファイル保存サービスを選択した場合は、そのサービスの設定とポリシーが適用されます。

## アカウント・同期・家族共有

- Google または Apple でログインすると、Firebase Authentication がアカウント識別子、ログイン提供元、およびログイン時に提供されるメールアドレスや表示名を処理します。既存のアカウントに Apple ログインを連携するには、アプリ内で同意が必要です。
- Google ログインでは、Google がログインの許可を記録するためにユーザー識別子を処理し、不正利用防止のために IP アドレスからおおよその位置を推定する場合があります。Firebase はサービス診断のためにアプリと SDK の情報を処理する場合があり、アカウント削除の関数を呼び出す際は関数名とリクエスト元の IP アドレスを処理します。 [Google ログインのデータ開示](https://developers.google.com/identity/sign-in/ios/app-privacy)、[Firebase のデータ開示](https://firebase.google.com/docs/ios/app-store-data-collection)
- ログイン後に選択したクラウド家計簿の取引の詳細、日時、カテゴリ、金額、通貨、保存した場所と座標、記入者の識別子と表示名、保存した月間表示、繰り返し取引・分割払いの設定は、東京リージョンの Firebase Cloud Firestore に保存されます。クラウド家計簿にアクセスする端末間でこれらのデータを同期します。
- 共有の記入者プロフィールを設定すると、表示名、アイコン、色をアカウント識別子とともに該当の家族家計簿に保存し、メンバーに表示します。個人口座を共有する操作を選んだ場合、残高、入出金、繰り返し設定のコピーを選んだ家族家計簿に保存します。
- 招待コードで家族家計簿に参加したメンバーは、取引と保存した月間表示を閲覧できます。繰り返し取引の設定は作成したアカウントで管理し、生成された取引は参加者に表示されます。所有権の移行先を選ぶとき、所有者には既存メンバーの表示名が表示されます。
- 家族家計簿を保存先に選んだ口座では、口座名、通貨、開始残高と、手入力した入出金の種類・金額・日付・メモ・記入者のアカウント識別子・表示名を同じ Firestore に保存します。繰り返し入出金の設定も同じ Firestore に保存され、作成したアカウントで管理します。家計簿の参加者は履歴を閲覧・追加・編集でき、履歴には記入者の表示名または識別用コードが表示されます。残高グラフと履歴検索はアプリ内で履歴データを使って処理します。

## カメラ・写真・位置情報

- レシートの自動入力では、カメラで撮影するか、写真ライブラリから画像を選択できます。Google ML Kit による文字認識は端末上で行われます。レシートの画像と認識した全文は Google のサーバーに送信されず、家計簿データベースにも保存されません。確認して保存した取引の入力項目は家計簿に残ります。Google ML Kit は、端末やアプリの情報、インストール識別子、性能・利用状況の指標を Google に送信することがあります。 [Google ML Kit のプライバシー情報](https://developers.google.com/ml-kit/terms)
- 現在地の機能を選択した場合、アプリの使用中に端末の位置を取得します。現在地を取引場所として選択し、保存した場合は、取引記録に含まれます。住所検索と座標変換には iOS の位置情報サービスを利用します。カメラ・写真・位置情報の権限は iOS の設定から変更できます。

## インターネット接続を使用する機能

- 地図の表示では、表示範囲の地図タイルを OpenStreetMap のサーバーにリクエストします。サーバーはリクエストを処理する際に、接続元の IP アドレスとリクエスト情報を受け取ることがあります。 [OpenStreetMap Foundation のプライバシーポリシー](https://osmfoundation.org/wiki/Privacy_Policy)
- 自動で為替レートを取得する際は、照会する日付と基準通貨・対象通貨を Frankfurter に送信します。取引金額、取引の詳細、レシート画像は為替レートのリクエストに含まれません。

## 記録の削除とお問い合わせ

アプリから取引、保存した月間表示、繰り返し取引・分割払いの設定、口座の記録を削除できます。**設定 → アカウント → アカウントを削除**からログイン情報、個人のクラウド家計簿、家族家計簿で自分が作成した記録を削除できます。ほかの参加者がいる家族家計簿を所有している場合、全体を削除するか、既存の参加者に所有権を移行するかを選べます。所有権を移行すると、自分が作成した記録は削除され、ほかの参加者の記録は残ります。参加を終了する家族家計簿の記入者プロフィールも削除します。連携している Apple ログインのトークンは削除時に取り消します。

端末に保存された家計簿、口座、アプリ設定をすべて削除するには、iOS でアプリの削除を選択してください。端末のバックアップと保存したファイルのコピーは、それぞれの保存場所で管理できます。

個人情報の取り扱いや権限の利用に関するお問い合わせ・ご要望は、上記のサポートメールアドレスまでお送りください。お問い合わせ時に提供されたメールアドレスと内容は、回答と問題の解決に使用します。本ポリシーを変更する場合は、このページに更新内容と適用開始日を掲載します。

---

# CYAS Tally Privacy Policy

Effective November 29, 2026  
App operator Ahn.CYAS  
Privacy contact [bogey-locks-2m@icloud.com](mailto:bogey-locks-2m@icloud.com)

This policy applies to CYAS Tally for iPhone, iPad, and Android. You can use the on-device ledger and accounts without signing in. Sign-in enables personal ledger sync and family sharing.

## On-device storage

The on-device ledger stores transactions, selected transaction locations, saved monthly views, and recurring and installment settings. Bank accounts created under **This Device** store their names, opening balances, deposits and withdrawals, notes, and recurring bank settings on the device. Language, appearance, initial period, amount format, history visibility, currency, and exchange-rate settings also stay on the device. The country and adult and child counts entered for spending comparisons stay on the device. The analysis uses public statistics and the transaction records in the app.

If you create a file backup, the app saves an unencrypted copy of your device ledger and account records, recurring settings, saved monthly views, and household settings to the destination you choose. Cloud ledgers and shared accounts sync after sign-in. If you choose a file storage provider, that provider's settings and privacy policy apply.

## Sign-in, sync, and family sharing

- Firebase Authentication processes your account identifier, sign-in provider, and any email address or display name supplied by Google or Apple during sign-in. Linking Apple sign-in to an existing account requires your consent in the app.
- Google Sign-In processes a user identifier to record sign-in permissions and may use your IP address to estimate your general location for fraud prevention. Firebase may process app and SDK information for service diagnostics. When the app calls the account deletion function, Firebase processes the function name and the request's IP address. [Google Sign-In data disclosure](https://developers.google.com/identity/sign-in/ios/app-privacy), [Firebase data disclosure](https://firebase.google.com/docs/ios/app-store-data-collection)
- The selected cloud ledger stores transaction details, dates and times, categories, amounts, currencies, saved places and coordinates, author identifiers and display names, saved monthly views, and recurring and installment settings in Firebase Cloud Firestore in the Tokyo region. This lets the app sync the ledger across devices.
- When you set a shared author profile, the app saves your display name, selected icon, and color with your account identifier in the corresponding family ledger and shows them to its members. When you choose to share an existing device account, the app copies its balance, entries, and recurring rules into the selected family ledger.
- Family ledger members join through an invite code. They can view transactions and saved monthly views. A member manages their own recurring settings, and resulting transactions are visible to the family ledger. Owners can see members' display names when assigning a new owner.
- An account created in a family ledger stores its name, currency, opening balance, and manually entered deposits and withdrawals in the same Firestore database. Entries contain a type, amount, date, note, author account identifier, and display name. Recurring bank settings are stored in the same database and managed by the account that created them. Members of the selected ledger can view, add, and edit entries. Entries show the author's display name or an identifying code. The app uses the entries to calculate balances and search the account history.

## Camera, photos, and location

Receipt scanning can use photos from the camera or photo library. Google ML Kit recognizes text on the device. The app does not send receipt images or the entire recognized text to Google or store them in the ledger database. Transaction fields you review and save are stored with the transaction. ML Kit may send app and device information, installation identifiers, and performance or usage data to Google. [Google ML Kit terms and privacy](https://developers.google.com/ml-kit/terms)

When you use the current-location feature, the app accesses the device location while in use. If you choose and save that location for a transaction, it becomes part of the transaction record. Address search and coordinate conversion use iOS location services. You can change camera, photo, and location permissions in iOS Settings.

## Internet services

- The map requests tiles for the displayed area from OpenStreetMap. The tile server may receive the request details and your IP address. [OpenStreetMap Foundation Privacy Policy](https://osmfoundation.org/wiki/Privacy_Policy)
- Automatic exchange rates send the requested date and currency pair to Frankfurter. The exchange-rate request excludes transaction amounts, transaction details, and receipt images.

## Deletion and contact

You can delete transactions, saved monthly views, recurring settings, and account entries within the app. **Settings → Account → Delete Account** deletes your sign-in information, personal cloud ledger, and entries you authored in family ledgers you leave. If you own a family ledger with other members, you can delete it or transfer ownership to a current member. Transferring a ledger retains the other members' entries. Account deletion also removes your author profile from the family ledgers you leave. Linked Apple sign-in tokens are revoked during account deletion.

To erase your on-device ledger, accounts, and settings, delete the app using iOS. Manage device backups and any files you exported through their respective storage locations.

Send privacy questions and requests to the contact above. We use the email address and content you provide to respond and resolve your request. We post updates to this page with the effective date.
