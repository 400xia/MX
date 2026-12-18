# Privacy policy

Updated December 17, 2026

## MX and your accounts

MX is an all-in-one workspace for macOS. Its Mail module connects to Gmail when you sign in. Other tools use separate system permissions and services, as described below.

## Gmail data

After you grant access, MX uses your Gmail address, send-as identities, labels, message headers, bodies, attachments, drafts and mailbox changes to show your inbox, compose and send mail, search and organize messages. Addresses from your mailbox are used for recipient suggestions on your Mac.

## Storage and deletion

MX uses Google OAuth. It does not receive your Google password. MX stores persistent OAuth credentials in the macOS Keychain. Requests to Gmail use HTTPS. Account settings, cached mail, drafts, reminders and recent recipients are stored on your Mac. Local mail data can remain until you clear the cache or remove an account in MX settings. Removing an account disconnects it from MX. Clearing the cache does not erase messages at Google. Files saved to Downloads stay there until you delete them yourself. You can revoke access at any time in your Google Account connections settings. Mail and drafts stored by Gmail remain subject to your Google account settings.

## Sharing

Mail moves between the Mac and Google. Sending a message shares it with the recipients you select. Loading remote images or following a link can contact the site hosting that content. Images from unfamiliar senders are blocked by default. MX can load images from recognized senders authenticated by Gmail and from brands whose logo Gmail has verified. Image hosts can learn your IP address and when an image was requested. In Settings you can turn off this exception or revoke permission for a sender. You can also allow images for just one message. MX does not sell Google user data, serve advertisements, use Google user data to train AI models, or send mail to the maintainer for processing. Cloudflare serves this website and processes ordinary web requests separately from the desktop app. The website does not ask for access to Gmail. This site does not use advertising or analytics scripts. Public support issues are hosted by GitHub.

## Mail on your Mac

If enabled, Spotlight indexing can include recent mail subjects and senders. Notifications can include previews and sign-in codes. You can turn off automatic copying of verification codes in Mail settings. Text you copy can be available to clipboard tools. When you add an event or task from mail, selected details are saved in your chosen calendar or reminders account, which may sync across your devices. The optional scheduling script runs in your own Google account.

## Other workspace tools

With your permission, MX can work with Calendar, Reminders, Contacts and Notes on your Mac. Changes can sync through the accounts you have configured. Clipboard history keeps copied items locally. Files can browse local folders and transfer selected files to servers you connect over SFTP. Feature availability varies by distribution.

Voice Memos uses the microphone to make recordings. MX saves its recordings and transcripts in iCloud Drive when available, or on your Mac. If you request transcription, MX uses Apple speech recognition on the device where supported. Otherwise, recognition can use Apple’s servers.

Weather sends place searches and selected coordinates to Open-Meteo. Calculator can fetch currency rates from Frankfurter. These services do not receive your Gmail messages from MX.

## On-device Assistant

On compatible Macs, the Assistant uses Apple’s on-device model to work with the mail, calendars, reminders and contacts you have connected. Assistant conversation history is stored locally. Requested mailbox actions use the same connection to Gmail as Mail. The Assistant opens drafts for you to review and send.

## Writing with Apple Intelligence

Starting with MX 0.11.11, Mail uses only the on-device Apple Intelligence model for AI writing. Your notes and, if you enable conversation context, excerpts from up to five messages are processed on your Mac. MX can also suggest a subject locally. If the model is unavailable, you can write manually. There is no online AI fallback. Review the draft before sending. Gmail draft sync and message delivery still use Google.

## Earlier versions

Some builds up to and including 0.11.10 offered DeepSeek for writing. Using that option sent the notes you entered, including anything you pasted, directly to DeepSeek with your own API key. MX did not automatically include conversation history, attachments or recipients in those requests. On older builds with a sharing switch, you can turn it off in Protection & AI. Updating to 0.11.11 removes this option. MX leaves any existing key in macOS Keychain and no longer reads it. Updating does not revoke that key or delete data previously sent. See the [DeepSeek privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html).

## Sender controls and attachment checks

Blocked addresses are kept on your Mac. MX uses Gmail to move matching incoming messages to Spam. When you choose unsubscribe, the publisher can receive its subscription link token and the network address of your Mac. An email-based unsubscribe opens a draft for you to review. Attachment scans run locally with ClamAV. The background signature updater contacts the official ClamAV database service without uploading your files. In version 0.8 and later, new installations offer an optional background service for definition updates and scheduled mail after quitting. You can manage it in the app or in macOS Login Items.

## Website edition and updates

The website edition saves the accepted licence revision, content fingerprint and acceptance time on your Mac. MX does not upload this record. For update checks it requests a release list from mx.markxia.com over HTTPS. You can disable automatic checks in Settings → Updates. MX requests the archive only after you choose to install an update. Cloudflare processes ordinary request data such as the IP address, request time and file path. MX does not include mail, account details or a unique device identifier in these requests. Updates for this edition do not use iCloud Drive.

## Personal builds and updates

Personal builds may check the configured iCloud Drive folder for signed app updates. Starting with MX 0.11.11, your sender image preferences stay on each Mac. The app no longer copies them to private source backups or installers. Earlier private distribution builds could include a hash of the mailbox and sender addresses and the image preference. Older backups and builds may retain those entries. The public documentation contains no mailbox preferences or app builds.

## Google API data

MX’s use and transfer of information received from Google APIs follows the Google API Services User Data Policy, including the Limited Use requirements.

## Contact

For private questions about privacy or deletion, use the support email shown on Google’s MX consent screen. For general product support, visit [MX Support](https://github.com/400xia/MX/issues). Issues are public. Keep mail, screenshots, personal identifiers and logs out of public posts. Report security problems through [private vulnerability reporting](https://github.com/400xia/MX/security/advisories/new).

[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy) · [Google Account connections](https://myaccount.google.com/connections)
