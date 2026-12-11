# 現在地

最終更新: 2026-12-11
フェーズ: 実装の準備(ローカル環境ができた。ログインの単位1の骨組みをマージした)

## 決定済み

[`decisions/README.md`](decisions/README.md) の一覧を参照。要点は次のとおり。

- メモはサーバー上に保存する([0001](decisions/0001-memo-stored-on-server.md))
- 将来Androidにも展開する([0002](decisions/0002-android-in-future.md))
- クライアントは、クロスプラットフォームのアプリとWebを前提にする。FWは後で選ぶ([0019](decisions/0019-client-cross-platform-and-web.md)。0003のPWA先行を置き換え)
- バックエンドはTypeScript + Effect。実行基盤は0024で確定([0004](decisions/0004-backend-typescript-effect.md))
- 進め方はスクラム風([0005](decisions/0005-scrum-like-process.md))
- 公開前提のポートフォリオ([0006](decisions/0006-public-portfolio.md))
- リポジトリは3つ([0007](decisions/0007-three-repositories.md))
- 決定ログはこのリポジトリ1か所([0008](decisions/0008-decision-log-operation.md))
- アプリ名はPostism([0009](decisions/0009-app-name-postism.md))
- 開発の分担: コーディングはローカルのClaude Code、進行はClaudeアプリのプロジェクト([0010](decisions/0010-development-roles.md))
- 開発プロセス: Issue、ブランチ、PR、CI、別セッションのレビューを最初から採用([0011](decisions/0011-development-process.md))
- Issue・PRのテンプレとDoD、バックログ推移の見せ方([0012](decisions/0012-templates-and-dod.md))
- デザイン原則(見た目の方針)([0013](decisions/0013-design-principles.md))
- 種類ごとのマーカー色を採用し、0013の原則3・6の色の部分を置き換える([0014](decisions/0014-category-marker-colors.md))
- アクセント色は紫系([0015](decisions/0015-accent-color-purple.md))
- 入口は、右下の丸い追加ボタンから開くポップアップ([0016](decisions/0016-entry-button-popup.md))
- 画面構成と表記: 下タブ4つ、「気づき」→「記録」、マーカーの形([0017](decisions/0017-screen-structure-and-labels.md))
- AIが出す回答には「AIによる回答」と最小限の表記を付ける([0018](decisions/0018-ai-answer-label.md))
- ミニマル範囲は、投げる / 裏で分類 / 一覧と種類別タブ / 解決にする / 手動の再分類。Issueは次に着手する可能性がある範囲だけ作り、残りは「あとでやる」に置く([0020](decisions/0020-minimal-scope-and-issue-policy.md))。ミニマルのIssue: [#1 投げる](https://github.com/ne0san/postism/issues/1) / [#2 一覧と種類別タブ](https://github.com/ne0san/postism/issues/2) / [#3 裏で分類](https://github.com/ne0san/postism/issues/3) / [#4 解決にする](https://github.com/ne0san/postism/issues/4) / [#5 手動で再分類](https://github.com/ne0san/postism/issues/5) / [#7 メモを削除する(ゴミ箱)](https://github.com/ne0san/postism/issues/7)
- 解決済みの疑問は打ち消し線で見せる。疑問へのAIの回答は、つける前提でミニマルには含めない([0021](decisions/0021-resolved-question-display-and-ai-answer-scope.md))
- 手動の再分類は長押しメニューの「種類を変更」から。分類前は回転する丸で示す。複数行は折りたたみのトグル。折りたたみのないテキストのタップで編集。編集後も種類は今のまま。「編集」をミニマルに入れる。詳細画面は作らない([0022](decisions/0022-reclassify-pending-collapse-edit.md))。編集のIssue: [#6 編集する](https://github.com/ne0san/postism/issues/6)
- 分類の契約: 種類は ToDo / 疑問 / 記録 の3種固定、1メモ=1種類、暫定のAIは Claude Haiku 5.5、確信度はユーザーに見せず統計として保存する、分類はメモを投げた直後に動かす([0023](decisions/0023-classification-contract.md))
- イベントソーシングを採用する。実行基盤はAWS Lambda、イベントの保存先はDynamoDB、投影はTiDB。0004の実行基盤の未確定を確定する([0024](decisions/0024-event-sourcing-and-infrastructure.md))
- メモの保存・削除ポリシー: 本文はイベントと別保存、旧版は内部の保険として7日で自動削除、メモ削除は即時の物理削除、アカウント削除でイベントも全消し、バックアップは使い残存期間を明記、AIに送るのは本文だけ、ログに本文は出さない([0025](decisions/0025-data-retention-and-deletion-policy.md)。メモ削除とアカウント削除の部分は0027で置き換え)
- イベントの種類と形: コマンド・イベント・クエリの区別、共通項目(日時、ユーザーID、actor)、メモIDはサーバー発行、冪等キーはクライアント発行で後勝ち、AI分類と人の再分類は別イベント、解決状態は種類と独立([0026](decisions/0026-event-design.md))
- メモ削除はゴミ箱方式(7日)でミニマルに含める。アカウント削除の証跡だけ無期限で残し、メールは台帳に置いて鍵付きハッシュで照合([0027](decisions/0027-trash-and-deletion-revision.md))
- 同期APIの形: ID・キーの命名(`memo_` / `key_` / `local_` + UUID v7)、バッチ送信と依存失敗、イベントを返して端末が投影、不透明なカーソル、本文の添付、複数端末はサーバー処理順の後勝ち([0028](decisions/0028-sync-api.md))
- AI分類コマンドは、まだ分類がないメモにだけ通す。人の再分類のあとに届いたAI分類は破棄し、AI分類の二重実行も同じ規則で防ぐ([0029](decisions/0029-ai-classify-command-guard.md))
- 投影は「最後に適用した連番」で冪等にする。再構築は別テーブルに再生して、読み取り先を切り替える。自動イベントも、コマンド側で状態を検証して二重実行を防ぐ([0030](decisions/0030-projection-idempotency-rebuild-auto-events.md))
- 認証: 公開してサインアップできる前提。Cognito(Essentialsは暫定)+ Apple / Google(Hosted UIを、アプリのボタンから直接遷移で使う)。メール+パスワードは除外。アプリ内のアカウント削除を持つ([0031](decisions/0031-authentication-cognito-social.md))
- 分類の再試行: 失敗レスポンスで再試行(最初の1回に加えて3回、エクスポネンシャルバックオフ)。分類は常にキュー経由。諦めたらイベントに残し、画面は赤い丸囲みの「!」([0032](decisions/0032-classification-retry.md))
- クライアントは、Expo(React Native)でスマホとWebを作る。Expoでできることは、Expoで。デスクトップは必要になったら検討する。ネイティブのUIを使いたい([0033](decisions/0033-client-expo-mobile-and-web.md))
- 分類失敗のメモは、赤い丸囲みの「!」で示し、長押しメニューに「もう一度分類する」を置く。ゴミ箱画面(一覧・長押し・空)のデザイン。入口は未決([0034](decisions/0034-failed-classification-and-trash-screens.md))
- Web版(PC幅)のデザイン: サイドバー + 1カラム、入力欄は常駐、行のメニューは「…」と右クリック、ガラス表現はiOSのみ、ライトとダークの両方を描く。スマホ幅のWebはいまは作らない([0035](decisions/0035-web-pc-design-rules.md))
- 進め方: Web画面の見本 → ローカル → dev → 本番 → Issue単位の実装 → リリース。実装は骨組みから書く([0036](decisions/0036-development-order-and-skeleton-driven.md))
- ログインは、メール+パスワード+TOTP(MFA必須)から。パスキーは後でパスワードの代替に。Apple・Googleは後。0031の一部を置き換える([0037](decisions/0037-login-email-password-totp.md))
- `SignedUp` は自動イベント(冪等キーなし)。イベントのテーブルは `sk` が数値の連番(1始まり)、冪等キーは別テーブル([0038](decisions/0038-signedup-and-event-store-tables.md))

## 次にやること

1. Apple Watch版のUI(PC幅のWebは[0035](decisions/0035-web-pc-design-rules.md)で描いた)
2. ログインの単位1(サインアップと確認コード)の本実装(骨組みはpostismのPR #11でマージ済み。[0036](decisions/0036-development-order-and-skeleton-driven.md))

## あとでやる

Issueにする前の候補。Issueにしたら、この一覧から消す([0020](decisions/0020-minimal-scope-and-issue-policy.md))。

- 一覧の並び替え
- 解決済みの表示切替(設定画面とセット)
- 疑問へのAIによる回答(つける前提。ミニマルには含めない([0021](decisions/0021-resolved-question-display-and-ai-answer-scope.md))。出すときは、疑問に分類したあとに別途質問を投げる仕組みにする案。ラベルは[0018](decisions/0018-ai-answer-label.md))
- スマホでのドラッグ&ドロップによる再分類(技術の確認が先)
- ユーザーが起動する再AI分類の操作(編集後も分類は今の種類のまま。[0022](decisions/0022-reclassify-pending-collapse-edit.md))
- 1メモに複数の中身が混ざる場合の分割([0023](decisions/0023-classification-contract.md)で1メモ=1種類を採用。分割は後回し)
- 分類の種類の追加(アイデア、予定など。使ってみて「記録」の中身を見てから。[0023](decisions/0023-classification-contract.md))
- 長押しメニューの細部
- PC版とApple Watch版
- デスクトップ版の技術選定(必要になったとき。[0033](decisions/0033-client-expo-mobile-and-web.md))
- 完了のワンタッチ取り消し(完了を打ち消すイベントを追加する形。[0025](decisions/0025-data-retention-and-deletion-policy.md))
- 後方互換性のあるAPI設計の調査と考察
- ログイン手段の追加(パスキー、Google。メール+パスワードは先に入れた。Appleは別にIssue化。[0037](decisions/0037-login-email-password-totp.md))
- PostConfirmation(`SignedUp` の記録)が失敗したときの扱い(SQSとデッドレターキューを挟む案は据え置き。[0038](decisions/0038-signedup-and-event-store-tables.md))
- 登録済みメールが分かってしまう挙動の対策(いまは受け入れる。[0037](decisions/0037-login-email-password-totp.md))
- AIプロバイダの追加検証(OpenAIとAmazon Bedrockを試す。Bedrockは未経験で学習コストが大きそうなので、その見積りも含める。暫定のClaude Haiku 5.5の見直し材料にする。[0023](decisions/0023-classification-contract.md))
- 分類モードの選択(Jevによる爆速分類が体験として面白い可能性があるため、高速分類モードと高精度分類モードを最小実装して体験を確かめる。[0023](decisions/0023-classification-contract.md))
- postismをprocessから独立させる(コントリビュートを受け入れる前に。きっかけは、CONTRIBUTING.mdを書く時点や、外部からの反応。postism側のIssueテンプレとPRテンプレの、processへの言及2か所の直しを含む)
- TiDBのプランと起動待ちの確認(問題が出たときに対応する。[0024](decisions/0024-event-sourcing-and-infrastructure.md))
- 既存AIツールとの連携(MCP?)(メモをサマったりtodoの準備を連携したAIにさせたりなどする想定。ミニマルには含めない)

## 未決事項

- 「もう一度分類する」をミニマルに含めるか(0022の「ユーザーが起動する再AI分類」との関係。[0034](decisions/0034-failed-classification-and-trash-screens.md))
- ゴミ箱画面への入口(アプリ。PC幅のWebはサイドバーに決定済み。[0035](decisions/0035-web-pc-design-rules.md))、「完全に削除」の確認の出し方([0034](decisions/0034-failed-classification-and-trash-screens.md))
- Web版の残り: バッチの一部だけ失敗したときの見せ方、スマホ幅のWebでアプリへ誘導する画面、利用規約とプライバシーポリシーのリンク先、設定とアカウント削除の画面、動きを減らす設定([0035](decisions/0035-web-pc-design-rules.md))
- AIプロバイダーの最終確定(暫定は Claude Haiku 5.5。[0023](decisions/0023-classification-contract.md)。公式単価の確認が前提で、使ってみて見直す)
- 位置、カレンダーなどを分類の入力に使うかどうか(AIに送るのは本文だけと決定済み。[0025](decisions/0025-data-retention-and-deletion-policy.md))
- ページ分割の具体的な件数(実装時。[0028](decisions/0028-sync-api.md))
- ゴミ箱の自動削除の定期バッチの方式、ハッシュ鍵の保管とローテーション(必要になったら)([0027](decisions/0027-trash-and-deletion-revision.md))
- バックアップの具体的な設定と削除後の残存期間(公式で確認)、プライバシーポリシーの作成(公開前)、AIプロバイダー側のデータの扱いの確認([0025](decisions/0025-data-retention-and-deletion-policy.md))、Appleの中継アドレスへのメールが届くかの確認([0031](decisions/0031-authentication-cognito-social.md))
- ユーザーによる色の変更(種類ごとの色分けは[0014](decisions/0014-category-marker-colors.md)で承認済み。設定で変えられるようにするかは未決)
- アプリとWebの着手順
- 投影ロジックの共有方法([0028](decisions/0028-sync-api.md)、[0033](decisions/0033-client-expo-mobile-and-web.md))
- NativeTabsの、Webでの見た目([0033](decisions/0033-client-expo-mobile-and-web.md))
- 分類前のメモを編集できるか(編集中に分類が終わったときの扱いを含む)
- 分類の検証サンプル(架空メモ200件)とスクリプトの置き場所(公開リポジトリに置くか)
- Effectの書き方の方針(`pipe`中心か`Effect.gen`中心か。postism側のCLAUDE.mdに書く)
- スマホでのドラッグ&ドロップの扱い
- 「未確認」リスト(AI整理の直後で、まだ見ていない項目を見せる)をどう扱うか
- Google Play、ドメイン、商標の確認
- 各リポジトリのライセンス
- レビューの観点
- GitHub Projectの公開範囲(Insightsが公開側から見えるかの確認を含む)
- Claude Codeから過程リポジトリを読む具体的な方法
- Cognitoのプラン(LiteかEssentials。TOTPはLiteでも使える。パスキーはEssentials以上。[0037](decisions/0037-login-email-password-totp.md))
- 削除したユーザーの `sub` が再利用されないことの確認(AWSに確認するか、`sub` 以外をユーザーIDにするか。[0038](decisions/0038-signedup-and-event-store-tables.md))
- コードのディレクトリ構成(`packages/auth` を共有パッケージとして新設した。postismのPR #11)

## 未承認の仮案(決定ではない)

AI(Claude)が議論の中で出した案のうち、承認されていないもの。決定として扱わない。

- 5分おきの巡回
- 固定トークンによる認証
- 4週間の工程案

## ふりかえり

- [準備フェーズの中間ふりかえり(2026-11-08)](retros/2026-11-08-preparation-midway.md)。準備フェーズは未完了で、Effectの学習は進行中。
- [準備フェーズの中間ふりかえり その2(2026-11-15)](retros/2026-11-15-preparation-midway-2.md)。
