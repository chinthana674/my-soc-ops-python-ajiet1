# Soc Ops Workspace Instructions

## Project Overview

**Soc Ops** is a Social Bingo game for in-person mixers, built with FastAPI (Python 3.13+), Jinja2 templates, and HTMX for dynamic interactions. Players find people matching questions to mark squares and get 5 in a row.

## Architecture

```
app/
├── main.py              # FastAPI application & HTMX endpoints
├── game_logic.py        # Bingo board generation & detection
├── game_service.py      # Session management (GameSession)
├── models.py            # Pydantic models (GameState, BingoSquare)
├── data.py              # Question bank
├── templates/           # Jinja2 HTML templates
│   ├── base.html        # Base layout
│   ├── home.html        # Landing page
│   └── components/      # Reusable components (bingo_board, bingo_modal, game_screen, start_screen)
└── static/              # CSS & JS assets
    ├── css/app.css      # Custom utility classes (Tailwind-like)
    └── js/htmx.min.js   # HTMX library

tests/
├── test_api.py          # API endpoint tests
└── test_game_logic.py   # Game logic unit tests
```

## Build and Test

**Install dependencies:**
```bash
uv sync
```

**Run dev server** (with hot reload):
```bash
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Run tests:**
```bash
uv run pytest
```

**Lint code:**
```bash
uv run ruff check .
```

All 25 tests must pass before committing.

## Code Style & Conventions

- **Language:** Python 3.13+
- **Formatter:** Ruff (line-length: 88)
- **Linting rules enabled:**
  - **B** — flake8-bugbear (common bugs like bare except, lambda assignment)
  - **E** — pycodestyle errors (whitespace, indentation)
  - **F** — Pyflakes (undefined names, unused imports, **unused variables F841**)
  - **I** — isort (import sorting)
  - **N** — pep8-naming (function/class naming conventions)
  - **UP** — pyupgrade (type hints modernization)
  - **W** — pycodestyle warnings
- **Type hints:** Required on all function signatures
- **Naming:** snake_case for functions/variables, PascalCase for classes
- **Imports:** Organized alphabetically (ruff I rule)
- **Special handling:** Test files ignore F841 (unused variables allowed for fixtures)

See [ruff configuration](../../pyproject.toml) for exact settings.

## State Management & HTMX

- Server-side state: `GameSession` manages game state
- Persistence: Signed cookies (via itsdangerous)
- Frontend updates: HTMX partial page replacements (no full reloads)
- See `.github/instructions/frontend-design.instructions.md` for UI patterns

## Styling

Custom CSS utilities defined in `app/static/css/app.css` (Tailwind-like conventions):
- Layout: `.flex`, `.grid`, `.items-center`
- Spacing: `.p-4`, `.mb-2`, `.mx-auto`
- Colors: `.bg-accent`, `.bg-marked`, `.text-gray-700`

See `.github/instructions/css-utilities.instructions.md` for details.

## Specialized Agents & Tools

- **TDD Workflow:** `/tdd`, `/tdd-red`, `/tdd-green`, `/tdd-refactor` agents guide test-driven development
- **UI Review:** `/ui-review` agent for design & accessibility feedback
- **Quiz Master:** `/quiz-master` agent for question bank customization
- **Setup:** `/setup` prompt for new dev environment initialization

## Key Files & Patterns

- **Models:** `app/models.py` — Pydantic schemas for type safety
- **Routes:** `app/main.py` — FastAPI endpoints, HTMX request handlers
- **Game Logic:** `app/game_logic.py` — Pure functions for board generation & detection
- **Tests:** Follow pytest conventions, use `TestClient` for API tests

## Important Notes

- **Browser:** Always use a full browser (not VS Code Simple Browser) — HTMX requires proper HTTP handling
- **Hot Reload:** Changes to Python files automatically restart the dev server
- **State Isolation:** Each test should be independent; game state is request-scoped
- **Pre-commit Check:** Run `uv run ruff check . && uv run pytest` before committing
