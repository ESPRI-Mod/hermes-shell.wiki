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
This will create the following config files in /opt/prodiguer/ops/config:  
&nbsp;&nbsp;&nbsp;1. prodiguer.json  
&nbsp;&nbsp;&nbsp;2. prodiguer.sh  

This will create a file containing environment variables:  
&nbsp;&nbsp;&nbsp;$HOME/.prodiguer_server  

You should add the following lines to your $HOME/.bash_profile file:
```
# --------------------------------------------------------------------
# Prodiguer server settings
# --------------------------------------------------------------------
# Prodiguer: server environment vars
source $HOME/.prodiguer_server

# Prodiguer: server aliases
source $PRODIGUER_HOME/aliases.sh

# Prodiguer: server python path
export PYTHONPATH=$PYTHONPATH:$PRODIGUER_HOME/repos/prodiguer-server 
```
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