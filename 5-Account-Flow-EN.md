# 5. Account Flow (The "Bridge" & "The Hard Line")

This section defines the user's profile journey and the security rules governing them.

## 5.1. The "Parallel Profiles" Model
The app will feature a "Profile Selector" screen. A user can have:
* **Multiple Offline Profiles** (Free, 100% local, non-trusted).
* **One Online Profile** (Paid, 100% server-side, the "source of truth").

## 5.2. The Upgrade Path (B2C)
1.  **New User:** Starts with a fresh Offline Profile (Local).
2.  **User Pays:** The user subscribes to the "Social Plan."
3.  **Action:** The app **creates a new, fresh, Level 1 Online Profile** on our server.
4.  **The "Hard Line":** The user's Offline Profile is **NOT** migrated, synced, or imported. This is a critical anti-cheat boundary. We **never** trust data from the client's local save.
5.  **Result:** The user now has two separate profiles in their selector:
    * `Profile A (Local)` - (e.g., Level 50, but insecure)
    * `Profile B (Online)` - (e.g., Level 1, but secure, synced, and social)
6.  **User Communication:** The app must be *extremely* clear about this *before* the user pays. (See `9-User-Communication-EN`).

## 5.3. The "Team" Path (B2B)
1.  **Invite:** A user is invited to a "Team Pro" via email.
2.  **Action:** To accept, the user is prompted to create an Online Account.
3.  **Result:** A new, fresh, Level 1 Online Profile is created. The company's "Team" status is applied to this account.
4.  **Upsell:** The user gets all B2B features, but B2C social features (Friends, Marketplace) remain locked, creating an upsell path.

## 5.4. The Downgrade Path (Churn)
This is the only flow where data crosses the "Line," and it only flows **one way: from Online (trusted) to Local (untrusted).**

* **Scenario 1: Subscription Ends**
    1.  The user stops paying.
    2.  The `CloudDataService` switches to "Read-Only" mode.
    3.  The Online Profile is "Frozen" (🔒) in the selector.
    4.  The user is shown a clear message (See `9-User-Communication-EN`).
    5.  The user can still create/use other Offline Profiles.

* **Scenario 2: "Emergency Export" (The Exit Ramp)**
    1.  A "Frozen" (or active) Online user wants to leave the service but keep their progress.
    2.  In the Online Profile settings, there is an **"Export to Offline Profile"** button.
    3.  **Action:** The app makes a final API call (`GET /api/export-data`).
    4.  The **Server** (trusted) generates a full JSON backup of the user's profile and sends it to the client.
    5.  The **Client** (open-source) saves this data as a *new* Offline Profile.
    6.  **Result:** The user now has `Profile C (Offline, Ex-Online)` with all their hard-earned progress, which they can continue to use locally for free. This is the ultimate "safety net" and builds immense trust.