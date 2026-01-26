<!--
status: implemented
related_issues: [42, 43, 44, 45, 46, 47, 48, 50, 51, 52]
-->

# TUI Refactor

Replaced the Ink/React-based TUI with a minimal custom implementation using direct ANSI escape codes.

## Motivation

The previous Ink-based implementation accumulated significant technical debt:

- **Modal duplication**: 50+ lines of identical input handling across 3 modal components
- **Focus management**: Same focus area array hardcoded in 3 different places
- **Double-dispatch bugs**: Actions fire twice due to distributed focus handling
- **Fragile escape sequences**: Terminal-specific workarounds for Ctrl+Enter
- **Tight coupling**: Input handling, state, and rendering are intertwined

See [Keybinds](Keybinds) for the current keybind specification (which will be preserved).

## Goals

1. **Simplicity**: Direct ANSI rendering, no React dependency
2. **Testability**: Pure functions for input parsing, state transitions, and rendering
3. **Reliability**: Vim-style keybindings that work consistently
4. **Minimal scope**: Chat basics only (create chat, send message, view streaming response)

## Architecture

```
src/tui/
├── types.ts              # All type definitions
├── input/
│   ├── parser.ts         # Raw stdin bytes → InputEvent
│   ├── keybinds.ts       # Keybinding definitions + resolution
│   └── *.test.ts
├── state/
│   ├── reducer.ts        # Pure state transition function
│   └── *.test.ts
├── render/
│   ├── ansi.ts           # ANSI escape code utilities
│   ├── layout.ts         # Screen region calculations
│   ├── renderer.ts       # State → ANSI string
│   └── *.test.ts
├── loop.ts               # Main event loop
└── index.ts              # Entry point + service integration
```

### Key Design Decisions

| Aspect | Current (Ink) | New (Custom) |
|--------|---------------|--------------|
| Rendering | React components via Ink | Direct ANSI strings |
| State | React Context + useReducer | Plain object + pure reducer |
| Input | Ink's useInput + StdinHandler | Raw stdin parsing |
| Testing | Requires React test renderer | Pure function tests |
| Dependencies | ink, react, react-reconciler | None (uses Node's built-in tty) |

### Data Flow

```
stdin bytes
    │
    ▼
┌─────────────────┐
│  parseInput()   │ ◄── Raw bytes → InputEvent
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ resolveKeybind()│ ◄── InputEvent → Actions + Commands
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   reducer()     │ ◄── State + Action → New State
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   render()      │ ◄── State → ANSI string
└────────┬────────┘
         │
         ▼
    stdout.write()
```

## State Shape

```typescript
interface TuiState {
  mode: "normal" | "insert";
  focus: "chat-list" | "messages" | "input";
  showHelp: boolean;
  chats: Array<{ id: number; title: string }>;
  selectedChatIndex: number;
  messages: Array<{ id: number; role: "user" | "assistant"; content: string }>;
  messageScrollOffset: number;
  inputBuffer: string;
  cursorPosition: number;
  streaming: { active: boolean; content: string; chatId: number | null };
  error: string | null;
  screenSize: { rows: number; cols: number };
}
```

## Screen Layout

```
┌────────────────────────────────────────────────────────┐
│ [NORMAL]  Focus: chat-list              Streaming...   │ ◄── Status Bar
├────────────┬───────────────────────────────────────────┤
│ ╭─ Chats ─╮│ ╭─ Messages ──────────────────────────╮  │
│ │> Chat 1 ││ │ You:                                │  │
│ │  Chat 2 ││ │ Hello, how are you?                 │  │
│ │  Chat 3 ││ │                                     │  │
│ │         ││ │ AI:                                 │  │
│ │         ││ │ I'm doing well, thanks for asking!  │  │
│ ╰─────────╯│ ╰─────────────────────────────────────╯  │
├────────────┴───────────────────────────────────────────┤
│ ╭──────────────────────────────────────────────────╮  │
│ │ > Type your message here...                      │  │ ◄── Input Area
│ ╰──────────────────────────────────────────────────╯  │
└────────────────────────────────────────────────────────┘
```

## Rendering Notes

- Streaming assistant content wraps to the messages panel width, preferring word boundaries and indenting continuation lines to align with the message label.

## Keybindings

Preserved from current implementation. See [Keybinds](Keybinds).

### Normal Mode
- `q` - Quit
- `?` - Show help overlay
- `j/k` or arrows - Navigate chats
- `i/a` - Enter insert mode
- `h/l` - Switch focus areas
- `Tab` - Cycle focus
- `gg/G` - Go to top/bottom

### Insert Mode
- `Escape` - Exit to normal mode
- `Enter` - Send message
- `Ctrl+Enter` - Newline
- `Backspace` - Delete character
- `Ctrl+W` - Delete word
- `Ctrl+U` - Clear input

## Testing Strategy

Each module is unit testable without I/O:

| Module | Test Approach |
|--------|---------------|
| Input parser | Feed byte buffers (including multi-event buffers), verify InputEvent sequence |
| Keybinds | Call resolveKeybind, verify actions/commands |
| Reducer | Apply actions to state, verify new state |
| Layout | Calculate for screen sizes, verify regions |
| Renderer | Render states, search for expected substrings |

Integration test: Create mock stdin/stdout, run loop, verify behavior.

## Implementation Phases

1. **Core Types and Input Parser** - Type definitions, stdin byte parsing (implemented)
2. **State Reducer** - Pure state transition function (implemented)
3. **Keybind Resolution** - Map keys to actions/commands (implemented)
4. **ANSI Utilities and Layout** - Escape codes, screen regions (implemented)
5. **Renderer** - State to ANSI output (implemented)
6. **Main Loop and Integration** - Wire everything together (implemented: `src/tui/loop.ts`, `src/tui/index.ts`)
7. **Cleanup** - Remove old Ink-based code (implemented)

## Files Affected

### Create
- `src/tui/` directory with all modules

### Deleted
- `src/ui/` directory (app.tsx, components/, keybinds/, store/, hooks/)

### Preserve
- `src/services/` (openai.ts, context.ts, tokens.ts, summarization.ts)
- `src/db/` (all repositories)
- `src/config/` (manager.ts)
- `src/types/` (index.ts)
- `src/utils/` (errors.ts)

## Related Pages

- [Keybinds](Keybinds) - Current keybind specification
- [Architecture](Architecture) - Overall system design
- [Testing](Testing) - Testing patterns and conventions
- [Technology-Stack](Technology-Stack) - Tech decisions
