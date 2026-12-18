# qstack

[![skills.sh](https://skills.sh/b/hani-q/qstack)](https://skills.sh/hani-q/qstack)

Agent skills for proving that work is right and for reshaping an answer you
could not use. QStack installs its skills into Claude Code, Codex, Antigravity,
and any harness that reads `~/.agents/skills`, from one checkout that stays the
source of truth.

## What this helps with

Current coding models plan, build, and review well without a script to follow.
Two things still go wrong. An agent reports success from a clean compile or a
plausible argument, and an answer arrives in a shape the reader cannot use.

QStack keeps the skills that address those two:

**Proof before the claim.** `/qstack-prove-it-works` runs the real artifact
from input to output and marks anything it could not reach as unproven.
`/qstack-blast-radius` names the one fact a change is safe because of and
pushes it as far as a test that fails when the fact is false.
`/qstack-fix-root-causes` holds a diagnosis to evidence and traces a
constraint presented as fixed down to what actually fixes it.

**Answers in the shape you need.** Six skills rewrite the previous answer:
shorter, without AI writing patterns, in Simplified Technical English, for a
named reader, as a recap of the whole thread, or as questions you can answer
by letter.

The skills are deliberately conservative about authority. A diagnosis skill
diagnoses; it does not fix, commit, push, or deploy. Read-only skills say so in
their own text.

## Skills

Automatic skills are offered by the agent when the description matches what you
are doing. Explicit skills run only when you type them.

### Verification and diagnosis

Adapted from PStack. They work in any repo.

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-fix-root-causes`](skills/qstack-fix-root-causes/) | Automatic | Follow the causal chain until direct evidence supports the root cause. Rejects nil guards that only silence a crash. Also traces a constraint presented as fixed, such as "too expensive" or "we always do it this way", down to what physics, a contract, or habit actually fixes. Diagnosis does not authorize the fix. |
| [`qstack-prove-it-works`](skills/qstack-prove-it-works/) | Automatic | Run the real artifact from input through every boundary to output. A clean compile, a fresh timestamp, and an agent's summary are not proof. |
| [`qstack-blast-radius`](skills/qstack-blast-radius/) | Automatic | Name the one fact the change is safe because of, then prove it with real code or mark it unproven. Follows effects past direct callers into pinned dependency source, wire formats, persisted data, and generated artifacts. |

### Writing

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack-be-concise`](skills/qstack-be-concise/) | Automatic | Rewrite the previous answer as a short bulleted list in plainer language, numbered when the content is ordered. Takes a target, as in `/qstack-be-concise 4`. |
| [`qstack-unslop`](skills/qstack-unslop/) | Explicit | Strip AI writing patterns from the previous answer and restore a human voice, without losing meaning, detail, or technical accuracy. |
| [`qstack-ste`](skills/qstack-ste/) | Automatic | Rewrite the previous answer in ASD-STE100 Simplified Technical English, keeping every fact, the same reader, and roughly the same length. Takes a strictness from 1 to 100, as in `/qstack-ste 80`: light applies the seven rules that matched real confusion in transcripts, standard adds the sentence limits, full adds the approved-word dictionary. Fires on its own when the user quotes the last answer back or says they do not understand it, asks nothing new, and names no reader, level, or length. |
| [`qstack-explain-for`](skills/qstack-explain-for/) | Automatic | Rewrite the previous answer for a named reader, such as a product manager, CEO, or CMO, framed around the product they own. Takes free text, as in `/qstack-explain-for cmo of a fitness app`. Controls the lens, not the length. |
| [`qstack-recap`](skills/qstack-recap/) | Automatic | Recap the whole thread, from its first message, for a user who has lost its context: where things stand, why the thread exists, what was found, what was done versus only proposed, what is suggested, and what the user must decide. Takes `brief` or `full`. Fires on its own when the user says they have lost context. |
| [`qstack-ask-as-questions`](skills/qstack-ask-as-questions/) | Explicit | Ask every open question the previous answer left for the user through the host's question tool, rephrased for a named reader (product manager by default) with an ELI10 version, lettered options, and one recommended answer. Takes a role, as in `/qstack-ask-as-questions ceo`. |

### Finding a skill

| Skill | Invocation | Purpose |
| --- | --- | --- |
| [`qstack`](skills/qstack/) | Explicit | List every installed QStack skill and optional collection, read from disk on each run. |

## Install

```bash
git clone https://github.com/hani-q/qstack.git ~/work/code/qstack
cd ~/work/code/qstack && ./install
```

Restart your agent afterwards.

Or through the [skills.sh](https://skills.sh) CLI, which supports more than 70
agents:

```bash
npx skills add hani-q/qstack                        # everything
npx skills add hani-q/qstack --list                 # look first
npx skills add hani-q/qstack --skill qstack-unslop  # one skill
```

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

Bash and Python 3 for the installer and the `/qstack` listing. Git for the
installer's worktree check.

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
| [human-review](https://github.com/petergyang/human-review) | Opens an HTML file, a Markdown file, or a localhost page in the browser so you can edit the text and comment on specific parts, then sends the batch back to the agent. Needs Node 20+. |
| [Cloudflare security-audit](https://github.com/cloudflare/security-audit-skill) | A multi-phase audit of a whole codebase or subsystem: reconnaissance, parallel hunters by attack class, independent verifiers that try to disprove each candidate, and a coverage ledger recording what was never examined. Pinned to a reviewed commit. MIT. |
| [Trail of Bits skills](https://github.com/trailofbits/skills) | Three of that repository's security skills: `entry-point-analyzer`, `supply-chain-risk-auditor`, and `sarif-parsing`. They are the ones that review application code and run from their own directory alone; the others there are Claude Code plugins whose skill text dispatches to agents and workflows the skills CLI does not install. Pinned to a reviewed commit. CC BY-SA 4.0, which is why they are installed rather than adapted. |
| [tstack](https://github.com/t3dotgg/tstack) | Theo Browne's ten pull request workflow skills: `full-send`, `full-stop`, `council`, `sol-loop`, `file-pr`, `takeover`, `babysit-pr`, `modernize`, `catch-up`, and `leaving-pr-comments`. They call one another, so all ten are installed together. Some use T3 Code's `delegate_task` when it is available. Skills only: it writes no `AGENTS.md` or `CLAUDE.md`. Pinned to a reviewed commit. MIT. |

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
│   ├── test-install-instructions    ← instruction files survive reinstallation
│   ├── test-install-prompt          ← optional collection prompts honour a refusal
│   └── validate-skill-invocation    ← Claude/Codex policy parity + portable validation
└── skills/                          ← the layout skills.sh discovers
    ├── qstack/
    │   ├── SKILL.md
    │   └── scripts/installed-skills ← lists what is installed, by collection
    ├── ...                          ← one directory per skill
    └── qstack-ste/
        ├── SKILL.md
        └── references/rules.md      ← the full rule list for each strictness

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

The verification and diagnosis skills, `/qstack-unslop`, and the writing
guidance in [`GENERAL_INSTRUCTIONS.md`](GENERAL_INSTRUCTIONS.md) adapt Lauren
Tan's PStack at a pinned commit. The source map and the complete MIT license
are in [Third-party notices](THIRD_PARTY_NOTICES.md).

QStack is MIT licensed. See [LICENSE](LICENSE).
