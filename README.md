# URL Shortener

A small ASP.NET Core 10 API to create short links and store them in Postgres.
A `GET /{code}` request redirects to the original URL and increments a click counter, so persistence is easy to see.

- Swagger UI at `/swagger`
- PostgreSQL via EF Core (with a checked-in migration)
- One entity, four link endpoints, one redirect endpoint
- Two Dockerfiles: a naively written one and an optimized one

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/links` | Create a short link |
| `GET` | `/api/links` | List all short links |
| `GET` | `/api/links/{code}` | Get one short link |
| `DELETE` | `/api/links/{code}` | Delete a short link |
| `GET` | `/{code}` | Redirect to the original URL (HTTP 302) |
| `GET` | `/healthz` | App + database health |

Two links are seeded on first start: `/dotnet` and `/docker`.

## Project layout

```text
url-shortener/
├── Program.cs                     # app setup, Swagger, startup migration + seed
├── Endpoints/LinkEndpoints.cs     # all endpoints
├── Models/ShortLink.cs
├── Contracts/LinkContracts.cs     # request/response records
├── Data/
│   ├── ShortLinkDbContext.cs
│   ├── ShortLinkDbContextFactory.cs  # for `dotnet ef`
│   └── Migrations/
└── .env.example
```

## Requirements

Docker with Compose v2 (the `docker compose` command). To run the
API outside Docker you need the .NET 10 SDK and a PostgreSQL 17 instance.

## Run with Docker Compose

```sh
docker compose up --build -d
curl http://localhost:8080/healthz
```

Open [Swagger UI](http://localhost:8080/swagger) and use `POST /api/links`
with `{"url":"https://www.orf.at/"}`. Open the returned `shortUrl` to test
the redirect.

Compose starts PostgreSQL first and waits for its health check before
starting the API. The API applies its database migrations on startup.
The `postgres-data` volume preserves links across `docker compose down`
and subsequent starts. To set a local database password before the first
start, copy `.env.example` to `.env` and edit `POSTGRES_PASSWORD`.

## Compare the Dockerfiles

```sh
docker build -t url-shortener:local .
docker build -f Dockerfile.inefficient -t url-shortener:inefficient .
docker image ls url-shortener
```

| File | Final image | Restore cache |
|---|---|---|
| `Dockerfile.inefficient` | Single SDK stage retains source files, build tooling and restored dependencies. | Application source changes invalidate the restore layer. |
| `Dockerfile` | Multi-stage build copies published files into the ASP.NET runtime image and runs as the non-root `app` user. | The restore layer depends on `global.json` and the project file, so edits to C# code can reuse it. |

## GitHub Actions

The [Docker workflow](.github/workflows/docker.yml) builds both variants
and checks app and database health, link creation and the HTTP 302 redirect.
Successful runs on `main` publish the optimized image to
`ghcr.io/<owner>/<repo>` with the tags `latest` and the full commit SHA.
