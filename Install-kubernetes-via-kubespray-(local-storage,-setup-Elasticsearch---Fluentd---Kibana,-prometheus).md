Original:

https://habr.com/post/426959/

Kubespray is a set of Ansible roles for installing and configuring the orchestration system by Kubernetes containers.

## Pre-settings

There are 3 Centos 7 nodes with 8GB of memory.
On each node we perform the following.
Connect the disks, the size of which we need.


For elastic need 3 PV more 30GB (data.persistence.size) and 2 PV more than 4GB (master.persistence.size).


To do this, we will create 2 disks of the required sizes on each node.
The size of the disk depends on the number of your data-you need to check experimentally.

`Disk /dev/vdb: 21.5 GB
Disk /dev/vdc: 53.7 GB`

By fdisk we make 1 partition

`mkdir -p /mnt/disks/vdb1
mkdir -p /mnt/disks/vdc1`
