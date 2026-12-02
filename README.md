# Nimbus4Students — Architecture

Interactive architecture of **Nimbus4Students**, a secure, high-availability Nextcloud cloud platform for students. Graduation project, Communication Systems Engineering (iCHEP), Faculty of Engineering, Ain Shams University, 2026–2027. Supervisor: Prof. Hussein Abd El Atty Elsayed.

## View it

Open `index.html` in a browser. It's a single self-contained page with no build step.

To publish it, enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root). It will then be at `https://ramisalahhh.github.io/gparchitcture-/`.

## What's inside

- **Topology map:** People → Cloudflare edge (Pages, DNS/WAF/TLS, Tunnel, Access) → three Ubuntu 24.04 nodes on a private VPN mesh → AWS S3.
- **Six animated scenarios**, each step mapped to its UAT IDs:
  - Log in (UAT-01, 02, 03)
  - Upload + replicate (UAT-04, 07, 08)
  - Backup 3-2-1 (UAT-10 to 13)
  - Failover (UAT-14 to 17)
  - Monitoring (UAT-19 to 21, 25)
  - Landing page
- **"Node A down" toggle**, which shows traffic moving to Node B.
- **Component inspector:** click any box to see what it does, where it runs, its milestone and the UAT IDs it proves.
- **Open decisions and component inventory.**
- **Mermaid export:** the same topology is in [`architecture.mmd`](architecture.mmd) for the report or Draw.io (Arrange → Insert → Advanced → Mermaid).

## Components

| Node | Runs | Role |
|---|---|---|
| Cloudflare | Pages, DNS, WAF, TLS, Tunnel, Access | Front door. No node exposes an inbound port |
| Node A — primary | cloudflared, Nextcloud, MariaDB primary, Redis, node-exporter | Serves all traffic. Source of truth |
| Node B — standby | Same stack, MariaDB replica | Takes over on failover |
| Node C — backup + ops | Backup repo, rclone, Prometheus, Grafana, health checker | Backups, monitoring and failover control, so they survive a Node A failure |
| AWS S3 | Versioned bucket, least-privilege IAM | Encrypted offsite copy (3-2-1) |

## Status of the design

Items marked **proposed** in the page are not final yet:
- Tailscale as the single VPN
- Health-checker failover through the Cloudflare API
- MariaDB primary → replica replication
- Monitoring on Node C
- Nextcloud moved to `cloud.nimbus4students.online`

Where the nodes physically run is still open.
