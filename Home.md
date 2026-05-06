# Technical Wiki - WebCluster

> **Project:** WebCluster + HTTP/1.1 protocol
>
> **System type:** HTTP reverse proxy with load balancing, concurrency, persistent disk cache, and backend server execution mode.  
> **Main language:** C  
> **Base architecture:** Client - Reverse Proxy - Backend Servers  

---

# 1. Introduction

WebCluster is a system developed in C that implements a reverse proxy with load balancing among multiple backend servers. The proxy receives HTTP requests from external clients, decides whether it can respond from cache or whether it must contact a backend server, selects a backend through Round Robin, forwards the request, receives the response, and sends it back to the client.

The project also includes concurrent client handling using POSIX threads, TCP socket communication, external configuration through a `.conf` file, logging, persistent disk cache with TTL, and an executable backend server based on `backend_main.c`.

This project is classified as a networking and systems programming project because it works directly with sockets, files, memory, data structures in C, threads, and HTTP message processing.

---

# 2. Objectives

## 2.1 General objective

Design and implement a reverse proxy, web server, and HTTP/1.1 protocol in C that receives client requests, distributes them among backend servers using Round Robin load balancing, and optimizes repeated responses through a persistent disk cache system.

## 2.2 Specific objectives

- Implement a proxy server using TCP sockets.
- Accept multiple client connections concurrently using POSIX threads.
- Parse HTTP requests received from clients.
- Validate and process the HTTP methods supported by the project.
- Forward HTTP requests to backend servers.
- Implement load balancing using the Round Robin algorithm.
- Implement a disk cache system with TTL.
- Register relevant system events through logs.
- Allow external configuration of the proxy port, cache TTL, and backend servers using `pibl.conf`.
- Provide a backend server executable using `backend_main.c` for testing and deployment.
- Maintain a modular structure that separates networking, proxy, HTTP, cache, configuration, backend, and client management logic.

---

# 3. System scope

## 3.1 Included functionality

The system allows:

- Receiving HTTP requests from clients.
- Creating an independent thread for each connected client.
- Parsing the received HTTP request.
- Validating whether the HTTP method is supported.
- Handling `CONNECT` requests through a TCP tunnel.
- Handling `OPTIONS` requests with the `Max-Forwards` header.
- Consulting the cache for cacheable requests.
- Serving responses from cache when a valid cache entry exists.
- Selecting a backend server through Round Robin when the proxy must contact a real server.
- Forwarding requests to the selected backend.
- Receiving responses from the backend.
- Sending responses back to the client.
- Saving cacheable responses to disk.
- Removing expired cache entries through lazy validation and a cleaner thread.
- Registering system events in a log file.
- Running backend servers through `backend_main.c` using the same project codebase.

## 3.2 Known limitations

The system is not intended to be a complete commercial proxy. Some limitations are:

- It does not implement all advanced HTTP caching rules.
- The Round Robin load balancer does not consider actual CPU usage, memory usage, backend latency, or dynamic traffic load.
- The system depends on POSIX APIs, so it is mainly oriented to Linux or compatible environments.
- Fixed buffer sizes may limit very large requests or responses.
- It does not implement client authentication.
- It does not implement a database for the cache index; it uses a plain text file instead.
- It does not implement HTTPS termination as a production-grade reverse proxy would.

---

# 4. Project programming style

This project combines several programming approaches:

| Programming type | Application in the project |
|---|---|
| C programming | Use of pointers, structs, memory management, files, arrays, buffers, and functions. |
| Systems programming | Use of sockets, threads, files, descriptors, and operating-system-level APIs. |
| Network programming | Communication between client, proxy, and backend servers through TCP. |
| Concurrent programming | Creation of one thread per client using `pthread_create`. |
| Modular programming | Separation into modules: network, proxy, HTTP, cache, configuration, backend, and client management. |
| Protocol-oriented programming | Processing of HTTP messages, methods, headers, and responses. |
| Struct-based programming | Use of `struct` to represent sockets, backends, load balancer, cache, and thread arguments. |

Recommended formal description:

> WebCluster is a network system developed in C under a client-server architecture, using modular programming, concurrent programming with POSIX threads, and TCP socket communication. The system implements an HTTP reverse proxy with Round Robin load balancing, HTTP message processing, a backend server mode, and persistent disk cache with TTL.

---

# 5. General architecture

The system follows an architecture where the client does not communicate directly with backend servers. Instead, all requests first go through the reverse proxy.

General flow:

1. The client sends an HTTP request to the proxy.
2. The proxy receives the request through TCP sockets.
3. The proxy parses the HTTP request.
4. If the request is cacheable, the proxy checks the cache.
5. If a valid cached response exists, the proxy responds from disk.
6. If no valid cached response exists, the proxy selects a backend using Round Robin.
7. The proxy forwards the request to the selected backend.
8. The backend responds to the proxy.
9. The proxy forwards the response to the client.
10. If applicable, the proxy saves the response in cache.

## Diagram 1: General architecture

```mermaid
flowchart LR
    Client[HTTP Client\ncurl / browser / test client] --> Proxy[WebCluster Reverse Proxy]
    Proxy --> Cache[(Persistent disk cache\n.cache/)]
    Proxy --> LB[Round Robin Load Balancer]
    LB --> B1[Backend Server 1\nbackend_main.c]
    LB --> B2[Backend Server 2\nbackend_main.c]
    LB --> B3[Backend Server 3\nbackend_main.c]
    B1 --> Proxy
    B2 --> Proxy
    B3 --> Proxy
    Proxy --> Client
```

