# VMware vCenter Orchestrator Interface for PowerAdm

## Installation / Configuration
**TIP**: The PowerAdm needs to work using ASCII/Text mode.

- Login on the VMware vCenter Orchestrator using the vCenter Orchestrator Client.

![Login](http://kairo.freeshell.org/poweradm/vCO/vCO-Login.png)

- Change the view from 'Run' to 'Design'

![Design](http://kairo.freeshell.org/poweradm/vCO/vCO-Design.png)

- Go to the 'Action'

![Action](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-1.png)

- Create folder 'org.poweradm.basic'

- Left clic on new module (folder) 'org.poweradm.basic' and click on 'Import action...'.

- Select all actions in the vCO folder of PowerAdm package.
   - getVSW
   - getSystemList
   - getAddSSPDisk
   - getNPIV

- Go to the 'Workflows' folder

- Create on 'Custom' folder a new folder named 'PowerAdm'

- Left clic on 'PowerAdm' folder and click on 'Import workflows..'

- Left click on workflow PowerAdm and click on 'Edit'

- In General, change the Attribute Values:
    - powerAdmAddres [IP address of your server with PowerAdm]
    - powerAdmUser [Username of PowerAdm]
    - powerAdmPassword [Password PowerAdm user]
    - powerAdmPath [path installation]

- Save and Close

- Continue Anyway (2x)