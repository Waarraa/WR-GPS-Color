<!-- MADE BY WR | WARRAA_ -->
<!-- portwatch-verify-hl2sqezouppa -->
<p align="center"><img src="media/wr_logo.png" alt="WR" width="140"></p>

<h1 align="center">WR GPS Color</h1>

<p align="center"><b>Version: v1.1.3</b><br>
<a href="https://discord.com/invite/FKJ27bhqfJ">Discord</a> · <a href="https://www.youtube.com/@Warraa__">YouTube</a> ·
<a href="https://www.tiktok.com/@warraa_">TikTok</a> · <a href="https://github.com/Waarraa">GitHub</a></p>

![WR GPS Color: any color you want for your GPS route](media/banner.png)

Pick any color for your GPS route in GTA VI story mode, on the minimap and on the big map, instead of the game's
green-blue. One small file. No script hook and no mod menu needed.

## Features

- **Color wheel** in a small in-game menu, opened with **F5**. The route changes at once, the pin when you place a new
  waypoint
- **Your own key** - F5 is taken or you just want another one? Press the key button in the menu and then any key
- **Brightness** bar (the mouse wheel works too)
- **Hex codes** - type or paste one, like `#E01234`
- **8 ready colors**
- **Rainbow** - the color moves through the whole rainbow by itself: slow, normal or fast. The line has one color at a time,
  and the pin keeps the one it was placed with
- **The pin** can have a color of its own. The game gives a pin its color when you place it, so place a new waypoint to
  see it. With the rainbow on, every new pin gets the next color
- **Mission route** has its own color, separate from your waypoint
- **Matching icons too** - home, garage and other icons in the route's green-blue take your color as well. Most of them
  change when a save loads, because the game keeps their color until then
- **Autosave** - pick it once and it stays
- **Game's own color** button puts the original back

## Pictures

![The route and the pin on the big map in the chosen color](media/big-map.jpg)

<p align="center">
<img src="media/in-game.jpg" alt="The WR GPS Color menu in the game" height="400">
<img src="media/minimap.jpg" alt="The route on the minimap and the turn sign in the chosen color" height="400">
</p>

## Install

**With Stellar:** when the mod is in its market, press Install there.

**By hand:**

1. Download the zip from [Releases](../../releases/latest).
2. Close the game.
3. Put `WR_GPSColor.asi` in the `mods` folder of your runner.
4. Start the game and press **F5**.

**Remove it:** close the game and delete `WR_GPSColor.asi`, `WR_GPSColor.json` and `WR_GPSColor.log` from `mods`. The
route has the game's own color again.

## Works with

| | |
| --- | --- |
| Game build | 1.0.2.1 only. On any other build the mod does nothing. |
| Tested | Larp More Better 0.9.1 on Windows 11 |
| Other runners | not tested yet - tell me on [Discord](https://discord.com/invite/FKJ27bhqfJ) if it works on yours |

## Settings

**Another key for the menu:** open the menu, press the button with **F5** on it (next to the X) and then press the key you
want. It works at once and it is saved. Esc keeps the old key. Every key on the keyboard works except Esc and the Windows
key. Take one the game does not use, because the game does not get that key any more.

Everything is saved in `WR_GPSColor.json`, beside the mod. Forgot your key? Close the game and write `"openKey": "F5"` there.

## Safety

- **Story mode only.** It is not made for online.
- It changes color values in the running game's memory. It changes no game file, no game code and no save.
- It has no network code. It writes two files beside itself: the settings and a log.
- The SHA-256 of the file is in [`WR_GPSColor.asi.sha256`](WR_GPSColor.asi.sha256), so you can check your download.
- Get it only from here or through a launcher that downloads it from here.

## Low FPS with the menu open?

Some runners limit the game to 30 FPS when another window is in front, and the menu is a window. Close it and the FPS is back.

## Not working?

Send me `WR_GPSColor.log` (it is beside the mod) on [Discord](https://discord.com/invite/FKJ27bhqfJ), with the name and
version of your runner.

## License and credits

Free and closed source, see [`LICENSE.txt`](LICENSE.txt). Do not re-upload it, link to this page.

Thank you to **SpysyWeeb** ([Route Arrows](https://github.com/SpysyWeeb/route-arrows)), **Alexr03**
([x3GPS](https://github.com/Alexr03/x3GPS)) and **letilav0** ([VISE](https://github.com/letilav0/VISE)), whose open work
showed where the game keeps the colors of its route and map icons. Their licenses are in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).

You need your own copy of the game. WR GPS Color is not made by, connected to or endorsed by Rockstar Games or Take-Two
Interactive.
