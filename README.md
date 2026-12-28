# MTL-Advanced-Scoreboard

## Overview

MTL-Advanced-Scoreboard is a movable scoreboard for QBCore, Qbox and ESX. Players see their own profile, on-duty job counts, online gang members and which robberies have enough police online. Admins change the branding and rules text in-game.

Jobs, gangs, player data and database access go through **MTL-Bridge**.

**Version:** 1.0.0 (see `fxmanifest.lua`)
**Depends on:** `MTL-Bridge`

## Key Features

| Area | What it does |
| --- | --- |
| Player profile | Shows the player's ID, name, phone number, job and bank balance. |
| Jobs | Reads jobs from your framework and groups them into categories with on-duty counts. |
| Restricted categories | Emergency jobs are only visible to players in that category. |
| Gangs | Lists framework gangs and how many members are online. |
| Robberies | Shows whether enough police are on duty for each robbery, with a rules message. |
| Avatars | Players pick a preset avatar or upload their own photo. |
| Layout | Players can drag and scale the scoreboard, and their layout is saved. |
| Admin settings | Admins edit the title, logo, rules and other settings in-game and see the player count. |

## Start order

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-Scoreboard
```

## Documentation

- [Requirements](docs/requirements.md)
- [Installation](docs/installation.md)
- [shared](docs/shared/README.md)
- [commands](docs/commands.md)
- [Integrations](docs/integrations.md)

## Support

Need help? Join the [MTL Scripts Discord](https://discord.gg/BDFhe54dpg).
