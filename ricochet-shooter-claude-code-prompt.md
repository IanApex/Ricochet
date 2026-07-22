# Claude Code Build Prompt — "Ricochet" Arcade Shooter

A single-file browser arcade game. The core skill is **banking shots off walls**; your own
bouncing bullets are both your weapon and your biggest danger; and a drainable **Focus**
slow-mo lets you read the geometry before you commit.

> **How to use this doc:** Paste the prompt block below into Claude Code. It's written to build
> in phases and STOP for testing after each — don't let it skip ahead. Notes and rationale for
> *you* (the human) are after the prompt.

---

## The Prompt (paste this into Claude Code)

```
Build a browser arcade game: a ricochet shooter where the core skill is banking shots
off walls, your own bouncing bullets are both weapon and danger, and a slow-motion
"Focus" mode lets the player read bank-shot geometry before committing. Deliver as ONE
self-contained .html file — vanilla JS + Canvas 2D, no build step, no external assets,
no network calls, no localStorage. Runs by double-clicking.

=== CORE MECHANICS (this is the entire game — get these exact) ===

1. RICOCHET: Bullets bounce off walls and live until they fizzle. Walls are LINE
   SEGMENTS (arbitrary angles), not just rectangles. Reflection: v' = v - 2*(v·n)*n
   where n is the wall's unit normal at the hit point.

2. CONTINUOUS COLLISION (non-negotiable): Do NOT do per-frame point-in-wall checks —
   fast bullets tunnel. Each frame, cast the bullet's motion as a SEGMENT against all
   wall segments, find the earliest intersection, reflect, advance remaining time,
   repeat within the frame (cap iterations ~8 to avoid corner infinite-loops; nudge
   the bullet a small epsilon along the normal after each bounce to prevent
   re-colliding the same wall).

3. CHARGE: Each bounce raises the bullet's charge level. Higher charge = more damage,
   more score, bigger/faster/brighter, rising audio pitch. Cool blue at 0 -> white-hot
   -> gold at max. Charge is the reward for geometry mastery.

4. SELF-DANGER: Your own bullets can hit YOU. Uncharged graze = minor penalty; a
   high-charge bullet returning into you = severe/lethal. This is the central tension.

5. ECONOMY: Small ammo pool (start ~4). Firing depletes it. You RELOAD by CATCHING your
   own bullet — touch it with the player body to reclaim ammo AND bank its charge as
   bonus score (satisfying chime + brief slow + score popup). Bullets that exceed their
   bounce/lifespan limit FIZZLE and that ammo is lost. So every shot must be recovered —
   spraying starves you.

6. FOCUS (slow-mo aim — a CORE mechanic, not an upgrade): Hold right-mouse (or Shift) to
   enter Focus. While held, global timeScale eases down toward ~0.15 so the player can
   read angles and line up caroms; the player's own aiming stays responsive. Focus drains
   a FOCUS METER while held and regenerates when released (with a short cooldown before
   regen starts, so it can't be feathered on/off every frame). Empty meter = Focus cuts
   out and won't re-engage until partially refilled. While in Focus, render a faint
   AIM-PREVIEW LINE that traces the shot's predicted path through its first 2-3 bounces
   (reuse the SAME continuous-collision routine as the real bullet so the preview never
   lies). The preview should show ~2-3 bounces early game and can be extended by upgrades.
   Tune so Focus feels like a precious resource you spend on the shot that matters, not a
   crutch you hold constantly.

=== CONTROLS ===
WASD/arrows move, mouse aims, left-click fires (respect ammo), right-click OR Shift holds
Focus, R restarts. Gamepad: right-stick aim, trigger fire, left-trigger Focus as a
nice-to-have. Keyboard+mouse is the priority.

=== MOVEMENT & FEEL (this separates fun from mediocre — prioritize it) ===
Snappy acceleration, slight inertia, no float. Object-pool bullets/particles, steady
60fps. Tasteful juice: screen shake scaled to event size, hit-stop on kills, spark on each
bounce (pitch rises with charge), particle bursts, charge-scaled bullet trails, glow via
canvas shadowBlur, vignette, player hit-flash. Entering/leaving Focus should feel great —
subtle desaturation or color-grade shift, a soft low-pass "whoomph" on the audio, the
aim-preview fading in. Synthesize ALL sound with Web Audio API (blips/zaps/booms/chimes) —
no audio files. Mute toggle.

=== ENEMIES (each must INTERACT with the ricochet mechanic) ===
- Grunt: dies to any hit. Teaches the basics.
- Armored: only dies to charge >= 2. FORCES you to bank shots, not shoot straight.
- Deflector: reflects bullets that strike its front arc — repositioning puzzle, and turns
  your own shot into a threat.
- Splitter: breaks into two smaller grunts on death.
- Turret: fires straight (non-ricochet) shots you must dodge — contrast to your bullets.
- Prism (obstacle): splits a passing bullet into two diverging bullets.
Boss every N rooms if scope allows.

=== SURFACES ===
Reflective walls (standard), absorptive walls (kill the bullet — hazard to your economy),
breakable blocks (break after X hits, opening the geometry). Moving/rotating segments as a
later-phase stretch.

=== STRUCTURE (roguelite rooms, NOT endless waves) ===
A run is a sequence of hand-shaped rooms with distinct geometry, escalating. Clear all
enemies to advance. Between rooms, pick 1 of 3 upgrades that MODIFY THE VERB, e.g.:
+1 max ammo | bullets pierce first enemy without losing charge | larger catch radius |
bullets start at charge 1 | higher charge cap | bigger/slower-draining Focus meter |
Focus preview traces an extra bounce | "Recall" active ability (cooldown) that curves all
live bullets back toward you.
Death ends the run; tally score; restart. Score = kills * charge + banked catches + combo
multiplier (chain kills before decay). High score persists in memory for the session only.

=== CODE QUALITY ===
Single file, but ORGANIZED into clear sections (config, input, physics/CCD, entities,
spawn, update, render, fx, audio, ui). One CONFIG object at the top holding EVERY tunable
(speeds, charge ramp, ammo, catch radius, bounce limit, Focus timeScale/drain/regen/
cooldown, preview bounce count, shake, easing, palette, per-enemy stats) — heavily
commented so I can tune feel without reading logic.

=== VISUAL STYLE ===
Neon-on-dark vector look, glowing geometry, no bitmap art. Cohesive palette. Player,
enemies, and bullets instantly distinguishable; charge level readable at a glance; Focus
state visually unmistakable.

=== BUILD IN PHASES — STOP after each so I can test before you continue ===
Phase 1: Player move/aim/fire + segment walls + ONE bullet with correct CONTINUOUS-
  collision ricochet off angled walls + charge-on-bounce visuals + fizzle. No enemies, no
  economy, no Focus yet. This validates the make-or-break physics. STOP.
Phase 2: FOCUS mode + aim-preview line (reusing the collision routine) + ammo economy +
  catching + self-damage. Prove the read-with-Focus -> fire -> carom -> catch loop feels
  great in an empty room with a few angled obstacles, BEFORE any combat. STOP.
Phase 3: Grunt/Armored/Splitter, collisions, room-clear win, death/restart. STOP.
Phase 4: Full room sequence + between-room upgrade picks + Deflector/Turret/Prism +
  absorptive/breakable surfaces. STOP.
Phase 5: Full juice + audio pass, combo scoring, boss, title screen, difficulty tuning,
  Focus color-grade/audio polish. STOP.

At each STOP: tell me what to look at and which CONFIG values to try adjusting. If a design
choice is genuinely ambiguous, ask me rather than guessing.
```

