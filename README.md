# tinychat-rs

Minimal, zero-dependency TCP broadcast chat in Rust (`std` only).

- **Server** (`server/`): binds to `0.0.0.0:6000`, accepts multiple clients, and broadcasts fixed 32-byte UTF-8 messages.
- **Client** (`client/`): connects to `127.0.0.1:6000`, sends stdin messages, and receives broadcasts. Type `:quit` to exit.

## Run

Start the server:

```sh
cd server && cargo run
```

Start one or more clients in separate terminals:

```sh
cd client && cargo run
```

## Notes

- Messages are fixed at `32` bytes (longer input is truncated, shorter is zero-padded).
- Client prints incoming messages as raw UTF-8 byte arrays.
- Requires Rust with edition `2024` support.

