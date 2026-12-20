# UTokyo Wi-Fiのトラブルシューティング

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 共通の変更 #2 | [`/utokyo_wifi/trouble_shooting/`](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/trouble_shooting/>) | [`src/pages/utokyo_wifi/trouble_shooting.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/utokyo_wifi/trouble_shooting.mdx>) |
| English | 変更 | [`/en/utokyo_wifi/trouble_shooting/`](<https://utelecon.adm.u-tokyo.ac.jp/en/utokyo_wifi/trouble_shooting/>) | [`src/pages/en/utokyo_wifi/trouble_shooting.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/utokyo_wifi/trouble_shooting.mdx>) |

## English

```diff
  [UTokyo Wi-Fi](/en/utokyo_wifi/) > Troubleshooting
  # Troubleshooting UTokyo Wi-Fi
+ Due to a problem with the certificate of the UTokyo Wi-Fi authentication server, you may be unable to connect in some environments. The certificate is scheduled to be renewed again on the night of December 18, 2026. If you are asked to verify the certificate when connecting, please refer to the [page on certificate renewal](/en/utokyo_wifi/certificate_renewal/).
+ If you have trouble connecting on Android, try selecting “Trust on the first use” in the “CA certificate” field of the 0000UTokyo settings. In that case, however, please delete the 0000UTokyo settings and set them up again after the certificate renewal on the night of December 18. [December 18, 2026, 5:00 PM]
  ## About This Page
  This page is intended to help you troubleshoot issues in the event you are not able to connect to [the UTokyo Wi-Fi](/en/utokyo_wifi/). If you have just started using the UTokyo Wi-Fi but cannot connect, or if you were previously able to connect but suddenly cannot, please follow the steps described on this page in order. If you are unable to solve the issue on your own, this page also explains how and where to make an inquiry, but we ask that you read through this page first before contacting support whenever possible.
  ⋯
    If you do not know the user ID or password for your UTokyo Wi-Fi account
    The user ID and password for your UTokyo Wi-Fi account were emailed to you at the time of issue. Please check your ECCS Cloud Email and the email address you registered as your “Notification Mail Address”. If you are unable to find the user ID or password even after checking your mailbox, please have your account reissued. For instructions on how to reissue an account, please refer to the “[Preparation: Apply for a UTokyo Wi-Fi Account](/en/utokyo_wifi/#apply)”. After the account has been reissued, please continue to try connecting again following the steps in the “[Usage: Connect to UTokyo Wi-Fi](/en/utokyo_wifi/#connect)”.
- - Access the “[UTokyo Wi-Fi Account Menu](https://acm.wifi.adm.u-tokyo.ac.jp/user/user_applies/main_index/1)”.
+ - Access the “[UTokyo Wi-Fi Account Menu](https://acm.wifi.adm.u-tokyo.ac.jp/secure/user_applies/index/1/)”.
  - If you have not already signed in to your UTokyo Account, the UTokyo Account sign-in page will appear. Please sign in.
    Help: When the error message “You don’t have access to this” (Error Code: 53003) appears
```

[← 一覧へ](<../README.md>)
