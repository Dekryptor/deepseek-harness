# Agent Note: Terminal card keeps a drive-relative Windows cwd relative

Status: implemented

English | [中文](2026-08-16-terminal-card-drive-relative-cwd.zh.md)

## Problem

`normalizeSegments` (the terminal card's `.`/`..` collapser for a displayed cwd) treated the presence of a drive letter as proof the path is rooted: `rooted || drive !== ''` fed `collapse`, and the output unconditionally inserted a separator right after the drive. A Windows drive-relative path — `C:temp\..\logs`, meaning "relative to whatever the current directory on `C:` happens to be," distinct from the drive-rooted `C:\temp` — has no separator right after the colon, so it is not rooted at all. Feeding it through produced two wrong effects: a leading `..` that cannot legitimately be dropped without knowing that drive's cwd was dropped anyway (`collapse`'s `rooted` guard exists exactly to prevent this, but the drive branch bypassed it), and the output gained a separator it never had, turning `C:temp\..\logs` into `C:\logs` — a rooted path with a different meaning than the drive-relative one authored. The cwd this function normalizes comes from a shell tool call's raw `workdir` argument (unvalidated model-authored text) with no session cwd to resolve against, so a drive-relative spelling reaches it directly.

## Decision

Rootedness is now decided by whether a separator immediately follows the drive letter (or, for a driveless path, immediately starts it) — `/^[/\\]/.test(afterDrive)`, where `afterDrive` is the path with any drive letter already sliced off. `collapse` and the output's separator insertion both key off this single `rooted` value, so a drive-relative path keeps its unresolved `..` and gets no separator after the drive, while a drive-rooted path is unaffected.

## Alternatives considered

**Resolve the drive-relative path against a stand-in cwd (e.g., treat it as rooted at the drive).** This is the bug: without the actual current directory on that drive, there is nothing correct to root it at, and guessing "the drive's root" silently changes the path's meaning — exactly what this display-only function must not do (per its own documented contract that a `..` with nothing to resolve against survives as authored).

**Special-case the drive-relative form as an error or strip it to just the drive.** Both discard information the raw `workdir` argument actually carried; the fix costs nothing to do correctly instead.

## Consequences

A terminal card whose `workdir` is a drive-relative Windows path (no separator after the drive letter) now displays it collapsed but still drive-relative, e.g. `C:temp\..\logs` → `C:logs`, and a leading `..` with nothing to resolve against survives as authored (`C:..\foo` stays `C:..\foo`) instead of being silently dropped and rooted. Drive-rooted, UNC, and POSIX paths are unaffected — verified against the existing `C:\ws\app\..` → `C:\ws` case and the full existing suite.
