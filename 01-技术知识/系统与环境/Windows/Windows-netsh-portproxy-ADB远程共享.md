---
id: tech-system-windows-netsh-portproxy-adb-001
title: Windows 10 使用 netsh portproxy 实现 ADB 远程共享与 TCP 端口转发
category: technical
tags: [Windows, netsh, portproxy, TCP, ADB, Android, PowerShell, 端口转发]
status: draft
created: "2026-12-29"
updated: "2026-12-29"
platform: "Windows 10 / Windows 11"
source_project: "port-bridge"
source_url: "https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-interface-portproxy"
sensitivity: public
---

# Windows 10 使用 netsh portproxy 实现 ADB 远程共享与 TCP 端口转发

> **一句话：** Windows 自带的 `netsh interface portproxy` 可以把 A 电脑本机的 ADB Server（127.0.0.1:5037）转发到局域网监听端口。B 电脑指定远程 ADB Server 后，即可用 `adb devices` 查询 A 电脑通过 USB 连接的手机，不需要另外开发 TCP 转发工具，也不必打开手机无线调试。

## 1. 适用场景与原理

- A 电脑接有一部或多部 Android 手机；手机打开 USB 调试，并已确认 A 电脑的调试授权。
- B 电脑运行 ADB 客户端或支持远程 ADB Server 的测试脚本。
- 两台电脑之间 TCP 网络可达；两边安装 Android SDK Platform-Tools，建议 ADB 版本一致。
- 本例使用 Windows 10 的原生端口代理，不涉及 USB-over-IP，也不是让手机监听 TCP 5555。

ADB 有三层：ADB Client（接收命令）、ADB Server（管理设备连接）、手机上的 adbd（执行调试命令）。默认客户端通过本机 TCP 5037 与 Server 通信。执行 `adb devices` 时，客户端向 Server 请求设备清单，而不是直接扫描 USB。

```text
B 电脑 ADB Client
       | TCP 192.168.1.100:15037
       v
A 电脑 Windows portproxy（192.168.1.100:15037）
       | TCP 转发
       v
A 电脑 ADB Server（127.0.0.1:5037）
       | USB
       v
Android 手机 adbd
```

B 电脑获得的是 ADB 访问能力，不是本地 USB 设备：设备管理器不会出现远端手机，其他依赖直接 USB 接口的软件不能据此访问手机。

## 2. 快速配置（A 电脑）

以下 IP 均为示例而非实际环境地址，请先用 `ipconfig` 确认并替换。A 为 192.168.1.100，B 为 192.168.1.101；监听端口选 15037，以免和本机 ADB Server 的 5037 冲突。

使用管理员 PowerShell。先确认 ADB 能找到手机、15037 没有被占用、当前网络为可信的私有网络。若企业策略不允许开放入站端口，应先取得许可。

```powershell
# 查询 A 地址、网络配置及 ADB 版本
ipconfig
Get-NetConnectionProfile
adb version

# 启动 A 电脑本地 ADB Server，并检查手机授权
adb start-server
adb devices -l

# 检查 ADB Server 和候选监听端口
Get-NetTCPConnection -LocalPort 5037 -State Listen -ErrorAction SilentlyContinue
Get-NetTCPConnection -LocalPort 15037 -State Listen -ErrorAction SilentlyContinue
netsh interface portproxy show all
Get-Service iphlpsvc
```

确认手机状态为 `device`、15037 未被占用且没有同址同端口代理规则后，再执行：

```powershell
# 仅允许 B 电脑访问 A 的映射端口（可信私有网络）
netsh advfirewall firewall add rule name="ADB-PortProxy-15037" dir=in action=allow protocol=TCP localip=192.168.1.100 localport=15037 remoteip=192.168.1.101 profile=private

# 核心命令：本机指定网卡地址:15037 -> 回环地址:5037
netsh interface portproxy add v4tov4 listenaddress=192.168.1.100 listenport=15037 connectaddress=127.0.0.1 connectport=5037 protocol=tcp

# 确认规则、监听端口和本机目标服务
netsh interface portproxy show all
netsh advfirewall firewall show rule name="ADB-PortProxy-15037" verbose
Get-NetTCPConnection -LocalPort 15037 -State Listen
Test-NetConnection 127.0.0.1 -Port 5037
```

