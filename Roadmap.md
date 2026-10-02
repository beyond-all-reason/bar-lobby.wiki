# Depreciation note
This document is depreciated, and is kept for historical reasons at this time. There is not currently an outright public roadmap. In the meantime, refer to any [Open Issues](https://github.com/beyond-all-reason/bar-lobby/issues) for development priorities and fixes available for public development.

# Overview

This document contains the roadmap for the new lobby client to the extent it has been discussed/decided already and will be updated as the discussions and development progress. Details listed here might still be subject to change, if needed.

# Milestones

## Milestone 1: Basic single player launch

[Done 🎉](https://github.com/beyond-all-reason/bar-lobby/milestone/3) 

This version is not intended for being publicly announced but as an alpha version for testing.

### Goal

Have a client that can be installed and used to play the single player game modes.

### Features

- [X] Single player game modes (Scenario, Skirmish, Raptors & Scavengers)
- [X] Replays
- [X] Map browser
- [X] Working installers for windows and linux (Need to verify that install paths are properly set up) [#310](https://github.com/beyond-all-reason/bar-lobby/issues/310)

### Dev Features
- [X] Dev console shortcut available in production build [#312](https://github.com/beyond-all-reason/bar-lobby/issues/312)
- [X] Error logs upload [#311](https://github.com/beyond-all-reason/bar-lobby/issues/311)
- [X] Reliable (and cheap) downloads [#309](https://github.com/beyond-all-reason/bar-lobby/issues/309)

## Milestone 2: Refinement of basic single player

[Progress](https://github.com/beyond-all-reason/bar-lobby/milestone/4)

This version is not intended for being publicly announced but as an alpha version for testing.

### Goal

Have a client that has a working auto-update, so no manual re-installs are needed for getting the newest version.

### Features

- [X] The lobby client automatically updates to the newest available version [#314](https://github.com/beyond-all-reason/bar-lobby/issues/314)

### Dev Features

- [X] Dynamic configuration of engine/base game version without lobby update [#291](https://github.com/beyond-all-reason/bar-lobby/issues/291)
- [ ] Internationalization (I18N) support infrastructure [#316](https://github.com/beyond-all-reason/bar-lobby/issues/316)

## Milestone 3: Multiplayer with matchmaking only

[Done 🎉](https://github.com/beyond-all-reason/bar-lobby/milestone/5)

This version is not intended for being publicly announced but as an alpha version for testing. However, since testing the matchmaking requires quite some player base, the audience will be significantly bigger than for the previous versions.

### Goal

Have a client that supports unranked multiplayer games via matchmaking for the game modes 1v1, 3v3 and FFA(5) and has working party and friends systems as well as chat.

### Features

- [X] Multiplayer matches via matchmaking for modes 1v1, 3v3 and FFA(5)
- [X] Party system
- [X] Friend system
- [X] Chat functionality