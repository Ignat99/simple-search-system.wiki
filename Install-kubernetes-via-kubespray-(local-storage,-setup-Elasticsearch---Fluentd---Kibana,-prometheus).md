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

https://github.com/kubernetes-incubator/kubespray

ansible-playbook -u 'user who has sudo on the nodes' -i inventory/sample/hosts.ini cluster.yml -b

## StorageClass

`kubectl get storageclass
NAME            PROVISIONER                    AGE
local-storage   kubernetes.io/no-provisioner   18m`

## PV
`kubectl get pv
local-pv-26b51a64  49Gi  RWO  Delete  Available  local-storage  11m
local-pv-5bec36e4  19Gi  RWO  Delete  Available  local-storage  14m
local-pv-81c889eb  49Gi  RWO  Delete  Available  local-storage  13m
local-pv-aa880f42  19Gi  RWO  Delete  Available  local-storage  10m
local-pv-b6ffa66b  19Gi  RWO  Delete  Available  local-storage  11m
local-pv-d465b035  49Gi  RWO  Delete  Available  local-storage  10m`

## Helm
`helm init --service-account tiller`

## elasticsearch
`helm install stable/elasticsearch --namespace logging --name elasticsearch --set data.persistence.storageClass=local-storage,master.persistence.storageClass=local-storage`

Wait 5 minutes for elasticsearch to install


Find the service to which kibana and fluentd will connect. In its name usually has elasticsearch-client

`kubectl get services --namespace logging | grep elasticsearch
elasticsearch-client      ClusterIP   10.233.60.173   <none>        9200/TCP   19s
elasticsearch-discovery   ClusterIP   None            <none>        9300/TCP   19s`

Name elasticsearch-client is specified when installing the fluentd-elasticsearch

`helm install stable/fluentd-elasticsearch --namespace logging --set elasticsearch.host=elasticsearch-client`

Name elasticsearch-client is specified when you install kibana

`helm install --namespace logging --set ingress.enabled=true,ingress.hosts[0]=kibana.mydomain.io --set env.ELASTICSEARCH_URL=http://elasticsearch-client:9200 stable/kibana`

See that all pods have the status running

`kubectl get pod --namespace=logging`

If there is a mistake-look logs.

`kubectl logs pod-name  --namespace logging`

DNS in /etc/hosts

`IP-1-node kibana.mydomain.io
IP-2-node kibana.mydomain.io
IP-3-node kibana.mydomain.io`

Note: if you want to send logs to an external Elasticsearch, you should run the installation with elasticsearch.host=dns name-your-external-elasticsearch


Go to the address kibana.mydomain.io
Press The Index Pattern

![Kibana](https://habrastorage.org/webt/az/v_/ny/azv_ny-m0ji9obtouzylvpsensm.png)

Enter the name of the index to match the index below

![Kibana1](https://habrastorage.org/webt/yr/4l/-w/yr4l-womqyj4e6mlxcpmp01989k.png)

Select @ timestamp

![Kibana2](https://habrastorage.org/webt/fw/_q/m8/fw_qm84zl8j0bwibbxflmolzy24.png)


And here's the EFK works

![Kibana3](https://habrastorage.org/webt/66/rb/-u/66rb-uxijqyrzn9sxs5uquevtlg.png)

# kube-prometheus

`git clone https://github.com/coreos/prometheus-operator.git

cd prometheus-operator/contrib/kube-prometheus

kubectl create -f manifests/ || true
until kubectl get customresourcedefinitions servicemonitors.monitoring.coreos.com ; do date; sleep 1; echo ""; done
until kubectl get servicemonitors --all-namespaces ; do date; sleep 1; echo ""; done
kubectl create -f manifests/ 2>/dev/null || true`

ingress-grafana-prometheus.yml

`apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: test
  namespace: monitoring
spec:
  rules:
  - host: grafana.mydomain.io
    http:
      paths:
      - backend:
          serviceName: grafana
          servicePort: 3000
`

`kubectl create -f ingress-grafana-prometheus.yml`

DNS in /etc/hosts

`IP-1-node grafana.mydomain.io
IP-2-node grafana.mydomain.io
IP-3-node grafana.mydomain.io`

Go to the address grafana.mydomain.io. Enter standard login / password: admin/admin
Screenshots of prometheus:

![prometheus](https://habrastorage.org/webt/iw/gw/ad/iwgwadiote7iwowkym4aphpcguk.png)

![prometheus1](https://habrastorage.org/webt/iq/fu/yw/iqfuywwei12ll3uuo_y1ou8wdfq.png)