不要重复添加同名防火墙规则。若 IP Helper 服务没有运行，可在授权的管理员环境中检查并启动：`Start-Service iphlpsvc`。域网络应按单位批准的防火墙策略配置；不建议为了调试而关闭防火墙。

## 3. netsh 命令逐项解释

```powershell
netsh interface portproxy add v4tov4 listenaddress=192.168.1.100 listenport=15037 connectaddress=127.0.0.1 connectport=5037 protocol=tcp
```

| 参数 | 含义 |
| --- | --- |
| netsh | Windows 原生网络配置命令工具 |
| interface portproxy | 接口级 TCP 端口代理配置 |
| add | 新增一条规则 |
| v4tov4 | IPv4 监听地址转发到 IPv4 目标地址 |
| listenaddress | A 电脑接收连接的本地 IP |
| listenport | B 电脑要访问的 TCP 端口 |
| connectaddress | A 电脑代理转发的目标 IP；127.0.0.1 表示 A 自己 |
| connectport | 目标 TCP 端口，这里为 ADB Server 默认 5037 |
| protocol=tcp | TCP 字节流代理；portproxy 不支持 UDP |

`listenaddress=0.0.0.0` 表示在所有 IPv4 接口上监听，并不代表连接到任意电脑。仅在确有多网卡监听需求且访问控制已确认时使用；默认绑定指定局域网 IP 更稳妥。改变 A 电脑 IP 后，须同步修改绑定和防火墙规则。

`portproxy` 是 TCP 连接代理：系统接受入站 TCP 连接，再连接指定目标并双向转发数据，不会理解 ADB、HTTP、SCPI 等应用层协议，也不提供认证、加密或业务层访问限制。配置通常在重启后保留，但 ADB Server 仍须运行。

## 4. B 电脑使用 ADB

在 B 电脑普通 PowerShell 运行：

```powershell
# 首先验证网络连通
Test-NetConnection 192.168.1.100 -Port 15037

# 一次性命令（不改变本机默认 ADB Server）
adb -H 192.168.1.100 -P 15037 devices -l

# 如果希望当前 PowerShell 中直接使用 adb devices、adb shell 等
$env:ADB_SERVER_SOCKET = "tcp:192.168.1.100:15037"
adb devices -l

# 可将当前环境变量传给本窗口启动的测试程序
# 用实际设备序列号替换 SERIAL
adb -s SERIAL shell getprop ro.product.model
adb -s SERIAL logcat -d -t 20
```

正常情况下，两台电脑查询的设备清单应来自同一个 ADB Server。可使用 `adb -s SERIAL` 指定设备，避免多台手机时操作错误。对于第三方自动化工具，要确认它支持继承环境变量或显式远程 Server 地址；如果它绕过 ADB Client、直接使用 USB，不能通过这里的方式访问。

当前窗口恢复本地 ADB：

```powershell
Remove-Item Env:ADB_SERVER_SOCKET -ErrorAction SilentlyContinue
adb devices -l
```

不建议在 B 电脑永久全局设置环境变量，也不建议把 `adb connect A_IP:15037` 当成替代：`adb connect` 面向设备的网络 adbd，而这里转发的是电脑端 ADB Server。远端环境下不要随意执行 `adb kill-server`，以免停止 A 的共享 Server，影响其他测试。

## 5. 常用管理命令

在 A 电脑的管理员 PowerShell 中执行，按需要选择命令，不要无条件运行整个块。

```powershell
# 显示所有映射和 IPv4 -> IPv4 映射
netsh interface portproxy show all
netsh interface portproxy show v4tov4

# 修改指定映射的目标（示例仍指向原 ADB Server）
netsh interface portproxy set v4tov4 listenaddress=192.168.1.100 listenport=15037 connectaddress=127.0.0.1 connectport=5037 protocol=tcp

# 删除本次建立的规则，不影响其他端口转发
netsh interface portproxy delete v4tov4 listenaddress=192.168.1.100 listenport=15037 protocol=tcp
netsh advfirewall firewall delete rule name="ADB-PortProxy-15037"

# 检查是否撤销
netsh interface portproxy show all
Get-NetTCPConnection -LocalPort 15037 -State Listen -ErrorAction SilentlyContinue
```

