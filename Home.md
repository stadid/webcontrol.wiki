<img width="150" height="150"  src="https://github.com/user-attachments/assets/de410b81-bd9a-4497-922d-83acac78d8c1"/>

**Welcome to the Webcontrol Wiki!**  
  
Here you'll find information about Webcontrol, its [interface](https://github.com/stadid/webcontrol/wiki/Interface-description-and-screenshots) and [hardware requirements](https://github.com/stadid/webcontrol/wiki/Hardware-requirements), and how you can [install](https://github.com/stadid/webcontrol/wiki/Installation-procedure) and use it. 

_Let's start with the basics. If you are reading this text, it could be assumed you are interested in the remote control of the Vaillant heating systems and you have at least some knowledge on the subject._ 
  
 
_If we oversimplify things, **there are two choices available:**_
 
* **manufacturer solution** which includes Vaillant internet gateway (VR9XX series) and mobile app to be installed on your phone/tablet. **Cloud based solution**, easy to setup, providing sufficient functionality to manage your system. **Requires minimum knowledge level from the user.** 

* **various [ebusd](https://github.com/john30/ebusd) integrations** the most popular of which is integration with **Home Assistant**. This integration allows experienced users to manage their systems by directly reading and writing various system parameters. **Not suitable for average user** as it requires deep knowledge on how Vaillant systems work, how to configure ebusd / Home Assistant and several other technically extensive skills.   


**Now you can try a new solution - Webcontrol.**  
Webcontrol is easy to use self-hosted standalone solution built on top of ebusd to replace Vaillant remote control system (Internet gateway + MultiMATIC, SensoAPP, MyVaillant, etc.). 
  
Webcontrol positions itself somewhere in the middle of the above two solutions, as it tries to simplify as much as possible installation and setup procedures, trying to provide to the end user comprehensive friendly interface. Webcontrol does not require from user any knowledge of ebusd or how to configure devices connected to ebus. It features automatic installation (on the supported hardware) and the whole setup process is as simple as just clicking several checkboxes. **It is completely independent solution which could work even without internet connection.**  
  

_**Please carefully read [Features / Drawbacks list](https://github.com/stadid/webcontrol/) in order to clearly understand what Webcontrol can do and what is not possible.**_
