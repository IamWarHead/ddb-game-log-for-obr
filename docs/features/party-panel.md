---
title: Party panel
parent: Features
nav_order: 6
---

# Party panel

**Tier:** PRO. Players need no membership: the relaying GM's membership applies to the whole room.

The party panel shows the whole party at a glance: hit points, temporary hit points, armor class, conditions, death saves, exhaustion and inspiration, live from D&D Beyond. An optional **on-screen strip** shows the party's portraits and HP over the map, without a window, and follows the official **Initiative Tracker**. The GM can also ask the party for a roll and follow the results on a card, see [Group rolls](#group-rolls).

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
| Dice | GM only: [asks the party for a roll](#group-rolls) |
| Player view | GM only: shows the panel as a player without a character of their own sees it |
| ⚙ | GM only: opens the Party panel settings |
| Move | Shows the panel's outline; click where it should go. The spot is kept per browser |
| Screen | Hides the [on-screen strip](#on-screen-strip) in this browser, or shows it again. Shown while the strip is on for you and you may hide it |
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

### Hit point changes and who is online

When a character takes damage the portrait's row, card or tile flashes red; when it heals, green. The GM picks which changes flash with **HP flash**: **Damage and healing**, **Damage only**, **Healing only** or **Off**. Nothing flashes when your operating system asks for reduced motion.

A dot on the portrait shows whether the character's player is in the room: green when they are, grey when not. Hover it for the player's name.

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

### What each tile shows

Every tile has the portrait, the hit points and the HP bar. **Also on each tile** adds more, each ticked separately:

| Item | What it shows |
| --- | --- |
| Armor class | The AC with a shield icon |
| Condition icons | Up to two condition icons and "+N" for the rest; hover them for the full list |
| Character name | The name on a small line above the hit points |

All are off by default. Players see them only on their own character, and on the others as far as **Players also see** shares them. Armor class and condition icons make the tiles wider, so fewer fit in a row.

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

### Hide the strip

Hover the strip and click its **hide** icon (the crossed-out eye) to hide it in this browser. Show it again with the screen button in the party panel's header.

The GM can always hide the strip. Players can while **Players may hide it** is on (the default); when the GM switches it off, a strip a player hid comes back.

## What players see {#what-players-see}

Players get the **Party** button in the Gamelog window, if the GM lets them. Their own character, the one they [claimed]({{ '/features/character-linking.html#claims' | relative_url }}) or else a linked token they placed, is always shown in full, marked **You** and with a green border.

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

## Group rolls {#group-rolls}

The GM can ask the party for one roll, for example a **Dexterity save, DC 15**, and follow on a single card who passed, who failed and who still has to roll. The card only records rolls: it never changes hit points or conditions. The relaying GM's browser keeps the request; other GMs work on the same card.

### Ask for a roll

Click the **dice** button in the panel's header (GM only). The form asks for:

| Field | What it does |
| --- | --- |
| Roll | A saving throw, ability check or skill, or **Initiative** |
| DC | Optional, 1 to 40. Without a DC the card lists totals only, with no pass or fail |
| Result | **Each on their own**: every character passes or fails against the DC. **Group check**: the party succeeds if at least half of the characters do, as in the Player's Handbook |
| Characters | Who is asked. Everyone in the panel is ticked at first |

Click **Ask**. Only one request is open at a time: asking for a new one closes the open one and counts it in the statistics.

{% include screenshot.html src="party-request-form.png" alt="The Ask for a group roll form in the party panel" %}

Other Owlbear extensions that support it, for example a monster's save DC in 5e Tools, can ask too: the panel opens with the request for the characters the monster targets, or for the whole party. Switch on **Settings → Integrations → Other Owlbear extensions** for that, see [Other Owlbear extensions]({{ '/integrations.html#other-owlbear-extensions' | relative_url }}).

### The card

The card sits above the list of characters. Each character shows one of **Not rolled yet**, **Rolled** (no DC), **Passed** or **Failed**, with the total and the d20. The summary reads for example "3 passed · 1 failed · 1 pending", and a group check adds **Group succeeds** or **Group fails**. A request that closes by itself shows **Closes in** with the time left, see [Settings](#settings).

{% include screenshot.html src="party-request-card.png" alt="An open group roll card with passed, failed and pending characters" %}

D&D Beyond rolls attach to the card by themselves when they are the same character, the same roll, and made after the request was asked. With advantage or disadvantage the kept die counts. Rolls from other dice extensions do not attach: type them in.

| Situation | What to do |
| --- | --- |
| A player rolls again (a reroll, Lucky, Portent) | The card shows **New roll** next to the first one. **Use the new roll** or **Keep the first roll** |
| A player uses physical dice or another dice extension | Type the **Total** (and the natural d20 if you want it) on the character's row and click **Set the typed result** |
| A roll could not be identified, for example a custom action | It is listed under **Other rolls**. Click **Count this roll** to use it for that character |
| You want to overrule a result | Mark the character **Count as passed** or **Count as failed**; the row shows a **GM** badge. **Clear** puts it back to not rolled |

{% include screenshot.html src="party-request-manual.png" alt="A character's row with a typed result, a replacement roll offered and the Other rolls list" %}

The buttons at the bottom of the card:

- **Close** ends the request and counts it in the statistics. A closed card stays on screen until you click **Dismiss**.
- **Discard** drops the request. Click it twice once results are in: the results so far are not counted in the statistics.

### What players see {#group-rolls-players}

Players never see the DC, the card or anyone's total. Two settings let them know what is asked:

- **Players see open requests**: the party panel of a player says what is asked of their own characters, with **rolled** or **to roll** for each.
- **Pop up requests for players**: a window opens when a request asks for one of their characters, or for one no player owns, so every player is asked then. It names the roll and tells them to roll it on D&D Beyond; the result comes in by itself. Click **OK** to close it. It closes by itself once they have all rolled or the request closed. A player owns a character when they claimed it or, without a claim, placed one of its tokens. Other characters are named only when players see them in the panel, otherwise they are only counted. Players who may not open the panel get no pop-up.

{% include screenshot.html src="party-request-popup.png" alt="The roll request window a player gets" %}

### Statistics and the recap

Closed requests count as pass rates per roll in the **Group checks and saves** section of **Statistics → Checks & saves**, and are summed per roll on the session recap card, see [Statistics]({{ '/features/statistics.html' | relative_url }}). Players do not see them.

## Settings {#settings}

In **Settings → Characters → Party panel** (GM only). They apply to the whole room.

| Setting | What it does | Default |
| --- | --- | --- |
| Party panel | Adds the Party button | On |
| Members | **The campaign's characters** or **Characters linked in this scene** | The campaign's characters |
| Shown in the panel | Untick a character to leave it out for everyone | All |
| Order | **By name**, **Lowest HP first**, **Initiative order (during combat)** or **Manual (drag in the panel)** | By name |
| Low HP at | 10, 25, 33 or 50% of the max HP | 25% |
| HP flash | **Damage and healing**, **Damage only**, **Healing only** or **Off**, see [Hit point changes](#hit-point-changes-and-who-is-online) | Damage and healing |
| Columns | Level and class, player, temp HP, AC, conditions, exhaustion, inspiration | All |
| Click on a character | For the GM and for players, see [Click on a character](#click-on-a-character) | Select and centre the token |
| Show on screen | **Off**, **GM only** or **Everyone** | Off |
| Position | **Top centre** or **Bottom centre** of the map | Top centre |
| Also on each tile | Armor class, condition icons, character name, see [What each tile shows](#what-each-tile-shows) | None |
| Players may hide it | Players can hide the strip in their browser, see [Hide the strip](#hide-the-strip) | On |
| During combat | See [During combat](#during-combat) | |
| Close requests after | A group roll closes by itself after 1, 2, 5, 10, 15, 30 or 60 minutes, or **Never (close by hand)**, and goes into the statistics, see [Group rolls](#group-rolls) | Never |
| Players see open requests | Players see which roll is asked of their own characters and whether it is in, see [What players see](#group-rolls-players) | Off |
| Pop up requests for players | Players get a window when a request asks for one of their characters, see [What players see](#group-rolls-players) | Off |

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
