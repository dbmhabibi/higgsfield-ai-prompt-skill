---
name: higgsfield-reel-recreate
description: "Recreate a reference reel (an Instagram / TikTok edit, a car or product video someone else made) with the USER'S OWN subject — their car, product, object — so it looks exactly like the real thing while keeping the reel's own cuts, transitions, motion and grade. Default: split the original into single shots, make one approved still per shot (GPT Image 2.6), edit each shot with Kling 3.0 Omni Edit using the still as the first reference, conform on the original's frames with its dissolves and flashes rebuilt, lock the paint colour, and lay the original audio on with the platform sting removed. Fallback when there is no usable footage: keyframe stills (GPT Image 2.6) animated as Seedance 2.5 start-frame clips. Use when the user says 'recreate this reel with my car', 'same edit but my product', 'replicate this video with my car', 'copy this video but use my photos', or uploads a reference video plus photos of their own subject. Also use before reaching for Genjutsu object replacement on a reel whose subject must stay true to real photos."
user-invocable: true
metadata:
  tags: [higgsfield, reel, recreate, remake, car, vehicle, product, keyframe, start-image, seedance-2-5, gpt-image-2-6, identity, edit, shot-list]
  version: 1.2.0
  updated: 2026-12-11
  parent: higgsfield
---

# Higgsfield Reel Recreate — Your Subject, Their Edit

