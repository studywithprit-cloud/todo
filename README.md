# Priority Task List

Create tasks with priorities and reminder times, filter the list and clear finished work.

**HTML · JavaScript · Local Storage**

## How it works

The browser stores tasks locally. Completion changes update the displayed list and saved state, while a timer checks for reminders.

## Run locally

Run this command from the project folder, then open [todo.html](http://127.0.0.1:8080/todo.html).

```powershell
python -m http.server 8080 --bind 127.0.0.1
```

## What to check

Add tasks with different priorities, complete one and filter the list. Reload the same URL and confirm the tasks persist.

## Scope and limitations

Reminders depend on the page running. Browser storage is specific to the site and profile and can be cleared.

## Usage notes

Reminders with a due date fire only on that local date at the chosen minute. Keep the tab open. Undo clear restores the last group of cleared tasks until you reload or clear another group. Storage failures display an inline warning.

## Preview notes

Search works within the current filter. Clear the field to show all matching tasks. Bulk actions still affect the entire list.
