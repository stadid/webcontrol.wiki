![webcontrol_wiki](https://github.com/user-attachments/assets/ee6f2412-ba36-4bf1-b9bf-2aaa67f551fb)

***

_**Before proceeding, please ensure you also consult the detailed [Features and Limitations list](https://github.com/stadid/webcontrol/).**_

***

### Architecture & Transparency Note
Webcontrol is distributed as a pre-built OS/VM appliance (`ebusd` + Perl web backend). All `ebusd` configuration files and selected web scripts are plain-text and user-auditable, while core controller-logic Perl modules are protected(if we can talk about protection of the Perl code). The system has **no pre-configured external servers, cloud dependencies, or telemetry** — root credentials are included with the VM archive so you can inspect the OS, audit network traffic, and verify everything locally before connecting it to your heating bus.

Beyond the product itself, **Webcontrol actively contributes back to the open-source `ebusd` ecosystem.** Learn more about the project's development history and community roots in the project Wiki **[7. History, Community & Open‐Source Contributions](https://github.com/stadid/webcontrol/wiki/7.-History,-Community-&-Open%E2%80%90Source-Contributions)**.

***

**Welcome to the Webcontrol Wiki!**  
  

This documentation provides comprehensive information about Webcontrol, including its [interface](https://github.com/stadid/webcontrol/wiki/1.-Interface-Description-and-Screenshots), [hardware requirements](https://github.com/stadid/webcontrol/wiki/2.-Hardware-Requirements), [installation](https://github.com/stadid/webcontrol/wiki/4.-Installation-Procedure), and [setup](https://github.com/stadid/webcontrol/wiki/5.-Connecting-to-the-Heating-System-and-Initial-Setup) procedures.   

  
_**Introduction**  
If you are reading this, you are likely interested in remotely controlling Vaillant heating systems and possess some related background knowledge._ 
  
 
_In simplified terms, there are **two primary options available:**_
 
* **Manufacturer Solution** – This includes the Vaillant internet gateway (VR9XX series) and a dedicated mobile application on your phone/tablet. It is a **cloud-based** solution, easy to set up, and provides sufficient functionality for system management. This option **requires minimal technical knowledge from the user**.  

* **[Ebusd](https://github.com/john30/ebusd) Integrations** – such as MQTT, Home Assistant, FHEM, and Domoticz enable experienced users to manage their systems by directly reading and writing system parameters. These are **not suitable for the average user**, as they require in-depth knowledge of Vaillant systems, ebusd configuration, and other advanced technical skills.


_**Introducing Webcontrol**_  
  
Webcontrol is a new, easy-to-use self-hosted standalone solution built on ebusd, designed to replace the Vaillant remote control ecosystem (including the Internet Gateway, MultiMATIC, SensoAPP, MyVaillant, etc.). 
  
_Positioned between the two options above, Webcontrol simplifies installation and setup as much as possible while delivering a comprehensive, user-friendly interface._  
  
_No prior knowledge of ebusd is required. Webcontrol features automated installation (on supported hardware), and the entire setup process is streamlined to involve only a few checkbox selections._  
  
