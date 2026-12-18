---
name: gamespeak
description: Translate a vague game request ("make it more fun", "improve the lighting", "the boss is boring") into a confirmed, buildable game-development brief. Looks at the current game first, shows reference frames from known games, interviews the person in plain words, then writes the brief with exact terms and checks anyone can see pass or fail. Use before changing a game's feel, look, light, sound, difficulty, camera, controls or UI, in any engine, or when the person says it looks bad, feels weak, is too hard, is boring, needs more juice, or should be "like this game but ours".
license: MIT
metadata:
  version: "1.0.0"
  tags: "game-dev, design, brief, interview, references, game-feel, art-direction"
  author: Ship Shit Games
---

# Gamespeak

The person knows what they want to feel. They may not know the word for it. Your job is to
find the exact meaning, get it confirmed, and write it so a builder cannot misread it.

A precise term gives control ("rim light" beats "better lighting"), but only if it names what
the person meant. So confirm the **meaning** with pictures before you use the **term**.

## Contract

Inputs:
- A request in any words, plus the game it is about

Outputs:
- One confirmed brief per problem (template below)

Creates/Modifies:
- Nothing in the game. Temporary reference images outside the repo

External Side Effects:
- Reads public store pages for reference frames. Files a GitHub issue only when asked

Confirmation Required:
- The person confirms the restated brief before any build starts

Delegates To:
- The matching genre or asset skill, with the brief as its input

## 1. Look before asking

Collect these yourself. Never ask the person for something you can check.

- **Latest code.** Fetch, then read the default branch. A local checkout may be days old.
- **A frame of real gameplay**, from a build or simulator. Open it and check it is gameplay:
  key art and loading screens look better than the game and lead to the wrong brief.
- **What the moment does today.** Trace the event in code and list its picture, motion, sound
  and haptic. A missing channel is often the whole problem.
- **What is already decided.** Art direction, earlier briefs, open issues and branches. If
  another session is working on the same part, send the brief there.

Say which of these you could not check. A screenshot shows look, not feel: motion, timing and
sound need a running build.

## 2. Find the problem behind the words

Match the request to a row in [reference/vocabulary.md](./reference/vocabulary.md). One
request often hides several problems ("make it more fun" may be weak impact, no choices or no
threat). Pick the ones the evidence supports, at most three per round, most visible first.

When the request names a solution ("add more enemies"), find the feeling it is meant to
produce. The solution may be right; confirm the feeling anyway.

## 3. Show, then ask

Put the game's current frame next to two or three real frames from known games that answer the
question **differently**. How to fetch them: [reference/references.md](./reference/references.md).

- Label each in plain words for the one thing to look at: "thick outlines, flat colour".
- Open every image before showing it. Never describe a game's frame from memory.
- If you cannot show images, name the game and the exact moment, and say no image was shown.

Then ask with the question tool if there is one, otherwise as a short numbered list:

- One to three questions per round, two to four options each, your recommendation first.
- Every option says what the player will **see or feel**, and what it costs.
- No technical terms unless explained in the same line.
- Each question makes sense alone, without the chat above it.
- Ask only what changes the build. Choose the rest yourself and list it as an assumption.

Repeat while an answer opens a new decision. Stop when two builders reading the brief would
make the same thing. If the person says "you choose", choose and record it.

**Check answers against each other** and against step 1. Say so when they collide: a huge crowd
and big readable characters compete for the same small screen. Ask which wins.

## 4. Write the brief

```md
# <Game>: <moment or problem>

**Player feels:** <plain words the person used or confirmed>
**Like:** <game + the specific thing borrowed>. **Not:** <what to avoid>
**Today:** <what the code and frame show, with file or capture>

## Build
- <exact change, in engine terms, with starting numbers>

## Right when
- [ ] <check a person can see, hear or count in a capture or on the device>

## Keep
- <rules, art direction, performance and accessibility that must not change>

## Assumptions
- <what you chose without asking>
```

Rules for the brief:

- **Numbers are starting points.** Mark them "start at" and name who tunes them, on the device.
- **Every check can fail.** "Feels great" cannot. "With sound off, a tester can tell a kill
  from a hit" can. Turn the checks that code can measure into tests.
- **Borrow the principle, not the asset.** Never copy another game's art, sound, text or levels.
- **Scale effects.** Small for common events, large for rare ones. If everything explodes,
  nothing does.
- **Phone limits are part of the brief:** thumbs cover the lower corners, sound may be off,
  Reduce Motion must work, frame rate must hold on the oldest supported device.

## 5. Confirm, then hand over

Read it back in two or three plain sentences: "When a bus fills, it bounces, honks and throws
coins. Chains get louder. Right?" Show the checks too. Build only after a yes.

Hand the full brief to the builder, not a summary. Split it when parts need different skills
(art, code, sound). When the work returns, capture the same moment, put it beside the old frame
and go through **Right when** line by line. A failed line goes back with the capture.

When the person corrects a result, add the correction as a new check in the brief. The same
correction should never be needed twice.

## Teach the sentence

When a request is hard to read, offer this once and fill it in for them:

> In **[game]**, when **[moment]**, I want to feel **[feeling]**, like **[game I know]**.
> It's right when I can see **[result]**.

## Example

Request: "Make the shooter more fun."

- **Looked:** the floor texture is as busy as the enemies; the HUD shares the world's orange.
- **Asked:** which look (three frames), and how a fight should feel.
- **Answered:** flat ink, like *Void Bastards*. Overwhelmed, then unstoppable, like *Vampire
  Survivors*.
- **Collision found:** that feeling needs many simple enemies on screen, so detail per enemy
  must drop and outlines must carry the read.

```md
# Arena shooter: the crowd turns

**Player feels:** overwhelmed at first, then unstoppable
**Like:** Vampire Survivors (late-run power), Void Bastards (flat ink). **Not:** realistic grime
**Today:** few enemies, weapon effect stays the same size all run

## Build
- Cel shading: two or three value bands, ink outline, no surface noise on walls or floor
- One accent colour reserved for enemies; the HUD moves off that hue
- Spawn curve: start at 5 on screen in minute 1, 40 by minute 5. Tune on device
- Each upgrade changes the attack's shape or reach, not only its damage

## Right when
- [ ] In a greyscale capture, every enemy within 10 m can be picked out from the floor
- [ ] Minute 1 and minute 5 frames look like different power levels without reading the HUD
- [ ] A tester names the upgrade they just took from the weapon effect alone
- [ ] Frame rate holds its target on the oldest supported phone at peak crowd

## Keep
- Auto-fire and the two-thumb controls

## Assumptions
- Spawn numbers are a first guess
```
