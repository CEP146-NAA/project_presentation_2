## Part A: AI Grading Reflection
*What happened when you asked AI to grade your project?*

### A1. AI Model 1: Summary

**Which AI model did you use? (name and version if known)**
- ChatGPT, evaluated December 15, 2026.

**What score did it suggest for each category?**
- Content & Presentation: 20/25
- GitHub Collaboration: 17/25
- AI Evaluation Setup: 2/25
- Reflection Quality: 12/25
- **Total: 51/100** (it labelled this "provisional")

**What were its main strengths comments?**
- Timely, socially relevant topic.
- `SOURCES.md` has dates, source types and an honest limitations section (e.g., four detected incidents do not prove a nationwide rise in cheating).
- Clear 7-slide structure.
- Strong discussion question balancing integrity, privacy and accessibility.

**What did it say you should improve?**
- Complete both AI evaluations and the reflection.
- Add an official College Board source, and explain "multimodal AI" and device differences more carefully.
- Replace the "." team roles in the README, close finished Issues, show meaningful commits from both members, and add a peer response in Discussions.
- It could not play the video or view the PDF, so it graded only the script and the repo.

### A2. AI Model 2: Summary

**Which AI model did you use? (name and version if known)**
- Claude Sonnet 5.5, evaluated December 15, 2026.

**What score did it suggest for each category?**
- Content & Presentation: 22/25
- GitHub Collaboration: 19/25
- AI Evaluation Setup: 2/25
- Reflection Quality: 4/25
- **Total: 47/100** (it estimated 88–92 once Categories 3–4 are done well)

**What were its main strengths comments?**
- Disciplined `SOURCES.md` (claim → source → status table, candid limitations).
- Clear video: both members speak in natural voices, it ends on the discussion question, and it runs 2:59.7.
- Balanced, current topic using real 2026 events.

**What did it say you should improve?**
- Save the real prompts and full responses in `ai-evaluation/`.
- Make slide claims match sources: reword the "3-Year Ban" slide, add College Board, the proctor-indicator slide and the Yonsei/University of Seoul details to `SOURCES.md`, define "multimodal", and give the mechanism slide about 10 s more.
- Show collaboration evidence: roles, usernames, close Issues #11–#14 via PRs, peer responses. Also trim 3–5 s from the video.
- It analysed the MP4 directly but had no speech-to-text, and could not open `script.md`, `slides.pdf`, the PR tab or the commit history.

### A3. Comparison: What Was Similar? What Was Different?

**Where did the two AI models agree?**
- Both gave AI Evaluation Setup 2/25 because `ai-model-1.md` and `ai-model-2.md` held course instructions, not our prompts and responses.
- Both said the reflection was unfinished but that the A1–A5 / B1–B4 structure was correct.
- Both flagged the README role column ("."), open Issues, missing peer responses and the missing College Board source.
- Both said "multimodal" needed a plain definition and the mechanism slide was too thin or technical.
- Both praised `SOURCES.md` and the discussion question.

**Where did they disagree?**
- **Reflection:** ChatGPT gave 12/25 (credit for the template and structure). Claude gave 4/25 (every field was blank).
- **Content:** Claude gave 22 vs. ChatGPT's 20, because Claude could verify the video (length, two voices, ending) and ChatGPT could not.
- **GitHub:** Claude gave 19 vs. 17. ChatGPT saw 18 commits and 4 closed PRs but called contribution balance unverified. Claude could not see PRs or commits, but noticed all four open Issues came from one account and were dated Dec 15.

**Did one AI give more useful or detailed feedback than the other? Why do you think that is?**
- Claude was more useful on the presentation: it found the 2:59.7 length (only 0.3 s margin), a roughly 2:1 speaking-time split, "Page X of 8" on a 7-slide deck, and slide claims missing from `SOURCES.md`.
- ChatGPT was more useful on the repo: it could see commit and PR counts and gave a clearer fix list.
- The difference most likely comes from what each tool could access, not from one model being "smarter."

### A4. Do You Agree With the AI's Grade?

