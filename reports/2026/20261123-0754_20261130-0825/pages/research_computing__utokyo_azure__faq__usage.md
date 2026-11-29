# 請求の確認方法：UTokyo Azure

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/research_computing/utokyo_azure/faq/usage/`](<https://utelecon.adm.u-tokyo.ac.jp/research_computing/utokyo_azure/faq/usage/>) | [`src/pages/research_computing/utokyo_azure/faq/usage.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/1eaff13dcea8dc557e34c6a114a46544b335085e/src/pages/research_computing/utokyo_azure/faq/usage.mdx>) |
| English | 追加 | [`/en/research_computing/utokyo_azure/faq/usage/`](<https://utelecon.adm.u-tokyo.ac.jp/en/research_computing/utokyo_azure/faq/usage/>) | [`src/pages/en/research_computing/utokyo_azure/faq/usage.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/1eaff13dcea8dc557e34c6a114a46544b335085e/src/pages/en/research_computing/utokyo_azure/faq/usage.mdx>) |

## 日本語

```diff
  ## 各サブスクリプションの請求額確認方法
  - [UTokyo Azure サブスクリプション管理サイト](https://azure.itc.u-tokyo.ac.jp/)にアクセスし，[使用量タブ](https://azure.itc.u-tokyo.ac.jp/list/usage)を開く．
- - Activeなサブスクリプションで9月または3月時点での請求額が $0.0 ではない場合は，その金額を日本円に換算したもので翌月請求される．（下図参照）
-   - 9月及び3月以外の請求額はその月時点での暫定額で，9月及び3月の請求額が確定した請求額となる．
+ - Activeなサブスクリプションで、9月末、3月末それぞれ時点において、請求額が $0.0 より大きい場合は，その金額を日本円に換算したものが請求される．（下図参照）
+ - 4月から8月の各月に発生した請求額は翌月へ繰り越していき、最終的に9月末に請求額として確定する。同様に10月から翌年2月の各月に発生した請求額は翌月へ繰り越していき、3月末に請求額として確定する。
  ![](/_astro/01_usage1.webp)
  ## UTokyo Azure 全体で請求が発生する条件とその確認方法
```

[← 一覧へ](<../README.md>)
