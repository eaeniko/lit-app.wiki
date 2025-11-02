# 6. Mini-Game Strategy & Art Style

Our "game" is not one monolithic entity, but an "arcade" of mini-games.

## The Art Strategy (Crucial!)
1.  **Unified Base Style: "Anime-Inspired Hi-Bit Pixel Art" (The Goal)**
    * **Goal:** Ensure the app feels cohesive and premium.
    * **Style:** High-resolution pixel art with detail, non-chibi proportions, expressive eyes, and vibrant colors.
    * **Design Inspiration:** `Stoneshard`. The visual fidelity and style of this game are our "North Star" for art direction.
2.  **Avatar Customization: The Core Feature**
    * **Goal:** Allow users to create unique avatars.
3.  **Kickstarter Strategy (The V1.0 Reality)**
    * **The Pitch:** We are programmers first. The V1.0 game will focus on a clean UI, menu-driven gameplay, and rich **visual feedback with animations** (see Tier 1).
    * **The "No-AI" Promise:** A primary goal of the Kickstarter fund is to **hire human pixel artists** to build all final assets. We explicitly reject the use of AI-generated art for final assets.

## Tier 1: Core Games (The V1.0 Main Game)
1.  **Idle Progression Hub (The V1.0 Main Game):**
    * **Mechanic:** A `Melvor Idle` or `Gladiatus` style idle/skilling game driven by UI menus (Flutter).
    * **The Hook (V1.0):** Use **FlameWidgets** to show the player's customized avatar in a looping **animation** reflecting their current skill.
2.  **Isometric Decorator (Home Base):**
    * **Mechanic:** 2D Isometric "drag-and-drop" room decorator. Our "Zen Mode" feature.
    * **The Hook:** The user's primary "cosmetic" outlet.
    * **Long-Term Vision:** This could evolve into a `Stoneshard`-style **customizable caravan**, which serves as the user's "traveling home base."

## Tier 2: Arcade Games (Online / Unlockable)

### Core Design Inspiration: `Stoneshard`
The mechanics from `Stoneshard` will be the primary inspiration for our `Tier 2` games. We will adapt its deep, "hardcore" systems into gamification metaphors.

1.  **Turn-Based RPG (Strategy) - (Inspired by `Stoneshard`)**
    * **Mechanic:** Classic turn-based RPG combat on a grid, where players explore procedurally generated dungeons (representing "Projects" or "Goals").
    * **LIT Integration (The Hook):**
        * **Psyche System:** This is the core. The player-character's "Morale" or "Sanity" is directly tied to the user's real-life task performance.
            * **High Morale (Bonus):** Achieved by completing `Missions` and `Rituals`. Grants a buff (e.g., +10% XP gain) in the mini-game.
            * **Stress/Panic (Debuff):** Triggered by procrastinating or failing tasks. Causes a debuff (e.g., "5% chance to 'miss' a turn") in the mini-game, forcing the user to "fix their life" to "cure" their character.
        * **Classless System:** This mini-game will *directly* read the user's **Custom Attributes** from the Core Loop. If a user has a "Programming" attribute, they unlock the "Technomancer" skill tree in-game. This perfectly matches our "classless" core loop.
        * **Deep Injury System:** We can abstract this. If a user fails a task linked to "Strength," their character might get a "Sprained Arm" debuff, reducing "Strength" in the mini-game until they complete a "Rest" or "Heal" task.

2.  **Tactical-Strategy (GvG) - (Inspired by `Stoneshard`)**
    * **Mechanic:** Turn-based tactical game on a grid map, building on the systems above.
    * **Integration:** This will be the Guild vs. Guild (GvG) mini-game, where each guild member's highly customized character (from their `Stoneshard`-like RPG) fights as a team.

3.  **Top-Down Horde Survival (Action):**
    * **Mechanic:** "Bullet Heaven" style game.
    * **Flame Viability:** 10/10.

## Tier 3: Social & Event Systems (Core to Online)
1.  **Deep Social System (The "Animal Crossing" Loop):** Visit friends' Cozy Rooms/Caravans, send cosmetic gifts, build Friendship (Bound) with NPCs.
2.  **Rotational Event Games (Live Service):** Simple, themed games available for a limited time.
3.  **Desktop Widget Pet (Premium Perk):** A "Screen Cat"-style pet widget for Desktop users.

## Tier 4: Educational Games (V2.0 Expansion)
* **Mechanic:** Mini-games focused on learning (languages, math, coding) in the style of **Duolingo** or **Khan Academy**.
* **Integration:** Completing lessons awards XP directly to "Intelligence" or custom attributes.

## Tier 5: Future Expansion (High-Difficulty)
1.  **2D Side-View Sandbox (The "Minecraft/Terraria" idea):** Platformer with mining and building.
2.  **2D Side-View Platformer (Action):** Fast-paced action platformer.