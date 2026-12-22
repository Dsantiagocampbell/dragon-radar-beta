# Dragon Radar (beta)

A client and helper for Dragon Ball Evolution (DBE), for Windows.

## Download

**[DragonRadar-Beta-Windows.zip](https://github.com/Dsantiagocampbell/dragon-radar-beta/raw/main/DragonRadar-Beta-Windows.zip)** (beta 26, 2026-12-22). From this one on, **Check for updates** and **Update now** in the app keep it current.

1. Unzip it anywhere (for example your Documents folder).
2. Double-click **Start Dragon Radar.bat**. Your browser opens the app.
3. Log in to the game inside the app.

It brings its own Python, so there is nothing else to install. Windows may warn that the file is from the internet: choose **More info**, then **Run anyway**.

## Your privacy

- Your game login is kept in Windows Credential Manager on your own PC. It is never written to logs and never uploaded.
- The app only listens on your own PC (127.0.0.1).
- Your data stays in `%LOCALAPPDATA%\DragonRadar`.
- Game logs leave your PC only if you save and share one, or set up log upload (both below).

## Report a problem

1. In the app, open **More**, then **Send game log**.
2. Write what happened, what you expected, and about when.
3. Press **Save log to a file**. It saves the last 2 days, with your comment on top, to your Downloads folder.
4. Send that file to the beta testers' Discord.

The file holds what the game showed you, including character names and what people say in the room, and the commands you typed. Tells, whispers and chat channels are left out as long as that box stays ticked. If you would rather not post it in a channel, send it privately.

### If you were given a tester token

1. In the app, open **More**, then **Send game log**. The repository is already filled in.
2. Paste the token under **Tester log token** and press **Save tester log upload**.
3. From then on, write your comment and press **Send game log**. No file to hand over.

**These logs are public.** Each one becomes an issue on this page that anyone can read. Tells, whispers, chat channels, your game login and your computer's name are left out, but what people say in a room, character names and the commands you typed are in it. Nothing is sent until you press the button. If you would rather not post in public, use **Save log to a file** instead.

Never post the token anywhere. **Remove** on the same card deletes it from your PC.

## Problems

If it will not start, send the file `%LOCALAPPDATA%\DragonRadar\server.log` to the beta testers' Discord.

SHA-256 of the zip: `1f3c4ce79dc6240f85ab0d6de114652f02147e4c78cd33399cfd3d87a5a3c58f`
