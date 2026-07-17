# Project Context — rPPG Heart Rate Monitoring Thesis

**Student:** Ishrak — BUBT, CSE, 8th semester (9-semester program; possible 10th needed to complete)
**Thesis topic:** AI-powered camera-based heart rate monitoring using rPPG (remote photoplethysmography)

## Paper status
- Chapters 1–3 written (~9,800 words)
- Missing: Results, Discussion, Conclusion
- Known issues to fix:
  - Citation mismatch
  - Scope inconsistencies between chapters
  - Student ID discrepancy

## Implementation status
- Working webcam rPPG starter script delivered, using MediaPipe's `FaceLandmarker` Tasks API
- No code existed before that starter script
- Following a Week 1 day-by-day implementation plan — next step is continuing to execute it

## How to use this file
1. Paste this whole file at the top of any new chat so Claude has full context immediately — no re-explaining.
2. After each work session, update the "Paper status" / "Implementation status" sections yourself, or ask Claude to update it for you before you close the chat.
3. Log anything session-specific (what you tried, decisions made, blockers) in `00_Memory/session-logs/YYYY-MM-DD.md`. Every few sessions, fold the important bits back into this file so it stays current without growing forever.

## Open questions / decisions pending
- Where is the starter rPPG script from the prior session? Need to locate and place it in `02_Project/src/`
- Which implementation plan (Week 1 day-by-day) to follow — details were in a lost chat

## Next actions
- Start coding: place or recreate the rPPG starter script in `02_Project/src/`
- Fix known paper issues (citation mismatch, scope inconsistencies)
- Continue Week 1 implementation plan

## Recovery files
- **Chat backup:** `00_Memory/chat-backups/2026-07-17_full-context.md` — paste into new chat to restore full context
- **Session logs:** `00_Memory/session-logs/` — one file per session with decisions & progress