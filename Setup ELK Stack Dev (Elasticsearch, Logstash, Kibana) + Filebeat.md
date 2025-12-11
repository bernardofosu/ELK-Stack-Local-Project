# 📘✨ ELK Stack (Elasticsearch, Logstash, Kibana) + Filebeat — Full Notes, Commands & Official Links 🌐🐾

A clean, structured guide to setting up the ELK Stack with Filebeat for centralized logging — with emojis and official installation links! 🚀📊

---

# 🖥️ **1. Overview of ELK Stack**

- **Elasticsearch** 🗄️ — Stores & indexes logs
- **Logstash** 🔧 — Processes & transforms logs
- **Kibana** 📊 — Visualizes logs & dashboards
- **Filebeat** 📤 — Ships logs from client machine to Logstash

**Flow:**
👉 App Logs → Filebeat → Logstash → Elasticsearch → Kibana

---

# 🌍 Official Installation Links

🔹 **Elasticsearch Downloads:** [https://www.elastic.co/downloads/elasticsearch](https://www.elastic.co/downloads/elasticsearch)
🔹 **Logstash Downloads:** [https://www.elastic.co/downloads/logstash](https://www.elastic.co/downloads/logstash)
🔹 **Kibana Downloads:** [https://www.elastic.co/downloads/kibana](https://www.elastic.co/downloads/kibana)
🔹 **Filebeat Downloads:** [https://www.elastic.co/downloads/beats/filebeat](https://www.elastic.co/downloads/beats/filebeat)

---

# 🟦 **2. Install & Configure Elasticsearch** 🗄️

### ✅ Install Java (required)

```bash
sudo apt update && sudo apt install openjdk-17-jre-headless -y
```

### ✅ Install Elasticsearch

```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee /etc/apt/sources.list.d/elastic-7.x.list
sudo apt update
sudo apt install elasticsearch -y
```

### ⚙️ Configure Elasticsearch

```bash
sudo vi /etc/elasticsearch/elasticsearch.yml
```

Add:

```
network.host: 0.0.0.0
cluster.name: my-cluster
node.name: node-1
discovery.type: single-node
```

### ▶️ Start Service

```bash
sudo systemctl start elasticsearch
sudo systemctl enable elasticsearch
```

### 🔍 Test Elasticsearch

```bash
curl -X GET http://localhost:9200
```

---

# 🟩 **3. Install & Configure Logstash** 🔧

### ✅ Install Logstash

```bash
sudo apt install logstash -y
```

### ⚙️ Create Pipeline Config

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
    hosts => ["http://localhost:9200"]
    index => "logs-%{+YYYY.MM.dd}"
  }
  stdout { codec => rubydebug }
}
```

### ▶️ Start Logstash

```bash
sudo systemctl start logstash
sudo systemctl enable logstash
```

### 🔓 Open Beats Port

```bash
sudo ufw allow 5044/tcp
```

---

# 🟥 **4. Install & Configure Kibana** 📊

### ✅ Install Kibana

```bash
sudo apt install kibana -y
```

### ⚙️ Configure Kibana

```bash
sudo vi /etc/kibana/kibana.yml
```

Set:

```
server.host: "0.0.0.0"
elasticsearch.hosts: ["http://localhost:9200"]
```

### ▶️ Start Kibana

```bash
sudo systemctl start kibana
sudo systemctl enable kibana
```

### 🌐 Access Kibana Dashboard

```
http://<ELK_PUBLIC_IP>:5601
```

---

# 🟦 **5. Install & Configure Filebeat** 📤

### ✅ Install Filebeat

```bash
sudo apt update
sudo apt install filebeat -y
```

### ⚙️ Configure Filebeat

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
  hosts: ["<LOGSTASH_PRIVATE_IP>:5044"]
```

### ▶️ Start Filebeat

```bash
sudo systemctl start filebeat
sudo systemctl enable filebeat
```

### 🔍 Test Filebeat

```bash
sudo filebeat test output
```

---

# 🟫 **6. Run Your App & Generate Logs** 📝

### ▶️ Run Java App & Send Logs to File

```bash
nohup java -jar app.jar > /home/ubuntu/app.log 2>&1 &
```

### ▶️ Generate Test Logs

```bash
echo "Test log at $(date)" >> /home/ubuntu/app.log
```

---

# 🔎 **7. View Logs in Kibana** 🔍📊

### 🧭 Steps:

1. Open _Kibana → Discover_
2. Create index pattern:

```
logs-*
```

3. Search logs:

```
log.file.path: "/home/ubuntu/app.log"
```

4. Create Visualizations:

   - 📈 Line charts
   - 🥧 Pie charts
   - 📄 Data tables

5. Build Dashboard → Save → "Java Log Monitoring"

---

# 🎉 **8. Summary**

You have successfully:
✔ Set up Elasticsearch, Logstash, Kibana, Filebeat
✔ Shipped logs from EC2 → Filebeat → Logstash
✔ Parsed logs with Grok
✔ Visualized logs in Kibana
✔ Built dashboards for monitoring 🚀📊

---

Let me know if you want a **diagram**, **PowerPoint slides**, or **PDF export**! 😊
