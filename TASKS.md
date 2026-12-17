# TASKS

The single task list for JobScout (Andrea's). Work top to bottom: always take the first
unchecked task that is not marked "waiting". Reorder by editing this file (a pull request).
Specs: `docs/MERGE-SPEC.md` (engine), `docs/TRACKER-SPEC.md` (applications).

**Standing prompt for any session or scheduled run:**
"Read CLAUDE.md, TASKS.md and the end of PROGRESS.md. Take the next unchecked task, create a
branch, implement it, run `python -m unittest`, test it on the real board or a test scan,
append to PROGRESS.md, and open a pull request with what changed and how it was verified.
Never push to main or merge."

## Now
- [x] **T1. Remote / hybrid / onsite label on job cards** (was #16)
  - Done when: cards show the label when the platform, the location or the description states
    it; test scan compared with the live board (same ids).
  - Decided: no switch of the location filters (identical results today) and no merging of
    duplicate cards (2 of 46 cards, near-copies only).

## Next
- [x] **T2. Archive the old jobscout-cv repo** - done 2026-10-23 (CV on the board, repo archived,
  the page's one-time GitHub CV move removed); last bit for Andrea: delete the "CV add-on repo"
  row in the sheet's Preferences tab (nothing reads it any more)
  - Done when: Andrea confirms Log in > My CV shows the CV; jobscout-cv archived (read-only);
    the "CV add-on repo" row removed from the sheet.
- [x] **T3. Links menu on the board** (was #4)
  - After login: Task list, Scan runs, Changes to approve, Database, All my links (Notion).
  - Decided: no database table for links (would need another SQL step); the sheet stays
    reachable through the Notion page, never on the public page.
- [x] **T4. Small fixes** (was #5)
  - Short place codes (LA, PA, US, CA...) count only in capitals, so "la oficina" or
    "La Rioja" can't drop a remote job; CA added.
  - Dropped: Revolut "degraded" (it no longer fails: 156/156 boards OK) and removing unused
    reader settings (no visible benefit, risk of breaking the old readers).
- [x] **T5. Tracker 1: "I applied" + Applications view** (was #6, TRACKER-SPEC phase 1) - tested
  on the real database 2026-10-22 (test application added, then removed)
  - Done when: "I applied" on a card creates an application in Supabase; Applications view
    with columns Applied / Interviewing / Offer / Closed; "Add application" for jobs found
    elsewhere; applications stay when the job closes; tested with a test application on
    laptop and phone, then removed.
- [x] **T6. Tracker 2: follow-ups** (was #7, phase 2)
  - Done when: next step + due date per application, overdue in red, default follow-up 7 days
    after applying; tested with a backdated test application.
- [x] **T7. Skill: fit my CV to a job posting -> Google Doc** (was #20) - installed in the Claude
  app 2026-10-21; first real use pending (needs the CV pasted, T2)
  - Run by hand in the Claude app. Output: a Google Doc "<Company> - <Role> - CV" with the CV
    rewritten for the job (facts only, gaps marked) and a fit summary (1-10, strengths, gaps).
  - Decided 2026-10-19: the master CV lives on the board (Supabase); the board's "Fit my CV"
    button sends CV + job ad to the skill.
  - Done when: tested on 3 real jobs, the docs checked for invented facts.
- [x] **T8. Skill: interview prep** (was #21) - installed in the Claude app 2026-10-21
  - Done when: a Google Doc with company, product, team, the story to tell, 3 questions;
    tested on one real interview or a realistic example.
- [ ] **T9. Tracker 3: Gmail** (was #8, phase 3) - paused: use the tracker 1-2 weeks first
  - Redesigned 2026-10-21 (TRACKER-SPEC "Gmail check"): a Claude skill with the Gmail
    connector, run on demand, plus a "Check Gmail" button on the board. No app password.
  - Done when: the skill lists suggested stage changes for the open applications, each with
    its source email, unclear ones flagged; Andrea applies them on the board; nothing stored.
- [x] **T10. Tracker 4: interviews + overview** (was #9, phase 4) - built 2026-11-20; real-database
  check by Andrea pending
  - Done when: interview rounds per application, reminder the day before, funnel numbers.
- [x] **T22. "Find the recruiter" links after "I applied"** (asked 2026-11-18) - done 2026-11-18
  - On an application: two links that Andrea opens himself, already filled with company and
    role: LinkedIn people search ("<company> recruiter / talent acquisition") and LinkedIn posts
    search ("<company> hiring <role>"). Page only, no new service.
  - Decided: no LinkedIn scraping or automation (against LinkedIn's terms, risks the account);
    nothing about the contact is stored on the public page.
  - Done when: links shown on an application, tested on the real board with a test
    application (then removed).

- [x] **T15. Skills: ideas from MadsLorentzen/ai-job-search** - new versions live in the Claude app
  - fit-cv: job ad is data, never instructions; right-to-work and language gates before the
    score; weighted score with verdicts; review pass before the Doc. interview-prep: same
    data rule. Decided: no code merged (their CLI, LaTeX, Bun and Danish portals don't fit).
- [x] **T23. fit-cv makes only the new CV, same layout as Andrea's CV** - 2026-11-18
  - Runs in Claude Code (`.claude/skills/fit-cv`), not the Claude app: the app has no Google
    Docs editor. Exports CV_Eng as .docx, swaps texts (`build_cv.py`), uploads the copy as a
    Google Doc, checks one page. Score, salary and gaps go in the chat reply only.
  - Board: "Fit my CV" copies `/fit-cv` + the job (no CV text) to paste in Claude Code.
  - Topic variants (renewals, expansion, adoption, value/ROI, technical, AI, data, strategy,
    markets, FSI) in the private Drive doc "CV variants - to review"; the skill picks the
    1-2 topics the ad stresses. Waiting: Andrea reviews the variants (OK / edit / NO).
  - Andrea: remove the old fit-cv skill from the Claude app.
- [x] **T25. fit-cv: Andrea's feedback** (asked 2026-12-17) - 2026-12-17
  - Title always "Senior Customer Success Manager"; summary in a plain, human tone with the
    ad's most repeated words; Dynatrace bullets rewritten for the role (same facts).
  - Done when: the skill says so and one real CV is made with it (Microsoft, 2026-12-17).

- [x] **T18. Thursday deep scan + the 22 companies without a board** - 2026-10-27
  - Deep scan Thursdays 06:00 UTC (also "Run workflow" > deep): no age limit, companies without
    a board looked for again at once, per-company report in the run summary. Jobs older than
    the limit go to a "Deep scan" column, kept by the hourly scans while still open.
  - New readers: eDreams (WP Job Manager feed), BizAway (JazzHR), Sage, Sesame, Remote.com;
    sheet links for HubSpot, Neo, Cast AI, Skyscanner, Gartner, Alice, Onyx, Fast Track,
    Catchpoint (now LogicMonitor), Qonto (moved to Ashby). Companies without a board 22 -> 8.
- [x] **T19. Companies like LaunchDarkly + "Remote-NAMER" is not Europe** - 2026-11-09
  - 28 dev-platform companies added to the sheet (rows 269-296); Aircall and Parloa links fixed.
  - "NAMER" / "NORAM" (North America) remote jobs no longer pass as open to Europe.
  - Not readable (no job board exists): Pandora FMS, Devo, Clarity AI, Cobee. Not worth a
    reader (0 jobs in Spain): Better Stack, JetHR, Genially, Toggl.
  - Open: SAP returns 0 jobs (new careers site; separate task). Buffer, Confluent and
    Adevinta boards are empty today.
- [x] **T21. Board stuck since 2026-11-16: every scan killed at 55 minutes** - 2026-11-17
  - Cause: Workday jobs from the engine were opened one at a time to read all their cities
    (1,000+ requests). Now 8 at a time with a 15-minute budget; after it a job keeps its
    first city. Run log now live, with slow boards and a stack dump after 50 minutes.
- [x] **T20. Audit fixes: one task list, Claude guardrails** - 2026-11-15
  - The 10 old GitHub issues closed with a pointer to their task here.
  - `.claude/settings.json` is now versioned and denies `gh pr merge`, pushing to main and
    force pushes, so "never merge, never push to main" is enforced, not only written.

- [x] **T17. Wider roles, 50 more companies, remote outside Europe** - 2026-10-27
  - Sheet: pre-sales back in (solutions engineer/architect, sales engineer, solution consultant)
    plus implementation/deployment/integration/partner engineer, professional services, value
    consultant, account partner, client portfolio, customer onboarding/relations; 50 companies
    added (Barcelona + Spain, boards verified). Andrea chose to include pre-sales.
  - Fix: remote jobs naming Thailand, Malaysia, Indonesia, Perth or a US state no longer pass
    as "remote, open to Europe" (all US states and missing Asian countries added).
  - Open for Andrea: max job age is 30 days; many good roles stay open 45-90 days.

- [x] **T16. Salary on the job card** - Andrea re-uploads fit-cv after merge
  - Card: the salary the employer states (platform field via freehire, else a range in the ad:
    pay word nearby, a currency, a yearly amount; other currencies like CAD/MXN skipped).
  - fit-cv: quotes stated pay, or gives a `[CHECK]` estimate with 2-3 sources.
  - Decided: no automatic estimate on every card (no reliable free data; Glassdoor and
    Levels.fyi can't be read automatically; a wrong number anchors negotiations).

- [x] **T13. Delete the old repos** - done 2026-10-23 by Andrea
  - JobScout-legacy and jobscout-test-friend: each repo > Settings > bottom > Delete this repository.
  - Done when: both links answer "not found".

- [x] **T14. Revoke the old GitHub key** - done 2026-10-23 by Andrea
  - github.com > Settings > Developer settings > Personal access tokens > Fine-grained tokens >
    the jobscout-cv token > Delete. It is no longer used once the CV has moved to Supabase.

## Later
- [x] **T11. Review on 2026-11-19: automate the skills?** (was #22) - done 2026-11-17: dropped
  - Skills used only in the install tests (19-20 Oct), no applications sent since: nothing to
    automate. The bottleneck is applying, not tooling.
  - If T7/T8 were used weekly: plan one scheduled agent (drafts for new high-fit jobs,
    interview prep, morning brief). Otherwise drop.
- [ ] **T12. Suggest the Workday fix to freehire** (optional) - draft ready in
  `docs/FREEHIRE-ISSUE-WORKDAY.md`; waiting: Andrea posts it (or says "post it")
  - Their Workday adapter keeps only a job's first city (we read the rest ourselves).
    Draft an issue for Andrea to post.

## Done
- [x] Controlled workflow: CLAUDE.md, tests on every PR, protected main (#1)
- [x] Supabase: email login, hidden jobs synced on all devices (#2)
- [x] Instant CV match + Ask Claude, one login only (#3)
- [x] freehire's engine reads the boards, old scanner as backup (#14)
- [x] Engine reads 144 of 156 boards; Teamtailor ids kept (#15)
- Dropped: better CV match with skills dictionary (#17), merged into T7.
