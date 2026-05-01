# Browser-Based Cloud Dev Environment — Local POC

A self-contained proof-of-concept that replicates a **cloud developer workspace platform** (similar to [Coder](https://coder.com)) on a single machine using Docker. Every developer gets an isolated browser-based VS Code environment and can run any Docker services from inside it — with zero proxy configuration.

---

## The Idea

Modern engineering teams use cloud-hosted development environments where each developer gets a container with a full IDE accessible from the browser. Services the developer runs (Node.js apps, Postgres, Redis, nginx, etc.) are accessible via a URL pattern like:

```
https://3000.alice.company.com   →  Alice's service on port 3000
https://bob.company.com          →  Bob's VS Code IDE
```

This POC replicates that entire pattern locally on one machine — no cloud account, no DNS setup, no TLS certificates needed. Just Docker Desktop.

---

## Architecture

```
Your Browser
     │
     │  http://3000.alice.127.0.0.1.nip.io
     ▼
┌─────────────────────────────────────────────────┐
│                  Your Machine                   │
│                                                 │
│  ┌──────────────────────────────────────────┐  │
│  │            nginx-proxy (:80)             │  │
│  │                                          │  │
│  │  Reads subdomain from Host header:       │  │
│  │  ┌─────────────────────────────────┐     │  │
│  │  │ starts with digits (e.g. 3000)  │     │  │
│  │  │ → proxy to host machine :3000   │     │  │
│  │  ├─────────────────────────────────┤     │  │
│  │  │ starts with letters (e.g. alice)│     │  │
│  │  │ → proxy to workspace-alice:8080 │     │  │
│  │  └─────────────────────────────────┘     │  │
│  └──────────────────────────────────────────┘  │
│                                                 │
│  ┌─────────────────┐  ┌─────────────────────┐  │
│  │ workspace-alice │  │  workspace-bob      │  │
│  │ (code-server)   │  │  (code-server)      │  │
│  │                 │  │                     │  │
│  │  Docker CLI ──────────────────────────────────── Host Docker Daemon
│  │  /var/run/      │  │  /var/run/          │  │     (Docker Desktop)
│  │  docker.sock ◄──┘  │  docker.sock ◄──────┘  │
│  └─────────────────┘  └─────────────────────┘  │
│                                                 │
│  ┌─────────────────────────────────────────┐   │
│  │           Host Docker Daemon            │   │
│  │  ├── workspace-alice (code-server)      │   │
│  │  ├── workspace-bob   (code-server)      │   │
│  │  ├── alice-node-app  (port 3000 mapped) │   │
│  │  └── alice-postgres  (port 5432 mapped) │   │
│  └─────────────────────────────────────────┘   │
└─────────────────────────────────────────────────┘
```

### Key Patterns Used

#### 1. Docker-out-of-Docker (DooD)

Each workspace container has the **host's Docker socket** (`/var/run/docker.sock`) mounted inside it. When a developer runs `docker compose up` from the VS Code terminal, the Docker CLI inside the container talks to the **host Docker daemon** — not a nested daemon. The resulting containers are created as **siblings** on the host, not children nested inside the workspace.

```
workspace-alice container
    │
    │  docker compose up   (developer types this)
    │
    ▼
/var/run/docker.sock  ──────►  Host Docker Daemon
                                    │
                                    ▼
                            Creates: alice-node-app
                                     alice-postgres
                                     (as siblings)
```

This is different from Docker-in-Docker (DinD), which runs a full Docker daemon inside the container with `--privileged`. DooD is simpler, lighter, and avoids the security risks of privileged containers.

#### 2. Wildcard DNS via nip.io

[nip.io](https://nip.io) is a free public DNS service that resolves any subdomain containing an IP address back to that IP:

```
alice.127.0.0.1.nip.io        →  127.0.0.1
3000.alice.127.0.0.1.nip.io   →  127.0.0.1
anything.127.0.0.1.nip.io     →  127.0.0.1
```

This gives us wildcard DNS for local development with **zero configuration**. In a real cloud deployment this is replaced by a wildcard DNS record (`*.alice.company.com → server IP`) managed in Route53, Cloudflare, etc.

#### 3. Subdomain-Based Dynamic Routing

The nginx-proxy uses regex `server_name` blocks to route based on the subdomain pattern:

```nginx
# First subdomain = digits  →  port forward to host machine
server_name ~^(?<port>\d+)\..+$;
proxy_pass http://host.docker.internal:$port;

# First subdomain = letters  →  route to workspace container
server_name ~^(?<workspace>[a-z][^.]*)\..+$;
proxy_pass http://workspace-$workspace:8080;
```

Developers **never touch the proxy**. They just map a port in their `docker-compose.yml` and the URL works automatically.

---

## Project Structure

```
coder-poc/
├── docker-compose.yml        # Main stack: nginx-proxy + workspace containers
├── workspace.Dockerfile      # code-server image with Docker CLI pre-installed
└── nginx-proxy/
    └── nginx.conf            # Dynamic subdomain router
```

---

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (Mac / Windows / Linux)
- Port `80` free on your machine

---

## Setup

```bash
git clone <this-repo>
cd coder-poc

# Build workspace image and start everything
docker compose up --build -d

# Follow logs
docker compose logs -f
```

---

## Accessing the Environments

| URL                             | What opens                             |
| ------------------------------- | -------------------------------------- |
| `http://alice.127.0.0.1.nip.io` | Alice's VS Code (password: `alice123`) |
| `http://bob.127.0.0.1.nip.io`   | Bob's VS Code (password: `bob123`)     |

---

## Running Services (the whole point)

Open a terminal inside Alice's VS Code and run any Docker service — **no labels, no proxy config needed**:

```bash
# Run nginx
docker run -d -p 9000:80 nginx:alpine
# → accessible at http://9000.alice.127.0.0.1.nip.io

# Run a Node.js app
docker run -d -p 3000:3000 my-node-app
# → accessible at http://3000.alice.127.0.0.1.nip.io
```

Or use a completely standard `docker-compose.yml` — no annotations required:

```yaml
# alice's normal project docker-compose.yml
services:
    app:
        build: .
        ports:
            - "3000:3000" # just map the port — URL appears automatically

    postgres:
        image: postgres
        ports:
            - "5432:5432"

    redis:
        image: redis
        ports:
            - "6379:6379"
```

Then from Alice's VS Code terminal:

```bash
docker compose up -d
```

| Service  | URL                                  |
| -------- | ------------------------------------ |
| Node app | `http://3000.alice.127.0.0.1.nip.io` |
| Postgres | `http://5432.alice.127.0.0.1.nip.io` |
| Redis    | `http://6379.alice.127.0.0.1.nip.io` |

The routing works because:

1. Developer maps a port with `-p HOST_PORT:CONTAINER_PORT`
2. That port is now on the host machine (`host.docker.internal`)
3. nginx reads `3000` from the subdomain and proxies to `host.docker.internal:3000`

---

## Adding More Developers

Add a new service block to `docker-compose.yml` and a new volume:

```yaml
services:
    charlie:
        build:
            context: .
            dockerfile: workspace.Dockerfile
        container_name: workspace-charlie
        user: root
        environment:
            - PASSWORD=charlie123
            - DOCKER_HOST=unix:///var/run/docker.sock
            - HOME=/home/coder
        volumes:
            - /var/run/docker.sock:/var/run/docker.sock
            - charlie-home:/home/coder
        networks:
            - coder-net
        restart: unless-stopped

volumes:
    charlie-home:
```

Then:

```bash
docker compose up -d charlie
```

Charlie's IDE is immediately at `http://charlie.127.0.0.1.nip.io` — no proxy changes needed.

---

## How This Maps to a Real Cloud Setup

| Local POC                        | Real Cloud Deployment                                                |
| -------------------------------- | -------------------------------------------------------------------- |
| Docker Desktop on one machine    | Bare metal server or VM                                              |
| nip.io wildcard DNS              | Route53 / Cloudflare wildcard `*.dev.company.com`                    |
| HTTP on port 80                  | HTTPS with wildcard TLS cert (Let's Encrypt / ACM)                   |
| nginx-proxy with regex routing   | Same pattern, or a platform like Coder with built-in workspace proxy |
| `/var/run/docker.sock` mounted   | Same (DooD) or privileged DinD depending on security policy          |
| Workspace data in Docker volumes | Persistent volumes on network storage (EBS, NFS, etc.)               |
| Password auth on code-server     | SSO / OAuth via Coder or an identity provider                        |

The URL pattern, the DooD socket mount, and the subdomain proxy are identical concepts — only the infrastructure underneath changes.

---

## WebSocket Support

The nginx-proxy passes `Upgrade` and `Connection` headers only when the client initiates a WebSocket handshake. Regular HTTP requests get a clean `Connection: close`. This means:

- VS Code Live Share, terminal, and extension websockets work inside the IDE
- `wss://` connections from services work through the port-forwarding proxy
- Regular API calls are not misidentified as upgrade requests

---

## Limitations of This POC

- **Port conflicts**: If Alice and Bob both map port 3000, there is a conflict on the host. In a real setup each workspace has its own network namespace. For this POC, use different port ranges per developer.
- **No TLS**: All traffic is HTTP. For production, put a TLS-terminating load balancer in front.
- **No auth on the proxy**: Any request to any port subdomain is forwarded. In production, the workspace proxy validates session tokens before forwarding.
- **Single machine**: All workspaces share one Docker daemon and one machine's resources.
