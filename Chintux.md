---
name: chintux
description: End-to-end 20-second vertical (9:16, 1080x1920, 60 FPS) beat-synced car edit video studio branded with Chintux fire-electric effects. Use whenever the user provides a car name and a WAV or audio track, or asks for a Chintux car edit, funk/phonk car edit, or beat-synced car YouTube Short or Reel.
---
# Chintux

Produces a polished 20-second vertical (`1080x1920`, `60 FPS`) beat-synced car edit synced to a user-provided audio file, using real web car photos, perspective-matched fire-electric logo thunder, a pitch-black car outline draw-in, clean beat-synced cuts, and a fire-electric "Chintux" outro.

## When to Use

- The user provides a car name (e.g., "BMW M4", "Porsche 911 GT3", "Nissan GT-R") and an audio/WAV file to make a car edit.
- The user asks for a "Chintux" car edit or a beat-synced funk/phonk car Short or Reel.
- The user wants to iterate on or re-render a Chintux car edit with a new car or new audio track.

## Inputs Required

Before starting, confirm both inputs are available:

- **Car name**: The exact make and model (e.g., BMW M4, Lamborghini Huracan).
- **Audio file**: A `.wav` (or `.mp3`/`.m4a`) track uploaded by the user.

If either input is missing, ask for it concisely before running any downloads or renders.

## Target Output Specs

- **Resolution**: `1080x1920` (9:16 vertical)
- **Frame rate**: `60 FPS`
- **Duration**: Exact `20.000s` (do not exceed or shorten unless the user explicitly asks)
- **Codec**: H.264 (`libx264`, `yuv420p`) + AAC stereo audio (`192k`) with brief fade-in (`0.06s`) and fade-out (`0.35s`)
- **Output path**: `artifacts/file_generation/ttl=63d/output/<CarName>_Chintux_20s.mp4`

## Workflow Steps

### 1. Analyze Audio Beats and Bass Drop

Run a Python script using `scipy` and `numpy` (do not assume `librosa` is installed) to detect sub-bass kick onsets and the strongest bass drop in the uploaded audio file.

- Select a `20.000s` audio slice where the main bass drop lands around `5.5s` to `6.2s` into the video. This gives enough buildup time for Act 1 while leaving ~11 seconds for the Act 2 beat-synced montage and ~3 seconds for Act 3.
- Export the exact `20.000s` audio clip via FFmpeg (`-t 20.000`) with a smooth `0.06s` fade-in and `0.35s` fade-out at the end.
- Record all kick/beat timestamps relative to the sliced 20-second timeline so every Act 2 photo cut locks directly to an audio beat.

### 2. Source Real High-Resolution Car Photos

Search the web (`google:search`) for 10 to 14 real, high-resolution, watermark-free photos of the requested car (prefer Pexels or Unsplash) and download them into `artifacts/file_generation/ttl=63d/intermediate/` using the required Google-Agent `User-Agent` header.

Ensure the photo set includes:

- **Emblem close-up**: At least 1 crisp photo clearly showing the car's real emblem/logo (used for the Act 1 intro and Act 3 outro zoom).
- **Dark hero front shot**: 1 dramatic dark-background front or three-quarter shot of the car (used to extract the clean Act 1 fire-electric car outline and reveal the real car on the bass drop).
- **Varied montage shots**: 8 to 12 diverse real angles (front, rear, headlights, wheel macro, night/dusk, side profile) for Act 2.

Crop all photos to `1080x1920` with subject-centered framing and apply light contrast/sharpening grading so every cut looks crisp and cohesive.

### 3. Fit and Verify the Exact Emblem Contour

Perspective-angled hood or grille emblems are rarely perfect circles; drawing a circular ring over an angled oval emblem creates an obvious visual mismatch.

