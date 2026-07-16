# GCP Cinema Director

A Claude skill that runs a **photorealistic cinema pipeline entirely on Google Cloud
(Vertex AI)** — no Higgsfield, no third-party UI, no copy-paste. Claude writes the locked
prompt and calls the models directly:

- **Stills** → Nano Banana Pro (`gemini-3-pro-image-preview`)
- **Motion** → Veo 3.1 (`veo-3.1-generate-001` / `-fast`)

It packages the transferable prompt-craft (the anti-plastic cinema stack, flat-plate
character locks, write-the-visible discipline, the FOV degree table) plus runnable
`google-genai` code, so any Claude user with a Vertex project can generate Higgsfield-grade
output on their own GCP.

---

## What's in this folder

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — model map, setup, runnable code, and the full prompt grammar. |
| `README.md` | This file — how to install and share. |

---

## Prerequisites

- A **Google Cloud project** with billing enabled and the **Vertex AI API** turned on.
- Access to the image/video models (`gemini-3-pro-image-preview`, `veo-3.1-*`). These are
  preview/allowlisted — request access in the Vertex AI console if a call returns a
  permission error.
- **Python 3.10+** and the **gcloud CLI** installed.
- `pip install google-genai`

---

## Install (Claude Code / Claude Desktop)

The skill lives in your Claude skills directory. Pick the scope you want:

**Personal (all your projects):**
```bash
mkdir -p ~/.claude/skills/gcp-cinema-director
cp SKILL.md ~/.claude/skills/gcp-cinema-director/SKILL.md
```

**Project-local (checked into a repo, shared with a team):**
```bash
mkdir -p .claude/skills/gcp-cinema-director
cp SKILL.md .claude/skills/gcp-cinema-director/SKILL.md
```

Restart Claude (or reload the skills list) and it appears as `gcp-cinema-director`.
Newly added skills sometimes only show up in the `/`-menu after a reload.

---

## First-run setup (once per machine)

```bash
# 1. SDK
pip install google-genai

# 2. Authenticate Application Default Credentials
gcloud auth application-default login

# 3. Point at your project + enable Vertex AI
gcloud config set project YOUR_PROJECT_ID
gcloud services enable aiplatform.googleapis.com

# 4. (Veo/video only) an output bucket
gcloud storage buckets create gs://YOUR_BUCKET --location=us-central1

# 5. Verify access
gcloud auth application-default print-access-token >/dev/null && echo "ADC OK"
```

---

## Quick test

Ask Claude: *"Using the gcp-cinema-director skill, generate a cinematic 16:9 still of an
empty rain-streaked city street at dawn."* Or run the stills snippet from `SKILL.md`
directly — set `PROJECT` to your project ID and run it:

```bash
python gen_image.py   # writes out.png
```

If you get an image, the pipeline is wired. If you get a `403 / permission` error, request
model access in the Vertex AI console; if `ADC` fails, re-run step 2 above.

---

## Configuration you'll edit

Everything project-specific is a placeholder in `SKILL.md`:

- `YOUR_PROJECT_ID` — your GCP project.
- `YOUR_BUCKET` — a GCS bucket in `us-central1` (Veo output only).
- Regions are pinned: stills use location `global`, Veo uses `us-central1`.

No API keys are stored in the files — auth is handled by `gcloud` ADC.

---

## Sharing this skill

It's fully generic (no personal project IDs, credentials, or content). To share, just send
the whole `gcp-cinema-director/` folder — or zip it:

```bash
cd .. && zip -r gcp-cinema-director.zip gcp-cinema-director
```

The recipient drops the folder into their `~/.claude/skills/` (or `.claude/skills/`),
runs the first-run setup with their own project, and they're live.

---

## Notes & limits

- **Credit discipline:** generated video is the expensive, glitch-prone path. The skill
  defaults to *stock → still (with an ffmpeg push-in) → Veo*, cheapest sufficient option
  first. Reserve Veo for shots that genuinely need in-frame motion.
- **Not on GCP:** Seedance (ByteDance), Soul Cinema, and Higgsfield GPT-2 are proprietary
  to Higgsfield. The skill routes those prompts to the Google-native models instead — the
  prompt-craft transfers, the vendor doesn't.
- **Model names change:** `-preview` models get renamed/promoted over time. If a model ID
  stops resolving, check the current Vertex AI model garden and update the ID in `SKILL.md`.
```
