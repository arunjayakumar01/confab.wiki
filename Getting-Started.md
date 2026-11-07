You can run Confab without a Google account. The project includes a local stand-in for Google, called the twin, with a made-up team already in it.

## What you need

- [Rust](https://rustup.rs)
- [Node](https://nodejs.org)
- [pnpm](https://pnpm.io)
- The Tauri CLI, only for the desktop app: `cargo install tauri-cli --version "^2"`

## Get the code

```bash
git clone https://github.com/arunjayakumar01/confab.git
```

```bash
cd confab && pnpm -C apps/desktop install
```

## Option 1: sample data in the browser

This is the quickest look. No other services run, and everything stays in memory.

```bash
pnpm -C apps/desktop dev:mock
```

Open <http://localhost:1430>.

## Option 2: the full stack on your machine

Start each of these in its own terminal:

```bash
make twin
```

```bash
make relay
```

```bash
make desktop
```

The twin runs on port 8081 and the relay on port 8080. Use `make web` instead of `make desktop` to run the interface in a browser on port 1420.

## Two users side by side

Build and start the desktop app once, then run a second copy under its own profile to watch typing, receipts and presence between two people:

```bash
make desktop-b
```

## Containers

To run the twin, the relay and a local Pub/Sub emulator in containers:

```bash
docker compose up
```

## Run the checks

```bash
make check
```

Next: [[Connect Your Workspace]]
