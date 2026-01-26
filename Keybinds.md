<!--
status: partial
related_issues: [17, 50, 51, 52, 55, 56]
-->

# Keybinds

Harvey uses vim-inspired keyboard navigation with modal editing.

## Modes

| Mode | Description | Indicator |
|------|-------------|-----------|
| **Normal** | Navigation and commands | `[NORMAL]` |
| **Insert** | Text input | `[INSERT]` |

## Normal Mode

Default mode. Used for navigation and issuing commands.

### Navigation

| Key | Action |
|-----|--------|
| `j` / `↓` | Move down in list |
| `k` / `↑` | Move up in list |
| `gg` | Go to top of list |
| `G` | Go to bottom of list |
| `Ctrl+d` | Scroll down half page |
| `Ctrl+u` | Scroll up half page |

### Chat Management

| Key | Action |
|-----|--------|
| `Enter` | Select/open chat |
| `n` | New chat |
| `d` | Delete chat (with confirmation) |
| `/` | Search chats (opens fzf) |

When the chat list is empty, the UI shows a centered hint like "No chats yet / Press n to create one".

### Mode Switching

| Key | Action |
|-----|--------|
| `i` | Enter insert mode (focus input) |
| `a` | Enter insert mode at end |
| `:` | Command mode (future) |

### Settings

| Key | Action |
|-----|--------|
| `t` | Edit global tone |
| `a` | Edit chat anchor (when in chat) |

### Application

| Key | Action |
|-----|--------|
| `q` | Quit application |
| `?` | Show help |
| `Esc` | Toggle help overlay |
| `Ctrl+l` | Redraw screen |

The help overlay is centered and lists all keybindings. Press `?` or `Esc` to dismiss it.
On small terminals it scales to fit and still shows the dismiss hint.
The overlay includes the `n` keybind for creating a new chat.

## Insert Mode

Text input mode. Activated when typing messages.

| Key | Action |
|-----|--------|
| `Esc` | Return to normal mode |
| `Ctrl+c` | Cancel / return to normal mode |
| `Enter` | Send message |
| `Ctrl+Enter` | Newline (multi-line input) |
| `Backspace` | Delete character |
| `Ctrl+w` | Delete word |
| `Ctrl+u` | Clear line |

## Message View (when focused)

| Key | Action |
|-----|--------|
| `j` / `↓` | Scroll down |
| `k` / `↑` | Scroll up |
| `gg` | Scroll to top |
| `G` | Scroll to bottom |
| `y` | Copy message (future) |

## Multi-Key Sequences

Some commands use multiple keystrokes:

| Sequence | Action |
|----------|--------|
| `gg` | Go to top |
| `dd` | Delete chat (with confirmation) |

### Implementation

```typescript
type KeySequence = string[];

const sequences: Map<string, () => void> = new Map([
  ["g,g", goToTop],
  ["d,d", deleteWithConfirm],
]);

let buffer: string[] = [];
let timeout: Timer | null = null;

function handleKey(key: string) {
  buffer.push(key);

  // Check for complete sequence
  const seq = buffer.join(",");
  if (sequences.has(seq)) {
    sequences.get(seq)!();
    buffer = [];
    return;
  }

  // Check for potential sequence
  const potential = [...sequences.keys()].some(s => s.startsWith(seq));
  if (potential) {
    // Wait for more keys
    timeout = setTimeout(() => {
      // Timeout - treat as individual keys
      buffer = [];
    }, 500);
    return;
  }

  // No sequence - handle single key
  handleSingleKey(buffer[0]);
  buffer = [];
}
```

## Focus Areas

The UI has distinct focus areas:

```
┌─────────────┬──────────────────────────────┐
│             │                              │
│  Chat List  │      Message View            │
│  (focus 1)  │      (focus 2)               │
│             │                              │
├─────────────┴──────────────────────────────┤
│              Input Area (focus 3)          │
└────────────────────────────────────────────┘
```

### Focus Navigation

| Key | Action |
|-----|--------|
| `Tab` | Cycle focus forward |
| `Shift+Tab` | Cycle focus backward |
| `h` | Focus left (chat list) |
| `l` | Focus right (message view) |

## Customization (Future)

Future versions may support keybind customization in config:

```json
{
  "keybinds": {
    "quit": "q",
    "newChat": "n",
    "search": "/"
  }
}
```

## Related Issues

- #17 - Implement vim keybinds
- #15 - TUI framework choice (affects implementation)
