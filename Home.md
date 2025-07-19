# DnDnMe (name TBC)

<!-- TOC depthfrom:2 -->

- [UX Philosophy](#ux-philosophy)
    - [Convenience](#convenience)
    - [Discoverability](#discoverability)
    - [Flexibility AKA User Control](#flexibility-aka-user-control)
- [Purpose](#purpose)
- [UX Decisions](#ux-decisions)
    - [Scale](#scale)
- [Ambient Services](#ambient-services)
    - [Room Information](#room-information)
    - [Messaging](#messaging)
    - [Character Management](#character-management)
- [Screens/Components](#screenscomponents)
    - [Home](#home)
    - [Initiative Table](#initiative-table)
- [Wizards](#wizards)
    - [Onboarding](#onboarding)

<!-- /TOC -->

## UX Philosophy

UX should be driven by 3 factors

- Convenience
- Discoverability
- Flexibility

### Convenience

The this app is made to serve the user.
Every action should be not only easy to perform but preempted by the app where possible (in a non intrusive way) in the form of "next likely action(s)".

### Discoverability

Assume the user doesn't know anything about TTRPGs or tools.
Tooltips, sane naming, and readily available help text should be omnipresent.
"Developer Notifications" present users with new features or suggestions.
Wizards (guided workflows) step users through multi-part workflows with explanations in simple language.

### Flexibility (AKA User Control)

We don't know how the user will want to use this app, so as much as we can prescribe workflows, the UI should get out of the way when needed.
This means notification bars over popups and ability to skip or bypass wizards.

## Purpose

The goal of the app is to assist GM's and players during the runtime of a TTRPG.
For now that means "vanilla" DnD (5e), and capabilities can be expanded later.

As a GM

- I want to manage encounter participant's (PC's and NPC's) statuses and turn order.
- I want to be able to record information about characters in the game and easily reference and modify that data during gameplay.
- I want to give players the ability to manage their own character information so that I am not overwhelmed with data entry tasks.
- I want to direct players when actions are required of them
- I want to be able to invite players to my "room" without hassle of sign-ups

As a Player

- I want to be able to join the GM's room easily
- I want to see up to date information about the state of the game
- I want to know when it is my turn
- I want to be able to covertly message the GM in case I have things secret from other players to discuss
- I want to record and reference information about my character, abilities, and attributes.
- I want a catalogue of information about the game such as information about NPCs I've met, places I've been, and other various things that are relevant to my character's in-game experience.

## UX Decisions

### Scale

Based on

```css
body { font-size: 20px; padding: 1rem; display: flex; gap: 0.5rem; }
div { padding: 0.5rem; }
```

![scale](Scale.excalidraw.png)

## Ambient Services

### Room Information

Presents information about players presence and allows room moderation

- Creating rooms
- Inviting others to rooms
- Joining rooms
- Modifying room attributes and information

### Messaging

Allows direct messaging between Room Members (GMs and Players)

This represents in-world communication between characters as well as allowing players to interact with the world (via the GM) in ways hidden from other players.

Additionally, the GM may choose to present the players with opportunity to message NPC's, such conversations would be managed by the GM, with tentative plans to use an LLM to fill the role of NPC's.

### Character Management

Both Players and GM's can create characters, both PC's and NPC's can be maintained here.

GM's can create both Unique Characters (aka recurring NPCs) and character archetypes used as a template for one-off characters (those that appear during an encounter and are disposed of after their role in the story has ended, e.g. "Goblin 1").

The Unique Characters section allows managing rich information about characters and is flexible to store both arbitrary and structured data.

Character Archetypes at least initially will be fulfilled by the DnD5EAPI service that provides many creatures defined by various DnD literature.

Though recurring characters across games are possible, characters will be scoped to "worlds" (aka Games).
As different games follow different rules and mechanics, its not guaranteed that character information will be transferable.

## Screens/Components

### Home

Launchpad for common actions, often the first page users will see

Users visiting this page will be

- new users discovering the app
  - varying levels of familiarity with TTRPG's
  - varying levels of familiarity with related tooling (such as this app)
- returning users
  - people exploring app functionality
    - either actively looking for information or just exploring
  - GM's looking to start or reconnect to a room
  - Players looking to start or reconnect to a room
  - users looking to configure settings or profile information

Some information about the user can be discerned by cookies / local
storage, if no data is stored for the user (they are new) an
onboarding page is shown (Home - Onboarding),

### Initiative Table

Primary utility for managing an in-game encounter

GM's will use this to enter information about characters and
players, and control the flow of game state.

Required information:

- Initiative
- Character list with
  - attributes, statuses, and abilities

## Wizards

A wizard is a guided flow through the app directing users to interact with components to achieve common tasks.

### Onboarding

![alt text](wizards/Onboarding.excalidraw.png)
