# Zoomのアプリの機能と使い方について

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/zoom/misc/app/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/misc/app/>) | [`src/pages/zoom/misc/app/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/3581f60307fecce98b66472dc54b9470cbf0b8ec/src/pages/zoom/misc/app/index.mdx>) |
| English | 変更 | [`/en/zoom/misc/app/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/misc/app/>) | [`src/pages/en/zoom/misc/app/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/3581f60307fecce98b66472dc54b9470cbf0b8ec/src/pages/en/zoom/misc/app/index.mdx>) |

## 日本語

```diff
    いずれかの方法で取得した招待リンクを，参加者に通知してください．
  ## アプリ上でのミーティングの確認と編集
- 作成したミーティングはアプリ画面上部の「ミーティング」から確認でき，招待リンクのコピーやミーティングの編集が可能です． ![](/_astro/ZoomApps_schedule_check.webp) ミーティング当日には「ホーム」に下の画像のような表示が出ます．「…」から招待リンクのコピーやミーティングの編集が可能です．
+ 作成したミーティングはアプリ画面左の「ミーティング」から確認でき，招待リンクのコピーやミーティングの編集が可能です． ![](/_astro/ZoomApps_schedule_check.webp) ミーティング当日には「ホーム」に下の画像のような表示が出ます．「…」から招待リンクのコピーやミーティングの編集が可能です．
  ![](/_astro/ZoomApps_schedule_remind.webp)![](/_astro/ZoomApps_schedule_remind2.webp)
  ## アプリでのおすすめ設定
```

## English

```diff
  ![](/_astro/ZoomApps_download_windows.webp) ![](/_astro/ZoomApps_download_mac.webp)
  - The remaining steps may vary. The installation may proceed automatically, or you may need to click a confirmation button or manually open the downloaded file.
- - (macOS only) If necessary, to grant the permission required for screen sharing, go to “System Settings” > “Privacy & Security” > “Screen & System Audio Recording” and turn on the toggle for “zoom.us” (or “zoom” or “zoom.us.app”).
+ - (macOS only) If necessary, to grant the permission required for screen sharing, go to “System Settings” > “Privacy & Security” > “Screen & System Audio Recording” and turn on the toggle for “zoom.us” (or “Zoom” or “zoom.us.app”).
  If this procedure does not work, please consult the [Technical Support Desk](/en/support/).
  ### Installing when you participate in a meeting
  ⋯
  - Please open the files you downloaded and install Zoom.
  ### Sign in using your UTokyo Account
- Once you have installed the Zoom app, please refer to the “[Sign-in Method for Zoom](/en/zoom/signin/#app)” and sign in using your UTokyo Account.
+ Once you have installed the Zoom app, please refer to the “[Sign-in Methods for Zoom](/en/zoom/signin/#app)” and sign in using your UTokyo Account.
  ## How to create meetings on the app
  When you hold a meeting, it is convenient to create the meeting using the app. Here, we explain how to create a meeting in advance and how to start it immediately using the app. Some settings, such as the whiteboard feature and pre-assigning breakout rooms, are not available. So, if you want to configure detailed settings, please create a Zoom meeting from your browser using the method described in “[Scheduling a Zoom Meeting](/en/zoom/create_room/)”.
  ⋯
  - Press “Schedule”. ![](/_astro/ZoomApps_schedule.webp)
  - Please set up information for a meeting. Details of settings for a meeting are shown in the “[Scheduling a Zoom Meeting](/en/zoom/create_room/#settings)” pages. ![](/_astro/ZoomApps_schedule_detail.webp)
- - Press “Save” in the lower right corner. In the previous screen, if you selected “Other calendars” for “Calendar”, a screen such as that shown below will appear. Select the meeting URL, meeting ID, passcode, e.g., listed under “Join Zoom Meeting” and notify the participants by e-mail. ![](/_astro/ZoomApps_schedule_invitation.webp)
+ - Press “Save” in the lower right corner. In the previous screen, if you selected “Other calendars” for “Calendar”, a screen such as that shown below will appear. Select the meeting URL, meeting ID, passcode and others, listed under “Join Zoom Meeting” and notify the participants by e-mail. ![](/_astro/ZoomApps_schedule_invitation.webp)
  ### Start a meeting immediately
  If you have an urgent meeting, you can set up a meeting immediately.
  - Open the Zoom app.
- - Press “New Meeting”. There are two types of meeting IDs used in this case: a random meeting ID (11 digits) and the “Personal Meeting ID” (10 digits). By default, a random meeting ID is newly generated each time and becomes invalid immediately after the meeting. On the other hand, if you want to use your personal meeting ID, please press the ”∨” next to “New Meeting” and check “Use my personal meeting ID”.
+ - Press “New meeting”. There are two types of meeting IDs used in this case: a random meeting ID (11 digits) and the “Personal Meeting ID (PMI)” (10 digits). By default, a random meeting ID is newly generated each time and becomes invalid immediately after the meeting. On the other hand, if you want to use your personal meeting ID, please press the “v” next to “New meeting” and check “Use my personal meeting ID”.
  - The personal meeting ID is a meeting ID that is uniquely assigned to each user as meetings for personal use. One advantage is that you don’t need to send out an invitation if the other person already knows your personal meeting ID. However, if you do not set up a lock for the meeting, or use the waiting room feature, people who know your personal meeting ID can enter the room even when you are using a meeting for other purposes, so you need to be careful. ![](/_astro/ZoomApps_newmeeting.webp)
- - When the meeting starts, notify the participants by pressing “^” next to “Participants” on the meeting screen and “Copy invite link” or by “Copy Link” from the green shield symbol at the top of the meeting screen and sending the link to the participants. ![](/_astro/ZoomApps_copylink.webp) ![](/_astro/ZoomApps_copylink_meetinginfo.webp)
+ - When the meeting starts, press ”^” next to “Participants” on the meeting screen and “Copy invite link”. ![](/_astro/ZoomApps_copylink.webp) Alternatively, select “Meeting info” from the “More” menu at the bottom of the meeting window, then click “View join info” to copy the invite link.
+   ![](/_astro/ZoomApps_copylink_meetinginfo1.webp)![](/_astro/ZoomApps_copylink_meetinginfo2.webp)![](/_astro/ZoomApps_copylink_meetinginfo3.webp)
+   Please send the invite link obtained using either method to the participants.
  ## Confirmation and editing of a meeting on the app
- You can confirm the created meeting from “Meetings” at the top of the app screen, and copy the invitation link as well as edit the meeting. ![](/_astro/ZoomApps_schedule_check.webp) On the day of the meeting, a screen like the image below will appear in the “Home” page. You can copy the invitation link and edit the meeting from “…”. ![](/_astro/ZoomApps_schedule_remind.webp)
+ You can confirm the created meeting from “Meetings” on the left of the app screen, and copy the invitation link as well as edit the meeting. ![](/_astro/ZoomApps_schedule_check.webp) On the day of the meeting, a screen like the image below will appear in the “Home” page. You can copy the invitation link and edit the meeting from ”…”.
+ ![](/_astro/ZoomApps_schedule_remind.webp)![](/_astro/ZoomApps_schedule_remind2.webp)
  ## Recommended settings in the app
- Press the gear icon in the upper right corner of the home screen to display a window where you can set up each setting of the app. Here are some recommended settings that can improve your experience with the Zoom app. ![](/_astro/ZoomApps_setting.webp)
+ Press the gear icon in the bottom left corner of the home screen to display a window where you can set up each setting of the app. Here are some recommended settings that can improve your experience with the Zoom app. ![](/_astro/ZoomApps_setting.webp)
+ To check the video and audio settings described in the next section, select “Meetings & Webinars” from the left-hand menu in the Settings window, then check “Join experience”.
  ### Video
- - When you join, turn off your video：by checking the box, your video is automatically turned off when you join a meeting.
- - When you join, always show video preview dialog：by checking the box, you can confirm the video on/off and the image being displayed when you join a meeting.
+ - Keep my camera off：by checking the box, your video is automatically turned off when you join a meeting.
+ - Show video preview first：by checking the box, you can confirm the video on/off and the image being displayed when you join a meeting.
  ### Audio
- - When you join, automatically connect to audio on your computer：by checking the box, you can save yourself the trouble of confirming the dialog for the audio selection as shown in the image below when you enter a meeting. ![](/_astro/ZoomApps_audio.webp)
- - When you join, mute the microphone：by checking the box, your microphone will be automatically turned off when you join a meeting.
+ - Automatically connect to computer audio：by checking the box, you can save yourself the trouble of confirming the dialog for the audio selection as shown in the image below when you enter a meeting. ![](/_astro/ZoomApps_audio.webp)
+ - Keep my microphone muted：by checking the box, your microphone will be automatically turned off when you join a meeting.
  ## Updating your version
  The Zoom app is regularly updated with new versions, where new feature functions are added or bugs are fixed. In addition, Zoom applications older than a particular version sometimes become unavailable. To make your Zoom app safer and more comfortable to use, please update it regularly.
  ### Steps to update
- From the icon on the home screen, please press the “Check for updates”. Then, a check starts to confirm whether or not you have the latest version. When the latest version is already installed, the message “You are up to date” is displayed. When a newer version is available, the message“A newer version of Zoom is available” is displayed. Please press “Update Now” to install the latest version. ![](/_astro/ZoomApps_updatecheck_1.webp) ![](/_astro/ZoomApps_updatecheck_2.webp)
- Also, it is useful to set your settings for automatic updates. Press the gear icon in the upper right corner of the home screen to open the settings window, and by checking the box for “Update app automatically” in the “General” section, automatic updates are enabled. In this way, when a newer version of Zoom becomes available, a message that prompts updating as shown in the image below is displayed. ![](/_astro/ZoomApps_updatable.webp) When the message appears, if you press “Later” or close the window, when you next launch the application, the update program is automatically installed, and the following message is displayed. ![](/_astro/ZoomApps_installed.webp)
+ From the icon on the home screen, please press the “Check for updates”. Then, a check starts to confirm whether or not you have the latest version. When the latest version is already installed, the message “You are up to date” is displayed. When a newer version is available, the message “A newer version of Zoom is available” is displayed. Please press “Update Now” to install the latest version.
+ ![](/_astro/ZoomApps_updatecheck_1.webp) ![](/_astro/ZoomApps_updatecheck_2.webp)
+ Also, it is useful to set your settings for automatic updates. Press the gear icon in the bottom left corner of the home screen to open the settings window, and by checking the box for “Update app automatically” in the “General” section, automatic updates are enabled. In this way, when a newer version of Zoom becomes available, a message that prompts updating as shown in the image below is displayed. ![](/_astro/ZoomApps_updatable.webp) When the message appears, if you press “Later” or close the window, when you next launch the application, the update program is automatically installed, and the following message is displayed. ![](/_astro/ZoomApps_installed.webp)
  ## About the app for mobile devices
  We have explained the desktop app until now, here, we will explain about the mobile app.
```

[← 一覧へ](<../README.md>)
