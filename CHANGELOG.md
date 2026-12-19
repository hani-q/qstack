# Changelog

## [3.0.1.0] - 2026-12-19

### Fixed

* A scripted install now puts the optional collections into Antigravity as
  well. When `~/.gemini/config` exists, the installer names Antigravity to the
  skills CLI alongside Claude Code, Codex, and `~/.agents`, so Matt Pocock's
  skills, Cloudflare's `security-audit`, the Trail of Bits skills, and tstack
  are linked into `~/.gemini/config/skills`. Before, only QStack's own skills
  reached Antigravity. Re-run `./install` with the collections you use to add
  them there.

## [3.0.0.0] - 2026-12-18

QStack drops from 39 skills to 10. An audit against current frontier models,
checked by three reviewers from different model families and against
Anthropic's published guidance on trimming instructions for Claude 5 models,
found that part of the catalogue restated what those models already do. The
maintainer then chose to retire the planning, orchestration, and review
skills as well. What remains is verification, diagnosis, and rewriting
answers.

### Removed

* The plan lifecycle: `/qstack-plan-prior-art`, `/qstack-plan-to-html`,
  `/qstack-update-plan-assets`, `/qstack-ask-plan-open-questions`,
  `/qstack-ui-prototype`, `/qstack-loop-no-nonsense`,
  `/qstack-loop-trequartista`, `/qstack-plan-adherence-review`,
  `/qstack-plan-close`, and `/qstack-serve-plans`, with the plan template and
  its updater. Plan folders already in a repository are not touched: a
  rendered `plan.html` and its board still open from disk, but nothing in
  QStack reads, updates, or serves them any more.
* Review and shipping: `/qstack-review`, `/qstack-security-review`,
  `/qstack-pr`, `/qstack-babysit-pr`, and `/qstack-t3-see-it-out`. The
  optional tstack collection covers filing and babysitting pull requests.
* Orchestration: `/qstack-slalom`, `/qstack-t3-gegenpress`, and
  `/qstack-choose-model`.
* Engineering practice: `/qstack-how`, `/qstack-model-the-domain`,
  `/qstack-separate-before-serializing-shared-state`,
  `/qstack-make-operations-idempotent`, `/qstack-encode-lessons-in-structure`,
  `/qstack-foundational-thinking`, `/qstack-build-the-lever`, and
  `/qstack-libero`.
* `/qstack-delete-comment`, `/qstack-reflect`, and `/qstack-next`.
* This repository's own `qstack/` folder: two historical plan records, their
  template copy, and the plan helper scripts.
* The CI checks that covered only those skills: template sync, plan asset
  update, card references, board deep links, board fold, the model catalogue
  script, and the comment token checker.

### Changed

* Re-running `./install` removes its own copies and links of the 29 retired
  skills and rewrites the `## qstack` routing block to the 10 that remain. A
  directory with a retired name that the installer did not create is left
  alone.
* `/qstack` lists what is installed and no longer recommends a next skill.
* `/qstack-fix-root-causes` states its generic debugging steps in one
  paragraph and keeps the rules that go beyond default behaviour, along with
  the constraint-tracing method.
* `/qstack-prove-it-works` and `/qstack-blast-radius` no longer mention an
  execution record.

## [2.17.3.0] - 2026-12-18

### Added

