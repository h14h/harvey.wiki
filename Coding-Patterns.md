<!--
status: partial
related_issues: [6, 11, 12, 14, 35, 39, 40, 41]
-->

# Coding Patterns

## Repository Pattern

All database access goes through repository classes. This encapsulates SQL and provides type-safe interfaces.

### Structure

```typescript
// src/db/repositories/chats.ts
import type { Database } from "bun:sqlite";
import type { Chat } from "@/types";

export interface ChatRepository {
  create(data: { title: string; anchorPrompt: string }): Chat;
  getById(id: number): Chat | null;
}

type ChatRow = {
  id: number;
  title: string;
  anchor_prompt: string;
  anchor_summary: string | null;
  turn_count: number;
  created_at: number;
  updated_at: number;
};

const toChat = (row: ChatRow): Chat => ({
  id: row.id,
  title: row.title,
  anchorPrompt: row.anchor_prompt,
  anchorSummary: row.anchor_summary,
  turnCount: row.turn_count,
  createdAt: row.created_at,
  updatedAt: row.updated_at,
});

export function createChatRepository(db: Database): ChatRepository {
  const insertChat = db.prepare(
    `INSERT INTO chats (title, anchor_prompt, created_at, updated_at)
     VALUES (?, ?, ?, ?)`
  );
  const getByIdQuery = db.prepare(
    `SELECT id, title, anchor_prompt, anchor_summary, turn_count, created_at, updated_at
     FROM chats WHERE id = ?`
  );

  return {
    create(data) {
      const now = Date.now();
      const result = insertChat.run(data.title, data.anchorPrompt, now, now);
      const row = getByIdQuery.get(Number(result.lastInsertRowid)) as
        | ChatRow
        | null;
      if (!row) {
        throw new Error("Chat creation failed");
      }
      return toChat(row);
    },
    getById(id) {
      const row = getByIdQuery.get(id) as ChatRow | null;
      return row ? toChat(row) : null;
    },
  };
}
```

### Key Principles

1. **Factory injection**: Pass database instance into repository creator
2. **Prepared statements**: Use `db.prepare()` for all queries
3. **Type mapping**: Convert snake_case DB columns to camelCase TS
4. **Null handling**: Return `null` for not-found, not undefined

### Singleton Tables

For singleton tables like `global_config`, initialize the row on first access and enforce `id = 1`.

```typescript
const insertConfig = db.prepare(
  `INSERT OR IGNORE INTO global_config (id, global_tone, global_tone_summary, updated_at)
   VALUES (1, NULL, NULL, ?)`
);

function ensureRow(): GlobalConfigRow {
  const now = Date.now();
  insertConfig.run(now);
  const row = getQuery.get() as GlobalConfigRow | null;
  if (!row) {
    throw new Error("Global config not initialized");
  }
  return row;
}
```

## Error Handling

### Custom Error Classes

```typescript
// src/types/errors.ts
export class HarveyError extends Error {
  constructor(message: string) {
    super(message);
    this.name = "HarveyError";
  }
}

export class ConfigError extends HarveyError {
  constructor(message: string) {
    super(message);
    this.name = "ConfigError";
  }
}

export class ApiError extends HarveyError {
  constructor(message: string, public statusCode?: number) {
    super(message);
    this.name = "ApiError";
  }
}

export class DatabaseError extends HarveyError {
  constructor(message: string) {
    super(message);
    this.name = "DatabaseError";
  }
}
```

### Error Handling Pattern

```typescript
async function sendMessage(chatId: number, content: string): Promise<void> {
  try {
    const context = await assembleContext(chatId, content);
    const response = await streamCompletion(context);
    await saveMessages(chatId, content, response);
  } catch (error) {
    if (error instanceof ApiError) {
      // Handle API-specific errors (rate limit, auth, etc.)
      if (error.statusCode === 429) {
        // Rate limited - show retry message
      }
    } else if (error instanceof DatabaseError) {
      // Handle database errors
    } else {
      // Unknown error - log and show generic message
      console.error("Unexpected error:", error);
    }
    throw error; // Re-throw for UI to handle
  }
}
```

## Async Patterns

### Streaming Responses

Use async generators for streaming:

```typescript
async function* streamCompletion(
  client: OpenAI,
  messages: ChatMessage[]
): AsyncGenerator<string> {
  const stream = await client.chat.completions.create({
    model: "gpt-4",
    messages,
    stream: true,
  });

  for await (const chunk of stream) {
    const content = chunk.choices[0]?.delta?.content;
    if (content) {
      yield content;
    }
  }
}

// Usage
let fullResponse = "";
for await (const chunk of streamCompletion(client, messages)) {
  fullResponse += chunk;
  updateUI(chunk); // Incremental update
}
```

