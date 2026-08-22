# Logo Editing Effects Database

A community-sourced database of **Logo Editing effects, effect recipes, instructions, presets, and editing techniques**.

This project collects and organizes effects documented across the Logo Editing community, including the Logo Editing Wiki, community-created resources, YouTube tutorials, and other publicly available sources.

The goal is to preserve the technical details needed to **recreate an effect**, rather than only describing what the effect looks like.

## What is included?

Each effect recipe may contain:

- Effect name
- Alternative names and aliases
- Original author or creator
- Contributor
- First known creation or invention date
- Original source
- Original software
- Operating system or platform
- Methods for recreating the effect
- Video effects
- Audio effects
- Presets
- Exact parameter values
- Audio pitch settings
- VST plugins
- Effect order
- Version or variant
- Cross-platform recreations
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

Each recipe can contain one or more **methods** for creating or recreating the effect.

For example:

```text
G-Major
├── Method 1 — Vegas Pro
│   ├── Video
│   │   └── Invert Color
│   └── Audio
│       └── Pitch
│           ├── +12
│           ├── +7
│           ├── +4
│           ├── 0
│           ├── -5
│           └── -12
│
├── Method 2 — AVS Video Editor
│   └── [equivalent recipe]
│
└── Method 3 — Other editor
    └── [equivalent recipe]
```

A more complicated recipe may contain multiple effects:

```text
CoNfUsIoN
├── Method 1 — Vegas Pro
│   ├── Video
│   │   ├── Mirror
│   │   │   └── Preset: Reflect Left
│   │   └── LAB Adjust
│   │       └── Preset: Invert Luminosity
│   └── Audio
│       └── Reverse
```

This structure makes it possible to search for individual components and compare different methods.

## Methods

An effect may have multiple methods for creating or recreating it.

A method represents a specific editing application, workflow, or platform used to produce the effect.

For example:

- **Method 1 — Vegas Pro**
- **Method 2 — AVS Video Editor**
- **Method 3 — Kdenlive**
- **Method 4 — Other editor**

The original method should be identified when known.

Alternative methods should be documented separately so that differences between the original recipe and other implementations are preserved.

Methods may be created for different platforms, including:

- Windows
- macOS
- Linux
- iOS
- Android
- Web-based editors
- Other supported platforms

A method does not have to use the same software as the original recipe. It may instead provide an equivalent workflow for recreating the same effect.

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

A variant may have its own:

- Creator
- Date
- Software
- Method
- Recipe
- Source
- Settings
- Historical information

## Origin and history

Whenever the information is known, an effect should record its historical origin.

Useful information includes:

- Original author or creator
- First known creation date
- First known documentation date
- Original software
- Original method
- Original source
- Later contributors
- Later variants
- Recreated versions

The **original creator**, **database contributor**, and **source** should not automatically be treated as the same person.

For example:

```text
Effect: G-Major

Original creator: [creator]
First known date: [date/year]
Original software: Vegas Pro

Source:
- [original source]

Database contributor:
- [GitHub contributor]

Methods:
- Method 1 — Vegas Pro
- Method 2 — [other editor]
```

If the original creator or date is unknown, record it as unknown rather than guessing.

## Software

Recipes may depend on the editing software used to create them.

Examples include:

- Vegas Pro
- AVS Video Editor
- Other video editors
- Audio/VST software
- Mobile editors
- Web-based editors

Software-specific settings should be preserved instead of attempting to convert them into generic instructions.

When another program is used to recreate an effect, document it as a separate method.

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
2. Original author or creator
3. Contributor
4. First known creation date
5. Software
6. Platform
7. Method
8. Complete effect chain
9. Presets
10. Parameter values
11. Audio settings
12. Original source
13. Source URL
14. Version or variant
15. Verification status

If the recipe was reconstructed, explain how it was reconstructed.

If an alternative method is provided, identify the software and platform used for that method.

### Example contribution

