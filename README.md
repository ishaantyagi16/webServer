# WebServer

`WebServer` is a lightweight HTTP server written in C++. The project includes socket handling, request parsing, response generation, and a small static site under `www/` for local testing.

# Build

Build the project with:

```sh
./build.sh -b
```

Set `BUILD_MODE` in `build.sh` to choose the build configuration.

# Usage

```sh
./ccwebserver
./ccwebserver -h
./ccwebserver -p [port]
```

# Tests

```sh
./build.sh -t
```

# Load Testing

Use the request helper script to send multiple requests:

```sh
./doRequests.sh -p [port] -n [number of requests] -h
```
