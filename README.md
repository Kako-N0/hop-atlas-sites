# Hop Atlas 公式サイト

iOSアプリ「Hop Atlas - クラフトビール記録」1.0.0の公式・サポート・プライバシーポリシーサイトです。公開先にはアプリ本体と分離した専用リポジトリ `hop-atlas-site` を使います。HTML5とCSSで構成し、ビルド、JavaScript、外部CDNは不要です。

## ファイル構成

| パス | 内容 |
| --- | --- |
| `index.html` | アプリ紹介、主な機能、App Store案内 |
| `support.html` | 基本操作、移行・復旧、FAQ、お問い合わせ |
| `privacy.html` | iOSアプリ向けプライバシーポリシー |
| `credits.html` | 使用技術、参考資料、アプリ内ライセンスへの案内 |
| `404.html` | ページが見つからない場合の案内 |
| `css/style.css` | 共通スタイル、画面幅に応じたレイアウト |
| `assets/icon.png`、`assets/favicon.png` | アプリアイコンから生成したWeb用画像 |
| `assets/screenshots/` | 公開許可済みスクリーンショットの配置先。ファイル追加後にGit管理 |
| `.nojekyll`、`.gitignore` | 静的公開用の設定、ローカル生成物の除外 |

## ローカル表示と編集

`index.html` をブラウザで開くか、このフォルダで `python -m http.server 8000 --bind 127.0.0.1` を実行して `http://127.0.0.1:8000/` を開きます。終了後は Ctrl+C で停止します。HTMLをUTF-8で直接編集します。ナビゲーションやフッターの編集時は5ページに反映してください。

配色はアプリの深緑（#344D3D）、生成り（#F6F2E8）、セージ（#E7ECDD）を基調に、琥珀系の色を補足に使用しています。本文は端末標準フォント、見出しは明朝系を含む書体を指定しています。

- **問い合わせ先**　`support.html` の `contact-address` を表示アドレスと `mailto:` の宛先をそろえます。件名「Hop Atlasに関するお問い合わせ」はURLエンコードして指定しています。公開前に実際に送受信を確認します。ポリシーとFAQはこの欄へリンクします。
- **著作権表示**　著作権者名を確認後、全ページのフッターで更新します。
- **App Store**　`index.html` の `store-status` を正式な製品ページへのリンクに差し替えます。バッジを使う場合はApple公式素材と表示条件に従います。
- **スクリーンショット**　実機またはシミュレータで架空の記録や公開許可済みデータを表示して撮影します。Web用の目安は縦長・横幅1,200px程度で、必要に応じて圧縮してください。ヒーロー用は `hero.png`、機能用は `record.png`、`collection.png`、`taste.png`、`calendar.png`、`shops.png`、`analytics.png`、`backup.png`、`csv.png` を `assets/screenshots/` に置きます。対応するコメント位置に実寸の `width`・`height` と内容を説明する `alt` がある `img` を追加してください。ヒーロー以外は必要に応じて遅延読み込みを指定します。通知、個人データ、EXIF・位置情報、素材の配布条件を確認します。
- **ポリシー**　`privacy.html` の制定日・最終更新日を実際の日付に差し替えます。問い合わせ情報の保持期間・削除手順を確定して第11条に反映します。正式ホストとURLの確認後、必要に応じてcanonicalやOGP URL、OGP画像を追加できます。

## アプリ内ポリシーとの差異

| 項目 | アプリ内の現行文面 | Web版での反映 |
| --- | --- | --- |
| 対象・保存方式 | スマートフォン版とアプリのWeb版を併記 | iOS版を対象とし、AsyncStorage、写真領域、一時ファイル、OSバックアップを説明 |
| 書き出し・復元 | JSON・ZIP・CSVと外部保存を説明 | 独自暗号化の有無、復元による置き換え、JSON復元後の写真参照解除を明記 |
| 破損・中断時の復旧 | 通常の取り消し用退避を中心に説明 | 破損生データの保全と書き出し、ジャーナル、ZIP復元候補の後処理を追記 |
| 削除・保持 | 記録・写真・取り消し用データを説明 | 破損データの保持、OS・外部コピーの管理、問い合わせ情報の削除窓口を説明 |
| 外部通信・窓口 | 一般的な検索・画像通信と開発者名の案内 | Google検索・マップ、AppleのOS・配布基盤、サポートページの窓口を明記 |

