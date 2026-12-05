---
title: "Pulling the Mask Off Protocols (Spoiler: It's Usually HTTP)"
description: "Starting from a hasty virtual filesystem experiment, untangling URL schemes, wire protocols, Protobuf, JSON-RPC, and docker.sock."
pubDate: 2026-12-04
tags: [protocols, networking, architecture, learning]
---

I recently threw together a hasty little Python repo (`fial`) as an exercise to expand my understanding of protocols—specifically a toy `fial://` virtual filesystem. Halfway through writing a URL parser that splits `fial://memory/agent1/session1.txt` on slashes, I had a weird crisis of mental models.

I used to think protocols like `ws://` and `https://` were these complex, self-contained engines that magically handled sockets, streaming, and encryption. Then I looked at my `parse_url()` function and thought: *wait... are `ws://` and `https://` really just strings that a client checks like an arg parser?*

Turns out the answer is **half yes**, and the confusion comes from the fact that we casually use the word "protocol" to mean three completely different things.

## The three things hiding behind the word "protocol"

Once you separate these three layers, the whole concept snaps into focus:

### 1. The URL scheme (`https://`, `ws://`, `s3://`, `fial://`)
**Yes, this part really is basically an arg parser.**

The prefix itself doesn't do any networking or magic—it's just a string label (officially a **URI/URL scheme**). When you hand `ws://example.com/chat` to a browser or `fial://memory/agent1/session1.txt` to a Python class, the client reads the string to answer two questions:

