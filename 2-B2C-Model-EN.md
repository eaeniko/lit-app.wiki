# 2. B2C (Personal) Model - The Profile Selector

The B2C experience is managed by a Profile Selector. The user can have multiple local profiles and one online profile.

## Plan 1: Offline Profile (The "Free Plan")
* **Price:** $0.00 (and 100% Ad-Free).
* **Technology:** 100% Local (e.g., Hive). The app is instant and works fully offline.
* **Features:**
    * Full to-do list functionality.
    * **Optional Onboarding** for profile setup (see `1-Core-Loop-EN`).
    * Full Core Gameplay Loop (Attributes, XP, Missions, Rituals).
    * **Manual Media Tracking** (as basic Missions).
    * **Manual Task Template Creation** (can create/export a plan, but not sell it).
    * Access to all Mini-Games (played locally).
    * Local-only "Mastery" / "Achievement" system.
    * Local inventory and cosmetics.
    * **Manual Data Export/Import** (see `4-Account-Flow-EN`).
* **Limitation:** A true single-player game. No friends, no leaderboards, no cloud backup.

## Plan 2: Online Profile - Social (The "MMO Plan")
* **Price:** $9.90 / month (or similar).
* **Technology:** Unlocks the Back-end (Private Server).
* **Features (Service + Community):**
    * **Cloud Backup & Sync:** Progress is saved to the cloud and synced across devices (Android, iOS, **Web**, Steam).
    * **Smart Offline Mode (V2.0):** (See `7-Open-Source-EN`) Allows the Online Profile to be used offline and securely synced upon reconnection.
    * **AI-Powered Features (with explicit consent):**
        * **Personalized Onboarding:** Uses the onboarding data to train the user's personal AI model.
        * **AI-Powered Attribute Linking:** AI suggestions for linking tasks to attributes.
        * **AI Difficulty Bonus:** A dynamic, server-side system that grants bonus XP for "Personal Challenges."
        * **Proactive Challenges:** The AI will periodically suggest new Missions based on the user's stated goals and past performance.
        * **AI "Comeback Quests":** For disorganized users, the AI will suggest simple, single-step "quests" with bonus XP to help them break out of procrastination.
    * **Media Logbook (Skoob/MAL Feature):**
        * A special profile tab that displays all completed "Media Missions."
        * **API Integration:** Automatically fetch covers, summaries, and details for books, movies, anime, and games.
    * **Referral System:** Users receive a unique code. If a new user subscribes using their code, both receive a small reward (e.g., Gems or an exclusive cosmetic).
    * **Verified Icons (Creators/Teams):** A verification checkmark for public figures, community creators (see `5-Monetization-EN`), and official company employees (see `3-B2B-Model-EN`).
    * **Public Profiles (Optional):** Users can set their profile (Avatar, Level, Media Logbook, Task Templates) to be "Public," allowing others to "Inspect" them for inspiration.
    * **Social & RPG Simulation:** Friends List, Chat, visiting friends' "Cozy Rooms".
    * **Guilds & Clubs:** Users can form "Guilds" (for competition) or "Clubs" (for social goals).
    * **Guild Activities (The "Maratona" Features):**
        * **Guild Roles:** Guilds can appoint **"Planners"** (Group A) who can create and assign **"Guild Missions"** to **"Members"** (Group B). Planners get a leadership bonus when the mission is completed by the group.
        * **Focus Sprints:** Guild members can join a "Focus Sprint" session together.
        * **Media Clubs (Books, Anime, etc.):** Guilds can set shared goals (e.g., "Read 5 books this month") and track progress together.
    * **Competition:** Global Leaderboards, Guild vs. Guild (GvG).
    * **Economy (The Two Marketplaces):**
        * **1. Cosmetic Marketplace (P2P):** Players can trade *cosmetics* for "Gems" (Paid) or "Task Tokens" (Free).
        * **2. Template Marketplace (P2P):** Players can sell their **Task Templates** to other players for **"Task Tokens" (Free)**. This is the core bridge between Group A and Group B.
* **Monetization:** Enables the purchase of "Gems" (paid currency) and the Premium Battle Pass.

## Plan 3: Online Profile - Premium (The "All-in-One Bundle")
* **Price:** $19.90 / month (or similar).
* **Features:**
    * Everything from the Social Plan.
    * + The Premium Battle Pass is automatically included every season.
    * + A Monthly "Stipend" of "Gems" (paid currency).

### Key Feature: Focus Mode (Zen Mode)
* **What it does:** Hides all "game" UI elements.
* **What it keeps:** The clean to-do list UI, Avatar (as profile picture), and the "Cozy Room" (as a passive environment).
* **The Upsell:** Sells utility (Cloud Backup, Multi-Platform Sync).