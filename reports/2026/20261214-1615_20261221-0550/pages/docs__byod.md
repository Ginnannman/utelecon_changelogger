# 東京大学のBYOD方針

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/docs/byod/`](<https://utelecon.adm.u-tokyo.ac.jp/docs/byod/>) | [`src/pages/docs/byod.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/docs/byod.md>) |
| English | 変更 | [`/en/docs/byod/`](<https://utelecon.adm.u-tokyo.ac.jp/en/docs/byod/>) | [`src/pages/en/docs/byod.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/docs/byod.md>) |

## 日本語

```diff
  2025/1/20 学部・大学院教育部会
  2026/3/2 教育システム整備検討WG
+ 2026/12/14 教育システム整備検討WG
  東京大学では2022年度入学生から、個人所有のモバイルPCを大学の授業等で利用するBYOD（Bring Your Own Device：PCの必携化）を実施しています。以下の基本的な性能要件を参考にご自身のPCと自宅のネットワーク環境をご用意ください。学部後期課程以降の課程では特別な要件がある場合がありますので、入学する学部・研究科の情報もご確認ください。本方針の実施に併せてPCの準備が経済的に困難な学生への支援も実施します。
  以下の性能要件は新規に購入し、履修期間（4年間）にわたる利用ができることを想定した基準としています。この性能要件を参考にして端末の用意をお願いします。
  ## 基本的な性能要件
- - OS：Windows または macOS の最新バージョン（Windows 11 または macOS Tahoe 26）
- - CPU：Intel Core 5またはCore Ultra5以上、 AMD Ryzen7以上（7030シリーズ以降）、 Qualcomm Snapdragon X 以上 または Apple M4 相当以上
- - メモリ：16GB 以上
+ - OS：Windows または macOS の最新バージョン（Windows 11 または macOS Golden Gate 27）
+ - CPU：Intel Core 5またはCore Ultra5以上、 AMD Ryzen7以上、 Qualcomm Snapdragon X 以上 または Apple M5 相当以上 (満たすのが困難な場合：第13世代Intel Core i5相当以上、AMD Ryzen5相当以上 または Apple A18 Pro相当以上)
+ - メモリ：16GB 以上 (満たすのが困難な場合：8GB以上)
  - 記憶装置 (ストレージ)：SSD 256GB以上
  - ネットワーク：無線LAN Wi-Fi 6 以上対応 (IEEE802.11ax 以上対応)
  ⋯
  - 外部インターフェース：ヘッドホンおよびマイク、カメラが使用できること
  - 自宅で必要なデータ通信：通信速度 10Mbps以上、通信量50GB/月以上
- 上記の性能要件を満たすPCを自宅等で利用できる環境にあれば、大学に持参する機器は以下の要件を示すタブレット端末（iPadOS 26等）でもよい。ただし、授業等でPCを必要とする場合には指示に従うこと。
+ 上記の性能要件を満たすPCを自宅等で利用できる環境にあれば、大学に持参する機器は以下の要件を示すタブレット端末（iPadOS 27等）でもよい。ただし、授業等でPCを必要とする場合には指示に従うこと。
  - フルブラウザが利用可能であること
  - PCと同様のネットワーク要件、外部インターフェース要件を満たすこと
  既に所有しているPC等を利用する場合も、上記の性能要件を参考にご用意ください。
+ 尚、2027年度はメモリ等の半導体高騰もありますので、要件を満たしたPCを用意することが困難な場合、CPU・メモリはカッコ内の要件も考慮してください。ただし、授業等の課題実施などで速度などが十分でないことも想定されます。その場合、早めに買い替えをするなどの対応も考慮してください。
  Footnotes
  - ディスプレイのUSB接続に対応していること。 [↩](#user-content-fnref-1)
```

## English

```diff
  2025-01-20 Report of the Faculty and Graduate School Education Committee
  2026-03-02 Update of the Educational System Improvement WG
+ 2026-12-14 Update of the Educational System Improvement WG
  Starting from the academic year 2022, the University of Tokyo has implemented BYOD (Bring Your Own Device: PC required), which requires students to use their own mobile PC in university classes, for incoming students. Please prepare your own PC and home network environment based on the following basic performance requirements. Please also check the information of the faculty or graduate school you are entering, as there may be special requirements for courses after the latter half of the undergraduate program. In addition to the implementation of this policy, the support will also be provided to students who have difficulty preparing their PCs for economic reasons.
  The following performance requirements are intended as a standard for students purchasing a new device to be used throughout their four-year degree program.
  ## Basic performance requirements
- - OS: Latest version of Windows or macOS (Windows 11 or macOS Tahoe 26)
- - CPU: Equivalent to Intel Core 5 or Core Ultra 5 or higher, AMD Ryzen 7 or higher (7030 series and later), Qualcomm Snapdragon X or higher, or Apple M4 or higher
- - Memory: 16GB or more
+ - OS: Latest version of Windows or macOS (Windows 11 or macOS Golden Gate 27)
+ - CPU: Equivalent to Intel Core 5 or Core Ultra 5 or higher, AMD Ryzen 7 or higher, Qualcomm Snapdragon X or higher, or Apple M5 or higher (If it is difficult to prepare a device that meets the requirements: Equivalent to the 13th Gen Intel Core i5 or higher, AMD Ryzen 5 or higher, or Apple A18 Pro or higher)
+ - Memory: 16GB or more (If it is difficult to prepare a device that meets the requirements: 8GB or more)
  - Storage: SSD 256GB or more
  - Network: Wireless LAN Wi-Fi 6 or higher (IEEE802.11ax or higher)
  ⋯
  - External interface: Headphones and microphone can be used, camera can be used
  - Data communication required at home: Communication speed of 10Mbps or higher, communication volume of 50GB/month or higher
- If your environment allows you to use a PC that meets the above performance requirements at home or elsewhere, the device you bring to the university may be a tablet device (e.g., iPadOS 26) that meets the following requirements. However, if a PC is required for classes, etc., please follow the instructions.
+ If your environment allows you to use a PC that meets the above performance requirements at home or elsewhere, the device you bring to the university may be a tablet device (e.g., iPadOS 27) that meets the following requirements. However, if a PC is required for classes, etc., please follow the instructions.
  - Must be able to use a full browser
  - Must meet the same network and external interface requirements as a PC
  Even if you use a PC or other device that you already own, please prepare it with reference to the performance requirements above.
+ Please note that semiconductor prices, including memory prices, are expected to rise in the 2027 academic year. If you have difficulty obtaining a PC that meets the recommended requirements, you may also consider the CPU and memory specifications indicated in parentheses. However, please be aware that a PC meeting only these alternative specifications may not provide sufficient performance for coursework and other class-related tasks. In such cases, please consider replacing your PC sooner rather than later.
  Footnotes
  - Supports video output via USB. [↩](#user-content-fnref-1)
```

[← 一覧へ](<../README.md>)
