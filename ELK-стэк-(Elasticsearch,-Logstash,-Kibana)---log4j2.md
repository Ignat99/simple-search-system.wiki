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



