# 📜 Privileged Intents Proof - CasinoCore Economy Bot

Hello Discord Trust & Safety Team,

This document provides detailed justification for why **CasinoCore Economy** requires the following privileged intents:

* **Server Members Intent**

---

# 🧠 About CasinoCore Economy

CasinoCore Economy is a comprehensive **economy, banking, court roleplay, and server management bot** that provides advanced automation systems including:

* Economy & banking
* Court & legal roleplay system
* Police & license system
* Role-based salary automation
* Case management workflows
* Chat-based rewards
* Custom replies
* Store & inventory system

Many of these systems require verifying roles, processing interactions, and temporarily reading message content to function correctly.

---

# 👥 Server Members Intent (GUILD_MEMBERS)

## Why This Intent Is Required

CasinoCore Economy relies heavily on role-based permissions and automated role management.
The bot must access member objects to verify roles, assign roles, and remove roles when permissions or licenses change.

## Features That Require Server Members Intent

### Role Assignment & Verification

* Assigning **Judge**, **Chief Justice**, and **Police** roles
* Verifying permissions before executing restricted commands
* Checking role hierarchy for court and police actions

### License Systems

* Assigning lawyer licenses
* Assigning police licenses after exam
* Removing roles when license expires
* Revoking licenses by judge command

### Automated Role Removal

* License expiration automation
* Premium role assignment/removal
* Salary system role verification

### Permission Enforcement

* Restricting commands to:

  * Judges
  * Chief Justice
  * Police
  * Admins
* Verifying role access before executing sensitive actions

Without Server Members intent, CasinoCore Economy cannot:

* Assign or revoke roles
* Validate permissions
* Enforce role-based command access
* Run license expiration automation

---

## 🎥 PROOF 1 — Server Members Intent

Proof Videos and screenshots:
-  [📷 Screenshot 1 - Role Restriction](https://i.postimg.cc/htkJQ3s6/eco.png)
- [🎥 Video 1 - Role Assignment](https://youtube.com/shorts/MvxQKsde8j0?feature=share)
- [🎥 Video 2 - License/Role Revoke Action](https://youtube.com/shorts/bLYBQpTc0Gw)
- [🎥 Video 3 - System Configuration](https://youtube.com/shorts/_xqUOakna1Q)

**Show:**

* Assigning Judge / Police role via command
* Bot checking role permissions
* Bot removing role on license expiry or revoke

**Caption:**
*Demonstration of role-based permission and automated role management requiring Server Members intent.*

---

# 🔒 Data Storage & Privacy

CasinoCore Economy is designed with privacy and minimal data usage principles.

## Data We Store

We only store non-sensitive operational data required for features:

* Guild IDs
* User IDs
* Economy balances
* Case records
* License status
* Configuration settings
* Transaction logs
* Premium status

---

## Data Usage Purpose

Stored data is used only to operate core features:

* Running economy and banking
* Managing court cases
* Enforcing permissions
* Tracking licenses
* Processing transactions
* Server configuration

---

## Data Retention

Data remains only while the server actively uses the bot.
Server owners may request deletion at any time.


---

# 🛡 Security Practices

* MongoDB with authentication
* Access control enforcement
* No third-party data sharing
* No selling of user data
* Minimal data collection principle
* Secure role-based permission system

---

# 📞 Contact

Support Server:
https://discord.gg/AR8HkshRtW

Privacy Policy:
https://github.com/demondevx/CasinoCore/blob/main/PrivacyPolicy.md

Developer Contact:
https://discord.com/users/555652788592443392

Email:
[support@demondev.org](mailto:support@demondev.org)

---

# ✅ Final Summary

CasinoCore Economy requires privileged intents strictly for core functionality:

**Server Members Intent**

* Role assignment
* License management
* Permission enforcement
* Role expiration automation

Thank you for reviewing our request.

---

**CasinoCore Economy Development Team**

