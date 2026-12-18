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

## Optional AI writing

Apple Intelligence runs on compatible Macs. In version 0.8 and later, new installations default to Apple Intelligence and ask for permission before sharing writing notes with DeepSeek. You can withdraw that permission in Protection & AI. When you choose Generate with DeepSeek, MX sends the notes you enter in the writing box directly to DeepSeek using your own API key. This can include personal information you paste. It fills an empty draft with a subject and body for you to review before sending. When replying with conversation context enabled, Apple Intelligence processes excerpts from up to five messages in that conversation on your Mac. MX also uses on-device processing to suggest a subject for a body you type. Conversation history, attachments and recipients are not supplied to DeepSeek. The DeepSeek key stays in the macOS Keychain. [DeepSeek privacy policy](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html).

## Sender controls and attachment checks

Blocked addresses are kept on your Mac. MX uses Gmail to move matching incoming messages to Spam. When you choose unsubscribe, the publisher can receive its subscription link token and the network address of your Mac. An email-based unsubscribe opens a draft for you to review. Attachment scans run locally with ClamAV. The background signature updater contacts the official ClamAV database service without uploading your files. In version 0.8 and later, new installations offer an optional background service for definition updates and scheduled mail after quitting. You can manage it in the app or in macOS Login Items.

## Personal builds and updates

Personal builds may check for signed app updates using the configured iCloud Drive folder. On devices set up for private build distribution, sender image preferences can be included in private source backups and personal builds as a hash of the mailbox and sender addresses, together with the allow or block choice. Treat these hashes as private. The public documentation contains no mailbox preferences or app builds.

## Google API data

MX’s use and transfer of information received from Google APIs follows the Google API Services User Data Policy, including the Limited Use requirements.

## Contact

For private questions about privacy or deletion, use the support email shown on Google’s MX consent screen. For general product support, visit [MX Support](https://github.com/400xia/MX/issues). Issues are public. Keep mail, screenshots, personal identifiers and logs out of public posts. Report security problems through [private vulnerability reporting](https://github.com/400xia/MX/security/advisories/new).

[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy) · [Google Account connections](https://myaccount.google.com/connections)
