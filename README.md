# qstack

[![skills.sh](https://skills.sh/b/hani-q/qstack)](https://skills.sh/hani-q/qstack)

Agent skills for planning work, executing it against the plan, and proving the
result. QStack installs its skills into Claude Code, Codex, Antigravity, and any
harness that reads `~/.agents/skills`, from one checkout that stays the source
of truth.

## What this helps with

Coding agents are good at writing code and bad at everything around it. They
agree with a plan and then quietly build something else. They report success
from a clean compile. They rediscover, on every feature, a decision the team
already made six weeks ago and wrote down.

QStack answers those three failures with skills that leave evidence on disk:

**A plan you can review and cite.** `/qstack-plan-to-html` turns a Markdown
draft, or the chat you just had, into a numbered HTML document: a high-level
half for whoever is approving the work, a low-level half for the agent doing it.
Every clause has a `§` number, so review feedback is "§4.2 is wrong" rather than
"the second bit about caching". The document freezes when execution starts.

**Execution that cannot silently drift.** Both loops work the plan card by card,
keep a running `execution.md`, and ask how much independent adversarial review
to run before they change anything. Pick `/qstack-loop-no-nonsense` when the
plan is the contract, or `/qstack-loop-trequartista` when the agent may adapt as
long as it says so in writing. While a loop runs, every card it names carries
its id, its title, and a link that opens that card on the board, and every
question it asks you comes with a plain-language rephrasing, a version a
ten-year-old could follow, and options with one of them recommended.
`/qstack-plan-adherence-review` then scores the outcome from 0 to 5 against the
plan, the execution record, and the actual diff.
`/qstack-review` answers the other question, whether the code is right, against
a correctness baseline plus whatever `CODE_REVIEW_RULES.md` the repository
keeps. It runs on a pull request or a branch with no plan behind it, and its
score is arithmetic over the findings rather than a number a reviewer picks.

**Memory that survives the session.** `/qstack-plan-close` writes what the work
actually cost into `outcome.md`, and `/qstack-plan-prior-art` reads that folder
before the next plan in the same area is drafted. None of it goes into
`AGENTS.md`. An always-loaded instruction file that grows with every shipped
plan stops being read; a rule strong enough to bind everywhere belongs in a
check, which is what `/qstack-encode-lessons-in-structure` builds.

Alongside the lifecycle there are ten engineering-practice skills, adapted from
Lauren Tan's PStack, that fire on their own when the conversation calls for
them: diagnose before patching, prove the real artifact runs, separate
ownership before reaching for a lock. An eleventh, `/qstack-libero`, runs only
when you ask: it interrogates finished work against the goal and removes what
the goal did not require.

The skills are also deliberately conservative about authority. A diagnosis skill
diagnoses; it does not fix, commit, push, or deploy. Read-only skills say so in
their own text.

## The plan lifecycle

```
plan.md, or just the chat    a written draft, or the shape you talked through
        ↓
/qstack-plan-to-html          prior art, render, ask the open questions, prototype the screens, cut the board
        ↓                     (plan.html is authoritative from here; no Markdown is maintained)
/qstack-loop-no-nonsense      choose review depth, work the cards,
/qstack-loop-trequartista     keep execution.md current
        ↓
/qstack-plan-adherence-review score the result against the plan, 0 to 5
        ↓
/qstack-plan-close            write outcome.md, stand the board down
        ↓
                              the next plan's prior-art pass reads all of it
```

**You do not need a draft file.** If you would rather talk the work through with
the agent than write Markdown first, do that and run `/qstack-plan-to-html`
straight after. It extracts the plan from the conversation, shows you what it
captured, and renders only once you confirm. Anything you discussed but never
settled lands as an `open` clause rather than a decision the agent made for you.
A Markdown draft still works, and `/qstack-plan-prior-art` still runs standalone
before either.

The conversion is one command. `/qstack-plan-to-html` reads the prior art,
renders the document, runs `/qstack-ask-plan-open-questions` against the
authoritative HTML so material decisions are settled and recorded before anyone
starts, then breaks the frozen plan into board cards with points and
dependencies. It never re-renders a plan that already exists, and it adds a
board to an HTML plan that lacks one. When the repository has an older copy of
the shared presentation, it runs the asset update workflow first. The same
workflow is available directly as `/qstack-update-plan-assets`. Existing plan
content and board events stay untouched.

Boards are a static `board-events.js` beside the plan, so `plan.html#board`
works from disk with no server. `/qstack-serve-plans` adds a stable localhost
URL when you want one.

Either loop then works that board in waves rather than one card at a time. The
`depends_on` and `files` on each card say which cards do not need each other, so
the loop claims every ready card whose files nobody else holds, gives each one
its own subagent, and isolates each card's writes and validation. Four
cards at once by default. Use `--parallel N` to change it, or `--parallel 1` for
the old serial run.

Before a new board execution starts, the loop asks for `final` review, `full`
review, or `none`. `final`, the recommended choice, runs the whole-plan review
once every implementation card has closed. `full` also reviews every card
against its own diff. `none` relies on validation and launches no reviewer.
Without a board, the question combines `final` and `full` into one
whole-plan-review choice because their cost is identical. Plan or repository
review requirements remove any weaker choices. For automation,
`--review full|final|none` supplies the mode without a prompt and is rejected
when it violates those requirements.

Every board now ends with a Review epic holding one gate card: the whole-plan
review, made visible so `/qstack-plan-close` can see whether it happened. It
launches two fresh agents, one scoring plan adherence and one reviewing the
code, against one shared fingerprint, and closes only when both pass or a human
records an override naming what was accepted unfixed. Blocking findings become
remediation cards beside it. The Review column therefore holds that card in
`final` as well as `full`, and is empty only under `none`.

## Skills

Automatic skills are offered by the agent when the description matches what you
are doing. Explicit skills run only when you type them.

### Plan lifecycle

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-plan-prior-art`](skills/qstack-plan-prior-art/) | Automatic | Rank earlier plans by overlap with what you are about to write, then report what was decided, deferred, learned, and superseded, plus live board cards touching the same files. Writes nothing. |
| [`qstack-plan-to-html`](skills/qstack-plan-to-html/) | Explicit | Render a plan as a numbered HLD/LLD document, resolve its open questions, and break it into the cards of its execution board. Takes a Markdown draft or the working agreement reached in the conversation. |
| [`qstack-update-plan-assets`](skills/qstack-update-plan-assets/) | Automatic | Refresh shared plan scripts, styles, and documentation from a clearly newer installed QStack template without changing plan content or execution records. |
| [`qstack-ask-plan-open-questions`](skills/qstack-ask-plan-open-questions/) | Automatic | Ask the questions whose answers change what gets built, one at a time in plain language, and write each decision and its consequences straight into the plan. |
| [`qstack-ui-prototype`](skills/qstack-ui-prototype/) | Automatic | Build a clickable static HTML mock of the one or two screens a plan changes and embed it in `plan.html` through an iframe, with a link to open it in its own tab. Stamped `Reference`: the clauses are the requirement, the mock is one way they could look. Also runs standalone, keeping the mock under `prototypes/<slug>/` until a plan adopts it. Carries Anthropic's `frontend-design` brief and a checklist adapted from ui-ux-pro-max, so every harness reads the same design guidance offline. |
| [`qstack-loop-no-nonsense`](skills/qstack-loop-no-nonsense/) | Explicit | Execute the plan exactly. Stop before any deviation, keep `execution.md` current, and ask how much adversarial review to run. With `--orchestrator` and `--workers` it routes each card's subagent to a worker model, honouring the card's own `model` hint when the tier allows it. Progress is one line per board transition, and every card it names carries its title and a board link. |
| [`qstack-loop-trequartista`](skills/qstack-loop-trequartista/) | Explicit | Execute the plan with controlled creative freedom. Preserve its intent, record every adaptation, and ask the same review-depth question. Same progress voice, card references, and report template. Takes the same `--orchestrator` and `--workers` routing as no-nonsense. |
| [`qstack-plan-adherence-review`](skills/qstack-plan-adherence-review/) | Automatic | Build a requirement-to-evidence matrix from the plan, the execution record, and the real diff, then assign a guarded 0 to 5 adherence score. Report-only. |
| [`qstack-plan-close`](skills/qstack-plan-close/) | Explicit | Fold the board, check nothing is still claimed or in flight, and write `outcome.md`: the delta between the plan and what actually happened. |
| [`qstack-serve-plans`](skills/qstack-serve-plans/) | Explicit | Serve this repository's plan collection over HTTP, asking for the bind address and port instead of guessing your network exposure. |

### Code review

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-review`](skills/qstack-review/) | Explicit | Review a pull request, a branch against its base, or the working tree against a correctness baseline plus the repository's own `CODE_REVIEW_RULES.md`. Every finding carries a `path:line`, the consequence, and the smallest fix; the score is arithmetic over the severity counts, not chosen. Report-only. |
| [`qstack-security-review`](skills/qstack-security-review/) | Explicit | Review a change, a directory, or the repository for exploitable security defects. Carries its own diff review adapted from Anthropic's `claude-code-security-review` action, with that action's exclusion rules so low-signal classes never reach the report, and asks each run which installed security collections to add: Cloudflare's whole-codebase audit, or any of the Trail of Bits skills. One merged report, one computed score. Report-only. |
| [`qstack-pr`](skills/qstack-pr/) | Explicit | Get a finished branch ready for a human reviewer. Checks it is shippable against the repository's own landing rules, then writes the handoff a reviewer reads before the diff: reading order, a change map in pseudocode, a diagram only where flow changed, test evidence from git history and a real run, and plan clause links when there was a plan. Shows the title and body, then asks before opening the pull request. Never pushes or merges. |
| [`qstack-babysit-pr`](skills/qstack-babysit-pr/) | Automatic | Watch an existing PR through review and CI. Verify new bot findings, fix real issues within the original goal, and report when the latest head is green or blocked. Adapted from Theo Browne's "Babysit PR" skill. |
| [`qstack-t3-see-it-out`](skills/qstack-t3-see-it-out/) | Explicit | Take finished work in a T3 Code thread to merged. Runs `simplify`, opens the pull requests through `/qstack-pr`, then has another model, `gpt-6.2-astra` by default, review each one under the `/qstack-review` contract round after round while the thread fixes what it confirms. Merges each pull request when a round scores 5/5 at its current head and its required checks are green, in dependency order across stacks and submodules. Asks after five rounds; `--no-merge` stops at 5/5. |

### Project reflection

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-reflect`](skills/qstack-reflect/) | Automatic | Report how the project is actually being worked, across every worktree Git tracks: branch topology, momentum, rework, instruction churn, plan-record completeness. Every finding is a count you can reproduce; a category without evidence is refused, not padded. Takes plan directories, as in `/qstack-reflect docs/rfcs`. |
| [`qstack`](skills/qstack/) | Explicit | List every installed QStack skill and optional collection, read from disk on each run, then recommend what to run next. |
| [`qstack-next`](skills/qstack-next/) | Automatic | Say what was just done, what that leaves undone, and the one skill that closes the gap. Three or four lines. Names the skill; never runs it. |

### Engineering practice

The first ten are adapted from PStack. None of these need a plan folder; they
work in any repo.

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-fix-root-causes`](skills/qstack-fix-root-causes/) | Automatic | Reproduce the failure and follow the causal chain until direct evidence supports the root cause. Rejects nil guards that only silence a crash. Also traces a constraint presented as fixed, such as "too expensive" or "we always do it this way", down to what physics, a contract, or habit actually fixes. Diagnosis does not authorize the fix. |
| [`qstack-prove-it-works`](skills/qstack-prove-it-works/) | Automatic | Run the real artifact from input through every boundary to output. A clean compile, a fresh timestamp, and an agent's summary are not proof. |
| [`qstack-blast-radius`](skills/qstack-blast-radius/) | Automatic | Name the one fact the change is safe because of, then prove it with real code or mark it unproven. Follows effects past direct callers into pinned dependency source, wire formats, persisted data, and generated artifacts. |
| [`qstack-how`](skills/qstack-how/) | Automatic | Explain a subsystem from its real runtime flow, ownership, and boundaries. Critiques architecture only when you ask for it. Read-only. |
| [`qstack-model-the-domain`](skills/qstack-model-the-domain/) | Automatic | Replace synchronized booleans, repeated validation, and ever-growing branches with the smallest structure that makes the invalid state unrepresentable. |
| [`qstack-separate-before-serializing-shared-state`](skills/qstack-separate-before-serializing-shared-state/) | Automatic | Remove the shared write target before adding a lock. Serialize only when one canonical writer is a genuine domain invariant. |
| [`qstack-make-operations-idempotent`](skills/qstack-make-operations-idempotent/) | Automatic | Model a crash after every mutation point and the rerun from each partial state, so retries and restarts converge instead of merely not erroring. |
| [`qstack-encode-lessons-in-structure`](skills/qstack-encode-lessons-in-structure/) | Automatic | Turn a recurring correction into the strongest practical guardrail: an unrepresentable state, a CI check, one canonical helper. Prose is the last resort, not the first. |
| [`qstack-foundational-thinking`](skills/qstack-foundational-thinking/) | Explicit | Settle data shape, access paths, ownership, concurrency, and shared setup before feature logic, without deciding more than current requirements justify. |
| [`qstack-build-the-lever`](skills/qstack-build-the-lever/) | Explicit | For work that is more than a couple of obvious edits, build the smallest rerunnable tool that performs or proves it. A tool, not a framework. |
| [`qstack-libero`](skills/qstack-libero/) | Explicit | After a task is built, restate the goal, name the assumption behind each part, and remove what the goal did not require: delete, then simplify, then optimize, then automate. Never cuts validation, data-loss guards, security, or a documented invariant. |
| [`qstack-delete-comment`](skills/qstack-delete-comment/) | Explicit | Audit a repository's comments and remove them without losing knowledge. Classifies each one as a tautology, stale, an excuse, or a decision record: deletes the first two, files an issue for each excuse's defect, and moves each decision into an ADR under `docs/adr/`. Proves only comments changed by comparing every modified file's non-comment token stream, builds and tests, then tightens the repository's comment-ban ratchet. Uses the repository's own lint where it has one. |
| [`qstack-choose-model`](skills/qstack-choose-model/) | Auto | Pick the model and reasoning effort for one piece of work. Discovers the reachable catalogue from the CLI's own proxy settings, scores it with the Artificial Analysis Data API when a key is present, tiers it strong / standard / cheap minus the orchestrator, classifies the task from its metadata, probes the pick, and returns one tuple with the reason. Called by breakdown, both loops and slalom. |
| [`qstack-slalom`](skills/qstack-slalom/) | Explicit | Run a small task you talked through but did not plan. Takes the orchestrator model and the worker models, as in `/qstack-slalom fable-5.1 opus-5`, splits the task into units with disjoint files, runs the units as a dynamic workflow with every subagent pinned to a worker model, and integrates and verifies the result itself. No subagent ever runs on the orchestrator model. No plan, board, or execution record. |
| [`qstack-t3-gegenpress`](skills/qstack-t3-gegenpress/) | Explicit | Slalom with a lineup. Inside a T3 Code thread, asks role by role for the model and reasoning effort of an architect, a second opinion, an executor, an adversary, a final reviewer, and a workhorse, keeps every reviewer in a different model family from the code it reviews, and shows the lineup as an inline HTML team sheet that waits for the user to type `kick-off`. The architect states the approach, the second opinion checks it, units go to the executor and workhorse through `delegate_task` with every launch read back against the lineup, and the adversary presses the result round by round until it comes back clean. No plan, board, or execution record. |

