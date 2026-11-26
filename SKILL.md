# TimeTree 連携セットアップ（Muse 向けスキル）

この文書は、Muse（AIアシスタント）が読み手となって、TimeTree Sync Action のセットアップをユーザーと一緒に進めるための手順書です。
ユーザーが専門知識を持たなくても完了できるよう、エージェントは「できる操作は自分で実行し、本人の操作が必要な箇所だけを短く案内する」進め方を取ってください。

セットアップする本体は、GitHub リポジトリ **porinpi-JAPAN/timetree-sync-action**（TimeTree の予定を Google カレンダーへ同期する GitHub Actions）です。この文書はその案内役です。

ユーザーは Muse にこう頼むだけで始められます：

> timetree-muse-setup の手順書で、TimeTree の予定を Google カレンダーに同期する設定をして

---

## エージェントの役割分担

| 作業 | 担当 |
| --- | --- |
| リポジトリの Fork | エージェント（ブラウザ操作） |
| Google Cloud プロジェクト作成・Calendar API 有効化 | エージェント（ブラウザ操作）＋本人のログイン |
| サービスアカウント作成・JSON キー発行 | エージェント（ブラウザ操作） |
| 同期先 Google カレンダーの作成・共有・ID 取得 | **エージェント（Google Calendar 連携で自動実行）** |
| GitHub Secrets の登録 | エージェント（ブラウザ操作 or API）＋本人の確認 |
| 定期実行の有効化・初回実行 | エージェント（ブラウザ操作） |
| 同期結果の検証 | エージェント（Google Calendar 連携で確認） |
| 各サービスへのログイン、パスワードやキーの入力 | **本人だけ**（チャットに書かせない） |

## 安全ルール（厳守）

- パスワード、JSON キーの中身、Secret の値を、チャットで送らせたり、会話に表示したりしない。入力は各サービスの画面上で本人に行ってもらう。
- JSON キーはダウンロードされたファイルをそのまま GitHub Secret へ登録する用途にだけ使う。リポジトリへコミットしない。
- 既存のカレンダーを同期先にしない。必ず新規の専用カレンダーを作る（同期は削除も行うため）。
- つまずいたら推測で進めず、画面の状態を確認してから次の一手を案内する。

---

## Step 0. アカウントの準備（持っていない人向け）

GitHub アカウントがなくても、ここから始められる。前提は次の 3 つ。

| アカウント | 状態 |
| --- | --- |
| TimeTree | 連携したい予定が入っているもの（通常は利用中のはず） |
| Google | Google カレンダーと Google Cloud に使う。持っていなければ作成する |
| GitHub | 持っていなければ、この場で作成する（無料） |

- **GitHub の新規登録**：ブラウザで https://github.com/signup を開き、エージェントが入力を案内する。ただし、パスワードを決める入力、メールに届く確認コードの入力、画像認証（CAPTCHA）が出た場合の操作は、必ず本人に行ってもらう。パスワードをチャットで送らせることは絶対にしない。
- **Google アカウントの新規作成**：電話番号による確認を求められる場合がある。その場合は本人の操作が必要になる旨を伝える。
- アカウントが揃ったら Step 1 へ進む。

## Step 1. リポジトリを Fork する

- ブラウザで https://github.com/porinpi-JAPAN/timetree-sync-action を開き、「Fork」→「Create fork」。
- ユーザーが GitHub にログインしていない場合は、ログインだけ本人に依頼する。
- Fork は公開リポジトリとして作成される。ただし、後で登録する Secrets（パスワードやキー）は他の人には見えないので心配いらない、と伝える。

## Step 2. Google Cloud プロジェクトと Calendar API

ブラウザで Google Cloud Console（https://console.cloud.google.com/）を操作する。

1. 新しいプロジェクトを作成（名前は例：`TimeTree Sync Action`）。
2. 「API とサービス → ライブラリ」で **Google Calendar API** を有効化する。

## Step 3. サービスアカウントと JSON キー

1. 「IAM と管理 → サービス アカウント」でサービスアカウントを作成（名前は例：`timetree-sync-action`）。発行されるメールアドレス（`...@....iam.gserviceaccount.com`）を控える。Step 4 の共有で使う。
2. そのサービスアカウントの「キー → 鍵を追加 → 新しい鍵を作成 → JSON」でキーを発行し、JSON ファイルをダウンロードする。
3. ダウンロードした JSON の中身は会話に貼らせない。そのまま Step 6 で Secret に登録する。

