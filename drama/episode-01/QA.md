# QA — Episode 1 v2 (host redesign)

Verified 2026-12-21 by ffprobe/ffmpeg + visual inspection of 8 extracted
frames (frames/contact-sheet.jpg at 0:06, 0:34, 1:26, 2:14, 3:35, 4:59,
6:49, 7:48), thumbnails, and Shorts frames.

## User redesign checklist
- [x] ONE male host narrates everything, including both sides of the chat
- [x] Other voices ONLY as voice notes: Maya near start, Jake near end
- [x] No Priya / best-friend character
- [x] Chat screen shows ONLY realistic Jake↔Vanessa texts — no narration
      tags, labels, system pills or explanation inside the chat
- [x] Chat header is an unsaved contact: generic avatar + partially blurred
      fictional +1 (555) number; names revealed on board/narration only
- [x] Phone vanishes for explanation: premium evidence board (dark textured
      background, warm glow/vignette, rotated sticky notes with tape/pins/
      shadows, sagging red string, polaroid voice-note cards, ledger tally,
      pen-stroke headline underlines that draw in, building timeline,
      parallax orbs, zoom-blend match transitions)
- [x] Stamps slam in with scale/shake; numeric stamps count up (43 MINUTES)
- [x] Red circle draws around key phrases in chat ("Recently", "clingy"…)
- [x] Typing indicator before each new bubble; burned-in captions with
      highlighted keywords throughout
- [x] Host mocks only Jake (the wrongdoer), never Maya; protective tone
- [x] Ending: tally → verdict → one sincere advice line ("do not blindly
      trust words when actions tell a different story; check before you
      believe") → comment vote CTA
- [x] Fully fictional; description carries fictional + AI-voice disclaimer;
      no claim real people were tested; no brands/logos

## Technical
- [x] episode-01-v2.mp4: 8:04 (484.4s), 1920×1080, H.264 + AAC, ~62 MB
- [x] Loudness -14.27 LUFS integrated, true peak -0.59 dBTP
- [x] No silences >1.2s at -45dB (soft pad + 0.28s gaps)
- [x] 5 host voice auditions saved (auditions/); chosen host Chatty Porch
      `avocado_v2:vdc_23184` speed 100 — see voice-sheet.md
- [x] 3 thumbnails 1280×720, inspected, no clipped text
- [x] 3 Shorts 1080×1920 (hook / reveal / last text) + shorts/packaging.md
- [x] Script 1,255 spoken words, 40 segments, story complete in one video

## Honest limitations
- 12fps programmatic render: motion (stamp slams, note reveals, transitions)
  is smooth enough for this format but not 24/30fps animation.
- Board art is illustrated sticky-note/polaroid style, not hand-drawn
  character animation; no human faces anywhere (by design).
- AI voices: chosen by catalog profile + pacing; user should listen to
  auditions/chatty.mp3 and the first minute. Some lines may sound synthetic.
- Caption timing is proportional within segments, not word-level alignment.
- Background pad is a quiet generated tone, not licensed music.
- Chat history accumulates across chapters (same thread) — realistic, but
  earlier bubbles remain visible above newer ones.
- No view/monetization prediction. Upload requires AI-use disclosure tick.