* The installer offers Theo Browne's
  [tstack](https://github.com/t3dotgg/tstack) as an optional collection,
  pinned to a reviewed commit. It installs all ten of its pull request
  workflow skills together, because they call one another. `--with-tstack`,
  `--without-tstack`, and `--yes` work like the other collection flags, and
  `/qstack` lists the skills under `tstack` once installed. tstack is skills
  only and writes no instruction file.

### Fixed

* An optional collection prompt answered `No`, `nO`, or a refusal with
  surrounding spaces now skips the collection. Before, only `n`, `N`, `no`,
  and `NO` counted as a refusal, and anything else installed it.

## [2.17.2.0] - 2026-12-04

### Changed

* `/qstack-t3-see-it-out` now uses `gpt-6.2-astra` as its default reviewer.
  `--reviewer astra` means `gpt-6.2-astra`, and `--reviewer sol` still selects
  `gpt-6.1-sol`.

## [2.17.1.0] - 2026-11-22

### Added

* `./install` now installs into Antigravity. When `~/.gemini/config` exists it
  links every skill into `~/.gemini/config/skills`, the global skills folder
  Antigravity discovers, with the same ownership markers, reinstall, and
  uninstall behaviour as the other harnesses. A `~/.gemini` folder without
  `config/`, which may be Gemini CLI alone, is left untouched. `/qstack` and
  `/qstack-next` list skills from that folder too. The shared instruction
  block is not written to Antigravity's `~/.gemini/GEMINI.md`.

## [2.17.0.0] - 2026-11-21

### Added

* `/qstack-delete-comment [path]` audits the code comments in a repository or
  directory and removes them without losing knowledge. Every comment gets one
  category: a tautology or a stale comment is deleted, an excuse is deleted and
  its defect filed as an issue or listed for approval, and a decision record
  moves into an ADR under `docs/adr/` before it goes. Large sweeps are
  classified in parallel batches with every comment ID accounted for. The
  bundled `qstack-comment-tokens check` proves that only comments changed by
  comparing each modified file's non-comment token stream against the base,
  catching merged tokens, lost backslash continuations, and edits inside
  strings, for C, C++, Objective-C, and Python, with a pluggable lexer for
  other languages. The skill then builds, runs the tests, and tightens the
  repository's comment-ban ratchet, deferring to the repository's own lint
  wherever it has one.

## [2.16.1.0] - 2026-11-06

### Added

* `/qstack-recap [brief|full]` recaps the whole current thread, from its
  first message, for a user who has lost its context: where things stand, what
  was found, what was done versus only proposed, and what the user must
  decide. It fires on its own when the user says they have lost context, and
  `/qstack-ste` now steps aside for it.

## [2.16.0.0] - 2026-10-18

### Added

* `/qstack-t3-see-it-out` takes finished work in a T3 Code thread all the way
  to merged. It runs `simplify`, opens the pull requests through `/qstack-pr`,
  and has another model, `gpt-6.1-sol` by default, review each one under the
  `/qstack-review` contract. The thread confirms and fixes each finding, then
  starts a fresh review round on the new head. A pull request merges once a
  round scores 5/5 at its current head and its required checks are green,
  in dependency order across stacked branches and submodule pins. After five
  rounds it asks whether to keep going, merge, or stop. `--reviewer astra` or
  `both` changes the reviewer, `--no-merge` stops at 5/5, and
  `--skip-simplify` skips the first pass.

## [2.15.1.0] - 2026-10-09

### Added

* `/qstack-t3-gegenpress` shows the chosen lineup as an inline HTML team sheet
  in the T3 thread: a stadium with scrolling advertising boards down both
  touchlines and a grass pitch with full markings, netted goals, and corner
  flags. Each role stands in its football position, every player wears the
  club jersey with the model maker's name on it, the user is on the
  touchline as manager, a ball is worked from the keeper up to the striker
  for a goal, and the full lineup table sits under it. The run waits for the
  user to type `kick-off`, name a substitution, or abandon before anything
  is launched. Without inline HTML it falls back to a Markdown table.

## [2.15.0.0] - 2026-10-08

### Added

* `/qstack-t3-gegenpress` runs a small unplanned task as a lineup of roles
  inside a T3 Code thread: an architect, a second opinion, an executor, an
  adversary, a final reviewer, and a workhorse. It asks for each role's model
  and reasoning effort through the question tool, drawing the options from
  T3's live catalogue, and keeps every reviewer in a different model family
  from the code it reviews. Units run as `delegate_task` children with role,
  mode, and effort set on every launch and read back against the lineup. The
  adversary presses the result round by round until nothing confirmed remains
  or the round cap is hit, then the final reviewer, `/qstack-prove-it-works`,
  and `/qstack-libero` close the run. Outside T3 Code it stops and points at
  `/qstack-slalom`.

## [2.14.0.0] - 2026-10-06

### Added

* `/qstack-security-review` reviews a pull request, a branch, the working
  tree, a directory, or the whole repository for exploitable security defects
  and reports them with the same computed score as `/qstack-review`. It carries
  its own change review, adapted from the prompt and the hard exclusion rules
  of Anthropic's `claude-code-security-review` action, so denial of service,
  rate limiting, resource leaks, and other low-signal classes never reach the
  report. On every run it lists the security collections installed on the
  machine and asks which to add, runs each one under a source-only, nothing-
  written-in-the-repository limit, and merges everything into one report with
  a "Not checked" part naming what was excluded, blocked, or declined.
* The installer offers two more optional collections, each pinned to a
  reviewed commit: Cloudflare's `security-audit` skill for whole-codebase
  audits, and the three Trail of Bits skills that review application code
  from their own directory alone, `entry-point-analyzer`,
  `supply-chain-risk-auditor`, and `sarif-parsing`. `--with-security-audit`,
  `--with-trail-of-bits`, and their `--without-` forms work like the existing
  collection flags, and `--yes` takes them too. The skills CLI is told which
  harnesses to write to and not to prompt, so a scripted `--yes` completes.
  `/qstack` lists both collections once installed, through a listing script
  it now ships and `/qstack-security-review` shares.

## [2.13.6.0] - 2026-10-02

### Added

* `/qstack-ste [level]` rewrites the previous answer in ASD-STE100 Simplified
  Technical English, keeping every fact, the same reader, and roughly the same
  length. The level from 1 to 100 snaps to three tiers: light applies the seven
  rules that matched real confusion in a week of transcripts, standard adds the
  sentence limits and verb rules, full adds the approved-word dictionary. It
  fires on its own when the user quotes the last answer back or says they do
  not understand it without asking anything new, and steps aside when the gap
  is in the idea rather than the wording.

## [2.13.5.0] - 2026-09-22

### Changed

* The installer now gives Claude Code and Codex one shared `AGENTS.md`, removes
  QStack's retired blocks from `~/.claude/CLAUDE.md`, and enables Claude to read
  `AGENTS.md` alongside project `CLAUDE.md` files. General and repository
  instructions are shorter while keeping the requested writing rules.

## [2.13.4.0] - 2026-09-22

### Added

* `/qstack-babysit-pr` watches an existing pull request through review and CI,
  verifies bot findings against the source, fixes real issues within the
  original goal, and reports when the latest head is green or blocked. Adapted
  from Theo Browne's "Babysit PR" skill with a link to his explanation.

## [2.13.3.1] - 2026-09-21

### Changed

* `/qstack-be-concise` now always answers as a list. Bullets are the default;
  a numbered list is used only when the content is genuinely ordered or
  counted, such as sequential steps, a ranking, or items the previous answer
  already numbered. One bullet counts as one line against the length guide.

## [2.13.3.0] - 2026-09-21

### Added

* `/qstack-choose-model` bridges the tier map into the form each harness
  launches by. `codex-agents` writes one custom agent file per tier under
  `~/.codex/agents/` (`qstack_strong`, `qstack_standard`, `qstack_cheap`, and
  `qstack_reviewer` with a read-only sandbox when `--reviewer` is given), so
  a Codex loop spawns by agent name and a mixed tier is honoured with any id
  the proxy serves. `aliases` reports what Claude Code's four subagent
  aliases resolve to from `ANTHROPIC_DEFAULT_*_MODEL`, the three-slot remap
  that harness offers. Both loops and slalom point at the new "Launching a
  tier in each harness" section; tests cover both bridges.

## [2.13.2.0] - 2026-09-21

### Added

* `--reviewer <model>` on both execution loops pins every adversarial
  reviewer the run launches to one model, resolved and probed through
  `/qstack-choose-model` like a worker, recorded as `Reviewer` in
  `execution.md` beside `Review mode`, and read back on resume. It may not be
  the orchestrator: that is the self-review the review mode forbids. Absent,
  reviewers inherit the session model as before. Review is where a model's
  general Intelligence Index outranks its Coding Index, so a model the tier
  map passes over for code is the natural reviewer.

## [2.13.1.0] - 2026-09-21

### Fixed

* `/qstack-choose-model` tiers are (model, effort) cells, not a model with an
  effort label bolted on. Artificial Analysis scores each effort separately
  and the spread is large (`gpt-5.6-luna` 71.4 at default, 44.2 at `low`), so
  the old rule could hand the cheap tier the worst cell in the table. The map
  now carries `reasoning` per tier, `cheap` never lands on a cliff, and the
  test pins it. On the board, the gate card reads `orchestrator` in its meta
  line and its lane is titled "Orchestrator · the final review" instead of
  "No model hint".

## [2.13.0.0] - 2026-09-21

### Added

* The board answers "who is going to do what". A `Lanes: Epic | Model`
  switch in the filter row regroups the same cards by the model hinted to
  work them, heaviest lane first, with reasoning still on each card and the
  gate card and unhinted cards in their own lane. The card dialog gains a
  "Change model" panel: pick a model already on the board or type one, pick
  a reasoning effort or keep the current one, and copy the prompt it composes
  for the session that owns the board; the prompt names only what the reader
  changed, and a draft survives the dialog's live refill. The board still
  writes nothing.
* A `rehint` board event (`card`, `actor`, one or both of `model`,
  `reasoning`, `reason`) changes a card's routing hint without rewriting the
  `created` line. The fold applies the latest one and marks the card
  "(rehinted)"; an event with neither field is a bad write. Documented in the
  protocol, the template README and `model-routing.md`; the fold fixture
  gains the case and emits a `model` fact per card.

## [2.12.0.0] - 2026-09-20

### Added

* `/qstack-choose-model` picks the model and reasoning effort for one piece of
  work from the models this machine can actually reach and the scores that
  exist for them. Its `scripts/qstack-models` discovers the catalogue from
  the CLI's own proxy settings (`QSTACK_MODELS_URL` override, then Codex's
  `model_provider` base URL, `ANTHROPIC_BASE_URL`, `OPENAI_BASE_URL`, then
  the harness built-in list, then a question), scores it with the Artificial
  Analysis Data API free tier when `ARTIFICIAL_ANALYSIS_API_KEY` is set
  (cached a day, source and date always named), tiers it strong / standard /
  cheap with the orchestrator excluded, resolves a typed name to the closest
  catalogue id, and emits a one-line probe that proves a model launches
  before any card is claimed. Breakdown now calls it per hinted card, both
  loops call it at startup and for unhinted cards, and slalom uses it to
  resolve and probe `--workers`. Nothing hardcodes an address or a model
  list; without a key the tier map falls back to a static ordering and says
  so. Keys are paired to the host they were issued for, score matching is
  order-free so `claude-haiku-4-5-20251001` meets `claude-4-5-haiku`, and
  `scripts/test-choose-model` pins the pure functions. Prompted by an invented slug reaching a board unchecked.

