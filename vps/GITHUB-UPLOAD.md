# GitHub Upload

Questa struttura e` pensata per essere caricata su GitHub come repository del deploy VPS.

## Cosa mettere su GitHub

Carica il contenuto della cartella bundle con questa struttura:

- `server/`
- `infra/`
- `vps/`

## File compose da usare nel provider

Usa questo file:

- `vps/docker-compose.yml`

## Variabili ambiente

Nel provider incolla le env del file:

- `vps/provider-env.txt`

Poi sostituisci:

- dominio
- email
- password del database

## Importante

Il deploy ora usa solo PostgreSQL e solo variabili env.
Se manca una variabile richiesta, il deploy fallisce subito.

## Dirette online

Sono gia` inclusi:

- backend realtime
- SRS per RTMP/HLS
- Caddy per HTTPS e reverse proxy

Quindi questa cartella contiene gia` quello che serve per pubblicare il repository e installare sulla VPS.
