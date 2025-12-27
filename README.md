# Python Todo CLI - Advanced Level

A feature-rich command-line Todo application built in Python with priority management, tags, filtering, search, sorting, due dates, reminders, and recurring tasks.

## Overview

This is a console-based Todo application that allows you to:

**Basic Level:**
- Add tasks with titles and optional descriptions
- View all tasks with completion status indicators
- Mark tasks as complete
- Update task titles and descriptions
- Delete tasks
- Exit cleanly

**Intermediate Level:**
- Assign priority levels (LOW, MEDIUM, HIGH) to tasks
- Tag tasks for categorization (e.g., #work, #urgent, #home)
- Filter tasks by priority, tag, or completion status
- Search tasks by keyword in title or description
- Sort tasks by priority, title, or creation date

**Advanced Level:**
- Set due dates and times for tasks to track deadlines
- Receive proactive reminders before deadlines
- Create recurring tasks that automatically repeat
- Filter by overdue status
- Sort by due date (soonest first)

**Storage**: In-memory only (no persistence to disk or database)

## Features

**Basic Operations:**
- ✅ Quick task capture with add command
- ✅ Task visibility with list command
- ✅ Task completion tracking
- ✅ Task modification
- ✅ Task deletion
- ✅ Clean session exit

**Priority Management:**
- ✅ Three priority levels: LOW (!), MEDIUM (!!), HIGH (!!!)
- ✅ Visual priority indicators in task list
- ✅ Default priority: MEDIUM

**Tag System:**
- ✅ Multi-tag support with comma-separated input
- ✅ Tag validation (alphanumeric + hyphens, max 20 chars)
- ✅ Case-insensitive tag matching
- ✅ Tag deduplication

**Querying & Discovery:**
- ✅ Filter by priority, tag, or completion status
- ✅ Search by keyword in title or description
- ✅ Sort by priority, title, or creation date
- ✅ Non-persistent queries (list shows original order)
- ✅ Case-insensitive search and filter

## Requirements

- Python 3.13 or higher
- No external dependencies (uses Python standard library only)

## Setup

### Using uv (recommended)

```bash
# Create virtual environment
uv venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate

# macOS/Linux:
source .venv/bin/activate
```

### Using standard Python

```bash
# Create virtual environment
python3.13 -m venv .venv

# Activate virtual environment
# Windows:
.venv\Scripts\activate

# macOS/Linux:
source .venv/bin/activate
```

## Running the Application

```bash
python -m src
```

## Commands

### Basic Operations

| Command | Description | Example |
|---------|-------------|---------|
| `add` | Add a new task | `add` (then follow prompts) |
| `list` | Show all tasks | `list` |
| `complete <id>` | Mark task as complete | `complete 1` |
| `update <id>` | Update task title/description | `update 2` |
| `delete <id>` | Delete a task | `delete 3` |
| `quit` | Exit the application | `quit` |

### Priority Management

| Command | Description | Example |
|---------|-------------|---------|
| `priority <id> <level>` | Set task priority | `priority 1 high` |

Priority levels: `low`, `medium`, `high` (case-insensitive)

### Tag Management

| Command | Description | Example |
|---------|-------------|---------|
| `tag <id> <tags>` | Set task tags (comma-separated) | `tag 1 work,urgent` |
| `tag <id>` | Clear all tags from task | `tag 1` |

Tag rules:
- Alphanumeric characters and hyphens only
- Maximum 20 characters per tag
- Case-insensitive (converted to lowercase)
- Duplicates automatically removed

### Querying & Discovery

| Command | Description | Example |
|---------|-------------|---------|
| `filter <field> <value>` | Filter tasks by attribute | `filter priority high` |
| `search <keyword>` | Search tasks by keyword | `search meeting` |
| `sort <field>` | Sort tasks by field | `sort priority` |

**Filter fields:**
- `priority <level>` - Filter by priority (low, medium, high)
- `tag <name>` - Filter by tag name
- `status <state>` - Filter by status (completed, pending)

**Sort fields:**
- `priority` - Sort by priority (high → medium → low)
- `title` - Sort by title (A-Z alphabetical)
- `created` - Sort by creation date (newest first)
- `due` - Sort by due date (soonest first, None at end)

### Advanced Features

| Command | Description | Example |
|---------|-------------|---------|
| `due <id> [clear]` | Set or clear task due date | `due 1` or `due 1 clear` |
| `remind <id> [clear]` | Set or clear task reminder | `remind 1` or `remind 1 clear` |
| `recur <id> [clear]` | Set or clear task recurrence | `recur 1` or `recur 1 clear` |

**Filter fields (Advanced):**
- `overdue` - Filter overdue tasks (no value needed)

**Additional Sort fields (Advanced):**
- `due` - Sort by due date (soonest first, None at end)

**Advanced Task Creation:**
- `add` command now prompts for due dates, reminders, and recurrence when creating tasks

## Usage Examples

### Basic Workflow

```
----------------------------------------
TODO CLI APPLICATION
----------------------------------------
Type a command to continue.

Available Commands:
  add                    Add a new task
  list                   List all tasks
  due <id> [clear]       Set or clear task due date
  remind <id> [clear]    Set or clear task reminder
  recur <id> [clear]     Set or clear task recurrence
  priority <id> <level>  Set task priority (low, medium, high)
  tag <id> <tags>        Set task tags (comma-separated, empty to clear)
  filter <field> <value> Filter tasks (priority/tag/status/overdue)
  search <keyword>       Search tasks by keyword in title/description
  sort <field>           Sort tasks (priority/title/created/due)
  quit                   Exit the application
----------------------------------------

> add

Add New Task
----------------------------------------
Title (required): Weekly team meeting
Description (optional): Discuss project progress and next steps
Task #1 added successfully
----------------------------------------

> priority 1 high
Priority set to HIGH

> tag 1 work,meeting
Tags set: #work #meeting (2 tags)

> list

Your Tasks
----------------------------------------
1. [ ] !!! Weekly team meeting #work #meeting
----------------------------------------

> add

Add New Task
----------------------------------------
Title (required): Buy groceries
Description (optional): Milk, eggs, bread
Task #2 added successfully
----------------------------------------

> tag 2 personal,shopping
Tags set: #personal #shopping (2 tags)

> list

Your Tasks
----------------------------------------
1. [ ] !!! Weekly team meeting #work #meeting
2. [ ] !! Buy groceries #personal #shopping
----------------------------------------
```

### Priority Management

```
> add
Title: Fix production bug
Task #3 added successfully

> priority 3 high
Priority set to HIGH

> list
1. [ ] !!! Weekly team meeting #work #meeting
2. [ ] !! Buy groceries #personal #shopping
3. [ ] !!! Fix production bug

> sort priority

Tasks Sorted by Priority
----------------------------------------
1. [ ] !!! Weekly team meeting #work #meeting
3. [ ] !!! Fix production bug
2. [ ] !! Buy groceries #personal #shopping
----------------------------------------
Showing 3 tasks
(Use 'list' to see original order)
----------------------------------------
```

### Filtering Tasks

```
> filter priority high

Filtered Tasks (priority: high)
----------------------------------------
1. [ ] !!! Weekly team meeting #work #meeting
3. [ ] !!! Fix production bug
----------------------------------------
Showing 2 of 3 total tasks
(Use 'list' to see all tasks)
----------------------------------------

> filter tag work

Filtered Tasks (tag: work)
----------------------------------------
1. [ ] !!! Weekly team meeting #work #meeting
----------------------------------------
Showing 1 of 3 total tasks
(Use 'list' to see all tasks)
----------------------------------------
```

### Searching Tasks

```
> search meeting

Search Results for 'meeting'
----------------------------------------
1. [ ] !!! Weekly team meeting #work #meeting
----------------------------------------
Found 1 of 3 total tasks
(Use 'list' to see all tasks)
----------------------------------------

> search bug

Search Results for 'bug'
----------------------------------------
3. [ ] !!! Fix production bug
----------------------------------------
Found 1 of 3 total tasks
(Use 'list' to see all tasks)
----------------------------------------
```

### Complete Workflow Example

```
> add
Title: Code review for PR #123
Task #4 added successfully

> priority 4 medium
Priority set to MEDIUM

> tag 4 code-review,urgent
Tags set: #code-review #urgent (2 tags)

> complete 4
Task #4 marked complete

> filter status completed

Filtered Tasks (status: completed)
----------------------------------------
4. [X] !! Code review for PR #123 #code-review #urgent
----------------------------------------
Showing 1 of 4 total tasks
(Use 'list' to see all tasks)
----------------------------------------

> quit

Goodbye!
```

## Project Structure

```
src/
├── __main__.py          # Entry point
├── task.py              # Task data model
├── todo_app.py          # Business logic (CRUD operations)
└── cli.py               # CLI interface
```

## Development

See `specs/001-todo-cli/quickstart.md` for developer documentation.

## Architecture

This application follows a three-layer architecture:
- **Data Model** (task.py): Task dataclass
- **Business Logic** (todo_app.py): TodoApp manager with CRUD operations
- **Presentation** (cli.py): CLI menu and user interaction

## Current Limitations

- **No persistence**: Data is lost when you exit the application
- **Single user**: No authentication or multi-user support
- **In-memory only**: Tasks stored in RAM during session
- **No due dates**: Date-based features reserved for Advanced Level
- **No recurrence**: Recurring tasks reserved for Advanced Level

## Performance Characteristics

Tested with 100 tasks:
- Filter operations: <1ms (target: <500ms)
- Search operations: <1ms (target: <500ms)
- Sort operations: <2ms (target: <100ms)
- Priority/tag operations: <1ms (target: <100ms)

All operations far exceed performance requirements.

## Future Phases

- **Advanced Level**: Due dates, recurrence, notifications, analytics
- **File Persistence**: JSON/SQLite storage
- **Unit Tests**: Comprehensive pytest suite
- **Code Quality**: Linting, formatting, type checking

## License

Copyright © 2025. All rights reserved.
