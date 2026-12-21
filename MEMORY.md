# Memory — decisions

Decision record for this workspace. Owner decisions and Jax decisions both go here, in the order taken. Read this file before touching or reusing an existing feature: a feature recorded as working is reused or left alone, not rewritten; an unknown feature is checked before it changes.

New entries use this shape:

```
## YYYY-MM-DD — short title
- **By:** Owner | Jax
- **Decision:** what was decided, one or two sentences.
- **Why:** the reason it was taken.
- **Basis:** what it rests on: the owner's words, a test, a measurement, a document, a file read, an assumption.
- **Affects:** files, features and rules it touches.
- **Status:** active | superseded by YYYY-MM-DD entry
```

---

## 2026-12-21 — `/clean` added to AGENTS.md
- **By:** Owner (request); Jax (adaptation to this workspace)
- **Decision:** AGENTS.md section 11.5 defines `/clean`. When the owner sends `/clean` or asks for a cleanup, the agent stops running producers, removes regenerable outputs and caches the work created, checks `git status`, does not remove protected files, and reports what was removed and kept, with sizes.
- **Why:** The owner wants one command that leaves no scratch behind on the machine.
- **Basis:** Owner request 2026-12-21. PiBOH/axolotl-music `AGENTS.md`, section "Cleanup — before every release commit, and when asked" (read 2026-12-21).
- **Affects:** AGENTS.md 11.5.
- **Assumption:** This workspace had no Android/Gradle project at the time (only AGENTS.md), so the Gradle, adb and Android SDK steps became workspace-generic steps.
- **Status:** active

## 2026-12-21 — `.ignore/` is the one scratch location
- **By:** Owner
- **Decision:** All temporary and scratch files go in `.ignore/` at the workspace root. The folder is gitignored and never committed. `/clean` removes what the work put there; the rest of `.ignore/` belongs to the owner and is not touched without asking. `.ignore/` and `.worktrees/` are never removed without asking.
- **Why:** Same convention as PiBOH/axolotl-music and similar repos: scratch stays out of the repository.
- **Basis:** Owner request 2026-12-21. PiBOH/axolotl-music `.gitignore` (`.ignore/` entry) and `AGENTS.md` cleanup rule (read 2026-12-21).
- **Affects:** AGENTS.md 11.5, 11.6; `.gitignore`; `.ignore/`.
- **Status:** active

## 2026-12-21 — Golden rule imported: "if it works, don't touch it"
- **By:** Owner (request); Jax (wording tied to this memory file)
- **Decision:** AGENTS.md section 7.3: do not refactor, rename, reformat or "clean up" code that the task does not require. Match the conventions of the file you edit and leave untouched code alone. A working feature is reused, not rewritten; check `MEMORY.md` before touching it.
- **Why:** Reuse working features without breaking the software being built.
- **Basis:** Owner request 2026-12-21. PiBOH/axolotl-music `AGENTS.md` section 4 (read 2026-12-21).
- **Affects:** AGENTS.md 7.3.
- **Status:** active

## 2026-12-21 — Decision record created (`MEMORY.md`)
- **By:** Owner (request)
- **Decision:** `MEMORY.md` at the workspace root records every decision by the owner and by Jax: date, who, what, why, basis, affects. It is read before reusing or changing a feature, and `/clean` never removes it.
- **Why:** To check whether a feature can be reused, and how it was built, without breaking the software in progress.
- **Basis:** Owner request 2026-12-21.
- **Affects:** AGENTS.md 11.5, 11.7; `MEMORY.md`.
- **Status:** active
