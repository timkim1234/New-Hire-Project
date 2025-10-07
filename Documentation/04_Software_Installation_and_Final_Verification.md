## 04: Software Installation and Final Verification 💾

This document outlines the final steps for preparing the $\text{VM-NH-WKS-01}$ workstation by installing necessary corporate applications and performing a final login test to confirm end-user readiness.

The installation and initial testing are performed while logged in as the local administrator: **$\text{IT-Admin}$** (Password: **$\text{Jump0v3rF3nc3RunHard}$**).

---

## 1. Required Software Installation

All essential corporate applications were installed under the $\text{IT-Admin}$ account to ensure they are available to all users on the machine.

### Action: Software Deployment

| Application | Technical Detail | Installation Method | Rationale |
| :--- | :--- | :--- | :--- |
| **Productivity Suite** | Microsoft Office 2019/365 | Manual Installation | Provides essential tools (Word, Excel) for the Marketing Analyst role. |
| **Security Client** | Corporate Antivirus/EPP | Manual installation | Ensures the endpoint is protected prior to network joining. |
| **Remote Access** | VPN Client (e.g., Cisco AnyConnect) | MSI Package | Allows the user to connect securely to the network (required for future domain access). |
| **Web Browser** | Google Chrome (Corporate Standard) | EXE Installer | Provides a consistent and approved browsing environment. |

### Verification: Application Confirmation

* **Action:** Navigated to **Settings** > **Apps** > **Installed apps** to verify deployment.
* **Result:** Confirmed the successful installation and proper versioning of all four required applications.



*Figure 1: Screenshot confirming the presence of the corporate software suite in the Installed Apps list.*

---

## 2. Final User Access Verification

The critical final step is to verify the security controls and file permissions from the perspective of the new hire, $\text{jdoe}$.

### Action 1: Enforce Password Change Policy

1.  **Action:** Logged out of $\text{IT-Admin}$ and attempted to log in as **`jdoe`** using the temporary password: $\text{T0uchDown\$G0alSc0r3}$.
2.  **Verification:** The system immediately presented the **"You must change your password before signing in for the first time"** prompt.
3.  **Result:** Successfully changed the password, confirming the mandatory security policy set in `03_Local_User_Creation_and_Permissions.md`.

### Action 2: Test User Permissions (PoLP)

1.  **Action:** Logged in as $\text{jdoe}$ (with the new password) and navigated to the designated data folder: $\text{C:\Local\_Marketing\_Data}$.
2.  **Tests Performed:**
    * Created a new text document ($\text{Write}$ permission).
    * Edited and saved the document ($\text{Modify}$ permission).
    * Deleted the document ($\text{Modify}$ permission).
    * Attempted to install a new application or change system settings (**Blocked**, confirming $\text{Standard User}$ status).
3.  **Result:** All necessary file operations succeeded, and all unauthorized system changes were correctly blocked.

| Verification Point | Expected Result (PoLP) | Actual Result |
| :--- | :--- | :--- |
| **Password Policy** | User forced to change password. | **PASS** |
| **File Access (R/W/M)** | User can fully manage files in $\text{C:\Local\_Marketing\_Data}$. | **PASS** |
| **Admin Access** | User is blocked from installing software or modifying system files. | **PASS** |