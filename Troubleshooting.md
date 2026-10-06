# Troubleshooting

## ManimGL installation fails

Use:

```bash
setuptools<81
```

ManimGL depends on packaging behavior affected by newer setuptools releases.

## Unicode superscript causes rendering problems

ManimGL can be sensitive to some Unicode glyphs. Where required, use ASCII-style notation such as `a^2` in source text.

## OpenGL/X display errors

Run ManimGL through Xvfb and software rendering:

```bash
xvfb-run -a -s '-screen 0 1920x1080x24' env LIBGL_ALWAYS_SOFTWARE=1 ...
```

## Missing FFmpeg

Install FFmpeg on the rendering machine before running the pipeline.
