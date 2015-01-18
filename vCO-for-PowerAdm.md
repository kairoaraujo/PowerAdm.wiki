# VMware vCenter Orchestrator Interface for PowerAdm

## Information

VMWare vCenter Orchestrator (vCO) is an workflow for Logical Partition (LPAR) request and creation using vCenter Orchestrator.

It is easy to install, importing the Action and Workflow (view instalation/configuration steps below).

The Workflow has tree steps:
- LPAR request
- LPAR config (approval)
- Confirm Config (approval)

The request works fine with vCO Web Client, but the approval not (I am investigating why with the VMware Support)

I am also working on NIM Deploy module to vCO. Coming soon.

### Special Thanks!
- Bruno Costa - Some skype conference teaching me how to use the vCO Action and Workflow!
- Raphael Paiva - My another vCO support!
- Fernando Costa - Fixing my bad english!

### Some screenshots 

**LPAR Request**

![LPAR Request](http://kairo.freeshell.org/poweradm/vCO/vCO-request.png)

**LPAR Config** (approval)

Server Configuration

![LPAR Request](http://kairo.freeshell.org/poweradm/vCO/vCO-config-approval.png)

NIM Deploy

![NIM](http://kairo.freeshell.org/poweradm/vCO/vCO-nim-cfg.png)

Network Config

![Network](http://kairo.freeshell.org/poweradm/vCO/vCO-net-cfg.png)

**Confirm Config** (approval)

![Config Approval](http://kairo.freeshell.org/poweradm/vCO/vCO-cfg-approval.png)

## Installation / Configuration
**TIP**: The PowerAdm must be configured and running in text mode/ASCII.

- Login on the VMware vCenter Orchestrator using the vCenter Orchestrator Client.

![Login](http://kairo.freeshell.org/poweradm/vCO/vCO-Login.png)

- Change the view from 'Run' to 'Design'

![Design](http://kairo.freeshell.org/poweradm/vCO/vCO-Design.png)

- Go to the 'Action'

![Action](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-1.png)

- Create new module (folder) 'org.poweradm.basic'

![New Module](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-2.png)

![New Module](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-3.png)

- Left clic on new module (folder) 'org.poweradm.basic' and click on 'Import action...'.

![Import](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-4.png)

- Select all actions in the vCO folder of PowerAdm package.
   - getVSW
   - getSystemList
   - getAddSSPDisk
   - getNPIV

![Select](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-5.png)

![Import OK](http://kairo.freeshell.org/poweradm/vCO/vCO-Action-6.png)

- Go to the 'Workflows' folder

![Workflow](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-1.png)

- Create on 'Custom' folder a new folder named 'PowerAdm'

![Folder](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-2.png)

![Folder](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-3.png)

- Left clic on 'PowerAdm' folder and click on 'Import workflows..'

![Import](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-4.png)


- Select PowerAdm.workflow

![Select File](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-5.png)

![PowerAdm.workflow](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-6.png)

- Select workflow PowerAdm and click on 'Edit'

![Select](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-7.png)

![Edit](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-8.png)

- In General, change the Attribute Values:
    - powerAdmAddres [IP address of your server with PowerAdm]
    - powerAdmUser [Username of PowerAdm]
    - powerAdmPassword [Password PowerAdm user]
    - powerAdmPath [path installation]

![Attributes](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-9.png)

- Save and Close

![Save and Close](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-10.png)

- Continue Anyway (2x)

![Anyway](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-11.png)

![Finish](http://kairo.freeshell.org/poweradm/vCO/vCO-workflow-12.png)


## How it works

PowerAdm has an 'API' with the necessary commands (apimain.py). 

The Actions and Workflow execute commands using the SSH.