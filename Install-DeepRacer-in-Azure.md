# Virtual Machine Setup
## Create a VM
Create a VM in Azure. I chose the following parameters:
* Standard NC6 - any N-series will do, increase to ND6 etc. possible.
* Azure Spot enabled to reduce price - WARNING - if using Spot-pricing instances it is not possible to change the size afterwards. Experience shows that NC6 is sufficient.
* Ubuntu 18.04 Image
* 1 additional 32GB Data Disk for Docker Images etc.
* A storage account in the same region with a blob-storage bucket.

We assume that the admin user is `deepadmin` and the VM is called `deepracer-vm`.

## Drivers & OS Setup
Boot the VM and log in via SSH.
### Create and mount the Docker data drive:
Create the partition using fdisk.

    deepadmin@deepracer-vm:~$ sudo fdisk /dev/sdc

Create a GPT (g) and a new partition (n) filling entire disk, commit changes (w).

Output when done should be:

    deepadmin@deepracer-vm:~$ sudo fdisk -l /dev/sdc
    Disk /dev/sdc: 32 GiB, 34359738368 bytes, 67108864 sectors
    Units: sectors of 1 * 512 = 512 bytes
    Sector size (logical/physical): 512 bytes / 512 bytes
    I/O size (minimum/optimal): 512 bytes / 512 bytes
    Disklabel type: gpt
    Disk identifier: B717E7E5-EFD0-9C47-A9F2-1FC57B44A334 
    Device     Start      End  Sectors Size Type
    /dev/sdc1   2048 67108830 67106783  32G Linux filesystem

Format the drive:

    deepadmin@deepracer-vm:~$ sudo mkfs.ext4 /dev/sdc1

Add the following line to `/etc/fstab`:

    /dev/sdc1    /var/lib/docker   auto    rw,user,auto    0    0

Make target directory and mount the drive -- see that the drive is mounted.

    deepadmin@deepracer-vm:~$ sudo mkdir /var/lib/docker
    deepadmin@deepracer-vm:~$ mount /var/lib/docker
    deepadmin@deepracer-vm:~$ df -H
    Filesystem      Size  Used Avail Use% Mounted on
    udev             30G     0   30G   0% /dev
    tmpfs           6.0G  701k  6.0G   1% /run
    /dev/sda1        32G  1.3G   30G   5% /
    tmpfs            30G     0   30G   0% /dev/shm
    tmpfs           5.3M     0  5.3M   0% /run/lock
    tmpfs            30G     0   30G   0% /sys/fs/cgroup
    /dev/sda15      110M  3.8M  106M   4% /boot/efi
    /dev/sdb1       359G   72M  340G   1% /mnt
    tmpfs           6.0G     0  6.0G   0% /run/user/1000
    /dev/sdc1        34G   51M   32G   1% /var/lib/docker

### Nvidia drivers

Check that a graphics adapter is installed

    deepadmin@deepracer-vm:~$ sudo apt install ubuntu-drivers-common

    deepadmin@deepracer-vm:~$ ubuntu-drivers devices
    == /sys/devices/LNXSYSTM:00/LNXSYBUS:00/PNP0A03:00/device:07/VMBUS:01/47505500-0001-0000-3130-444531303244/pcid4c4:00/d4
    c4:00:00.0 ==
    modalias : pci:v000010DEd0000102Dsv000010DEsd0000106Cbc03sc02i00
    vendor : NVIDIA Corporation
    model : GK210GL [Tesla K80]
    driver : nvidia-driver-410 - third-party free
    driver : nvidia-driver-390 - distro non-free
    driver : nvidia-driver-430 - distro non-free
    driver : nvidia-driver-440 - third-party free recommended
    driver : nvidia-driver-435 - distro non-free
    driver : xserver-xorg-video-nouveau - distro free builtin

Add necessary repositories: 

    sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64/7fa2af80.pub
    sudo bash -c 'echo "deb http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1804/x86_64 /" > /etc/apt/sources.list.d/cuda.list'
    sudo bash -c 'echo "deb http://developer.download.nvidia.com/compute/machine-learning/repos/ubuntu1804/x86_64 /" > /etc/apt/sources.list.d/cuda_learn.list'
    sudo apt update 
  
Install the required packages:

    sudo apt install nvidia-driver-440 nvidia-cuda-toolkit cuda libcudnn7 libcudnn7-dev -o Dpkg::Options::="--force-overwrite"

Check that the installation was successful:

    deepadmin@deepracer-vm:~$ nvcc -V
    nvcc: NVIDIA (R) Cuda compiler driver
    Copyright (c) 2005-2017 NVIDIA Corporation
    Built on Fri_Nov__3_21:07:56_CDT_2017
    Cuda compilation tools, release 9.1, V9.1.85
    deepadmin@deepracer-vm:~$ nvidia-smi
    Thu Dec 12 18:05:03 2019
    +-----------------------------------------------------------------------------+
    | NVIDIA-SMI 440.33.01    Driver Version: 440.33.01    CUDA Version: 10.2     |
    |-------------------------------+----------------------+----------------------+
    | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
    | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
    |===============================+======================+======================|
    |   0  Tesla K80           Off  | 0000D4C4:00:00.0 Off |                    0 |
    | N/A   35C    P0    78W / 149W |      0MiB / 11441MiB |     77%      Default |
    +-------------------------------+----------------------+----------------------+ 
    +-----------------------------------------------------------------------------+
    | Processes:                                                       GPU Memory |
    |  GPU       PID   Type   Process name                             Usage      |
    |=============================================================================|
    |  No running processes found                                                 |
    +-----------------------------------------------------------------------------+

