# Todo CLI

A simple command-line todo list application.

## Installation

```bash
git clone <repo-url>
cd todo-app
chmod +x todo
```

## Usage

```bash
./todo add "Buy groceries"    # Add a task
./todo list                    # List all tasks
./todo done 1                  # Mark task 1 as complete
./todo delete 1                # Delete task 1
./todo -h                      # Show help
```

## Options

- `add <task>` - Add a new task
- `list` - List all tasks
- `done <n>` - Mark task n as complete
- `delete <n>` - Delete task n
- `-h, --help` - Show help message

## Data Storage

Tasks are stored in `~/.todo_list.json`.
