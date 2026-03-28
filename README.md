# Maker Idea Lab

A Claude skill that helps makers and side-hustlers generate, explore, and screen product ideas for physical and digital goods.

Part of the **Maker PDLC Suite** — a three-skill pipeline for taking maker product ideas from concept to launch:

1. **Maker Idea Lab** (this skill) — Generate and screen product ideas
2. [Maker Market Scout](https://github.com/thomasmartineau/maker-market-scout) — Validate demand and competitive landscape
3. [Maker Pricing Workshop](https://github.com/thomasmartineau/maker-pricing-workshop) — Determine pricing strategy and financial viability

## What It Does

The Maker Idea Lab acts as a product strategist, guiding you through a conversational workflow:

- **Skills mapping** — Identifies what you're good at and what you enjoy making
- **Customer problem discovery** — Finds real problems worth solving
- **Trend scanning** — Spots opportunities in the current market
- **Idea generation** — Uses SCAMPER, JTBD, and Blue Ocean frameworks to generate concepts
- **Scoring and screening** — Evaluates ideas against viability criteria

Produces an **Idea Brief** with your top concepts, ready to hand off to the Maker Market Scout for validation.

## Installation

Copy the `SKILL.md` and `references/` directory into your Claude skills folder:

```
~/.claude/skills/maker-idea-lab/
  SKILL.md
  references/
    stages.md
    artifact-formats.md
```

Or install the packaged `.skill` file from the dist/ folder.

## Usage

Start a conversation with language like:
- "I want to start selling things"
- "What could I make and sell?"
- "Help me come up with product ideas"
- "I have skills in woodworking — what could I sell?"
- "What's a good side hustle?"

The skill will guide you through the full ideation process conversationally.

## Suite Handoff

The Idea Brief produced by this skill feeds directly into the **Maker Market Scout** for demand validation. The validated concepts then flow to the **Maker Pricing Workshop** for pricing strategy.

## License

MIT
