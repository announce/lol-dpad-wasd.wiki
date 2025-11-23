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
