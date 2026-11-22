# Zoomミーティングで参加希望者に登録を求める

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更なし | [`/zoom/create_room/registration/`](<https://utelecon.adm.u-tokyo.ac.jp/zoom/create_room/registration/>) | [`src/pages/zoom/create_room/registration/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/a3694c6f7650f0db8e2cb380af477507a339751c/src/pages/zoom/create_room/registration/index.mdx>) |
| English | 変更 | [`/en/zoom/create_room/registration/`](<https://utelecon.adm.u-tokyo.ac.jp/en/zoom/create_room/registration/>) | [`src/pages/en/zoom/create_room/registration/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/a3694c6f7650f0db8e2cb380af477507a339751c/src/pages/en/zoom/create_room/registration/index.md>) |

## English

```diff
  # Request Participants to Register for Zoom Meetings
  The participant registration feature of Zoom sets the system up so that it requires prospective participants to register in advance so that only those who have registered can attend the meetings.
- The meeting host creates a registration link using this feature. Subsequently, the host sends the relevant link to prospective participants and asks them to complete the registration procedure. Prospective participants who wish to attend the meeting are required to access the registration page provided by the host and complete the registration procedure. Prospective participants who register are automatically approved to join the meeting on completing the procedure and receive a confirmation email containing an individualised link. It is not possible to join the meeting unless you complete the registration procedure and obtain the link.
+ The meeting host creates a registration link using this feature. Subsequently, the host sends the relevant link to prospective participants and asks them to complete the registration procedure.
+ Prospective participants who wish to attend the meeting are required to access the registration page provided by the host and complete the registration procedure.
+ Prospective participants who register are automatically approved to join the meeting on completing the procedure and receive a confirmation email containing an individualized link. It is not possible to join the meeting unless you complete the registration procedure and obtain the link. However, this does not apply if registration is enabled later for an already scheduled meeting ([see below](#change-to-register)).
  The host can check what information has been entered on the registration form by the prospective participants. There is an option that allows the host to manually decide whether or not to approve the participation of a prospective participant who has completed the registration procedure.
  ## Basic Usage
  Here, we will explain how the host creates a meeting where the participant registration feature is enabled and how the participants register in advance and how they attend the meeting.
  ### When Creating a New Meeting Requiring Participant Registration
- - Please go to the [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser and click on “Schedule a Meeting”.
+ - Please go to the [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser and click on “Schedule a Meeting”. ![](/_astro/ZoomMeetingPage.webp)
  - On the next screen, please switch on the “Required” checkbox for “Registration”. ![](/_astro/MustRegisterCheckOn.webp)
  - Please click on the “Save” button at the bottom.
- - Please inform prospective participants of the “Registration Link” shown below. ![](/_astro/RegisterLink.webp)
- - Prospective participants can perform the necessary registration procedures through the “Registration Link”. Participants who have completed the registration procedure will automatically receive a confirmation email containing the individualised link.
- ※To individually decide whether a prospective participant will receive a confirmation email or not, please use the “Manual Approval” option mentioned below.
+ - Please inform prospective participants of the “Registration Link” shown on the next screen. ![](/_astro/RegisterLink.webp)
+ - Prospective participants can perform the necessary registration procedures through the “Registration Link”. Participants who have completed the registration procedure will automatically receive a confirmation email containing the individualized link.
+ ※To individually decide whether to approve a prospective participant or not, please use the “[Manual Approval](#manual-approval)” option mentioned below.
  ### Enabling the Participant Registration Feature in an Already Created Meeting (Not Recommended)
  You can change a meeting that did not require participant registration to one that requires after it has been scheduled. However, this is not recommended because if the participants have the original link instead of the registration link created after the host has applied this change, they will be able to attend the meeting without completing the registration procedure.
+ If you want to require registration, please create a new meeting by following the steps in “[When Creating a New Meeting Requiring Participant Registration](#create-must-register-meeting)” and share the new registration link.
  - Please go to the [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
  - When you hover the mouse over the meeting which you wish to enable the participant registration feature, the “Edit” button will be displayed on the right side. Please click on this button. ![](/_astro/ChangeToRegister.webp)
  ⋯
  - Please click on the “Registration Link” informed by the host.
  - The screen shown in the figure will be displayed. Please enter your information in the entry fields and click on the “Register” button below. In the email address field, enter your own email address. Members of the University of Tokyo should enter their UTokyo Account (10-digit Common ID) followed by @utac.u-tokyo.ac.jp, e.g. 0123456789@utac.u-tokyo.ac.jp. ![](/_astro/RegistrationForm_new.webp)
- - Once approved by the host, a confirmation email will be sent to the entered email address. An individualized link required to attend the meeting will be provided in the confirmation email. Since this link is assigned individually to registered prospective participants, please make sure not to leak it to others or lose it.
+ - Once you complete registration (or, if manual approval is enabled, once the host approves you), a confirmation email will be sent to the entered email address. An individualized link required to attend the meeting will be provided in the confirmation email. Since this link is assigned individually to registered prospective participants, please make sure not to leak it to others or lose it.
  - On the day of the meeting, please click on the join link to attend the meeting.
  #### If You Are Unable to Register for UTokyo Member Restricted Zoom Meetings
  In spite of being a member of the University of Tokyo, if you cannot register for a meeting restricted to UTokyo members, please check the following. If participant registration is open to external participants as well, this step is not necessary.
- - You have not entered your UTokyo Account: Please enter your UTokyo Account (10-digit Common ID＋@utac.u-tokyo.ac.jp).
- - You have never signed in to Zoom with your Zoom account of the University of Tokyo： If you have never logged into your account of the University of Tokyo before, it is possible that you cannot register for Zoom meetings restricted to UTokyo Member. In such cases, please perform the registration procedure again after signing in following the [Sign-in Methods for Zoom](/en/zoom/signin/).
+ - You have not entered your email address in the format 0123456789@utac.u-tokyo.ac.jp: Please enter your UTokyo Account (10-digit Common ID+ @utac.u-tokyo.ac.jp).
+ - You have never signed in to Zoom with your Zoom account of the University of Tokyo： If you have never logged into your account of the University of Tokyo before, it is possible that you cannot register for Zoom meetings restricted to UTokyo Member. In such cases, please perform the registration procedure again after signing in following the [Sign-in Methods for Zoom](./../../signin/).
  ※For Hosts: This problem may occur when the “Require authentication to join” option is enabled.
  ## ”Require authentication to join” Option
- Here, we will explain the “Require authentication to join” option, which allows you to restrict registration in advance to UTokyo members. This is an option that only prospective participants having specific email addresses can register in advance. By setting so that only participants who have a UTokyo Account which have u-tokyo.ac.jp at the end, assigned to members of the University of Tokyo, can attend, you can restrict “Participant Registration” to UTokyo members only.
+ Here, we will explain the “Require authentication to join” option, which allows you to restrict registration in advance to UTokyo members. When this option is enabled, prospective participants who open the registration link must be signed in to a Zoom account with the specified domain. If you set the domain to u-tokyo.ac.jp, only UTokyo members can register.
  - Please go to the [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser and click on “Schedule a Meeting”.
  - On the following screen, please switch on the “Required” checkbox for “Registration”.
  - Then, on the same screen, please switch on the “Require authentication to join” checkbox. ![](/_astro/OnlyVerifiedUserCheckOn.webp)
- - Then select “大学アカウントとしてサインイン (Sign in with university account)” from the dropdown menu just below.
- - Please ensure that the field further down in the menu is “*.u-tokyo.ac.jp”. If not, please click on next “Edit” to change it. ![](/_astro/OnlyVerifiedUserDomain.webp)
+ - Then select “Sign-in with UTokyo Account” from the dropdown menu just below.
+ - Please ensure that the field further down in the menu is “*.u-tokyo.ac.jp”. If not, please click “Edit” next to it to change it. ![](/_astro/OnlyVerifiedUserDomain.webp)
  - Click on the “Save” button at the bottom.
- - Please inform the prospective participants of the “Registration Link” displayed on the next screen and guide prospective participants to enter their UTokyo Account (10-digit Common ID+ @utac.u-tokyo.ac.jp), e. g. 0123456789@utac.u-tokyo.ac.jp in the email address field. ![](/_astro/RegisterLink.webp)
- ※If the email addresses of prospective participants are not in the format of 0123456789@utac.u-tokyo.ac.jp, you may still be able to register in the Zoom system (if you have the Zoom account with u-tokyo.ac.jp at the end). However, because using the UTokyo Account (10-digit Common ID+@utac.u-tokyo.ac.jp) as the Zoom account is standard at the University of Tokyo, please enter it in the format of 0123456789@utac.u-tokyo.ac.jp.
+ - Please inform the prospective participants of the “Registration Link” displayed on the next screen and guide prospective participants to enter their UTokyo Account (10-digit Common ID+ @utac.u-tokyo.ac.jp), e.g. 0123456789@utac.u-tokyo.ac.jp in the email address field. ![](/_astro/RegisterLink.webp)
+ ※If the email addresses of prospective participants are not in the format of 0123456789@utac.u-tokyo.ac.jp, you may still be able to register in the Zoom system (if you have the Zoom account with u-tokyo.ac.jp at the end). However, because using the UTokyo Account (10-digit Common ID+ @utac.u-tokyo.ac.jp) as the Zoom account is standard at the University of Tokyo, please enter it in the format of 0123456789@utac.u-tokyo.ac.jp.
  ## Resending Confirmation Email
  Here, we will explain how to resend a confirmation email to registered prospective participants. This method allows you to resend the confirmation email as many times as needed to registered prospective participants. This is useful when you receive inquiries from prospective participants who have completed the registration procedure, such as “I lost the confirmation email” or “Please send the confirmation email again”.
  - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
- - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting registered by the prospective participants to whom you want to resend the confirmation email. ![](/_astro/ResendMailChooseMeeting.webp)
- - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
+ - Your scheduled meetings will be displayed as a list. Click the name of the meeting for which you want to resend the confirmation email. ![](/_astro/ResendMailChooseMeeting.webp)
+ - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/ResendMailRegisterTab.webp)
  - Please click on the “View” button located to the right of “Manage Registrants”. ![](/_astro/ResendMailShowList.webp)
  - The list of the meeting registrants will be displayed.
- - Click on the checkbox for the registrant to whom you want to resend the confirmation email, and click on the “Resend Confirmation Email” button. ![](/_astro/ResendMailResend.webp)
- ※If you have set up manual approval (as described below), you can only resend the confirmation email to prospective participants who are listed in the “Approved” list.
+ - Click on the checkbox for the registrants to whom you want to resend the confirmation email, and click on the “Resend Confirmation Email” button. ![](/_astro/ResendMailResend.webp)
+ ※If you have set up [manual approval](#manual-approval), you can only resend the confirmation email to prospective participants who are listed in the “Approved” list.
  ## Other Options
  Using Zoom’s participant registration feature allows you to accomplish the following.
  ⋯
  - View the information entered on the registration page by prospective participants.
  - Ask for registration in advance for recurring meetings.
- - Close registration after the scheduled end time has passed.
+ - Close registration after the scheduled end date has passed.
  - Display original banners or logos on the registration website.
  ### Manual Approval
  ⋯
  - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
  - Your scheduled meetings are displayed as a list. Please click on the name of the meeting for which you want to enable the manual approval option. ![](/_astro/ManualChooseMeeting.webp)
- - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
+ - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/ManualRegisterTab.webp)
  - Click on the “Edit” button on the right of “Registration Options”. ![](/_astro/ManualEditOption.webp)
- - On the displayed screen, please select “Manually Approve”. ![](/_astro/ManualApplied.webp)
- - Click on the “Save All” button. ![](/_astro/ManualAccepted.webp)
+ - On the displayed screen, please select “Manually Approve”. ![](/_astro/ManualEditSelect.webp)
+ - Click on the “Save All” button.
  #### Participant Approval
  Here, we will explain how to individually approve participants who have completed the registration procedure.
  - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
- - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting for which you want to check the registered prospective participants. ![](/_astro/ManualChooseMeeting.webp)
- - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
+ - Your scheduled meetings will be displayed as a list. Click the name of the meeting for the registrant you want to approve. ![](/_astro/ManualChooseMeeting.webp)
+ - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/ManualRegisterTab.webp)
  - Please click on the “Edit” button on the right of the “Manage Registrants” section. ![](/_astro/ManualManage.webp)
  - A list of prospective participants who have completed the registration procedure will be displayed in the “Pending Approval” list on the screen. ![](/_astro/ManualApplied.webp)
  ⋯
  Here, we will explain how a host can deny the participation of a prospective participant who has completed the registration procedure. The denied prospective participants will receive a “Registration Denial Email” indicating that their participation has been denied, rather than a confirmation email with the join link.
  - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
- - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting for which you want to check the registered prospective participants. ![](/_astro/ManualChooseMeeting.webp)
- - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration” and “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
+ - Your scheduled meetings will be displayed as a list. Click the name of the meeting for the registrant you want to deny. ![](/_astro/ManualChooseMeeting.webp)
+ - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration” and “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/ManualRegisterTab.webp)
  - Click on the “Edit” button on the right of the “Manage Registrants” section. ![](/_astro/ManualManage.webp)
  - A list of prospective participants who have completed the registration procedure will be displayed in the “Pending Approval” list on the displayed screen. ![](/_astro/ManualApplied.webp)
  - Click on the checkbox on the left of the prospective participants you want to reject and click on the “Deny” button. ![](/_astro/ManualRejected.webp)
- - The screen for “Send Registration Denial Email” will be displayed. Enter the message you want to convey to the rejected prospective participant, and click on “Send”. The rejected prospective participant will receive the registration rejection email that contains what you enter here. ![](/_astro/ManualRejectedMessage.webp)
+ - The screen for “Send Registration Denial Email” will be displayed. Enter the message you want to convey to the rejected prospective participant, and click on “Send” button. The rejected prospective participant will receive the registration rejection email that contains what you enter here. ![](/_astro/ManualRejectedMessage.webp)
  ※The list of rejected prospective participants can be viewed in the “Denied” list.
- If you accidentally refused a prospective participant whom you wished to approve, you can undo the denial procedure by following steps and approve their participation.
+ ##### Approval Procedure for Accidentally Denied Registrants
+ If you accidentally refused a prospective participant whom you wished to approve, you can undo the denial procedure by following the steps and approve their participation.
  - Please open the “Denied” list. ![](/_astro/ManualRejectedList.webp)
  - Click on the checkbox on the left of the prospective participant you wish to approve, and click on the “Approve” button.
  ⋯
  - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting for which you want to customize the fields in the form. ![](/_astro/FormChooseMeeting.webp)
  - Meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
- - Click on the “Edit” button on the right of the “Manage Registrants” section. ![](/_astro/FormEditOption.webp)
+ - Click on the “Edit” button on the right of the “Registration Options” section. ![](/_astro/FormEditOption.webp)
  - You can add predefined questions to the form by the following steps.
    - On the displayed screen, please select the “Questions” tab. ![](/_astro/FormQuestionnaireTab.webp)
  ⋯
    - To make an answer to the question mandatory, please switch on the checkbox in the “Required” column on the right.
  - You can add original questions to the form using the following steps.
-   - On the displayed screen, please select the “Questions” tab.． ![](/_astro/FormQuestionnaireTab.webp)
+   - On the displayed screen, please select the “Questions” tab. ![](/_astro/FormQuestionnaireTab.webp)
    - Click on “Add Question”. ![](/_astro/FormQuestionnaireAddOriginal.webp)
    - Enter your custom question in the top text box. ![](/_astro/FormQuestionnaireOriginalQuestion_new.webp)
  ⋯
    - Please confirm that your custom question is displayed on the following screen. If you wish to edit a previously created customized question, please click on the pen icon displayed on the right. If you wish to delete an original question, click on the trash can icon.
  - Click on the “Save All” button.
- ### Viewing the Information Entered on the Registration Page by Prospective Participants.
+ ### Viewing the Information Entered on the Registration Page by Prospective Participants
  Here, we will explain how to view and confirm the information that prospective participants entered in the form on the registration page.
- #### How to confirm the answers for each Registered Prospective Participants
+ #### How to confirm the answers for each Registered Prospective Participant
  Here, we will explain how to view the answers provided by a specific participant
  - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
  - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting for which you want to view the answers of the registrants. ![](/_astro/ViewChooseMeeting.webp)
- - Meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
+ - Meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/ViewRegisterTab.webp)
  - Click on the “View” button on the right of the “Manage Registrants” section. If manual approval has been enabled, an “Edit” button will be displayed. ![](/_astro/ViewManage.webp)
  - A list of prospective participants who have completed the registration procedure will be displayed.
  - Click on the name of the prospective participant whose answers you wish to view and confirm.
  - The information entered by the prospective participant will be displayed.
- #### How to Retrieve a List of Answers
- Here, we will explain how to retrieve a list of answers.
- - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
- - Select “Reports” from the menu. ![](/_astro/ViewReportMenu.webp)
- - Select the “Usage Reports” tab.
-   ※The “Usage Reports” tab is usually selected by default. ![](/_astro/ViewReportStatus.webp)
- - Click on “Meeting and webinar registrations”. ![](/_astro/ViewReportMeeting.webp)
- - A list of meetings will be displayed. Find the meeting for which you want to view the summary, and click on the “Generate” button on the right. ![](/_astro/ViewReportSelect.webp)
- - You will see options for “All Registrants”, “Approved Registrants”, and “Denied Registrants”. Please select the option that best suits the participants for whom you wish to generate the summary. ![](/_astro/ViewReportWho.webp)
- - Once you select that, the summary will be automatically generated adn downloaded.
+ #### How to Retrieve a Registrant Report
+ Here, we will explain how to retrieve a registrant report.
+ - Open the [Zoom Profile page](https://u-tokyo-ac-jp.zoom.us/profile) in your web browser.
+ - Go to “Reports” and select the “Usage reports” tab. ![](/_astro/ViewReportStatus.webp)
+ - Click “Meeting and webinar registrations”. ![](/_astro/ViewReportMeeting.webp)
+ - A list of meetings will be displayed. Find the meeting you want to view the report for, and click “Generate” on the right. Next, select the registrants you want to include in the report from “All registrants”, “Approved registrants”, or “Denied registrants”. ![](/_astro/ViewReportWho.webp)
+ - Click “Report queue”. ![](/_astro/ViewReportQueue.webp)
+ - Find the meeting you want to view the results for, and click the download button on the right. ![](/_astro/ViewReportDownload.webp)
+ - A CSV file will be downloaded.
  ### Require Advance Registration for Recurring Meetings from Prospective Participants
- Here, we will explain how to use the registration feature for recurring meetings. If you use the registration feature for an already created recurring meeting, please follow the steps from Step 1. If you are creating a new recurring meeting, stay on the meeting creation screen and continue from Step 5. For more information on how to create a recurring meeting, please refer to “[Scheduling Recurring Zoom Meetings](/en/zoom/create_room/date_and_time/)”.
+ Here, we will explain how to use the registration feature for recurring meetings. If you use the registration feature for an already created recurring meeting, please follow the steps from Step 1. If you are creating a new recurring meeting, stay on the meeting creation screen and continue from Step 4. For more information on how to create a recurring meeting, please refer to “[Detailed Date and Time Settings for Zoom Meetings](./../date_and_time/)”.
  - Please go to [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
- - Your scheduled meetings will be displayed as a list. Please click on the name of the recurring meeting for which you want to enable the registration feature. You can click on any of the meeting instances. It does not matter which one you select. ![](/_astro/RegularChooseMeeting.webp)
- - Click on the “Edit” button. ![](/_astro/RegularEditButton.webp)
- - The “Edit Recurring Meeting” screen will be displayed. Click on the “Edit Entire Series” button.
+ - A list of your scheduled meetings will be displayed. Hover over the recurring meeting for which you want to enable registration, and click Edit. You can select any occurrence. ![](/_astro/RegularEditButton.webp)
+ - The “Edit Recurring Meeting” screen will be displayed. Click on the “Edit Entire Series” button. ![](/_astro/RegularWholeMeeting.webp)
  - Click on the “Required” checkbox for “Registration”. ![](/_astro/RegularChangeToRegister.webp)
  - Once you click on the “Required” checkbox, three options will appear. Please select one.
  ⋯
    - Attendees register once and can choose one or more occurrences to attend – prospective participants can select which session they want to register for.
  - Click on the “Save” button.
- ### Close Registration After the Scheduled End Time
- Here, we will explain how to prevent accepting registrations after the scheduled end time has passed.
+ ### Close Registration After the Scheduled End Date
+ Here, we will explain how to prevent accepting registrations after the scheduled end date has passed.
  - Please go to the [Zoom meeting page](https://u-tokyo-ac-jp.zoom.us/meeting/) in your web browser.
- - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting for which you want to prevent accepting the registration procedure after the scheduled end time has passed. ![](/_astro/DeadlineChooseMeeting.webp)
- - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/FormRegisterTab.webp)
+ - Your scheduled meetings will be displayed as a list. Please click on the name of the meeting for which you want to prevent accepting the registration procedure after the scheduled end date has passed. ![](/_astro/DeadlineChooseMeeting.webp)
+ - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Please select the “Registration” tab. ![](/_astro/DeadlineRegisterTab.webp)
  - Click on the “Edit” button on the right of the “Registration Options” section. ![](/_astro/DeadlineEditOption.webp)
  - Click on the “Close registration after meeting date” checkbox. ![](/_astro/DeadlineCheckOn.webp)
  ⋯
  - Your scheduled meetings will be displayed as a list. Click on the name of the meeting for which you want to add banners or logos to the registration page. ![](/_astro/DesignChooseMeeting.webp)
  - The meeting information will be displayed. You will see a row of tabs at the top, such as “Registration”, “Email Settings”, etc. Select the “Branding” tab. ![](/_astro/DesignBrandingTab.webp)
- - Please upload images for the banner and/or the logo. If they are uploaded normally, the banner images will be displayed.
+ - Please upload images for the banner and/or the logo. If they are uploaded normally, the images of the banner and/or the logo will be displayed.
  - The banner and/or the logo will be displayed on the registration page.
```

[← 一覧へ](<../README.md>)
