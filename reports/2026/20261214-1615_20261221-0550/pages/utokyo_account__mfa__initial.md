# UTokyo Account多要素認証の初期設定手順

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/utokyo_account/mfa/initial/`](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_account/mfa/initial/>) | [`src/pages/utokyo_account/mfa/initial/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/utokyo_account/mfa/initial/index.mdx>) |
| English | 変更なし | [`/en/utokyo_account/mfa/initial/`](<https://utelecon.adm.u-tokyo.ac.jp/en/utokyo_account/mfa/initial/>) | [`src/pages/en/utokyo_account/mfa/initial/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/utokyo_account/mfa/initial/index.mdx>) |

## 日本語

```diff
  - 「Authenticator Added」という表示に切り替わるので，「完了」を押してください．
    ![](/_astro/alt_approved.webp)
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
