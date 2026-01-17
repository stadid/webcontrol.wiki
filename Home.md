![webcontrol_wiki](https://github.com/user-attachments/assets/ee6f2412-ba36-4bf1-b9bf-2aaa67f551fb)

***

_**Before proceeding, please ensure you also consult the detailed [Features and Limitations list](https://github.com/stadid/webcontrol/).**_

***

**Welcome to the Webcontrol Wiki!**  
  

This documentation provides comprehensive information about Webcontrol, including its [interface](https://github.com/stadid/webcontrol/wiki/1.-Interface-description-and-screenshots), [hardware requirements](https://github.com/stadid/webcontrol/wiki/2.-Hardware-requirements), [installation](https://github.com/stadid/webcontrol/wiki/4.-Installation-procedure), and [setup](https://github.com/stadid/webcontrol/wiki/5.-Connecting-to-the-heating-system-and-initial-setup) procedures.   

  
_**Introduction**  
If you are reading this, you are likely interested in remotely controlling Vaillant heating systems and possess some related background knowledge._ 
  
 
_In simplified terms, there are **two primary options available:**_
 
* **Manufacturer Solution** – This includes the Vaillant internet gateway (VR9XX series) and a dedicated mobile application on your phone/tablet. It is a **cloud-based** solution, easy to set up, and provides sufficient functionality for system management. This option **requires minimal technical knowledge from the user**.  

* **various [ebusd](https://github.com/john30/ebusd) integrations** (MQTT, Home Assistant, FHEM, Domoticz to name a few). These integrations allow experienced users to manage their systems by directly reading and writing various system parameters. **Not comfortable for the average user**, as it requires deep knowledge of Vaillant systems, how to configure ebusd and several other technically extensive skills.   


_**Now you can try a new solution - Webcontrol.**_  
  
Webcontrol is an easy to use self-hosted standalone solution built on top of ebusd to replace Vaillant remote control system (Internet gateway + MultiMATIC, SensoAPP, MyVaillant, etc.). 
  
_Webcontrol positions itself somewhere in the middle of the above two solutions, as it tries to simplify as much as possible installation and setup procedures, trying to provide to the end user a comprehensive friendly interface.  
Webcontrol do not require any knowledge of ebusd from the user. It features automatic installation (on the supported hardware) and the whole setup process is as simple as setting several checkboxes._  
  
