# Zoomミーティングでチャットを使う

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更なし | [`/zoom/usage/chat/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/usage/chat/>) | [`src/pages/zoom/usage/chat/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/0063dc4de593b7f0acf153885f07db7c7c573026/src/pages/zoom/usage/chat/index.mdx>) |
| English | 変更 | [`/en/zoom/usage/chat/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/usage/chat/>) | [`src/pages/en/zoom/usage/chat/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/0063dc4de593b7f0acf153885f07db7c7c573026/src/pages/en/zoom/usage/chat/index.mdx>) |

## English

```diff
  #### Activating the Chat Feature
  The procedure for activating the chat feature is as follows.
- - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](../../signin/)”, and open “Settings”. ![](/_astro/Zoomwebportal.webp)
+ - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](./../../signin/)”, and open “Settings”. ![](/_astro/Zoomwebportal.webp)
  - Select the “Meeting” tab. ![](/_astro/Webportal_meeting.webp)
- - In “In Meeting (Basic)”, turn on the “Meeting chat” item. ![](/_astro/chat_on.webp)
+ - Under “In Meeting (Basic)”, turn on the “Meeting chat” item. ![](/_astro/chat_on.webp)
  #### Setting the Scope of the Chat Feature
  As shown in the image below, you can restrict the recipients to whom participants can send chats by using the pull-down menu on the same screen as the “[Activating the Chat Feature](#activate)”. Regardless of the pull-down menu setting, the host and co-hosts can send chats to all participants as long as the chat feature is enabled. This restriction can also be changed during a meeting from the pull-down menu at the top of the chat panel. ![](/_astro/pulldown.webp)
  ⋯
  - Everyone: Allows participants to send chats to everyone in the meeting.
  - Everyone and anyone directly: Allows participants to send private messages individually to any participant.
-   - This option appears when you enable “[Selecting Recipients](#select)” introduced below.
+   - This option appears when “Meeting chat - Direct messages” under “In Meeting (Basic)” is turned on. ![](/_astro/allow_direct_message.webp)
  #### Allowing the Copying or Manual Saving of Chats
  Enabling the “Allow users to copy or save chats from the meeting” item on the same screen as “[Activating the Chat Feature](#activate)” allows meeting participants to copy or manually save chats. The host can also select the scope of permission for copying and manually saving chats from “Host and co-hosts”, “Everyone”, or “Only users in your account”.
  ⋯
  - Enter your message and click the send icon (paper plane icon) to send it. ![](/_astro/send.webp)
  #### Changing the Format
- Allows you to change the format of the chat you send. Specifically, you can make the text bold, add underlines, or create bulleted lists.
- ##### Following the Procedure
+ You can change the format of the chat you send. Specifically, you can make the text bold, add underlines, or create bulleted lists.
+ ##### Steps
  - Click the “Chat” icon at the bottom of the screen during a meeting to open the chat input field.
    - If the “Chat” icon is not on the screen, click the “More” button in the bottom right to reveal the “Chat” item.
  ⋯
  - Select the format you wish to apply. The image below shows an example of changing the format. ![](/_astro/format_kind.webp)
  #### Replying to Messages
- Allows you to reply to messages sent by yourself or other participants. Replying also automatically creates a thread below the original message, which allows you to organize the chat field by topic.
- ##### Following the Procedure
+ You can reply to messages sent by yourself or other participants. Replying also automatically creates a thread below the original message, which allows you to organize the chat field by topic.
+ ##### Steps
  - Click the “Chat” icon at the bottom of the screen during a meeting to open the chat list.
    - If the “Chat” icon is not on the screen, click the “More” button in the bottom right to reveal the “Chat” item.
  ⋯
  - Click the reply icon.
  - Enter your text and send it. ![](/_astro/howtoreply.webp)
- - Creates a thread and displays the reply at the bottom right of the original message. ![](/_astro/reply_display.webp)
+ - A thread is created, and replies appear at the bottom right of the original message. ![](/_astro/reply_display.webp)
  #### Saving Chats Locally Manually
- Allows you to save the contents of the chat panel as a text file. However, to copy or manually save chats, the host must enable the “Allow users to save chats from the meeting” item on the Zoom web portal. Note that chats in meetings you host can be saved automatically without manually saving them every time. Refer to “[Saving Chats Locally Automatically](#auto-save)” for details on automatic saving. Also, refer to “[Saving Chats Automatically to the Cloud](#cloud-save)” if you wish to save them to the cloud.
- ##### Following the Procedure
+ You can save the contents of the chat panel as a text file. However, to copy or manually save chats, the host must enable the “Allow users to copy or save chats from the meeting” item on the Zoom web portal. Note that chats in meetings you participated in as a host (or co-host) can be saved automatically without manually saving them every time. Refer to “[Saving Chats Locally Automatically](#auto-save)” for details on automatic saving. Also, refer to “[Saving Chats Automatically to the Cloud](#cloud-save)” if you wish to save them to the cloud.
+ ##### Steps
  - Click ”…” at the top of the chat screen and select “Save chat”. ![](/_astro/savechat.webp)
- - Creates a destination folder and a .txt file recording the chat, and saves them locally (e.g., on your PC). The save location is the same as for local recording. You can check it from “Settings” → “Recording” → “Local recording storage” in the Zoom app. ![](/_astro/where_to_save.webp)
+ - A folder and a .txt file containing the chat log are created and saved locally (e.g., on your PC). The save location is the same as for local recording. You can check it from “Settings” → “Recording” → “Local recording storage” in the Zoom app. ![](/_astro/where_to_save.webp)
  ## Using Advanced Features
  This section explains the configuration methods and operating procedures for various features to utilize the chat feature in Zoom.
  Please note that if you change settings during a meeting, the changes will not be applied unless you end the meeting and start it again. Also, some features may not be available if the version of your Zoom app is outdated. Update Zoom to the latest version regularly.
- ### Using Features Configurable in In Meeting (Basic)
+ ### Using Features Configurable under “In Meeting (Basic)”
  The activation of most chat-related features can be configured from the “In Meeting (Basic)” item on the web portal. This section explains the basic configuration procedures and operating procedures for chat-related features that can be configured from “In Meeting (Basic)”.
  #### Configuring Basic Settings
- - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](../../signin/)”, and open “Settings”. ![](/_astro/Zoomwebportal.webp)
+ - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](./../../signin/)”, and open “Settings”. ![](/_astro/Zoomwebportal.webp)
  - Select the “Meeting” tab. ![](/_astro/Webportal_meeting.webp)
- - In “In Meeting (Basic)”, toggle the ON/OFF switch for the feature you wish to configure. ![](/_astro/meeting_basic.webp)
+ - Under “In Meeting (Basic)”, toggle the ON/OFF switch for the feature you wish to configure. ![](/_astro/meeting_basic.webp)
  #### Deleting Chats
- If the host enables “Allow participants to delete messages in meeting chat”, it allows participants in the meeting to delete chats they have sent. Also, if this feature is enabled, it allows the host and co-hosts to delete chats sent by any participant.
- ##### Following the Procedure
+ If the host enables “Allow participants to delete messages in meeting chat”, participants can delete chats they have sent. Also, if this feature is enabled, the host and co-hosts can delete chats sent by any participant.
+ ##### Steps
  - Click the ”…” icon below your sent message on the chat screen.
  - Select “Delete”.
  ⋯
  ![](/_astro/howtodelete.webp)
  #### Editing Messages
- If the host enables “Allow participants to edit messages in meeting chat”, it allows participants to edit their own messages sent during the meeting. It allows you to add or modify messages, or change the format after sending the message.
- ##### Following the Procedure
+ If the host enables “Allow participants to edit messages in meeting chat”, participants can edit their own messages sent during the meeting. You can add or modify messages, or change the format after sending the message.
+ ##### Steps
  - Click the ”…” icon below your sent message on the chat screen.
  - Select “Edit”.
  ⋯
  ![](/_astro/edit.webp)
  #### Sending Screenshots
- If the host enables “Enable the Screenshot feature in meeting chat”, it allows participants to send screenshots of an entire window or a selected area of their screen in the chat during a meeting.
- ##### Following the Procedure
+ If the host enables “Enable the Screenshot feature in meeting chat”, participants can send screenshots of an entire window or a selected area of their screen in the chat during a meeting.
+ ##### Steps
  - Click the “Chat” icon at the bottom of the screen during a meeting to open the chat list.
    - If the “Chat” icon is not on the screen, click the “More” button in the bottom right to reveal the “Chat” item.
  ⋯
  - Return to the chat screen and click the send button. ![](/_astro/send_screenshot.webp)
  #### Using Emojis in Chat
- If the host enables “Allow participants to use emojis in meeting chat”, it allows meeting participants to send emojis directly in the chat. The host can select the emojis that participants can send from “All emojis” or “Selected emojis”.
+ If the host enables “Allow participants to use emojis in meeting chat”, meeting participants can send emojis directly in the chat. The host can select the emojis that participants can send from “All emojis” or “Selected emojis”.
  Using this feature enables you to express your intentions more easily than typing text.
- ##### Following the Procedure
+ ##### Steps
  - Click the emoji icon at the bottom of the chat screen. ![](/_astro/emoji_icon.webp)
  - Select the emoji you wish to send.
    - At this time, you can change the skin tone of the emoji to be sent in the “Skin tone” section at the bottom right of the emoji list.
- - Click the send icon. Sends the emoji as shown in the image below. ![](/_astro/emoji_sent.webp)
+ - Click the send icon. The emoji is sent as shown in the image below. ![](/_astro/emoji_sent.webp)
  #### Selecting Recipients
- Enabling “Meeting chat - Direct messages” allows the host to select the option that permits direct messages between participants in the pull-down menu for restricting chat recipients, which was explained in “[Activating the Chat Feature](#activate)”.
+ Enabling “Meeting chat - Direct messages” allows the host to select the option that permits direct messages between participants in the pull-down menu for restricting chat recipients, which was explained in “[Setting the Scope of the Chat Feature](#scope)”.
  Even with the default settings (where “Meeting chat - Direct messages” is disabled), direct messages can be sent between the host/co-hosts and participants. Enabling direct messages allows participants to send direct messages to each other regardless of whether the recipient is a host or co-host.
- ##### Following the Procedure
+ ##### Steps
  Select the destination for the direct message from “To” at the top of the chat input screen. Selecting “Meeting group chat” or “Everyone” makes the chat visible to everyone. ![](/_astro/direct_select.webp)
  Note that if you receive a direct message from a participant, the destination of your next chat automatically changes to that participant.
  ⋯
  Enabling “Meeting chat - Auto-save” automatically saves the chats of the meetings you participated in as a host (or co-host) locally after the meeting ends. It saves only the chats you exchanged, and does not save direct messages between other participants. Also, note that the creator of the meeting is not always the host. Refer to “[Saving Chats Automatically to the Cloud](#cloud-save)” if you wish to save them to the cloud.
  #### Sending Files
- Enabling “Send files via meeting chat” allows you to send files such as class materials directly in the chat. It allows you to configure settings for permitted file formats and maximum file sizes from the Zoom web portal as well.
- ##### Following the Procedure
+ Enabling “Send files via meeting chat” allows you to send files such as class materials directly in the chat. You can also configure settings for permitted file formats and maximum file sizes from the Zoom web portal as well.
+ ##### Steps
  - Click the file icon at the bottom of the chat screen.
  - Select the file you wish to send from your computer and click the send icon.
  ⋯
  There are also chat-related items on other settings screens of the Zoom web portal.
  #### Saving Chats Automatically to the Cloud
- Using the [Recording Zoom Meeting](../recording/) feature of Zoom meetings allows you to save chat contents not only locally (e.g., on your PC) but also to the Zoom cloud. It allows access to the saved chats only from the account of the room creator. Please be aware that you may not be able to access them even for meetings where you were the host, such as when the room creator and the host are different.
+ Using the [Recording Zoom Meeting](./../recording/) feature of Zoom meetings allows you to save chat contents not only locally (e.g., on your PC) but also to the Zoom cloud. Saved chats can be accessed only from the account of the meeting creator. Please be aware that you may not be able to access them even for meetings where you were the host, such as when the meeting creator and the host are different.
  ##### Configuring the Settings
- - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](../../signin/)”, and open “Settings”.
- - Select the “Recording” tab from the bar at the top of the screen. ![](/_astro/cloud_setting.webp)
+ - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](./../../signin/)”, and open “Settings”. ![](/_astro/Zoomwebportal.webp)
+ - Select the “Recording” tab. ![](/_astro/cloud_setting.webp)
  - In the “General” section, turn on the “Cloud recording” toggle, and check “Save chat messages from the meeting / webinar”. When you start cloud recording after this, it automatically saves the chat contents to the cloud. ![](/_astro/cloud_chat_save.webp)
  ##### Checking Chats Saved to the Cloud
  The following procedure allows you to download chat files saved to the cloud.
- - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](../../signin/)”, and open “Recordings & Transcripts”.
+ - Access the Zoom web portal in your browser by referring to “[Sign-in Methods for Zoom](./../../signin/)”, and open “Recordings & Transcripts”.
  - Open the “Cloud recordings” screen, select the relevant recording, and download the “Chat file”.
-   - Refer to the “[Recording Zoom Meeting](../recording/)” article for details on cloud recording.
-   - It allows you to share chat files saved via cloud recording with a link.
+   - Refer to the “[Recording Zoom Meeting](./../recording/)” article for details on cloud recording.
+   - You can share chat files saved via cloud recording with a link.
  ![](/_astro/cloud_chat_download.webp)
```

[← 一覧へ](<../README.md>)