## [2.11.0.1] - 2026-09-20

### Fixed

* The model examples in `/qstack-slalom` and `model-routing.md` named a
  worker slug, `codex-5.6-seoul`, that no harness has. It is now `gpt-5.6-sol`,
  and `model-routing.md` says how a hint resolves at dispatch and that a
  Claude Code session records a fallback for a `gpt-*` hint rather than
  launching it silently. Found while hinting the first board.

## [2.11.0.0] - 2026-09-20

### Added

* Model routing for planned work. A `created` board event may carry `model`
  and `reasoning`, a hint the breakdown pass sets when the plan gives a reason
  (a live target, a gate blocker, a 5-point seam; or, the other way, a
  mechanical rename). Both execution loops take `--orchestrator <model>
  --workers <model>[,...]`, the same pair `/qstack-slalom` takes, resolve each
  card to its hint when the tier allows it and to the first worker otherwise,
  record the resolved `model` (and any fallback) on the `claimed` event, and
  never launch an implementation subagent on the orchestrator model.
  `--reasoning low|medium|high` sets the default effort, `medium` when absent,
  and both values are recorded in `execution.md` beside the review mode so a
  resumed run reuses them. Points still size the
  card; the hint sizes the brain. The board renders the hint on the card and
  in the dialog. Reference: `skills/qstack-plan-to-html/references/model-routing.md`.
  Without the two arguments every loop runs exactly as before.

