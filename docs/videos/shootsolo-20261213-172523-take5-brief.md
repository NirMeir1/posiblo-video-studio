# Video brief: shootsolo-20261213-172523-take5

Completed by the agent (Claude Code) on 2026-12-13 from the pipeline draft `out/shootsolo-20261213-172523-take5/review/shootsolo-20261213-172523-take5-brief.md`. Facts come from the run outputs and from frames the agent inspected. Inferences are labelled as inferences. The agent did not listen to the audio.

- Standard: Posiblo Video Standard v1. Social-media research report dated 2026-11-15.
- Audience (inferred from the automatic transcript): Hebrew-speaking small-business owners who receive customer inquiries by WhatsApp and answer them manually.
- One main message (from the speech): a customer who writes late in the evening may close with someone else before you reply in the morning. The business can answer automatically and ask what is needed and when, so in the morning you know whom to call back and about what.
- Desired viewer action (spoken CTA, sentence 5, about 17.2–25.0 s): "שלח לי הודעה עם המילה פניות בפרטי". This is a keyword direct message with the word "פניות". Unlike the previous take, this recording has a spoken CTA. The agent did not test whether the DM keyword flow is set up on any account: PENDING.
- Original footage: `C:\Users\meirn\Downloads\Shootsolo_20261213_172523_take5.mp4`, left unchanged. SHA-256 `9628fcc0ab60c3b8224a72b0e6fafa2deed099b85416acc3cc03fb265dc9749b`, 155,703,046 bytes.
- Project copy: `out/shootsolo-20261213-172523-take5/01-ingest/source.mp4`. Stage 9 confirmed the copy is identical and the original is unchanged.
- Intake checks:
  - The file is accessible.
  - ffprobe: H.264, 2160 x 3840 portrait (9:16), 26.48 s, about 29.32 fps (variable), yuvj420p. AAC audio, 48 kHz, mono, one audio stream.
  - The agent inspected frames of the clean cut at about 1, 6.7, 11, 15, 20 and 24.7 s. They show a single speaker against a plain wall, framed head and torso, with no burned-in text or third-party watermark.
  - Language was set to Hebrew by option. The transcript output is consistent with Hebrew speech. The agent did not listen to the audio.
  - Source audio true peak is +0.01 dBTP before processing, so the recording may contain clipping. Listening check: PENDING.
- Composition: `PosibloPipeline` (`src/PosibloPipeline.tsx`). The render source is `out/shootsolo-20261213-172523-take5/07-render/public/edited.mp4`. No composition code was changed.
- Target: organic short-form vertical video, 9:16, 1080 x 1920, 30 fps, H.264 CRF 18 yuv420p, AAC 192 kbps. The 4K source supports 1080 x 1920.
- Target placements, all organic and provisional by default: Facebook Reels, Instagram Reels, and TikTok. No paid placement.
- Social-media workflow: `docs/social-media-video-workflow.md`.
- Research report sections applied from `docs/social-media-video-best-practices.md`:
  - §3: original creator footage, no watermark, post description matching the video.
  - §4: problem in the opening, one process in the diagram, one closing action.
  - §5: 1080 x 1920 vertical master.
  - §6: captions are machine-generated and need fluent review.
  - §7: no added music; TikTok promotional disclosure; test the action before relying on it.
  - §11: release checklist.
- Proof supporting marketing claims: the scenario and the automatic reply are presented by the speaker as what is possible. No customer result, number or savings figure is claimed or added. "לחסוך לך זמן" is the speaker's own wording, with no quantity.
- Caption and safe-zone plan:
  - The pipeline default puts captions about 20% of frame height above the bottom. In the inspected 360 x 640 frames, they sit at about y = 497 of 640.
  - The opening-hook title is near the top, and the `posiblo.` wordmark is top-left.
  - This was not verified in live platform previews: PENDING.
- Music, footage rights, and disclosure: no music was added. The footage is the user's own recording of themselves (an assumption from the file name and content). TikTok "Promotional content" disclosure applies if posted: PENDING.
- Primary success metric and test hypothesis (proposal only, not measured):
  - Metric: the number of DMs containing the keyword "פניות" from business owners.
  - Hypothesis: a spoken, specific keyword CTA produces more measurable qualified inquiries than the previous take, which had no CTA.
- Duration:
  - Full edit: 25.30 s. The source file is 26.48 s; the clean-cut map covers 26.23 s of source, from which 0.93 s was removed.
  - Clips: clip-01 20.77 s and clip-02 25.22 s.
  - The pipeline found only 2 sentence-bounded 20–60 s windows, so it made 2 clips instead of 5–6. clip-02 covers almost the same range as the full video (sentences 0–5) and differs mainly in its opening title. It is effectively a title variant of the full video.
- Final output paths:
  - Exports: `out/shootsolo-20261213-172523-take5/07-render/exports/shootsolo-20261213-172523-take5-{full,clip-01,clip-02}.mp4`.
  - Delivered copies, SHA-256 identical: `C:\Edit Videos\shootsolo-20261213-172523-take5-{full,clip-01,clip-02}.mp4`.
  - The approved reference was not touched.
