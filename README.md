# Dragon Radar (beta)

A client and helper for Dragon Ball Evolution (DBE), for Windows.

## Download

**[DragonRadar-Beta-Windows.zip](https://github.com/Dsantiagocampbell/dragon-radar-beta/raw/main/DragonRadar-Beta-Windows.zip)** (beta 20, 2026-12-22). From this one on, **Check for updates** and **Update now** in the app keep it current.

1. Unzip it anywhere (for example your Documents folder).
2. Double-click **Start Dragon Radar.bat**. Your browser opens the app.
3. Log in to the game inside the app.

It brings its own Python, so there is nothing else to install. Windows may warn that the file is from the internet: choose **More info**, then **Run anyway**.

## Your privacy

- Your game login is kept in Windows Credential Manager on your own PC. It is never written to logs and never uploaded.
- The app only listens on your own PC (127.0.0.1).
- Your data stays in `%LOCALAPPDATA%\DragonRadar`.
- Game logs are sent only if you set up log upload (below). A log holds what the game showed you and the commands you typed, **including tells and whispers**, unless you type `/privatelog on` first.

## Send a game log with a comment

For testers who were given a log repository and token:

1. Open **More**, then **Send game log**. Type the repository and token there once. Never post the token in Discord.
2. Write what happened, what you expected, and about when.
3. Press **Send game log**. Your comment goes on top of the log.

Once set up, new log lines are also sent once a day and when a plan ends by itself. Type `/uploadlog off` to send only when you press the button.

## Problems

If it will not start, send the file `%LOCALAPPDATA%\DragonRadar\server.log` to the beta testers' Discord.

SHA-256 of the zip: `18837063d13c014069cf89bfbf9bb011546b5e290efcdae57097bd889a3af338`