**Do you think the AI's suggested grade is fair? Why or why not?**
- Largely yes. Both totals (51 and 47) reflect that Categories 3 and 4 were not done when we asked.
- The 2/25 for AI Evaluation Setup is fair for that moment: our prompt was customized and included the rubric, but it was not saved in the repo.
- [CONFIRM: say whether 20 or 22 feels right for Category 1, and 17 or 19 for Category 2, and why.]

**Was there anything the AI said that surprised you?**
- [CONFIRM: write your real reaction.]
- Possible examples from the feedback: Claude measured the video at 2:59.7, much closer to the limit than expected. It also found "Page X of 8" overlays on a 7-slide deck.

**Was there anything the AI got wrong, missed, or misunderstood about your project?**
- Both models graded the repo before Categories 3 and 4 were filled in, so those scores reflect our timing, not our final work.
- ChatGPT could not view the video or PDF, so its Category 1 score is partly guesswork on voices, visuals and participation.
- Claude could not see PRs or commits, so its GitHub score is unverified on the biggest part of that category.
- Neither model could transcribe or confirm exactly what we said.
- [CONFIRM: add anything else you found wrong after checking the feedback yourself.]

### A5. What Would You Do Differently?

**Based on what the AI told you, is there anything you would change if you could redo the project?**
- Fill in `ai-evaluation/` and the README roles before asking for grades, so the AI evaluates finished work rather than templates.
- Fix slide/source mismatches: add a College Board source, reword the "3-Year Ban" slide if the source describes a proposal rather than an issued ban, and add the Yonsei/University of Seoul and proctor-indicator sources.
- Add a one-line definition of "multimodal" and give the mechanism slide more time.
- Start Issues and PRs earlier and spread them across both members so the history does not look last-minute.

**Is there anything the AI suggested that you think is NOT worth changing? Explain why.**
- [CONFIRM: pick based on your decision.]
- Keep the 7-slide order and the discussion question, because both models praised them.
- Adding bystander recording (Claude's suggestion) may not fit in 3 minutes, so we would put it in `SOURCES.md` or a Discussion thread rather than cut other slides.

## Part B: AI Research Assistance Reflection
*How did AI help you (or not help you) while you were working on this project?*

> Fill the [brackets] with what you two actually did. Do not invent examples.

### B1. How You Used AI During Research

**Which AI tools did you use during the research phase?**
- [list the tools and who used which, e.g., ChatGPT, Claude]

**What specific tasks did you use AI for?**
- [e.g., finding articles on the South Korean incidents, summarizing policies, explaining multimodal AI, drafting the script]

### B2. What Worked Well

**What was the most useful thing an AI did for your group?**
- [your answer]

**Can you give a specific example? (What did you ask? What did it give you that was actually helpful?)**
- [what you asked → what it gave that you used]
- One real option: Claude's video check caught that a slide said a ban was "Issued" while `SOURCES.md` described the government *pursuing* a ban, which prompted a source re-check.

### B3. What Did Not Work Well

**Were there any times the AI gave you incorrect, outdated, or unhelpful information?**
- [describe one real case from your research]
- Real grading-stage examples: ChatGPT could not open the video or PDF and said so. Claude had no speech-to-text, so it could not confirm our spoken wording. Both scored a repo that was mid-update.

**What did you have to double-check, correct, or do yourself instead?**
- [e.g., compared claims against Yonhap / KBS World reporting, the Queen's University guidance, or the JCQ document, and what changed in `SOURCES.md`]

**Give at least one specific example.**
- [your example]

### B4. Overall Reflection

**How did using AI change the way your group worked on this project?**
- [your real answer]

**If you did a similar project next time, would you use AI the same way? Would you do anything differently?**
- [what you would keep and change]
- Grounded in this project: use the same finished prompt for both models, save prompts and full responses as you go, and verify every claim against its source before it goes on a slide.

**What is the most important thing this experience taught you about AI as a tool?**
- AI feedback is only as good as the evidence the model can access. The two models graded the same project differently largely because they could see different things (video vs. commits), so an AI grade is a lead to verify, not a verdict.