- Captions:
  - Main files: `out/shootsolo-20261213-172523-take5/06-captions/captions.json` and `captions.srt`.
  - Per-export files: `07-render/captions/*.json`.
- Opening hook (full video): the on-screen title "לקוח כתב לך בוואטסאפ בשעות המאוחרות של הערב" uses only spoken words from sentence 0, shown while the speaker says that sentence.
- Speech timestamps (edited timeline, from `05-clip-selection/sentences.json`):

  | # | Time (s) | Sentence (automatic transcript) |
  | --- | --- | --- |
  | 0 | 0.18–4.26 | לקוח כתב לך הודעה בוואטסאפ בשעות המאוחרות של הערב. |
  | 1 | 4.63–7.57 | כשחזרת אליו בבוקר הוא כבר סגר עם מישהו אחר. |
  | 2 | 7.95–9.79 | עכשיו בוא תראה מה אפשר לעשות. |
  | 3 | 9.99–13.29 | העיסק עונה אוטומטית ושואל מה צריך ומתי. |
  | 4 | 13.81–16.83 | ככה בבוקר אתה כבר יודע למי לחזור ועל מה. |
  | 5 | 17.21–24.95 | שלח לי הודעה עם המילה פניות בפרטי, ונראה מה אפשר להפוך לאוטומטי כדי לחסוך לך זמן ולא לפספס לקוחות. |

- Planned explanatory scene: one three-step flow during sentences 3–4 (10.0–16.8 s). See the scene-plan review below.
- Planned improvement over v1: see "Improvement" below. Confirmation by a human: PENDING.
- Intentional deviations, trims, and audio processing:
  - Automatic clean cut: 3 cuts, 0.93 s removed. Internal joins are at edited 4.57 s (source 4.57→4.93 s removed) and 17.17 s (source 17.53→17.83 s removed), and the tail after 25.97 s was trimmed. This differs from v1's continuous recording.
  - Denoise `afftdn=nr=10:nf=-45:tn=1`.
  - Loudness raised from -16.27 to -15.10 LUFS (target -14, 1.1 LU short), true peak -1.49 dBTP. loudnorm fell back to dynamic normalization, so the audio needs a listen for pumping.
- Unclear words:
  - **"העיסק"** (sentence 3, about 10.36 s, confidence 0.93) is not a Hebrew word. From context it is almost certainly "העסק" ("the business"). The caption shows the transcriber's spelling "העיסק", because the pipeline has no caption-correction step and the agent did not hand-edit machine captions without a listening check. The scene card uses "העסק". Fluent review: PENDING.
  - Lowest-confidence words: "לקוח" (0.79, about 0.18 s), "הוא" (0.83, about 6.46 s) and "פניות" (0.91, about 19.3 s). "פניות" is the CTA keyword, so it must be confirmed against the audio.
  - The pipeline reported 0 priority flags.
- Assumptions:
  - The default organic placements apply.
  - Hebrew captions.
  - Speaker-led layout with an inset during the scene.
  - "פניות" is the intended DM keyword.
  - The DM goes to the account that posts the video.
- Export requested: yes. Under `AGENTS.md`, a video path alone counts as the export request.

## Scene-plan review (agent, 2026-12-13)

The machine plan by claude-haiku-5-5 is kept as `05-clip-selection/scene-plan.machine-original.json`. The agent kept the single flow scene and its timing (sentences 3–4, 9.99–16.83 s) and the three icons (chat, list, clock). It rewrote the on-screen text so that every word is spoken in the recording, then approved the plan with `--approve-scenes` under the standing authorization in `AGENTS.md` (given 2026-11-23). The approval was recorded at 2026-12-13T16:54:23.760Z in `scene-plan.approval.json`, with `approvedBy: command line (--approve-scenes)` and plan SHA-256 `54f758b4…218ec`. `scene-plan.md` still shows the machine wording because it was not regenerated after the edit; `scene-plan.json` is the approved file.

| Element | Machine text | Approved text | Reason |
| --- | --- | --- | --- |
| Heading | הודעה בערב, חזרה בבוקר | מה אפשר לעשות | "בערב" and "חזרה" are not spoken in that form. The approved heading is spoken verbatim in sentence 2 (7.95–9.79 s), just before the scene starts. |
| Item 1 label | העסק עונה אוטומטית | unchanged | Spoken in sentence 3. "העסק" is the agent's reading of the transcript's "העיסק" (see Unclear words). |
| Item 1 detail | תשובה מיידית גם בשעות המאוחרות | בשעות המאוחרות של הערב | "תשובה", "מיידית" and "גם" are not spoken. The new detail is spoken verbatim in sentence 0. |
| Item 2 label | שואל מה צריך ומתי | unchanged | Spoken verbatim in sentence 3. |
| Item 2 detail | הפרטים נאספים מראש | removed | Not spoken. |
| Item 3 label | בבוקר יודעים למי לחזור | בבוקר יודע למי לחזור | The speech says "יודע" ("ככה בבוקר אתה כבר יודע למי לחזור"). |
| Item 3 detail | ועל מה | unchanged | Spoken verbatim in sentence 4. |

