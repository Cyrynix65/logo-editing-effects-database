# Logo Editing Effects Database

A community-sourced database of **Logo Editing effects, effect recipes, instructions, presets, and editing techniques**.

This project collects and organizes effects documented across the Logo Editing community, including the Logo Editing Wiki, community-created resources, YouTube tutorials, and other publicly available sources.

The goal is to preserve the technical details needed to **recreate an effect**, rather than only describing what the effect looks like.

## What is included?

Each effect recipe may contain:

- Effect name
- Alternative names and aliases
- Creator or contributor
- Source
- Original software
- Video effects
- Audio effects
- Presets
- Exact parameter values
- Audio pitch settings
- VST plugins
- Effect order
- Version or variant
- Notes about reconstruction or uncertainty

Examples include:

- **G-Major**
- **Jamie Shaffer's G-Major 4**
- **CoNfUsIoN**
- **Not Scary**
- **I Killed X**
- **Luig Group**
- **G-Major 74**
- **Chorded**

## Sources

This database is not limited to one website.

Sources may include:

### Logo Editing Wiki

Effects and instructions documented by Logo Editing Wiki and related wikis.

### YouTube

Effect recipes demonstrated or explained by Logo Editing community creators.

### Community resources

Information shared by editors through tutorials, descriptions, archives, forums, and other community resources.

### Research and reconstruction

Some effects may be reconstructed from available videos or other evidence when no complete written recipe exists.

Each entry should identify where its information came from whenever possible.

## Recipe structure

An effect is treated as a **recipe**, rather than simply a name.

For example:

```text
G-Major
├── Software: Vegas Pro
├── Video
│   └── Invert Color
└── Audio
    └── Pitch
        ├── +12
        ├── +7
        ├── +4
        ├── 0
        ├── -5
        └── -12
```

A more complicated recipe may contain multiple effects:

```text
CoNfUsIoN
├── Software: Vegas Pro
├── Video
│   ├── Mirror
│   │   └── Preset: Reflect Left
│   └── LAB Adjust
│       └── Preset: Invert Luminosity
└── Audio
    └── Reverse
```

This structure makes it possible to search for individual components and compare different recipes.

## Effect variants

An effect name does not necessarily represent one universal recipe.

Different creators may have their own versions of an effect.

For example:

```text
G-Major
├── Original
├── G-Major 4
├── G-Major 74
└── Other community variants
```

Variants should therefore be stored separately when their instructions or settings differ significantly.

## Software

Recipes may depend on the editing software used to create them.

Examples include:

- Vegas Pro
- AVS Video Editor
- Adobe After Effects
- Other video editors
- Audio/VST software

Software-specific settings should be preserved instead of attempting to convert them into generic instructions.

## Accuracy

Not every recipe has the same level of documentation.

Suggested status values:

| Status | Meaning |
|---|---|
| `verified` | Settings confirmed from a reliable source |
| `documented` | Explicitly documented by a source |
| `reconstructed` | Recreated from available evidence |
| `community` | Supplied by a community contributor |
| `partial` | Only some settings are known |
| `unverified` | Source exists, but the recipe has not been confirmed |

Do not silently fill in missing settings.

If a value is unknown, record it as unknown rather than guessing.

## Repository structure

```text
logo-editing-effects-database/
│
├── effects/
│   ├── g-major/
│   ├── confusion/
│   ├── not-scary/
│   └── chorded/
│
├── creators/
│
├── programs/
│
├── presets/
│
├── sources/
│   ├── logo-editing-wiki/
│   ├── youtube/
│   └── community/
│
├── schemas/
│
└── README.md
```

The exact structure may evolve as the database grows.

## Contributing

Contributions are welcome.

When adding an effect, please provide as much of the following information as possible:

1. Effect name
2. Creator
3. Software
4. Complete effect chain
5. Presets
6. Parameter values
7. Audio settings
8. Original source
9. Source URL
10. Version or variant
11. Verification status

If the recipe was reconstructed, explain how it was reconstructed.

### Example contribution

```text
Effect: G-Major 74
Software: Vegas Pro

Video:
- LAB Adjust
  - Preset: Invert Luminosity
- Pinch/Punch
  - Preset: Medium Punch

Audio:
- Pitch: -10
- Pitch: +9
- Pitch: +14

Status: documented
Source: Logo Editing Wiki
```

## Copyright and attribution

This repository is intended as a **reference and archival database**.

The project does not claim ownership of the effects, presets, names, videos, plugins, or other material referenced here.

Credit should be given to the original creators and sources whenever possible.

Source material should not be unnecessarily redistributed when linking to the original source is sufficient.

## Disclaimer

Effect names and recipes may vary between creators, software versions, and community traditions.

A recipe in this database represents the information available from its cited source and should not automatically be considered the definitive version of an effect.

## Goal

The long-term goal is to create a searchable, structured archive of Logo Editing techniques that preserves not only **what an effect is called**, but also **how it was actually made**.

> **Document the effect. Preserve the recipe. Credit the creator.**
