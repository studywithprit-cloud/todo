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
