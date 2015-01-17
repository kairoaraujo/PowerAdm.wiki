# Power Adm screenshots

## Power Admin Main Menu

- VMware vCenter Orchestrator interface/workflow https://github.com/kairoaraujo/PowerAdm/wiki/vCO-for-PowerAdm

Select one of the options:

1. Creates a new LPAR configuration, this function generates a change/ticket to create or modify a LPAR configuration. The ticket will be processed later (option 2).

2. Execute the LPAR creation (change/ticket) from option 1

3. Deploy images on LPARs created in option 2

3. Clear configs used to Deploy OS with NIM Server

4. Quits from Power Adm

### LPAR Configuration (option 1)
![Main Menu](http://kairo.freeshell.org/poweradm/poweradm-main.png)

Makes LPAR configuration easier. Even people without expertise in HMC ou Power Systems is able to use it.

Default calculations are configurable on [config.py](https://github.com/kairoaraujo/PowerAdm/blob/master/poweradm/config.py) and pre configuration to Deploy OS using NIM Server.
![LPAR Configuration](http://kairo.freeshell.org/poweradm/poweradm-lparconf.png)

If you have more than one frame on your HMC select the host.
![Select the Frame](http://kairo.freeshell.org/poweradm/poweradm-selectframe.png)

If the LPAR needs a vSCSI, say yes (y) -- two adapters, one by VIO.
![Add vSCSI](http://kairo.freeshell.org/poweradm/poweradm-vscsi.png)

[ **not tested yet** ] you can add a disk from a Shared Storage Pool, select the Storage Pool you want to use.
![Add Disk](http://kairo.freeshell.org/poweradm/poweradm-vscsi-disk.png)

Add up to three Ethernets, select Virtual Switch and enter the VLAN ID.
![Add Network](http://kairo.freeshell.org/poweradm/poweradm-network.png)

Add Virtual Fiber Channel (NPIV/HBA), select the physical path to vfcmap -- two adapters by VIO
![Add NPIV](http://kairo.freeshell.org/poweradm/poweradm-npiv.png)

Validate your settings for the LPAR.
![Validation](http://kairo.freeshell.org/poweradm/poweradm-validation.png)

If it is okay, you can run the ticket now or save to run later.
![Final question](http://kairo.freeshell.org/poweradm/poweradm-finalquestion.png)

### Creation LPAR (option 2) from the previous configuration

Select your tickets/changes and execute creation
![Select Ticket](http://kairo.freeshell.org/poweradm/poweradm-selectexe.png)

The creation is automatic
![Output final](http://kairo.freeshell.org/poweradm/poweradm-creation.png)

### Deploy Operation System using NIM (Option 3) 

Select the Server, Version and NIM Server to use for deploy.

![Select Version and NIM](http://kairo.freeshell.org/poweradm/poweradm-selectdeploy.png)

Check the configuration and start deploying the Operation System.

![Check and Deploy OS](http://kairo.freeshell.org/poweradm/poweradm-confirmdeploy.png)

Access the HMC and open the Virtual Menu. You can access using the same session.

![Deploy OS](http://kairo.freeshell.org/poweradm/poweradm-deploy.png)

### Cleanup Deploy Operation System configuration

Select the executed deploys to remove and confirm. This will Remove all settings on the NIM Server.

![OS Nim Deploy cleanup](http://kairo.freeshell.org/poweradm/poweradm-rmdeploy.png)


