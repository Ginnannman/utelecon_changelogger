# Zoomのレポート機能を使って出席を管理する

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更なし | [`/zoom/misc/report/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/misc/report/>) | [`src/pages/zoom/misc/report/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/zoom/misc/report/index.md>) |
| English | 変更 | [`/en/zoom/misc/report/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/misc/report/>) | [`src/pages/en/zoom/misc/report/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/e14a356abfc78abcb657afdf0d220d1bfae6127c/src/pages/en/zoom/misc/report/index.md>) |

## English

```diff
- タイトル: Managing Attendance of Zoom Meeting | utelecon
- 説明: Table of Contents: ...
+ タイトル: Managing Attendance Using Zoom Reports | utelecon
+ 説明: Table of Contents: Viewing a Report; Downloading a Report as a CSV File; What to Do if a Particip...
  
  [Zoom](/en/zoom/) > Managing Attendance
- # Managing Attendance of Zoom Meeting
- Using the report function of Zoom, you can see a list of participants and their respective join/leave time. You can use it to manage attendance.
- - After the Zoom meeting ends, sign in to Zoom and go to Reports ([https://zoom.us/account/report](https://zoom.us/account/report)) from the bottom left menu.
- - Click “Usage”.
- - (If the meeting you want to manage is not listed,) specify a date range using the “From” and “To” function, and press “Search”.
- - Click “Participants” of the corresponding meeting to see the names of participants, their respective join time, leave time, duration (minutes), and email addresses if they signed into their accounts.
+ # Managing Attendance Using Zoom Reports
+ The Zoom “Reports” feature allows the host to obtain a list (report) of meeting participants, including their names, email addresses, join times, and leave times. You can use this feature to manage the attendance of participants.
+ No prior settings or procedures are required to use this feature.
+ ## Viewing a Report
+ This section explains how to view a report that lists information about meeting participants.
+ - Open [Zoom’s Reports page](https://u-tokyo-ac-jp.zoom.us/account/report?isPersonal=true#/usageReports) in your web browser.
+ - Click “Meeting and webinar history”. ![](/_astro/ReportFirststep.webp)
+ - Find the meeting for which you want to obtain a report. Set the “From” and “To” dates so that the date of the target meeting falls within the range and click “Search”. Only the meetings held within the specified period will be displayed. ![](/_astro/ReportShowlist.webp)
+ - Click the number displayed in the “Participants” column. ![](/_astro/ReportSelectmeeting.webp)
+ - The names of the participants, their join times, leave times, and durations will be displayed, as well as their email addresses if they signed in with their Zoom accounts. ![](/_astro/ReportReport.webp)
+ Note: You cannot obtain reports for meetings in which you were a co-host or an alternative host.
+ ## Downloading a Report as a CSV File
+ This section explains how to download the contents of a report as a CSV file.
+ - Follow the steps in “[Viewing a Report](#viewing-a-report)” up to the last step.
+ - Check the “Export with meeting data” checkbox. ![](/_astro/ReportExport.webp)
+ - Click “Export”.
+ - A CSV file containing the contents of the report will be downloaded.
+ ## What to Do if a Participant’s Record Is Lost During a Meeting
+ This section explains what to do when a participant’s attendance record drops out partway through a meeting in the report, even though the participant did not intend to leave.
+ If a participant changes their display name during the meeting, or if their connection is interrupted, they are treated as having left the meeting at that point, and the leave time is recorded. After that, a new attendance record is created when the participant changes their name or rejoins the meeting.
+ Whether the two attendance records, before leaving and after rejoining, belong to the same participant can be determined in some cases but not in others.
+ - If the participant is signed in to Zoom: The participant’s email address is displayed in the “Email” column of “Participants”. Even if the participant changes their display name during the meeting, you can identify them as the same person if the email addresses are the same.
+ - If the participant is not signed in to Zoom: The “Email” column of “Participants” is blank, so you cannot identify them as the same person by email address. If the participant changes their name during the meeting, it is recorded as if a person with the old display name left and a person with the new display name joined, so you may not be able to identify them as the same person.
+ To prepare for such situations, you may need to take measures such as allowing participants to check their own attendance status.
+ ## Preventing Attendance Fraud (Proxy Attendance)
+ This section explains how to manage attendance using the email addresses individually assigned to members of the University of Tokyo, and how to prevent other students from impersonating participants (so-called “proxy attendance”).
+ To manage attendance using email addresses, restrict participation in the meeting to participants who are signed in to their University of Tokyo Zoom accounts. By doing so, the email addresses individually assigned to members of the University of Tokyo will be recorded in the report, which prevents impersonation. For instructions on how to restrict participation to those signed in to their University of Tokyo Zoom accounts, please refer to “[Requiring Authentication to Join a Zoom Meeting](/en/zoom/create_room/auth/)”.
+ However, if participants are not yet accustomed to signing in with their university accounts (especially at the beginning of the semester), we recommend turning this setting off. For the approach to these settings, please also refer to “[Restricting Access to Zoom Meeting Rooms for Online Classes](/en/faculty_members/zoom_access_control/)”.
```

[← 一覧へ](<../README.md>)
