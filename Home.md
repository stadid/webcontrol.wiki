![webcontrol_wiki](https://github.com/user-attachments/assets/ee6f2412-ba36-4bf1-b9bf-2aaa67f551fb)

***

_**In addition to WiKi please carefully read [Features / Drawbacks list](https://github.com/stadid/webcontrol/) in order to clearly understand what Webcontrol can do and what is not possible.**_

***

**Welcome to the Webcontrol Wiki!**  
  
Here you'll find information about Webcontrol, its [interface](https://github.com/stadid/webcontrol/wiki/1.-Interface-description-and-screenshots) and [hardware requirements](https://github.com/stadid/webcontrol/wiki/2.-Hardware-requirements), how to [install](https://github.com/stadid/webcontrol/wiki/4.-Installation-procedure) and [setup](https://github.com/stadid/webcontrol/wiki/5.-Connecting-to-the-heating-system-and-initial-setup) it. 

_Let's start with the basics. If you are reading this page, it could be assumed you are interested in the remote control of the Vaillant heating systems and you have at least some knowledge on the subject._ 
  
 
_If we oversimplify things, **there are two major choices available:**_
 
* **manufacturer solution** which includes Vaillant internet gateway (VR9XX series) and mobile app to be installed on your phone/tablet. **Cloud based solution**, easy to setup, providing sufficient functionality to manage your system. **Requires minimum knowledge level from the user.** 

* **various [ebusd](https://github.com/john30/ebusd) integrations** (MQTT, Home Assistant, FHEM, Domoticz to name a few). Those integrations allows experienced users to manage their systems by directly reading and writing various system parameters. **Not comfortable for average user**, as it requires deep knowledge on how Vaillant systems work, how to configure ebusd and several other technically extensive skills.   


_**Now you can try a new solution - Webcontrol.**_  
  
Webcontrol is easy to use self-hosted standalone solution built on top of ebusd to replace Vaillant remote control system (Internet gateway + MultiMATIC, SensoAPP, MyVaillant, etc.). 
  
_Webcontrol positions itself somewhere in the middle of the above two solutions, as it tries to simplify as much as possible installation and setup procedures, trying to provide to the end user comprehensive friendly interface.  
Webcontrol does not require from user any knowledge of ebusd or how to configure devices connected to ebus. It features automatic installation (on the supported hardware) and the whole setup process is as simple as setting several checkboxes._  
  
