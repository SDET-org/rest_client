# REST client

A small, reusable **async REST client** for Python API-test automation, built on
[`httpx`](https://www.python-httpx.org/). Extracted from the DM.API Account test
framework into a standalone package so it can be shared across projects as a
single dependency instead of being copy-pasted.

## What's inside

The package exposes three pieces (`import restclient`):

| Object | Purpose |
|---|---|
| `RestClient` | Async wrapper over `httpx.AsyncClient` with `post/get/put/delete`. Centralizes structured logging (`structlog`), curl generation (`curlify2`), Allure attachments, optional swagger-coverage recording, and `raise_for_status()`. |
| `Configuration` | Simple config holder: `host`, `headers`, `disable_log`, `verify`. |
| `allure_attach` | Decorator that attaches request body, curl command, and response body to the Allure report. |

Typed API clients subclass `RestClient` and expose one method per endpoint; the
client stays transport-only and knows nothing about a specific API.

## Requirements

- Python `>=3.11,<4.0`
- Runtime deps (installed automatically): `httpx`, `curlify2`, `structlog`,
  `allure-pytest`, `swagger-coverage`.

## Use as a dependency

Add it to another project via Poetry as a git dependency:

```bash
poetry add "git+https://github.com/SDET-org/rest_client.git#main"
```

Then:

```python
from restclient.client import RestClient
from restclient.configuration import Configuration

client = RestClient(Configuration(host="https://api.example.com"))
response = await client.get("/v1/health")
```

## Local development

```bash
poetry install   # creates the in-project .venv and installs deps
```
