# Device setup
0. Unpack device
1. Do not set up Google account on setup and do not do any software updates
2. Check device out of box has 6.0.1 / 1 March 2016 Security level / Build Number (34.0.A.1.264 / R2A) in Settings -> About phone
3. Tap on build number enough times to 'become developer'
4. Settings -> Developer Options -> Enable USB debugging

Sony Xperia X - CDA, DRM-Keys, Bootloader
It should be known by now that Jolla will be releasing an IMAGE for the Sony Xperia X. The image will only appear for the single-sim version, i. e. F5121. An image for the dual-sim variant (F5122) is not planned at the moment. Nor what the image will cost.
Since I'm impatient in some things, I'm already getting the single-sim variant, but the other reason is that I wanted to write a hotwo as you can prepare your smartphone.
Since I am a Linux user, the following steps have been carried out accordingly under Linux. Windows or MacOS users may need to install the ADB drivers first. Basically, it should be similar for all systems.
 
Topic Guarantee
Unfortunately there is no information on how to flash SFOS to the device. Most likely you will become an AOSP ROM and the matching SFOS ROM Flashen. Accordingly, you have to unlock your bootloader, which in turn will void your warranty:
Terms & conditions
[] I acknowledge that I may void the warranty of my device by unlocking the boot loader.
I acknowledge that, if Sony does perform any warranty repairs, Sony may charge a service fee for additional costs associated with the modified software.
Both must be checked and accepted to get the unlock code.
The question is, can Sony tell if you unlocked your bootloader on your phone or not? You may have to get the unlock code and then decide otherwise and not unlock your bootloader. Then you should continue to have the guarantee claims. If you know more about it or have experience, feel free to contact me.
 
What do I want to do with this howto?
First things first. With this Howto, I will NOT give you a WARRANTY that you can restore Sony's warranty. It's just a theory! And I can't tell you if it really works! And I do NOT assume any liability & warranty if YOU shoot your smartphone. If the manual should have a mistake, please let me know.
It's like this: The Sony devices have received a certain firmware version. Often adapted to the mobile phone provider. For example, on the T-Com devices there is a branding that shows the company logo when booting and also includes any pre-installed apps. The serial number or IMEI number will most likely have the information somewhere in the Sony system that the device has actually received a certain firmware (Customization Version). When downgrading, a different firmware is usually used, since it is very often the case that the specific firmware cannot be found on the net, let alone downloaded. However, it would still be wise to read out this customization version to possibly return to it later. The appropriate FTF file with the correct CDA information can be created by XperiFirm.
In addition, Sony devices have so-called "DRM keys". When the bootloader is unlocked, these are lost. However, you can save them, but only under Android 6.0. x. Therefore, some people will have to downgrade their device.
If the device has to be sent in for repair, you can close the correct firmware bottles (6.0. x), restore the DRM-Keys, close the bootloader and best of all update it to the current firmware.
 
## Prearrangement
1. read through the instructions in peace and quiet.  
2. back up all your files on your phone. After downgrading or unlocking the bootloader all data will be lost!
For downgrading you need the Flash tool[Full edition (0.9.23.1)] http://www.flashtool.net/downloads.php
4. unpack and move the folder to any location (ideally: /home/USER/)
5) Additionally download the "Patch from 0.9.23.1 to 0.9.23.2" on the same page. The file is called "x10flasher. jar" and has to be replaced with the old one in the[Full edition (0.9.23.1)].
6. if you have Android 7. x pre-installed on your device, you need the appropriate Android 6.0.1 image for the Sony Xperia X. Using XperiFirm you can download the Android 6.0.1 FTF file: https://forum.xda-developers. com/crossdevice-dev/sony/pc-xperifirm-xperia-firmware-downloader-t2834142
7. and last but not least backup-TA to read the DRM keys: https://forum.xda-developers. com/devdb/project/dl/? id=22173

## Finding out the Customization Version
Downgrade (if Android 7. x)
Saving DRM keys
Bootloader Unlock

