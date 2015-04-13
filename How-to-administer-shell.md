## Installing  
**Step 1: Download source code from GitHub**
```
cd YOUR_WORKING_DIRECTORY  
git clone https://github.com/Prodiguer/prodiguer-shell.git prodiguer
```

**Step 2: Activate aliases**  
To activate Prodiguer command line aliases:
```
source YOUR_WORKING_DIRECTORY/prodiguer/exec.aliases
```
To setup Prodiguer command line aliases add the following line to your bash profile file ($HOME/.bash_profile):
```
test -f YOUR_WORKING_DIRECTORY/prodiguer/exec.aliases && source YOUR_WORKING_DIRECTORY/prodiguer/exec.aliases
```

**Step 3: Run bootstrapper**
```
./prodiguer/exec.sh stack-bootstrap
```
This will create the following config files in ./prodiguer/ops/config:  
1. prodiguer.json  
2. prodiguer.sh  
If you plan to run server side processes then you will need to edit these file to reflect the setup of your environment.

**Step 4: Run installer**
```
./prodiguer/exec.sh stack-install
```


## Updating
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh stack-update
```
If you wish to update only the source code and shell then:  
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh stack-update-source
```
If you only wish to update the shell then:
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh stack-update-shell
```
## Uninstalling
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh stack-uninstall
```