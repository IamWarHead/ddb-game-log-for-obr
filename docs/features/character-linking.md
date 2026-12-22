---
title: Character linking
parent: Features
nav_order: 3
---

# Character linking

**Tier:** Free for linking by hand and for character claims. PRO for the party import.

Character linking tells Gamelog which token belongs to which D&D Beyond character. Without a link, a roll still shows in the roll list, but it cannot set initiative or update the token.

| What | Tier |
| --- | --- |
| Link tokens by hand: settings table, token menu | Free |
| Automatic link at the first initiative roll | Free |
| Dexterity typed per token | Free |
| Character claims: players pick the character they play | Free |
| Party import: link by name, add missing characters to your library | PRO |
| Dexterity read from D&D Beyond | PRO |

Tokens must be on the **Character** or **Mount** layer and be images. The link is stored on the token itself, so renaming the token does not break it, and it follows the token when you copy the scene.

## Link a token by hand (Free)

You need the **D&D Beyond character id**. It is the number at the end of the character's address on D&D Beyond: for `https://www.dndbeyond.com/characters/12345678` the id is `12345678`.

### From the settings

1. Open the scene with the tokens.
2. Open **Settings → Characters → Character linking**. The table lists every token of the open scene, linked tokens first.
3. In the **D&D Beyond character id** column, type the id or pick one of the suggestions: the campaign's characters, and characters seen in rolls. Clear the field to unlink.

{% include screenshot.html src="character-linking-table.png" alt="Settings, Characters page, the character linking table" %}

The **Character** column shows the linked character's name, or "not linked". The **Dex** column is for the [initiative tiebreaker]({{ '/features/initiative.html' | relative_url }}#dexterity-tiebreaker).

### From the token

Right-click a token and choose **Link to D&D Beyond character**. A window opens where you pick a character, enter an id and press **Link**, or press **Unlink** to remove the link.

{% include screenshot.html src="link-token-menu.png" alt="The token's right-click menu with Link to D&D Beyond character" %}

{% include screenshot.html src="link-dialog.png" alt="The Link token to D&D Beyond window" %}

The menu is for GMs only and works on one token at a time.

## Automatic link at the first initiative roll

A token that is not linked yet is linked when its character rolls initiative for the first time, but only if exactly one token in the scene has the character's name. With two tokens called "Guard" Gamelog never guesses.

A token you unlinked yourself is marked and is never linked by name again.

## Party import (PRO)

**Settings → Characters → Party import** does the linking for you. Run it in the browser of the GM who relays D&D Beyond rolls, with a campaign picked.

{% include screenshot.html src="party-import.png" alt="Settings, Characters page, the Party import section" %}

- **Import party** links every token of the open scene whose name matches exactly one character of the campaign. Tokens you place later are linked by their name too.
- **Add missing characters to the Characters panel** (on by default) also adds every character that has no token to your Owlbear Rodeo asset library as a Character, with the D&D Beyond avatar or a placeholder, so you can place it from the **Characters** panel. Owlbear Rodeo asks for a folder first: confirm with **Upload Images**. Importing again adds the characters again.
- **Show names on imported tokens** (on by default) puts the character name under imported and linked tokens. Off removes it from linked tokens of the open scene and from tokens linked later. Labels you wrote yourself are kept.

{% include screenshot.html src="party-import-assets.png" alt="The Owlbear Rodeo Characters panel with imported characters" %}

{% include screenshot.html src="party-import-assets-quick-bar.png" alt="The imported characters in the Owlbear Rodeo quick bar" %}

The import needs PRO. Without it the section shows an upgrade link.

## Who plays which character {#claims}

**Tier:** Free.

Gamelog knows a character's player only when that player placed one of the character's tokens. On a map where the GM placed every token, nobody owns anything. **Claims** fix that: each player says which character they play, once per room, and it is remembered.

### As a player

Click **Claim character** in the header of the Gamelog window or the party panel, pick your character and click **Claim**. The list is the campaign's characters, without the ones the GM hides in the party panel. Once you have claimed one, the button shows its name; open it again to **Switch** or **Release**. A dot next to the name pulses while the GM still has to approve.

- The first claim of a character nobody plays applies at once.
- Switching, or taking a character another player holds, waits for the GM's answer; the old claim stays until then. You see "Waiting for the GM" and a message when it is answered. **Cancel request** takes it back.
- Releasing applies at once.
- Claims and releases need a GM who relays D&D Beyond rolls. Without one, a request waits in the room and always needs the GM's approval.

### As the GM

Claims are managed in the browser of the GM who relays, under **Settings → Characters → Players and their characters**:

- Each character has a drop-down with the player who plays it: assign, change or clear it yourself, also for characters hidden in the party panel.
- A player's request shows as "wants to switch from … to …", with **Approve** and **Deny**.
- **Approve all claims** applies every claim at once, also switches and takeovers. Off by default.

A player's own claim holds one character; you can give one player several.

A claim replaces the "who placed the token" rule for that character: it decides the **You** marker, the player names and online dots in the [party panel]({{ '/features/party-panel.html#what-players-see' | relative_url }}) and who gets the [roll request pop-up]({{ '/features/party-panel.html#group-rolls-players' | relative_url }}). It also tells the [turn notification]({{ '/features/initiative.html#turn-notifications' | relative_url }}) whose turn it is. When the campaign changes, the old campaign's claims are kept and come back if you switch back.

## Wrong character linked?

See [Troubleshooting]({{ '/troubleshooting.html' | relative_url }}#the-wrong-character-is-linked).
