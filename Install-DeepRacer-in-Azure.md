# Virtual Machine Setup
## Create a VM
Create a VM in Azure. I chose the following parameters:
* Standard NC6 - any N-series will do, increase to ND6 etc. possible.
* Azure Spot enabled to reduce price - WARNING - if using Spot it is not possible to 
* Ubuntu 18.04 Image
* 1 additional 32GB Data Disk for Docker Images etc.

## Drivers & OS Setup
Boot the VM and log in via SSH.
### Create and mount the Docker data drive:
Create the partition using fdisk.

`deepadmin@deepracer-vm:~$ sudo fdisk /dev/sdc`

Create a GPT (g) and a new partition (n) filling entire disk, commit changes (w).

Output when done should be:

