# commands

## Player commands

| Command | Description |
| --- | --- |
| `/scoreboard` | Opens or closes the scoreboard. The name is set by `Config.OpenScore`. |

## Keybinds

| Key | Binding name | Action |
| --- | --- | --- |
| `F10` | Scoreboard | Opens or closes the scoreboard. |
| `Esc` or `Backspace` | Fixed control | Closes the scoreboard. |

Players can rebind **Scoreboard** in **Settings → Key Bindings → FiveM**.

## Staff access

There are no separate staff commands. Admins see the online player count and the cog icon for server settings when they open the scoreboard.

Admin status comes from MTL-Bridge's `IsPlayerAdmin` check:

- QBCore and Qbox: `admin` or `god` permission, an `admin` metadata level above 0, or the `admin` or `god` job.
- ESX: `admin`, `superadmin` or `god` group, or an `admin` value above 0.
- Any framework: the `command` ace permission.
