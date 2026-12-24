---
title: Windows 多网卡环境 Tailscale 登录失败、UDP 打洞异常排查
published: 2026-12-24
# updated: 2026-12-08
# author: huxyu
pinned: false
description: 启动 Tailscale，执行 tailscale login登录流程异常
tags: [Tailscale]
category: 技术
image: ../images/Tailscale-Multi-NIC-Fix.avif
slug: Tailscale-Multi-NIC-Fix
draft: false
# comment: true
# series: "系列合集"
# seriesOrder: 系列号
# password: "123456"
# passwordHint: "示例文章密码123456"
---
## 一、故障现象
主机背景：Windows 工控主机，双网卡+多 IP 场景
- 接口 32｜以太网 4：办公网，IP `10.200.179.88`，期望作为系统默认出口，访问公网、Tailscale 控制面
- 接口 23｜工控网：静态多 IP，一堆 `192.168.x` 网段，只用来对接 PLC、设备，**不需要访问互联网**
- 其余虚拟网卡：PLCSIM、SIMOSIM、Tailscale 虚拟网卡

故障表现按先后顺序：
1. 启动 Tailscale，执行 `tailscale login` 登录流程异常：客户端无法稳定和 Tailscale 控制服务器交互，登录卡住、时而提示离线；偶尔登录成功后节点在管理后台显示不稳定；
2. 登录成功后，`tailscale netcheck` 检测 UDP 结果不稳定，`UDP: false`，STUN 打洞失败；节点之间无法 P2P 直连，强制走 DERP 中继，延迟高；
3. 最开始怀疑防火墙、代理、DNS、时间同步，逐一排除之后，才定位到路由层面问题；
4. 一个巨大疑惑：工控网卡我**没有手动填写默认网关**，为什么路由表里会多出一条工控网的默认路由？

区分两个概念：
- `tailscale login`：走 HTTPS，对接 Tailscale 控制服务器，完成节点认证、拿到网络拓扑；登录失败优先检查 TCP 连通性、域名解析、防火墙、代理、时间；
- `tailscale netcheck` 的 UDP 检测：用来 NAT 打洞，P2P 直连依赖这条 UDP；就算登录成功，UDP 异常也会导致节点直连失效。

## 二、标准化排查顺序（从表层到深层）
### 阶段 1：基础前置检查（登录卡住优先先跑这部分）
#### 1. 确认 tailscaled 服务状态
Windows 管理员 PowerShell：
```powershell
# 查看服务
Get-Service Tailscale
# 如果停止，启动
Start-Service Tailscale
# 查看客户端状态
tailscale status
```
- 输出 `Logged out`：节点未完成认证，需要 `tailscale login`；
- 如果服务反复异常退出：检查安装是否损坏、第三方安全软件拦截。

#### 2. 基础互联网 & 域名连通测试
登录流程第一步是访问 Tailscale 控制服务，先确认基础公网 TCP 通路正常：
```powershell
# 测试基础外网
Invoke-WebRequest https://www.baidu.com -UseBasicParsing
# 测试解析和连通控制面
nslookup control.tailscale.com
Test-NetConnection control.tailscale.com -Port 443
```
- 如果域名解析失败：检查系统 DNS、是否被代理/防火墙劫持；
- 如果 443 端口不通：办公网防火墙、代理、captive portal 认证；
- 额外检查：系统时间必须同步，证书校验失败也会导致登录流程卡住。

#### 3. 防火墙、安全软件、代理检查
- 检查火绒、Windows Defender 防火墙是否拦截 Tailscale 程序、STUN UDP（3478）以及控制面 HTTPS；
- 全局 TUN 代理、系统代理有可能干扰控制面和 STUN，临时关闭代理验证；
- 确认没有路由类软件强行接管全部流量。

这一步我这边全部验证正常：公网访问、DNS、443、系统时间、防火墙放行均没问题，排除表层问题。

### 阶段 2：检查接口基础指标（新增）
`InterfaceMetric` 是网卡接口的基础权重，Windows 在计算路由最终跃点数时会以它作为基础值。这一步用来直观对比所有网卡的基础权重，是判断选路倾向很关键的一环。

