---
name: dart-migrate
description: >-
  Discover and run official Dart migrations from the Dart migration registry.
  Use when the user asks to list available Dart migrations or migrate a Dart
  package or repository (for example, upgrading a Dart SDK version constraint,
  migrating tests to package:checks, adopting pub workspaces, or moving off
  legacy web or JS interop APIs). Do not use for non-Dart migrations (such as
  Android, iOS, Rust, Python, or database schema migrations) or routine Dart
  edits.
---

# Dart Migrations

Use this skill to discover and execute official, one-time Dart migrations
published in the Dart migration registry.

## Registry endpoints

<!-- Prototype registry URL; update to dart.dev once finalized. -->
- Index: `https://raw.githubusercontent.com/dart-lang/site-www/fake-migration-registry/site/web/migrations/migrations.json`
- Migration guide template: `https://raw.githubusercontent.com/dart-lang/site-www/fake-migration-registry/site/web/migrations/<name>.md`

## Workflow

1. Fetch the migration index.
   - Fetch the index URL above (using your built-in HTTP/web fetch tool, or
     `curl -fsSL` if only shell access is available).
   - If the request fails (for example, no internet access or a non-200
     response), report the exact error to the user and stop. Do not invent
     registry entries.
   - Fetch only `migrations.json` in this step. Do not download individual
     `<name>.md` guides until a specific migration is selected.

2. Inspect the `migrations` entries.
   - Each entry in the top-level `migrations` array has `name` and
     `description`, plus optional `minDartSdk`, `minFlutterSdk`, and
     `metadata`.

3. Match the user's request.
   - List request or unclear intent: if the user asked to list available
     migrations or did not specify one, print each entry's `name` and
     `description` (including `minDartSdk` when present) and ask which one to
     run.
   - Multiple matches: if more than one entry fits the request, list the
     matching entries with their descriptions and ask the user to choose.
   - No match: tell the user no matching migration exists in the registry,
     briefly list the available migration names, and ask whether they want
     general assistance instead.
   - Single match: proceed to step 4.
   - If the chosen entry specifies `minDartSdk`, check the local SDK version
     (`dart --version`) and warn the user if their installed SDK is older than
     required before running the migration.

4. Fetch the selected migration guide.
   - Replace `<name>` in the migration guide template with the exact `name`
     field from `migrations.json` and fetch that Markdown file.
   - If fetching the guide fails, report the error and stop.

5. Execute the migration.
   - If your environment supports spawning a subagent, prefer delegating the
     migration to a subagent (passing the fetched guide text and the user's
     target paths) so large diffs, analyzer output, and test logs do not crowd
     the main conversation. Otherwise, run it in the current context.
   - Follow the fetched guide's instructions step by step, including any dry-run
     previews, confirmation prompts, and verification steps.
   - If the guide does not specify verification commands, run `dart analyze`
     and `dart test` on the affected packages after making edits.

6. Summarize the outcome.
   - State which migration ran and which packages or files changed.
   - Report the verification outcome (`dart analyze`, `dart test`, and any
     command from the guide).
   - Call out any remaining manual follow-ups or skipped items.
