Prompt + response from second AI

Step-by-Step Instructions
Step 1 — Choose 2 AI Models

Claude

Step 2 — Write Your Prompt

Write a prompt that gives the AI:

### Role & Course Context
You are a college computer science instructor grading a group project for **CEP146 (Essential Tools for Programmer)**. The audience consists of fellow programming students and the course instructor. Our goal is to explain a recent 2026 AI current event clearly in **2 minutes 30 seconds to 3 minutes**, connect the technology to real-world societal and policy impacts, and demonstrate structured collaboration using GitHub.

### Project Links to Review
- **GitHub Repository:** https://github.com/CEP146-NAA/project_presentation_2
- **YouTube Video (Public):** https://youtu.be/y27UXOSxUNY
- **Topic:** AI Smart Glasses and Exam Cheating (2026)

### Specific Feedback Focus
In addition to grading each rubric category, please pay close attention to:
1. **Clarity & Pacing:** Does our 7-slide presentation (`slides.pdf` and `script.md`) explain how multimodal AI smart glasses work in simple terms while staying within the 2:30–3:00 minute limit?
2. **Real-World Relevance & Ethics:** Do our 2026 examples (South Korean university entrance exam incidents, Queen’s University interim guidance in Canada, College Board proctor guidelines, and UK JCQ rules) effectively illustrate the tension between exam security, student privacy, and accessibility?
3. **GitHub Evidence:** Are our repository structure, `SOURCES.md` fact-checking notes, Issues, Pull Requests, and GitHub Discussions well-organized and easy to verify?
4. *(Note on Category 4: `reflection.md` currently contains our structured template because we need the outputs from two AI models before completing Part A. Please evaluate our reflection setup/template readiness and tell us what specific points we should address to earn full marks.)*

---

### Grading Rubric (25 Points Each — 100 Points Total)

1. **Content & Presentation (25 points)**
  - Is the AI topic recent (within the last 6–12 months)?
  - Is the information accurate and well-explained in simple, clear language?
  - Is the video organized and within the 2:30–3:00 minute time limit?
  - Does the group explain why this AI topic matters to society?
  - Does the video end with a thoughtful discussion question?
  - Do all team members participate in the video using natural human voices?

2. **GitHub Collaboration (25 points)**
- Is the repository organized and easy to navigate?
  - Did all team members make meaningful commits?
  - Are GitHub Issues, branches, and pull requests used properly?
  - Does `README.md` contain all required information (team names, topic summary, public YouTube link, discussion question, sources)?
  - Is the Discussion board used for team communication and peer responses?

3. **AI Evaluation Setup (25 points)**
- Did the group submit to 2 different AI models?
  - Are the full prompts saved and visible in `/ai-evaluation/`?
  - Is the grading rubric included in the prompt?
  - Is the AI's full response saved alongside the prompt?
  - Is the prompt specific, customized, and thoughtful rather than a generic copy of the sample?

4. **Reflection Quality (25 points)**
- Does `reflection.md` follow the required structure (Part A: A1–A5, Part B: B1–B4)?
  - Does the reflection compare the two AI grading results?
  - Does the group share a clear, honest opinion about whether they agree with the AI's suggested grade?
  - Does the group reflect on how AI helped or fell short during research with concrete examples?

---

### Requested Output Format
Please provide:
1. A detailed score out of **25** for each of the 4 categories with a brief justification.
2. A **Total Score out of 100**.
3. **3 specific strengths** of our repository and presentation.
4. **3 actionable areas for improvement** before our final submission.

Step 3 — Save Your Prompts and AI Responses

# Full grading of CEP146 Group Project (redone with your video file)

**What I reviewed**
- **Video:** I analyzed your MP4 directly. I viewed frames across the full runtime and measured the audio for timing and speaker changes.
- **Repo:** `README.md`, `SOURCES.md`, `reflection.md`, both `ai-evaluation` files, the Issues list and the Discussions list.
- **Not reviewed:**
  - I had no speech-to-text tool, so I could not transcribe what you say. I graded what is on the slides and the audio structure, not your exact words.
  - I could not open `script.md`, `slides.pdf`, the Pull Requests tab or the commit history.
  - I did not independently check the external source URLs.

## Scores

| Category | Score |
|---|---|
| 1. Content & Presentation | **22/25** |
| 2. GitHub Collaboration | **19/25** (PRs and commits unverified) |
| 3. AI Evaluation Setup | **2/25** (as it stands) |
| 4. Reflection Quality | **4/25** (as it stands) |
| **Total** | **47/100** (about 88–92 once Categories 3–4 are completed well) |

## Category 1: Content & Presentation (22/25)

**Verified in the video**
- **Length:** 2:59.7, inside the 2:30–3:00 limit but with only 0.3 s of margin.
- **Structure:** 7 slides: title, how it works, South Korea cases, how proctors spot the glasses, policy responses, ethics, discussion question.
- **Ending:** the video ends on the discussion question, which stays on screen for about the last 28 seconds, and speech continues until 2:57.
- **Both members speak:** two distinct voices alternate at slide boundaries, with natural room audio and no sign of synthetic voice. One speaker has about 1:50 of talk time and the other about 1:00, so it is roughly 2:1.
- **Recency:** the topic comes from October–November 2026 events.
- **Why it matters:** the ethics slide covers it, with a two-column security-versus-accessibility layout.

