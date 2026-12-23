# Local ELK Stack Guide (Windows + Docker Desktop)

A complete, step-by-step record of deploying, troubleshooting, and operating a local **ELK Stack** (Filebeat → Logstash → Elasticsearch → Kibana) to automatically ship, parse, store, search, and visualize `.log` files.

---

## 1. Architecture Overview

```text
app.log  ──▶  Filebeat  ──▶  Logstash (:5044)  ──▶  Elasticsearch (:9200)  ──▶  Kibana (:5601)
(source)     (shipper)        (processor)               (storage)                (dashboard UI)
```

### Understanding the Ports

| Service | Port | Protocol | Can Open in Browser? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Elasticsearch** | `9200` | HTTP (REST API) | Yes (`http://localhost:9200`) | Stores and indexes JSON documents; handles searches. |
| **Kibana** | `5601` | HTTP (Web UI) | Yes (`http://localhost:5601`) | Visual UI for searching (`Discover`), managing (`Dev Tools`), and charts (`Dashboards` / `Lens`). |
| **Logstash** | `5044` | Binary Lumberjack (Beats TCP) | **No** (`GET` fails with protocol error) | Receives logs from Filebeat, parses them with Grok, and sends them to Elasticsearch. |
| **Filebeat** | None | Outbound TCP to `:5044` | No | Watches `app.log` and forwards new lines to Logstash. |

> **Important Note on Port `5044`:** Visiting `http://localhost:5044` in a browser sends an HTTP `GET` request, which causes Logstash to log: `InvalidFrameProtocolException: Invalid version of beats protocol: 69` (ASCII `69` = `'E'` from `GET`). This is completely normal. Logstash's port `5044` is strictly a backend pipe for Beats, not a webpage.

---

## 2. Project Structure

All configuration and log files live in: `C:\Users\ALOK\Desktop\elk-local\`

* `docker-compose.yml` — Runs all 4 containers (`es-local`, `logstash-local`, `kibana-local`, `filebeat-local`).
* `logstash.conf` — Configures Logstash input (`5044`), Grok filter (`log_level` + `log_message`), and output to Elasticsearch.
* `filebeat.yml` — Tells Filebeat to read `app.log` and send lines to `logstash:5044`.
* `app.log` — Local log file monitored in real time by Filebeat.

---

## 3. Common Issues & Fixes Encountered

### Issue 1: `property filebeat is not allowed` in `docker-compose.yml`

* **Cause:** YAML indentation error (`filebeat:` was indented 4 spaces instead of 2, placing it inside `logstash:`).
* **Fix:** Align `filebeat:` directly under `logstash:` (2 spaces from the left edge, directly under `services:`).

### Issue 2: `filebeat.yml can only be writable by the owner ("-rwxrwxrwx")`

* **Cause:** Windows file mounts appear with full read/write/execute permissions inside Linux Docker containers, which Filebeat blocks for security.
* **Fix:** Add `--strict.perms=false` to the `filebeat` service in `docker-compose.yml`:

  ```yaml
  filebeat:
    image: docker.elastic.co/beats/filebeat:8.15.0
    container_name: filebeat-local
    user: root
    command: ["filebeat", "-e", "--strict.perms=false"]
    volumes:
      - ./filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - ./app.log:/usr/share/filebeat/logs/app.log:ro
    depends_on:
      - logstash
  ```
* **Apply change:**

  ```powershell
  docker compose up -d filebeat
  ```

### Issue 3: Kibana Shows "No results match your search criteria"

* **Cause:** Old manual test logs used the field name `level`, whereas real Filebeat + Logstash logs parsed by Grok use **`log_level`**.
* **Fix:** Clear `level:"ERROR"` from the Kibana search bar and query with **`log_level:"ERROR"`** instead.

### Issue 4: New Lines in `app.log` Not Appearing Immediately

* **Cause:** Filebeat tracks lines using a newline (`\n`) and keeps an internal registry bookmark of its last read position.
* **Fix:**
  * Always **append** new lines at the bottom of `app.log` (editing old lines won't re-send them).
  * Always press **Enter** at the end of the last line before saving (`Ctrl + S`).

---

## 4. Essential Docker Commands

Run these in PowerShell inside `C:\Users\ALOK\Desktop\elk-local`:

```powershell
# Start the entire stack in the background
docker compose up -d

# Restart only Filebeat after config changes
docker compose up -d filebeat

# Restart Logstash after editing logstash.conf
docker compose restart logstash

