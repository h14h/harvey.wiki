<!--
status: planned
related_issues: []
-->

# Open Decisions

These decisions require team input before implementation can proceed. Each is tracked with a `needs-discussion` label in GitHub Issues.

---

## TUI Framework

**Issue**: #15

**Status**: Undecided

### Question

Which TUI framework should Harvey use for its terminal interface?

### Options

#### Option A: Ink (React for CLI)

```typescript
import React from "react";
import { render, Box, Text } from "ink";

const App = () => (
  <Box flexDirection="column">
    <Text>Harvey</Text>
    <Box>
      <Text color="green">Chat list here</Text>
    </Box>
  </Box>
);

render(<App />);
```

**Pros:**
- React component model (familiar to many)
- Declarative UI updates
- Good for component composition
- Active maintenance
- Built-in flexbox layout

**Cons:**
- Adds React as dependency (~2MB)
- Abstraction over terminal may limit control
- Less suited for complex keyboard handling
- May have performance overhead

#### Option B: Blessed

```typescript
import blessed from "blessed";

const screen = blessed.screen({ smartCSR: true });
const box = blessed.box({
  top: 0,
  left: 0,
  width: "50%",
  height: "100%",
  content: "Chat list",
  border: { type: "line" },
});

screen.append(box);
screen.key(["q"], () => process.exit(0));
screen.render();
```

**Pros:**
- Mature, battle-tested
- Full terminal control
- Rich widget library
- No React dependency

**Cons:**
- Less active maintenance
- Imperative API (more boilerplate)
- Steeper learning curve
- Some quirks with modern terminals

#### Option C: Custom Implementation

```typescript
import { stdin, stdout } from "process";

// Raw terminal control
stdout.write("\x1b[2J"); // Clear screen
stdout.write("\x1b[H");  // Move cursor home

stdin.setRawMode(true);
stdin.on("data", (key) => {
  if (key.toString() === "q") process.exit(0);
});
```

**Pros:**
- Maximum control
- Zero dependencies
- Best possible performance
- Learn terminal deeply

**Cons:**
- Significant implementation effort
- Must handle all edge cases
- Cross-platform terminal differences
- No widget library

### Considerations

1. **Vim keybinds**: Need good keyboard handling for modal editing
2. **Streaming**: Must update UI as responses stream in
3. **Layout**: Chat list + message view + input area
4. **Future**: Syntax highlighting, images?

### Recommendation

**TBD** - Need team input on priorities (speed-to-market vs. control).

### To Decide

- [ ] Team discusses trade-offs
- [ ] Build small proof-of-concept with top choice
- [ ] Validate keyboard handling works well
- [ ] Make final decision

---

## Token Counting

**Issue**: #8

**Status**: Undecided

### Question

How should Harvey count tokens for context management?

### Options

#### Option A: tiktoken (Accurate)

```typescript
import { encoding_for_model } from "tiktoken";

const enc = encoding_for_model("gpt-4");

function countTokens(text: string): number {
  return enc.encode(text).length;
}
```

**Pros:**
- Exact token counts matching OpenAI's tokenizer
- Official library from OpenAI

**Cons:**
- Adds dependency
- May need WASM build for Bun compatibility
- ~4MB bundle size increase

#### Option B: Rough Estimation

```typescript
function countTokens(text: string): number {
  // Rough estimate: ~4 characters per token for English
  return Math.ceil(text.length / 4);
}
```

**Pros:**
- Zero dependencies
- Instant calculation
- No compatibility concerns

**Cons:**
- Inaccurate (can be off by 20-30%)
- Varies by language and content type
- May over/under-estimate context

#### Option C: Character Limits Instead

```typescript
const MAX_HISTORY_CHARS = 1600; // ~400 tokens

function isWithinLimit(text: string, maxChars: number): boolean {
  return text.length <= maxChars;
}
```

**Pros:**
- Simplest implementation
- Predictable behavior

**Cons:**
- Not "token counting" at all
- Poor mapping to actual API limits
- May confuse users expecting tokens

### Considerations

1. **Accuracy needs**: How important is precise token counting?
2. **Performance**: Token counting happens on every message
3. **User display**: Status bar shows token counts
4. **Summarization**: Prompts target specific token counts

### Recommendation

**Lean toward Option A** (tiktoken) if compatibility works, with Option B as fallback.

### To Decide

- [ ] Test tiktoken with Bun
- [ ] If issues, evaluate accuracy of estimation
- [ ] Decide acceptable accuracy threshold
- [ ] Implement chosen approach

---

## Adding New Decisions

When a new architectural decision needs team input:

1. Create issue with `needs-discussion` label
2. Add section to this page with:
   - Question
   - Options with pros/cons
   - Considerations
   - Space for recommendation
3. Link issue in [[Home]] under relevant phase
