# skill-stickman-shorts

English | [Português](README.pt-BR.md)

A Claude Code plugin with one skill, `stickman-shorts`.

Makes a faceless AI animated short (stickman or simple 2D characters) with free tools. Claude writes the story, the cast, the character and clip prompts, the narration, the thumbnail prompt, five titles and a description, and saves it all in one Markdown file. Then it guides you through the manual steps in Google Flow, ElevenLabs, a music tool and CapCut.

## Source videos

This skill was learned from two videos (it writes its own prompts; the creators' master prompts were not shown):


## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code)
- Free accounts of the tools you will use by hand: Google Flow (character images and clips), ElevenLabs (narration), Gemini or another music tool, and CapCut or any video editor.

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

Then **start a new Claude Code session** (or restart the app) so the skill is loaded. Check it with
`claude plugin list`: you should see `skill-stickman-shorts@skill-stickman-shorts`, status enabled.

## Use it

Ask Claude Code in your own words; the skill is chosen from its description. Examples:

- "faz um short de boneco de palito sobre a história do Egito"
- "cria um vídeo animado de stickman com IA grátis"
- "roteiro e prompts para Google Flow de um canal dark animado"

Claude asks the duration (30 s to 1 min), the language and the theme (or offers 10 ideas), writes the package, then walks you through the tools.

## Limits

- Claude does not generate the video itself: you run Google Flow, ElevenLabs and CapCut by hand.
- Free credits and tool or model names (Omni Flash, Nano Banana, etc.) change often; use the current equivalent.
- Everything produced is AI generated: mark it as synthetic or altered content when you publish.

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
