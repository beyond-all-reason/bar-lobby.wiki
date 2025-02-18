# Overview

This document lists a basic set of milestones and their requirements for the new client development.

The set of milestones and their scope is not set in stone, it's a living document that will be updated periodically over time. Current set of milestones is also not comprehensive, we don't plan into more than 3 milestones ahead as project is evolving dynamically.

# Milestones

## Milestone 1: Basic single player launch

### Goal

- No big announcement push, just sharing as FYI, for testing only
- No requirements on graphical art quality at this stage

### Features

- [X] Replays
- [ ] Reliable (and cheap) downloads [#309](https://github.com/beyond-all-reason/bar-lobby/issues/309)
- [X] Working installers for windows and linux
  - [ ] Need to verify that install paths are properly set up
- [X] Map browser
- [ ] Error logs upload
- [ ] Dev console shortcut available in production build
- [X] Custom single player games creation (mod option, adding ai)

## Milestone 2: Refinement of basic single player

### Goal

- No big announcement too, just refinement
- Stable way to update to new versions
- Incremental UX/UI improvements

### Features

- [ ] Auto updates of lobby software
- [ ] Dynamic configuration of engine/base game version without lobby update [#291](https://github.com/beyond-all-reason/bar-lobby/issues/291)
- [ ] Internationalization (I18N) support infrastructure

## Milestone 3: Multiplayer with matchmaking only

### Goal

- Coordinated limited matchmaking testing, not general population
- Support for matchmaking basic version: join one of the queues (1v1, 3v3, ffa 5), as part of party.

### Features

- [ ] Basic Telemetry support [#54](https://github.com/beyond-all-reason/bar-lobby/issues/54)
- [ ] Parties
- [ ] Social features (chat, friends)
- [ ] Not ranked matchmaking
