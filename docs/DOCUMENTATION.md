# git-trace2-collector 详细文档

## 目录

- [项目概述](#项目概述)
- [架构设计](#架构设计)
- [系统要求](#系统要求)
- [编译与安装](#编译与安装)
- [配置详解](#配置详解)
  - [Receiver 配置](#receiver-配置)
  - [Exporter 配置](#exporter-配置)
  - [Processor 配置](#processor-配置)
  - [Service 配置](#service-配置)
- [运行指南](#运行指南)
- [Git Trace2 集成](#git-trace2-集成)
- [平台支持](#平台支持)
- [组件说明](#组件说明)
- [排障指南](#排障指南)
- [开发指南](#开发指南)

---

## 项目概述

`git-trace2-collector` 是一个基于 [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) 框架构建的自定义发行版，专门用于收集 [Git Trace2](https://github.blog/2023-10-16-measuring-git-performance-with-opentelemetry/) 遥测数据，并将其导出到可观测性后端。

### 核心功能

- **接收**：通过 Unix 域套接字 (Unix Domain Socket) 接收 Git Trace2 事件数据
- **处理**：利用 OpenTelemetry 的 processor 管道对 trace 数据进行批处理等操作
- **导出**：将处理后的 trace 数据发送到多种可观测性后端

### 支持的后端

| 后端 | Exporter 名称 | 说明 |
|------|--------------|------|
| 阿里云 SLS | `alibabacloud_logservice/traces` | 阿里云日志服务 Trace 功能 |
| Azure Monitor | `azuremonitorexporter` | Microsoft Application Insights |
| OTLP 端点 | `otlpexporter` | 任何兼容 OpenTelemetry Protocol 的后端（如 Jaeger、Grafana Tempo） |
| 日志输出 | `logging` | 标准输出/文件日志，适用于本地调试 |

---

## 架构设计

```
┌─────────────────────────────────────────────────────┐
│                 git-trace2-collector                 │
│                                                     │
│  ┌──────────────┐   ┌────────────┐   ┌───────────┐  │
│  │  Receivers    │──▶│ Processors │──▶│ Exporters │  │
│  │              │   │            │   │           │  │
│  │ trace2receiver│   │ batch      │   │ logging   │  │
│  │ otlpreceiver │   │            │   │ otlp      │  │
│  │              │   │            │   │ alibaba   │  │
│  │              │   │            │   │ azure     │  │
│  └──────────────┘   └────────────┘   └───────────┘  │
│                                                     │
└─────────────────────────────────────────────────────┘
         ▲
         │ Unix Domain Socket
         │
   ┌─────┴─────┐
   │  Git 客户端 │  (GIT_TRACE2_EVENT=af_unix:/path/to/socket)
   └───────────┘
```

### 数据流

1. Git 客户端通过 `GIT_TRACE2_EVENT` 环境变量将 Trace2 事件写入 Unix 域套接字
2. `trace2receiver` 监听套接字，解析 Trace2 JSON 事件流
3. 事件被转换为 OpenTelemetry Span 格式
4. Processor（如 `batchprocessor`）对数据进行批处理
5. Exporter 将处理后的 span 发送到配置的后端

### 代码结构

```
git-trace2-collector/
├── main.go              # 程序入口，初始化 collector
├── main_others.go       # 非 Windows 平台的 run 实现
├── main_windows.go      # Windows 平台的 run 实现（支持 Windows 服务）
├── components.go        # 注册所有 receiver/processor/exporter/connector 组件
├── components_test.go   # 组件配置验证测试
├── go.mod               # Go 模块依赖定义
├── go.sum               # 依赖校验和
├── Makefile             # 构建脚本
├── README.md            # 项目简介
├── LICENSE              # MIT 许可证
└── .gitignore           # Git 忽略文件
```

> **注意：** 所有 `.go` 源文件均由 `go.opentelemetry.io/collector/cmd/builder` 自动生成。

---

## 系统要求

| 依赖项 | 最低版本 | 说明 |
|--------|---------|------|
| Go | 1.20+ | 编译所需 |
| Git | 2.x | 生成 Trace2 数据所需（Git 2.38+ 原生支持 Trace2 af_unix） |
| 操作系统 | Linux / macOS / Windows | 跨平台支持 |

---

## 编译与安装

### 编译

```bash
# 克隆仓库
git clone <repository-url>
cd git-trace2-collector

# 下载依赖
go mod download

# 编译
make
# 或直接使用 go build
go build -o git-trace2-collector
```

编译成功后，当前目录会生成 `git-trace2-collector` 可执行文件。

### 验证编译

```bash
# 查看版本信息
./git-trace2-collector --version
```

### 运行测试

```bash
go test ./... -v
```

测试内容：验证所有注册组件（Receiver、Processor、Exporter、Connector、Extension）的工厂方法和默认配置结构是否有效。

---

## 配置详解

配置文件使用 YAML 格式，遵循 [OpenTelemetry Collector 配置规范](https://opentelemetry.io/docs/collector/configuration/)。

### 完整配置示例

```yaml
receivers:
  # Git Trace2 接收器
  trace2receiver:
    socket: "/usr/local/my-collector/trace2.socket"

  # OTLP 接收器（可选，用于接收其他 OTLP 数据）
  otlp:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"
      http:
        endpoint: "0.0.0.0:4318"

processors:
  # 批处理器，合并多个 span 后批量发送
  batch:
    timeout: 5s
    send_batch_size: 1024

exporters:
  # 日志输出（调试用）
  logging:
    verbosity: detailed   # basic, normal, detailed

  # 阿里云 SLS
  alibabacloud_logservice/traces:
    endpoint: "cn-hangzhou.log.aliyuncs.com"
    project: "your-project-name"
    logstore: "your-logstore-name"
    access_key_id: "your-access-key-id"
    access_key_secret: "your-access-key-secret"

  # Azure Monitor
  azuremonitor:
    connection_string: "InstrumentationKey=your-key"

  # OTLP 导出器
  otlp:
    endpoint: "localhost:4317"
    tls:
      insecure: true

service:
  telemetry:
    logs:
      level: "DEBUG"     # "INFO", "WARN", "ERROR", "DEBUG"
  pipelines:
    traces:
      receivers: [trace2receiver]
      processors: [batch]
      exporters: [logging, alibabacloud_logservice/traces]
```

### Receiver 配置

#### trace2receiver

Git Trace2 数据接收器，通过 Unix 域套接字接收数据。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `socket` | string | 是 | Unix 域套接字路径 |

```yaml
receivers:
  trace2receiver:
    socket: "/var/run/trace2.socket"
```

**重要提示：**
- 套接字所在的目录必须存在且应用有写入权限
- 如果套接字文件已存在，collector 会先删除后重建
- 建议使用绝对路径

#### otlpreceiver

标准 OpenTelemetry Protocol 接收器，支持 gRPC 和 HTTP 协议。

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: "0.0.0.0:4317"
      http:
        endpoint: "0.0.0.0:4318"
```

### Exporter 配置

#### logging（日志导出器）

将 trace 数据输出到标准输出，适合本地调试。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `verbosity` | string | `normal` | 日志详细程度：`basic`、`normal`、`detailed` |

```yaml
exporters:
  logging:
    verbosity: detailed
```

#### alibabacloud_logservice（阿里云 SLS）

将 trace 数据推送到阿里云日志服务的 Trace 功能。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `endpoint` | string | 是 | SLS 服务端点，例如 `cn-hangzhou.log.aliyuncs.com` |
| `project` | string | 是 | SLS 项目名称 |
| `logstore` | string | 是 | SLS Logstore 名称 |
| `access_key_id` | string | 是 | 阿里云 AccessKey ID |
| `access_key_secret` | string | 是 | 阿里云 AccessKey Secret |

```yaml
exporters:
  alibabacloud_logservice/traces:
    endpoint: "cn-hangzhou.log.aliyuncs.com"
    project: "my-project"
    logstore: "my-logstore"
    access_key_id: "LTAI..."
    access_key_secret: "..."
```

**阿里云 SLS 端点列表：**

| 地域 | 端点 |
|------|------|
| 华东1（杭州） | `cn-hangzhou.log.aliyuncs.com` |
| 华东2（上海） | `cn-shanghai.log.aliyuncs.com` |
| 华北2（北京） | `cn-beijing.log.aliyuncs.com` |
| 华南1（深圳） | `cn-shenzhen.log.aliyuncs.com` |

完整列表请参阅 [阿里云 SLS 文档](https://help.aliyun.com/document_detail/29008.html)。

#### azuremonitorexporter（Azure Monitor）

将 trace 数据发送到 Azure Application Insights。

```yaml
exporters:
  azuremonitor:
    connection_string: "InstrumentationKey=00000000-0000-0000-0000-000000000000"
```

#### otlpexporter（OTLP 导出器）

将 trace 数据通过 OTLP 协议发送到任意兼容后端。

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `endpoint` | string | 是 | OTLP 接收端地址 |
| `tls.insecure` | bool | 否 | 是否禁用 TLS（默认 `false`） |

```yaml
exporters:
  otlp:
    endpoint: "jaeger:4317"
    tls:
      insecure: true
```

### Processor 配置

#### batchprocessor（批处理器）

将多个 span 合并为批次后发送，减少网络请求次数。

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `timeout` | duration | `200ms` | 批次等待超时时间 |
| `send_batch_size` | int | `8192` | 批次最大 span 数量 |

```yaml
processors:
  batch:
    timeout: 5s
    send_batch_size: 1024
```

### Service 配置

`service` 部分定义了 collector 的遥测设置和数据管道。

```yaml
service:
  telemetry:
    logs:
      level: "INFO"    # Collector 自身的日志级别
  pipelines:
    traces:
      receivers: [trace2receiver]
      processors: [batch]
      exporters: [logging, otlp]
```

**管道规则：**
- 每个管道必须至少有一个 receiver 和一个 exporter
- Processor 列表可以为空
- 可以在管道中组合多个 receiver、processor 和 exporter

---

## 运行指南

### 基本运行

```bash
./git-trace2-collector --config=config.yaml
```

### 本地调试模式

创建一个仅使用 logging exporter 的最小配置：

```yaml
# config-debug.yaml
receivers:
  trace2receiver:
    socket: "/tmp/trace2.socket"
exporters:
  logging:
    verbosity: detailed
service:
  telemetry:
    logs:
      level: "DEBUG"
  pipelines:
    traces:
      receivers: [trace2receiver]
      processors: []
      exporters: [logging]
```

```bash
# 确保套接字目录存在
mkdir -p /tmp

# 启动 collector
./git-trace2-collector --config=config-debug.yaml
```

### 生产环境部署

建议使用 systemd 管理服务：

```ini
# /etc/systemd/system/git-trace2-collector.service
[Unit]
Description=Git Trace2 OpenTelemetry Collector
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/git-trace2-collector --config=/etc/git-trace2-collector/config.yaml
Restart=always
RestartSec=5
User=trace2
Group=trace2

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable git-trace2-collector
sudo systemctl start git-trace2-collector
```

---

## Git Trace2 集成

### 配置 Git 客户端

Git 支持通过 `GIT_TRACE2_EVENT` 环境变量将 Trace2 事件发送到 Unix 域套接字。

#### 方法 1：环境变量（临时）

```bash
export GIT_TRACE2_EVENT="af_unix:/tmp/trace2.socket"
git status   # 此命令的 trace2 数据将发送到 collector
```

#### 方法 2：Git 配置（持久化）

```bash
# 全局配置
git config --global trace2.eventTarget "af_unix:/tmp/trace2.socket"

# 或仅对特定仓库配置
git config trace2.eventTarget "af_unix:/tmp/trace2.socket"
```

#### 方法 3：系统级配置

在 `/etc/gitconfig` 中添加：

```ini
[trace2]
    eventTarget = af_unix:/tmp/trace2.socket
```

### Trace2 事件类型

Collector 接收到的主要事件类型：

| 事件 | 说明 |
|------|------|
| `version` | Git 版本信息 |
| `start` | 命令开始，包含 `argv` |
| `cmd_name` | 命令名称和层级 |
| `cmd_ancestry` | 进程祖先链 |
| `def_repo` | 仓库定义 |
| `region_enter` / `region_leave` | 性能区间的进入和退出 |
| `data` / `data_json` | 键值对数据 |
| `exit` | 命令退出状态 |
| `atexit` | 进程退出 |

### 生成的 OpenTelemetry Span

每个 Git 命令执行会生成一个 Span，包含以下属性：

| 属性 | 说明 | 示例 |
|------|------|------|
| `service.namespace` | 命名空间 | `trace2` |
| `service.name` | 服务名（`git:<command>`） | `git:status` |
| `service.version` | Git 版本 | `2.43.0` |
| `trace2.cmd.name` | Git 命令 | `git` |
| `trace2.cmd.name_verb` | 命令及动词 | `git:status` |
| `trace2.cmd.argv` | 完整命令行 | `["git","status"]` |
| `trace2.cmd.exit_code` | 退出码 | `0` |
| `trace2.machine.os` | 操作系统 | `linux` |
| `trace2.machine.arch` | 架构 | `amd64` |

---

## 平台支持

### Linux / macOS

在非 Windows 平台上，collector 以交互模式运行：

```go
// main_others.go
func run(params otelcol.CollectorSettings) error {
    return runInteractive(params)
}
```

### Windows

在 Windows 平台上，collector 支持作为 Windows 服务运行：

- 使用 `golang.org/x/sys/windows/svc` 包
- 自动检测是否以 Windows 服务方式启动
- 支持服务的启动、停止、暂停等控制

```bash
# 安装为 Windows 服务
sc create git-trace2-collector binPath="C:\path\to\git-trace2-collector.exe --config=C:\config\config.yaml"
sc start git-trace2-collector
```

---

## 组件说明

### 已注册组件一览

以下组件在 `components.go` 中注册：

| 类别 | 组件 | 来源 |
|------|------|------|
| **Receiver** | `trace2receiver` | `github.com/git-ecosystem/trace2receiver` |
| **Receiver** | `otlpreceiver` | `go.opentelemetry.io/collector/receiver/otlpreceiver` |
| **Processor** | `batchprocessor` | `go.opentelemetry.io/collector/processor/batchprocessor` |
| **Exporter** | `loggingexporter` | `go.opentelemetry.io/collector/exporter/loggingexporter` |
| **Exporter** | `otlpexporter` | `go.opentelemetry.io/collector/exporter/otlpexporter` |
| **Exporter** | `alibabacloudlogserviceexporter` | `github.com/open-telemetry/opentelemetry-collector-contrib/exporter/alibabacloudlogserviceexporter` |
| **Exporter** | `azuremonitorexporter` | `github.com/open-telemetry/opentelemetry-collector-contrib/exporter/azuremonitorexporter` |

### 关键依赖

| 依赖 | 版本 | 说明 |
|------|------|------|
| `trace2receiver` | v0.4.2 | Git Trace2 数据接收器核心库 |
| `opentelemetry-collector` | v0.87.0 | OpenTelemetry Collector SDK |
| `opentelemetry-collector-contrib` | v0.87.0 | 社区贡献的 exporter |
| `testify` | v1.8.4 | Go 测试断言库 |

---

## 排障指南

### 常见问题

#### 1. `could not create socket: listen unix /path/to/socket: bind: no such file or directory`

**原因：** 套接字所在的目录不存在或应用没有写入权限。

**解决：**
```bash
# 创建目录
mkdir -p /path/to/socket/directory

# 设置权限
chmod 755 /path/to/socket/directory
```

#### 2. `address already in use`

**原因：** 套接字文件已被另一个进程占用，或上次未正常退出残留了套接字文件。

**解决：**
```bash
# 删除残留的套接字文件
rm -f /path/to/trace2.socket

# 重启 collector
./git-trace2-collector --config=config.yaml
```

#### 3. Collector 启动但没有收到数据

**检查清单：**
1. 确认 Git 版本支持 Trace2 af_unix（Git 2.38+）
2. 确认 `GIT_TRACE2_EVENT` 环境变量设置正确
3. 确认套接字路径与配置文件中一致
4. 确认 Git 命令在设置了环境变量后执行

```bash
# 验证 Git trace2 是否工作
export GIT_TRACE2_EVENT="af_unix:/tmp/trace2.socket"
git version
# 观察 collector 日志输出
```

#### 4. `Deprecated component` 警告

```
Deprecated component. Will be removed in future releases.
```

这是 `loggingexporter` 的已知警告，不影响功能。OpenTelemetry 社区计划在未来版本用 `debugexporter` 替代。

#### 5. Prometheus metrics 端口冲突

Collector 默认在 `:8888` 端口暴露 Prometheus metrics。如果端口冲突，在配置中修改：

```yaml
service:
  telemetry:
    metrics:
      address: ":9999"
```

---

## 开发指南

### 本地开发环境

```bash
# 安装依赖
go mod download

# 编译
make

# 运行测试
go test ./... -v

# 清理构建产物
make clean
```

### 代码生成

本项目的所有 Go 源文件由 `go.opentelemetry.io/collector/cmd/builder` 工具自动生成。如需修改组件注册，应修改 builder 配置文件后重新生成，而非直接编辑 `.go` 文件。

### 添加新组件

1. 在 `go.mod` 中添加新组件依赖
2. 在 `components.go` 的对应 `MakeFactoryMap` 调用中注册新工厂
3. 运行 `go mod tidy` 更新依赖
4. 运行 `go test ./...` 验证

### 项目许可

本项目使用 MIT 许可证。详见 `LICENSE` 文件。
