---
last_updated: 2026-12-17
version: 6.8.0
product_versions:
  windows: "1.1.1"
  ios: "1.4.1"
  android: "1.4.1"
  mac_os: "1.1.0"
generated_from: "dev-docs/specs/USER_MANUAL_SPEC.instructions.md"
---

# User Manual

## Overview

PlainTodoText is for people who want a graphical task list they can also read
and edit as UTF-8 plain text. Each task occupies one line of a todo.txt file.
Every PlainTodoText app adds, edits, completes, deletes, sorts, groups,
archives, and exports tasks through a graphical interface. There is no
command-line interface.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/windows/plain_todo/ui/gui/views/menu_bar/main_menu.py; platform/ios/plain_todo/ContentView.swift; platform/mac_os/plain_todo/Views/MainWindow.swift -->

| Platform | Status |
| --- | --- |
| Android | Released on Google Play, version 1.4.1. |
| Windows | Released on the Microsoft Store and GitHub, version 1.1.1. |
| iPhone | Released on the App Store as **PlainTodoText**, version 1.4.1. |
| Mac | Released on the App Store as **PlainTodoText**, version 1.0.0. |
<!-- Verified from: platform/android/app/build.gradle.kts; https://play.google.com/store/apps/details?id=com.plaintxtoffice.plaintodo; https://apps.apple.com/app/id6837185055; platform/mac_os/plain_todo.xcodeproj/project.xcproj -->

Every app can keep its tasks on the device or connect directly to Dropbox.
Android also opens a file you choose with the system file picker. The Windows
app works with a local file. iPhone supports app storage, a file imported
through Files, or the app's iCloud Drive location. The Mac app opens a file you
choose or the same iCloud Drive file as iPhone. Windows notes are separate local
data; they do not travel with your ordinary task file.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoStorage.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt; platform/windows/plain_todo/bootstrap.py; platform/windows/plain_todo/config/path_handler.py; platform/ios/plain_todo/Storage/TodoFileStore.swift; platform/ios/plain_todo/Storage/TodoStorage.swift; platform/mac_os/plain_todo/Storage/StorageController.swift -->

## Installation and Setup

### Check the requirements

| Platform | Verified requirements |
| --- | --- |
| Android | Android 8.0 or later. |
| Windows | 64-bit Windows 10 version 1809 or later, or Windows 11. Administrator approval to install. |
| iPhone | iOS 18.5 or later. The app target is configured for iPhone. |
| Mac | macOS 26.0 or later. |
| Direct Dropbox on any platform | Internet access, a Dropbox account, and an existing task file in Dropbox. PlainTodoText includes its app identity. |
<!-- Verified from: platform/android/app/build.gradle.kts [minSdk]; platform/windows/plain_todo/config/path_handler.py; platform/ios/plain_todo.xcodeproj/project.pbxproj; platform/mac_os/plain_todo.xcodeproj/project.xcproj [MACOSX_DEPLOYMENT_TARGET]; docs/DROPBOX.md -->

### Install on Android

