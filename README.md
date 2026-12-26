# Multi-Platform Bot

A NestJS + TypeScript backend for building chat bots across multiple messaging platforms behind one event-driven core. The WeChat integration is implemented end-to-end; iMessage (via BlueBubbles) is scaffolded as the next platform module.

## How it works

Each platform lives in its own NestJS module under `src/platform/` and talks to the rest of the system through events, so bot logic stays decoupled from any single platform's protocol:

- **WeChat** (`src/platform/wechat/`) — connects to a [WeChatFerry](https://github.com/lich0821/WeChatFerry) endpoint over NNG sockets (`@rustup/nng`), exchanging protobuf-encoded requests/responses. Inbound messages are decoded and re-emitted as `wechat.messageReceived` events; outbound commands are dispatched through a typed `wechat.messageCreated` command list with promise-based resolve/reject.
- **iMessage** (`src/platform/imessage/`) — module scaffold with BlueBubbles connection settings validated in the env schema; service implementation in progress.
- **Chat / Media / User** (`src/platform/chat|media|user/`) — shared domain modules (entities, schemas, interfaces) that platform adapters map onto.

Configuration is validated at startup with a Zod schema (`src/config/env.schema.ts`) wired into Nest's `ConfigModule`, and cross-module communication uses `@nestjs/event-emitter`.

## WeChat capabilities

Implemented in `WechatService`:

- Start/stop message listening, login check, self wxid and user info
- Send text (with @-mentions), rich text, and pat messages; forward and revoke messages
- Contacts, message types, and local database/table introspection
- Audio message retrieval and attachment download
- Friend-request acceptance and transfer receipt
- Group member add / remove / invite, Moments refresh

## Tech stack

- **Runtime:** Node.js, TypeScript (ESM), NestJS 12
- **Messaging:** NNG sockets, Protocol Buffers (WeChatFerry `wcf` schema)
- **Validation:** Zod
- **Tooling:** pnpm, Vitest (unit + e2e), oxlint, Prettier

## Getting started

Prerequisites: Node.js, pnpm, and a running WeChatFerry endpoint reachable over TCP.

```bash
pnpm install
```

Create a `.env` file (validated against `src/config/env.schema.ts`):

```bash
PORT=3000
WECHAT_HOST=<wechatferry-host>
WECHAT_CMD_PORT=<command-port>
WECHAT_MSG_PORT=<message-port>
BLUEBUBBLES_HOST=<bluebubbles-host>
BLUEBUBBLES_PORT=<bluebubbles-port>
BLUEBUBBLES_PASSWORD=<bluebubbles-password>
```

Run it:

```bash
pnpm run start:dev   # watch mode
pnpm run build && pnpm run start:prod
```

## Scripts

| Command | Description |
| --- | --- |
| `pnpm run start:dev` | Start in watch mode |
| `pnpm run build` | Compile to `dist/` |
| `pnpm run start:prod` | Run the compiled build |
| `pnpm run test` | Unit tests (Vitest) |
| `pnpm run test:e2e` | End-to-end tests |
| `pnpm run test:cov` | Test coverage |
| `pnpm run lint` | Type-aware linting with oxlint |
| `pnpm run format` | Format with Prettier |

## Project structure

```text
src/
├── config/            # Zod env schema
├── platform/
│   ├── wechat/        # WeChatFerry adapter, service, events, protobuf schema
│   ├── imessage/      # iMessage module (BlueBubbles, in progress)
│   ├── chat/          # Shared chat domain
│   ├── media/         # Shared media domain
│   └── user/          # Shared user domain
├── app.module.ts
└── main.ts
test/                  # e2e specs
```

## License

See [LICENSE](LICENSE).
