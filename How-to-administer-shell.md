## Installing  
**Step 1: Download source code from GitHub**
```
cd YOUR_WORKING_DIRECTORY  
git clone https://github.com/Prodiguer/prodiguer-shell.git prodiguer
./prodiguer/exec.sh stack-bootstrap
./prodiguer/exec.sh stack-install
```

Once installed add the following line to your bash profile file ($HOME/.bash_profile):
`alias prodiguer='YOUR_WORKING_DIRECTORY/prodiguer/exec.sh'`


## Updating
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh stack-update
```

## Uninstalling
```
cd YOUR_WORKING_DIRECTORY  
./prodiguer/exec.sh stack-uninstall
```