# To-Do List CLI

A lightweight command-line task manager built with Python that lets you organize, track, and complete daily tasks right from your terminal.

## Features

* **Add & View Tasks:** Quickly add new items and see your numbered task list.
* **Mark as Complete:** Check off finished tasks or remove them from your list.
* **Persistent Storage:** Saves your tasks automatically to a local file so nothing gets lost when you exit.

## How to Run

1. Make sure you have **Python 3** installed.
2. Clone the repo and run the script:
   ```bash
   git clone https://github.com
   cd todo-list-cli
   python main.py
   ```

## Example

```text
--- TO-DO LIST ---
1. [ ] Buy groceries
2. [x] Push Python project to GitHub

Choose an option: (1) Add, (2) Complete, (3) Delete, (4) Quit
> 1
Enter new task: Read a chapter of Python Crash Course
 Task added!
```

## Concepts Used

* Lists and dictionaries
* File handling (`open()`, reading/writing `.txt` or `.json` files)
* `while` loops and `try/except` input validation
