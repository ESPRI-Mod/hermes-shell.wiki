## Installing  

**Pre-requisites**  
Ensure that the git client is installed upon your system.  

**Step 1: Download source code from GitHub**
```
cd /opt  
git clone https://github.com/Prodiguer/prodiguer-shell.git prodiguer
```

**Step 2: Activate aliases**  
```
source /opt/prodiguer/aliases.sh
```
Note - You are advised to add this to your bash profile file ($HOME/.bash_profile):

**Step 3: Run bootstrapper**
```
prodiguer-stack-bootstrap
```
This will create the following config files in ./prodiguer/ops/config:  
&nbsp;&nbsp;&nbsp;1. prodiguer.json  
&nbsp;&nbsp;&nbsp;2. prodiguer.sh  
If you plan to run server side processes then you will need to edit these file to reflect the setup of your environment.

**Step 5: Run installer**
```
prodiguer-stack-install
```
## Updating
To update only the source code then:  
```
prodiguer-stack-update-source
```
To update the source code and virtual environment(s) then:
```
prodiguer-stack-update
```
## Uninstalling
To uninstall the full stack including virtual environment(s) then:
```
prodiguer-stack-uninstall
```
