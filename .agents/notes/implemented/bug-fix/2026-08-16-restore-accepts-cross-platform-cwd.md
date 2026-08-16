# Agent Note: Restored session headers accept either platform's absolute cwd

Status: implemented

English | [中文](2026-08-16-restore-accepts-cross-platform-cwd.zh.md)

## Problem

`validateSessionHeader` rejected a header's `cwd` unless `node:path`'s platform-selected `isAbsolute` accepted it. That function resolves to `path.win32.isAbsolute` or `path.posix.isAbsolute` based on the *validating* process's `process.platform`, not the platform that wrote the header. `validateRestoredSessionHeader` runs this same check on every load of a persisted session, so a session created on Windows with `cwd: "C:\\Users\\bob\\project"` failed to restore with "session header cwd must be an absolute path" as soon as `$DSH_HOME` was read from a POSIX host — a synced home directory, WSL reading a Windows-created store, or a container mounting a Windows volume. The reverse direction worked by coincidence: `win32.isAbsolute('/foo')` also accepts a POSIX-rooted path.

## Decision

`validateSessionHeader`'s `cwd` check accepts a string that either `path.posix.isAbsolute` or `path.win32.isAbsolute` considers absolute, instead of the single platform-selected `isAbsolute`. Restoring persisted data validates against "absolute on some supported platform," not "absolute on this one"; a session's `cwd` is written once at creation time under the creating host's own convention and never reinterpreted as a path to walk, so accepting the other platform's shape here does not weaken any later use of the field.

## Alternatives considered

**Keep the platform-selected `isAbsolute` and normalize `cwd` at read time.** Rewriting a Windows-shaped `cwd` into a POSIX-comparable form (or vice versa) requires guessing a drive-to-mount mapping that does not exist in general; the header's `cwd` is diagnostic metadata, not a path the loader resolves, so there is nothing to normalize it into.

**Validate against `process.platform` only at creation, skip the check on restore entirely.** Loses the "cwd is a plausible absolute path" guarantee for restored headers, including genuine corruption (a truncated or JSON-mangled `cwd`), not just cross-platform ones.

## Consequences

A session store moved or shared between Windows and POSIX hosts restores every session regardless of which host created it. The one remaining gap is unchanged from before: a `cwd` absolute on neither platform's convention (or a relative path) is still rejected, which is the check's actual purpose.