**Pacing (slide time on screen)**

| Slide | Approx. time |
|---|---|
| Title | 24 s |
| How it works | 24 s |
| South Korea | 36 s |
| Proctor detection | 18 s |
| Policy responses | 30 s |
| Ethics | 22 s |
| Discussion question | 28 s |

**Deductions and issues**
1. **The core explanation is thin.** "How it works" gets only 24 s, the same as the title slide. It also says "multimodal phone LLM" without defining the term, and it covers only audio output while your README mentions in-lens displays. Add a short definition such as "AI that understands images and speech together".
2. **The "3-Year Ban" headline may overstate.** The slide says "Issued after Seoul university entrance exam incidents". Your `SOURCES.md` describes the Oct 29 Yonhap item as the government *pursuing* a ban for CSAT cheaters, which is a proposal. Check the article and reword if needed.
3. **Some slide claims have no source in `SOURCES.md`.**
   - The Yonsei "mid-math exam" and University of Seoul "removed after detection" details.
   - The entire "How Supervisors Spot AI Eyewear" slide, labeled "2026 Guidance" (asymmetric frames, LEDs, vents, tapping).
   - College Board.
   - JCQ's "disqualifies" wording, which is stronger than your fact table.
4. **Slide count mismatch.** The slide viewer overlay reads "Page 3 of 8" and "Page 7 of 8", but only 7 slides appear. Check `slides.pdf` for a stray eighth page.
5. **Polish.** Body text is small, and the lower 40% of several slides is empty. A few cursors and "Page X of 8" tooltips show from the screen recording. The title slide has no team names.

**Your focus areas**
- **Clarity and pacing:** the structure is clear and it is within time. Move about 10 s from the intro to the mechanism slide.
- **Real-world relevance and ethics:** the Korea, Queen's, College Board and JCQ examples fit the tension well, and accessibility exceptions are shown. Privacy is framed only as students being searched. Also mention bystanders being recorded.

## Category 2: GitHub Collaboration (19/25)
- **Good:** clean folders, issue templates, a README with all required fields, and a `SOURCES.md` that reads like a research log. Discussions show real exchanges between both members: welcome, topic, planning and a Zoom thread.
- **Gaps:**
  - The README Role column is just "." for both members.
  - All four open issues (#11–#14) were created by one account, and everything is dated Dec 15, which looks last-minute.
  - No peer responses to other groups are visible, and Issue #13 is still open.
  - The About box is empty.
  - I could not verify PRs, branches or per-member commits.
- **Verify before submitting:** the README says the video is "3:00 minutes", but it is 2:59.7. Say "2:59" so it matches.

## Category 3: AI Evaluation Setup (2/25)
`ai-model-1.md` and `ai-model-2.md` are identical 30-line files containing the course instructions, not your prompts or any AI response. Your prompt is strong, since it is customized and includes the rubric and focus areas. It just isn't saved yet.

## Category 4: Reflection Quality (4/25 now)
The structure matches A1–A5 and B1–B4 exactly, but every field is blank. To earn full marks:
- **A1/A2:** exact model names and dates, plus every score and total. For this response, record Claude Sonnet 5.5.
- **A3:** per-category score differences. Note what each model could verify. For example, I could not transcribe your audio, so my video grading rests on the slides and audio structure.
- **A4:** agree or disagree per category with evidence, and name one thing the AI got wrong or missed.
- **A5:** commit or PR links for changes you made, and what you chose not to change and why.
- **B1–B2:** tools, tasks, and one quoted prompt with the useful output it produced.
- **B3:** a real wrong or outdated AI claim and how your `SOURCES.md` fact-check caught it. Models trained before October 2026 may not know these events.
- **B4:** workflow change, what you'd do differently, and one takeaway, with both members' voices visible.

## 3 strengths
1. **Strong source discipline.** `SOURCES.md` has dated primary and secondary sources, a claim → source → status table, and a candid limitations section.
2. **A clear, well-designed video.** The slides are clean, both members present, it ends on the discussion question, and it lands under three minutes.
3. **A balanced, current topic.** It weighs exam security, privacy and accessibility using real 2026 events, and the discussion question names the tension.

## 3 areas to improve
1. **Fill `ai-evaluation/` with the real prompts and full responses.** Use the same prompt for both models for a fair comparison. This is worth up to about 20 points.
2. **Make slide claims match your sources.** Fix the "Issued" ban wording and add College Board, the proctor-indicator slide and the Yonsei/Seoul details to `SOURCES.md`. Add a definition of "multimodal", and give the mechanism slide about 10 s more.
3. **Show collaboration evidence.** Fill in roles and GitHub usernames, close issues #11–#14 through merged PRs with both members involved, and post peer responses. Trim 3–5 s from the video for a safer time margin, and fix the 7-versus-8 slide mismatch.