## [2.10.0.0] - 2026-09-16

### Added

* `/qstack-pr` gets a finished branch ready for a human reviewer and opens the
  pull request only on the user's word. It resolves the scope the way
  `/qstack-review` does, stops when the branch has uncommitted work, an open
  board card, or an unmet landing rule read from the repository's own
  instruction files, and otherwise writes the handoff a reviewer reads before
  the diff: reading order, a change map in pseudocode, a Mermaid diagram only
  where a sequence, ownership, or state changed, test evidence taken from the
  git log and a real run, and plan clause links with the adherence score when
  the work had a plan. Nothing in the body is claimed; each line traces to the
  diff, the log, or a command run in the session. It shows the title and body,
  asks one structured question, and on "Open it" creates or updates the pull
  request and registers it with the host, pushing the branch first when it is
  not on the remote yet. It never force-pushes, rebases, or merges.
  Prompted by Matt Pocock's question about making AI-authored pull requests
  easier to review.

## [2.9.1.0] - 2026-09-16

### Changed

* `/qstack-slalom` asks how hard the worker models should think. Its arguments
  name the models but never the reasoning effort, so the skill asks for that
  every run through the host's structured question tool, after the task is
  stated and before the split, in the shape both loops use: the question, a
  product-manager rephrasing, an ELI10 version, and options with the
  recommended one first. The answer becomes `effort` on every launch and
  appears in the run's report. An answer is never carried over from an earlier
  run or inferred from the task.

## [2.9.0.0] - 2026-09-16

### Added

* `/qstack-slalom <orchestrator> <workers> [task]` runs a small task that was
  talked through but never planned. The session must be on the named
  orchestrator model, which reads, splits the task into units with disjoint
  files, runs the units as a dynamic workflow with every subagent pinned to
  one of the named worker models, and integrates and verifies the whole
  result itself. In Claude Code that is the `Workflow` tool, and invoking the
  skill is the opt-in that tool requires; elsewhere the same shape is built
  from the harness's subagent launcher. No subagent
  ever runs on the orchestrator model: every launch names its model, each
  subagent reports the model it ran as, and a unit that comes back on the
  wrong model is reverted and relaunched. It writes no plan, board, or
  execution record.

## [2.8.0.0] - 2026-09-16

### Added

* `/qstack-ask-as-questions [role]` collects every open question the previous
  answer left for the user and asks them through the host's structured
  question tool, one round at a time. Each question is rephrased for the named
  reader (product manager by default) under the explain-for role table, given
  an ELI10 version, and offered as lettered options with the recommended one
  first. It reads the conversation, not the plan; a plan's open questions stay
  with `/qstack-ask-plan-open-questions`. It writes nothing.
* `card-ref` ships in `skills/qstack-plan-to-html/template/` and installs into
  a repository as `qstack/scripts/card-ref`. Given a plan slug and one or more
  card ids it reads `board-events.js`, resolves each card's current title, and
  prints `T-401 "title" <link>`. The link is the served board URL when a plan
  server is running and the repository path otherwise, both anchored at
  `#board-card-<id>`. An unknown id exits non-zero.

* `serve.sh` writes `qstack/.serve` with its bind address, port, and pid while
  it runs, and removes the file on exit. `card-ref` reads that file to build
  served links and ignores it when the pid is dead.

### Changed

* `board-protocol.md` gains a "Naming a card" rule: the first mention of a card
  in any text a human reads is the id, the quoted title from the card's
  `created` event, and a link. Later mentions in the same message may use the
  bare id.

