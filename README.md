# cod1-map-maker — Claude Code agent for Call of Duty (2003) single-player maps

A Claude Code subagent that **builds, scripts and tests Call of Duty 1 single-player missions**. It plans the map with you, builds it from real stock parts, compiles it, audits the AI paths, writes the GSC mission script, looks at every place, and plays the mission with an automatic player before it hands the map to you.

> Knowledge base and scripts: [cod1-map-maker-skill](https://github.com/X1NPAR1/cod1-map-maker-skill). Install both; the agent follows the skill's rules and uses its scripts.
>
> For Call of Duty 2 there is [cod2-map-maker-agent](https://github.com/X1NPAR1/cod2-map-maker-agent).

---

## How it works

| Phase | What the agent does | Gate |
|---|---|---|
| **Plan** | Interviews you about setting, layout, squad, enemies, vehicles, events and voices; maps each wish to a function that exists | You approve the plan |
| **Measure** | Reads the stock level you want to match: size, node spacing, props, textures, light | Numbers to compare with |
| **Build** | Cuts houses from the CoD Tools' own map source, adds ground, roads, rubble and a hidden border | Map linter 0 errors |
| **Compile** | q3map, vis, flare, path bake | No leak, lightmap present, no unreachable nodes |
| **Script** | Mission on the stock modules: flak crews, truck ride, tanks, waves, speech | 0 unknown functions, 0 unknown sounds |
| **Look** | Renders the map, then tours it in the game | No gaps, floating props or dark rooms |
| **Test matrix** | Goes through every known playtest complaint: geometry, weapons, vehicles, soldiers, mission text | Each row has a number, a picture or "not verified" |
| **Flow test** | An automatic player plays the mission | Last line reached |
| **Playtest** | You play; every item on your list gets fixed | Your approval |

## Install

Install the skill first, then:

```bash
git clone https://github.com/X1NPAR1/cod1-map-maker-agent
mkdir -p ~/.claude/agents
cp cod1-map-maker-agent/agents/cod1-map-maker.md ~/.claude/agents/
```

On Windows, copy the file to `%USERPROFILE%\.claude\agents\`.

## Use

> *Use the cod1-map-maker agent to build a town map in the style of burnville in F:\Games\Call of Duty*

You can also run `/agents` and pick it.

## Principles

- **Measure, don't assume.** Compile logs, path audits and pictures come before any claim.
- **Real parts, real names.** Functions, sounds, models and animations are looked up in the paks before they are used.
- **No dead ends.** Every scene has a time limit and a fallback, so a mission can not lock.
- **Nothing outward-facing without asking.** It pushes, publishes or shuts down only when you say so.

## Requirements

- Call of Duty (2003) with its patch, and the CoD Tools installed into the game folder.
- Python 3 with `numpy` and `Pillow`, Windows.

## Disclaimer

Fan-made and unofficial. Call of Duty is a trademark of Activision. No game assets are included.
