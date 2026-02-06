# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Go implementation of an Oblivious HTTP (OHTTP) gateway server from Cloudflare. It accepts encapsulated Binary HTTP requests and forwards them to target servers while maintaining client privacy.

## Build Commands

```bash
make build    # Compile protobuf and build binary (outputs ./gateway)
make test     # Run tests: go test ./...
make all      # Build + test
```

Run a single test:
```bash
go test -run TestFunctionName -v ./...
```

## Local Development

Generate TLS certificates:
```bash
mkcert -key-file key.pem -cert-file cert.pem 127.0.0.1 localhost
```

Run the server:
```bash
CERT=cert.pem KEY=key.pem PORT=4567 ./gateway    # With TLS
PORT=8080 ./gateway                               # Without TLS (no KEY env)
```

## Architecture

All source files are in the `main` package. Key files:

- **main.go**: Entry point, config parsing, server initialization, HTTP routing
- **handler.go**: Core request processing - encapsulation/decapsulation handlers
- **gateway.go**: HTTP endpoint handlers for /gateway, /ohttp-keys, etc.
- **proto_codec.go**: Bidirectional conversion between HTTP and Protobuf formats
- **metrics.go**: Metrics interface; implementations in statsd_metrics.go and prometheus_metrics.go

### Handler Chain Pattern

The gateway uses a handler chain pattern with these key interfaces:

1. **EncapsulationHandler**: Handles OHTTP encapsulation/decapsulation
   - `DefaultEncapsulationHandler`: Main implementation
   - `MetadataEncapsulationHandler`: Returns request metadata

2. **AppContentHandler**: Processes content after decapsulation
   - `BinaryHTTPAppHandler`: Binary HTTP format (default)
   - `ProtoHTTPAppHandler`: Protobuf HTTP format
   - `EchoAppHandler`: Echoes requests (testing)

3. **HTTPRequestHandler**: Handles actual HTTP forwarding
   - `HTTPClientRequestHandler`: Direct forwarding
   - `FilteredHttpRequestHandler`: Security wrapper with allowed origins and URL rewrites

### Key Configuration Environment Variables

- `SEED_SECRET_KEY`: 32-byte hex seed for key derivation (required for production)
- `ALLOWED_TARGET_ORIGINS`: Comma-separated list of allowed target origins
- `TARGET_REWRITES`: JSON document for URL rewriting rules
- `CUSTOM_REQUEST_TYPE` / `CUSTOM_RESPONSE_TYPE`: For Protobuf HTTP mode
- `GATEWAY_DEBUG`: Include error details in responses (never in production)

### Default Endpoints

| Path | Purpose |
|------|---------|
| `/gateway` | Main OHTTP gateway (POST) |
| `/gateway-echo` | Echo service for testing (POST) |
| `/ohttp-keys` | Current OHTTP key configs (GET) |
| `/ohttp-configs` | Legacy key configs (GET) |
| `/health` | Health check (GET) |

## Crypto Details

- Ciphersuite: DHKEM(X25519, HKDF-SHA256), HKDF-SHA256, AES-128-GCM
- Supports dual keys: X25519-Kyber768 (current) + X25519 (legacy)
- No key rotation support currently
