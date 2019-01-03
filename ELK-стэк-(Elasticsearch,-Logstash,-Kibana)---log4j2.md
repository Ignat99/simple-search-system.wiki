# Log aggregation log4j2 by ELK

Original:
https://habr.com/post/342824/
Old:
https://habr.com/post/282866/
https://habr.com/post/236341/

* ELK within a Docker
* Setting up log4j to work with Logstash
* Configuring Logstash for proper log indexing
* Storm settings and elasticsearch integration with Grafana

## Download image

https://hub.docker.com/r/sebp/elk/
`cd /usr/local/src
git clone https://github.com/spujadas/elk-docker
cd elk-docker`

## Logstash

Create two files-one to receive logs over TCP, and the other to write to Elasticsearch:

`[root@host01 elk-docker]# cat 02-tcp-input.conf
input {
  tcp {
    port => 5044
    codec => line
  }
}

filter {
  kv {
    source => "message"
    recursive => "false"
    add_tag => "%{loggerclass}"
  }
}

[root@host01 elk-docker]# cat 30-output.conf
output {
  elasticsearch {
    hosts => ["localhost"]
    index => "storm-%{+YYYY.MM.dd}"
  }
}`

[kv filter (key value)](https://www.elastic.co/guide/en/logstash/current/plugins-filters-kv.html)

http://elk-docker.readthedocs.io/#tweaking-image

## We will remove the standard input files intended for working with filebeats, syslog and nginx from the image and add our configuration files there

`diff --git a/Dockerfile b/Dockerfile
index ab01788..723120e 100644
--- a/Dockerfile
+++ b/Dockerfile
@@ -128,9 +128,7 @@ ADD ./logstash-beats.crt /etc/pki/tls/certs/logstash-beats.crt
 ADD ./logstash-beats.key /etc/pki/tls/private/logstash-beats.key

 \# filters
-ADD ./02-beats-input.conf /etc/logstash/conf.d/02-beats-input.conf
-ADD ./10-syslog.conf /etc/logstash/conf.d/10-syslog.conf
-ADD ./11-nginx.conf /etc/logstash/conf.d/11-nginx.conf
+ADD ./02-tcp-input.conf /etc/logstash/conf.d/02-tcp-input.conf
 ADD ./30-output.conf /etc/logstash/conf.d/30-output.conf

 \# patterns
`

`docker build -t https://docker-registry-host.lan:5000/elk .`

## Start ELK

`mkdir -p /mnt/data1/elk/data`

`sysctl vm.max_map_count=524288 #It is necessary for the correct operation of Elasticseach index

docker run -v /mnt/data1/elk/data:/var/lib/elasticsearch --network=host -p 5601:5601 -p 9200:9200 -p 5044:5044 -e ES_HEAP_SIZE="4g" -e LS_HEAP_SIZE="1g"  -it -d --name elk docker-registry-host.lan:5000/elk`

host01.lan:5601/app/kibana#

## Storm (Better new version)

`mkdir /opt/storm
cd /opt/storm
wget http://ftp.byfly.by/pub/apache.org/storm/apache-storm-1.0.5/apache-storm-1.0.5.tar.gz
tar xzf apache-storm-1.0.5.tar.gz
ln -s apache-storm-1.0.5 current`

## zookeeper (need setup)

Make file
`--- /opt/storm/current/conf/storm.yaml
storm.zookeeper.servers:
    - "zookeeper-01.lan"
    - "zookeeper-01.lan"
    - "zookeeper-01.lan"

storm.local.dir: "/opt/storm"

nimbus.seeds: ["storm01.lan", "storm02.lan"]`

## [Python supervisord](http://supervisord.org/)

`pip install supervisor`

* Nimbus is an Orchestrator that provides API and manages balancing of tasks (topologies, executors) between cluster nodes
* UI-it's simple — it's a web-interface that allows you to see everything about the current status
* Supervisor — not the one that we just put, and its internal-which receives tasks from the Nimbus server and runs inside the worker'y that do the job,
* described in the topology
* Logviewer - allows to view logs on each cluster machine via web-interface

