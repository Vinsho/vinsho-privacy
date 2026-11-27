# Kapsa Privacy Policy

Last updated: November 27, 2026

Kapsa is a voice notes app provided by Vinsho. You record a short voice note, and Kapsa turns it into text and files it into your Markdown pages, called pockets. This policy explains how the app handles information. Features may vary by platform and version.

## Pockets and local storage

Kapsa stores your pockets on your device as Markdown files, together with each pocket's name, folder, colour, icon and pin order. It also keeps a capture history (up to the latest 200 captures) with each transcript and the changes it made, so you can undo them. App preferences, such as theme, language, the selected AI model and your voice-input consent, are stored locally.

Kapsa works without an account. Without one, pockets stay on your device and are not sent to the developer. Information leaves the device only through the features described below. On Android, the operating system may include Kapsa's app data in your device backup according to your system backup settings.

## Microphone and recordings

Kapsa uses the microphone only while you record: after you press Record, or start a recording with a Quick record trigger you set up (such as the home-screen shortcut, Quick Settings tile or Pixel Quick Tap), including from the lock screen. A recording stops when you press Stop, cancel, leave the app, or reach the five-minute limit. Cancelling deletes the recording.

A finished recording is saved as an audio file on your device until it has been transcribed. If you are offline or signed out, it stays queued on the device and is processed later. After a successful transcription, the audio file is deleted from the device.

## Transcription and AI filing with your ChatGPT account

Kapsa's voice features use OpenAI services through your own ChatGPT account. Before your first recording, Kapsa asks for consent to send audio to OpenAI. You sign in with ChatGPT by entering a code on OpenAI's sign-in page; Kapsa stores the resulting access and refresh tokens in your device's secure storage and uses them only to call these services on your behalf. Kapsa never receives your ChatGPT password.

When a recording is processed, Kapsa sends to OpenAI:

- the audio recording, for transcription;
- the transcript, today's date, and a summary of your pockets so the note can be filed: each pocket's path, name, folder and icon, up to its 40 most recent items, and the available icon and colour names.

OpenAI returns the transcript and a proposed list of changes. Kapsa checks these changes on your device before applying them to your pockets. Kapsa also asks OpenAI which models your account can use, to choose one for filing.

