<img src="icon.png" width="96" alt="">

# Bridgewing

[Italiano](README.md)

**Up to version 0.1.29 it was called Plancia.** If you already have it, update it as usual: your data and settings stay.

Ship instruments for Star Citizen on an Android phone or tablet, or on a second screen of the PC.

A small program on your gaming PC reads the game's telemetry and shows it on the tablet, over your home network: speed dial with your ship's reference speeds, heading, fuel, shields and hull, quantum travel, location, vitals, contracts and reputation, ship sheets, blueprints and armor sets. From Controls the tablet is also a button deck: large keys that change by themselves with what you are doing.

In Ships you build your own hangar: choose the components you fitted and the values are worked out again. With a party you see how your friends are doing while you play.

## Download

Get the zip of the latest version from the [releases](https://github.com/SharX84/plancia/releases/latest) and extract it in a folder of your choice.

You need a Windows PC with Star Citizen installed. There is nothing else to install.

## How to use it

1. Double-click `Bridgewing.exe`. Windows may say the program is not recognized, because it is not signed: choose **More info**, then **Run anyway**.
2. Bridgewing's page opens with a QR code. Bridgewing keeps running as an icon next to the clock: a click opens the page again, the right button closes it.
3. On your Android tablet or phone, on the same Wi‑Fi network, point the camera at the QR code.
4. On the page that opens tap **Download the Android app**, install it, then tap **Open in the app**.
5. Start Star Citizen. When you enter the game the telemetry connects by itself.

The language follows your device. You can choose it in **Settings**, **Customize**.

Without the game you can press **Try with simulated data** to see the instruments at work.

## Turn on the game's telemetry

To be done once.

1. Open the Command Prompt, type this line and press Enter. Then close the launcher completely, also from its icon next to the clock, open it again and start Star Citizen:

```
setx GRPC_CLIENT_SERVER_ENABLED true
```

2. Since version 5.0 the game also asks for a passphrase. In the game open the **Options**, look for the **Game Telemetry** settings and copy the passphrase.
3. On Bridgewing's page on the PC open **Settings**, **Game**, **Game telemetry**: paste it and press **Save**.
4. To use the buttons of **Controls**, turn on **Trigger Actions** too in the same options of the game.

The passphrase stays on your PC and is not sent to tablet or phone.

## On the second screen of the PC, with the mouse or touch

On Bridgewing's page on the PC open **Settings**, **This PC**, **Second screen**, and press **Open on the second screen**. Bridgewing opens in a window of its own: when you tap or click it, the game stays active and keeps keyboard, mouse and joystick. Run the game in a borderless window.

## The Cockpit your way

The Cockpit changes with you: the ship's instruments aboard; place, environment, weapons and gear on foot. Turn the change off in **Settings**, **Customize**, if you prefer a single fixed one.

Press the pencil at the top of the **Cockpit** page to move, resize, remove and add panels. **Your panel** holds up to 12 items of your choice, mixed as you like. **Keys** and **More keys** are two bars of commands. Every panel can have its own palette. Every device has its own layout.

## Party with friends

1. In **Social** press **Create a party**: Bridgewing gives you a six-letter code.
2. Give the code to your friends. They enter it in their Bridgewing, in **Social**.
3. Whoever opened the party decides who joins, can name a deputy, remove someone or move someone to the observers.

You can be in up to 4 parties at once. Everyone needs version 0.1.22 or later; help requests and fleets need 0.1.29.

## Help requests, fleet and Tactical Map

In a party you ask for help with one tap: medic, ship repair, ammo, backup, cargo escort, fuel, pickup. Bridgewing adds who you are, the place and the game server by itself.

- Whoever helps and whoever asked can call it off at any time: the other side gets a notice at once.
- **Fleet:** joins several parties with a code of its own and links to other fleets, if both accept. Requests reach owners and deputies.
- **Tactical Map:** in **Social**, or over the Cockpit. A 3D hologram you turn, move and zoom: every party is a sphere, and a line shows who is going to help whom, with distance and arrival.
- **Bell:** at the top, it gathers requests and notices.

## Updates

On the page on the PC open **Settings**, **Updates**: press **Check for updates**, then install. Your data stays where it is.

Bridgewing downloads new versions by itself, while the game is closed, and you install them with one tap. If you only want to be told, turn off **Download new versions by itself**.

To have it start when you turn on the PC, turn on **Start with Windows** in **Settings**, **This PC**.

## Data sources

- Ship sheets, blueprints and missions: [Star Citizen Wiki](https://api.star-citizen.wiki), community data extracted from the game files.
- List of ships, roles and photos: [UEX](https://uexcorp.space).
- Contracts, only if you installed it in the game: [StarStrings by MrKraken](https://github.com/MrKraken/StarStrings). Bridgewing reads the file from the game's folder, does not contain it and does not send it.

Thanks to the people who maintain them. Bridgewing is free and has no commercial purpose.

## Privacy

Bridgewing works on your home network. Your data stays on your PC, in the `.data` folder next to `Bridgewing.exe`. Bridgewing does not read the game's memory and does not modify the game.

The only exception is the party, and only while you have one open. Then Bridgewing sends to the people in the party, through a service on the Internet: name, ship and its flight data, seat aboard, health, shields, hull, where you are and on which game server, and the armor, weapons and gear you are wearing. If the party is in a fleet, its other parties see name, ship, how you are, place and server too; linked fleets see only the parties, how many people and where, and the requests. If you set out to help somebody, they also see where you are heading and how far you are. Nobody can send commands to your game, and once you leave the party nothing more is sent.

## Notes

A fan project, not affiliated with Cloud Imperium Games or Roberts Space Industries. Star Citizen is a trademark of its respective owners.

Copyright (c) 2026 SharX84. All rights reserved. See [LICENSE](LICENSE).
