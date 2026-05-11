> [!NOTE] 
> [#82: Manual Installation and Baseline Configuration Validation for Prometheus, Node Exporter, and Grafana
](https://request.op-bit.nz/Ticket/Display.html?id=82)

# Part 1: Install and Run Prometheus

## Task 1: Download the Prometheus binary release

<img width="800" height="396" alt="image" src="https://github.com/user-attachments/assets/7002b593-ea29-46ff-8b74-70fbc27a5599" />

Downloading prometheus-2.53.4.linux-amd64.tar.gz

<img width="468" height="273" alt="image" src="https://github.com/user-attachments/assets/f275cf40-a2c8-4770-b444-581be4e54168" />

<img width="597" height="79" alt="image" src="https://github.com/user-attachments/assets/a4e1b595-fe05-43b5-9ca6-be4272790016" />

Unzipping download

## Task 2: Read the default prometheus.yml

<img width="697" height="466" alt="image" src="https://github.com/user-attachments/assets/28de87b4-d94a-4cbd-92f6-99100eaa3cad" />

## Task 3: Run Prometheus in the foreground (smoke test)

<img width="941" height="484" alt="image" src="https://github.com/user-attachments/assets/dcfd44e9-a434-48d7-9dc8-9c737f693b57" />

Manually running

<img width="331" height="78" alt="image" src="https://github.com/user-attachments/assets/8b6c16b3-2aab-4b44-8d18-a0ef2081b468" />

Adding firewall rules

<img width="951" height="985" alt="image" src="https://github.com/user-attachments/assets/6a052cba-5dda-4619-9c23-d867110b3f3f" />

running in browser

## Task 4: Install Prometheus as a systemd service

<img width="825" height="99" alt="image" src="https://github.com/user-attachments/assets/92416ddf-8424-4c86-8e46-edc6d9bad520" />

<img width="687" height="281" alt="image" src="https://github.com/user-attachments/assets/6d29bce3-bf2c-4bb7-9dc3-a8a48a77ff2d" />

<img width="800" height="321" alt="image" src="https://github.com/user-attachments/assets/f78c9cf4-8f32-4c42-812c-e8efb62d9e45" />

**1. Paste the output of systemctl status prometheus. Is Active green and running?**
```
group-a@backup-a:~$ systemctl status prometheus
● prometheus.service - Prometheus
     Loaded: loaded (/etc/systemd/system/prometheus.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-05-11 20:41:03 UTC; 1min 10s ago
   Main PID: 580673 (prometheus)
      Tasks: 7 (limit: 4676)
     Memory: 35.8M (peak: 39.9M)
        CPU: 183ms
     CGroup: /system.slice/prometheus.service
             └─580673 /usr/local/bin/prometheus/prometheus --config.file=/usr/local/bin/prometheus/prometheus.yml >
lines 1-9/9 (END)
```

Yes it's green and running

2. What does the journal line “Server is ready to receive web requests” indicate? Why
does Prometheus emit this after the TSDB is loaded?

That the database is ready to start recording information

# Part 2: Explore the Web UI and Add the Node Exporter

## 3.1 The Targets page

<img width="938" height="485" alt="image" src="https://github.com/user-attachments/assets/501fde7d-347d-41f9-bfa9-2dbfd87d4edc" />

## 3.2 The Graph / Table view

<img width="1897" height="724" alt="image" src="https://github.com/user-attachments/assets/53268e1d-e704-4234-acf6-7b20d22b3cd8" />

## 3.3 Adding the Node Exporter

<img width="942" height="467" alt="image" src="https://github.com/user-attachments/assets/f1a5fe7d-d3f4-4791-86e4-d19cac827ac1" />

Downloading node explorer

<img width="637" height="121" alt="image" src="https://github.com/user-attachments/assets/49df4dc6-23d7-4dff-81db-dad0a623f2db" />

extracted files

<img width="854" height="72" alt="image" src="https://github.com/user-attachments/assets/30a9b5bf-ce65-435d-9b33-bcf346671a60" />

## Task 6: Create a systemd unit for the Node Exporter

<img width="728" height="241" alt="image" src="https://github.com/user-attachments/assets/fee1c1ec-0fb6-4a38-abc3-d4a564b446dc" />

<img width="937" height="375" alt="image" src="https://github.com/user-attachments/assets/37d7a653-dfe7-446c-8230-45e46268377d" />

<img width="941" height="570" alt="image" src="https://github.com/user-attachments/assets/f5932279-c281-41cb-9418-d6042bef16e9" />

## Task 7: Tell Prometheus about the new target

<img width="701" height="225" alt="image" src="https://github.com/user-attachments/assets/c9551b52-99f8-411d-98d0-f0dca748d3d9" />

**1. Paste a screenshot of the Targets page showing both jobs as UP.**

<img width="944" height="409" alt="image" src="https://github.com/user-attachments/assets/326cf23f-c81e-4420-a086-561779f1c0b4" />

**2. Run node_load1 in the Graph tab and paste a screenshot of the resulting plot. What**
**does “load average” actually measure on Linux?**

<img width="934" height="728" alt="image" src="https://github.com/user-attachments/assets/c5b79177-df1d-4614-b5c7-479504d9715a" />

Load average measures average number of processes being executed by the CPU or are waiting for execution.

**3. Why does Prometheus separate the exporter from the Prometheus server? What’s**
**the advantage of putting the metric generation in a separate process?**

Keeps the monitoring separate from the application/server. Since the exporter is lighter than the Prometheus server, it means on the clients we don't need to be running the whole server just the metric generation.

# Part 3: Recording and Alerting Rules

## Task 8: Create two rule files

<img width="748" height="376" alt="image" src="https://github.com/user-attachments/assets/59f1d2af-42bf-48a3-a91e-60fc193d9123" />

<img width="630" height="310" alt="image" src="https://github.com/user-attachments/assets/2a65ec94-90fc-4824-9d81-eb4c7211b8b9" />

<img width="740" height="68" alt="image" src="https://github.com/user-attachments/assets/009b17a6-84b7-4b60-8840-24af9033a37d" />

<img width="585" height="46" alt="image" src="https://github.com/user-attachments/assets/7a4a6205-e1b0-4857-8811-7627b955d6f8" />

After some fixing of indents...

## Task 10: Wire the rule files into prometheus.yml

<img width="709" height="283" alt="image" src="https://github.com/user-attachments/assets/3a7c4a0c-dcb7-4ede-8175-23019fb1f260" />

<img width="950" height="352" alt="image" src="https://github.com/user-attachments/assets/ffd7bbf7-6e69-4c8d-af3e-f6c0f65ff294" />

## 4.2 Watching an alert progress through its states

**1. Take three screenshots of the Alerts page: one with InstanceDown Inactive, one with**
**it Pending, and one with it Firing.**

<img width="934" height="343" alt="image" src="https://github.com/user-attachments/assets/e2027d4b-2c3c-48fb-8d3c-e56202d2b812" />

<img width="1904" height="497" alt="image" src="https://github.com/user-attachments/assets/629c5ad1-1039-40b8-9e5b-58d4f72ecbc6" />

<img width="991" height="514" alt="image" src="https://github.com/user-attachments/assets/45e7f6b0-0d98-4103-8f7f-20701f182f4a" />

**2. What is the purpose of the for: duration? What would happen if you set for: 0s?**

The duration is how long before it fires the rule, if 0 was set, if a alert was quickly to go off and then back it would cause to a possible false positive. 

**3. InstanceDown fires after one minute; HighCPUUsage in the reference examples fires**
**after ten minutes. Why are these durations different? What’s the principle for picking a**
**for: value?**

Based on the severity the durations are different. The instance down is high severity and we want to know quickly while high CPU usage is often less immediately critical, where a process could just be using it the CPU processing something but after 10mins it might be more than just that.

# Part 4: Visualise with Grafana

## Task 11: Install Grafana from the official APT repository

<img width="800" height="691" alt="image" src="https://github.com/user-attachments/assets/38b3df86-1c9d-4dbb-b78d-d4f4ffb3bc24" />

## Task 12: Start Grafana and open the UI

<img width="931" height="224" alt="image" src="https://github.com/user-attachments/assets/8bdf5838-c0bf-4a3e-8460-376b7882c09d" />

## Task 13: Add Prometheus as a data source

<img width="917" height="173" alt="image" src="https://github.com/user-attachments/assets/e320ff2f-76dc-4616-9cfe-a0149be7ecaf" />

## Task 14: Import the Node Exporter Full dashboard

**1. Paste a screenshot of your imported dashboard.**

<img width="943" height="916" alt="image" src="https://github.com/user-attachments/assets/d1cd1cca-706b-4dd5-b966-53bed4013de2" />

**2. Click into one of the panels (e.g. CPU Busy) and inspect the underlying PromQL**
**query (use the Edit option). Paste the query and explain what each part does.**

```
100 * (1 - avg(rate(node_cpu_seconds_total{mode="idle",instance="$node",job="$job"}[$__rate_interval])))
```

Calculates the average percentage of time the CPU is NOT idle across all cores, then display it as a percentage.

**3. The dashboard says “RootFS Total: 29 GiB” on the example host. What metric and**
**what aggregation produces that number?**

The total size of the root filesystem on this server

## Verification Summary

<img width="461" height="143" alt="image" src="https://github.com/user-attachments/assets/d55b689e-50b7-4610-968c-38207c09d8c5" />

Rest of the verification can be found in the content above 