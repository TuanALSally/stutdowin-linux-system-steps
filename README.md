# stutdowin-linux-system-steps

# How to Install Red Hat Enterprise Linux (RHEL) 9.2 on a VM

## 📖 Overview
This guide provides a step-by-step walkthrough for downloading the RHEL 9.2 ISO and setting up a Virtual Machine (VM). 

> **Note:** A free Red Hat Developer account is required to download the official ISO.

---

## 🛠 Prerequisites
Before starting, ensure you have the following:
* A **Red Hat Developer Account** (Free).
* **Virtualization Software** installed (e.g., VirtualBox or VMware).
* At least **20GB of free disk space**.

---

## 🚀 Step 1: Download the RHEL 9.2 ISO
1. Navigate to the [Red Hat Customer Portal](https://access.redhat.com/).
2. Log in with your credentials.
3. Go to the **Downloads** section and select **RHEL 9.2**.
4. Choose the `x86_64` architecture and click **Download**.

![Download Page Screenshot](path/to/your/image.png)

---

## 🖥 Step 2: Create the Virtual Machine
1. Open your VM software (e.g., VirtualBox).
2. Click the **New** button to create a new instance.
3. Configure the settings:
   * **Name:** `RHEL-9.2-Server`
   * **Type:** `Linux`
   * **Version:** `Red Hat (64-bit)`
4. Attach the downloaded `.iso` file in the **Storage** settings.

![VM Settings Screenshot](path/to/your/image2.png)

---

## 💡 Important Notes
* **Licensing:** The Developer Subscription is free for personal use but requires a yearly "renewal" (also free).
* **System Updates:** Once installed, use the command `subscription-manager register` to enable updates.

---

## 🤝 Contributing
If you find an error or want to improve this guide, feel free to open a Pull Request!
