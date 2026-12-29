# smux

[English](README.md) | 简体中文

纯 Lin 实现的流多路复用协议库，线格式严格兼容 [`xtaci/smux`](https://github.com/xtaci/smux) v1 与 v2。要求 Lin `>=0.22.0`。

## 特性

- **严格兼容 v1 与 v2 线格式**：8 字节帧头（`ver: U8`、`cmd: U8`、`len: U16 LE`、`sid: U32 LE`）与 v2 的 8 字节 `CMD_UPD` 载荷（`consumed: U32 LE`、`window: U32 LE`），100% 零 `unsafe` 可移植小端编解码与无溢出边界校验。
- **统一传输抽象（`SmuxTransport`）**：支持 `std.net.TcpStream`（`Plain`）、`std.tls.Stream`（`Tls`）与可插拔闭包（`SmuxCustomTransport`）。
- **流控与背压**：按流统计 v2 `CMD_UPD` 接收窗口，自动触发写入阻塞与恢复。
- **保活与存活性检测**：周期性 `CMD_NOP` 心跳与空闲接收超时检测。
- **`std.io` 原生流接口（`SmuxStream`）**：实现 `std.io.Reader` 与 `std.io.Writer`，支持 TCP 风格半关闭（`CloseWrite` / `Close`）。
- **零外部依赖与零 `unsafe`**：100% 纯安全 Lin，兼容 `[pure]`。

## 安装

```toml
[dependencies]
"lin-community/smux" = "0.1.3"
```

## 快速开始

```lin
import smux
import std.io
import std.net

// 封装已建立的 net.TcpStream、std.tls.Stream 或 SmuxCustomTransport
let cfg = smux.SmuxConfig.DefaultV2()
var client = try smux.Client(smux.SmuxTransport.FromTcp(tcpClient), cfg)
defer client.Close()

var stream = try client.OpenStream()
defer stream.Close()

try io.WriteAll[smux.SmuxStream](var stream, b"hello smux")
try stream.CloseWrite()

let reply = try io.ReadAll[smux.SmuxStream](var stream)
```

## 性能基准

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`）下使用 `lin bench . --samples 5 --time 200ms` 实测：

| 基准项 | `0.1.2` 基线 | `0.1.3` 优化后 | 加速比 | 吞吐量 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchStreamEcho4KiBCustom` | `18.6 us`（`24.5 KB / 20a`） | `14.5 us` | `1.28x` | `270.1 MB/s` | `8.1 KB` | `4` |
| `BenchUpdPayloadEncodeDecode` | `16.5 ns`（`463.6 MB/s`） | `13.8 ns` | `1.20x` | `552.1 MB/s` | `0 B` | `0` |
| `BenchHeaderEncodeDecode` | `14.6 ns`（`522.1 MB/s`） | `14.5 ns` | `1.01x` | `526.8 MB/s` | `0 B` | `0` |
| `BenchFrameEncodeDecode1KiB` | `416.0 ns`（`2.31 GB/s`） | `419.9 ns` | `0.99x` | `2.29 GB/s` | `1.0 KB` | `2` |

## 许可证

Apache-2.0
