<div align="center">

<a href="https://bazset.github.io/"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/header.svg" alt="BAZSET MiSTer FPGA arcade cores" width="100%"></a>

<a href="https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/downloader_bazset_MiSTer_BAZSET.zip"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-install.svg" alt="Download the installer" width="300"></a> <a href="https://github.com/bazset/MiSTer_BAZSET/tree/main/_Arcade/_BAZSET"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-mra.svg" alt="Games (MRA)" width="180"></a> <a href="https://github.com/bazset/MiSTer_BAZSET/tree/main/_Arcade/cores"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-rbf.svg" alt="Cores (RBF)" width="180"></a> <a href="https://bazset.github.io/workshop.html"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-workshop.svg" alt="Core Workshop" width="210"></a> <a href="https://github.com/bazset/MiSTer_BAZSET/issues"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-issue.svg" alt="Report a bug" width="180"></a>

<img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/stats.svg" alt="125 game definitions, 79 core builds, free to download" width="100%">

<img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/t-install.svg" alt="Install in 3 steps" width="100%">

</div>

1. [Download the BAZSET MiSTer database installer ZIP](https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/downloader_bazset_MiSTer_BAZSET.zip).
2. Extract the included `downloader_bazset_MiSTer_BAZSET.ini` into the root of your MiSTer SD card.
3. Run the MiSTer Downloader or Update All as usual. The database installs the indexed files at their intended MiSTer paths.

<details>
<summary><b>Prefer to edit downloader.ini by hand?</b></summary>

Add this section:

```ini
[bazset/MiSTer_BAZSET]
db_url = https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/db.json.zip
```

