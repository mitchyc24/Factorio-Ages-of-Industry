# Ages of Industry

**Stage:** Design, with an early data-stage prototype in `mods/ages-of-industry/`.

## Pitch

A total overhaul that turns Factorio into a civilization builder. You start in a
pre-industrial age with hand tools and a handful of people, and advance through
Age-of-Empires-style ages to the modern era. Automation is not free: early
machines run on human labor, and labor runs on food. Every age adds real
historical inventions and real ingredients, so the tech tree reads like a
history of materials and engineering.

## Pillars

1. **Labor is energy.** People power early buildings the way fuel powers a
   furnace. People burn calories while working and recover them at home.
2. **Food is the first factory.** Farming, husbandry and cooking are the
   backbone of the economy, not a side chain. Better meals mean a stronger
   workforce.
3. **Ages, not just tiers.** Progress happens in discrete ages, each unlocked
   by a monument and a population threshold, each changing how the factory
   looks and runs.
4. **Realistic innovation.** Recipes follow how things were really made, with
   byproducts (straw, sawdust, manure, slag) feeding other chains, all the way
   to modern materials science.

## Systems

### Ages

The prototype currently has six ages:

| Age | Themes |
| --- | --- |
| Stone | Gathering, flint tools, fire, masonry |
| Agricultural | Farming, domestication, weaving, pottery |
| Bronze | Smelting, alloys, writing, currency |
| Iron | Steel, mechanics, horse-drawn logistics |
| Industrial | Steam, coal, railways, mass manufacturing |
| Information | Electronics, computing, satellites |

Neo has also described starting in the **feudal** era, Age of Empires style
(Dark, Feudal, Castle, Imperial), and running all the way to materials
science. See open questions.

Advancing an age needs a monument building (town hall, capitol, mainframe) plus
a population threshold, on top of research.

### Population and labor

- **Housing** sets the population cap. Housing tiers: huts, brick houses,
  apartments.
- **Workers** are assigned to buildings and drain a calorie tank while working.
  When empty, they go home to eat and rest, then come back.
- **Needs:** calories and fresh water at minimum. Later ages may add clothing,
  warmth, comfort or luxury goods that raise productivity.

### Food, farming and husbandry

- **Crops:** wheat, corn, cotton. Wheat → threshing → grain + straw;
  grain → milling → flour → bread.
- **Livestock:** sheep, cattle, horses, fed on water and fodder (corn, straw).
  Outputs wool, hides, meat, manure.
- **Manure loop:** manure → fertilizer → soil fertility for crops.
- **Meals:** raw ingredients combine into meals with more calories per item.
  Bread is the standard ration; later meals (stews, preserved and salted food)
  pack more energy and keep longer.

### Water

- **Fresh water** for people, animals and crops.
- **Salt water** for salt (food preservation) and later brine electrolysis.
- **Waste water** from towns and factories that must be treated.

### Forestry, paper and knowledge

- Wood → planks + sawdust; sawdust + water → pulp → paper.
- Paper + leather → books.
- Schools consume books to produce early science, in place of red science.

### Mobility

- Horses and saddles for early movement speed, stables to breed them.
- Horse-drawn carts as drivable storage before cars and trains.

### Civilization GUI

A status window showing population, hunger, workforce use and the current age.

## Open questions

1. **Which ages?** Keep Stone → Information, switch to Age of Empires names
   (Dark, Feudal, Castle, Imperial) for the early game, or blend them, e.g.
   Feudal → Castle → Renaissance → Industrial → Electric → Information →
   Materials? Where does the game start, and does the player skip the Stone
   Age entirely?
2. **How are people simulated?** Options:
   - (a) Visible units that walk between homes and workplaces. Charming, but
     expensive for performance at scale and hard to path.
   - (b) An abstract "labor" item or fluid made at housing and piped or carried
     to buildings, like fuel. Very Factorio, cheap to run.
   - (c) A hybrid: abstract labor numbers, with a few cosmetic villagers.
3. **What powers buildings once electricity arrives?** Does labor stay as a
   second input forever, or fade out as machines replace people?
4. **How do meals scale?** Pure calories per item, or meals with nutrition
   types (grain, protein, vegetables) where variety gives a bonus?
5. **How far does "realistic" go?** Real alloy ratios and process steps can make
   chains very long. Where do we simplify for fun?
6. **Vanilla integration.** Replace vanilla progression entirely, or layer a
   parallel track (what the prototype does now) and gate vanilla tech behind
   ages later?
7. **Art.** Reskins and tints for now; when do we need custom graphics, and
   for what first (farms, housing, monuments)?
8. **Multiplayer.** Shared population, or does each player have a town?

## Decisions log

- 2026-12: Prototype builds a parallel age track with six techs and reskinned
  vanilla entities; vanilla unlocks are untouched for now.

## Parked ideas

- Winter or seasons mechanic that makes warm clothing and food storage matter.
- Currency and trade between towns.