* Both loops ask every parked question in one round, in a fixed shape: a
  one-line index, then per question the card's `card-ref` line, the engineer's
  question, a product-manager rephrasing, an ELI10 version in two or three
  sentences, options that each say what happens, what it costs, and which cards
  they unblock, with one marked recommended and listed first, and a last line
  pointing at the card note and `execution.md`.

* Loop progress output is one line per board transition while a run is in
  progress, with a summary only when a wave folds. Everything else goes in
  `execution.md`.

* Stand-down and the final report follow a set template: a counts line, a table
  holding the cards this run touched plus every `blocked` card whichever actor
  holds it and one last row counting the open cards this run never touched, one
  row or line for bad writes and deviations, and one line each for waves,
  review, validation, and the execution file. Adversarial reviewers receive
  `card-ref` lines and report findings against `T-99 "title"`.

## [2.7.1.0] - 2026-09-05

### Changed

* `/qstack-fix-root-causes` also traces a constraint presented as fixed. When
  a cost, an estimate, a limit, or "we always do it this way" arrives, the
  skill quotes the claim and its source, breaks it into the parts that produce
  it, and tags each part as fixed by physics or a measured limit, priced by a
  contract or policy that can change, or inherited from habit or an old
  estimate. It computes the floor from the fixed parts, reports what the gap
  is made of, and names the cheapest test. Inside a plan an inherited
  constraint becomes an open question, never a requirement. The skill stays
  read-only; the failure branch is unchanged.

## [2.7.0.0] - 2026-09-05

### Added

* `/qstack-ui-prototype` builds a clickable static HTML mock of the one or two
  screens under discussion and keeps it in the repo. Standalone, it lands under
  `qstack/compound_engineering/prototypes/<slug>/` with a short README. Attached
  to a plan, it lands in `plans/<slug>/prototype/` and is embedded in
  `plan.html` as a `Reference` sheet holding an iframe and a link that opens the
  mock in its own tab. The mock is evidence for the plan's clauses, never a
  requirement. No framework, no build step, no network: the file opens from
  disk on a machine that has never heard of QStack. A plan adopts an existing
  standalone prototype by moving it, so there is never a second copy.

* The skill carries its design guidance on disk so every harness reads the
  same text offline: Anthropic's `frontend-design` skill, vendored verbatim
  under Apache-2.0 at a pinned commit, and a checklist adapted from the
  `quick-reference` and `pro-rules` references of ui-ux-pro-max under MIT.
  `skills/qstack-ui-prototype/scripts/check-upstream` reports when either
  source has moved. Both are recorded in `THIRD_PARTY_NOTICES.md`.

### Changed

* `/qstack-plan-to-html` runs the prototype pass after the open questions are
  answered and before the board is cut. The pass asks once, with a yes default,
  only when the plan changes something a person will look at. `--prototype`
  answers without asking and `--no-prototype` skips it. Verification runs again
  afterwards because the pass adds a sheet.

* `/qstack-plan-prior-art` reads `qstack/compound_engineering/prototypes/*/README.md`
  and reports a seventh finding, prototypes already drawn for a screen the new
  plan changes, so the prototype pass can adopt the folder instead of drawing
  it twice. The finding holds even in a repository with no plans yet.

## [2.6.2.0] - 2026-09-05

### Added

* `/qstack-explain-for [role] [product]` rewrites the previous answer for a
  named reader, such as a product manager, CEO, CMO, engineering manager, sales,
  or support, framed around the product that reader owns. The role sets what
  the rewrite leads with, keeps, and drops; the product sets its vocabulary.
  When the product is not what the codebase builds, each technical concept is
  mapped onto that product's nearest feature and the mapping is named once.
  With no arguments it explains for a product manager of the inferred product.
  It controls the lens only; chain `/qstack-be-concise` to control length.

## [2.6.1.0] - 2026-09-05

### Added

* `/qstack-libero` interrogates finished work against its goal and removes
  what the goal did not require. It restates the goal, names the assumption
  behind each file, abstraction, flag, dependency, and test the work added,
  reports the sorted list, then deletes first, simplifies second, optimizes
  only against a measurement, and automates last. It never cuts validation at
  a trust boundary, error handling that prevents data loss, security,
  accessibility, or a documented repository invariant. Explicit invocation
  only, because it edits and its natural trigger would match every finished
  task. Inside a QStack execution loop the implementation ladder and the
  adversarial reviewer already cover this ground; the skill is for work outside
  a loop, or a finished branch before a pull request.

## [2.6.0.1] - 2026-09-05

### Changed

* The shared Claude and Codex instructions now explicitly require removing all
  mannered prose.

## [2.6.0.0] - 2026-09-03

### Added

* `/qstack-update-plan-assets` refreshes a repository's shared plan scripts,
  styles, documentation, and fonts from the installed QStack template. It
  replaces only files proven older, preserves target-only files, and leaves
  every plan document and execution record untouched. Its deterministic copier
  rejects paths outside the template and symlinked destinations, writes each
  file atomically, and converges when rerun.

### Changed

