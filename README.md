![ConsolePortLK Enhanced: Controller Support and Improved Bars and Cooldowns for WotLK 3.3.5a](assets/banner.png)

# ConsolePortLK Enhanced 1.0.8 + stance / modifier paging performance patch

**This is a patched build of [SuttonX's ConsolePortLK-Enhanced](https://github.com/SuttonX/ConsolePortLK-Enhanced) v1.0.8** (also listed on [warperia.com](https://warperia.com/addon-wotlk/consoleportlk-enhanced/)). It is *not* an official Enhanced release and is not maintained by SuttonX.

It exists for one reason: **on a Steam Deck, Enhanced 1.0.8 produced a visible frame drop every time the player changed stance/form and every time a modifier key (Shift/Ctrl) that pages the controller bar was pressed.** This build removes the redundant work that caused those hitches, and adds a few options for how the bar pages by stance/form. Everything else is Enhanced 1.0.8, unchanged.

| | |
| --- | --- |
| Base | SuttonX/ConsolePortLK-Enhanced `master` at `b28decb` (release 1.0.8) |
| Patch | Branch `perf/stance-modifier-paging`, three commits on top of 1.0.8 (code, this README, and the `_onstate-page` fix for the 3.3.5a secure-snippet signature) |
| Addon version in the `.toc` files | 1.0.8 — left as is so Enhanced's saved-settings migrations treat this build as 1.0.8 |
| Install archive | `ConsolePortLK-Enhanced-1.0.8-stance-paging-perf.zip` (the eight addon folders + this file + license at the root) |

## Where the rest of the documentation lives

General addon documentation — controller mapper setup (WoWPadX, Steam Input, AntiMicroX…), the feature list of Enhanced, the clean-install procedure for switching from the original ConsolePortLK, copying settings between characters, slash commands and platform notes — is in the **[Enhanced README](https://github.com/SuttonX/ConsolePortLK-Enhanced#readme)**. This file only covers what is different in this build.

## Installation

**If you already run Enhanced 1.0.8** (an update, SavedVariables are kept):

1. Fully close WoW.
2. Extract the zip and copy the eight `ConsolePort*` folders into `World of Warcraft/Interface/AddOns/`, overwriting the existing ones.
3. Leave `WTF/` alone — bindings, calibration and layouts are preserved.
4. Start WoW. Restart the client rather than only `/reload`-ing.

**If you are coming from the original leoaviana ConsolePortLK**, follow Enhanced's [clean-install steps](https://github.com/SuttonX/ConsolePortLK-Enhanced#required-clean-install-when-first-switching-to-enhanced) first — this build has the same requirements as Enhanced because it *is* Enhanced.

**Reverting:** reinstall the official [Enhanced 1.0.8 release](https://github.com/SuttonX/ConsolePortLK-Enhanced/releases/tag/v1.0.8). The stance paging options introduced here simply disappear; nothing in your SavedVariables needs cleaning up.

## What was causing the frame drops

The controller bar's buttons are secure frames whose page and modifier state is driven by the client. On a stance/form change the client fires three events in the same frame (`UPDATE_SHAPESHIFT_FORM`, `ACTIONBAR_PAGE_CHANGED`, `UPDATE_BONUS_ACTIONBAR`) *and* runs three secure state drivers on the bar (`page`, `override`, `override_hidden`). Enhanced 1.0.8 — like the original ConsolePortLK it is based on — treats each of those as a separate reason to redo everything:

- a **full rebinding pass** (`UpdateAllBindings`) over every wrapper and button on every `UPDATE_BONUS_ACTIONBAR`, although the bindings do not depend on the bonus bar at all;
- a **page push to every button from each of the three drivers**, each followed by two full cooldown passes over the button registry;
- **three immediate full `Update` passes** over every button (one per event), plus a fourth, delayed pass that was meant to run but never did (its timer variable was declared *after* the event handler that set it, so the handler wrote a global nobody read);
- on the modifier side, each **Shift/Ctrl press** re-evaluated every button about six times (`ButtonContentsChanged` ran `UpdateAction` for every attribute write), re-set 16 cooldown-slice textures per re-evaluation, rewrote frame strata/level/alpha on every square modifier button, and rescaled every Triple-layout cluster even when the target scale had not changed.

None of that is wrong, it is just far more work than the state change needs, and on a Steam Deck the accumulated cost is long enough to drop frames. On a desktop it mostly goes unnoticed, which is why it has survived in the upstream code.

## What this build changes, and why

### Stance / form changes

| Change | What it does | Benefit |
| --- | --- | --- |
| `Bar:UPDATE_BONUS_ACTIONBAR` no longer runs `WrapperLib:UpdateAllBindings()` | Replaced by a single, deduplicated page refresh (`UpdateActionBar`) as a safety net for clients where the state drivers do not fire. Bindings are not affected by the bonus bar, and the drivers already push the new page. | Removes the largest single cost of a stance change: a full rebind of every button (three secure snippet runs plus several attribute writes per button). |
| One page push per real page change (`lastPushedPage` in the secure environment) | `UpdateActionBar` resolves the page once and returns early if it equals the page already pushed. `_onstate-page` re-asserts a held Shift/Ctrl layer and refreshes cooldowns only when the page actually changed. | The three drivers that fire together now cause one push instead of three, and one cooldown reconcile instead of two per driver. |
| One deferred button refresh instead of three immediate passes | On `UPDATE_SHAPESHIFT_FORM` / `ACTIONBAR_PAGE_CHANGED` / `UPDATE_BONUS_ACTIONBAR` the button registry arms a single 0.05 s timer (the variable is now declared before the handler, so the timer really works). `PLAYER_ENTERING_WORLD` keeps its immediate pass and 0.5 s priming pass. | Three full `Update` passes over every button in the same frame become one, after the page has settled. The bar contents update about three frames after the switch instead of in the same frame — this is the one visible timing difference of the build. |
| `ButtonContentsChanged` filter | Attribute-change notifications (which arrive with the attribute name, not a state) are ignored; hidden modifier states are cached as before (Enhanced's druid-form fix depends on this); the button redraws only when the state it is being told about is the state it is in. | Each button re-evaluates its action once per state change instead of roughly six times. |
| `UpdateCooldown` frame writes guarded | `SetFrameStrata` / `SetFrameLevel` / `SetAlpha` are called only when the current value differs. | Strata and level changes re-sort the client's display list; on a bar full of square modifier buttons that was happening on every cooldown refresh. |

### Modifier (Shift / Ctrl) presses

| Change | What it does | Benefit |
| --- | --- | --- |
| `Bar:RefreshModifierCooldowns(afterPageChange)` | Always does the immediate cooldown pass (satellites on inactive modifier bars must appear/disappear at once). The delayed 0.05 s reconcile — needed because WotLK can publish the new page identity one frame late — now runs only after a real page change, and at most one can be pending. | Halves the cooldown passes per modifier press; two full passes per key press were a visible hitch on the Steam Deck. |
| `UpdateTripleScale` only rescales on change | The secure snippet compares the target scale with the frame's current scale before calling `SetScale`. | `SetScale` walks the whole frame hierarchy; previously every Triple cluster was rescaled on every modifier press. |
| `SliceMask` caches textures and alpha | `UpdateTexture` skips its 16 `SetTexture` calls when the icon has not changed; the per-frame cooldown swipe only writes a slice's alpha when it differs by more than 0.4 %; the slice colour/blend mode is set once per cooldown instead of 16 times. | Identical visual output with far fewer texture writes (the snippet test measures 87 `SetAlpha` calls over a 60-frame cooldown where the old loop made 960). |

### Bug fix

- `ConsolePortBar/Custom/Blizzard.lua` listened for `UPDATE_SHAPESHIFT_FORMS`, an event the 3.3.5a client never fires (the real name is `UPDATE_SHAPESHIFT_FORM`). The native class/stance bar above the controller bars now repositions on form changes as intended.

## New: stance / form paging options

The controller action bar normally pages by the stance/form bar the client reports (stances, forms, stealth, shadowform, vehicles): bonus bars 1-5 are shown as pages 7-11. This can now be changed per character in the action bar settings (`/cp actionbar`, or `/cp config` → **Action Bar**) under *Stance / form paging*:

| Option | Behaviour |
| ------ | --------- |
| **Automatic** | Default, identical to Enhanced 1.0.8. The bar shows the stance/form bar while you are in one. |
| **Never page** | The bar keeps showing the current action bar page in every stance/form. Vehicles still page. |
| **Custom** | A macro condition driver of your own decides the page. Each condition value is the page (1-11), the trailing value is the default. |

Custom driver examples (`[bonusbar:N]` is the stance/form bar the client reports, `[stance:N]`/`[form:N]` the stance number):

    [stance:1] 1; [stance:2] 2; [stance:3] 3; 1          Warrior: Battle/Defensive/Berserker show pages 1/2/3
    [bonusbar:1] 7; [bonusbar:2] 8; [bonusbar:3] 9; 1    Same as Automatic for the first three forms
    [bonusbar:1] 7; [bar:2] 2; 1                         Show the stance bar in form 1, otherwise the selected page

Drivers are validated when you press Enter (known conditions, whole page numbers 1-11, a trailing default). Invalid input is shown in red and ignored; the bar falls back to Automatic. Switching to **Custom** without a valid driver seeds the box with the automatic mapping (`[bonusbar:1] 7; [bonusbar:2] 8; [bonusbar:3] 9; [bonusbar:4] 10; [bonusbar:5] 11; 1`) so the bar never silently degrades. The setting is stored per character in `ConsolePortBarSetup` (`stancePaging`, `stanceDriver`) and takes effect immediately — no reload needed.

## Behaviour differences to be aware of

- After a stance/form change the button contents (icons, cooldown text, swipes, satellites) settle about **0.05 s (three frames)** later than before, because the full refresh is now deferred until the page has settled. The page number label follows at the same time.
- A plain Shift/Ctrl press no longer schedules the delayed cooldown reconcile; only page changes do. If a satellite ever shows a wrong cooldown right after a modifier press, pass `true` instead of `false` in `control:CallMethod('RefreshModifierCooldowns', false)` inside `_onstate-modifier` (`ConsolePortBar/Core/Bar.lua`) to restore the delayed pass there too.
- Changing the paging mode while in combat is deferred until combat ends (state drivers are protected).

## Verification status

Checked outside the game client (there is no WoW client in the build environment):

- all 126 Lua files compile under Lua 5.1;
- the fork's own `tests/audit-compat.py` passes;
- snippet tests for the reworked secure code paths (`UpdateActionBar`, `_onstate-page`, `PushPage`, `ReconcilePageState`, the override drivers, `_onstate-modifier`, `UpdateTripleScale`, `ButtonContentsChanged`) pass in a simulated restricted environment, including the auto/off/custom modes, held-modifier re-assertion, vehicle bars and manual pushes. Every snippet is compiled under the exact signature the 3.3.5a client uses for its invocation path (`_onstate-*` → `(self, stateid, newstate)`, `control:RunAttribute` → `(self, ...)`, `frame:Execute` → `(self)`), with the client's `function`-keyword and brace checks;
- the SliceMask rewrite produces identical slice output with far fewer API calls;
- the driver validator accepts the examples above and rejects unknown conditions, non-integer and out-of-range pages, and malformed syntax.

**Not yet verified in game.** An earlier build of this patch failed to load on the 3.3.5a client with `cannot use '...' outside a vararg function` from `Bar.lua` (the `_onstate-page` snippet used `...`; see the table above). That is fixed in this build — the file compiles under the client's signatures — but the fix itself has not yet been confirmed in game. Things worth watching when you test: that the bar loads without Lua errors and the paging options appear under `/cp actionbar`; icons, cooldown text/swipes and satellites after stance dancing, stealth and druid form changes; satellites appearing/disappearing on Shift/Ctrl press and release without a hitch; Triple-layout wing scaling on modifier press; the three paging modes and a custom driver.

## Reporting issues

Please do not report problems with this build to SuttonX unless you can reproduce them on stock Enhanced 1.0.8. Include the character class, stance/form involved, controller layout, whether the issue happens on the official 1.0.8 release as well, and any Lua error text.

## Files changed relative to Enhanced 1.0.8

| File | Change |
| --- | --- |
| `ConsolePortBar/Core/Bar.lua` | Deduplicated page push, `UpdateActionBar` with paging modes, `_onstate-page` reconcile on real change only, `RefreshModifierCooldowns(afterPageChange)`, `UpdateTripleScale` scale guard, `UPDATE_BONUS_ACTIONBAR` without full rebind, `ApplyStancePaging` / `PushActionPage`. The `_onstate-page` handler only uses `newstate` and delegates to the `PushPage` / `ReconcilePageState` snippets: the 3.3.5a client compiles `_onstate-*` handlers as `(self, stateid, newstate)`, so `...` there is a load-time syntax error that aborts the whole file. |
| `ConsolePortBar/Libs/ActionButton.lua` | `ButtonContentsChanged` filter and hidden-state caching, single deferred page refresh timer (now declared before use), guarded frame strata/level/alpha writes in `UpdateCooldown` |
| `ConsolePortBar/Core/SliceMask.lua` | Cached slice alpha, one-time slice colour setup, `UpdateTexture` texture cache |
| `ConsolePortBar/Core/Config.lua` | *Stance / form paging* settings module in the action bar panel |
| `ConsolePort/Config/Lookup.lua` | Paging mode resolution, custom driver validation, page resolution for auto/off/custom |
| `ConsolePort/Locale/enUS.lua` | Strings for the paging options (English only) |
| `ConsolePortBar/Custom/Blizzard.lua` | `UPDATE_SHAPESHIFT_FORMS` → `UPDATE_SHAPESHIFT_FORM` |

## Credits and license

Upstream chain: [Sebastian Lindfors' ConsolePort](https://github.com/seblindfors/ConsolePort) → [leoaviana's ConsolePortLK](https://github.com/leoaviana/ConsolePortLK) (WotLK backport, WoWPadX) → [SuttonX's ConsolePortLK-Enhanced](https://github.com/SuttonX/ConsolePortLK-Enhanced) → this patch. The performance patch and paging options were prepared for a Steam Deck setup and are shared as-is.

Distributed under the existing [Artistic License 2.0](LICENSE.md). Not affiliated with Blizzard or the ConsolePort projects.