---

# 6. Project structure

Main project structure:

```text
WebCluster/
├── main.c
├── backend_main.c
├── client_main.c
├── main_http.c
├── makefile
├── pibl.conf
├── pibl.log
├── Configuration/
│   ├── config.c
│   └── config.h
├── ManageClient/
│   ├── manage_client.c
│   ├── manage_client.h
│   ├── manage_client_utils.c
│   ├── manage_client_utils.h
│   └── thread_args.h
├── src/
│   ├── Network/
│   ├── Proxy/
│   ├── HTTP/
│   └── cache/
├── www/
└── .cache/
```

## 6.1 Main folders and files

| Path | Responsibility |
|---|---|
| `main.c` | Proxy entry point. Loads configuration, initializes logs, load balancer, cache, TCP server, and accepts clients. |
| `backend_main.c` | Backend server entry point. It is used to run backend servers that receive HTTP requests forwarded by the proxy. |
| `client_main.c` | Test client executable, if compiled and used. |
| `main_http.c` | HTTP-related test or integration entry point, depending on the build target. |
| `makefile` | Automates project compilation. |
| `pibl.conf` | Configuration file for proxy port, TTL, and backend servers. |
| `pibl.log` | Log file generated by the system. |
| `Configuration/` | Module responsible for loading and representing system configuration. |
| `ManageClient/` | Module responsible for handling each client connected to the proxy. |
| `src/Network/` | TCP communication module and socket abstraction. |
| `src/Proxy/` | Cluster, Round Robin load balancing, and logging module. |
| `src/HTTP/` | HTTP parsing, structures, and supported methods. |
| `src/cache/` | Persistent disk cache module. |
| `www/` | Static files used by the backend servers. |
| `.cache/` | Folder where cached responses and the cache index are stored. |

---

# 7. System modules

## 7.1 Main proxy module

Main file:

- `main.c`

Responsibilities:

- Print the system startup message.
- Load configuration from `pibl.conf`.
- Initialize the logging system.
- Create the load balancer.
- Register configured backend servers.
- Initialize persistent disk cache.
- Start the cache cleaner thread.
- Check the initial state of backend servers.
- Create the TCP server on the configured port.
- Accept client connections.
- Create one thread per client.
- Pass shared resources to each thread through `thread_args_t`.

Summary flow:

```text
main.c
 ├── load_config()
 ├── logger_init()
 ├── cluster_init()
 ├── cluster_add_server()
 ├── cache_init()
 ├── cache_start_cleaner_thread()
 ├── ping_servers()
 ├── tcp_create_server()
 ├── tcp_accept()
 └── pthread_create(manage_client)
```

---

## 7.2 Backend server module

Main file:

- `backend_main.c`

Responsibilities:

- Start an HTTP backend server process.
- Listen on the port received as an execution argument.
- Use the configured document root, for example `./www`.
- Receive HTTP requests forwarded by the proxy.
- Use the HTTP parsing and method-processing logic available in the project.
- Serve static resources or process supported HTTP methods according to the backend implementation.
- Return HTTP responses to the proxy.

Typical execution:

```bash
./backend 5001 ./www backend1
./backend 5002 ./www backend2
./backend 5003 ./www backend3
```

Conceptual role:

```text
backend_main.c
 ├── Creates backend TCP server
 ├── Accepts requests from proxy
 ├── Parses HTTP request
 ├── Processes method through HTTP module
 ├── Reads or modifies resources in www/
 └── Sends HTTP response to proxy
```

---

## 7.3 Configuration module

Files:

- `Configuration/config.c`
- `Configuration/config.h`

Responsibilities:

- Read the `pibl.conf` file.
- Obtain the proxy port.
- Obtain the default cache TTL.
- Obtain the backend server list.
- Store configuration values in a configuration structure.

Configuration example:

```conf
PORT=8080
CACHE_TTL=60
BACKEND=127.0.0.1:5001
BACKEND=127.0.0.1:5002
BACKEND=127.0.0.1:5003
```

| Parameter | Description |
|---|---|
| `PORT` | Port where the proxy listens. |
| `CACHE_TTL` | Lifetime of cached responses, in seconds. |
| `BACKEND` | IP address and port of a backend server. |

---

## 7.4 TCP network module

Main files:

- `src/Network/tcp.c`
- `src/Network/tcp.h`
- `src/Network/socket.h`
- `src/Network/connect_tunnel.c`
- `src/Network/backend.h`

Responsibilities:

- Create the proxy TCP server socket.
- Accept incoming client connections.
- Create connections to backend servers.
- Send data through TCP.
- Receive data through TCP.
- Close sockets.
- Handle TCP tunnels for `CONNECT` requests.

Representative functions:

```c
tcp_create_server(...)
tcp_accept(...)
tcp_connect(...)
tcp_recv(...)
tcp_send_all(...)
tcp_close(...)
tcp_handle_connect(...)
```

Importance of this module:

> This module separates network logic from the rest of the system. Because of this, `main.c`, `backend_main.c`, and `manage_client.c` can use clearer functions without directly manipulating every socket detail.

---

## 7.5 Proxy and load balancer module