The implemented OpenAI helper lives in `src/services/openai.ts`.

### Parallel Operations

When operations are independent, run in parallel:

```typescript
// Good - parallel
const [chat, messages, summary] = await Promise.all([
  chatRepo.getById(chatId),
  messageRepo.getLastNTurns(chatId, 4),
  summaryRepo.getLatest(chatId, "history"),
]);

// Bad - sequential (when not needed)
const chat = await chatRepo.getById(chatId);
const messages = await messageRepo.getLastNTurns(chatId, 4);
const summary = await summaryRepo.getLatest(chatId, "history");
```

## File Operations

Always use Bun's file APIs:

```typescript
// Reading
const content = await Bun.file("path").text();
const data = await Bun.file("path").json();
const exists = await Bun.file("path").exists();

// Writing
await Bun.write("path", content);
await Bun.write("path", JSON.stringify(data, null, 2));
```

## Timestamps

Use Unix timestamps (milliseconds) consistently:

```typescript
const now = Date.now();

// In SQL
const stmt = db.prepare(`
  INSERT INTO chats (..., created_at, updated_at)
  VALUES (..., ?, ?)
`);
stmt.run(..., now, now);

// Formatting for display (future)
const date = new Date(timestamp);
```

## Type Guards

Use type guards for runtime validation:

```typescript
function isChat(value: unknown): value is Chat {
  return (
    typeof value === "object" &&
    value !== null &&
    typeof (value as Chat).id === "number" &&
    typeof (value as Chat).title === "string"
  );
}

function assertChat(value: unknown): asserts value is Chat {
  if (!isChat(value)) {
    throw new Error("Invalid chat object");
  }
}
```

## Naming Conventions

| Context | Convention | Example |
|---------|------------|---------|
| TypeScript | camelCase | `anchorPrompt`, `turnCount` |
| Database columns | snake_case | `anchor_prompt`, `turn_count` |
| Files | kebab-case | `chat-list.tsx`, `open-ai.ts` |
| Constants | SCREAMING_SNAKE | `MAX_TURNS`, `DEFAULT_MODEL` |

## Code Style & Linting

The project uses **Biome** for linting and formatting. Configuration is in `biome.json`.

### Key Style Rules

- **Indentation**: Tabs (2 width)
- **Quotes**: Double quotes for strings
- **Line width**: 100 characters
- **Semicolons**: Required
- **Trailing commas**: ES5 style

### Lint Rules

- Recommended rules enabled
- `noUnusedVariables`: error
- `noUnusedImports`: error
- `useExhaustiveDependencies`: warn
- `noExplicitAny`: warn
- `noNonNullAssertion`: warn

### Running the Linter

```bash
# Check only
bun run lint

# Auto-fix issues
bun run lint:fix

# Format all files
bun run format

# Full check (lint + typecheck)
bun run check
```

### Biome Ignore Comments

For intentional violations, use biome-ignore:

```typescript
// biome-ignore lint/suspicious/noExplicitAny: External dependency returns untyped payloads.
function coercePayload(payload: unknown): any {
  return payload;
}
```

## TUI State Patterns

### Pure Reducer Transitions

The TUI reducer should remain pure: no I/O, no timers, no repository calls. Keep side effects in the main loop and only return the next state for a given action.

```typescript
import { reducer } from "../src/tui/state/reducer";

const nextState = reducer(state, { type: "INSERT_CHAR", char: "H" });
```

Use command handling for any async work:
- Keybinds return commands (e.g., SEND_MESSAGE)
- The loop executes commands and dispatches resulting actions

## TUI Input Handling

### Raw Input Parsing

The TUI parses raw stdin buffers into normalized `InputEvent` values, then maps them into actions/commands.

```typescript
import { parseInput } from "../src/tui/input/parser";
import { resolveKeybind } from "../src/tui/input/keybinds";

const event = parseInput(buffer);
const { actions, commands } = resolveKeybind(event, state.mode);
```

Parser details (escape sequences, modifier decoding) live in `src/tui/input/parser.ts`.

## Related Issues

- #6 - OpenAI integration (streaming pattern)
- #11-14 - Repositories (repository pattern)
- #12 - Message repository (turn-based queries)
- #24 - Error handling
- #35 - Add Biome linter and pre-commit hooks
- #42-48 - TUI refactor (input parsing, reducer, renderer, loop)
