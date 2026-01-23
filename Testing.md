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

### Testing React Hooks

For testing React hooks (especially those that return functions), use `@testing-library/react`:

```typescript
// tests/store-hooks.test.tsx
import { describe, expect, test } from "bun:test";
import { renderHook } from "@testing-library/react";
import { StoreProvider, useInputTextActions } from "../src/ui/store";

function wrapper({ children }: { children: ReactNode }) {
  return <StoreProvider>{children}</StoreProvider>;
}

describe("useInputTextActions", () => {
  test("returns stable function references across re-renders", () => {
    const { result, rerender } = renderHook(() => useInputTextActions(), { wrapper });

    const initialClear = result.current.clear;

    // Trigger a re-render
    rerender();

    // Function reference should be stable (same object)
    expect(result.current.clear).toBe(initialClear);
  });
});
```

#### DOM Environment Setup

React hook tests require a DOM environment. This is configured in `bunfig.toml`:

```toml
[test]
preload = ["./tests/setup-dom.ts"]
```

The setup file (`tests/setup-dom.ts`) uses happy-dom to provide DOM globals:

```typescript
import { Window } from "happy-dom";

const window = new Window({ url: "https://localhost:8080/" });

Object.assign(globalThis, {
  window,
  document: window.document,
  navigator: window.navigator,
  HTMLElement: window.HTMLElement,
  customElements: window.customElements,
});
```

**Note**: This DOM environment affects all tests. If a test uses a browser-detecting library (like OpenAI client), you may need to pass browser-specific options (e.g., `dangerouslyAllowBrowser: true`).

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
- #39 - React hook stability tests
- #40 - Input handling utility tests (backspace detection)
