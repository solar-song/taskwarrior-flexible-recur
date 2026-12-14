
# Taskwarrior Overdue Flexible Recurrence Hook

A lightweight Python hook for Taskwarrior that resets a recurring task's schedule to its completion time—only if the task was completed overdue.
If you complete a recurring task early or on time, Taskwarrior keeps your original schedule intact. If you complete it late, the recurrence countdown restarts from the exact moment you marked it done, preventing a pile-up of missed or immediately due tasks.

## The problem with rigid recurrence

By default, Taskwarrior calculates the next occurrence of a recurring task from its original due date. Miss a weekly task by ten days, and the next one can show up already overdue. Miss a few cycles, and you can end up with a pile of tasks that are due right now, all at once. That's not a plan. That's a backlog pretending to be a schedule.


## What this hook does

The hook looks at a recurring task in two situations: while it's still open after its due date, and when you finally mark it complete. It handles three cases:

• **Done on time (or early):** Nothing changes. Taskwarrior keeps your original rhythm.

• **Overdue and still open:** The next occurrence is held back. Instead of a second copy piling up behind the first, there's just the one task waiting for you.

• **Done late:** The countdown restarts from the exact moment you marked it complete, and the upcoming occurrences shift to match.

So if your "water the plants" task was due Monday and you finally get to it Thursday, the next watering is scheduled from Thursday. You don't inherit three days of guilt in the form of an instantly overdue task. You just start again from where you are.



## Requirements

• Taskwarrior (v2.5.0+ or v3.x)
• Python 3

## Installation

1. **Create the Taskwarrior hooks directory** (if it does not already exist):
```bash
mkdir -p ~/.task/hooks
```

2. **Save the hook script** to `~/.task/hooks/on-modify.flexible-recur`. if the `hooks` folder doesn't exist, create the folder first.

3. **Make the script executable:**
```bash
chmod +x ~/.task/hooks/on-modify.flexible-recur
```
4. **Verify installation:**
 ```bash
   task diagnostics
```

## Usage

No custom attributes (UDAs) or special tags are required. Create recurring tasks using standard Taskwarrior syntax:

```bash
# Standard recurring task (every 7 days)
task add "Clean kitchen" due:tomorrow recur:7d

# Fractional day intervals (e.g., 14.5 days = 348 hours or ISO-8601)
task add "Water plants" due:2026-12-13T08:00:00 recur:348h
task add "Check filters" due:2026-12-13T08:00:00 recur:P14DT12H
```
Complete tasks normally using `task <id> done`.


## How It Works

By default, Taskwarrior schedules a recurring task's next instance from the original due date. This hook changes that for tasks you finish late. It runs when you modify or complete a child task (one with a `parent`) and handles three cases:

• **Completed on time or early (end <= due):** The hook does nothing. Taskwarrior schedules the next occurrence from your original anchor date.

• **Overdue and still open:** When you modify an overdue instance that isn't finished, the hook sets until on the hidden parent template to that instance's due date. Taskwarrior stops generating new occurrences past until, so only the overdue task remains. If the parent already has an until set by you, the hook leaves it alone.

• **Completed late (end > due):**
1. The hook removes the until hold, but only if the hook set it.
2. Moves the parent template's due to your exact completion timestamp.
3. Moves each pending occurrence to the completion time plus one recurrence period (for example, weekly or P7D), keeping their order.

Taskwarrior then continues the schedule from the completion time instead of your original anchor date.

**Notes:**

The hook only runs when a task is modified or completed. If an instance becomes overdue and you never touch it, no hold is placed.
Supported recur values include shorthand (daily, weekly, monthly, quarterly, annual), counted units (2weeks, 3days, 2months), and ISO durations (P7D, P1M). Unsupported values produce a warning on stderr



