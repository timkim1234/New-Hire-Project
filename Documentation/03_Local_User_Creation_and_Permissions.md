## 03: Local User Creation & Permissions (Standalone Environment) 👤

This document details the critical steps for provisioning the end-user account (`jdoe`) on the workstation ($\text{VM-NH-WKS-01}$). This ensures the new hire has the necessary access while maintaining the **Principle of Least Privilege (PoLP)**.

The entire process is performed while logged in as the local administrator: `IT-Admin` (Password: `Jump0v3rF3nc3RunHard`).

---

### Step 1: Creating the Standard User Account

The user account for Jane Doe (`jdoe`) is created as a **Standard User** to limit her ability to install unauthorized software or make critical system changes.

#### **Action: Creating the Local User Account**

1.  Open **Computer Management** ($\text{Windows Key} + \text{X}$ then select "Computer Management").
2.  Navigate to **System Tools** > **Local Users and Groups** > **Users**.
3.  Right-click in the user pane and select **New User...**
4.  Input the following details:

| Field | Value Assigned | Rationale |
| :--- | :--- | :--- |
| **User name** | `jdoe` | Standardized login name. |
| **Full name** | `Jane Doe` | Display name for the user profile. |
| **Password** | **`T0uchD0wn$G0alSc0r3`** | Secure, unique temporary passphrase. |
| **Checkboxes** | **$\checkmark$ User must change password at next logon** | **MANDATORY SECURITY STEP** to ensure the new hire creates a permanent, personal password immediately. |

![Screenshot of the New User wizard in Local Users and Groups showing Jane Doe's details and the 'Must Change Password' checkbox selected](assets/Screenshot15.png){:width="300px"}

*Figure 1: Creation of the local standard user account, `jdoe`, enforcing the password change policy.*

#### **Action: Verifying Standard User Status**

1.  Double-click the new `jdoe` user account and select the **"Member Of"** tab.
2.  Verified the user is only a member of the **`Users`** group, confirming that the account does *not* possess local administrative rights.

---

### Step 2: Local File Permissions Management (PoLP Demonstration)

A local folder is created to simulate the user's personal shared repository. Access to this folder is managed explicitly to enforce security.

#### **Action 1: Create the Local Data Folder**

1.  Created a new folder in the root directory: **`C:\Local_Marketing_Data`**.
2.  (Optional: Shared the folder for potential network access, although permissions are set via NTFS).

#### **Action 2: Applying NTFS Security Permissions**

1.  Right-click the **`C:\Local_Marketing_Data`** folder and select **Properties > Security** tab.
2.  Clicked **Edit** to modify permissions.
3.  **Removed** any generic permissions that were not required (e.g., removing the default `Users` group access, if it existed).
4.  **Added** the specific local user account: **`jdoe`**.
5.  Granted the following permissions explicitly to the `jdoe` account:
    * **Read & Execute:** $\checkmark$
    * **List folder contents:** $\checkmark$
    * **Read:** $\checkmark$
    * **Write:** $\checkmark$
    * **Modify:** $\checkmark$
    * *Note: Full Control was explicitly denied to maintain PoLP.*

| Folder Path | User Granted Access | Permissions Applied | Rationale |
| :--- | :--- | :--- | :--- |
| `C:\Local_Marketing_Data` | **jdoe** (Local User) | **Modify** | Grants ability to create, edit, and delete files, but prevents changes to folder ownership or system security settings. |

![Screenshot of the NTFS Security tab for C:\Local_Marketing_Data, showing explicit 'Modify' permissions granted only to the local 'jdoe' user.](assets/local_ntfs_permissions_jdoe.png){:width="300px"}

*Figure 2: NTFS security tab confirming explicit 'Modify' permissions are granted to the individual local user, `jdoe`, enforcing access control.*

---
The workstation is now fully provisioned with the standard user account. The final step is installing the required software and performing the crucial login verification.


This file successfully documents the creation of the new hire's account (`jdoe`) and the application of file permissions, setting the stage for your next file: **`04_Software_Installation_and_Final_Verification.md`**.