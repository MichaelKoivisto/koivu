# AGENTS.md

## Context & Language
- **Language:** Always respond to the user in English. Use English exclusively for all code, comments, identifiers, documentation, and commit messages.
- **Architecture:** 3-stage self-hosting Scheme compiler and frontends in Stage 3 Koivu Scheme. Read `docs/architecture.md` and the relevant `docs/` spec before editing any component.

## Core Rules
- **Zero External Build Systems:** Never add `Makefile`, `CMakeLists.txt`, Python/Perl scripts, or similar external dependencies. Use whole-program compilation (`include` in one root source file) with no object files.
- **Thin Scripts Only:** `.sh`/`.cmd` scripts depending on platform.
