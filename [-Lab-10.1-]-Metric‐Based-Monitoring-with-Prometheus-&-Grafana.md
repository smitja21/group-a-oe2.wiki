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

<img width="912" height="368" alt="image" src="https://github.com/user-attachments/assets/73be5af0-dce5-45e1-aa81-a39049207095" />

<img width="1904" height="849" alt="image" src="https://github.com/user-attachments/assets/c25112e1-e10f-49d6-8377-9e269b3241e7" />