OpenAI processes this information as a provider of the ChatGPT account you signed in with, under its own terms, privacy policy and your account settings. See the [OpenAI Privacy Policy](https://openai.com/policies/privacy-policy/). These services are available to Kapsa through your ChatGPT sign-in and may change or stop working. Do not record information you are not willing to send to OpenAI. Signing out removes the stored tokens from the device; it does not delete information OpenAI already received.

## Accounts, sync and sharing

Signing in to sync is optional. You sign in with Google or Sign in with Apple; Kapsa creates an account on the Kapsa server (kapsa-pocket.vinsho.org), operated by the developer. The account stores your name and email address as provided by Google or Apple (Apple may provide a private relay address), the identifier of your sign-in provider, and whether your account has Premium. Kapsa keeps the server's sign-in token in your device's secure storage.

While you are signed in, Kapsa sends to the server the pockets that sync for your account: their names, folders, colours, icons, pin order and content, and later changes to them. Syncing your own pockets requires Premium; pockets shared with you sync for everyone. The server keeps the latest version of each pocket so your devices can download it, and keeps deleted pockets and items for 30 days so that every device can catch up, then removes them.

When you share a pocket, the server creates an invite code valid for 7 days and stores only a hash of it. Anyone who has the code or its QR code can join until it expires. Members of a shared pocket can read and change its content and see the names of the other members. The owner can remove members; members can leave.

You can sign out at any time; pockets shared by others then leave your device and your own pockets stay on it. Deleting your account in Settings deletes it from the server together with the pockets you own, including for the people you shared them with.

Google Sign-In and Sign in with Apple are covered by the [Google Privacy Policy](https://policies.google.com/privacy) and the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

## Backups and files

You can save a backup file of your pockets and open one to restore. A backup contains all pockets with their names, folders, colours, icons and pin order. It does not contain queued recordings or capture history. When you save or share a backup, the destination you choose receives it under its own privacy practices.

On Android, you can connect Google Drive to save backups in an app-managed folder in your Drive. Kapsa uses Google Sign-In and the limited `drive.file` permission to work only with files it creates or that you authorize for the app; it does not request access to all of your Drive files. Google account identifiers and authentication credentials are used to connect the chosen account and authorize backup operations. Google receives the backup contents and ordinary connection information.

On iOS, you can select a backup folder through the system document picker, such as an iCloud Drive folder. Kapsa stores access to that folder and writes backup files there. The document provider manages any cloud upload; a successful local write does not guarantee that remote synchronization has finished.

When daily backups are on, Kapsa writes a new backup about once a day while the app is open, without asking you to choose the destination again. Turning daily backups off or changing the destination stops future app-managed backups but does not delete existing backup files. Manage those through Google Drive, Files or the selected provider. Backups are not encrypted by Kapsa; anyone with access to a backup file may be able to read it.

Kapsa uses Google user data only to provide the backup feature you authorize, not for advertising or selling that data. Its use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. Google's processing is covered by the [Google Privacy Policy](https://policies.google.com/privacy); Apple's by the [Apple Privacy Policy](https://www.apple.com/legal/privacy/).

## Advertising, analytics and support

Kapsa does not show advertisements, does not include analytics or crash-reporting services, and does not offer in-app purchases.

If you contact support, the developer receives your email address, message and any attachments you choose to send. Support actions open your email app and do not automatically attach notes, recordings or diagnostic files. Opening external links exposes ordinary browsing information to the destination under its own policies.

## Website

The Kapsa homepage (kapsa.vinsho.org), this policy and the Kapsa terms are static pages without analytics, advertising or tracking scripts. Cloudflare, the website host, may process IP addresses, requested URLs and ordinary request or security information to deliver and protect the site. See [Cloudflare’s Privacy Policy](https://www.cloudflare.com/privacypolicy/).

## Purposes and sharing

Information is processed to provide the features you request, respond to support, protect the app and meet legal obligations. Where applicable data-protection law requires a legal basis, these purposes rely on performance of the service, your consent for voice input and optional backups, legitimate interests in support and security, or legal obligations, as appropriate. You can withdraw optional access through app or system settings, for example by revoking microphone access, signing out of ChatGPT or disconnecting backups; withdrawal does not undo earlier lawful processing.

The developer does not sell your notes or recordings and does not use them for advertising. Synced pockets on the Kapsa server are used only to provide sync and sharing. Information is shared only with the providers described above, people you share pockets with, recipients you choose, or where legally required or necessary to protect rights and security.

## Retention, deletion and your rights

Pockets remain on your device until you delete them in the app, clear app data or uninstall Kapsa, subject to operating-system backup and restore behaviour. Deleting a pocket does not remove copies in earlier backups or files you shared; delete those separately. Queued recordings are deleted after transcription; capture history keeps the latest 200 captures.

You may have rights to access, correct, export or delete personal information, restrict or object to processing, withdraw consent, and complain to a data-protection authority. For information controlled by the developer, including your Kapsa account and synced pockets, contact [vinsho.read@gmail.com](mailto:vinsho.read@gmail.com) with the subject **Kapsa privacy request**, or delete your account in Settings. The developer cannot retrieve or erase information stored only on your device, in your backups, or with OpenAI, Google or Apple. Contact those providers directly for information they hold.

## Children

Kapsa is not directed to children and is intended for users old enough to use a ChatGPT account under OpenAI's terms.

## Security and international processing

Kapsa relies on operating-system storage and access controls, secure storage for sign-in tokens, HTTPS for network requests, access rules on the Kapsa server, and the security controls of connected providers. It does not add its own end-to-end encryption to pockets, synced data or backup files. Protect your device and backup destinations; no storage or transmission method is completely secure.

OpenAI, Google, Apple, Cloudflare, the Kapsa server's hosting provider and email or document providers may process information outside your country under their policies and applicable transfer safeguards.

## Changes and contact

This policy may be updated as Kapsa changes. The date above identifies the current version; material changes will receive additional notice where required.

Contact: [vinsho.read@gmail.com](mailto:vinsho.read@gmail.com). See also the [Kapsa Terms of Service](kapsa-tos.md).