- Isolate the real emblem in the 9:16 close-up frame and fit its exact contour using OpenCV (`cv2.fitEllipse` for circular/oval badges, or exact polygon/contour tracing for shields/crests).
- Save a debug verification image drawing the fitted contour over the cropped emblem and inspect it with `view_file` to confirm 0px alignment before rendering the full video.

### 4. Render the Exact 3-Act Structure (60 FPS)

Build and run a Python renderer (`cv2`, `numpy`, `PIL`, piping raw BGR frames into `ffmpeg`) using the fire-electric color palette: core BGR `(220, 250, 255)`, gold `(0, 205, 255)`, orange `(0, 92, 255)`, and red `(0, 22, 220)`.

Follow this exact 3-act sequence:

1. **Act 1 (0.00s to main bass drop, ~5.8s) - Logo Thunder to Car Outline (NO "Chintux" at start)**:
   - Open on the close-up of the real car emblem.
   - Animate blazing fire-electric golden thunder rotating smoothly around the exact fitted emblem perimeter with crackling lightning tendrils.
   - Transition to a pure pitch-black (`#000000`) background where thunder actively draws the fire-electric car outline of the hero car within **2 to 3 seconds** (target ~2.5s to 2.8s).
   - Pulse and charge the completed fire-electric outline with electric sparks leading directly into the bass drop.
   - Never display "Chintux" text during Act 1.

2. **Act 2 (Main bass drop to ~17.1s) - Outline-to-Real-Car Drop and Beat-Synced Edit**:
   - On the exact bass drop frame, seamlessly transform the drawn fire-electric outline into the real hero car photo with a punch-in zoom, flash, and beat shake.
   - Cut across the remaining real car photos strictly on the detected beat/kick timestamps with smooth velocity zooms, subtle beat-triggered shake, and brief flash accents.
   - Keep all middle cars completely clean with zero neon outlines and zero "Chintux" text.

3. **Act 3 (~17.1s to 20.00s) - Last Car Logo Zoom to Fire-Electric "Chintux" Outro**:
   - Show the final car photo, then smoothly zoom straight into its real car emblem.
   - Erupt with fire-electric thunder rotating tightly around the fitted emblem contour.
   - Animate the thunder cleanly into blazing fire-electric **"Chintux"** script handwriting on pure pitch black (use `/usr/share/fonts/truetype/remy-style-packs/DancingScript-Bold.ttf`, falling back to `/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf`), holding briefly and fading cleanly to black at `20.000s`.

### 5. Run Technical and Visual QC Before Delivery

Never deliver a render without verifying both technical specs and visual frames:

- Run `ffprobe` to verify `width=1080`, `height=1920`, `r_frame_rate=60/1`, `codec_name=h264`, `codec_name=aac`, and `duration=20.000000`.
- Generate a 16-frame QC contact sheet covering Act 1 emblem thunder, Act 1 outline draw-in, the bass-drop transition, multiple Act 2 beat cuts, and the Act 3 emblem zoom into "Chintux".
- Inspect the contact sheet with `view_file`. If the emblem ring mismatches, "Chintux" appears in Act 1, outlines leak onto middle cars, or the outro clips before finishing, fix the script and re-render.
- Present the verified MP4 using `google:show_file` and include the returned `[file-tag: ...]` in your response.

## Gotchas

- **Circular ring mismatch**: Never hardcode a circle over an angled car badge. Always fit the exact ellipse or contour with OpenCV and visually verify it before rendering.
- **Chintux placement**: Only reveal "Chintux" at the end of Act 3 after the last car's logo zoom and thunder burst. Do not put "Chintux" at the beginning.
- **Clean middle cuts**: Do not add neon/electric outlines to middle cars in Act 2. Only Act 1 draws the car outline before transforming into the real car.
- **No watermarked stock photos**: Visually check downloaded car photos and discard any image with stock watermarks or text overlays.
- **Exact duration**: Always clamp the FFmpeg output and audio slice to exact `20.000s` so the video does not drift or cut off the outro prematurely.
