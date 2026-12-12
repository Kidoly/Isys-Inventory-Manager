# Isy's Inventory Manager — Dorimanx settings

Space Engineers programmable block script: [Isy's Inventory Manager](https://steamcommunity.com/sharedfiles/filedetails/?id=1216126863)
2.9.5 (2023-12-10) with the settings of the Dorimanx fork (2.6.5, 2019).

Guide for the script itself: https://steamcommunity.com/sharedfiles/filedetails/?id=1226261795

## Install

1. Copy `Script.cs` into a programmable block and click **Check Code**.
2. The in-game editor accepts at most 100,000 characters. This script uses about 99,670, so keep config edits short.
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
| `enableIceBalancing`, `enableUraniumBalancing` | on | off |
| `showNoConveyorTag`, `protectTypeContainers` | on | off |
| `fixedRefiningList` | Stone | Stone, Scrap, Iron, Gold, Platinum, Magnesium |

LCD and PB titles read "Isys/Dori" instead of "Isy's". The autocrafting LCD header stays "IIM Autocrafting", because
the script resets the font of the first autocrafting LCD when its text lacks that header.

## Script speed

- The script runs at Isy's speed (`extraScriptTicks = 0`, a few seconds per cycle). The 2019 setting
  `scriptExecutionTime = 150` no longer exists; its 2.9.5 equivalent, `extraScriptTicks = 150`, slowed the cycle to about
  one minute, so the assemblers were refilled only once per minute and stayed empty for about a minute after each start.
  Isy's dynamic script speed (`useDynamicScriptSpeed`) already slows the script down when a run gets heavy.
- If you raise `extraScriptTicks`, the script runs every 10 ticks instead of every tick while it waits, so the PB is
  called about 10 times less often during the wait.
- The 2019 change `UpdateFrequency.Update10 | UpdateFrequency.Update100` was not carried over: it added PB runs
  instead of removing them.
