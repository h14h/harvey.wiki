<!--
status: partial
related_issues: [2, 6, 15, 22, 27, 28, 35]
-->

# Technology Stack

## Runtime & Language

| Technology | Choice | Rationale |
|------------|--------|-----------|
| Runtime | **Bun** | Fast, batteries-included, single executable builds |
| Language | **TypeScript** | Type safety, better DX |

### Bun over Node.js

Use Bun for everything:

```bash
# Running files
bun <file>              # NOT node or ts-node

# Package management
bun install             # NOT npm/yarn/pnpm
bun add <package>
bunx <package>          # NOT npx

# Scripts
bun run <script>

# Building
bun build --compile     # Single executable output
```

### Build Script (implemented)

For creating release artifacts across all platforms, use the build script:

```bash
# Build with default version (0.1.0)
bun run build

# Build with specific version
VERSION=1.0.0 bun run build

# Custom output directory
OUT_DIR=artifacts bun run build
```

The build script creates:
- Binaries for linux-x64, darwin-x64, darwin-arm64, windows-x64
- Compressed archives (tar.gz for Unix, zip for Windows)
- SHA256 checksums for verification

**Output structure:**
```
dist/
├── harvey-0.1.0-linux-x64.tar.gz
├── harvey-0.1.0-darwin-x64.tar.gz
├── harvey-0.1.0-darwin-arm64.tar.gz
├── harvey-0.1.0-windows-x64.zip
└── checksums.txt
```

The build script lives at `scripts/build.ts` and can be used in CI/CD pipelines.

## Database

| Technology | Choice | Rationale |
|------------|--------|-----------|
| Database | **SQLite** via `bun:sqlite` | Zero config, embedded, fast |

### bun:sqlite over better-sqlite3

**Always use the built-in `bun:sqlite` module.** Do NOT install `better-sqlite3`.

```typescript
// Correct
import { Database } from "bun:sqlite";

const db = new Database("harvey.db");
const stmt = db.prepare("SELECT * FROM chats WHERE id = ?");
const chat = stmt.get(chatId);

// Wrong - do not use
import Database from "better-sqlite3";  // NO
```

Key differences from better-sqlite3:
- Import path is `"bun:sqlite"` (no package to install)
- API is similar but not identical
- See Bun docs for full API reference

## External APIs

| Service | Library | Notes |
|---------|---------|-------|
| OpenAI | `openai` npm package | Official SDK, supports streaming |

The OpenAI SDK is included as a runtime dependency in `package.json`.

```typescript
import OpenAI from "openai";

const client = new OpenAI({ apiKey: config.openai_api_key });

// Streaming
const stream = await client.chat.completions.create({
  model: "gpt-4",
  messages: [...],
  stream: true,
});

for await (const chunk of stream) {
  const content = chunk.choices[0]?.delta?.content;
  if (content) process.stdout.write(content);
}
```

OpenAI integration is implemented in `src/services/openai.ts`, including
streaming helpers, retries for transient failures, and error wrapping.

## File System

Use Bun's file APIs instead of Node's `fs`:

```typescript
// Reading files
const file = Bun.file("config.json");
const text = await file.text();
const json = await file.json();

// Writing files
await Bun.write("output.txt", "content");
await Bun.write("data.json", JSON.stringify(data));

// Checking existence
const exists = await Bun.file("path").exists();
```

## Environment Variables

Bun automatically loads `.env` files. **Do NOT install dotenv.**

```typescript
// Just access directly
const apiKey = process.env.OPENAI_API_KEY;

// Or use Bun.env
const apiKey = Bun.env.OPENAI_API_KEY;
```

## Shell Commands

Use `Bun.$` for shell commands (not `execa`):

```typescript
import { $ } from "bun";

// Simple command
const result = await $`ls -la`.text();

// With variables (auto-escaped)
const file = "my file.txt";
await $`cat ${file}`;

// Spawn fzf for search
const proc = Bun.spawn(["fzf"], { stdin: "pipe" });
```

## External Dependencies

| Dependency | Purpose | Installation |
|------------|---------|--------------|
| fzf | Fuzzy search for chats | User must install separately |

fzf is a **runtime dependency** that users must have installed on their system. Handle gracefully if missing.

### fzf Integration (implemented)

Chat search is implemented in `src/utils/fzf.ts` with the following features:

- **Trigger**: Press `/` in normal mode to open fzf search
- **Format**: Chats are formatted as "id:title" for fzf input
- **Selection**: Selected chat ID is parsed and chat is navigated to
- **Error handling**: Graceful message when fzf is not installed

```typescript
// Example: Using the search utility
import { searchChatsWithFzf } from "../utils/fzf";

const result = await searchChatsWithFzf(chats);
if (result.error) {
  console.error(result.errorMessage);
  return;
}
if (result.chat) {
  navigateToChat(result.chat.id);
}
```

**Installation instructions for users:**
```bash
# macOS
brew install fzf

# Linux
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install

# Or via package manager
apt install fzf  # Debian/Ubuntu
yum install fzf  # Fedora/RHEL
```

## Linting & Code Quality

| Tool | Choice | Rationale |
|------|--------|-----------|
| Linter/Formatter | **Biome** | Fast, all-in-one tooling for linting and formatting |
| Git Hooks | **simple-git-hooks** | Easy pre-commit hook management |

### Biome Setup

Biome is configured in `biome.json` with:
- Recommended lint rules for TypeScript and React
- Formatter with tabs, double quotes, 100 char line width
- Automatic import sorting
- Ignores: `wiki/`, `node_modules/`, `dist/`

```bash
# Run linter (check only)
bun run lint

# Auto-fix lint issues
bun run lint:fix

# Format all files
bun run format

# Run full check (lint + typecheck)
bun run check
```

### Pre-commit Hooks

Pre-commit hooks run `bun run check` automatically via simple-git-hooks:

```json
// package.json
{
  "simple-git-hooks": {
    "pre-commit": "bun run check"
  }
}
```

To skip the hook temporarily:
```bash
SKIP_SIMPLE_GIT_HOOKS=1 git commit
```

## TUI Framework

**Ink** is the chosen TUI framework.

- React-based components with flexbox layout
- Active maintenance with a healthy ecosystem
- Proof-of-concept lives at `src/ui/ink/poc.tsx`

## Related Issues

- #2 - Install dependencies
- #4 - Database setup (bun:sqlite)
- #6 - OpenAI integration
- #15 - TUI framework decision
- #22 - fzf integration
- #27 - Build script for distribution
- #28 - Installation documentation
- #35 - Add Biome linter and pre-commit hooks
