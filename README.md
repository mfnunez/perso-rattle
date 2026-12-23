# perso-rattle: learning Rattle, one pull request at a time

A personal course to learn [Rattle](https://github.com/anthropics/rattle), a Rust-like language
whose programs come with contracts and machine-checked proofs.

> [!NOTE]
> This is a personal learning project. It is not affiliated with or endorsed by Anthropic.
> Rattle is a research preview: it is not security audited and not meant for production use.

## What Rattle is

- The code looks like Rust: ownership, borrowing, structs, enums, traits, generics.
- Functions carry contracts: `requires` says what each caller must prove, and `ensures` says
  what the function guarantees when it returns.
- Contracts and proofs are written in AnTT, a proof assistant similar to Agda.
- The compiler carries the proofs down to the x86-64 Linux executable.

Read the [upstream README](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/README.md)
and [the guide](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/GUIDE.md).
All upstream links here point to the same commit, `3237c14`, so they do not change.

## How to read this course

Each lesson is one pull request, and each commit in it is one step.

- **On GitHub:** read the
  [merged pull requests](https://github.com/mfnunez/perso-rattle/pulls?q=is%3Apr+is%3Amerged+sort%3Acreated-asc),
  oldest first.
- **With git:** `git log --reverse --oneline main` lists every step in order.
  `git log --first-parent --oneline main` lists one merge per lesson.
- **At the end of one lesson:** `git switch --detach lesson-07` shows the repository as it was
  after lesson 07.
- **In each lesson folder** `lessons/NN_name/`, the README has the goal, the concepts, the
  steps, the commands, the real output, one exercise and the open questions.

## Lessons

| # | Lesson | Status |
|---|---|---|
| 00 | Skeleton: rules, licence, templates | [PR #1](https://github.com/mfnunez/perso-rattle/pull/1) |
| 01 | Linux environment | Planned |
| 02 | Build AnTT | Planned |
| 03 | First AnTT proofs | Planned |
| 04 | Bootstrap the compiler | Planned |
| 05 | My own Bazel module | Planned |
| 06 | Rust dialect | Planned |
| 07 | First contract | Planned |
| 08 | Operators need proofs | Planned |
| 09 | Invariants and models | Planned |
| 10 | Loops | Planned |
| 11 | Ownership | Planned |
| 12 | Threads | Planned |
| 13 | Read a large example | Planned |
| 14 | What is trusted | Planned |

## Where the code runs

Rattle runs only on x86-64 Linux with AVX2. It needs 16 GiB of memory to use, and 32 GiB to
build the compiler. Lesson 01 sets up a Linux machine of that size. Nothing in this course runs
Rattle on Windows.

## Working with an AI assistant

I learn with Claude Code. [CLAUDE.md](CLAUDE.md) holds its rules: plan first, one step per
commit, no tricks in proofs, privacy checks before each push. Commits that it helped to write
carry a `Co-Authored-By: Claude` line.

## Licence

Apache-2.0, see [LICENSE](LICENSE). Rattle and AnTT are copyright 2026 Anthropic PBC, under
Apache-2.0. A file copied from upstream keeps its header and says where it comes from.
