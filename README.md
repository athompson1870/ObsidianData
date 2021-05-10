# Obsidian Dataview

## Features

- **Query language** — Query your notes with a SQL-like syntax (DQL)
- **Data views** — Tables, lists, task lists, and calendars
- **Inline fields** — Add metadata (YAML frontmatter or inline) and query it
- **JavaScript expressions** — Use JS for custom logic in queries

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) (with npm)

### Setup

```bash
npm install
```

### Build

```bash
npm run build
```

Output is written to the `build` folder. Symlink or copy it into your Obsidian vault's `.obsidian/plugins/dataview/` folder to test.

### Scripts

| Command | Description |
|---------|-------------|
| `npm run build` | Production build |
| `npm run dev` | Watch mode for development |
| `npm run lib` | Build library output (`lib/`) |
| `npm test` | Run tests |
| `npm run format` | Format source with Prettier |
| `npm run check-format` | Check formatting |


