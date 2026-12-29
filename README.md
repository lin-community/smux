# smux

English | [简体中文](README.zh-CN.md)

Pure-Lin stream multiplexing library strictly wire-compatible with [`xtaci/smux`](https://github.com/xtaci/smux) v1 and v2. Requires Lin `>=0.22.0`.

## Features

- **Wire-compatible v1 & v2 framing**: 8-byte header (`ver: U8`, `cmd: U8`, `len: U16 LE`, `sid: U32 LE`) and v2 8-byte `CMD_UPD` payload (`consumed: U32 LE`, `window: U32 LE`).
- **Unified transports (`SmuxTransport`)**: supports `std.net.TcpStream` (`Plain`), `std.tls.Stream` (`Tls`), and pluggable closures (`SmuxCustomTransport`).
- **Flow control & backpressure**: per-stream v2 `CMD_UPD` receive-window accounting with automatic writer blocking and resume.
- **Keepalive & liveness**: periodic `CMD_NOP` heartbeats and idle receive-timeout detection.
- **`std.io` native streams (`SmuxStream`)**: implements `std.io.Reader` and `std.io.Writer`, plus TCP-style half-close (`CloseWrite` / `Close`).
- **Zero external dependencies**: pure Lin, `[pure]` compatible.

## Installation

```toml
[dependencies]
"lin-community/smux" = "0.1.1"
```

## Quick Start

```lin
import smux
import std.io
import std.net

// Wrap an established net.TcpStream, std.tls.Stream, or SmuxCustomTransport
let cfg = smux.SmuxConfig.DefaultV2()
var client = try smux.Client(smux.SmuxTransport.FromTcp(tcpClient), cfg)
defer client.Close()

var stream = try client.OpenStream()
defer stream.Close()

try io.WriteAll[smux.SmuxStream](var stream, b"hello smux")
try stream.CloseWrite()

let reply = try io.ReadAll[smux.SmuxStream](var stream)
```

## License

Apache-2.0
