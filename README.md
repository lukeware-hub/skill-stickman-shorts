# skill-stickman-shorts

English | [Português](README.pt-BR.md)

A Claude Code plugin with one skill, `stickman-shorts`.

Teaches the method for making a faceless animated story short (stickman or 2D characters): story, consistent cast, short clips chained by last frame, expressive narration, calm music, edit, thumbnail, titles and the AI-content label. The technology is chosen with you at run time.

## What the agent learns

After this skill the agent can guide you from an empty page to a finished faceless animated story short (stickman or simple 2D characters). The method, in tool-neutral stages:

1. Brief: duration, language, format, theme.
2. Ideation and story: ten ideas, one chosen, with an escalation and a twist.
3. Cast and consistent character references.
4. Scene split into short clips, each starting from the last frame of the previous one.
5. Narration script without timing markers, and an expressive voice.
6. Calm background music that does not startle.
7. Edit with sync, captions and levels.
8. Thumbnail, titles and description.
9. Package file and the AI-content label.

The tools are not part of the skill: at run time it lists what each stage needs, detects what you have and asks you to choose.

## Source videos

This skill was learned from:


Method summarised in own words; the videos belong to their authors.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code) or Claude Cowork (the Claude desktop app)

## Install

**Option A: inside Claude Code** (type these in the chat box):

```
/plugin marketplace add lukeware-hub/skill-stickman-shorts
/plugin install skill-stickman-shorts@skill-stickman-shorts
```

**Option B: from a terminal:**

```
claude plugin marketplace add lukeware-hub/skill-stickman-shorts
claude plugin install skill-stickman-shorts@skill-stickman-shorts
```

**Option C: ask Claude.** Say: "install the skill-stickman-shorts plugin from the lukeware-hub/skill-stickman-shorts marketplace".
Claude runs the commands of option B.

**Option D: Claude desktop app / Cowork.** In the app's plugin settings, add the marketplace `lukeware-hub/skill-stickman-shorts` and install `skill-stickman-shorts`, or ask Claude there: "install the skill-stickman-shorts plugin from the lukeware-hub/skill-stickman-shorts marketplace". The exact menu path may change between app versions; if you do not find it, use the ask-Claude way.

Then **start a new Claude Code session** (or restart the app) so the skill is loaded. Check it with
`claude plugin list`: you should see `skill-stickman-shorts@skill-stickman-shorts`, status enabled.

## Use it

Ask Claude Code in your own words; the skill is chosen from its description. At run time it lists what each stage
needs, detects what you already have and asks you to choose the technology.

| You ask | What happens |
|---|---|
| "cria um vídeo de boneco de palito" | It asks the brief, proposes ten ideas, then builds story, cast, prompts and narration. |
| "stickman AI short, 30 seconds, free tools" | It plans three chained clips and asks which tools you want for each capability. |
| "canal dark animado, ideias de história" | It stops at ideation and gives ten ideas to pick from. |

## Limits

- It does not generate media itself; it writes the material and guides the tools you choose.
- It does not edit a video you already have or download videos.
- It cannot promise free credits or earnings; free tiers change.

## Examples seen in the source (may be outdated)

As seen in two videos from November 2026; these are examples, not requirements, and they may be outdated:

- Chatbots for the story and prompts: ChatGPT (also Gemini or Claude).
- Images and video clips: Google Flow (Omni Flash for video, Nano Banana for images).
- Narration: ElevenLabs.
- Music: Gemini's music option.
- Edit: CapCut (also Premiere or Final Cut).
- Per-stage examples (tools, settings, prompt patterns) are in `skills/stickman-shorts/references/examples.md`; the skill offers them as options at run time.
- Both videos gave away a ready-made master prompt (through a comment or a Hotmart page); this skill does not use them and writes its own.

## Update and uninstall

Update (then start a new session):

```
claude plugin marketplace update skill-stickman-shorts
claude plugin update skill-stickman-shorts@skill-stickman-shorts
```

Uninstall:

```
claude plugin uninstall skill-stickman-shorts@skill-stickman-shorts
claude plugin marketplace remove skill-stickman-shorts
```

## License

[MIT](LICENSE)
