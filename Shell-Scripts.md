# Creation

## clones.sh

Targets chosen VM/container and creates specified number of clones. User is allowed to submit the 'starting VM ID' which is incremented upwards as clones are created. VM IDs are used as available, and clone VM names are unique with original VM name used as a base.

## new_dir.sh

Targets specified storage device in filesystem. Initializes disk and creates single ex4 partition which is mounted to the /mnt directory persistently. A new storage directory is created in Proxmox VE using the **pvesm command-line utility**.

## new_lxc.sh

Downloads and creates new LXC container in Proxmox VE.

## new_network.sh

Creates Proxmox simple Zone, Vnet, and Subnet in Proxmox VE.

## new_dc_vm.sh

Script creates virtual machine and corresponding SDN/virtual networking elements if specified.
Virtual machine will have two CDs/ISOs attached:
1. Operating System ISO (Windows, Linux) - virtual machine will boot to this when started.
2. Secondary ISO - such as VirtIO or other drivers.

## new_vm.sh

Creates basic Proxmox VM with option for **two attached isos**. Boots from ide2 disk, and offers menu of available networks that VM can join.

# Deletion

## rm_vm.sh

Presents checklist of all VMs/containers on Proxmox host. Selected VMs/containers will be deleted in a loop.

## rm_zone.sh

# Other

## start_vms.sh

## stop_vms.sh