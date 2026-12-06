# Linux 開発環境を利用する

| 言語 | 状態 | 公開ページ | ソース |
|---|---|---|---|
| 日本語 | 変更 | [`/eccs/chromeos/linux/`](<https://utelecon.adm.u-tokyo.ac.jp/eccs/chromeos/linux/>) | [`src/pages/eccs/chromeos/linux/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/3581f60307fecce98b66472dc54b9470cbf0b8ec/src/pages/eccs/chromeos/linux/index.mdx>) |
| English | 変更 | [`/en/eccs/chromeos/linux/`](<https://utelecon.adm.u-tokyo.ac.jp/en/eccs/chromeos/linux/>) | [`src/pages/en/eccs/chromeos/linux/index.mdx`](<https://github.com/utelecon/utelecon.github.io/blob/3581f60307fecce98b66472dc54b9470cbf0b8ec/src/pages/en/eccs/chromeos/linux/index.mdx>) |

## 日本語

```diff
  Linux 開発環境は，デバイスのストレージ容量が不足するなどの理由で自動的に削除されることがあります．不要になった場合などは，次の手順で手動で削除することもできます．
  - メニューバーのTerminalアイコンを押してください．
- - Linuxセクションの「管理」を押してください． ![](/_astro/uninstall-01-settings.drawio.webp)
- - 設定の一番下にある「Linux 開発環境を削除」の「削除」を押してください．
+ - Linuxセクションの「管理」を押してください．
+ - 設定の一番下にある「Linux 開発環境を削除」の「削除」を押してください． ![](/_astro/uninstall-01-settings.drawio.webp)
  - 確認画面でもう一度「削除」を押してください． ![](/_astro/uninstall-02-confirm.drawio.webp)
  ### バックアップと復元
  ⋯
  環境のバックアップを取得できます．バックアップはGoogle ドライブ・OneDrive・ローカルに保存できます．初回設定直後の開発環境であってもバックアップは800MB程度あるので，保存先の容量に注意してください．
  - メニューバーのTerminalアイコンを押してください．
- - Linuxセクションの「管理」を押してください． ![](/_astro/backup-01-linux-settings.drawio.webp)
- - 「バックアップと復元」を押してください． ![](/_astro/backup-02-backup-restore.drawio.webp)
- - 「バックアップ」を押してください．
+ - Linuxセクションの「管理」を押してください．
+ - 「バックアップと復元」を押してください． ![](/_astro/backup-01-linux-settings.drawio.webp)
+ - 「バックアップ」を押してください． ![](/_astro/backup-02-backup-restore.drawio.webp)
  - 保存先を指定するウィンドウが開くので，保存先を選んで「保存」を押してください． ![](/_astro/backup-03-save-dialog.drawio.webp)
  - バックアップが完了するまでお待ちください．バックアップファイルの横にマークが出て，進捗状況がわかります． ![](/_astro/backup-05-saved-file.webp)
```

## English

```diff
- タイトル: linux | utelecon
- 説明: Table of Contents: ...
+ タイトル: Using the Linux Development Environment | utelecon
+ 説明: Table of Contents: Overview; Important Notes; How to Use; If the Linux Development Environment Fa...
  
- [ECCS](/en/eccs/) > [chromeos](/en/eccs/chromeos/) > linux
- # linux
- This page is currently under construction. Until this page is officially published, please refer to the [ECCS2026 provisional manual(in Japanese)](https://docs.google.com/document/d/1ItPQcUj0EvydwHecoS87hN5l3eGbGz8k5nrenW2RXE8/edit?usp=sharing) for basic usage instructions.
- The [ECCS System Usage Seminar](/notice/2026/0326-eccs-seminar) will be held on Thursday, March 26, 2026, from 14:30 for faculty members, teaching assistants, and PC room administrators who use the Educational Campuswide Computing System (ECCS) equipment for in-person or hybrid classes. Those who wish to attend should register using the form on the page. The presentation materials and video will be made available to University members only after the seminar.
- Please note that ECCS2021, which had been in operation since March 2021, has already ceased operations, and ECCS2026 will begin operations in March 2026. For more details, please refer to [About the Educational Campus-wide Computing System (ECCS2026)](/notice/2025/eccs2026-announcement/) (in Japanese).
+ [ECCS](/en/eccs/) > [chromeos](/en/eccs/chromeos/) > Linux
+ # Using the Linux Development Environment
+ ## Overview
+ ChromeOS provides a Linux virtual environment called the “Linux development environment”. The environment runs Debian Linux, and the standard setup does not support other Linux distributions. Since root privileges are available, you can install and use a wide range of applications with relatively few restrictions.
+ ![](/_astro/setup-debian-version.webp)
+ The versions of the environment and applications described on this page are those available at the time of writing (October 2026). Versions may vary depending on when you set up the environment.
+ ## Important Notes
+ - The Linux development environment is stored locally on each device. It may be deleted if the device runs low on storage space or for other reasons, so be sure to back up your environment.
+ - If you plan to use the Linux development environment in a class, please consider that some students may use their own devices. You may also want to consider alternatives such as Google Colab (available online), Windows Subsystem for Linux (WSL), or macOS.
+ - The Linux development environment is not identical to a standard Linux installation and has certain limitations, including the following:
+   - Hardware-accelerated video processing, such as hardware encoding and decoding, is not available.
+   - Images from the camera cannot be accessed.
+   - Support for USB devices is limited. Many USB devices, including security keys, may not work, although some Android devices are supported.
+ ## How to Use
+ ### Starting
+ #### Initial Setup
+ - Click the Terminal icon on the menu bar. ![](/_astro/setup-01-shelf-terminal.webp)
+ - In the “Linux” section of Terminal, click “Set up”. ![](/_astro/setup-02-terminal-linux-settings.webp)
+ - In the window that opens, click “Set up” under “Linux development environment”. ![](/_astro/setup-03-settings-developer.webp)
+ - Click “Next”. ![](/_astro/setup-04-welcome.webp)
+ - Choose a Linux username and disk size, then click “Install”.
+   - By default, the username is set to the local part of your ECCS Cloud Email address (the part before @).
+   - The default disk size is 10 GB, but you can change it later in Settings. ![](/_astro/setup-05-username-disk.webp)
+ - Wait for the installation to complete (approximately one minute). Once the installation is complete, the Terminal will open automatically, and the Linux development environment will be ready to use.
+   ![](/_astro/setup-06-installing.webp)![](/_astro/setup-07-terminal-ready.webp)
+ #### Second Use and Beyond
+ - Click the Terminal icon on the menu bar to open Terminal.
+ - Click “penguin”. The Linux development environment you previously set up will start. ![](/_astro/relaunch-terminal-penguin.webp)
+ Once you have set up the Linux development environment, you can immediately reuse it on the same device without repeating the setup process. However, if you use a different device or remove the environment from the same device, you will need to set it up again. However, you can restore your previous environment if you have saved a backup using the procedure described in [Backup and Restore](#backup-and-restore).
+ ### Shutting Down
+ Right-click the Terminal icon on the menu bar and select “Shut down Linux”.
+ ![](/_astro/shutdown-menu-shutdown.webp)
+ Shutting down the Linux development environment does not delete it. However, the environment may be deleted if the device runs low on storage space due to use by other users.
+ Note that running sudo shutdown -h now in Terminal does not shut down the Linux development environment properly. We recommend using the procedure described above.
+ ### Restarting
+ To restart the Linux development environment, shut it down and then start it again.
+ Running sudo reboot in Terminal does not restart the Linux development environment properly. We recommend using the procedure described above.
+ ### Removing
+ The Linux development environment may be automatically deleted if the device runs low on storage space or for other reasons. You can also remove it manually if you no longer need it, by following these steps:
+ - Click the Terminal icon on the menu bar.
+ - In the “Linux” section, click “Manage”.
+ - At the bottom of the Settings page, click “Remove” under “Remove Linux development environment”. ![](/_astro/uninstall-01-settings.webp)
+ - Click “Delete” again in the confirmation screen. ![](/_astro/uninstall-02-confirm.webp)
+ ### Backup and Restore
+ You can back up your Linux development environment to Google Drive or another storage location. Backups can be used to restore the environment on a different device or to share the same environment with other users.
+ #### Backing Up
+ You can create a backup of your Linux development environment and save it to Google Drive, OneDrive, or local storage. Even a newly installed environment requires approximately 600 MB of storage for a backup, so make sure the destination has sufficient storage capacity.
+ - Click the Terminal icon on the menu bar.
+ - In the “Linux” section, click “Manage”.
+ - Click “Backup & restore”. ![](/_astro/backup-01-linux-settings.webp)
+ - Click “Backup”. ![](/_astro/backup-02-backup-restore.webp)
+ - In the window that opens, select a destination for the backup file and click “Save”. ![](/_astro/backup-03-save-dialog.webp)
+ - Wait for the backup to complete. An indicator next to the backup file shows the progress. ![](/_astro/backup-05-saved-file.webp)
+ #### Restoring
+ You can restore your Linux development environment from a backup. Note that restoring a backup will replace your existing Linux development environment, deleting its current contents. If the Linux development environment has not yet been set up on the device, you must complete the [initial setup](#first-setup) first.
+ - Click the Terminal icon on the menu bar.
+ - In the “Linux” section, click “Manage”.
+ - Click “Backup & restore”.
+ - Click “Restore”.
+ - In the window that opens, select the backup file and click “Open”. ![](/_astro/backup-06-restore-pick-file.webp)
+ - Click “Restore” again in the confirmation screen. ![](/_astro/backup-07-restore-confirm.webp)
+ - Wait for the restoration to complete. A notification in the bottom-right corner of the screen shows the progress.
+ - Do not use the existing Linux development environment while the restoration is in progress, as doing so may cause the restoration to fail.
+ ### Sharing Folders
+ You can share folders between ChromeOS and the Linux development environment to transfer files/exchange data between them.
+ #### Accessing Linux Folders from ChromeOS
+ You can access the home directory (/home/username) of your Linux development environment through the ChromeOS Files app. No additional setup is required, but the Linux development environment must be running to access its files.
+ ![](/_astro/share-from-chromeos-01-linux-files.webp)
+ To display hidden files, such as those whose names begin with a period (.), click the three-dot menu (⋮) in the upper-right corner of the Files app and enable “Show hidden files”.
+ ![](/_astro/share-from-chromeos-02-show-hidden.webp)
+ #### Accessing ChromeOS Folders from Linux
+ You can access ChromeOS folders from the Linux development environment by sharing them through the Files app. You can share not only local folders but also folders stored in Google Drive or OneDrive. Follow these steps:
+ - In the Files app, right-click the folder you want to share with Linux and select “Share with Linux”. ![](/_astro/share-from-linux-01-share-folder.webp)
+ - The shared folder will be mounted under /mnt/chromeos in the Linux development environment and will become accessible from Linux. ![](/_astro/share-from-linux-02-manage-share.webp)
+ - To stop sharing a folder, open the Settings app, go to “Linux development environment” > “Manage shared folders”, and click the ”×” button next to the folder you want to stop sharing. ![](/_astro/share-from-linux-03-shared-folders-settings.webp)
+ ### Using GUI Applications
+ You can also use graphical user interface (GUI) applications in the Linux development environment. Though both Wayland and X Window System are both supported for graphical display, some applications may not work properly.
+ ### Installing Applications
+ #### Using the Command Line
+ You can use the sudo apt install command to install packages available for Debian, including applications distributed as .deb files.
+ For example, to install Visual Studio Code, download the .deb file from the official website and run the following command:
+     sudo apt install ./code_1.114.0-1775036290_amd64.deb
+ You can also download Linux binaries directly and place them in the Linux development environment to run applications. However, some applications may require additional libraries, and others may not work because of differences in system architecture.
+ #### Using a GUI
+ You can install applications through a GUI by installing the GNOME Software application and PackageKit.
+ - First, run the following command to install GNOME Software and PackageKit:
+       sudo apt install -y gnome-software gnome-packagekit && sudo apt update
+ - Once the installation is complete, “Software”, “Packages”, and “Package Updater” will appear under “Linux apps”. ![](/_astro/apps-01-launcher-linux-apps.webp)
+ - When you launch the “Software” application, a window similar to the one shown below will appear.
+   ![](/_astro/apps-02-gnome-software.webp)![](/_astro/apps-03-software-categories.webp)
+ - You can install a variety of applications by category.
+ ### Network Access
+ The Linux development environment can access the internet through ChromeOS. You can also access development web servers running in Linux from ChromeOS by opening an address such as http://localhost:8000/ in your browser.
+ ## If the Linux Development Environment Fails to Start
+ The Linux development environment may fail to start if you try to launch it while a restoration is in progress or if it was not shut down properly. If this happens, try shutting down the environment using the procedure described in [Shutting Down](#shutdown), then start it again. This may resolve the issue.
+ ## References
+ For more information about how the Linux development environment works and its technical specifications, see the official documentation below.
+ - [Linux on ChromeOS | Google for Developers](https://developers.google.com/chromeos/app-development/develop?hl=en)
+ - [Add apps and extensions - Chromebook Help](https://support.google.com/chromebook/topic/3415446?hl=en)
```

[← 一覧へ](<../README.md>)
