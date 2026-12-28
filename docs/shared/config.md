# config.lua

`shared/config.lua` holds the scoreboard options that are not managed in-game.

## Opening the scoreboard

| Option | Default | Description |
| --- | --- | --- |
| `Config.OpenScore` | `'scoreboard'` | Command that opens and closes the scoreboard. |
| `Config.KeyOpen` | `'F10'` | Default keybind. |
| `Config.KeyName` | `'Scoreboard'` | Label shown in the FiveM key bindings menu. |
| `Config.ChatCommandSuggest` | `'Toggle Scoreboard'` | Chat suggestion for the command. |

## Database-backed values

`Config.Logo`, `Config.MaxPlayers`, `Config.ScoreboardTitle`, `Config.TypeIconMoney`, `Config.NoJob`, `Config.UseRobberys`, `Config.RulesWarningText` and `Config.DefaultAvatar` are replaced by the values stored in the database. Change them with the in-game admin settings instead.

## Avatars

| Option | Default | Description |
| --- | --- | --- |
| `Config.AllowCustomAvatar` | `true` | Lets players upload their own photo. |
| `Config.AvatarMaxBytes` | `750000` | Maximum size of an uploaded avatar. |
| `Config.AvatarPixelSize` | `192` | Size in pixels that uploaded photos are resized to. |
| `Config.AvatarOptions` | Five preset paths | Preset avatars players can cycle through. |
| `Config.DefaultAvatarIndex` | `1` | Preset used for new players. |

The default preset paths do not include a file extension, and those images are not bundled. Put your own PNG files in `html/images/` and list them with the full file name, for example `'/html/images/avatar1.png'`.

## Jobs and gangs

| Option | Default | Description |
| --- | --- | --- |
| `Config.UseFrameworkJobs` | `true` | Loads jobs from your framework. |
| `Config.UseFrameworkGangs` | `true` | Loads gangs from your framework. |
| `Config.HideJobs` | `unemployed` | Jobs hidden from the scoreboard. |
| `Config.HideGangs` | `none` | Gangs hidden from the scoreboard. |
| `Config.GangList` | `{}` | Filled at runtime. Leave it empty. |

## Police and robberies

| Option | Default | Description |
| --- | --- | --- |
| `Config.PoliceJobTypes` | `{ 'leo' }` | Job types counted as police for robberies. |
| `Config.PoliceJobs` | `{}` | Extra job names counted as police. |

`Config.RobList` contains eight robberies: Fleeca, Pacific Bank, Vangelico, Store, Humane Labs, Bobcat, Union and Yacht. Each one requires 1 on-duty officer by default.

| Field | Description |
| --- | --- |
| `key` | Unique ID for the robbery. |
| `label` | Name shown to players. |
| `requiredCops` | Number of on-duty police needed. |
| `image` | Picture path in `html/images/robberies/`. |
| `icon` | Font Awesome icon class. |

## Icons

| Option | Default | Description |
| --- | --- | --- |
| `Config.JobIcons` | `default = 'fas fa-briefcase'` | Font Awesome icons by job name or by job type with `['type:leo']`. A job name takes priority over a type. |
| `Config.GangIcons` | `default = 'fas fa-users'` | Font Awesome icons by gang name. |

## Config.Categories

Each category groups jobs on the scoreboard. A job is placed in the first category that matches it.

| Field | Description |
| --- | --- |
| `key` | Unique ID for the category. |
| `label` | Name shown to players. |
| `types` | Framework job types included in the category. |
| `jobs` | Specific job names included in the category. These are shown even if your framework does not have them. |
| `restricted` | Only players whose job is in this category can see it. |
| `catchAll` | Collects every framework job not placed elsewhere. |

| Category | Default matching |
| --- | --- |
| Emergency | `leo` and `ems` types, restricted |
| Transport | Airline and logistics types, plus taxi and transit jobs |
| Mechanics | `mechanic` type and listed mechanic shops |
| Services | Blue collar, driller and logger types, plus listed service jobs |
| Food & Nightlife | Listed restaurants, bars and clubs |
| Other Jobs | All remaining jobs |
