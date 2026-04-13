# VPS Bundle

Questo bundle avvia i servizi necessari per:

- websocket realtime del progetto
- dirette RTMP/HLS con SRS
- reverse proxy HTTPS con Caddy
- database PostgreSQL persistente per utenti e ricerca

## Struttura

- `vps/docker-compose.yml`: stack completo VPS
- `vps/.env.example`: variabili da configurare
- `vps/provider-env.txt`: blocco pronto da incollare nel pannello env del provider
- `vps/deploy.sh`: avvio rapido del deploy
- `server/`: backend realtime
- `infra/`: Caddy, SRS e config live

## Requisiti VPS

- Ubuntu 22.04 o simile
- Docker e Docker Compose plugin installati
- porte aperte: `80`, `443`, `1935`
- dominio puntato alla VPS

## Deploy

1. Copia su VPS le cartelle `server`, `infra` e `vps`.
2. Vai nella cartella `vps`.
3. Crea `.env` partendo da `.env.example`.
4. Avvia:

```bash
chmod +x deploy.sh
./deploy.sh
```

## Deploy Da GitHub

Se la piattaforma clona direttamente il repository GitHub e lancia `docker compose`
senza usare `deploy.sh`, il file `.env.example` non viene caricato automaticamente.

In quel caso devi impostare nel pannello della piattaforma almeno queste variabili:

- `PUBLIC_DOMAIN`
- `ACME_EMAIL`
- `POSTGRES_DB`
- `POSTGRES_USER`
- `POSTGRES_PASSWORD`
- `STREAM_RTMP_PORT`
- `STREAM_APP`
- `STREAM_PUBLIC_RTMP_BASE_URL`
- `STREAM_PUBLIC_PLAYBACK_BASE_URL`

Puoi copiare direttamente il contenuto di `vps/provider-env.txt` e sostituire solo
dominio, email e password.

Non ci sono piu` fallback locali o valori di default per il deploy VPS:
se manca anche una sola env richiesta, `docker compose` fallisce subito in modo chiaro.

## Database

Il database e` PostgreSQL e usa il volume Docker `postgres_data`.

Il server salva gli utenti nella tabella `users` usando:

- `user_id`
- `username`
- `last_seen_epoch_ms`

Il server usa solo PostgreSQL tramite env `DB_URL`, `DB_USER` e `DB_PASSWORD`.
Il fallback locale su file `data/users.json` e` stato rimosso.

## Endpoint utili

- `GET /` health base
- `GET /stream-config?userId=...` configurazione stream
- `GET /users?query=nome&limit=50` ricerca utenti persistita su Postgres
- `WS /ws` realtime websocket

## Note live

- pubblicazione RTMP: `rtmp://PUBLIC_DOMAIN/live`
- playback HLS: `https://PUBLIC_DOMAIN/live/...m3u8`
- SRS espone RTMP sulla porta `1935`
- Caddy serve HTTPS e fa proxy a realtime e HLS

## Migrazione

Se avevi provato il deploy precedente, devi rifarlo impostando le env corrette
nel provider e rilanciando il deploy dal repository GitHub.

In pratica fai come prima, ma questa volta:

- incolli le env del file `vps/provider-env.txt` nel pannello del provider
- sostituisci dominio, email e password
- fai ripartire il deploy
