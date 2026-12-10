---
title: Install with Docker (Hub and Remote Probe)
sidebar_label: Install with Docker (Distributed)
description: Deploy Trisul Hub and Web Trisul in one Docker container and a Trisul Probe in another on a separate server, join them in a distributed domain, and see traffic in Web Trisul.
---

# Install with Docker (Hub and Remote Probe)

End-to-end guide: pull the images, start the containers, get the licences, join a probe
that runs on a **different server** to the hub, pick the Trisul [product mode](/docs/guide/starthere/what_is_trisul/productmodes), and see
traffic in the Web Trisul UI.

```mermaid
flowchart LR
  E["NetFlow exporters / packets"] --> P
  subgraph PS["Probe server (192.168.10.x)"]
    P["container: trisul-probe<br/>probe + BadFellas + Geo<br/>bridge network, NAT'd out<br/>2055/udp published (NetFlow)"]
  end
  subgraph HS["Hub server (192.168.10.209)"]
    H["container: trisul-hub (host network)<br/>trisul-hub + Web Trisul<br/>binds the host IP directly<br/>Web Trisul UI http://hub:3000"]
  end
  P -- "TCP 12000-12007" --> H
  B["You (browser)"] -- "TCP 3000" --> H
```

| Image | Runs on |
|---|---|
| `trisulnsm/trisul-hub-web:latest` (Trisul Hub + Web Trisul) | hub server |
| `trisulnsm/trisul-probe-geo:latest` (Trisul Probe + BadFellas + Geo) | probe server(s) |

Both images are public on Docker Hub. You can start each container in **either of two ways**. Pick one per
server; the result is the same container with the same volumes:

| | Method A: `docker compose` | Method B: `docker run` |
|---|---|---|
| Needs | Docker + the Compose plugin | Docker only |
| Files on the server | one `docker-compose.yml`, extracted from the image with a single command | none |
| Good for | a file you can read, edit and keep (for example to add `network_mode: host` on the probe) | copy-paste setup with nothing to manage |

The compose files are baked into the images, so neither method needs the repository on the server.

## How the network works (read once)

