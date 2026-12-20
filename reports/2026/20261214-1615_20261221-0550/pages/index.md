# 情報システムの総合案内サイト @ 東京大学

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/`](<https://utelecon.adm.u-tokyo.ac.jp/>) | [`src/pages/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/index.mdx>) |
| English | 変更 | [`/en/`](<https://utelecon.adm.u-tokyo.ac.jp/en/>) | [`src/pages/en/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/index.mdx>) |

## 日本語

```diff
  説明: 本サイトは，東京大学で利用可能な情報システムに関する情報をワンストップで得られることを目指すサイトです．
  
+ 現在，UTokyo Wi-Fiの認証サーバの証明書に不具合があり，一部の環境で接続できない場合があります．2026年12月18日夜に，証明書を再度更新する予定です．接続時に証明書の確認を求められた場合は，「[認証サーバの証明書更新](/utokyo_wifi/certificate_renewal/)」のページをご確認ください．
+ なお，Androidで接続がうまくいかない場合は，0000UTokyoの設定の「CA証明書」欄で「初回使用時に信頼する」を選択してみてください．ただしその場合，18日夜の証明書の更新後に，0000UTokyoの設定を削除し，改めて設定し直してください．[2026年12月18日17時]
+ Due to a problem with the certificate of the UTokyo Wi-Fi authentication server, you may be unable to connect in some environments. The certificate is scheduled to be renewed again on the night of December 18, 2026. If you are asked to verify the certificate when connecting, please refer to the [page on certificate renewal](/en/utokyo_wifi/certificate_renewal/).
+ If you have trouble connecting on Android, try selecting “Trust on the first use” in the “CA certificate” field of the 0000UTokyo settings. In that case, however, please delete the 0000UTokyo settings and set them up again after the certificate renewal on the night of December 18. [December 18, 2026, 5:00 PM]
  ## 新しく東京大学の一員となった方へ
  [学生の方](/oc/)
  ⋯
  - [一覧](/systems/)
  ## お知らせ
+ - 2026年12月18日[東京大学のBYOD方針](/docs/byod)を更新しました．
  - 2026年11月9日[NII FileSenderのメジャーアップデートについて](/notice/2026/1110-filesender/)
  - 2026年9月28日[UTOLの課題機能でAI利用範囲の設定が必須になります](/notice/2026/0928-utol-ai/)
  ⋯
  - 2026年8月17日[情報システムゼミの開催（9/4）「東京大学 Zoom AI 活用セミナー ～明日から使えるZoom AI～」](/notice/2026/0904-ictseminar/)
  - 2026年8月5日[電子リソース リモートアクセス方法の変更について（2026年8月10日より）](https://www.lib.u-tokyo.ac.jp/ja/library/literacy/news/20260708-0)
- - 2026年7月31日[東京大学OPACシステム更新に伴うMyOPAC・ASKサービス停止について](https://www.lib.u-tokyo.ac.jp/ja/library/literacy/news/20260708) （影響日：8月3日〜8月10日）
  - 2026年7月21日9/11 13:00から「[第二回「生成AIと教育について考える」ワークショップ](/events/2026-09-11-genai-sympo-ws-ii/)」を開催いたします．
  - 2026年7月15日[大規模GPUシステム「SYNKA」が利用できるようになりました](/notice/2026/0715-synka/)
```

## English

```diff
  説明: This website aims to provide one-stop information service about information systems in the University of Tokyo.
  
+ 現在，UTokyo Wi-Fiの認証サーバの証明書に不具合があり，一部の環境で接続できない場合があります．2026年12月18日夜に，証明書を再度更新する予定です．接続時に証明書の確認を求められた場合は，「[認証サーバの証明書更新](/utokyo_wifi/certificate_renewal/)」のページをご確認ください．
+ なお，Androidで接続がうまくいかない場合は，0000UTokyoの設定の「CA証明書」欄で「初回使用時に信頼する」を選択してみてください．ただしその場合，18日夜の証明書の更新後に，0000UTokyoの設定を削除し，改めて設定し直してください．[2026年12月18日17時]
+ Due to a problem with the certificate of the UTokyo Wi-Fi authentication server, you may be unable to connect in some environments. The certificate is scheduled to be renewed again on the night of December 18, 2026. If you are asked to verify the certificate when connecting, please refer to the [page on certificate renewal](/en/utokyo_wifi/certificate_renewal/).
+ If you have trouble connecting on Android, try selecting “Trust on the first use” in the “CA certificate” field of the 0000UTokyo settings. In that case, however, please delete the 0000UTokyo settings and set them up again after the certificate renewal on the night of December 18. [December 18, 2026, 5:00 PM]
  ## For Newcomers to UTokyo
  [For Students](/en/oc/)
  ⋯
  - [List](/en/systems/)
  ## Notice
+ - December 18, 2026[The University of Tokyo BYOD Policy](/en/docs/byod) has been updated.
  - November 9, 2026[Major Update to NII FileSender](/en/notice/2026/1110-filesender/)
  - September 28, 2026[Setting "Permitted AI Use" Will Become Required in UTOL Assignments](/en/notice/2026/0928-utol-ai/)
  ⋯
  - August 17, 2026[On September 4, an information session titled “UTokyo Zoom AI Utilization Seminar: Zoom AI You Can Start Using Tomorrow” will be held at 14:00. This session will be conducted in Japanese.](/notice/2026/0904-ictseminar/)
  - August 5, 2026[Notice of Change to Off-Campus Access Method for Electronic Resources (Effective August 10, 2026)](https://www.lib.u-tokyo.ac.jp/en/library/literacy/news/20260708-0)
- - July 31, 2026[Temporary Suspension of MyOPAC and ASK Services](https://www.lib.u-tokyo.ac.jp/en/library/literacy/news/20260708) (Affected Dates: August 3–August 10)
  - July 21, 2026On September 11, an information session titled "[Second Workshop: Reflecting on Generative AI and Education](/en/events/2026-09-11-genai-sympo-ws-ii/)" will be held at 13:00.
  - July 15, 2026[大規模GPUシステム「SYNKA」が利用できるようになりました](/notice/2026/0715-synka/)
```

[← 一覧へ](<../README.md>)
