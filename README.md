# 🔍 ELK Stack - Home Lab Monitoring

<div align="center">

![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8.11.0-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Logstash](https://img.shields.io/badge/Logstash-8.11.0-005571?style=for-the-badge&logo=logstash&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-8.11.0-005571?style=for-the-badge&logo=kibana&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Required-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Professional log monitoring and analysis for your home lab**

[Features](#-features) • [Requirements](#-requirements) • [Quick Start](#-quick-start) • [Configuration](#-configuration) • [Troubleshooting](#-troubleshooting)

</div>

---

## 📋 Overview

A production-ready ELK (Elasticsearch, Logstash, Kibana) stack optimized for home lab environments. Collects, processes, and visualizes logs from system services, Docker containers, and network devices.

### ✨ Features

- 🚀 **Quick Deploy** - Up and running in 5 minutes
- 🐳 **Docker-Based** - Containerized for easy management
- 📊 **Real-time Analysis** - Live log streaming and visualization
- 🔒 **Security Enabled** - Password-protected with customizable credentials
- 💾 **Optimized** - Tuned for 8GB RAM environments
- 📦 **Complete Stack** - Elasticsearch + Logstash + Kibana + Filebeat

---

## 🖥️ Requirements

### Hardware
| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **RAM** | 6GB | 8GB |
| **CPU** | 2 cores | 4 cores |
| **Disk** | 20GB | 50GB+ |
| **OS** | Linux | Ubuntu/Debian |

### Software
- Docker Engine 20.10+
- Docker Compose 2.0+
- Root/sudo access

---

## 🚀 Quick Start

### 1️⃣ Clone or Create Project Structure
```bash
mkdir -p elk-stack/{logstash/{pipeline,config},filebeat}
cd elk-stack
```

### 2️⃣ Create Configuration Files

Create the following files with content from the [Configuration](#-configuration) section:
```
elk-stack/
├── docker-compose.yml
├── filebeat/
│   └── filebeat.yml
└── logstash/
    ├── config/
    │   └── logstash.yml
    └── pipeline/
        └── logstash.conf
```

### 3️⃣ Deploy the Stack
```bash
docker-compose up -d
```

### 4️⃣ Wait for Initialization
```bash
# Check status (wait ~2 minutes for full startup)
docker-compose ps
```

### 5️⃣ Access Kibana

Open browser: `http://your-vm-ip:5601`

**Default Credentials:**
- Username: `elastic`
- Password: `changeme123`

### 6️⃣ Create Data View

1. Navigate to **Menu** → **Stack Management** → **Data Views**
2. Click **Create data view**
3. Name: `Home Lab Logs`
4. Index pattern: `homelab-*`
5. Click **Create data view**
6. Go to **Discover** to view logs

---

## ⚙️ Configuration

### docker-compose.yml
```yaml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.11.0
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - ELASTIC_PASSWORD=changeme123
      - xpack.security.enabled=true
      - xpack.security.http.ssl.enabled=false
      - "ES_JAVA_OPTS=-Xms2g -Xmx2g"
    ports:
      - "9200:9200"
    volumes:
      - es_data:/usr/share/elasticsearch/data
    networks:
      - elk
    mem_limit: 3g
    restart: unless-stopped

  logstash:
    image: docker.elastic.co/logstash/logstash:8.11.0
    container_name: logstash
    volumes:
      - ./logstash/pipeline:/usr/share/logstash/pipeline
      - ./logstash/config/logstash.yml:/usr/share/logstash/config/logstash.yml
    ports:
      - "5044:5044"
      - "9600:9600"
    environment:
      - ELASTIC_PASSWORD=changeme123
      - "LS_JAVA_OPTS=-Xms1g -Xmx1g"
    networks:
      - elk
    depends_on:
      - elasticsearch
    mem_limit: 1.5g
    restart: unless-stopped

  kibana:
    image: docker.elastic.co/kibana/kibana:8.11.0
    container_name: kibana
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - ELASTICSEARCH_USERNAME=elastic
      - ELASTICSEARCH_PASSWORD=changeme123
    networks:
      - elk
    depends_on:
      - elasticsearch
    mem_limit: 1.5g
    restart: unless-stopped

  filebeat:
    image: docker.elastic.co/beats/filebeat:8.11.0
    container_name: filebeat
    user: root
    volumes:
      - ./filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/log:/var/log:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - elk
    depends_on:
      - logstash
    mem_limit: 512m
    restart: unless-stopped

networks:
  elk:
    driver: bridge

volumes:
  es_data:
```

### filebeat/filebeat.yml
```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /var/log/syslog
      - /var/log/auth.log

  - type: container
    paths:
      - '/var/lib/docker/containers/*/*.log'

output.logstash:
  hosts: ["logstash:5044"]

logging.level: info
```

### logstash/config/logstash.yml
```yaml
http.host: "0.0.0.0"
xpack.monitoring.enabled: false
```

### logstash/pipeline/logstash.conf
```ruby
input {
  beats {
    port => 5044
  }
}

filter {
  if [container][name] {
    mutate {
      add_field => { "log_type" => "docker" }
    }
  } else {
    mutate {
      add_field => { "log_type" => "syslog" }
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    user => "elastic"
    password => "changeme123"
    index => "homelab-%{+YYYY.MM.dd}"
  }
}
```

---

## 🔐 Security Configuration

### Change Default Password

**Before deployment**, update `ELASTIC_PASSWORD` in all three locations:

1. `docker-compose.yml` → elasticsearch service
2. `docker-compose.yml` → logstash service
3. `docker-compose.yml` → kibana service
4. `logstash/pipeline/logstash.conf` → output section
```yaml
# Example
- ELASTIC_PASSWORD=your_secure_password_here
```

---

## 📊 Resource Allocation (8GB RAM)

| Service | Heap Size | Container Limit | Purpose |
|---------|-----------|-----------------|---------|
| Elasticsearch | 2GB | 3GB | Data storage & indexing |
| Logstash | 1GB | 1.5GB | Log processing pipeline |
| Kibana | - | 1.5GB | Web UI & visualization |
| Filebeat | - | 512MB | Log collection |
| **Total** | - | **6.5GB** | + 1.5GB for OS |

---

## 🛠️ Management Commands

### Check Status
```bash
docker-compose ps
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f elasticsearch
```

### Restart Services
```bash
docker-compose restart
```

### Stop Stack
```bash
docker-compose down
```

### Stop & Remove Data
```bash
docker-compose down -v
```

### Monitor Resources
```bash
docker stats
```

---

## 🔍 Verification & Health Checks

### Check Elasticsearch Health
```bash
curl -u elastic:changeme123 http://localhost:9200/_cluster/health?pretty
```

Expected output:
```json
{
  "status" : "green",
  "cluster_name" : "docker-cluster"
}
```

### List Indices
```bash
curl -u elastic:changeme123 http://localhost:9200/_cat/indices?v
```

### Test Logstash
```bash
curl http://localhost:9600/?pretty
```

---

## 🐛 Troubleshooting

### Container Won't Start
```bash
# Check logs
docker-compose logs [service-name]

# Common issues:
# 1. Port conflicts - check if ports 5601, 9200, 5044 are free
# 2. Memory limits - ensure VM has enough RAM
# 3. File permissions - ensure config files are readable
```

### No Logs in Kibana
```bash
# 1. Check Filebeat is running
docker-compose logs filebeat

# 2. Check Logstash is receiving data
docker-compose logs logstash | grep "successful"

# 3. Verify Elasticsearch indices
curl -u elastic:changeme123 http://localhost:9200/_cat/indices?v
```

### Out of Memory
```bash
# Check container memory usage
docker stats

# Reduce heap sizes in docker-compose.yml if needed
# Elasticsearch: ES_JAVA_OPTS=-Xms1g -Xmx1g
# Logstash: LS_JAVA_OPTS=-Xms512m -Xmx512m
```

### Connection Refused to Elasticsearch
```bash
# Wait longer (ES takes ~90 seconds to start)

