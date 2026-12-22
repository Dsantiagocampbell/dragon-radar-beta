# Dragon Radar (beta)

A client and helper for Dragon Ball Evolution (DBE), for Windows.

## Download

**[DragonRadar-Beta-Windows.zip](https://github.com/Dsantiagocampbell/dragon-radar-beta/raw/main/DragonRadar-Beta-Windows.zip)** (beta 21, 2026-12-22). From this one on, **Check for updates** and **Update now** in the app keep it current.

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

### If you were given a log repository and token

Type them once on the same card, then use **Send game log** instead. Never post the token in Discord. New log lines are then also sent once a day and when a plan ends by itself; type `/uploadlog off` to send only when you press the button. These logs **include tells and whispers**. Type `/privatelog on` to stop recording them; ones already recorded stay in the log.

## Problems

If it will not start, send the file `%LOCALAPPDATA%\DragonRadar\server.log` to the beta testers' Discord.

SHA-256 of the zip: `75bb9c214e8a21b10f566d9eeae75dca846d700e998819e2a972a77481ae809d`
