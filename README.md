# Rust Short Links

Short links and QR codes that you can redirect later, with click counts. One small Rust program with a web dashboard and sign-in.

![A short link with its QR code and clicks per day](/docs/links.jpg)

## What it does

- Makes short links with a name you choose, like `go.example.com/go/menu`, or a random one.
- Makes a QR code for each link: PNG for screens, SVG for print.
- Can send people to a new address later, so printed codes keep working.
- Counts clicks per day, QR scans, devices and the websites people came from.
- Can pause a link or end it on a certain day.
- Exports the list as a spreadsheet.

It is inspired by Dub and written from scratch. Set `site` under `[server]` in `client.toml` to the public address **before** printing a QR code, because the address is part of the code.

## Know the limits

- It counts clicks, not people, and it doesn't show countries. Only daily totals are stored, never who clicked.
- Printed codes stop working if this program is offline or the domain expires.
- Clicks are saved every 3 seconds, so a power cut can lose the last few.
- All short links on one installation share one address.

## Run it on Windows

You need [Rust](https://rustup.rs) and nothing else. The first build downloads the right toolchain and takes a few minutes.

```powershell
cargo run --release
```

Open <http://127.0.0.1:8080> and create the admin account.

## Run it on Linux

The Linux build has not been tested yet. It needs a C compiler, `pkg-config` and the OpenSSL headers.

```sh
RUSTUP_TOOLCHAIN=stable cargo run --release
```

## Set it up for a client

1. Copy this repository.
2. Edit `client.toml`: name, colours, time zone, and which apps are on.
3. Replace `branding/logo.svg`.
4. Start it and create the admin account **before** the site is reachable from the internet. Until then, the first visitor could create it.
5. Put it behind a web server that provides HTTPS, pass on the original `Host` header, and set `secure_cookies = true`.

Back up the `data` folder while the program is stopped. It holds everything.

## Test it

```powershell
cargo test
```

The tests start the real server on a free port and use it like a browser would.

## More apps

This project is made from [rust-client-starter](https://github.com/txrunx/rust-client-starter), which has all apps together in one dashboard.
