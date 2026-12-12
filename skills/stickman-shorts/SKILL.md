---
name: stickman-shorts
description: Use when the user wants to make a faceless AI animated short (stickman / 2D character story) with free tools: script and prompts via a chatbot, character images and clips in Google Flow, narration in ElevenLabs, music, CapCut edit, thumbnail and title ('cria um vídeo de boneco de palito', 'vídeo de stickman com IA', 'short animado com IA de graça', 'canal dark animado', 'roteiro e prompts para Google Flow').
---

# stickman-shorts

Make a faceless animated short (stickman or simple 2D characters) with free AI tools. Claude does the creative work (story, cast, prompts, narration, thumbnail, titles). The user does the clicking in Google Flow, ElevenLabs, a music tool and CapCut. Reply in the user's language.

## When to use

The user wants a short animated story video with no real person on camera, made with free tools. Not for downloading videos or editing an existing file.

## 1. Ask first (one multiple-choice question, recommended option first)

- Duration: 30 s to 1 min (recommended: 30 s = 3 clips, the cheapest in free credits; 1 min = 6 clips).
- Language of the story and narration.
- Theme: the user's own, or ten ideas for them to choose from (a number, "more", or "refine idea N"). Good ideas are one absurd situation that escalates and ends with a twist.

Format is vertical 9:16 unless the user says otherwise.

## 2. Write the package (Claude is the "master prompt")

Once the idea is chosen, produce, in this order, and let the user adjust the story and cast before the prompts:

1. **Story**: short beats, one clear escalation, a closing line. Number of clips = duration / 10 s.
2. **Cast**: each character with name, role and a fixed appearance (shape, colour, clothes, one distinctive trait). Keep it identical everywhere.
3. **Character image prompts**: one prompt per character, a character sheet on a plain light background in 16:9, same drawing style for all (for example simple 2D stickman look).
4. **Scenes in 10 s clips**: for each clip, an animation prompt that names the characters, the setting, the action in order, the camera and the style, and says what the clip must END on (the next clip starts from that last frame). Say that the story continues the previous clip. Keep 3D or realistic backgrounds consistent between clips.
5. **Narration script**: plain text, one continuous voice-over matching the clips, no time codes, no scene headings, no stage notes. About 25 to 30 spoken words per 10 s clip in most languages; shorter is safer than longer.
6. **Thumbnail prompt**: vertical 9:16, the main character and the story's key object, big and readable.
7. **Five title ideas** and one **description** (no link to the user's own channel unless they give one).

Save all of it into one Markdown file (suggest `stickman-<topic>.md` in the user's working folder) with a section per item, so every prompt can be copied. Tell the user the file is the whole package.

## 3. Guided manual steps (the user does them; give one step at a time if asked)

**Characters in Google Flow**
- New project, image mode, paste each character prompt (each as its own generation; the agent mode, if available, can make them all at once). Pick the best image for each, download them. If one needs a variation (another outfit), ask for it in Flow and decide whether to keep the base look; consistency matters more.

**Clips in Google Flow**
- Video mode, the "Ingredients" option, 9:16, 10 s, one output per generation.
- Clip 1: paste its prompt, attach the character images, generate.
- Next clips: open the previous clip, save its final frame as an image, use that frame (plus the character images if the tool allows) as the start of the next clip, paste the next prompt, generate. Download each clip, named 01, 02, 03 so the order is not lost.
- Rejected or odd clips: regenerate only that clip, then redo the clips after it if their start frame changed.

**Narration in ElevenLabs**
- Text to speech, filter voices by the story's language and accent, pick one that fits the tone, paste the narration script, turn on the automatic emotion tags if offered (they add delivery cues), and delete any leftover time markers or headings from the text before generating. It gives two takes: listen, keep the better, download.

**Music**
- In Gemini (music option) or any free music tool: short, instrumental, mysterious and curious ambient, calm, with "no explosions" or sudden hits so it does not startle or cover the voice. Try a few times until it fits.

**Edit in CapCut (or any editor)**
- Import clips and narration, place clips in order, add the narration, listen through and trim the narration or the clips until voice and picture match. Put the music underneath at a low volume (raise the voice a little if needed). Auto captions, choose a bold style and reduce its size to fit the screen. Export.

**Thumbnail**
- Flow image mode, 9:16, paste the thumbnail prompt, download the best one and upload it with the video.

## 4. Pitfalls

- Free credits are limited and depend on the model: say how many clips the plan costs before the user starts, and warn that retries use credits.
- Clip order and frame order: the last frame of clip N must be the first frame of clip N+1. A wrong frame breaks continuity.
- Narration longer than the clips: shorten the script before generating audio rather than speeding the voice up.
- Tool and model names (Google Flow, Omni Flash, Nano Banana, ElevenLabs, Gemini music, CapCut) change quickly and free tiers change. Tell the user to pick the current equivalent and not to trust any name here.
- Do not copy another channel's story or characters; the ideas must be original.
- Never invent claims about earnings or views.

## 5. Publishing

The video, voice and images are AI generated. Tell the user to turn on the platform's "altered or synthetic content" label when publishing (YouTube, TikTok and others ask for it) and to check each tool's terms for commercial use.

## Source video


The videos' own master prompts were not shown on screen; this skill authors its own.
