# lfo-snatchforfood

Snatch for Food utility - auto snatch, food and player ESP radar, auto training, auto claiming, and movement.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-snatchforfood/main/snatchforfood.lua"))()
```

## Features

- Snatch tab: Auto Snatch toggle that positions your character on the plot ledge (`WorldLayout.onLedge`), picks belt food inside your computed reach (`Progression.reachForStrength` plus your equipped arm's reach bonus), fires `SnatchAttempt` with the current server time, waits for `SnatchResult` / carried state, then fires `InventoryAction("sellCarried")` when Auto Sell is on; settings drawer with Target Mode (Highest Order / Highest Value / Nearest / Lowest Order), Min Order 1-12, Reach Factor, Cycle Delay, and Auto Sell; inventory buttons Sell Carried Food, Pocket Carried Food, and Suit Up; Lucky Snatch and 2x Luck Boost toggles wired to `SetLucky` and `SetLuckBoost`; arena Join Arena / Leave Arena buttons; Redeem Code text input and button
- ESP tab: Food ESP overlay drawn with `Drawing` from `GetBeltSnapshot` - interpolated belt positions (`beltStart + beltSpeed * elapsed`), rarity-colored boxes, names with order and restaurant, base income, distance, and tracers; settings drawer with Boxes, Names, Income, Distance, Tracers, Min Order, Max Distance, Box Thickness, Tracer Thickness, and Label Size; Player ESP with boxes, names, health text and health bar, distance, and tracers; corner Belt Radar showing food and other players around you with adjustable range
- Training tab: Auto Train toggle that moves you onto your plot's trainer, keeps `TrainStart` running, refreshes position, and optionally fires `TrainBoost` when ready; Auto Claim toggle that claims playtime rewards (`ClaimPlaytime`) and unclaimed Battle Pass free/premium tier rewards (`ClaimPass`)
- Movement tab: Walk Speed toggle with Speed slider, Jump Power toggle with Jump Power slider, Noclip, and Infinite Jump - toggles restore WalkSpeed, JumpPower, UseJumpPower and CanCollide on disable or unload
- Settings tab: Config Name, Saved Configs dropdown, Auto Load Config, Save / Load / Delete, Unload Script; configs stored under `lfo_snatchforfood/configs/` and optional autoload under `lfo_snatchforfood/autoload.txt`
- Discord footer button (`dc.gg/levihub`) with copy-to-clipboard status
- Mouse unlocks while the menu is open and restores the game's cursor when closed
- Reload-safe: state carries over through `getgenv()`, a reload tears the previous run down first

## Controls

- RightShift - show / hide panel
- Top-right X - unloads the script
- Settings -> Unload Script - unloads from the menu