Main files:

- `src/Proxy/Cluster.c`
- `src/Proxy/Cluster.h`
- `src/Proxy/RoundRobin.c`
- `src/Proxy/RoundRobin.h`
- `src/Proxy/LoadBalancer.h`
- `src/Proxy/Logger.c`
- `src/Proxy/Logger.h`

Responsibilities:

- Create the load balancer structure.
- Register backend servers.
- Maintain backend availability state.
- Select the next backend using Round Robin.
- Register events, requests, responses, and errors in logs.

Main structure:

```c
typedef struct load_balancer {
    backend_t *servers;
    int server_count;
    int current;
    int alive_count;
} load_balancer_t;
```

Field meaning:

| Field | Description |
|---|---|
| `servers` | Array of registered backend servers. |
| `server_count` | Total number of configured servers. |
| `current` | Index used to remember the next server in Round Robin. |
| `alive_count` | Number of active servers detected. |

---

## 7.6 Client handling module

Main files:

- `ManageClient/manage_client.c`
- `ManageClient/manage_client.h`
- `ManageClient/manage_client_utils.c`
- `ManageClient/manage_client_utils.h`
- `ManageClient/thread_args.h`

Responsibilities:

- Handle one client connection in an independent thread.
- Receive the HTTP request from the client.
- Parse the request.
- Validate the supported method.
- Handle `CONNECT` requests.
- Handle `OPTIONS` requests with `Max-Forwards`.
- Check the cache if the request is cacheable.
- Select a backend using the load balancer.
- Forward the request to the backend.
- Receive the response from the backend.
- Send the response to the client.
- Save the response in cache when applicable.
- Free memory and close sockets.

Internal summary flow:

```text
manage_client()
 ├── tcp_recv(client)
 ├── http_parse_request()
 ├── http_request_is_method_supported()
 ├── tcp_handle_connect(), if method is CONNECT
 ├── handle_options_request(), if method is OPTIONS
 ├── ping_servers()
 ├── lb_next_server()
 ├── http_request_is_cacheable()
 ├── http_build_cache_key()
 ├── cache_lookup()
 ├── send_cached_response(), if cache HIT
 ├── tcp_connect(backend)
 ├── tcp_send_all(backend)
 ├── tcp_recv(backend)
 ├── tcp_send_all(client)
 ├── cache_save(), if applicable
 └── release resources
```

---

## 7.7 HTTP module

Main files:

- `src/HTTP/HttpParser.c`
- `src/HTTP/HttpParser.h`
- `src/HTTP/HttpParser_lib.c`
- `src/HTTP/HttpParser_peer.c`
- `src/HTTP/HttpTypes.c`
- `src/HTTP/HttpTypes.h`
- `src/HTTP/http_peer/requestParser.c`
- `src/HTTP/http_peer/processRequest.c`
- `src/HTTP/http_peer/methods/`
- `src/HTTP/structs/request.c`
- `src/HTTP/structs/response.c`

Responsibilities:

- Represent HTTP requests and responses using structures.
- Parse the HTTP request line.
- Parse HTTP headers.
- Convert strings to enums and enums to strings.
- Process supported HTTP methods.
- Build HTTP responses.
- Free memory associated with requests and responses.

HTTP methods present in the project:

- `GET`
- `HEAD`
- `POST`
- `PUT`
- `DELETE`
- `OPTIONS`
- `TRACE`
- `CONNECT`

Important notes:

- `GET` requests a resource and can usually be cacheable.
- `HEAD` requests only headers without a response body.
- `POST` sends data to the server.
- `PUT` replaces or creates a resource.
- `DELETE` removes a resource.
- `OPTIONS` checks the communication options available for a target resource, server, or proxy.
- `TRACE` returns a representation of the received request.
- `CONNECT` creates a TCP tunnel.

---

## 7.8 Cache module

Main files:

- `src/cache/Manage_cache.c`
- `src/cache/Manage_cache.h`
- `src/cache/cacheTypes.c`
- `src/cache/cacheTypes.h`
- `src/cache/utils/cache_utils.c`
- `src/cache/utils/cache_utils.h`

Responsibilities:

- Initialize the cache directory.
- Create or validate the cache index file.
- Determine whether a request is cacheable.
- Build a unique cache key.
- Search for a cached response on disk.
- Validate whether a cache entry has expired.
- Save responses into `.cache` files.
- Register associations in `cache_index.txt`.
- Delete cache entries by key.
- Run cleanup of expired entries.
- Protect cache operations using a mutex.

Main structures:

```c
#define CACHE_KEY_MAX 2048
#define CACHE_PATH_MAX 1024
#define CACHE_MAX_ENTRIES 100

typedef enum {
    CACHE_SUCCESS,
    CACHE_NOT_FOUND,
    CACHE_EXPIRED,
    CACHE_ERROR,
    IS_NOT_CACHEABLE,
    IS_CACHEABLE
} cache_result_t;

typedef struct {
    char key[CACHE_KEY_MAX];
    char file_path[CACHE_PATH_MAX];
    time_t expires_at;
} cache_entry_t;

typedef struct {
    char cache_dir[CACHE_PATH_MAX];
    char index_path[CACHE_PATH_MAX];
    int default_ttl;
    pthread_mutex_t mutex;
} cache_store_t;
```

Cache index format:

```text
expires_at|file_path|cache_key
```

Conceptual example:

```text
1715300000|.cache/123456.cache|GET|127.0.0.1:8080|/index.html
```

Cache key format:

```text
METHOD|HOST|URI
```

Example:

```text
GET|127.0.0.1:8080|/index.html
```

Simplified cacheability rules implemented in the project:

- Only `GET` and `HEAD` are considered cacheable.
- Requests with the `Authorization` header are not cached.
- Requests with the `Cookie` header are not cached.
- Requests with `Cache-Control: no-store` are not cached.
- Requests with `Cache-Control: private` are not cached.
- Requests with `Cache-Control: max-age=0` are not cached.

---

# 8. Complete request flow

## 8.1 Request with cache miss

A request has a cache miss when no cached response exists or when the cached entry has already expired.

Flow:

1. The client sends an HTTP request.
2. The proxy receives the request.
3. The proxy parses the request.
4. The proxy validates whether the method is supported.
5. The proxy checks whether the request is cacheable.
6. The proxy builds the cache key.
7. The proxy searches for the key in the cache index.
8. If the entry does not exist or has expired, the proxy selects a backend.
9. The proxy forwards the request to the backend.
10. The backend responds.
11. The proxy sends the response to the client.
12. The proxy saves the response in cache if applicable.

## Diagram 2: Sequence with cache miss

```mermaid
sequenceDiagram
    participant C as Client
    participant P as WebCluster Proxy
    participant Cache as Disk Cache
    participant LB as Round Robin
    participant B as Backend Server

    C->>P: GET /index.html
    P->>P: Parse HTTP request
    P->>Cache: Search cache_key
    Cache-->>P: CACHE_NOT_FOUND or CACHE_EXPIRED
    P->>LB: Request next backend
    LB-->>P: Selected backend
    P->>B: Forward HTTP request
    B-->>P: HTTP response
    P-->>C: HTTP response
    P->>Cache: Save response if cacheable
```

---

## 8.2 Request with cache hit

A request has a cache hit when a response exists on disk and its TTL is still valid.

Flow:

1. The client sends an HTTP request.
2. The proxy receives and parses the request.
3. The proxy determines that the request is cacheable.
4. The proxy builds the cache key.
5. The proxy finds a valid entry in the cache index.
6. The proxy reads the cached file.
7. The proxy responds to the client without contacting any backend.

## Diagram 3: Sequence with cache hit

```mermaid
sequenceDiagram
    participant C as Client
    participant P as WebCluster Proxy
    participant Cache as Disk Cache
    participant B as Backend Server

    C->>P: GET /index.html
    P->>P: Parse HTTP request
    P->>Cache: Search cache_key
    Cache-->>P: Valid cached file found
    P->>Cache: Read .cache file
    P-->>C: Response from cache
    Note over P,B: Backend server is not contacted
```

---

## 8.3 CONNECT tunnel request

The `CONNECT` method is different from normal HTTP forwarding. Instead of requesting a file, it asks the proxy to open a TCP tunnel to a destination server. Once the tunnel is established, the proxy forwards raw bytes in both directions.

Flow:

1. The client sends a `CONNECT host:port HTTP/1.1` request.
2. The proxy parses the request.
3. The proxy identifies that the method is `CONNECT`.
4. The proxy extracts the destination host and port from the request target.
5. The proxy opens a TCP connection to the destination.
6. If the connection succeeds, the proxy sends `HTTP/1.1 200 Connection Established` to the client.
7. The proxy enters a tunnel loop.
8. Any bytes received from the client are sent to the destination.
9. Any bytes received from the destination are sent to the client.
10. The tunnel ends when either side closes the connection or an error occurs.

## Diagram 4: CONNECT tunnel sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant P as WebCluster Proxy
    participant D as Destination Server

    C->>P: CONNECT destination-host:port HTTP/1.1
    P->>P: Parse request and detect CONNECT
    P->>P: Extract host and port
    P->>D: Open TCP connection
    alt Connection succeeds
        D-->>P: TCP connection accepted
        P-->>C: HTTP/1.1 200 Connection Established
        loop TCP tunnel
            C->>P: Raw TCP bytes
            P->>D: Forward raw TCP bytes
            D->>P: Raw TCP bytes
            P->>C: Forward raw TCP bytes
        end
    else Connection fails
        P-->>C: HTTP error response
    end
```

---

## 8.4 OPTIONS request with Max-Forwards

The `OPTIONS` method can be used to ask which HTTP methods are allowed. When the `Max-Forwards` header is present, the proxy must decide whether to answer locally or forward the request.

Flow:

1. The client sends an `OPTIONS` request.
2. The proxy checks the `Max-Forwards` header.
3. If the value is invalid or negative, the proxy responds with `400 Bad Request`.
4. If the value is `0`, the proxy answers locally with the `Allow` header.
5. If the value is greater than `0`, the proxy decrements the value and forwards the request to a backend.

## Diagram 5: OPTIONS with Max-Forwards sequence

```mermaid
sequenceDiagram
    participant C as Client
    participant P as WebCluster Proxy
    participant B as Backend Server

    C->>P: OPTIONS /resource HTTP/1.1\nMax-Forwards: N
    P->>P: Parse Max-Forwards
    alt Invalid or negative value
        P-->>C: 400 Bad Request
    else Max-Forwards equals 0
        P-->>C: 200 OK + Allow header
    else Max-Forwards greater than 0
        P->>P: Decrement Max-Forwards
        P->>B: Forward OPTIONS request
        B-->>P: HTTP response
        P-->>C: HTTP response
    end