## Step 4. 同期先カレンダーの作成と共有（エージェントが自動実行）

Google Calendar 連携（API）が使える場合、ここは画面操作なしで完了できる。

1. 新しいカレンダーを作成する（名前は例：`TimeTree`）。作成 API：`calendars.insert`（summary に名前、timeZone はユーザーの地域）。
2. 作成したカレンダーに、Step 3 のサービスアカウントのメールアドレスを **予定の変更権限（writer）** で共有する。共有 API：`acl.insert`（scope type=user、scope value=サービスアカウントのメール、role=writer）。
3. カレンダー ID（`...@group.calendar.google.com`）を控える。Step 6 の `GOOGLE_CALENDAR_ID` に使う。

> 連携が使えない環境では、README の手順 6〜8 を画面で案内する。

## Step 5. 同期する TimeTree カレンダーを決める

- 同期対象は TimeTree カレンダーの **Alias Code** で指定する。
- コードが分からない場合は、先に Step 6 のうちコード以外を登録し、Step 7 の初回実行ログに表示される「Available TimeTree calendars」の一覧から選んでもらう（この場合、初回実行はコード未設定で失敗するか、一覧表示で止まる想定で進める）。

## Step 6. GitHub Secrets を登録する

Fork したリポジトリの「Settings → Secrets and variables → Actions」に、次の 5 件を登録する。

| Secret | 値の出どころ |
| --- | --- |
| `TIMETREE_EMAIL` | 本人の TimeTree ログイン用メールアドレス |
| `TIMETREE_PASSWORD` | 本人の TimeTree パスワード（画面で本人が入力） |
| `TIMETREE_CALENDAR_CODE` | Step 5 の Alias Code |
| `GOOGLE_SERVICE_ACCOUNT_JSON` | Step 3 でダウンロードした JSON の全文 |
| `GOOGLE_CALENDAR_ID` | Step 4 のカレンダー ID |

- 登録時に GitHub の本人確認（メールで届く確認コード）を求められることがある。コードは短時間で失効するので、届いたらすぐ入力する。
- 値そのものを会話に表示しない。登録できたかどうかだけを確認する。

## Step 7. 定期実行を有効化し、初回実行する

1. `.github/workflows/sync.yml` を GitHub の Web エディタで開き、`schedule:` の 3 行のコメント（`#`）を外す。これで 6 時間ごとに自動同期される。
   ```yaml
   schedule:
     - cron: "15 */6 * * *"
   ```
2. 「Actions」タブ →「TimeTree Sync」→「Run workflow」で初回実行する。
3. 実行が緑（成功）になるまで待つ。失敗したら Step 9 の対処表を見る。

## Step 8. 同期できたか検証する

- Google Calendar 連携で、同期先カレンダーの直近の予定を読み取る。
- 同期された予定には `extendedProperties.private.sync_source = "timetree-sync-action"` の印が付いている。この印のある予定が 1 件以上あれば成功。
- 印のある予定の `updated` の最大値が、最終同期時刻の目安になる（次回以降の鮮度チェックに使える）。
- ユーザーには「TimeTree の予定が Google カレンダーに届いています」と、確認できた予定の例を 1〜2 件添えて報告する。

## Step 9. つまずいたときの対処表

| 症状 | 対処 |
| --- | --- |
| `403 You need to have writer access to this calendar.` | Step 4 の共有ができていない。サービスアカウントのメールに変更権限（writer）で共有し直す |
| TimeTree のログインで失敗する | `TIMETREE_EMAIL` / `TIMETREE_PASSWORD` の登録ミスか、パスワード変更。Secret を登録し直す |
| 予定が 1 件も来ない | `TIMETREE_CALENDAR_CODE` が別のカレンダーを指している可能性。初回実行ログの一覧で選び直す |
| ワークフローが定期実行されない | Step 7 のコメント外しができているか、Fork 先リポジトリで Actions が有効かを確認する |
| 同じ予定が二重にできる | 同期先にメインカレンダーを使っていないか確認する。専用カレンダーに分ける |

---

## セットアップ後にエージェントができること

- 「TimeTree の明日の予定は？」のような質問に、同期先カレンダーを読んで答える。
- 同期の鮮度チェック（印のある予定の `updated` 最大値）で、同期が止まっていないかを見守る。
- 予定の追加・変更は TimeTree 側で行うのが原則（Google 側で同期済み予定を直接編集すると、次の同期で上書き・削除されることがある）。その旨をユーザーに伝える。
