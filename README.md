# test-w-docs

Docs Test

## Run locally

```bash
go run .
```

## Docker

```bash
docker build -t test-w-docs .
docker run -p 3000:3000 test-w-docs
```

## Endpoints

| Method | Path      | Description  |
|--------|-----------|--------------|
| GET    | `/`       | Service info |
| GET    | `/health` | Health check |
