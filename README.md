# Academic Presentations Skill for AI Agents

A skill that helps AI coding agents plan and review academic presentations: conference talks, seminar slides, thesis defenses and grant briefings. It works with any agent that can read Markdown and with any `.pptx` tool.

This is a fork of [Gabberflast/academic-pptx-skill](https://github.com/Gabberflast/academic-pptx-skill), which was written for Claude. The presentation advice is the original author's. This fork removes the dependency on Anthropic's PPTX skill and separates the slide patterns from the PptxGenJS code.

The repo also includes the original author's PDF summary of the advice, which is useful without an AI agent.

## What It Does

- Inspects the source, requirements and template **before planning**, and keeps every claim tied to the source
- Gives every argument slide a title that is a **complete sentence stating the takeaway** ("action title"), not a topic label
- Structures the deck as a **logical argument** suited to the source and audience
- Applies the **ghost deck test**: the action titles alone, read in sequence, should tell the full story
- Presents **one finding per results slide**, with the key point marked on the exhibit, or stated in text when there is no usable figure or data
- Applies **citation standards**: in-text citations on every borrowed figure, plus a References slide
- Ends the talk on a **Conclusions slide** that stays on screen during Q&A
- Uses a minimal design by default: white background, one sans-serif font, one main color and one accent

Assignment requirements, project instructions and supplied templates take priority over these defaults.

## Installation

Keep one copy in your project and point every agent to it. Run the commands from the project root.

```sh
git submodule add https://github.com/kxgcayh/academic-pptx-skill.git .agents/skills/academic-pptx
```

If the project already includes the submodule, fetch it instead:

```sh
git submodule update --init .agents/skills/academic-pptx
```

Without Git, download this repo as a ZIP and put its contents in `.agents/skills/academic-pptx/`, so that `SKILL.md` sits directly in that folder.

Then check how your agent finds skills:

| Agent | Setup |
|-------|-------|
| Codex CLI, Antigravity CLI, others that read `.agents/skills` | Nothing more to do |
| Agents with their own skills folder | Link or copy the folder there. For Claude Code: `mkdir -p .claude/skills && ln -s ../../.agents/skills/academic-pptx .claude/skills/academic-pptx` |
| Agents without skill discovery | Add the line below to the agent's instructions file, such as `AGENTS.md` |
| Web chat apps | Upload the folder as a skill if supported, or attach the Markdown files |

```
For academic presentations, read .agents/skills/academic-pptx/SKILL.md first.
```

To confirm it works, ask the agent which skills it has loaded.

## Usage

Ask naturally:

- *"Make slides for my conference paper on X"*
- *"Build a deck for my thesis defense"*
- *"Review the structure of my seminar slides"*

The skill covers content, structure and design. To build a deck, the agent also needs a tool that creates `.pptx` files. To use a template or change an existing deck, that tool must be able to edit them and keep their layouts. If you prefer a specific one, name it in your request or project instructions.

## Files

| File | Contents |
|------|----------|
| `SKILL.md` | Starting point: which rules win, inspecting inputs, planning, design defaults, checks |
| `content_guidelines.md` | Argument structure, action titles, citations, deck order, timing |
| `slide_patterns.md` | Purpose, content and layout of each slide type, for any tool |
| `pptxgenjs_examples.md` | Optional sample code for PptxGenJS |

## Background

The guidelines draw on:

- Barbara Minto's *Pyramid Principle* (structured argument, action titles)
- Naegle (2021), "Ten simple rules for effective presentation slides," *PLOS Computational Biology*
- Standard consulting and academic presentation practice

## License

MIT. See [LICENSE](LICENSE). Original work © 2026 Gabberflast.
