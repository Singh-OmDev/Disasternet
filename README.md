# DisasterNet

An **offline-first, peer-to-peer (P2P) emergency communication system** built with **Go (`go-libp2p`)** and **React + TypeScript**. DisasterNet enables devices on the same local network (Wi-Fi, mobile hotspot, or Ethernet LAN) to discover each other automatically and exchange messages in real time **without any internet connection or central server**.

> **Demo Video:** [outfile.webm](https://github.com/user-attachments/assets/7940c3cd-d245-44ee-961d-6ce7953df8fa)

![DisasterNet Frontend UI](ui.png)

---

## Table of Contents

- [Why DisasterNet?](#why-disasternet)
- [How It Works & Architecture](#how-it-works--architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Running the Project](#running-the-project)
- [CLI Flags Reference](#cli-flags-reference)
- [HTTP API Reference](#http-api-reference)
- [Known Limitations & Troubleshooting](#known-limitations--troubleshooting)
- [Author](#author)

---

## Why DisasterNet?

During natural disasters, remote expeditions, or infrastructure outages, cellular towers and internet backbones often fail while local Wi-Fi routers, hotspots, or ad-hoc LAN links can still operate. DisasterNet lets rescue teams and civilians communicate across devices on a shared local network with zero external infrastructure.

---

## How It Works & Architecture

```mermaid
flowchart LR
    UI["React UI (Vite :5173)"] -- "GET /messages (2s poll)<br/>POST /send" --> HTTP["HTTP Bridge (:3001)<br/>(--enable-http true)"]
    HTTP <--> Node1["Go Peer Node 1<br/>libp2p Host + GossipSub"]
    CLI1["Terminal Stdin / Stdout<br/>& logs.txt"] <--> Node1
    Node1 <-- "mDNS Discovery (--same_string)<br/>+ libp2p PubSub (chat-room:roomName)" --> Node2["Go Peer Node 2<br/>libp2p Host + GossipSub"]
    Node2 <--> CLI2["Terminal Stdin / Stdout<br/>& logs.txt"]
```

1. **libp2p Host Creation (`internal/p2p/host.go`)**:
   - `CreateHost` initializes a `libp2p.Host` listening on `/ip4/127.0.0.1/tcp/<port>` and outputs its generated Peer ID and multiaddress connection string.
2. **Zero-Config Peer Discovery via mDNS (`internal/p2p/mdns.go`)**:
   - `InitMDNS` starts a `go-libp2p` Multicast DNS (mDNS) discovery service scoped by the `--same_string` rendezvous tag.
   - Any peer on the same LAN using the same `--same_string` is automatically discovered without manual IP entry.
   - To avoid duplicate simultaneous dial attempts, `cmd/disasternet/main.go` compares Peer IDs (`peer.ID > h.ID()`): only the peer with the lexicographically smaller ID initiates `h.Connect(...)`, while the other waits for the incoming connection.
3. **PubSub Chat Rooms (`internal/p2p/pubsub.go`)**:
   - Uses `pubsub.NewGossipSub` and subscribes to the topic `chat-room:<room>`.
   - `ChatRoom.Publish` serializes each message as JSON (`ChatMessage{Message, SenderID, SenderNick}`) and broadcasts it to all connected peers in the topic.
   - `ChatRoom.readLoop` filters out self-echoed messages (`msg.ReceivedFrom == cr.self`) and pushes incoming peer messages onto a buffered channel (`ChatRoomBufSize = 128`).
4. **Message Logging & Console I/O (`cmd/disasternet/main.go`)**:
   - Incoming peer messages are printed to stdout, appended with a local timestamp and sender nickname to `logs.txt`, and stored in an in-memory slice (`MessageArr`, guarded by `sync.Mutex`).
   - Lines typed into the terminal (`os.Stdin`) are published directly to the chat room.
   - On startup, each node publishes an initial greeting (`"Hello from <peerID>"`).
5. **Optional HTTP Bridge & React UI (`frontend/src/App.tsx`)**:
   - Passing `--enable-http true` launches an HTTP server on `:3001` exposing `GET /messages` and `POST /send` with CORS enabled.
   - The React frontend polls `http://localhost:3001/messages` every `2000 ms` and sends user messages via `POST http://localhost:3001/send`.

---

## Tech Stack

| Layer | Technology | Version / Package |
|---|---|---|
| Backend Language | Go | `1.23.3` |
| P2P Networking | go-libp2p | `v0.41.1` |
| PubSub Messaging | go-libp2p-pubsub (GossipSub) | `v0.13.1` |
| Local Discovery | libp2p mDNS (`zeroconf/v2`) | Built into `go-libp2p` |
| Frontend Framework | React + TypeScript | `19.1.0` / `~5.8.3` |
| Build Tool | Vite | `6.3.5` |
| Styling & Icons | Tailwind CSS + `lucide-react` | `3.4.17` (`@tailwindcss/vite` `4.1.7`) / `0.511.0` |

---

## Project Structure

```text
DisasterNet/
├── cmd/
│   ├── disasternet/
│   │   ├── main.go            # Main P2P node: flags, mDNS dialer, PubSub, HTTP API (:3001), stdin loop, logs.txt
│   │   └── logs.txt           # Append-only local message backup log
│   └── node/
│       └── main.go            # Minimal standalone node for manual multiaddr peer connection testing
├── internal/
│   └── p2p/
│       ├── host.go            # libp2p host setup on TCP port
│       ├── mdns.go            # mDNS peer discovery service & notifee channel
│       └── pubsub.go          # ChatRoom abstraction over libp2p GossipSub
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.tsx            # Chat UI, 2s polling of /messages, POST /send
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.tsx
│   ├── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   ├── tsconfig.json
│   └── vite.config.ts
├── go.mod
├── go.sum
├── ui.png                     # Frontend UI screenshot
├── outfile.webm               # Demo video recording
└── README.md
```

---

## Prerequisites

- **Go** `1.23.3` or newer ([golang.org/dl](https://go.dev/dl/))
- **Node.js** (LTS recommended) and **npm**

---

## Running the Project

### 1. Start the first peer node (with HTTP API for the UI)

In your first terminal:

```bash
cd cmd/disasternet
go run main.go --port 9000 --same_string xyz --room myroom --nick Abhi --enable-http true
```

> **Note:** Enable `--enable-http true` on **only one node per machine**, because the HTTP server always binds to port `:3001`.

### 2. Start a second peer node

In a second terminal:

```bash
cd cmd/disasternet
go run main.go --port 9001 --same_string xyz --room myroom --nick Aaradhya
```

- Use a **different** `--port` (for example `9001`, `9002`, etc.) when running multiple nodes on the same machine.
- Use the **exact same** `--same_string` and `--room` across all peers that should discover and chat with each other.
- Once connected, you can type messages directly into either terminal and press `Enter` to broadcast them.

### 3. Start the Frontend UI

In a third terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the URL shown by Vite (by default `http://localhost:5173`) in your browser. Type a message in the input field and click the **Send** button.

#### Other Frontend Scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start Vite development server with HMR |
| `npm run build` | Type-check (`tsc -b`) and build production assets to `frontend/dist` |
| `npm run lint` | Run ESLint across the frontend |
| `npm run preview` | Preview the production Vite build locally |

### Optional: Manual Multiaddr Test Node (`cmd/node`)

The repo also includes a minimal connection test utility in `cmd/node/main.go` that prints a full libp2p multiaddress and optionally dials another peer directly without mDNS:

```bash
# Terminal 1
cd cmd/node
go run main.go --port 9000

# Terminal 2 (paste the printed connection string from Terminal 1)
cd cmd/node
go run main.go --port 9001 --peer-address /ip4/127.0.0.1/tcp/9000/p2p/<PEER_ID>
```

---

## CLI Flags Reference

### `cmd/disasternet/main.go`

| Flag | Type | Default | Description |
|---|---|---|---|
| `--port` | `string` | `""` | TCP port for the libp2p host |
| `--same_string` | `string` | `""` | mDNS rendezvous string; must match across peers to discover one another |
| `--room` | `string` | `"chat-room"` | Chat room name (subscribes to PubSub topic `chat-room:<room>`) |
| `--nick` | `string` | `""` (falls back to `"ABHI"`) | Nickname displayed to peers with sent messages |
| `--enable-http` | `bool` | `false` | Starts the HTTP bridge on `:3001` for the React frontend |

### `cmd/node/main.go`

| Flag | Type | Default | Description |
|---|---|---|---|
| `--port` | `string` | `"9000"` | TCP port for the test host |
| `--peer-address` | `string` | `""` | Full `/ip4/.../tcp/.../p2p/<id>` multiaddr of a peer to dial directly |

---

## HTTP API Reference

When `--enable-http true` is enabled on a node, it exposes two endpoints on `http://localhost:3001` with `Access-Control-Allow-Origin: *`:

### `GET /messages`
Returns the in-memory `MessageArr` slice as a JSON array of strings (or `null` if no messages have been stored yet on that node).

```bash
curl http://localhost:3001/messages
```

### `POST /send`
Publishes a message to the joined PubSub chat room and appends it to `MessageArr`.

```bash
curl -X POST http://localhost:3001/send \
  -H "Content-Type: application/json" \
  -d '{"message": "Need supplies at Sector 4"}'
```

- Returns `200 OK` on success.
- Returns `400 Bad Request` for invalid JSON or an empty `message` field.
- Returns `500 Internal Server Error` if PubSub publish fails.

---

## Known Limitations & Troubleshooting

- **`listen tcp :3001: bind: Only one usage of each socket address...`**:
  Another process (or an already-running DisasterNet node with `--enable-http true`) is occupying port `3001`. On Windows PowerShell, inspect and free it with:
  ```powershell
  netstat -ano | findstr :3001
  Get-Process -Id <PID>
  Stop-Process -Id <PID> -Force
  ```
- **UI shows `"No messages available"` initially**:
  In `cmd/disasternet/main.go`, `MessageArr` starts as a `nil` Go slice, which encodes to JSON `null`. Until the node sends via the HTTP API or receives a message from a peer, `App.tsx` treats `null` as no messages.
- **Same-machine vs. multi-device LAN usage**:
  `internal/p2p/host.go` currently binds to `/ip4/127.0.0.1/tcp/<port>` (loopback). To communicate across separate physical devices over Wi-Fi/LAN, update `127.0.0.1` to `0.0.0.0` in `internal/p2p/host.go` and allow the TCP port + mDNS (UDP `5353`) through your firewall.
- **Terminal vs. UI message display**:
  - Messages typed directly into the Go terminal stdin are published to peers but are not appended to the sender node's `MessageArr`.
  - Messages sent from the React UI are stored as raw text (`msg_post.Message`), whereas incoming peer messages are formatted with timestamp and sender nickname.
  - Clicking the UI Send icon submits messages (pressing `Enter` in the text box does not trigger `sendMessage` yet).

---

## Author

- Built by **[Om Singh](https://github.com/Singh-OmDev)**
