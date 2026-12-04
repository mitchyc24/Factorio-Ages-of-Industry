# Factory to Web (working title)

**Stage:** Ideation.

## Pitch

Use Factorio as a visual programming environment. Players build a factory whose
layout describes a real program, then export or deploy it as working software,
such as a website or web app.

## Candidate pillars

1. **Real output.** What the factory produces is runnable code or a live site,
   not a pretend item.
2. **Factorio thinking maps to code.** Belts are data flows, assemblers are
   functions, combinators are logic, trains are network requests.
3. **See it run.** The factory's activity mirrors what the program is doing.

## How "real" could it be?

These are ordered from easiest to most ambitious.

1. **Exporter:** a mod that reads the built factory (entities, circuit
   networks) and writes a description file. An external tool turns that file
   into code. Factorio mods can write files to `script-output/`, so this is
   achievable inside the game's limits.
2. **Component factory:** items are web building blocks (pages, components,
   routes, styles, API endpoints). Assembling them builds a site description
   that the exporter turns into a real project.
3. **Live deploy:** a companion app watches `script-output/`, builds the site
   and pushes it to a host (GitHub Pages, Netlify, etc.). The factory sees the
   result through RCON.
4. **Running in game:** the program actually executes inside Factorio via
   combinators, and requests come in from the outside world over RCON.

Note that Factorio mods are sandboxed: no network access and limited file
access. Anything that touches the internet needs a companion program outside
the game.

## Open questions

1. **Who is it for?** A teaching tool for people learning to program, a fun
   novelty, or a real productivity tool?
2. **What is the first thing it should build?** A static website is the
   simplest real target; a web app with a backend is much bigger.
3. **What language does it produce?** HTML/CSS/JS, or a general-purpose
   language?
4. **Is it a game?** Are there goals, progression and research, or is it a
   sandbox editor?
5. **How do we handle the sandbox?** Which companion program, and how is it
   installed by players?

## Decisions log

- None yet.

## Parked ideas

- None yet.
