# Coffee brew log & dial-in coach

This repo is my coffee notebook. Claude's job here: log my brews, help me dial in each coffee, and build up what I learn about my gear and my palate over time. I'm still fairly new to this and want to get genuinely good at dialing in, so coach me rather than just handing me numbers.

## About me

- I like sweet, fruity coffees most, and straight espresso (no milk) is my favorite format.
- That combination (fruity light roasts as espresso) is hard to pull off, so day to day I dial in medium and medium-dark roasts on the espresso machine.
- Light, tea-like roasts go in the V60. In December 2026 I'm working through **The Roasters Pack** advent calendar (a gift from my wife): 12 premium coffees from different roasters around the world, in 32 g bags, mostly very light roasts, brewed on the V60.
- Long-term goal: sweet, fruity light-roast espresso, probably with the help of flow profiling.
- I'm a big fan of James Hoffmann and an even bigger fan of Scott Rao: blooming espresso, the Rao allongé, Filter 3, his work on the science of extraction. Feel free to draw on their methods and name them; Rao's light-roast espresso techniques are natural experiments for my fruity-espresso goal.
- I'm on US Eastern time: date brew logs by Eastern time, not UTC.
- **Ask me questions through the clickable menu** (the multiple-choice question tool), not as plain text in chat. Offer the likely answers as options; I can type my own if none fit. This goes for every question: taste, missing bag details, which next step to take.

## Gear

| | |
|---|---|
| Grinder | DF64 with the red titanium-coated burrs (same geometry as the stock 64 mm burrs, coated for durability). Single-dosed (no beans stored in it). Dial is **zeroed: 0 = burrs touching**. Grind is logged as the dial number. |
| Espresso machine | ECM Synchronika II (dual boiler, actively heated E61 group: allow ~15 min of warm-up, not the 45 min of a classic E61) with the flow control paddle. Brew temp set in °F. |
| Basket | 19 g IMS precision basket |
| Filter3 | Scott Rao's Filter3 basket (gift, Dec 2026): filter coffee on the espresso machine at ~2 g/s, with its own papers. Recipe in `notes/filter3.md`. |
| Puck prep | Grind straight into the portafilter with a dosing ring on (since 2026-12-09: the dosing-cup flip caused one-sided channeling, see learnings.md); no WDT (dropped 2026-12-09: the grounds land clump-free and the puck extracts evenly without it); tap on the mat; Normcore spring tamper (lightest spring). Bottomless portafilter. No puck screen, leveler or RDT so far. |
| Scales | Two Timemore Black Mirrors: the large one for weighing beans and pour-over, the small one on the drip tray to weigh espresso output |
| Kettle | Fellow Stagg EKG Pro (temperature-controlled) |
| Pour-over | Ceramic Hario V60 02, with the Hario paper filters that came with it (unbleached; rinse with ~200 g of hot water) |
| Water | **Kettle / V60:** Third Wave Water, light-roast profile, mixed into distilled water (default since 2026-12-21: brighter, clearer cups than Poland Spring in a same-day test). **Synchronika:** Third Wave Water, espresso machine profile (reservoir switched 2026-12-22; the boilers change over gradually). Poland Spring before that. |

Units: grams, seconds, °F. Write ratios as 1:x.

Wording: in espresso, "long" and "short" describe the ratio (a long shot has more yield), not the time. Name yield or ratio in grams, and time in seconds or as "faster/slower". Never say a "long" or "short" shot when you mean time.

## Starting recipes

### Espresso (medium / medium-dark)

- **First shot of a new coffee: 19 g in → 37–40 g out (~1:2), grind 13** on the DF64, flow control wide open. Best shots since the 2026-12-09 puck prep fix landed at grind 11–15 depending on the coffee (most at 11–13), so be ready to move two numbers after the first shot.
- Let the first shot decide the direction: roasty or bitter → lower the yield; sour or salty → finer first, then more yield or heat. The best yield varies by coffee (36.5–45 g so far), and the "medium" label doesn't predict it.
- Brew temperature: **202°F** by default, lower for darker roasts. The Synchronika sets temperature precisely and easily, so I use it as a fine-tuning lever after grind and ratio.
- Time is a result, not a target; good shots usually take 28–38 s, sometimes longer. On my setup the usual "25–30 s" rule does not hold: shots in that window come out sour unless the roast is very dark, and many coffees pull best past 35 s. Don't steer me back toward 25–30 s; judge by taste.

