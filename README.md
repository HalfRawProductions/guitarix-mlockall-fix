# _Problem_

<img width="470" height="173" alt="mlockall_error_message" src="https://github.com/user-attachments/assets/cc6a7df7-f28b-4cd1-9338-75737bed4d31" />


# Solution - solution A for CachyOS, B for Non Arch


# CachyOS (SOLUTION A)
-------------------------------------------------------------
# Add user to audio group
sudo usermod -a -G audio $USER

# Locate file where change is needed
sudo nano /etc/security/limits.conf

# Add these two lines at the ond of the file
@audio   -  rtprio   95
@audio   -  memlock  unlimited

# Save (Ctrl + x, y, Enter) and reboot
reboot




# Non Arch (SOLUTION B)
--------------------------------------------------------------
# Edit the systemd user configuration file:
sudo nano /etc/systemd/user.conf

# Under [Manager] override the default limits:
DefaultLimitMEMLOCK=unlimited
DefaultLimitRTPRIO=98

# Save file (Ctrl + x, y, Enter) and reboot
reboot





