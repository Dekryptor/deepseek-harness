# Agent Note: projectKey folds case on win32

Status: implemented

English | [中文](2026-08-16-project-key-case-fold-win32.zh.md)

## Problem

`projectKey` built the JSONL backend's human-navigable project directory name by preserving `cwd`'s exact spelling. `cwd` is not always `process.cwd()` on the reading host: an ACP client sends `params.cwd` as free text over the wire, and `dsh-sdk-server` accepts a caller-supplied `cwd` the same way. On Windows, where the filesystem is case-insensitive, two sessions for the identical physical project reached through differently-cased spellings of `cwd` (`C:\Users\Bob\App` from one client, `c:\users\bob\app` from another) hashed to two different project directories, splitting one project's session history across two folders that `list()` never merges.

## Decision

`projectKey` lowercases `cwd` before building the key, but only when `process.platform === 'win32'`. This matches the repository's existing default filesystem-case convention (`packages/fs/fs-sandbox`'s `isPathUnder` treats only win32 as case-insensitive by default), so the fold applies exactly where the underlying filesystem itself does not distinguish case, and does not touch POSIX hosts where two differently-cased spellings are genuinely different directories.

## Alternatives considered

**Canonicalize `cwd` with `fs.realpath` before it reaches `projectKey`.** Requires the path to exist and be reachable from the process computing the key, which is not guaranteed for a header being restored, listed, or read from a different host than the one that created it; `projectKey` must stay a pure string function.

**Treat macOS the same as Windows (fold there too).** macOS's default APFS volume is case-insensitive but not guaranteed to be — a case-sensitive APFS volume is a supported, if uncommon, configuration. The repository's existing case-sensitivity convention already draws this same line at `win32` only, and this change keeps that line rather than introducing a second, inconsistent rule.

**Detect and merge existing case-alias project directories at read time.** Correct only for directories created before this change under both spellings; a general merge (not just detection) would need to move files, which is a larger, riskier change than preventing the split going forward, and the codebase's pre-release stance already accepts no compatibility promise on on-disk layout.

## Consequences

On Windows, every reachable spelling of one project's `cwd` groups into a single project directory going forward, regardless of which caller (an ACP client, `dsh-sdk-server`, a CLI launched from a shell that resolved the path differently) supplied it. Project directories created under a different case before this change are not retroactively merged — a session already materialized under `--c-work-agent--` and one under `--C-Work-Agent--` remain in their existing directories; only new lookups converge on the lowercase spelling. POSIX behavior is unchanged.