* `/qstack-plan-to-html` now checks an existing shared template before rendering
  and applies clearly newer installed assets without asking for another
  approval. Ambiguous or repository-owned differences still stop for a human
  decision. The renderer package carries the update workflow and copier, so a
  `qstack-plan-to-html`-only install can perform the automatic refresh without a
  second skill package.

## [2.5.0.0] - 2026-08-31

### Added

* The execution board has a `Show` filter: one chip per column plus `All`, each carrying its count, and pressing one leaves that column alone on the board. It is a view control and nothing else, so it moves no card, appends no event, and changes no URL. A lane with nothing in the chosen column is hidden rather than left as a head over an empty row, and a board with no cards has no filter at all. The choice is kept in `localStorage` under the plan's own path, so two plans opened from disk do not share one filter and a browser with storage off simply forgets it between visits.

* Pressing a card id opens that card in full, in a modal holding everything the column has to drop: every note rather than the last, every flag, `Needs`, `Unlocks` and `Related` uncapped, the full file paths, and the card's own slice of the event stream in file order, which is the first time a plan can be read as one card's history rather than as a whole board's. Clicking anywhere else on the card opens the same thing. A card id inside the modal retargets it instead of scrolling something behind it, and a `§ref` closes it and opens that clause in the plan view. The 3-second reload refills an open card, so one left open is one being watched, and `Escape`, the backdrop and `Close` all close it.

* `board.js` builds both controls from `.board` rather than reading them out of `plan.html`. A plan whose markup was frozen when execution started gets them by loading the stylesheet and the script, with no edit to the document itself.

* A card can cite the section of `execution.md` where its reasoning was written, through a new optional `entry` field on any board event after `created`. The card shows a `Ledger` row and the dialog names the file; both open it in their own tab, because the board is polling and may have a filter set and a card open. The event carries the anchor slug alone and the board builds `execution.md#<slug>`, so no event can put a scheme, a path or a `javascript:` URL into a link, and a slug that is not lowercase letters, digits and hyphens is a bad write the card reports rather than a link nobody meant. Most cards carry no entry: most cards close in one line, and inventing a section to have something to cite is worse than citing nothing.

* `scripts/fixtures/board-fold-events.js` gained two cards that exercise `entry`: one citing a well-formed anchor, one citing `execution.md#T-18 Deviations`, which is not one. The second folds to a flagged card, so both the accept and the reject path are now facts every implementation of the fold has to agree on rather than behaviour only `board.js` has ever run.

* `board-protocol.md` gained The ledger entry, which is the rule that makes the field worth having. Reasoning is written once, in `execution.md`, under an anchor placed above its heading so the target survives a reviewer rewording it. `note` keeps the one line that belongs to the board: a blocked card's question, which files it wrote to, `review mode final`, what an `8` splits into. A `note` restating a ledger section was the same paragraph maintained in two files, and only one of them can ever be corrected: `board-events.js` is append-only, so the board would keep the first draft after review fixed the ledger. Both loops read that one file, so the rule cannot say two different things.

### Changed

* A board column is 216px at its narrowest rather than 168px, and the lane scrolls sideways under it. A card is now a known width on any screen instead of whatever the window had left over after six columns, which is what made a card look skewed on a narrow one. What a card drops to hold that width is clamped rather than cut: the title at three lines, the note to the last one, `Related` to three, and a long actor slug or file path with an ellipsis. All of it is in the card dialog, and the card border and the state line still say a flagged card is flagged.

### Fixed

* A card no longer overruns the column it was drawn in. Every grid on the board that holds card text was declaring `display: grid` with no template, which puts its children in an implicit `auto` track; an implicit track sizes to max-content and overflows its own box instead of shrinking to it, so a single long actor slug, title or file path pushed a card sideways across the column beside it. Each of those grids now names `minmax(0, 1fr)`.

## [2.4.0.1] - 2026-08-31

### Fixed

* The `qstack-review` plan's `outcome.md` recorded that nothing had been committed and no pull request existed, which was true when written and false from the moment it merged. Its front matter now reads `shipped` with the real merge commit, the open follow-up asking for a commit is closed, and the plan index says shipped. The correction is stated in the file rather than quietly overwritten, because a plan record is what `/qstack-plan-prior-art` reads before the next plan in that area.

## [2.4.0.0] - 2026-08-30

### Added

* `/qstack-review` reviews a pull request, a branch against its base, or the working tree, and reports findings with a score rather than a verdict. It reads two layers of rules: a generic correctness baseline that ships with the skill and applies in any repository, plus the repository's own `CODE_REVIEW_RULES.md` at the root and in every directory holding a changed file, where a nested file governs only the files below it. Every finding carries a `path:line`, the consequence, and the smallest fix that removes it, and the score is arithmetic over the P0, P1, and P2 counts rather than a number a reviewer picks. With no rules file anywhere the report says the baseline ran alone, so an unruled repository reads differently from a clean one. The skill is manual only and report-only: it writes no file, posts no comment, appends no board event, and commits nothing.

### Changed

