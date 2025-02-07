# EagleEye Object Detection Installation & Setup

This page provides the steps to install and set up the EagleEye Object Detection software, including instructions for systems with a Google Coral TPU for faster inference times.

---

## Initial Installation

Once you have logged in with ssh, copy and paste the commands all at once into your terminal:

```bash
sudo bash <<'EOF'
# Change to the root user's home directory
cd ~

# Fetch the latest release tag from GitHub
LATEST_TAG=$(curl -s https://api.github.com/repos/frc3322/EagleEye-Object-Detection/releases/latest | \
             grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/')
echo "Using release tag: $LATEST_TAG"

# Download and run the installation script from the latest release
curl -sSL "https://raw.githubusercontent.com/frc3322/EagleEye-Object-Detection/${LATEST_TAG}/Installer/install.sh" | bash

# If you are using a Google Coral TPU, run this installer:
curl -sSL "https://raw.githubusercontent.com/frc3322/EagleEye-Object-Detection/${LATEST_TAG}/Installer/coral_install.sh" | bash
EOF
```

---

## Managing the EagleEye Service

You can use the following commands to interact with the EagleEye service:

```bash
# Stop the service
sudo systemctl stop EagleEye.service

# Restart the service
sudo systemctl restart EagleEye.service

# Reload the service
sudo systemctl reload EagleEye.service

# Enable the service to start at boot
sudo systemctl enable EagleEye.service

# Disable the service from starting at boot
sudo systemctl disable EagleEye.service

# Get the status log of the service
sudo systemctl status EagleEye.service
```

---

## Setup For Coral TPU

It is recommended to use a Google Coral TPU for faster inference times. If you did not install the Coral TPU support earlier, run the following command:

```bash
sudo bash <<'EOF'
# Fetch the latest release tag from GitHub
LATEST_TAG=$(curl -s https://api.github.com/repos/frc3322/EagleEye-Object-Detection/releases/latest | \
             grep '"tag_name":' | sed -E 's/.*"([^"]+)".*/\1/')
echo "Using release tag: $LATEST_TAG"

# Run the Coral TPU installer:
curl -sSL "https://raw.githubusercontent.com/frc3322/EagleEye-Object-Detection/${LATEST_TAG}/Installer/coral_install.sh" | bash
EOF
```

After running the installer, your Edge TPU will be set up and ready to use. Simply [export](https://github.com/frc3322/EagleEye-Object-Detection/wiki/exporting-converting-your-model) your YOLO file as an "edgetpu" and then run your application.

---

You now have the EagleEye Object Detection software installed and configured. Enjoy your enhanced edge computing setup!