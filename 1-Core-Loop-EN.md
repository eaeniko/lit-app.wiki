# 1. The Core Loop & Gameplay Mechanics

This section defines how the user interacts with the game and levels up.

## 1.1. The Hybrid Attribute Model (Free)

This model provides a clear starting point without sacrificing personalization.

* **Default Attributes:** The app provides a small (5-7) list of classic, easy-to-understand default attributes (e.g., **Strength, Intelligence, Vigor, Charisma, Focus**).
* **Full Customization:** This list is just a starting point. The user has full control:
    * **Add:** Users can add unlimited custom attributes (e.g., "Piano," "Programming," "Finanças").
    * **Delete:** Users can delete default attributes they don't care about.
    * **Edit:** Users can rename any attribute.

## 1.2. Task Separation: Missions vs. Rituals (Free)

To prevent UI clutter and differentiate task types:

1.  **Missions (Quests):** The main task list. These are one-time tasks (e.g., "Finish project report"). They award more XP.
2.  **Rituais (Habits):** A separate tab/area. These are "infinite" recurring tasks (e.g., "Make the bed," "Meditate"). They award less XP but build consistency.

## 1.3. XP Calculation: Manual Linking (Free)

The user explicitly defines which attributes a task levels up.

When creating/editing a Mission or Ritual, the user will see:
* **Task Name:** "Study 1hr of Python"
* **Difficulty:** Easy (+5 XP), Medium (+10 XP), Hard (+20 XP)
* **[Button: Link Attributes]**
* **Example Link:**
    * Task: "Study 1hr of Python" (+10 XP)
    * Linked Attributes: `[X] Intelligence`, `[X] Programming (Custom)`
* **Calculation:**
    * **Profile XP:** +10 XP (for the main character level)
    * **Attribute XP:** +10 XP applied to "Intelligence"
    * **Attribute XP:** +10 XP applied to "Programming"

## 1.4. Level Progression (Fixed)

The XP required to level up is a **fixed curve** balanced by the developers. It is part of the core open-source code and **not** a configurable "feature."

## 1.5. Automated Inputs (V2.0 Feature)

To deepen the "Life" integration, the app (with user permission) can integrate with device APIs like **Google Fit** and **Apple Health**.

* **Step Counting:** Users can link their "Vigor" attribute (or a custom "Walking" attribute) to their device's step counter.
* **Calculation:** The app can automatically complete a "Ritual" (e.g., "Walk 5,000 steps") or grant bonus XP based on physical activity, further blurring the line between the game and real life.