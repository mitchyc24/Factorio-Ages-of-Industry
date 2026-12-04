# Factory to Web (working title)

**Stage:** Ideation, parked. Neo wants to refine the idea further before going deeper, so it starts on a solid foundation.

## Pitch

A Factorio mod where you build and ship real web applications. Your code lives
inside items. You open an item to edit its code in an in-game editor, belt
modules into assemblers that build services, run them through test stations,
and promote them from a development area to staging to production. Behind the
scenes, every step is real: commits land in a real Git repository on GitHub,
and a release launches a real deployment of a real backend and frontend.
Production then talks back: live traffic and errors show up in the factory.

## Pillars

1. **Real output.** Everything the factory makes is real code in a real repo,
   and production is a real running app.
2. **Factorio thinking is programming thinking.** Belts are data flows,
   assemblers are build steps, splitters are routing, circuits are logic.
   The mapping should feel natural, not forced.
3. **The whole pipeline is the game.** Write, version, build, test, release,
   operate. Each stage is a part of the factory you design and optimize.
4. **Production is alive.** The deployed app feeds real signals back into the
   game, so operating it is part of play.

## Core metaphor

| Software concept | In game |
| --- | --- |
| Repository / project | A **Repo Core** building, the HQ of one project. Placing one links it to a GitHub repo. |
| File, function, class, module | A **code item** (an item that carries its source code in its tags). Open it to edit. |
| Snippet library | A **library chest** of reusable code items; copy a snippet the way you copy a blueprint. |
| Build / compile / bundle | **Assemblers** with recipes like "bundle frontend", "build API service", "build container image". |
| Dependencies (npm, pip) | **Raw resources** mined from "package deposits", or imported through a port. |
| Tests | **Inspection stations** that run real tests. Failing items are rejected onto a "bugs" belt. |
| Bugs / code quality | Factorio 2.0 **quality** tiers: well-tested code is higher quality; untested code can be "normal" or flawed. |
| Branches | **Parallel production lines.** A feature branch is a side line that merges back into main. |
| Commit | A **commit station** that snapshots the code items passing through it. |
| Pull request + review | A **review gate** that holds items until a player approves (great in multiplayer). |
| Environments (dev, staging, prod) | Separate **surfaces** (areas or "planets"). Promotion is a shipment between them: train, rocket or launch pad. |
| CI/CD pipeline | The belts and stations between the repo core and the prod surface. |
| Live traffic | **Request items** arriving at your server buildings; throughput is requests per second. |
| Incidents / errors | **Biter-style attacks** or alarms on the prod surface when the real app errors. |
| Rollback | Sending the previous release back up the line. |

## How it could work technically

Factorio mods run in a sandbox: plain Lua, no internet, no reading files from
disk. Two features make this mod possible anyway:

- **In-game editing:** mods can open custom GUIs with multi-line `text-box`
  fields, and items can carry data in their tags. That is enough for a basic
  code editor that lives inside an item.
- **Talking to the outside world:** Factorio 2.0 lets mods send and receive
  UDP messages to a program on the same computer (`helpers.send_udp` /
  `recv_udp`). It only works when the game is started with `--enable-lua-udp`,
  and messages should be small. Mods can also write files to the
  `script-output` folder.

So the design has two parts:

1. **The mod** (Lua): buildings, code items, the editor GUI, the factory logic.
   It sends events like "commit these files", "run tests", "promote to
   staging" to the bridge.
2. **The bridge** (a small companion app on the player's computer, e.g. Node,
   Python or Go): receives those messages and does the real work with `git`,
   the GitHub API and the hosting provider, then sends results back (test
   results, deploy status, live metrics).

```
 Factorio + mod  <--UDP localhost-->  Bridge app  -->  git / GitHub  -->  CI (GitHub Actions)  -->  hosting
        ^                                  |                                                        |
        +------- test results, deploy status, live traffic and errors -----------------------------+
```

Realistic deploy targets for a first version: a static frontend on GitHub
Pages or Netlify, and a small backend on a platform with Git-based deploys
(Render, Fly.io, Railway, or a container host). Dev, staging and prod map to
branches or environments on those platforms.

### Editing: in game, outside, or both?

The in-game text box works but will never be as good as a real editor (no
syntax highlighting, autocomplete or linting). Options:

- **In game only:** most immersive, painful for big files.
- **Two-way sync:** the bridge keeps a real folder on disk in sync with the
  code items, so players can edit in VS Code and see the item update in game.
- **In game for small pieces, outside for big ones:** snippets and configs are
  edited in game; large files open in the player's editor from a button.

## Risks and limits

- **UDP is opt-in and small.** Players must launch with a flag and run the
  bridge. Large files need chunking or the bridge reads them from disk itself.
- **Multiplayer:** only one machine should own the bridge (likely the host).
- **Security:** the bridge holds real GitHub and hosting credentials. It must
  stay local, and the mod should never handle tokens.
- **Scope creep:** a full IDE + CI + hosting game is huge. A small, fun first
  slice matters more than covering everything.

## Possible first slice (for when we leave brainstorming)

A single-player prototype that:

1. Places a Repo Core linked to a real GitHub repo.
2. Lets the player edit a code item (one HTML page) in an in-game editor.
3. Belts it through a commit station, and the bridge commits and pushes it.
4. A launch to the "prod" surface deploys it to GitHub Pages, and the game
   shows the live URL.

## Open questions

1. **Who is it for?** A fun way to build your own real projects, a teaching
   tool for learning programming and DevOps, or a playable novelty?
2. **Is it a game or a tool?** Are there goals, research and progression
   (unlock Docker, databases, load balancers), or is it a sandbox?
3. **What stack?** Pick one opinionated stack to start (for example a
   TypeScript frontend + Node API), or stay stack-agnostic?
4. **How literal is the factory?** Does the factory layout *define* the
   program's architecture (belts are real data flows between services), or is
   it a themed build pipeline around normal code?
5. **Where does code get written?** In game, in a real editor with sync, or
   both? (See above.)
6. **What does production feel like?** Should real traffic and errors create
   gameplay pressure (attacks, outages), or just be shown as stats?
7. **Multiplayer teams:** shared repo with players as teammates, reviews done
   by other players?
8. **Does it start from an existing repo?** Importing a real repo into the
   game would let people use it on their own projects from day one.

## Decisions log

- 2026-12: Brainstorming only; no code until the questions above settle.
- 2026-12: Parked while Neo thinks it through; it felt complex out of the gate.

## Parked ideas

- Code snippets as tradable blueprints between players.
- Research tree that unlocks real infrastructure (database, cache, queue,
  CDN, autoscaling) as buildings.
- Load testing as a "wave" of request items, borrowing from the tower defense
  idea.
