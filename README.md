# smux

English | [简体中文](README.zh-CN.md)

Pure-Lin stream multiplexing library strictly wire-compatible with [`xtaci/smux`](https://github.com/xtaci/smux) v1 and v2. Requires Lin `>=0.22.0`.

## Features

- **Wire-compatible v1 & v2 framing**: 8-byte header (`ver: U8`, `cmd: U8`, `len: U16 LE`, `sid: U32 LE`) and v2 8-byte `CMD_UPD` payload (`consumed: U32 LE`, `window: U32 LE`).
- **Unified transports (`SmuxTransport`)**: supports `std.net.TcpStream` (`Plain`), `std.tls.Stream` (`Tls`), and pluggable closures (`SmuxCustomTransport`).
- **Flow control & backpressure**: per-stream v2 `CMD_UPD` receive-window accounting with automatic writer blocking and resume.
- **Keepalive & liveness**: periodic `CMD_NOP` heartbeats and idle receive-timeout detection.
- **`std.io` native streams (`SmuxStream`)**: implements `std.io.Reader` and `std.io.Writer`, plus TCP-style half-close (`CloseWrite` / `Close`).
- **Zero external dependencies & `0 unsafe`**: 100% pure safe Lin, `[pure]` compatible.

## Installation

```toml
[dependencies]
"lin-community/smux" = "0.1.5"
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

## Benchmarks

Measured with `lin bench --opt speed --time 100ms --samples 5 .` on Apple Silicon (`aarch64-macos`, `Lin 0.22.0`):

| Benchmark | `0.1.5` Median | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: |
| `BenchStreamEcho4KiBCustom` | **`13.0 us`** | `299.3 MB/s` | `8.1 KB` | `5` |
| `BenchUpdPayloadEncodeDecode` | **`15.4 ns`** | `494.1 MB/s` | **`0 B`** | **`0`** |
| `BenchHeaderEncodeDecode` | **`15.5 ns`** | `493.8 MB/s` | **`0 B`** | **`0`** |
| `BenchFrameEncodeDecode1KiB` | **`424.4 ns`** | `2.26 GB/s` | `1.0 KB` | `2` |

## License

Apache-2.0