# Check recent Filebeat logs (look for "Connection ... established" and "acked")
docker compose logs --tail 20 filebeat

# Check recent Logstash logs (or stream live with -f)
docker compose logs --tail 30 logstash
docker compose logs -f logstash

# Stop all containers
docker compose down
```

---

## 5. Testing Live Log Streaming (`app.log`)

Open `C:\Users\ALOK\Desktop\elk-local\app.log`, append lines matching the `LEVEL message` format, press **Enter** after the last line, and save:

```text
INFO Order 1025 confirmed
INFO User profile updated
WARN Disk usage reached 82 percent
WARN Slow database query detected
ERROR Redis cache timeout
```

Wait \~5–10 seconds, then refresh **Kibana → Discover (`app-logs*`)**.

---

## 6. Essential Kibana Dev Tools Commands

Access at: `http://localhost:5601/app/dev_tools#/console`

| Command | Purpose |
| :--- | :--- |
| `GET _cat/indices/app-logs*?v` | List all `app-logs` indices, status, and document counts. |
| `GET /app-logs*/_count` | Count total documents across all `app-logs*` indices. |
| `GET /app-logs-2026.12.23/_search` | View raw JSON documents inside today's index. |
| `DELETE /app-logs` | Delete only the manual dummy test index (keeps real Filebeat indices intact). |
| `DELETE /app-logs-2026.12.23` | Permanently delete today's Filebeat index. |

### Delete Specific Logs by Query

Example: Delete only `INFO` logs while keeping `WARN` and `ERROR`:

```http
POST /app-logs*/_delete_by_query
{
  "query": {
    "term": {
      "log_level.keyword": "INFO"
    }
  }
}
```

> **Note:** Deleting an index in Elasticsearch does not make Filebeat re-send old lines automatically, because Filebeat remembers its registry offset.

---

## 7. Viewing & Filtering Logs in Kibana Discover

1. Open `http://localhost:5601` → **☰ Menu** → **Analytics** → **Discover**.
2. Select **`app-logs*`** in the top-left index dropdown.
3. Filter using KQL in the search bar:
   * `log_level:"ERROR"`
   * `log_level:"WARN"`
   * `log_level:"INFO"`
4. **Clean Table View:** On the left sidebar under **Available fields**, click **`+`** next to `@timestamp`, `log_level`, and `log_message` to hide noisy metadata fields.

---

## 8. Building a Bar Chart Dashboard (Kibana Lens)

1. Open **☰ Menu** → **Analytics** → **Dashboards** → **Create dashboard** → **Create visualization**.
2. Confirm **`app-logs*`** is selected in the top-left dropdown.
3. Expand **`Available fields`** on the left sidebar.
4. Drag **`log_level.keyword`** onto the **Horizontal axis** (for vertical bars).
5. Drag **`# Records`** onto the **Vertical axis** (Count of records).
6. *(Optional)* Drag **`log_level.keyword`** into **Breakdown** to color-code each log level separately.
7. Click **Save**, name it (e.g., `Log Levels Overview`), and save it to a dashboard.

---

## 9. Next Steps to Explore

1. **Realistic API Log Parsing:** Upgrade `logstash.conf` Grok rules to parse timestamps, HTTP methods, endpoints, status codes, and latency (e.g., `2026-12-23 13:45:10 ERROR /api/v1/login 500 245ms Invalid credentials`).
2. **Real App Integration:** Connect a Python (FastAPI), Node.js, or Go app to write structured logs directly into `app.log`.
3. **Metricbeat:** Add a Metricbeat container to monitor CPU, RAM, and Docker container metrics alongside your logs in Kibana.























# Local ELK Stack Guide (Windows + Docker Desktop)

A complete, step-by-step record of deploying, troubleshooting, and operating a local **ELK Stack** (Filebeat → Logstash → Elasticsearch → Kibana) to automatically ship, parse, store, search, and visualize `.log` files.

---

## 1. Architecture Overview

```text
app.log  ──▶  Filebeat  ──▶  Logstash (:5044)  ──▶  Elasticsearch (:9200)  ──▶  Kibana (:5601)
(source)     (shipper)        (processor)               (storage)                (dashboard UI)
```

### Understanding the Ports

