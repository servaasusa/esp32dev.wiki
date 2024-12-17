1. Run the following on Host Admin PowerShell:
```
winget install usbipd
wsl --update
wsl --set-default-version 2
wsl --install -d Ubuntu-24.04
```

2. Run the following commands on the Ubuntu distro:
```
sudo apt update && sudo apt upgrade -y && \
sudo apt-get install -y libusb-1.0 python3-pip python3-venv  && \
curl -fsSL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules | \
sudo tee /etc/udev/rules.d/99-platformio-udev.rules && \
sudo usermod -a -G dialout $USER && sudo service udev restart

```

3. Connect the UART and Debugging USB cables and run the following on the host:
```
#for ESP32-S3 UART = (10c4:ea60) USB builtin JTAG = (303a:1001)
usbipd bind --force -i 10c4:ea60
usbipd bind --force -i 303a:1001
usbipd attach --wsl -i 10c4:ea60
usbipd attach -a --wsl -i 303a:1001
```
*note (-a) Auto Attach will re-attach when board resets making it easier to debug

