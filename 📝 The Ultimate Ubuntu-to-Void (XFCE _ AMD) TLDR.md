# **📝 The Ultimate Ubuntu-to-Void TLDR**

### **📦 Package Management**

* **Sync & Upgrade:** `sudo xbps-install -Su`  
* **Install:** `sudo xbps-install <pkg>` (or `xi <pkg>` with `xtools`)  
* **Remove \+ Clean Orphans:** `sudo xbps-remove -O <pkg>`  
* **Search:** `xbps-query -Rs <keyword>`  
* **Enable Non-Free:** `sudo xbps-install void-repo-nonfree void-repo-multilib-nonfree`

### **⚙️ Service Management (`runit`)**

* **Enable & Start:** `sudo ln -s /etc/sv/<service> /var/service/`  
* **Disable & Stop:** `sudo rm /var/service/<service>`  
* **Check Status:** `sudo sv status <service>`  
* **Restart:** `sudo sv restart <service>`

### **🔋 Power & Filesystem (HP / AMD Laptop)**

* **Check TLP Status:** `tlp-stat -s`  
* **Safe Btrfs Balance:** `sudo btrfs balance start -dusage=50 -musage=50/`  
* **Btrfs Scrub (Monthly):** `sudo btrfs scrub start /`

### **🧹 System Maintenance**

* **Clean Old Kernels:** `vkpurge rm all`  
* **Check What Needs Restarting:** `sudo xcheckrestart`  
* **Fix Broken/Interrupted Updates:** `sudo xbps-reconfigure` 

### **🌐 Network Maintenance**

* **Open a beautiful, keyboard-driven text interface to manage Wi-Fi connections:**  `sudo nmtui`  
* **Scans the airwaves and lists all nearby Wi-Fi networks** `sudo nmcli device wifi list`  
* **Shows all saved networks and which one is currently active.:** `sudo nmcli connection show`