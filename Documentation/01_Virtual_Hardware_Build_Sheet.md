# 01: Virtual Hardware Build Sheet & OS Media Preparation 💾

This document defines the virtual hardware specifications for the new hire's desktop environment (`VM-NH-WKS-01`) and details the essential preliminary step of acquiring the necessary Windows 11 installation media (ISO).

---

## Step 1: Acquiring the Installation Media (ISO Creation)

Before creating the Virtual Machine, a verified Windows 11 ISO file must be prepared using Microsoft's official tool.

#### **Action: Using the Windows Media Creation Tool**

1.  **Download and Run:** Download and execute the **Windows Media Creation Tool** from the official Microsoft website.
2.  **Select Action:** On the "What do you want to do?" screen, select **"Create installation media (USB flash drive, DVD, or ISO file) for another PC."**
3.  **Select Options:** Choose the desired **Language**, **Edition** (e.g., Windows 11), and **Architecture** (x64) as per the corporate standard.
 ![OS Language and Architecture Selection](assets/Screenshot5.png){:width="300px"}
4.  **Select Media Type:** Choose the **"ISO file"** option to create a disk image suitable for mounting in a VM.
    ![Windows Media Creation Tool selecting ISO file option](assets/Screenshot6.png){:width="300px"}

5.  **Save the ISO:** Select a location on your host computer to save the final `Windows.iso` file. The tool will download and assemble the final disk image.
    ![Windows Media Creation Tool selecting ISO file option](assets/media_creation_tool_iso_select.png){:width="300px"}

*This step ensures the installation media is up-to-date and compliant with organizational licensing standards.*

---

## Step 2: Workstation Specifications Table

| Component | Assigned Value | Rationale/Standard |
| :--- | :--- | :--- |
| **Virtual Machine Name** | `VM-NH-WKS-01` | Standardized naming convention for workstations (VM-NewHire-WorkStation-01). |
| **Virtualization Platform** | Oracle VirtualBox 7.0 | Chosen for widespread compatibility and free licensing. |
| **Operating System** | **Windows 11 (x64)** | Required for corporate domain joining and compatibility with internal applications. |
| **Virtual CPU Cores** | **2 Cores** | Sufficient for multitasking (Office applications, web conferencing, and email) without impacting host system performance. |
| **Virtual RAM** | **8 GB** | Allocated to ensure the system can run Windows 11 and required applications (Office Suite, security software) efficiently without excessive paging/swapping. This meets the performance minimum for a standard knowledge worker. |
| **Virtual Hard Disk (VHD)** | **120 GB** (Dynamically Allocated) | Provides ample space for the OS, installed software, and a moderate amount of local user data, while using minimal physical disk space initially. |
| **Network Adapter** | **Bridged Adapter** | Configured to ensure the VM is a distinct peer on the physical network, allowing it to easily join the domain and access resources as if it were a physical machine. |

---

## Step 3: Virtual Machine Configuration Screenshots

The screenshots below validate the core hardware allocation settings within the virtualization platform (e.g., VirtualBox) **after** the VM has been created and the ISO has been mounted.

| Description | Screenshot |
| :--- | :--- |
| **VM Naming and OS Version and importing Iso Image** | ![Naming of Machine and Widows version](assets/Screenshort7.png){:width="300px"} |
| **CPU and RAM Allocation** | ![Confirming CPU and RAM allocation for VM-NH-WKS-01](assets/Screenshort2.png){:width="300px"} |
| **Configuration Summary** | ![Configuration Summary](assets/Screenshort4.png){:width="300px"} |

---

## Step 4: Technical Justification

The hardware configuration decisions demonstrate adherence to the principle of balancing performance requirements with available resources.

| Hardware Setting | Technical Justification (Why this value?) |
| :--- | :--- |
| **RAM (8 GB)** | Choosing **8 GB** prevents performance bottlenecks caused by excessive paging (using the hard drive as virtual RAM). This minimizes system lag and reduces help desk tickets related to "slow computers." |
| **CPU (2 Cores)** | Allocating **2 cores** is the standard for modern Windows OS performance. It allows the operating system to effectively handle multithreading tasks, such as running a virus scan in the background while the user is actively working on a document, without significant slowdown. |
| **Disk Type (Dynamically Allocated 120 GB)** | Using a **dynamically allocated** disk is a resource management best practice in a virtual environment. It allows the virtual machine to only consume the necessary space on the physical host machine, saving significant storage until the space is actually needed by the user. |