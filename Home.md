
## Overview

Hello, oddballs!
This project provides a set of config settings as a reference for those who want to play **League of Legends** on Windows or macOS using a D-pad with [the WASD keybinding](https://www.leagueoflegends.com/en-gb/news/dev/dev-wasd-controls-are-on-the-way/).

![WASD](./snapshot/wasd.png)

#### Supported Platforms

- macOS
- Ubuntu 22 (WSL2)

#### Supported Device

- [Razer Tartarus V2](https://www.razer.com/gaming-keypads/razer-tartarus-v2)


## Prerequisite

Platform-agnostic:

1. Optionally, sign up for [**PBE**](https://www.leagueoflegends.com/en-us/pbe/). At the time of writing, the WASD Keybinding is only available in PBE.

macOS:

1. Install [Karabiner\-Elements](https://karabiner-elements.pqrs.org/) to remap the keybindings, since the official **Razer Synapse 2** no longer supports the latest macOS versions.


## How to edit the in-game settings

Refer to [the official FAQ article](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/115005433708-Hotkeys-Keybindings-FAQ) to find your local config directory. 

Then, locate an attribute named `WASD` under `Input.ini` in **PersistedSettings.json** and apply any desired changes.

```bash
bash ./snapshot-settings.sh outputWasdConfig | clip.exe
```

Pitfall:

- With the WASD keybinding enabled, we no longer can specify `[Shift]` as a modifer key by design on the LoL client; however, the manual overwrite is still effective for now via the JSON file.

Remarks in case you want to borrow the snapshot key configs:

- Place your Control Ward in the first (top left) item slot.
- Hold `[Space]` when you want to visualize the auto-attack range.
  - To keep the character menu visible in-game, consider using a dedicated device, such as a foot keyboard.

## Windows: How to import the Synapse 3 settings

This section only applies to Windows:

1. Import the `snapshot/lol.synapse3` file.

![Synapse 3 \- Customize](./snapshot/lol-synapse3.png)


## macOS: How to import the Karabinar settings

This section only applies to macOS:

1. Import the `snapshot/karabiner` directory.
1. Select **"Gaming profile - LoL"**.
1. Select **Simple Modifications** > **"Razer Tartarus V2 (Razer)"**.

![Karabiner\-Elements Settings](./snapshot/karabiner.png)


## Optional: How to unlock all the champions

For ease of verification, while it's completely optional, subscribe to [PC Game Pass](https://account.riotgames.com/xbox-game-pass-link/) and link your Riot account. It allows you to explore all the champions' interactions, including the obsqure [Champion Specific Interactions](https://wiki.leagueoflegends.com/en-us/Category:Champions_with_specific_interaction_hotkeys).

Note that, as of [Patch 25.20](https://www.leagueoflegends.com/en-us/news/game-updates/patch-25-20-notes/), the champions who are released after **K'Sante** need to be explicitly unlocked in PBE.


## For maintainers

#### Setup

On macOS, install the required commands via [Homebrew](https://brew.sh/):

```shell
brew install rsync timeout watch
```

Ubuntu 22 should already have them installed by default.

#### How to take a snapshot of the config files

Run the command below:

```shell
timeout 28800 watch -ebn 10 bash snapshot-settings.sh
```

It takes a snapshot of your local config files every 10 seconds for 8 hours.

#### Generate summary tables

Based on the snapshot, you can output tables in CSV and Markdown:

```shell
brew install pipx
bash snapshot-settings.sh outputSummary
```

#### Resource

- [Patch Schedule](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/360018987893-Patch-Schedule-League-of-Legends)
- [PBE Changes](https://wiki.leagueoflegends.com/en-us/VPBE#League_of_Legends_VPBE)


## Appendix

The default WASD settings as of [Patch 25.23](https://www.leagueoflegends.com/ja-jp/news/game-updates/patch-25-23-notes/):

| Name                         | Value              |
| ---------------------------- | ------------------ |
| AutoAttack                   | `[Button 1]`       |
| CameraLockToggle             | `[y]`              |
| CameraSnap                   | `[Space]`          |
| CastAction                   | `[Button 1]`       |
| CastActionCancel             | `[c]`              |
| CastAvatarSpell1             | `[q]`              |
| CastAvatarSpell2             | `[f]`              |
| CastSpell1                   | `[Button 2]`       |
| CastSpell2                   | `[L Shift]`        |
| CastSpell3                   | `[e]`              |
| CastSpell4                   | `[r]`              |
| ChampMasteryDisplay          | `[Ctrl][6]`        |
| ChampionOnly                 | `[ ]`              |
| ChampionSpecificInteraction1 | `[Shift][F1]`      |
| ChampionSpecificInteraction2 | `[Shift][F2]`      |
| ChampionSpecificInteraction3 | `[Shift][F3]`      |
| ChampionSpecificInteraction4 | `[Shift][F4]`      |
| ChampionSpecificInteraction5 | `[Shift][F5]`      |
| ChampionSpecificInteraction6 | `[Shift][F6]`      |
| ChatHistory                  | `[z]`              |
| EmoteDance                   | `[Ctrl][3]`        |
| EmoteJoke                    | `[Ctrl][1]`        |
| EmoteLaugh                   | `[Ctrl][4]`        |
| EmoteTaunt                   | `[Ctrl][2]`        |
| EmoteToggle                  | `[Ctrl][5]`        |
| FreeDynamicCameraToggle      | `[Button 3]`       |
| HoldShowScoreBoard           | `[Tab]`            |
| InteractWithObject           | `[Button 1]`       |
| LevelSpell1                  | `[Ctrl][Button 2]` |
| LevelSpell2                  | `[Ctrl][L Shift]`  |
| LevelSpell3                  | `[Ctrl][e]`        |
| LevelSpell4                  | `[Ctrl][r]`        |
| MoveDown                     | `[s]`              |
| MoveLeft                     | `[a]`              |
| MoveRight                    | `[d]`              |
| MoveUp                       | `[w]`              |
| OpenShop                     | `[p]`              |
| PetMoveClick                 | `[Ctrl][Button 1]` |
| PlayerPing                   | `[alt][Button 1]`  |
| PlayerPingAreaIsWarded       | `[h]`              |
| PlayerPingComeHere           | `[ ]`              |
| PlayerPingCursor             | `[g]`              |
| PlayerPingCursorDanger       | `[v]`              |
| PlayerPingDanger             | `[ ]`              |
| PlayerPingMIA                | `[ ]`              |
| PlayerPingOMW                | `[ ]`              |
| PlayerPingPush               | `[ ]`              |
| PlayerPingVisionNeeded       | `[ ]`              |
| QuickOpenEmoteWheel          | `[t]`              |
| ReciprocityMyBadTrigger      | `[i]`              |
| ReciprocityTrigger           | `[u]`              |
| ScrollDown                   | `[Down Arrow]`     |
| ScrollLeft                   | `[Left Arrow]`     |
| ScrollRight                  | `[Right Arrow]`    |
| ScrollUp                     | `[Up Arrow]`       |
| SelectAlly1                  | `[F2]`             |
| SelectAlly2                  | `[F3]`             |
| SelectAlly3                  | `[F4]`             |
| SelectAlly4                  | `[F5]`             |
| SelectAlly5                  | `[Ctrl][5]`        |
| SelectObject                 | `[Button 1]`       |
| SelectSelf                   | `[F1]`             |
| SelfCastAvatarSpell1         | `[Alt][space]`     |
| SelfCastAvatarSpell2         | `[Alt][f]`         |
| SelfCastItem1                | `[Alt][1]`         |
| SelfCastItem2                | `[Alt][2]`         |
| SelfCastItem3                | `[Alt][3]`         |
| SelfCastItem4                | `[Alt][5]`         |
| SelfCastItem5                | `[Alt][6]`         |
| SelfCastItem6                | `[Alt][7]`         |
| SelfCastSpell1               | `[Alt][Button 2]`  |
| SelfCastSpell2               | `[Alt][L Shift]`   |
| SelfCastSpell3               | `[Alt][q]`         |
| SelfCastSpell4               | `[Alt][e]`         |
| SelfCastVisionItem           | `[Alt][4]`         |
| ShowCharacterMenu            | `[x]`              |
| ShowScoreBoard               | `[o]`              |
| SmartCastWithIndicatorSpell1 | `[ ]`              |
| SmartCastWithIndicatorSpell2 | `[ ]`              |
| SmartCastWithIndicatorSpell3 | `[ ]`              |
| SmartCastWithIndicatorSpell4 | `[ ]`              |
| SmartPlusSelfCastSpell1      | `[ ]`              |
| SmartPlusSelfCastSpell2      | `[ ]`              |
| SmartPlusSelfCastSpell3      | `[ ]`              |
| SmartPlusSelfCastSpell4      | `[ ]`              |
| SysMenu                      | `[Esc]`            |
| ToggleFPSAndLatency          | `[Ctrl][f]`        |
| TogglePlayerStats            | `[Ctrl][x]`        |
| UseItem1                     | `[1]`              |
| UseItem2                     | `[2]`              |
| UseItem3                     | `[3]`              |
| UseItem4                     | `[5]`              |
| UseItem5                     | `[6]`              |
| UseItem6                     | `[7]`              |
| UseVisionItem                | `[4]`              |
