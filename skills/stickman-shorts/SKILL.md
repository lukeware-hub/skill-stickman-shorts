---
name: stickman-shorts
description: Use when the user wants to make a faceless animated story short (stickman or simple 2D characters, no person on camera): story, cast, consistent characters, short clips, narration, music, edit, thumbnail and titles ('cria um vídeo de boneco de palito', 'vídeo de stickman com IA', 'short animado com IA', 'canal dark animado').
---

# stickman-shorts

## What the agent learns

After this skill the agent can guide a person, from an empty page to a published file, through making a faceless animated story short (stickman or simple 2D characters over 3D-like backgrounds, acting out exactly what the narrator says) with a story that escalates to a twist (forge advice), a cast that looks the same in every shot, short clips joined into one continuous story (chained from the last frame, or regenerated from numbered character images), an expressive narration, a calm music bed, an edit, a thumbnail, titles, a description and the AI-content label, using whatever tools the person has.

## When to use

- The person wants a short animated story video with no real person on camera (a "dark channel" style).
- Not for downloading videos, editing a file they already have, or live-action footage.
- Reply in the person's language. Default format is vertical 9:16 unless they say otherwise.

## Method

Bullets marked "(forge advice)" are not from the videos. Run the stages in order and let the person adjust the story and the cast before anything is generated. Every stage names the capability it needs; the tool is picked in "Choosing the technology (at run time)".

### Stage 1: Brief

- Goal: fix the few choices that shape everything else.
- Input: the person's wishes.
- Output: duration, language, format, theme (own idea or a shortlist), plus the clip count (duration divided by the clip length).
- Capability needed: none (a conversation).
- Agent does: asks the brief questions as one multiple-choice question with a recommendation, computes the clip count and states it.
- Person does: answers the brief; picks a theme or asks for a shortlist.
- If no tool is available: ask in plain chat and wait for the answers.
- Quality checks: ask once, as multiple choice with a recommendation (forge advice). Recommend the shortest duration when generation credits are limited, because each extra clip costs retries (forge advice). State how many clips the plan needs before starting.

### Stage 2: Ideation and story

- Goal: one story that holds attention to the last second.
- Input: the brief.
- Output: ten short ideas to pick from (a number, "more", or "refine idea N"), then the chosen story as short beats with one absurd or emotional situation, one clear escalation, a twist and a closing line (twist and closing line are forge advice).
- Capability needed: a text writer (language model).
- Agent does: writes the ten ideas and then the full story beats itself, and revises on request.
- Person does: picks an idea number or asks for changes, and approves the story.
- If no tool is available: write the text in the chat; nothing else is needed.
- Quality checks: the idea is original and not copied from another channel (forge advice); every beat can be drawn in one image (forge advice); no invented claims about money or views (forge advice); the person approves the story before the cast.

### Stage 3: Cast and consistent character references

- Goal: the same character in every shot.
- Input: the approved story.
- Output: for each character a name, role (forge advice) and fixed appearance (shape, colour, clothes, one distinctive trait (forge advice)), and one reference image each, made as a character sheet (the videos did this), one drawing style for all.
- Capability needed: an image generator, ideally one that can make several images from one request, and that accepts reference images later.
- Agent does: writes the cast sheet and the image prompts, and, if it can reach an image generator (browser, MCP, connector, local tool), runs them, saves the images to files and proposes the best per character.
- Person does: signs in or pays for the generator if needed, and approves the cast.
- If no tool is available: give the copy-ready image prompts and ask the person to generate and share the images.
- Quality checks: pick the best image per character; keep the base look even if a variation is tempting; check that no character drifts in style from the others (forge advice); the person approves the cast.

### Stage 4: Scene split into short clips

- Goal: a story told in clips short enough for the generator, joined without a visible jump, in the look the videos used: simple 2D characters over 3D-like backgrounds, the characters acting out exactly what the narrator says.
- Input: the story and the approved cast reference images.
- Output: first a clip split (which part of the story goes in which clip), which the person approves; then one animation prompt per clip, each naming the characters, the setting and the actions in order; in forge advice, also the camera and the style, a note that it continues the previous clip, and what the clip must END on.
- Capability needed: a prompt writer (language model); a video generator that turns text plus reference images, and a start image, into a clip of about ten seconds, vertical.
- Agent does: writes every clip prompt, and, if it can reach a video generator, submits them in order and, for continuity route A, extracts the last frame of each clip with any tool it has and feeds it to the next clip; for route B it attaches the numbered character images to every clip; it names the files in order.
- Person does: signs in, pays credits, and approves each clip.
- If no tool is available: give the numbered prompts and the rule for the chosen continuity route (saving the last frame, or attaching the numbered images), and guide the person clip by clip.
- Quality checks: the person approves the clip split before any prompt is written. Present two continuity options and recommend one together with the person: (A) chain each clip from the previous clip's last frame (save that frame as an image and use it as the start, with the character references if the tool takes them); (B) regenerate each clip from the approved character images attached to the request and referenced by number in every clip prompt (image 1 = the first character, and so on). Keep the background style the same across clips (forge advice). Name the files in order (01, 02, 03). Regenerate only a bad clip (forge advice); with route A, then redo the clips after it, because their start frame changed.

### Stage 5: Narration script and voice