1. Open
   [PlainTodoText on Google Play](https://play.google.com/store/apps/details?id=com.plaintxtoffice.plaintodo)
   on your Android device.
1. Tap **Install**.
1. Open the app and choose how to start, as described under
   [Choose a file on Android](#choose-a-file-on-android).

The app asks for no account and needs no permissions beyond
internet access, which is used only for an optional Dropbox connection.
<!-- Verified from: https://play.google.com/store/apps/details?id=com.plaintxtoffice.plaintodo; platform/android/app/src/main/AndroidManifest.xml -->

### Install on iPhone

1. Open
   [PlainTodoText on the App Store](https://apps.apple.com/app/id6837185055) on
   your iPhone. The App Store lists it as **PlainTodoText**.
1. Tap **Get**.
1. Open the app and choose how to start, as described under
   [Choose a file on iPhone](#choose-a-file-on-iphone).

The app asks for no account.
<!-- Verified from: https://apps.apple.com/app/id6837185055; dev-docs/store_listings/app_store.md -->

### Install on Mac

1. Open
   [PlainTodoText on the App Store](https://apps.apple.com/app/id6837185055) on
   your Mac. The App Store lists it as **PlainTodoText**. If you already have
   the iPhone app, the Mac app is the same App Store item.
1. Click **Get**.
1. Open the app and choose a task file, as described under
   [Choose a file on Mac](#choose-a-file-on-mac).

The app asks for no account. It can open only the files you choose and its own
folder in iCloud Drive.
<!-- Verified from: https://apps.apple.com/app/id6837185055; dev-docs/store_listings/mac_app_store.md; platform/mac_os/plain_todo.entitlements -->

### Install on Windows

You can get the same app from the Microsoft Store or as an installer from
GitHub. The Microsoft Store version is a paid download that helps support our
open source projects, and it updates automatically. The installer is available
at no cost.

#### Install from the Microsoft Store

1. Open
   [PlainTodoText on the Microsoft Store](https://apps.microsoft.com/detail/9N09CJ6V9JWB)
   on your PC.
1. Buy and install the app. Windows may ask you to sign in with your Microsoft
   account.
1. Open **PlainTodoText** from the Start menu. An empty task list opens, ready
   for your first task.

#### Install from GitHub

1. Open the
   [latest PlainTodoText release on GitHub](https://github.com/PlainTxtOffice/plain-todo-text/releases/latest)
   on your PC.
1. Under **Assets**, click `plain-todo-setup.exe` to download it.
1. Open the downloaded file and follow the steps: **Next**, **Next**, then
   **Install**.
1. When Windows asks for permission, check that the publisher is **Plain Text
   Office LLC**, then click **Yes**.
1. Open **PlainTodoText** from the Start menu. An empty task list opens, ready
   for your first task.

The installer adds the app for everyone who uses the PC.

#### Use or remove the app

PlainTodoText itself asks for no account. To use a task file you already have,
see [Choose a file on Windows](#choose-a-file-on-windows).

If you installed from the Microsoft Store, copy your task file to a folder of
your own, such as Documents, before you remove the app. Windows deletes the
app's data folder with it, including the default task file, notes, and settings.
Task files you keep in your own folders stay. If you used the installer, your
tasks and settings stay on the PC.

To remove the app, open **Settings > Apps > Installed apps** in Windows, find
**PlainTodoText**, and choose **Uninstall**.
<!-- Verified from: platform/windows/dev-docs/packaging/advanced_installer/plain-todo.aip; dev-docs/release_notes/windows-v1.1.0.md -->

### Choose your first task file

#### Choose a file on Android

1. On first launch, read **Choose how to start**.
1. Tap **Start with local todo.txt** to keep your list in the app's own
   storage. An empty list starts with three sample tasks that you can edit or
   delete.
1. Or tap **Import existing .txt file** and select your file in the system
   file picker.
1. After importing, **Link done.txt** asks where completed tasks should be
   archived. Choose **Select Existing done.txt**, **Create New done.txt**, or
   **Skip**.

Importing selects the file you chose as the working file; later changes are
saved directly to it. If you skip linking an archive, archived tasks are
stored in the app.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/FirstLaunchDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [seedStarterTasksIfNeeded]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt -->

#### Choose a file on Windows

1. Open **Edit > Settings...**.
1. Use **Browse...** beside **Todo file** to select an existing text file.
1. Click **Save**.
1. Restart PlainTodoText when prompted.

You do not need to choose a file to start: the app creates an empty `todo.txt`
in its own data folder the first time it opens. If a file you chose is later
missing, the app asks you to locate it.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/config/settings.py; platform/windows/plain_todo/ui/gui/views/root_window/window.py -->

#### Choose a file on iPhone

1. On first launch, choose local storage or **Import existing .txt file**.
1. For an existing list, select its file in the system picker.
1. If prompted to **Link done.txt**, choose **Select Existing done.txt**,
   **Create New done.txt**, or **Skip**.

Import selects the working file; later changes are saved directly to it. If you
skip linking an external archive, completed tasks use an archive in app storage.
<!-- Verified from: platform/ios/plain_todo/Views/FirstLaunchSheet.swift; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Storage/TodoFileStore.swift [archiveURL] -->

#### Choose a file on Mac

1. On first launch, read **Choose Your Task File**.
1. Click **Open an Existing todo.txt…** and choose your file, or click
   **Create a New todo.txt…** and choose where to keep it. Creating never
   replaces a file that is already there; an existing file is opened as it is.
1. When asked **Link a done.txt for completed tasks?**, click
   **Choose done.txt…** to pick or create the archive, or **Skip**.

The Mac app keeps no task list of its own: your tasks are always in the file
you chose, in iCloud Drive, or in Dropbox. The other two buttons, **Use iCloud
Drive** and **Connect to Dropbox…**, are described under
[Select iCloud storage on Mac](#select-icloud-storage-on-mac) and
[Connect Mac to Dropbox](#connect-mac-to-dropbox). macOS asks about `done.txt`
separately because the app may open only the files you pick. If you skip it,
archived tasks go to a `done.txt` in the app's own storage, and you can link
one later with **File > Link done.txt…**.
<!-- Verified from: platform/mac_os/plain_todo/Views/WelcomeView.swift; platform/mac_os/plain_todo/Views/FilePanels.swift [FileActions]; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [createFile]; platform/mac_os/plain_todo/Storage/StorageController.swift -->

### Connect directly to Dropbox

A direct connection is optional. It opens an existing task file in your Dropbox
account; it does not upload or move the list you are using. The
[Dropbox guide](DROPBOX.md) covers saving, reloading, archiving, and
disconnecting in detail.
<!-- Verified from: docs/DROPBOX.md -->

#### Connect Android to Dropbox

1. Tap the gear button to open **Settings**, then tap **Dropbox Connection…**.
1. Enter the **Dropbox todo file** and **Dropbox archive file**, for example
   `/documents/todo/todo.txt` and `/documents/todo/done.txt`. Use Dropbox
   paths starting with `/`, not a path on your device or a sharing link. The
   two files must be different.
1. Tap **Connect Dropbox…** and approve access in your browser. It returns to
   the app automatically.
1. The app checks the task file and opens it immediately.

To change the paths later, edit them and tap **Save File Paths**. To go back,
tap **Disconnect and use previous file**. This removes the saved connection from
the device first, then asks Dropbox to revoke its access, and restores your
previous file without deleting anything in Dropbox. If PlainTodoText cannot
reach Dropbox to remove its access, it says so and offers **Open Dropbox**,
which opens Dropbox's
[Connected apps](https://www.dropbox.com/account/connected_apps) page, where you
can remove PlainTodoText yourself.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/DropboxConnectionDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/api/dropbox/DropboxError.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoStorage.kt [connectDropbox, disconnectDropbox, takeRevokeFailure, DROPBOX_CONNECTED_APPS_URL]; platform/android/app/src/main/res/values/strings.xml [revoke_notice_message, revoke_notice_action] -->

The connection is encrypted with an Android Keystore key and kept in the app's
private storage. It is not written into task files or exports. There is no
offline queue or local copy of the Dropbox task file, so an internet
connection is required while connected.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxCredentials.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxTaskStore.kt -->

#### Connect Windows to Dropbox

1. Prepare an existing UTF-8 task file in Dropbox and choose a different archive
   path. For example, use `/documents/todo/todo.txt` and
   `/documents/todo/done.txt`.
1. Open **File > Dropbox Connection...**.
1. Enter the **Dropbox todo file** and **Dropbox archive file**.
   Use Dropbox paths, not a local synced-folder path or sharing URL.
1. Click **Connect Dropbox…** and approve access in your browser. It returns
   automatically and PlainTodoText verifies and saves the connection.
1. Restart PlainTodoText. If a path needs correction, edit it and click **Save**
   before restarting; sign-in is retained while the dialog stays open.

No API key or copied authorization code is needed. Connecting validates the
existing remote task file; it does not upload or move your local list.
The archive may be created on the first archive operation, but its parent
folder must exist.
<!-- Verified from: docs/DROPBOX.md; platform/windows/plain_todo/ui/gui/views/settings/dropbox_dialog.py -->

Dropbox credentials are stored in Windows Credential Manager. Settings contain
a credential reference, not the refresh token. Connect
again on each PC you use.
<!-- Verified from: docs/DROPBOX.md -->

To go back, choose **Disconnect and use local file** in the same dialog. This
removes the connection from the PC first, then asks Dropbox to revoke the app's
access. If PlainTodoText cannot reach Dropbox to do that, it says so and offers
**Open Connected Apps Page**, which opens Dropbox's
[Connected apps](https://www.dropbox.com/account/connected_apps) page, where you
can remove PlainTodoText yourself.
<!-- Verified from: platform/windows/plain_todo/application/dropbox_connection.py [disconnect_dropbox, REVOKE_FAILED_MESSAGE, CONNECTED_APPS_URL]; platform/windows/plain_todo/api/dropbox/client.py [revoke_access]; platform/windows/plain_todo/ui/gui/views/settings/dropbox_dialog.py [_offer_connected_apps_page] -->

#### Connect iPhone to Dropbox

1. Open **Settings > Dropbox Connection…**.
1. Enter the **Dropbox todo file** and **Dropbox archive file**, using the same
   paths on every device that shares the list.
1. Tap **Connect Dropbox…** and approve in the system browser. It returns
   automatically. The app checks the existing task file, then opens it
   immediately without moving or uploading your previous list.
1. To correct or change the paths after signing in, use **Save File Paths**.

The connection is stored in this device's Keychain. Task edits wait for the
server reply. A failed edit stays in the edit sheet; a failed addition keeps the
input text. If another device changed the file, or the result of a save is
uncertain, the app reloads the latest list; review it and reapply the intended
change if it is still missing. A save that never reached Dropbox leaves the
list unchanged. There is no offline queue or local mirror of the remote task
file.
<!-- Verified from: platform/ios/plain_todo/Views/DropboxConnectionSheet.swift; platform/ios/plain_todo/Storage/Dropbox/DropboxCredentials.swift; platform/ios/plain_todo/Storage/Dropbox/DropboxTaskStore.swift; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift [save]; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/ContentView.swift -->

Local-file and iCloud selection controls are disabled while directly connected.
To return, choose **Disconnect and use previous file** in the connection screen.
This removes the saved connection from the device first, then asks Dropbox to
revoke its authorization, and restores the previous file selection without
deleting Dropbox files. If PlainTodoText cannot reach Dropbox to remove its
access, the connection is still removed, and an alert titled
**Dropbox Access Not Removed** says so and offers
**Open Dropbox Connected Apps**, which opens Dropbox's
[Connected apps](https://www.dropbox.com/account/connected_apps) page. Keychain
credentials can survive app removal; disconnect before uninstalling to remove
the saved connection.
<!-- Verified from: platform/ios/plain_todo/Views/DropboxConnectionSheet.swift; platform/ios/plain_todo/Storage/TodoStorage.swift; platform/ios/plain_todo/Storage/Dropbox/DropboxRevokeNotice.swift -->

#### Connect Mac to Dropbox

1. Choose **File > Dropbox Connection…**, or open **Settings** and click
   **Dropbox**.
1. Enter the **Dropbox todo file** and **Dropbox archive file**, using the same
   paths on every device that shares the list. They start as
   `/documents/todo/todo.txt` and `/documents/todo/done.txt`.
1. Click **Connect Dropbox…** and approve access in the sign-in window. It
   returns to the app automatically. The app checks the existing task file,
   then opens it without moving or uploading your previous list.
1. To correct or change the paths after signing in, click **Save File Paths**.

The connection is saved in this Mac's Keychain. There is no offline queue: a
direct connection needs internet access, and if another device changed the file,
a save stops and the list reloads so you can review it. While connected, the
file commands for this Mac and iCloud Drive are unavailable. To go back, click
**Disconnect and Use Previous File**. This removes the saved connection from the
Mac first, then asks Dropbox to revoke its access, and returns to your previous
file without deleting anything in Dropbox. If PlainTodoText cannot reach Dropbox
to remove its access, the settings say so and show
**Open Dropbox Connected Apps**, which opens Dropbox's
[Connected apps](https://www.dropbox.com/account/connected_apps) page.
<!-- Verified from: platform/mac_os/plain_todo/Views/DropboxSettings.swift; platform/mac_os/plain_todo/Storage/StorageController.swift [disconnectDropbox]; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/SettingsView.swift [StorageSettings]; platform/mac_os/plain_todo/Dropbox/DropboxClient.swift; docs/DROPBOX.md -->

### Select iCloud storage on iPhone

1. Open **Settings** with the gear button.
1. Turn on **Sync with iCloud Drive**.
1. Check **File** and **Location** to confirm the working location.

This selects the app's iCloud `todo.txt`, creating an empty file if it does not
exist. It does not copy your current task list into that file. Turning the
setting off returns to the app's local file. If enabling fails, the previous
file remains selected.
<!-- Verified from: platform/ios/plain_todo/ContentView.swift [setICloudSync]; platform/ios/plain_todo/Storage/TodoFileStore.swift [configureICloudTodoFile]; platform/ios/plain_todo/Views/SettingsSheet.swift -->

### Select iCloud storage on Mac

1. Choose **File > Use iCloud Drive**, or click **Use iCloud Drive** on the
   first-launch screen or in **Settings > Storage**.
1. Check that the window's subtitle reads **iCloud Drive**.

This opens `todo.txt` in the app's Plain Todo folder in iCloud Drive, the same
file the iPhone app uses, creating an empty file if it does not exist. It does
not copy your current task list into that file. Archived tasks go to `done.txt`
in the same folder. If iCloud Drive is not available, the app says so and
keeps the file you were using.
<!-- Verified from: platform/mac_os/plain_todo/Storage/StorageController.swift [useICloud, ICloudContainer]; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Storage/TaskStore.swift [TaskStoreError] -->

## Starting the Program

### Open the Android app

Tap the **PlainTodoText** icon. The **Tasks** screen loads your list, and the
list reloads each time you return to the app. Every action saves as it occurs,
so there is nothing to save before leaving. Leave the app with the system Home
or Back gesture.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [commit, requestReload]; platform/android/app/src/main/res/values/strings.xml -->

### Open and close Windows

Open **PlainTodoText** from the Start menu.
<!-- Verified from: platform/windows/dev-docs/packaging/advanced_installer/plain-todo.aip -->

Choose **File > Exit** or close the window to quit. Unsaved editor changes
trigger **Save**, **Discard**, and **Cancel** choices. **Cancel** leaves the
window open; **Discard** abandons the editor changes.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/root_window/window.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py -->

### Open the iPhone app

Tap the installed app icon. The list reloads when the app becomes active.
Task actions save as they occur; the edit sheet uses **Save** and **Cancel**.
<!-- Verified from: platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/SettingsSheet.swift -->

### Open and quit the Mac app

Open **PlainTodoText** from the Applications folder or with Spotlight. The app
reopens the task file you used last. The list reloads when another app saves the
file and each time you return to PlainTodoText. Every action saves as it occurs;
the edit sheet uses **Save** and **Cancel**. Choose
**PlainTodoText > Quit PlainTodoText** to quit.
<!-- Verified from: platform/mac_os/plain_todo/PlainTodoApp.swift; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [start, fileChangedElsewhere]; platform/mac_os/plain_todo/Views/MainWindow.swift -->

## Getting Around

| Area | Android | Windows | iPhone |
| --- | --- | --- | --- |
| Task list | Tap a row to view the task; use its checkbox to toggle completion. The three-dot button, or a long press, opens **Complete** or **Uncomplete**, **View**, **Edit**, and **Delete**. | Select a row to edit; use its checkbox to toggle completion. | Tap a row to view the task; use its checkbox to toggle completion. A long press opens **Complete** or **Uncomplete**, **View**, **Edit**, and **Delete**. |
| Add tasks | Type into the box at the bottom and tap the plus button. | **+ Add Task** or **Edit > Add Task...** opens a separate dialog. | Type into the bottom input and tap the plus button. |
| Organization | **Sort** and **Group** buttons above the list. | **View > Sort By** and **View > Group By**. | **Sort** and **Group** menus above the list. |
| File location | The line under the add box shows the file name and task counts; **Settings** shows the file name and its location. | The editor shows **File Path**; the window title identifies Dropbox mode. | The footer shows the file name and task counts; **Settings** shows the full path and location. |
| Help | **Settings > User Guide** explains task syntax. **Send Feedback** is under the add box and in **Settings**. **About**, the last row of **Settings**, shows the app icon, name, and version, and links to **Website**, **Privacy Policy**, **Terms of Service**, **User Manual**, and **Send Feedback**. | **Send Feedback** is beside **+ Add Task** and in **Help** and **Edit > Settings...**. **Help > Privacy Policy** opens the privacy policy page. **Help > About** and **About** in **Edit > Settings...** open the About window with the app icon, name, and version, and links to **Website**, **Privacy Policy**, **Terms of Service**, **User Manual**, and **Send Feedback**. | **Settings > User Guide** explains task syntax and links to this manual. **Send Feedback** is under the file line and in **Settings**. **About**, the last row of **Settings**, shows the app icon, name, and version, and links to **Website**, **Privacy Policy**, **Terms of Service**, **User Manual**, and **Send Feedback**. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskRow.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/windows/plain_todo/ui/gui/views/menu_bar/main_menu.py; platform/windows/plain_todo/ui/gui/feedback.py; platform/windows/plain_todo/ui/gui/views/menu_bar/view_menu.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_editor.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py; platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/ui/gui/views/about/dialog.py; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/About.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/AppLinks.kt; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/TaskRowView.swift; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/Views/TodoTxtGuideSheet.swift; platform/ios/plain_todo/About.swift -->

On Android, open the gear button at the top right for **Settings**. Each row
shows the task exactly as it is written in the file, with color as a reading
aid: priorities and `key:value` tags in orange, projects in blue, contexts in
purple, and creation dates in gray. A due date of today or earlier is red and
bold with an exclamation mark, so it does not depend on color alone.
**Settings > Mark Overdue Tasks with a Symbol** turns the exclamation mark off;
overdue dates then stay red and bold. Completed tasks are gray and struck
through. TalkBack reads each task's priority, words,
projects, contexts, and due date instead of its todo.txt symbols, and offers
**Complete** or **Uncomplete**, **Edit**, and **Delete** as actions on the
task. When saving or loading takes more than a moment, a progress message
appears over the list.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt [BUSY_INDICATOR_DELAY_MILLIS]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskRow.kt [buildColoredTaskAnnotatedString]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskAccessibility.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/res/values/strings.xml [settings_overdue_symbol] -->

On iPhone, each row also shows the task as written in the file, with a checkbox
before it. Priorities and `key:value` tags are orange, projects blue, contexts
purple, and creation dates gray. A due date of today or earlier is red and bold
with an exclamation mark, so it does not depend on color alone.
**Settings > Mark Overdue Tasks with a Symbol** turns the exclamation mark off.
Completed tasks are gray. VoiceOver reads each task's priority, words, projects,
contexts, and due date instead of its todo.txt symbols. When saving or loading
takes more than a moment, a progress message appears over the list.
<!-- Verified from: platform/ios/plain_todo/Views/TaskRowView.swift; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/ContentView.swift -->

The Mac app has one main window:

| Area on Mac | What it does |
| --- | --- |
| Sidebar | Filters the list: **All Tasks**, **Open**, **Due Today** (open tasks due today or earlier), **Completed**, and each project and context, with a count beside each. |
| Task list | Click a row to select it; use its checkbox to complete or reopen the task. Double-click a row to edit it. Control-click for **Complete** or **Reopen**, **Edit Task…**, **Copy**, and **Delete…**. |
| Add field | Type a task line in the field under the list and press Return. |
| Status line | Shows the file name and how many tasks are listed out of the total. |
| Toolbar | **New Task**, **View Options** for sorting and grouping, **Archive Completed**, **Send Feedback**, **Task Details**, and the **Search Tasks** field, which matches any part of a task line. |
| Title | The window title is the file name; the subtitle reads **On This Mac**, **iCloud Drive**, or **Dropbox**. |
| Help | **Help > todo.txt Format Guide** explains task syntax. **Help > Keyboard Shortcuts** lists every shortcut in the menus. **Help > Send Feedback…** opens the feedback window. **Help > Privacy Policy** opens the privacy policy page in your browser. **PlainTodoText > About PlainTodoText**, and **About** in **Settings**, open the About window with the app icon, name, and version, and links to **Website**, **Privacy Policy**, **Terms of Service**, **User Manual**, and **Send Feedback**. |
<!-- Verified from: platform/mac_os/plain_todo/Views/MainWindow.swift; platform/mac_os/plain_todo/Views/SidebarView.swift; platform/mac_os/plain_todo/Views/TaskListView.swift; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/HelpViews.swift; platform/mac_os/plain_todo/Views/AboutView.swift; platform/mac_os/plain_todo/Views/SettingsView.swift; platform/mac_os/plain_todo/PlainTodoApp.swift; platform/mac_os/plain_todo/Storage/StorageController.swift [locationLabel]; platform/mac_os/plain_todo/Domain/TaskArrangement.swift [visibleTasks] -->

On Mac, each row shows the task as written in the file. Priorities and
`key:value` tags are orange, projects blue, contexts purple, and creation dates
gray. A due date of today or earlier is red. Completed tasks are gray and
struck through. You can select several rows to complete, reopen, copy, or
delete them together.
<!-- Verified from: platform/mac_os/plain_todo/Views/TaskListView.swift [TaskLineStyle, TaskActions] -->

## Everyday Tasks

### Add a task

#### Add a task on Android

1. Type a task line into the box at the bottom, for example:
   `Call dentist +Health @phone due:2026-11-20`.
1. Tap a project or context suggestion above the box if one is useful.
1. Tap the plus button, or use the keyboard's done key.

With the default settings the app adds today's creation date and no priority.
A priority or creation date already in your text is kept. If the line cannot
be saved, a **Notice** explains why and your text stays in the box. While a
task is being saved, pressing the done key again does nothing, and anything you
type meanwhile stays in the box.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt [AddTaskBar]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/SuggestionBar.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [addWithSettings] -->

#### Add a task on Windows

1. Choose **+ Add Task**.
1. Enter the task title.
1. Optionally choose projects, priority, a due date, and notes.
1. Click **Add Task** to save, or **Cancel** to abandon the new task. A blank
   title keeps **Add Task** disabled.

Projects can be typed with or without a leading `+`, separated by spaces,
or chosen from the known-projects dropdown. Notes stay in local app data.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/root_window/add_task_dialog.py; platform/windows/plain_todo/ui/gui/views/root_window/task_fields.py; platform/windows/plain_todo/config/path_handler.py -->

#### Add a task on iPhone

1. Type a task line into the bottom input, for example:
   `Call dentist +Health @phone due:2026-11-02`.
1. Tap a project or context suggestion if useful.
1. Tap the plus button or submit from the keyboard.

The default settings add today's creation date but no priority. A priority or
creation date already in your text is retained.

When the file has no tasks, the list shows **No Tasks** with a reminder to type
a task below or, unless Dropbox is connected, to import a todo.txt file in
**Settings**.
<!-- Verified from: platform/ios/plain_todo/Views/AddTaskView.swift; platform/ios/plain_todo/Views/SuggestionBarView.swift; platform/ios/plain_todo/Views/TaskListView.swift [EmptyTaskListHint] -->

#### Add a task on Mac

1. Click the field under the list, or press **Command-N**, and type a task
   line, for example: `Call dentist +Health @phone due:2026-11-20`.
1. While you type a `+` or `@` tag, click a suggestion above the field if one
   is useful.
1. Press Return, or click the plus button.

With the default settings the app adds today's creation date and no priority.
A priority or creation date already in your text is kept. If the line cannot
be saved, a message explains why and your text stays in the field. When the
file has no tasks, the list shows **No Tasks**.
<!-- Verified from: platform/mac_os/plain_todo/Views/TaskListView.swift [AddTaskBar, SuggestionBar]; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [add]; platform/mac_os/plain_todo/Domain/TaskEditing.swift [applyingDefaults] -->

### Edit a task

#### Edit a task on Android

1. Tap the three-dot button on the task, or long-press the task, and choose
   **Edit**.
1. Change the **Task description**, the **Priority** (**None** or A to E), the
   **Projects**, the **Contexts**, or the **Due** and **Threshold** dates. Tap a
   project or context chip to add or remove it. To add one that is not listed,
   type it in **New project name** or **New context name** and tap **Add**. A
   priority from F to Z already in the task stays selectable.
1. Tap **Save**. The close button at the top left abandons the edit.

Tapping **Due** or **Threshold** opens a calendar. **Today** shows the current
month and selects today's date. Select a day and tap **Done**, tap
**Clear** to remove the date, or tap **Cancel** to leave it unchanged. If a
save fails, the reason appears at the bottom of the screen and your changes
stay in place.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/EditTaskDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskRow.kt -->

#### Edit a task on Windows and iPhone

| Platform | Procedure |
| --- | --- |
| Windows | Select a task, change its fields, then click **Save Changes**. Leaving unsaved edits prompts you to save, discard, or cancel. |
| iPhone | Swipe from the leading edge and choose **Edit**, or long-press and choose **Edit**. Update the text, priority, projects, contexts, due date, or threshold date, then tap **Save**. Tap a project or context chip to add or remove it. **Cancel** abandons the edit. |
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_editor.py; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/EditTaskSheet.swift -->

In the Windows due-date calendar, **Today** sets the due date
to today and closes the calendar, the same as clicking today's date. On iPhone,
**Today** shows the current month and selects today's date, **Done** accepts the
selection, **Clear** removes a date, and **Cancel** leaves it unchanged.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/root_window/task_fields.py [_build_due_calendar]; platform/ios/plain_todo/Views/DateSelectionSheet.swift -->

#### Edit a task on Mac

1. Double-click the task, or select it and press Return or **Command-E**. You
   can also choose **Task > Edit Task…**.
1. Change the text, the **Priority** (**None** or A to E), the **Projects**,
   the **Contexts**, or the **Due** and **Threshold** dates. Click a project or
   context button to add or remove it. To add one that is not listed, type it
   in **New project** or **New context** and click **Add**. A priority from F
   to Z already in the task stays selectable.
1. Check **Task Line**, which shows the exact line that will be saved.
1. Click **Save**. **Cancel** abandons the edit.

To set a date, select **Due** or **Threshold**, then type the date or click
**Today**. Clear the checkbox to remove the date. A completed task has no
priority control. If a save fails, the reason appears in the sheet and your
changes stay in place.
<!-- Verified from: platform/mac_os/plain_todo/Views/EditTaskSheet.swift; platform/mac_os/plain_todo/Domain/TaskEditing.swift [TaskDraft]; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/TaskListView.swift -->

### View task details

Android, iPhone, and Mac have a read-only task view.

1. On Android or iPhone, tap the task. On iPhone you can also long-press the
   task and choose **View**.
1. Review its status, dates, and other tags. Project and context sections list
   related tasks; tap one to view its details.
1. Close the view when you have finished. On iPhone, tap **Done**.

On Android the view shows the full task line, whether the task is **Open** or
**Completed**, its priority, and its due, start, created, and completed dates.
A completed task with a creation date also shows how many days it took.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/TaskDetailDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskRow.kt; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/TaskDetailSheet.swift -->

On Mac, the details are a pane at the side of the window. Click **Task
Details** in the toolbar, choose **View > Show Task Details**, or press
**Option-Command-I**, then select one task. The pane shows the full task line,
whether the task is **Open** or **Completed**, its priority, and its due,
start, created, and completed dates with how far away each is. A completed task
with a creation date also shows how long it took. Other `key:value` tags are
listed under **Tags**, and each project and context lists its other tasks;
click one to select it.
<!-- Verified from: platform/mac_os/plain_todo/Views/TaskInspector.swift; platform/mac_os/plain_todo/Views/MainWindow.swift; platform/mac_os/plain_todo/Views/TaskCommands.swift -->

### Complete or reopen a task

| Platform | Procedure |
| --- | --- |
| Android | Tap the task's checkbox, or open the task's menu and choose **Complete** or **Uncomplete**. |
| Windows | Click the task checkbox, or select the task and choose **Edit > Toggle Complete**. |
| iPhone | Tap the task's checkbox, or long-press the task and choose **Complete** or **Uncomplete**. VoiceOver offers both as actions on the task. |
| Mac | Click the task's checkbox, or select one or more tasks and press **Command-Return** or choose **Task > Complete Task** or **Reopen Task**. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskRow.kt; platform/windows/plain_todo/ui/gui/views/menu_bar/main_menu.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py; platform/ios/plain_todo/Views/TaskRowView.swift -->

Completed tasks remain in the task file until archived or deleted, except when
automatic archiving is enabled.

On Android, completing a task records today's date as its completion date and
moves its priority letter into a `pri:` tag at the end of the line, as the
todo.txt format suggests, so `done.txt` still records it. For example,
`(A) Pay rent` becomes `x 2026-11-27 Pay rent pri:A`. Reopening the task
removes the completion date and turns a one-letter `pri:` tag back into the
priority. Versions before 1.3.0 removed the priority letter on completion.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/domain/TaskCompletion.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [toggle] -->

On iPhone, completing a task records today's date as its completion date and
moves its priority letter into a `pri:` tag at the end of the line, as the
todo.txt format suggests, so `done.txt` still records it. For example,
`(A) Pay rent` becomes `x 2026-11-27 Pay rent pri:A`. Reopening the task removes
the completion date and turns a one-letter `pri:` tag back into the priority.
<!-- Verified from: platform/ios/plain_todo/Domain/TaskCompletion.swift; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift [toggle] -->

On Mac, completing a task records today's date as its completion date and
moves its priority letter into a `pri:` tag at the end of the line, as the
todo.txt format suggests, so `done.txt` still records it. For example,
`(A) Pay rent` becomes `x 2026-11-27 Pay rent pri:A`. Reopening the task removes
the completion date and turns a one-letter `pri:` tag back into the priority.
When several tasks are selected, the open ones are completed; if all of them
are already completed, they are reopened.
<!-- Verified from: platform/mac_os/plain_todo/Domain/TaskEditing.swift [completed, reopened]; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [toggleCompletion] -->

### Delete a task

1. On Android, open the task's menu and choose **Delete**. On Windows,
   select the task and choose **Edit > Delete Task**. On iPhone,
   swipe left on the row and choose **Delete**. On Mac, select one or more
   tasks and press Delete or **Command-Delete**, or choose
   **Task > Delete Task…**.
1. Review the confirmation.
1. Confirm deletion, or choose **Cancel** to keep the task.

Android, iPhone, and Mac show the task text in the confirmation. Windows
defaults the confirmation to **Cancel**. Deleting removes the task from the
working file; use completion and archiving if you want to keep it in `done.txt`.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py [delete_selected]; platform/ios/plain_todo/ContentView.swift; platform/mac_os/plain_todo/Views/MainWindow.swift; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/TaskListView.swift -->

### Recover earlier task text on Windows

In **Edit > Settings**, select **Keep task text history on this PC** and save.
Recording starts off. Once enabled, editing, deleting, completing or reopening
a task in the Windows app keeps its previous task line on this computer.
This also applies to a directly connected Dropbox task file. Each local file
path or Dropbox connection and path has its own history.

Open **File > Task History**, search for the old wording, select an entry and
choose **Recover as Copy**. The app adds that one line to your current task
list. A recovered edit can sit beside its newer wording. History covers the
text in the task line. Windows notes are stored separately. Use `done.txt` to
find archived tasks. Turning recording off stops new entries. You can still
recover previously recorded text.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/ui/gui/controllers/tasks.py; platform/windows/plain_todo/adapters/history.py; platform/windows/plain_todo/ui/gui/views/history/dialog.py -->

### Arrange your task list

| Platform | Sort choices | Group choices |
| --- | --- | --- |
| Android | Priority; Due; Priority, then Due; Due, then Priority | None, Priority, Due, Project, Context |
| Windows | Completion, Due Date, Priority, Created Date, Alphabetical, Project, Context | None, Completion, Due Date, Priority, Project, Context |
| iPhone | Priority, Due, Priority then Due, Due then Priority | None, Priority, Due, Project, Context |
| Mac | Priority; Due Date; Priority, Then Due Date; Due Date, Then Priority; Creation Date; File Order | None, Priority, Due Date, Project, Context |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [Sort, Grouping]; platform/windows/plain_todo/ui/gui/views/menu_bar/view_menu.py; platform/ios/plain_todo/Views/TaskListView.swift [TaskListControls] -->

Android and iPhone start with **Priority** sorting and no grouping; their sort
and group choices last until the app is closed. Windows starts
with **Completion** sorting, no grouping, and **Show todo.txt Lines** enabled;
these choices are saved.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [TodoListUiState]; platform/windows/plain_todo/config/settings.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift -->

On Android, every sort except **Due** lists open tasks before completed ones.
Grouping by priority lists (A) to (Z), then **No Priority**, then
**Completed**. When grouping by project or context, a task with several tags
appears under each of them, once even if it repeats a tag, and tasks without
one are collected under **No Project** or **No Context**.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [recomputeDerived, computeGroups] -->

On Mac, choose **View > Sort By** and **View > Group By**, or use **View
Options** in the toolbar. The app starts with **Priority** sorting and no
grouping, and keeps your choices between launches. Every sort except **Due
Date** and **File Order** lists open tasks before completed ones. Grouping by
priority puts completed tasks under **Completed** and tasks without a priority
under **No Priority**; tasks without a due date, project, or context are
collected under **No Due Date**, **No Project**, or **No Context**. A task with
several projects or contexts appears under each of them. The sidebar and the
search field narrow the list before it is sorted and grouped.
<!-- Verified from: platform/mac_os/plain_todo/Views/MainWindow.swift [SortPicker, GroupPicker]; platform/mac_os/plain_todo/Domain/TaskArrangement.swift; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift -->

On Windows, task rows highlight priorities in gold, `+projects`
in green, `@contexts` in blue, and due dates in coral. Other dates use gray.
Colors adapt to light and dark themes. Selected rows use the theme's selection
text color for readability, and completed tasks use strikethrough. Highlighting
changes only the display; task files and exports keep their plain text.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/root_window/panes/task_syntax.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_delegate.py -->

### Archive completed tasks

Archiving moves completed tasks out of the working list into `done.txt`.

#### Archive tasks on Android

1. Open **Settings**.
1. Turn on **Archive Completed to done.txt** if it is off.
1. Tap **Archive Now**. A message reports how many tasks were moved, or that
   there was nothing to archive.

To archive automatically each time you complete a task, turn on
**Auto Archive on Complete**. That action archives all tasks that are
completed at that moment.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [toggle, archiveCompleted] -->

| Working file on Android | Archive location |
| --- | --- |
| The app's own file | `done.txt` in the app's storage. |
| A file you imported | The archive you linked. Use **Settings > Link done.txt Archive** to choose one. Without a link, the app's storage is used. |
| Direct Dropbox connection | The **Dropbox archive file** path in **Dropbox Connection…**. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxTaskStore.kt [archive] -->

With a direct Dropbox connection, archiving writes the archive first and then
removes the completed tasks from the task file. If Dropbox rejects the archive
write or never receives it, neither file changes and you can archive again. If
the app reports that archiving may be partly complete, review both files, then
close and reopen the app before archiving again.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxTaskStore.kt [archive]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/api/dropbox/DropboxError.kt -->

#### Archive tasks on Windows

1. Choose **File > Archive Completed**.
1. Review the completed-task count and destination.
1. Confirm to append the completed tasks to the archive and remove them from
   the working list.

To archive automatically each time you complete a task, turn on **Archive
automatically when a task is completed** in **Edit > Settings...**. That
action archives all tasks that are completed at that moment, without asking.
If the archive fails, the task stays completed and the app shows the error.

The default archive is `done.txt` beside the selected local task file. Direct
Dropbox mode uses the archive path in **Dropbox Connection...**.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py [archive_completed, _archive_after_completion]; platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/config/settings.py; docs/DROPBOX.md -->

#### Archive tasks on iPhone

1. Open **Settings**.
1. Enable **Archive Completed to done.txt** if needed.
1. Tap **Archive Now**.

To archive automatically after completing a task, enable
**Auto Archive on Complete**. That action archives all currently completed
tasks. App-local and iCloud files use a neighboring `done.txt`; an imported
external file uses the separately linked archive or app storage if none is
linked.
<!-- Verified from: platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/ContentView.swift [handleToggle]; platform/ios/plain_todo/Storage/TodoFileStore.swift [archiveURL] -->

With a direct Dropbox connection on iPhone, the archive path comes from
**Dropbox Connection…**. Archiving writes the archive first, then removes the
completed tasks from the task file. These writes are separate. If Dropbox
rejects the archive write or never receives it, neither file changes and you
can archive again. If the app reports an uncertain or partial archive, inspect
both files before reconnecting or restarting and trying again. Reloading alone
does not clear the archive block.
<!-- Verified from: platform/ios/plain_todo/Storage/Dropbox/DropboxTaskStore.swift [archive] -->

#### Archive tasks on Mac

1. Choose **File > Archive Completed Tasks**, press **Shift-Command-A**, or
   click **Archive Completed** in the toolbar. **Archive Now** in
   **Settings > General** does the same.
1. Read the message that reports how many tasks were moved, or that there was
   nothing to archive.

To archive automatically each time you complete a task, turn on **Archive
automatically when a task is completed** in **Settings > General**. That
action archives all tasks that are completed at that moment.

| Working file on Mac | Archive location |
| --- | --- |
| A file on this Mac | The `done.txt` you linked. Use **File > Link done.txt…** to choose one. Without a link, a `done.txt` in the app's own storage is used. |
| iCloud Drive | `done.txt` beside `todo.txt` in the app's iCloud Drive folder. |
| Direct Dropbox connection | The **Dropbox archive file** path in **Settings > Dropbox**. |
<!-- Verified from: platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/MainWindow.swift; platform/mac_os/plain_todo/Views/SettingsView.swift [GeneralSettings, StorageSettings]; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [archiveCompleted, toggleCompletion]; platform/mac_os/plain_todo/Storage/StorageController.swift [archivePathDescription] -->

### Reload changes from another app

#### Reload on Android

The list reloads each time you return to the app. To reload at any other time,
open **Settings** and tap **Reload Tasks**.

If another app or device changed the file while you were editing, PlainTodoText
does not save your change. It reloads the list and tells you so. Review the
current task before making the edit again. The same applies to a direct
Dropbox connection when Dropbox reports a newer version or does not confirm a
save.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [save]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [saveInternal] -->

#### Reload on Windows

Choose **File > Reload Tasks**. Resolve any unsaved edits first.
Local-file changes can also trigger a reload prompt. Accepting that prompt
discards unsaved Windows edits. Direct Dropbox mode checks the loaded file's
revision before writes; it does not continuously poll for changes.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/menu_bar/main_menu.py; platform/windows/plain_todo/ui/gui/views/root_window/window.py; docs/DROPBOX.md -->

#### Reload on iPhone

When using Files or app storage, return to the app to reload the file. When an
edit conflicts with another app's change, PlainTodoText reports the failed save
and reloads the list. Review the current task before trying the edit again.
<!-- Verified from: platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift [save] -->

In direct Dropbox mode, a conflicting or uncertain save also reloads the
latest list from Dropbox. Review it before trying the edit again. Use
**Settings > Reload Tasks** to fetch changes at any time; returning to the app
also requests a reload when no storage operation is running.
<!-- Verified from: platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift [save]; platform/ios/plain_todo/Storage/Dropbox/DropboxTaskStore.swift -->

#### Reload on Mac

The list reloads by itself when another app saves the file and each time you
return to PlainTodoText. To reload at any other time, choose **File > Reload
Tasks** or press **Command-R**. A direct Dropbox connection is checked only
when you return to the app, reload, or save.

If another app changed the same task while you were editing it, PlainTodoText
does not save your change. It reloads the list and tells you so. Review the
current task before making the edit again.
<!-- Verified from: platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [reload, fileChangedElsewhere, commit]; platform/mac_os/plain_todo/Views/MainWindow.swift; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Storage/TaskStore.swift [TaskStoreError] -->

## Settings and Preferences

### Adjust Android preferences

Tap the gear button to open **Settings**. Each change takes effect immediately
and is kept between launches. Sort and group choices are separate controls on
the **Tasks** screen and are not kept.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/data/TodoPreferences.kt -->

| Setting | Default | Effect |
| --- | --- | --- |
| **Default Priority** | None | **None** or A to E. Added to new tasks that do not already have a priority. |
| **Add Creation Date Automatically** | On | Adds today's date to new tasks that do not already have a creation date. |
| **Archive Completed to done.txt** | On | Shows the archive controls below it. |
| **Auto Archive on Complete** | Off | Archives all completed tasks each time you complete a task. |
| **Dropbox Connection…** | Disconnected | Browser sign-in and two different Dropbox paths. Takes effect as soon as the task file has been checked. |
| **Mark Overdue Tasks with a Symbol** (under **Accessibility**) | On | Shows an exclamation mark before a due date of today or earlier. When off, overdue dates are still red and bold. |
| **Send Feedback** | Not applicable | Opens the feedback screen described under [Send feedback on Android](#send-feedback-on-android). |
| **About** | Not applicable | The last row. Opens the About screen with the app icon, name, version and build, and links to **Website**, **Privacy Policy**, **Terms of Service**, **User Manual**, and **Send Feedback**. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/About.kt; platform/android/app/src/main/res/values/strings.xml; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/data/TodoPreferences.kt [TodoSettingsState]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [applyDefaultPriorityIfNeeded, applyCreationDateIfNeeded] -->

The **Privacy Policy** link in **About** opens the app's privacy policy page on
plaintxtoffice.com in your browser; the app no longer shows the policy text
itself.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/AppLinks.kt [AppLinks.PRIVACY_POLICY]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/About.kt -->

The **File** section of **Settings** shows the working file's name, or its
Dropbox path, and its **Location**: **App Storage**, **External File**, or
**Dropbox API**. Its
buttons are described under [Importing and Exporting](#importing-and-exporting).
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [storageTypeLabel]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoStorage.kt [storageTypeLabel] -->

### Adjust Windows preferences

Open **Edit > Settings...**, make changes, then choose **Save**.
**Cancel** abandons changes. Preferences are persisted in `settings.json`
under the app's data root. The dialog also has **Send Feedback**, which opens
the feedback dialog, and **About**, the last entry, which opens the About
window.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/config/settings.py; platform/windows/plain_todo/ui/gui/appearance.py -->

| Setting | Default | Values and effect |
| --- | --- | --- |
| **Appearance** | System | **System**, **Light**, or **Dark**, in one row at the top of the dialog. **System** follows the Windows app mode. A choice previews at once; **Save** keeps it and **Cancel** returns to the saved one. |
| **Minimum priority** / **Maximum priority** | A / E | Each accepts A–Z; minimum must precede or equal maximum. Defines the allowed range in the editor. |
| **Date display** | `2026-01-14` | ISO or a weekday form such as `Wed, Jan 14, 2026`; changes display, not task-file date syntax. |
| **Todo file** | `data/todo.txt` under the data root | Choose an existing local file; changing it requires a restart. Disabled in direct Dropbox mode. |
| **Completed tasks** | Off | **Archive automatically when a task is completed** moves every completed task to the archive as soon as you complete one. **File > Archive Completed** works either way. |
| **View > Sort By** | Completion | Uses the sort choices listed above; saved immediately. |
| **View > Group By** | None | Uses the group choices listed above; saved immediately. |
| **Show todo.txt Lines** | On | Show task-file lines in the list. |
| Dropbox connection | Disconnected | Browser sign-in and two distinct remote paths; change through **File > Dropbox Connection...**. |
<!-- Verified from: platform/windows/plain_todo/config/settings.py; platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/ui/gui/views/menu_bar/view_menu.py; docs/DROPBOX.md -->

When changing the local task file, archive prompts let you decide whether to
move the existing archive. If the destination exists, review **Merge**,
**Overwrite**, **Use Existing**, and **Cancel** carefully. Overwrite requires
another confirmation.
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/settings/archive_prompt.py -->

For manual configuration, close the app before editing `settings.json`.
The following example chooses local task and archive files; paths are examples:

```json
{
  "priority": {"minimum": "A", "maximum": "E"},
  "todoFile": "C:/Users/YourName/Documents/tasks/todo.txt",
  "doneFile": "C:/Users/YourName/Documents/tasks/done.txt",
  "dateDisplayFormat": "iso",
  "sortOrder": "completion",
  "groupBy": "none",
  "showFileLines": true,
  "archiveOnComplete": false
}
```

`doneFile` is optional and otherwise follows the task file's folder.
`dateDisplayFormat` accepts `iso` or `weekday_short`.
`sortOrder` accepts `completion`, `due_date`, `priority`, `created`,
`alphabetical`, `project`, or `context`. `groupBy` accepts `none`,
`completion`, `due_date`, `priority`, `project`, or `context`.
`archiveOnComplete` is `true` or `false`.
Configure the optional `dropbox` object through the connection dialog so its
credentials remain associated correctly.
<!-- Verified from: platform/windows/plain_todo/config/settings.py; platform/windows/plain_todo/domains/tasks/arrangement.py; platform/windows/plain_todo/config/dropbox.py -->

### Adjust iPhone preferences

Open the gear-shaped **Settings** button. Preferences below persist between
launches; sort and group choices are separate session controls.
<!-- Verified from: platform/ios/plain_todo/Views/SettingsSheet.swift [SettingsSheet]; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift -->

| Setting | Default | Effect |
| --- | --- | --- |
| **Default Priority** | None | None or A–E for new tasks that do not already specify priority. |
| **Add Creation Date Automatically** | On | Adds today's date to new incomplete tasks without a creation date. |
| **Archive Completed to done.txt** | On | Makes archive controls available. |
| **Auto Archive on Complete** | Off | Archives completed tasks after marking a task complete. |
| **Sync with iCloud Drive** | Off | Selects the app's iCloud file; disabling returns to local app storage. |
| **Dropbox Connection…** | Disconnected | Browser sign-in and two distinct Dropbox paths; authorization is saved in Keychain. Takes effect immediately after validation and persists between launches. |
| **Notifications** | Not enabled | **Enable App Badge** asks for permission to show a badge on the app icon only. The status then reads **Badge enabled** or **Turned off in Settings**, and **Open Notification Settings** opens the system controls. |
| **Send Feedback** | Not applicable | Above **About**. Opens the feedback screen described under [Send feedback on iPhone](#send-feedback-on-iphone). |
| **About** | Not applicable | The last row. Opens the About screen with the app icon, name, version and build, and links to **Website**, **Privacy Policy**, **Terms of Service**, **User Manual**, and **Send Feedback**. |
<!-- Verified from: platform/ios/plain_todo/About.swift; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/DropboxConnectionSheet.swift; platform/ios/plain_todo/Storage/Dropbox/DropboxCredentials.swift -->

The app icon badge shows the number of incomplete tasks due today or earlier.
It updates when you open the app, not in the background. The app asks only for
badge permission and shows no notification alerts or reminders. The Android app
has no app-icon badge, because Android launchers show badges only through
notifications, which PlainTodoText does not use.
<!-- Verified from: platform/ios/plain_todo/ViewModels/TodoListViewModel+Presentation.swift [updateBadgeCount]; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/data/TodoPreferences.kt -->

### Adjust Mac preferences

Choose **PlainTodoText > Settings…** or press **Command-Comma**. Each change
takes effect immediately and is kept between launches. Sort and group choices
are in the **View** menu and are also kept.
<!-- Verified from: platform/mac_os/plain_todo/PlainTodoApp.swift; platform/mac_os/plain_todo/Views/SettingsView.swift; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift -->

| Setting | Default | Effect |
| --- | --- | --- |
| **General > Appearance** | System | **System**, **Light**, or **Dark**, in one row. **System** follows macOS. The choice applies at once to every window. |
| **General > Default priority** | None | **None** or A to E. Added to new tasks that do not already have a priority. |
| **General > Add creation date automatically** | On | Adds today's date to new tasks that do not already have a creation date. |
| **General > Archive completed tasks to done.txt** | On | Makes **Archive Now** and automatic archiving in this pane available. |
| **General > Archive automatically when a task is completed** | Off | Archives all completed tasks each time you complete a task. |
| **General > Show the number of tasks due today or earlier on the Dock icon** | On | Shows a count on the Dock icon. It needs no permission. |
| **Dropbox** | Disconnected | Browser sign-in and two different Dropbox paths. Takes effect as soon as the task file has been checked. |
| **Send Feedback** | Not applicable | A button in **Settings**, above **About**. Opens the feedback window described under [Send feedback on Mac](#send-feedback-on-mac). |
| **About** | Not applicable | The last button in **Settings**. Opens the About window. |
<!-- Verified from: platform/mac_os/plain_todo/Views/AboutView.swift; platform/mac_os/plain_todo/Views/SettingsView.swift [GeneralSettings]; platform/mac_os/plain_todo/Views/Appearance.swift; platform/mac_os/plain_todo/Views/DropboxSettings.swift; platform/mac_os/plain_todo/Views/MainWindow.swift [DockBadge]; platform/mac_os/plain_todo/Domain/TaskEditing.swift [applyingDefaults] -->

**Settings > Storage** shows the **Location** (**On This Mac**, **iCloud
Drive**, or **Dropbox**), the **Task file**, and the **Archive**. Its buttons
open or create a task file, switch to iCloud Drive, link a `done.txt`, show the
task file in Finder, reload, and export a copy. They are unavailable while a
direct Dropbox connection is active.
<!-- Verified from: platform/mac_os/plain_todo/Views/SettingsView.swift [StorageSettings] -->

## Importing and Exporting

### Open another working list

| Platform | Procedure |
| --- | --- |
| Android | Open **Settings** and tap **Import a TODO.txt File**, then select a text file in the system file picker. |
| Windows | Select the file through **Edit > Settings...** and restart. |
| iPhone | Use **Settings > Import a TODO.txt File**. |
| Mac | Choose **File > Open todo.txt…** (**Command-O**) to open an existing file, or **File > New todo.txt File…** (**Shift-Command-N**) to create one. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/ios/plain_todo/Views/SettingsSheet.swift -->

Importing selects the working file. It does not merge the file's tasks into
the list you were using, and later changes are saved directly to the selected
file. On Android and iPhone, **Create New TODO.txt File** returns to the app's
own file; the list already stored there is kept, and on Android the file you
imported earlier is not deleted. Both buttons are unavailable on Android while
a direct Dropbox connection is active.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [setExternalUri, clearExternalUri]; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/Storage/TodoFileStore.swift [setExternalURL, ensureFileExists] -->

On Mac, opening another file leaves your current list in its own file, and the
app asks again about linking a `done.txt`. Both commands are unavailable while
a direct Dropbox connection is active.
<!-- Verified from: platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/FilePanels.swift [FileActions]; platform/mac_os/plain_todo/Views/SettingsView.swift [StorageSettings] -->

### Export a plain-text copy

1. On Android or iPhone, choose **Settings > Export TODO.txt Copy**. On
   Windows, choose **File > Export...**. On Mac, choose
   **File > Export Copy…** or press **Shift-Command-E**.
1. Choose the destination and file name. Android suggests `todo.txt`.
1. Finish the save dialog.

Export produces a plain-text copy of the working task file. It does not change
the working file. Windows local notes are not included. On
Windows, the selected output file is replaced rather than merged; choose a new
filename to keep an existing export.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt [exportTodoLauncher]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [exportText]; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py [export_tasks]; platform/ios/plain_todo/ContentView.swift [exportCurrentFile]; platform/mac_os/plain_todo/Views/FilePanels.swift [export]; platform/mac_os/plain_todo/Views/TaskCommands.swift -->

## Commands and Shortcuts

On Windows and Mac, choose **Help > Keyboard Shortcuts** to see every
shortcut in a **Keyboard Shortcuts** window. The window reads its list from
the app's menus each time it opens, so it always matches them.

| Windows action | Shortcut |
| --- | --- |
| Add task | Ctrl+N |
| Toggle selected task completion | Ctrl+Enter |
| Delete selected task, with confirmation | Delete |
| Reload tasks | Ctrl+R |
| Export | Ctrl+E |
| Archive completed | Ctrl+Shift+A |
| Settings | Ctrl+, |
| Keyboard Shortcuts | Ctrl+/ |
| Exit | Ctrl+Q |
<!-- Verified from: platform/windows/plain_todo/ui/gui/views/menu_bar/main_menu.py; platform/windows/plain_todo/ui/gui/shortcuts.py -->

| Mac action | Shortcut |
| --- | --- |
| New task (moves to the add field) | Command-N |
| New todo.txt file | Shift-Command-N |
| Open todo.txt | Command-O |
| Reload tasks | Command-R |
| Archive completed tasks | Shift-Command-A |
| Export a copy | Shift-Command-E |
| Edit the selected task | Command-E, or Return |
| Complete or reopen the selected tasks | Command-Return |
| Delete the selected tasks, with confirmation | Command-Delete, or Delete |
| Copy the selected task lines | Command-C |
| Search tasks | Command-F |
| Show or hide task details | Option-Command-I |
| Settings | Command-Comma |
| Keyboard Shortcuts | Command-Slash |
<!-- Verified from: platform/mac_os/plain_todo/Views/KeyboardShortcutsView.swift; platform/mac_os/plain_todo/Views/TaskCommands.swift; platform/mac_os/plain_todo/Views/TaskListView.swift; platform/mac_os/plain_todo/Views/MainWindow.swift -->

Android and iPhone have no keyboard shortcuts. On both, submit the add box
with the keyboard's done or submit key, or tap the plus button. On Android,
long-press a task or tap its three-dot button for the task menu. On iPhone,
swipe to reveal **Edit** or **Delete**, or long-press for the row menu. No
platform has a command-line task interface.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt [AddTaskBar]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/components/TaskRow.kt; platform/ios/plain_todo/ContentView.swift; platform/windows/plain_todo/main.py -->

## Your Data Files

### Locate your data

#### Locate your data on Android

| Location shown in Settings | Where the tasks are |
| --- | --- |
| **App Storage** | `todo.txt` and `done.txt` in the app's private storage. Other apps and file managers cannot open this folder. |
| **External File** | The file you imported, where its provider keeps it. The app remembers its permission to that file between launches. A linked `done.txt` needs its own permission. |
| **Dropbox API** | The task and archive paths you entered in **Dropbox Connection…**. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoStorage.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt -->

Uninstalling the app removes the files in **App Storage** from the device,
along with its settings and any saved Dropbox connection. Files you imported
and files in Dropbox are not removed. Use **Export TODO.txt Copy** first if
your list is in **App Storage** and you want to keep it.
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt -->

The app allows Android's backup and device-to-device transfer to copy the
**App Storage** files and the app's settings. Android, not the app, decides
whether and when a backup is made. Where one exists, Android can keep it after
you uninstall and restore it when you reinstall the app or set up another
device. The saved Dropbox connection is kept outside the data offered for
backup and transfer, so connect to Dropbox again after a restore.
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml [allowBackup, dataExtractionRules, fullBackupContent]; platform/android/app/src/main/res/xml/backup_rules.xml; platform/android/app/src/main/res/xml/data_extraction_rules.xml; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [filesDir, getSharedPreferences]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/data/TodoPreferences.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxCredentials.kt [encryptedFile] -->

When the Android app saves, it changes only the lines of the tasks you
changed. Blank lines and the file's existing line endings are left as they
were. Lines another app or device added or changed meanwhile are kept and
appear in the list right away, and lines it deleted are not written back. If
the line you changed was also changed elsewhere, your change is not saved and
the list reloads.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [load, save]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/viewmodel/TodoListViewModel.kt [saveInternal] -->

#### Locate your data on Windows

The app keeps its data in one folder, called the data root below:

| Setup | Data root |
| --- | --- |
| Installer from GitHub | `%LOCALAPPDATA%/todo-txt/` |
| Microsoft Store | `%LOCALAPPDATA%/Packages/<the app's package folder>/LocalCache/Local/todo-txt/` |
<!-- Verified from: platform/windows/plain_todo/config/path_handler.py -->

The data root contains `settings.json` and local notes at `data/notes.json`.
Default tasks are `data/todo.txt`; selected task and archive files can be
elsewhere. Windows logs are under `logs/`. Direct Dropbox mode stores ordinary
tasks at the configured remote paths; notes and settings remain local.
<!-- Verified from: platform/windows/plain_todo/config/path_handler.py; platform/windows/plain_todo/config/settings.py; docs/DROPBOX.md -->

#### Locate your data on iPhone

Local tasks and archives are in the app's Documents storage.
**Settings > File** shows the effective task path. Imported files stay at the
selected provider location; permissions are remembered between launches.
An external archive needs separate permission. Preferences use the app's
persistent settings.
<!-- Verified from: platform/ios/plain_todo/Storage/TodoFileStore.swift; platform/ios/plain_todo/Storage/BookmarkStore.swift; platform/ios/plain_todo/Views/SettingsSheet.swift -->

In direct Dropbox mode, tasks and archives remain at their configured Dropbox
paths. The app key, paths, and refresh credential are saved together in a
device-only Keychain item. They are not written into task files or exports.
<!-- Verified from: platform/ios/plain_todo/Storage/Dropbox/DropboxCredentials.swift; platform/ios/plain_todo/Storage/TodoStorage.swift -->

#### Locate your data on Mac

| Location shown in Settings | Where the tasks are |
| --- | --- |
| **On This Mac** | The file you chose, wherever you keep it. The app remembers its permission to that file between launches. A linked `done.txt` needs its own permission; without one, archived tasks go to `done.txt` in the app's own storage. |
| **iCloud Drive** | `todo.txt` and `done.txt` in the app's Plain Todo folder in iCloud Drive, shared with the iPhone app. |
| **Dropbox** | The task and archive paths you entered in **Settings > Dropbox**. |
<!-- Verified from: platform/mac_os/plain_todo/Storage/StorageController.swift; platform/mac_os/plain_todo/Views/SettingsView.swift [StorageSettings] -->

**Settings > Storage** shows the full path of the task file and the archive,
and **Show in Finder** reveals the task file. In direct Dropbox mode, the app
key, paths, and refresh credential are saved together in this Mac's Keychain.
They are not written into task files or exports. Removing the app removes its
settings; your task files stay where they are.
<!-- Verified from: platform/mac_os/plain_todo/Views/SettingsView.swift [StorageSettings]; platform/mac_os/plain_todo/Dropbox/DropboxClient.swift; platform/mac_os/plain_todo/Views/HelpViews.swift [PrivacyPolicyView] -->

### Read and write task lines

Use UTF-8 text, one task per line, and dates in `YYYY-MM-DD` form:

```text
Buy milk
(A) 2026-10-27 Call dentist +Health @phone due:2026-11-02
x 2026-10-27 2026-10-26 Buy envelopes +Home
```

| Element | Meaning and placement |
| --- | --- |
| `(A)` | Optional uppercase priority at the start of an incomplete task; A is highest. |
| `2026-10-27` | Optional creation date after priority, or at the start without priority. |
| `+Health` | Project tag; use one token without spaces per project. |
| `@phone` | Context tag describing a place or situation. |
| `due:2026-11-02` | Due-date metadata. |
| `t:2026-11-01` | Threshold/start-date metadata; Android, iPhone, and Mac have a dedicated editor field. |
| `x 2026-10-27` | Completed-task prefix and completion date. A following date is the creation date. |
| `key:value` | Additional metadata in a single token. |
<!-- Verified from: docs/todo_txt_format.md; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/domain/TodoParser.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/EditTaskDialog.kt; platform/windows/plain_todo/domains/tasks/models.py; platform/ios/plain_todo/Domain/TodoParser.swift; platform/ios/plain_todo/Views/EditTaskSheet.swift -->

This diagram shows where each part sits in a task line. The
[todo.txt format guide](todo_txt_format.md) explains the rules in more detail.

![A completed todo.txt task line with its completion mark, priority, completion date, creation date, description, project tag, context tag, and key:value tag labeled](../assets/description.svg)
<!-- Verified from: assets/description.svg; docs/todo_txt_format.md -->

Keep a meaningful title. Android, iPhone, and Mac offer None and A–E in their
priority controls; other uppercase priority letters can be typed in a task line.
Priority selection on Windows follows the configured range.
Formatting features in the file do not necessarily have dedicated controls on
every platform.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/EditTaskDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/windows/plain_todo/ui/gui/views/root_window/task_fields.py; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/ios/plain_todo/Views/EditTaskSheet.swift; platform/ios/plain_todo/Domain/TodoParser.swift -->

On Android and iPhone, a line that does not follow the format exactly still
appears in the list, such as `x Call Mom` without a completion date or a date
that does not exist like `2026-02-30`. Whatever cannot be read as a date is
shown as part of the text, and the line is written back unchanged unless you
edit it. Saving an edit, or completing or reopening the task, writes it in the
standard format. Tasks you type must follow the format; the app explains what
to fix. Android versions before 1.3.0 hid such lines from the list but kept
them in the file.
<!-- Verified from: platform/ios/plain_todo/Domain/TodoParser.swift [parseLenient]; platform/ios/plain_todo/Storage/TodoFileStore.swift [load]; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift [add, update]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/domain/TodoParser.kt [parseLenient]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [load]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxSnapshot.kt -->

### Understand synchronization and conflicts

A task file opened through the Android file picker, the iPhone Files picker, or
a Dropbox-synced folder on Windows is an ordinary file to PlainTodoText; its
provider decides when and how it synchronizes. Direct Dropbox mode instead reads
and writes through Dropbox and requires connectivity; it has no offline write
queue or local copy of the tasks. Other editors and devices may still generate
Dropbox conflicted copies.
<!-- Verified from: docs/DROPBOX.md; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxTaskStore.kt -->

On Windows, archiving to a local `done.txt` re-reads the file
just before saving. If another program, such as Dropbox sync or a text editor,
changed it in the meantime, the new lines are added to its current text, so
that change is kept. If the file keeps changing, the app stops with a message
and you can try again.
<!-- Verified from: platform/windows/plain_todo/adapters/storage/done_text.py [_APPEND_ATTEMPTS, append] -->

If a remote save detects a changed revision, reload and review the latest
tasks before editing again. A network failure can leave the result uncertain:
the server may have accepted the write even if confirmation was lost. Reload
before retrying. Archiving updates two files, so a partial or uncertain archive
requires reviewing both `todo.txt` and `done.txt` before restarting and
trying again.
<!-- Verified from: docs/DROPBOX.md -->

On iPhone, saving a task file from the Files picker, app storage, or iCloud
applies only your change to the file as it is at that moment. Lines another app
or device added or changed meanwhile are kept and appear in the list right
away, and lines it deleted are not written back. If the line you changed was
also changed elsewhere, your change is not saved and the list reloads. Reading
and saving happen in the background, so a file still downloading from iCloud
does not freeze the app.
<!-- Verified from: platform/ios/plain_todo/Storage/TodoFileStore.swift [save]; platform/ios/plain_todo/ViewModels/TodoListViewModel.swift [save] -->

On Mac, saving a file on this Mac or in iCloud Drive changes only the lines of
the tasks you changed. Blank lines, the file's line endings, and every other
line stay exactly as they were. Lines another app added or changed meanwhile
are kept and appear in the list, and the list reloads when another app saves
the file. If the line you changed was also changed elsewhere, your change is
not saved and the list reloads. On Mac, any line with text is listed as a
task, and a line you do not edit is written back unchanged.
<!-- Verified from: platform/mac_os/plain_todo/Domain/TodoDocument.swift; platform/mac_os/plain_todo/Storage/LocalTaskStore.swift; platform/mac_os/plain_todo/Storage/FileCoordination.swift; platform/mac_os/plain_todo/Domain/TodoParser.swift; platform/mac_os/plain_todo/ViewModels/TodoListModel.swift [commit] -->

Windows notes are associated with the task's creation date and
title. Renaming a task outside the app can leave an old note without its task.
<!-- Verified from: platform/windows/plain_todo/adapters/storage/notes.py -->

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Android says access to your chosen todo.txt file was lost | Open **Settings** and use **Import a TODO.txt File** to select the file again. |
| Android or iPhone reports that another app or device changed the file | Review the reloaded list; the conflicting edit was not saved. Make the edit again if it is still needed. |
| Android says a Dropbox file was not found | Check both paths in **Dropbox Connection…**. The task file must already exist in Dropbox. |
| Android asks for two different Dropbox file paths starting with `/` | Enter separate task and archive paths, each beginning with `/`. |
| Android cannot contact Dropbox | Check the internet connection and try again. A direct connection does not work offline. |
| Android cannot read or save the Dropbox connection | Unlock the device and try again. |
| Android says no email app is available for feedback | Tap **Use the Web Form** on the feedback screen, or write to `feedback@plaintxtoffice.com` from any email account. |
| Android says no browser is available for the web form | Tap **Report a Bug** or **Request a Feature** to use email, or write to `feedback@plaintxtoffice.com` from any email account. |
| Android, iPhone, Mac, or Windows says it could not reach Dropbox to remove its access when you disconnected | The connection is already removed from the device. Open Dropbox's [Connected apps](https://www.dropbox.com/account/connected_apps) page, using the button in the message, and remove PlainTodoText there. |
| A Dropbox file changed since loading | Reload, review the current list, and repeat only the edits still needed. |
| A Dropbox write has an uncertain result | Reload before retrying; check whether the intended change is already present. |
| Archiving reports a partial or uncertain result | Review both task and archive files before restarting and retrying to avoid duplicate archive entries. |
| Windows says the todo file is missing | Select an existing file in **Settings**, save, and restart. |
| Windows cannot load Dropbox tasks | Check connectivity and the connection paths; use **Retry** or **Dropbox Connection…** in the startup error dialog. |
| Windows warns about conflicted copies | Compare the named files and preserve any needed tasks before deleting copies yourself. |
| Windows rejects priority settings | Use single uppercase letters A–Z with the minimum alphabetically before or equal to the maximum. |
| iPhone says access to the selected file was lost | Re-import the intended file in **Settings** to grant access again. |
| iCloud cannot be enabled | Keep using the previous location; availability depends on the account and the app's iCloud configuration. |
| iPhone archive is not beside an imported task file | Link the intended `done.txt`; without separate permission the archive uses app storage. |
| Mac says it can no longer open the selected task file | Choose **File > Open todo.txt…** and select the file again. |
| Mac says another app changed the task | Review the reloaded list; the conflicting edit was not saved. Make the edit again if it is still needed. |
| Mac says iCloud Drive is not available | Sign in to iCloud and turn on iCloud Drive in System Settings, then choose **File > Use iCloud Drive** again. |
| Mac archive is not beside the task file | Choose **File > Link done.txt…** and pick or create `done.txt` in that folder. |
| Mac says the Dropbox file was not found | Check both paths in **Settings > Dropbox**. The task file must already exist in Dropbox. |
| Mac says no email app is set up for feedback | Click **Use the Web Form**, or write to `feedback@plaintxtoffice.com` from any email account. |
| Windows says no email app is set up for feedback | Click **Use the Web Form**, or write to `feedback@plaintxtoffice.com` from any email account. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt [StoreException]; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/api/dropbox/DropboxError.kt; platform/android/app/src/main/res/values/strings.xml; platform/windows/plain_todo/ui/gui/app.py; platform/windows/plain_todo/ui/gui/views/root_window/window.py; platform/windows/plain_todo/config/settings.py; docs/DROPBOX.md; platform/ios/plain_todo/Storage/TodoFileStore.swift; platform/mac_os/plain_todo/Storage/TaskStore.swift [TaskStoreError]; platform/mac_os/plain_todo/Dropbox/DropboxModels.swift [DropboxError]; platform/mac_os/plain_todo/Views/FeedbackView.swift; platform/windows/plain_todo/ui/gui/feedback.py; platform/ios/plain_todo/Storage/Dropbox/DropboxRevokeNotice.swift; platform/windows/plain_todo/application/dropbox_connection.py -->

## FAQ

### Which PlainTodoText apps can I download today?

All of them: the Android app from Google Play, the iPhone and Mac apps from the
App Store, and the Windows app from GitHub.
<!-- Verified from: https://play.google.com/store/apps/details?id=com.plaintxtoffice.plaintodo; https://apps.apple.com/app/id6837185055; README.md -->

### Do I need Dropbox?

No. Android and iPhone can keep the list in app storage or in a file you choose.
The Mac app opens a file you choose anywhere on your Mac. The Windows app
accepts a readable and writable local file.
Dropbox and iCloud are optional file-location choices.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt; platform/windows/plain_todo/config/settings.py; platform/ios/plain_todo/Storage/TodoFileStore.swift; platform/mac_os/plain_todo/Storage/StorageController.swift -->

### Do I need an account?

No. PlainTodoText has no account of its own. A Dropbox account is needed only if
you choose a direct Dropbox connection.
<!-- Verified from: docs/DROPBOX.md -->

### Will I lose my tasks if I uninstall the Android app?

Tasks kept in **App Storage** are removed from the device with the app. Export
a copy first. An Android backup, if one was made, may also hold them and
restore them when you reinstall, but do not rely on it. A file you imported
and files in Dropbox are not removed.
<!-- Verified from: platform/android/app/src/main/AndroidManifest.xml [allowBackup]; platform/android/app/src/main/res/xml/backup_rules.xml; platform/android/app/src/main/res/xml/data_extraction_rules.xml -->

### Does opening a Dropbox connection upload my local tasks?

No. The app validates and opens the remote file you specify. Prepare that file
first; connecting does not migrate the list you were using.
<!-- Verified from: docs/DROPBOX.md; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/DropboxConnectionDialog.kt -->

### Can I use the same file on more than one device?

Yes. Connect each app directly to the same Dropbox paths to use server revision
checks on every device. Competing saves stop for reload and review; they are
not automatically renamed into conflicted copies. If you instead open a Dropbox
file through a file picker or a synced folder, that uses the provider's own
synchronization and can still produce conflicted copies. Other editors can also
create them.
<!-- Verified from: docs/DROPBOX.md; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/dropbox/DropboxTaskStore.kt; platform/ios/plain_todo/Storage/TodoFileStore.swift; platform/ios/plain_todo/API/Dropbox/DropboxClient.swift -->

### Why are my Windows notes missing on my phone?

The Windows app keeps its notes in the local
`data/notes.json`, not in `todo.txt`.
Ordinary exports and the direct Dropbox connection do not sync those notes.
<!-- Verified from: platform/windows/plain_todo/config/path_handler.py; docs/DROPBOX.md -->

### Does switching to iCloud move my current tasks?

No. On iPhone and Mac it selects the app's iCloud file and creates an empty
file if needed. Export your current list first if you need a separate copy.
<!-- Verified from: platform/ios/plain_todo/Storage/TodoFileStore.swift [configureICloudTodoFile]; platform/ios/plain_todo/ContentView.swift [exportCurrentFile]; platform/mac_os/plain_todo/Storage/StorageController.swift [useICloud] -->

### Do iPhone and Mac share one list?

Yes, if both use iCloud Drive or the same Dropbox paths. With iCloud Drive
selected on each, both apps open the same `todo.txt` in the app's Plain Todo
folder, and Apple keeps it in step between your devices.
<!-- Verified from: platform/mac_os/plain_todo/Storage/StorageController.swift [ICloudContainer]; platform/ios/plain_todo/Storage/TodoFileStore.swift [configureICloudTodoFile] -->

### How do I return Windows to a local file?

In the Windows app, open **File > Dropbox Connection...**,
choose **Disconnect and use local file**, and restart. Your previous local-file
settings are retained.
<!-- Verified from: docs/DROPBOX.md; platform/windows/plain_todo/ui/gui/views/settings/dropbox_dialog.py -->

## Feedback

Send bug reports and feature requests to
[feedback@plaintxtoffice.com](mailto:feedback@plaintxtoffice.com) or through the
[feedback web form](https://plaintxtoffice.com/feedback/). The Android, iPhone,
Mac, and Windows apps also have a feedback screen
with three actions: **Report a Bug** and **Request a Feature** draft the email
for you, and **Use the Web Form** opens the feedback web form in your browser
for people without an email app.

| Platform | How to open feedback |
| --- | --- |
| Android | Tap **Send Feedback** under the add box on the home screen, in **Settings** above **About**, or on the **About** screen. |
| Windows | Click **Send Feedback** beside **+ Add Task**, choose **Help > Send Feedback...**, or use **Send Feedback** in **Edit > Settings...** or the About window. |
| iPhone | Tap **Send Feedback** under the file line on the home screen, in **Settings** above **About**, or on the **About** screen. |
| Mac | Click **Send Feedback** in the toolbar, choose **Help > Send Feedback…**, or use **Send Feedback** in **Settings** or the About window. |
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/Feedback.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/About.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/SettingsDialog.kt; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/TodoAppScreen.kt; platform/windows/plain_todo/ui/gui/feedback.py; platform/windows/plain_todo/ui/gui/views/menu_bar/main_menu.py [_build_help_menu]; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py; platform/windows/plain_todo/ui/gui/views/settings/settings_dialog.py; platform/windows/plain_todo/ui/gui/views/about/dialog.py; platform/ios/plain_todo/Feedback.swift; platform/ios/plain_todo/About.swift; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/SettingsSheet.swift; platform/mac_os/plain_todo/Views/FeedbackView.swift; platform/mac_os/plain_todo/Views/MainWindow.swift; platform/mac_os/plain_todo/Views/AboutView.swift; platform/mac_os/plain_todo/Views/SettingsView.swift; platform/mac_os/plain_todo/Views/TaskCommands.swift -->

### Send feedback on Android

1. Tap **Send Feedback** on the home screen, in **Settings**, or on the
   **About** screen.
1. Tap **Report a Bug** or **Request a Feature**. Your email app opens a draft
   addressed to `feedback@plaintxtoffice.com` that already contains the app
   version, the Android version, and the device model. Your tasks are not
   included. Versions 1.0.2 and 1.0.3 have a single **Send feedback** button
   and address the draft to `support@plaintxtoffice.com`.
1. Describe what happened or what you would like, review the draft, and send
   it. Nothing is sent until you send the email.
1. To use the website instead, tap **Use the Web Form**. Your browser opens the
   feedback form at
   [plaintxtoffice.com/feedback](https://plaintxtoffice.com/feedback/). The
   screen also has a **Privacy Policy** button.

If no email app is installed, the app says so; use the web form or write to
that address directly. If no browser is installed, the app says so; use the
email draft or write to that address.
<!-- Verified from: platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/Feedback.kt; platform/android/app/src/main/res/values/strings.xml; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/ui/sheets/AppLinks.kt -->

### Send feedback on Windows

1. Click **Send Feedback** beside **+ Add Task**, or choose
   **Help > Send Feedback...**.
1. Click **Report a Bug** or **Request a Feature**. Your email app opens a
   draft addressed to `feedback@plaintxtoffice.com` that already contains the
   app version and the Windows version. Your tasks are not included.
1. Describe what happened or what you would like, review the draft, and send
   it. Nothing is sent until you send the email.
1. To use the website instead, click **Use the Web Form**.

If no email app is set up, the dialog says so; use **Use the Web Form** or
write to `feedback@plaintxtoffice.com` from any email account.
<!-- Verified from: platform/windows/plain_todo/ui/gui/feedback.py; platform/windows/plain_todo/ui/gui/views/root_window/panes/task_view.py -->

### Send feedback on iPhone

1. Tap **Send Feedback** under the file line on the home screen, in
   **Settings**, or on the **About** screen.
1. Tap **Report a Bug** or **Request a Feature**. Your email app opens a draft
   addressed to `feedback@plaintxtoffice.com` that already contains the app
   version, the iOS version, and the device model. Version 1.3.0 addresses it to
   `support@plaintxtoffice.com`. Your tasks are not included.
1. Describe what happened or what you would like, review the draft, and send
   it. Nothing is sent until you send the email.
1. To use the website instead, tap **Use the Web Form**.
1. Tap **Done** to close the screen.

If no email app is set up, the screen says so; use **Use the Web Form** or
write to `feedback@plaintxtoffice.com` from any email account.
<!-- Verified from: platform/ios/plain_todo/Feedback.swift; platform/ios/plain_todo/ContentView.swift; platform/ios/plain_todo/Views/SettingsSheet.swift [SettingsSheet]; platform/ios/plain_todo/About.swift -->

### Send feedback on Mac

1. Click **Send Feedback** in the toolbar, or choose **Help > Send Feedback…**.
1. Click **Report a Bug** or **Request a Feature**. Your email app opens a
   draft addressed to `feedback@plaintxtoffice.com` that already contains the
   app version and build number, the macOS version, and the Mac model. Your
   tasks are not included.
1. Describe what happened or what you would like, review the draft, and send
   it. Nothing is sent until you send the email.
1. To use the website instead, click **Use the Web Form**.

If no email app is set up, the window says so; use **Use the Web Form** or
write to `feedback@plaintxtoffice.com` from any email account.
<!-- Verified from: platform/mac_os/plain_todo/Views/FeedbackView.swift; platform/mac_os/plain_todo/Views/MainWindow.swift -->

## Glossary

| Term | Meaning |
| --- | --- |
| todo.txt | A plain-text working task list, with one task per line. |
| done.txt | The archive used to retain completed tasks. |
| Priority | An optional uppercase letter indicating importance. |
| Project | A `+name` tag grouping related work. |
| Context | An `@name` tag describing where or how work happens. |
| Due date | A target completion date recorded as `due:YYYY-MM-DD`. |
| Threshold date | A start date recorded as `t:YYYY-MM-DD`. |
| App Storage | On Android, the app's private folder, removed from the device when the app is uninstalled. |
| External File | On Android, a task file you chose with the system file picker. |
| Dropbox revision | The remote file version used to detect changes before a save. |
<!-- Verified from: docs/todo_txt_format.md; platform/android/app/src/main/kotlin/com/plaintxtoffice/plaintodo/storage/TodoFileStore.kt; platform/ios/plain_todo/Views/SettingsSheet.swift; docs/DROPBOX.md -->
