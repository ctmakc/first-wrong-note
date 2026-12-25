# The First Wrong Note

Short film, 1 min 6 s, December 2026. Watch: https://youtu.be/IITWNUuJctc

In a town where every song gets fixed before anyone can hear it go wrong, a young woman plays one crooked note on her father's old trumpet.

![Still from the film](still-elevenlabs-1920x1080.jpg)

The 1080p file is in [Releases](https://github.com/ctmakc/first-wrong-note/releases/tag/film-1.0).

## How it was made

The characters and the town are AI generated. AI agents worked on the storyboard, prompts and editing.

| Stage | Tool |
|---|---|
| Scenes with the woman and the boy, native sound | ElevenLabs Image & Video, Seedance 2.0 Mini |
| Aerial view, screen, choir, technician, crowd | ElevenLabs Image & Video, Veo 3.1 Lite |
| Score | ACE-Step 1.5 (open model, MIT license) |
| Upscale from 720p to 1080p | Real-ESRGAN |
| Cut and sound mix | ffmpeg and Python |

Two reference frames, one for the woman and one for the boy, come from our own earlier draft, made in CapCut Video Studio with Seedance 1.5 Pro and Nano Banana Pro. No shot of that draft is in this film. `first-wrong-note-1920x1080.jpg` is a still from that draft.
