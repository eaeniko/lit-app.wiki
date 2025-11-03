# 1. The Core Loop & Gameplay Mechanics

This section defines how the user interacts with the game and levels up.

## 1.0. User Onboarding (Optional)

Upon first launch (for either Offline or Online profiles), the user will be offered an optional, skippable onboarding questionnaire.

* **Goal:** To help the user set up their profile and understand their personal goals.
* **Questions:** The app will ask high-level, non-invasive questions:
    * "What area of your life do you want to improve?" (e.g., [Physical Health], [Mental Focus], [Learn a Skill], [Career]).
    * "Do you have a specific goal in mind?" (e.g., [Lose Weight], [Read 12 books], [Code 10 hours/week]).
    * "How do you prefer to be motivated?" ([Gentle reminders], [Competitive challenges], [Supportive groups]).
* **Privacy:** (See `9-User-Communication-EN`). The app must be transparent about how this data is used.
* **Result (Free):** Based on the answers, the app will pre-populate the user's "Default Attributes" (e.g., adding "Reading" or "Fitness") and suggest a few starting "Rituals" or "Missions."
* **Result (Online):** This provides the *initial dataset* for the "AI Difficulty Bonus," allowing the AI to learn the user's personal context from day one.

## 1.1. The Hybrid Attribute Model (Free)

This model provides a clear starting point without sacrificing personalization.

* **Default Attributes:** The app provides a small (5-7) list of classic, easy-to-understand default attributes (e.g., **Strength, Intelligence, Vigor, Charisma, Focus**).
* **Full Customization:** This list is just a starting point. The user has full control:
    * **Add:** Users can add unlimited custom attributes (e.g., "Piano," "Programming," "Finanças").
    * **Delete:** Users can delete default attributes they don't care about.
    * **Edit:** Users can rename any attribute.

## 1.2. Task Separation: Missions, Rituals, & Notes

To prevent UI clutter and differentiate task types:

1.  **Missions (Tasks):** The main task list. These are one-time tasks (e.g., "Finish project report").
2.  **Sub-Missions (Subtasks):** Child tasks belonging to a Mission.
3.  **Rituais (Habits / Dailies):** (Logic to be defined, but will follow a similar XP pattern).
4.  **Notes (Knowledge):** A separate system for logging thoughts or ideas.

## 1.2.1. Special Mission Type: Media Log (MAL/Skoob Feature)

To capture "hobbyist" users, we will integrate media tracking directly into the Mission system.

* **Free Implementation (Manual):**
    * A user can manually create a `Mission` (e.g., "Read Dune").
    * They can manually link this to their "Reading" attribute.
    * Upon completion, they get the standard XP, and the task moves to their "Completed" list. This is the base, functional version.

* **Premium Implementation (API-Powered "Logbook"):**
    * When creating a Mission, Online users will see a new button: **"Find Media"**.
    * This allows them to search 3rd-party databases (e.g., Google Books, TheMovieDB, MAL API).
    * The app pulls metadata (cover art, synopsis, author).
    * When this special "Media Mission" is completed, it grants the linked XP and is also added to a new, filterable **"Media Logbook"** tab on their profile (creating the `Skoob/MyAnimeList` experience).

## 1.2.2. Special Mission Type: Task Templates (The Social Bridge)

This is the core mechanic bridging organized (Group A) and disorganized (Group B) users.

* **Creating a Template (Group A):**
    * An organized user creates a complex `Mission` (e.g., "Learn Python Basics") with many `Sub-Missions` (e.g., "Setup Environment," "Learn Variables," "Do 10 exercises").
    * In the Mission's options, they can select **"Publish as Template."**
    * This creates a "Template" item, which they can then list on the **Template Marketplace** (see `2-B2C-Model-EN`).

* **Using a Template (Group B):**
    * A disorganized user who wants to "Learn Python" can go to the Template Marketplace.
    * They can browse and "Import" this template (e.g., for 50 "Task Tokens").
    * The app instantly copies this entire Mission structure into their personal task list, giving them a high-quality plan without the planning effort.

