# Requirements for cloudinit **only**
* Proxmox VE 8+ (Standalone or Cluster)
* Access to GitHub or a way to copy files to Proxmox via LAN. 
* Generated SSH keys. 

# Requirements for cloudinit **AND** OpenTofu / Terraform
* Proxmox VE 8+ (Standalone or Cluster)
* Access to GitHub or a way to copy files to Proxmox via LAN.
* Generated SSH keys.
* OpenTofu or Terraform installed on your workstation (not in Proxmox)
* An API User and/or token for OpenTofu / Terraform

## Creating the cloudinit template

1. To get started, clone this repository to your Proxmox host/cluster, or copy it over LAN. 
2. Run the following commands: `cd moxcloud/cloudinit`, `chmod +x ./*.sh`, `mkdir keys`
3. Copy or generate new SSH keys, make sure to store a copy of the *public* key in the newly created `keys` directory. 
4. Run the `template-setup.sh` file. It will generate a `.env` file you'll need to edit to add user credentials, key names, package names, etc. 
5. After populating the `.env` file, run the `./template-setup.sh` file again.
6. Now run the `template-script.sh` file. **This will take a while, maybe go get a cup of ☕ while you wait.**
7. Once done, you should see a new template with the provided name in your Proxmox webUI. 
