# QueueKit

A Go job queue with PostgreSQL and Redis backends, retry policies, a CLI and an HTML dashboard. Follow a job from the [enqueue handler](internal/httpapi/handlers.go) to the [worker](internal/worker/worker.go) to see where an attempt succeeds, fails or runs out of retries.

## See a retry without a database

With Go 1.24 or newer, run these from the repository root.

```sh
go test ./internal/worker -run 'TestWorker_(SuccessfulJob|FailedJobNacked|NoHandlerNacks)$' -v
go test ./internal/queue ./internal/worker ./internal/httpapi
```

The [worker tests](internal/worker/worker_test.go) use a test backend. Compare a successful handler with a handler that returns an error and a job whose type has no handler. Then read [the backoff policies](internal/worker/backoff.go) to see how the next delay is chosen.

## Inspect a queued job locally

Use a development machine with Docker Compose. The sample configuration publishes local service ports and contains example credentials. Keep this stack isolated from untrusted networks.

1. Start the databases. On a fresh development database, apply the [jobs migration](internal/backend/postgres/migrations/000001_create_jobs_table.up.sql) before starting the server.

```sh
docker compose up -d --wait postgres redis
docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U queuekit -d queuekit < internal/backend/postgres/migrations/000001_create_jobs_table.up.sql
docker compose up -d --build queuekitd
```

2. Submit a sample task. The local example key below matches [docker-compose.yml](docker-compose.yml).

```sh
curl -fsS http://localhost:8080/v1/jobs \
  -H 'Authorization: Bearer changeme' \
  -H 'Content-Type: application/json' \
  -d '{"type":"greet","queue":"default","payload":{"name":"Ada"}}'
```

3. Look for a job ID and a `pending` status in the response. Open the [local dashboard](http://localhost:8080/dashboard) or query the same queue from a second terminal.

```sh
go run ./cmd/queuekit --server http://localhost:8080 --api-key changeme inspect jobs --queue default
```

**What actually runs?** The [server entry point](cmd/queuekitd/main.go) creates an empty worker registry and passes no queues to its pool. The sample above demonstrates enqueueing and inspection. To process jobs, register a handler for the submitted type and configure a worker for the named queue. [The worker pool](internal/worker/pool.go) and [handler registry](internal/worker/handler.go) show both pieces.

## HTTP reference

Send the same authorization header as in the example. Replace `{id}` with the returned job ID and `{name}` with the queue name.

| Request | Result |
| --- | --- |
| `POST /v1/jobs` | Create a job. Optional fields include `priority`, `max_attempts` and `scheduled_at`. |
| `GET /v1/jobs/{id}` | Read the current job. |
| `GET /v1/queues` and `GET /v1/queues/{name}/jobs` | List queues and inspect a queue’s jobs. |
| `POST /v1/jobs/{id}/cancel` | Cancel a pending job. |
| `POST /v1/jobs/{id}/retry` | Delete the previous record and enqueue a new job. Use the ID from the new response. |
| `DELETE /v1/jobs/{id}` | Delete the record. |

## Find your way through the code

| Question | Where to look |
| --- | --- |
| Which fields can I send? | [HTTP requests](internal/httpapi/handlers.go) and [job defaults](internal/queue/job.go) |
| What happens after a failure? | [Worker tests](internal/worker/worker_test.go) and [job transitions](internal/queue/job_test.go) |
| Where does the queue persist jobs? | [PostgreSQL](internal/backend/postgres/) or [Redis](internal/backend/redis/) |
| How do I change the backend or listen address? | [Environment settings](internal/config/config.go) |
| Can I import the worker package? | Go restricts the packages under `internal/`. External applications can use the [HTTP endpoints](internal/httpapi/server.go) or [CLI](internal/cli/). |

Use `make build` to compile both binaries, `make test` for the full race-enabled suite and `docker compose stop` to stop the local stack.

## License

QueueKit’s original code is available under the [MIT License](LICENSE). Dependencies retain their own licenses.
