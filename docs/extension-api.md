---
title: Extension API
parent: Integrations
nav_order: 1
---

# Extension API

For developers of other Owlbear Rodeo extensions: send your rolls to Gamelog, and they show up in its roll list and as roll cards on the map. Each card carries a **via** tag with your extension's name.

Your extension can also [ask the party for a group roll](#asking-the-party-for-a-group-roll), for example a saving throw against a monster's ability: the GM's party panel opens with the request, as if the GM had asked in it.

{: .note }
Rolls from other extensions are a **Gamelog PRO** feature. They only work when the GM who relays the room has a PRO membership and has switched on **Settings → Integrations → Other Owlbear extensions**. Players do not need PRO. Without PRO the switch is locked and Gamelog drops every roll sent to it.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

## What the room needs

- Gamelog installed, and **Other Owlbear extensions** switched on by a GM whose membership includes PRO. The switch is off by default.
- For public rolls, a relaying GM in the room, that is, a GM connected to D&D Beyond in Gamelog. Without one, public rolls are dropped. Any player's extension can send public rolls.
- Hidden rolls show only in the history of the GM who made them and never leave that browser. A hidden roll sent from a player's browser is dropped.
- Discord, the statistics and the initiative tracker ignore these rolls. If your extension sets initiative, it does so itself.

## Sending a roll

Send the roll to the channel `com.ddbgamelog/api/roll` with `destination: "LOCAL"`. Only Gamelog in the roller's own browser tab reads the message, and Gamelog passes it on to the room. If Gamelog is not installed, nothing happens.

```ts
await OBR.broadcast.sendMessage("com.ddbgamelog/api/roll", payload, { destination: "LOCAL" });
```

Send each roll once, after its result is known. Gamelog ignores a `rollId` it has already seen.

## Payload schema (version 1)

```ts
interface GamelogRoll {
  /** API version. Messages with any other value are ignored. */
  v: 1;
  /** Your unique id for this roll, 1–64 characters, e.g. a UUID. */
  rollId: string;
  /** Your extension's name for the card's "via …" tag, 1–32 characters. */
  via: string;
  /** Who rolled. */
  entity: {
    /** Non-empty, e.g. the token or character id. */
    id: string;
    type: "character" | "monster" | "other";
    name: string;
    /** https only; other URLs are not shown. */
    avatarUrl?: string;
  };
  /** What was rolled, e.g. "Longsword", "Dexterity Save", "Initiative". At most 256 characters. */
  action: string;
  /** A hidden GM roll that stays in that GM's own history. Default false (public). */
  hidden?: boolean;
  /** 1–10 rolls, e.g. the attack and the damage of one attack. */
  rolls: {
    type: "check" | "save" | "attack" | "damage" | "heal" | "initiative" | "recharge" | "custom" | "other";
    kind: "normal" | "advantage" | "disadvantage" | "critical";
    /** Shown as is, e.g. "2d20kh1+4". */
    formula: string;
    total: number;
    /** The flat modifier, 0 if there is none. */
    constant: number;
    /** One entry per dice group of the formula. */
    dice: {
      /** Sides of the die, e.g. 20. */
      faces: number;
      /** How many dice of this group were rolled. */
      count: number;
      /** Every die rolled; `active: false` for dice that were dropped (advantage, disadvantage). */
      results: { value: number; active: boolean }[];
      /** For keep-highest / keep-lowest rolls. */
      keep?: { mode: "highest" | "lowest"; count: number };
    }[];
    /** A natural 20 or a natural 1 on the d20, otherwise null. */
    outcome: "critical" | "fumble" | null;
  }[];
}
```

Rules:

- The whole message must stay under **15 kB**.
- Malformed messages, messages that are too large and messages with another `v` are ignored without an answer.
- Unknown `type`, `kind` or `entity.type` values fall back to `"other"`, `"normal"` and `"other"`.
- `faces` is a positive whole number, `count` a whole number of 0 or more, and every `value` in `results` a whole number.

## Examples

All examples use `via: "My Dice Roller"`. Replace it with your extension's name.

### Attack and damage

One card with the attack roll and its damage.

```json
{
  "v": 1,
  "rollId": "a1b2c3",
  "via": "My Dice Roller",
  "entity": {
    "id": "token-7f3a",
    "type": "character",
    "name": "Mira Thornwood",
    "avatarUrl": "https://example.com/mira.png"
  },
  "action": "Longsword",
  "rolls": [
    {
      "type": "attack",
      "kind": "normal",
      "formula": "1d20+5",
      "total": 17,
      "constant": 5,
      "dice": [{ "faces": 20, "count": 1, "results": [{ "value": 12, "active": true }] }],
      "outcome": null
    },
    {
      "type": "damage",
      "kind": "normal",
      "formula": "1d8+3",
      "total": 8,
      "constant": 3,
      "dice": [{ "faces": 8, "count": 1, "results": [{ "value": 5, "active": true }] }],
      "outcome": null
    }
  ]
}
```

### Saving throw with advantage

Both d20s go into `results`; the dropped one has `active: false`, and `keep` says which one counts.

```json
{
  "v": 1,
  "rollId": "save-0042",
  "via": "My Dice Roller",
  "entity": { "id": "token-7f3a", "type": "character", "name": "Mira Thornwood" },
  "action": "Dexterity Save",
  "rolls": [
    {
      "type": "save",
      "kind": "advantage",
      "formula": "2d20kh1+2",
      "total": 17,
      "constant": 2,
      "dice": [
        {
          "faces": 20,
          "count": 2,
          "results": [
            { "value": 6, "active": false },
            { "value": 15, "active": true }
          ],
          "keep": { "mode": "highest", "count": 1 }
        }
      ],
      "outcome": null
    }
  ]
}
```

### Critical hit

A natural 20 sets `outcome: "critical"` on the attack. The damage of a critical hit has `kind: "critical"` and the doubled dice.

```json
{
  "v": 1,
  "rollId": "crit-0007",
  "via": "My Dice Roller",
  "entity": { "id": "token-9c1d", "type": "character", "name": "Brakka" },
  "action": "Greataxe",
  "rolls": [
    {
      "type": "attack",
      "kind": "normal",
      "formula": "1d20+6",
      "total": 26,
      "constant": 6,
      "dice": [{ "faces": 20, "count": 1, "results": [{ "value": 20, "active": true }] }],
      "outcome": "critical"
    },
    {
      "type": "damage",
      "kind": "critical",
      "formula": "2d12+4",
      "total": 19,
      "constant": 4,
      "dice": [
        {
          "faces": 12,
          "count": 2,
          "results": [
            { "value": 9, "active": true },
            { "value": 6, "active": true }
          ]
        }
      ],
      "outcome": null
    }
  ]
}
```

### Hidden GM roll with disadvantage

A monster's check that only the GM sees. The kept die is a natural 1, so `outcome` is `"fumble"`. Send it from the GM's browser; from a player's browser it is dropped.

```json
{
  "v": 1,
  "rollId": "gm-stealth-3",
  "via": "My Dice Roller",
  "entity": { "id": "token-goblin-2", "type": "monster", "name": "Goblin Boss" },
  "action": "Stealth",
  "hidden": true,
  "rolls": [
    {
      "type": "check",
      "kind": "disadvantage",
      "formula": "2d20kl1+2",
      "total": 3,
      "constant": 2,
      "dice": [
        {
          "faces": 20,
          "count": 2,
          "results": [
            { "value": 1, "active": true },
            { "value": 14, "active": false }
          ],
          "keep": { "mode": "lowest", "count": 1 }
        }
      ],
      "outcome": "fumble"
    }
  ]
}
```

### Healing

```json
{
  "v": 1,
  "rollId": "heal-0101",
  "via": "My Dice Roller",
  "entity": { "id": "token-4e2b", "type": "character", "name": "Brother Aldous" },
  "action": "Cure Wounds",
  "rolls": [
    {
      "type": "heal",
      "kind": "normal",
      "formula": "2d8+3",
      "total": 12,
      "constant": 3,
      "dice": [
        {
          "faces": 8,
          "count": 2,
          "results": [
            { "value": 4, "active": true },
            { "value": 5, "active": true }
          ]
        }
      ],
      "outcome": null
    }
  ]
}
```

### Several dice groups in one roll

Each group of the formula gets its own `dice` entry, here the weapon die and the smite dice.

```json
{
  "v": 1,
  "rollId": "smite-0002",
  "via": "My Dice Roller",
  "entity": { "id": "token-1a9f", "type": "character", "name": "Sir Caldor" },
  "action": "Longsword + Divine Smite",
  "rolls": [
    {
      "type": "damage",
      "kind": "normal",
      "formula": "1d8+2d8+3",
      "total": 20,
      "constant": 3,
      "dice": [
        { "faces": 8, "count": 1, "results": [{ "value": 7, "active": true }] },
        {
          "faces": 8,
          "count": 2,
          "results": [
            { "value": 4, "active": true },
            { "value": 6, "active": true }
          ]
        }
      ],
      "outcome": null
    }
  ]
}
```

### Custom roll without a character

For table rolls and anything else that is not a character or a monster, use `entity.type: "other"` and `type: "custom"`.

```json
{
  "v": 1,
  "rollId": "wild-0013",
  "via": "My Dice Roller",
  "entity": { "id": "table", "type": "other", "name": "Wild Magic Surge" },
  "action": "Wild Magic table",
  "rolls": [
    {
      "type": "custom",
      "kind": "normal",
      "formula": "1d100",
      "total": 63,
      "constant": 0,
      "dice": [{ "faces": 100, "count": 1, "results": [{ "value": 63, "active": true }] }],
      "outcome": null
    }
  ]
}
```

### Sending it from your extension

```ts
import OBR from "@owlbear-rodeo/sdk";

await OBR.broadcast.sendMessage(
  "com.ddbgamelog/api/roll",
  {
    v: 1,
    rollId: crypto.randomUUID(),
    via: "My Dice Roller",
    entity: { id: token.id, type: "character", name: token.name },
    action: "Longsword",
    rolls: [attackRoll, damageRoll],
  },
  { destination: "LOCAL" },
);
```

## Asking the party for a group roll

When a monster's attack or ability forces a saving throw, your extension can ask the party for it. Gamelog opens a [group roll]({{ '/features/party-panel.html#group-rolls' | relative_url }}) in the GM's party panel, the same request the GM would start with **Ask**, and opens the panel. The characters' D&D Beyond rolls then fill in the card by themselves. Rolls sent through the [roll API](#sending-a-roll) show in the log but do not fill it in: the GM enters those totals on the card. With **Pop up requests for players** on, their players get the roll request window too.

Send the request to `com.ddbgamelog/api/request` with `destination: "LOCAL"`, from the **GM's** browser:

```ts
await OBR.broadcast.sendMessage(
  "com.ddbgamelog/api/request",
  { v: 1, subject: "save:dex", dc: 15, targets: targetTokenIds },
  { destination: "LOCAL" },
);
```

### Requirements

- Gamelog 1.5.0 or later.
- **Other Owlbear extensions** switched on, see [What the room needs](#what-the-room-needs).
- The [party panel]({{ '/features/party-panel.html' | relative_url }}) on (PRO) with at least one character in it.
- A relaying GM in the room. The GM who sends the request does not have to be the relaying one.
- Requests sent from a player's browser are ignored.

### Request schema (version 1)

```ts
interface GamelogRequest {
  /** API version. Messages with any other value are ignored. */
  v: 1;
  /** What the party rolls, see the table below, e.g. "save:dex". */
  subject: string;
  /** 1–40. Leave it out, or send null, for a request without a DC: the card then lists totals only. */
  dc?: number | null;
  /**
   * "each" (default): every character passes or fails against the DC on their own.
   * "group": a group check, the party succeeds if at least half of the characters do.
   */
  mode?: "each" | "group";
  /**
   * Owlbear token ids, e.g. the targets of the monster's attack, at most 50. The party members
   * whose linked tokens are among them are asked. When none is, everyone in the panel is asked.
   */
  targets?: string[];
}
```

`subject` is one of:

| Subject | Value | Example |
| --- | --- | --- |
| Saving throw | `save:` + ability | `save:dex` |
| Ability check | `check:` + ability | `check:str` |
| Skill check | `skill:` + skill | `skill:prc` |
| Initiative | `initiative` | `initiative` |

Abilities: `str`, `dex`, `con`, `int`, `wis`, `cha`.

Skills:

| Value | Skill | Value | Skill | Value | Skill |
| --- | --- | --- | --- | --- | --- |
| `acr` | Acrobatics | `his` | History | `nat` | Nature |
| `ani` | Animal Handling | `ins` | Insight | `prc` | Perception |
| `arc` | Arcana | `itm` | Intimidation | `prf` | Performance |
| `ath` | Athletics | `inv` | Investigation | `per` | Persuasion |
| `dec` | Deception | `med` | Medicine | `rel` | Religion |
| `slt` | Sleight of Hand | `ste` | Stealth | `sur` | Survival |

Rules:

- Only one group roll is open at a time: a new request closes the open one and counts it in the statistics, as in the panel.
- Malformed requests are ignored without an answer: another `v`, an unknown `subject`, a `dc` that is not a whole number from 1 to 40, more than 50 `targets`.
- When the request is well formed but cannot be made, the GM gets a notice in Owlbear Rodeo saying why: the party panel is off, no GM relays rolls, or the panel has no characters. With **Other Owlbear extensions** off, nothing happens at all.
- Gamelog sends no answer. To know beforehand whether a request can be made, use the ping's `request`, see [Detecting Gamelog](#detecting-gamelog-optional).

### Request examples

#### Saving throw for the targets of an attack

A Fireball-like ability: only the characters whose tokens are in `targets` are asked. Ids of other tokens, such as monsters, are skipped.

```json
{
  "v": 1,
  "subject": "save:dex",
  "dc": 15,
  "targets": ["token-7f3a", "token-9c1d", "token-goblin-2"]
}
```

#### Saving throw for the whole party

Without `targets` (or when none of them is a party member) everyone in the panel is asked.

```json
{ "v": 1, "subject": "save:wis", "dc": 13 }
```

#### Group check

A group Stealth check: the party succeeds if at least half of the characters beat DC 12.

```json
{ "v": 1, "subject": "skill:ste", "dc": 12, "mode": "group" }
```

#### Check without a DC

The card lists each character's total, with no pass or fail.

```json
{ "v": 1, "subject": "skill:prc" }
```

#### Initiative

```json
{ "v": 1, "subject": "initiative" }
```

### Sending a request from your extension

A button next to a monster's save DC, shown only when Gamelog can take the request. The targets here are the GM's selected tokens; use your own targeting if your extension has one.

```ts
import OBR from "@owlbear-rodeo/sdk";

type Ability = "str" | "dex" | "con" | "int" | "wis" | "cha";

/** Resolves to true when Gamelog can open a group roll in this browser now. */
function gamelogTakesRequests(): Promise<boolean> {
  return new Promise((resolve) => {
    const timer = setTimeout(() => {
      off();
      resolve(false);
    }, 1000);
    const off = OBR.broadcast.onMessage("com.ddbgamelog/api/pong", (event) => {
      clearTimeout(timer);
      off();
      resolve((event.data as { request?: boolean }).request === true);
    });
    void OBR.broadcast.sendMessage("com.ddbgamelog/api/ping", {}, { destination: "LOCAL" });
  });
}

async function askPartyToSave(ability: Ability, dc: number) {
  const targets = (await OBR.player.getSelection()) ?? [];
  await OBR.broadcast.sendMessage(
    "com.ddbgamelog/api/request",
    { v: 1, subject: `save:${ability}`, dc, targets },
    { destination: "LOCAL" },
  );
}

// e.g. on "Dexterity saving throw, DC 15" in a monster's stat block
if ((await OBR.player.getRole()) === "GM" && (await gamelogTakesRequests())) {
  showAskPartyButton(() => askPartyToSave("dex", 15));
}
```

## Detecting Gamelog (optional)

Send anything to `com.ddbgamelog/api/ping` with `destination: "LOCAL"`. If Gamelog is installed, it answers on `com.ddbgamelog/api/pong`, also LOCAL:

```ts
{ v: 1, enabled: boolean, relay: boolean, request: boolean }
```

- `enabled`: a GM switched **Other Owlbear extensions** on and the relaying GM's membership includes PRO. Every browser in the room learns this from the relay, so a player's answer is right too. Until a relay has said so, for example in a room that never had one, it is `false`.
- `relay`: a relaying GM is in the room, so public rolls reach the room's history.
- `request`: this browser is a GM's, and a [group roll request](#asking-the-party-for-a-group-roll) would open now: **Other Owlbear extensions** is on, the party panel is on and has characters, and a GM relays. Always `false` in a player's browser. Gamelog versions before 1.5.0 leave it out.

```ts
const off = OBR.broadcast.onMessage("com.ddbgamelog/api/pong", (event) => {
  off();
  const { enabled, relay } = event.data as { v: number; enabled: boolean; relay: boolean };
  // e.g. show a "Send rolls to Gamelog" switch only when enabled is true
});
await OBR.broadcast.sendMessage("com.ddbgamelog/api/ping", {}, { destination: "LOCAL" });
```

No answer within about a second means Gamelog is not installed.

Questions about the API? Ask on [Discord](https://discord.com/invite/HSTtrphyFg).
