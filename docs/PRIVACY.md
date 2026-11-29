# Plain Todo privacy policy — publication draft

<!-- Covers the iOS and Android apps. Add Windows and macOS behavior after
those ports are verified. -->

Updated November 27, 2026.

## Tasks and file access

Tasks and completed-task archives are stored in the app's own storage or in
files you choose. The app stores its settings, and what it needs to reopen files
you chose, on your device. Task text can contain priorities, dates, projects,
contexts and other metadata.

## File providers and exports

Changes are written directly to the selected task and archive files. If you
choose iCloud Drive, Dropbox or another provider, that provider may upload,
synchronize or retain those files under its own policies. Export creates a copy
at the destination you choose. The app does not operate its own task server.

## Notifications

On iPhone, notification permission is used only for the app icon badge. The app
shows no notification alerts and has no remote push-notification service. You
can change permission in iOS Settings. On Android, the app sends no
notifications.

## Removing data

Delete tasks to remove their lines from the current task file. Archiving moves
completed tasks to done.txt rather than deleting them. You control archived and
exported files wherever you keep them. Switching to a local file does not delete
the previous external file. Deleting the app removes its local data and file
access, but external files, provider copies and device backups may remain, and
on iPhone so may a saved Dropbox connection in the Keychain.

## Developer services

This version contains no developer-run analytics, advertising or account
service. Device backups and services you choose, such as sharing destinations or
file providers, follow their own settings and policies.

## Plain Todo for iPhone

Plain Todo for iPhone keeps your tasks and completed-task archive (todo.txt and
done.txt) in the app's Documents folder on your device, in the app's Plain Todo
folder in iCloud Drive if you turn on Sync with iCloud Drive, or in files you
choose through Files. Changes are written straight to those files, and Export
writes a plain-text copy to a destination you choose. The app stores its
settings, bookmarks that let it reopen files you chose and the name of their
file provider on your device. With iCloud Drive sync on, Apple stores and syncs
the files in your iCloud account under its own policies. The app has no
accounts, advertising, analytics or tracking.

The app connects to the internet only for Dropbox. If you connect Dropbox in
Settings, you sign in on Dropbox's own page in a secure browser window, and the
app never sees your Dropbox password. The app then sends task and archive
contents directly between your device and your own Dropbox account over HTTPS;
they never pass through Plain Text Office servers. The app's Dropbox key is
built into the app and identifies the app, not you. Your connection, meaning the
refresh credential, the task and archive file paths and a copy of that key, is
saved in the device's Keychain for this device only, and is not saved in
todo.txt or exported. Disconnect removes that Keychain record and asks Dropbox
to revoke the authorization, without deleting Dropbox files. Keychain records
can survive app removal, so disconnect before uninstalling if you want to remove
the saved connection. You can also revoke the app's access in Dropbox. Dropbox
handles your files under its own policies.

The app asks for notification permission only to show the number of open tasks
due today or earlier on its app icon badge. It shows no notification alerts,
plays no sounds and has no push-notification service.

If you choose Send Feedback, the app opens your email app with a draft
addressed to <feedback@plaintxtoffice.com> (<support@plaintxtoffice.com> in
version 1.3.0) that includes the app name, version and build number, the iOS
version and the device model. You can also open our contact page instead.
Nothing is sent unless you send it. Task contents and file names are never
included.

If iCloud Backup or a computer backup is turned on, it can include the files in
the app's Documents folder and your settings. Files in iCloud Drive are kept by
iCloud Drive rather than in the backup. A saved Dropbox connection is not
restored onto another device, so you connect again there. Deleting the app
removes its Documents folder, settings and file bookmarks; files you chose
elsewhere, iCloud Drive and Dropbox files, backups and a saved Dropbox
connection in the Keychain may remain. The app writes no diagnostic logs of its
own.

## Plain Todo for Android

Plain Todo for Android keeps your tasks in a file in the app's private storage
or in a task file you choose with Android's file picker. Changes are written
straight to that file, and Export writes a plain-text copy to a destination you
choose. Android remembers that you allowed the app to read and write a file you
picked. The app has no accounts, advertising or analytics, and sends no
notifications.

The app uses internet access only for Dropbox. If you connect Dropbox in
Settings, the app sends task and archive contents directly to Dropbox over
HTTPS; they never pass through Plain Text Office servers. Your app key, file
paths and refresh credential are encrypted with an Android Keystore key in
private app storage, and are not saved in todo.txt or exported. Disconnect
removes that stored credential and asks Dropbox to revoke the authorization,
without deleting Dropbox files. You can also revoke the app's access in
Dropbox. Dropbox handles your files under its own policies.

If you choose Feedback, the app opens your email app with a draft addressed to
<feedback@plaintxtoffice.com> (<support@plaintxtoffice.com> in versions 1.0.2
and 1.0.3) that includes the app version, Android version and device model. You
can also open our contact page instead. Nothing is sent unless you send it. Task
contents are never included.

Android backup is turned on for this app. Files in app storage and your
settings can be included in Android backup and device-to-device transfer, if
you have those turned on. A saved Dropbox connection is not included.
Uninstalling the app removes its local files and the saved connection; files
you chose elsewhere and Dropbox files remain. If you share usage and
diagnostics with Google, Google may give us aggregated crash and performance
information.

## Apple diagnostics

If you choose to share analytics with app developers in iOS Settings, Apple may
give us crash reports and statistics about how the iPhone app is used, such as
how many devices opened it. We use them only to troubleshoot problems and
improve the app. The app writes no diagnostic
logs of its own. Apple controls its system-generated reports; we cannot
guarantee those reports contain no sensitive information.

## Questions

Contact opens our website. We use the name, email address and message you
provide to respond to your request. Service providers may process this
correspondence for us. We retain it as needed to resolve the request or meet
legal obligations. Use the same contact form to request deletion.

Contact Plain Text Office: <https://plaintxtoffice.com/contact/>
