# Install Mainsail OS
### 1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/)

### 2. Insert your MicroSD card or mount your compute module into your computer and launch Pi Imager

>[!NOTE]
>
>If running an M8P and CM4 with EMMC you will need to follow the the instructions described in the [Manta M8P V2.0 Manual](https://github.com/bigtreetech/Manta-M8P/blob/master/V2.0/BIGTREETECH%20MANTA%20M8P%20V2.0%20User%20Manual.pdf) on how to enable BOOT mode and mount and flash the OS image using rpiboot to mount the EMMC storage as a drive.
>
>If running an M8P and CB2 you will need to follow the the instructions described in the [Manta M8P V2.0 Manual](https://github.com/bigtreetech/Manta-M8P/blob/master/V2.0/BIGTREETECH%20MANTA%20M8P%20V2.0%20User%20Manual.pdf) for how to enable BOOT mode and the  [CB2 Manual](https://github.com/bigtreetech/CB2/blob/master/BIGTREETECH%20CB2%20User%20Manual.pdf) on how to mount and flash the OS image using RkDevTool.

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

> [!IMPORTANT]
> CAN vs USB
>
>Depending on the hardware and network you choose the steps will be different. The guide will denote USB or CAN, so be sure to follow the correct path for your setup.
>
> **Note: Nitehawk36 = USB & EBB36 = CAN**


## Mainboard

### CAN:

[Prepare your system for CAN (Esoterical)](https://canbus.esoterical.online/Getting_Started.html)  
[Flash your Mainboard with CAN (Esoterical)](https://canbus.esoterical.online/mainboard_flashing.html)

### USB:

#### 1. SSH into your Pi

##### If using MobaXTerm:
![MobaXterm_41eDrHD4MO](https://github.com/user-attachments/assets/6717f4a5-8ffb-4d9b-b8cf-5c5ad6c5564b)

##### If using Terminal/PuTTY/Command Prompt

```
ssh *username*@*IP or hostname*
```

Example: _ssh pi@i3.local_ or _ssh pi@192.168.0.34_
<br/><br/>
#### 2. Make sure all your packages are up to date to avoid any compatibility issues

```
apt-get update && apt-get upgrade -y
```

#### 3. Navigate to your klipper directory:
   
```
cd ~/klipper/
```
<br/><br/>
#### 4. Configure your klipper firmware for the mainboard

```
make menuconfig
```

![MobaXterm_GhVNlhUpUm](https://github.com/user-attachments/assets/d9f9748d-961c-4a69-aae6-2f748a6eb822)  

 _These settings apply to all BTT mainboards running STM32H723 Chipsets_ 
<br/><br/>
#### 5. Compile the firmware

```
make clean
make
```

#### 6. Place your mainboard in DFU mode. The instructions to do so are in your mainboard guide.
 Links to Guides:
  * [BTT Kraken](https://github.com/bigtreetech/BIGTREETECH-Kraken/blob/master/BIGTREETECH%20Kraken%20V1.0%20User%20Manual.pdf)
  * [BTT Octopus Max EZ](https://github.com/bigtreetech/Octopus-Max-EZ/blob/master/BIGTREETECH%20Octopus%20MAX%20EZ%20V1.0%20User%20Manual.pdf)
  * [Octopus Pro V1.1](https://github.com/bigtreetech/BIGTREETECH-OCTOPUS-Pro/blob/master/BTT_Octopus_pro_EN.pdf)
  * [BTT Manta M8P V2.0](https://github.com/bigtreetech/Manta-M8P/blob/master/V2.0/BIGTREETECH%20MANTA%20M8P%20V2.0%20User%20Manual.pdf)
<br/><br/>
#### 7. Verify your device is in DFU Mode.

```
lsusb
```

##### If the device is in DFU mode you should see your device name followed by "in DFU"  
<br/><br/>
#### 8. Flash the USB device using the id found above

```
make flash FLASH_DEVICE= 0483:df11
```

> [!TIP]
>  If the above doesn't work, you need to get your device ID:
>
>```
>ls /dev/serial/by-id/*
>```
>Then flash using your newly found ID
>```
>make flash FLASH_DEVICE= /dev/serial/by-id/*your device ID*
>```
>**Example:** _make flash FLASH_DEVICE= /dev/serial/by-id/usbKlipper_stm32h712xx_41003D001751303232383230-if00_

## Toolhead:

### EBB36 (CAN)

[Flash your Toolhead (Esoterical)](https://canbus.esoterical.online/toolhead_flashing.html)

### NH36 (USB)

[Flash your NH36 (LDO Motors)](https://docs.ldomotors.com/en/Toolboard/nitehawk-36#firmware-setup-and-update)

# Load Printer Configurations

## How our Configurations work

# Configure Toolhead Board

# Configuration Checks
> [!NOTE]
> This section assumes you that your configs have loaded without errors, if you still have issues, please refer to the common issues page before continuing.

## Checking Motor Positions

### We will check motor positions to ensure that we plugged our motors into the appropriate location. Refer to the Visual motor guide above and match them to the locations in your printer.cfg.

### Copy and Paste the following in your Mainsail/Fluidd Console:

#### Left Front Gantry Motor
```
STEPPER_BUZZ STEPPER=stepper_x1
```

#### Left Rear Gantry Motor
```
STEPPER_BUZZ STEPPER=stepper_y
```

#### Right Rear Gantry Motor
```
STEPPER_BUZZ STEPPER=stepper_x
```

#### Right Front Gantry Motor
```
STEPPER_BUZZ STEPPER=stepper_y1
```

#### Left Front Z-Axis Motor
```
STEPPER_BUZZ STEPPER=stepper_z
```

#### Left Rear Z-Axis Motor
```
STEPPER_BUZZ STEPPER=stepper_z1
```

#### Right Rear Z-Axis Motor
```
STEPPER_BUZZ STEPPER=stepper_z2
```

#### Right Front Z-Axis Motor
```
STEPPER_BUZZ STEPPER=stepper_z3
```

## Checking Heaters

> [!NOTE]
> Ensure your thermistor feedbacks are reading correctly for your Hotend and Bed before continuing.

### Test Hotend (Set hotend to 50C and Wait, Turn off heaters when a controlled 50C is achieved)
```
M109 S50
TURN_OFF_HEATERS
```
> [!WARNING]
> If your feedback on your Hotend temperature is not increasing, STOP! Please check wiring and configuration of your hotend and thermistor before continuing.

### Test Bed (Set Bed to 50C and Wait, Turn off heaters when a controlled 50C is achieved)
```
M190 S50
TURN_OFF_HEATERS
```
> [!WARNING]
> If your feedback on your Bed temperature is not increasing, STOP! Please check wiring and configuration of your bed heater circuit and thermistor before continuing.

## Testing Endstops

> [!TIP]
>When testing endstops it is recommended you utilize your phone to access Mainsail/Fluidd. This will allow you to manually query your endstop states while actuating them open and closed. On Mainsail this manual query lives on the machine tab, on Fluidd, this lives on the tune tab.
>
>Also it is important that your endstops are accessible, this is most easily done by manually moving your toolhead to the front left of the machine.

### Testing:

Your Y axis endstop is in the rear right of the printer.

Your X Axis endstop is located on the rear right of your toolhead.

By default your endstops should show OPEN, if this is the case, press them in manually one at a time with your finger and hold, while holding manually refresh your endstop feedback, you should now see the state has changed from OPEN to TRIGGERED.

> [!WARNING]
>If your endstops did not display OPEN when the switch was untouched or did not display TRIGGERED when manually depressed, you should go back and review wiring (Signal/GND) and Board placement/Pin assignment to match the board location to the configuration pin assignment.


# Configure Z-Probe

# Perform PID Tuning

> [!NOTE]
> You should always tune your heater PIDs based on the temperatures you will be running on your machine. Run your PID temperatures for the following:

>## PLA/PETG Machine:
>### Extruder:
>```
>PID_CALIBRATE HEATER=extruder TARGET=200
>```
>### Bed:
>```
>PID_CALIBRATE HEATER=heater_bed TARGET=60
>```

>## ABS/ASA Machine:
>### Extruder:
>```
>PID_CALIBRATE HEATER=extruder TARGET=250
>```
>### Bed:
>```
>PID_CALIBRATE HEATER=heater_bed TARGET=100
>```

# Install 3rd Party Utilities

## Klippain Shaketune

## Motor Sync