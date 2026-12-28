# Requirements

## Required

| Resource | Purpose |
| --- | --- |
| [ox_lib](https://github.com/overextended/ox_lib) | Shared library |
| [oxmysql](https://github.com/overextended/oxmysql) | Database access for scoreboard settings |
| [PolyZone](https://github.com/mkafrin/PolyZone) | Required by MTL-Bridge |
| MTL-Bridge | Connects the scoreboard to your framework and database |

## Framework

QBCore, Qbox or ESX, configured in `MTL-Bridge/shared/config.lua`.

Job and gang names come from your framework's own jobs and gangs. Categories and police checks use the job `type` field where your framework provides one. If your jobs have no type, list them by name in `Config.Categories` and `Config.PoliceJobs`.