## QUICK FACTS
*Routing aids — read the linked sections for the full rules. Evidence is one field run (2026-12-11, a 12.3s parking-garage car reel); treat every number as a single observation.*
- **"Use my car" means the real car, exactly.** Identity is the deliverable; the edit is secondary. Never spend on a lane that keeps the reference subject's hardware [→](#the-identity-rule)
- **Do not use Genjutsu `hf_mult_replace_object` for a subject that must match real photos** — it recolours the source subject and keeps its wheels, body kit, lights and plate (field failure, 156 credits) [→](#why-not-object-replacement)
- **"Replicate the reel" means ITS cuts, transitions, motion and grade.** Default lane: edit the original **one shot per clip**. Find the real cuts, ping-pong pad each shot to 3.2s, make a still per shot (the gate), then run Kling 3.0 Omni Edit `pro` with the still first, then conform on the original's frames. Never give an edit model a clip with a cut in it [→](#lane-a--edit-the-original-one-shot-at-a-time-default)
- Edit models push paint to about 90% saturation. Lock it in post, name the colour the owner's way ("Turkis turquoise, not Zandvoort blue") and let the owner pick from swatches [→](#lane-a--edit-the-original-one-shot-at-a-time-default)
- The car's **actual** plate setup is part of identity: no front plate means a bare bumper. Never use "a plain black plate panel" for the front [→](#the-identity-rule)
- Lane B (rebuild from stills) is only for when no usable reference footage exists. Order: shot list → identity profile → **stills first** (GPT Image 2.6, ~1 credit each) → review → **one** test clip → the rest → edit [→](#the-pipeline)
- A still is image 1 = a guide frame from the reel (angle and light only, "ignore the car in it"), images 2–N = the user's photos [→](#step-3--keyframe-stills)
- Clips: Seedance 2.5 `omni_reference`, `start_image` = the still's **job id**, 2 identity photos as `image_references`, prompt = motion and camera only [→](#step-4--animate)
- Merge neighbouring angles into one clip with `start_image` + `end_image`; take micro-shots from a clip's tail — fewer clips, same coverage [→](#merging-angles)
- Parked subject, moving camera: wheels and small parts hold; the more the subject moves, the more it drifts [→](#step-4--animate)
- Audio: the original song, trimmed **before** the platform end card and its sting; check with `blackdetect` + `astats` [→](#step-1--take-the-reel-apart)
- Quote the cost before every paid step; never switch from unlimited to credits without asking [→](#cost-and-consent)

---

## What this sub-skill is for

The user hands over a reference reel and photos of their own subject and says "make this, but
with mine". The reel supplies the **edit**: shot order, angles, timing, camera moves,
transitions, song. The photos supply the **subject**, and that has to be exact. A viewer who knows
the car must not find a wrong wheel, a wrong light signature or a stranger's plate.

Neighbouring jobs:
- One finished video in, something derived out (shorts, scores, a scene list): `../higgsfield-repurpose/SKILL.md`.
- Brief to an original shotlist, not a copy: `../higgsfield-shotlist-director/SKILL.md`.
- Seedance 2.5 role grammar and keyframes in depth: `../higgsfield-seedance-2-5/SKILL.md`.
- Building reference sheets for a product: `../../templates/ad-asset-prep.md`.

## The identity rule

1. **The subject is the user's, exactly.** Paint, trim colour, wheel design and finish, caliper
   colour, light signatures (DRL colour, tail-light shape), body kit (or none), exhaust layout.
2. **Copy the car's real plate setup.** If it has no front plate, the front is a bare bumper with
   the intake open. "Block my plates" means hide the plates the car actually has. It does **not**
   mean adding a black plate cover where there is no plate. A 2026-12-11 run added a front plate
   cover and the user rejected it.
3. **Privacy edits are standing orders, not one-offs.** If the user asks once to hide plates or
   remove a dealer sticker or badge, do it in every still and every clip from then on. Say it in
   the prompt ("a plain black plate panel with no text"; "no stickers on the body"). Then check
   for it at review.
4. **Write the identity in fixed words, and use the same words in every prompt.** Small details
   get dropped unless they are named, even when they are visible in a reference. Describe what
   you see; do not use brand or model names (the Seedance linter flags them).
5. **Pick the reference photos per view.** Front shots get front photos and rear shots get rear
   photos. Clean cutouts on a plain background work best. Leave out any photo that shows
   something the user wants removed, such as a dealer sticker or a real plate.
6. **Save the subject as an Element** (`elements_create`, category prop) so the photo set and
   the description outlive the session.

## Lane A — edit the original, one shot at a time (default)

Field run 2026-12-11 (v6). The multi-shot segment method below came out soft, ghosted at the
cuts, swallowed shots and drifted the paint. The owner's verdict was "looks like shit". The
research says to edit one frame and let a video model carry that edit through **one continuous
shot**. See Adobe's generative video propagation (CVPR 2025) and FFP-300K (first-frame
propagation, 2026). A cut inside the clip breaks that, so never hand an edit model more than
one shot.

1. **Clean the original.** Use `delogo` on the overlays and cut before the end card (Step 1).
2. **Find the real cuts, then look.**
   - Flag candidate cuts with the per-frame mean absolute difference plus a 32-bin histogram
     difference.
   - Then read a filmstrip of every 2nd frame. Car reels hide dissolves (about 10 frames of
     double exposure), whip blurs, white flash frames and "shatter" transitions.
   - A cut table read off timestamps was wrong for 4 of 19 shots. Leave transition frames out of
     both neighbours and rebuild them in post (step 6).
3. **One clip per shot.**
   - Upscale to 1080×1920 (lanczos).
   - Pad every shot to at least 3.2s by **ping-pong**: forward, reverse, forward… (`split`,
     `reverse`, `concat`, `loop`, `trim`). Never pad with frozen frames. The model sees one
     smooth camera move with no cut in it.
4. **A still per shot is the gate (about 1 credit each).**
   - Take the **sharpest** frame of the shot (largest gradient variance). Do not take frame 0:
     reels often open on a focus pull.
   - GPT Image 2.6 edit: image 1 is that frame, images 2–4 are photos of the user's car **from
     the same view**.
   - Review all stills on one sheet next to the originals. Check the plate setup, DRL colour,
     calipers, wheels and paint. Zoom into every plate. Fix problems here, never in video.
5. **Video edit: Kling 3.0 Omni Edit.**
   - Settings: `kling_video_edit`, `mode: pro` (1080p).
   - `video_references` is the padded shot. `image_references` is the approved still's **job
     id** first, then 2 photos for that view. The maximum is 4 images.
   - The prompt says "the first reference image shows exactly how this shot must look", then
     "keep the camera motion, focus, motion blur, timing, framing, transitions, garage and
     lighting identical", then the fixed identity block and the plate rule for that view.
   - Output is 24 fps and maps 1:1 onto the input's time (3.2s in → 3.04s out), so take the
     first `n/30` s of it.
   - Pilot on one shot (2026-12-11): Kling was sharper and more photographic than Gemini Omni
     Flash 1.2 `edit` at 1080p. Gemini kept the opening focus pull better but came out soft.
   - Quotes for a 4s source: Kling pro 8 credits, Kling 4k 24, Gemini 1080p 13, Happy Wan 1080p
     16, Kling 4.0 `video-edit` 45, Seedance 2.5 `video_edit` 1080p 80.
   - With 20 jobs submitted at once, Kling worked through them as a queue and took about 20+
     minutes in all.
   - Kling sometimes reframes a shot. In the field run, 2 of 21 shots came back as a generic
     front 3/4 or a wider view instead of the source's tilted look-up and wheel close-up. Check
     every shot at start, middle and end against the original. Redo a reframed shot with
     Gemini Omni Flash 1.2 `edit` at 1080p (13 credits per 4s); it held the source camera in
     both cases.
6. **Conform on the original's frames.**
   - Place each shot on its own frame range. Time-scale it to fit (`setpts`), then go 24→30 fps
     with `minterpolate` (mci).
   - Rebuild a dissolve as a crossfade between the two edited neighbours, stretching each side a
     little to cover the overlap.
   - Rebuild a flash as a white ramp, and an opening focus pull as a Gaussian-blur ramp.
7. **Paint lock (free).**
   - Edit models push paint to about 90% saturation.
   - Correct only the paint: weight each pixel by a hue window around the model's paint hue and
     by its saturation, then scale saturation and value.
   - **Name the colour the owner's way, and let them pick.** The real car measured 200° hue in
     overcast phone footage (cooler than in person). Shifting toward that hue read as "Zandvoort
     blue" to the owner of a Turkis (turquoise) car.
   - Keep the model's turquoise hue, tone it down, and show the owner 3–4 swatches on one real
     frame before the final render.
8. **Audio and checks.** Lay the original song on, trimmed before the platform sting and faded.
   Then compare a full contact sheet against the original, and crop every risk zone.

**Cost in the field (2026-12-11):** 21 shots meant 21 stills at about 1 credit each and 21
Kling pro edits at about 8 credits each, roughly 190 credits. The pilot (Kling vs Gemini on one
shot) added about 22.

### Superseded: multi-shot segments (v1.1)

This was Seedance 2.5 `video_edit` on segments of about 4–6s that each held several shots,
followed by repair passes and a DTW re-time. It is kept only as a record:
- The model ghosted across the cuts inside a segment.
- It held one shot too long and swallowed the next.
- It replaced a fisheye shot with a wheel shot.
- It returned 720p at 24 fps, which read as blurry and choppy next to the 30 fps original.
- Repair passes for small parts (DRLs, calipers, a wrongly added front plate cover) cost
  about 30–44 credits each.

The free post fixes still apply to any lane: `huesaturation` for leftover yellow DRLs or a red
caliper, and never `tmix` with `enable=` in a `gbrp` chain (it gave green frames).

## Why not object replacement

On 2026-12-11, a 1080p `hf_mult_replace_object` run (156 credits) on a 12.3s reel was given a
reference car of a different spec. Here is what it returned:

- The source car's aftermarket wheels and red calipers were still there.
- So were its widebody kit and splitter, its yellow DRLs and its rear branding plate.
- Only the paint changed, and during a fast spin the car went back to the source colour.
- The output also came back at 24 fps and 12.04s, while the input was 30 fps and 12.3s.

Object replacement edits the source pixels. It does **not** rebuild the subject from your photos.
It suits "same object, different colour or product label". It does not suit "this exact real
object".

## Lane B — rebuild from stills (only without usable footage)

The 2026-12-11 run built a reel this way first. Each clip held the car's identity, but the reel came out clean, static and CG-looking next to the moody, fast original, and the user rejected it. Use this lane only when there is no reference footage to edit.

## The pipeline

| Step | What | Model / tool | Cost (2026-12-11) |
|---|---|---|---|
| 1 | Take the reel apart (shots, overlays, audio, end card) | ffmpeg / ffprobe, local | free |
| 2 | Identity profile + Element | `elements_create` | free |
| 3 | One still per unique angle; review; redo misses | GPT Image 2.6 (`model: auto`) with `image_references` | ~1 credit / still |
| 4 | One test clip, then the rest | Seedance 2.5 `omni_reference`, 720p, 4s | 28 credits / clip |
| 5 | Cut to the reel's timing, add effects and audio | ffmpeg, local | free |

For a 12.3s reel with 21 shots across 11 unique angles, this came to 11 stills (~11 credits) and
8 clips (224 credits). One clip per angle would have been 308.

## Step 1 — Take the reel apart

```bash
ffprobe -v error -show_entries stream=codec_name,width,height,r_frame_rate:format=duration -of compact ref.mp4
ffmpeg -i ref.mp4 -vf "scdet=threshold=8" -f null - 2>&1 | grep -o 'lavfi.scd.time: [0-9.]*'   # cut points
ffmpeg -i ref.mp4 -vf "blackdetect=d=0.1:pix_th=0.10" -an -f null - 2>&1 | grep black_start      # where the end card starts
ffmpeg -i ref.mp4 -af "astats=metadata=1:reset=1,ametadata=print:key=lavfi.astats.Overall.RMS_level" -f null - 2>&1 | grep RMS  # find the sting
```

- Build a **shot table**: start, end, angle, camera move, effect (vignette, roll, whip, shatter).
  Look at a contact sheet. Scene detection misses whip transitions and finds false cuts in strobing
  light.
- Collapse the table to **unique angles**. A 21-shot reel had 11. Repeated angles reuse different
  seconds of the same clip.
- **Platform material goes:**
  - Handle and logo overlays: use `delogo` with a per-segment `enable='lt(t,X)'`, because overlays
    move.
  - The end card and its audio sting: cut at the last frame of real content. In the field reel,
    content ended at 12.33s, the song ran to 12.9s, and the sting sat at 13.2–14.5s at about −3.6 dB.
- Save the song as its own file, trimmed to the content length. It is the master track (see
  `../higgsfield-audio/SKILL.md`: lay one master track in post).

## Step 2 — Identity profile

Write one block and reuse it word for word:

```
@Image 1 and @Image 2 define the car's exact appearance only (ignore their black backgrounds):
solid <paint colour> gloss paint, <roof>, <mirror finish>, <wheel design and finish>,
<caliper colour> brake calipers, <DRL colour> headlight light bars, <tail-light shape> tail
lights, <exhaust layout>, no text and no stickers on the body.
```

Keep a **standing-orders list** next to it, for example: plates blank or black with no text, no
dealer sticker, never the temporary plate. It is checked at every review. Keep a personal profile
like this out of public repositories. The Element on the user's account is the durable copy.

## Step 3 — Keyframe stills

One `generate_image_batch` call (GPT Image 2.6, `model: auto`, 9:16) with one request per unique
angle:

- **Image 1:** a frame grabbed from the reel at that shot. Grab it with `ffmpeg -ss <t>` placed
  **after** `-i` for an exact frame. Upload it with `media_upload`, then PUT, then `media_confirm`.
- **Images 2–N:** the user's photos for that view. Use 2–4 of them, front photos for front views
  and so on.
- **Prompt:** "Recreate the exact camera angle, framing, lens and lighting of image 1, but the car
  is the one in images 2–N: [identity block]. Ignore the car in image 1 completely: its colour,
  wheels, lights, body kit and plate do not carry over. [standing orders]. Photoreal, true-to-life
  reflections."

**Review gate (before any video spend).** Build a contact sheet and crop the risk zones (plates,
badges, wheels, lights). Check every still against the profile. A miss costs one credit to redo,
so redo it. "A bad still cannot be rescued by the video prompt"
(`../higgsfield-seedance-2-5/VFX-PIPELINE.md`).

## Step 4 — Animate

Seedance 2.5, `mode: omni_reference`, `duration: 4`, `resolution: 720p` (match the reel), the
reel's `aspect_ratio`, `generate_audio: false` (the song goes on in post).

```
medias: start_image = <still job id>
        [end_image = <second still job id>]        ← only when merging angles
        image_references = <identity photo>, <identity photo>
```

Prompt template. It describes motion and camera only, and does not re-describe what the still
shows:

```
The start frame fixes the composition, the car, the lighting and the <location>; keep them exactly.
<identity block>

Camera: <one move — e.g. low ground-level slow dolly push-in toward the front three-quarter,
with a smooth 15-degree clockwise roll, ending closer on the headlight>. The car stays parked,
the wheel does not turn. <one light behaviour — e.g. ceiling tubes glide across the paint>.
Realistic gimbal car-film look, natural motion blur, true-to-life reflections. One continuous
shot, the camera does not cut. The car's body shape, wheels, badges and paint stay identical to
the references in every frame; no added text, logos, plates or stickers appear.
```

- **Field result (2026-12-11):** all 8 clips held identity in every sampled frame. That covers
  the parked camera moves, both start + end merges, and one drive-away at 15 km/h. A batch of 7
  clips rendered in about 6 minutes. Submitting the start still by its **job id** (not a
  re-upload) worked.
- **Test one clip first** and sample 5 frames across it. Check that the start frame held and that
  the wheels, lights and plate stay right in every frame. Then batch the rest with
  `generate_video_batch`.
- **Use one camera move per clip.** Fast cuts only need 0.2–0.9s of each clip, so a 4s clip with
  a slow move gives material for 2–4 cuts.
- **A parked subject with a moving camera holds identity best.** A driving shot (rolling wheels)
  carries the most drift risk; give the speed in km/h.
- **Effects the model cannot be trusted with,** such as a 180° roll, a whip, a fisheye tube or a
  shatter, are done in post on a clean clip.

### Merging angles

- **Neighbouring angles:** two angles that sit on one plausible camera path become one clip, with
  `start_image` = still A and `end_image` = still B. Examples: a far front shot to a medium front
  shot as a push-in, or a rear light to the diffuser as a low sweep. A tiny insert (a 0.17s
  headlight flash) comes from the end of a clip that already pushes into it.
- **2.5 frame rules:** `start_image` / `end_image` are `omni_reference`-only, the two must share an
  aspect ratio, and the output locks to the first image's ratio (2.5 sub-skill § keyframes).

## Step 5 — Edit

- Use an **EDL**: for each reference shot, list the clip, its in-point and the effect. Cut on the
  reference frame grid (`round(t × fps)`) so cuts land where the original's did, and concat.
- **Post effects with ffmpeg:**
  - fisheye tube: `lenscorrection` + a circular `geq` mask;
  - camera roll: `rotate='PI*min(1,t/T)^2'` on an over-scaled frame, + `tmix`;
  - whip settle: `rotate` with an exponential decay, + `tmix`.
- **Feed rotations a WIDE clip.** A frame has to be over-scaled before it is rotated, or the
  corners show: about 2.04× for a full roll in 9:16, about 1.36× for a 12° tilt. On a clip that is
  already close, that zoom leaves nothing but a headlight in frame. Use the far or medium segment
  of a push-in so the whole subject survives, then let motion blur hide the corners during the
  fast part. The field run's first render got this wrong and had to be cut again.
- **Audio:** `atrim` to the content length, add a 0.25s `afade` out, and encode AAC at 256k.
  Deliver a version with the song and a silent version.
- **Final check:** sample frames from every shot and check them against the standing orders once
  more.

## Cost and consent

- Quote before each paid step: stills, the test clip, then the batch. Give the total against what
  was quoted.
- A `use_unlim` request the platform rejects charges nothing. Report it and ask. Never resubmit
  on credits unasked.
- If the user calls a result wrong, stop spending, say what failed and why, and fix the lane. Do
  not just re-roll it.

## Provenance

- `[FIELD — 1 run, 2026-12-11]`: the pipeline, costs and the object-replacement failure come from
  one recreation of a 12.3s 9:16 parking-garage car reel, 720p. Clip quality per motion type is
  that run's observation, not a measured rate.
- Model ids, roles and enums: specs snapshot 2026-12-11 (`specs/model-specs.yaml`). Verify with
  `models_explore` before relying on them (HARD RULE #3).
- ffmpeg recipes: standard filters, checked on that run.

## Related skills
- `../higgsfield-seedance-2-5/SKILL.md`: roles, keyframes, omni_reference grammar
- `../higgsfield-seedance-2-5/VFX-PIPELINE.md`: images-first doctrine, v2v lane
- `../higgsfield-repurpose/SKILL.md`: Video Analysis for a scene breakdown of the reel
- `../higgsfield-audio/SKILL.md`: master-track and beat-sync rules
- `../higgsfield-marketing-studio/SKILL.md`: Genjutsu / Ad Multiplier (§ 14), for when replacing pixels is what's wanted