- Goal: one continuous, believable voice-over over the picture.
- Input: the clip list.
- Output: plain narration text and one audio file.
- Capability needed: a text-to-speech engine with a voice in the story's language and accent, preferably with expressive delivery.
- Agent does: writes the clean narration text, and, if it can reach a text-to-speech engine, generates the takes and saves them as files.
- Person does: signs in or pays for the voice tool, listens and picks the take.
- If no tool is available: give the narration text ready to paste and guide the person in the chosen tool.
- Quality checks: no time codes, scene headings, stage notes or numbers left in the text; about 25 to 30 spoken words per ten-second clip, shorter is safer (forge advice); shorten the script instead of speeding the voice up (forge advice); choose a voice that fits the tone; turn on delivery cues if the tool offers them; generate, listen to the takes and keep the better one.

### Stage 6: Background music

- Goal: atmosphere that holds curiosity without covering the voice.
- Input: the story's mood.
- Output: a short instrumental track.
- Capability needed: a music generator or a licensed track library.
- Agent does: writes the music prompt, and, if it can reach a music generator, generates a few tracks and saves them.
- Person does: signs in, listens, picks the track and confirms the licence.
- If no tool is available: give the music prompt and the licence reminder.
- Quality checks: instrumental, calm, mysterious or curious as the story needs; ask for no explosions or sudden hits so nothing startles; try a few times until it fits; check the licence allows publishing (forge advice).

### Stage 7: Edit, sync, captions and levels

- Goal: picture, voice and music that feel like one piece.
- Input: the clips in order, the narration, the music.
- Output: the finished vertical video file.
- Capability needed: a video editor (timeline, captions, export).
- Agent does: if it can run a video editor or command-line tools, assembles clips, narration, music and captions and exports the file; it writes the caption text and the edit instructions in every case.
- Person does: reviews the result, and does the editing in a graphical editor the agent cannot drive.
- If no tool is available: give a numbered edit checklist (order, trims, levels, captions, export) for the person to follow.
- Quality checks: clips in order; trim narration or clips until voice and picture match, and listen through to the end; music well under the voice (raise the voice a little if needed); captions generated automatically in a compact template, size reduced to fit the screen; the last clip ends on the story's closing line (forge advice); export at the target format.

### Stage 8: Thumbnail, titles and description

- Goal: a package people click on.
- Input: the story and the main character.
- Output: one thumbnail image (vertical), five title ideas, one description.
- Capability needed: an image generator and a text writer.
- Agent does: writes the thumbnail prompt, five titles and the description, and, if it can reach an image generator, makes the thumbnail.
- Person does: picks the title and approves the thumbnail.
- If no tool is available: give the prompt and the texts ready to paste.
- Quality checks: the thumbnail shows the main character and the story's key object, big and readable (forge advice); titles are honest to the story (forge advice); the description holds no link to the person's own channel unless they give one (forge advice).

### Stage 9: Package file and AI-content label

- Goal: nothing is lost and the content is disclosed.
- Input: everything above.
- Output: one Markdown file with a section per item (story, cast, every prompt, narration, music prompt, thumbnail prompt, titles, description) so each prompt can be copied (forge advice: the videos made no package file); a reminder about the label.
- Capability needed: none.
- Agent does: writes the whole package Markdown file to disk (or in the chat if it has no file access) (forge advice) and states the label reminder.
- Person does: turns on the label when publishing and checks each tool's terms.
- If no tool is available: paste the package in the chat for the person to save.
- Quality checks: the person is told to turn on the platform's "altered or synthetic content" label when publishing, and to check each tool's terms for commercial use (forge advice).

## Choosing the technology (at run time)

Decide the tools with the person, never assume them.

1. List the capabilities the stages need: text writer; image generator (with several outputs and reference images); video generator (text and reference images to a ten-second vertical clip, start from an image, enough free or paid credits); text-to-speech with an expressive voice in the story's language; music generator or licensed library; video editor with captions; a way to save the last frame of a clip.
2. Detect what the person already has or uses: ask, and check what is installed or logged in when that is possible. Prefer tools with a free tier when the person wants to spend nothing.
3. For each capability, offer the options as one multiple-choice question: the recommended one first with the reason (fits what they have, free allowance, quality, effort), then at most two others. The person decides.
4. If a capability has no option the person can use, say so, and offer a manual route or a different stage order instead of inventing a workaround.
5. Read `references/examples.md` (next to this file) and suggest the paths it lists for each capability as options, recommended first. Those examples are dated and may be outdated: the person decides, and if an example looks outdated or unavailable, say so and offer a current alternative.
6. Tell the person that tools and free tiers change quickly, and record the final choices at the top of the package file.

The agent writes all the creative text, the package file and every prompt, and drives any tool it has access to (files, browser, MCP, connectors); the person does only what the agent cannot, such as signing in, paying and approving.

## Quality checks

- The story has one escalation and a twist (forge advice), and is original (forge advice).
- Every character looks the same in every clip.
- Route A: last frame of clip N equals the first frame of clip N+1. Route B: every clip prompt references the same numbered character images. Either way, no visible jump at the join.
- Narration length fits the total clip length; it has no markers or notes.
- Music never covers the voice and has no sudden hit.
- Captions are readable inside the screen; the file has the target format and the right order.
- The AI-content label and the licence terms were mentioned (forge advice).

## Pitfalls

- Free credits are limited and depend on the generator; retries spend them. Say the cost of the plan up front.
- Wrong clip order or a wrong start frame (route A), or wrong image numbers in the prompt (route B), breaks continuity.
- Narration longer than the picture: shorten the text first.
- Leftover time codes or headings in the narration text get read aloud or break the delivery.
- A character that changes outfit or style between clips: keep the base look.
- Copying another channel's story or characters; ideas must be original (forge advice).
- Inventing earnings or view claims (forge advice).
- Trusting any tool name or free tier as current: confirm with the person.

## Sources


Method summarised in own words; the videos belong to their authors. The videos' own master prompts were not shown on screen; this skill authors its own.
