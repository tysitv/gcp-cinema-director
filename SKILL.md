---
name: gcp-cinema-director
description: "Photorealistic cinema pipeline that runs entirely on Google Cloud (Vertex AI) instead of Higgsfield. Maps the Banana Pro / Cinema Worldbuilder prompt-craft onto GCP-native models: Nano Banana Pro (gemini-3-pro-image-preview) for stills and Veo 3.1 (veo-3.1-generate-001 / -fast) for motion. Ships the anti-plastic cinema stack, flat-plate character locks, write-the-visible discipline, the FOV degree table, and runnable google-genai code so Claude can generate stills and video directly from a Vertex project — no third-party UI, no manual paste. Use whenever a user wants cinematic images or video generated on their own GCP / Vertex AI, mentions Nano Banana / Nano Banana Pro / Gemini image / Imagen / Veo, or wants the Higgsfield prompt skills adapted to run on Google Cloud."
---

# GCP Cinema Director

The Higgsfield prompt-craft, re-homed on Google Cloud. Everything here runs from a
Vertex AI project via the `google-genai` SDK — Claude writes the locked prompt and
calls the model directly. No Higgsfield account, no Seedance, no Soul Cinema, no
copy-paste-into-a-UI step.

**The core idea:** the *prompt grammar* is the asset, and it is model-agnostic. The
tools change (Higgsfield → Vertex), the craft does not. This file carries the craft
plus the GCP wiring.

---

## MODEL MAP — WHAT RUNS WHERE

| Craft role | Higgsfield name | GCP model (use this) | Notes |
|---|---|---|---|
| Photoreal stills, character locks, scene plates | Nano Banana Pro / Banana Pro | **`gemini-3-pro-image-preview`** | Location `global`. Best-in-class prompt adherence + text. |
| Cheaper / faster stills | Nano Banana | `gemini-2.5-flash-image` | Lower fidelity; fine for iteration. |
| Motion / video | Seedance | **`veo-3.1-generate-001`** (native audio) / **`veo-3.1-fast-generate-001`** (cheaper, silent B-roll) | Region `us-central1`. Writes to a GCS bucket. |

**Not available on GCP** (route their prompts to the models above instead):
Seedance (ByteDance), Soul Cinema, Higgsfield GPT-2. When a source skill says "run
this in Soul Cinema / Seedance," send the same locked prompt to Nano Banana Pro (for
a still) or Veo (for motion).

**Credit discipline (default posture):** generated video is the expensive, glitch-prone
path. Prefer **Nano Banana Pro stills with a slow push-in (ffmpeg zoompan)** and
**zero-credit stock footage** for generic cutaways. Reserve Veo for shots that genuinely
need in-frame motion (a face speaking, a car moving, water flowing).

---

## SETUP (ONE TIME PER MACHINE)

```bash
# 1. Install the SDK (Python 3.10+)
pip install google-genai

# 2. Authenticate Application Default Credentials
gcloud auth application-default login

# 3. Set your project + enable Vertex AI
gcloud config set project YOUR_PROJECT_ID
gcloud services enable aiplatform.googleapis.com

# 4. (Veo only) a GCS bucket for video output
gcloud storage buckets create gs://YOUR_BUCKET --location=us-central1
```

Verify access before generating:
```bash
gcloud auth application-default print-access-token >/dev/null && echo "ADC OK"
```

---

## STILLS — NANO BANANA PRO (gemini-3-pro-image-preview)

Verified working call. Save as `gen_image.py`, edit `PROJECT` and `PROMPT`, run.

```python
from pathlib import Path
from google import genai
from google.genai import types

PROJECT = "YOUR_PROJECT_ID"
OUT = Path("out.png")

client = genai.Client(vertexai=True, project=PROJECT, location="global")

resp = client.models.generate_content(
    model="gemini-3-pro-image-preview",
    contents=PROMPT,                       # the locked prompt — see grammar below
    config=types.GenerateContentConfig(
        response_modalities=["IMAGE"],
        image_config=types.ImageConfig(aspect_ratio="16:9"),  # 1:1 9:16 4:3 3:4 21:9
    ),
)

for part in resp.candidates[0].content.parts:
    if getattr(part, "inline_data", None) and part.inline_data.data:
        OUT.write_bytes(part.inline_data.data)
        print("SAVED", OUT, len(part.inline_data.data), "bytes")
```

**Reference-guided edit / character consistency:** pass a prior image plus text in
`contents` to hold identity across shots:
```python
ref = types.Part.from_bytes(data=Path("character_lock.png").read_bytes(), mime_type="image/png")
contents=[ref, "Same woman as the reference, now in a rain-soaked city street at night. " + CINEMA_STACK]
```

---

## MOTION — VEO 3.1 (veo-3.1-generate-001 / -fast)

Verified working pattern. Veo is async: kick off, poll, then copy the result out of GCS.

