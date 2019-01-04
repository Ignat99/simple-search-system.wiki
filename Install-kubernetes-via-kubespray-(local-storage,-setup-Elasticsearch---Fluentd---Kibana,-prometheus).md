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

Make File System:

`mkfs.xfs -f /dev/vdb1
mkfs.xfs -f /dev/vdc1`

Mounting:

`mount /dev/vdb1 /mnt/disks/vdb1
mount /dev/vdc1 /mnt/disks/vdc1`

Check:
`mount | grep mnt
/dev/vdb1 on /mnt/disks/vdb1 type xfs (rw,relatime,attr2,inode64,noquota)
/dev/vdc1 on /mnt/disks/vdc1 type xfs (rw,relatime,attr2,inode64,noquota)`

Firewall:
`systemctl stop firewalld
iptables -F`

## Kubespray for intall k8s

`git clone https://github.com/kubernetes-incubator/kubespray.git
cd kubespray
sudo pip install -r requirements.txt`

inventory/sample/hosts.ini

`[k8s-cluster:children]
kube-master
kube-node

[all]
test-tools-kuber-apatsev-1 ansible_host=ip-1-node ip=ip-1-node
test-tools-kuber-apatsev-2 ansible_host=ip-2-node ip=ip-2-node
test-tools-kuber-apatsev-3 ansible_host=ip-3-node ip=ip-3-node

[kube-master]
test-tools-kuber-apatsev-1
test-tools-kuber-apatsev-2
test-tools-kuber-apatsev-3

[kube-node]
test-tools-kuber-apatsev-1
test-tools-kuber-apatsev-2
test-tools-kuber-apatsev-3

[etcd]
test-tools-kuber-apatsev-1
test-tools-kuber-apatsev-2
test-tools-kuber-apatsev-3

[calico-rr]

[vault]
test-tools-kuber-apatsev-1
test-tools-kuber-apatsev-2
test-tools-kuber-apatsev-3
`
inventory/sample/group_vars/k8s-cluster/addons.yml

`helm_enabled: true # install helm on node
local_volume_provisioner_enabled: true # aktivate local volume provisioner
ingress_nginx_enabled: true # aktivate ingress controller`

inventory/sample/group_vars/k8s-cluster.yml

'docker_dns_servers_strict: no # set in 'no', set number DNS server more 3'