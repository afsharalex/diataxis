# Diataxis Documentation Plugin for Claude Code

A Claude Code plugin that generates documentation following the [Diataxis framework](https://diataxis.fr/) by Daniele Procida.

## What is Diataxis?

Diataxis identifies four distinct types of documentation, each serving different user needs:

| Type | Orientation | User Need |
|------|-------------|-----------|
| **Tutorial** | Learning | "Help me learn" |
| **How-To** | Task | "Help me accomplish X" |
| **Reference** | Information | "Help me look up Y" |
| **Explanation** | Understanding | "Help me understand why" |

## Commands

### `/diataxis:tutorial <topic>`

Generate learning-oriented tutorials that teach through hands-on experience.

```
/diataxis:tutorial building a REST API with Flask
/diataxis:tutorial @mycode.py
```

### `/diataxis:howto <task>`

Generate goal-oriented how-to guides for accomplishing specific tasks.

```
/diataxis:howto configure nginx for SSL termination
/diataxis:howto deploy to Kubernetes
```

### `/diataxis:reference <subject>`

Generate authoritative technical reference documentation.

```
/diataxis:reference @api.py
/diataxis:reference the Widget class configuration options
```

### `/diataxis:explanation <concept>`

Generate understanding-oriented conceptual documentation.

```
/diataxis:explanation dependency injection
/diataxis:explanation why we chose microservices over monolith
```

## Skill: Documentation Strategy

The plugin includes a skill that helps you choose the right documentation type. Ask questions like:

- "What kind of documentation should I write for this?"
- "Should this be a tutorial or a how-to guide?"
- "Help me categorize my documentation"

## Installation

Copy this plugin to your Claude Code plugins directory:

```bash
cp -r diataxis ~/.claude-local-marketplace/plugins/
```

## Quick Decision Guide

**Is the reader trying to learn or accomplish?**
- Learning → Tutorial
- Accomplishing → How-To

**Does the reader need to DO something or UNDERSTAND something?**
- Do something → Tutorial or How-To
- Understand something → Reference or Explanation

**Is this about the journey or the destination?**
- Journey/Process → Tutorial or How-To
- Facts/Lookup → Reference or Explanation

## License

MIT

## Attribution

The Diataxis framework was created by Daniele Procida. See [diataxis.fr](https://diataxis.fr/) for the authoritative source.
