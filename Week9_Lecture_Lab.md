# QHO594 Unit 9 | Live Monitoring Missions

**Run commands one at a time from `Week9_Monitoring_Lab/` in macOS/Linux Terminal or Windows WSL.** Prerequisites: Docker Engine/Desktop running and Python 3 available for `start.sh`.

## Mission 0 — Start the monitoring stack (5 min)
Start the real campus-status app, Prometheus, Blackbox Exporter, Node Exporter and Grafana.

```bash
chmod +x start.sh stop.sh reset-faults.sh
./start.sh
docker compose ps
```

Open **Grafana** at http://localhost:3039 (login: `admin`; password displayed by `./start.sh` and saved in `.env`). Go to **Dashboards → Campus Operations → QHO594 | Campus Monitoring & Incident Response**; allow several 5-second scrapes. Prometheus: http://localhost:9099. Campus app: http://localhost:8099.

## Mission 1 — Establish the healthy baseline (5 min)
Prove all three service endpoints work before introducing a fault; record their HTTP status and dashboard readings.

```bash
curl -i http://127.0.0.1:8099/health
curl -i http://127.0.0.1:8099/catalogue
curl -i http://127.0.0.1:8099/library
curl -s http://127.0.0.1:8099/metrics | head -n 25
```

**Expected:** All three HTTP checks return **200**. Screenshot the Grafana availability/status and latency panels.

## Mission 2 — Diagnose a *slow but available* catalogue (8 min)
Inject latency, measure it with curl and compare the HTTP status with the Grafana latency graph.

```bash
touch flags/catalogue_slow
curl -s -o /dev/null -w 'status=%{http_code} elapsed=%{time_total}s\n' http://127.0.0.1:8099/catalogue
curl -i http://127.0.0.1:8099/health
```

**Expected:** Catalogue remains **200** but takes approximately **0.45 seconds**; `/health` stays **200**. Observe the latency spike after fresh scrapes, then recover:

```bash
rm -f flags/catalogue_slow
curl -s -o /dev/null -w 'status=%{http_code} elapsed=%{time_total}s\n' http://127.0.0.1:8099/catalogue
```

## Mission 3 — Diagnose a *partially unavailable* service (8 min)
Make the library endpoint return 503 while other endpoints remain healthy; identify the incident's scope.

```bash
touch flags/library_down
curl -i http://127.0.0.1:8099/library
curl -i http://127.0.0.1:8099/health
curl -i http://127.0.0.1:8099/catalogue
```

**Expected:** Library **503**; health and catalogue **200**. Compare Grafana's HTTP status and availability panels, then recover:

```bash
rm -f flags/library_down
curl -i http://127.0.0.1:8099/library
```

## Mission 4 — Simulated switch-port outage (7 min)
Observe what an interface-down metric looks like; **these labelled switch values are synthetic, not real SNMP readings**.

```bash
touch flags/switch_link_down
curl -s http://127.0.0.1:8099/metrics | grep campus_simulated_switch
```

**Expected:** Simulated SW-LIB-01 link status changes in Grafana after collection; restore it:

```bash
rm -f flags/switch_link_down
curl -s http://127.0.0.1:8099/metrics | grep campus_simulated_switch
```

## Mission 5 — Trace the monitoring data path (7 min)
Check that the exporter data is reachable and inspect what each part of the stack contributes.

```bash
docker compose ps
docker compose logs --tail=20 campus-app
docker compose logs --tail=20 prometheus
curl -s http://127.0.0.1:8099/metrics | head -n 20
```

Open **Prometheus → Status → Targets** at http://localhost:9099/targets and verify healthy scrape targets. In Grafana, compare HTTP availability, latency, application process metrics, and the clearly labelled simulated switch panels.

## Mission 6 — Local network troubleshooting (5 min)
Use a sequence of checks and explain why a responsive IP stack or DNS answer does **not** prove the library application is healthy.

```bash
ping -c 3 127.0.0.1
nslookup example.com
curl -i http://127.0.0.1:8099/library
```

**Windows PowerShell:** use `ping 127.0.0.1`, `nslookup example.com` and `curl.exe -i http://127.0.0.1:8099/library`. Use `ifconfig` (macOS), `ip addr` (Linux/WSL), or `ipconfig` (Windows) for interface inspection.

## Mission 7 — Incident evidence and handover (5 min)
Capture: baseline, catalogue **200 with high latency**, library **503 while other endpoints stay 200**, simulated switch event, and recovered graphs. Record timestamps, observations, evidence and next steps in Teams.

```bash
./reset-faults.sh
curl -i http://127.0.0.1:8099/health
curl -i http://127.0.0.1:8099/library
```

## Mission 8 — Stop and reset (2 min)
Stop the teaching containers; preserve monitoring history unless you deliberately want to delete it.

```bash
./reset-faults.sh
./stop.sh
```

**Optional destructive reset (deletes Grafana/Prometheus volumes and history):**

```bash
docker compose down -v
```

## If something fails
Check the actual Docker services and logs before modifying any configuration.

```bash
docker compose ps
docker compose logs --tail=60 campus-app
docker compose logs --tail=60 prometheus
docker compose logs --tail=60 grafana
```

**Safety and accuracy:** All published ports are loopback-only. App and HTTP-probe metrics are real lab measurements; switch values are synthetic. On Docker Desktop for macOS/Windows, Node Exporter measures the Docker Linux environment, not native macOS/Windows hardware. Use an authorised SNMPv3 device and SNMP Exporter for genuine router/switch telemetry.
