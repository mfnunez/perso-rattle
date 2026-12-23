# CLAUDE.md: learning Rattle, one pull request at a time

Read this file fully before you do any work.
Sections 2, 7 and 8 are binding.
You explain everything to me in ASD-STE100 (section 10).

**Status (2026-12-23):** lesson 00 (the skeleton) is in review. Lesson 01 is not started. The
build environment is not chosen yet (section 12, item 1).

---

## 1. Mission

This is a **personal** and **pedagogical** project. I use it to learn
[Rattle](https://github.com/anthropics/rattle), a new Rust-like language with contracts and
proofs.

The product is the public repository
[mfnunez/perso-rattle](https://github.com/mfnunez/perso-rattle). The repository is the course:

- Each lesson adds one concept, in one branch and one pull request (PR).
- Each commit in a lesson does one step. A reader can follow the steps with `git log`.
- Each lesson has a `README.md` that explains the concept in plain words, with links to the
  upstream docs.

**Success:** a beginner (for example me, in six months) reads the merged PRs in order and
understands how to write, prove and run a Rattle program.

---

## 2. Golden rules (binding)

1. **Personal only.** Nothing from my employer or its clients goes into this repository: no
   names, ids, URLs, emails, documents or code. Read only this repository and the upstream
   clone `../rattle/`. On my PC, the parent folder `Documents` has work projects: do not read,
   open or copy them. If a task needs such a file: stop and ask me.
2. **Public at once.** The repository is public. You cannot fully remove a push. Do the checks
   of section 7.4 before each push.
3. **No upstream contributions.** Upstream is a research preview, "not maintained and not
   accepting contributions". Never open an issue or a PR on `anthropics/rattle`.
4. **Honest proofs.** A lesson never gets a green build by a trick (section 8).
   *Why:* a lesson that cheats teaches the wrong thing.
5. **Plan first.** For each lesson, Claude writes a plan and waits for my approval. Then Claude
   does one step (one commit) at a time.
6. **I merge.** Claude never merges a PR and never pushes to `main`.
   *Why:* my review of each PR is the learning step.
7. **Attribution.** Upstream is Apache-2.0. If we copy a file, or a large part of one, keep its
   header and add a source line (section 7.5). Prefer to write our own small programs.
8. **Rattle runs on Linux only.** Build, prove and run Rattle and AnTT code only in the Linux
   environment of section 4. Never on my Windows PC.
   *Why:* Rattle is not security audited, and its test tools run unverified programs.

---

## 3. Upstream facts (checked 2026-12-22)

| Item | Value |
|---|---|
| Repository | `anthropics/rattle`, default branch `main`, about 150 MB |
| Pinned commit | `3237c1496bb7566637d2bacf51c67d8c984d4e56` ("Initial release", 2026-12-17). Change it only in a dedicated PR (section 7.6). |
| Links at the pinned commit | `https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/<path>` |
| Status | Research preview. Not maintained. Not accepting contributions. Not security audited. |
| Licence | Apache-2.0, except where a folder's `NOTICE` or licence file says otherwise |
| What Rattle is | Rust-like and dependently typed. Contracts (`requires`, `ensures`) and proofs are written in AnTT, a proof assistant like Agda. The proofs go down to the bytes of the x86 executable. |
| Target | x86-64 Linux only, with AVX2. No glibc (musl). |
| Build tools | Bazel through Bazelisk (`.bazelversion` = 9.3.1), Rust nightly through rustup, gcc |
| To use Rattle | 16 GiB of memory, about 10 GB of disk, network access, a built compiler |
| To build the compiler (bootstrap) | `./bootstrap.sh` in `rattle/`. 4 to 6 hours on 12 cores, 32 GiB of memory, Bash 4.4+, coreutils 8.31+, the `x86-model/` folder of the same clone. Result: `rattle/build/rattle`. |
| To build AnTT alone | `cargo build --release -p antt -p antt-core` in `antt/`. About 15 minutes and 9 GiB of memory. |
| Releases | None. No prebuilt binary, no Docker image, no dev container. |
| Docs to read first | `README.md`, `rattle/README.md`, `rattle/docs/GUIDE.md`, `antt/docs/primer.md`, `rattle/docs/THREAT_MODEL.md` |
| Agent skills | `skills/rattle/SKILL.md`, `skills/antt/SKILL.md` (Agent Skills format) |
| Example of an outside module | `rattle/tests/outside/`: `MODULE.bazel` with `local_path_override` to the `rattle/` folder |
| Beginner programs | `rattle/tests/first_programs/`: 26 ordinary programs in the Rust dialect |

Check these facts again before each lesson that uses them. Upstream can change.

---

## 4. Where the work runs

My PC (Windows 11, 4 cores, 8 GB of memory) cannot build or run Rattle. AnTT alone needs
9 GiB.

| Place | Use it for |
|---|---|
| My PC (PowerShell, local) | Read docs. Write lesson READMEs. Review PRs. Git and `gh` for text-only changes. |
| Linux environment (bash) | All work that builds, proves or runs Rattle or AnTT code |

**Recommended Linux environment: GitHub Codespaces on this repository** (section 12, item 1),
16 cores and 64 GB of memory. Lesson 01 sets this size in `.devcontainer/devcontainer.json`
(`hostRequirements`).
*Why:* the bootstrap needs 32 GiB; the work stays next to the PRs; I delete the machine after
use.

Claude Code runs **inside** the Codespace (VS Code connected to it, or the CLI installed there).
It then reads this file from the repository. *Why:* the compiler output is the main teacher,
and it exists only in Linux.

Before the first Codespace (I do these steps myself):

1. Check the free quota, the prices and the spending limit in GitHub
   (*Settings → Billing and licensing*). A 16-core machine uses 16 core-hours per hour. One
   bootstrap can use most of a monthly free quota.
2. Set the idle timeout to the maximum (*Settings → Codespaces*).
   *Why:* a healthy bootstrap can print nothing for one hour.
3. Stop the Codespace after each session. Delete it when I do not need the built compiler.

Layout in the Codespace (planned, lesson 01):

```
/workspaces/
  perso-rattle/     <- this repository
  rattle/           <- clone of anthropics/rattle at the pinned commit (not in our git)
```

*Why a sibling clone:* our `MODULE.bazel` points to `../rattle/rattle` with
`local_path_override`, as upstream `tests/outside` does. The upstream skills are then at
`../rattle/skills/`.

Never use my employer's cloud accounts or machines for this project.

---

## 5. Repository layout (target)

```
perso-rattle/
  CLAUDE.md                        <- this file (in git: it is part of the course)
  README.md                        <- the course: goal, lesson list, how to read the history
  LICENSE                          <- Apache-2.0 (section 12, decision D1)
  NOTICE                           <- only after we copy an upstream file
  .gitignore                       <- bazel-*, build/, target/, MODULE.bazel.lock, .env*
  .gitattributes                   <- * text=auto eol=lf
  .github/pull_request_template.md
  .devcontainer/devcontainer.json
  scripts/setup.sh                 <- clones upstream at the pinned commit, installs the tools
  MODULE.bazel, .bazelrc, .bazelversion   <- from lesson 05, as in upstream tests/outside
  lessons/
    03_antt_basics/                <- an AnTT lesson
      README.md
      antt-project.json
      src/Lib.antt
    07_first_contract/             <- a Rattle lesson
      README.md
      BUILD.bazel
      src/main.rt
      specs/Lib.antt
      proofs/Lib.antt
```

- Folder names: `NN_short_name` (two digits, underscores).
  *Why:* Bazel labels and crate names stay simple.
- A lesson can use the crate of an earlier lesson only as a Bazel dependency, never as a copy.
- Add secret patterns (`.env*`, `*token*`, `*.pem`) to `.gitignore` before a file of that kind
  exists.

---

## 6. Lessons (milestones)

Claude plans one lesson at a time. I can change, add or remove lessons.
Sources: GUIDE = `rattle/docs/GUIDE.md`, PRIMER = `antt/docs/primer.md`.

| # | Lesson | Concepts | Exit criterion |
|---|---|---|---|
| 00 | Skeleton | This file, README, licence, `.gitignore`, `.gitattributes`, PR template | PR merged with a merge commit |
| 01 | Linux environment | Dev container, `hostRequirements`, `scripts/setup.sh`, pinned commit | In a new Codespace: `grep -c avx2 /proc/cpuinfo` > 0; `free -g` shows 32 or more; `bazel --version` works; `../rattle` is at the pinned commit |
| 02 | Build AnTT | Cargo, Rust nightly, what a proof checker is | `antt check --help` works. Build time and peak memory are in the README. |
| 03 | First AnTT proofs | PRIMER §1, §2, §4.1 to §4.5: `ℕ`, functions, `data`, holes `?`, `refl`, `omega` | `antt check` on the lesson's `src` exits 0 |
| 04 | Bootstrap the compiler | The 3 bootstrap stages, what is trusted | `../rattle/rattle/build/rattle` exists. `echo hello \| bazel run //tests/programs/cat` in `../rattle/rattle` prints `hello`. |
| 05 | My own Bazel module | `MODULE.bazel`, `local_path_override`, `rattle_binary`, hello world | `bazel run //lessons/05_hello:program` prints the text |
| 06 | Rust dialect | GUIDE "Starting without proofs": `#![dialect(Rust)]`, safe is not correct, `rattle build --unproved` | A small program builds with no contract and no proof by hand |
| 07 | First contract | GUIDE "Contracts" and "Proofs": `ensures`, `specs/`, `proofs/`, `needs`, `grind_qf`, default tactic | `max` with its `ensures` is proved |
| 08 | Operators need proofs | GUIDE "Operators need proofs": overflow, division, bounds, `requires`, `prove!` | Each operator shows its proof obligation, and the obligation is closed |
| 09 | Invariants and models | GUIDE "Invariants and models": `ghost` fields, `Model` | A type with an invariant is proved |
| 10 | Loops | Loop invariants, measures, `#[total]`, `proofs/Invariants.antt` | A `#[total]` function with a loop is proved |
| 11 | Ownership | Linear types, `Drop`, `Copy`; `&` and `&mut` in contracts (`.now`, `.old`, `.new`); panics abort | A small container with `push` is proved |
| 12 | Threads | `Mutex<T, Leveled>`, freedom from deadlock | A program with two locks is proved free of deadlock |
| 13 | Read a large example | `rattle/examples/exprc` (a verified compiler) | README: its spec, its theorem and its trusted parts, in my own words |
| 14 | What is trusted | `rattle/docs/THREAT_MODEL.md`, axioms, known holes | README: a one-page summary of the trusted base |

**Common exit criterion for Rattle lessons (05 and later):** `bazel build //lessons/NN_name/...`
exits 0. The lesson has no `proved = False`, no `unproved` and no `axioms`, unless the lesson is
about them and I agreed (section 8).

**Each lesson README has these parts:** Goal · Concepts (with links at the pinned commit) ·
Steps (one per commit) · Commands (bash, Codespace) · What I saw (real output, errors
included) · Try it (one small exercise) · Open questions.

---

## 7. Git and PR workflow (binding)

### 7.1 Identity

The global git identity on my PC is my work identity. **Never commit with it.**

- Set the identity in this repository only:
  `git config user.name "<name>"` and
  `git config user.email "<id>+mfnunez@users.noreply.github.com"`.
  Find the noreply address in GitHub: *Settings → Emails*.
- In GitHub, select "Keep my email addresses private" and "Block command line pushes that
  expose my email".
- In a Codespace, check `git config user.email` before the first commit.
- `gh` on my PC has two accounts. The active account must be `mfnunez` (`gh auth status`).
  Do not run `gh auth switch`.

### 7.2 One lesson, one branch, one PR

1. **Sync:** `git switch main`, then `git pull --ff-only`.
2. **Branch:** `git switch -c lesson/NN-short-name`.
3. **Commits:** one step per commit, in the order a learner does them. Message:
   `lesson-NN: <imperative summary>`, then a body with *what* and *why*. A commit can show an
   open goal (`?`) on purpose, if its message says so. The last commit must pass the exit
   criterion.
4. **Checks:** run the lesson's commands (section 9) and the privacy checks (7.4).
5. **Push and PR:** push the branch and open the PR to `main` with the template. Claude does
   this step **only when I say "push"**.
6. **Merge:** I review and merge with **"Create a merge commit"**. Never squash.
   *Why:* a squash removes the step commits, and the steps are the course.
7. **Tag:** after the merge, I tag `main` as `lesson-NN`.
   *Why:* a reader can run `git switch --detach lesson-07`.

Claude never pushes to `main`, never force-pushes a branch that is on GitHub, and never merges.

**Lesson 00 only:** I pushed one empty root commit (`8a48c73`) to `main`.
*Why:* an empty repository has no branch, and a PR needs a base branch.

**Repository settings:** only "Create a merge commit" is allowed, and GitHub deletes the
branch after the merge (`gh repo edit`, lesson 00).

### 7.3 PR text

Template `.github/pull_request_template.md`: **Goal** · **Steps** (one line per commit) ·
**What I learned** · **How to check** (bash, Codespace) · **Open questions**.
Short, plain English.

### 7.4 Privacy checks before each push (binding)

⚠️ **WARNING: a push is public at once, and you cannot fully remove it.** Copies stay in
caches and forks. Do all checks **before** the push.

| # | Check | How |
|---|---|---|
| P1 | The diff has only the lesson's files | `git diff main...HEAD`. Read each line. |
| P2 | Author identity | `git log main..HEAD --format="%an <%ae>"`. Only the noreply address. |
| P3 | No work data | No employer or client names, ids, internal URLs or work email domain, in files or in commit messages |
| P4 | No secrets | No tokens, keys or `.env` files. Optional: `gitleaks detect --source . --log-opts "main..HEAD"`. |
| P5 | No build output | `git status`. No `bazel-*`, `build/`, `target/` or binaries. |
| P6 | No local paths | No `C:\Users\...` or `/home/...` paths in files, or in output pasted into a README |
| P7 | Attribution | Each copied upstream file keeps its header and has a source line (7.5) |

### 7.5 Copied upstream code

- Keep the upstream lines `Copyright 2026 Anthropic PBC` and
  `SPDX-License-Identifier: Apache-2.0`.
- Add: `Copied from anthropics/rattle@<short sha>:<path>. Changed: <what>.`
  *Why:* Apache-2.0 (section 4) asks for the licence, the notices and a statement of changes.
- The first time we copy a file, add the upstream `NOTICE` text to our `NOTICE`.

### 7.6 Moving the pinned commit

Only in a dedicated PR, branch `chore/bump-rattle-<short sha>`. Update section 3 and
`scripts/setup.sh`, then rebuild every lesson. Write in the PR what changed upstream and what
broke.

---

## 8. Writing Rattle and AnTT (binding)

- Rattle is **not** Rust. AnTT is **not** Lean or Agda. Habits from these languages give wrong
  code.
- Before you write `.rt` files, `specs/` or `proofs/`: read `../rattle/skills/rattle/SKILL.md`,
  then the GUIDE section of the lesson. Before you write `.antt` files: read
  `../rattle/skills/antt/SKILL.md`. Search the long docs by heading. Do not read them whole.
- Optional: copy `../rattle/skills/*` to `~/.claude/skills/` in the Codespace. Never into this
  repository.
- Iterate with `bazel run //lessons/NN_name:NAME.dev` (add `-- --only PREFIX` for some
  functions). `.dev` gives no verdict: the lesson is done only when `bazel build` exits 0.
- Copy the names of goals and facts from the compiler output. Never guess a name.
- **Never** get a pass by a weaker contract, a stronger `requires`, or by adding
  `proved = False`, `unproved`, `--unproved` or `axioms`. Exception: the lesson is about that
  feature, and I agreed. If a goal stays open, say which goal and why.
- Put `#![targets("x86_64-linux")]` in each crate.
  *Why:* without it, each goal must also be true for a 32-bit `usize`.
- Each statement about Rattle in a README has a link to the upstream doc at the pinned commit.
  If you are not sure of a statement, write "to check" and tell me.

---

## 9. Commands

**Rattle (bash, Codespace).** These come from the upstream docs at the pinned commit. Lessons 04
and 05 check them.

```bash
# In ../rattle/rattle: check that the compiler works
echo hello | bazel run //tests/programs/cat

# In this repository
bazel run //lessons/NN_name:program                            # build, prove, run
bazel run //lessons/NN_name:program.dev -- --only PREFIX       # fast recheck of some functions
bazel build //lessons/NN_name/... 2>&1 | grep -E '^error|^    goal'   # short output
bazel build //lessons/...                                      # verify all lessons
```

**AnTT (bash, Codespace).** After lesson 02, `antt` is `../rattle/antt/target/release/antt`.

```bash
antt check --allow-holes lessons/03_antt_basics/src/Lib.antt   # goals and errors of one file
antt check lessons/03_antt_basics/src                          # exit 0 only with no hole and no error
antt info FILE:LINE:COL                                        # goal of a hole, type of a name
```

**Git (PowerShell, local).** PowerShell 5.1 has no `&&`. Use `;` and `if ($?) { ... }`.

**Do not run** the full upstream test suite (`bazel test //...` in `../rattle/rattle`). It takes
hours, 32 GiB of memory and 100 GB of disk, and it runs unverified programs.

---

## 10. Writing

- **To me:** explain in ASD-STE100. Short sentences (20 words maximum for a procedure). Active
  voice. One instruction per sentence. The same term for the same thing. After a rule that is
  not obvious, give the reason ("*Why:* ...").
- **Teach, do not only do.** Before new code, explain the concept: the problem that it solves,
  the nearest Rust idea (if there is one), and a minimal example. After a compiler error,
  explain what it means before you fix it.
- **In the repository (READMEs, commits, PRs, code comments):** plain, short English.
  Imperative commit messages. Real output, never invented output. Comments only where the
  reason is not obvious.
- Label each command block with its shell: "bash (Codespace)" or "PowerShell (local)".

---

## 11. Gotchas

- The file name is `CLAUDE.md`, in capitals. *Why:* Linux file names are case-sensitive.
- Line endings: `.gitattributes` forces LF.
  *Why:* I edit on Windows. Bash scripts and Bazel files with CRLF fail on Linux.
- A healthy bootstrap can be silent for one hour, and it prints a harmless note that some
  functions are not compiled. Run it in `tmux` or with `nohup`, so that a closed browser tab
  does not stop it.
- The first build of a crate also checks the upstream logic and standard library (about
  5 minutes on 12 cores).
- `rattle build --unproved` and `proved = False` give no guarantee. Even safe code can corrupt
  memory.
- A panic kills the process with `SIGILL` ("Illegal instruction"). A stack overflow kills it
  silently with `SIGTRAP`. There is no unwinding. This is normal behaviour, not a compiler
  crash.
- Types are linear by default. A value that goes out of scope without `Drop` is a compile
  error.
- Do not share Bazel or AnTT caches with people or jobs that I do not trust (upstream security
  note).

---

## 12. Open items (ask me; do not assume)

1. **Build environment.** GitHub Codespaces with 16 cores and 64 GB (recommended), or a
   personal cloud VM of the same size? Check the costs first (section 4).
2. **My starting level** in Rust and in proof assistants. Until I answer: assume that I know
   Python well and that I am a beginner in both.
3. **Teaching mode.** Default: Claude writes each step and explains it, and each README has one
   "Try it" exercise. Alternative: Claude gives the exercise and hints, and I write the code.

**Decisions (ask me before you change one):**

| # | Decision | By, date |
|---|---|---|
| D1 | Licence of this repository: Apache-2.0, the same as upstream. *Why:* copied upstream code needs no second licence. | Me, 2026-12-23 |
| D2 | Keep the `Co-Authored-By: Claude` line in commits. *Why:* the repository also shows how I learn with an AI. | Me, 2026-12-23 |
| D3 | Git author name `mfnunez`, email `38284166+mfnunez@users.noreply.github.com`, set in this repository only | Me, 2026-12-23 |

---

## 13. References

- Rattle: https://github.com/anthropics/rattle (pinned commit in section 3)
- Guide `rattle/docs/GUIDE.md` · Reference `rattle/docs/REFERENCE.md` · Proofs by hand
  `rattle/docs/BY_HAND.md` · Macros `rattle/docs/MACROS.md`
- AnTT primer `antt/docs/primer.md` · AnTT docs index `antt/docs/README.md`
- Threat model `rattle/docs/THREAT_MODEL.md`
- First programs `rattle/tests/first_programs/README.md`
- This repository: https://github.com/mfnunez/perso-rattle
