<img src="icon.png" width="96" alt="">

# Bridgewing

[Italiano](README.md)

Ship instruments for Star Citizen on a tablet, a phone or a second screen of the PC. Up to version 0.1.29 it was called Plancia.

- **Cockpit:** speed, heading, fuel, shields, hull, quantum. You arrange the panels.
- **Controls:** a button deck that changes with what you do, and a keyboard that presses the game's keys.
- **Contracts, blueprints and ships**, with their cards.
- **Party and fleet:** see how your friends are doing and ask for help with one tap.
- **Tactical Map:** parties, beacons and who is going to whom, in 3D, who is in Arena Commander, and for a few seconds the ships destroyed and the pilots dead.

## Download

Get the zip of the latest [version](https://github.com/SharX84/plancia/releases/latest) and extract it in a folder. You need a Windows PC with Star Citizen.

## How to use it

1. Double-click `Bridgewing.exe`. If Windows warns you, choose **More info**, then **Run anyway**.
2. Choose how to open it: **Windows window**, recommended for the best compatibility, or **Browser**. You can change it in **Settings**, **This PC**.
3. With your tablet or phone, on the same Wi‑Fi network, point the camera at the QR code. It is always at the top and in **Settings**, **Connect**, for any phone or tablet.
4. On Android tap **Download the Android app**, install it, then tap **Open in the app**.
5. Start Star Citizen.

To open Bridgewing again double-click the icon next to the clock.

If you use a firewall, allow `Bridgewing.exe`, incoming and outgoing.

## The game's telemetry

Once.

1. In the Command Prompt type this line and press Enter:

```
setx GRPC_CLIENT_SERVER_ENABLED true
```

2. Close the launcher completely, also from its icon next to the clock, open it again and start the game.
3. In the game open **Options**, **Game Telemetry**: copy the passphrase and turn on **Trigger Actions**.
4. On the page on the PC open **Settings**, **Game**, paste the passphrase and press **Save**.

## Second screen of the PC

Run the game in a borderless window, then open **Settings**, **This PC**, **Open on the second screen**. The game stays active while you use the window.

## Overlay on the game (trial)

Set the game to a borderless window, then turn it on in **Settings**, **Overlay**. You see the Tactical Map over the game, and with a party open your companions too. There you add boxes (maps, companions, notices, game performance), up to 8, and choose for each what it shows, limits and colors; also from the pad, while you play. Press **Insert** to click on the boxes, press it again to go back to the game. Among the companions, who is nearest to 0 is on top, who is dead at the bottom. The **Overlay** switch on the phone's Tactical Map makes the two maps move together.

## Cockpit

Press the pencil at the top: move, resize, remove and add panels. The button beside it opens the presets, up to 4 per page; the Cockpit has its own aboard and on foot. Aboard the Cockpit opens, on foot Pilot; the lock at the top holds the page. Language, colors, text size, ship in the Cockpit, key style and automatic behaviors are in **Settings**, **Customize**.

In Pilot the figure moves with your health. To keep it still: **Customize**, **Pilot animation**.

## Keyboard

In **Controls**, **Keyboard**, each button presses a key of the game, only while the game is in front. Turn it on at the PC with **Turn the simulated keys on**. With **Edit** choose key, icon and name, or tie the button to a function of the game; **Add** makes a button of your own. When you choose a key it tells whether it already does something in the game or another button uses it. The buttons also go in the bars of the Cockpit and Pilot. Eject, self-destruct and cargo drop are not there.

## Party and fleet

1. In **Social** press **Create a party** and give the code to your friends, or enter theirs.
2. To ask for help tap the beacon you need. It can be called off at any time.
3. To join several parties, create a fleet or enter its code.

Beacons and fleet: everyone needs 0.1.29 or later.

## Updates

Right button on the icon next to the clock, **Update Bridgewing**. Or on the PC: **Settings**, **Updates**.

## Security and privacy

- Tablets and phones only get in with the code. **Change code** disconnects them all.
- Your data stays on the PC, in the `.data` folder. The passphrase is encrypted.
- Bridgewing does not read the game's memory and does not modify the game.
- The simulated keys stay off until you turn them on at the PC.
- In a party the others see name, ship and flight data, seat, health, shields, hull, place or Arena Commander mode, server, gear and, for a minute and a half, the ships you destroy or lose, through a service on the Internet. In a fleet, the other parties see name, ship, condition, place and server; linked fleets only the parties, the beacons and the meeting point. Whoever sees your ammo beacon also sees your weapons. If you go and help, they also see destination and distance. Nobody in the party can send commands to your game. Outside a party nothing is sent.
- On the Wi‑Fi the data is not encrypted: use it on your home network.

## Data sources

- Ships, blueprints and missions: [Star Citizen Wiki](https://api.star-citizen.wiki), community data extracted from the game files.
- List of ships, roles and photos: [UEX](https://uexcorp.space).
- Ship outlines: "Sagome wireframe" by Bridgewing, drawn from scratch, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Measures from UEX, Star Citizen Wiki and [FleetYards](https://fleetyards.net).
- The game's default keys: [Star Citizen Wiki](https://starcitizen.tools/Guide:Controls), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- Contracts, if you installed it in the game: [StarStrings by MrKraken](https://github.com/MrKraken/StarStrings). Bridgewing reads the file, does not contain it and does not send it.

Thanks to the people who maintain them.

## Notes

A free fan project, not affiliated with Cloud Imperium Games or Roberts Space Industries. Star Citizen is a trademark of its respective owners.

Copyright (c) 2026 SharX84. All rights reserved. See [LICENSE](LICENSE).
