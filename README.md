
# FolioCraft（自動フォトアルバムメーカー）プライバシーポリシー / Privacy Policy

制定日・最終更新日 / Effective & Last Updated: 2026年11月23日 (November 23, 2026)

---

## 日本語

### 1. 基本方針
**FolioCraft（自動フォトアルバムメーカー）**（以下「本アプリ」）は、ユーザーのプライバシーを尊重します。
本アプリにおける写真の読み込み、EXIF メタデータの解析、顔検出・美顔補正、アルバムレイアウト生成、および JPEG / PNG / PDF への書き出し処理は、**すべてユーザーの端末ローカル環境内で完結**します。開発者が運営する外部サーバーへ写真データや個人情報を送信・収集・保存することはありません。

### 2. 本アプリが収集しない情報
本アプリは、以下の情報を一切収集・送信・第三者共有しません。

- ユーザーが選択・読み込みした写真画像ファイル本体
- 写真に含まれる EXIF 情報（撮影日時、カメラ機種、GPS 位置情報など）
- 顔検出・自動トリミング・美顔補正の解析データ（本アプリ同梱のローカル AI によりオフライン処理）
- 作成したアルバム内容、ページコメント、`.foliocraft` プロジェクトデータ
- 氏名・メールアドレス等のアカウント情報、アクセス解析、行動トラッキング、広告識別子（広告 ID）

### 3. 端末ローカルに保存されるデータ
本アプリは、動作高速化および設定保持のため、以下のデータをお客様の端末内（アプリデータフォルダまたはお客様が指定した保存先）にのみ保存します。

- 高速表示用サムネイル画像キャッシュおよび表示済み地図タイル画像キャッシュ（`tile-cache-v2`）
- Microsoft Store ライセンス状態のオフライン確認用暗号化キャッシュ（OS の暗号化保護機能を用いた `license-cache.json`）
- お客様が明示的に保存を実行したプロジェクトファイル（`.foliocraft`）および書き出し出力ファイル（JPEG / PNG / PDF）

これらのデータに開発者が外部からアクセスすることはありません。

### 4. 外部サービスとの通信について
本アプリが外部ネットワークと通信するのは、以下の機能を利用する場合のみです。

- **地図タイル画像の取得（GPS 地図機能利用時のみ）**
  写真の GPS 座標に基づくルート地図ページを表示または書き出す際、該当エリアの地図背景タイル画像を取得するために、タイル座標（Z/X/Y）のみを以下の外部地図提供元へ送信します。写真画像本体・撮影日時・個人の特定につながる情報は送信されません。
  - OpenStreetMap（`tile.openstreetmap.org`）
  - Esri / ArcGIS Online（`server.arcgisonline.com`）
  - 国土地理院（`cyberjapandata.gsi.go.jp`）
  ※地図表示を「オフ」にしている場合、地図提供元への通信は一切発生しません。
- **Microsoft Store 決済およびライセンス確認**
  Microsoft Store 版における利用権の取得・復元、および買い切り永続アドオン「FolioCraft Pro」のアプリ内購入処理は、すべて Microsoft 公式ストア基盤（`Windows.Services.Store`）を通じて行われます。クレジットカード番号等の決済情報を開発者が取得・保持することはありません。

### 5. 子どものプライバシー
本アプリは個人情報を収集・送信しない設計であるため、13 歳未満（または各法域で定められた年齢未満）のお子様から意図的に個人情報を収集することはありません。

### 6. 本ポリシーの改定
法令の改正や本アプリの機能変更等に伴い、本プライバシーポリシーの内容を改定することがあります。改定後のポリシーは、本ページへ掲載した時点から効力を生じるものとします。

### 7. お問い合わせ
本プライバシーポリシーや本アプリのデータの取り扱いに関するご質問は、下記窓口までご連絡ください。

- **発行元 / 開発者**：`[AdaKen]`
- **お問い合わせメール**：`[yamatan1217@gmail.com]`

---

## English

### 1. Overview
**FolioCraft** respects your privacy. Photo import, EXIF metadata parsing, face detection and beauty retouching, automatic album layout generation, and high-resolution JPEG / PNG / PDF export all run **100% locally on your device**. The developer does not operate any backend server to receive, collect, store, or process your photos or personal information.

### 2. Information We Do Not Collect
FolioCraft does not collect, transmit, or share any of the following:

- Your photo files or image contents
- EXIF metadata embedded in photos (capture timestamps, camera metadata, GPS coordinates, etc.)
- Face landmark and beauty retouch processing data (processed offline via bundled local AI models)
- Album layouts, page comments, or `.foliocraft` project files
- Account credentials, telemetry, analytics, behavioral tracking, or advertising IDs

### 3. Local Storage on Your Device
To keep performance fast and preserve your work, FolioCraft stores data strictly on your local machine:

- Resized thumbnail caches and cached map tiles (`tile-cache-v2`) inside the local app data directory
- An OS-encrypted offline license cache (`license-cache.json`) for verifying purchased Store entitlements while offline
- `.foliocraft` project files and exported JPEG / PNG / PDF files saved to folders you choose

The developer has no remote access to any of this locally stored data.

### 4. External Network Communications
FolioCraft connects to external services only in the following specific cases:

- **Public Map Tile Fetching (only when GPS map pages are enabled)**
  When rendering or exporting a travel route map, the app fetches standard map tile images for the visible tile coordinates (Z/X/Y) from public map tile providers. Your photo files, raw EXIF files, and personal identifiers are never transmitted.
  - OpenStreetMap (`tile.openstreetmap.org`)
  - Esri / ArcGIS Online (`server.arcgisonline.com`)
  - Geospatial Information Authority of Japan / 国土地理院 (`cyberjapandata.gsi.go.jp`)
  When the map mode is set to Off, no map tile requests are made.
- **Microsoft Store Licensing & In-App Purchases**
  License verification, purchase restoration, and purchasing the one-time "FolioCraft Pro" durable add-on are handled directly by Microsoft through the official `Windows.Services.Store` platform. Payment details such as credit card information are never shared with the developer.

### 5. Children's Privacy
Because FolioCraft does not collect personal information from any user, we do not knowingly collect personal data from children under the age of 13 (or the applicable minimum age in your jurisdiction).

### 6. Changes to This Policy
We may update this Privacy Policy from time to time to reflect app updates or legal requirements. Any updates will be posted on this page with an updated effective date.

### 7. Contact Us
If you have any questions about this Privacy Policy or how FolioCraft handles data, please contact:

- **Publisher / Developer**: `[AdaKen]`
- **Support Email**: `[yamatan1217@gmail.com]`
