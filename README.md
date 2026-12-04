# Factorio Mod Workshop

A home for several Factorio 2.0 mods, from first idea to release. Each mod is
designed on paper in `design/` before code is written, and only gets a folder
in `mods/` once its design is settled enough to prototype.

## Layout

```
mods/                     one folder per playable mod (what Factorio loads)
  ages-of-industry/       Age-of-Empires-style progression overhaul (prototype)
design/                   design docs: ideas, open questions, decisions
  ages-of-industry.md
  tower-defense-survival.md
  factory-to-web.md
reference/factorio-api/   Factorio API dumps and notes used while modding
```

## Mods

| Mod | Stage | Design doc |
| --- | --- | --- |
| Ages of Industry | Design + early prototype | [design/ages-of-industry.md](design/ages-of-industry.md) |
| Tower defense survival (working title) | Ideation | [design/tower-defense-survival.md](design/tower-defense-survival.md) |
| Factory to Web (working title) | Ideation | [design/factory-to-web.md](design/factory-to-web.md) |

## Running a mod locally

Factorio loads mods from its `mods` folder. Link the mod folder there instead of
copying it, so edits show up on the next game restart.

- Windows (PowerShell, as admin):
  `New-Item -ItemType SymbolicLink -Path "$env:APPDATA\Factorio\mods\ages-of-industry" -Target "<repo>\mods\ages-of-industry"`
- Linux: `ln -s <repo>/mods/ages-of-industry ~/.factorio/mods/ages-of-industry`
- macOS: `ln -s <repo>/mods/ages-of-industry ~/Library/Application\ Support/factorio/mods/ages-of-industry`

The folder name must match `name` in the mod's `info.json`.
