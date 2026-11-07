Confab has a desktop app, a relay for what Google's API doesn't carry, and a local stand-in for Google used in development.

```mermaid
flowchart LR
  app["Confab desktop app"]
  relay["Relay"]
  google["Google APIs"]
  pubsub["Cloud Pub/Sub"]
  app -->|"Chat, Calendar, Tasks, Meet, Drive"| google
  app <-->|"typing, presence, receipts, drafts"| relay
  google -->|"Workspace Events"| pubsub
  pubsub -->|"new messages and reactions"| relay
  relay -->|"checks identity and membership"| google
```

## The parts

| Part | Language | What it does |
| --- | --- | --- |
| `apps/desktop/src-tauri` | Rust | Sign-in, token storage, Google API calls, local cache and search |
| `apps/desktop/src` | React 19, TypeScript | The interface |
| `services/relay` | Rust | WebSocket relay, event delivery and Workspace Events subscriptions |
| `services/google-twin` | Rust | Local stand-in for Google's sign-in, Chat and related APIs |
| `crates/prism-proto` | Rust | Types shared by all of the above |

## How a message arrives

1. Someone sends a message in Google Chat.
2. Google publishes a Workspace Event to your Pub/Sub topic.
3. The relay picks it up, removes duplicates and sends it to everyone subscribed to that space.
4. The app updates the conversation.

The twin can follow the same path through a Pub/Sub emulator, so development matches production closely.

## Two ways to run the interface

The interface talks to a small bridge with interchangeable implementations:

| Bridge | Used for |
| --- | --- |
| Desktop | The Tauri app, where the Rust core holds tokens and calls Google |
| Browser | Development in a browser, going straight to the twin and relay |
| Mock | Sample data in memory, with no services at all |

## Why some names say Prism

Confab was first called Prism. The bundle ID `co.prism.desktop`, keychain entries, the Drive file `prism-notes.json`, `PRISM_*` variables and crate names keep that name, because changing them would sign everyone out and orphan their notes.

## Full reference

[docs/ARCHITECTURE.md](https://github.com/arunjayakumar01/confab/blob/main/docs/ARCHITECTURE.md) has every API call, the relay protocol, all app commands and the design notes.
