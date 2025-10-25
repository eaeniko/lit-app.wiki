# 4. Account Flow (The "Bridge")

The interaction between profiles is the key to the Superapp:

1.  **Offline Profile (Free):** The user starts with a local `Hive` save. They can have multiple local profiles.
2.  **The B2C Upgrade:** A `Free` user decides to pay for the `Social Plan`.
    * **Whitelist (Founders):** If they are a Founder (Kickstarter, Family), the app allows a **one-time migration** of their local `Hive` save to the new Online Profile (verified by email).
    * **Standard User:** The app creates a **fresh, Level 1 Online Profile**. The old Offline Profile remains separate in the Profile Selector.
3.  **The B2B Upgrade:**
    * A `Free (Offline)` user is invited to a `Team Pro`.
    * To accept, they are **forced to create a free Online Account** (for security and anti-cheat).
    * The app migrates their save (if on the Whitelist) or creates a Level 1 Online Profile.
    * The company pays for their "Team Profile" access (the Trello-like part).
    * The `Social Plan` features (Friends, Marketplace, Steam Sync) remain **locked (🔒)**, creating a perfect upsell from B2B to B2C.
4.  **Cancellation (Churn):**
    * If a user stops paying for the `Social Plan`, their **Online Profile is NOT deleted**.
    * In the "Profile Selector," their `Online Profile` appears with a **lock icon (🔒)**.
    * Clicking it shows a "frozen" snapshot of their profile with a message: "Your subscription has expired. Re-activate to continue from where you left off."
    * The user can, in the meantime, continue to use their `Offline Profiles` normally.
