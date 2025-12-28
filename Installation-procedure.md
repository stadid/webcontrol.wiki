1. **Download installation USB zip archive**  
Go to https://github.com/stadid/webcontrol/releases and choose most up to date **installation USB zip archive** version (do not mix with update zip versions!). Once downloaded it's recommended to verify SHA checksum to ensure file integrity.  
  

2. **Prepare installation USB drive**  
Get yourself a USB drive with capacity **over 2Gb** and format it in **FAT32** (put any volume label you like). Extract contents of the downloaded zip archive **to the root of the USB drive**. After you perform the above operations root of your installation USB should look like on the screenshot below.  
  
   <img width="176" height="240" alt="usb_root" src="https://github.com/user-attachments/assets/9d4a2a6d-d399-4e7d-80be-dc24f4f3dc75" />
  
   

***

**IMPORTANT NOTICE!**  
Below instructions and screenshots applies ONLY to the supported mini-PC models (**Beelink T4 Pro** and **Beelink T5**). See [Hardware requirements](https://github.com/stadid/webcontrol/wiki/Hardware-requirements) section for details. If you are using another mini-PC model automatic installation procedure most probably WILL FAIL! In case you are using unsupported mini-PC model you have to install Webcontrol drive image manually by using Clonezilla menus.  
 
_**During Webcontrol installation ALL DATA inside mini-PC will be overwritten!**_  
  
 
_**Please keep in mind that even with supported hardware screenshots below could differ from the real situation**, so do not panic! If you encounter such situation try to use this instructions as a general guideline adopting it to your situation._  
 

***
  
  
3. **Boot Mini-PC with installation USB**  
Connect Mini-PC to the monitor/TV and keyboard. Insert installation USB you prepared during previous steps and press power button, after that press **F7** key. Boot menu should appear. In the boot menu select you flash drive (depending on your drive this string could look completely different than one on the screenshot below).  

    <img src="https://github.com/user-attachments/assets/efbd61ec-0588-47c9-bf14-2e1bd425bcfc"/>

 
4. **Starting installation**  
After Mini-PC boots from usb, Clonezilla menu appears with automatic install entry already selected. You can wait for automatic execution or press ENTER to start installation procedure immediately. Installation procedure is fully automatic and **does not require any user interaction**. 

    <img src="https://github.com/user-attachments/assets/bc4c3da8-40dc-4c59-9046-a09a5e9f926c"/>


5. **Finalizing installation**  
Wait until you'll be prompted to Reboot / Power off / Enter command prompt. Choose **Power off**. If you receive any errors during installation it could be caused by corrupted download file or bad USB flash drive. Try to start installation once again or re-download file and/or use another USB drive.  
  
 
    <img src="https://github.com/user-attachments/assets/ab9e9615-c9c3-424d-b14c-d736b40900f6"/>  

6. **Identifying mini-PC IP address**  
After successful installation remove USB drive / keyboard from mini-PC leaving it connected to monitor/TV. Afterwards connect mini-PC to your LAN by Ethernet cable and switch mini-PC on. Wait until mini-PC loads. IP address received by mini-PC will be displayed on top left of the screen.  
 - If you see address **127.0.1.1** it means that your mini-PC failed to get IP address from your router. Check your cable/router settings and try to reconnect network cable.  
 - If you see address **different from 127.0.1.1** it means that IP address was assigned successfully. (On the screenshot below mini-PC obtained IP address 192.168.10.139). 

![identify_ip_address](https://github.com/user-attachments/assets/5ea12555-572d-4e40-a5eb-5b62ac02a2fd)

7. **Congratulations!**  
You've successfully installed Webcontrol. Now proceed to [Connecting Webcontrol to your heating system and initial setup](https://github.com/stadid/webcontrol/wiki/Connecting-to-the-heating-system-and-initial-setup).
