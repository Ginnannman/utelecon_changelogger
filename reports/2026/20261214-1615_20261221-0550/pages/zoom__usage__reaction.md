# Zoom リアクション（挙手・絵文字等）機能

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/zoom/usage/reaction/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/usage/reaction/>) | [`src/pages/zoom/usage/reaction/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/zoom/usage/reaction/index.md>) |
| English | 変更 | [`/en/zoom/usage/reaction/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/usage/reaction/>) | [`src/pages/en/zoom/usage/reaction/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/zoom/usage/reaction/index.md>) |

## 日本語

```diff
  #### スマートフォン・タブレットの場合
  - Zoom アプリを開いてください．
- - 「詳細」タブを選択し，「ミーティング」をタップしてください．
- - 「一般」タブの「リアクション スキントーン」からスキントーンを選択してください．
+ - 設定アイコンをタップし，「ミーティング」を選択してください．
+ - 「リアクション スキントーン」からスキントーンを選択してください．
  ### ハンドジェスチャー認識機能
  - Zoom では，参加者がハンドジェスチャーを一定時間以上連続して行っているのを認識して，「挙手」「手をおろす」「賛成」（👍）のリアクションを自動的に表示する機能があります．
```

## English

```diff
- タイトル: Zoom’s Reactions (Raised Hand & Emoji) Feature | utelecon
- 説明: Table of Contents: What is the “Reaction” feature; Using the Reaction Feature; [For Participants]...
+ タイトル: Zoom’s Reactions (Raise hand & Emoji) Feature | utelecon
+ 説明: Table of Contents: What is the “React” feature; Using the “React” Feature; [For participants] How...
  
- [Zoom](/en/zoom/) > [Usage in Zoom Meeting](/en/zoom/usage/) > Reactions (Raised Hand & Emoji) Feature
- # Zoom’s Reactions (Raised Hand & Emoji) Feature
- ## What is the “Reaction” feature
- In Zoom, there are various methods other than speaking or sending chat messages when responding to the hosts or speakers. There are three methods: “Raised hand”, “Emoji”, and “Non-verbal feedback”.
- ## Using the Reaction Feature
- ### Raised hand
- - This is used as an alternative way to physically “raising your hand” in the face-to-face classroom.
- - Similar to actually raising your hand in a face-to-face classroom, you can check to see if there is someone who wants to ask a question, or simply ask if people understood your explanation, etc.
- ### Emoji
- - Emojis are used for expressing feelings such as “Interesting” or “Happy”.
- - Since it will automatically disappear in 10 seconds after it appears, high real-time response can be expected.
+ [Zoom](/en/zoom/) > [Usage in Zoom Meeting](/en/zoom/usage/) > Reactions (Raise hand & Emoji) Feature
+ # Zoom’s Reactions (Raise hand & Emoji) Feature
+ ## What is the “React” feature
+ In Zoom, there are various methods other than speaking or sending chat messages when responding to the hosts or speakers. There are five methods: “Effect”, “Emoji”, “Non-verbal feedback”, “Raise hand”, and “Be right back”.
+ ## Using the “React” Feature
+ The following reactions are available in Zoom. ![](/_astro/zoom_each_reaction_button_pc_number.webp)
+ ### ①Effect
+ - This feature lets you display animated emojis and stickers on your video pane during a meeting.
+ - It is available when your video is on, helping liven up the session with multiple stickers floating up from the bottom or identical emojis overlapping and growing larger.
+ ### ②Emoji
+ - Emojis are used to express feelings such as “Amazing” or “Happy”.
+ - Since emojis disappear automatically 10 seconds after they appear, they are well suited to quick, real-time responses.
  - Participants can easily send reactions to enliven the atmosphere without using video or chat.
- ### Non-verbal feedback
- - This is used to provide feedback to speakers, such as “Yes”, “No”, “Slower” and “Faster”.
- ## [For Participants] How to send reactions
+ ### ③Non-verbal feedback
+ - This is used to provide feedback to speakers, such as “Yes”, “No”, “Slow down”, “Speed up”, and “I’m away”.
+ ### ④Raise hand
+ - This is used as an alternative to physically raising your hand in the face-to-face classroom.
+ - Just as you would raise your hand in a face-to-face classroom, you can use this feature to see if anyone has a question or to check whether everyone understood your explanation.
+ ### ⑤Be right back
+ - This feature lets you notify other participants when you need to step away briefly during a meeting.
+ ## [For participants] How to send reactions
  ### On PC
- - Select “Reactions” from the toolbar at the bottom of the screen (if the “Reactions” button is not visible on the screen, click on the “More” button at the bottom right corner to find the items of “Reactions”).![](/_astro/1_fig_zoom_usage_reaction.webp)
- - Choose the reaction you want from the menu displayed at the top of the toolbar.![](/_astro/2_fig_zoom_usage_reaction.webp)
+ - Select “React” from the toolbar at the bottom of the screen (if the “React” button is not visible on the screen, click on the “More” button at the bottom right corner to find the items of “React”). ![](/_astro/zoom_reaction_button.webp)
+ - Choose the reaction you want from the menu displayed at the top of the toolbar. ![](/_astro/zoom_each_reaction_button_pc.webp)
  ### On smartphones or tablets
- - Select “More” from the toolbar at the bottom of the screen.![](/_astro/3_fig_zoom_usage_reaction.webp)
- - Choose the reaction you want from the menu displayed above the toolbar.![](/_astro/4_fig_zoom_usage_reaction.webp)
- ## [For participants] How to remove the Reaction
- You can remove the Reaction by clicking on the current displayed reaction (e.g., Lower Hand) button located above the toolbar at the bottom of the screen.![](/_astro/5_fig_zoom_usage_reaction.webp)
- However, emojis cannot be manually removed (they will disappear automatically in 10 seconds after it first appears).
- ### Differences in Behavior between “Raised hand”, “Non-verbal feedback” and “Emoji”
- The “Raised hand” and the “Non-verbal feedback” will not disappear unless the participants or host removes them manually. In contrast, the “emoji” will disappear automatically after 10 seconds.
- ## [For all] How to Check the Reaction
- Select the “Participants” from the toolbar at the bottom of screen, the reaction will be displayed next to the listed participant’s name.![](/_astro/6_fig_zoom_usage_reaction.webp)
- Additionally, it will also appear in the upper left corner of the participants’ video screen section.![](/_astro/7_fig_zoom_usage_reaction.webp)
- ## [For hosts] More Detailed Information
- ### Managing the Reactions as hosts
- - Hosts can remove the reactions of specific participants and all participants all at once.
-   - If a participant uses the “Raised Hand”, you can lower their hand by selecting “Participants” from the toolbar at the bottom of the screen, hovering over their name and clicking “Lower Hand”.
-   - To clear the reactions of all participants at once, click on “Participants” followed by “Clear All Feedback” in this order.
- - The number above each reaction icon shows how many participants have clicked on that icon.
- ### Enabling Reactions in Hosted Meetings
- - In meetings that you host, you can choose whether or not to enable each of the “emoji” and “Non-verbal feedback” among the reactions. By default, both are enabled.
+ - Select “More” from the toolbar at the bottom of the screen. ![](/_astro/zoom_details_button_mobile.webp)
+ - Select the … icon displayed at the top. ![](/_astro/zoom_each_reaction_button_mobile.webp)
+ - Choose the reaction you want from the menu displayed above the toolbar. ![](/_astro/zoom_each_reaction_button_mobile_details.webp)
+ ## [For participants] How to remove the reactions
+ You can remove a reaction by clicking the currently displayed reaction button (e.g., “Lower hand”) located above the toolbar at the bottom of the screen. ![](/_astro/zoom_reaction_putting_down_hand.webp)
+ You can remove Non-verbal feedback, Raise hand, and Be right back by clicking the active reaction button again, but you cannot remove Effects and emojis manually.
+ ## [For all] How to check the reactions
+ Select “Participants” from the toolbar at the bottom of the screen, and the reaction will be displayed next to the participant’s name in the list. ![](/_astro/zoom_reaction_list.webp)
+ It will also appear in the upper left corner of each participant’s video. ![](/_astro/zoom_reaction_video.webp)
+ ## [For hosts] More detailed information
+ ### Managing the reaction as hosts
+ - Hosts can remove reactions from specific participants or from all participants at once.
+   - If a participant raises their hand, you can lower their hand by selecting “Participants” from the toolbar at the bottom of the screen, hovering over their name, and clicking “Lower hand”. ![](/_astro/zoom_host_lower_hands.webp)
+   - To clear all reactions from participants at once, click “Participants”, “More”, and then “Clear all feedback”. ![](/_astro/zoom_host_delete_feedback.webp)
+ - The number next to each reaction icon shows how many participants have clicked on that icon. ![](/_astro/zoom_reaction_number.webp)
+ ### Enabling reactions in hosted meetings
+ - In meetings that you host, you can choose whether or not to enable the “Emoji” among the reactions. By default, it is enabled.
  - You can select the types of emojis from either “All emojis” or “Selected emojis”. If you choose “Selected emojis”, the participants will be able to express their reactions using only the six standard emojis.
- - How to enable or disable:
-   - Sign in Zoom following the steps of [“Sign-in Methods for Zoom”](/en/zoom/signin/#app).
-   - Click on “Config” and then click “Settings ([https://u-tokyo-ac-jp.zoom.us/profile/setting](https://u-tokyo-ac-jp.zoom.us/profile/setting)).”![](/_astro/8_fig_zoom_usage_reaction.webp)
-   - Click on “Meeting” and then click “In Meeting (Basic)”.![](/_astro/9_fig_zoom_usage_reaction.webp)
-   - Choose to enable “Non-verbal feedback” and “Meeting reactions” respectively (Note: the “emoji” feature may be referred to as “Meeting reactions” or “Reactions in meetings” etc.).![](/_astro/10_fig_zoom_usage_reaction.webp)
+ - How to enable:
+   - Access the [Zoom Settings page](https://u-tokyo-ac-jp.zoom.us/profile/setting) in your web browser. ![](/_astro/zoom_reaction_host_setting.webp)
+   - Click on “Meeting” and then click “In Meeting (Basic)”. ![](/_astro/zoom_reaction_meeting_basic_settings.webp)
+   - Enable “Meeting reactions”. (Note: the “emoji” feature may be referred to as “Meeting reactions” or “Reactions in meetings”) ![](/_astro/zoom_reaction_activate_from_browser.webp)
  ## [For participants] More detailed information
- ### Setting of the Skin Tone for Reactions
- You can set up skin tone that you desire for your Reactions in Zoom.
- #### On pc
- - Sign in to Zoom following the steps of “[Signing in from the Zoom App](/en/zoom/signin/#app)”.
- - Click “Settings” after you click on the picture of your profile in the upper right.
- - Select the “General” tab and then select your preferred skin tone from the “Skin tone” of “Reactions”.
+ ### Setting of the skin tone for reactions
+ You can set the skin tone you prefer for your reactions in Zoom.
+ #### On PC
+ - Sign in to Zoom following the steps of “[Signing in from the Zoom App](./../../signin/#app)”.
+ - Click your profile picture in the upper right, then click “Settings”.
+ - Select the “General” tab and then select your preferred skin tone from the “Skin tone” under “React”.
  #### On smartphones or tablets
  - Open the Zoom app.
- - Select the “More” tab and then tap “Meetings”.
- - Select your preferred skin tone from the “Reaction - Skin Tone” in “GENERAL”.
- ### Gesture Recognition Feature
- - In Zoom, there is a feature that recognizes when a participant makes a hand gesture continuously for more than a certain amount of time and then automatically displays the reactions of “Raised hand” / “Lower Hand” and “Yes” (👍).
- - Hand gesture recognition feature is available when you are a Zoom client on a computer, and you have enabled the hand gesture recognition feature and have your video turned on.
- - Enable / disable can be set up by each participant in one of the following ways.
-   - Enable from the upper right button of “Reactions” in the toolbar at the bottom.![](/_astro/11_fig_zoom_usage_reaction.webp)
-   - Click on the profile picture at the top right and then click “Settings”. Then select the “General” tab and then turn on “Hand gesture recognition”.![](/_astro/12_fig_zoom_usage_reaction.webp)
+ - Tap the setting icon and then select “Meetings”.
+ - Select your preferred skin tone from the “Reaction skin tone”.
+ ### Hand gesture recognition feature
+ - In Zoom, there is a feature that recognizes when a participant makes a hand gesture continuously for more than a certain amount of time and then automatically triggers reactions such as “Raise hand”, “Lower hand” and “Yes” (👍).
+ - The hand gesture recognition feature is available when you use the Zoom client on a computer, and you have enabled the hand gesture recognition feature and have your video turned on.
+ - Each participant can enable it as follows.
+   - Click the upward arrow (^) button at the top right of “React” in the bottom toolbar, and select “Reaction settings”. ![](/_astro/zoom_reaction_activate_gesture_from_lower_belt.webp)
+   - Turn on “Use hand gestures to activate reactions”. ![](/_astro/zoom_reaction_activate_gesture_from_setting.webp)
```

[← 一覧へ](<../README.md>)
