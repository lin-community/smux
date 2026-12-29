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
"lin-community/smux" = "0.1.3"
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

Measured with `lin bench . --samples 5 --time 200ms` on Apple Silicon (`aarch64-macos`, `Lin 0.22.0-rc.1`):

| Benchmark | `0.1.2` Baseline | `0.1.3` Optimized | Speedup | Throughput | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchStreamEcho4KiBCustom` | `18.6 us` (`24.5 KB / 20a`) | `14.5 us` | `1.28x` | `270.1 MB/s` | `8.1 KB` | `4` |
| `BenchUpdPayloadEncodeDecode` | `16.5 ns` (`463.6 MB/s`) | `13.8 ns` | `1.20x` | `552.1 MB/s` | `0 B` | `0` |
| `BenchHeaderEncodeDecode` | `14.6 ns` (`522.1 MB/s`) | `14.5 ns` | `1.01x` | `526.8 MB/s` | `0 B` | `0` |
| `BenchFrameEncodeDecode1KiB` | `416.0 ns` (`2.31 GB/s`) | `419.9 ns` | `0.99x` | `2.29 GB/s` | `1.0 KB` | `2` |

## License

Apache-2.0
