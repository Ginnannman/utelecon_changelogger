# UTokyo Account多要素認証におけるYubico Authenticatorアプリの利用方法

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/utokyo_account/mfa/yubikey-totp/`](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_account/mfa/yubikey-totp/>) | [`src/pages/utokyo_account/mfa/yubikey-totp/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/utokyo_account/mfa/yubikey-totp/index.mdx>) |
| English | 変更なし | [`/en/utokyo_account/mfa/yubikey-totp/`](<https://utelecon.adm.u-tokyo.ac.jp/en/utokyo_account/mfa/yubikey-totp/>) | [`src/pages/en/utokyo_account/mfa/yubikey-totp/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/utokyo_account/mfa/yubikey-totp/index.md>) |

## 日本語

```diff
  #### 既に1個目の本人確認方法を登録している場合
  既に他の本人確認方法を1個目の本人確認方法として登録済みであり，Yubico Authenticatorアプリを追加の本人確認方法として登録する場合，手順は以下の通りです．
- < selection=“「Microsoft Authenticator」” />
+ - [多要素認証の設定ページ](https://mysignins.microsoft.com/security-info?domain_hint=univtokyo.onmicrosoft.com)にアクセスしてください．
+ - 「サインイン方法の追加」を押してください．
+   ![](/_astro/alt_add_method.webp)
+ - 「サインイン方法の追加」欄で「Microsoft Authenticator」を押してください．
+   ![](/_astro/alt_add_method_window.webp)
  - 「別の認証アプリを設定する」というリンクを探して押してください．
    ![](/_astro/alt_ms_auth.webp)
```

[← 一覧へ](<../README.md>)