| Service | Port | Protocol | Can Open in Browser? | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **Elasticsearch** | `9200` | HTTP (REST API) | Yes (`http://localhost:9200`) | Stores and indexes JSON documents; handles searches. |
| **Kibana** | `5601` | HTTP (Web UI) | Yes (`http://localhost:5601`) | Visual UI for searching (`Discover`), managing (`Dev Tools`), and charts (`Dashboards` / `Lens`). |
| **Logstash** | `5044` | Binary Lumberjack (Beats TCP) | **No** (`GET` fails with protocol error) | Receives logs from Filebeat, parses them with Grok, and sends them to Elasticsearch. |
| **Filebeat** | None | Outbound TCP to `:5044` | No | Watches `app.log` and forwards new lines to Logstash. |

> **Important Note on Port `5044`:** Visiting `http://localhost:5044` in a browser sends an HTTP `GET` request, which causes Logstash to log: `InvalidFrameProtocolException: Invalid version of beats protocol: 69` (ASCII `69` = `'E'` from `GET`). This is completely normal. Logstash's port `5044` is strictly a backend pipe for Beats, not a webpage.

---

## 2. Project Structure

All configuration and log files live in: `C:\Users\ALOK\Desktop\elk-local\`

* `docker-compose.yml` — Runs all 4 containers (`es-local`, `logstash-local`, `kibana-local`, `filebeat-local`).
* `logstash.conf` — Configures Logstash input (`5044`), Grok filter (`log_level` + `log_message`), and output to Elasticsearch.
* `filebeat.yml` — Tells Filebeat to read `app.log` and send lines to `logstash:5044`.
* `app.log` — Local log file monitored in real time by Filebeat.

---

## 3. Complete `docker-compose.yml`

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.0
    container_name: es-local
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ports:
      - "9200:9200"

  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.0
    container_name: kibana-local
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch

  logstash:
    image: docker.elastic.co/logstash/logstash:8.15.0
    container_name: logstash-local
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    environment:
      - "LS_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "5044:5044"
    depends_on:
      - elasticsearch

  filebeat:
    image: docker.elastic.co/beats/filebeat:8.15.0
    container_name: filebeat-local
    user: root
    command: ["filebeat", "-e", "--strict.perms=false"]
    volumes:
      - ./filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - ./app.log:/usr/share/filebeat/logs/app.log:ro
    depends_on:
      - logstash
```

### What Each Service Does

* **`elasticsearch` (`es-local`):** Single-node Elasticsearch 8.15.0 with security disabled (for local learning), 1 GB JVM heap (`-Xms1g -Xmx1g`), exposed on port `9200`.
* **`kibana` (`kibana-local`):** Connects internally to `http://elasticsearch:9200` and exposes the web UI on port `5601`.
* **`logstash` (`logstash-local`):** Mounts your local `logstash.conf`, caps JVM memory at 512 MB (`-Xms512m -Xmx512m`), and listens on port `5044` for binary Beats traffic.
* **`filebeat` (`filebeat-local`):** Runs as `root` with `--strict.perms=false` (to bypass Windows file permission errors), mounts `filebeat.yml` and `app.log` as read-only (`:ro`), and starts after `logstash`.

---

## 4. Common Issues & Fixes Encountered

### Issue 1: `property filebeat is not allowed` in `docker-compose.yml`

* **Cause:** YAML indentation error (`filebeat:` was indented 4 spaces instead of 2, placing it inside `logstash:`).
* **Fix:** Align `filebeat:` directly under `logstash:` (2 spaces from the left edge, directly under `services:`).

### Issue 2: `filebeat.yml can only be writable by the owner ("-rwxrwxrwx")`

* **Cause:** Windows file mounts appear with full read/write/execute permissions inside Linux Docker containers, which Filebeat blocks for security.
* **Fix:** Add `--strict.perms=false` to the `filebeat` service in `docker-compose.yml`:

  ```yaml
  filebeat:
    image: docker.elastic.co/beats/filebeat:8.15.0
    container_name: filebeat-local
    user: root
    command: ["filebeat", "-e", "--strict.perms=false"]
    volumes:
      - ./filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - ./app.log:/usr/share/filebeat/logs/app.log:ro
    depends_on:
      - logstash
  ```
* **Apply change:**

  ```powershell
  docker compose up -d filebeat
  ```

### Issue 3: Kibana Shows "No results match your search criteria"

* **Cause:** Old manual test logs used the field name `level`, whereas real Filebeat + Logstash logs parsed by Grok use **`log_level`**.
* **Fix:** Clear `level:"ERROR"` from the Kibana search bar and query with **`log_level:"ERROR"`** instead.

