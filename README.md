# Learning App

A minimal ASP.NET Core Web API on .NET 10: the first step of a full-stack learning project that stopped at the backend
skeleton.

![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4)

## What is here

- `GET /health` returns a status and a UTC timestamp
  ([`HealthController.cs`](server/Controllers/HealthController.cs))
- `GET /weatherforecast`, the sample endpoint from the .NET template
- Swagger UI and a CORS policy for a local frontend, both enabled only in Development
  ([`Program.cs`](server/Program.cs))

## Run it locally

You need the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0). No database or configuration is required.

```bash
dotnet run --project server
```

- Health check: <http://localhost:5081/health>
- Swagger UI: <http://localhost:5081/swagger>

## Status

A small learning project that is not being presented as a finished app. A React frontend, PostgreSQL storage and
authentication were planned but are not in this repository, and there are no tests.
