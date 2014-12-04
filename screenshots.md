# Screen Shots of Power Adm

## Power Admin Main Menu

Select the options:
1. Create a LPAR configuration to new LPAR, this function create new change/ticket to execute after configuration or in the future.

2. Execute the LPAR creation (change/ticket) from option 1

3. In the future you can deploy images on LPARs created in option 2

4. Quiting from Power Adm

![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-main.png)

Make ease LPAR configuration without maximum, minimum, calcuting etc. Peoples without expertise in HMC ou Power can do it. 

Default calculations is configurable on [config.py](https://github.com/kairoaraujo/PowerAdm/blob/master/poweradm/config.py)
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-lparconf.png)

If you have various frames on your HMC select the host.
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-selectframe.png)

If the LPAR needs an vSCSI, say yes (y) -- two adapter, one by VIO.
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-vscsi.png)

[ **not tested yet** ] you can add an disk from a Shared Storage Pool, select Storage Pool..
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-vscsi-disk.png)

Add up to three Ethernets, select the Virtual Switch and enter the VLAN ID.
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-network.png)

Add Virtual Fiber Channel (NPIV/HBA), select eh physical path to vfcmap -- two adapters by VIO
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-npiv.png)

Validate your settings for the LPAR.
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-validation.png)

If it's okay, you can run now or save for the future.
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-finalquestion.png)

Run the creation
