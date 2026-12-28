# shared

Branding, rules text and the robbery tab toggle are managed in-game by admins and saved to the database. `shared/config.lua` holds the remaining editable options.

| File | What it controls |
| --- | --- |
| [config.lua](config.md) | Command and keybind, avatars, jobs, gangs, robberies and icons |

## In-game admin settings

Admins open these with the cog icon on the scoreboard.

| Setting | Default | Description |
| --- | --- | --- |
| Title | `SCOREBOARD` | Scoreboard heading. |
| Logo URL / path | `/html/images/scoreboard.png` | Logo shown in the header. |
| Max players | `sv_maxclients` | Maximum player count shown to admins. |
| Money icon / prefix | ` $` | Text shown before the bank balance. |
| No-job label | `unemployed` | Label used when a player has no job label. |
| Show robberies tab | On | Shows the robberies page. |
| Rules text | Message about AI police | Text shown with the robberies. |
