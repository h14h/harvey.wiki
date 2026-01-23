<!--
status: partial
related_issues: [7, 9, 10]
-->

# Architecture

## Overview

Harvey maintains long-running conversations by intelligently managing context through automatic summarization. Instead of sending the entire conversation history with each API call, Harvey compresses older context into summaries while preserving recent messages in full.

## Context Assembly

Each API call to OpenAI includes messages in this exact order:

Implementation lives in `src/services/context.ts`.

```
┌─────────────────────────────────────────────────────────┐
│ 1. System: Global Tone Summary        (~100 tokens)     │
├─────────────────────────────────────────────────────────┤
│ 2. System: Chat Anchor Summary        (~200 tokens)     │
├─────────────────────────────────────────────────────────┤
│ 3. System: History Summary            (~400 tokens)     │
├─────────────────────────────────────────────────────────┤
│ 4. Last 4 Turns (8 messages)          (variable)        │
│    - User message                                       │
│    - Assistant response                                 │
│    - User message                                       │
│    - Assistant response                                 │
│    - ... (4 turns total)                                │
├─────────────────────────────────────────────────────────┤
│ 5. Current User Message                                 │
└─────────────────────────────────────────────────────────┘
```

### Context Components

| Component | Token Target | Source | Purpose |
|-----------|--------------|--------|---------|
| Global Tone | ~100 | `global_config.global_tone_summary` | User's overall persona/style preferences |
| Anchor | ~200 | `chats.anchor_summary` | This chat's role/purpose definition |
| History | ~400 | `summaries.content` | Compressed older conversation |
| Recent | Variable | `messages` (last 4 turns) | Full recent context |

## Summarization Strategy

Implementation lives in `src/services/summarization.ts`. Title generation lives in
`src/services/titles.ts`.

### When Summaries Regenerate

Summaries regenerate every **N turns** (configurable, default: 6).

```
Turn 1-5:  Use existing summaries
Turn 6:    Regenerate all summaries + title
Turn 7-11: Use existing summaries
Turn 12:   Regenerate all summaries + title
...
```

### What Gets Summarized

| Type | Input | Output |
|------|-------|--------|
| Global Tone | User's full global tone prompt | ~100 token summary |
| Anchor | Chat's full anchor prompt | ~200 token summary |
| History | Previous history summary + messages since last summary | ~400 token summary |

### History Summarization Flow

```
Initial state (no history):
  └── History summary = null

After turn 6:
  └── Summarize messages 1-6 → History summary v1

After turn 12:
  └── Summarize (History v1 + messages 7-12) → History summary v2

After turn 18:
  └── Summarize (History v2 + messages 13-18) → History summary v3
```

## Data Flow

### Sending a Message

```
User types message
        │
        ▼
┌───────────────────┐
│ Assemble Context  │ ◄── Fetch summaries + last 4 turns
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Call OpenAI API   │ ◄── Stream response
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Save Messages     │ ◄── User msg + Assistant response
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Increment Turn    │
└─────────┬─────────┘
          │
          ▼
    Turn % N == 0?
       │      │
      Yes     No
       │      │
       ▼      └──► Done
┌───────────────────┐
│ Regenerate        │
│ Summaries + Title │
└───────────────────┘
```

### Creating a Chat

```
User provides anchor prompt
        │
        ▼
┌───────────────────┐
│ Generate Title    │ ◄── From anchor prompt
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Generate Anchor   │
│ Summary           │
└─────────┬─────────┘
          │
          ▼
┌───────────────────┐
│ Save Chat         │ ◄── title, anchor_prompt, anchor_summary
└───────────────────┘
```

## Key Design Decisions

### Why Summaries Instead of Full History?

- **Token limits**: Models have context windows; we can't send everything
- **Cost**: More tokens = higher API costs
- **Relevance**: Older context is often less relevant than recent messages
- **Focus**: Summaries help the model stay on-topic

### Why Store Summaries in the Database?

- **Avoid re-summarizing**: Expensive API calls on every message
- **Consistency**: Same summary used until regeneration
- **Debugging**: Can inspect what the model "remembers"

### Why 4 Turns for Recent Context?

- Balances recency vs. token budget
- 4 turns typically captures immediate conversation thread
- Older context is preserved in history summary

## Related Issues

- #7 - Context assembly implementation
- #9 - Summarization service
- #10 - Title generation
- #8 - Token counting utility (js-tiktoken)
