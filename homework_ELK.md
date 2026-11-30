# Домашнее задание по лекции "ELK" - `Караяни Кирилл`

### Задание 1. Elasticsearch 

Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный. 

![скриншот команды curl](https://github.com/Artwikafk/git-hw/blob/main/img/ELK1.png)   

### Задание 2. Kibana

Установите и запустите Kibana.

![скриншот интерфейса Kibana](https://github.com/Artwikafk/git-hw/blob/main/img/ELK2.png)   

---

### Задание 3. Logstash

Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch. 

![скриншот интерфейса Kibana, на котором видны логи Nginx](https://github.com/Artwikafk/git-hw/blob/main/img/ELK3.png)   

---

### Задание 4. Filebeat. 

Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat. 

![скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat](https://github.com/Artwikafk/git-hw/blob/main/img/ELK4.png)   

Конфиги

Docker-compose.yml
```
version: '3.7'

services:
  elasticsearch:
    image: elasticsearch:7.16.1
    volumes:
      - ./configs/elasticsearch.yml:/usr/share/elasticsearch/config/elasticsearch.yml:ro
    environment:
      ES_JAVA_OPTS: "-Xmx512m -Xms512m"
      discovery.type: single-node
    ports:
      - "9200:9200"
    networks:
      - elk

  kibana:
    image: kibana:7.16.1
    volumes:
      - ./configs/kibana.yml:/usr/share/kibana/config/kibana.yml:ro
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
    networks:
      - elk

  nginx:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./nginx/logs:/var/log/nginx
    networks:
      - elk

  logstash:
    image: logstash:7.16.2
    volumes:
      - ./configs/logstash.yml:/usr/share/logstash/config/logstash.yml:ro
      - ./configs/pipelines.yml:/usr/share/logstash/config/pipelines.yml:ro
      - ./configs/nginx.conf:/usr/share/logstash/pipeline/nginx.conf:ro
      - ./nginx/logs:/var/log/nginx:ro
    environment:
      LS_JAVA_OPTS: "-Xmx512m -Xms512m"
    depends_on:
      - elasticsearch
    networks:
      - elk

  filebeat:
    image: elastic/filebeat:7.16.2
    user: root
    volumes:
      - ./configs/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - ./nginx/logs:/var/log/nginx:ro
    depends_on:
      - elasticsearch
    networks:
      - elk

networks:
  elk:
    driver: bridge
```
elasticsearch.yml
```
cluster.name: "my-home-elk"
network.host: 0.0.0.0
discovery.type: single-node
xpack.security.enabled: false
```
kibana.yml
```
server.host: "0.0.0.0"
elasticsearch.hosts: ["http://elasticsearch:9200"]
```
logstash.yml
```
http.host: "0.0.0.0"
```
filebeat.yml
```
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/nginx/access.log
    fields:
      source: nginx-filebeat

output.elasticsearch:
  hosts: ["http://elasticsearch:9200"]
  index: "nginx-filebeat-%{+yyyy.MM.dd}"

setup.ilm.enabled: false
setup.template.name: "nginx-filebeat"
setup.template.pattern: "nginx-filebeat-*"
```
pipelines.yml
```
- pipeline.id: nginx
  path.config: "/usr/share/logstash/pipeline/nginx.conf"
```
nginx.conf
```
input {
  file {
    path => "/var/log/nginx/access.log"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "nginx-logstash-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```