```python
import time, subprocess
from pathlib import Path
from google import genai
from google.genai import types

PROJECT   = "YOUR_PROJECT_ID"
OUT_GCS   = "gs://YOUR_BUCKET/veo_out/"
OUT_LOCAL = Path("shot.mp4")

client = genai.Client(vertexai=True, project=PROJECT, location="us-central1")

op = client.models.generate_videos(
    model="veo-3.1-fast-generate-001",     # -fast = cheaper, silent B-roll (no faces)
    prompt=PROMPT,                          # Cinema Worldbuilder grammar (see below)
    config=types.GenerateVideosConfig(
        aspect_ratio="16:9",                # or 9:16
        duration_seconds=8,
        output_gcs_uri=OUT_GCS,
        person_generation="allow_adult",
        generate_audio=False,               # True on veo-3.1-generate-001 for native audio
    ),
)
while not op.done:
    time.sleep(12)
    op = client.operations.get(op)

uri = op.result.generated_videos[0].video.uri
subprocess.run(["gcloud", "storage", "cp", uri, str(OUT_LOCAL)], check=True)
print("SAVED", OUT_LOCAL)
```

**Image-to-video** (animate a Nano Banana Pro still — the recommended way to keep a
locked look in motion): pass the still as the `image` arg on `generate_videos`.

---

## THE PROMPT GRAMMAR (THE ACTUAL CRAFT)

Five principles carry 90% of the quality. They apply to both stills and video.

### 1. Write the visible
The model renders what it can *see and count*. Mood words evaporate. Convert every
abstraction into a physical action, a measurable value, or a specific object.
- ❌ "she looks stressed" → ✅ "shoulders lift, jaw sets, exhales through the nose, eyes fix on the door"
- ❌ "fast chase" → ✅ "motorcycle carves through traffic at 110 km/h, rider's knee out on the turn-in"
- ❌ "huge creature" → ✅ "stands as tall as three humans on each other's shoulders"
- Speeds in **km/h**, atmosphere in **% density + meters visibility**, scale by **stacking humans**, direction always **from the camera** (screen-left).

### 2. Positive phrasing
State what happens, not what shouldn't — the model rounds toward any noun it sees.
- ❌ "no camera shake" → ✅ "locked-off tripod, frame edges rock-steady"
- ❌ "don't change the outfit" → ✅ "wardrobe identical to reference across the full runtime"
- Sanctioned exceptions: the on-screen-text suppression line, the anti-plastic/specular-kill phrasings, and "no music, no dialogue" in an audio spec.

### 3. The FOV degree table (lens anchor)
Name the field of view in **degrees** — models treat a degree number as a hard anchor;
millimeters read as a loose suggestion. Write `47° (50mm)`, never mm alone, never an
off-ladder value.

| FOV | mm | Use for |
|---|---|---|
| 107° | 14–16 | vast interior, epic establishing |
| 84° | 20–24 | full-body group blocking, environment |
| 63° | 28–35 | reportage, walking-alongside, doc feel |
| 47° | 40–50 | neutral medium, dialogue two-shot |
| 29° | 75–85 | isolated bust, tight coverage |
| 18° | 100–135 | identity-hold close-up, held emotion |
| 12° | 180–200 | hand insert, object, jewelry, texture |
| 8° | 300–400 | long-lens observation, "someone is watching" |

### 4. The anti-plastic cinema stack (append to most prompts)
This closing block is what kills the AI-render tell. Paste it (trimmed to the shot) at
the end of any scene or character-in-environment prompt. Store it as `CINEMA_STACK`:

```
Real human skin captured on a real cinema camera — peach fuzz catching light along the
jawline and hairline, real natural pore texture soft, fine and even (never blemishes,
acne, enlarged or rough pores, never harsh clinical macro), subsurface scattering at the
ear edges, nostrils and eye sockets with warm undertone bleed reading as semi-translucent
biology, never opaque plastic. No retouching, no skin smoothing, no waxy AI render, no
glass-skin, no highlighter glow — fine flattering even skin that always looks good. Hair
rendered strand by strand with realistic flyaways and baby hairs, physics responding to
the scene — wind lifts it, stillness lets it settle. Fabric with real weave, weight and
drape. Vintage 2x anamorphic lens character at a wide aperture — oval bokeh, a gentle
horizontal squeeze on out-of-focus highlights, soft frame-edge falloff, light diffusion
bloom lifting highlights into a soft halation, subtle horizontal streak flares on point
lights. Shallow depth of field with strong foreground-to-background separation. True
atmospheric perspective — visible haze and air density between planes, distant elements
softer, desaturated and lower-contrast than the foreground so the frame reads as real
photographed depth, never a flat backdrop. Key light wrapping the subject with physically
accurate shadow falloff into the neck, jaw, nostril and lip — soft transitions, never hard
edges. Highlights rolled off gently in a filmic curve, never clipping to pure white; lifted
blacks that stay open, never crushed — wide dynamic range holding full shadow and highlight
detail. Color-negative motion-picture film look baked in, fine theatrical 35mm grain across
the whole frame. No HDR overprocessing, no digital oversharpening, no plastic skin, no
uniformly-lit flat staging. Photographed not generated, captured on a real camera by a real
cinematographer on a real set.
```

