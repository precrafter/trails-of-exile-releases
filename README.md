# Trails of Exile

**The Six Gates · v0.5.0** is a Windows x64 playtest for one to six players. Vote on six routes, clear 25 rooms and defeat the Bellkeeper in three phases. Allow about 40 minutes. Scripted runs took 37–40 minutes including votes and upgrades.

[Download the Windows launcher](https://github.com/precrafter/trails-of-exile-releases/releases/latest/download/TrailsLauncher.exe) · [All releases and checksums](https://github.com/precrafter/trails-of-exile-releases/releases)

## Try the two characters

At home, press **C** to switch characters. Warrior knocks sentries back with Sunder. Mage casts faster and Ember hits a small area. Existing saves keep their XP on Warrior. Each character has independent XP, passives and starting loadouts. Both share the stash.

- **T** opens the 217-node tree. Select a target and press Enter to spend available points and queue the rest. Each character earns up to 100 permanent points.
- **B** opens skills and Focus. Try **2** for Halo or **3** for Pierce on Ember. Click a buff to toggle it or raise its priority. Each skill draws its own weapon set when cast. Press **Z** in this panel at home to compare builds using the same sequence of offers.
- **L** opens run levels at camp or during a vote. Each room earns one linked pair. Major powers appear at levels 2, 7, 12, 17 and 22. Choose with **1–3** and lock with **Enter**. A power guarantees an offer on its new branch next level. Use **R** to reroll the three powers, twice per run.
- At levels 5, 10, 15 and 20, open **B** and use **G** to add a socket. At camp use **R** here for one redistribution. The practice support pool is reusable. Temporary choices and extra sockets reset at home.

Opening a panel leaves the fight running. Close it with **Esc** to move again.

## First expedition

1. Open **TrailsLauncher.exe**. It installs the launcher and game in verified parts. Reopen it to resume downloads and receive updates. Windows may show an unknown publisher warning.
2. Choose **Solo** or **Host**. To invite friends, enter your reachable IPv4 in Host and use **Copy invite**. Friends choose **Join** and **Paste invite** before departure. Use the same game version.
3. Free basic gear fills empty slots. Guests press **Enter** to ready up. The host presses **Enter** to depart when everyone is ready. Choose a route with **1**, **2** or **3**. A majority wins immediately. At 60 seconds the leading route wins, with random ties.
4. In Glass Choir, destroy the violet hearts. In Bone Court, clear five packs. In Procession, follow the moving cyan ring. In Lantern Crossing, fire from inside the circle. At camp, choose upgrades or save them for later. Press **Enter** to continue. In co-op the first ready player starts a 45-second countdown.
5. A victory banks equipment, coins, ore, a blueprint and XP. A wipe or leaving dead loses unsecured loot and gear at risk. Items left at home, insurance returns, the protected item and credited XP stay safe.

| Control | Action |
| --- | --- |
| Up / Down and E | Select and cycle equipment at home or equip a find in the pack |
| I at home | Insure up to two items for 20% of each item's value |
| P at home or in the pack | Set or change the one free protected item |
| D, K and S at home | Host sets difficulty, level scaling and shrine frequency |
| H at home | List or hide the party if enabled in the launcher |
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

## Find a party

Private games stay out of public search. To list, allow public play in the launcher and press **H** at home. Anyone who can reach a listed room can join before departure. A public IPv4 listing shares that address, a public join ID, settings and available places with a third-party test directory. The private invitation code stays out of listings.

Use **Join → Public parties** to browse the LAN. Entering an address first checks that host directly too. Internet discovery is experimental and failed to connect on the test network. Try a copied invite if the party does not appear.

Play with people you trust. Each PC needs mutually reachable IPv4 over UDP 7777 for play and 7877 for recovery. Listed hosts also need UDP 7778. There is no relay. Multiplayer testing used up to six local Windows processes. Separate internet connections still need testing.

## Host loss and saves

Stay connected while the first connected guest takes over. Keep holding **E** during a rescue. The original host can rejoin from the same profile using the new address and original code before the party leaves the results screen.

If everyone disconnects, reopen **Solo** on the same PCs with the original profiles within **15 minutes**. Recovery pauses play while looking for a newer local checkpoint for up to 60 seconds within that window. Expiry triggers the normal loss rules on next load. Keep PC clocks accurate. If the party is still playing, use Join. A network partition can split the party.

Local play needs no account. The launcher keeps your profile under `%LOCALAPPDATA%\TrailsOfExile\Profile\Saved`, separate from game updates.

**Sync stash** is optional. Install GitHub CLI in Program Files, sign in to github.com and initialize a private personal repository named `trails-of-exile-vault` with a README. Close the game, sync after finishing on one PC and sync before playing on another. The settled stash and both character builds transfer. The repository retains history. Conflicting changes stop the sync. No active run backups are uploaded.

Finish older expeditions before updating. See Playtest.txt in the installed game folder for the full guide. Trading, crafting and endless mode are planned for later builds.
