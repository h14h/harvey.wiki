<!--
status: partial
related_issues: [1, 3]
-->

# Project Structure

## Directory Layout

The base `src/` directory structure is in place; foundational files are landing in the phase 1 issues.

```
harvey/
├── src/
│   ├── index.ts                 # CLI entry point
│   │
│   ├── db/
│   │   ├── connection.ts        # Database initialization
│   │   ├── schema.ts            # Schema definitions and migrations
│   │   └── repositories/
│   │       ├── chats.ts         # Chat CRUD operations
│   │       ├── messages.ts      # Message operations
│   │       ├── summaries.ts     # Summary storage
│   │       └── config.ts        # Global config singleton
│   │
│   ├── services/
│   │   ├── openai.ts            # OpenAI API client
│   │   ├── context.ts           # Context assembly logic
│   │   ├── summarization.ts     # Summary generation
│   │   ├── titles.ts            # Title generation
│   │   └── tokens.ts            # Token counting
│   │
│   ├── ui/
│   │   ├── app.tsx              # Main TUI application
│   │   ├── keybinds.ts          # Vim keybind handling
│   │   └── components/
│   │       ├── ChatList.tsx     # Sidebar chat list
│   │       ├── MessageView.tsx  # Message display
│   │       ├── InputArea.tsx    # User input
│   │       └── StatusBar.tsx    # Status display
│   │
│   ├── config/
│   │   └── manager.ts           # Config file management
│   │
│   └── types/
│       └── index.ts             # TypeScript type definitions
│
├── wiki/                        # GitHub wiki (submodule)
│
├── CLAUDE.md                    # AI assistant instructions
├── PLAN.md                      # Implementation plan
├── README.md                    # User documentation
├── package.json
├── tsconfig.json
└── bun.lock
```

## Layer Responsibilities

### Entry Point (`src/index.ts`)

- Parse CLI arguments
- Initialize database
- Load configuration
- Start TUI application

### Database Layer (`src/db/`)

**connection.ts**
- Create/open database file
- Apply schema migrations
- Export database instance

**schema.ts**
- SQL schema definitions
- Migration logic
- Version tracking

**repositories/**
- Data access objects
- SQL query encapsulation
- Type-safe return values
- See [[Coding-Patterns#repository-pattern]]

### Service Layer (`src/services/`)

**openai.ts**
- OpenAI client initialization
- Chat completion requests
- Streaming response handling

**context.ts**
- Fetch summaries and recent messages
- Assemble in correct order
- Format for API

**summarization.ts**
- Generate summaries for tone, anchor, history
- Determine when to regenerate

**titles.ts**
- Generate initial titles
- Regenerate titles from context

**tokens.ts**
- Count tokens in text
- Estimate context size

### UI Layer (`src/ui/`)

**app.tsx**
- Main application component
- Layout management
- State coordination

**keybinds.ts**
- Keyboard event handling
- Mode management (normal/insert)
- Command dispatch

**components/**
- Individual UI components
- Self-contained rendering logic

### Config Layer (`src/config/`)

**manager.ts**
- Read/write `~/.config/harvey/config.json`
- Validation and defaults
- First-run initialization

### Types (`src/types/`)

**index.ts**
- All shared TypeScript interfaces
- Domain model types
- API types

## File Locations

| Data | Location |
|------|----------|
| Config file | `~/.config/harvey/config.json` |
| Database | `~/.local/share/harvey/harvey.db` |
| Logs (future) | `~/.local/share/harvey/logs/` |

## Import Conventions

```typescript
// Absolute imports from src root
import { Chat, Message } from "@/types";
import { db } from "@/db/connection";
import { ChatRepository } from "@/db/repositories/chats";

// Or relative within same layer
import { assembleContext } from "./context";
```

Configure path aliases in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## Related Issues

- #1 - Set up project structure
