# OliveConnect – Nginx gateway

Nginx reverse proxy that serves as the single public entry point of **OliveConnect**, a distributed platform for an olive cooperative (Spring Boot API, Angular frontend, FastAPI AI disease-diagnosis service).

**Live:** https://oliveconnect-gateway.onrender.com

## Architecture

| Route | Target | Hosting |
|---|---|---|
| `/` | Angular frontend | Vercel |
| `/api/` | Spring Boot REST API (Cassandra / Astra DB, Redis) | Render |
| `/ws` | WebSocket notifications | Render |
| `/ia/` | FastAPI AI model (olive disease diagnosis) | Render |
| `/healthz` | Gateway health check | – |

The gateway itself runs as a Docker container (`nginx:alpine`) on Render; every push to `main` redeploys it.

## Security

- **HTTPS + HSTS**: HTTP is redirected to HTTPS, and browsers are told to stay on HTTPS.
- **Security headers**: `X-Frame-Options: SAMEORIGIN` (clickjacking) and `X-Content-Type-Options: nosniff`.
- **Hidden version**: `server_tokens off`.
- **Sensitive files blocked**: dotfiles and `*.env`, `*.log`, `*.bak`, `*.sql`, `*.ini` return `403`.
- **Rate limiting**: 5 requests/s per client IP (burst 10), counted on the real IP behind Render's load balancer; excess requests get `429`.

## Performance

- **Gzip** compression of text responses.
- **Reverse-proxy cache** for public GET API routes (never for requests carrying a JWT), with an `X-Cache-Status` header.
- **Browser cache** of static assets (`expires 30d`).

## Run locally

```bash
docker build -t oliveconnect-gateway .
docker run -p 8080:10000 oliveconnect-gateway
```

## Credits

Team project carried out at ISIMS (Sfax), 2026–2027. Original team repository: [eyadammak2002/nginx-gateway](https://github.com/eyadammak2002/nginx-gateway).