The custom database is generated automatically. See the [official custom database instructions](https://github.com/MiSTer-devel/Downloader_MiSTer/blob/main/docs/custom-databases.md) for drop-in databases, or grab the [database file](https://raw.githubusercontent.com/bazset/MiSTer_BAZSET/db/db.json.zip).

</details>

<div align="center">

<img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/t-games.svg" alt="The arcade" width="100%">

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Diver%20Boy.mra"><img src="https://bazset.github.io/assets/workshop-art/diver_boy.jpg" alt="Diver Boy" width="100%"></a><br><sub><b>Diver Boy</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Toki%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/tokiworld.webp" alt="Toki" width="100%"></a><br><sub><b>Toki</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Mug%20Smashers.mra"><img src="https://bazset.github.io/assets/workshop-art/mug_smashers.jpg" alt="Mug Smashers" width="100%"></a><br><sub><b>Mug Smashers</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Pack%27n%20Bang%20Bang.mra"><img src="https://bazset.github.io/assets/workshop-art/pack_n_bang_bang.png" alt="Pack&#x27;n Bang Bang" width="100%"></a><br><sub><b>Pack&#x27;n Bang Bang</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Locked%20n%20Loaded%20%28US%29.mra"><img src="https://bazset.github.io/assets/workshop-art/locked_n_loaded.png" alt="Locked &#x27;n Loaded" width="100%"></a><br><sub><b>Locked &#x27;n Loaded</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Dragon%20Gun%20%28US%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/dragongunus.webp" alt="Dragon Gun" width="100%"></a><br><sub><b>Dragon Gun</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Space%20Gun%20%28World%29.mra"><img src="https://raw.githubusercontent.com/bazset/OpenFPGA_BAZSET/main/docs/assets/readme/spacegun.jpg" alt="Space Gun" width="100%"></a><br><sub><b>Space Gun</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Chase%20HQ%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/chasehqworld.webp" alt="Chase H.Q." width="100%"></a><br><sub><b>Chase H.Q.</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Night%20Striker%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/nightstrikerworld.webp" alt="Night Striker" width="100%"></a><br><sub><b>Night Striker</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Operation%20Thunderbolt%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/operationthunderboltworld.webp" alt="Operation Thunderbolt" width="100%"></a><br><sub><b>Operation Thunderbolt</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Continental%20Circus%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/continentalcircusworld.webp" alt="Continental Circus" width="100%"></a><br><sub><b>Continental Circus</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Superman.mra"><img src="https://bazset.github.io/assets/workshop-marquees/superman.webp" alt="Superman" width="100%"></a><br><sub><b>Superman</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Krull.mra"><img src="https://bazset.github.io/assets/workshop-marquees/krull.webp" alt="Krull" width="100%"></a><br><sub><b>Krull</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Donkey%20Kong.mra"><img src="https://bazset.github.io/assets/workshop-marquees/donkeykong.webp" alt="Donkey Kong" width="100%"></a><br><sub><b>Donkey Kong</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Donkey%20Kong%20Junior.mra"><img src="https://bazset.github.io/assets/workshop-marquees/donkeykongjunior.webp" alt="Donkey Kong Junior" width="100%"></a><br><sub><b>Donkey Kong Junior</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Donkey%20Kong%203.mra"><img src="https://bazset.github.io/assets/workshop-marquees/donkeykong3.webp" alt="Donkey Kong 3" width="100%"></a><br><sub><b>Donkey Kong 3</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Bomb%20Jack.mra"><img src="https://bazset.github.io/assets/workshop-marquees/bombjack.webp" alt="Bomb Jack" width="100%"></a><br><sub><b>Bomb Jack</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Commando.mra"><img src="https://bazset.github.io/assets/workshop-marquees/commando.webp" alt="Commando" width="100%"></a><br><sub><b>Commando</b></sub></td>
</tr>
</table>

</div>

<details>
<summary><b>Show more games</b></summary>

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Time%20Pilot%20%2784.mra"><img src="https://bazset.github.io/assets/workshop-marquees/timepilot84.webp" alt="Time Pilot &#x27;84" width="100%"></a><br><sub><b>Time Pilot &#x27;84</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Double%20Axle%20%28US%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/doubleaxleus.webp" alt="Double Axle" width="100%"></a><br><sub><b>Double Axle</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Aqua%20Jack%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/aquajackworld.webp" alt="Aqua Jack" width="100%"></a><br><sub><b>Aqua Jack</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Cadash%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/cadashworld.webp" alt="Cadash" width="100%"></a><br><sub><b>Cadash</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Volfied%20%28World%2C%20rev%201%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/searched-volfied.webp" alt="Volfied" width="100%"></a><br><sub><b>Volfied</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Rainbow%20Islands%20%28World%2C%20rev%202%2C%20set%201%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/searched-rbisland.webp" alt="Rainbow Islands" width="100%"></a><br><sub><b>Rainbow Islands</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/SCI%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/searched-sci.webp" alt="S.C.I." width="100%"></a><br><sub><b>S.C.I.</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/TX-1.mra"><img src="https://bazset.github.io/assets/workshop-marquees/searched-tx1.webp" alt="TX-1" width="100%"></a><br><sub><b>TX-1</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/1000%20Miglia%20-%20Great%201000%20Miles%20Rally.mra"><img src="https://bazset.github.io/assets/workshop-marquees/1000migliagreat1000milesrally.webp" alt="1000 Miglia" width="100%"></a><br><sub><b>1000 Miglia</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Blood%20Warrior.mra"><img src="https://bazset.github.io/assets/workshop-marquees/bloodwarrior.webp" alt="Blood Warrior" width="100%"></a><br><sub><b>Blood Warrior</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Shogun%20Warriors%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/shogunwarriorsworld.webp" alt="Shogun Warriors" width="100%"></a><br><sub><b>Shogun Warriors</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/B.Rap%20Boys%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/brapboysworld.webp" alt="B.Rap Boys" width="100%"></a><br><sub><b>B.Rap Boys</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Chack%27n%20Pop.mra"><img src="https://bazset.github.io/assets/workshop-marquees/chacknpop.webp" alt="Chack&#x27;n Pop" width="100%"></a><br><sub><b>Chack&#x27;n Pop</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Choplifter%20%28unprotected%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/choplifterunprotected.webp" alt="Choplifter" width="100%"></a><br><sub><b>Choplifter</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Scion.mra"><img src="https://bazset.github.io/assets/workshop-marquees/scion.webp" alt="Scion" width="100%"></a><br><sub><b>Scion</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Wiz.mra"><img src="https://bazset.github.io/assets/workshop-marquees/wiz.webp" alt="Wiz" width="100%"></a><br><sub><b>Wiz</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Tee%27d%20Off%20%28World%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/teedoffworld.webp" alt="Tee&#x27;d Off" width="100%"></a><br><sub><b>Tee&#x27;d Off</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Wonder%20Boy%20%28World%20English%2C%20315-5177%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/wonderboyworldenglish3155177.webp" alt="Wonder Boy" width="100%"></a><br><sub><b>Wonder Boy</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Knuckle%20Joe%20%28set%201%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/knucklejoeset1.webp" alt="Knuckle Joe" width="100%"></a><br><sub><b>Knuckle Joe</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Pushman%20%28American%20Sammy%20license%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/pushmanamericansammylicense.webp" alt="Pushman" width="100%"></a><br><sub><b>Pushman</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Turtle%20Ship%20%28North%20America%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/turtleshipnorthamerica.webp" alt="Turtle Ship" width="100%"></a><br><sub><b>Turtle Ship</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Galmedes%20%28Japan%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/searched-galmedes.webp" alt="Galmedes" width="100%"></a><br><sub><b>Galmedes</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/Birdie%20Try%20%28Japan%2C%20revision%202%2C%20revision%201%20MCU%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/searched-birdtry.webp" alt="Birdie Try" width="100%"></a><br><sub><b>Birdie Try</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/_CVS/Hunchback%20%28CVS%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/hunchbackcvs.webp" alt="Hunchback" width="100%"></a><br><sub><b>Hunchback</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/_CVS/Cosmos%20%28CVS%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/cosmoscvs.webp" alt="Cosmos" width="100%"></a><br><sub><b>Cosmos</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/_CVS/Dark%20Warrior%20%28CVS%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/darkwarriorcvs.webp" alt="Dark Warrior" width="100%"></a><br><sub><b>Dark Warrior</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/_CVS/Dazzler%20%28CVS%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/dazzlercvs.webp" alt="Dazzler" width="100%"></a><br><sub><b>Dazzler</b></sub></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/_CVS/Radar%20Zone%20%28CVS%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/radarzonecvs.webp" alt="Radar Zone" width="100%"></a><br><sub><b>Radar Zone</b></sub></td>
<td width="33%" align="center"><a href="https://github.com/bazset/MiSTer_BAZSET/blob/main/_Arcade/_BAZSET/_CVS/Superbike%20%28CVS%29.mra"><img src="https://bazset.github.io/assets/workshop-marquees/superbikecvs.webp" alt="Superbike" width="100%"></a><br><sub><b>Superbike</b></sub></td>
</tr>
</table>

</details>

<div align="center">

<img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/t-follow.svg" alt="Follow BAZSET" width="100%">

<a href="https://bazset.github.io/OpenFPGA_BAZSET/"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-pocket.svg" alt="Pocket arcade" width="200"></a> <a href="https://www.patreon.com/c/bazset"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-patreon.svg" alt="Patreon" width="140"></a> <a href="https://discord.gg/epjZXhukK"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-discord.svg" alt="Slop Goblins Discord" width="260"></a> <a href="https://x.com/bazset_"><img src="https://raw.githubusercontent.com/bazset/bazset/main/mister/b-x.svg" alt="X" width="170"></a>

<h3>Happy Gaming!</h3>

</div>

---

<sub>This repository distributes MiSTer MRA game definitions and FPGA RBF builds; no source code is published here. It holds 125 MRA definitions and 79 RBF files as of December 29, 2026. Some are alternate regions, revisions or historical builds, so this is a file count, not a claim of that many distinct games or of universal hardware validation. ROM requirements and original rights holders are separate from the FPGA builds; use lawful game ROMs. Looking for the Analogue Pocket? See the [Pocket collection](https://bazset.github.io/OpenFPGA_BAZSET/).</sub>
