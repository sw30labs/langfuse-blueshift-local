<p align="right"><img src="docs/aineko.svg" alt="" width="56" /></p>

# langfuse-blueshift-local

Self-hosted [Langfuse](https://langfuse.com/self-hosting) on the **Mac mini**, for observability of the **Blueshift** SOC simulator (LangGraph + deepagents). The original setup lived on the Mac Studio and was never pushed; this repo now holds the full, reproducible setup.

## What runs

Langfuse's official Docker Compose stack (Langfuse **v4**), with images pinned:

| Service | Image | Host port |
|---|---|---|
| langfuse-web | `langfuse/langfuse:4.108.0` | **3100** → 3000, all interfaces (LAN) |
| langfuse-worker | `langfuse/langfuse-worker:4.108.0` | none |
| postgres | `postgres:17.12` | none |
| clickhouse | `clickhouse/clickhouse-server:26.3.87.14` | none |
| redis | `redis:7.4.12` | none |
| minio | `cgr.dev/chainguard/minio` (pinned by digest) | none |

The optional `langfuse-ai-gateway` service from upstream is left out; it is only needed for Langfuse's in-app AI features. Every service uses `restart: unless-stopped`.

Differences from upstream are commented at the top of `docker-compose.yml`. One to know: in 4.108.0 the web and worker listen on the container's own address rather than localhost, so their health checks use `$HOSTNAME`.

## Where things are

- Compose project: `~/REPOS/langfuse-blueshift-local` (→ `/Volumes/DATA/REPOS/langfuse-blueshift-local`)
- Persistent data: **`/Volumes/DATA/containers/langfuse/`** (`postgres/`, `clickhouse/data`, `clickhouse/logs`, `redis/`, `minio/`)
- Secrets: `.env` in the repo folder (mode 600, git-ignored). It holds `NEXTAUTH_SECRET`, `SALT`, `ENCRYPTION_KEY`, the Postgres/ClickHouse/Redis/MinIO passwords, the `blueshift` project API key pair (`LANGFUSE_INIT_PROJECT_PUBLIC_KEY` / `LANGFUSE_INIT_PROJECT_SECRET_KEY`) and the admin login (`LANGFUSE_INIT_USER_EMAIL` / `LANGFUSE_INIT_USER_PASSWORD`).
- Docker runs under Colima, whose storage is on `/Volumes/DATA/colima` (`COLIMA_HOME`). Colima's config `/Volumes/DATA/colima/default/colima.yaml` mounts `/Volumes/DATA` writable into the VM, which the bind mounts need. The LaunchAgent `com.sw30labs.colima` starts Colima at login.

## URLs

- On the Mac mini: http://localhost:3100 or http://192.168.86.234:3100
- From the MacBook (same LAN): http://192.168.86.234:3100
- Health: http://192.168.86.234:3100/api/public/health

`NEXTAUTH_URL` is set to the LAN address so login works from both machines.

## Commands

Run from the repo folder. If `docker compose` is missing, install it with `brew install docker-compose` and link it into `~/.docker/cli-plugins`.

```bash
docker compose up -d          # start
docker compose ps             # status (web and worker should be healthy)
docker compose stop           # stop, keep containers
docker compose down           # stop and remove containers (data stays on DATA)
docker compose logs -f langfuse-web langfuse-worker
```

Upgrade: change the pinned tags in `docker-compose.yml`, then

```bash
docker compose pull
docker compose up -d
```

Back up (stop writers first for a consistent copy; Postgres gets a logical dump):

```bash
mkdir -p /Volumes/DATA/backups/langfuse
docker compose exec -T postgres pg_dump -U postgres postgres | gzip > /Volumes/DATA/backups/langfuse/postgres-$(date +%Y%m%d).sql.gz
docker compose stop
tar -czf /Volumes/DATA/backups/langfuse/data-$(date +%Y%m%d).tgz -C /Volumes/DATA/containers langfuse
cp .env /Volumes/DATA/backups/langfuse/env-$(date +%Y%m%d)   # ENCRYPTION_KEY is needed to read stored secrets
docker compose start
```

Keep the `.env` backup private. Without `ENCRYPTION_KEY` and `SALT`, encrypted data and API key hashes can't be recovered.

## Connecting Blueshift

Blueshift (`/Volumes/DATA/REPOS/blueshift`) has **no Langfuse hooks yet**: nothing in the repo mentions Langfuse, and `.env.example` only has the `BLUESHIFT_*` model settings. The graph lives in `app/core/engine.py`:

- `Engine.__init__` builds one `ChatOpenAI` (`self.llm`).
- `_run_agent` builds each role agent with `create_deep_agent(...)` and calls `agent.ainvoke(..., config={"recursion_limit": 30})`.
- `_invoke_case` calls `self.graph.ainvoke(..., config=cfg)`, where `cfg` comes from `_graph_config()` (`thread_id` + `recursion_limit: 80`).

To wire it up later (not done here):

1. Add the SDK to Blueshift's environment: `uv pip install langfuse` (or add `langfuse` to `requirements.txt`).
2. Set these env vars for the Blueshift process (e.g. in its `.env`):

   ```bash
   LANGFUSE_PUBLIC_KEY=<LANGFUSE_INIT_PROJECT_PUBLIC_KEY from this repo's .env>
   LANGFUSE_SECRET_KEY=<LANGFUSE_INIT_PROJECT_SECRET_KEY from this repo's .env>
   LANGFUSE_BASE_URL=http://192.168.86.234:3100   # LANGFUSE_HOST is the older name, still read by the SDK
   ```

3. Pass Langfuse's LangChain callback in the run config. LangGraph and deepagents propagate callbacks from `config` to the LLM and tool calls underneath:

   ```python
   from langfuse.langchain import CallbackHandler

   handler = CallbackHandler()
   cfg = {**self._graph_config(case, token), "callbacks": [handler]}
   result = await self.graph.ainvoke({"case_id": case["id"], "stage": "intake"}, config=cfg)
   # and on resume:
   result = await self.graph.ainvoke(Command(resume=decision), config=cfg)
   ```

   Add `"callbacks": [handler]` to the `config` of `agent.ainvoke(...)` in `_run_agent` as well if agents are ever invoked outside the graph.
4. At shutdown, `from langfuse import get_client; get_client().flush()`.

This server runs Langfuse v4 in events-only mode: the SDK sends traces over OpenTelemetry, and the old `GET /api/public/traces/{id}` endpoint returns 404. Read traces back with `GET /api/public/v2/observations` (same basic-auth key pair), or in the UI under project **blueshift**.

## Test trace

A throwaway venv (git-ignored) was used to verify ingestion:

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python langfuse
```