注意删除规则必须使用与添加时一致的监听 IP 和端口。不要使用 `netsh interface portproxy reset` 作为常规撤销，因为它会清除所有代理规则。

## 6. 故障排查

| 现象 | 检查方法 | 处理思路 |
| --- | --- | --- |
| A 本机无设备 | A 执行 `adb devices -l` | 查 USB 数据线、驱动、USB 调试开关 |
| unauthorized | A 本机执行设备查询 | 在手机上确认受信任的 A 电脑 RSA 调试授权 |
| offline | A 本机查询状态 | 检查 USB 是否稳定，必要时在无其他任务运行时重连 |
| B 连不上 15037 | B 执行 `Test-NetConnection A_IP -Port 15037` | 查 IP、路由、防火墙、网络隔离 |
| 已有规则但没有监听 | A 执行 `Get-Service iphlpsvc`、`Get-NetTCPConnection -LocalPort 15037 -State Listen` | 查 IP Helper、监听 IP 是否有效、端口冲突及系统网络组件配置 |
| TCP 通但 adb 报错 | 两边执行 `adb version`，A 检查 5037 | 统一 Platform-Tools 版本；确认目标是 ADB Server 而非手机 adbd |
| B 看不到 A 的设备 | B 执行显式 `adb -H A_IP -P 15037 devices -l` | 排除环境变量、程序自带 ADB 或连接错 Server |
| 重启后不可用 | A 检查映射、ADB 服务和 IP | 确认 IP 未变、代理服务运行，重新启动本地 ADB |

`TcpTestSucceeded=True` 仅说明能建立 TCP 连接，不证明 USB 手机已授权或 ADB 协议可用。

## 7. 通用 TCP 端口转发与选型

同一命令也可转发其他被授权的 TCP 服务，例如本机 8080 转发到 18080：

```powershell
# 示例：按需执行，并配置仅允许指定客户端的防火墙规则
netsh interface portproxy add v4tov4 listenaddress=192.168.1.100 listenport=18080 connectaddress=127.0.0.1 connectport=8080 protocol=tcp
```

| 方式 | 适用场景 |
| --- | --- |
| Windows netsh portproxy | Windows 中简单、固定的 TCP 端口转发；ADB Server 共享 |
| PortBridge | 需要跨平台、图形化、连接统计、USB/VISA 转 TCP 或自定义通信逻辑 |
| USB-over-IP | 必须让 B 的 USB 子系统看到远端 USB 设备，而非仅操作 ADB |

本场景优先选择系统自带 netsh，无须专门为 PortBridge 增加 ADB 功能。

## 8. 安全与验证状态

- 仅限已获授权的自有或测试手机与可信网络。不要在公网直接开放端口；ADB Server 客户端接口通常没有独立的用户认证，能够访问该接口的人可能操作 A 已授权的全部设备。
- 绑定特定网卡地址、限制 B 的 IP，并检查其他既有防火墙规则是否意外放行。IP 限制不是身份认证，不可信网络应使用经授权的认证加密通道。
- ADB 调试授权仍由手机和 A 的 Server 管理；代理不能替代手机的授权流程。
- A、B 同时操作同一台手机可能互相影响；自动化测试应协调设备占用。
- 本文已依据 Microsoft 与 Android 官方资料核对命令和原理，但尚未在实际两台 Windows 电脑及 USB 手机环境执行；文档状态为 draft。
- 建议验收：A 的设备状态为 device；B 的 TCP 连通；A/B 设备序列号一致；B 的只读 shell 命令成功；删除代理后 B 无法继续连接映射端口。

## 9. 参考资料

- [Microsoft Learn：netsh interface portproxy](https://learn.microsoft.com/en-us/windows-server/networking/technologies/netsh/netsh-interface-portproxy)
- [Microsoft Learn：netsh advfirewall](https://learn.microsoft.com/windows-server/administration/windows-commands/netsh-advfirewall)
- [Android Developers：Android Debug Bridge (adb)](https://developer.android.com/tools/adb)
- [AOSP：ADB 命令行与 ADB_SERVER_SOCKET 实现](https://android.googlesource.com/platform/packages/modules/adb/+/refs/heads/main/client/commandline.cpp)
