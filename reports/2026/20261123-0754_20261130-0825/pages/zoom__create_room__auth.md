# Zoomミーティングで参加時に認証を求める

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/zoom/create_room/auth/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/create_room/auth/>) | [`src/pages/zoom/create_room/auth/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/1eaff13dcea8dc557e34c6a114a46544b335085e/src/pages/zoom/create_room/auth/index.mdx>) |
| English | 変更 | [`/en/zoom/create_room/auth/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/create_room/auth/>) | [`src/pages/en/zoom/create_room/auth/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/1eaff13dcea8dc557e34c6a114a46544b335085e/src/pages/en/zoom/create_room/auth/index.mdx>) |

## 日本語

```diff
  [Zoom](/zoom/) > [ミーティングを作成する](/zoom/create_room/) > 参加時に認証を求める
  # Zoomミーティングで参加時に認証を求める
- Zoomでは，ミーティングに参加できるユーザーを制限できます．「大学アカウントでサインイン」の設定を行うと，参加時に東京大学のZoomアカウントでのサインインが必要になり，サインインしていない人（学外のゲストなど）は入室できません．．
+ Zoomでは，ミーティングに参加できるユーザーを制限できます．「Sign-in with UTokyo Account」（大学アカウントでサインイン）の設定を行うと，参加時に東京大学のZoomアカウントでのサインインが必要になり，サインインしていない人（学外のゲストなど）は入室できません．
  ただし，大学のアカウントでのサインインに参加者が慣れていない場合（特に，学期開始当初の授業）は，設定をオフにすることを推奨します．設定に関する考え方については，「[授業におけるZoom会議室の入室制限](./../../../faculty_members/zoom_access_control/)」もご覧ください．
  ## 個々のミーティングで設定する
  ⋯
    - 新しくミーティングを作成する場合は，「ミーティングをスケジュール」を押してください．
    - 以前に作成したミーティングの設定を確認・変更する場合は，一覧に表示されているミーティングにマウスを重ねると右側に「編集」ボタンが表示されるので，このボタンを押してください． ![](/_astro/zoom_auth_meeting_edit.webp)
- - 「セキュリティ」の中の「参加時に認証を求める」をオンにし，「大学アカウントでサインイン」を選択してください．
+ - 「セキュリティ」の中の「参加時に認証を求める」をオンにし，「Sign-in with UTokyo Account」を選択してください．
    - 東京大学のZoomアカウントでサインインしないと入室できなくなります．
-   - 「大学アカウントでサインイン」の下に表示されるドメインが*.u-tokyo.ac.jpであることを確認してください．異なる場合は「編集」を押して*.u-tokyo.ac.jpに変更してください． ![](/_astro/zoom_auth_meeting_security.webp)
+   - 「Sign-in with UTokyo Account」の下に表示されるドメインが*.u-tokyo.ac.jpであることを確認してください．異なる場合は「編集」を押して*.u-tokyo.ac.jpに変更してください． ![](/_astro/zoom_auth_meeting_security.webp)
  ## デフォルトのドメイン設定を確認する
  新しく作成するミーティングのデフォルトの設定を変更することもできます．
  - Webブラウザで[Zoomの設定ページ](https://u-tokyo-ac-jp.zoom.us/profile/setting)へ移動してください． ![](/_astro/zoom_auth_settings_page.webp)
- - 「ミーティング」から「セキュリティ」を開き，「ミーティング認証オプション：大学アカウントでサインイン(デフォルト)」の編集ボタンを押してください． ![](/_astro/zoom_auth_settings_univ_account.webp)
+ - 「ミーティング」から「セキュリティ」を開き，「ミーティング認証オプション：Sign-in with UTokyo Account(デフォルト)」の編集ボタンを押してください． ![](/_astro/zoom_auth_settings_univ_account.webp)
  - 「ドメインを指定」が*.u-tokyo.ac.jpとなっていることを確認してください．なっていなければ*.u-tokyo.ac.jpを入力し保存してください． ![](/_astro/zoom_auth_settings_univ_domain.webp)
```

## English

```diff
  [Zoom](/en/zoom/) > [Scheduling a Meeting](/en/zoom/create_room/) > Requiring Authentication
  # Requiring Authentication to Join a Zoom Meeting
- Authentication profiles allow hosts to restrict Zoom meeting participants to users whose email address matches a certain domain. If the option “大学アカウントでサインイン” (“Sign in with university account”) is selected, participants will be asked to sign in with their UTokyo Zoom account to join the meeting.
+ Authentication profiles allow hosts to restrict Zoom meeting participants to users whose email address matches a certain domain. If the option “Sign-in with UTokyo Account” is selected, participants will be asked to sign in with their UTokyo Zoom account to join the meeting.
  If participants are not used to signing in with their UTokyo account (especially at the beginning of a semester), we recommend turning this setting off. See also “[Restricting Access to Zoom Meeting Rooms for Online Classes](./../../../faculty_members/zoom_access_control/)” for more information about the settings.
  ## Setting Up Individual Meetings
  ⋯
    - To create a new meeting, click “Schedule a Meeting”.
    - To check or modify the settings of previously scheduled meetings, hover your mouse over the meeting in the list and click the “Edit” button on the right side. ![](/_astro/zoom_auth_meeting_edit.webp)
- - Under “Security”, turn on “Require authentication to join” and select “大学アカウントでサインイン” (“Sign in with university account”).
+ - Under “Security”, turn on “Require authentication to join” and select “Sign-in with UTokyo Account”.
    - Only participants who have signed in with their UTokyo Zoom account can join the meeting.
-   - Check that the domain shown under “大学アカウントでサインイン” (“Sign in with university account”) is *.u-tokyo.ac.jp. If not, click “Edit” and change it. ![](/_astro/zoom_auth_meeting_security.webp)
+   - Check that the domain shown under “Sign-in with UTokyo Account” is *.u-tokyo.ac.jp. If not, click “Edit” and change it. ![](/_astro/zoom_auth_meeting_security.webp)
  ## Checking the Default Domain Settings
  It is also possible to change the default settings for newly scheduled meetings.
  - Open the [Zoom “Settings” page](https://u-tokyo-ac-jp.zoom.us/profile/setting) in your web browser. ![](/_astro/zoom_auth_settings_page.webp)
- - Go to ‘Meetings’, then open ‘Security’. Then click the “Edit” button under “Meeting Authentication Options-大学アカウントでサインイン (Default)” (“Sign in with university account (Default)”). ![](/_astro/zoom_auth_settings_univ_account.webp)
+ - Go to “Meeting”, then open “Security”. Then click the “Edit” button under “Meetings & Webinar Authentication Options: Sign-in with UTokyo Account (Default)”. ![](/_astro/zoom_auth_settings_univ_account.webp)
  - Check that the domain is set to *.u-tokyo.ac.jp in the field of “Specify the domains”. If not, please change it to *.u-tokyo.ac.jp and save your settings. ![](/_astro/zoom_auth_settings_univ_domain.webp)
```

[← 一覧へ](<../README.md>)
