# EagleEye Object Detection Installation & Setup

This page provides the steps to install and set up the EagleEye Object Detection software, including instructions for systems with a Google Coral TPU for faster inference times.

---

## Initial Installation

Once you have logged in with ssh, enter the commands one-by-one into your terminal:

```bash
sudo su
    # Makes you an admin user

cd ~ 

curl -sSL https://raw.githubusercontent.com/frc3322/EagleEye-Object-Detection/main/Installer/install.sh | bash
    # Installs all of the required software

# IF you are using a Google Coral TPU, run this installer:
curl -sSL https://raw.githubusercontent.com/frc3322/EagleEye-Object-Detection/main/Installer/coral_install.sh | bash
```

---

## Managing the EagleEye Service

You can use the following commands to interact with the EagleEye service:

```bash
# Stop the service
systemctl stop EagleEye.service

# Restart the service
systemctl restart EagleEye.service

# Reload the service
systemctl reload EagleEye.service

# Enable the service to start at boot
systemctl enable EagleEye.service

# Disable the service from starting at boot
systemctl disable EagleEye.service

# Get the status log of the service
systemctl status EagleEye.service
```

---

## Setup For Coral TPU

It is recommended to use a Google Coral TPU for faster inference times. If you did not install the Coral TPU support earlier, run the following command:

```bash
# Run the Coral TPU installer:
curl -sSL https://raw.githubusercontent.com/frc3322/EagleEye-Object-Detection/main/Installer/coral_install.sh | bash
```

After running the installer, your Edge TPU will be set up and ready to use. Simply [export](https://github.com/frc3322/EagleEye-Object-Detection/wiki/exporting-converting-your-model) your YOLO file as an "edgetpu" and then run your application.

---

You now have the EagleEye Object Detection software installed and configured. Enjoy your enhanced edge computing setup!