Opening-hook titles were also changed to spoken words in `05-clip-selection/clips.json`. The machine original is kept as `clips.machine-original.json`.

| Export | Machine title | Approved title | Reason |
| --- | --- | --- | --- |
| full | לקוחות שכותבים בלילה? מענה אוטומטי לעסק | לקוח כתב לך בוואטסאפ בשעות המאוחרות של הערב | "שכותבים", "בלילה", "מענה" and "לעסק" are not spoken. The new title uses sentence 0 without "הודעה". |
| clip-01 | הלקוח סגר עם מישהו אחר? הנה מה אפשר לעשות | כשחזרת אליו בבוקר הוא כבר סגר עם מישהו אחר | "הנה" is not spoken. The new title is sentence 1 verbatim, which the clip opens on. |
| clip-02 | הודעה בוואטסאפ בערב, תשובה בבוקר: מה עושים? | לא לפספס לקוחות: העסק עונה אוטומטית | "תשובה" and "עושים" are not spoken. The new title uses spoken words from sentences 3 and 5, and differs from the full video's title because clip-02 covers nearly the same speech. |

## Improvement over v1 (proposed; human confirmation PENDING)

- **Spoken call to action.** The recording ends with one concrete, measurable action: a DM with the keyword "פניות". v1 and the previous take had no such action. Evidence: sentence 5 of the automatic transcript.
- **The diagram is a real ordered process.** The flow shows the three steps the speaker describes, at the moment the speaker describes them (10.0–16.8 s), with only spoken words. Evidence: the approved scene plan and frames at 10.7, 14 and 16.5 s of the full export.
- Source and delivery resolution: the 4K source is exported at 1080 x 1920, while v1 used 720 x 1280. Evidence: ffprobe of the delivered files. This sharpens the image; it does not add detail beyond the source.

## Project context applied

| File / section / skill | Why relevant | Decision applied / limitation |
| --- | --- | --- |
| `AGENTS.md` | Path-only intake, standing authorization | Ran the pipeline; reviewed, edited and approved the scene plan; did not upload or publish |
| `docs/video-standard.md` | Identity and editorial rules | Palette, wordmark, lime active word, real speaker; on-screen text from the speech only |
| `docs/video-brief-template.md`, `docs/video-review-template.md` | Record structure | These records |
| `docs/social-media-video-workflow.md` | Intake, placements, pending checks | Organic Facebook, Instagram and TikTok defaults; placement rows below |
| `docs/social-media-video-best-practices.md` §3–7, §11 | Guidance | Original footage, problem-first hook, one process, 1080 x 1920, caption review, no music, disclosure, test the action |
| `docs/videos/shootsolo-20261123-174211-take15-*.md` | Previous record and its open feedback | Format and open issues (small card text, title line breaks, metadata drift), which recur here; its review results do not apply to this video |
| `scripts/pipeline/lib/scenes.mjs`, `lib/clips.mjs`, `lib/approval.mjs`, `lib/captions.mjs` | Edit limits; captions are not corrected | Heading ≤ 40, label ≤ 28, detail ≤ 48, title ≤ 60 characters. Approval is hash-bound. Captions are transcriber output, so "העיסק" is flagged rather than edited |
| `scripts/pipeline/stages/render.mjs`, `src/PosibloPipeline.tsx` | How titles and scenes reach the screen | Titles are read from `clips.json` and shown at the start of each export, so they were reviewed as on-screen text |
| Remotion skills | Not invoked | No composition code was changed; rendering ran through the pipeline |

## Placement applicability and specification evidence

Current official requirements were **not** re-checked in this session; the most recent research is dated 2026-11-15. The check of current requirements is PENDING.

| Platform / placement / organic or paid | Relevant guidance and official source | Planned implementation | Current requirements, access date, scope / unknowns |
| --- | --- | --- | --- |
| Facebook Reels / organic | Report §3 (Meta originality guidance, March 2026; video publishing, June 2025) | Own speaker, 9:16 1080 x 1920, post text matching the video, keyword-DM CTA | Not re-checked 2026-12-13. Live upload and overlay preview PENDING |
| Instagram Reels / organic | Report §3 (originality, no watermark) | Clean master with the Posiblo wordmark only; keyword-DM CTA | Not re-checked 2026-12-13. Meta help pages were blocked during research. UI preview and DM keyword flow PENDING |
| TikTok / organic | Report §3, §7 (creative best practices, promotional disclosure, commercial music) | People-led vertical video, problem in the first seconds, no added music | Not re-checked 2026-12-13. Disclosure toggle and uploader preview PENDING |
| Paid ads | Not applicable | Not requested or authorized | — |
