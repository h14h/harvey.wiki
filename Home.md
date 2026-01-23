<!--
status: partial
related_issues: [16, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 35]
-->

# Harvey Wiki

Harvey is a CLI application for long-running AI conversations with intelligent context management.

## Quick Navigation

### For New Contributors
1. Start with [[Architecture]] to understand how Harvey manages context
2. Review [[Technology-Stack]] for tooling decisions
3. Check [[Open-Decisions]] for areas needing input

### By Topic

| Topic | Description | Relevant Issues |
|-------|-------------|-----------------|
| [[Architecture]] | Context management, summarization strategy, data flow | #7, #9, #10 |
| [[Technology-Stack]] | Bun, TypeScript, SQLite, and why | #2, #4, #6 |
| [[Database-Schema]] | Tables, relationships, indexes | #4, #11-14 |
| [[Project-Structure]] | Directory layout and file organization | #1 |
| [[Configuration]] | Config file format and options | #5 |
| [[Coding-Patterns]] | Bun APIs, repository pattern, error handling | #6, #11-14, #24 |
| [[Testing]] | Test framework and practices | #25 |
| [[Keybinds]] | Vim-style keyboard navigation spec | #17 (implemented) |
| [[TUI-Refactor]] | Custom TUI reimplementation plan | #42-48 |
| [[Open-Decisions]] | Decisions requiring team input | #8, #15 |

### By Phase

| Phase | Wiki Pages | Issues |
|-------|------------|--------|
| 1 - Foundation | [[Project-Structure]], [[Database-Schema]] | #1-4 |
| 2 - Core Logic | [[Configuration]], [[Architecture]], [[Coding-Patterns]] | #5-8 |
| 3 - Summarization | [[Architecture]] | #9-10 |
| 4 - Data Layer | [[Database-Schema]], [[Coding-Patterns]] | #11-14 |
| 5 - TUI | [[Keybinds]], [[Open-Decisions]] | #15-21 |
| 6 - Polish | [[Testing]] | #22-25 |
| 7 - Distribution | — | #26-29 |
| 9 - TUI Refactor | [[TUI-Refactor]], [[Keybinds]] | #42-48 |

## Issue Quick Reference

Before starting an issue, check these wiki pages:

| Issue | Required Reading |
|-------|------------------|
| #1 Project structure | [[Project-Structure]] |
| #2 Dependencies | [[Technology-Stack]] |
| #3 TypeScript types | [[Database-Schema]], [[Architecture]] |
| #4 Database schema | [[Database-Schema]], [[Technology-Stack]] |
| #5 Config management | [[Configuration]], [[Coding-Patterns]] |
| #6 OpenAI integration | [[Technology-Stack]], [[Coding-Patterns]] |
| #7 Context assembly | [[Architecture]] |
| #8 Token counting | [[Open-Decisions]], [[Architecture]] |
| #9-10 Summarization | [[Architecture]] |
| #11-14 Repositories | [[Database-Schema]], [[Coding-Patterns]] |
| #15 TUI framework | [[Open-Decisions]] |
| #16-21 TUI implementation | [[Keybinds]], [[Open-Decisions]] |
| #22 fzf search | [[Technology-Stack]] | implemented |
| #25 Testing | [[Testing]] |
| #27 Build script | [[Project-Structure]] | implemented |
| #28 Installation docs | [[Technology-Stack]] | implemented |
