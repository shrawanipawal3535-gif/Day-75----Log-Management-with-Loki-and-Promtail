# Day-75----Log-Management-with-Loki-and-Promtail

# Task
Metrics tell you what is broken. Logs tell you why. Yesterday you built the metrics pipeline with Prometheus, Node Exporter, cAdvisor, and Grafana. Today you add the second pillar of observability -- logs.

You will set up Grafana Loki (a log aggregation system built by the Grafana team) and Promtail (the agent that ships logs to Loki). By the end of today, your Grafana instance will show both metrics and logs side by side.

# Expected Output

- Loki running as a log storage backend
- Promtail collecting Docker container logs and shipping them to Loki
- Loki added as a datasource in Grafana
- LogQL queries running in Grafana Explore
- A markdown file: day-75-loki-promtail.md

# Challenge Tasks

# Task 1: Understand the Logging Pipeline

Before writing any config, understand how the pieces fit together:

<img width="667" height="397" alt="image" src="https://github.com/user-attachments/assets/3e834195-7bff-4721-8035-c0837d4c5852" />

1. Loki does not index the full text of logs -- it only indexes labels (like container name, job, filename)

ANS:Grafana Loki does not index full log content, only labels like container, job, and filename.
Logs are stored in compressed form and searched after filtering by labels.
This makes it cheaper and similar to Prometheus (label-based approach).

2.This makes Loki much cheaper to run and simpler to operate

ANS: Yes, Because Grafana Loki only indexes labels (not full logs), it uses less storage and memory.
This reduces infrastructure cost and complexity.
So Loki becomes **cheaper to run and easier to maintain**.

3.Think of it as "Prometheus, but for logs" -- same label-based approach

ANS: Yes, Grafana Loki works like Prometheus but for logs, using labels instead of full-text indexing.
Both use a **label-based approach** for efficient querying.

# Task 2: Add Loki to the Stack

Create the Loki configuration file.

mkdir -p loki

Create loki/loki-config.yml:

<img width="573" height="599" alt="image" src="https://github.com/user-attachments/assets/3921623e-73de-43cc-98f3-58476512f660" />

# What this config does:

- auth_enabled: false -- single-tenant mode, no authentication needed
- store: tsdb -- uses Loki's time-series database for indexing
- object_store: filesystem -- stores log chunks on local disk
- replication_factor: 1 -- single instance, no replication (fine for learning)

Add Loki to your docker-compose.yml:
<img width="606" height="245" alt="image" src="https://github.com/user-attachments/assets/cece33a1-caad-400a-b110-7fce717538a1" />

Add loki_data to your volumes section:

<img width="296" height="131" alt="image" src="https://github.com/user-attachments/assets/153abdb8-0618-4047-b6cd-f23e35e0635c" />

Start Loki:

docker compose up -d loki

Verify Loki is running:

curl http://localhost:3100/ready

You should see ready.

<img width="925" height="69" alt="Image" src="https://github.com/user-attachments/assets/5ba1bb60-288a-44f7-a702-90cdea90d726" />


# Task 3: Add Promtail to Collect Container Logs

Promtail is the log collection agent. It reads Docker container log files from the host and pushes them to Loki.

mkdir -p promtail

Create promtail/promtail-config.yml:

<img width="720" height="464" alt="image" src="https://github.com/user-attachments/assets/af06cdbc-6dd3-470b-a0e9-85e25549b42f" />

# What this config does:

- positions -- tracks which log lines have already been shipped (like a bookmark)
- clients -- where to send logs (Loki endpoint)
- __path__ -- the glob pattern to find Docker JSON log files on the host
- pipeline_stages: docker: {} -- parses the Docker JSON log format and extracts timestamp, stream (stdout/stderr), and the log message
  
Add Promtail to your docker-compose.yml:

<img width="732" height="228" alt="image" src="https://github.com/user-attachments/assets/d11c0931-af86-49e5-b569-cebd11ad93c7" />

# Why these volume mounts?

- /var/lib/docker/containers -- where Docker stores container log files (read-only)
- /var/run/docker.sock -- lets Promtail discover container metadata (names, labels)
  
Restart the stack:

docker compose up -d

Generate some logs by hitting the notes app:

for i in $(seq 1 20); do curl -s http://localhost:8000 > /dev/null; done

# Task 4: Add Loki as a Grafana Datasource

You can add it manually through the UI or auto-provision it with YAML.

Option A -- Provision via YAML (recommended):

Update grafana/provisioning/datasources/datasources.yml:

<img width="544" height="364" alt="image" src="https://github.com/user-attachments/assets/1ec7660d-dc12-4262-ac80-22b9ab31371c" />

Restart Grafana to pick up the new datasource:

docker compose restart grafana

# Option B -- Manual UI setup:

1. Go to Connections > Data Sources > Add data source
2. Select Loki
3. URL: http://loki:3100
4. Save & Test
   
Either way, you should now have two datasources in Grafana: Prometheus and Loki.

<img width="1896" height="360" alt="Image" src="https://github.com/user-attachments/assets/a1333632-d874-4cbd-9cdb-896a70c0f73e" />


# Task 5: Query Logs with LogQL

LogQL is Loki's query language -- similar to PromQL but for logs.

Go to Grafana > Explore (compass icon). Select Loki as the datasource.

1. Stream selector -- filter logs by labels:

{job="docker"}

This shows all Docker container logs.

2. Filter by container name:
   
{container_name="prometheus"}

3. Keyword search -- filter log lines by content:

{job="docker"} |= "error"

|= means "line contains". This finds all log lines with the word "error".

4. Negative filter:

{job="docker"} != "health"

Excludes lines containing "health" (useful to filter out health check noise).

5. Regex filter:

{job="docker"} |~ "status=[45]\\d{2}"

Finds lines with HTTP 4xx or 5xx status codes.

6. Log metric queries -- count log lines over time:
   
count_over_time({job="docker"}[5m])

7. Rate of logs per second:

rate({job="docker"}[5m])

8. Top containers by log volume:
   
topk(5, sum by (container_name) (rate({job="docker"}[5m])))

Exercise: Write a LogQL query that finds all error logs from the notes-app container in the last 1 hour. Then write another query that counts how many error lines per minute.

<img width="944" height="903" alt="Image" src="https://github.com/user-attachments/assets/bd29739e-bcfa-4ae2-9bff-f903333e3a1c" />
<img width="962" height="447" alt="Image" src="https://github.com/user-attachments/assets/4ca5aeda-ce2c-472f-b276-3e57c04549b9" />
<img width="958" height="417" alt="Image" src="https://github.com/user-attachments/assets/831a6530-51ad-4c08-a3ed-20fe09e2820e" />
<img width="935" height="479" alt="Image" src="https://github.com/user-attachments/assets/14037aa4-6dce-4aa7-a706-9d1b60794d75" />
<img width="933" height="492" alt="Image" src="https://github.com/user-attachments/assets/13a45b07-33a5-4bf3-b2c9-bed768f65da2" />
<img width="957" height="475" alt="Image" src="https://github.com/user-attachments/assets/6f6e2ede-45d4-44b2-9fec-6457037a4601" />
<img width="946" height="500" alt="Image" src="https://github.com/user-attachments/assets/58915d5a-9830-4c8c-bb4f-a9e66347589e" />
<img width="931" height="511" alt="Image" src="https://github.com/user-attachments/assets/e8d7f97c-c11e-4e0a-96bf-5cec49b2e69b" />
<img width="960" height="700" alt="Image" src="https://github.com/user-attachments/assets/9f0c181d-a82e-4c03-8a67-896621763ab0" />