```

---

# 9. Concurrency handling

The proxy uses concurrent programming through POSIX threads.

In `main.c`, each client accepted through `tcp_accept` receives memory for a `thread_args_t` structure, and a new thread is created with `pthread_create`. Then, `pthread_detach` is used so the thread can release its resources automatically when it finishes.

Important shared resources:

| Resource | Risk | Protection |
|---|---|---|
| Load balancer | Two threads could select or modify the current index at the same time. | `pthread_mutex_t lb_mutex` |
| Cache | Several threads could read or write the index at the same time. | `pthread_mutex_t mutex` inside `cache_store_t` |
| Log file | Several threads could write events simultaneously. | Managed by the logger module. |

## Diagram 6: Client handling activity

```mermaid
flowchart TD
    A[Start manage_client thread] --> B[Receive client request]
    B --> C[Parse HTTP request]
    C --> D{Parsing successful?}
    D -- No --> E[Send 400 Bad Request]
    E --> Z[Clean resources and close connection]
    D -- Yes --> F{Supported method?}
    F -- No --> G[Send 405 Method Not Allowed]
    G --> Z
    F -- Yes --> H{CONNECT method?}
    H -- Yes --> I[Handle TCP tunnel]
    I --> Z
    H -- No --> J{OPTIONS with Max-Forwards?}
    J -- Yes --> K[Process Max-Forwards]
    J -- No --> L[Continue normal flow]
    K --> L
    L --> M{Cacheable request?}
    M -- Yes --> N[Build cache_key]
    N --> O[Search in cache]
    O --> P{Valid cache HIT?}
    P -- Yes --> Q[Send cached response]
    Q --> Z
    P -- No --> R[Select backend]
    M -- No --> R
    R --> S[Connect to backend]
    S --> T[Forward request]
    T --> U[Receive response]
    U --> V[Send response to client]
    V --> W{Save in cache?}
    W -- Yes --> X[Save response to disk]
    W -- No --> Z
    X --> Z
```

---

# 10. Round Robin load balancing

Round Robin load balancing distributes requests in a circular way among the available backend servers.

If three servers are registered, the expected selection is:

| Request | Selected backend |
|---|---|
| 1 | Backend 1 |
| 2 | Backend 2 |
| 3 | Backend 3 |
| 4 | Backend 1 |
| 5 | Backend 2 |
| 6 | Backend 3 |

The load balancer maintains a `current` index to remember the next backend to use.

## Diagram 7: Round Robin flow

```mermaid
flowchart LR
    R1[Request 1] --> B1[Backend 1]
    R2[Request 2] --> B2[Backend 2]
    R3[Request 3] --> B3[Backend 3]
    R4[Request 4] --> B1
    R5[Request 5] --> B2
    R6[Request 6] --> B3
```

---

# 11. Cache behavior

The cache stores HTTP responses on disk to avoid contacting a backend when an equivalent request is repeated within the configured TTL.

## 11.1 Cache key creation

The cache key is built using:

```text
METHOD|HOST|URI
```

Example:

```text
GET|127.0.0.1:8080|/index.html
```

This differentiates resources by method, host, and path.

## 11.2 Saving to disk

When a response must be saved:

1. A hash is calculated from the cache key.
2. A `.cache` file is created in the `.cache/` directory.
3. The complete HTTP response is saved.
4. A line is added to `.cache/cache_index.txt`.

Index format:

```text
expires_at|file_path|cache_key
```

## 11.3 Expiration validation

Each entry has an `expires_at` value, calculated as:

```text
expires_at = time(NULL) + default_ttl
```

If the current time is greater than or equal to `expires_at`, the entry is considered expired.

## 11.4 Cache deletion

The system includes two deletion strategies:

### Lazy deletion

Lazy deletion happens when a client requests a resource and the proxy detects that the matching cache entry exists but has expired. In that case, only that specific entry is deleted.

### Periodic deletion

The project also starts a cleaner thread that scans the index and removes expired entries even if no client has requested them recently.

## Diagram 8: Cache entry lifecycle

```mermaid
stateDiagram-v2
    [*] --> DoesNotExist
    DoesNotExist --> Created: cache_save()
    Created --> Valid: TTL active
    Valid --> Expired: current time >= expires_at
    Expired --> Deleted: cache_delete() or cleanup
    Deleted --> [*]
