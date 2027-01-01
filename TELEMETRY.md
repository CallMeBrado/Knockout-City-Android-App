# Anonymous logs

Knockout City for Android sends anonymous logs and pictures of the game to its maintainer's own server, `logs.callmebrado.xyz`, so that problems can be found and fixed on many kinds of phones and tablets. **They are on by default.** This page lists everything they hold.

**To turn them off:** open the settings over the game (tap the frame counter, or press **L3 and R3** together), then *More settings*, and set *Anonymous logs, pictures* to *off*. When they are off, nothing is sent: no logs, no pictures and no messages.

**The first time you use the app, logs of the setup are sent before you can reach that switch,** because the settings open over the game. They hold no pictures.

## What is sent

| What | When |
| --- | --- |
| Whether the game is loading, being played, closed or crashed; frames per second; the picture's size; the preset; how close to too hot the device is; how long it has been running; this app's version | About once a minute, and once more when the game closes. After a crash, the next start sends it, with Android's reason |
| **The device**: its maker and model number (such as "Samsung SM-X818U"), graphics chip and driver, processor, memory, screen size and Android version | With each report. They are the same on every device of that kind |
| **How the setup goes**, from the moment the app opens: which step it is on, whether signing in to Steam and Pirate Radio worked (only worked or failed, with the error number), download progress and errors, and how making the game ready went | With each report |
| New lines of the app's own log: how the start went, frame times, errors from the graphics driver, and the game's error and crash lines | With each report, up to 4 MB each time you play |
| **A small picture of the game** (at most 480 x 360) | About a minute after the first report, then at times the maintainer sets, from every 15 seconds to never. The server keeps them until they are deleted |
| **Live pictures of the game** (at most 1280 x 720, up to 15 a second) | Only while the maintainer is watching that device on the server's private page, to look into a problem. The server shows them and doesn't keep them |
| A question whether there is a message, with this app's name and version | Every 5 seconds |

Reports carry two random numbers: one made on your device the first time, so that reports from one device can be told apart, and one for each time you play. Neither is tied to your account.

## What the pictures show

The pictures are of the game as it is on the screen, and nothing on the screen tells you when one is taken. The game is always online, so **they can show your player name, other players' names, and chat**. They hold only the game: never the start screen with its sign-in, other apps, notifications, sound, or a camera or microphone. Only the maintainer can see them. To send none, turn *Anonymous logs, pictures* off.

## What is left out of the logs

- Your Pirate Radio account, player name, sign-in, or the key that joins a server
- Your Steam account name, password, codes, or sign-in. Only whether the sign-in worked is sent
- Other players' names, chat, or the addresses of servers
- The name you gave your device, its serial number, phone number or any Android ID

Only kinds of log lines that are known to be safe go into a report. Your player name, sign-in keys and network addresses are taken out of those as well.

## Good to know

- The server does not keep IP addresses.
- Reports go over plain HTTP, so someone on the same network path could read them. That is why the logs hold nothing private. The pictures travel the same way, and they can show player names.
- If Android can't find the server's address, the app asks a public DNS service (1.1.1.1, then 8.8.8.8 or 9.9.9.9) for it.
- The random number and the last report's log are in the app's private storage; clearing the app's data removes them.
