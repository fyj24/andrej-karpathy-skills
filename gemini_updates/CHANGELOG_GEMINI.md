# Gemini CLI Adaptation Changelog

**Date:** 2026-05-22
**Task:** Convert CLAUDE.md guidelines to GEMINI.md and update documentation.

## Modified Files
1.  **GEMINI.md** (New): Created based on Karpathy's coding principles, optimized for Gemini CLI behavior.
2.  **README.md**: Added Gemini CLI installation options and usage instructions.
3.  **README.zh.md**: Added Chinese translations for Gemini CLI installation and usage.

## Change Details
-   Implemented the four core principles:
    -   Think Before Coding (Explicit assumptions, surfacing tradeoffs).
    -   Simplicity First (Minimal code, avoiding overengineering).
    -   Surgical Changes (Direct requested edits only, matching style).
    -   Goal-Driven Execution (Test-first, verifiable plans).
-   Integrated `GEMINI.md` into the standard installation workflow in the READMEs.

## How to Apply Patch
To apply these changes to a fresh clone of the repository, run:
```bash
git apply gemini_updates/gemini_changes.patch
```