- **Hub container uses host networking** (`--network host`). It has no IP of its own. It shares the host's
network, so the hub binds `192.168.10.209:12000-12007` directly on the host. When a probe
connects to `192.168.10.209:12001`, it reaches the hub process itself. No `-p` port mapping
is involved.
- **Probe container uses the default bridge network.** It connects *outbound* to the hub.
Docker NATs the connection through the probe server's own IP, so the probe needs no
inbound mapping to reach the hub.
- The two servers do not share volumes or a Docker network. The only link is TCP from the probe
server to `<hub-ip>:12000-12007`.
- The domain certificate (`domain0.cert`) embeds the hub IP. **If the hub IP changes you must
redo [Step 5](#step-5) and [Step 7](#step-7).**

## Where each command runs

Every command block is labelled with one of these:

| Label | Meaning |
|---|---|
| **[HUB HOST]** | shell on the hub server (outside the container) |
| **[HUB CONTAINER]** | inside `trisul-hub` (`docker exec -it trisul-hub bash`) |
| **[PROBE HOST]** | shell on the probe server (outside the container) |
| **[PROBE CONTAINER]** | inside `trisul-probe` (`docker exec -it trisul-probe bash`) |
| **[BROWSER]** | Web Trisul UI |

Most steps use `docker exec ... <cmd>` from the host, so you rarely need an interactive shell.

## Values to substitute

| Placeholder | Example | Meaning |
|---|---|---|
| `<hub-ip>` | `192.168.10.209` | IPv4 of the hub server that probes connect to |
| `<probe-ip>` | `192.168.10.220` | IPv4 of the probe server (reachable by SSH from the hub server) |
| `<ssh-user>` | `ops` | user on the probe server that can run `docker` |
| `<probe-name>` | `probeEAST` | new probe id. It must match `probe[A-Za-z0-9]+` and cannot be `probe0` |

---

## Step 0 - Prerequisites {#step-0}

**[HUB HOST] and [PROBE HOST]**

```bash
docker --version
```

Both servers need Docker Engine. **Method A** also needs the Compose plugin; **Method B** does not:

```bash
docker compose version     # only for Method A
```

**[HUB HOST] only.** The helper scripts run on the hub server and need these tools:

```bash
python3 --version          # used by hub_distribute.sh to edit XML
ip -4 -o addr show         # hub_distribute.sh checks that <hub-ip> is a real address on this host
ssh -V
```

**Network requirements**

| From | To | Port | Why |
|---|---|---|---|
| probe server | hub server | TCP **12000-12007** | domain, context and geo endpoints |
| hub server | probe server | TCP **22** | `add_probe.sh` uses SSH (one-time and for maintenance) |
| your browser | hub server | TCP **3000** | Web Trisul (HTTP; port 443 if `WEBTRISUL_SSL=1`) |

<!-- TODO(verify): is the Web Trisul WebSocket port 3003 also needed on the hub firewall (open SME question 01-Q15)? -->
| NetFlow exporters | probe server | UDP **2055** | NetFlow input (NetFlow mode) |

Open the hub ports on the **[HUB HOST]** firewall:

```bash
# firewalld (RHEL / Oracle / Rocky / Alma)
sudo firewall-cmd --permanent --add-port=12000-12007/tcp
sudo firewall-cmd --permanent --add-port=3000/tcp
sudo firewall-cmd --reload

# ufw (Ubuntu / Debian)
sudo ufw allow 12000:12007/tcp
sudo ufw allow 3000/tcp
```

Because the hub runs on the host network, **nothing else on the hub server may already use
ports 3000 or 12000-12007**:

```bash
ss -ltn | grep -E ':(3000|1200[0-7])\b' || echo "ports are free"
```

---

## Step 1 - Start the hub container {#step-1}

Run this on the hub server, using **one** of the two methods. Both run `trisulnsm/trisul-hub-web:latest` with
host networking (`--network host`), so the hub listens on the host's own IP. The named volumes keep the
licence, domain config and data across restarts. The hub image also contains the two helper scripts and the
compose file (the scripts are copied out in Step 5).

### Method A - `docker compose` (compose file extracted from the image)

**[HUB HOST]**

```bash
mkdir -p ~/trisul-hub && cd ~/trisul-hub

docker pull trisulnsm/trisul-hub-web:latest

# extract docker-compose.yml from the image (works before any container exists)
docker run --rm --entrypoint cat trisulnsm/trisul-hub-web:latest \
  /opt/trisul-hub-tools/docker-compose.yml > docker-compose.yml

docker compose up -d
docker compose ps
docker logs -f trisul-hub          # Ctrl+C to leave; wait for "hub node is up - Web Trisul on port 3000"
```

Run every later `docker compose` command from `~/trisul-hub`, where the file is.

### Method B - `docker run` (no file needed)

**[HUB HOST]**

```bash
docker pull trisulnsm/trisul-hub-web:latest

docker run -d \
  --name trisul-hub \
  --init \
  --restart unless-stopped \
  --network host \
  -e WEBTRISUL_SSL=0 \
  -v trisul-hub-lib:/usr/local/var/lib/trisul-hub \
  -v trisul-hub_hub-config:/usr/local/var/lib/trisul-config \
  -v trisul-hub_hub-etc:/usr/local/etc/trisul-hub \
  -v trisul-hub_hub-share:/usr/local/share/trisul-hub \
  -v trisul-hub_hub-log:/usr/local/var/log/trisul-hub \
  trisulnsm/trisul-hub-web:latest

docker ps --filter name=trisul-hub
docker logs -f trisul-hub          # Ctrl+C to leave; wait for "hub node is up - Web Trisul on port 3000"
```

### Switching between the methods

Both methods use the same container name (`trisul-hub`) and the same volume names, so the licence and domain
survive a switch. To switch, remove the existing container first. **Do not** add `-v` to `docker rm`:

```bash
docker rm -f trisul-hub            # works for a container started either way; volumes are kept
```

If you start Method A over volumes that Method B created, `docker compose` may print
`volume ... already exists but was not created by Docker Compose`. That warning is harmless.

### After the hub is up

The hub now runs standalone with the bundled trial licence, using local IPC sockets.
<!-- TODO(verify): length of the bundled trial licence. The README said 3-day; other pages say 7-day (open SME question 07b-Q2). -->
Web Trisul is already reachable at `http://<hub-ip>:3000`, **but do not set up anything in the UI yet**.

For HTTPS on port 443 later, set `WEBTRISUL_SSL` to `1` (edit `docker-compose.yml` for Method A, or use
`-e WEBTRISUL_SSL=1` for Method B) and recreate the container.

## Step 2 - Start the probe container {#step-2}

Run this on the probe server, using **one** of the two methods. Both run `trisulnsm/trisul-probe-geo:latest`.
`2055/udp` is published for NetFlow. `NET_RAW` and `NET_ADMIN` are there for packet capture.

### Method A - `docker compose` (compose file extracted from the image)

**[PROBE HOST]**

```bash
mkdir -p ~/trisul-probe && cd ~/trisul-probe

docker pull trisulnsm/trisul-probe-geo:latest

# extract docker-compose.yml from the image (works before any container exists)
docker run --rm --entrypoint cat trisulnsm/trisul-probe-geo:latest \
  /opt/trisul-probe-tools/docker-compose.yml > docker-compose.yml

docker compose up -d
docker compose ps
docker logs --tail 30 trisul-probe
```

Run every later `docker compose` command from `~/trisul-probe`, where the file is.

### Method B - `docker run` (no file needed)

**[PROBE HOST]**

```bash
docker pull trisulnsm/trisul-probe-geo:latest

docker run -d \
  --name trisul-probe \
  --hostname trisul-probe \
  --init \
  --restart unless-stopped \
  --cap-add NET_RAW \
  --cap-add NET_ADMIN \
  -p 2055:2055/udp \
  -e WAIT_FOR_HUB=30 \
  -e PROBE_ID=probe0 \
  -v trisul-probe_probe-lib:/usr/local/var/lib/trisul-probe \
  -v trisul-probe_probe-etc:/usr/local/etc/trisul-probe \
  -v trisul-probe_probe-share:/usr/local/share/trisul-probe \
  -v trisul-probe_probe-geo-etc:/usr/local/etc/trisul-geo \
  -v trisul-probe_probe-log:/usr/local/var/log/trisul-probe \
  trisulnsm/trisul-probe-geo:latest

docker ps --filter name=trisul-probe
docker logs --tail 30 trisul-probe
```

The same switching rule applies here: `docker rm -f trisul-probe` removes a container started either way and keeps the volumes.

> **Air-gapped servers.** On a machine that can reach Docker Hub, run
> `docker pull trisulnsm/trisul-hub-web:latest && docker save -o trisul-hub-web.tar trisulnsm/trisul-hub-web:latest`.
> Copy that tar to the hub server and run `docker load -i trisul-hub-web.tar`, then use either method above
> (the compose file is extracted from the loaded image the same way).
> Do the same with `trisulnsm/trisul-probe-geo:latest` on the probe server.

The log will warn `hub0 not seen after 30s, continuing anyway`. This is expected, because the probe
is not yet joined to a hub. It also may report that the `probe0` context failed to start.

Leave the container running. You need it up for the next step and for `add_probe.sh` later.

---

## Step 3 - Collect the machine IDs and get licences {#step-3}

Each Trisul node is licensed against the machine ID of the server it runs on. You need **one ID
from the hub server and one from each probe server**. The ID comes from the host hardware, so
read it from the container on the server that will actually run it.

**[HUB HOST]**

```bash
docker exec trisul-hub trisulctl_hub machineid
```

**[PROBE HOST]**

```bash
docker exec trisul-probe trisulctl_probe machineid
```

The last line of each output is the machine ID, a UUID such as `4C4C4544-0042-4A10-8057-B5C04F423734`.
The output looks like this:

```
   * found  trisul-hub    /usr/local/etc/trisul-hub/domain0/domain.xml
   ...
4C4C4544-0042-4A10-8057-B5C04F423734        <-- the machine ID
```

:::warning Pause: do not continue until you have the licence files

1. Send **both machine IDs** (hub and probe), labelled "hub" and "probe", to the **Trisul team** ([trisul.org](https://www.trisul.org)).
   <!-- TODO(verify): exact email address or channel for sending machine IDs (open SME question 01-Q20). -->
2. Say that you need a licence that **supports TCP sockets for distributed domains**. The default "FREE N-Day" licence does not. `hub_distribute.sh` and `add_probe.sh` stop with an error if they find a `DAYTRIAL` licence. Ask for a **TIME TRIAL** or a commercial licence.
3. Wait for the licence file for the hub and the licence file for the probe.
4. Only then continue to [Step 4](#step-4). Installing the licences, distributing the hub and adding the probe all depend on them.

Each licence is tied to its machine ID. Do not swap the files, and do not move the container to a different server afterwards.

If you add more probe servers later, send each new probe server's machine ID and get its licence the same way.

:::

For background on how Trisul licensing works, see [Licensing](/docs/guide/starthere/setuptrisul/license/intro).

---

## Step 4 - Install the licences {#step-4}

Both nodes read the licence from `LicenseKey.txt`. The Trisul team may send the file under another
name, so rename it to `LicenseKey.txt`. The existing licence is kept in the container's `etc` volume.
The new file replaces it and survives restarts and upgrades.

### 4a. Hub

**[HUB HOST]**, with the file received for the hub at `./LicenseKey.txt`:

```bash
# 1. stage and validate it
docker cp ./LicenseKey.txt trisul-hub:/tmp/LicenseKey.txt
docker exec trisul-hub trisulctl_hub checklicense /tmp/LicenseKey.txt

# 2. back up the old one and install the new one
docker exec trisul-hub bash -c '
  cp -p /usr/local/etc/trisul-hub/LicenseKey.txt /usr/local/etc/trisul-hub/LicenseKey.txt.bak &&
  cp /tmp/LicenseKey.txt /usr/local/etc/trisul-hub/LicenseKey.txt &&
  chown trisul:trisul /usr/local/etc/trisul-hub/LicenseKey.txt &&
  chmod 644 /usr/local/etc/trisul-hub/LicenseKey.txt &&
  rm /tmp/LicenseKey.txt'

# 3. restart so the hub picks it up
docker restart trisul-hub
docker logs --tail 20 trisul-hub

# 4. confirm
docker exec trisul-hub head -8 /usr/local/etc/trisul-hub/LicenseKey.txt
```

`checklicense` should accept the file for this machine. If it rejects it, **stop** and re-check that
the machine ID you sent is the one from this server.

### 4b. Probe

**[PROBE HOST]**, with the file received for the probe at `./LicenseKey.txt`:

```bash
docker cp ./LicenseKey.txt trisul-probe:/tmp/LicenseKey.txt
docker exec trisul-probe trisulctl_probe checklicense /tmp/LicenseKey.txt

docker exec trisul-probe bash -c '
  cp -p /usr/local/etc/trisul-probe/LicenseKey.txt /usr/local/etc/trisul-probe/LicenseKey.txt.bak &&
  cp /tmp/LicenseKey.txt /usr/local/etc/trisul-probe/LicenseKey.txt &&
  chown trisul:trisul /usr/local/etc/trisul-probe/LicenseKey.txt &&
  chmod 644 /usr/local/etc/trisul-probe/LicenseKey.txt &&
  rm /tmp/LicenseKey.txt'

docker restart trisul-probe
docker exec trisul-probe head -8 /usr/local/etc/trisul-probe/LicenseKey.txt
```

---

## Step 5 - Make the hub distributed {#step-5}

This turns the hub's local IPC domain into a TCP domain on `<hub-ip>`. It runs **on the hub server,
outside the container**, and drives the container with `docker exec`.

The two helper scripts come out of the running hub image. They are not downloaded separately. The
probe server gets no scripts. This works the same whichever method started the hub; the copy also
includes `docker-compose.yml`, which you can ignore here.

**[HUB HOST]** - copy the scripts out of the hub container:

```bash
mkdir -p ~/trisul-distributed
docker cp trisul-hub:/opt/trisul-hub-tools/. ~/trisul-distributed/
chmod +x ~/trisul-distributed/*.sh
ls -l ~/trisul-distributed        # hub_distribute.sh and add_probe.sh
cd ~/trisul-distributed

./hub_distribute.sh <hub-ip> "My Trisul domain"
# example:
./hub_distribute.sh 192.168.10.209 "Datacenter A traffic analytics"
# optional third argument: first TCP port (default 12000)
# if docker needs sudo:   DOCKER="sudo docker" ./hub_distribute.sh 192.168.10.209 "..."
```

What it does:

1. Checks `<hub-ip>` is an address on this host and that the licence is not a `DAYTRIAL`.
2. Stops the hub contexts and domain.
3. Creates a new `domain0` with frontend `tcp://<hub-ip>:12000` and backend `tcp://<hub-ip>:12001`.
4. Points `hub0/context0` at `tcp://<hub-ip>:12002`, and sets the geo port to `12007`.
5. Disables the default `probe0` on the hub, because the real probe will be added in Step 7.
6. Restarts the domain and context.

It ends with `HUB DISTRIBUTION COMPLETED`.

Verify:

**[HUB HOST]**

```bash
# the domain certificate now advertises the hub IP
docker exec trisul-hub grep -E 'domain-(frontend|backend)' /usr/local/share/trisul-hub/domain0.cert

# the hub is really listening on the host
ss -ltnp | grep -E ':(1200[0-7])\b'

# hub processes are up
docker exec trisul-hub pgrep -a trisul_cp_hub
docker exec trisul-hub trisulctl_hub "list nodes"
```

You should see `tcp://<hub-ip>:12000` and `tcp://<hub-ip>:12001`.

## Step 6 - Check the probe can reach the hub (before connecting) {#step-6}

**[PROBE HOST]**

```bash
# plain TCP test from inside the probe container
docker exec trisul-probe bash -c 'for p in 12000 12001; do
  timeout 3 bash -c "</dev/tcp/<hub-ip>/$p" && echo "port $p open" || echo "port $p CLOSED"; done'
```

Both ports must say `open`. If they do not, fix the firewall or routing now (see [Troubleshooting](#troubleshooting)).
<!-- TODO(verify): should this test also cover 12002-12007 (context and geo endpoints)? -->

Set up key-based SSH from the hub server to the probe server. `add_probe.sh` uses SSH in
batch mode and will not prompt for a password.

**[HUB HOST]**

```bash
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519      # skip if you already have a key
ssh-copy-id <ssh-user>@<probe-ip>

# must print the probe container as running, with no password prompt
ssh -o BatchMode=yes <ssh-user>@<probe-ip> 'docker inspect -f "{{.State.Running}}" trisul-probe'
```

If `<ssh-user>` needs `sudo docker`, give that user passwordless sudo for docker and use
`PROBE_DOCKER="sudo docker"` below. Adding the user to the `docker` group is simpler.

## Step 7 - Add the probe to the hub {#step-7}

This runs **on the hub server**. It SSHes to the probe server and drives the probe container with
`docker exec`, so you do not run anything by hand inside the probe container.

**[HUB HOST]**

```bash
cd ~/trisul-distributed
./add_probe.sh <probe-name> <probe-ip> <ssh-user>
# example:
./add_probe.sh probeEAST 192.168.10.220 ops
```

Optional environment variables:

| Variable | Default | Use |
|---|---|---|
| `SSH_PORT` | `22` | non-standard SSH port |
| `PROBE_CONTAINER` | `trisul-probe` | probe container name |
| `HUB_CONTAINER` | `trisul-hub` | hub container name |
| `PROBE_DOCKER` | `docker` | e.g. `"sudo docker"` on the probe server |
| `HUB_DOCKER` | `docker` | e.g. `"sudo docker"` on the hub server |
| `FORCE` | `0` | `FORCE=1` reinstalls a probe id that already exists |

Example with options: `SSH_PORT=2222 PROBE_DOCKER="sudo docker" ./add_probe.sh probeEAST 192.168.10.220 ops`.

What it does:

1. **Pre-flight.** It checks SSH access, that both containers are running, that the hub has a domain
   certificate, and that the probe has a licence that supports TCP. A `DAYTRIAL` licence aborts here.
2. **Domain certificate.** It copies `domain0.cert` from the hub to the probe and installs it with
   `trisulctl_probe install domain`.
3. **Probe identity.** It removes the default `probe0` and creates `<probe-name>` with
   `trisulctl_probe create probe`.
4. **Probe install.** It installs the probe and geo certificates and creates `context default` for the probe.
5. **Probe restart.** It restarts the probe domain.
6. **Hub install.** It copies the probe and geo certificates back to the hub and installs them with
   `trisulctl_hub install probe`.
7. **Layer.** It attaches the probe to the hub with `set config default@hub0 addlayer=<probe-name>`.
8. **Restarts.** It restarts the hub domain, then the probe domain, and prints the hub nodes.

It ends with `<probe-name> added successfully`.

### Make the probe container remember its id

After `add_probe.sh`, the stock `probe0` no longer exists. Tell the probe container which id to run,
so its entrypoint starts the right context on every restart. Use the same method you used in Step 2.

**Method A - `docker compose`.** The compose file reads `PROBE_ID` from a `.env` file next to it.

**[PROBE HOST]**

```bash
cd ~/trisul-probe
echo "PROBE_ID=probeEAST" > .env          # use your <probe-name>
docker compose up -d                       # recreates the container with the new id; volumes are kept
docker logs --tail 30 trisul-probe        # expect "starting probe context default@probeEAST"
```

**Method B - `docker run`.** Remove the container and start it again with `-e PROBE_ID=<probe-name>`.

**[PROBE HOST]**

```bash
docker rm -f trisul-probe

docker run -d \
  --name trisul-probe \
  --hostname trisul-probe \
  --init \
  --restart unless-stopped \
  --cap-add NET_RAW \
  --cap-add NET_ADMIN \
  -p 2055:2055/udp \
  -e WAIT_FOR_HUB=30 \
  -e PROBE_ID=probeEAST \
  -v trisul-probe_probe-lib:/usr/local/var/lib/trisul-probe \
  -v trisul-probe_probe-etc:/usr/local/etc/trisul-probe \
  -v trisul-probe_probe-share:/usr/local/share/trisul-probe \
  -v trisul-probe_probe-geo-etc:/usr/local/etc/trisul-geo \
  -v trisul-probe_probe-log:/usr/local/var/log/trisul-probe \
  trisulnsm/trisul-probe-geo:latest

docker logs --tail 30 trisul-probe        # expect "starting probe context default@probeEAST"
```

Use your `<probe-name>` in `PROBE_ID`, whichever method you use. The same volume names keep the licence and certificates.

## Step 8 - Verify the distributed domain {#step-8}

**[HUB HOST]**

```bash
docker exec trisul-hub trisulctl_hub "list nodes"        # hub0, geo0, probe node(s), config0, router0 ...
docker exec trisul-hub trisulctl_hub hello               # every node answers
docker exec trisul-hub trisulctl_hub "info context"      # default@hub0 running
```

**[PROBE HOST]**

```bash
docker exec trisul-probe trisulctl_probe "list nodes"                    # now shows hub0
docker exec trisul-probe trisulctl_probe "info context default@probeEAST"
docker exec trisul-probe trisulctl_probe "list probes"
```

Only continue when `hub0` appears in the probe's node list and the probe context is running.

---

## Step 9 - Log in to Web Trisul {#step-9}

**[BROWSER]**

1. Open `http://<hub-ip>:3000`. The container runs plain HTTP by default. For HTTPS on port 443, set `WEBTRISUL_SSL` to `1` (in `docker-compose.yml` for Method A, or `-e WEBTRISUL_SSL=1` for Method B) and recreate the container. The named volumes keep the licence and domain.
2. Log in as the built-in super admin, usually `admin` / `admin`.
   <!-- TODO(verify): default super admin credentials in the Docker image. -->
3. You are forced to set a new password on first login. Set it, and set up 2FA if prompted.

## Step 10 - Choose the Trisul product mode {#step-10}

On the first login of the super admin, with the `default` context not yet initialised, Web Trisul shows
the wizard **"How do you plan to use Trisul?"**. It first shows
"Please wait initializing databases for context default ...". This takes a short while, so let it finish.

**[BROWSER]** - pick one mode, then click **Next**:

| Mode | Description shown in the wizard |
|---|---|
| **NetFlow Analyzer** (default) | Enterprise wide to port level visibility |
| **IPDR Compliance** | Full NAT and flow logging regulatory compliance |
| **Security Monitoring** | Packet capture based deep traffic and security analytics |
| **ISP Analytics Suite** | Traffic, peering, route analytics, DDoS detection |

NetFlow Analyzer is the normal choice for flow data from routers. Security Monitoring works from
packet capture on a NIC.

Then on **"Select interfaces"**:

1. The wizard lists the interfaces **seen by the probe node**, queried over the domain from the probe
   container. Tick the interface that will receive the traffic.
2. Click **Configure**. Web Trisul enables the counters and policies for that mode and restarts the nodes.

The other buttons: **"No Thanks! I will configure manually"** is for advanced users, and **"I will do
this later on next login"** shows the wizard again at the next login.

> **Which interface will you see?** The probe container is on the Docker bridge network, so the wizard
> lists the container's own `eth0`. That is correct for **NetFlow-style modes**: point your exporters
> at the probe server's `<probe-ip>:2055/udp`, which is published by `-p 2055:2055/udp` (Method B) or the
> `ports:` entry in the compose file (Method A).
> For **Security Monitoring (packet capture)** you need the probe server's real NICs, so run the probe on the
> host network. Host networking ignores published ports, so drop the `2055` publish:
> - **Method A:** in `~/trisul-probe/docker-compose.yml`, add `network_mode: host` under `probe:` and delete
>   the `ports:` block, then run `docker compose up -d`.
> - **Method B:** `docker rm -f trisul-probe`, then run the same `docker run` with `--network host` and without
>   `-p 2055:2055/udp`. Keep the same `-v` volumes and `-e PROBE_ID=<probe-name>`.
>
> The wizard then lists the host's NICs, such as `ens192` or `eth1`.

## Step 11 - See the traffic data in the UI {#step-11}

**[BROWSER]**

1. Make sure data is arriving. Do one of the following:
   - **NetFlow mode:** configure the router or switch to export NetFlow v5/v9 or IPFIX to
    `<probe-ip>` UDP `2055`. For a quick lab test, run `softflowd` or `nfdump`/`nfcapd` tools on any
    host that carries traffic.
   - **Packet mode:** make sure the selected NIC sees traffic (for example, a SPAN/mirror port).
2. Open the dashboards from the Web Trisul menu.
   <!-- TODO(verify): exact menu path to the real-time traffic dashboard (open SME question 01-Q25). -->
   Traffic charts and top talkers should start filling within a minute or two. Historical
    data fills in as the rollups complete.
3. In the admin or configuration area, check that the context and the probe node (`<probe-name>`) show as
   running. If the node shows as stopped, restart it from there, or restart the probe container.

**[PROBE HOST]** - confirm the probe is really receiving traffic:

```bash
docker exec trisul-probe trisulctl_probe "info context default@probeEAST"
docker exec trisul-probe trisulctl_probe "log default@probeEAST level=info tail"
docker exec trisul-probe bash -c 'ss -lunp | grep 2055 || true'      # NetFlow listener (NetFlow mode)
```

If you have no live traffic yet, you can test with a pcap file.
**[PROBE HOST]**

```bash
docker cp sample.pcap trisul-probe:/tmp/sample.pcap
docker exec trisul-probe trisulctl_probe "importpcap /tmp/sample.pcap"
```

Then check the dashboards in the UI for the time range covered by the pcap.

---

## Day-2 operations

**[HUB HOST]**

These work for both methods:

```bash
docker logs -f trisul-hub                             # container + Web Trisul log
docker exec trisul-hub trisulctl_hub "list nodes"
docker restart trisul-hub                             # services stop and start cleanly
```

**[PROBE HOST]**

```bash
docker logs -f trisul-probe
docker exec trisul-probe trisulctl_probe "list nodes"
docker restart trisul-probe
```

**Stop or remove a container** (named volumes are always kept):

| | Method A (`docker compose`, run from `~/trisul-hub` or `~/trisul-probe`) | Method B (`docker run`) |
|---|---|---|
| stop | `docker compose stop` | `docker stop trisul-hub` / `docker stop trisul-probe` |
| remove | `docker compose down` | `docker rm trisul-hub` / `docker rm trisul-probe` |

**Where the data lives.** These are the named volumes both methods use. Removing a container keeps them. Deleting a volume (`docker volume rm`, or `docker compose down -v`) removes the licence and certificates too, so do not do that unless you want to start over.

| Server | Volumes |
|---|---|
| hub | `trisul-hub-lib` (data), `trisul-hub_hub-config`, `trisul-hub_hub-etc` (licence, domain config), `trisul-hub_hub-share` (certs), `trisul-hub_hub-log` |
| probe | `trisul-probe_probe-lib`, `trisul-probe_probe-etc` (licence), `trisul-probe_probe-share` (probe certs), `trisul-probe_probe-geo-etc` (geo certs), `trisul-probe_probe-log` |

The compose file and the `docker run` commands use these exact names (`<project>_<volume>`; `trisul-hub-lib`
is named explicitly), so the two methods share the same data.

**Upgrade.** Pull the new image, then recreate the container with the same volumes. The licence, certificates and data stay on the volumes.

- **Method A:** `docker pull trisulnsm/trisul-hub-web:latest && docker compose up -d` (probe: the same with `trisul-probe-geo`). Compose recreates the container when the image changed.
- **Method B:** `docker pull ...`, `docker rm -f <container>`, then the same `docker run` as before.

Copy the scripts out again with `docker cp` if the new hub image has newer versions.

**Add another probe.** Repeat Steps 2, 3 and 4b on the new probe server, using that server's machine ID and licence. Check it can reach the hub (Step 6). Then run `./add_probe.sh probeWEST <new-probe-ip> <ssh-user>` on the hub, and recreate the probe container with `PROBE_ID=probeWEST` (`.env` for Method A, `-e PROBE_ID=probeWEST` for Method B).

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `hub_distribute.sh`: `<ip> is not configured on this host` | `<hub-ip>` must be an address on a NIC of the hub server, not a public/NAT address. Check `ip -4 -o addr show`. |
| Script says `FREE N-Day trial licence does not support TCP sockets` | The licence is still the bundled one, or is a `DAYTRIAL` type. Complete Steps 3-4 and request a TIME TRIAL or commercial licence. |
| `add_probe.sh`: `cannot run docker on <probe> over SSH` | Key login is not set up, or the SSH user cannot run docker. Redo Step 6 (`ssh-copy-id`, `docker` group, or `PROBE_DOCKER="sudo docker"`). |
| `add_probe.sh`: `probe '<name>' already exists` | Re-run with `FORCE=1`. |
| Probe cannot connect to ports 12000/12001 | Hub firewall (Step 0), a firewall between the servers, or the wrong `<hub-ip>`. Test with the Step 6 command. |
| `ss -ltn` on the hub does not show 12000-12007 | The hub domain is not running or the hub container is not on host networking. Check `docker inspect -f '{{.HostConfig.NetworkMode}}' trisul-hub`, which must say `host`. Look at `docker logs trisul-hub`. |
| Probe log: `hub0 not seen after ...` after setup | The probe domain cannot reach the hub. Re-check Step 6 and the probe's `domain0.cert` (`docker exec trisul-probe grep tcp:// -R /usr/local/etc/trisul-probe/domain0`). |
| Probe log: `start context default@probe0` fails | `PROBE_ID` is still `probe0`. Set `PROBE_ID=<probe-name>` in `.env` and run `docker compose up -d` (Method A), or recreate the container with `-e PROBE_ID=<probe-name>` (Method B). See Step 7. |
| Hub IP changed | The IP is embedded in `domain0.cert`. Rerun `hub_distribute.sh <new-ip> ...` and `FORCE=1 ./add_probe.sh ...` for every probe. |
| Web Trisul wizard does not appear | The `default` context is already initialised, or you chose "do this later". Clear the browser's local storage for the site, or configure counters from **Admin**. |
| UI is empty, no traffic | Wrong interface chosen in the wizard, the exporter is not sending to `<probe-ip>:2055/udp`, the NIC is not visible to a bridge-networked container (use host networking for packet mode), or the time range is wrong. Check `trisulctl_probe "info context default@<probe-name>"`. |
| Licence rejected by `checklicense` | The machine ID sent to the Trisul team was from a different server, or from before a hardware or VM change. Re-run `machineid` on the correct server and request a new licence. |
