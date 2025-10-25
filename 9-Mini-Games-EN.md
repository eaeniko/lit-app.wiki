# 9. Mini-Game Strategy & Art Style

Our "game" is not one monolithic entity, but an "arcade" of mini-games unlocked as a service. Users spend **Energy** (from tasks) to play a "round" and get **Loot** to advance their main profile.

## The Art Strategy (Crucial!)

### 1. Unified Base Style: "Anime-Inspired Hi-Bit Pixel Art"
* **Goal:** Ensure the app feels cohesive and premium.
* **Style:** High-resolution pixel art (e.g., **160x160 or 256x256** for character portraits/sprites) allowing for detail, non-chibi proportions, expressive eyes, and vibrant colors (similar to the user-generated examples). Clean outlines and modern lighting effects.
* **Implementation:** This single global style will be adapted to all perspectives (Isometric, Top-Down, Side-View) for core UI, the Idle Hub visuals, and the Cozy Room base items.

### 2. Avatar Customization: The Core Feature
* **Goal:** Allow users to create unique avatars. This is a central part of the game.
* **Challenge:** Creating numerous consistent variations (hair, eyes, gender, skin tone) is time-consuming.
* **Kickstarter Strategy (Hybrid Approach):**
    * **Develop Key Visuals:** Create a small set (e.g., 1 male/1 female base, 3 hairstyles, 3 eye colors) in the **final, target art style** using PixelLab + Aseprite. These will be the "stars" of the Kickstarter video and prototypes.
    * **Utilize Placeholder Packs (Temporary):** For the Kickstarter prototype *only*, leverage affordable, high-quantity asset packs (like the 7000+ item bundle) for things like inventory icons and basic furniture.
    * **Transparency:** Clearly state in the Kickstarter video (visually and verbally) that the pack assets are **placeholders** and funding will be used to hire artists to create all final assets in the **unified, high-quality style**.

### 3. Art Style Monetization: "Thematic Seasons"
The "mix" of styles (cute, hardcore, futuristic) will be our core **live-service monetization strategy**.
* **Seasons:** The app will run on "Seasons" (e.g., 3-4 months long).
* **Thematic Packs:** Each season will have a unique theme.
* **Monetization:** The **Battle Pass** and **Cosmetic Gacha** for that season will drop *only* items from that theme (avatar skins, Cozy Room furniture, UI themes).

## Tier 1: Core Games (V1.0 Focus)
* **1. Idle Progression Hub (Main Game):**
    * **Mechanic:** An idle/skilling game driven by UI menus (Flutter).
    * **The Hook:** A `FlameWidget` shows the player's **customized avatar** in a looping animation reflecting their current skill.
* **2. Isometric Decorator (Home Base):**
    * **Mechanic:** 2D Isometric "drag-and-drop" room decorator. Our "Zen Mode" feature.
    * **The Hook:** The user's primary "cosmetic" outlet, using items from the Battle Pass, Gacha, etc.

## Tier 2: Arcade Games (Online / Unlockable)
* **1. Top-Down Horde Survival (Action):**
    * **Mechanic:** "Bullet Heaven" style game.
    * **Flame Viability:** 10/10.
* **2. Turn-Based RPG (Strategy):**
    * **Mechanic:** Classic turn-based RPG combat.
    * **Integration:** Primary outlet for Gacha characters/avatars and Pets.
* **3. Tactical-Strategy (GvG):**
    * **Mechanic:** Turn-based tactical game on a grid map.
    * **Integration:** Primary Guild vs. Guild (GvG) mini-game.

## Tier 3: Social & Event Systems (Core to Online)
* **1. Deep Social System (The "Animal Crossing" Loop):**
    * **Features:** Visit friends' Cozy Rooms, send cosmetic gifts, build Friendship (Bound) with NPCs.
* **2. Rotational Event Games (Live Service):**
    * **Mechanic:** Simple, themed games available for a limited time.
* **3. Desktop Widget Pet (Premium Perk):**
    * **Mechanic:** A "Screen Cat"-style pet widget for Desktop users.

## Tier 4: Future Expansion (High-Difficulty)
* **1. 2D Side-View Sandbox (The "Minecraft/Terraria" idea):**
    * **Mechanic:** Platformer with mining and building.
* **2. 2D Side-View Platformer (Action):**
    * **Mechanic:** Fast-paced action platformer.