```

---

# 12. HTTP method handling

The project includes support for several HTTP methods.

| Method | General use | Treatment in the project |
|---|---|---|
| `GET` | Request a resource. | Can be cacheable. |
| `HEAD` | Request headers without body. | Can be cacheable. |
| `POST` | Send data to the server. | Forwarded to backend; not cached. |
| `PUT` | Create or replace a resource. | Processed by the HTTP/backend module. |
| `DELETE` | Delete a resource. | Processed by the HTTP/backend module. |
| `OPTIONS` | Query allowed communication options. | Can be answered by the proxy when `Max-Forwards: 0`. |
| `TRACE` | Return the received request representation. | Processed by the HTTP/backend module. |
| `CONNECT` | Create a TCP tunnel. | Handled by tunnel logic. |

## 12.1 Special handling of OPTIONS

For `OPTIONS`, the project considers the `Max-Forwards` header.

Implemented rule:

- If `Max-Forwards` does not exist, the request continues to the backend.
- If `Max-Forwards` is invalid or negative, the proxy responds with `400 Bad Request`.
- If `Max-Forwards` is `0`, the proxy responds locally with the allowed methods.
- If `Max-Forwards` is greater than `0`, the proxy decrements the value and forwards the request.

Expected local response when `Max-Forwards: 0`:

```http
HTTP/1.1 200 OK
Allow: GET, HEAD, POST, PUT, DELETE, TRACE, CONNECT, OPTIONS
Content-Length: 0
Connection: close
```

---

# 13. Component diagram

This diagram explains how the code is internally divided. It includes both the proxy entry point and the backend entry point because the same project can be compiled/executed either as the WebCluster proxy or as a backend server.

## Diagram 9: System components

```mermaid
flowchart TD
    ProxyMain[main.c\nProxy entry point] --> Config[Configuration\nconfig.c / config.h]
    ProxyMain --> Logger[Logger\nLogger.c / Logger.h]
    ProxyMain --> Cluster[Cluster\nCluster.c / Cluster.h]
    ProxyMain --> Network[Network TCP\ntcp.c / socket.h]
    ProxyMain --> Cache[Cache Manager\nManage_cache.c]
    ProxyMain --> Manage[ManageClient\nmanage_client.c]

    Manage --> HTTP[HTTP Parser and Methods\nsrc/HTTP]
    Manage --> RR[RoundRobin\nRoundRobin.c]
    Manage --> Cache
    Manage --> Network
    Cluster --> RR
    HTTP --> Methods[GET HEAD POST PUT DELETE OPTIONS TRACE CONNECT]

    BackendMain[backend_main.c\nBackend server entry point] --> Network
    BackendMain --> HTTP
    BackendMain --> Methods
    BackendMain --> WWW[Document root\nwww/]
```

---

# 14. Deployment model

The same project codebase can be used to deploy different roles:

- A server running the WebCluster proxy executable.
- One or more servers running the backend executable based on `backend_main.c`.
- A client machine that sends HTTP requests using `curl`, a browser, or a custom client.

In local tests, all components can run on the same machine using different ports. In a distributed deployment, the proxy and backend servers should run on different machines or virtual servers.

## 14.1 Distributed deployment diagram

```mermaid
flowchart LR
    ClientMachine[Client machine\ncurl / browser] -->|HTTP requests| ProxyServer

    subgraph ProxyServer[Server A - WebCluster Proxy]
        ProxyExec[Proxy executable\nmain.c]
        ProxyConf[pibl.conf\nBackend IPs and ports]
        ProxyLog[pibl.log]
        ProxyCache[(.cache/)]
    end

    ProxyServer -->|HTTP forwarding| BackendServer1
    ProxyServer -->|HTTP forwarding| BackendServer2
    ProxyServer -->|HTTP forwarding| BackendServer3

    subgraph BackendServer1[Server B - Backend 1]
        BE1[Backend executable\nbackend_main.c]
        WWW1[www/ document root]
    end

    subgraph BackendServer2[Server C - Backend 2]
        BE2[Backend executable\nbackend_main.c]
        WWW2[www/ document root]
    end

    subgraph BackendServer3[Server D - Backend 3]
        BE3[Backend executable\nbackend_main.c]
        WWW3[www/ document root]
    end

    BE1 --> WWW1
    BE2 --> WWW2
    BE3 --> WWW3
```

## 14.2 Proxy server deployment

A machine deployed as a proxy server should contain:

```text
WebCluster proxy server
├── proxy executable generated from main.c
├── pibl.conf
├── pibl.log
├── .cache/
└── network access to backend servers
```

The proxy configuration must point to the real backend server addresses:

```conf
PORT=8080
CACHE_TTL=60
BACKEND=10.0.0.11:5001
BACKEND=10.0.0.12:5001
BACKEND=10.0.0.13:5001
```

## 14.3 Backend server deployment

A machine deployed as a backend server should contain:

```text
WebCluster backend server
├── backend executable generated from backend_main.c
├── www/
└── network access from the proxy server
```

Example backend execution:

```bash
./backend 5001 ./www backend1
```

## 14.4 Local development deployment

For local testing, the proxy and all backends can run on the same machine using different ports:

```mermaid
flowchart TD
    subgraph LocalMachine[Local machine / Linux environment]
        Proxy[Proxy WebCluster\nPort 8080]
        Cache[(.cache/ folder)]
        Log[(pibl.log file)]
        Conf[pibl.conf]
        WWW[www/ folder]
        B1[Backend 1\nPort 5001]
        B2[Backend 2\nPort 5002]
        B3[Backend 3\nPort 5003]
    end

    Client[External client\ncurl / browser] --> Proxy
    Proxy --> Conf
    Proxy --> Log
    Proxy --> Cache
    Proxy --> B1
    Proxy --> B2
    Proxy --> B3
    B1 --> WWW
    B2 --> WWW
    B3 --> WWW
