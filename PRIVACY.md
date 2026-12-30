# Privacy

*Last updated: 30 December 2026*

Deskwide is a desktop program for Windows. It has no accounts, no ads and no analytics, and its developer has no server that receives your data. What it knows stays on your computer.

## What connects to the internet

| What | When | What is sent |
|---|---|---|
| **GitHub** | Once a day, when you press *Check now*, and when you update | A request for the newest version. You can turn the daily check off in Settings, General |
| **Discord** | Only if you connect it | The sign-in with Discord, and requests for the profile pictures of people in your call |

Like any website, these services see your IP address. Their own privacy policies apply: [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement), [Discord](https://discord.com/privacy).

An IKEA Dirigera hub is reached directly in your home network, and only if you connect it.

The windows of Deskwide are drawn by Microsoft Edge WebView2, a part of Windows. Microsoft describes its data in the [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement).

## Discord

If you connect Discord, Deskwide talks to the Discord program on your computer. It reads the name of your voice channel, who is in it, who is speaking, and the volume and mute settings. It changes them only when you ask for it, or when you mute your microphone in Deskwide.

- This is used only to show the call and its controls. It is not shared with anyone, and no history of calls is kept.
- Profile pictures can stay in a temporary cache on your computer.
- The access is saved on your computer, encrypted for your Windows account.
- Deskwide does not read or send messages.
- **Disconnect** in Settings, Discord calls deletes the access from your computer. You can also withdraw it in Discord, under User Settings, Authorized Apps.

## What is kept on your computer

- Your settings, shortcuts, scenes, window layouts, timer and to-do notes, with copies of them from the last days
- Copies of the pictures and videos you add as wallpapers
- The names of programs and sound devices, with the volumes you chose, and which window belongs to which zone
- The access to Discord and to the IKEA hub, encrypted
- An error log. Nobody receives it unless you send it yourself

## What is only in memory

- **Notifications** are shown and not saved by Deskwide. When you click one, Deskwide looks up in the notifications Windows keeps on this computer what it should open.
- **Clipboard history**, if you turn it on, keeps the last things you copied until Deskwide closes. It leaves out what password managers mark as secret.
- **Clips**, if you turn them on, keep the last part of your main screen and its sound in memory, and your microphone only if you allow it. A file is made only when you save a clip. Clips can contain other people's voices, so ask before you share them.

## Deleting your data

Uninstall Deskwide and choose to delete its data. Clips you have saved are your files and stay in their folder. To delete the data by hand, close Deskwide and remove the `app.deskwide` folders in `%APPDATA%` and `%LOCALAPPDATA%`.

## Changes and questions

Changes to this page are visible in its [history](https://github.com/gottomy2/deskwide/commits/main/PRIVACY.md). For questions, [open an issue](https://github.com/gottomy2/deskwide/issues). Issues are public, so please leave personal details out.
