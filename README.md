# Trails of Exile

**The Astral Wheel · v0.4.0** is a Windows x64 playtest for one to six players. Try Warrior and Mage in the same short expedition, choose a route together and face the Bellkeeper.

[Download the Windows launcher](https://github.com/precrafter/trails-of-exile-releases/releases/latest/download/TrailsLauncher.exe) · [All releases and checksums](https://github.com/precrafter/trails-of-exile-releases/releases)

## Try the two characters

At home, press **C** to switch characters. Warrior knocks sentries back with Sunder. Mage casts faster and Ember hits a small area. Existing saves keep their XP on Warrior. Each character has independent XP, passives and starting loadouts. Both share the stash.

- **T** opens the 217-node tree. Select a target and press Enter to spend available points and queue the rest. Each character earns up to 100 permanent points.
- **B** opens skills and Focus. Try **2** for Halo or **3** for Pierce on Ember. Click a buff to toggle it or raise its priority. Each skill draws its own weapon set when cast. Press **Z** in this panel at home to compare builds using the same sequence of offers.
- **L** opens run levels after the route vote. This playtest lets you try all 25 levels before combat. Choose with **1–3** and lock with **Enter**. A power guarantees an offer on its new branch next level. Use **R** to reroll the three powers, twice per run.
- At levels 5, 10, 15 and 20, open **B** and use **G** to add a socket. Before attacking, use **R** here for one redistribution. The practice support pool is reusable. Temporary choices and extra sockets reset at home.

Opening a panel leaves the fight running. Close it with **Esc** to move again.

## First expedition

1. Open **TrailsLauncher.exe**. It installs the launcher and game in verified parts. Reopen it to resume downloads and receive updates. Windows may show an unknown publisher warning.
2. Choose **Solo** or **Host**. Friends use **Join** with the host's IPv4 address and room code. Use the same game version. All PCs must be reachable by each other on UDP 7777 for migration. Play with people you trust.
3. Free basic gear fills empty slots. Guests press **Enter** to ready up. The host presses **Enter** to depart when everyone is ready. Choose a route with **1**, **2** or **3**. A majority wins immediately. At 60 seconds the leading route wins, with random ties.
4. A victory banks equipment, coins, ore, a blueprint and XP. A wipe or leaving dead loses unsecured loot and gear at risk. Items left at home, insurance returns, the protected item and credited XP stay safe.

| Control | Action |
| --- | --- |
| Up / Down and E | Select and cycle equipment at home or equip a find in the pack |
| I at home | Insure up to two items for 20% of each item's value |
| P at home or in the pack | Set or change the one free protected item |
| D at home | Change difficulty as host |
| WASD and mouse | Move and aim independently |
| Left click or hold right click | Fire Ember or charge Sunder |
| F and Space | Toggle Fleet Cast and dash |
| Tab | Open the pack during combat |
| Hold E near an ally | Complete a three-second rescue |
| Q | Invoke an available shrine as a surviving ally |
| V then Y or N | Preview and confirm or cancel a paid revival |
| R | Return home as host after the party resolves the run |
| Esc | Close a panel or exit |

Downed allies with time left revive free on a boss kill. After the timer expires, use a shrine or pay 20% of unsecured loot after victory. Confirming the payment can destroy random new gear. Inspect the preview before accepting.

## Host loss and saves

Stay connected while the first connected guest takes over. Keep holding **E** during a rescue. The original host can rejoin from the same profile using the new address and original code before the party leaves the results screen. If everyone closes the game, the encounter ends. Forfeiting a pending run applies loss rules.

Local play needs no account. The launcher keeps your profile under `%LOCALAPPDATA%\TrailsOfExile\Profile\Saved`, separate from game updates.

**Sync stash** is optional. Install GitHub CLI in Program Files, sign in to github.com and initialize a private personal repository named `trails-of-exile-vault` with a README. Close the game, sync after finishing on one PC and sync before playing on another. The settled stash and both character builds transfer. The repository retains history. Conflicting changes stop the sync. No active run backups are uploaded.

This build has one route vote and one boss. The full expedition and endless mode are still to come. Matchmaking, trading, crafting and full-party crash recovery are still in development.
