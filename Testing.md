<!--
status: implemented
related_issues: [22, 25, 38, 39, 40]
-->

# Testing

## Framework

Use Bun's built-in test runner. **Do NOT install Jest or Vitest.**

```bash
bun test              # Run all tests
bun test --watch      # Watch mode
bun test path/to/file # Run specific file
```

## Test File Structure

```
src/
├── db/
│   └── repositories/
│       ├── chats.ts
│       └── chats.test.ts      # Co-located tests
├── services/
│   ├── context.ts
│   └── context.test.ts
```

## Writing Tests

### Basic Test

```typescript
// src/services/context.test.ts
import { test, expect, describe } from "bun:test";
import { assembleContext } from "./context";

describe("assembleContext", () => {
  test("includes global tone when present", () => {
    const result = assembleContext({
      globalToneSummary: "Be helpful",
      anchorSummary: null,
      historySummary: null,
      recentMessages: [],
      currentMessage: "Hello",
    });

    expect(result[0].role).toBe("system");
    expect(result[0].content).toContain("Be helpful");
  });

  test("skips null summaries", () => {
    const result = assembleContext({
      globalToneSummary: null,
      anchorSummary: null,
      historySummary: null,
      recentMessages: [],
      currentMessage: "Hello",
    });

    // Only the user message
    expect(result).toHaveLength(1);
    expect(result[0].role).toBe("user");
  });
});
```

### Testing with Database

Use an in-memory database for tests:

```typescript
// src/db/repositories/chats.test.ts
import { test, expect, beforeEach, describe } from "bun:test";
import { Database } from "bun:sqlite";
import { ChatRepository } from "./chats";
import { applySchema } from "../schema";

describe("ChatRepository", () => {
  let db: Database;
  let repo: ChatRepository;

  beforeEach(() => {
    db = new Database(":memory:");
    applySchema(db);
    repo = new ChatRepository(db);
  });

  test("creates a chat", () => {
    const chat = repo.create({
      title: "Test Chat",
      anchorPrompt: "You are helpful",
    });

    expect(chat.id).toBe(1);
    expect(chat.title).toBe("Test Chat");
    expect(chat.turnCount).toBe(0);
  });

  test("returns null for non-existent chat", () => {
    const chat = repo.getById(999);
    expect(chat).toBeNull();
  });
});
```

### Mocking

```typescript
import { test, expect, mock } from "bun:test";

test("handles API errors", async () => {
  const mockClient = {
    chat: {
      completions: {
        create: mock(() => {
          throw new Error("API Error");
        }),
      },
    },
  };

  await expect(
    sendMessage(mockClient as any, "Hello")
  ).rejects.toThrow("API Error");
});
```

### Async Tests

```typescript
test("streams response chunks", async () => {
  const chunks: string[] = [];

  for await (const chunk of streamCompletion(client, messages)) {
    chunks.push(chunk);
  }

  expect(chunks.length).toBeGreaterThan(0);
  expect(chunks.join("")).toContain("expected content");
});
```

### Testing TUI Modules

The custom TUI is built from pure functions with small, focused unit tests.

```typescript
import { describe, expect, test } from "bun:test";
import { parseInput } from "../src/tui/input/parser";
import { resolveKeybind } from "../src/tui/input/keybinds";

test("resolves a quit command in normal mode", () => {
  const event = parseInput(Buffer.from("q"));
  const result = resolveKeybind(event, "normal");
  expect(result.commands).toEqual([{ type: "QUIT" }]);
});
```

Focus on:
- `src/tui/input/*` for parsing and keybind resolution
- `src/tui/state/*` for reducer correctness
- `src/tui/render/*` for layout and rendering output

### Testing External Commands

For utilities that spawn external processes (like fzf):

```typescript
import { test, expect, mock, beforeEach } from "bun:test";
import { searchChatsWithFzf } from "./fzf";

describe("searchChatsWithFzf", () => {
  let originalSpawn: typeof Bun.spawn;

  beforeEach(() => {
    originalSpawn = Bun.spawn;
  });

  test("handles command not found gracefully", async () => {
    Bun.spawn = mock(() => {
      throw new Error("ENOENT");
    }) as unknown as typeof Bun.spawn;

    const result = await searchChatsWithFzf(chats);

    expect(result.error).toBeTrue();
    expect(result.errorMessage).toContain("not found");

    Bun.spawn = originalSpawn;
  });

  test("parses command output correctly", async () => {
    const mockStdout = new ReadableStream({
      start(controller) {
        controller.enqueue(new TextEncoder().encode("42:Selected Chat"));
        controller.close();
      },
    });

    // Use FileSink API (write/end) instead of getWriter
    Bun.spawn = mock(() => ({
      stdin: { write: () => 0, end: () => 0 },
      stdout: mockStdout,
      exited: Promise.resolve(0),
    })) as unknown as typeof Bun.spawn;

    const result = await searchChatsWithFzf(chats);

    expect(result.chat?.id).toBe(42);

    Bun.spawn = originalSpawn;
  });
});
```

## Test Categories

### Unit Tests

Test individual functions in isolation:

- Token counting
- Context assembly
- Config validation
- Type guards

### Integration Tests

Test components working together:

- Repository + Database
- Context assembly + Repositories
- Full message flow (mock API)

### Manual Testing Checklist

For TUI features that are hard to automate:

- [ ] All keybinds respond correctly
- [ ] Mode switching (normal/insert) works
- [ ] Streaming responses display properly
- [ ] Terminal resize handling
- [ ] Large message scrolling
- [ ] Search with fzf

## Coverage

Bun doesn't have built-in coverage yet. Focus on:

1. **Critical paths**: Context assembly, message saving
2. **Edge cases**: Empty inputs, null values, errors
3. **Data integrity**: Repository CRUD operations

## Test Data

### Fixtures

```typescript
// src/test/fixtures.ts
export const testChat = {
  id: 1,
  title: "Test Chat",
  anchorPrompt: "You are a helpful assistant",
  anchorSummary: "Helpful assistant",
  turnCount: 5,
  createdAt: Date.now(),
  updatedAt: Date.now(),
};

export const testMessages = [
  { id: 1, chatId: 1, role: "user", content: "Hello", turnNumber: 1 },
  { id: 2, chatId: 1, role: "assistant", content: "Hi!", turnNumber: 1 },
];
```

## Running Tests in CI

```yaml
# .github/workflows/test.yml
- name: Run tests
  run: bun test
```

## Related Issues

- #25 - Testing and bug fixes
- #42-48 - TUI refactor test coverage
