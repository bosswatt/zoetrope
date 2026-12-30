# ZOETROPE

GIF → animated SVG or GIF89a Encoder

The SVG output uses pure SMIL opacity switching, no JavaScript in the SVG!

## How it works

Each frame of the input GIF is vectorized through a LINEFINDER detail cut (gated by the CHESHIRE text reader from APEX), producing geometry instead of pixels. The frames are stacked in one SVG and switched with SMIL `<animate>` opacity — the animation loops with no script and no runtime.

r3 adds a second output mode: GIF → ASCII GIF. Every frame is redrawn in type using a built-in 5×7 bitmap font and the ASCII RASTERIZER v2 brightness ramps, then written out by a built-in .

## What's in the repo

| File | What it does |
|---|---|
| `zoetrope.html` | The tool. GIF → animated SVG and GIF → ASCII GIF (r3) |
| `apex-cheshire.html` | APEX CHESHIRE r1 — raster-to-SVG vectorizer with SQUINT, LINEFINDER, MASCARA engines and BARNCAT/ALLEY CAT OCR. |
| `ascii-rasterizer.html` | ASCII RASTERIZER v2 — image-to-ASCII renderer. The rasterization engine behind r3's ASCII GIF output |

Every HTML file here runs standalone — open it directly in a browser. No server, no install, no packages.

## Usage

1. Download and open `zoetrope.html` in a browser (or visit the live site)
2. Drop a GIF onto the stage, or tap to pick one
3. Optionally crop and modify timing
4. Choose SVG output or ASCII GIF output
5. Download the result
   
## License

[Unlicense](https://unlicense.org) — public domain. See `LICENSE.txt`.

---

Scott Leonard · Boss Watt LLC · 2026
