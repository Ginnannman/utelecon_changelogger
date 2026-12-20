# 複数ページに共通する本文の変更 #2（9 ページ）

<details>
<summary>対象ページ（9）</summary>

- [/utokyo\_wifi/android-cat/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/android-cat/>)
- [/utokyo\_wifi/android/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/android/>)
- [/utokyo\_wifi/certificate\_renewal/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/certificate_renewal/>)
- [/utokyo\_wifi/ios/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/ios/>)
- [/utokyo\_wifi/lodge/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/lodge/>)
- [/utokyo\_wifi/macos/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/macos/>)
- [/utokyo\_wifi/trouble\_shooting/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/trouble_shooting/>)
- [/utokyo\_wifi/windows/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/windows/>)
- [/utokyo\_wifi/wired\_lan/](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/wired_lan/>)

</details>

代表として `/utokyo_wifi/android-cat/` の差分を示します。

```diff
  [UTokyo Wi-Fi](/utokyo_wifi/) > 設定支援ツールの使い方(Android)
  # 設定支援ツールを用いてAndroidでUTokyo Wi-Fiを利用する方法
+ 現在，UTokyo Wi-Fiの認証サーバの証明書に不具合があり，一部の環境で接続できない場合があります．2026年12月18日夜に，証明書を再度更新する予定です．接続時に証明書の確認を求められた場合は，「[認証サーバの証明書更新](/utokyo_wifi/certificate_renewal/)」のページをご確認ください．
+ なお，Androidで接続がうまくいかない場合は，0000UTokyoの設定の「CA証明書」欄で「初回使用時に信頼する」を選択してみてください．ただしその場合，18日夜の証明書の更新後に，0000UTokyoの設定を削除し，改めて設定し直してください．[2026年12月18日17時]
  UTokyo Wi-Fiを利用するには，通常，[必要な設定情報を手作業で入力する](/utokyo_wifi/android/#procedure)必要がありますが，この記事では，Android端末でこの操作を半自動化する設定支援ツール「geteduroam」をご紹介します．
  geteduroamを用いてWi-Fiを利用するには，専用の設定ファイルを用います．東京大学では，geteduroamでUTokyo Wi-Fiを利用するための設定ファイルを公開しており，これを適用することでスムーズにUTokyo Wi-Fiを利用できます．
```

[← 一覧へ](<../README.md>)
