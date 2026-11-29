# Zoomミーティングで待機室を設定する

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/zoom/create_room/waiting_room/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/create_room/waiting_room/>) | [`src/pages/zoom/create_room/waiting_room/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/1eaff13dcea8dc557e34c6a114a46544b335085e/src/pages/zoom/create_room/waiting_room/index.md>) |
| English | 変更 | [`/en/zoom/create_room/waiting_room/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/create_room/waiting_room/>) | [`src/pages/en/zoom/create_room/waiting_room/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/1eaff13dcea8dc557e34c6a114a46544b335085e/src/pages/en/zoom/create_room/waiting_room/index.md>) |

## 日本語

```diff
  - 大学アカウントでサインインしたユーザは待機室に入れない(自動的に入室許可する)という設定
  などがありますので，ミーティングを実施する前に意図した設定になっているかをご確認ください．この設定が全てのミーティングに反映されます．
- Zoomミーティングの設定方法については，[Zoom会議室の作り方](../)もご確認ください．
- オンライン授業において推奨する会議室の設定については，[オンライン授業での入室制限について](/faculty_members/zoom_access_control/)もご確認ください．
+ Zoomミーティングの設定方法については，[Zoomミーティングを作成する](./../)もご確認ください．
+ オンライン授業において推奨する会議室の設定については，[授業におけるZoom会議室の入室制限](/faculty_members/zoom_access_control/)もご確認ください．
  ## 設定方法
- - Web ブラウザで[Zoom の設定ページ](https://u-tokyo-ac-jp.zoom.us/profile/setting)へ移動します． ![](/_astro/1.webp)
- - 「待機室オプション」の「edit options」を選択します． ![](/_astro/2.webp)
- - 「待機室には誰が行く必要があるのでしょうか？」で適切なものを選択して設定してください．
-   - 「全員」を選択した場合: 全ての参加者が一旦待機室に入ります．面接や試験，個別の対応を行いたい時にはこの設定が適しています． ![](/_astro/3.webp)
-   - 「アカウントにいないユーザ」を選択した場合: 東京大学のZoomアカウント(@utac.u-tokyo.ac.jpのメールアドレスで登録されているアカウント）でサインインしている参加者は，自動的に入室が許可されます．
-   - 「アカウントにおらず、許可されているドメインの一部でもないユーザー」を選択した場合: 東京大学のZoomアカウントでサインインされている参加者に加えて，特定のドメインのメールアドレスでZoomにサインインしている参加者は，自動的に入室が許可されます．オンライン授業においては，この設定にした上で，入力欄に*.u-tokyo.ac.jpを入力することを推奨します． ![](/_astro/4.webp)
+ - Web ブラウザで[Zoom の設定ページ](https://u-tokyo-ac-jp.zoom.us/profile/setting)へ移動します． ![](/_astro/waitingroom_01.webp)
+ - 左側のメニューから「ミーティング」を選択します．「セキュリティ」内の「待機室のオプション」までスクロールし，「オプションを編集」をクリックします． ![](/_astro/waitingroom_02.webp)
+ - 「待機室に配置するユーザー」で適切なものを選択して設定してください．
+   - 「全員」を選択した場合: 全ての参加者が一旦待機室に入ります．面接や試験，個別の対応を行いたい時にはこの設定が適しています． ![](/_astro/waitingroom_03.webp)
+   - 「アカウント外のユーザー」を選択した場合: 東京大学のZoomアカウント(@utac.u-tokyo.ac.jpのメールアドレスで登録されているアカウント）でサインインしている参加者は，自動的に入室が許可されます．
+   - 「アカウント外および許可済みドメイン以外のユーザー」を選択した場合: 東京大学のZoomアカウントでサインインされている参加者に加えて，特定のドメインのメールアドレスでZoomにサインインしている参加者は，自動的に入室が許可されます．オンライン授業においては，この設定にした上で，入力欄に*.u-tokyo.ac.jpを入力することを推奨します． ![](/_astro/waitingroom_04.webp)
```

## English

```diff
  - Admit all participants in the Waiting Room before entering the meeting room
  - Allow participants with UTokyo Zoom Account domains to bypass the Waiting Room. Such settings are shared among all meetings. Please double check if the settings are in place before starting a meeting.
- For details on how to set up a Zoom meeting, please refer to [Scheduling a Zoom Meeting (Web Portal)](../). For recommendations on meeting room settings for online classes, please see [Restricting Access to Zoom Meeting Rooms for Online Classes](/en/faculty_members/zoom_access_control/).
+ For details on how to set up a Zoom meeting, please refer to [Scheduling a Zoom Meeting (Web Portal)](./../). For recommendations on meeting room settings for online classes, please see [Restricting Access to Zoom Meeting Rooms for Online Classes](/en/faculty_members/zoom_access_control/).
  ## Setup Procedure
- - In your web browser, go to the [Zoom Settings page](https://u-tokyo-ac-jp.zoom.us/profile/setting). ![](/_astro/zoom_auth_meeting_page.webp)
- - In the “Waiting Room Options”, click “Edit Options”. ![](/_astro/1.webp)
+ - In your web browser, go to the [Zoom Settings page](https://u-tokyo-ac-jp.zoom.us/profile/setting). ![](/_astro/waiting_roomEN1.webp)
+ - Select “Meeting” from the menu on the left. Scroll down to “Waiting Room Options” under “Security”, and click “Edit Options”. ![](/_astro/waiting_roomEN2.webp)
  - Select the appropriate option for “Who should go into the waiting room?”
-   - ”Everyone”: All participants will be placed in the Waiting Room before entering the meeting room. This option is best for interviews, examinations, and one-on-one meetings. ![](/_astro/2.webp)
+   - ”Everyone”: All participants will be placed in the Waiting Room before entering the meeting room. This option is best for interviews, examinations, and one-on-one meetings. ![](/_astro/waiting_roomEN3.webp)
    - ”Users not in your account”: Participants signing into Zoom with their UTokyo Account (account using the email address @utac.u-tokyo.ac.jp) will be automatically admitted to the meeting room without entering the Waiting Room.
-   - ”Users who are not in your account and not part of your whitelisted domains”: Participants signing into Zoom with their UTokyo Account and participants signing in with email addresses of a specific domain will be automatically admitted to the meeting room without entering the Waiting Room. For online classes, it is recommended that you select this option and enter *.u-tokyo.ac.jp as the whitelisted domain. ![](/_astro/3.webp)
+   - ”Users who are not in your account and not part of your whitelisted domains”: Participants signing into Zoom with their UTokyo Account and participants signing in with email addresses of a specific domain will be automatically admitted to the meeting room without entering the Waiting Room. For online classes, it is recommended that you select this option and enter *.u-tokyo.ac.jp as the whitelisted domain. ![](/_astro/waiting_roomEN4.webp)
```

[← 一覧へ](<../README.md>)
