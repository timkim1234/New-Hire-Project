# 1. Project: New Hire Workstation Onboarding Simulation 🚀

This project documents the end-to-end process of provisioning a workstation for a new employee, demonstrating essential help desk skills in system administration, hardware configuration, and user management.

---

## Project Overview

* **Scenario:** A new Marketing Analyst, Jane Doe, is starting next Monday. The task is to set up a virtual workstation (`VM-JD-WKS-01`) that is ready for her to log in, access shared resources, and begin work immediately.
* **Objective:** To perform and document the complete setup, from defining virtual hardware to finalizing user permissions.
* **Tools Used (Virtual Environment):** VirtualBox/VMware, Windows 10/11 ISO, Windows Server (for Active Directory), PowerShell.

---

## Skills Demonstrated

| Skill Area | Specific Demonstration |
| :--- | :--- |
| **System Administration** | Creating and configuring a Virtual Machine (VM), OS installation, and system hardening. |
| **Hardware Knowledge** | Defining appropriate **CPU** and **RAM** allocation for a knowledge worker role. |
| **Operating Systems** | Installing and configuring **Windows 10/11** and setting up the initial user profile. |
| **Software Deployment** | Installing essential **business applications** (e.g., Office Suite, web browser). |
| **User Management** | Creating and configuring a user in **Active Directory (AD)** and managing **NTFS permissions**. |

---

## Project Steps and Documentation Log

The project was executed in five stages, with detailed documentation provided in the `Documentation/` folder.

### 1. Virtual Hardware Assembly & Rationale

* **Task:** Define the virtual machine specifications.
* **Action:** Created the **Virtual Hardware Build Sheet** defining 2 vCPUs, 8 GB of RAM, and a 120 GB dynamically allocated VHD to balance performance and resource usage.
* **Documentation:** Refer to `Documentation/01_Virtual_Hardware_Build_Sheet.md` for the technical justification and VM settings screenshot.

### 2. Operating System (OS) Installation

* **Task:** Install and configure the base operating system.
* **Action:** Performed a clean installation of Windows 10 Pro. Configured the correct time zone and language settings, and ran preliminary Windows updates to ensure security compliance.
* **Documentation:** See the OS installation log and initial desktop screenshot in `Documentation/02_OS_Installation_Log.md`.

### 3. Software Installation & Configuration

* **Task:** Install required applications for the Marketing Analyst role.
* **Action:** Installed the Office 365 suite, Google Chrome, and the corporate antivirus client. Used a simple **PowerShell script** (`Scripts/software_install.ps1`) for silent, automated installation of non-critical applications.
* **Documentation:** The script and verification screenshot of installed programs are located in the `Scripts/` and `Documentation/` folders, respectively.

### 4. Active Directory (AD) & User Creation

* **Task:** Join the workstation to the domain and create the new user account.
* **Action:**
    1.  Joined `VM-JD-WKS-01` to the `CONTOSO.COM` domain.
    2.  Created the user **Jane Doe (`jdoe`)** in the appropriate Organizational Unit (OU) in **ADUC**.
    3.  Assigned a temporary password and set the "User must change password at next logon" flag.
* **Documentation:** `Documentation/03_AD_User_Creation.md` contains screenshots of the user object and domain join confirmation.

### 5. Permissions and Final Verification

* **Task:** Grant access to the required shared drive and verify functionality.
* **Action:**
    1.  Added the `jdoe` user to the "Marketing-Staff-Security" group in AD.
    2.  Verified that the **NTFS permissions** on the shared "Marketing-Data" folder grant access to this security group.
    3.  Logged into the workstation (`VM-JD-WKS-01`) as `jdoe` and confirmed successful access to the shared folder.
* **Documentation:** See `Documentation/04_Final_Verification_Screenshots.md` for proof of successful shared drive access and the final, clean desktop setup.


### Accessing the VM File

The final, fully provisioned Virtual Machine is provided as an OVF/OVA appliance file named:

`VM-NH-WKS-01_Final_Provisioned.ova`

**To access the file:**

* **If you are accessing this project locally or from a shared drive:** The `.ova` file is included in the root directory of this project folder.
* **If this is hosted in a cloud environment (e.g., Google Drive, Dropbox, etc.):** Please use the direct sharing link provided below to download the file.

[**PASTE YOUR ACTUAL DOWNLOAD/SHARING LINK HERE**]

***

### Import Instructions (VirtualBox)

1.  Open **Oracle VM VirtualBox Manager**.
2.  Go to **File** > **Import Appliance...**
3.  Navigate to and select the `VM-NH-WKS-01_Final_Provisioned.ova` file.
4.  Follow the wizard prompts to complete the import.
```