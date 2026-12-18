# c-tui-chat

A multi-user **TCP chat in C**: a multithreaded server and a terminal client with an **ncurses** interface.

> **Status: working prototype.** Public broadcast, private messages and user listing work. Channel creation and authentication are not finished (see [Known gaps](#known-gaps)).

## Features

**Server** (`server/`)
- One thread per client (`pthread`), plus an accept thread and an idle-timeout thread.
- Shared client and chat tables protected by mutexes.
- Limits: 250 clients, 100 chats, 1024-byte messages, idle timeout 3600 s, default port **8008**.
- Text protocol with typed messages: authentication request, private message, channel message, broadcast, create/join/leave channel, list users, heartbeat, clean disconnect.
- Handles: broadcast, private message, user list, heartbeat, leave chat, disconnect.

**Client** (`client/`)
- ncurses TUI with separate windows: messages, input, channels, private chats, users, status.
- Separate threads for network reception, UI and heartbeat.
- Commands: `/help`, `/quit`, `/chat`, `/join <channel_id>`, `/create_channel <name>`, `/leave_channel`.

## Build and run

Requires `gcc`, `make`, `libncurses-dev`.

```bash
sudo apt install build-essential libncurses-dev
make                 # builds bin/server and bin/client
./bin/server         # terminal 1 (listens on 0.0.0.0:8008)
./bin/client         # terminal 2+ (connects to 127.0.0.1:8008)
```

The server address and port are compiled in (`client/main.c`, `include/chat.h`): edit them to chat across machines.

## Layout

```
client/    main.c, client.c (network + parsing), interface.c (ncurses)
server/    main.c, server.c (accept, per-client handler, timeouts)
include/   chat.h (types, limits, message enums), client.h, server.h
```

## Known gaps

- `MSG_AUTH_REQ`: authentication is a TODO on the server.
- `MSG_CREATE_CHANNEL` and `MSG_JOIN_CHANNEL`: the client sends them, the server does not handle them yet.
- No encryption (plain TCP).
- Address and port are not configurable from the command line.
