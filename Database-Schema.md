<!--
status: implemented
related_issues: [4, 13]
-->

# Database Schema

## Overview

Harvey uses SQLite for local data persistence. The database stores chats, messages, conversation summaries, and global configuration.

**Location**: `~/.local/share/harvey/harvey.db` (recommended)

## Implementation

- Schema definitions live in `src/db/schema.ts` and are applied via `applySchema`.
- Database initialization and directory creation live in `src/db/connection.ts`.

## Entity Relationship

```
┌─────────────────┐       ┌─────────────────┐
│  global_config  │       │     chats       │
│  (singleton)    │       │                 │
└─────────────────┘       └────────┬────────┘
                                   │
                    ┌──────────────┼──────────────┐
                    │              │              │
                    ▼              ▼              ▼
             ┌──────────┐   ┌──────────┐   ┌──────────┐
             │ messages │   │ messages │   │summaries │
             └──────────┘   └──────────┘   └──────────┘
```

## Tables

### chats

Stores chat metadata and anchor information.

```sql
CREATE TABLE chats (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    anchor_prompt TEXT NOT NULL,
    anchor_summary TEXT,
    turn_count INTEGER DEFAULT 0,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);
```

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `title` | TEXT | Display title (auto-generated, regenerates) |
| `anchor_prompt` | TEXT | Full anchor/role definition |
| `anchor_summary` | TEXT | Compressed anchor (~200 tokens) |
| `turn_count` | INTEGER | Current turn number |
| `created_at` | INTEGER | Unix timestamp |
| `updated_at` | INTEGER | Unix timestamp |

### messages

Stores all conversation messages.

```sql
CREATE TABLE messages (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    chat_id INTEGER NOT NULL,
    role TEXT NOT NULL CHECK(role IN ('user', 'assistant', 'system')),
    content TEXT NOT NULL,
    turn_number INTEGER NOT NULL,
    created_at INTEGER NOT NULL,
    FOREIGN KEY (chat_id) REFERENCES chats(id) ON DELETE CASCADE
);
```

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `chat_id` | INTEGER | Foreign key to chats |
| `role` | TEXT | 'user', 'assistant', or 'system' |
| `content` | TEXT | Message content |
| `turn_number` | INTEGER | Which turn this message belongs to |
| `created_at` | INTEGER | Unix timestamp |

**Note on turns**: A "turn" is one user message + one assistant response. Both messages in a turn share the same `turn_number`.

### summaries

Stores generated history summaries.

```sql
CREATE TABLE summaries (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    chat_id INTEGER NOT NULL,
    type TEXT NOT NULL CHECK(type IN ('history')),
    content TEXT NOT NULL,
    generated_at_turn INTEGER NOT NULL,
    created_at INTEGER NOT NULL,
    FOREIGN KEY (chat_id) REFERENCES chats(id) ON DELETE CASCADE
);
```

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Primary key |
| `chat_id` | INTEGER | Foreign key to chats |
| `type` | TEXT | Summary type (currently only 'history') |
| `content` | TEXT | The summary content |
| `generated_at_turn` | INTEGER | Turn when this summary was generated |
| `created_at` | INTEGER | Unix timestamp |

**Note**: Global tone and anchor summaries are stored on their respective tables (`global_config` and `chats`), not here. This table is for history summaries which are regenerated and may have multiple versions.

### global_config

Singleton table for global settings stored in the database.

```sql
CREATE TABLE global_config (
    id INTEGER PRIMARY KEY CHECK(id = 1),
    global_tone TEXT,
    global_tone_summary TEXT,
    updated_at INTEGER NOT NULL
);
```

| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER | Always 1 (singleton) |
| `global_tone` | TEXT | User's global system prompt (nullable) |
| `global_tone_summary` | TEXT | Compressed tone (~100 tokens) |
| `updated_at` | INTEGER | Unix timestamp |

## Indexes

```sql
CREATE INDEX idx_messages_chat_id ON messages(chat_id);
CREATE INDEX idx_messages_turn_number ON messages(chat_id, turn_number);
CREATE INDEX idx_summaries_chat_id ON summaries(chat_id);
CREATE INDEX idx_summaries_chat_type_turn ON summaries(chat_id, type, generated_at_turn);
```

## Common Queries

### Get last N turns for a chat

```sql
SELECT * FROM messages
WHERE chat_id = ?
  AND turn_number > (SELECT MAX(turn_number) - ? FROM messages WHERE chat_id = ?)
ORDER BY turn_number, created_at;
```

### Get latest history summary

```sql
SELECT * FROM summaries
WHERE chat_id = ? AND type = 'history'
ORDER BY generated_at_turn DESC
LIMIT 1;
```

### Get messages since last summary

```sql
SELECT m.* FROM messages m
LEFT JOIN (
    SELECT MAX(generated_at_turn) as last_turn
    FROM summaries
    WHERE chat_id = ? AND type = 'history'
) s ON 1=1
WHERE m.chat_id = ?
  AND m.turn_number > COALESCE(s.last_turn, 0)
ORDER BY m.turn_number, m.created_at;
```

## TypeScript Types

```typescript
interface Chat {
  id: number;
  title: string;
  anchorPrompt: string;
  anchorSummary: string | null;
  turnCount: number;
  createdAt: number;
  updatedAt: number;
}

interface Message {
  id: number;
  chatId: number;
  role: 'user' | 'assistant' | 'system';
  content: string;
  turnNumber: number;
  createdAt: number;
}

interface Summary {
  id: number;
  chatId: number;
  type: 'history';
  content: string;
  generatedAtTurn: number;
  createdAt: number;
}

interface GlobalConfig {
  id: 1;
  globalTone: string | null;
  globalToneSummary: string | null;
  updatedAt: number;
}
```

## Related Issues

- #3 - TypeScript type definitions
- #4 - Database schema implementation
- #11 - Chat repository
- #12 - Message repository
- #13 - Summary repository
- #14 - GlobalConfig repository
