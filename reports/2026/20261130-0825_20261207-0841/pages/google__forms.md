# Googleフォーム

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/google/forms/`](<https://utelecon.adm.u-tokyo.ac.jp/google/forms/>) | [`src/pages/google/forms/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/3581f60307fecce98b66472dc54b9470cbf0b8ec/src/pages/google/forms/index.md>) |
| English | 変更 | [`/en/google/forms/`](<https://utelecon.adm.u-tokyo.ac.jp/en/google/forms/>) | [`src/pages/en/google/forms/index.md`](<https://github.com/utelecon/utelecon.github.io/blob/3581f60307fecce98b66472dc54b9470cbf0b8ec/src/pages/en/google/forms/index.md>) |

## 日本語

```diff
  - 収集した情報を，わかりやすく整理・分析することができる
  - 全ての過程において，共同で作業できる
- このページではフォームの作成・解答の基本的な流れや，フォームを編集する際の機能や設定について紹介します．なお手順についてはPCでの操作を前提としています．詳しい使い方や手順については，公式ヘルプを参照してください．
+ このページではフォームの作成・回答の基本的な流れや，フォームを編集する際の機能や設定について紹介します．なお手順についてはPCでの操作を前提としています．詳しい使い方や手順については，公式ヘルプを参照してください．
  Googleフォームは，ECCSクラウドメールのアカウント（東京大学のGoogleアカウント）で利用することができます．ECCSクラウドメールのアカウントで利用することで，フォームを学内構成員限定で公開することが可能となります．
  ## 活用できる場面
  ⋯
  - 質問の形式を設定してください．
    - より具体的な方法は「[フォームの質問の形式を選択する](https://support.google.com/docs/answer/7322334?hl=ja&ref_topic=6063584&sjid=2142759939340137168-NC#zippy=)」（公式ヘルプ）をご参照ください．
-   - ファイルをアップロードするタイプの解答選択肢は，共有ドライブに置かれているフォームでは使えないことに注意してください．
+   - ファイルをアップロードする形式の質問は，共有ドライブに置かれているフォームでは使えないことに注意してください．
  - 選択式の回答形式においては，選択肢の設定を行ってください．
  ### 手順3：公開・共有
  ⋯
  - 回答用リンクをコピーしてください．
    - 「URLを短縮」をオンにすることで，短いリンクとして共有することもできます．
- ![image4](/_astro/sharing-form-link.webp)
+ ![](/_astro/sharing-form-link.webp)
  ##### 編集者への共有
  フォームを編集するには，以下のいずれかの方法で編集権限を共有する必要があります．
  ⋯
  ### スプレッドシートに出力する
  得られた結果を，「スプレッドシートにリンク」のボタンからスプレッドシートに自動で出力されるように設定することもできます（すでに得られた回答もスプレッドシートに転記されます）．
- ![image6](/_astro/linking-spreadsheet.webp)
+ ![](/_astro/linking-spreadsheet.webp)
  スプレッドシート内にある機能を用いて回答を管理したい場合に便利です．また，スプレッドシート上で出力される収集した回答は自由に編集することができます．
  詳しくは，「[フォームの回答の保存先を選択する](https://support.google.com/docs/answer/2917686?hl=ja&ref_topic=6063592&sjid=18353895898968559699-NC)」（公式ヘルプ）をご参照ください．
  ⋯
  ここでは，フォームを編集しているときに便利な機能を説明します．
  下図中の数字は，以下の説明の番号と対応しています． ![質問編集画面の右側や下側にあるアイコンでできる機能を紹介しています．](/_astro/editing-form.webp)
- - 質問のインポート
-   - 「質問のインポート」ボタンからは，他のフォームにおける質問を再利用することができます．ボタンからアクセスし，インポートしたいフォーム，インポートしたい質問の順に選択してください．似たようなフォームを作成する場合など，既に参考にすることができる質問がある場合に作成の手間を省くことができます．
- - 質問の複製
+ - 質問をインポート
+   - 「質問をインポート」ボタンからは，他のフォームにおける質問を再利用することができます．ボタンからアクセスし，インポートしたいフォーム，インポートしたい質問の順に選択してください．似たようなフォームを作成する場合など，既に参考にすることができる質問がある場合に作成の手間を省くことができます．
+ - 質問を複製
    - 「質問を複製」ボタンからは，作成した質問を複製することができます．複製することで，既に作成した質問と似たような質問を作成する際に，1から作り始める必要がなくなります．
  - 画像，動画の挿入
    - 「画像を追加」「動画を追加」ボタンからは，フォームに写真や動画を挿入することができます．質問の内容を画像や動画で補足する際に便利です．
    - 類似の機能として，質問内や選択肢内に画像を挿入する機能もありますが，挿入する画像が質問や選択肢と直接関連するかどうかが異なります．質問内や選択肢内への画像挿入については，後述「[質問編集時の便利機能](#useful_features_for_question_editing) > 画像の挿入」をご参照ください．
- - セクションの追加
-   - 「セクションの追加」ボタンからは，質問をセクションと呼ばれる単位に分割することで，別々のページに表示したり，これまでの質問の回答によって異なる質問をしたりすることができます．
+ - セクションを追加
+   - 「セクションを追加」ボタンからは，質問をセクションと呼ばれる単位に分割することで，別々のページに表示したり，これまでの質問の回答によって異なる質問をしたりすることができます．
    - 質問の回答に応じたセクションの移動に関しては，後述「[質問編集時の便利機能](#useful_features_for_question_editing) > セクションへの移動」をご参照ください．
-   - 作成したセクションは場所を移動したり複製して再度利用することが可能です．また，セクションの削除や結合，順序の移動も可能です．「セクションを削除」ではセクションに含まれる質問も削除されるため，区切りとしてのセクションを削除したい場合は「上と結合」を選択してください．
+   - 作成したセクションは場所を移動したり複製したりすることができます．また，削除や結合，順序の移動も可能です．「セクションを削除」ではセクションに含まれる質問も削除されるため，区切りとしてのセクションを削除したい場合は「上と結合」を選択してください．
  ### 質問編集時の便利機能
  ここでは，フォームの編集の中でも，特に質問を編集しているときに便利な機能を説明します．
  ⋯
  ![](/_astro/form-setting-test.webp)
  - テストとして利用する
-   - 小テストなどにGoogleフォームを利用したいときは，設定タブの「テストにする」をオンにすることで，テストとして利用することができます．テスト機能を用いることで，各々の質問に対し配点と模範解答を設定し，それに基づいた成績を回答者に知らせる採点機能を利用することができるようになります．
+   - 小テストなどにGoogleフォームを利用したいときは，設定タブの「テストにする」をオンにすることで，テストとして利用することができます．テスト機能を用いることで，各質問に配点と正解を設定し，それに基づいた成績を回答者に知らせる採点機能を利用することができるようになります．
    - 回答後すぐに採点を行うかなどの採点のタイミング・結果の共有の方法などは場合に応じて選択することができます．
    - その他，適宜以下のサイトをご確認ください．
```

## English

```diff
  タイトル: Google Forms | utelecon
- 説明: Table of Contents: What is Google Forms?; Cases of Use; Basic Flow for Creating a Form; Step 4: C...
+ 説明: Table of Contents: What is Google Forms?; Use Cases; Basic Flow for Creating a Form; Step 4: Chec...
  
  [ECCS Cloud Email](/en/google/) > Google Forms
  # Google Forms
- This page explains how to use Google Forms. It also includes examples of anticipated case of use when used at the University of Tokyo.
+ This page explains how to use Google Forms. It also includes examples of anticipated use cases at the University of Tokyo.
  ## What is Google Forms?
  Google Forms is a tool that allows you to easily create forms and surveys to collect information. It features the following capabilities:
  ⋯
  This page introduces the basic workflow for creating and responding to forms, as well as the functions and settings available when editing them. Please note that the instructions provided here assume you are operating from a PC. For detailed usage and specific procedures, please refer to the official help.
  You can access Google Forms by using your ECCS Cloud Email account (the University of Tokyo’s Google account). By using your ECCS Cloud Email account, you can restrict form access to UTokyo members only.
- ## Cases of Use
+ ## Use Cases
  ### Using as a Survey Form
  This section introduces how to use Google Forms as a survey form. Please note that [UTOL](/en/utol/lecturers/surveys/) also offers similar features for conducting surveys within a class.
  ⋯
    - You can immediately check the response status of registered students.
    - You can immediately download grading data.
- If you wish to use grading features, please refer to the [Quiz Settings](#test-settings) section described later in this page.
+ If you wish to use grading features, please refer to the [Quiz Settings](#quiz_settings) section described later in this page.
  ## Basic Flow for Creating a Form
  This section introduces the general flow for creating a form. For more detailed information on usage, please refer to “[How to Use Google Forms](https://support.google.com/docs/answer/6281888?hl=en)” (official help) and the sections below “[Useful Features When Editing a Form](#useful_features_for_form_editing)” on this page.
  ⋯
  - Set the question format.
    - For more specific instructions, see “[Choose a type of question for your form](https://support.google.com/docs/answer/7322334?hl=en)” (official help).
-   - Please note that the file upload answer options cannot be used in forms stored on shared drives.
+   - Please note that file upload questions cannot be used in forms stored on shared drives.
  - For multiple-choice answer formats, configure the answer options.
  ### Step 3: Publish & Share
  This section explains how to publish a completed form so that others can respond, and how to share it for collaborative editing. Please also refer to “[Publish & share your form with responders](https://support.google.com/docs/answer/2839588?hl=en)” (official help).
- Please note that there are settings you should configure before publishing the form, such as settings for use as a test and for recording responses. Check the “[Form Settings](#form_settings)” section at the bottom of this page and configure as needed.
+ Please note that there are settings you should configure before publishing the form, such as settings for use as a quiz and for recording responses. Check the “[Form Settings](#form_settings)” section at the bottom of this page and configure as needed.
  #### Publishing the Form
  You can publish the form to accept responses by clicking the “Publish” button in the upper right of the page.
  ⋯
    - For detailed setup instructions, refer to “[Show questions based on answers](https://support.google.com/docs/answer/141062?hl=en)” (official help).
  - Shuffle Option Order
-   - The “Shuffle option order” button randomizes the order in which answer options are displayed. This can be useful for tests, where you may want different respondents to see options in a different order.
+   - The “Shuffle option order” button randomizes the order in which answer options are displayed. This can be useful for quizzes, where you may want different respondents to see options in a different order.
  - Response Validation ![](/_astro/editing-question-setting.webp)
    - For short answer or checkboxes questions, the “Response validation” button lets you set rules for responses (e.g., “Show an error if the value is not an integer”).
    - When processing collected responses, having a consistent format often makes data management easier. For example, if you require “half-width numbers” for an age question, respondents will be blocked from entering kanji numerals or full-width numbers, making response management far more efficient.
  - Add Images ![](/_astro/editing-question-photo.webp)
-   - To provide additional context for your questions, you can attach images to a question using the button on the right of the question text (a.), or to an answer option using the button on the right of the each option (b.).
+   - To provide additional context for your questions, you can attach images to a question using the button on the right of the question text (a.), or to an answer option using the button on the right of each option (b.).
    - When you insert images, the respondent view will look like this: images added next to the question text appear below the question, while images added next to an option appear above that option. ![](/_astro/editing-question-photo-result.webp)
  ## Form Settings
  This section introduces the settings available for your form.
- Switching to the “Settings” tab allows you to configure settings related to tests, responses, and question display.
- ### Test Settings
+ Switching to the “Settings” tab allows you to configure settings related to quizzes, responses, and question display.
+ ### Quiz Settings
  ![](/_astro/form-setting-test.webp)
- - Use as a Test
-   - If you want to use Google Forms for tests, you can enable this by turning on the “Make this a quiz” option. By using the quiz feature, you can assign point values and correct answers for each question. This allows you to utilize the grading functionality to share scores with respondents based on their answers.
+ - Use as a Quiz
+   - If you want to use Google Forms for quizzes, you can enable this by turning on the “Make this a quiz” option. By using the quiz feature, you can assign point values and correct answers for each question. This allows you to utilize the grading functionality to share scores with respondents based on their answers.
    - Depending on your needs, you can customize the grading options, such as choosing whether to release scores immediately after each submission or at a later time.
    - For more information, please refer to the following resources as needed.
  ⋯
    - Turning on “Show progress bar” displays a visual indicator of which section the respondent is currently on.
  - Shuffle Question Order
-   - Turning on “Shuffle question order” displays questions in a different order for each respondent, which can be useful for tests. Only questions within the same section are shuffled.
+   - Turning on “Shuffle question order” displays questions in a different order for each respondent, which can be useful for quizzes. Only questions within the same section are shuffled.
    - When editors review recorded responses, questions appear in their original order.
  - Show Summary of Responses
```

[← 一覧へ](<../README.md>)
