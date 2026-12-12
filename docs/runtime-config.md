# runtime.yaml contract (AT ⇄ Pi image)

The controller projects `runtime.yaml` into the worker storage tree at
`agents/<worker>/runtime/runtime.yaml` (and re-projects it on reconcile). The
Pi harness consumes only these keys; everything else in the document belongs to
other runtimes or to the controller.

| Key | Consumer | Effect | Timing |
|---|---|---|---|
| `desired.model.model` | `scripts/pi-worker-entrypoint.sh` | model id written into `.pi/models.json` and `TEAMHARNESS_PI_MODEL` | container start |
| `desired.model.gatewayUrl` | same | provider `baseUrl` in `.pi/models.json` (with `/v1` appended when absent) | container start |
| `desired.model.wire` | same | `models.json` `api` family: `openai-completions` (default) or `openai-responses` | container start |
| `packagePolicy.allowedSources` | `scripts/pi_matrix_bridge.py` | allowlist for package install/enable sources | next request |

The model id stays a Worker field (`PUT /api/v1/workers/{name}`) in
AgentTeams; `model.gatewayUrl` is writable through the controller runtime
config surface (`model.baseUrl`, applies on worker restart) because it is a
real image-consumed lever.

## Environment knobs

The bridge reads these process environment variables (AgentTeams projects them
from the Worker spec env; defaults in parentheses):

| Variable | Default | Meaning |
|---|---|---|
| `AGENTTEAMS_PI_MAX_ROOM_PROCESSES` | 16 | soft cap on the per-room Pi RPC pool (LRU reaps idle processes) |
| `AGENTTEAMS_PI_IDLE_REAP_MINUTES` | 30 | idle minutes before a room process is reaped |
| `AGENTTEAMS_PI_TURN_TIMEOUT_SECONDS` | 1800 | per-turn settle timeout (minimum 60) |
| `AGENTTEAMS_PI_MIRROR_INTERVAL_SECONDS` | 60 | workspace mirror interval (minimum 5) |
| `AGENTTEAMS_PI_PACKAGE_OP_TIMEOUT_SECONDS` | 120 | package install/update/remove command timeout |
| `AGENTTEAMS_MATRIX_ATTACHMENT_MAX_BYTES` | 25 MiB | inbound attachment materialisation cap |
| `AGENTTEAMS_MATRIX_EVENT_MAX_ATTEMPTS` | 3 | Matrix event retry attempts |
| `AGENTTEAMS_MATRIX_RETRY_BASE_SECONDS` | 2 | retry backoff base |

## Package channel

The controller drives `GET /v1/packages` and
`POST /v1/packages/{install,remove,update,enable,disable}` through the bridge.
`settings.json` `packages` is the declaration store; enable/disable only edits
that array and never deletes package files.