### Writing

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-be-concise`](skills/qstack-be-concise/) | Automatic | Rewrite the previous answer as a short bulleted list in plainer language, numbered when the content is ordered. Takes a target, as in `/qstack-be-concise 4`. |
| [`qstack-unslop`](skills/qstack-unslop/) | Explicit | Strip AI writing patterns from the previous answer and restore a human voice, without losing meaning, detail, or technical accuracy. |
| [`qstack-ste`](skills/qstack-ste/) | Automatic | Rewrite the previous answer in ASD-STE100 Simplified Technical English, keeping every fact, the same reader, and roughly the same length. Takes a strictness from 1 to 100, as in `/qstack-ste 80`: light applies the seven rules that matched real confusion in transcripts, standard adds the sentence limits, full adds the approved-word dictionary. Fires on its own when the user quotes the last answer back or says they do not understand it, asks nothing new, and names no reader, level, or length. |
| [`qstack-explain-for`](skills/qstack-explain-for/) | Automatic | Rewrite the previous answer for a named reader, such as a product manager, CEO, or CMO, framed around the product they own. Takes free text, as in `/qstack-explain-for cmo of a fitness app`. Controls the lens, not the length. |
| [`qstack-recap`](skills/qstack-recap/) | Automatic | Recap the whole thread, from its first message, for a user who has lost its context: where things stand, why the thread exists, what was found, what was done versus only proposed, what is suggested, and what the user must decide. Takes `brief` or `full`. Fires on its own when the user says they have lost context. |
| [`qstack-ask-as-questions`](skills/qstack-ask-as-questions/) | Explicit | Ask every open question the previous answer left for the user through the host's question tool, rephrased for a named reader (product manager by default) with an ELI10 version, lettered options, and one recommended answer. Takes a role, as in `/qstack-ask-as-questions ceo`. Reads the conversation, not the plan. |

## Install

```bash
git clone https://github.com/hani-q/qstack.git ~/work/code/qstack
cd ~/work/code/qstack && ./install
```

Restart your agent afterwards.

Or through the [skills.sh](https://skills.sh) CLI, which supports more than 70
agents:

```bash
npx skills add hani-q/qstack                              # everything
npx skills add hani-q/qstack --list                       # look first
npx skills add hani-q/qstack --skill qstack-plan-to-html  # renderer + asset updater
```

The single-skill command installs the renderer and its automatic asset updater,
not the composed prior-art and open-question passes. Install everything for the
complete planning workflow. Installing `qstack-update-plan-assets` by itself is
not useful because the source template lives in `qstack-plan-to-html`.

`./install` links every skill into each harness it finds and skips the ones that
are absent:

| Harness | Skill directory | User-wide instructions |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `~/AGENTS.md` |
| Codex | `~/.codex/skills/` | `~/.codex/AGENTS.md` (same file as `~/AGENTS.md`) |
| generic `agents` (Cline, Warp, Zed, ...) | `~/.agents/skills/` | N/A |
| Antigravity | `~/.gemini/config/skills/` | N/A |

The first three paths match the ones the skills.sh CLI uses, so the two
installers agree. For Antigravity, skills.sh writes `~/.gemini/antigravity/skills`,
which current Antigravity builds no longer read; `./install` uses
`~/.gemini/config/skills`, the global discovery folder Antigravity documents.
The installer detects Antigravity by `~/.gemini/config`, not `~/.gemini`, so a
machine with only Gemini CLI gets nothing. Antigravity documents `name` and
`description` as the `SKILL.md` frontmatter it reads. Whether it honours
`disable-model-invocation` is undocumented and untested, so QStack's
manual-only skills may be model-invocable there.

The installer maintains a `## General instructions` section and a small
`## qstack` routing section in one shared `AGENTS.md`, both wrapped in HTML
comment markers. Re-running replaces only the marked blocks and preserves
every other line. It links the file between the home directory and Codex's
global path, preserving an existing Codex file as the source when present.
It removes its old blocks from `~/.claude/CLAUDE.md`, deleting that file when
only those blocks remain. It also sets Claude's project-instruction mode to
read `AGENTS.md` alongside `CLAUDE.md`, so a project's own `CLAUDE.md` does not
hide the shared file. It preserves the rest of Claude's settings and restores
its setting on uninstall. Claude Code reads the home file for projects under
the home directory. Projects outside the home directory need their own
instructions. `./install --version` prints the release and the exact source
revision.

