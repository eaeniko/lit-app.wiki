# 10. User Communication Strategy (Crucial)

This document defines the key "pop-ups" and messages we must show to the user to be transparent about our "Hard Line" architecture and data policies.

---

### **Message 0: The Privacy & Onboarding Consent (NEW)**
* **Context:** The user is doing the (optional) Onboarding *OR* creating an Online Profile for the first time.
* **Title:** `Your Data, Your Control`
* **Body:** "Welcome to LIT! To create personalized challenges and improve your experience, our AI can learn from your goals and task history.
* **Our Privacy Promise:**
    * 1. Your personal account info (email, name) is **always private** and locked away.
    * 2. Your task data (e.g., "Run 5km") is **anonymized** and only used to power *your* personal AI and improve the system for everyone.
    * 3. You can opt-out of this personalization at any time in your settings."
* **Consent Checkbox (Required for AI Features):**
    * `[ ]` **I agree** to let LIT (Online) securely analyze my anonymized task data to provide me with personalized AI challenges and difficulty bonuses.
* **Buttons:** `[Continue]` `[Ask Me Later]`

---

### **Message 1: The "Go Online" Upsell**
* **Context:** A user on an Offline Profile clicks the "Go Online" or "Friends" button.
* **Title:** `Go Online & Join the Community!`
* **Body:** "By subscribing, you will create a **new, fresh Online Profile.** This profile will be securely backed up in the cloud and allow you to play with friends, sync across devices, and compete on leaderboards.
* **Crucial Warning:** "To ensure a fair and cheat-free environment for everyone, **your existing Offline Profile (Level X) cannot be imported or synced.** You will be starting a new adventure, secured by our servers."
* **Buttons:** `[Subscribe (Start New Online Profile)]` `[Keep Playing Offline]`

---

### **Message 2: The "Welcome to Online" Onboarding**
* **Context:** A user has just paid. This is the first screen they see.
* **Title:** `Welcome to the LIT Community!`
* **Body:** "Your new Online Profile has been created! You can access it any time from the 'Profile Selector' screen.
* **Re-Confirmation:** "Remember, your Offline Profile is still safe on this device, but it is **separate** from this new Online Profile. Enjoy your new journey!"
* **Buttons:** `[Let's Go!]`

---

### **Message 3: The "Subscription Expired" Lock**
* **Context:** A user's subscription has lapsed, and they try to open their Online Profile.
* **Title:** `Your Subscription Has Expired`
* **Body:** "Your Online Profile (Level X) and all its items are **safely frozen** in our cloud. You have two options:
    1.  **Re-Activate:** Renew your subscription to continue exactly where you left off.
    2.  **Export:** Download your Online Profile as a new, permanent Offline Profile to continue playing for free (this will not include friends or online features)."
* **Buttons:** `[Renew Subscription]` `[Export to Offline]` `[Close]`

---

### **Message 4: The "Emergency Export" Confirmation**
* **Context:** The user clicks the "Export to Offline" button (from Message 3 or in settings).
* **Title:** `Confirm Export?`
* **Body:** "This will create a **new Offline Profile** on your device using a final backup of your Online Profile's progress.
* **Final Warning:** "This new Offline Profile **can never be re-synced** with the cloud or online features in the future. This action is permanent."
* **Buttons:** `[Confirm & Export]` `[Cancel]`