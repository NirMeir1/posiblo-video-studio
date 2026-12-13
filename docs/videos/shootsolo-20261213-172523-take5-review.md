# Video review: shootsolo-20261213-172523-take5

Status: **exported / awaiting human review. Not release-ready.**

- Brief: [shootsolo-20261213-172523-take5-brief.md](shootsolo-20261213-172523-take5-brief.md).
- Standard: Posiblo Video Standard v1.
- Composition: `PosibloPipeline`. Source: `out/shootsolo-20261213-172523-take5/07-render/public/edited.mp4`, which is the clean-cut, denoised copy.
- Exact final files, delivered to `C:\Edit Videos\`. Each delivered MP4 has the same SHA-256 as its export:

  | File | Size (bytes) | Duration (s) | Video / audio (ffprobe) |
  | --- | --- | --- | --- |
  | `shootsolo-20261213-172523-take5-full.mp4` | 43,424,772 | 25.30 | H.264 1080 x 1920 30/1; AAC about 189 kbps |
  | `shootsolo-20261213-172523-take5-clip-01.mp4` | 33,429,422 | 20.78 | same |
  | `shootsolo-20261213-172523-take5-clip-02.mp4` | 43,271,010 | 25.22 | same |
  | `shootsolo-20261213-172523-take5-metadata.json` | 7,377 | — | machine-generated post text |

  The originals are in `out/shootsolo-20261213-172523-take5/previous-v1/`. A later revision (safe-zone layout, 150 ms pauses, "העסק"), made at the user's request on 2026-12-13, was rejected by the user and reverted. Its files remain only in `07-render/exports/`, and the run folder's state describes that revision.
- Automated reports: `out/shootsolo-20261213-172523-take5/09-verify/{full,clip-01,clip-02}.verification.json` and `09-verify/summary.json`. They were produced by pipeline stage 9 (`scripts/verify-deliverable.mjs`).
- Commands run:
  - `npm run pipeline -- "c:\Users\meirn\Downloads\Shootsolo_20261213_172523_take5.mp4"`
  - then the same command with `--approve-scenes`
- Scene-plan approval: by the agent (Claude Code) under the standing authorization in `AGENTS.md` (given 2026-11-23). Approved 2026-12-13T16:54:23Z, after the agent edited the wording. The edits are listed in the brief.
- Reviewer and review date: the agent inspected still frames on 2026-12-13. **No human reviewer yet.** The agent did not listen to the audio or watch the video in motion.

| Check | Status | Evidence / issue / timestamp |
| --- | --- | --- |
| Opening communicates one clear message | pass for sampled frame | Full video at 1.5 s: the title "לקוח כתב לך בוואטסאפ בשעות המאוחרות של הערב" states the problem the speaker is describing. The agent checked a still frame only. |
| Relevant social-media guidance mapped to brief and implemented | pass for planning | See the brief's context and placement tables. |
| Current requirements verified for each target placement | **PENDING** | Not re-checked in this session. The research is dated 2026-11-15. |
| Marketing proof, rights, and applicable disclosures checked | **PENDING** | No results or numbers are claimed. TikTok promotional disclosure must be set when posting. |
| CTA and destination/action checked where applicable | **PENDING** | Spoken CTA, 17.2–25.0 s: DM with the word "פניות". It has not been tested whether a DM with that keyword reaches the posting account or triggers any automation. "פניות" has confidence 0.91 and must be confirmed against the audio. |
| Diagrams explain the actual speech | pass for wording; human meaning review PENDING | Scene 1 (9.99–16.83 s) is a three-step flow matching sentences 3–4. All text was checked word by word against the automatic transcript, which a human has not verified. |
| Branding and visual quality match or exceed v1 | **PENDING** (agent observations below) | The dark/lime palette, `posiblo.` wordmark, rounded cards, line icons, connectors and speaker inset are present. Issues observed: see feedback rows 2–5. |
| Hebrew RTL, punctuation, and Latin text read correctly | pass for sampled rendering; one spelling issue | RTL titles, cards and captions render in the right order in the sampled frames. No Latin text or digits. The caption spelling "העיסק" is wrong (feedback row 1). |
| Captions checked against audio by a fluent Hebrew listener | **PENDING** | Machine transcript with 0 priority flags. Check: "העיסק" (about 10.4 s), "לקוח" (0.79), "הוא" (0.83) and "פניות" (0.91). |
| Captions and diagrams readable at phone size | **PENDING**; issue observed | At 360 x 640 the card detail lines are very small (feedback row 2). |
| Face, captions, branding, and platform overlays do not collide | **PENDING**; issue observed | During the scene exit at about 16.5 s the flow cards are drawn over the speaker's face as the video expands back to full frame (feedback row 3). Platform UI was not previewed. |
| Entrances, exits, and camera transitions checked | **PENDING** | Not watched in motion. To check (edited timeline): joins at 4.57 s and 17.17 s; scene entry at about 10.0 s and exit at about 16.8 s. |
| Full final export watched with sound; voice clear; lip sync checked | **PENDING** | Not done. Listen for loudnorm pumping (dynamic-mode warning) and for possible source clipping (source true peak +0.01 dBTP). |
| Final file decoding, metadata, caption bounds/order pass | pass (automated) | All 3 exports pass all 7 checks: video format, audio format, source has video and audio, duration, audio duration, subtitle timings, full decode. |
| Original footage preserved; baseline integrity passes | pass (automated) | Stage 9: original unchanged, copy identical, reference archive intact. |

- **Specific improvement over v1 (proposed, confirmation PENDING):**
  - The recording ends with one measurable spoken action (DM with the keyword "פניות").
  - The diagram shows one real ordered process, using only spoken words, at the moment it is spoken.
  - 1080 x 1920 delivery from a clean 4K source, compared with v1's 720 x 1280.
- Evidence of that improvement:
  - Transcript sentence 5.
  - The approved scene plan and frames at 10.7, 14 and 16.5 s.
  - ffprobe of the delivered files.
  - Frame sheets the agent viewed (scratch files, not kept in the repository).
- Tradeoffs / deviations:
  - Automatic jump cuts remove 0.93 s.
  - The speaker becomes a small inset during the scene.
  - Captions sit higher than in v1.
  - Only 2 clips; clip-02 is nearly the full video with a different title.
- Unresolved issues and next action: feedback rows 1–7 below; all PENDING human checks.
- Human release decision and date: **PENDING**.

## Feedback and verification

| # | Observation / file / timestamp | Evidence | Proposed change | Revision verification / reviewer / date |
| --- | --- | --- | --- | --- |
| 1 | The caption shows "העיסק", which is not a Hebrew word. It is likely "העסק". All exports, full at about 10.4 s. | Frame at 10.7 s; transcript word 10.36 s, confidence 0.93. | After a listener confirms, correct the caption and re-render. The pipeline has no caption-correction step, so this would need a captions edit and `--rerun-from render`. Not done by the agent without a listening check. | Open |
| 2 | Card detail text is very small ("בשעות המאוחרות של הערב", "ועל מה"). Full video, 10–16.8 s. | Frames scaled to 360 x 640. Same issue as take15 feedback row 1. | Enlarge the detail font in the `PosibloPipeline` scene cards, or drop the detail lines. This is a composition code change and was not made in this run. | Open |
| 3 | The cards overlap the speaker's face during the scene-exit transition. Full video, about 16.5 s. | Frame at 16.5 s. | Fade the cards out before the video expands, or check in motion whether this lasts long enough to matter. | Open; needs watching in motion |
| 4 | Title line breaks split phrases: full "של / הערב", clip-02 "העסק / עונה". | Frames at 1.5 s. Same issue as take15 row 4. | Shorten the titles or add controlled line breaks. | Open |
| 5 | Weak contrast: small dark detail text on the lime highlighted card ("ועל מה"). Full video, about 14–16.5 s. | Frame inspection. Same issue as take15 row 2. | Check contrast; use larger text. | Open |
| 6 | The generated post metadata drops the spoken keyword and adds unspoken lines. All 9 captions say "כתבו לנו בפרטי" without the keyword "פניות"; the speech says "שלח לי הודעה עם המילה פניות בפרטי". Unspoken additions: clip-01 Instagram "מענה אוטומטי שעונה מיד" and "ומכין אתכם לחזרה ממוקדת"; clip-01 Instagram title "איך מונעים את זה?"; clip-01 TikTok "קרה לכם?"; clip-02 TikTok title "ובבוקר כבר היה מאוחר מדי"; clip-02 Facebook title "גם בערב"; clip-02 Instagram "עם כל המידע". Hashtags #שירות_לקוחות, #מענה_אוטומטי and #עסקים_קטנים describe the topic but are not spoken. | `C:\Edit Videos\shootsolo-20261213-172523-take5-metadata.json`. | Before posting, add "שלחו הודעה עם המילה פניות" to each caption and remove the unspoken lines. The file was left as generated. | Open |
| 7 | `scene-plan.md` still shows the machine wording. | The file was not regenerated after the JSON edit. | Treat `scene-plan.json` as authoritative. | Noted |

## Placement compatibility

| Platform / placement / organic or paid | Status | Exact file, spec evidence, preview evidence, date / unresolved issue |
| --- | --- | --- |
| Facebook Reels / organic | **PENDING** | `C:\Edit Videos\shootsolo-20261213-172523-take5-*.mp4`. Requirements not re-checked; no native preview. |
| Instagram Reels / organic | **PENDING** | Same files. Requirements not re-checked; no native preview; DM keyword flow untested. |
| TikTok / organic | **PENDING** | Same files. Disclosure, requirements and uploader preview pending. |
| Paid ads | not applicable | Not requested or authorized. |

- Primary metric and hypothesis: DMs containing "פניות" from business owners. Hypothesis: a spoken keyword CTA yields more measurable qualified inquiries than the previous take, which had no CTA. **Not measured.**
- Actual performance evidence: none. Nothing was uploaded or published.