### Requirements

Bash and Python 3 for the installer, the plan renderer, the local plan server,
and the `/qstack` listing. Node for board-event validation, which every skill that reads
a board runs as `node --check` before trusting it. Git throughout;
`/qstack-reflect` needs a Git repository and says so rather than guessing.

`full` and `final` loop runs need a host that can launch a fresh, independent
review agent. A `none` run does not. When the selected mode requires an agent
and the host has none, the loop stops before claiming completion instead of
reviewing its own work.

### Flags

| Flag | Effect |
| --- | --- |
| *(none)* | Symlink each skill in. `git pull` then updates every harness at once. |
| `--copy` | Copy instead, for a harness that will not follow a link or a machine where this checkout is temporary. Needs a re-run after every pull. |
| `--dry-run` | Print what would happen, change nothing. |
| `--with-matt-pocock` | Install [Matt Pocock's skills](https://github.com/mattpocock/skills) without asking. |
| `--without-matt-pocock` | Skip that prompt. |
| `--with-human-review` | Install [human-review](https://github.com/petergyang/human-review) without asking. |
| `--without-human-review` | Skip that prompt. |
| `--with-security-audit` | Install [Cloudflare's security-audit skill](https://github.com/cloudflare/security-audit-skill) without asking. |
| `--without-security-audit` | Skip that prompt. |
| `--with-trail-of-bits` | Install three self-contained [Trail of Bits skills](https://github.com/trailofbits/skills) without asking. |
| `--without-trail-of-bits` | Skip that prompt. |
| `--with-tstack` | Install [tstack](https://github.com/t3dotgg/tstack) without asking. |
| `--without-tstack` | Skip that prompt. |
| `--yes`, `-y` | Accept every optional collection without prompting. A later `--without-...` still wins, so `--yes --without-human-review` takes only the rest. |
| `--uninstall` | Remove the linked skills and both qstack-managed instruction sections. |
| `--version` | Print the release version and exact Git revision. |

Link installs must run from the repository's primary Git worktree, because
user-global symlinks into a disposable worktree break when it is removed. The
installer refuses and prints the right path. `--copy` works from anywhere.

Re-running is safe, and the installer never deletes an entry it did not create:
a `qstack-<name>` directory it did not install is reported and left alone.
Symlink installs carry a hidden marker recording the exact target, so uninstall
can still identify them if this checkout later moves or disappears.

### Optional collections

An interactive install offers each one separately and defaults to yes, so a bare
Enter takes the recommended set. All of them need `npx`.

| Collection | What it adds |
| --- | --- |
| [Matt Pocock's skills](https://github.com/mattpocock/skills) | A broad general-purpose skill library, installed through the `skills` CLI. |
| [human-review](https://github.com/petergyang/human-review) | Opens an HTML file, a Markdown file, or a localhost page in the browser so you can edit the text and comment on specific parts, then sends the batch back to the agent. It closes the loop `/qstack-plan-to-html` opens: a rendered plan becomes something you redline directly instead of describing in chat. Needs Node 20+. |
| [Cloudflare security-audit](https://github.com/cloudflare/security-audit-skill) | A multi-phase audit of a whole codebase or subsystem: reconnaissance, parallel hunters by attack class, independent verifiers that try to disprove each candidate, and a coverage ledger recording what was never examined. `/qstack-security-review` offers it when the scope is a directory or the repository. Pinned to a reviewed commit. MIT. |
| [Trail of Bits skills](https://github.com/trailofbits/skills) | Three of that repository's security skills: `entry-point-analyzer`, `supply-chain-risk-auditor`, and `sarif-parsing`. They are the ones that review application code and run from their own directory alone; the others there are Claude Code plugins whose skill text dispatches to agents and workflows the skills CLI does not install. `/qstack-security-review` offers each one by name. Pinned to a reviewed commit. CC BY-SA 4.0, which is why they are installed rather than adapted. |
| [tstack](https://github.com/t3dotgg/tstack) | Theo Browne's ten pull request workflow skills: `full-send`, `full-stop`, `council`, `sol-loop`, `file-pr`, `takeover`, `babysit-pr`, `modernize`, `catch-up`, and `leaving-pr-comments`. They call one another, so all ten are installed together. Some use T3 Code's `delegate_task` when it is available. Skills only: it writes no `AGENTS.md` or `CLAUDE.md`. Its `babysit-pr` sits beside `/qstack-babysit-pr` without a name clash. Pinned to a reviewed commit. MIT. |

Each is installed by running its own upstream installer, so all of them stay
owned upstream. QStack does not update or uninstall them.

Two things worth knowing about `human-review`. QStack installs it from source
tag `v0.5.0` rather than npm, because the published release only installs a
Claude Code skill while Codex and `~/.agents` support exists in the tagged
source and has never been published. npx cannot install a git dependency by
commit SHA, so QStack clones the repository, checks out the reviewed commit,
verifies `HEAD` matches, and runs the installer from there, binding what runs to
a commit rather than a movable tag. Separately, its installer writes into
`~/.claude`, `~/.codex`, and `~/.agents` whether or not those harnesses exist,
and the skill it writes tells agents to run `npx -y human-review`, which
resolves to that project's current npm release at the time of use. QStack's own
install only touches directories that are already there.

In the default ask mode a non-interactive invocation installs none of them, so
a piped or scripted install never pulls third-party code on a silent default.
Pass `--with-...` for one or `--yes` for all; that flag keeps working as
collections are added. Dry-run and uninstall never prompt. If one optional
install fails the others are still attempted, and the installer exits non-zero.

## Layout

This repo is the single source of truth. The harnesses hold links back to it, so
there is no second copy to drift.

```
qstack/                              ← this repo, anywhere on disk
├── GENERAL_INSTRUCTIONS.md          ← shared Claude/Codex behavior and writing source
├── install
├── scripts/
│   ├── qstack-version               ← allocate, write, and validate branch versions
│   ├── test-versioning              ← collision and retry regression tests
│   ├── test-card-ref                ← card-ref title, link, and exit-code tests
│   ├── test-board-deeplink          ← board deeplink open, unfilter, and scroll tests
│   ├── validate-board-fold          ← board event stream folding rules
│   ├── validate-skill-invocation    ← Claude/Codex policy parity + portable validation
│   └── validate-template-sync       ← keeps the two template copies byte-identical
└── skills/                          ← the layout skills.sh discovers
    ├── qstack/SKILL.md
    ├── qstack-next/SKILL.md
    ├── ...                          ← one directory per skill
    ├── qstack-how/
    │   ├── SKILL.md
    │   └── references/              ← exploration, explanation, critique
    └── qstack-plan-to-html/
        ├── SKILL.md
        ├── references/board-breakdown.md   ← epics, cards, points, dependencies
        ├── references/update-plan-assets.md ← safe shared-template refresh
        ├── scripts/update-plan-assets      ← deterministic atomic copier
        └── template/v1/             ← "cyanotype & redline" plan template
            ├── board.js  plan.css  plan.js  pretext.js
            ├── plan-template.html
            └── fonts/               ← self-hosted woff2, offline-safe

~/.claude/skills/qstack-<name>         ┐
~/.codex/skills/qstack-<name>          │
~/.agents/skills/qstack-<name>         ├─ symlinks → qstack/skills/qstack-<name>
~/.gemini/config/skills/qstack-<name>  ┘
```

A skill's directory name is its name: it matches the `name:` in its frontmatter,
which is what the agent invokes. Nothing derives or appends a prefix, so there is
one place to rename a skill.

The `qstack-` prefix is deliberate. The ecosystem convention is to namespace by
`owner/repo` and leave names bare, the way Anthropic ships `frontend-design`
rather than `anthropic-frontend-design`. But these directories are shared with
vendored stacks like [gstack](https://github.com/garrytan/gstack) and
[greptile](https://github.com/greptileai/skills), and the prefix is what stops a
`gstack-upgrade` from clobbering them. A worthwhile deviation.

`template/v1` is vendored rather than authored here; its component reference and
house rules live in
[`skills/qstack-plan-to-html/template/v1/README.md`](skills/qstack-plan-to-html/template/v1/README.md).
The skill copies it into the target repo instead of linking, so a rendered plan
keeps working on a machine that has never heard of qstack.

Local changes to the vendored template, tracked so the drift stays visible:

| Change | Files |
| --- | --- |
| `.eli` asides: plain-English explanation behind an ⓘ, revealed on hover, focus, and tap; prints inline as a footnote | `plan.css` §8, `plan.js`, `plan-template.html`, `README.md` |

Upstream is `<repo>/plans/template/v1` in the workspace this was taken from and
does not have these. Port them across before treating either copy as canonical.

## What QStack writes into your project

The renderer creates this structure inside each target repository:

```text
qstack/
├── .serve                     ← bind address, port, and pid while serve.sh runs; git-ignored
├── compound_engineering/plans/
│   ├── .template/v1/
│   └── <feature>/
│       ├── plan.html          ← authoritative, frozen once execution starts
│       ├── prototype/         ← static mock embedded in plan.html, when the plan has a UI
│       ├── board-events.js    ← append-only card events, written during execution
│       ├── execution.md       ← decisions, deviations, progress
│       └── outcome.md         ← written by /qstack-plan-close
├── compound_engineering/prototypes/
│   └── <screen>/              ← a standalone mock and its README, until a plan adopts it
└── scripts/
    ├── serve.sh
    ├── card-ref               ← prints `T-401 "title" <link>` for one or more cards
    └── migrate-board-log
```

No Markdown is maintained after conversion, and none is written when the plan
came from a conversation. Nothing in the cycle
writes to `AGENTS.md`: what a plan taught stays in its folder, where
`/qstack-plan-prior-art` reads it before the next plan in the same area.

Serve the collection with `./qstack/scripts/serve.sh [port] [bind-address]` or
`/qstack-serve-plans [address] [port]`. The skill asks for anything missing
before starting. Use `127.0.0.1` for local-only access, or choose `0.0.0.0`
explicitly to listen on every interface.

## Adding a skill

```bash
mkdir -p skills/qstack-<name>
$EDITOR skills/qstack-<name>/SKILL.md    # frontmatter: name: qstack-<name>
./install                                # picks it up automatically
```

Any directory under `skills/` holding a `SKILL.md` is a skill; the installer
finds it with no list to maintain. Keep the directory name and the frontmatter
`name:` identical. skills.sh requires `name` and `description`, lowercase with
hyphens.

Every skill also carries an `agents/openai.yaml`, and Claude and Codex use the
same invocation mode. `SKILL.md` owns that choice: omit
`disable-model-invocation` for automatic selection, or set it to `true` for a
manual-only skill. Mirror it with `policy.allow_implicit_invocation: true` or
`false` in `agents/openai.yaml`. CI runs `scripts/validate-skill-invocation` in
the same Python environment as its pinned Agent Skills reference validator: the
script checks parity, validates each `agents/openai.yaml`, and sends a temporary
portable projection through `skills-ref`.

## Releases

`version.txt` is the release source of truth, using `MAJOR.MINOR.PATCH.MICRO` as
a monotonically increasing identifier. Every branch that ships claims a version
and adds its own topmost changelog entry before landing on `main`.

```bash
scripts/qstack-version prepare --bump patch --pretty
```

Use `micro` for docs and tiny internal changes, `patch` for fixes and small
additions, `minor` for substantial new capability, and `major` for breaking
public changes. The command reads open pull requests and existing sibling Git
worktrees, then writes the next free version atomically. It is safe to rerun: an
unclaimed branch version is reused, while a real collision moves to the next free
slot.

Add a `CHANGELOG.md` entry headed `## [MAJOR.MINOR.PATCH.MICRO] - YYYY-MM-DD`
for that branch's user-visible change. Pull request titles keep Conventional
Commit syntax and are automatically prefixed with the version. CI requires the
version to advance past `main`, match the first changelog entry, and stay
unclaimed by every other open pull request. Protect `main` with the
`Version gate` check required and "Require branches to be up to date before
merging" enabled, so a lower claim rechecks after a higher version lands.

The Skills workflow verifies that the official skills.sh CLI discovers all
current skills. skills.sh owns its catalog index and cached snapshots and its
CLI offers no publish or re-index command, so GitHub releases remain the release
history while skills.sh shows whichever snapshot its service has indexed.

## Credits

The ten engineering-practice skills and the writing guidance in
[`GENERAL_INSTRUCTIONS.md`](GENERAL_INSTRUCTIONS.md) adapt Lauren Tan's PStack
at a pinned commit. The implementation ladder both execution loops apply per
card, the design-sheet rule in `plan-to-html`, and the reviewer's
unrequested-code check adapt Dietrich Gebert's Ponytail, also pinned. Source
maps and the complete MIT licenses are in
[Third-party notices](THIRD_PARTY_NOTICES.md).

QStack is MIT licensed. See [LICENSE](LICENSE).
