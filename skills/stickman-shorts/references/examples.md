# Examples seen in the sources (suggestions, may be outdated)

Every entry is a suggestion, never a requirement. "Seen in A" = <channel>, https://www.youtube.com/watch?v=<id> "Seen in B" = <channel>, https://www.youtube.com/watch?v=<id> All dated "as of 2026-12" and **may be outdated**: names, menus and free tiers change fast. Offer these as options (recommended first), the user decides, and say so if one looks outdated or unavailable. Entries marked "alternative" were not in the sources.

## Stage 1-2: Brief, ideation and story (text writer)

- Seen in A and B, as of 2026-12: a chatbot (ChatGPT in both; A says Gemini or Claude also work) loaded with a long "master prompt" that acts as a creative director and asks one question at a time: duration (A: 30 s to 10 min, chose 30 s; B: about 1 min), language, format (9:16), theme or "no character yet".
- Pattern seen: ten ideas listed, reply with a number, "more", or "refine idea N"; the chatbot then gives the story, titles and a description, and asks whether to approve the script, organise characters or adjust the story. Example idea shapes: "what if every lie made you smaller", "a backpack that steals gravity", "a vending machine that accepts memories", "a drawing that becomes real".
- Both videos handed out their master prompt through a comment or a download page; this skill does not use them. Write your own from the stage descriptions.
- Alternative: any capable chatbot.

## Stage 3: Cast and consistent character references (image generator)

- Seen in B, as of 2026-12: Google Flow in image mode, with its agent mode to generate all character sheets from several prompts at once (it made more than three images; extra images are fine). Character sheet on a plain light background in 16:9. A variation (another outfit) was asked for and then dropped to keep the base look. The chosen images were attached back to the chatbot so it could write animation prompts for them.
- Prompt pattern: one prompt per character, "character sheet, plain light background, 16:9, same simple 2D stickman style".
- Alternative: any image generator that keeps a character consistent from references.

## Stage 4: Clips chained by last frame (video generator)

- Seen in A, as of 2026-12: Google Flow, video mode, "Ingredients" option, aspect 9:16, model Omni Flash 1.1, duration 10 s, outputs x1 (one generation, to save credits on a free account). Three 10 s clips for a 30 s video. Clip 1: paste prompt, generate. Next clips: open the previous clip, go to its final frame, click "save frame" (image icon), drag that frame in, paste the next prompt, generate. Download in order. A free account has limited credits that depend on the model.
- Seen in B, as of 2026-12: Flow with the character images marked in the prompt (image 1 = first character, and so on), video, Omni Flash, 9:16, 10 s; repeat per scene, download all.
- Visual style seen in both: 3D-like backgrounds with 2D animated characters acting out exactly what the narrator says.
- Prompt pattern seen: each prompt names characters, setting, actions in order, camera, style, says it continues the previous clip, and ends on a stated final pose.
- Alternative: any image-to-video generator with a start-image input; a frame can also be extracted with a video editor or a command such as `ffmpeg -sseof -0.1 -i clip.mp4 -frames:v 1 last.png`.

## Stage 5: Narration (text-to-speech)

- Seen in A and B, as of 2026-12: ElevenLabs text to speech, free quota; filter voices by language and accent (B: Portuguese, Brazil, young voice), paste the narration, enable the automatic emotion tags (delivery cues like whispering or fear), delete leftover time markers and chapter numbers from the text, generate; it returns two versions, keep the better, download.
- Seen in A: another free voice generator can replace it.
- Words per clip: about 25 to 30 per 10 s (this skill's guidance, not stated in the sources).

## Stage 6: Music

- Seen in B, as of 2026-12: Gemini's music option, short audio, instrumental, genre left empty (the description sets it), mysterious and curious mood, with "no explosions" so it does not startle. Trial and error until it fits.
- Seen in A: a background sound made earlier, volume lowered under the voice.
- Alternative: a licensed track library.

## Stage 7: Edit

- Seen in A and B, as of 2026-12: CapCut (B also names Adobe Premiere and Final Cut). Import clips and narration, order clips, put the narration on the timeline, listen and trim until it matches, lower music under the voice, raise the voice if needed. A: auto captions, a template called "quick", reduced size to fit; export.
- Alternative: DaVinci Resolve or any editor with captions.

## Stage 8: Thumbnail, titles, description

- Seen in A, as of 2026-12: after the edit the chatbot was told "next" and returned a thumbnail prompt, five titles and a description (the description carried the author's community link: replace it with the user's own or remove it). Thumbnail made in Google Flow image mode, 9:16, with an image model (Nano Banana 2.1 in the video): main character plus the giant key object.
- Seen in B: titles and a description came with the script.

## Stage 9: Publishing

- Seen in the sources, as of 2026-12: nothing about the AI label. This skill adds it: turn on the platform's altered or synthetic content label (YouTube, TikTok and others) and check each tool's commercial-use terms.
