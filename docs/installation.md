# Installation

## 1. Add the resource

Place the `MTL-Advanced-Scoreboard` folder in your server's `resources` folder. Keep the folder name unchanged, because the scoreboard interface uses it.

## 2. Import the database

The resource creates the `mtl_scoreboard_settings` table automatically on start. If you prefer to import it yourself, run one of these files:

| Framework | File |
| --- | --- |
| ESX | `sql/esx/main.sql` |
| Qbox or QBCore | `sql/qbox/main.sql` |

Both files are identical. Importing them sets the displayed maximum player count to 32, which you can change in-game. The `refresh.sql` files are empty and do not need to be run.

No inventory items are needed.

## 3. Start the resources

```cfg
ensure ox_lib
ensure oxmysql
ensure PolyZone
ensure MTL-Bridge
ensure MTL-Advanced-Scoreboard
```

## 4. Configure

Open `shared/config.lua` and review:

1. `Config.Categories`: replace the example job names with the jobs on your server.
2. `Config.PoliceJobs`: add your police jobs if they do not use the `leo` job type.
3. `Config.RobList`: set the required police count for each robbery.
4. `Config.AvatarOptions`: point the preset avatars to image files or URLs you provide.

## 5. Set up in-game

Open the scoreboard with **F10** as an admin and click the cog icon in the top bar. Set your title, logo, maximum players and rules text, then click **Save settings**.
