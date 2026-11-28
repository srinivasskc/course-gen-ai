# my-first-mcp-server

An MCP (Model Context Protocol) server named **LeaveManager** that manages employee leave using an in-memory mock database.

## Tools

- `get_leave_balance(employee_id)` – returns the remaining leave days.
- `apply_leave(employee_id, leave_dates)` – deducts the requested days from the balance and records the dates (e.g. `["2025-04-17", "2025-05-01"]`). Fails if the balance is insufficient.
- `get_leave_history(employee_id)` – lists previously taken leave dates.

## Resources

- `greeting://{name}` – returns a personalized greeting.

## Requirements

- Python 3.12+
- [uv](https://docs.astral.sh/uv/)

## Run

```bash
uv sync
uv run main.py
```

To inspect the server interactively:

```bash
uv run mcp dev main.py
```

## Sample data

| Employee ID | Balance | History |
| --- | --- | --- |
| `E001` | 18 | 2024-12-25, 2025-01-01 |
| `E002` | 20 | none |

Data is held in memory and resets whenever the server restarts.

## Optional: Playwright MCP

`package.json` includes `@playwright/mcp` as a dev dependency. Install it with `npm install`.
