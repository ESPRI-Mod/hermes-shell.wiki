## Installing  
**Step 1: Install git**
```
yum install git 
```

**Step 2: Download source code from GitHub**
```
cd YOUR_WORKING_DIRECTORY  
git clone https://github.com/Prodiguer/prodiguer-shell.git prodiguer
```

**Step 3: Activate aliases**  
To activate Prodiguer command line aliases:
```
source ./prodiguer/exec.aliases
```
To make Prodiguer commands available from your shell add the following line to your bash profile file ($HOME/.bash_profile):
```
test -f YOUR_WORKING_DIRECTORY/prodiguer/exec.aliases && source YOUR_WORKING_DIRECTORY/prodiguer/exec.aliases
```

**Step 4: Install system dependencies**
Depending upon the type of server you wish to setup (i.e. db, mq or web) then you will need to install system wide dependencies.  
```
prodiguer-os-setup centos SERVER-TYPE
```
N.B. the prodiguoer-os-setup command is not fully tested @ 13-04-2015.  
**Step 5: Run bootstrapper**
```
prodiguer-stack-bootstrap
```
This will create the following config files in ./prodiguer/ops/config:  
&nbsp;&nbsp;&nbsp;1. prodiguer.json  
&nbsp;&nbsp;&nbsp;2. prodiguer.sh  
If you plan to run server side processes then you will need to edit these file to reflect the setup of your environment.

**Step 6: Run installer**
```
prodiguer-stack-install
```


## Updating
To update the full stack including virtual environment(s) then:
```
prodiguer-stack-update
```
To update only the source code and shell then:  
```
prodiguer-stack-update-source
```
To update only the shell then:
```
prodiguer-stack-update-shell
```
## Uninstalling
To uninstall the full stack including virtual environment(s) then:
```
prodiguer-stack-uninstall
```