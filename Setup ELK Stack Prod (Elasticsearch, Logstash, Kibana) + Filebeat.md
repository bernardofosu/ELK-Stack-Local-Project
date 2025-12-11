# 📘✨ ELK Stack (Elasticsearch, Logstash, Kibana) + Filebeat — Full Notes Using 4 Servers With Private IPs (172.x.x.x) 🌐🐾

A clean guide for deploying ELK across **4 separate servers** inside the same VPC/subnet using **private 172.x.x.x IPs**. 🚀📊

---

# 🖥️ **1. Overview of ELK Stack**

- **Elasticsearch** 🗄️ — Stores & indexes logs
- **Logstash** 🔧 — Processes & transforms logs
- **Kibana** 📊 — UI for dashboards & log search
- **Filebeat** 📤 — Sends logs from your app server to Logstash

📌 **Flow:**
👉 App Logs → Filebeat → Logstash → Elasticsearch → Kibana

---

# 🟦 **Your 4‑Server Setup (Private IPs)**

| Server       | Role              | Example Private IP |
| ------------ | ----------------- | ------------------ |
| **Server 1** | 🗄️ Elasticsearch  | `172.31.1.10`      |
| **Server 2** | 🔧 Logstash       | `172.31.2.25`      |
| **Server 3** | 📊 Kibana         | `172.31.3.15`      |
| **Server 4** | 📤 App + Filebeat | `172.31.4.20`      |

🔒 All communication happens **inside VPC**, using private IPs — NOT localhost.

---

# 🌍 **Official Installation Links**

🔹 Elasticsearch → [https://www.elastic.co/downloads/elasticsearch](https://www.elastic.co/downloads/elasticsearch)
🔹 Logstash → [https://www.elastic.co/downloads/logstash](https://www.elastic.co/downloads/logstash)
🔹 Kibana → [https://www.elastic.co/downloads/kibana](https://www.elastic.co/downloads/kibana)
🔹 Filebeat → [https://www.elastic.co/downloads/beats/filebeat](https://www.elastic.co/downloads/beats/filebeat)

---

# 🟦 **2. Install & Configure Elasticsearch (Server 1: 172.31.1.10)** 🗄️

Install Java:

```bash
sudo apt update && sudo apt install openjdk-17-jre-headless -y
```

Install Elasticsearch:

```bash
sudo apt install elasticsearch -y
```

Configure:

```bash
sudo vi /etc/elasticsearch/elasticsearch.yml
```

Add:

```
network.host: 172.31.1.10
cluster.name: my-cluster
node.name: es-node-1
discovery.type: single-node
```

Start:

```bash
sudo systemctl start elasticsearch
sudo systemctl enable elasticsearch
```

Test:

```bash
curl http://172.31.1.10:9200
```

---

# 🟩 **3. Install & Configure Logstash (Server 2: 172.31.2.25)** 🔧

Install:

```bash
sudo apt install logstash -y
```

Pipeline config:

```bash
sudo vi /etc/logstash/conf.d/logstash.conf
```

Add:

```bash
input {
  beats {
    port => 5044
  }
}

filter {
  grok {
    match => { "message" => "%{TIMESTAMP_ISO8601:log_timestamp} %{LOGLEVEL:log_level} %{GREEDYDATA:log_message}" }
  }
}

output {
  elasticsearch {
    hosts => ["http://172.31.1.10:9200"]
    index => "logs-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

Start:

```bash
sudo systemctl start logstash
sudo systemctl enable logstash
```

Allow Filebeat input:

```bash
sudo ufw allow 5044/tcp
```

---

# 🟥 **4. Install & Configure Kibana (Server 3: 172.31.3.15)** 📊

Install:

```bash
sudo apt install kibana -y
```

Configure:

```bash
sudo vi /etc/kibana/kibana.yml
```

Set:

```
server.host: "0.0.0.0"
elasticsearch.hosts: ["http://172.31.1.10:9200"]
```

Start:

```bash
sudo systemctl start kibana
sudo systemctl enable kibana
```

Access UI:

```
http://<PUBLIC-IP-OF-SERVER-3>:5601
```

---

# 🟦 **5. Install & Configure Filebeat (Server 4: 172.31.4.20)** 📤

Install:

```bash
sudo apt update && sudo apt install filebeat -y
```

Configure Filebeat:

```bash
sudo vi /etc/filebeat/filebeat.yml
```

Add:

```yaml
filebeat.inputs:
  - type: log
    enabled: true
    paths:
      - /home/ubuntu/app.log

output.logstash:
  hosts: ["172.31.2.25:5044"]
```

Start:

```bash
sudo systemctl start filebeat
sudo systemctl enable filebeat
```

Test:

```bash
sudo filebeat test output
```

---

# 🟫 **6. Run Your App & Generate Logs (Server 4)** 📝

Run:

```bash
nohup java -jar app.jar > /home/ubuntu/app.log 2>&1 &
```

Test log:

```bash
echo "Test log at $(date)" >> /home/ubuntu/app.log
```

---

# 🔎 **7. View Logs in Kibana (Server 3 UI)** 🔍📊

1️⃣ Open Kibana → Discover
2️⃣ Create index pattern:

```
logs-*
```

3️⃣ Filter logs:

```
log.file.path: "/home/ubuntu/app.log"
```

4️⃣ Build charts & dashboards 🎉

---

# 🗺️ **Full 172.x.x.x Architecture Diagram**

```
   +-------------------+
   |   Kibana Server   |
   | 172.31.3.15:5601  |
   +---------+---------+
             |
             | connects to Elasticsearch
             |
   +---------v---------+
   | Elasticsearch     |
   | 172.31.1.10:9200  |
   +---------+---------+
             |
             | receives logs from Logstash
             |
   +---------v---------+
   | Logstash Server   |
   | 172.31.2.25:5044  |
   +---------+---------+
             |
             | receives logs from Filebeat
             |
   +---------v---------+
   | App Server        |
   | Filebeat          |
   | 172.31.4.20       |
   +-------------------+
```

---

# 🎉 **8. Summary**

✔ Fully distributed ELK stack across 4 servers
✔ Uses private 172.x.x.x IPs inside VPC
✔ More secure + scalable
✔ Filebeat → Logstash → Elasticsearch → Kibana working end‑to‑end

---

Want me to add:
📌 A PDF export
📌 A PowerPoint version
📌 Monitoring + alerting setup
📌 OpenSearch alternative notes

Just tell me! 😊
