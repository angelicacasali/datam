# Setup

1. Copy this folder's contents into the root of your new migration repo
   (the one that will hold the Spring Boot rewrite + harness + artifacts).
2. Put/reference the cloned legacy repos and the CSV dump paths in
   migration-config.md.
3. Open Claude Code in the repo. Subagents in .claude/agents/ and commands
   in .claude/commands/ load automatically. CLAUDE.md is project memory.
4. `git init` (or use your repo) — checkpoint commits are the crash
   insurance; the workflow commits after every step. STATE.md tracks
   position; after any crash, open a new session and run /resume.
5. Run in order: /triage → /map → /spec <module> (per module) → /design → /oracle →
   /migrate <module> → /audit <module> → /review <module> → /attack <module> → /grade <module> → /e2e. /questions anytime.

## Permission note (important)
.claude/settings.json denies edits to specs/, golden/, harness/parity-
policy/, and DIVERGENCE_LOG.md. This is the enforcement behind "the
migrator can't tamper with the oracle."
- During Phase 2 (spec writing) and Phase 3 (fixture building), those
  paths must be writable: temporarily comment out the relevant deny rules,
  run the phase, restore them before any /migrate.
- Only you edit DIVERGENCE_LOG.md — approve drafts by pasting them in
  yourself.

## Audit trail
Everything agents produce lands in migration-artifacts/, specs/, reviews/,
golden/ — commit it all. In a regulated shop, "show me why the new number
differs from the old one" should be answerable with a git log.