管理员 PowerShell：
```powershell
Get-NetIPInterface -AddressFamily IPv4 | Select-Object InterfaceIndex,InterfaceAlias,InterfaceMetric
```
输出示例：
| InterfaceIndex | InterfaceAlias | InterfaceMetric |
| ---- | ---- | ---- |
| 23 | 工控网 | 自动原值/当前值 |
| 32 | 以太网 4 | 自动原值/当前值 |

说明：
- 值越小，接口优先级越高；
- 这个是**接口基础指标**，不等于路由表最终的路由跃点数；最终路由开销会在这个基础上叠加系统偏移；
- Windows 默认会自动分配 Metric，多网卡环境自动分配的值并不一定符合我们预期，会造成选路抖动。

拿到这张表之后，再去对照路由表里面两条 0.0.0.0 路由的开销，就能判断：到底是接口基础权重本身不合理，还是路由层面额外引入了异常条目。

### 阶段 3：开始检查路由表（本次核心故障域）
#### 1. 列出全部 IPv4 默认路由，带上来源信息
```powershell
Get-NetRoute -AddressFamily IPv4 | Where-Object {$_.DestinationPrefix -eq "0.0.0.0/0"} | Select-Object InterfaceIndex, InterfaceAlias, NextHop, RouteOrigin
```
返回结果：
| InterfaceIndex | InterfaceAlias | NextHop        |
| ---- | ---- | ---- |
| 23 | 工控网 | 10.200.178.3 |
| 32 | 以太网 4 | 10.200.178.3 |

发现关键事实：
系统同时存在两条 `0.0.0.0/0` 默认路由，两张网卡都指向同一个网关 `10.200.178.3`。

#### 2. 核查网卡属性：到底有没有配置网关
执行：
```powershell
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, Gateway
```
输出结果里所有网卡 `Gateway` 字段为空。

> 重点知识点：
> “没有在网卡 IPv4 页面填写网关 ≠ 不会生成默认路由。”
> Windows 的逻辑：只要这个网卡所在链路可以抵达下一跳网关地址（ARP 可达、二层互通），Windows 可以自动判定这条路径可达，自动生成默认路由。
> 本例中：工控网段和办公网没有做 VLAN/ACL 隔离，二层互通，工控网卡可以直接 ARP 到 `10.200.178.3`，于是自动生成一条额外默认路由。
> 不是 DHCP 下发、不是手动填写，是链路可达触发的自动路由。

#### 3. 查看路由跃点数，理解 Windows 选路规则
```powershell
route print
```
Windows 选路规则：同一个目标前缀，优先选择**路由跃点数更小**的条目。
两条默认路由的开销由 `InterfaceMetric`（接口指标）加上系统偏移共同计算。
隐患：
虽然当前以太网 4 跃点数更低、优先走办公网；但是网卡重启、链路刷新、Metric 自动重算之后，开销有可能反转。一旦外网流量漂移到工控网卡，就会出现：
- `tailscale login` 认证请求走异常网卡，控制面交互不稳定；
- STUN UDP 包从工控网卡出去，NAT 信息混乱，`UDP: false`，打洞失败。

区分两个容易混淆参数：
1. `InterfaceMetric`：接口基础权重（网卡层面）；
2. 路由表跃点数：最终路由开销，由接口指标 + 系统偏移共同计算，二者并不完全相等。

### 阶段 4：调整接口指标，拉高工控网卡选路权重
目标：给工控网卡设置一个更高的基础 Metric，让它在默认路由竞争里天然处于劣势。
管理员 PowerShell：
```powershell
# 接口索引 23 是工控网，IPv4，设置基础指标 300
Get-NetIPInterface -InterfaceIndex 23 -AddressFamily IPv4 | Set-NetIPInterface -InterfaceMetric 300
```
修改之后，可以再次执行刚才的查询命令确认修改生效：
```powershell
Get-NetIPInterface -AddressFamily IPv4 | Select-Object InterfaceIndex,InterfaceAlias,InterfaceMetric
```
以太网 4 保持较低 Metric，保证默认选路优先办公网。