```text
Effect: G-Major 74

Original software: Vegas Pro
Method: Method 1 — Vegas Pro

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

## Discord Community

The Logo Editing Effects Database is a community project. Contributors can join the project's Discord server to work together on researching, documenting, and verifying effect recipes.

### What can you do?

You can help by:

- **Submit an effect** — Add an effect that is missing from the database.
- **Document a recipe** — Provide the steps and settings needed to recreate an effect.
- **Find a source** — Help locate the original Wiki page, YouTube video, creator, or other source.
- **Identify the creator** — Help determine who originally created an effect.
- **Research the history** — Find the earliest known date, version, or documentation of an effect.
- **Add a method** — Document how to create the same effect using another editing program.
- **Add a variant** — Document a different version of an existing effect.
- **Correct an effect** — Report incorrect settings or missing information.
- **Verify a recipe** — Test an effect and confirm whether the documented settings work.
- **Recreate an effect** — Reproduce an effect using different software or a different platform.
- **Improve documentation** — Help organize and clarify existing recipes.

### Methods

You can document multiple methods for the same effect.

For example:

```text id="3c2jzr"
G-Major

Method 1 — Vegas Pro
└── Original recipe

Method 2 — AVS Video Editor
└── Alternative recreation

Method 3 — Another editor
└── Alternative recreation
```

The original method should be preserved when it is known. Other methods can be added without replacing the original recipe.

Methods can use different platforms, including:

- Windows
- macOS
- Linux
- iOS
- Android
- Web-based editors
- Other editing platforms

### You don't have to know everything

You do not need to have a complete recipe before contributing.

You can contribute **one piece of information** and let other contributors help complete it.

For example:

```text id="oj9vte"
"I found a video showing this effect."

"I think this effect was originally made in Vegas Pro."

"I found the creator."

"I found the original preset."

"I tested this recipe and it works."

"I recreated this effect in another editor."
```

Small pieces of information can be combined into a complete database entry.

### Recommended contribution information

When possible, provide:

```text id="j2v2ll"
Effect:
Original creator:
First known date:
Original software:
Platform:
Method:
Recipe:
Presets:
Parameters:
Audio settings:
Variant:
Source:
Source URL:
Verification status:
Notes:
```

Don't worry if some fields are unknown. **Unknown information should be left unknown rather than guessed.**

### Research and verification

Contributors can work together to determine whether information is accurate.

A typical workflow is:

```text id="d8f9q1"
Find an effect
      ↓
Find its source
      ↓
Identify the creator
      ↓
Determine the original software
      ↓
Document the recipe
      ↓
Test or reconstruct the effect
      ↓
Add variants or alternative methods
      ↓
Verify the information
      ↓
Add it to the database
```

Not every contribution has to go through every step. An incomplete discovery can still be useful if it gives other contributors something to research.

### Join the community

If you want to help make this database possible, join the project's Discord community.

The Discord server is where contributors can collaborate on research, discuss recipes, find sources, test methods, and help one another document Logo Editing effects.

**Discord:** [Discord server invite]

> **You don't have to build the database alone. Find something, share what you know, and let the community help complete it.**


## Copyright and attribution

This repository is intended as a **reference and archival database**.

The project does not claim ownership of the effects, presets, names, videos, plugins, or other material referenced here.

Credit should be given to the original creators and sources whenever possible.

Source material should not be unnecessarily redistributed when linking to the original source is sufficient.

## Disclaimer

Effect names and recipes may vary between creators, software versions, platforms, and community traditions.

A recipe in this database represents the information available from its cited source and should not automatically be considered the definitive version of an effect.

Alternative methods are documented as recreations or implementations unless they are known to be the original method.

## Goal

The long-term goal is to create a searchable, structured archive of Logo Editing techniques that preserves not only **what an effect is called**, but also:

- **Who created it**
- **When it was first created**
- **What software originally made it**
- **How it was originally made**
- **What variants exist**
- **How it can be recreated in other software**
- **Where the information came from**

> **Document the effect. Preserve the recipe. Preserve its history. Credit the creator.**
