# UTokyo Wi-Fi

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/utokyo_wifi/`](<https://utelecon.adm.u-tokyo.ac.jp/utokyo_wifi/>) | [`src/pages/utokyo_wifi/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/utokyo_wifi/index.mdx>) |
| English | 変更 | [`/en/utokyo_wifi/`](<https://utelecon.adm.u-tokyo.ac.jp/en/utokyo_wifi/>) | [`src/pages/en/utokyo_wifi/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/utokyo_wifi/index.mdx>) |

## 日本語

```diff
  
  # UTokyo Wi-Fi
+ 現在，UTokyo Wi-Fiの認証サーバの証明書に不具合があり，一部の環境で接続できない場合があります．2026年12月18日夜に，証明書を再度更新する予定です．接続時に証明書の確認を求められた場合は，「[認証サーバの証明書更新](/utokyo_wifi/certificate_renewal/)」のページをご確認ください．
+ なお，Androidで接続がうまくいかない場合は，0000UTokyoの設定の「CA証明書」欄で「初回使用時に信頼する」を選択してみてください．ただしその場合，18日夜の証明書の更新後に，0000UTokyoの設定を削除し，改めて設定し直してください．[2026年12月18日17時]
  ## UTokyo Wi-Fiとは
  UTokyo Wi-Fiは，東京大学の構成員が教育・研究などの大学の活動を目的として利用できるWi-Fiサービスです．現在，キャンパス内のほとんどの建物で利用可能になっています．「[東京大学無線ネットワークシステム（UTokyo WiFi）利用規程](https://www.u-tokyo.ac.jp/adm/dics/ja/wifi_termsofuse.html)」に従って利用してください．
  ⋯
  | 暗号化 | CCMP (AES) |
  | 認証方式 | PEAP MSCHAPv2 (EAP-MSCHAPv2) |
- | サーバ証明書 | - 名称 (Common Name): acm.wifi.adm.u-tokyo.ac.jp - 発行元: NII Open Domain CA - G8 RSA - ルート証明書: Security Communication RootCA2 - 指紋 (Fingerprint) SHA-1: - 9F:8F:A6:74:0B:4C:3D:84:E4:6A:81:2E:F0:CB:7B:B4:43:55:7D:F8 - 指紋 (Fingerprint) SHA-256: - A9:B4:A7:2C:14:85:27:F1:64:53:A7:16:FC:90:7C:6C:D0:21:AB:E8:4A:ED:CE:80:6F:A8:69:53:B6:F2:40:12 ※証明書の「ドメイン」を入力するよう求められた場合は，u-tokyo.ac.jpを入力してください． |
+ | サーバ証明書 | - 名称 (Common Name): acm.wifi.adm.u-tokyo.ac.jp - 発行元: NII Open Domain CA - G8 RSA - ルート証明書: Security Communication RootCA2 - 指紋 (Fingerprint) SHA-1: - 27:45:90:FA:41:43:67:27:7F:9A:59:E4:C8:AD:E9:3A:42:BD:CB:AD - 指紋 (Fingerprint) SHA-256: - 5E:21:99:DD:F6:FE:6B:47:52:D2:90:AA:CD:12:BE:D0:6F:34:D3:60:A3:14:78:B9:15:B6:BF:76:5C:19:3B:6B ※証明書の「ドメイン」を入力するよう求められた場合は，u-tokyo.ac.jpを入力してください． |
  ## 利用に関する情報
  ### アカウントの有効期限
```

## English

```diff
  
  # UTokyo Wi-Fi
+ Due to a problem with the certificate of the UTokyo Wi-Fi authentication server, you may be unable to connect in some environments. The certificate is scheduled to be renewed again on the night of December 18, 2026. If you are asked to verify the certificate when connecting, please refer to the [page on certificate renewal](/en/utokyo_wifi/certificate_renewal/).
+ If you have trouble connecting on Android, try selecting “Trust on the first use” in the “CA certificate” field of the 0000UTokyo settings. In that case, however, please delete the 0000UTokyo settings and set them up again after the certificate renewal on the night of December 18. [December 18, 2026, 5:00 PM]
  ## About UTokyo Wi-Fi
  UTokyo Wi-Fi is a Wi-Fi service available to members of the University of Tokyo for the purposes of education, research, and other university-related activities. It is currently accessible in most buildings on campus. Please use the service in accordance with the “[Terms of Use for the University of Tokyo Wireless Network System (UTokyo WiFi)](https://www.u-tokyo.ac.jp/adm/dics/ja/wifi_termsofuse.html)”.
  ⋯
  | Encryption | CCMP (AES) |
  | Authentication Method | PEAP MSCHAPv2 (EAP-MSCHAPv2) |
- | Server Certificate | - Name (Common Name): acm.wifi.adm.u-tokyo.ac.jp - Issued by: NII Open Domain CA - G8 RSA - Root Certificate: Security Communication RootCA2 - Fingerprint SHA-1: - 9F:8F:A6:74:0B:4C:3D:84:E4:6A:81:2E:F0:CB:7B:B4:43:55:7D:F8 - Fingerprint SHA-256: - A9:B4:A7:2C:14:85:27:F1:64:53:A7:16:FC:90:7C:6C:D0:21:AB:E8:4A:ED:CE:80:6F:A8:69:53:B6:F2:40:12 * If you are prompted to enter the “domain” of the certificate, enter u-tokyo.ac.jp. |
+ | Server Certificate | - Name (Common Name): acm.wifi.adm.u-tokyo.ac.jp - Issued by: NII Open Domain CA - G8 RSA - Root Certificate: Security Communication RootCA2 - Fingerprint SHA-1: - 27:45:90:FA:41:43:67:27:7F:9A:59:E4:C8:AD:E9:3A:42:BD:CB:AD - Fingerprint SHA-256: - 5E:21:99:DD:F6:FE:6B:47:52:D2:90:AA:CD:12:BE:D0:6F:34:D3:60:A3:14:78:B9:15:B6:BF:76:5C:19:3B:6B * If you are prompted to enter the “domain” of the certificate, enter u-tokyo.ac.jp. |
  ## Information on usage
  ### Account expiration date
```

[← 一覧へ](<../README.md>)