## 1.3. XP Calculation: "Hardcore" Micro-Progression (Free)

This model is based on a "slow progression, high curve" philosophy. XP is **not** set by the user (no `Easy/Medium/Hard` difficulty). The reward is fixed in the code to be very small, promoting a long-term, meaningful grind.

### XP Gain (Fixed Micro-Rewards)
The base XP gains are intentionally low:
* **Mission (Task) Completion:** `~0.5 XP`
* **Sub-Mission (Subtask) Completion:** `~0.1 XP`
* **Note Archival (Knowledge):** `~0.05 XP`

### Scaling Bonus (Rewarding Consistency)
To reward high-level players, there is a small scaling bonus. The XP gained is multiplied by the player's level.
* **Formula:** `Final_XP_Gained = Base_XP * (1 + (Current_Level * 0.001))`
* **Example:** A `0.5 XP` task will give `0.55 XP` to a Level 100 player. This is a small but tangible benefit for dedication.

### Penalties (Symmetric System)
The system is symmetric. Marking a task as 'incomplete' or 'un-archiving' a note will result in an XP **loss** of the same amount, making every action meaningful.

### 1.3.1. Premium Feature: AI Difficulty Bonus (Online Only)

The logic above defines the `base_xp`, which all free users receive.

Premium "Online Profile" users will have access to an additional **AI Difficulty Bonus**. This system (running on our private server) analyzes tasks on two levels:

1.  **Global Rank:** A baseline analysis of the task's text (e.g., "Drink water" is universally "Easy").
2.  **Personal Rank:** A personalized analysis of the user's *history* and *attributes* (learned from the **Onboarding** and ongoing task completion).

A task that is a **"Personal Challenge"** (e.g., "Run 5km" for a user with low `Vigor` who never runs) will grant a **significant XP bonus**. A task that is a daily habit (e.g., "Make the bed") will grant a **minimal bonus**.

This system is designed to reward users for pushing their personal boundaries, making their "Online Profile" progression feel more dynamic. The AI will also use this data to proactively suggest new "Missions" or "Challenges" to the user.

## 1.4. Level Progression (Steep Exponential Curve)

The XP required for the next level is **not** linear. It follows a steep exponential curve to make early levels fast but later levels a significant achievement.
* **Formula:** `XP_for_Level_L = 10 * (L-1)^3`
* **Example Progression:**
    * **Level 2:** 10 XP
    * **Level 10:** 7,290 XP
    * **Level 20:** 68,590 XP
    * **Level 50:** 11,764,900 XP

## 1.5. Attribute Linking (The XP Distributor)

While the **amount** of XP is fixed by the logic above, the **distribution** of that XP is manual.
* **Action:** When a user creates a Mission (Task), they can link it to their custom Attributes.
* **Example:**
    * **Mission:** "Study 1hr of Python"
    * **Linked Attributes:** `[X] Intelligence`, `[X] Programming (Custom)`
    * **User Completes Task:**
    * **Calculated XP Gain (from code):** `0.52 XP` (base + level bonus)
* **Final Calculation:**
    * **Profile XP:** `+0.52 XP` (This is used for the main `Level`)
    * **"Intelligence" Attribute XP:** `+0.52 XP` (This levels up the "Intelligence" skill)
    * **"Programming" Attribute XP:** `+0.52 XP` (This levels up the "Programming" skill)

## 1.6. Automated Inputs (V2.0 Feature)

To deepen the "Life" integration, the app (with user permission) can integrate with device APIs like **Google Fit** and **Apple Health**.

* **Step Counting:** Users can link their "Vigor" attribute (or a custom "Walking" attribute) to their device's step counter.
* **Calculation:** The app can automatically complete a "Ritual" (e.g., "Walk 5,000 steps") or grant bonus XP based on physical activity.