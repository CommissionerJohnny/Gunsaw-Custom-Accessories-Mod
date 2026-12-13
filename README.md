**1.1.0 IS NOT COMPATIBLE WITH MULTIPLAYER 0.5.4!! 1.2.0 WILL BRING COMPATIBILITY AND MULTIPLE UPGRADES!**

# CustomAccessories — Gunsaw Mod  (R1.1.0)

Designer: Johnny · Code: Claude (Sonnet 5.5) & ChatGPT (Codex - Luna 6)

A standalone accessories/equipment mod for **Gunsaw** (by Orsoniks).
Compatible with BepInEx 5.x (Unity IL2CPP or Mono).

---

## Release notes — R1.1.0

- Added NPC starting outfits in the level editor, saved with the level and applied to NPCs in multiplayer.
- Added `NPCWearChance` to item metadata. It multiplies `DropWeight` for NPC outfit rolls; for example, `NPCWearChance: 4` gives an item four times the NPC weight it would have at the default value of 1.
- Added item camouflage behavior and per-item durability with optional damaged art.
- Respawns now follow solo brutal mode or the multiplayer host's **Drop accessories on death** setting; when drops are disabled, worn accessories carry across the respawn.
- Multiplayer setting updates now re-evaluate a dropped outfit immediately; turning drops off allows the selected starting outfit again on the next body spawn.
- Quick restart, returning to the menu, and starting a level again now reset the dropped-outfit state; only a death-triggered respawn carries it forward.
- Repeated multiplayer setting packets no longer refill accessories a player deliberately dropped. The host's `0` broadcasts a fresh-level restart so clients regain their picks; a client's `0` respawns only that client and keeps the death-drop rule in effect.
- Added the host-only **RESPAWN OUTFIT** lobby rule. When enabled, each player gets their selected multiplayer starting outfit once after a death respawn, including a client's `0` self-respawn; manual drops and later retries do not regrant it.

The BepInEx plugin manifest uses numeric version `1.1.0`; the CustomAccessories startup log identifies the release as `R1.1.0`.

---

## Features

| Feature | Detail |
|---|---|
| 5 equipment slots | Head · Torso · Back · Legs · Tail, all always visible |
| Drop from crates | Configurable 25 % chance per broken crate |
| Drop from enemies | 15 % of NPCs spawn wearing an accessory; it drops on death |
| Armor values | Each item can absorb a flat amount of incoming damage |
| Vanilla hat integration | The seasonal Santa Hat (December) and Jack-O-Lantern (October) are real head-slot items: worn, droppable, swappable, dropped on death and synced in multiplayer |
| Modular packs | Drop a folder of `.txt` + `.png` files into the plugins folder — no recompile needed |

---

## Slot System

```
[ Head ]  [ Torso ]  [ Back ]  [ Legs ]  [ Tail ]
   Hat      Shirt     Backpack   Pants     Satchel / tail items
```

Every category has its own fixed slot and every slot is always shown in the clothing HUD (the same order top to bottom).
Equipping into an occupied slot drops the item that was there. The drop key drops worn
items one at a time in HUD order: Head, Torso, Back, Legs, Tail.

---

## NPC outfits in the level editor (R1.1.0)

Select an NPC (an enemy, or a custom character placed from the custom characters mod) in the level editor and an **NPC OUTFIT** button appears inside the properties
window, below Team, as an **Outfit** label and compact **Set** button. It opens a menu with one tab per slot (Hat, Shirt, Back, Pants, Tail) and every item that fits it. What the author picks is what that NPC wears every time the level
starts: instead of the random roll, instead of the game's hat, and **whatever the items' `Seasonal...` / `NotStartOutfit` lines say** (a winter level can dress its NPCs in
coats without anybody typing a command). Slots left on "(nothing)" stay bare; clearing every slot gives the NPC back to the game.
The outfit is stored in a versioned CustomAccessories field in the level JSON, alongside the game's fixed `LevelPart` fields. It does not overwrite `size`, `force`, `id`, `activId`, or `team`.
Earlier releases stored outfits in `size` (and a short-lived build used `id` / `activId`); those presets are still read and are migrated when saved in the editor. Each slot is the item's name
hashed into 127 buckets plus a place number for clashes, so it means the same on every machine that has the item (an item that would be the fifth in a bucket is greyed out in the
menu). A player who lacks an item of the outfit simply sees that slot bare. In multiplayer the host dresses its NPCs and everybody sees the outfit through the usual NPC sync.

