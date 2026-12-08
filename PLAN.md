# IS117 Review 2 — Portfolio Plan
**Owner:** Mishal Khurshid (@mishkhurshid)  
**Plan date:** November 17, 2026; revised November 30, 2026  
**Status:** Planning document; site, review and usability checks not claimed complete  
**Career research source:** [AI Career Research](https://github.com/mishkhurshid/ai-career-research) ([site link listed in its README](https://mishkhurshid.github.io/ai-career-research/); deployment should be checked before citing it as live).

## Purpose, reader and evidence
**Primary reader:** Recruiter or internship hiring manager evaluating an early-career candidate for enterprise AI, data, software, or related technical roles.  
**Owner's goal:** Present a clear, truthful professional story and direct visitors to verifiable work.


## Compare two short approaches
| Approach | Main structure | Benefits | Tradeoff |
|---|---|---|---|

**Decision:** Choose **A, project-first**, because evidence, clear links and readability are the visitor's priority. This is a planned design decision, not a tested user preference.

## Four user stories and observable acceptance checks
1. **As a recruiter**, I want to understand Mishal's focus quickly so I can decide whether to inspect her work. **Check:** On the home page, a reviewer can name her field and identify a featured project without scrolling through long paragraphs.
2. **As a hiring manager**, I want to open each relevant project repository so I can inspect actual work. **Check:** STAR, Tastee Cafe, and the portfolio repository each have a labeled working GitHub destination; any additional AI Career Research or web-server project is identified accurately.
4. **As a visitor on my phone**, I want an easy-to-scan page so I can find relevant content without zooming. **Check:** At approximately 375 px viewport width, menu, project cards and links remain readable and keyboard focus is visible; test result must be recorded after implementation.

## Essential pages / features and destinations
| Page or component | Must provide | Destination / current status |
|---|---|---|
| Home / About | 1–2 sentence introduction; enterprise AI student at NJIT; concise purpose | Planned |
| Projects | 2–4 cards with role, outcome and links; honest descriptions | Planned |
| GitHub profile | Link to own profile | https://github.com/mishkhurshid |
| Project repository 1 — STAR (T-shirt) | Repository and, when working, site | https://github.com/mishkhurshid/is-117-brand-studio / https://mishkhurshid.github.io/is-117-brand-studio/ |
| Project repository 2 — Tastee Cafe (group business) | Repository and research documentation site | https://github.com/mishkhurshid/is117-group-business / https://mishkhurshid.github.io/is117-group-business/ |
| Project repository 3 — Portfolio (this project) | Own GitHub repository and future deployed site | https://github.com/mishkhurshid/is117-portfolio (created; live site not yet deployed) |
| Optional featured project — AI Career Research | Existing career research repository | https://github.com/mishkhurshid/ai-career-research |

**Record location:** This plan now lives in the individual portfolio repository. Earlier initial drafting was recorded in AI Career Research; see its commit history.

## Brand, visual style and honest persuasion
- Tone: confident, straightforward, welcoming, evidence-led.
- Visuals: warm neutral background, deep ink text, muted accent; large readable headings and restrained card layout. Reuse the preference for clean typography and short copy developed during STAR; adapt for professional hiring audience.
- Persuasion: link directly to work, show concrete contributions and tests; do **not** invent testimonials, skills, metrics, employers' endorsements, or awards.

## Verification plan (not yet performed)
| Planned check | Pass condition | Evidence location |
|---|---|---|
| Mobile + keyboard | 375 px width readable, keyboard navigable, focus visible | Reviewer observations/screenshot after building |
| Story acceptance | Reviewer can identify field and locate 3 project repo links within a short visit | Actual reviewer comment with outcome |

## Feedback → decision → revision → verification
**Reviewer request:** Evaluate whether a recruiter can quickly identify the student's focus and reach all required professional destinations; identify missing or confusing links. Use a GitHub issue.  
**Current state:** Review requested/planned; no real external reviewer comments or retests claimed yet.  
For each incoming issue: record **implement / investigate / defer / decline** with reason → reference issue number in documentation/code commit → link change → record actual check → ask reviewer to retry → only close if resolved.

## Immediate open work
- Publish a documentation or portfolio website when ready and record its actual deployed URL.
- Request actual peer feedback and document decision, linked revision, verification and reviewer retry.
- Build/deploy the portfolio in a later milestone, not required for Plan.
- Verify AI-assisted text and project claims against originals.

**AI disclosure:** AI helped organize and draft this plan. Owner must validate accuracy, decisions, links and any claimed check before submission.

## December 1 checkpoint — proposed decisions for owner review
- Target role: AI/data application developer intern; related longer-term direction: Forward Deployed Engineer. Main task: inspect a project contribution and open its repository quickly.

### Project stories and checks
- STAR: individual classroom storefront, brand research, minimalist design and demo shopping interaction. Evidence: [SPEC and code](https://github.com/mishkhurshid/is-117-brand-studio). Check: reader can identify the design decision and open its source.
- Tastee Cafe: group classroom concept with Aryanna; research, positioning and documentation. Evidence: [team record](https://github.com/mishkhurshid/is117-group-business/blob/main/docs/team-and-review.md). Check: on a phone, reader can distinguish individual and team contributions and open the source. Confirm exact personal contributions against commits before publishing.

### Frameworks and React
| Tool | Benefit | Tradeoff |
|---|---|---|
| Next.js | React components and static export | Requires export configuration and repository base path |
| SvelteKit | Static adapter and reusable Svelte components | Additional syntax to learn |
Proposed choice: Next.js, to practice React and reuse project cards. Official [Next.js static export docs](https://nextjs.org/docs/app/guides/static-exports) confirm output: export generates an out directory; [SvelteKit docs](https://svelte.dev/docs/kit/adapter-static) confirm its static adapter. Publish static output to GitHub Pages and check asset paths and links. No backend or form library needed initially.
React example: a ProjectCard component can display STAR or Tastee Cafe using different props. State could remember whether a visitor expanded project details; updating it changes the displayed content. Checked against [React state docs](https://react.dev/learn/state-a-components-memory). Student reports completing the documentary activity on November 30; the ProjectCard and expanded-details state example above is the proposed site application.

### Accessibility, privacy and measurement
- Keyboard: Tab/Shift+Tab through navigation and cards; visible focus, logical order, Enter opens links. Phone: 375px and actual phone if available; no horizontal scrolling, readable text, correct links. Check contrast and meaningful image alt text; use owned or licensed images and system fonts. If a link fails, offer a clearly labeled repository fallback.
- Measure task success: ask three consenting classmates to find Tastee Cafe contribution and open code within 60 seconds without help. Use phone stopwatch and anonymous tally; target 3/3, note obstacles and revise. No actual test claimed.

### AI review and GitHub feedback decisions
AI proposed layout, then framework, then checks; owner approved the clean project-first design and proposed framework on November 30. Official documentation checked for static export and React state. No implementation code requested for this checkpoint.
- [STAR #12](https://github.com/mishkhurshid/is-117-brand-studio/issues/12): investigate size-guide evidence before promising improvements; portfolio should distinguish existing features from future work.
- [STAR #13](https://github.com/mishkhurshid/is-117-brand-studio/issues/13) and [#14](https://github.com/mishkhurshid/is-117-brand-studio/issues/14): defer additional imagery until permissions and usefulness are checked; use concise evidence screenshots instead of decorative images initially.
- [Tastee #5](https://github.com/mishkhurshid/is117-group-business/issues/5): incorporate distinction between verified research and hypotheses into project story; do not claim actual customer validation.

Guide: https://keithwilliams.org/is117-demo-days/process/project-plan/

### November 30 owner confirmation


Privacy update: public pages omit personal profiles and contact details. Project evidence remains available.
