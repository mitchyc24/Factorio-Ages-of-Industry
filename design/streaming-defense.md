# Streaming Defense (working title)

**Stage:** Ideation (brainstorming, no implementation yet).

## Pitch

A co-op survival mode for a group of friends (around 5 or 6). There are no
waves. Instead, biters arrive in a steady, never-ending stream that slowly gets
faster, bigger and stronger. One biter every few minutes at the start becomes a
constant flood hours later. You can't rest between waves and then panic. You
have to build defenses early, then keep them fed, repaired and growing for as
long as the team can last.

## Pillars

1. **Constant pressure, not waves.** The threat never stops; it only grows.
   The skill is sustaining defenses, not surviving bursts.
2. **The factory keeps the line alive.** Ammo, repairs, walls and upgrades
   come off the production line, and they are used up all the time.
3. **Built for a team.** Enough to do that 5 or 6 players each have a job, and
   the defense fails if one part of the team falls behind.
4. **Endless, with a score.** You always lose eventually. The question is how
   long you last and how far evolution got.

## The stream

### Spawn rate

Neo's progression, as a starting point:

| Stage | Spawn interval | Biters per spawn |
| --- | --- | --- |
| 1 | every 3 min | 1 |
| 2 | every 2 min | 1 |
| 3 | every 1 min | 1 |
| 4 | every 30 s | 1 |
| 5 | every 15 s | 1 |
| 6 | every 15 s | 2 |
| 7 | every 15 s | 3 |
| 8+ | every 15 s | 3, with stronger stats each stage |

Two ways to drive it:

- **Stepped stages** like the table: easy to read and announce ("Stage 5: one
  every 15 seconds").
- **Smooth curve:** interval shrinks a little every minute, so pressure rises
  without obvious jumps. The table becomes points on the curve.

A mix could work well: a smooth curve under the hood, with named stages shown in
the GUI so players know where they stand.

### Getting stronger

Three levers, roughly in the order they kick in:

1. **More often** (shorter interval).
2. **More at once** (group size).
3. **Tougher biters.** Either move up vanilla's types (small → medium → big →
   behemoth, plus spitters and worms as evolution rises), or add the mod's own
   tiers with more health, damage, speed and resistances. Vanilla's evolution
   only goes so far, so a truly endless game needs the mod's own tiers.

The difficulty settings could change the starting interval, how fast it shrinks,
and how fast stats grow.

### Where they come from

- **Fixed spawn points** at the map edge or at "nests" that can't be
  destroyed. Biters walk toward a target the team defends.
- **Lanes vs open ground:** custom maps can shape paths with cliffs, water or
  chokepoints. Open maps let biters pick their own route, which is harder.
- **Variety in the stream:** an occasional elite or special unit (armored,
  fast, wall-breaker) keeps the stream from feeling uniform, without turning it
  into waves.

### What they attack

Options to choose from:

- **A core building** (a "heart" the team protects). Lose it, lose the game.
  Simple, clear, great for a team.
- **Anything nearby**, like vanilla biters. More chaotic, punishes sprawling.

## Sustaining the defense

This is what makes the stream different from waves: defenses wear down.

- **Ammo** is used constantly, so supply lines to turrets matter from minute one.
- **Repairs:** walls and turrets take chip damage all the time; repair packs
  and construction bots become a core loop.
- **Upgrades without downtime:** swapping or upgrading turrets while biters keep
  coming.
- **No pollution trigger:** biters come from the stream only, so expanding the
  factory is safe, but every expansion has to be paid for with defense.

## New weapons and defenses (ideas)

- Early, cheap options so the first hour feels good: spike traps, slowing
  ground (tar, caltrops), simple archer or ballista towers.
- Mid-game: flamethrower variants, mines that reload from belts, shield walls
  powered by electricity.
- Late: chain-lightning towers, artillery that targets the stream at its
  source, temporary "overdrive" for turrets that costs extra ammo.
- Support: healing beacons for walls, radar that shows the next special unit.

## Team play (5 to 6 players)

Possible roles players drift into:

- **Builder:** expands the factory.
- **Logistics:** ammo and repair supply to the line.
- **Defender:** holds and repairs the front, fights by hand.
- **Engineer:** designs new defense sections and upgrades.
- **Scout or researcher:** plans the next tech, watches for specials.

Things to support: late joiners, players dropping out, and a shared team GUI
(time survived, current stage, biters killed, next stage timer).

## Maps

- **Custom scenario maps** made in Factorio's map editor, with set spawn
  points, a core position and shaped terrain. A mod can ship scenarios inside
  it, so friends just download the mod and pick the map.
- **Generated maps** with the stream added on top, for replay variety.
- Map ideas: a single long canyon, a crossroads with 4 spawns, an island
  reachable only by bridges.

## What Factorio already gives us

The Lua API has what this needs: spawning units on a timer (`on_nth_tick`,
`surface.create_entity`), grouping them and ordering them to attack
(`create_unit_group`, `set_command`), and setting enemy evolution
(`set_evolution_factor`). Stronger enemy tiers would be new prototypes copied
from vanilla biters with scaled stats.

## Open questions

1. **Core to defend, or no core?** Is losing "the heart falls" or "the team is
   overrun"?
2. **Smooth curve or stepped stages?** And how long should a good run last: an
   evening (2 to 4 hours) or several sessions on a persistent server?
3. **How do maps and spawns work?** One spawn point, several, or spawns that
   move or multiply over time?
4. **Vanilla tech tree or a trimmed one?** A trimmed tree gets you to
   interesting defenses faster and fits a single evening.
5. **Should the stream react to the team?** For example, more specials on the
   side that's struggling, or a short lull after a big milestone.
6. **What carries over between runs?** Nothing (pure survival), or unlocks and
   a leaderboard?
7. **Any link to Ages of Industry?** A "siege" variant where each age brings
   period attackers and defenses (archers, then cannons, then turrets).

## Decisions log

- 2026-12: Not waves. A continuous, ever-growing stream of biters; co-op for
  around 5 to 6 friends; endless survival with custom maps and new weapons.
  Working name changed from "Tower defense survival" to "Streaming Defense".

## Parked ideas

- Competitive mode where teams feed biters into each other's streams.