## Crates and pallets

Accessories only come out of crates: objects that use the game's crate script with the crate break type (the ones that can drop a weapon). Pallets, barrels and anything else
that breaks do not drop accessories. Each kind of object that breaks is noted once in the verbose log (`DebugLogging = true`) with what was decided, so a wrong decision shows.

## Camouflage (R1.1.0)

Characters with camouflage (the vanilla Voyager and any custom character with the camouflage trait) turn their body see-through and enemies get suspicious of them
more slowly. Clothing is not part of that effect, so a camouflaged character that wears something is not hidden, whatever its body does: while any worn item is
not camouflage-friendly, enemies notice the character as if it were not camouflaged (the body still looks see-through). Each item says for itself, in its `item.txt`:

    Camo: True        this item does not give a camouflaged wearer away
    Camo: False       it does (the default when the line is missing)

The size of an item plays no part. Config: `[Camouflage] AccessoriesBreakCamouflage` (default on; off = camouflage always works).

## Item health and damaged pictures (R1.1.0)

Every worn item has its own health (`Health: 40` in the item's txt, default `[Durability] DefaultItemHealth`). Each hit the wearer takes wears down one of the worn items
(shirt and backpack most often, hat and tail piece least). Once an item is at or below `[Durability] DamagedBelow` (0.5) of its health it shows its **damaged picture**:
the `<Character>_dmg.png` sheet of a sheet item, or `<picture>_dmg.png` next to a single-picture item (a `HatStyle` hat's damaged picture is fitted like its main one). It does not
depend on the wearer's own health, and an item that is taken off and put on again starts like new. In multiplayer every machine counts its own player's hits (and the host its
NPCs'), and tells the others which items look damaged. `[Durability] ItemsTakeDamage = false` turns it off.

`ArmorValue` is a flat damage reduction for each hit the player takes. (Until now it did nothing: the game takes health off before the mod looked, so the mod always saw a loss
of 0. It works now; `[Armor] ArmorReducesDamage = false` switches it off again.)

## Multiplayer: shared clothing art

With the Multiplayer mod, players who wear clothing that another player does not have installed are still seen wearing it.
When your game meets an outfit item it has no files for, it asks the player who wears it (or, for NPCs, the host) for that item's
art. The sender packs the item as it looks on that character and sends it in small numbered pieces over the multiplayer mod's own
connection; lost pieces are asked for again. It works the way the multiplayer mod's graffiti does, with two differences: the art is
sent lossless (graffiti is reduced to 4 bits per colour), and the images are sent as raw pixels, so no image decoder ever runs on
data from the network.

* Needs CustomAccessories R1.0.0 on **both** ends. Pre-release builds before this ignore the new messages, and then the item just is not shown (as before).
* Players **without CustomAccessories** still see no clothing at all: nothing of this mod runs on their machine.
* Shared art lives in memory only, is never written to disk, is not droppable/pickable/saveable, and is gone when you leave the lobby.
* Covers both kinds of items (one-image-per-item sheets and the older SpriteName/SubPart packs). Dropped items lying on the ground
  are still only shown to players who have that item installed.
* Limits: 512x512 pixels per image, about 400 KB per item and character, 160 shared items, 96 MB of shared textures, 8 requests at a time.
* Config (`[Multiplayer]`): `ShareClothingArt` (send, default on) and `ReceiveClothingArt` (ask for missing art, default on).

---

## Installation

1. Install [BepInEx 5](https://github.com/BepInEx/BepInEx) into your Gunsaw folder.
2. Build this project (`dotnet build`) and copy `CustomAccessories.dll` to:
   ```
   Gunsaw/BepInEx/plugins/CustomAccessories/
   ```
3. Create sub-folders for your item packs (see **Creating Items** below).

---

## Creating Items

Create a sub-folder in `BepInEx/plugins/CustomAccessories/` with any name, then add pairs of `.txt` + `.png` files.

### Minimum .txt example

```
Name: Cowboy Hat
Category: Hat
SpriteName: CowboyHat.png
```

### All supported fields

```
// Required
Name:           <string>          Unique display name across all packs
Category:       Hat|Shirt|Backpack|Pants
SpriteName:     <filename>.png    PNG in the same folder
SpriteOverride_<Character>: <filename>.png   (optional) another picture for one character (Baron, Robot, a custom character ...);
                                  every other character uses SpriteName. One shared picture + overrides only where needed.

// Gameplay
ArmorValue:     0                 Flat damage reduction while equipped
Health:         40                (optional) hits the item takes before it is worn out: below half it shows its _dmg picture
Camo:           false             (optional) true = does not give a camouflaged character away
SeasonalDrop:   false             (optional) jan..dec: drops from crates only in that month of the year, or after its chat command (/jan .. /dec)
SeasonalNPC:    false             (optional) the same for NPCs wearing it when they appear
SeasonalStartOutfit: false        (optional) the same for the starting outfit pickers (the game's holiday hats work like this)
NotStartOutfit: false             (optional) true = never in the starting outfit pickers, unless /hiddenclothes was typed
DropWeight:     1.0               Relative rarity in the drop pool (lower = rarer)
NPCWearChance:  1                 (optional) relative weight for NPC outfits: 2 = twice as likely as an item with 1, 0 = NPCs never wear it (see "NPC wear chance")
DropsFromCrates: true             Whether crates can drop this
DropsFromNpcs:  true              false = NPCs may wear it, but it is not left behind when they die (the player can not take it)
IsBag:          false             true on a Backpack/Tail item = wearing it unlocks a 4th weapon slot

// Visual
SpriteOffsetX:  0.0               Local X offset from attachment point (Unity units)
SpriteOffsetY:  0.0               Local Y offset
SpriteRotation: 0                 Z rotation in degrees
SpriteScale:    1.0               Uniform scale
SortingOrder:   100               Higher = drawn on top of other sprites
FlipWithBody:   true              true = mirrors with the character (default); false = never mirrors

// Borrow a vanilla hat's look (optional, hats only)
HatStyle:       Santa             Santa | Jack-O-Lantern: sits, is sized and lit exactly like that vanilla hat on every character
HatRegion:      3, 0, 14, 12      x, y, width, height (pixels from the image's top-left) of the part that lines up with the vanilla hat
```

With `HatStyle` the offset / scale / rotation lines are ignored (the vanilla hat's own placement is used). The picture is one image: the part
marked by `HatRegion` (default: the whole image) is scaled to the vanilla hat's size, anything outside it (a pompom hanging out) goes along.
The vanilla Santa hat is 14x12 pixels; a finer drawing is fine. Items can also be grouped in a sub-folder of the pack (`PACK/GROUP/*.txt` + `*.png`).
The Santa Hat Pack is made this way.

### Sorting order guide

| Value | Layer |
|---|---|
| 90 | Behind torso (backpacks, hidden back items) |
| 95 – 98 | Behind arm sprites (shirts, vests) |
| 100 | Default accessories |
| 105 – 115 | On top of everything (hats, helmets) |

---

## One image per item (sprite-sheet items)

The easy way to make clothing: one folder per item and **one PNG per character**.

    plugins/CustomAccessories/<PACK>/<ITEM>/item.txt
    plugins/CustomAccessories/<PACK>/<ITEM>/<CHARACTER>.png          e.g. ExpieNAlbino.png, Baron.png, GreatOrange.png
    plugins/CustomAccessories/<PACK>/<ITEM>/<CHARACTER>_glow.png     (optional) glowing pixels
    plugins/CustomAccessories/<PACK>/<ITEM>/Icon.png                  (optional) the item's own picture for the inventory panel and the ground (about 16x16)
    plugins/CustomAccessories/<PACK>/<ITEM>/<CHARACTER>_dmg.png      (optional) look when the wearer is badly hurt

`<CHARACTER>` is the body type name (`ExpieNAlbino` for Experiment and Albino, which share one sheet (`Experiment.png` also works), `Baron`, `Chik`, `Chompy`, `Crystal`, `Dune`, `Icke`,
`Leapy`, `Milky`, `Orange`, `Robot`, `Roza`, `Shelly`, `Velvet`, `Voyager`) or a Custom Character folder
(`GreatOrange` or `char_GreatOrange`). A `Default.png` is used for any character without its own sheet.
Old-style packs (`Pack/Item.txt` + `<BodyType>/<Slot>/*.png`) keep working next to these.

**The sheet** is 512x256 and uses the same grid as the Custom Character mod's character sheets
(sheet layout by Grom PE and ColorLo0ps, public domain): every limb has a fixed cell, the drawable area is the cell minus its
2px frame, and the middle of the cell is the limb's pivot. So whatever you draw lines up pixel-for-pixel with the
character's own limb sprite, and it moves, rotates, flips and is torn off together with that limb.
Cells: `Head`, `UpTorso`, `Torso`, `Tail1`-`Tail4`, `ArmF`/`ArmB`, `DownArmF`/`DownArmB`, `HandF`/`HandB`, `LegF`/`LegB`,
`LegLowF`/`LegLowB`, `FootF`/`FootB`, and for the second arm pair of Great Orange: `ArmF2`..`HandB2`
(if you leave an extra-arm cell empty the normal arm is drawn on it too). The magenta/green frames and the blue
"nothing here" colour are guides: those three exact colours are never drawn.

The test pack (`TestPack`) is a set of **starter stencils**: each sheet has a 1px outline of every part of that character at its exact
size and position. Coloured outline = a part this item draws, grey outline = a part it does not draw, solid blue cell = this
character has no such limb (a tail on Baron, say). Paint inside the outlines. `SheetGuide.png` is a labelled picture of the grid.

item.txt:

```
Name: My Vest
Category: Shirt                // Hat | Shirt | Backpack | Pants | Tail
ArmorValue: 3
Health: 40                           // hits it takes; below half of it the damaged picture (<Character>_dmg.png) shows
Camo: false                          // true = does not give a camouflaged character away
SeasonalDrop: false                  // jan..dec / false: crates only in that month (or after /jan .. /dec)
SeasonalNPC: false                   // the same for NPCs
SeasonalStartOutfit: false           // the same for the starting outfit pickers
NotStartOutfit: false                // true: hidden from the pickers until /hiddenclothes
DropWeight: 1.0
NPCWearChance: 1                      // relative weight for NPC outfits (default 1; 2 = twice as likely as 1, 0 = never)
DropsFromCrates: true
DropsFromNpcs: true
IsBag: false
Parts: UpTorso, Torso, ArmF, ArmB    // which cells are drawn (default depends on Category; "All" = everything)
Behind: false                        // draw behind the body (default true for Backpack)
Material: Lit                        // Lit (default, shaded like the character) or Unlit (ignores room lighting)
```

Default parts: Hat = Head; Shirt = UpTorso, Torso, both arms, hands; Backpack = UpTorso, Torso; Pants = Torso, legs, feet; Tail = Tail1-4.
Sprite sheets are drawn with the lit material so clothing darkens in dark rooms like the character does.
For glowing pixels add `<CHARACTER>_glow.png` (same grid): it is drawn on top with the plain unlit material.

---

## Config (`BepInEx/config/jc.customaccessories.cfg`)

```ini
[Controls]
EquipKey = E        # Fallback equip key (game's own PickUp key takes priority)

[Lobby]
OutfitButtonOffsetX = 0     # nudge the lobby OUTFIT button (UI units, + = right) from its normal place
OutfitButtonOffsetY = 0     # (+ = up). Normal place: where the CHARACTER button goes (19 px lower when the QOL mod is installed).

[Drops]
ItemScale = 2                  # size of dropped items in the world (1 = old size)
SantaHatSize = 0.6             # dropped Santa hats, relative to the automatic size that fits the Jack-O-Lantern
VehiclesPassThrough = true     # vehicles (the QOL forklift too) roll past dropped items instead of jamming on them
PropSidesPassThrough = true    # items only collide with the TOP of crates/props (can sit on one, can be slid in front of one); terrain stays solid
ForkliftCanLift = true         # the QOL forklift's fork can lift dropped items (they are named like a pallet, which is what it looks for)

[Spawning]
CrateAccessoryChance = 0.25    # 0–1 probability per broken crate
NpcAccessoryChance   = 0.15    # 0–1 probability per NPC spawn
NpcPickupClothing    = true    # NPCs put on dropped clothing

[Debug]
DebugLogging = false            # Extra per-event console output
```

---

## Vanilla Hat Notes

**Santa Hat** (December) and **Jack-O-Lantern** (October) are the game's seasonal hats. Their sprite
and placement are read from the vanilla hat object at runtime, and the vanilla object is replaced by a
normal worn head-slot item:

- You start every level wearing the hat if **your** "seasonal hats" menu toggle is on (and it's the right month).
  It can be dropped (Left Alt + V), swapped for another hat (the hat you replace drops), and is dropped on a
  brutal-mode death like the rest of your clothes.
- Enemies wear it if the **host's** toggle is on (single player: yours). They drop it when killed and can pick up
  dropped ones. In multiplayer the host's enemy outfits are synced, so a client with the toggle off still sees
  hatted enemies, and a client with it on sees none when the host has it off.
- Seasonal hats are not part of the random crate / NPC outfit pools; they only come from the vanilla mechanism above.
- The unequipped picture (menus, HUD, the item on the ground) is the hat **with its pompom**, like the pack hats: the game draws the pompom
  as a second piece, so CA joins the two pictures once a level has been entered and remembers the result in
  `BepInEx/config/CustomAccessories_icons/` so the menus of later launches show it from the start. (On the very first launch the menus still show
  the plain hat until a level has been entered.) The worn hat is unchanged.
- Dropped Santa hats are drawn smaller than the Jack-O-Lantern (`[Drops] SantaHatSize`, default 0.6), and a dropped item's collision box now
  follows its picture, so the Jack-O-Lantern no longer floats above the ground.

### Santa Drip Pack

The vanilla Santa hat in **orange, yellow, green, blue, purple, pink, grey and white** (not red: that is the vanilla hat), plus a **winter coat, winter pants and
Santa bag** in those colours and in **red** (no red hat), each drawn for all 16 characters (see the pack's own README).
An addon pack (`SantaDripPack.zip`, separate from the DLL): copy the `SantaDripPack` folder into `BepInEx/plugins/CustomAccessories/` like any
other pack. The hats are one shared picture per colour (`SantaDripPack/Santa Hats/SantaHat_<Colour>.png` + `.txt`, `HatStyle: Santa`); the coat, pants and bag are
per-character sheet items (see the pack's own README for when to use which). Everyone in a lobby needs the pack to see them, unless the others run CustomAccessories
too (the art is then shared automatically).
- A hat built with `HatStyle` is sized and placed like the game's own hat. Where the game's hat was never read for a species (it only exists in the holiday season), the
  placement of another species is used, scaled by the ratio of the two head sizes.
- A size / position guard watches every hat (shared picture or sheet): it compares how big the hat is actually drawn (picture size x every scale above it) and where it sits with
  what it was built with. If something changes that, the hat is put back the next frame and the first time it is logged with the numbers (picture, scales, layer, material,
  health, control state, velocity ...), which tells what changed it. With `DebugLogging = true` every ragdoll / half-control change of a body that wears a hat is logged too,
  with the hat's drawn size before and after.
- Delete the folder to remove the items; edit the `.png` / `item.txt` files to change them.

---

## Custom characters (Custom Character mod)

If the Custom Character mod is installed, every `BepInEx/plugins/customchar/char_<Name>/` folder can be
targeted by a clothing pack. Add a sub-folder with the same name to the pack, using the same
`<Slot>/<sprite>.png` layout as the built-in body types:

    plugins/CustomAccessories/MyPack/char_Aqua/Head/Helmet.png      (or just  MyPack/Aqua/Head/Helmet.png)
    plugins/CustomAccessories/MyPack/char_Aqua/Torso/Vest.png

While the player is that character, those sprites are used. Characters no pack has art for keep the
normal fallback (Experiment art, then Standard). Without the Custom Character mod the folders are ignored.

## Extra arms (six-limb rigs such as Great Orange)

A sleeve/glove sub-part defined for an arm limb (`SubPart_ArmF`, `SubPart_DownArmF`, `SubPart_HandF` and the `B` versions)
is automatically copied onto the matching extra arm (`ArmF2`, `DownArmF2`, `HandF2`, ...) if the body has one.
To give the extra arms different art, add explicit `SubPart_HandF2:` / `SubPart_ArmF2:` / `SubPart_DownArmF2:` blocks
(and the `B` versions) in the item .txt; those are used instead of the copy, and can have their own PNG per
body-type folder (e.g. `char_GreatOrange/Torso/Sleeve2.png`).

## NPCs

NPCs wear dropped clothing: a conscious, on-screen NPC standing next to an item (after it has lain there for 1.5 s)
puts it on if the matching slot is free. Disable with `NpcPickupClothing = false`.

## Multiplayer

Works alongside the Gunsaw Multiplayer mod without modifying it. CustomAccessories finds the MP mod's
internals by name at startup (reflection + one Harmony hook) and sends its own small message (packet type 0x70)
over MP's connection.

**Multiplayer mod versions:** updated against the Multiplayer 0.5.2 source and checked against 0.5.3 (no change was needed). Multiplayer 0.5.2 reads the top bit of a packet's type byte as "compressed", so this mod's packet type moved from 200 to 0x70: players need the same CustomAccessories version to see each other's clothing. 0.4.x is no longer a target.

The notes below describe what 0.5.0 changed (still true in 0.5.2): 0.5.0 renamed
`NetworkAvatarRegistry` to `NetworkAvatarManager`, moved `EnsureRespawnWeaponSlots` to `LocalPlayerReplication`, and
replaced the byte-array send/receive calls (`SendPacket(byte[])`, `PacketCodec.TryDecode(byte[])`) with
`TrySendSerialized(...)` and `TryDecode(ArraySegment<byte>)`; each is looked up under both names/signatures.
The log line `[CA] Multiplayer mod found: ...` states which ones were bound. The lobby-menu additions (STARTING OUTFITS
switch, OUTFIT button, armor warning) are only installed when this link binds, so if the link fails they disappear too.

- Worn clothing is synced: every player broadcasts what they wear (state resent every 3 s and on change).
- Players without CustomAccessories ignore the message: they simply don't see clothes. Nothing breaks.
- Items a player wears that you don't have installed are skipped (logged once).
- Armor only works when EVERY other player in the session also has CustomAccessories (each player's armor protects only themselves). If anyone without the mod is in the lobby, clothing is purely cosmetic for everyone, so there are no unfair buffs and nothing to desync.
- If the MP mod is missing or its internals change, the link switches itself off and the log says why (`[CA] Multiplayer ...`).
- Dropped clothing is synced: crate and NPC drops are rolled by the host only and appear for everyone; a player's own drops
  come from that player. Whoever picks an item up removes it for everyone.
- NPC outfits are host-authoritative: the host rolls them and decides which NPC picks up a dropped item, then sends the outfits to joined players (matched through the multiplayer mod's own NPC ids). Players without CustomAccessories simply don't see them.
- The bag-slot weapon is carried like any other weapon by MP's own weapon sync.

### Starting outfits

Four additions to the multiplayer lobby menu:

- **STARTING OUTFITS** (game-rules list, just under ALLOW SWAP) - a switch only the host can change; joined players see the
  host's choice greyed out. Like the multiplayer mod's own rules it is only staged until the host presses CREATE LOBBY /
  UPDATE LOBBY.
- **DROP ACCESSORIES ON DEATH** (game-rules list, right under STARTING OUTFITS) - another host-only, staged switch, sent to
  every player. On = a player who dies drops everything they wear where they died, and has to find it again (the same as the
  game's brutal mode does for clothes); the body that replaces the dead one (respawn / steal) does **not** get its starting outfit
  back while the drop rule remains on unless RESPAWN OUTFIT is on. If the host turns it off, the next body can receive the selected starting outfit again.
  Off (default) = clothes are kept between lives. In a real multiplayer round
  this switch decides (the game's brutal setting no longer matters for clothes); in single player (also while hosting alone) brutal
  mode decides, as before. A lobby whose host has an older version sends no switch, and brutal mode decides there too.
- **RESPAWN OUTFIT** (right under DROP ACCESSORIES ON DEATH) - host-only, staged and sent to every player. On = grant the player's selected multiplayer outfit once when their death respawn body appears, including a client pressing `0` for a self-respawn. Off (default) = the drop rule's existing behavior. It does not refill items players manually drop afterward.
- **OUTFIT** (button in the small group beside CUSTOM LEVEL, exactly where the CHARACTER button goes, and 19 px lower when the QOL mod is installed - without QOL the mod narrows the CUSTOM LEVEL group and makes that small group itself; with multiplayer 0.4.x it is in the PLAYER panel, under the NAME field) - greyed out (dimmed text) until the host has
  applied the switch.
  It slides out a panel on the right, built like the multiplayer mod's own level browser: a search box, a SLOT filter,
  and a scrolling list of every item you have installed (name, slot, armor value and the item's icon). Click an item to
  choose it for its slot, click it again to take it off; CLEAR ALL empties every slot. At most one item per slot (Head,
  Torso, Back, Legs, Tail). Opening it closes the level browser and the other way round, since they use the same spot.
- **Armor warning** (top right of the RELAY SERVER panel; CONNECTION panel in 0.4.x) - hidden unless at least one player in the lobby does not have
  CustomAccessories: "One or more clients aren't using the Custom Accessories mod! Armor stats disabled!". Every player with
  the mod sends a tiny "I have it" ping (packet kind 6) every few seconds, also while only in the lobby menu.

When the feature is on **and you are really playing with somebody** (you joined a host, or another player is spawned in the level
with you), every time your body spawns each slot that is still empty is filled with your pick. A host whose lobby is open but who
walks away from the multiplayer menu and starts a campaign level alone is in a single-player round: the lobby outfit is not given
(the single-player starting outfit applies instead, if it is unlocked). If another player spawns in within the first ~5 seconds the
lobby outfit is given after all. Nothing is
carried between levels. Seasonal items follow one rule, the one the game's own holiday hats follow: they are around in their month, or after the chat command of that month.
Three txt lines say where an item is seasonal, each with a month (`jan` .. `dec`, a month name, or a number; `false` = always):
- `SeasonalDrop`: crates drop it only then.
- `SeasonalNPC`: NPCs wear it only then. While a month is on, **every NPC wears a hat of that month** (a custom hat with `SeasonalNPC` set to it, or the game's own Santa Hat /
  Jack-O-Lantern in December / October) **and one or two other items of that month** (different slots). Seasonal items are not part of the ordinary NPC roll.
- `SeasonalStartOutfit`: the starting outfit pickers (the game's holiday hats too) offer it only then.
"Then" means: that month of the year with the game's own holiday-hat option on, **or** that month's chat command (the command needs no game option). `NotStartOutfit: true` keeps an
item out of the pickers altogether. The chat commands (typed in the multiplayer chat, listed in its Tab autofill):
- **/jan /feb /mar /apr /may /jun /jul /aug /sep /oct /nov /dec** (each one month, typed again to turn off): that month's items and hat act as if it were that month.
  Items tied to other months stay as they were.
- **/holidays** (the old command): all twelve months at once (and all off again).
- **/hiddenclothes**: shows the `NotStartOutfit` items in the pickers.
### NPC wear chance
`NPCWearChance: <weight>` is a **relative weight** (not a percent) that lets a pack author say "this item is more likely on an NPC than that one". `2` is twice as likely as `1`,
`0.5` half as likely, `0` means NPCs never wear it. It **multiplies the item's `DropWeight`** in the NPC draws, and the default is `1`, so items without the line (older packs) behave
exactly as before and compete with the others on equal terms. It comes **after** every other rule: an item that `SeasonalNPC` keeps out of the current month stays out whatever its weight is.
- **Seasonal outfit** (see `SeasonalNPC` above): the NPC wears one or two of the slots that have something. Which slots is drawn by the **total weight of each slot's items** (a slot
  with more or heavier items comes up more often), and then the item inside each slot is drawn by its own weight. So three slots whose items weigh 4, 3 and 2 each are worn in roughly that proportion.
- **Ordinary (non-seasonal) NPC roll**: the one item it picks is drawn by `DropWeight` x `NPCWearChance`.
- Crates, the starting outfit pickers and the editor's NPC outfit button ignore it.

**The hat of the month stays forced.** Every NPC still wears one: the weight only tilts *which* hat it is. A hat weighted `0` is skipped, unless every hat is, so a hat is always picked. Give hats
`NPCWearChance: 1` (the default) to keep the plain random pick. The game's own Santa Hat has no txt and counts as 1.

`DropsFromNpcs` has nothing to do with whether an NPC can wear an item: `false` only means that the item is not left behind when the NPC dies (the player can not take it).

**The commands are deliberately not saved**: they are cheats (they let you start with items the game
only hands out in their own month), so they are off every time the game is launched and have to be typed in again. A saved starting-outfit pick of an item that is not on offer
at launch is forgotten.

**A level author can dress NPCs regardless of all this**: see the NPC OUTFIT button of the level editor below. Remembering it
between launches would feel more polished, but it would also quietly turn the cheat on for good.

Their pictures come from the game's own hat objects, so a holiday hat may show without an
icon in the lobby menu, and is only worn if the game has handed over its picture by the time you spawn. If the multiplayer mod's menu cannot be extended, press **F8** for a plain panel with the same options.
The host's switch travels in CustomAccessories' own packet (kind 5); the multiplayer mod's settings are untouched.

A holiday hat you picked in an earlier session is forgotten at launch (like /holidays itself), so after typing /holidays
nothing is highlighted until you choose a hat again.

### Single-player starting outfit and weapons

In the campaign's level select screen a **STARTING OUTFIT AND WEAPONS** button sits right next to CHARACTER SELECT.

- **Locked until every campaign level has been finished with at least rank A.** While locked the button's text is dimmed and
  hovering it explains why (with how many levels already have rank A or better).
- It slides a panel up from the bottom (and back down when closed): the **left column is the starting outfit** (same items,
  one per slot, as the multiplayer menu) and the **right column lists every weapon in the game**, one per weapon slot
  (SLOT 1 to 3), including the Custom Weapon Framework's weapons (see below). Both have a search box, a SLOT filter, a scrolling list and CLEAR ALL. Click an item to choose it, click it
  again to remove it. CLOSE (or Escape) puts the panel away.
- While the panel is open "Press SPACE to start" is hidden and starting a level is disabled; A / D and Escape typed into the
  search box do not change the level or leave the screen.
- When a level starts, empty clothing slots are filled with your outfit. A chosen weapon **replaces** the character's own start
  weapon in that slot; slots you leave empty keep the game's own start weapon. Levels that deliberately start you unarmed are left
  alone. If you ever lose rank A on a level (progress reset) the menu locks again and nothing is applied.
- The panel's items are created a few per frame in the background (starting when the menu is unlocked), so opening it is only the slide.
  The search box and SLOT filter just hide / show the existing cards. If the list changes (/holidays, a new pack) the cards are made again.
- **Custom Weapon Framework** (optional, found by name): the framework only adds its weapons to the game while a level loads, so
  the menu reads the weapon files of the packs that are enabled in the framework (the same parser, no side effects) and marks them
  `CUSTOM`. When the level starts the chosen weapon is looked up by name in the game's weapon list; if the framework has not added it
  yet, it is handed over as soon as it appears (up to 4 s). The log says `[CA] Single-player weapon list: N game weapons, M custom weapons.`
  Without the framework, or without a `CustomWeapons` folder next to it, the list is just the game's own weapons.
- Holiday hats are hidden here too until you type **/holidays** (it needs a chat box, e.g. the multiplayer mod's, which the QoL
  mod can enable outside of a server). Like in multiplayer it is not saved between launches.
- Inside a real multiplayer round (joined, or another player in the level) this menu is ignored: the lobby's own starting outfits apply
  instead. A host playing alone with an open lobby is still in a single-player round and gets this one.
- It is built here from scratch (not the multiplayer mod's panel) and does not need the multiplayer mod. Fonts and button
  look are copied from the game's own CHARACTER SELECT button (only the text of its label is reused, so nothing in the panel
  inherits the game's click handlers; the game's own button sound is added to our buttons and cards instead). The search boxes show a blinking text cursor while they have focus; the button is as wide as its text plus 15 px each side. If the button cannot be found the log says
  `[CA] Single-player starting outfit menu ...` and the menu is simply skipped.

Twice a second the mod also checks the body the game currently treats as yours: if something you wear is not really on it
(never built, overlays destroyed, or the game re-sorted the limbs after the clothes went on) it is rebuilt, and the log
says why (`[CA] Rebuilding '...' in slot N ...: reason`). A few attempts per item at most.
