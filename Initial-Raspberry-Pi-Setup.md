# Introduction
The following tutorial will guide you through the process of setting up a Raspberry Pi with the Tiberius firmware.

# Configuring the Raspberry Pi
## Enable I2C
On the Raspberry Pi, by default you will boot into a desktop environment, provided a monitor is connected. A keyboard is required to be connected to the Raspberry Pi.

1. Open the terminal by pressing the Windows key and navigating to the terminal using the arrow keys.

2. Type `sudo raspi-config` and use the arrow keys to navigate to Advanced Options.

3. Select I2C and select yes to enable it.

# Setting up a network connection
1. Ensure the Raspberry Pi has a WiFi USB card installed.he following Wifi T cards have been tested and proven to work without any additional drivers required.

2. Type `sudo iwlist wlan0 scan` to scan for WiFi networks.

3. Ensure your WiFi network is listed. If there are a lot of WiFi networks listed, an easy way to check is to use `sudo iwlist wlan0 scan | grep '<SSID>'`, where <SSID> is replaced by the SSID of your network.

4. Type  `sudo nano /etc/wpa_supplicant/wpa_supplicant.conf` in  order to edit the list of stored WiFi networks.

5. Add the following to the file:
    ```
    network={
        ssid="4th Year Design Lab"
        psk="super_secret_password"
    }
    ```

6. Press Ctrl+X, Y, Enter to save the file.

7. Type `sudo reboot` to restart the Pi, the Pi should connect to the network upon startup.

The Raspberry Pi will be assigned an IP address from DHCP.

# Assigning a static IP Address

1. TODO
