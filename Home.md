
## Overview

Hello, oddballs!
This project provides a set of config settings as a reference for those who want to play **League of Legends** on Windows or macOS using a D-pad with [the WASD keybinding](https://www.leagueoflegends.com/en-gb/news/dev/dev-wasd-controls-are-on-the-way/).

![WASD](https://raw.githubusercontent.com/announce/lol-wasd/main/snapshot/wasd.png)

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

Pitfall:

- With the WASD keybinding enabled, we can no longer specify `[Shift]` as a modifier key by design on the LoL client; however, the manual overwrite is still effective for now via the JSON file.

Use this command if you want to copy the sample WASD keybinding config:

```bash
# Ubuntu
bash ./snapshot-settings.sh outputWasdConfig | clip.exe

# macOS
bash ./snapshot-settings.sh outputWasdConfig | pbcopy
```

Remarks in case you want to borrow the sample key configs:

- Place your Control Ward in the first (top left) item slot.
- Hold `[Space]` when you want to visualize the auto-attack range.
  - To keep the character menu visible in-game, consider using a dedicated device, such as a foot keyboard.


## Windows: How to import the Synapse 3 settings

This section only applies to Windows:

1. Import the `snapshot/lol.synapse3` file.

![Synapse 3 \- Customize](https://raw.githubusercontent.com/announce/lol-wasd/main/snapshot/lol-synapse3.png)


## macOS: How to import the Karabinar settings

This section only applies to macOS:

1. Import the `snapshot/karabiner` directory.
1. Select **"Gaming profile - LoL"**.
1. Select **Simple Modifications** > **"Razer Tartarus V2 (Razer)"**.

![Karabiner\-Elements Settings](https://raw.githubusercontent.com/announce/lol-wasd/main/snapshot/karabiner.png)


## Optional: How to unlock all the champions

For ease of verification, while it's completely optional, subscribe to [PC Game Pass](https://account.riotgames.com/xbox-game-pass-link/) and link your Riot account. It allows you to explore all the champions' interactions, including the obsqure [Champion Specific Interactions](https://wiki.leagueoflegends.com/en-us/Category:Champions_with_specific_interaction_hotkeys).

Note that, as of [Patch 25.20](https://www.leagueoflegends.com/en-us/news/game-updates/patch-25-20-notes/), the champions who are released after **K'Sante** need to be explicitly unlocked in PBE.