1.	Find out CDA
The first and easiest step: find out the customization version. In this step it doesn't matter which Android version you are currently on.
1. opens the Phone App
Enter the following code: *#*#7378423#*#*
3. now go to Service Info > Software Info
4. now scroll down to "Customization Version:" and make a note of the info. For example, my device has the 1302-4806_R5C
5. under "https://xpericheck.com/device/F5121" you can see what firmware you have. With my device e. g."1302-4806" you can see that it is a T-Com firmware: Telekom. de DE. Unfortunately Xperifirm does not offer a suitable FTF file which I can download directly. But don't worry, you can create your own firmware.

 
## Downgrading 

Downgrading is only necessary if Android 7 (Nougat) is installed on your smartphone. If you have Android 6 (Marshmallow) skip downgrading and continue saving with DRM-Keys!
1. As described above: Secure all your data!
2. resets the device to factory defaults "Settings > Save & Reset > Scroll down to" Reset to factory defaults "> RESET TELEPHONE
After restarting, follow the steps that appear on your phone.
4. activates the developer mode: Setting > About the phone > Tap 7x on build number > Returns to the setting > Developer option > Scrolls down and activates USB debugging and confirms it with OK
5. drive the smartphone down again
6. open your terminal on your PC and go to the path where you unpacked the flash tool and enter the following command line: /FlashTool
7. after the tool is fully loaded we close it again.
8. under "Preparation" you will find the link to XDA Developers. There you can download the *. exe file. However, Linux users still have to type in a few command lines - Answers every question with "Y". If you get an error message at "cert-sync" it's not so bad, it works anyway.
9. sudo apt-get install mono-complete
10. sudo cert-sync /etc/ssl/certs/ca-certificates. crt
11. sudo certmgr -ssl -m https://software.sonymobile.com
12. restarts the FlashTool with root right again.
13. above you have several symbols, click on the black white and round logo with the letters XF.
14th Xperifirm starts in the new window. On the left side of the 2016 list, select Xperia X - Suzu and F5121.
15 All available firmware is now listed on the right. Scrolls all the way down and selects 1301-2283 - Internal - Commerial and Journalists.
Further to the right you can see the matching Android 6.0.1 firmware (34.0. A. 1.264 / R2A) under "Aviable Firmware". Click on it once and a new window will open. There you can see more information and the size of 2,55GB. Now click on Download. XperiFirm now downloads the appropriate firmware and converts it into an FTF file. This may take some time depending on your PC's performance.
Now closes all XperiFirm windows and the flash tool.
18. starts the flash tool without root:. /FlashTool
Now hold down the VOL DOWN on your smartphone, i. e. press the SILENT button and close the USB cable on your computer. The device should now be recognized by the FlashTool (INFO - Device connected in flash mode). The lamp should jump from red to green at the top.
Now click on the flash icon in the upper left corner and select Flash Mode in the new window > click OK
21. at "Source folder" we change to "/home/NAME/. flashTool/firmwares". With NAME you will of course use your username.
22. you should find the entry Sony Xperia X in the firmware area. Click the black arrow to the left of the text. F5121 should now appear underneath. Again on the black arrow > Commercial Journalists and once again on the black arrow > 34.0. A. 1.264. We choose this.
23. right at Wipe we choose everything from APPS_LOG, DIAG, SSD, USERDATA
24. Now we click on Flash in the bottom right corner and it can take some time until it starts and you get the question "A FSC script is found: 34.0. fsc. Do you want to use it?" Answer her YES. Wait until the procedure ends
25. After the firmware has been flashed, disconnect the smartphone from the cable and start it. Click OK to confirm the info with NFC.
26. Quickly reactivate USB debugging and we'll go to the next step!

## Saving DRM Keys
Reading out the DRM keys is quite easy. After downgrading, the smartphone needs to be briefly configured to enable USB debugging again, see above.
1. connects the smartphone to the computer via USB cable
In the terminal (PC) change to the path where you unpacked backupTA_v2.
3. we now grant backupTA. sh access rights: chmod +x backupTA. sh
4. and start the tool: sudo. /backupTA. sh
The tool instantly backs up the DRM keys and stores them in the main folder. The tool names the file like this: TA ModelNumber Serial Time Stamp. img
Read the file only once and check if the files have a size of 2.097.152 bytes, if not, delete the file and start Tool again.
7. if everything worked out, continue with the unlock bootloader
 
