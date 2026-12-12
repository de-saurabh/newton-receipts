# Receipts PDF Service

A small Express service that logs in to a web app with Puppeteer, opens its fee-receipt page and returns it as an A4 PDF.

## Endpoints

| Method | Path       | Description                         |
| ------ | ---------- | ----------------------------------- |
| GET    | `/`        | Health check                        |
| GET    | `/receipt` | Render the receipt page to a PDF    |

## Configuration

```bash
cp .env.example .env
```

| Variable             | Description                                |
| -------------------- | ------------------------------------------ |
| `RECEIPT_BASE_URL`   | Base URL of the app to render              |
| `RECEIPT_AUTH_TOKEN` | Session JWT used to log in before printing |
| `PORT`               | Port to listen on (default 4000)           |

## Run

```bash
npm install
npm start
```

Or with Docker (uses the official Puppeteer image with Chrome preinstalled):

```bash
docker build -t receipts-pdf .
docker run -p 4000:4000 --env-file .env -e NODE_ENV=production receipts-pdf
```