```

---

# 15. Main data structures

Because the project is developed in C, it does not use a traditional class diagram. Instead, the main structures (`struct`) and their relationships should be documented.

## 15.1 `load_balancer_t`

Represents the load balancer.

```c
typedef struct load_balancer {
    backend_t *servers;
    int server_count;
    int current;
    int alive_count;
} load_balancer_t;
```

## 15.2 `cache_entry_t`

Represents an individual cache entry.

```c
typedef struct {
    char key[CACHE_KEY_MAX];
    char file_path[CACHE_PATH_MAX];
    time_t expires_at;
} cache_entry_t;
```

## 15.3 `cache_store_t`

Represents the general cache storage.

```c
typedef struct {
    char cache_dir[CACHE_PATH_MAX];
    char index_path[CACHE_PATH_MAX];
    int default_ttl;
    pthread_mutex_t mutex;
} cache_store_t;
```

## 15.4 `thread_args_t`

Represents the arguments passed to each client thread.

Expected conceptual fields:

```text
thread_args_t
 ├── client_sock
 ├── lb
 ├── mutex
 └── cache_store
```

## Diagram 10: Relationship between main structures

```mermaid
classDiagram
    class thread_args_t {
        client_sock
        lb
        mutex
        cache_store
    }

    class load_balancer_t {
        backend_t *servers
        int server_count
        int current
        int alive_count
    }

    class backend_t {
        ip
        port
        alive
    }

    class cache_store_t {
        char cache_dir
        char index_path
        int default_ttl
        pthread_mutex_t mutex
    }

    class cache_entry_t {
        char key
        char file_path
        time_t expires_at
    }

    thread_args_t --> load_balancer_t
    thread_args_t --> cache_store_t
    load_balancer_t --> backend_t
    cache_store_t --> cache_entry_t
```

Note: Mermaid uses `classDiagram`, but this project is not object-oriented. The diagram is used only to visually represent C structs and relationships.

---

# 16. Variable, file, and programming style conventions

This section documents naming and programming conventions. This is not limited to structures. It includes variables, files, folders, functions, types, constants, module organization, and general coding style.

## 16.1 File and folder naming

Observed and recommended conventions:

| Element | Convention | Example |
|---|---|---|
| Module folders | Descriptive module name | `Network`, `Proxy`, `HTTP`, `cache`, `ManageClient` |
| C source files | Descriptive name related to the module | `manage_client.c`, `tcp.c`, `config.c` |
| Header files | Same name as the related `.c` file | `manage_client.h`, `tcp.h`, `config.h` |
| Shared type files | Separate file for shared types | `cacheTypes.h`, `HttpTypes.h`, `LoadBalancer.h` |
| Utility files | Use `utils` when grouping helper functions | `cache/utils/cache_utils.c` |
| Entry-point files | Use clear names for executables | `main.c`, `backend_main.c`, `client_main.c` |

Recommended examples:

```text
main.c
backend_main.c
client_main.c
manage_client.c
manage_client_utils.c
cache_utils.c
RoundRobin.c
LoadBalancer.h
HttpTypes.h
```

## 16.2 Function naming

Recommended convention:

- Use `snake_case`.
- Start with the module name when the function clearly belongs to a module.
- Use verbs to describe actions.

Examples from the project:

```c
load_config()
logger_init()
cluster_init()
cluster_add_server()
lb_next_server()
tcp_create_server()
tcp_accept()
tcp_connect()
tcp_recv()
tcp_send_all()
cache_init()
cache_lookup()
cache_save()
cache_delete()
cache_cleanup_expired()
http_parse_request()
http_build_cache_key()
http_request_is_cacheable()
```

Recommended pattern:

```text
module_action_object()
```

Examples:

```c
cache_save()
cache_lookup()
http_parse_request()
tcp_send_all()
```

## 16.3 Variable naming

Recommended convention:

- Use `snake_case` for variables.
- Use descriptive names instead of very short names, except for local counters.
- Prefer names that reveal the role of the variable.

Examples:

```c
client_fd
destination_fd
backend_name
cache_key
buffer_size
bytes_read
selected_backend
request_buffer
response_buffer
```

## 16.4 Data type naming

Observed and recommended convention:

- Use the `_t` suffix for types defined with `typedef`.
- Use descriptive names for structures.
- Use enums to represent results or states.

Examples:

```c
load_balancer_t
backend_t
cache_entry_t
cache_store_t
cache_result_t
http_parse_result_t
net_socket_t
```

## 16.5 Constant and macro naming

Recommended convention:

- Use uppercase letters.
- Separate words with underscores.
- Use constants for fixed sizes, limits, and internal configuration values.

Examples:

```c
#define BACKLOG 10
#define BUFFER_SIZE 4096
#define CACHE_KEY_MAX 2048
#define CACHE_PATH_MAX 1024
#define CACHE_MAX_ENTRIES 100
```

## 16.6 General programming style

The general programming style of the project is procedural and modular.

Main characteristics:

- Each module groups related functions.
- `.h` files expose interfaces and shared types.
- `.c` files contain implementations.
- `struct` is used to group related data.
- `enum` is used to represent results and states.
- Pointers are validated before use.
- Error codes are returned to indicate failure.
- Resources are released at the end of each flow.
- `pthread_mutex_t` is used to protect shared resources.
- `snprintf` is used to reduce buffer overflow risk.
- `tcp_send_all` is used to ensure complete buffer transmission.
- The code avoids external HTTP libraries and implements the required protocol logic directly.

---

# 17. Compilation and execution

## 17.1 Compilation

From the project root:

```bash
make
```

## 17.2 Running backend servers

Run three test backends:

```bash
./backend 5001 ./www backend1
./backend 5002 ./www backend2
./backend 5003 ./www backend3
```

## 17.3 Running the proxy

```bash
./servidor
```

## 17.4 Testing with curl

GET request:

```bash
curl.exe -v http://127.0.0.1:8080/index.html
```

HEAD request:

```bash
curl.exe -I http://127.0.0.1:8080/index.html
```

Local OPTIONS request answered by the proxy:

```bash
curl.exe -v -X OPTIONS http://127.0.0.1:8080/index.html -H "Max-Forwards: 0"
```

OPTIONS request forwarded to backend:

```bash
curl.exe -v -X OPTIONS http://127.0.0.1:8080/index.html -H "Max-Forwards: 1"
```

DELETE request:

```bash
curl.exe -v -X DELETE http://127.0.0.1:8080/test.txt
```

PUT request:

```bash
curl.exe -v -X PUT http://127.0.0.1:8080/test.txt -H "Content-Type: text/plain" --data "New content"
```

TRACE request:

```bash
curl.exe -v -X TRACE http://127.0.0.1:8080/index.html
```

CONNECT request example:

```bash
curl.exe -v -x http://127.0.0.1:8080 https://example.com/
```

Note: The `CONNECT` test depends on how the tunnel target is resolved and whether the proxy implementation allows the requested destination.

---

# 18. Recommended functional tests

| ID | Test | Command or action | Expected result |
|---|---|---|---|
| P01 | Proxy startup | `./servidor` | The proxy loads configuration and listens on the configured port. |
| P02 | Backend startup | Run backend servers on configured ports | Backend servers remain available. |
| P03 | Basic GET | `curl.exe -v http://127.0.0.1:8080/index.html` | A valid HTTP response is obtained. |
| P04 | Basic HEAD | `curl.exe -I http://127.0.0.1:8080/index.html` | Headers are returned without body. |
| P05 | Round Robin | Send several GET requests | Requests are distributed among backend servers. |
| P06 | Cache miss | Request a resource for the first time | The proxy contacts a backend and saves the response if applicable. |
| P07 | Cache hit | Repeat the request before TTL expires | The proxy responds from `.cache/` without contacting a backend. |
| P08 | Cache expiration | Wait longer than `CACHE_TTL` and repeat the request | The expired entry is deleted or renewed. |
| P09 | OPTIONS with `Max-Forwards: 0` | Send OPTIONS with the header set to zero | The proxy responds locally with `Allow`. |
| P10 | OPTIONS with `Max-Forwards: 1` | Send OPTIONS with the header set to one | The proxy decrements the value and forwards the request. |
| P11 | Unsupported method | Send an invalid method | The proxy responds with `405 Method Not Allowed`. |
| P12 | Backend unavailable | Stop one backend and test | The system logs an error or selects an available server, depending on implementation. |
| P13 | Missing file | Request a resource that does not exist | The backend/proxy returns the corresponding HTTP error. |
| P14 | DELETE | Send DELETE to a test resource | Deletion is processed according to backend behavior. |
| P15 | PUT | Send PUT with data | Creation or update is processed according to backend behavior. |
| P16 | CONNECT | Send a request through the proxy to an HTTPS target | A TCP tunnel is established if the destination connection succeeds. |


