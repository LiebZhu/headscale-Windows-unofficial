# headscale for Windows (unofficial build)

**Unofficial, self-compiled Windows build of [headscale](https://github.com/juanfont/headscale) — the open-source, self-hosted implementation of the Tailscale control server.**

Headscale upstream does not publish Windows binaries (its release targets are `linux_amd64`, `linux_arm64`, `darwin_amd64`, `darwin_arm64`, `freebsd_amd64`). This repository provides a Windows `amd64` binary built directly from an unmodified upstream release tag, with no patches, so you can run a headscale coordination server on Windows.

> **Not affiliated with or endorsed by the headscale or Tailscale projects.**
> Upstream does not test or support Windows. Use at your own risk, and prefer [official releases](https://github.com/juanfont/headscale/releases) on Linux/macOS/FreeBSD.

## What's in here

| | |
|---|---|
| Headscale version | `v0.29.9` |
| Upstream commit | `22e4ee9a40b2d2a2ed2c189c10465fbf2b197323` |
| Go toolchain | `go1.27.5 windows/amd64` |
| Build flags | `CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath` |
| Patches applied | **none** — stock upstream source |
| Architecture | `windows/amd64` |
| SHA256 | `957e59f2fdfb8daad3c47da597bf956ceee8e689f7b530e701b43609d02d14dd` |

The binary is statically linked. It needs no MinGW/MSVC toolchain, no Visual C++ redistributable, and no CGO — headscale's SQLite driver is pure Go.

## Download and verify

Grab the `.exe` from [Releases](../../releases), then verify it:

```powershell
Get-FileHash .\headscale_v0.29.9_windows_amd64.exe -Algorithm SHA256
# or
certutil -hashfile headscale_v0.29.9_windows_amd64.exe SHA256
```

Compare against `SHA256.txt` in this repository before running it.

## Quick start

```powershell
# 1. Put the exe and a config next to each other, e.g. C:\headscale\
# 2. Start the server
.\headscale_v0.29.9_windows_amd64.exe serve -c .\config.yaml

# 3. In another terminal, create a user and a pre-auth key
.\headscale_v0.29.9_windows_amd64.exe users create myuser -c .\config.yaml
.\headscale_v0.29.9_windows_amd64.exe preauthkeys create --user 1 --reusable --expiration 24h -c .\config.yaml
```

Point a client at it:

```powershell
tailscale up --login-server http://<your-server>:8080 --authkey <key>
```

A minimal working config is included as [`config-windows-example.yaml`](./config-windows-example.yaml).

## Windows-specific notes

- **`unix_socket` must be changed.** The upstream default is `/var/run/headscale/headscale.sock`, which does not exist on Windows and makes startup fail with:
  `setting up unix socket: creating directory failed with permission error: \var\run\headscale`
  Use a relative name (`headscale.sock`) or a full Windows path (`D:/headscale/headscale.sock`).
- The CLI talks to the server over a Windows Unix domain socket (AF_UNIX, Windows 10 1803+), so no extra configuration is needed once the path above is fixed.
- Absolute paths such as `D:\headscale\db.sqlite` or `D:/headscale/db.sqlite` work as expected for `database.sqlite.path` and `noise.private_key_path`.
- headscale does not ship a Windows service wrapper. To run it unattended, use [NSSM](https://nssm.cc/) or Task Scheduler.
- If you expose it beyond localhost, terminate TLS in front of it (reverse proxy) or configure `tls_cert_path` / `tls_key_path` directly.

## Verified on Windows

Built and smoke-tested on Windows (`windows/amd64`, Go 1.27.5):

- `version` / `configtest` — OK
- Server startup; `/health` → `{"status":"pass"}`, `/key`, `/windows` registration page, metrics endpoint — OK
- CLI over the Windows Unix socket (`users`, `nodes`, `preauthkeys`) — OK
- Real Tailscale client registration end to end (`/machine/register` → `/ts2021` upgrade → `/machine/map`), node allocated `100.64.0.1`, reported `Running` / `online` — OK
- Embedded DERP with TLS: STUN listener on UDP 3478, `/derp` upgrade response — OK

Not tested: OIDC login flows, Let's Encrypt automatic certificates, PostgreSQL backend, large tailnets, subnet routers / exit nodes across mixed OSes.

## Build it yourself

Requires Go 1.27.5+ (see `go.mod` upstream) and Git:

```powershell
git clone --depth 1 --branch v0.29.9 https://github.com/juanfont/headscale.git
cd headscale
$env:CGO_ENABLED = "0"
$env:GOOS = "windows"
$env:GOARCH = "amd64"
go build -trimpath -o headscale.exe ./cmd/headscale
```

Bump `--branch` to build a newer tag. Nothing else needs to change.

## License

Headscale itself is licensed under **BSD-3-Clause** by Juan Font and contributors ([upstream license](https://github.com/juanfont/headscale/blob/main/LICENSE)). This repository redistributes an unmodified build of that software, so the same license applies to the binary.

The build instructions and documentation in this repository are provided under the same terms, with the disclaimer above that this is an unofficial build with no warranty of any kind.
