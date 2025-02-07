# Installing Your OS on a Raspberry Pi

This guide explains how to install a Linux operating system on your Raspberry Pi using the [Raspberry Pi Imager](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/). Follow the steps below to flash the OS onto your microSD card, configure settings (including enabling SSH), and connect to your Raspberry Pi via SSH.

---

## Prerequisites

- **Hardware:**
  - A Raspberry Pi
  - A microSD card
  - A computer with a microSD card reader
  - A USB-C charger for the Raspberry Pi

- **Software & Network:**
  - [Raspberry Pi Imager](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/) installed on your computer
  - A network connection (Wi-Fi or Ethernet) that your Raspberry Pi will use for remote access

---

## Step 1: Download and Install Raspberry Pi Imager

1. **Download** the Raspberry Pi Imager from the [Official Site](https://www.raspberrypi.com/news/raspberry-pi-imager-imaging-utility/).
2. **Install** and launch the application on your computer.

---

## Step 2: Choose Your Operating System

1. **Select OS Option:**
   - In the Raspberry Pi Imager, click on **"Raspberry Pi OS (Other)"** to view additional operating system options.
   
   <img width="687" alt="image" src="https://github.com/user-attachments/assets/ee62b2e3-4fb9-43b6-bf8c-569187967602" />

2. **Select "Raspi OS Lite":**
   - This lightweight version of Raspberry Pi OS is ideal for fast object detection.

---

## Step 3: Select Your microSD Card

1. **Insert** your microSD card into your computer.
2. **Select the Device:**
   - In the Imager, choose your microSD card as the target for writing the OS image.
   
   <img width="688" alt="image (2)" src="https://github.com/user-attachments/assets/15d329b7-5205-40f3-862d-345fec3932a1" />

---

## Step 4: Configure Settings and Enable SSH

1. **Access Advanced Settings:**
   - Click **"Next"** and then **"Edit Settings"** in the Imager.
   
   <img width="538" alt="image (3)" src="https://github.com/user-attachments/assets/1695b61f-5878-402f-bc7e-c2ce7eb5d3a9" />

2. **Set Your Credentials:**
   - **Hostname:** Choose a memorable hostname.
   - **Username:** Define a username.
   - **Password:** For example, use `robots` as the password. Make sure to note these credentials for later remote access.
   
3. **Enable SSH:**
   - Scroll to the **"Services"** section and ensure that SSH is enabled. If it isn’t already active, toggle it on.
   
   <img width="538" alt="image (4)" src="https://github.com/user-attachments/assets/ae7be30c-b940-45f5-8069-26f15dbbf95a" />
   
4. **Confirm Settings:**
   - When prompted, click **"Yes"** to confirm your settings.
   - Finally, click **"Write"** to flash the OS image onto your microSD card. Wait until the writing process is complete.

---

## Step 5: Boot Up Your Raspberry Pi

1. **Insert the microSD Card:**
   - Once the flashing process is complete, remove the microSD card from your computer and insert it into your Raspberry Pi’s microSD card slot.
2. **Power On:**
   - Connect your Raspberry Pi to a power source using a USB-C charger. The Pi will begin its boot-up process.

---

## Step 6: Connect to Your Raspberry Pi via SSH

1. **Network Connection:**
   - Ensure that your computer is connected to the same network as your Raspberry Pi (for example, the guest Wi-Fi or the network you configured).
2. **Open a Terminal:**
   - On your computer, open a terminal (or command prompt).
3. **SSH Command:**
   - Type the following command, replacing `<username>` and `<hostname>` with the hostname and username you set during configuration:

     ```bash
     ssh <username>@<hostname>
     ```
   
   <img width="570" alt="image (5)" src="https://github.com/user-attachments/assets/18b7cd32-fd8e-467a-8a7f-18e73a323c7d" />

4. **Log In:**
   - When prompted, enter the password you configured earlier.

---

## Conclusion

You have now successfully installed Raspberry Pi OS on your Raspberry Pi, configured it with SSH enabled, and connected to it remotely via SSH. You are ready to install EagleEye: [Installation Page](https://github.com/frc3322/EagleEye-Object-Detection/wiki/installation).

For more details and troubleshooting tips, consult the [official Raspberry Pi documentation](https://www.raspberrypi.com/documentation/)].

---

*This wiki page was last updated on February 6, 2025.*