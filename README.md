# SudoersEMC

**English** | [中文](README.zh.md)

> A Minecraft Forge mod that generates EMC values for items ProjectE does not price.

[![CI](https://github.com/ItzPlana/SudoersEMC/actions/workflows/ci.yml/badge.svg)](https://github.com/ItzPlana/SudoersEMC/actions/workflows/ci.yml)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## Project Overview

SudoersEMC is a Minecraft Forge 1.20.1 mod. It scans the items and recipes registered on a server, computes EMC for items that **ProjectE has not priced yet**, and persists the results in its own data files; when ProjectE is installed, those values are injected through official extension points.

The mod does not modify ProjectE's source code and does not depend on any non-public API. All injection happens through ProjectE's official mapping extension point.

### Core Principles

| Principle                                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Manual values are never overwritten by default** | `config/ProjectE/custom_emc.json` is read-only by default, and manual values are skipped during injection as well. Only when both `overflow.overwriteScope = entire_custom_emc` and `overflow.allowProjectEFileRewrite = true` are enabled does the mod perform a controlled rewrite of entries in that file that strictly exceed the threshold (backup first, atomic replacement, unknown fields preserved).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Attribution is traceable**                       | Every generated value records its source (recipe / tag / rarity / tier / fallback), recipe ID, ownership, NBT variant hash (if any) and timestamp.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| **Computation is explainable**                     | For plain entries generated by SudoersEMC that have no NBT variant, `/sudoemc explain <item>` shows the source, recipe, ownership and up to 5 alternative costs (the costs of other valid recipes in the same solve round); entries with NBT variants are not supported yet, and ProjectE-native values and manual values are only reported separately when no generated record exists.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Safety first**                                   | Large price drops in generated candidate values are written to `config/sudoersemc/quarantined_drops.json` in non-dry-run mode and wait for approval; `/sudoemc approve` writes quarantined values into the generated store by default (source `APPROVED`, `owned=true`) and best-effort triggers a ProjectE remap; when `[safety] approveAppliesImmediately=false` it degrades to an audit mode that only marks the approval status; manual values, exclusions, values below `fallback.minEmc`, invalid values and an unavailable store are all rejected fail-closed. Generated candidates above the cap are reset into a controlled range; creative-only item protection ships **disabled by default with no built-in ruleset** (real-world testing on heavily modified modpacks found that many items that look creative-exclusive, spawn eggs included, have legitimate survival acquisition paths), so exclusions, fixed values, namespaces, patterns and large-drop exemptions must all be explicitly configured by the administrator if this protection is wanted; when an owned entry is detected as modified externally or by a manual value, ownership is released and the external value is kept. |
| **Sharded scan pipeline**                          | Scanning is driven by a real sharded state machine: collection advances across ticks in batches according to `performance.itemsPerTick` / `adaptiveBatchSizing`, pure solving is submitted to the daemon thread `sudoersemc-solver` by default (`[performance] solveOffThread=true`), while application and persistence stay on the server thread; with `solveOffThread=false` it falls back to same-tick solving. Cancellation tokens are observed at batch boundaries and by `Future.cancel(true)`; on cancellation/failure a partial diagnostic report is written; server shutdown or restart resets the scheduler, so a stale `SOLVING` state cannot cause a permanent `DEFER`.                                                                                                                                                                                                                                                                                                                            |
| **Optional dependency**                            | Without ProjectE installed, the mod loads normally and still scans and persists generated values, but does not inject EMC into ProjectE.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

---

## Current Status

The project is **being developed according to the Roadmap** below. The rest of this document describes the behavior already supported by the current code; new capabilities will be delivered following the Roadmap.

---

## Roadmap

### Goal 1: EMC configuration import & export

This feature is very important for modpack authors. Planned support:

- JSON import/export.
- CSV import/export.
- Export by mod.
- Full export.
- Export only admin overrides.
- Export auto-generated results.
- Migrate EMC configuration from other modpacks.

### Goal 2: More `explain` keys — generated vs. manual values

Increase the number of keys reported by `/sudoemc explain` and clearly distinguish auto-generated values from manually set values, e.g. with source markers such as `sudoemc-generated` and `sudoemc-override`.

### Goal 3: Admin-only bulk EMC configuration GUI

Add a bulk EMC configuration GUI that can only be opened with admin permission, via `/sudoemc gui`. Planned features:

- Multi-select items and set EMC in one go.
- Search by item ID, registry name and display name.
- Filter by mod.
- Show only items without EMC.
- Bulk-set EMC multipliers.
- Bulk-delete EMC.
- Bulk import/export configuration.
- Jump straight into the configuration screen by clicking an item in JEI/REI/EMI.
- Show current EMC, suggested EMC and final EMC.
- Bulk auto-valuation followed by manual confirmation.
- Show only items with abnormal overflow values.
- Debug diagnostics: troubleshoot abnormal cyclic recipes, and for EMC declared redundantly by multiple configs, find which source ultimately takes effect (e.g. mod1 declares 258 EMC and mod2 declares 555 EMC — which one wins).

---

## Requirements

| Component | Version                                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------------------ |
| Minecraft | 1.20.1                                                                                                             |
| Forge     | 47.2.0 or later (47.x)                                                                                             |
| Java      | 17                                                                                                                 |
| ProjectE  | 1.0.1 (optional; without it the mod still scans and saves generated values, but does not inject EMC into ProjectE) |
| Gradle    | 8.1.1 (provided by the Wrapper)                                                                                    |

### Optional Integrations

- **ProjectE-Integration** — does not interfere with this mod. Existing EMC visible through `IEMCProxy` is treated as "already priced" and is not overwritten by this mod; `fallback.useProjectEIntegrationBaselines` (default `true`) reads the positive integer entries of `values.before` from the datapack `pe_custom_conversions` when both the `projecteintegration` mod and a ProjectE provider are available, feeding them into the fallback chain as `EXTERNAL_BASELINE` candidates; when the mod or the provider is missing, it degrades to an empty baseline.
- **Goety** — code-level support exists for Goety 2.5.60.6 `goety:ritual`: only the `goety:craft` type participates in item pricing, while summoning, conversion, enchanting, teleporting and locating rituals are skipped. The reflection parsing path has not been verified on a live Goety install; when parsing fails it degrades to "unavailable" and skips the ritual.

---

## Building

```bash
# Linux / macOS
./gradlew build

# Windows
gradlew.bat build
```

The artifact is placed at `build/libs/sudoersemc-<version>.jar`.

Compile the main sources only (skip tests):

```bash
./gradlew compileJava
```

Run the unit tests:

```bash
./gradlew test
```

Start a dedicated development server:

```bash
./gradlew runServer
```

Optional flags:

| Flag                | Purpose                                                                                     |
| ------------------- | ------------------------------------------------------------------------------------------- |
| `-PsmokeTest`       | Writes a test EMC value to the embedded probe after startup and triggers a recompute        |
| `-PsmokeQuery`      | Only queries the embedded probe's value, used to verify that persistence survives a restart |
| `-PwithoutProjectE` | Does not load ProjectE, used to verify the degraded path                                    |

> These flags only affect the development environment and never change the behavior of the released jar.

---

## Installation

1. Install Minecraft Forge 1.20.1 (47.x).
2. Put `sudoersemc-<version>.jar` into the `mods/` directory.
3. If the generated EMC should take effect in game, install ProjectE 1.0.1 as well.
4. Start the server or client. The configuration file is generated on first launch.

---

## Configuration

Configuration file: `config/sudoersemc-common.toml`

> The keys below are generated into the configuration file by Forge, and every key listed in this document is read by production code. Hot reload is wired: `ModConfigEvent` rebuilds the runtime components, and `/sudoemc reload` triggers the same rebuild path with the currently loaded configuration values. While a scan is running, the rebuild is deferred until the scan ends; when cross-field validation fails, the rebuild is rejected and the previous valid components are kept. The root-level `schemaVersion` is wired in: the on-disk TOML is migrated at mod load time before Forge parses it, and the pre-migration content is backed up as a timestamped `.bak`.

### Auto Scan

`general.enabled = true` enables the automatic scan at startup; `general.alwaysRescan = true` forces a rescan on every startup; when neither applies, startup enumerates the current item registry/recipes and computes the five-channel input fingerprint: a scan is triggered only when "it has never scanned", "the generated entries are empty", or the fingerprint differs from the value saved in `scan_state.json`, otherwise the cache is reused. A fingerprint computation failure degrades to requiring a scan. `/sudoemc rescan-all` requests a scan directly and is not affected by that skip decision. Auto scanning is independent of whether ProjectE is installed. These two keys are only read at server startup, so changing them requires a server restart to change the auto-scan decision; the other scan-related keys take effect on `/sudoemc reload` or a Forge config reload through component rebuilds.

```toml
schemaVersion = 1   # root-level; do not edit manually (the current build supports 2)

[general]
enabled = true
alwaysRescan = false

[performance]
itemsPerTick = 100                 # collection batch budget per tick
adaptiveBatchSizing = true         # adapts from the previous batch's duration (1–8x)
solveOffThread = true              # pure solving is submitted to the daemon thread sudoersemc-solver

[recipe]
solveRecipes = true
maxRecipePasses = 20
allowRecipeValueIncrease = false
selectionStrategy = "lowest_cost"   # lowest_cost | prefer_simple | stable_id
scanContainerRemainders = true      # read crafting container remainders (buckets, bottles, etc.)
creditContainerRemainders = true    # credit returned container value against the recipe cost
priceSecondaryOutputs = false       # when true, split across all outputs per unit; by default only the primary output is priced

[fallback]
useFallbackForUnsolvable = true
useTagPricing = true
useRarityPricing = true
useProjectEIntegrationBaselines = true   # effective; requires ProjectE-Integration and a working ProjectE provider
minEmc = 1

[safety]
largeDropProtection = true
maxAllowedDropRatio = 0.5
protectCreativeOnlyItems = false     # disabled by default; opt in and configure your own rules below
creativeItemExclusions = []          # wired; empty list by default
creativeItemSpecialValues = []       # wired; format namespace:path=positive integer; empty list by default
creativeNamespaces = []              # wired; empty list by default
dropProtectionExemptNamespaces = []  # exempt a namespace (path ignored) from large-drop quarantine
dropProtectionExemptItems = []       # exempt an exact namespace:path
autoDetectCreativeOnlyItems = false  # disabled by default; no built-in detection ships with the mod
creativeOnlyItemPatterns = []        # empty by default; add your own patterns if you enable auto-detection
autoDetectCreativeOnlyNamespaces = [] # empty by default to avoid affecting normal modded items
preserveExternallyModifiedValues = true # release ownership and keep external values when they are modified externally or by a manual value
approveAppliesImmediately = true   # false = mark the approval only, do not write EMC

[overflow]
enabled = true
threshold = 999999
resetMin = 100
resetMax = 999000
bucketCount = 100
weightCap = 20
overwriteScope = "owned_only"   # owned_only | entire_custom_emc
allowProjectEFileRewrite = false
randomSeed = 0                  # 0 = re-randomize on every startup

[nbt]
scanNbtVariants = true          # wired; not verified in a live environment
maxNbtVariantsPerItem = 100     # wired; actual scanning is capped at 1000

[diagnostic]
debugLogging = false            # effective; when enabled, at most 20 messages per second per category
generateReports = true
```

`recipe.selectionStrategy` decides how to choose between several recipes with the same cost for one item: `lowest_cost` (default, ties broken by recipe id), `prefer_simple` (on equal cost, prefers recipes with fewer inputs/outputs/container remainders that are not catalysts, then by id) and `stable_id` (on equal cost, by recipe id). Every strategy uses cost as the primary sort key and never accepts a recipe above the lowest feasible cost; invalid values fall back to `lowest_cost` and log a single warning. The key participates in the five-channel config fingerprint, so changing it triggers an incremental scan on the next server startup.

`[recipe]` keys: `scanContainerRemainders` (default `true`) reads container remainders when scanning crafting recipes; `creditContainerRemainders` (default `true`) credits the known EMC of returned containers when evaluating cost, preventing buckets/bottles and similar items from being double priced; `priceSecondaryOutputs` (default `false`), when enabled, splits the net cost across all outputs per unit so every output receives the same per-unit value, and when disabled the whole net cost is attributed to the primary output only.

`[safety]` keys: `dropProtectionExemptNamespaces` / `dropProtectionExemptItems` skip large-drop quarantine by namespace and by exact item id respectively (invalid entries are skipped and summarized in a warning); `protectCreativeOnlyItems` (default `false`) is the master switch for creative-only item protection and ships disabled, since testing on heavily modified modpacks found that items which look creative-exclusive (spawn eggs included) often have legitimate survival acquisition paths; `autoDetectCreativeOnlyItems` (default `false`) enables automatic detection, `creativeOnlyItemPatterns` is an empty list by default (no built-in pattern ships with the mod; use `CreativeItemProtection.defaultAutoDetectPatterns()` to restore the previous vanilla command/structure regex, or supply your own), `autoDetectCreativeOnlyNamespaces` is empty by default, and auto-detection never implicitly affects ordinary modded items; the explicit exclusions, fixed values and `creativeNamespaces` rules keep their original semantics but must be populated by the administrator to take effect. `preserveExternallyModifiedValues` (default `true`) detects before applying whether an owned entry was modified externally or by a ProjectE manual value, and on a hit releases ownership and keeps the external value, blocking this round's automated overwrite. Real modded creative items still require explicit configuration.

The root-level `schemaVersion` defaults to `1` (legacy), the current build supports `2`, and it must not be edited manually; the mod migrates old files to the current version before Forge parses them and backs up the original file. `fallback.useProjectEIntegrationBaselines` (default `true`) is actually effective: only when ProjectE-Integration is installed and a ProjectE provider is available does it read `values.before` from the `pe_custom_conversions` datapack as an external baseline, otherwise it returns an empty baseline. `diagnostic.debugLogging` (default `false`) is actually effective: when enabled it emits debug logs per category with at most 20 messages per second per category, suppressed entries are summarized at the end of the scan; when disabled, hot paths perform a single volatile read.

`[safety] approveAppliesImmediately` (default `true`) controls whether `/sudoemc approve` writes the quarantined value into the generated store immediately after approval; setting it to `false` degrades to audit mode, which only marks the approval status without writing EMC or triggering a remap. `[performance] solveOffThread` (default `true`) submits pure solving to the daemon thread `sudoersemc-solver`; setting it to `false` solves synchronously on the server thread, matching the legacy behavior. `performance.itemsPerTick` and `performance.adaptiveBatchSizing` really control collection batches: the former is the base budget per tick (the adaptive upper bound is 8x), the latter grows, shrinks or keeps the batch based on the previous batch's duration.

### Overflow Protection

When a **generated candidate value strictly exceeds** `threshold`, SudoersEMC replaces it with a weighted random value in the `100..999000` range (`[resetMin, resetMax]`):

- the range is split into `bucketCount` buckets, with bucket weights biased toward low values along a quadratic curve;
- each bucket's weight is hard-clamped to `[1, weightCap]`, so the highest value always remains reachable while no single bucket can monopolize it with a probability close to 100%;
- a non-zero `randomSeed` makes results reproducible, which helps testing; `0` means re-randomize on every startup;
- values already inside the reset range are not randomized again (idempotent).

ProjectE-native values and manual values in `custom_emc.json` never enter this candidate path; the manual file can only be modified through the controlled `ENTIRE_CUSTOM_EMC` rewrite described below.

### Rewrite Scope

| Value                  | Behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `owned_only` (default) | Only resets candidate entries generated by SudoersEMC itself that are about to be written.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| `entire_custom_emc`    | Controlled rewrite of ProjectE's `custom_emc.json`, **requires `allowProjectEFileRewrite` to be enabled as well**. When enabled, entries in the file strictly above `threshold` are reset into `[resetMin, resetMax]`; a `custom_emc.json.<timestamp>.bak` backup is created before writing, the write uses a temporary file plus atomic replacement, and unknown fields and key order are preserved. If the file is missing, corrupt or structurally invalid it is left untouched. Rewrite results are recorded in `overflow_resets.json` (`scope = ENTIRE_CUSTOM_EMC`). Enabling either switch alone never rewrites the file; a scope conflict logs a warning on load or reload. |

The scope and switches are read on a runtime rebuild; they take effect after `/sudoemc reload` or a Forge config reload.

---

## Commands

All subcommands are registered under `/sudoemc` and require permission level 2 (operator).

| Command                   | Purpose                                                                           | Notes                                                                                                                                                                                                                              |
| ------------------------- | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/sudoemc status`         | Shows the scan phase, progress, last duration and last result                     | Reads only in-memory progress and the scan state file                                                                                                                                                                              |
| `/sudoemc rescan-all`     | Requests a full rescan                                                            | Returns a failure message when a scan is already running; not affected by the startup fingerprint skip                                                                                                                             |
| `/sudoemc cancel`         | Requests cancellation of the current scan                                         | Collection, solving and the apply loop respond at checkpoints; a cancelled scan does not update the fingerprint, and the report is marked as partial                                                                               |
| `/sudoemc reload`         | Rebuilds the runtime components from the currently loaded configuration           | Deferred until the scan ends while scanning; keeps the previous valid configuration when validation fails                                                                                                                          |
| `/sudoemc report`         | Reads `config/sudoersemc/last_report.txt`                                         | Asks for a scan first when no report exists yet                                                                                                                                                                                    |
| `/sudoemc explain <item>` | Explains the source, recipe, ownership and alternative costs of a generated entry | Only supports plain entries without NBT variants; shows up to 5 alternative costs; ProjectE-native/manual values are reported separately                                                                                           |
| `/sudoemc approve <item>` | Approves the item's current quarantined large-drop record                         | Writes the drop value immediately by default (source `APPROVED`) and requests a ProjectE remap best-effort; with `approveAppliesImmediately=false` it only marks and persists; only plain item ids are supported (no NBT variants) |

---

## Config Validation & Migration

### Actual Behavior

- **Single-field ranges** are validated by Forge's `defineInRange` at load time, and out-of-range values are corrected into the allowed range. Covered keys are `performance.itemsPerTick`, `recipe.maxRecipePasses`, `fallback.minEmc`, `overflow.threshold`, `overflow.resetMin`, `overflow.resetMax`, `overflow.bucketCount`, `overflow.weightCap`, `safety.maxAllowedDropRatio` and `nbt.maxNbtVariantsPerItem`.
- **Runtime cross-field validation** is wired: `ConfigValidator.validateCurrent()` runs `validateCrossField(...)` on config load/reload events and on `/sudoemc reload`. `overflow.threshold <= resetMax`, `overflow.resetMin > resetMax`, `overflow.resetMin < 1`, `bucketCount < 1` and `weightCap < 1` reject the rebuild and keep the previous valid components; `overwriteScope = entire_custom_emc` with `allowProjectEFileRewrite = false` only logs a warning and does not rewrite the file.
- An invalid `overflow.overwriteScope` falls back to `owned_only` at parse time with a warning and does not reject the rebuild.
- An invalid `recipe.selectionStrategy` falls back to `lowest_cost` at parse time with a single warning and does not reject the rebuild; the key participates in the config fingerprint, so changing it triggers an incremental scan on the next server startup.
- The list keys `safety.dropProtectionExemptNamespaces` / `dropProtectionExemptItems` / `creativeOnlyItemPatterns` / `autoDetectCreativeOnlyNamespaces` are validated entry by entry by `ConfigValidator`; invalid entries are only skipped with a summarized warning and do not reject the rebuild.
- The Forge range of `safety.maxAllowedDropRatio` is `[0.0, 1.0]`; if it is set to `0.0`, the `LargeDropProtection.Settings` constructor fails and the scan pipeline falls back to the default `0.5` (rather than rejecting the whole configuration).
- The Forge range of `nbt.maxNbtVariantsPerItem` is `[1, Integer.MAX_VALUE]`; values above `1000` are not rejected at runtime, but `VariantScanner` truncates the actual scan count with the hard cap `1000`.
- If the overflow settings fail to construct at startup, the scan pipeline falls back to the built-in defaults; runtime rebuilds are all-or-nothing: the old components are replaced only after all new components have been built successfully.
- `/sudoemc reload` rebuilds the runtime components from the currently loaded configuration values; while a scan is running it returns "will take effect after the scan ends", and when validation fails it returns "kept the previous valid configuration". It does not actively re-read the TOML from disk; after editing the configuration file directly, Forge detects the change and fires `ModConfigEvent.Reloading`, which goes through the same rebuild path.
- `ConfigValidator` and `ConfigWatcher` are wired into the production config load flow; `ConfigMigrations` is wired in through `ConfigTomlMigration`: the on-disk TOML is migrated at mod load time before Forge parses it, and the entry point inside `ModConfigEvent` serves as the reload/fallback path.

### Defaults

| Key                                                                                  | Default                         | Notes                                                                                                                                              |
| ------------------------------------------------------------------------------------ | ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `schemaVersion`                                                                      | `1`                             | Root-level key, legacy 1 by default, the current build migrates to 2; do not edit manually                                                         |
| `performance.itemsPerTick`                                                           | `100`                           | Base budget of collection batches per tick, actually splits collection work                                                                        |
| `performance.adaptiveBatchSizing`                                                    | `true`                          | Adapts collection batches to the observed duration (1–8x the base value)                                                                           |
| `performance.solveOffThread`                                                         | `true`                          | Pure solving is submitted to the daemon thread `sudoersemc-solver`; false falls back to synchronous solving on the server thread                   |
| `recipe.maxRecipePasses`                                                             | `20`                            | Maximum number of recipe solve passes per scan                                                                                                     |
| `recipe.allowRecipeValueIncrease`                                                    | `false`                         | Whether a recipe-derived value may exceed the sum of its inputs                                                                                    |
| `recipe.selectionStrategy`                                                           | `lowest_cost`                   | Tie-break when one item has several equally priced recipes: `lowest_cost` / `prefer_simple` / `stable_id`; invalid values fall back to the default |
| `recipe.scanContainerRemainders`                                                     | `true`                          | Reads container remainders (buckets, bottles, etc.) when scanning crafting recipes                                                                 |
| `recipe.creditContainerRemainders`                                                   | `true`                          | Credits the known EMC of returned containers against the recipe cost                                                                               |
| `recipe.priceSecondaryOutputs`                                                       | `false`                         | When true, splits the cost across all outputs per unit, otherwise the whole net cost stays on the primary output                                   |
| `fallback.minEmc`                                                                    | `1`                             | Lower bound for generated EMC; also used as the solver's `minimumEmc`                                                                              |
| `fallback.useProjectEIntegrationBaselines`                                           | `true`                          | Requires ProjectE-Integration and a working ProjectE provider, otherwise an empty baseline                                                         |
| `overflow.threshold`                                                                 | `999999`                        | Generated candidate values strictly above this value are reset                                                                                     |
| `overflow.resetMin`                                                                  | `100`                           | Inclusive lower bound of the reset range                                                                                                           |
| `overflow.resetMax`                                                                  | `999000`                        | Inclusive upper bound of the reset range                                                                                                           |
| `overflow.bucketCount`                                                               | `100`                           | Number of weighted sampling buckets                                                                                                                |
| `overflow.weightCap`                                                                 | `20`                            | Weight cap for a single bucket                                                                                                                     |
| `overflow.overwriteScope`                                                            | `owned_only`                    | Reset scope, either `owned_only` / `entire_custom_emc`                                                                                             |
| `overflow.allowProjectEFileRewrite`                                                  | `false`                         | Whether ProjectE's `custom_emc.json` may be rewritten                                                                                              |
| `overflow.randomSeed`                                                                | `0`                             | `0` means re-randomize on every startup                                                                                                            |
| `safety.maxAllowedDropRatio`                                                         | `0.5`                           | Maximum relative price drop allowed for a generated value                                                                                          |
| `nbt.maxNbtVariantsPerItem`                                                          | `100`                           | Maximum NBT variants kept per item; the actual scan is also capped at `1000`                                                                       |
| `safety.creativeItemExclusions` / `creativeItemSpecialValues` / `creativeNamespaces` | empty lists                     | Exclusions and namespaces are empty by default with no fixed values; invalid entries are skipped with a summarized warning                         |
| `safety.dropProtectionExemptNamespaces` / `dropProtectionExemptItems`                | empty lists                     | Exempt by namespace / exact item id from large-drop quarantine; invalid entries are skipped with a summarized warning                              |
| `safety.protectCreativeOnlyItems`                                                    | `false`                          | Master switch for creative-only item protection; disabled by default, opt in and configure                                                        |
| `safety.autoDetectCreativeOnlyItems`                                                 | `false`                          | Automatic detection, disabled by default; no built-in ruleset ships with the mod                                                                   |
| `safety.creativeOnlyItemPatterns`                                                    | empty list                      | Empty by default (no built-in vanilla pattern); supply your own, or restore the old regex via `CreativeItemProtection.defaultAutoDetectPatterns()` |
| `safety.autoDetectCreativeOnlyNamespaces`                                            | empty list                      | Empty by default to avoid affecting normal modded items                                                                                            |
| `safety.preserveExternallyModifiedValues`                                            | `true`                          | Releases ownership and keeps external values when they are modified externally or by a ProjectE manual value                                       |
| `safety.approveAppliesImmediately`                                                   | `true`                          | `/sudoemc approve` applies the quarantined value immediately by default; false only marks the approval status without writing EMC                  |
| `diagnostic.debugLogging`                                                            | `false`                         | Rate-limited debug logging, at most 20 messages per second per category when enabled                                                               |

### Cross-field Validation (wired)

| Condition                                                                    | Current behavior                                                                                                         |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `overflow.threshold <= resetMax`                                             | Logs a warning at load time; the runtime rebuild is rejected and the previous valid components are kept                  |
| `overflow.resetMin > resetMax`                                               | Same as above                                                                                                            |
| `overflow.resetMin < 1` / `bucketCount < 1` / `weightCap < 1`                | Forge `defineInRange` corrects out-of-range values at load time; the runtime check also rejects the rebuild              |
| `overwriteScope = entire_custom_emc` with `allowProjectEFileRewrite = false` | Only logs a warning; does not rewrite `custom_emc.json`                                                                  |
| Invalid `overwriteScope`                                                     | Falls back to `owned_only` with a warning; does not reject the rebuild                                                   |
| `nbt.maxNbtVariantsPerItem > 1000`                                           | Not rejected at runtime; `VariantScanner` truncates the actual scan count with the hard cap `1000`                       |
| `safety.maxAllowedDropRatio = 0.0`                                           | Accepted by Forge; the `LargeDropProtection.Settings` constructor fails and the pipeline falls back to the default `0.5` |
| `fallback.minEmc < 0`                                                        | Forge `defineInRange` corrects it to `0` at load time                                                                    |

### Warning Conditions

| Condition                                                                                                                                               | Message                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `overwriteScope = entire_custom_emc` with `allowProjectEFileRewrite = false`                                                                            | The ProjectE file rewrite will be skipped                                                           |
| `threshold <= resetMax` / `resetMin > resetMax` / `resetMin < 1`                                                                                        | Config warning logged at load time; the runtime rebuild is rejected and the old components are kept |
| `bucketCount < 1` / `weightCap < 1`                                                                                                                     | Same as above                                                                                       |
| Invalid `overwriteScope`                                                                                                                                | Logs a warning and falls back to `owned_only`                                                       |
| Invalid `recipe.selectionStrategy`                                                                                                                      | Logs a single warning and falls back to `lowest_cost`                                               |
| Invalid `safety.dropProtectionExemptNamespaces` / `dropProtectionExemptItems` / `creativeOnlyItemPatterns` / `autoDetectCreativeOnlyNamespaces` entries | Skips the entry and summarizes a warning                                                            |

`ConfigWatcher` de-duplicates identical warning text (each is logged only once per instance lifetime); `SudoersemcConfig.validateLoadedConfig()` still logs overflow config warnings directly on every load/reload, so two messages from different sources may appear in the log at the same time.

### Migration (wired)

Forge 1.20.1 has no public "pre-parse" config hook. The mod migrates the on-disk `config/sudoersemc-common.toml` directly before `SudoersemcConfig.register()`, which is the only moment raw content can be preserved before Forge rewrites the file from its spec; the migration entry point inside `ModConfigEvent.Loading/Reloading` serves as the reload/fallback path, and already migrated files return `NO_OP`.

- **Current version**: `schemaVersion = 2`, matching `ConfigMigrations.SCHEMA_VERSION`; the root-level key defaults to legacy `1`.
- **v1 → v2**: adds `999999` when `overflow.threshold` is missing, and `owned_only` when `overflow.overwriteScope` is missing; existing values are left unchanged.
- **v2 → v2**: no changes and no notices.
- **Higher than v2**: migration is refused and the original file is kept (`REFUSED_NEWER`); the mod never overwrites a future version's configuration.
- **Unknown version (`<= 0`)**: `schemaVersion = 0` is treated as legacy 1 and migrated; a missing key is likewise treated as legacy 1.
- **Invalid version**: negative numbers, non-numeric strings, booleans/arrays/decimals and other invalid types keep the original file and log a warning (`FAILED_RETAINED`).
- **Write strategy**: known keys are first modified on a temporary file; on success the original file is backed up as `sudoersemc-common.toml.<timestamp>.bak` and then replaced atomically; when the filesystem does not support atomic moves it degrades to a plain replacement. Any failure keeps the original file and cleans up the temporary file.
- Migration only reads and writes `schemaVersion`, `overflow.threshold` and `overflow.overwriteScope`; it never rewrites the whole configuration.

> **Known limitation:** Forge rewrites the TOML from its spec after loading, so unknown keys and hand-written comments may be dropped by Forge on the first load. The pre-parse migration guarantees that the pre-migration content is fully backed up as a timestamped `.bak`, but it cannot prevent Forge's subsequent normalization. In addition, a `schemaVersion` above `Integer.MAX_VALUE` is refused by the pre-parse migration, but Forge may still correct the out-of-range value to the default `1` afterwards.

---

## Data Files

| Path                                       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `config/sudoersemc/generated_entries.json` | Generated values, source, recipe, ownership, NBT `variantHash` (if any), alternative costs and timestamps; schema v2, can still read v1; only entries with `owned=true` may be updated/deleted; when an external modification is detected the entry is released to `owned=false`                                                                                                                                                                                                                                                                                                                                                        |
| `config/sudoersemc/overflow_resets.json`   | Overflow reset audit records; only records entries that went through overflow handling and actually changed value (including the `ENTIRE_CUSTOM_EMC` file rewrite), persisted when the server stops                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `config/sudoersemc/scan_state.json`        | Last scan time, duration, priced/unresolved counts and the five-channel input fingerprint (item/recipe/tag/config/baseline); used at startup to decide whether inputs changed and to skip a scan, and a fingerprint computation failure or a missing file triggers a scan                                                                                                                                                                                                                                                                                                                                                               |
| `config/sudoersemc/quarantined_drops.json` | Large-drop quarantine records: old value, proposed value, drop ratio, reason, timestamp and `approved`; at most one record per item, at most 5000 records, backed up before the first rewrite; not written in dry-run mode                                                                                                                                                                                                                                                                                                                                                                                                              |
| `config/sudoersemc/last_report.txt`        | Diagnostic report written after every scan; contains recipe scan statistics and failure details, tick durations (max/average/P95), peak heap and heap memory at report time; also contains solve rounds and `solverCacheHits` / `solverCacheMisses`; `shapedRecipes` / `shapelessRecipes`, `multiOutputRecipes` / `containerRemainderRecipes` and `ownershipExternalModifications` / `ownershipReleasedEntries`; and `externalBaselineAvailable` / `externalBaselineEntries` / `externalBaselineApplied` and `resolverRegistered` / `resolverApplied` counters; on cancellation/failure a version marked as a partial report is written |
| `config/ProjectE/custom_emc.json`          | ProjectE manual configuration; **read-only by default**; when both `entire_custom_emc` and `allowProjectEFileRewrite` are enabled it is rewritten in a controlled way and backed up as `custom_emc.json.<timestamp>.bak`                                                                                                                                                                                                                                                                                                                                                                                                                |

This mod's own JSON files and `last_report.txt` are written with "temporary file + atomic replacement"; ProjectE file rewrites likewise back up first and then replace atomically. A load failure only warns and never crashes, and a higher schema version is refused rather than overwritten. The five-channel fingerprint in `scan_state.json` participates in the startup skip decision; a cancelled scan does not update it. Large-drop quarantines are written to `quarantined_drops.json`; approval applies the proposed value as an `APPROVED` entry and requests a ProjectE remap by default, while in audit mode (`approveAppliesImmediately=false`) it only changes the marker and not the value; dry-run mode produces no quarantine file. External-modification detection adds no new data file: on a hit it releases ownership of the corresponding entry in `generated_entries.json` and keeps the external value, and the counts are written to `last_report.txt`. Config migration first backs up the original file as `config/sudoersemc-common.toml.<timestamp>.bak` and then atomically writes back the migrated TOML; Forge will still normalize that file from its spec afterwards.

---

## How It Works

At server startup the mod first migrates the on-disk TOML before Forge parses it; if auto scanning is enabled and `alwaysRescan` is not set, the mod then computes the five-channel input fingerprint and compares it with `scan_state.json`; when they match, this round's scan is skipped, and when they differ or the computation fails, the flow below runs. `/sudoemc rescan-all` always requests a scan directly.

1. **Query** — uses `IEMCProxy` to determine whether an item already has EMC; existing values (other than SudoersEMC's own entries) are treated as already priced.
2. **Compute** — derives candidate values from recipes, tags, rarity, tier and fallback rules; tags and rarity come from the actual item snapshot (`getTags()` / `getRarity()`). When an item has several recipes, multi-round solving (including cycle detection) takes the lowest valid deterministic cost, and equal costs are resolved by `[recipe] selectionStrategy`; `RecipeSolver` uses a bounded LRU evaluation cache and checks the cancellation token inside recipe loops. `RecipeScanner` distinguishes shaped/shapeless and supports non-3x3 grids through the actual width×height, and container remainders are stored in the recipe snapshot; `StandardRecipeEvaluator` credits returned container value when `recipe.creditContainerRemainders` is enabled, and splits the net cost per unit across all outputs when `recipe.priceSecondaryOutputs` is enabled. NBT observed in recipe outputs produces variant snapshots with a `variantHash` that enter the same solve flow; empty NBT and tags containing only the default `{Damage:0}` are handled as plain items. The fallback chain can use ProjectE-Integration external baselines or third-party NBT resolver `EXTERNAL_BASELINE` candidates before TAG/RARITY, and they likewise pass through exclusions, manual values, minimum EMC and overflow threshold checks first. Vanilla recipes produce no NBT output, so this has not been verified in a real environment. Solving only reads immutable snapshots and performs the pure computation on the daemon thread `sudoersemc-solver` by default (`solveOffThread=true`), while collection, application and persistence stay on the server thread; with `solveOffThread=false` it falls back to synchronous solving on the server thread.
3. **Safety** — applies large-drop protection to generated candidate values (drops above the threshold are written to a quarantine record and wait for approval, with per-namespace/per-item exemptions), creative-only item protection (ships disabled with no built-in ruleset; supports explicit configuration and automatic detection once the administrator opts in and supplies their own rules) and overflow protection; before applying, it detects whether an owned entry was modified externally or by a ProjectE manual value, and on a hit releases ownership and keeps the external value, preventing this round's overwrite; when both switches are enabled it also performs the controlled `custom_emc.json` file rewrite.
4. **Persist** — writes the results into `generated_entries.json` and marks ownership (`owned=true`); later scans first clear the mod's own entries and re-solve, and clean up stale owned entries that no longer participate in pricing, so recipe or tag changes are reflected in the generated values. Entries with an external-modification hit are kept with `owned=false` and their external value, and are not overwritten in this round. A cancelled scan does not update the `scan_state.json` fingerprint and skips stale-entry cleanup and the `custom_emc.json` rewrite.
5. **Write** — through ProjectE's official `@EMCMapper` extension point with `priority = -1000`, injects its own entries via `setValueBefore` when ProjectE recomputes EMC; manual values are skipped.
6. **Recompute** — triggers a resource reload on the server thread, and ProjectE rebuilds its EMC mapping.
7. **Diagnostics** — the scan pipeline collects recipe scan statistics, solve rounds, solve cache hits/misses, quarantine/retirement counts, tick durations and heap samples into `PipelineResult.extraCounters`, and writes them to `last_report.txt` after the scan; it also outputs `shapedRecipes` / `shapelessRecipes`, `multiOutputRecipes` / `containerRemainderRecipes` and `ownershipExternalModifications` / `ownershipReleasedEntries`, plus `externalBaselineAvailable` / `externalBaselineEntries` / `externalBaselineApplied` and `resolverRegistered` / `resolverApplied` counters. On cancellation or failure, `AbortListener` writes a partial report that keeps the statistics of the collected snapshot and the termination-reason markers.

---

## Development

```bash
# Full build
./gradlew build

# Unit tests only
./gradlew test
```

Test coverage: weighted sampling distribution and weight clamping, threshold boundaries, idempotence, persistence round-trips, corrupt-file tolerance, schema version protection (including v1→v2 compatibility), ownership refresh, stale-entry cleanup, the controlled `custom_emc.json` rewrite (backup, atomic replacement, unknown-field preservation), config hot-reload decisions, NBT variant normalization (including empty NBT and the default `{Damage:0}`), quarantine record storage and approval, alternative-cost persistence and `/sudoemc explain` output, Goety read-failure semantics, diagnostic report counters and failure details, tick duration max/average/P95 (nearest-rank), peak heap sampling, `extraCounters` persistence, partial reports on cancellation/failure, the five-channel fingerprint and changed channels, the startup skip policy, cooperative cancellation checkpoints, bounded LRU solve cache hits/misses and the recipe selection strategy (including invalid-value fallback), plus scan wiring, large-drop exemption parsing and decisions, creative-item auto-detection and precedence, external-modification detection and ownership release, shaped/shapeless statistics, non-3x3 grids, container-remainder scanning and cost crediting, multi-output split pricing, and config validation/report counters, the pre-parse config migration (default version, backup, atomic-replacement failure path, refusal of newer/oversized/invalid versions, idempotence, unknown-key preservation), external baseline JSON parsing and degradation when unavailable, base candidate precedence/exclusions/minimum EMC/large-drop quarantine/overflow threshold, the debug logging switch and per-second rate limit, resolver registration order/exception isolation/non-positive-value ignoring/fingerprint changes, and diagnostic report external-baseline counters; approval application safety rules, audit mode, idempotence and store-write tests, and deterministic paging, incremental collection sessions, pure-solve/apply consistency, worker threads, non-blocking state-machine polling, shutdown reset and adaptive batch initial-growth tests. The current baseline has **839 unit tests passing** (0 failures / 0 errors / 0 skipped).

---

## License

This project is licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

- Permitted: sharing and adaptation, with attribution, for non-commercial purposes, and distributed under the same license.
- The full terms are in [LICENSE](LICENSE).
- Copyright holder: **ItzPlana**
