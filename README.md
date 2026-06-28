# Proofly.ai

AI-assisted media authenticity triage for journalism teams. Reporters upload an
image, audio, or video file they received from a third party; an agent gives a
fast first read — **authentic / suspicious / likely_tampered / inconclusive** —
with a confidence score, a plain-language explanation, and specific red flags,
so a human fact-checker knows what to look at first instead of staring at every
file cold.

This is a **triage signal**, not a forensic lab report — the app and agent both
say so. It does not replace ELA/PRNU/spectral analysis tools for a published
finding.

## Resources

- **Table `submissions`** (shared) — one row per uploaded file: `file_name`,
  `file_path`, `media_type` (image/audio/video), `submitted_by_name`,
  `source_note`, `status` (new → analyzing → complete/error), `verdict`,
  `confidence`, `explanation`, `red_flags` (JSON array), `reviewer_notes`.
- **Agent `forensics-agent`** — wakes on new submissions, inspects the file
  (views images directly via `view_image`; reasons from metadata for
  audio/video, attempting a frame grab with `ffmpeg` for video when available),
  and writes the verdict back to the row. `POD` + `WORKSPACE_CLI` toolsets;
  grants: `submissions:read,write`, `/inbox:read`.
- **Schedule `analyze-on-upload`** — `DATASTORE` trigger on `submissions`
  `INSERT` → `forensics-agent`. This is the reactive pipeline: upload → row →
  agent runs automatically, no manual trigger needed.
- **Files `/inbox`** — shared folder all uploaded media lands in.
- **App `proofly-app`** (HTML, no build) — upload form, live queue, and a
  detail panel with the verdict, image preview, and red flags. Deployed at
  **https://proofly-app.apps.lemma.work**.

## Non-bundled setup

None — no connectors required. File bytes (`/inbox/*`) are uploaded separately
via `lemma files upload` (not part of the bundle); see `seed/` below.

## Seed

Two sample images were uploaded to `/inbox` and a `submissions` row created for
each (see `payloads/test-submission.json` and `payloads/seed-submission-2.json`
for the exact payloads used) so the app shows a live, non-empty queue with one
clearly-flagged "suspicious" verdict and one in-flight/authentic-leaning
submission. Re-run the same `lemma files upload` + `lemma records create`
pair with your own files to add more.

## Smoke test (what was verified)

1. `lemma records create submissions --file payloads/test-submission.json` (after
   uploading the referenced file to `/inbox`) → row appears with `status: new`.
2. The `analyze-on-upload` schedule fires (`lemma schedules get analyze-on-upload`
   → `last_fire_status: TRIGGERED`).
3. `forensics-agent` runs, sets `status: analyzing`, views the image, and writes
   back `status: complete` with a `verdict`, `confidence`, `explanation`, and
   `red_flags` — confirmed end-to-end against a real (non-corrupt) PNG.
4. The app at `proofly-app.apps.lemma.work` shows the queue, lets you upload a
   new file, and renders the detail panel including the image preview and red
   flags once analysis completes.

## Gotcha hit while building

A first test used a hand-crafted PNG with a corrupted IDAT checksum. The agent
correctly tried to `view_image` it anyway, and the **vision API itself returned
an HTTP 400** rather than a graceful "can't read this image" — i.e. a genuinely
broken/unrenderable file can crash the run rather than degrade to a low-confidence
verdict. Real camera/phone photos won't hit this, but if you see `FAILED` runs
with `model provider returned an error (HTTP 400)`, check the file isn't corrupt
before assuming the agent or grants are misconfigured.
