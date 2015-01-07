# Screenhots of Power Adm

## Power Admin Main Menu

Select the options:
1. Create a LPAR configuration to new LPAR, this function create new change/ticket to execute after configuration or in the future.

2. Execute the LPAR creation (change/ticket) from option 1

3. Deploy images on LPARs created in option 2

3. Clear configs used to OS Deploy with NIM Server

4. Quiting from Power Adm

### LPAR Configuration (option 1)
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-main.png)

Make easy LPAR configuration without maximum, minimum, calcuting etc. Peoples without expertise in HMC ou Power can do it too.

Default calculations is configurable on [config.py](https://github.com/kairoaraujo/PowerAdm/blob/master/poweradm/config.py) and pre configuration to Deploy OS using NIM Server.
![LPAR Configuration](http://kairo.freeshell.org/poweradm/poweradm-lparconf.png)

If you have various frames on your HMC select the host.
![Select the Frame](http://kairo.freeshell.org/poweradm/poweradm-selectframe.png)

If the LPAR needs an vSCSI, say yes (y) -- two adapter, one by VIO.
![Add vSCSI](http://kairo.freeshell.org/poweradm/poweradm-vscsi.png)

[ **not tested yet** ] you can add a disk from a Shared Storage Pool, select Storage Pool.
![Add Disk](http://kairo.freeshell.org/poweradm/poweradm-vscsi-disk.png)

Add up to three Ethernets, select Virtual Switch and enter the VLAN ID.
![Add Network](http://kairo.freeshell.org/poweradm/poweradm-network.png)

Add Virtual Fiber Channel (NPIV/HBA), select physical path to vfcmap -- two adapters by VIO
![Add NPIV](http://kairo.freeshell.org/poweradm/poweradm-npiv.png)

Validate your settings for the LPAR.
![Validation](http://kairo.freeshell.org/poweradm/poweradm-validation.png)

If it's okay, you can run now or save for the future.
![Final question](http://kairo.freeshell.org/poweradm/poweradm-finalquestion.png)

### Creation LPAR (option 2) from the previous configuration

Select yours tickets/change and execute creation
![Select Ticket](http://kairo.freeshell.org/poweradm/poweradm-selectexe.png)

The creation is automatic
![Output final](http://kairo.freeshell.org/poweradm/poweradm-creation.png)

### Deploy Operation System using NIM (Option 3) 

Select the Server, Version and NIM Server to use for deploy.

![Select Version and NIM](http://kairo.freeshell.org/poweradm/poweradm-selectdeploy.png)

Check the configuration and start deploy Operation System.

![Check and Deploy OS](http://kairo.freeshell.org/poweradm/poweradm-confirmdeploy.png)

Access the HMC and open Virtual Manu. You can access using the same session.

![Deploy OS](http://kairo.freeshell.org/poweradm/poweradm-deploy.png)

### Cleanup Deploy Operation System configuration

Select executed deploys to remove and confirm. Remove all settings on the NIM Server.

![OS Nim Deploy cleanup](http://kairo.freeshell.org/poweradm/poweradm-rmdeploy.png)


