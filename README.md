# lfo-snatchforfood

Snatch for Food utility - fast auto snatch, auto equip best and sell rest, auto play Food Fight, food and player ESP radar, auto training, auto claiming, and movement.

## Loadstring

```lua
loadstring(game:HttpGet("https://raw.githubusercontent.com/levifto1120/lfo-snatchforfood/main/snatchforfood.lua"))()
```

## Features

- Snatch tab: Auto Snatch toggle that positions your character on the plot ledge (`WorldLayout.onLedge`), picks belt food inside your computed reach (`Progression.reachForStrength` plus your equipped arm's reach bonus), fires `SnatchAttempt` with the current server time, catches `SnatchResult` / carried state in milliseconds, then fires `InventoryAction("sellCarried")` when Auto Sell is on - tuned for rapid back-to-back cycles (default 0.02s delay, 0 delay allowed); settings drawer with Target Mode (Highest Order / Highest Value / Nearest / Lowest Order), Min Order 1-12, Reach Factor, Cycle Delay, and Auto Sell
- Auto Play section: Auto Play toggle that joins the Food Fight arena as soon as it opens (teleports to the portal if far), aims and fires `FightAim` plus 5-target `FightHits` batches at creatures in range, strafes away from close creatures and back toward center, sends `FightChoice("skip")` on knockouts and results, leaves the arena, and repeats every fight window; settings drawer with Auto Join Arena, Auto Fight, Auto Dodge, Auto Skip, and Fight Range
- Inventory section: Auto Equip Best toggle that equips your highest-order owned arm and hand (`Purchase("equipArm")` / `Purchase("equipHand")`), pockets carried food (`InventoryAction("pocket")`) so Auto Snatch keeps cycling even with Auto Sell off, equips the best food (`InventoryAction("equipBest")`) when food sits in the bag, and sells leftover bag food with confirm (`InventoryAction("sell")`) so only the best stays on the plot; Equip Best Now one-shot button; Sell Carried Food, Pocket Carried Food, and Suit Up buttons; Lucky Snatch and 2x Luck Boost toggles wired to `SetLucky` and `SetLuckBoost`; Redeem Code text input and button; arena Join Arena / Leave Arena buttons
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
