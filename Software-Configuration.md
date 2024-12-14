# Install Mainsail OS
### 1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

### 2. Insert your MicroSD card into your computer and launch Pi Imager

### 3. Choose your device
![rpi-imager_L8UNHyBj40](https://github.com/user-attachments/assets/6b2f7067-156e-4347-bd8a-dc0e7121c77e)

### 4. Choose your OS:
   * Navigate `Other Specific-Purpose OS -> 3D Printing -> MainsailOS -> Mainsail OS x.x.x - Raspberry Pi (64 bit)`  

![rpi-imager_3YeTl0uod9](https://github.com/user-attachments/assets/6c285c9a-11f6-42e2-85e6-f1545454390a)

### 5. Click Next and Edit Settings:  

   **Modify the following:**  

   * General:
     * Set your custom hostname (example: i3.local)
     * Configure your login and password
     * Enter your WLAN settings
     * Assign your appropriate locale
   * Services:
     * Enable SSH

### 6. Proceed with Flash!

### 7. Reinsert the SD card into your Pi
  
# Flash Mainboard & Toolhead Board

## Mainboard



### 1. SSH into your Pi

![MobaXterm_41eDrHD4MO](https://github.com/user-attachments/assets/6717f4a5-8ffb-4d9b-b8cf-5c5ad6c5564b)

### 2. Navigate to your klipper directory:
   
```
cd ~/klipper/
```

### 3. Configure your klipper firmware for the mainboard

```
make menuconfig
```
USB:
* [BTT Octopus Pro V1.1](https://ibb.co/5K2RWVh)
* [BTT Octopus Max EZ](https://ibb.co/5K2RWVh)
* [BTT Kraken](https://ibb.co/5K2RWVh)

# Load Configurations

# Configure Toolhead Board

# Configuration Checks

# Configure Z-Probe

# Perform PID Tuning

# Install 3rd Party Utilities

## Klippain Shaketune

## Motor Sync