For **pure environment plates (no people):** drop the skin/hair/subsurface lines; keep
lens character, atmospheric perspective, light physics, filmic curve, grain, and the
closing "photographed not generated" clause. The strongest single phrases are
*"atmospheric perspective with visible haze and air density between planes"* and
*"photographed not generated, captured on a real camera."*

### 5. The flat-plate character lock (build a reusable reference FIRST)
Before any styled scene, lock a character on a **flat 18% gray seamless** with
**shadowless light** — this reference carries identity into every later shot and bakes in
*zero* lighting information (so it never fights the scene's real light). Do NOT append the
cinema stack to a lock plate — use this flat close instead:

```
Background is an even 18% neutral gray seamless, completely flat — one uniform value
corner to corner, no seam, no gradient, no hotspot, no vignette, no falloff. Relight from
scratch: completely flat shadowless illumination — one huge soft frontal source at camera
position, matched equal fill from left, right, above and below, both sides of the face at
identical brightness. No key-and-fill ratio, no shadow side, no nose or under-chin shadow,
no rim, no hair light, no kicker, no specular hotspot. Zero shadow cast on the background,
no contact shadow, no ambient occlusion. Extremely low contrast, even, milky, catalogue-
flat. Form described by bone structure, hair strands and fabric folds alone, not by light.
Skin reads matte and velvety — no shine on forehead, nose, cheekbones or chin. Skin at its
true natural tone, wardrobe at its true color, warmth preserved, never washed-out or
cool-shifted by the gray. Real peach fuzz at the jaw and hairline, real soft fine even pore
texture, subsurface scattering, never plastic, never waxy, never harsh. Photographed on a
50mm prime, even sharpness, soft natural film grain. Photographed not generated.
```
Then reuse that PNG as a reference image (see the reference-guided edit snippet) for every
styled scene. Vary one thing at a time (pose, framing, lighting, wardrobe); never re-roll
the face.

---

## VIDEO PROMPT STRUCTURE (for Veo, from Cinema Worldbuilder)

For a motion shot, structure the prompt as labeled beats. Trust an input image/reference
for identity; the text names only what it can't carry (state changes, motion, camera).

```
Scene & Mood: [what the moment IS, as observable action]
Frame Map: [where each subject sits — left/center/right third, fore/mid/background]
Subject Lock: [orientation, pose, state via muscle cues, gaze, contact points; "face,
              hair, wardrobe and silhouette identical throughout"]
Movement: [character motion with per-beat timing + speeds in km/h; then micro-motion
          (breath, hair, fabric); then environmental (rain/dust/haze in %); one idea per shot]
Last Frame: [exact closing composition; "no on-screen text, no captions, no rendered text"]
World Plate: [location, time, weather, set dressing, atmosphere in % + meters]
Sound Bed: [diegetic only — specific sounds; "no music, no dialogue except what is spoken
           in frame"]  (only if generate_audio=True)
Camera Capture: [FOV° (mm) + anamorphic/spherical + movement + film stock + grade + fps + runtime]
```
Keep single-shot prompts ~280–400 words. One dominant action per shot — if there are two,
make two shots and hard-cut in the edit.

---

## ASSEMBLY (ffmpeg)

- **Still → moving shot:** `zoompan` slow push-in over the clip's duration turns a Nano
  Banana Pro still into a smooth cinematic beat (no Veo credits, no motion glitch).
- **Audio uniformity law:** when concatenating segments, every segment MUST share identical
  audio params (`-ar 48000 -ac 2 -c:a aac`) or the concat demuxer silently corrupts audio
  from the first mismatch onward.
- **Edge-zoom to hide artifacts:** `scale=iw*1.06:ih*1.06,crop=W:H` trims unstable frame
  corners on generated video.
- **On-screen text:** render as PNG cards/overlays (PIL) and composite — more reliable and
  legible than in-model text for lower-thirds and title cards.

---

## QUICK-START CHECKLIST

1. `pip install google-genai`; `gcloud auth application-default login`; set project.
2. Decide per shot: **stock** (generic cutaway) → **still** (Nano Banana Pro + push-in) →
   **Veo** (only if it must move). Cheapest sufficient option wins.
3. Lock recurring characters once on the flat 18% gray plate; reuse the PNG as a reference.
4. Write every prompt with: write-the-visible, positive phrasing, an FOV° from the table,
   and the cinema stack (or the environment-plate trim) at the close.
5. Generate with the code above; assemble with ffmpeg (mind the audio-uniformity law).
