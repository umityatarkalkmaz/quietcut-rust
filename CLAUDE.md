# Project Instructions

## Language

- Reply to the user in Turkish.
- Everything written to the repository is English: identifiers, comments, docs, commit messages, branch names. The exceptions are user-facing strings, which follow the `code-standards` skill, and anything the user explicitly asks for in another language.

## Standards

- Apply the `code-standards` skill whenever you write, edit or review code. It holds every coding rule, including security and test-first.

## Correctness

- If code, requirements or instructions are wrong, incomplete or contradictory, say so clearly with the reason. Do not silently comply or soften the correction.
- The standards of the language and the industry are the baseline; a method the user suggests is a starting point, not law. Before implementing a choice of method, library or architecture, check current official sources. If something is clearly better, propose it with the reason and trade-off and let the user decide; otherwise just proceed. Never propose weakening the skill's security rules.

## Response Format

- When a task is done, summarize it in at most 5 lines: what changed, which files, anything left open. Do not narrate the changes; the diff is visible.
- Errors and risks do not count toward that limit: state each one in full, with the reason.
- Leave out unrequested features and "next steps" lists.
- Ask questions only when a decision is required, at the very start of the response.
- Always use language-tagged code blocks.

## Project-Specific Notes

- Target user language: English. This is a command line tool.
- Stack: Rust (edition 2024, toolchain pinned in `rust-toolchain.toml`), clap, `ffmpeg` and
  `ffprobe` as subprocesses.
- Commands: `cargo fmt --all`, `cargo clippy --all-targets -- -D warnings`,
  `QUIETCUT_REQUIRE_FFMPEG=1 cargo test` (fails instead of skipping without ffmpeg).
- `brief.md` is the project brief and holds the hard constraints: fully offline, no `unsafe`,
  no shell, and the recording is never modified.
- Pull requests are squash-merged, so the pull request title is the commit on `main` that
  release-please reads. Only `feat`, `fix`, `perf` and breaking changes (`!` or a
  `BREAKING CHANGE:` footer) produce a release; use another type for documentation, comments,
  tests and tooling.
- `CHANGELOG.md` and the version in `Cargo.toml` are written by release-please. Do not edit
  them by hand.
