---
title: Party panel
parent: Features
nav_order: 6
---

# Party panel

**Tier:** PRO. Players need no membership: the relaying GM's membership applies to the whole room.

The party panel shows the whole party at a glance: hit points, temporary hit points, armor class, conditions, death saves, exhaustion and inspiration, live from D&D Beyond. An optional **on-screen strip** shows the party's portraits and HP over the map, without a window, and follows the official **Initiative Tracker**.

{% include screenshot.html src="party-panel-detailed.png" alt="The party panel, Detailed view, with hit points, AC, conditions and exhaustion for each character" %}

The values come from D&D Beyond through the browser of the GM who relays rolls. Each browser receives only what it may see: players never get more than the GM allows, not even hidden in the room's data.

## Turn it on

With PRO the panel is on. The switch is **Party panel** in **Settings → Characters → Party panel**; switching it off removes the Party button for everyone.

{% include screenshot.html src="party-panel-settings.png" alt="Settings, Characters page, Party panel section" %}

The panel lists the characters of the D&D Beyond campaign you connected, or only those with a [linked token]({{ '/features/character-linking.html' | relative_url }}) in the open scene; see **Members** under [Settings](#settings).

## Open the panel

Open the Gamelog window and click **Party**. The Gamelog window closes so the map stays free; the panel stays open over the map.

{% include screenshot.html src="party-panel-button.png" alt="The Party button in the Gamelog window" %}

| Button in the panel's header | What it does |
| --- | --- |
| Detailed / Compact | Switches the view; kept per browser |
| Player view | GM only: shows the panel as a player without a character of their own sees it |
| ⚙ | GM only: opens the Party panel settings |
| Move | Shows the panel's outline; click where it should go. The spot is kept per browser |
| ✕ | Closes the panel |

Drag the grip in the bottom corner to resize the panel; double-click it to fit the content again.

## Views

| View | What it shows |
| --- | --- |
| Detailed | One row per character: portrait, name, level and class, player, hit points with a bar, AC, conditions and exhaustion |
| Compact | A card per character with the portrait, HP bar and badges, for a small panel |

{% include screenshot.html src="party-panel-compact.png" alt="The party panel, Compact view" %}

The chips in the header count what needs attention: Low HP, Down, Dead, inspiration, exhaustion and characters with conditions.

### Hit point states

| State | When |
| --- | --- |
| Healthy | Above half of the max HP |
| Bloodied | At half or below |
| Critical | At or below the **Low HP at** setting (25% unless the GM changes it); marked with a **Low HP** badge and a red edge on the left |
| Down | At 0 HP, with the death saves as ✓ and ✗ |
| Dead | At 0 HP with three failed death saves |

### Click on a character

What a click does is set separately for the GM and for players:

| Option | What it does |
| --- | --- |
| Select and centre the token | Selects the character's token and centres the map on it. Players select only tokens they can see |
| Open on D&D Beyond | Opens the character on D&D Beyond in a new tab |
| Nothing | Clicks do nothing |

The GM can drag characters in the panel to set the order; the **Order** setting then switches to **Manual**.

## Combat {#combat}

The panel and the strip follow Owlbear Rodeo's official **Initiative Tracker** extension. A combat runs while one of the tracker's tokens is active; the tracker has no rounds. The character whose turn it is gets a blue ring and a turn marker. Players do not see the turn, the order or the initiative of a token hidden from them.

With **Order** set to **Initiative order (during combat)**, the panel lists the characters in the tracker's order, highest count first. Characters outside the combat follow by name; without a combat the panel sorts by name.

{% include screenshot.html src="party-panel-combat.png" alt="The party panel during combat, sorted by initiative, with the active character highlighted" %}

Gamelog can also set the tracker's counts from D&D Beyond initiative rolls, see [Initiative]({{ '/features/initiative.html' | relative_url }}).

## On-screen strip {#on-screen-strip}

A strip of portraits with HP and a bar, centred on the top or bottom edge of the map. Down characters show their death saves instead, dead ones **Dead**. A click does the same as in the panel. The strip keeps clear of roll cards on the same edge.

{% include screenshot.html src="party-strip.png" alt="The on-screen party strip over the map" %}

**Show on screen** decides who sees it: **Off**, **GM only** or **Everyone**. Players see what their privacy level allows, see [What players see](#what-players-see).

{: .note }
The strip takes clicks on the map in the rectangle where it sits. Move it if it covers something you need.

### During combat

Four switches decide how the strip follows the Initiative Tracker:

| Switch | What it does | Default |
| --- | --- | --- |
| Order by initiative | The strip follows the tracker's order | On |
| Active combatant first | The strip turns with the combat: whoever's turn it is stands first | Off |
| Show initiative | Each portrait shows its initiative count | On |
| Only during combat | The strip shows only while a token in the tracker is active | Off |

{% include screenshot.html src="party-strip-combat.png" alt="The on-screen strip during combat, ordered by initiative, with initiative counts and the active character highlighted" %}

### Move the strip

Hover the strip and click the move icon. The strip's outline appears; click where it should go. The spot is kept per browser and always inside the map. The GM's **Reset position** under **On-screen strip position** in the Party panel section puts it back on the chosen edge.

## What players see {#what-players-see}

Players get the **Party** button in the Gamelog window, if the GM lets them. Their own character, a linked token they placed, is always shown in full, marked **You** and with a green border.

{% include screenshot.html src="party-panel-players-settings.png" alt="Settings, Characters page, Party panel section, the Players settings" %}

| Setting | Options | Default |
| --- | --- | --- |
| Players may open | **Detailed and Compact**, **Compact only**, or **Nothing** (no button, no strip and no party data) | Detailed and Compact |
| Players see the other characters | Off: players see only their own character. On: the settings below decide what they see of the others | Off |
| Other characters' HP | **Full (numbers)**, **Percentage**, **State** (Healthy / Bloodied / Critical) or **Hidden** (no hit points at all). Down and Dead show at every level except Hidden | State |
| Players also see | What else players see of the other characters, each ticked separately: **Armor class**, **Conditions**, **Exhaustion**, **Death saves**, **Temp HP**, **Inspiration**, **Level and class**, **Player name**. Unticked items never reach players. Death saves show only while a character is down; without them a down character shows just Down | Armor class and Conditions |
| Default view for players | Detailed or Compact, until the player picks one | Compact |

With **Players see the other characters** off, a player sees only their own character, with the note "The GM shares only your own character." With it on and HP set to **Hidden**, the others are listed with their name, portrait and the items ticked under **Players also see**, but without hit points.

{% include screenshot.html src="party-panel-player.png" alt="The party panel as a player, other characters' HP shown as a state" %}

Players see the party only while a GM relays D&D Beyond for the room. Without one, the panel says "Waiting for the GM" and shows the last known values.

## Settings {#settings}

In **Settings → Characters → Party panel** (GM only). They apply to the whole room.

| Setting | What it does | Default |
| --- | --- | --- |
| Party panel | Adds the Party button | On |
| Members | **The campaign's characters** or **Characters linked in this scene** | The campaign's characters |
| Shown in the panel | Untick a character to leave it out for everyone | All |
| Order | **By name**, **Lowest HP first**, **Initiative order (during combat)** or **Manual (drag in the panel)** | By name |
| Low HP at | 10, 25, 33 or 50% of the max HP | 25% |
| Columns | Level and class, player, temp HP, AC, conditions, exhaustion, inspiration | All |
| Click on a character | For the GM and for players, see [Click on a character](#click-on-a-character) | Select and centre the token |
| Show on screen | **Off**, **GM only** or **Everyone** | Off |
| Position | **Top centre** or **Bottom centre** of the map | Top centre |
| During combat | See [During combat](#during-combat) | |

### In this browser

These apply only to the GM's own browser; players move the panel and the strip with their move buttons, and the spot is kept in their browser.

| Setting | What it does | Default |
| --- | --- | --- |
| Party panel corner | Where the panel opens: **Top, away from the roll cards**, or a corner | Top, away from the roll cards |
| Party panel offset from the side | Pixels between the panel and the side of the map | 0 |
| Party panel offset from the top or bottom | Pixels between the panel and the top or bottom edge | 0 |
| Close when clicking outside | On: a click outside the panel closes it. Off: it stays open until you close it | Off |
| On-screen strip position | **Reset position** puts the strip back on the edge chosen above | |

{% include screenshot.html src="party-panel-browser-settings.png" alt="Settings, Characters page, Party panel section, the In this browser settings" %}

## Sync state

The panel's footer shows whether the values are live:

- **Synced with D&D Beyond**: values update as they change.
- **Reconnecting to D&D Beyond…**: a banner says how long ago the last update was; the relaying GM can click **Refresh**.
- **Not connected to D&D Beyond**: the panel shows the last known values, dimmed.

While the party loads, the GM sees "Loading party… 3 of 5".

The GM's footer has a **Session stats** button: it opens **Settings → Statistics** on the **Sessions** tab, with the current session. See [Statistics]({{ '/features/statistics.html' | relative_url }}).
