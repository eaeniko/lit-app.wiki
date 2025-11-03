# 8. Open-Source Strategy

## 8.1. The License & Philosophy
* **What:** The Front-end (Flutter/Flame) is 100% open-source.
* **The License:** GPL v3. This "viral" license ensures that anyone who forks our code must also keep their project open-source.
* **Why:**
    * **Trust:** Full transparency with our Kickstarter backers.
    * **Community:** Allow developers to help find bugs, translate the app, and contribute features.
    * **Marketing:** Being "the open-source productivity app" is a unique differentiator.
* **The Back-End (Private):** Our server code is 100% private. It's our "secret sauce" where security, anti-cheat logic, and our core business rules are kept.

## 8.2. Technical Architecture: Open Front-End & Closed Back-End
The open-source app will be built using a **Repository Pattern** to cleanly separate data sources.
1.  **Data Services:** `LocalDataService` (device) and `CloudDataService` (API).
2.  **Repository Logic (V1.0):** A `TaskRepository` decides which service to call based on auth status.
3.  **Authentication:** The app stores a JWT and validates it with a private `/api/check-status` endpoint.

## 8.3. "Smart Offline Mode" Architecture (V2.0)
This architecture allows premium offline use.
1.  **Read Cache:** The app caches a read-only copy of the Online Profile for offline viewing.
2.  **Action Queue:** When offline, the (open-source) front-end *only* adds actions to a local queue (e.g., `[ "complete_task_xyz123" ]`). It **does not** grant XP.
3.  **Secure Sync & Audit:** When online, the (private) back-end receives this queue and *audits every action* (checks for duplicates, anti-cheat) before *securely* granting the real XP value from its own database.

## 8.4. Community Funding (Donations)
The two-part model allows for two funding streams:
1.  **Premium Subscription:** This funds the **company** and the **live service** (servers, development).
2.  **Donations (Patreon, Ko-fi):** We will also accept donations directly to the **open-source project**. This allows free users who believe in the open-source mission (but don't want the online service) to support development.