# Linux APT Updater Script

A simple Bash script to update package lists, upgrade installed packages, and remove unneeded dependencies and old cached `.deb` files on Debian/Ubuntu-based systems.

## Script (`update.sh`)

```bash
#!/bin/bash

sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y && sudo apt autoclean

## Setup and USAGE 

1. Make a directory for the script: 

mkdir Scripts

2. Create the script:

nano update.sh 

3. Copy and Paste the above script then save and exit. 

4. Make the script executable:

chmod +x update.sh

5. Add ~/Scripts to your PATH and reload ~/.bashrc so you can run it from any directory:
echo 'export PATH="$HOME/Scripts:$PATH"' >> ~/.bashrc
source ~/.bashrc

6. Run it from anywhere by typing the name of the script:
update.sh 

## NOTE the script includes sudo so you will be prompted for your password as you normally would then it will run all commands in the script.

