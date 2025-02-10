# How to Update and Change Settings on EagleEye  

## Changing Settings  

To modify settings, first clone the repository or open it in VS Code or PyCharm on a laptop.  

### Clone the Repository  
Run the following command to clone the repository:  
```bash
git clone https://github.com/frc3322/EagleEye-Object-Detection.git
```
Then, check out the latest release:  
```bash
git checkout $(git describe --tags `git rev-list --tags --max-count=1`)
```  

### Modify Settings  
1. Open the project in VS Code or PyCharm.  
2. Navigate to `src/constants/`.  
3. If you are using a system with a graphical interface, run:  
   ```bash
   python3 constants_gui.py
   ```
   If you are on a terminal-based system or connected via SSH, run:  
   ```bash
   python3 constants_terminal_gui.py
   ```  

### Apply Changes  
1. **Connect to the robot Wi-Fi.**  
2. Run the updater script:  
   ```bash
   python3 UPDATER/updater.py
   ```
   If the script fails, specify the device hostname:  
   ```bash
   python3 UPDATER/updater.py -H <hostname>
   ```

---

## Updating EagleEye  

Updating EagleEye follows a similar process as changing settings.  

### If You Don't Have the Repository  
Clone the repository and check out the latest release:  
```bash
git clone https://github.com/frc3322/EagleEye-Object-Detection.git
git checkout $(git describe --tags `git rev-list --tags --max-count=1`)
```

### If You Already Have the Repository  
Ensure you are on the latest release by checking out the most recent tag:  
```bash
git checkout $(git describe --tags `git rev-list --tags --max-count=1`)
```

### Apply the Update  
1. **Connect to the robot Wi-Fi.**  
2. Run the updater script:  
   ```bash
   python3 UPDATER/updater.py
   ```
   If the script fails, specify the device hostname:  
   ```bash
   python3 UPDATER/updater.py -H <hostname>
   ```  