1. **Which handler should I dispatch to?** (`https` → HTTP+TLS client, `ws` → WebSocket client, `fial` → `FialFileSystem`)
2. **What are the arguments?** (host, port, path, query—or in `fial`'s case, `type`, `identifier`, `path`)

In fact, plenty of famous `://` schemes aren't network protocols at all:
- `file:///home/user/notes.txt` just calls local OS file APIs.
- `s3://my-bucket/key` is just shorthand parsed by the AWS CLI/SDK, which then talks plain **HTTPS** under the hood.
- `fial://memory/agent1/session1.txt` just routes to a local storage backend.

### 2. The wire protocol (HTTP, TLS, WebSocket, TCP)
This is where the "complex streaming, sockets, and handshakes" live—**but a protocol itself still isn't a running program.** It's a **rulebook** (usually an RFC) describing the exact bytes two separate programs send back and forth when they don't share memory:

- **TCP** rules: break data into packets, number them, acknowledge receipt, resend what gets dropped.
- **TLS** rules (the `s` in `https://` and `wss://`): exchange certificates and keys in a specific handshake order so the bytes are encrypted.
- **HTTP** rules: client sends text like `GET /page HTTP/1.1\r\nHost: example.com\r\n\r\n`, server replies `HTTP/1.1 200 OK...`, request done.
- **WebSocket** rules: start with a normal HTTP request that says `Upgrade: websocket`; once the server agrees, stop speaking HTTP and switch to sending framed messages in both directions over that same open socket.

### 3. The implementation (Chrome, `curl`, `FialFileSystem`)
This is the actual code that parses the URL string and then opens sockets, runs the encryption/framing state machine, or reads from disk according to the rulebook.

| Layer | Example | What it actually is |
| :--- | :--- | :--- |
| **URL Scheme** | `ws://`, `https://`, `fial://` | A **string prefix** (arg-parser / dispatch key) |
| **Protocol** | HTTP, WebSocket, TCP | A **rulebook** for what bytes mean and what order they go in |
| **Implementation** | Chrome, `curl`, `FialFileSystem` | The **code** that parses the string and actually does the work |

## What makes a virtual filesystem a *real* protocol?

Inside a single Python process, there is no wire protocol—just a URL scheme plus an **interface contract** (`read`, `write`, `list`, `stat`) and a pluggable backend (the same pattern Python's `fsspec` uses for `s3://`, `gcs://`, and `memory://`).

It becomes a true **VFS wire protocol** (like **9P**, **SFTP**, **NFS**, or **FUSE**) the moment the client and server live in separate processes or on separate machines. Then the split looks like this:

- **The protocol (spec):** Path addressing, message framing over a transport, verbs (`READ`, `WRITE`, `LIST`, `STAT`, `DELETE`, maybe `WATCH`), statefulness (stateless offsets like S3 vs. open file handles like SFTP/9P), standard error codes (`NOT_FOUND`, `IS_DIR`, `CONFLICT`), and auth.
- **The implementation (code):**
  - A **server** that listens on a socket, decodes requests, checks auth, and translates verbs into real backend operations (disk, S3, Postgres).
  - A **client/SDK** that parses `fial://...`, manages connections/retries, and speaks the wire spec.
  - Optionally, a **FUSE driver**—which is the missing piece if you ever want standard Unix tools like `ls`, `grep`, or `wc` to work on your virtual filesystem. Standard `grep` has no idea what `fial://` means; it only speaks OS file syscalls (`open`, `read`, `readdir`). A FUSE daemon mounts your VFS at `/mnt/fial/`, translates kernel syscalls into your protocol requests, and hands the bytes back.

## The Scooby-Doo reveal: it was Old Man HTTP all along

Once you see this separation, you start noticing a hilarious pattern across modern software. Pull the mask off half the "protocols" people talk about, and it's just **HTTP** underneath:

- `s3://` → pulls off mask → **HTTP** (REST calls over HTTPS)
- **gRPC** → pulls off mask → **HTTP/2** (protobuf bytes riding inside HTTP/2 streams)
- **GraphQL** → pulls off mask → **HTTP** (`POST /graphql` with JSON)
- **WebSocket (`ws://`)** → pulls off mask → starts as an **HTTP** request (`Upgrade: websocket`) before ditching it
- **WebDAV** (an actual network virtual filesystem!) → pulls off mask → **HTTP** with extra verbs (`PROPFIND`, `MKCOL`)
- **Netflix / YouTube streaming (HLS/DASH)** → pulls off mask → **HTTP** (downloading tiny chunk files in a loop)
- **Docker `pull`** → pulls off mask → **HTTP**
- **Remote MCP** → pulls off mask → **HTTP** (JSON-RPC over HTTP/SSE)
- **DoH (DNS over HTTPS)** → pulls off mask → **HTTP**

Everyone hides behind HTTP for pragmatic reasons: corporate firewalls block random ports but almost always leave **port 443** open; you get TLS, load balancers, CDNs, caching, compression, auth headers, and `curl` for free; and every language already has a battle-tested HTTP stack.

And if you pull off *one more* mask:
- **HTTP/1.1, HTTP/2, SSH, SFTP, Postgres, Redis** → underneath, it's all **TCP** (a reliable stream of bytes).
- **HTTP/3, DNS, WebRTC, multiplayer games** → underneath, it's all **UDP** (fire-and-forget packets).

## Clearing up three fuzzy neighbors

With that stack in mind, three things that used to feel fuzzy fall right into place:

### Protocol Buffers (Protobuf)
Despite the name, **Protobuf is not a protocol.** It doesn't open sockets or define how two machines converse. It's purely a **serialization format**—a compact, schema-driven binary replacement for JSON. You write a `.proto` schema, generate code, and pack/unpack structs into bytes. It's just the letter inside the envelope.

### JSON-RPC
Where Protobuf only defines *how to encode data*, **JSON-RPC** defines *how to call a function remotely and match the reply*:

```json
// Request
{"jsonrpc": "2.0", "id": 1, "method": "read", "params": {"url": "fial://memory/agent1/session1.txt"}}

// Response
{"jsonrpc": "2.0", "id": 1, "result": "This is test content..."}
```

The neat part is that JSON-RPC is **transport-agnostic**. You can send those JSON blobs over HTTP, over WebSockets, or over local `stdin`/`stdout` pipes between two processes—which is how VS Code's Language Server Protocol (LSP) and local MCP servers work without touching the network at all.

The clean pairing:
- **JSON** ↔ **Protobuf** *(payload format)*
- **JSON-RPC** ↔ **gRPC** *(RPC protocol: JSON over anything vs. Protobuf over HTTP/2)*

### `docker.sock` (the reverse Scooby-Doo reveal)
`/var/run/docker.sock` is a **Unix Domain Socket**—a special file on disk that acts like a private, local-only byte pipe between processes on the same machine (no IP address, no network card, permissions handled by standard Linux file permissions).

When you run `docker ps`, the Docker CLI connects to `/var/run/docker.sock` and... **speaks plain HTTP over it.** You can literally hit it with `curl`:

```bash
curl --unix-socket /var/run/docker.sock http://localhost/containers/json
```

Earlier we saw different protocols hiding on top of **HTTP over TCP**. `docker.sock` flips it: plain **HTTP running over a local Unix socket instead of TCP**. It's the clearest proof that HTTP really is just a rulebook for bytes—it doesn't even need a network.

## The whole stack in one table

| Layer | Job | Examples |
| :--- | :--- | :--- |
| **Payload Format** | Turn data into bytes | JSON, **Protobuf**, plain text |
| **Application / RPC Protocol** | Conversation rules (requests, responses, errors) | HTTP, **JSON-RPC**, gRPC, WebSocket |
| **Transport** | Move raw bytes from A to B | TCP, UDP, **Unix Socket (`docker.sock`)**, `stdin`/`stdout` |
