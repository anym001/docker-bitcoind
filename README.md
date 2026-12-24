# Bitcoin Core Docker Images

[![Tests](https://img.shields.io/github/actions/workflow/status/anym001/docker-bitcoind/ci.yml?label=Tests)](https://github.com/anym001/docker-bitcoind/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/anym001/docker-bitcoind/blob/HEAD/LICENSE)
[![Release](https://img.shields.io/github/v/release/anym001/docker-bitcoind?label=Release)](https://github.com/anym001/docker-bitcoind/releases)
[![GHCR](https://img.shields.io/badge/GHCR-docker--bitcoind-2496ED?logo=docker&logoColor=white)](https://github.com/anym001/docker-bitcoind/pkgs/container/docker-bitcoind)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-docker--bitcoind-2496ED?logo=docker&logoColor=white)](https://hub.docker.com/r/anym001/docker-bitcoind)

**Run your own Bitcoin full node in a container, with an image for every Bitcoin Core release.**
The images contain the official Bitcoin Core binaries, checked against their checksums
and the builders' signatures before every build.

## Features

- **Up to date:** new Bitcoin Core releases are detected and built automatically,
  starting from v28.0
- **Verified:** SHA256 checksums, plus at least three valid builder signatures
- **Security updates:** the newest release of each major version is rebuilt when its
  base image or a Debian package gets a security fix
- **Small attack surface:** runs as a non-root user on `debian:stable-slim`
- **Fits your file permissions:** `PUID`, `PGID` and `UMASK` are configurable

## Requirements

- A machine that runs Docker
- Disk space for the blockchain, or a pruned node (`prune=` in `bitcoin.conf`)

## Quick start

Images are published to **GHCR** and **Docker Hub** — use whichever you prefer:

```
docker pull ghcr.io/anym001/docker-bitcoind:<version>
docker pull anym001/docker-bitcoind:<version>      # Docker Hub
```

Minimal example:

```
docker run -d \
  --name bitcoind \
  -v /your/data/dir:/home/bitcoin/.bitcoin \
  -p 8333:8333 \
  -p 8332:8332 \
  ghcr.io/anym001/docker-bitcoind:<version>
```

With permissions mapping and extra args:

```
docker run -d \
  --name bitcoind \
  -e PUID=1000 \
  -e PGID=1000 \
  -e UMASK=002 \
  -e BITCOIND_EXTRA_ARGS="-txindex=1 -listen=1" \
  -v /your/data/dir:/home/bitcoin/.bitcoin \
  -p 8333:8333 \
  -p 8332:8332 \
  ghcr.io/anym001/docker-bitcoind:<version>
```

Tags:

- `<version>` — e.g., 29.2, 30.0 (always built for each release)
- `<version>-stable` — e.g., 29-stable, 30-stable
- `latest` — points to the latest official release

## Configuration

If you want custom configuration, place a `bitcoin.conf` file inside your mounted directory:

```
/your/data/dir/bitcoin.conf
```

Inside the container this becomes:

```
/home/bitcoin/.bitcoin/bitcoin.conf
```

Example:

```
server=1
daemon=0

# RPC
listen=1
rpcallowip=0.0.0.0/0
rpcbind=0.0.0.0

# ZMQ
zmqpubrawblock=tcp://0.0.0.0:28332
zmqpubrawtx=tcp://0.0.0.0:28333
```

If no config exists, Bitcoin Core will run with defaults.

### Environment variables

| Variable            | Description                                                   |
| :------------------ | :------------------------------------------------------------ |
| `PUID`              | Container user UID (maps to host UID). Optional.              |
| `PGID`              | Container group GID (maps to host GID). Optional.             |
| `UMASK`             | Default file creation mask inside the container. Default: 002 |
| `DATA_PERM`         | Permission mode applied to the data directory. Default: 2770  |
| `BITCOIND_EXTRA_ARGS` | Additional arguments appended to the bitcoind command.      |

## Security

This image is designed with safety in mind:

- Runs as non-root user `bitcoin`
- Uses minimal base image (`debian:stable-slim`)
- Binaries are GPG-verified using the official Guix builder keys
- No unnecessary packages installed
- Ensures safe access to the mounted volume using `PUID`, `PGID`, and `UMASK`

## Automated builds

1. `release-check.yml` workflow:
   - Checks all official Bitcoin Core releases
   - Determines which releases are missing in this repository
   - Triggers `build-docker.yml` for missing releases
   - Passes `LATEST=true` for the newest release

2. `build-docker.yml` workflow:
   - Downloads official binaries and verifies SHA256 + PGP signatures
   - Extracts required binaries (`bitcoind`, `bitcoin-cli`)
   - Records the base image (`debian:stable-slim`) digest as image labels
   - Builds without cache (`apt-get upgrade` pulls in current Debian security fixes)
     and pushes Docker images to GHCR and Docker Hub
   - Creates a GitHub Release for each version (not for rebuilds)

3. `image-freshness.yml` workflow (shared logic in
   [anym001/ci-workflows](https://github.com/anym001/ci-workflows)):
   - For the newest release of each major, triggers a rebuild of the same
     version when the base image was refreshed upstream or Debian security
     updates are pending inside the image
   - A rebuild overwrites the version, `-stable` and `latest` tags

Both checks are dispatched by an external scheduler rather than by GitHub's cron,
which GitHub disables after 60 days of repository inactivity.

## Contributing

Bug reports and pull requests are welcome. Start with
[CONTRIBUTING.md](https://github.com/anym001/docker-bitcoind/blob/HEAD/CONTRIBUTING.md).
Please report security issues privately, as described in
[SECURITY.md](https://github.com/anym001/docker-bitcoind/blob/HEAD/SECURITY.md).

## License

[MIT](https://github.com/anym001/docker-bitcoind/blob/HEAD/LICENSE). You may use, change and share the
contents of this repository (Dockerfile, scripts and workflows).

The images package [Bitcoin Core](https://github.com/bitcoin/bitcoin) unmodified. It has
its own MIT license, and all upstream copyrights and trademarks remain with their
respective owners.

Copyright (C) 2025 anym001

---

Built with [Claude Code](https://claude.com/claude-code)
