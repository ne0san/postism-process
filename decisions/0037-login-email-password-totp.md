# ログインは、メール+パスワード+TOTP(MFA必須)から作る

- 状態: 承認
- 決定日: 2026-11-26
- 決定者: オーナー

## 背景

[0031](0031-authentication-cognito-social.md) では、ログイン手段をApple / Googleのみとし、メール+パスワードは一旦除外した。ログイン機能を先に作り始めることにしたため、最初に作る手段を決め直した。

## 検討した選択肢

- ID: メールアドレス
- 最初の手段: メール+パスワード+MFA(TOTP) / パスキーの併用 / Apple・Google
- MFAの種類: TOTP / パスキー / メール(パスキーとメールのMFAはCognitoのEssentials以上が必要)

## 決定

- 最初に作るのは、メールアドレスをIDとするメール+パスワードのログイン。MFAは必須で、種類はTOTP(ソフトウェアトークン)にする。
- パスキーは後で、パスワードの代替として入れる。
- Apple・Googleは後に回す。Apple Developer Programは2026-11-26に申請し、登録が済んでいる(2026-12-10に確認)。
- 使い捨ての画面や機能は、ログイン後の画面に作る。devにも、この段階から実装する。
- [0031](0031-authentication-cognito-social.md) のうち、「ログイン手段はAppleとGoogleのみ」「メール+パスワードは除外」を置き換える。Cognitoを使うこと、アカウント削除などは0031のとおり。

## 議論での論点

(以下はClaudeの提案・調査を含む)

- Cognitoのプランについての調査はClaudeによる(2026-11時点、公式ドキュメント)。TOTPのMFAはLiteでも使える。パスキーとメールのMFAは、Essentials以上が必要。プランは後から切り替えられ、下げるときはEssentials限定の機能を止める必要がある。
- サインアップは、すでに登録済みのメールで必ず `UsernameExistsException` を返す。`PreventUserExistenceErrors` はこれを覆わない。そのため、メールが登録済みかどうかが外から分かる。オーナーは、いまは受け入れる。
- Cognito側のApple連携には、Services ID、Team ID、Key ID、秘密鍵が必要で、有料のDeveloper Programが要る。開発用でも同じ。無料のPersonal Teamでは、Sign in with Appleの機能が使えない。
- PostConfirmationのトリガーの失敗時の扱いは、[0038](0038-signedup-and-event-store-tables.md) に書く。

## 関連する未決事項

- Cognitoのプラン(LiteかEssentials)
- 登録済みメールが分かってしまう挙動の対策(いまは受け入れる)
- Googleの追加時期、パスキーの追加時期
