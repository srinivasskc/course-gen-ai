# course-gen-ai

Tutorial workspace for learning generative AI tooling.

## Contents

| Path | Description |
| --- | --- |
| `my-first-mcp-server/` | A simple MCP (Model Context Protocol) server for leave management, built with Python and `mcp[cli]`. |

## my-first-mcp-server

An MCP server named **LeaveManager** that uses an in-memory mock database of employee leave records.

### Tools

- `get_leave_balance(employee_id)` – returns the remaining leave days.
- `apply_leave(employee_id, leave_dates)` – deducts the requested days from the balance and records the dates.
- `get_leave_history(employee_id)` – lists previously taken leave dates.

### Resources

- `greeting://{name}` – returns a personalized greeting.

### Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/)

### Run

```bash
cd my-first-mcp-server
uv sync
uv run main.py
```

To inspect the server interactively:

```bash
uv run mcp dev main.py
```

### Sample data

| Employee ID | Balance | History |
| --- | --- | --- |
| `E001` | 18 | 2024-12-25, 2025-01-01 |
| `E002` | 20 | none |

Data is held in memory and resets whenever the server restarts.

## Notes

- `my-first-mcp-server/` has its own `.git` repository and `.gitignore`.
- `my-first-mcp-server/package.json` pulls in `@playwright/mcp` as a dev dependency (`npm install`).