调整完成后再次查看路由表，确认默认路由开销顺序符合预期。

### 阶段 5：评估多余默认路由的清除方案
#### 方案 A：临时删除（验证用，治标）
```powershell
Remove-NetRoute -DestinationPrefix 0.0.0.0/0 -InterfaceIndex 23 -NextHop 10.200.178.3
```
局限：二层互通条件不变时，网卡刷新、重启后这条路由有可能再次自动生成，适合快速验证效果。

#### 方案 B：分层根治（工控环境推荐长期方案，优先级从高到低）
1. **网络侧隔离（最优）**：交换机 VLAN、ACL 隔离，禁止工控网卡访问办公网关 `10.200.178.3`，从底层切断可达性，不会自动生成这条默认路由；
2. **精细化静态路由替代默认路由**：工控网卡不配置任何 `0.0.0.0/0`，只添加业务需要的精确工控网段路由。示例：
```powershell
New-NetRoute -DestinationPrefix 192.168.34.0/24 -InterfaceIndex 23 -NextHop 对应内网网关
```
3. 兜底脚本：网络暂时无法隔离时，开机自动清理工控网默认路由，作为兜底防护。

## 三、验证闭环流程
修改完成之后，按顺序验证，确认故障修复：
1. 再次查询接口 Metric、默认路由，确认主默认出口为以太网 4；
2. 重新执行 `tailscale login`，登录流程顺畅，节点在后台稳定在线；
3. `tailscale netcheck`，确认 `UDP: true`，STUN 正常；
4. `tailscale ping` 对端节点，验证可以优先 P2P 直连，而不是走中继；
5. 回归验证工控业务：ping PLC、访问工控设备，确认工控内网通信不受改动影响。

## 四、本次排错总结 & 踩坑要点
1. **登录卡住（TCP 控制面）和 UDP 打洞失败是两件事，但根源可以是同一个路由漂移问题**。很多人分开排查，忽略多网卡选路抖动会同时影响控制面和 STUN；
2. 多网卡排查一定要先看 `Get-NetIPInterface` 的 `InterfaceMetric`，拿到接口基础权重，再对照路由表，不要只看 route print；
3. 最容易踩坑：不要认为“我没填网关就一定不会出现默认路由”，二层互通 + 网关可达，Windows 可以自动生成默认路由；
4. 工控主机原则：工控网卡只负责工控内网，禁止参与外网默认出口竞争，不要依赖“碰巧选对路由”；
5. 排错顺序建议固化：服务状态 → 公网连通/DNS/时间/防火墙 → 接口 Metric → 默认路由表 → 网关来源核查 → 网络隔离；
6. Tailscale 稳定性非常依赖稳定的默认出口，多网卡工控、服务器主机，一定要主动管控选路策略。

## 附录：全部排错命令汇总
```powershell
# 查看 Tailscale 状态
tailscale status
# 网络自检（STUN、UDP、DERP）
tailscale netcheck

# 查看所有网卡 IPv4 基础指标
Get-NetIPInterface -AddressFamily IPv4 | Select-Object InterfaceIndex,InterfaceAlias,InterfaceMetric

# 查看全部 IPv4 默认路由、来源
Get-NetRoute -AddressFamily IPv4 | Where-Object {$_.DestinationPrefix -eq "0.0.0.0/0"} | Select-Object InterfaceIndex, InterfaceAlias, NextHop, RouteOrigin

# 查看网卡网关配置
Get-NetIPConfiguration | Select-Object InterfaceAlias, IPv4Address, Gateway

# 修改网卡接口 Metric
Set-NetIPInterface -InterfaceIndex 23 -AddressFamily IPv4 -InterfaceMetric 300

# 删除指定默认路由
Remove-NetRoute -DestinationPrefix 0.0.0.0/0 -InterfaceIndex 23 -NextHop 10.200.178.3

# 基础连通测试
Test-NetConnection control.tailscale.com -Port 443
```