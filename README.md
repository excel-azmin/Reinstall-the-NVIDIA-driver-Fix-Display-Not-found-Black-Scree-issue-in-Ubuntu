# Reinstall-the-NVIDIA-driver-Fix-Display-Not-found-Black-Scree-issue-in-Ubuntu

## Fix (recommended): Reinstall the NVIDIA driver


```
sudo apt update
sudo apt install --reinstall nvidia-driver-595-open
sudo apt install --reinstall linux-modules-nvidia-595-open-generic-hwe-24.04
sudo update-initramfs -u
sudo reboot
```
