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
// biome-ignore lint/correctness/useHookAtTopLevel: Intentionally called at module level for global stdin setup in CLI
useStdin(({ stdin }) => { ... });
```

## React Hooks Patterns

### Stable Function References

When custom hooks return functions that will be used as dependencies in `useEffect` or passed to child components, **always wrap them in `useCallback`** to prevent infinite re-render loops.

**Problem**: Without `useCallback`, functions are recreated on every render. If these functions are used in `useEffect` dependencies, the effect runs every render, causing an infinite loop.

```typescript
// BAD - creates new functions on every render
export function useInputTextActions() {
  const dispatch = useAppDispatch();

  return {
    setText: (text: string) => dispatch({ type: "setInputText", text }),  // New fn each render!
    clear: () => dispatch({ type: "clearInput" }),
  };
}

// GOOD - stable function references
export function useInputTextActions() {
  const dispatch = useAppDispatch();

  const setText = useCallback(
    (text: string) => dispatch({ type: "setInputText", text }),
    [dispatch]
  );
  const clear = useCallback(
    () => dispatch({ type: "clearInput" }),
    [dispatch]
  );

  return { setText, clear };
}
```

**When to use `useCallback`**:
- Functions returned from custom hooks
- Functions passed as props to child components
- Functions used as `useEffect` dependencies
- Event handlers that are dependencies of other hooks

See `src/ui/store/index.tsx` for examples: `useInputTextActions`, `useModal`, `useStreaming`.

## TUI Input Handling

### Raw Mode Input Normalization

When using raw stdin mode (via `useStdin` + `setRawMode`), Ink's `useInput` key detection can be bypassed. Backspace and other control characters may arrive as raw character values instead of setting `key.backspace = true`.

```typescript
// src/ui/utils/input.ts
export function isBackspace(
  input: string,
  key: { backspace?: boolean; ctrl?: boolean }
): boolean {
  // Ink detected backspace
  if (key.backspace) return true;
  // Raw terminal backspace: DEL (0x7f) or BS (0x08)
  if (input === "\x7f" || input === "\x08") return true;
  // Ctrl+H (traditional terminal backspace)
  if (key.ctrl && input === "h") return true;
  return false;
}

export function isPrintableChar(input: string): boolean {
  if (!input) return false;
  // Filter escape sequence fragments (see below)
  if (isEscapeSequenceFragment(input)) return false;
  const code = input.charCodeAt(0);
  // Filter control chars (0-31) and DEL (127)
  return code >= 32 && code !== 127;
}
```

Use these utilities in modal input handlers:

```typescript
useInput((input, key) => {
  if (isBackspace(input, key)) {
    deleteChar();
    return;
  }
  if (isPrintableChar(input)) {
    appendInput(input);
  }
});
```

### Escape Sequence Fragment Filtering

Terminal escape sequences (like Ctrl+Enter as `\x1b[27;5;13~`) can arrive split across multiple buffer reads. When this happens, the escape character (`\x1b`) comes in one read, and the rest (`[27;5;13~`) comes in the next. Without handling, these fragments get inserted as garbage text.

```typescript
// src/ui/utils/input.ts
const CSI_FRAGMENT_PATTERN = /^\[[\d;]*[A-Za-z~]$/;

export function isEscapeSequenceFragment(input: string): boolean {
  if (!input || input.length < 2) return false;
  // CSI escape sequence fragment: '[' + params + terminator
  return CSI_FRAGMENT_PATTERN.test(input);
}
```

The `StdinHandler` also explicitly handles Ctrl+Enter escape sequences:

```typescript
// In StdinHandler.tsx
if (str.startsWith("\x1b[")) {
  const code = str.slice(2);
  // ... arrow key handling ...
  // Ctrl+Enter: \x1b[13;5u or \x1b[27;5;13~
  else if (code === "13;5u" || code.match(/^27;5;13~?$/) || code.match(/^13;5~$/)) {
    handleStdinKey("", { ...key, return: true, ctrl: true });
  }
}
```

## Related Issues

- #6 - OpenAI integration (streaming pattern)
- #11-14 - Repositories (repository pattern)
- #12 - Message repository (turn-based queries)
- #24 - Error handling
- #35 - Add Biome linter and pre-commit hooks
- #39 - Fix maximum update depth error (useCallback pattern)
- #40 - TUI input handling (raw mode backspace detection)
