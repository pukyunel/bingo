# ビンゴ大会

5×5・1〜100番のビンゴ大会を主催するサイトです。利用する人はURLを開くだけで使えます（ログイン不要）。
カードとゲームの状態は、発行したIDごとに Firebase の Firestore に保存されます。

## 1. Firebase を用意する（管理者が最初に1回だけ）

1. https://console.firebase.google.com を開き、Googleアカウントでログインして「プロジェクトを追加」。Google アナリティクスは不要です。料金プランは無料の Spark のままにします。
2. 左のメニューから Firestore を開き、「データベースを作成」。
   - エディション: Standard
   - データベースID: (default) のまま
   - ロケーション: asia-northeast1（東京）。後から変更できません。
   - モード: 本番環境モード
3. Firestore の「ルール」タブを開き、中身をすべて消して `firestore.rules` の内容を貼り付け、「公開」。
4. 歯車の「プロジェクトの設定」→「マイアプリ」でウェブ（`</>`）を選び、アプリを登録。Firebase Hosting の設定は不要です。
5. 表示された `firebaseConfig` の `apiKey` `authDomain` `projectId` `appId` を `config.js` に貼り付けて保存。

画面の表記は変わることがあります。

## 2. GitHub Pages で公開する

1. GitHub で新しいリポジトリを Public で作成。
2. 「uploading an existing file」から、このフォルダの中身をすべてアップロードして Commit。
   `index.html` がリポジトリの一番上の階層に来るようにします。
3. Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` にして Save。
4. 数分後に表示される `https://ユーザー名.github.io/リポジトリ名/` が公開URLです。

## 3. 動作を確認する

1. 公開URLでIDを発行し、カードを1枚登録する。
2. 「URLをコピー」で得たURLを、スマホなど別の端末で開く。
3. 同じカードが見え、番号を入力すると両方の画面に反映されれば完了です。

| 表示 | 原因 |
|---|---|
| config.jsが未設定のため… | `config.js` の値が空か、アップロードされていない |
| IDを発行できませんでした | ルールが未公開、データベース未作成、値の貼り間違い |

## 知っておくこと

- `config.js` の `apiKey` は、ブラウザに公開される前提の識別子です。アクセスの制限は `firestore.rules` が行います。GitHub から鍵の検出通知が届くことがあります。サービスアカウントの秘密鍵（JSON）は絶対に置かないでください。
- IDを知っている人は、誰でもその内容を見て変更できます。参加者に見せるだけなら、IDやID入りURLを渡さず画面共有にしてください。
- 管理者は Firebase コンソールから全IDのデータを見たり消したりできます。
- 無料枠は1日あたり読み取り5万件、書き込み2万件です（2026年12月時点）。超えるとしばらく保存や読み込みができなくなります。
- `firebase-*.js` は Firebase JavaScript SDK 13.5.1（Apache License 2.0）です。
