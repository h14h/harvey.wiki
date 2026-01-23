<!--
status: implemented
related_issues: [5]
-->

# Configuration

## Overview

Harvey uses two configuration sources:

1. **File config** (`~/.config/harvey/config.json`) - User settings like API keys
2. **Database config** (`global_config` table) - Runtime state like global tone

## File Configuration

### Location

```
~/.config/harvey/config.json
```

On first run, Harvey creates this file with defaults if it doesn't exist.

### Schema

```typescript
interface AppConfig {
  openai_api_key: string;
  turn_frequency: number;
}
```

### Options

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `openai_api_key` | string | `""` | OpenAI API key for chat completions |
| `turn_frequency` | number | `6` | Turns between summary/title regeneration |

### Example

```json
{
  "openai_api_key": "sk-...",
  "turn_frequency": 6
}
```

### Validation Rules

- `openai_api_key`: Must be non-empty string to use chat features
- `turn_frequency`: Must be positive integer, minimum 1

## Database Configuration

Global tone settings are stored in the `global_config` table, not the file. This is because:

- Global tone can be large (full system prompt)
- It has an associated summary that regenerates
- It's managed through the UI, not manually edited

See [[Database-Schema#global_config]] for table structure.

## Config Manager Implementation

### Reading Config

```typescript
import { homedir } from "os";
import { join } from "path";

const CONFIG_PATH = join(homedir(), ".config", "harvey", "config.json");

async function loadConfig(): Promise<AppConfig> {
  const file = Bun.file(CONFIG_PATH);

  if (!(await file.exists())) {
    return initConfig();
  }

  const data = await file.json();
  return validateConfig(data);
}
```

### Writing Config

```typescript
async function saveConfig(config: AppConfig): Promise<void> {
  // Ensure directory exists
  const dir = join(homedir(), ".config", "harvey");
  await Bun.write(
    join(dir, ".keep"),
    ""
  ); // Creates dir if needed

  await Bun.write(
    CONFIG_PATH,
    JSON.stringify(config, null, 2)
  );
}
```

### First Run Initialization

```typescript
async function initConfig(): Promise<AppConfig> {
  const defaults: AppConfig = {
    openai_api_key: "",
    turn_frequency: 6,
  };

  await saveConfig(defaults);
  return defaults;
}
```

### Validation

```typescript
function validateConfig(data: unknown): AppConfig {
  if (typeof data !== "object" || data === null) {
    throw new ConfigError("Config must be an object");
  }

  const config = data as Record<string, unknown>;

  if (typeof config.openai_api_key !== "string") {
    throw new ConfigError("openai_api_key must be a string");
  }

  if (typeof config.turn_frequency !== "number" ||
      config.turn_frequency < 1 ||
      !Number.isInteger(config.turn_frequency)) {
    throw new ConfigError("turn_frequency must be a positive integer");
  }

  return {
    openai_api_key: config.openai_api_key,
    turn_frequency: config.turn_frequency,
  };
}
```

## Error Handling

| Error | User Message | Recovery |
|-------|--------------|----------|
| Config file missing | Created default config | Auto-create |
| Invalid JSON | "Config file is corrupted" | Show path, suggest fix |
| Missing API key | "OpenAI API key not configured" | Prompt for key |
| Invalid values | "Invalid config: {field}" | Show expected format |

## Environment Variables

Bun automatically loads `.env` files. You can override config values:

```bash
# .env (optional, for development)
OPENAI_API_KEY=sk-...
```

Priority order:
1. Environment variable (if set)
2. Config file value
3. Default value

```typescript
function getApiKey(config: AppConfig): string {
  return Bun.env.OPENAI_API_KEY || config.openai_api_key;
}
```

## Related Issues

- #5 - Config file management system
