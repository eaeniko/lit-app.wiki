# 3. PIM Features (The Productivity Core)

LIT is built upon a foundation of robust Personal Information Management (PIM) features. The design philosophy is **"ADHD-Friendly"** (minimalist, low-friction) by default, while offering powerful features in advanced modals.

## a) "ADHD-Friendly" / "ADHD-Mode" Philosophy
* **Core UI:** The default UI is intentionally minimal to reduce visual overload and decision fatigue.
* **"ADHD Mode":** Rather than a separate mode, this is a set of *optional settings* users can enable:
    * **Show One Task at a Time:** An option to display only the single most important task on the home screen.
    * **Micro-Rewards:** More frequent visual/audio feedback for completing *sub-tasks*.
    * **Smart Suggestions:** Proactive suggestions (e.g., "This task seems big. Want to break it into sub-tasks?").
    * **Varied Reminders:** More engaging, less "ignorable" reminder styles.

## b) Core Task Management (Updated)
* **CRUD Operations:** Simple, fast creation (e.g., corner FAB) and editing (modals).
* **Sub-Tasks / Checklists:** Tasks can be broken down into smaller, checkable steps. Each sub-task has its own checkbox and completion status.
* **Notes / Observations:** Each task and sub-task has a dedicated notes field.
* **PIM Essentials:**
    * **Due Dates & Scheduling:** Set due dates and "Do Dates" (scheduling).
    * **Reminders (Notifications):** *(New Feature)* Users can set a specific date and time for a task reminder. The app will request OS-level notification permissions to deliver these reminders.
    * **Recurring Tasks:** *(New Feature)* Set tasks to repeat on a flexible schedule (daily, weekly, monthly, specific days).
        * **UI:** A "repeat" icon will be shown on the task card.
        * **Logic:** When a recurring task is completed, the app will automatically clone it (creating a new task entry) and set its next due date based on the defined pattern.
    * **Projects / Tags:** Organize tasks by life area.
* **"Mental Reminders":** Ability to create quick, "floating" notes that aren't full tasks, which can be easily converted later.

## c) Advanced Views & Tools (Updated)
* **Calendar / Agenda View:** A dedicated view (like `taskito`) showing tasks and events on a calendar/timeline for visual planning.
* **Native Calendar Sync (V1.0 Goal):** Read/write capability with the phone's *local* device calendar (which in turn syncs with Google/Apple Calendar) for seamless integration.
* **Task Templates (from `listy`):** Create reusable "Quest Templates" (e.g., "Weekly Review Checklist," "Morning Routine") to add multiple tasks/sub-tasks at once.
* **Task History & Counters:**
    * **Completion Timestamp:** *(New Feature)* The "History" view will show the *exact* date and time a task was completed, not just the day.
    * **Task Counters & Buffs:** The app tracks task consistency (e.g., "Completed 'Study' 7 days in a row!"). This can provide small, passive buffs in the Idle Hub (e.g., "+5% INT skill XP gain this week").
* **Home Screen Widgets (Customizable):** The central home screen area (initially for Idle Hub visuals) will be customizable. Users can choose what to see:
    * Idle Hub Action (Avatar animation)
    * Current Focus Timer
    * Next 3 Tasks
    * Quick-Add Notepad
    * Cozy Room View

## d) Future Goal: AI Assistant (Premium Feature)
* Inspired by `Toki AI`, this is a core **productivity feature** for the `Premium` online plan.
* **Mechanic:** Allows task creation via natural language (text or voice).
* **Example:** "LIT, remind me dentist appointment next Friday at 1 PM" would auto-create the task, set the date/time, add it to the native calendar, and set a reminder.
* **Reason for Premium:** This requires significant cloud processing (Speech-to-Text and LLM APIs) and server costs, making it a key value proposition for the premium tiers.