* Every execution board now ends with a `Review` epic holding one gate card: the whole-plan review, made visible so `/qstack-plan-close` can see whether it happened. The card holds the plan's `execution.md`, launches a fresh plan-adherence agent and a fresh code-review agent against one shared fingerprint, and closes only when both pass or a human records an override naming every finding accepted unfixed. Blocking findings become remediation cards beside it; P2 findings are recorded and block nothing.
* The ready set gained a fifth condition: the gate card is ready only when every other card on the board is `done` or `split`. `depends_on` could not carry this, because it is a snapshot taken at breakdown while the file is append-only, so a card appended later could never join it. Boards written before this release have no `Review` epic and are unaffected.
* The gate card does not count against `--parallel` while it is in `review`, so a serial run cannot deadlock waiting for remediation cards it has no slot to claim.
* In `final` mode the Review column now holds the gate card rather than staying empty. It is empty only under `none`.
* Breakdown refuses a board with no `Review` epic, except when appending cards to an existing board or recovering one written before this release.

## [2.3.1.0] - 2026-08-27

### Fixed

* Reinstalling on Linux no longer aborts with `chmod: invalid mode`. Before rewriting `CLAUDE.md` or `AGENTS.md`, the installer reads the existing file's permission bits so it can put them back on the replacement, and it asked BSD stat first. GNU stat reads that spelling's `-f` as `--file-system`, so it took the format string as a second path, printed filesystem statistics for the real file, and exited non-zero, which then appended the real mode to that output. `chmod` was handed six lines of block counts and refused. The installer now asks GNU stat first, because BSD stat rejects the GNU spelling cleanly while GNU stat fails messily on the BSD one. Only reinstallation was affected: a first install writes a fixed mode, and the failure stopped before the file was replaced, so no instruction file was corrupted. Failed runs did strand a `CLAUDE.md.qstack-final.XXXXXX` file next to the original, which is safe to delete.

* Neither instruction-file rewrite invents a permission mode any more. The mode is read to carry an existing file's permissions onto its replacement, so a `644` fallback on an unreadable mode would quietly hand a file the user had kept private to every account on the machine. The installer now stops with an explanation, removes its temporary file, and leaves the original alone. What `stat` returns is also checked to be octal rather than trusted, which is what a `stat` failing dirtily looks like from the caller's side.

### Added

* `scripts/test-install-instructions` exercises the installer against a throwaway home under four stat flavours: this machine's, a BSD-only stat, a GNU-only stat, and no working stat at all. Each one covers install, reinstall, a symlinked `CLAUDE.md`, and uninstall, and checks that permissions, hand-written content, and single copies of both qstack blocks survive with no temporary files left behind. The home directory has a space in its name so the installer's quoting stays honest. It runs in CI, where the real GNU stat would have caught this.

## [2.3.0.0] - 2026-08-26

### Added

* Both execution loops now ask how much adversarial review to run before they change execution state or launch an agent. The recommended `final` mode runs one fresh reviewer after the whole board closes, `full` also reviews every card, and `none` relies on validation without launching reviewers. Automation can make the same choice with `--review full|final|none`.

### Changed

* Review mode is recorded in `execution.md` and stays fixed across resumes. Existing execution records without the field keep the former `full` behavior. Invalid, duplicated, conflicting, or weaker-than-required modes stop during read-only preflight without touching the board.

* Cards in `final` and `none` modes now move directly from `in-progress` to `done` after path ownership and validation checks. The Review lane remains visible but stays empty when per-card review is omitted. No-board runs offer one whole-plan review instead of presenting `full` and `final` as different costs.

* Plan adherence review and project reflection now interpret `full`, `final`, `none`, and legacy executions separately, including their required fingerprints, skip records, and valid board transitions.

### Fixed

* Board breakdown guidance now treats blocked cards as still owning their files, matching the execution protocol and preventing another board from planning over unfinished work.

## [2.2.0.0] - 2026-08-26

### Added

* Both execution loops now work a plan board in waves instead of one card at a time. `depends_on` and `files` already said which cards do not need each other, but nothing ever told the loops to use that, so a board of independent cards ran in single file. The loops now claim every ready card whose files nobody else holds, give each one its own subagent, and refill the wave as cards close. `--parallel N` sets the width and `--parallel 1` restores the serial run; the default is four.

* A card's declared `files` are now checked rather than trusted. Before a card can move to `review`, the orchestrator derives the paths it actually wrote from the working tree and compares them against the card's `files`. Running cards side by side rests entirely on that ownership holding, and instructions to a subagent are not concurrency control.

### Changed

* Per-card adversarial reviews now get the diff restricted to that card's `files`, plus the reported path list, rather than the whole working tree. With several cards live at once, a reviewer handed the complete diff reports a sibling card's unfinished work as this card's defect. Plan-level reviews, and every review in a run with no board, still get the complete diff.

* A per-card review fingerprint now covers that card's `files` and only the `execution.md` entries naming that card. The old whole-file scope meant every sibling card's note invalidated every in-flight card review.

