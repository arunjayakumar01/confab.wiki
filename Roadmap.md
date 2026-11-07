macOS is the only platform tested so far. The code is built on cross-platform foundations, but web, Linux and Windows have not been finished or tested end to end.

## 🌐 Web

The interface already runs in a browser against the local stand-in for Google.

- [ ] Hosted sign-in, with tokens kept on a server rather than in the browser
- [ ] A server-side proxy for Google's APIs and for attachments
- [ ] Browser notifications that work when the tab is in the background
- [ ] Installable as a Progressive Web App

## 🐧 Linux

- [ ] AppImage, `.deb` and `.rpm` packages
- [ ] Sign-in storage tested on GNOME and KDE
- [ ] A polished look without window blur, which Linux doesn't provide here
- [ ] Huddle windows that open in the Chrome profile you are already signed in to
- [ ] Unread counts on the launcher icon

## 🪟 Windows

- [ ] Signed installer
- [ ] Mica and Acrylic glass tested on Windows 10 and 11
- [ ] Huddle windows that open in the Chrome profile you are already signed in to
- [ ] Unread badge on the taskbar icon
- [ ] On-screen shortcut hints that show `Ctrl` instead of `⌘`

## 🍎 macOS

- [x] Runs against a real Google Workspace account
- [ ] Signed and notarised downloads
- [ ] Automatic updates

## 🤖 Workspace assistant

Ask questions about your workspace and get answers from your own data, using the model you choose.

- [ ] Connect a local LLM, so your prompts and workspace data stay on your machine
- [ ] Sign in with Claude to use your Claude account
- [ ] Chat across your calendar, tasks, notes and organisation chats
