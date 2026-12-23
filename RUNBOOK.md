# vps-monitoring runbook

Operating notes for the monitoring stack. The [incident assistant](https://github.com/PhilippKlinger/vps-incident-assistant) reads the Troubleshooting section below and links its cases in incident issues.

## Outside check

Kuma runs on the server it watches. If the whole server, Caddy or Kuma itself is down, no alert leaves it. `.github/workflows/outside-check.yml` covers that gap: a GitHub runner opens the public status page. If it gets no valid answer, five new runners try again five minutes later. Only if none of them succeeds, the workflow opens an issue with the label `outage`, assigned to the owner. The next successful check closes it.

**Why six runners:** some GitHub runners never get a connection to the server (14 of 52 measured in December 2026), so a single failure says nothing.

**Limits:**

- GitHub starts scheduled runs late and skips many. An hourly schedule on the same account ran four to five times a day, with gaps of up to eleven hours. An outage can go unnoticed for that long.
- A short outage between two runs is not seen at all.
- GitHub turns schedules off after 60 days without activity in the repository.
- If GitHub Actions is down, there is no check.

**Test the alert:** Actions → Outside check → Run workflow with an address that returns 404, for example `https://status.philipp-klinger.com/does-not-exist`. After about six minutes the issue is open. Run it again with the default address: the issue is closed.

## Troubleshooting

Commands run in `/srv/monitoring`. Problems of the proxy itself are in the runbook of [vps-edge](https://github.com/PhilippKlinger/vps-edge/blob/main/RUNBOOK.md#troubleshooting).

### Status page down

**Symptom:** the status page returns 404 or 502, the monitored sites work.

**Check:** `docker compose ps` shows whether `uptime-kuma` is healthy; `docker network inspect monitoring --format '{{range .Containers}}{{.Name}} {{end}}'` must list Caddy and Kuma. A 404 on a path that should be public points to the allowlist in `sites/status.caddy` of vps-edge.

**Fix:** Kuma not healthy → `docker compose logs --tail 50 uptime-kuma`, then `docker compose up -d`. Network missing → start or update vps-edge first, then `docker compose up -d` here.

**Way back:** revert the image update or the allowlist change through a pull request.

### All monitors red

**Symptom:** all monitors report down at the same moment, but the sites open from outside.

**Check:** Kuma reaches nothing outside: `docker compose exec uptime-kuma getent hosts github.com` fails, or the network `outbound` is missing in `docker compose ps --format '{{.Networks}}'`. On the host, `resolvectl status` shows whether DNS works.

**Fix:** `docker compose up -d --force-recreate` attaches the networks again; a DNS problem of the host is fixed on the host. No change in this repository causes this case, so there is nothing to roll back.

**Way back:** none needed.
