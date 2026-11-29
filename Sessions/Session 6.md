---
tags:
  - session
session: 6
date: 2026-11-08
pcs:
  -
---

%% Recap goes here: first-person, in-character, present as it happened (typos and all — this is a player's voice, not prose to be polished). Break out any fight inline with a "### Combat" subheading and turn-by-turn bullets, same as previous sessions.

If a generic word in this session should link somewhere more specific than its own page (e.g. "shrine" meaning [[Shrine of Thandrios]] just for this session, without touching shrine.md itself or any other session), add a local-aliases list to the frontmatter above before running AutoTag:
local-aliases:
  - "shrine -> Shrine of Thandrios"
This only affects this note. It's a flat list (not a mapping) so Obsidian's Properties panel doesn't flag it as a type mismatch. Omit the field entirely when not needed. %%

The invisible NPC [[D'mia Vuurhand|Dmia]] bumps into is a duergar. He and a second duergar look startled and then shut the door and shout for guards to come help. Slippery bitches. I try to force the door open and it doesnt budge. We look round quickly for another way out and find a secret passage open in the office the hobgoblins came from. We go in and pull the lever inside to close the passageway. I light a torch and we start traveling down the tunnel. It seems to be well trodden, theres lots of footprints going each direction. We travel down it for about an hour before we run into some stairs. They lead up to another doorway with a lever. We pull the lever and the door swings open into what looks like a tool shed. We exit the tool shed and are in a well manicured garden with hedges. It appears that we are in the restricted "[[Heart of the Polis|heart of the polis]]"

We close the panel behind us and set some things to fall over if it were to open again. We make our way towards the mansion where the muddy footprints (ostensibly from the hobgoblins) seem to lead. We enter a back door of the mansion as the house appears to be fully asleep and walk into a kitchen. It is eerily quiet, as if no one is in the mansion at all. And the kitchen has no food of any kind in it. We follow the footprints out of the kitchen down a hallway. [[Kentucky Black|Kentucky]] detects a magical presence up ahead. [[D'mia Vuurhand|Dmia]] throws a coin down the hallway and nothing happens so we walk down it. It leads to a courtyard with a statue in the middle. A hallway continues on the other side symmetrically from the one we walked down. Theres also an entry way/foyer with stairs heading up to a balcony and a hallway that goes under the stairs back into the mansion. The hallway under the stairs is where the abjuration magic [[Kentucky Black|Kentucky]] has been detecting are coming from. 

The magic is coming from a magically locked door. THe mages can tell what spell was used to lock it but have no way to open it. I try knocking on the door but nothing happened. We investigate upstairs to try to find some way to open it. The first room we check has nothing in it. The second room has 4 [[Eladrin]] statues in the corners facing the center of the room with mournful expressions. Its a puzzle dealing with basins of liquid and the order of adding things to them, either blood or water based on the poem on the floor in the center

One who weeps at sight of blood
stands next go glad brother
one who weeps mouth too dry from cruel master at his right

we got it wrong and the statues turned into suits of animated armor. we have to fight.

After the combat the unusual stone facade on the wall fades from view and the regular stone of the mansion comes into view with a wooden door in it. We enter and it appears to be a study of some kind, full of books, a desk, and a fireplace with some chairs. [[Crimini]] finds a small signet ring in one of the drawers of the desk. Its an ornate silver ring with an inlaid diamond with a spiral tower engraved into the diamond. It resonates with the same magic as the locked door below us. We take it down to the door and use it to open it. Behind the door we find and elevator and examples of the same plant we saw in the bottom of the crate at the warehouse, and embedded in the bodies of the girralon that attacked us outside the caves at the dig site. We take a short rest and get into the elevator and go down.

## NPCs Encountered

- Two unnamed duergar — spotted [[D'mia Vuurhand|Dmia]] despite her invisibility, shut the door and shouted for the guards
- Hobgoblins — the ones the office had been hiding; their muddy footprints led to the mansion
- Guards of the [[Heart of the Polis|heart of the polis]] — called by the duergar, no direct confrontation yet

## Loot & Rewards

- Signet ring — ornate silver with an inlaid diamond engraved with a spiral tower, found in a desk drawer in the mansion's study; it resonates with the abjuration-locked door and opens it

> [!note]- Hooks for Next Session
> The elevator carried the party down beneath the mansion, where examples of the same plant from the warehouse crate and embedded in the [[Girralon]] bodies are being kept — what is being grown down there, and by whom?
> Whose crest is the spiral tower on the signet ring? It opened this door — possibly others in the [[Heart of the Polis|heart of the polis]].
> Is this mansion the [[Cannoth Estate]] the egg was meant to be delivered to in [[Ivandra]]'s note? If so the party may have just broken into the wrong place at exactly the wrong time.
> The alarm is raised in the restricted district — getting out may be harder than getting in was.
> The [[Eladrin]] basin puzzle is still unsolved — the wrong blood/water order produced animated armor; the poem's true answer may guard something else.
> [[Ganymede]] is still waiting at [[Hazelnuts]] for evidence warranting an official investigation into the shutdown — the plant, the ring, and the warehouse connection may finally be it.

%% AutoTag button: runs .scripts/tag_entities.py --apply against this note, via the "Tag Entities" shell command in .obsidian/plugins/obsidian-shellcommands/data.json (user-owned config, id g5z3njeko3). Asks for confirmation before each run since --apply writes to the note.

The button block below has no colons after its field names, and action refers to the shell command by its command-palette label ("Shell commands: Execute: Tag Entities"), not its raw id — a colon-separated/id-based version looks identical but silently fails to render as a real button. Don't "fix" this without testing.

If editing the shell command itself in Settings → Shell commands: never wrap a {{variable}} in your own quotes. It already backslash-escapes every special character (including / and spaces) in each variable, expecting to be inserted unquoted — quoting on top breaks that, since bash doesn't collapse \/ inside double quotes. %%
```button
name AutoTag
type command
action Shell commands: Execute: Tag Entities
```
^button-autotag
