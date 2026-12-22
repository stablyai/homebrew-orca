# Homebrew Orca

Homebrew tap for [Orca](https://github.com/stablyai/orca) — an IDE for orchestrating AI coding agents.

## Install

```bash
brew tap stablyai/orca
brew install --cask orca
```

Or in one command:

```bash
brew install --cask stablyai/orca/orca
```

## Updates

Orca updates itself in place via its built-in updater. Recent Homebrew versions also upgrade `auto_updates` casks during a plain `brew upgrade` when the installed app is older than the version in this tap; set `HOMEBREW_NO_UPGRADE_AUTO_UPDATES_CASKS=1` to leave updates to Orca. On older Homebrew versions, or with that variable set, `brew upgrade` skips Orca unless you pass `--greedy`. `brew uninstall --cask orca` still works normally.

## About this repo

This tap is generated automatically from [stablyai/orca](https://github.com/stablyai/orca). The source of truth for `Casks/orca.rb` lives at [`Casks/orca.rb` in that repo](https://github.com/stablyai/orca/blob/main/Casks/orca.rb); do not hand-edit here.