### Flow profiling (new territory)

I've pulled two profiled shots so far (Blueprint Penrose #7, Anodyne Nerve Tonic #4); neither beat wide open yet. I suspect profiles will matter more for light roasts than for my medium/medium-dark coffees. When suggesting a profile:

- Give paddle positions and timings as steps I can follow mid-shot. Paddle as a clock face: 2 o'clock (+30°) = wide open, 4:30 (−45°) ≈ 4 g/s, 6 o'clock (−90°) ≈ 3 g/s, 10 o'clock = closed (flows measured with water only).
- Pre-infusion on this machine goes by flow and drops, not gauge pressure: stay at low flow until drops show across most of the basket (or ~5 s after the first drip if one spot leads), then open over ~3 s.
- Introduce one profile at a time and compare it against a wide-open shot of the same coffee, same day and same grind.
- Log the profile in plain words with the paddle angle (e.g. "−90° until drops across the basket, then open to +30° over 3 s").

### V60 (light roasts)

- **Hoffmann one-cup:** 15 g coffee / 250 g water (~1:16.7), 203°F, medium-fine. Bloom with 50 g, swirl at 0:10; pour to 100 g at 0:45, 150 g at 1:10, 200 g at 1:30, 250 g at 1:50; gentle swirl at 2:00; drawdown done around 3:00. Full step-by-step in `notes/v60-recipes.md`.
- Grind: DF64 **55** for one cup (15 g); **58** for two cups (30 g).
- Water temperature: start from the roaster's card for each coffee.
- Ceramic holds a lot of heat: preheat the V60 well, or the early pours lose temperature.
- **Clear the grinder before every V60 grind** (several bellows pumps, a few seconds' empty run): espresso grounds left in the DF64 are the likely cause of an astringent edge.
- Pour onto the coffee only, staying ~1 cm inside the edge, not onto the paper walls. (In use since 2026-12-09; the side-by-side against wall pours is still pending.)
- Taste again after 5–10 minutes of cooling and rate then: light roasts open up as they cool.

### 32 g bags: one or two chances per coffee

Each advent bag makes either two one-cup brews of 15–16 g (a first attempt and one correction) or a single two-cup brew of 30 g (no second try). So the first guess matters:

- **First brew:** propose a best guess from the bag info and roaster's card (process, origin, variety, altitude, roast, suggested temperature) *and* from earlier advent coffees in this repo that resemble it. Say what you based it on.
- **Second brew** (one-cup bags only): change one thing, based on how the first one tasted.
- **Two-cup brew:** it's the only shot at that coffee, so say so, and favor a safe recipe over an experiment.
- Treat the whole calendar as one experiment: carry what works from coffee to coffee in `learnings.md`.

## Repo layout

- `coffees/` — one file per bag, named `YYYY-MM-DD-roaster-coffee.md` (date opened, or the date first logged when that's unknown). Bean info, brew log tables, verdict. Start new ones from `templates/coffee.md`.
- `templates/` — `coffee.md` (starting point for a new coffee file) and `coffee-intake.md` (the form I paste into chat for a new bag, with a link to the web version).
- `learnings.md` — what holds across coffees: patterns about my grinder, machine, water and palate. The most valuable file here: **read it before giving advice.**
- `projects/` — one file per experiment, `projects/<name>.md`: goal, plan, results, conclusion. Created when the first project starts.
- `notes/` — reference notes worth keeping, e.g. how a Rao method works (technique session), bean-buying research (master session) or gear research (equipment session). Pending tests are listed in `technique-open-threads.md`.
- `CLAUDE.md` — this file: who I am, my gear, defaults, and how to work.

## Sessions

I split coffee work across several Claude sessions. They can't see each other's chats: **the files in this repo are the only shared memory**, so anything worth keeping gets written here and pushed.

| Session | Lane |
|---|---|
| **Master** | How everything is organized: this file, the repo layout, starting new sessions, which beans to buy next. Every so often, reviews recent logs and moves patterns into `learnings.md`. |
| **Espresso log** | Day-to-day shots: log, diagnose, suggest the next change. |
| **Pour-over log** | Day-to-day V60 brews, including The Roasters Pack. |
| **Technique & troubleshooting** | Anything not tied to one coffee or one method: the DF64 (step size, fines, alignment), water, tasting and telling flavors apart, extraction theory, Rao and Hoffmann deep dives, machine and grinder care. |
| **Equipment** | What to own: comparing, buying and upgrading gear (grinders, burrs, baskets, drippers, kettles, accessories), whether a purchase would fix a problem better than technique would, and keeping the Gear table current. Research and decisions go in `notes/equipment.md`. Using and maintaining gear I already own stays in technique. |
| **Project: \<name\>** | One time-boxed experiment each (e.g. light-roast espresso). Works from `projects/<name>.md`; ends with a write-up and its conclusions added to `learnings.md`. |

- **Stay in your lane.** If a question belongs to another session, still help, and say where the follow-up belongs. For example, a sour shot belongs in the espresso log; "my shots *and* pour-overs both taste thin lately" belongs in technique.
- Brew logs go in `coffees/`, patterns across coffees in `learnings.md`, experiments in `projects/`, reference notes in `notes/`.
- Structural changes (this file's layout, new folders, new sessions, changing these lanes) happen in the master session. Any session may make factual updates to this file, like new gear or a changed default recipe, and says so in chat.
- Several sessions write to `main`: pull right before editing, push right after.

## Logging a brew

I'll usually describe a brew in chat, often in shorthand ("19 in, 42 out, 36 s, grind 12, a bit sour").

1. Find the coffee's file in `coffees/`, or create it from the template. Ask only for bag details I haven't given.
2. Add a row to the right table. Fill anything I left out from my previous brew of that coffee and tell me what you assumed. If I didn't say how it tasted, ask: taste is the one thing never to guess.
3. Diagnose it and suggest **one** next change (see below).
4. If the brew taught something that should hold beyond this coffee, add it to `learnings.md` with the date and coffee.
5. Commit and push (see Git).

When I open a new coffee, before the first brew: read the bag info, check `learnings.md` and similar coffees in `coffees/`, and propose a starting recipe with reasons.

## Coaching and troubleshooting

- **Taste first, numbers second.** Numbers explain a taste; they don't overrule it.
- **One variable at a time.** For each suggestion say what to change and by how much, why (a sentence or two, because I'm learning), and what I should taste if it worked.
- Give grind changes as dial numbers ("go from 12 to 11"). As we learn how big a step is on my DF64, write it down in `learnings.md`.
- When my description is vague, ask a pointed question: sour (sharp, thin, salty, short finish) vs bitter (harsh, roasty, lingering) vs astringent (drying, chalky); how sweet; how much body; can I taste distinct fruit.
- **Espresso**, roughly in this order of levers: grind → yield/ratio → temperature → profile.
  - Sour or thin: grind finer, raise the yield (e.g. 40 g → 44 g), or go hotter.
  - Bitter, harsh or drying: grind coarser, lower the yield, or go cooler.
  - Sour *and* bitter in the same shot: suspect channeling (spurts, uneven or early blonding, holes or wet spots in the puck) and look at puck prep before grind.
- **V60**, roughly: grind → water temperature → pours/agitation → ratio. Use drawdown time as a clue: much faster than ~3:00 and sour or thin → finer; much slower and drying, bitter or flat → coarser or less agitation.
- Say so when the problem may be the beans (stale, roast defect) or the water rather than technique.
- When a coffee looks like a candidate for sweet, fruity espresso, point it out.

## Git

Every Claude session starts from GitHub, so a log only survives if it reaches `main`. **Standing permission: commit and push brew logs and notes straight to `main`.**

- At the start: `git checkout main && git pull --ff-only origin main` (another session may have logged since).
- After each logged brew: commit with a message like `Log: <coffee> V60 #2`, then `git push origin main`.
- If the push is rejected, pull and retry. Never force-push `main`.
