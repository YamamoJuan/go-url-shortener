# Go URL Shortener

simple url shortener cuma pake go, gin, dan redis.

## Requirements
- Install [GO](https://go.dev/doc/install) dulu.
- Redis:
  - Windows: download [redis](https://github.com/tporadowski/redis/releases), extract terus install redis-server.exe
  - Linux/macOS: install dari package manager, atau `docker run -d -p 6379:6379 redis:7-alpine`
- Text editor pake apa aja tapi gua pake [vscode](https://code.visualstudio.com/download) sih
- udah itu aja


## Features

- Buat short URL
- Redirect to URL aslinya
- Redis storage
- REST API menggunakan Gin


## Run

Start redis

```
redis-server
```

Run app

```
go run main.go
```

Server runs on

```
http://localhost:8080
```

## Konfigurasi

Semua lewat environment variable, semuanya opsional:

| Variable | Default | Keterangan |
|---|---|---|
| `PORT` | `8080` | port server |
| `REDIS_URL` | `localhost:6379` (tanpa password, DB 0) | contoh: `redis://:password@host:6379/0` |
| `BASE_URL` | kosong | prefix untuk `short_url` di response, contoh: `http://localhost:8080/` |

## Test

Butuh Redis jalan di `localhost:6379`.

```
go test ./...
```

## API

POST /create-short-url

```
{
  "long_url": "https://google.com",
  "user_id": "juan"
}
```

Response:

```
{
  "message": "short url created succesfully",
  "short_url": "<BASE_URL><kode 8 karakter>"
}
```

GET /:shortUrl

Redirect (302) ke URL aslinya.

dibuat dengan ikhlas oleh [Yamamo Juan](https://github.com/YamamoJuan)