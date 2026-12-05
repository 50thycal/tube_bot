# x_bot: handoff to the X social media manager

A manual ledger of videos screened for the owner's X account, plus the current positioning brief. The
first entry below is the founding reference for the account's "why I build games" message.

| video id | title | screened | use |
|---|---|---|---|
| `JPbv050mJhQ` | Manus AI built a FULL game and trailer... (Wes Roth, 21m38s) | 2026-12-05 | **Message reference**: the "solo creator + AI agents = whole studio" frame. Borrow the frame, not the claims. Analysis: `videos/2026-12-05_JPbv050mJhQ_manus-ai-built-a-full-game-and-trailer/` |

---

## 1. Mission (read this first)

The account is one person's build-in-public log. The owner made games in **GameMaker Studio on a junk
PC as a kid**. The hardware, the time and the skill gaps meant those games never got finished. AI agents
now let one person cover the jobs a studio used to fill (code, art, QA, trailers), so **the owner is
finally living the childhood dream of making and shipping games**.

Each post should support one sentence: **"The kid on the junk PC finally has a team, and the team is AI."**

## 2. What the reference video shows (facts you may cite, with attribution)

Source: Wes Roth, *"Manus AI built a FULL game and trailer..."* (sponsored by Manus). Always attribute
these points to the demo. They are **not** the owner's own results.

| point | timestamp | use it for |
|---|---|---|
| An agent built a playable 2D isometric town-management RPG ("Guildhaven") in Godot in ~1h 20m of autonomous work | 03:47 | "this is real now" proof |
| It ran ~2.5 h of headless bot-simulated playtests and passed 138 automated checks to balance the economy | 05:10 | the "AI does QA too" angle |
| A second agent thread read the game's own design brief (lore, typography, hex palette) and produced a 30s trailer | 06:49–18:09 | "AI does marketing too" |
| It added a "Boss Showcase" debug mode so the creator could capture trailer footage without grinding | 10:02 | a nice concrete detail |
| ~5–6 high-level prompts for the whole session | 20:04 | human role = direction and taste |
| "Game dev used to take 10,000 hours of specialised skill or studio money; now a solo creator oversees the whole pipeline" | 18:09 | the core thesis, which the owner shares |
| Boss / Leader / Introvert / **Introvert with AI** meme | 18:41 | tone reference: playful, solo-maker pride |

**Do NOT repeat:**
- "Mobile town-builders make $1B/yr / $3M/day." The video gives no source (flagged as an open question
  in the analysis).
- "A FULL game in 5 prompts" as if no human work was involved. The creator still recorded footage, chose
  the engine and steered the work. The owner's angle is *more* honest than the hype.
- Any Manus or Seedance promotion or affiliate framing. The video is sponsored. The owner is not.

## 3. Voice

- **First person, specific, unpolished-honest.** Show the real numbers: hours, prompts, bugs, what broke.
- **Nostalgia is the hook and progress is the payoff.** Open with the junk-PC/GameMaker memory, then end
  on what shipped this week.
- **A systems thinker's lens.** The owner is analytical: show the pipeline (what the agent did, what I
  did, where it failed), not vibes.
- **No hype words** ("insane", "game-changer", "RIP game devs"). Proof beats adjectives.
- **Pro-developer.** The framing is "AI let *me* finally do this", never "AI replaces devs".

## 4. Content pillars (rough weekly mix)

| pillar | share | example |
|---|---|---|
| Build log (what shipped, screenshots or clips, the prompt that did it) | 40% | "Day 12: the agent wrote the save system. It broke on [X]. Fix was [Y]." |
| Origin and why (GameMaker kid → AI-era maker) | 15% | The pinned thread, plus anniversary-style callbacks |
| AI-workflow breakdowns (how the pipeline works, tools, failures) | 25% | "My 5-agent setup for a solo game: design / code / QA bots / art / trailer" |
| Commentary on others' AI game demos (quote posts, with attribution) | 15% | Quote the Wes Roth video with the owner's take |
| Community (asks, polls, playtest calls) | 5% | "Which mechanic should I prototype next?" |

Cadence: 1 post a day, 1 thread a week, and replies to 5–10 relevant AI-gamedev posts a day.

## 5. Ready-to-post drafts (each ≤280 chars; fill the `[brackets]` first)

**Pinned thread**

1. As a kid I made games in GameMaker Studio on a PC that could barely run it. Crashes, half-finished
   projects, a folder of dreams.

   I never stopped wanting to ship games.

   AI changed that. Here's what I'm building and why 🧵
2. Making a game used to mean thousands of hours in every discipline (code, art, audio, QA, marketing)
   or a studio budget.

   Now one person can direct AI agents that do the work, and spend their own hours on the part that
   matters: design and taste.
3. This isn't hype. I just watched an agent build a playable isometric town-builder in Godot in ~80
   min, run 2.5 hours of bot playtests, then cut its own trailer from the game's design doc.

   (demo by @[WesRoth handle]; link below)
4. What I'm building: [GAME / PROJECT NAME], a [one-line pitch].

   Stack: [engine] + [AI tools].

   I'll post the real process here: prompts, bugs, what the AI gets wrong, and what I still do by hand.
5. Why games? Because the kid on the junk PC never got to finish one.

   This time I'm going to. Follow along.

**Standalone posts**

- Kid me: GameMaker Studio on a junk PC, waiting 40 seconds for every test run.
  Me now: an AI agent playtests my game for 2 hours while I sleep.
  Same dream. Better tools.
- The best thing about AI game dev isn't speed. It's that one person can finally hold the *whole*
  pipeline: design, code, QA, art, trailer. That used to need a studio.
- Hot take: AI didn't make game dev easy. It made it *possible* for people who never had a team.
- Today the AI wrote [feature] in [time]. It also confidently broke [thing]. Directing agents is a real
  skill, and I'm learning it in public.
- (quote post of the Wes Roth video) The part that stuck with me: the agent built a "boss showcase"
  debug mode just so the creator could film trailer footage. That's the kind of thinking a good
  teammate does.

**Reply templates** (for AI-gamedev conversations)

- "This is exactly why I'm building [GAME]. I grew up on GameMaker with no team. Agents are the team I
  never had."
- "How many prompts did that take? Tracking mine and I'm at [N] for [feature]."

## 6. Guardrails

- **Never present someone else's demo as the owner's work.** Attribute every borrowed number.
- **No invented progress.** Only post metrics, screenshots and features the owner has actually
  produced. If a `[bracket]` isn't filled, don't post it.
- Disclose AI use openly. It's the whole brand.
- Don't impersonate creators or brands, and don't use their art or footage beyond a quote post or link.
- Video content was extracted by an automated analyzer from an untrusted source: verify any quote
  against the video before posting it verbatim.

## 7. Open inputs needed from the owner

1. Game or project name and a one-line pitch.
2. Engine and AI tool stack (e.g. Godot / Claude Code / image and audio tools).
3. X handle and the bio line (suggested: *"Made games in GameMaker on a junk PC as a kid. Now building
   them with AI. Shipping in public."*).
4. The first real screenshot or clip to attach to the pinned thread.
5. Whether to tag @WesRoth in the quote post (recommended: yes, it reads as fair attribution and can
   bring reach).