### Fixed

* A blocked card now keeps its `files` instead of releasing them. It parks with unfinished edits still in those paths, and handing them to another card gave that card a file carrying half of somebody else's work, which its own scoped review then read as its own.

* A card with an empty `files` array is no longer ready. It reserved nothing, collided with nothing, and gave its reviewer no paths to look at. The board view agrees: an empty-`files` card is flagged rather than badged Ready, and so is a backlog `8`, which the ready set has always refused.

* `files` paths are now normalised before the ownership check. The ready set compares strings, so `src/user.ts`, `./src/user.ts`, a symlink to it, and `src/User.ts` on a case-insensitive checkout read as four cards on four files when they are one. The breakdown rejects directory paths and unnormalised spellings.

## [2.1.0.0] - 2026-08-24

### Added

* `/qstack-plan-to-html` now converts a plan straight from the conversation, with no Markdown draft on disk. It extracts the plan, shows you what it captured, and renders only after you confirm. Anything discussed but never settled becomes an `open` clause instead of a decision the agent makes for you.

### Changed

* Rewrote `README.md` around what the project helps with, grouped the 23 skills into plan lifecycle, project reflection, engineering practice, and writing, and documented the Node requirement that board-event validation has always had.

## [2.0.0.2] - 2026-08-24

### Fixed

* The Skills workflow now validates CLI discovery without treating a skills.sh install as a publishing API or failing `main` when the external catalog has not indexed the repository.

## [2.0.0.1] - 2026-08-24

### Changed

* Every validated release now requests fresh QStack snapshots from skills.sh and fails CI if any published skill stays stale. Maintainers can also retry publication manually from `main`.

## [2.0.0.0] - 2026-08-24

### Breaking changes

* Execution boards now load from static plan files.
* `qstack-plan-close` no longer promotes lessons into `CLAUDE.md`. Plan-specific lessons stay in `outcome.md`, while rules that should bind every task belong in `qstack-encode-lessons-in-structure`.
* `qstack-unyap` has been replaced by `qstack-be-concise`; use `qstack-unslop` for a dedicated human-writing rewrite.
* Releases now use a four-part `MAJOR.MINOR.PATCH.MICRO` identifier. Each shipping branch claims its version before landing instead of waiting for a generated release PR.

### Added

* Added PStack-inspired engineering skills.
* Added selective skill invocation policies.
* Added the execution board to the plan lifecycle, including implementation ladders and visible dependencies.
* Added `qstack-next` and automatic skill recommendations.
* Added a queue-aware version allocator that reads open pull requests and existing sibling worktrees before claiming a version.
* Added CI gates for version advancement, changelog alignment, collision detection, and version-prefixed pull request titles.

### Changed

* Removed Release Please. `version.txt` and `CHANGELOG.md` are now branch-owned release artifacts written before merge.
* Removed every literal em dash from repository text.

## 1.0.0 (2026-08-07)


### Features

* add --yes to accept every optional collection unprompted ([#13](https://github.com/hani-q/qstack/issues/13)) ([24fea2d](https://github.com/hani-q/qstack/commit/24fea2d80628cb0bd11cc66508eacdbf01a3dbba))
* add plan adherence review skill ([#9](https://github.com/hani-q/qstack/issues/9)) ([ada1781](https://github.com/hani-q/qstack/commit/ada178143a7edd171ec09bddee172e1740fdd20a))
* add qstack-reflect skill ([#12](https://github.com/hani-q/qstack/issues/12)) ([edd1067](https://github.com/hani-q/qstack/commit/edd1067c8ca1e3215bdfbd80f7dd77b2033ad08a))
* enforce release-compatible pull requests ([6efd715](https://github.com/hani-q/qstack/commit/6efd715b587f5937b2c01f1be963f0812d728c4f))
* offer optional skill collections during install ([#11](https://github.com/hani-q/qstack/issues/11)) ([f30ee35](https://github.com/hani-q/qstack/commit/f30ee35c7a4c3af6e4c28504f53de28c8a4879ab))
* publish qstack on skills.sh ([#6](https://github.com/hani-q/qstack/issues/6)) ([5ff10d5](https://github.com/hani-q/qstack/commit/5ff10d568bddbe389902f1e35eaa9195c7c9a6cc))
* resolve open questions in HTML plans ([#5](https://github.com/hani-q/qstack/issues/5)) ([9ccaafc](https://github.com/hani-q/qstack/commit/9ccaafcc29f7290ed62e207469f479f16511becb))


### Bug fixes

* install human-review from its source tag so Codex gets it too ([#14](https://github.com/hani-q/qstack/issues/14)) ([79407d0](https://github.com/hani-q/qstack/commit/79407d0bee83edc90fa7e2bb36a252b52924bdc1))
* verify the human-review tag instead of pinning a commit npx cannot fetch ([#15](https://github.com/hani-q/qstack/issues/15)) ([a6b872d](https://github.com/hani-q/qstack/commit/a6b872d3c4fb0fc63329c4143edb36830ff20e4a))
