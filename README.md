
#Taskwarrior Overdue Relative Recurrence Hook

A lightweight Python hook for Taskwarrior that resets a recurring task's schedule to its completion time—only if the task was completed overdue.
If you complete a recurring task early or on time, Taskwarrior keeps your original schedule intact. If you complete it late, the recurrence countdown restarts from the exact moment you marked it done, preventing a pile-up of missed or immediately due tasks.

#How It Works

By default, Taskwarrior calculates the next due date of a recurring task based on its original scheduled due date.
When you complete a recurring child task (status:completed), this on-modify hook compares the completion timestamp (end) against the original due timestamp:
• Completed On Time / Early (end <= due): The hook does nothing. Taskwarrior schedules the next occurrence using your original anchor date.
• Completed Overdue (end > due): The hook modifies the hidden parent template task (status:recurring), shifting its due anchor to your exact completion timestamp. Taskwarrior's built-in recurrence engine then calculates the next instance starting from that moment.

Requirements

• Taskwarrior (v2.5.0+ or v3.x)
• Python 3

Installation

1. Create the Taskwarrior hooks directory (if it does not already exist):bash
mkdir -p ~/.task/hooks
Use code with caution.
2. Save the hook script to ~/.task/hooks/on-modify.relative-recur:python
#!/usr/bin/env python3
import sys
import json
import subprocess

# Read the original and modified task JSON from Taskwarrior
old_task = json.loads(sys.stdin.readline())
new_task = json.loads(sys.stdin.readline())

# Print the modified task back to stdout so Taskwarrior saves it
print(json.dumps(new_task))

# Check if a recurring child task was just marked "done"
if (
    old_task.get("status") != "completed"
    and new_task.get("status") == "completed"
    and "parent" in new_task
):
    due_time = new_task.get("due")
    end_time = new_task.get("end")

    # Only reset the parent anchor if the task was completed AFTER its due date
    if due_time and end_time and end_time > due_time:
        parent_uuid = new_task["parent"]
        subprocess.run(
            ["task", "rc.hooks=off", "rc.verbose=nothing", parent_uuid, "modify", f"due:{end_time}"],
            check=False
        )

sys.exit(0)
Use code with caution.
3. Make the script executable:bash
chmod +x ~/.task/hooks/on-modify.relative-recur
Use code with caution.
4. Verify installation:
Run task diagnostics in your terminal and check the Hooks section to confirm on-modify.relative-recur is listed as active and executable.

Usage

No custom attributes (UDAs) or special tags are required. Create recurring tasks using standard Taskwarrior syntax:
bash
# Standard recurring task (every 7 days)
task add "Clean kitchen" due:tomorrow recur:7d

# Fractional day intervals (e.g., 14.5 days = 348 hours or ISO-8601)
task add "Water plants" due:2026-12-13T08:00:00 recur:348h
task add "Check filters" due:2026-12-13T08:00:00 recur:P14DT12H
Use code with caution.
Complete tasks normally using task <id> done.

License

MIT License — feel free to use, modify, and distribute.
