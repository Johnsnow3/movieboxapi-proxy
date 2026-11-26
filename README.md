# JSMovieBox Media Proxy

> A dedicated Node 20+ range-aware media gateway for MovieBox playback and downloads by **ᴊᴏʜɴ sɴᴏᴡ🐉**. It preserves byte ranges, forwards browser-style media headers with okhttp spoofing, and runs independently from serverless JSON APIs.

[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare-Tunnel-f38020?logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)
[![Creator](https://img.shields.io/badge/Creator-ᴊᴏʜɴ%20sɴᴏᴡ🐉-5433eb)](https://t.me/TheWhiteWraith)

## Developer & Social Links

- **Telegram**: [@TheWhiteWraith](https://t.me/TheWhiteWraith)
- **WhatsApp**: [+63 930 219 2389](https://wa.me/639302192389)

## Purpose

Serverless platforms like Vercel are ideal for JSON APIs and lightweight frontends, but upstream video CDNs reject unverified egress or require range-aware forwarding. This service runs as a persistent Node process and provides the media origin used by `MEDIA_PROXY_BASE_URL`.

## Endpoints

| Endpoint | Methods | Purpose |
|---|---|---|
| `/` | GET | Storefront-grade interactive gateway console and catalog |
| `/health` | GET | Health JSON for monitors and uptime checks |
| `/api` | GET | Proxy service metadata |
| `/api/proxy?url=ENCODED_URL` | GET, HEAD | Range-aware playback proxy (HTTP 206 Partial Content) |
| `/api/proxy-download?url=ENCODED_URL&name=Movie&quality=720p` | GET, HEAD | Range-aware download proxy with safe attachment filename |
| `/movieapi/proxy?url=ENCODED_URL` | GET, HEAD | Compatibility alias |
| `/movieapi/proxy-download?url=ENCODED_URL` | GET, HEAD | Compatibility download alias |

The service forwards `Range`, `Content-Range`, `Content-Length`, `Accept-Ranges`, `Content-Type`, `ETag`, and `Last-Modified`. Download responses also receive a safe `Content-Disposition` filename.

## Architecture

```mermaid
flowchart LR
  U[User Web / Mobile Player] -->|Stream request| P[JSMovieBox Proxy]
  P -->|Header spoofing + Range| CDN[MovieBox CDNs]
  CDN -->|HTTP 206 bytes| P
  P -->|CORS + bytes| U
```

## Quick Start on VPS / Server

```bash
git clone https://github.com/Johnsnow3/movieboxapi-proxy.git
cd movieboxapi-proxy
npm install
npm start
```

### Environment Variables

```env
PORT=5000
PUBLIC_BASE_URL=https://proxy.fastdevelopers.in
PROXY_CLIENT_IP=YOUR_VPS_PUBLIC_IP
CDN_USER_AGENT=okhttp/4.12.0
FORCE_REFERER_DOMAIN=https://fmoviesunblocked.net/
CLOUDFLARE_TUNNEL_ID=YOUR_TUNNEL_ID
CLOUDFLARE_TUNNEL_TOKEN=YOUR_TUNNEL_TOKEN
```

## Testing

```bash
# Health check
curl -i http://127.0.0.1:5000/health

# Range-aware stream test
curl -H 'Range: bytes=0-1023' -D - \
  "http://127.0.0.1:5000/api/proxy?url=ENCODED_MEDIA_URL"
```

## License

MIT License © 2026 **ᴊᴏʜɴ sɴᴏᴡ🐉**.
