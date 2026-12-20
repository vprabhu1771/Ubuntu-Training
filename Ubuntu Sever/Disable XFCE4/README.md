To disable **XFCE4 Desktop Environment** on Ubuntu Server and use only the terminal login (CLI), follow these steps.

### **1. Stop XFCE4 immediately**

```
sudo systemctl stop lightdm
```

### **2. Disable GUI startup**

Set Ubuntu to boot into terminal mode:

```
sudo systemctl set-default multi-user.target
```

### **3. Disable LightDM**

```
sudo systemctl disable lightdm
```

### **4. Reboot**

```
sudo reboot
```

Ubuntu will now boot directly to the terminal login instead of XFCE4.

### **5. Verify**

After reboot:

```
systemctl get-default
```

Expected output:

```
multi-user.target
```

### **Optional: Completely uninstall XFCE4**

If you don't need the desktop environment anymore:

```
sudo apt purge xfce4 xfce4-goodies lightdm -y
sudo apt autoremove --purge -y
```

**My recommendation:** Since you're using Ubuntu Server in VMware Workstation 12, use steps 1–4 first. You don't need to uninstall XFCE4 unless you want to permanently remove it.

To restore the graphical desktop later:

```
sudo systemctl set-default graphical.target
sudo systemctl enable lightdm
sudo reboot
```
