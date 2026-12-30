# How this was built: prompts, versions and what changed

## v1: first build

The prompt I gave the coding agent (my own requirements, in my words):

> Build an AI Readiness Scorecard for CTOs for ctaio.dev, as one static index.html.
> Add it as a new item in the top nav bar, like Newsletter, Jobs and Labs on the homepage.
> Don't overload it with design. Follow the homepage's layout, wireframe and colour palette exactly,
> and only add colours that match it. The UI and UX must be easy to use. Keep it under 10 minutes.

What I gave it from the live homepage (read from the page's computed styles):
header #0f0f1a with a thin white border, hero #15152a, amber accent #f59e0b,
Fraunces 900 for headings, Public Sans for body text, 6px button corners, 1152px max width.

Decisions I made:
- One question at a time with a progress bar, so it works on a phone and nobody faces a wall of 10 questions.
- 10 questions over 6 areas (strategy, tooling, code quality, security, skills, measurement), each answer scored 0 to 3.
- The result shows a score out of 100, a tier, a bar for each area and three next steps taken from the three weakest areas. Generic advice is useless, so the steps depend on the answers.
- Keys 1 to 4 pick an answer, and there is a Back button.
- No sign-up and no tracking. The subscribe button only appears after the result, once the reader has had something useful.

## v2: senior engineer review

I had a second agent act as a senior engineer. It read v1 and gave these prompts.

P1, the build prompt it would have written:

> Build one static index.html for ctaio.dev with no frameworks or build step, ready for GitHub Pages: an
> "AI Readiness Scorecard for CTOs". Match the ctaio.dev look: header #0f0f1a, hero #15152a, amber #f59e0b,
> Fraunces 900 for headings, Public Sans for body, 6px button radius. Nav is Newsletter, Jobs, Labs, plus a new
> active "AI Readiness" item. Show 10 questions one at a time, 4 answers each scored 0 to 3, with Back and a progress bar.
> The result shows a score out of 100, a tier, a bar for each area, 3 next steps from the weakest areas,
> a subscribe CTA linking to /newsletter/, and a Retake button. It must be keyboard and screen reader friendly
> and work on mobile. Keep it simple and plain.

P2, the fix prompt:

> In index.html: (a) add a busy flag so pick() runs only once per question, (b) skip the 1 to 4 keys when Ctrl,
> Meta or Alt is held, (c) when the result shows, move focus to the score heading, (d) on amber buttons use dark
> text #0f0f1a, (e) on mobile keep the Subscribe button and hide the keyboard tip on touch screens.
> Change nothing else.

P3, the check prompt:

> Open the page at 375px and 1280px wide. Double-click answers, mash the 1 to 4 keys, finish the quiz with the
> keyboard only, and confirm all 10 answers are saved and the score is right.

What it found in v1, and what I did:

1. **Double click skipped a question.** A second click during the 180ms pause moved on twice and scored the skipped question as 0. Fixed with a busy flag.
2. **Ctrl+1 or Cmd+1 picked an answer** as well as switching browser tabs. Fixed: the keys are ignored when a modifier is held.
3. **White text on amber has low contrast.** Not changed. The live ctaio.dev buttons use white on amber, and the brief was to match the homepage exactly. I'd raise it with their team instead of changing it on one page.
4. **Focus was lost when the result appeared,** and the whole card was read aloud on every question. Fixed: focus moves to the result, and only the question counter is announced.
5. **The buttons claimed to be radio buttons** but didn't support arrow keys. Fixed: they're plain buttons that say whether they're selected.
6. **On mobile the Subscribe button was hidden,** and touch users saw a keyboard tip. Fixed both.

## v3: review fixes shipped

v1 plus fixes 1, 2, 4, 5 and 6 above, deployed to GitHub Pages.

## v4: questions rebuilt on research (the version that's live now)

My prompt:

> Search for research on the psychology of engineers and find a research paper. Design the questions based on that research.

What I used:
- **DORA AI Capabilities Model (Google, 2025):** from a survey of about 5,000 technology professionals, seven capabilities that decide whether AI helps or hurts a team: a clear AI stance, healthy data, AI-accessible internal data, strong version control, small batches, a user-centric focus and quality internal platforms. https://dora.dev/ai/capabilities-model/
- **Choudhuri et al., "What Needs Attention? Prioritizing Drivers of Developers' Trust and Adoption of Generative AI" (arXiv:2505.17418):** a survey of 238 developers at GitHub and Microsoft. Trust depends on output quality and on the tool staying on task, and adoption depends on each person's risk tolerance, motivation and confidence.

What changed:
- The 10 questions now map to those findings, two per area: AI stance, data and context, delivery habits, platform and focus, trust and people.
- The old "security" and "measurement" areas were folded in where the research puts them (access controls under data, outcomes under focus).
- Each next step now says which finding it comes from.
- The footer links both sources.

I kept the same scoring, layout and review fixes, so only the content changed.
