# 9. Mini-Games Strategy (The Arcade)

Our "game" is not one monolithic entity, but an "arcade" of mini-games unlocked as a service. Users spend **Energy** (from tasks) to play a "round" and get **Loot** to advance their main profile.

## The Unified Art Style (Crucial!)
To ensure the app feels like a single, high-quality "Superapp" and not a collection of cheap, unrelated games, the **Base Game** (core UI, main systems) MUST adhere to a single **Unified Art Style**.
* **Style:** "Modern Pixel Art" (or "Hi-Bit").
* **Resolution:** High-resolution (e.g., **160x160 or 256x256 for character sprites**) to allow for fine detail, non-chibi proportions, and impressive visuals.
* **Inspiration:** High-resolution pixel art with clean outlines, vibrant colors, and modern lighting effects (similar to styles seen in `Sea of Stars` or `Songs of Conquest`).
* **Implementation:** This single global style will be adapted to all perspectives (Isometric, Top-Down, Side-View) to maintain brand consistency.

## Art Style Monetization: "Thematic Seasons"
The "mix" of styles (cute, hardcore, futuristic) will NOT be in the base game. It will be our core **live-service monetization strategy**, mirroring models like `Path of Exile`.
* **Seasons:** The app will run on "Seasons" (e.g., 3-4 months long).
* **Thematic Packs:** Each season will have a unique theme (e.g., "Season 1: Cyberpunk," "Season 2: Eldritch Horror," "Season 3: Magical Spring").
* **Monetization:** The **Battle Pass** and **Cosmetic Gacha** for that season will drop *only* items from that theme (avatar skins, Cozy Room furniture, UI themes) that match the season.
* **Engagement:** A new rotational (Tier 3) mini-game may also be released with the season's theme.

## Tier 1: Core Games (V1.0 Focus)
* **1. Idle Progression Hub (Main Game):**
    * **Mechanic:** An idle/skilling game (Mining, Fishing, Combat) driven by UI menus (Flutter).
    * **The Hook:** Instead of just text, a `FlameWidget` shows the player's avatar in a looping animation (e.g., `mining.gif`) that reflects their current skill. This is the main progression system for Free and Paid users.
* **2. Isometric Decorator (Home Base):**
    * **Mechanic:** 2D Isometric "drag-and-drop" room decorator. This is our "Zen Mode" feature.
    * **The Hook:** The user's primary "cosmetic" outlet. Items are won from the Battle Pass, Gacha, and other mini-games. This serves as the player's "house" which can be visited by Friends (see `Animal Crossing`-style social).

## Tier 2: Arcade Games (Online / Unlockable)
* **1. Top-Down Horde Survival (Action):**
    * **Mechanic:** A "Bullet Heaven" style game. The hero moves (top-down view) while weapons auto-fire against hordes of enemies.
    * **Flame Viability:** 10/10. Flame is perfect for this. This is the primary "5-minute" game to spend Energy on.
* **2. Turn-Based RPG (Strategy):**
    * **Mechanic:** Classic turn-based RPG combat (side-view). 90% UI (Flutter menus for team/gear), 10% visual (Flame combat scene).
    * **Integration:** This is the primary outlet for the Gacha system (using characters/avatars) and the "Pet" system.
* **3. Tactical-Strategy (GvG):**
    * **Mechanic:** A turn-based tactical game on a hex or grid map (like `Songs of Conquest`).
    * **Integration:** This can be the primary Guild vs. Guild (GvG) mini-game for Online users.

## Tier 3: Social & Event Systems (Core to Online)
* **1. Deep Social System (The "Animal Crossing" Loop):**
    * **Mechanic:** This isn't a single mini-game, but a core feature of the `Social Plan`.
    * **Features:** Ability to visit friends' "Cozy Rooms" (Tier 1), send cosmetic items via an in-game mail system, and build "Friendship" (Bound) with NPCs who give unique tasks.
* **2. Rotational Event Games (Live Service):**
    * **Mechanic:** Simple, timed games (e.g., rhythm games, puzzles) that are only available for 1-2 weeks to drive recurring engagement for Online users.
* **3. Desktop Widget Pet (Premium Perk):**
    * **Mechanic:** A "Screen Cat"-style pet. For `Premium Plan` users on Desktop (Steam), their main pet from the game can live on their desktop as a widget, reminding them of tasks.

## Tier 4: Future Expansion (High-Difficulty)
* **1. 2D Side-View Sandbox (The "Minecraft/Terraria" idea):**
    * **Mechanic:** A 2D side-scrolling platformer with block-based mining and building.
    * **Viabilidade:** Complex (Tier 4), but viable in Flame.
* **2. 2D Side-View Platformer (Action):**
    * **Mechanic:** A fast-paced 2D action-platformer.
    * **Viabilidade:** Viable in Flame (`Forge2D`), but complex to get the "game feel" right.
