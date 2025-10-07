## 02: Operating System Installation Log (Windows 11) 💻

This document details the critical steps of installing and configuring the Windows 11 operating system on the new hire workstation (`VM-NH-WKS-01`). This demonstrates proficiency in system administration and adherence to corporate installation standards.

---

### Step 1: Initial OS Installation (Windows Setup)

The VM was powered on, booting from the mounted Windows 11 ISO.

| Action | Technical Detail | Compliance Note |
| :--- | :--- | :--- |
| **Language/Time Selection** | Set to **English (United States)** and **US Keyboard Layout**. | Standardized environment setup for seamless user experience. |
| **License Key** | Selected **"I don't have a product key"** to use the volume license key later, post-domain-join. | Standard procedure for imaging/deployment via volume licensing. |
| **Edition Selection** | Chosen **Windows 11 Pro**. | Required edition for joining an Active Directory domain. |
| **Installation Type** | Selected **"Custom: Install Windows only (advanced)"** to ensure a clean install. | Prevents potential conflicts from previous OS versions. |
| **Disk Partitioning** | The 80 GB VHD was selected, and partitions were automatically created by Windows. | Verified that the full 80 GB disk space was correctly recognized by the installer. |

![Screenshot of Disk space selection](assets/Screenshot8.png){:width="300px"}

*Figure 1: 80 GB space selection for VHD.*

![Screenshot of the Windows 11 Installation progress screen](assets/Screenshot9.png){:width="300px"}

*Figure 2: The initial installation progress screen.*

![Screenshot of the Windows 11 Installation progress screen](assets/Screenshot10.png){:width="300px"}

*Figure 3: Installation progress after VM restart. **Note:** On a VM, system restarts during setup are achieved by stopping and starting the VM, which then continues from the last step.*

![Screenshot of the Windows 11 Installation progress screen](assets/Screenshot11.png){:width="300px"}

---

### Step 2: Out-of-Box Experience (OOBE) Configuration

After the installation concluded and the VM rebooted (via stop/start), the Windows Out-of-Box Experience (OOBE) began. Key setup choices were made to prepare the machine for corporate use.

| OOBE Step | Configuration Choice | Rationale |
| :--- | :--- | :--- |
| **Region/Keyboard** | Confirmed **United States** and **US Keyboard**. | Ensures correct local settings are applied. |
| **Network** | Temporarily configured as a **personal device** (bypassing Microsoft Account sign-in). | Standard practice when preparing a machine for a domain join; the Microsoft Account is unnecessary. |
| **Naming the PC** | Entered **`VM-NH-WKS-01`**. | Finalized the machine's hostname before joining the domain. |
| **Initial User Setup** | Created a **local administrative account** named **`IT-Admin`** with a complex, temporary password. | This account is critical for the technician (you) to perform the final **domain join** and software installation before the end-user logs in. |

---

### Step 3: Network Adapter Reconfiguration (Bridged Fix)

Upon initial verification, the VM was found to be using a **NAT** IP address ($\text{10.0.2.x}$), which is unsuitable for Active Directory integration. The adapter was corrected to **Bridged Mode**.

#### **Action: Correcting the Network Configuration**

1.  **Powered Off** the $\text{VM-NH-WKS-01}$ guest operating system.
2.  Accessed the VM **Settings > Network** menu in VirtualBox Manager.
3.  Changed the **"Attached to:"** setting from **NAT** to **Bridged Adapter**.
4.  Selected the host machine's active physical network interface (e.g., Wi-Fi or Ethernet card).
5.  **Powered On** the $\text{VM-NH-WKS-01}$ and logged in as `IT-Admin`.

#### **Action: Verifying Bridged Mode and DHCP**

1.  Opened **Command Prompt** and renewed the IP address:
    ```cmd
    ipconfig /release
    ipconfig /renew
    ```
2.  Executed the verification commands to confirm the VM received a network IP address:
    ```cmd
    ipconfig /all
    ping google.com
    ```
3.  **Verification:** Confirmed the **IPv4 Address** now shows an address from the host network's router (e.g., $\text{192.168.x.x}$), and the `ping` was successful.

![Screenshot of the Command Prompt output showing successful ipconfig and ping results.](assets/Screenshot14.png){:width="300px"}

*Figure 4: Command Prompt output confirming the successful Bridged Adapter configuration, showing a valid router IP address and internet connectivity.*

---

### Step 4: Post-Installation Startup & Final Verification

* **Action:** Confirmed successful login to the new `IT-Admin` account. Password is: `Jump0v3rF3nc3RunHard`
* **Result:** A clean, functional Windows 11 desktop environment is successfully established and is correctly connected to the physical network.

![Screenshot of the clean Windows 11 desktop after initial login as the IT-Admin user](assets/Screenshot13.png){:width="300px"}

*Figure 5: The desktop is ready for the next phase: installing software and local user provisioning.*