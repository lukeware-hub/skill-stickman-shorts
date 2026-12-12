# Examples (suggestions, may be outdated)

Every entry is a suggestion, never a requirement. All are dated "as of 2026-12" and **may be outdated**: names, menus and free tiers change fast. Offer these as options (recommended first), the user decides, and say so if one looks outdated or unavailable. Entries marked "alternative" are extra options.

## Stage 1-2: Brief, ideation and story (text writer)

- As of 2026-12: a chatbot (ChatGPT; Gemini or Claude also work) set up as a creative director that asks one question at a time: duration (30 s to 10 min; about 30 s to 1 min works well), language, format (9:16), theme or "no character yet".
- Pattern: ten ideas listed, reply with a number, "more", or "refine idea N"; the chatbot then gives the story, titles and a description, and asks whether to approve the script, organise characters or adjust the story. Example idea shapes: "what if every lie made you smaller", "a backpack that steals gravity", "a vending machine that accepts memories", "a drawing that becomes real".
- Write your own creative-director prompt from the stage descriptions.
- Alternative: any capable chatbot.

## Stage 3: Cast and consistent character references (image generator)

- As of 2026-12: Google Flow in image mode, with its agent mode to generate all character sheets from several prompts at once (it may make more than three images; extra images are fine). Character sheets in 16:9. A variation (another outfit) can be tried and then dropped to keep the base look. Attach the chosen images back to the chatbot so it can write animation prompts for them.
- Prompt pattern: one prompt per character, "character sheet, 16:9, same simple 2D stickman style".
- Alternative: any image generator that keeps a character consistent from references.

## Stage 4: Clips chained by last frame (video generator)

- As of 2026-12, route A: Google Flow, video mode, "Ingredients" option, aspect 9:16, model Omni Flash 1.1, duration 10 s, outputs x1 (one generation, to save credits on a free account). Three 10 s clips for a 30 s video. Clip 1: paste prompt, generate. Next clips: open the previous clip, go to its final frame, click "save frame" (image icon), drag that frame in, paste the next prompt, generate. Download in order. A free account has limited credits that depend on the model.
- As of 2026-12, route B: Flow with the character images marked in the prompt (image 1 = first character, and so on), video, Omni Flash, 9:16, 10 s; repeat per scene, download all.
- Visual style: 3D-like backgrounds with 2D animated characters acting out exactly what the narrator says.
- Prompt pattern (forge advice): each prompt names characters, setting, actions in order, camera, style, says it continues the previous clip, and ends on a stated final pose.
- Alternative: any image-to-video generator with a start-image input; a frame can also be extracted with a video editor or a command such as `ffmpeg -sseof -0.1 -i clip.mp4 -frames:v 1 last.png`.

## Stage 5: Narration (text-to-speech)

- As of 2026-12: ElevenLabs text to speech, free quota; filter voices by language and accent (for example Portuguese, Brazil, young voice), paste the narration, enable the automatic emotion tags (delivery cues like whispering or fear), delete leftover time markers and chapter numbers from the text, generate; it returns two versions, keep the better, download.
- Alternative: another free voice generator.
- Words per clip: about 25 to 30 per 10 s (forge advice).

## Stage 6: Music

- As of 2026-12: Gemini's music option, short audio, instrumental, genre left empty (the description sets it), mysterious and curious mood, with "no explosions" so it does not startle. Trial and error until it fits.
- Alternative: a background sound made earlier, volume lowered under the voice, or a licensed track library.

## Stage 7: Edit

- As of 2026-12: CapCut (Adobe Premiere and Final Cut also work). Import clips and narration, order clips, put the narration on the timeline, listen and trim until it matches, lower music under the voice, raise the voice if needed. Auto captions with a simple template, reduced size to fit; export.
- Alternative: DaVinci Resolve or any editor with captions.

## Stage 8: Thumbnail, titles, description

- As of 2026-12: after the edit, ask the chatbot for a thumbnail prompt, five titles and a description (remove any promotional or community link and use the user's own). Thumbnail made in Google Flow image mode, 9:16, with an image model (for example Nano Banana): main character plus the giant key object.
- Alternative: have the titles and a description come with the script.

## Stage 9: Publishing

- Turn on the platform's altered or synthetic content label (YouTube, TikTok and others) and check each tool's commercial-use terms (forge advice).