提出前に、アプリ内ポリシーにも復旧・暗号化・保持・問い合わせの説明を反映し、設定のプライバシー画面から正式Web版へ移動できるリンクを追加する案です。これらのアプリ内変更を配布版に含めるには、更新したソースから配布用バイナリを再ビルドしてください。問い合わせ運用が決まったら両方の文面を照合し、将来は保存・復旧・通信・SDKの変更時にも同様に更新します。

## GitHub Pagesへの公開手順

1. GitHubで公開専用のPublicリポジトリ `hop-atlas-site` を作成します。
2. このサイトのファイルのみをGitで管理します。追加対象のファイルと差分を確認し、公開用画像の中身とメタデータを確認します。
3. 公開用リポジトリをリモートに設定し、サイトのコミットを `main` にpushします。
4. リポジトリの **Settings → Pages → Build and deployment** で **Deploy from a branch**、`main`、`/ (root)` を選択して保存します。
5. Pagesが表示する公開URLを確認します。GitHubからログアウトしたブラウザまたはプライベートウィンドウで、3ページをHTTPSで直接開きます。CSS・画像、相互リンク、問い合わせリンク、スマートフォン表示、404のホームリンクも確認します。リポジトリ名やURL構成を変更した場合は `404.html` の `base` を公開ルートに合わせます。
6. App Store Connectで、日本語ローカライズのiOSバージョン情報にマーケティングURLとサポートURL、App PrivacyにプライバシーポリシーURLを登録します。

| 登録項目 | 設定例（未公開） |
| --- | --- |
| マーケティングURL | `https://USERNAME.github.io/hop-atlas-site/` |
| サポートURL | `https://USERNAME.github.io/hop-atlas-site/support.html` |
| プライバシーポリシーURL | `https://USERNAME.github.io/hop-atlas-site/privacy.html` |

## 公開前の確認

- [ ] 設定した問い合わせ先の送受信、問い合わせ情報の保持・削除方針、著作権者名、ポリシー制定日・更新日を確定。
- [ ] 正式なApp Store URLが確定後に案内を更新。公開できる実画面を用意する場合は素材を追加。
- [ ] 公開ファイル、Gitの差分、アイコン・スクリーンショットの権利を確認。アプリコード、認証情報、個人の記録・写真・バックアップは対象外。
- [ ] アプリ内ポリシーとの差分を解消し、最終署名版の通信・SDKとApp Privacyの回答を照合。Appleの収集の定義は、端末外に送信され、リアルタイムの処理に必要な期間を超えて開発者や第三者パートナーがアクセスできる場合を指します。
- [ ] アプリ配布前に `standard-navigation@0.0.5` のライセンス原文と著作権表示、実際の配布物に含まれる依存関係・表示を確認。Webのクレジット掲載とアプリへのライセンス同梱は別途確認。
- [ ] GitHub Pages公開後に、確定URLのHTTPS・未ログインアクセスと3ページの動作を確認してからApp Store Connectに登録。

Appleは連絡先へ到達できるサポートURLと、メタデータおよびアプリ内からアクセスできるプライバシーポリシーを求めています。マーケティングURLはアプリを紹介するページです。画像のWeb用サイズ、配色、スクリーンショットの配置はこのサイトの設計上の目安です。

## 公式資料

- [GitHub Pages](https://docs.github.com/en/pages)
- [Apple App Reviewガイドライン §5.1](https://developer.apple.com/app-store/review/guidelines/#privacy)
- [Apple App Privacy Details](https://developer.apple.com/app-store/app-privacy-details/)
- [App Store Connectのバージョン情報](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information)
- [Appleマーケティング素材の利用ガイドライン](https://developer.apple.com/app-store/marketing/guidelines/)

## 検証結果

- ローカルHTTPで `/hop-atlas-site/`、5ページ、CSS、画像、内部アンカーを検証。存在しない入れ子URLは404を返し、公開ルートを基準にナビゲーションと画像を解決します。
- ヘッドレスChromeで幅1440・390・320pxの全5ページを確認。横方向のはみ出し、画像の読み込み、UTF-8、見出し、CSSの読み込みを検証。FAQはSpaceキーで開閉し、ページ表示で外部リクエストを検出しませんでした。
- Web用PNGは512×512と64×64で再生成し、画像のプロパティにEXIF位置情報が含まれていないことを確認。公開用スクリーンショットは未提供です。
- GitHub Pagesの実URL、問い合わせメール、App Storeリンク、iPhone実機での表示、署名済みアプリの通信は未検証です。

