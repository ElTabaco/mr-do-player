# mr-do-player

Plays audi stream to fifo file. Can used direkt with [Snapcast](https://github.com/badaix/snapcast).

## TODO:

* replace upnp player with minimal upnp player in c++ 
* Dependency to soundcard shall removed and something like tcp stream shall be used
* Direkt tcp stream from [Snapcast](https://github.com/badaix/snapcast) shall be used

## Run:

See docker compose file

## Kubernetes: snapserver settings

| Setting | Value | Why |
|---|---|---|
| `[server] mdns_enabled` | `false` | No avahi-daemon in the container or on the node. Without this snapserver logs `[Error] (Avahi) Failed to create client: Daemon not running`. Spotify Connect discovery is done by Soloist (mr-do-soloist) and is not affected. |
| startup/liveness probe | `tcpSocket` port `1780` (HTTP) | A bare TCP connect/close on the control port `1705` makes snapserver log `[Error] (ControlSessionTCP) Error while reading from control socket: End of file` every probe. |
| readiness probe | `tcpSocket` port `1780` | unchanged |
| `[http] doc_root` | `/usr/share/snapserver/snapweb` | snapweb UI in the image |
| Spotify stream `mrSpot` | `pipe:///tmp/music/spotifyfifo?name=mrSpot&sampleformat=44100:16:2&mode=read&idle_threshold=2000` | Written by the `mr-do-soloist` sidecar (PulseAudio pipe sink, s16le 44.1 kHz stereo). `idle_threshold=2000`: after 2 s without data (PulseAudio writes nothing when nothing plays) or 2 s of digital silence the stream is idle and `mrMusic` falls back to `upnp`. |
| Meta stream `mrMusic` | `meta:///mrSpot/upnp` | Plays Spotify when active, otherwise UPnP. |
| UPnP stream `upnp` | `pipe:///tmp/music/upnpfifo?name=upnp&sampleformat=44100:16:2` | Written by gmediarender through the ALSA `rate` + `file` plugins (`mr-do-asound-cfgmap`, 44100 Hz S16_LE). Files at other rates are resampled by GStreamer `audioresample quality=10` inside mr-do-upnp-c (`SAMPLE_RATE=44100`, `RESAMPLE_QUALITY=10`); measured 79 dB SNR at 15 kHz for 48 kHz files, ALSA's linear converter gave 13 dB. |
| `sampleformat` | `44100:16:2` | Spotify and most music files are 44.1 kHz: PulseAudio (Spotify) and ALSA (UPnP, 44.1 kHz files) pass them through bit-exact. Files with other rates (e.g. 48/96 kHz) are resampled by GStreamer `audioresample` (windowed sinc) in mr-do-upnp-c. Clients resample (soxr) only if their DAC does not support 44.1 kHz. With 48000 every Spotify track and every CD-quality file was resampled. `SAMPLE_RATE` of mr-do-soloist and `rate` in `asound.conf` must match. |
| `codec` | `flac` | lossless transport |
| `buffer` | `1500` ms | end-to-end latency; default 1000. More headroom against Wi-Fi dropouts on the clients (Pi Zero/armv6l). |

## Kubernetes: pod layout (`kubernetes/deployment.yml`)

| Container | Kind | Image | Purpose |
|---|---|---|---|
| `init-fifo` | init container | `busybox:1.36` | creates `/tmp/music/upnpfifo` and `/tmp/music/spotifyfifo` (mode 0666) |
| `mr-do-soloist-fetch` | native sidecar (`initContainers`, `restartPolicy: Always`) | `riemerk/mr-do-soloist:<pa>-<tree>-fetch` | downloads the Soloist binary into `/data/bin` (NFS) before `mr-do-soloist` starts, then checks for a newer build once a day |
| `mr-do-soloist` | native sidecar (`initContainers`, `restartPolicy: Always`) | `riemerk/mr-do-soloist:<pa>-<tree>` | Spotify Connect device `mrSpot` → PulseAudio pipe sink → `spotifyfifo`. Starts before the main containers (startup probe), see [mr-do-soloist](../mr-do-soloist/README.md) |
| `mr-do-upnp` | container | `riemerk/mr-do-upnp-c:2acefbd` | gmediarender UPnP renderer `mrCast` → GStreamer resampler (44.1 kHz) → ALSA file plugin → `upnpfifo` |
| `mr-do-snapserver` | container | `riemerk/mr-do-snapserver:<snapserver>-<snapcast commit>` | reads both FIFOs, serves snapclients and snapweb |

| mr-do-soloist setting | Value |
|---|---|
| Secret | `mr-do-soloist`, key `SOLOIST_API_KEY` (namespace `mr-do-player`, created manually, never in git; how to: [mr-do-soloist README](../mr-do-soloist/README.md#soloist-api-key)) |
| `SOLOIST_DEVICE_NAME` | `mrSpot` |
| `SOLOIST_CACHE_SIZE_MB` / `SOLOIST_INITIAL_VOLUME` / `SAMPLE_RATE` | `300` / `100` / `44100` (= snapserver `sampleformat`; Spotify's native rate, no resampling) |
| `/data` | PVC `mr-do-player-pvc-data`, subPath `soloist` (NFS `<nfs-server>:<nfs-path>/soloist`, see [Volumes](#kubernetes-volumes)): Soloist binary + stored login; shared with `mr-do-soloist-fetch` |
| `/cache` | emptyDir, `sizeLimit: 512Mi` |
| `/run/soloist` | emptyDir `medium: Memory`, `sizeLimit: 16Mi` |
| Probes | startup: `healthcheck.sh` retried every 0.5 s inside the probe for up to 8 s (`periodSeconds: 10`, `timeoutSeconds: 9`, `failureThreshold: 36` = 6 min). Waiting inside the probe avoids an `Unhealthy` Warning event while PulseAudio and Soloist start; the short period keeps pod start fast (the first probe waits one period). Liveness: `healthcheck.sh` every 30 s |
| Resources | requests `50m` / `96Mi`, limits `1000m` / `512Mi` |
| Security | uid/gid `1000`, read-only root, `drop: ALL`, no privilege escalation |
| Network | `hostNetwork: true` (mDNS 5353/UDP + Soloist's ZeroConf HTTP port); no Service port |

| mr-do-soloist-fetch setting | Value |
|---|---|
| `SOLOIST_UPDATE_INTERVAL` | `86400` (check the CDN once a day; download only when newer) |
| `/data` | same PVC/subPath as `mr-do-soloist` |
| `/tmp` | emptyDir `medium: Memory`, `sizeLimit: 1Mi` (ready file) |
| Probes | startup: `test -f /tmp/soloist-fetch.ready` retried every 0.5 s inside the probe for up to 8 s (`periodSeconds: 10`, `timeoutSeconds: 9`, `failureThreshold: 36` = 6 min; the first download is ~13 MB). Waiting inside the probe avoids an `Unhealthy` Warning event while a new Soloist build downloads |
| Resources | requests `5m` / `16Mi`, limits `500m` / `64Mi` |
| Security | uid/gid `1000`, read-only root, `drop: ALL`, no privilege escalation |
| Outbound | HTTPS `soloist-builds.spotifycdn.com` |

| Other containers | `init-fifo` | `mr-do-upnp` | `mr-do-snapserver` |
|---|---|---|---|
| Environment | – | `TZ=Europe/Berlin`, `UPNP_NAME=mrCast`, `SAMPLE_RATE=44100`, `RESAMPLE_QUALITY=10` | `TZ=Europe/Berlin`, `HOME=/home/snapserver` |
| Startup probe | – | `tcpSocket` `49494`, every 3 s, 10 failures | `tcpSocket` `1780`, every 5 s, 30 failures |
| Liveness / readiness probe | – | `tcpSocket` `49494`, every 30 s / 10 s | `tcpSocket` `1780`, every 30 s / 10 s |
| Requests | `10m` / `16Mi` | `50m` / `64Mi` | `100m` / `128Mi` |
| Limits | `100m` / `32Mi` | `1000m` / `512Mi` | `1000m` / `512Mi` |
| User | uid `0`, `drop: ALL` | uid/gid `1000`, read-only root, `drop: ALL` | uid/gid `1000`, read-only root, `drop: ALL` |

`TZ=Europe/Berlin` is also set for `mr-do-soloist` and `mr-do-soloist-fetch`.

| Pod setting | Value |
|---|---|
| Namespace / replicas / strategy | `mr-do-player` / `1` / `Recreate`; PodDisruptionBudget `minAvailable: 1` |
| `nodeSelector` | `cputype: amd64` |
| Network | `hostNetwork: true`, `dnsPolicy: ClusterFirstWithHostNet` |
| Pod user | `runAsUser` / `runAsGroup` / `fsGroup` `1000`, seccomp `RuntimeDefault` |
| `terminationGracePeriodSeconds` | `60` |

## Kubernetes: ports

Service `mr-do-player-service`, type `LoadBalancer`, `externalTrafficPolicy: Local`. The address is
`loadBalancerIP` in `kubernetes/service.yml`: set it to a free address of your load balancer pool.

| Port | Container | Purpose |
|---|---|---|
| `49494/tcp` | `mr-do-upnp` | UPnP/DLNA renderer (HTTP control) |
| `1900/udp` | `mr-do-upnp` | SSDP discovery (multicast `239.255.255.250` works only through the host network) |
| `1780/tcp` | `mr-do-snapserver` | HTTP + snapweb UI |
| `1704/tcp` | `mr-do-snapserver` | Snapcast stream |
| `1705/tcp` | `mr-do-snapserver` | Snapcast control (JSON-RPC) |
| `5353/udp` + a TCP port chosen at start | `mr-do-soloist` | mDNS and ZeroConf HTTP; host network only, not in the Service |

## Kubernetes: volumes

`<nfs-server>` and `<nfs-path>` are `nfs.server` and `nfs.path` in `kubernetes/pv.yml`: set them to your NFS
export, e.g. `nfs.example.com` and `/srv/nfs/media`. The directories `soloist` and `snapserver` below it must
exist and be writable by uid `1000`.

| Volume | Source | Mounted at |
|---|---|---|
| `player-data` | PVC `mr-do-player-pvc-data` → PV `mr-do-player-pv-data` (NFS, `1Gi`, `ReadWriteMany`, `Retain`, mount options `hard,nfsvers=4.1,timeo=600,retrans=3`) | subPath `soloist` → `/data` (`mr-do-soloist`, `mr-do-soloist-fetch`); subPath `snapserver` → `/home/snapserver/.config/snapserver` (`mr-do-snapserver`) |
| `shared-data` | emptyDir | `/tmp/music` (all except `mr-do-soloist-fetch`) |
| `tmp` | emptyDir | `/tmp` (`mr-do-upnp`, `mr-do-snapserver`) |
| `soloist-cache` | emptyDir `512Mi` | `/cache` (`mr-do-soloist`) |
| `soloist-run` | emptyDir, memory, `16Mi` | `/run/soloist` (`mr-do-soloist`) |
| `soloist-fetch-tmp` | emptyDir, memory, `1Mi` | `/tmp` (`mr-do-soloist-fetch`) |
| `asound-config` | ConfigMap `mr-do-asound-cfgmap` | `/etc/asound.conf` (`mr-do-upnp`, read-only) |
| `snapserver-config` | ConfigMap `mr-do-snapserver-cfgmap` | `/etc/snapserver.conf` (`mr-do-snapserver`, read-only) |

## Kubernetes: deploy

`kubernetes/app.yaml` is the Argo CD Application (`main`, path `mr-do-player/kubernetes`, automated sync with
prune and self-heal): a merge to `main` is deployed. By hand: `kubernetes/apply.sh`; remove everything:
`kubernetes/delete.sh` (asks for `yes`; the NFS data stays). Both need `kubectl` with access to the cluster.

## Docker compose

docker compose (`docker/docker-compose.yml`): set `SOLOIST_API_KEY` in `docker/.env`; the Soloist
data is kept in `docker/config/soloist/`. Services `mr-do-soloist-fetch` (image `riemerk/mr-do-soloist:latest-fetch`,
healthy after the first check) → `mr-do-soloist` → `mr-do-snapserver`.

All paths are relative to `docker/`. The config files `asound.conf` and `snapserver.conf` are mounted from
`mr-do-player/etc/`. If you have an edited copy in `docker/etc/`, move your edits to `mr-do-player/etc/`: the copy
is no longer used.

Before the first start, create the Soloist data directory for uid `1000` (otherwise Docker creates it as root and
`mr-do-soloist-fetch` cannot write to it), then start. Run both in `mr-do-player/`:

```bash
mkdir -p docker/config/soloist && sudo chown 1000:1000 docker/config/soloist
docker compose -f docker/docker-compose.yml up -d
```

The `mr-do-*` images are in the Docker Hub namespace named in `docker-compose.yml`.

| Service | Image | Environment | Volumes | User |
|---|---|---|---|---|
| `init-fifo` | `busybox:1.36` | – | `./tmp/music` → `/tmp/music` | image default (root) |
| `mr-do-upnp` | `mr-do-upnp-c:latest` | `TZ=Europe/Berlin`, `UPNP_NAME=mrUPnP`, `SAMPLE_RATE=44100`, `RESAMPLE_QUALITY=10` | `../etc/asound.conf` → `/etc/asound.conf`, `./tmp/music/` → `/tmp/music` | image default (`1000:1000`) |
| `mr-do-soloist-fetch` | `mr-do-soloist:latest-fetch` | `TZ=Europe/Berlin`, `SOLOIST_UPDATE_INTERVAL=86400` | `./config/soloist/` → `/data`, tmpfs `/tmp` | `1000:1000` |
| `mr-do-soloist` | `mr-do-soloist:latest` | `TZ=Europe/Berlin`, `SOLOIST_DEVICE_NAME=mrSpot`, `SAMPLE_RATE=44100`, `SOLOIST_API_KEY` (from `docker/.env`, required) | `./config/soloist/` → `/data`, `./tmp/music/` → `/tmp/music`, tmpfs `/run/soloist`, `/cache` | `1000:1000` |
| `mr-do-snapserver` | `mr-do-snapserver:latest` | `TZ=Europe/Berlin` | `../etc/snapserver.conf` → `/etc/snapserver.conf`, `./config/snapserver/` → `/root/.config/snapserver/`, `./tmp/music/` → `/tmp/music` | image default (root) |

`./config/soloist/` must be writable by uid `1000`. `mr-do-upnp`, `mr-do-soloist` and `mr-do-snapserver` use
`network_mode: host`, so the ports are the same as in Kubernetes.

Expected log line at startup: `[Error] (AsioStream) Error reading message in stream 'upnp': End of file`,
logged once. The UPnP FIFO (`/tmp/music/upnpfifo`) has no writer until gmediarender starts playing,
so snapserver reads EOF once and then waits for data. This is upstream snapserver behaviour, not a fault.
   
### Credits:

[Snapcast](https://github.com/badaix/snapcast) from badaix