### Issue 4: New Lines in `app.log` Not Appearing Immediately

* **Cause:** Filebeat tracks lines using a newline (`\n`) and keeps an internal registry bookmark of its last read position.
* **Fix:**
  * Always **append** new lines at the bottom of `app.log` (editing old lines won't re-send them).
  * Always press **Enter** at the end of the last line before saving (`Ctrl + S`).

---

## 5. Essential Docker Commands

Run these in PowerShell inside `C:\Users\ALOK\Desktop\elk-local`:

```powershell
# Start the entire stack in the background
docker compose up -d

# Restart only Filebeat after config changes
docker compose up -d filebeat

# Restart Logstash after editing logstash.conf
docker compose restart logstash

# Check recent Filebeat logs (look for "Connection ... established" and "acked")
docker compose logs --tail 20 filebeat

# Check recent Logstash logs (or stream live with -f)
docker compose logs --tail 30 logstash
docker compose logs -f logstash

# Stop all containers
docker compose down
```

---

## 6. Testing Live Log Streaming (`app.log`)

Open `C:\Users\ALOK\Desktop\elk-local\app.log`, append lines matching the `LEVEL message` format, press **Enter** after the last line, and save:

```text
INFO Order 1025 confirmed
INFO User profile updated
WARN Disk usage reached 82 percent
WARN Slow database query detected
ERROR Redis cache timeout
```

Wait \~5–10 seconds, then refresh **Kibana → Discover (`app-logs*`)**.

---

## 7. Essential Kibana Dev Tools Commands

Access at: `http://localhost:5601/app/dev_tools#/console`

| Command | Purpose |
| :--- | :--- |
| `GET _cat/indices/app-logs*?v` | List all `app-logs` indices, status, and document counts. |
| `GET /app-logs*/_count` | Count total documents across all `app-logs*` indices. |
| `GET /app-logs-2026.12.23/_search` | View raw JSON documents inside today's index. |
| `DELETE /app-logs` | Delete only the manual dummy test index (keeps real Filebeat indices intact). |
| `DELETE /app-logs-2026.12.23` | Permanently delete today's Filebeat index. |

### Delete Specific Logs by Query

Example: Delete only `INFO` logs while keeping `WARN` and `ERROR`:

```http
POST /app-logs*/_delete_by_query
{
  "query": {
    "term": {
      "log_level.keyword": "INFO"
    }
  }
}
```

> **Note:** Deleting an index in Elasticsearch does not make Filebeat re-send old lines automatically, because Filebeat remembers its registry offset.

---

```
docker compose up -d filebeat

dcoker compose up -d 

docker compose up -d filebeat



```


## 8. Viewing & Filtering Logs in Kibana Discover

1. Open `http://localhost:5601` → **☰ Menu** → **Analytics** → **Discover**.
2. Select **`app-logs*`** in the top-left index dropdown.
3. Filter using KQL in the search bar:
   * `log_level:"ERROR"`
   * `log_level:"WARN"`
   * `log_level:"INFO"`
4. **Clean Table View:** On the left sidebar under **Available fields**, click **`+`** next to `@timestamp`, `log_level`, and `log_message` to hide noisy metadata fields.

---

## 9. Building a Bar Chart Dashboard (Kibana Lens)

1. Open **☰ Menu** → **Analytics** → **Dashboards** → **Create dashboard** → **Create visualization**.
2. Confirm **`app-logs*`** is selected in the top-left dropdown.
3. Expand **`Available fields`** on the left sidebar.
4. Drag **`log_level.keyword`** onto the **Horizontal axis** (for vertical bars).
5. Drag **`# Records`** onto the **Vertical axis** (Count of records).
6. *(Optional)* Drag **`log_level.keyword`** into **Breakdown** to color-code each log level separately.
7. Click **Save**, name it (e.g., `Log Levels Overview`), and save it to a dashboard.

---

## 10. Next Steps to Explore

1. **Realistic API Log Parsing:** Upgrade `logstash.conf` Grok rules to parse timestamps, HTTP methods, endpoints, status codes, and latency (e.g., `2026-12-23 13:45:10 ERROR /api/v1/login 500 245ms Invalid credentials`).
2. **Real App Integration:** Connect a Python (FastAPI), Node.js, or Go app to write structured logs directly into `app.log`.
3. **Metricbeat:** Add a Metricbeat container to monitor CPU, RAM, and Docker container metrics alongside your logs in Kibana.