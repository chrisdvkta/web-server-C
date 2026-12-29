# Web Server C

A small, multithreaded HTTP static-file server written in C. It serves the
files in `src/` on port `8080` and is designed as an educational project for
learning sockets, HTTP requests, MIME types, and POSIX threads.

## Features

- Multithreaded request handling with POSIX threads
- Static file serving from the `src/` directory
- Built-in MIME type detection for HTML, text, JPEG, and PNG files
- URL-decoded request paths
- `404 Not Found` responses for missing files
- Simple `Makefile` build workflow

## Requirements

- GCC or a compatible C compiler
- GNU Make
- A POSIX-compatible system (Linux or macOS)
- POSIX threading support

## Getting Started

From the repository root, compile the server:

```bash
make
```

Start it:

```bash
./server
```

The server listens on all network interfaces at port `8080`. Open
[http://localhost:8080](http://localhost:8080) in a browser.

To stop the server, press `Ctrl+C`.

## Usage

Place files in `src/`. They are available relative to the server URL:

| File | URL |
| --- | --- |
| `src/index.html` | `http://localhost:8080/` |
| `src/styles/style.css` | `http://localhost:8080/styles/style.css` |
| `src/footage/tesla.png` | `http://localhost:8080/footage/tesla.png` |

The root path defaults to `index.html`. Requests for files that do not exist
return an HTTP `404 Not Found` response.

## Build Commands

| Command | Description |
| --- | --- |
| `make` | Build the `server` executable |
| `make clean` | Remove generated objects, the executable, and archives |
| `make dist` | Create a `.tar.gz` archive of the project |
| `make tarball` | Create a `.tar.gz` archive of the project |

## Project Structure

```text
.
|-- server.c                 # Socket setup, listening, and thread creation
|-- utils.h                  # Request handling and HTTP response generation
|-- lib/
|   |-- file_helper.h        # File descriptor and extension helpers
|   `-- http_helper.h        # MIME types and URL decoding
|-- src/
|   |-- index.html           # Demo landing page
|   |-- styles/style.css     # Page styles
|   `-- footage/             # Static images
|-- Makefile
`-- README.md
```

## How It Works

1. The server creates a TCP socket, binds it to port `8080`, and listens for
   incoming connections.
2. Each accepted client connection is handled in a detached POSIX thread.
3. The request is parsed for a `GET` path.
4. The requested file is read relative to `src/`.
5. The server sends an HTTP response with the appropriate MIME type, or a plain
   text `404` response when the file cannot be opened.

## Limitations

This project is intended for local learning and development, not production
use. It does not provide TLS, authentication, access controls, configurable
ports, caching, compression, ranged requests, or a complete HTTP server
feature set.

## Development

After changing source files, rebuild and restart the server:

```bash
make clean
make
./server
```

## License

No license has been declared for this repository. Copyright remains with the
author until a license is added.
