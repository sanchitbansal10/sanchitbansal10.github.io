---
title: "Grep Cheat Sheet"
date: "2026-11-04"
description: "A quick reference for the grep command covering flags, patterns, and common combinations"
tags: ["unix", "grep", "cheat-sheet"]
---

## Core `grep` Syntax

```bash
grep [OPTIONS] "PATTERN" FILE
```

---

## Essential Command Flags

| Flag | Description | Quick Example |
| --- | --- | --- |
| `-i` | **Ignore case** (case-insensitive search) | `grep -i "error" log.txt` |
| `-n` | **Line numbers** (shows line number of each match) | `grep -n "ERROR" log.txt` |
| `-v` | **Invert match** (selects non-matching lines) | `grep -v "INFO" log.txt` |
| `-c` | **Count** (outputs only the number of matching lines) | `grep -c "User" log.txt` |
| `-r` / `-R` | **Recursive** (searches all files under target directory) | `grep -rn "alice" .` |
| `-E` | **Extended Regex** (enables `\|`, `+`, `?`, `{}`) | `grep -E "ERROR\|WARNING" log.txt` |

---

## Common Patterns & Anchors

### Start of line (`^`)

```bash
grep "^\[INFO\]" log.txt      # Lines starting with [INFO]
```

### End of line (`$`)

```bash
grep "\.$" log.txt            # Lines ending with a period
```

### Wildcard / Multi-match (`.*`)

```bash
grep "alice.*99" log.txt      # "alice" followed by anything, then "99"
```

### Either / Or (`|` with `-E`)

```bash
grep -E "ERROR|WARNING" log.txt
```

---

## Top Flag Combinations

- `grep -ni "pattern" file` — Search case-insensitively and show line numbers.
- `grep -rnI "pattern" dir/` — Search recursively, show line numbers, and ignore binary files (`-I`).
