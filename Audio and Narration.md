# Audio and Narration

The final version uses neural text-to-speech for a natural educational narration.

## Pipeline

1. Write the narration in `narration.txt`.
2. Generate speech with an English neural voice.
3. Adjust narration timing to match the animation.
4. Add a very subtle background tone.
5. Mux the final audio with the rendered MP4 using FFmpeg.

The final audio is stored as:

`audio/final_audio.mp3`

The narration is intentionally concise so that the visuals carry most of the mathematical explanation.