---

## Notes for you (not part of the prompt)

**Why Focus moved to Phase 2, not Phase 1.** The aim-preview line must reuse the *exact* same
continuous-collision routine as the real bullet, or the preview will lie and players will stop
trusting it. So Phase 1 has to nail the physics first; Focus is built directly on top of it in
Phase 2. Don't let it be added earlier.

**The Focus meter is the balance lever.** Its whole job is to stop slow-mo from being an
always-on crutch that kills tension. If the game feels too easy or too passive, the first knobs
to reach for in CONFIG are the drain rate, the regen delay/cooldown, and the Focus timeScale
value — likely before touching enemy stats.

**Phase 1 is still the risk gate.** If the continuous-collision ricochet feels crisp and
predictable, everything downstream is just content. If it's janky (tunneling, sticky corners,
unreadable bounces), stop and fix it before building anything on top. The reflection math and
swept-collision approach are standard and correct, but tuning the epsilon-nudge and
corner-iteration cap to *feel* right is genuinely fiddly — budget time there.

**Scope is real.** This is a multi-session build, not a one-shot. Something playable arrives at
Phase 1-2 quickly; the full roguelite with polished feel is several iterations. The phased
"stop and test" structure is doing heavy lifting — a 3,000-line one-shot is nearly impossible to
debug.

**Honesty flags, per your standing preferences:**
- The reflection formula `v' = v - 2*(v·n)*n` is standard and correct for reflecting a vector
  across a surface with unit normal `n`. Verify the sign/normalization behavior once in Phase 1
  against angled walls — it's easy to get the normal's direction flipped.
- `canvas shadowBlur` for glow is a real Canvas 2D property, but it's known to be a performance
  cost when overused. If frame rate dips with many glowing bullets, that's the likely culprit —
  worth confirming with the profiler rather than assuming.
- Web Audio API for synthesized sound is real and well-suited here. I haven't specified exact
  node/method names in the prompt on purpose; let Claude Code write them against current docs
  rather than risk me naming a stale method.
- The specific numbers (start ammo ~4, Focus timeScale ~0.15, ~2-3 preview bounces, ~8 iteration
  cap) are reasonable *starting* guesses for feel, not tuned values. Expect to change all of them.
```
