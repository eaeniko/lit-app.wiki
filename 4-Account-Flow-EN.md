# 4. The Account Flow (The "Bridge")

The interaction between profiles is the key to the Superapp:

1.  **Offline Profile (Free):** The user starts with a local `Hive` save. They can have multiple offline saves.
2.  **The B2C Upgrade:** A `Free` user can pay for the `Social Plan`.
    * **Whitelist (Founders):** If they are a Founder (Kickstarter, family), the app allows a **one-time migration** of the local `Hive` save to the new Online Profile (verified by email).
    * **Standard User:** The app creates a **clean, Level 1 Online Profile**. The old Offline Profile remains separate in the Profile Selector.
3.  **The B2B Upgrade:**
    * A `Free (Offline)` user is invited to a `Team Pro`.
    * To accept, they are **forced to create an Online Account** (for security and anti-cheat).
    * The app migrates their save (if on the Whitelist) or creates a Level 1 Online Profile.
    * The company pays for the "Team Profile" access (the Trello part).
    * The `Social Plan` features (Friends, Marketplace, Steam Sync) remain **locked (🔒)**, creating a perfect upsell from B2B to B2C.
4.  **Cancellation (Stopping Payment):**
    * If a user stops paying for the `Social Plan`, their **Online Profile is not deleted**.
    * In the "Profile Selector," the `Online Profile` appears with a **lock icon (🔒)**.
    * Clicking it shows the "frozen" profile (a "snapshot" from the last day) with the message: "Resubscribe to continue where you left off."
    * The user can, in the meantime, continue to use their `Offline Profiles` normally.