## Bootloader Unlock
### Method 1: Unlock code request via Sony site and enter via terminal

The unlocking itself is relatively quick. Remember that your IMEI number will be flagged by Sony and you have no guarantee!
Go back to the Settings > Developer Option > Enable OEM unlock and confirm with ACTIVATE.
Two. Now we need the unlock code. You can get it on the Sony site. SONY PAGE  https://developer.sonymobile.com/unlockbootloader/email-verification/ 
3. enter a valid e-mail address. You will receive an email where you can complete the verification by clicking on "Click here to proceed".
4. a new tab opens where you have to enter your IMEI number (IMEI No. you will find e. g. in which you can call *#06#). Additionally you have to click on the two agreements below. This will void your warranty and any repair will be charged. If you agree to this, click on "Submit".
5. now you get your bootloader unlock code which looks like this: 
fastboot -i 0x0fce oem unlock 0xXXXXE6DXXXXXXBA3XX
Six, we'll turn off the phone. Hold the VOL UP, that is PLUS button and connect the device via USB cable to the PC. Now you are in Fastboot Mode
7. enter YOUR OWN unlock code in the terminal (example): 
fastboot -i 0x0fce oem unlock 0xXXXXE6DXXXXXXBA3XX
The phone deletes all files and starts normally.
9. the smartphone starts and you get the message that your phone is unlocked:"Your device has been unlocked and can't be trust.
10. enable USB debugging again
 
### Method 2: Bootloader via FlashTool Unlock

Go back to the Settings > Developer Option > Enable OEM unlock and confirm with ACTIVATE.
2. start FlashTool with root permissions
3. Click on "BLU" at the top
4. follow the instructions: turn off the Smartphone, hold down the VOL-DOWN button and connect the USB cable.
5. Remove the USB cable, hold down the VOL-UP button and connect the USB cable again.
A new window will open where you can see your IMEI number. Click on "Get Unlock Code" below
Now your web browser will open and you will be taken directly to the Sony site.
8. at the bottom select the Xperia X under "Select your device" and click on Continue.
9. enter a valid e-mail address on the next page. You will receive an email where you can complete the verification by clicking on "Click here to proceed".
A new tab opens where you have to enter your IMEI number, see FlashTool. Additionally you have to click on the two agreements below. This will void your warranty and any repair will be charged. If you agree to this, click on "Submit".
Now you will be redirected to another page where you will find a description of how to enter the unlock code. Which we shouldn't be interested in because we do it over the FlashTool. Scroll down completely until you see your unlock code: e. g: fastboot -i 0x0fce oem unlock 0x4B679BFDXXXXXXXXXX ". Copy only this area "4B679BFXXXXXXXXXXXXXX" and paste in the FlashTool under "Unock Code" and click on "Unlock".
The smartphone starts and you get the message that your phone is unlocked:"Your device has been unlocked and can't be trust.
13. enable USB debugging again

That's it! You have now successfully read out your CDA, possibly made a downgrade, backed up the DRM keys and unlocked your bootloader.

AND IF YOU WANT TO GO BACK TO ANDROID SAFELY

# Sony Xperia X - Resetting to factory settings
 
 
How to completely reset your Xperia X back to factory settings. There are some reasons, either you don't like Sailfish OS, you want to sell the device or send it in for repair. The last one is not guaranteed, because you had to unlock the bootloader before. Nevertheless, I'll explain how to install the DRM-Keys on your device and how to install the correct CDA firmware.
 
What do we need?
**Flashtool + XperiFirm**
**Android 6.0.1 (Commercial and Journalists)**
**Android Firmware with your CDA/Branding**
**TWRP-Recovery (Download)**
**your saved DRM-Keys file**
**approach**

The following steps are taken. First we play Android 6.0.1, then TWRP to import the DRM keys. We get the right firmware with the right CDA/Branding information and transfer it to your smartphone.
 
## Android 6.0.1 Flashing

 
We already have the matching FTF file from part 1, if not, please read the first part.
Starts the flash tool without root privileges: sudo. /FlashTool
Click on the flash symbol in the upper left corner and in the new window "Flashmode".
Switches to the FlashTool path under Source folder: /home/YOUR_NAME/. flashTool/firmwares
On the left under Firmware we follow the path "Sony Xperia X > F5121 > Commercial and Journalists > 34.0. A. 1.264".
To the right of Wipe under Sin we select everything from "APPS_LOG, DIAG, SSD, USERDATA" and click on "Flash" at the bottom right. Preparing the flash process
You will be prompted to hold the VOL-DOWN button and plug in the microUSB cable. After you have done that, after a few seconds a window will open asking if you want to use the 34.0. fsc script, to which we answer with "YES".
As soon as the flash process is finished you will be asked to disconnect the microUSB cable and start the smartphone.
Skip all questions and settings that are asked at the start to get into the menu.
Go to Settings > About the phone > tap build number 7 times to activate the developer option. Activates "USB debugging". Turns the unit off.
 
## TWRP recovery

 
Open the terminal and change to the folder where you downloaded the TWRP image.
with the following command line flash us TWRP (red mark may differ): sudo fastboot flash recovery twrp-3.1.1.1-suzu-2017.07.16. img
Unplug the cable and start the phone with VOL-DOWN + On/Off button pressed and release the power button when the phone is turned on. TWRP is started.
 
## Importing DRM Keys

 
We are located and in TWRP-Recovery
Connects the device to the PC via USB cable
Now copy your TABackup (e. g. TA_F5121_BHXXXXXK_20170703-2149. img) located in the "backupTA_v2 folder" to your smartphone. Renames the file best in TAbackup. img!
In TWRP we start the file manager "Advance > File Manager" and go to the "external_sd" folder. There we find our TAbackup. img files. Hold the file and copy it. Then go back to the root directory and follow the path "/data/local/tmp" and insert the file by pressing the blue button in the bottom right corner.
On the PC, enter the following in the terminal: adb shell dd if=/data/local/tmp/TAbackup. img of=/dev/block/bootdevice/by-name/TA
Disconnect the USB cable and switch the device off again: TWRP > Reboot > Shutdown
 
## Android with real CMA/Branding Flashen

 
Starts the FlashTool with root-calculator: sudo. /FlashTool
Click in the middle on the black XF symbol
We follow the following path (left) Smartphone (2016) > Xperia X (suzu) > F5121
on the right side we select our CDA Firmware. Since my device was from the Telekom my suitable firmware would be the "1302-4806? If you click on the line, the appropriate firmware appears on the right (in my case 34.0. A. 1.264) and we click on it once. In my case it would be 34.0. A. 1.264
a new window appears. There we can download the firmware directly.
After downloading we close XperiaFirm. In FlashTool we are asked if this script should be used? Let's answer with YES. FlashTool prepares the firmware and saves it in the correct path.
Now we follow the step "Android 6.0.1 Flashen" above once more, but take our newer firmware instead. Under Wipe Sin we select everything from "APPS_LOG, DIAG, PERIST, QNOVO, SSD, USERDATA". It is possible that there are fewer entries in your firmware.
DRM keys
 
To check the DRM-Keys status we call following code: *#*#7378423#*#*
Click on "Service tests > Security" - WIDEVINE and CKB should now have the status:
**[Key OK][Acive]. OTP_LOCK_STATUS: LOCKED**. Thus our DRM-Keys are available again.
 
Congratulations! You have now completely reset the device to factory settings. The bootloader is closed when a normal FIrmware is installed. The safety warning disappears when the device is booted.

**Source**:
- Based on the tutorial on sailfishmods.de by "sailfishmods" translated and edited GynTh0r

