# Rendering

## Local rendering

The project uses ManimGL with a virtual X display.

The renderer targets **1920×1080** output.

Run:

```bash
./render.sh
```

The script:

1. Checks the ManimGL environment.
2. Starts Xvfb.
3. Renders the ManimGL scene.
4. Combines the rendered video and narration.
5. Produces `dist/pythagorean_theorem_v2.mp4`.

## Dependencies

Ubuntu packages:

- `libpango1.0-dev`
- `ffmpeg`
- `xvfb`

Python dependencies:

- ManimGL
- `setuptools<81`