---

# 19. Conclusions

WebCluster demonstrates the implementation of a network system in C that integrates core concepts of client-server architecture, TCP communication, concurrency, HTTP processing, load balancing, backend server execution, and persistent caching.

The project modularization separates responsibilities and improves code maintainability. The proxy uses threads to handle multiple clients concurrently, while Round Robin distributes requests among several backend servers. The disk cache reduces the need to contact a backend when a valid response has already been stored.

The backend executable based on `backend_main.c` is also an important part of the system because it allows the project to simulate or deploy real backend servers using the same codebase and HTTP processing logic.

This project provides a functional academic foundation for understanding how real infrastructure components such as reverse proxies, load balancers, HTTP intermediaries, and backend servers work internally.

---

# 20. References

## Web clustering and networking

- [IBM - Introduction to Clusters](https://www.ibm.com/docs/es/was-zos/9.0.5?topic=servers-introduction-clusters)
- [Basic concepts Video - Web Cluster](https://youtu.be/8BBDxzJL6fY?si=7ZUVWCbUhsDIAdXa)
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [UNIX Network Programming, Volume 1, Third Edition, The Sockets Networking API.pdf](https://github.com/user-attachments/files/26326760/UNIX.Network.Programming.Volume.1.Third.Edition.The.Sockets.Networking.API.pdf)
- [RFC 9112 - HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)

## HTTP

- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 9111 - HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111.html)
- [RFC 9112 - HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html)

## Concurrency

- [Video - Concurrency vs Parallelism](https://youtu.be/uGheC_XRNb4?si=YYanqzjBjqIRt9vo)
- [Video - Creation of Threads](https://youtu.be/ROzCbSwrltA?si=2W5EhnIodsWAPbij)

## Linux sockets

- [Linux socket manual](https://man7.org/linux/man-pages/man2/socket.2.html)

## Initial requirements

- [requerimientos-web-cluster.md](https://github.com/user-attachments/files/26326850/requerimientos-web-cluster.md)