## Install Python's AWS client

Install the package:

    sudo apt-get install awscli

Configure it with your Access Key and it's secret found in AWS. Region is `us-east-1`:

    aws configure

Also configure the azure Storage Account name and key with 

    aws configure --profile azure

## Docker

Install Docker from sources:

    sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
    sudo add-apt-repository    "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) \
    stable"
    sudo apt-get update
    sudo apt-get install -y docker-ce docker-ce-cli containerd.io

    distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
    curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
    curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

    sudo apt-get update && sudo apt-get install -y nvidia-docker2 nvidia-container-toolkit nvidia-container-runtime
    sudo systemctl enable docker
    sudo systemctl restart docker

Configure nvidia-container-runtime by ensuring that `/etc/docker/daemon.json` has nvidia as default runtime:

    {
        "runtimes": {
            "nvidia": {
                "path": "nvidia-container-runtime",
                "runtimeArgs": []
            }
        },
        "default-runtime": "nvidia"
    }

Install docker-compose:

    sudo curl -L https://github.com/docker/compose/releases/download/1.25.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
    sudo chmod +x /usr/local/bin/docker-compose

Add our user to docker group and reboot.

    sudo usermod -a -G docker deepadmin
    sudo reboot

Test to see if Nvidia card is available inside a Docker container:

    deepadmin@deepracer-vm:~$ docker run --gpus all nvidia/cuda:10.2-base nvidia-smi
    Thu Dec 12 18:25:32 2019
    +-----------------------------------------------------------------------------+
    | NVIDIA-SMI 440.33.01    Driver Version: 440.33.01    CUDA Version: 10.2     |
    |-------------------------------+----------------------+----------------------+
    | GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
    | Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
    |===============================+======================+======================|
    |   0  Tesla K80           On   | 0000D4C4:00:00.0 Off |                    0 |
    | N/A   31C    P8    34W / 149W |      0MiB / 11441MiB |      0%      Default |
    +-------------------------------+----------------------+----------------------+

    +-----------------------------------------------------------------------------+
    | Processes:                                                       GPU Memory |
    |  GPU       PID   Type   Process name                             Usage      |
    |=============================================================================|
    |  No running processes found                                                 |
    +-----------------------------------------------------------------------------+

**Done!**

# Install DeepRacer

This is a summary of the README found at https://github.com/alexschultz/deepracer-for-dummies, with some sections spread out above to join together things that logically fit together.

Clone the deepracer-for-dummies repo:

    deepadmin@deepracer-vm:~$ git clone --single-branch --recurse-submodules https://github.com/larsll/deepracer-for-azure.git

Run the init script:

    deepadmin@deepracer-vm:~$ cd deepracer-for-azure/ && ./init.sh

Wait for the system to download the necessary packages and build the required docker images. (It takes a while.)

Once completed it is recommended to start a dummy training - just to download and install the final images (it takes another few GB). The entire setup is controlled by files in ~/deepracer-for-azure/scripts. To start training on the default model then run

    cd ~/deepracer-for-azure/scripts/training && ./start.sh

    deepadmin@deepracer-vm:~$ docker ps
    CONTAINER ID        IMAGE                                    COMMAND                  CREATED              STATUS              PORTS                          NAMES
    139746b5fb2b        crr0004/sagemaker-rl-tensorflow:nvidia   "/bin/bash -c 'start…"   About a minute ago   Up 11 seconds       5800/tcp, 6006/tcp, 6379/tcp   tmplxgb0wq6_algo-1-zp6bm_1
    bcec08bd5005        crr0004/deepracer_robomaker:console      "/bin/bash -c './run…"   5 minutes ago        Up 5 minutes        0.0.0.0:8080->5900/tcp         robomaker
    6e4089607d42        aschu/rl_coach                           "/bin/sh -c '(cd rl_…"   5 minutes ago        Up 5 minutes                                       rl_coach
    bac59265351a        minio/minio                              "/usr/bin/docker-ent…"   6 minutes ago        Up 5 minutes        0.0.0.0:9000->9000/tcp         minio

To see the car driving - connect to your VM with SSH, doing a local port forward to port 8080 on the VM
    
    ssh -L 8080:locahost:8080 deepadmin@public-ip-of-vm

Shut down the trial run with 

    cd ~/deepracer-for-azure/scripts/training && ./stop.sh

## Race

The entire setup is controlled by files in ~/deepracer-for-azure/scripts. See the README.md for more details.