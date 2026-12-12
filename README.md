# Isy's Inventory Manager — Dorimanx settings

Space Engineers programmable block script: [Isy's Inventory Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1216126863)
2.9.5 (2023-12-10) with the settings of the Dorimanx fork (2.6.5, 2019).

Guide for the script itself: https://steamcommunity.com/sharedfiles/filedetails/?id=1226261795

## Install

1. Copy `Script.cs` into a programmable block and click **Check Code**.
2. The in-game editor accepts at most 100,000 characters. This script uses about 99,730, so keep config edits short.
3. When upgrading from the 2019 fork, run the block once with the argument `reset` if the script reports errors at startup.

## Differences from Isy's defaults

All block keywords are Isy's defaults (`Locked`, `Hidden`, `Autocrafting`, `IIM-main`, `IIM-inventory`, `IIM-warnings`,
`IIM-actions`, `IIM-performance`, …), so a base set up for the official script works without renaming anything.
The 2019 Dorimanx keywords (`[Locked]`, `[Hidden]`, `AutoCrafting-Dori`, `!main`, …) were dropped for that reason.

| Setting | Isy 2.9.5 | This fork |
|---|---|---|
| `showFillLevel`, `fillBottles` | on | off |
| `autoContainerAssignment`, `oresIngotsInOne`, `toolsAmmoBottlesInOne` | on | off |
| `sortAssemblerQueue`, `enableBasicIngotCrafting`, `allowSpecialSteal` | on | off |
| `enableOreBalancing`, `enableScriptRefineryFilling` | on | off |
| `enableIceBalancing`, `enableUraniumBalancing` | on | off |
| `showNoConveyorTag`, `protectTypeContainers` | on | off |
| `fixedRefiningList` | Stone | Stone, Scrap, Iron, Gold, Platinum, Magnesium |
| `extraScriptTicks` | 0 | 150 |

LCD and PB titles read "Isys/Dori" instead of "Isy's". The autocrafting LCD header stays "IIM Autocrafting", because
the script resets the font of the first autocrafting LCD when its text lacks that header.

## Script speed

- The 2019 setting `scriptExecutionTime = 150` no longer exists in 2.9.5. `extraScriptTicks = 150` replaces it and gives
  a full cycle of about one minute. Set it to `0` for Isy's speed (a few seconds per cycle).
- While it waits for `extraScriptTicks`, the script runs every 10 ticks instead of every tick, so the PB is called about
  10 times less often during the wait.
- The 2019 change `UpdateFrequency.Update10 | UpdateFrequency.Update100` was not carried over: it added PB runs
  instead of removing them.
