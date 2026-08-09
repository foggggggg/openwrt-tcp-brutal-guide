# OpenWrt 安装 TCP Brutal：原理与完整方案

本文总结 TCP Brutal 在 OpenWrt 上的安装原理、完整步骤与踩坑记录，适用于绝大多数 OpenWrt 24.10 / 内核 6.6 系列固件。

## 项目简介

**项目名**：OpenWrt TCP Brutal 部署指南

**解决什么问题**：

国际线路（尤其跨境代理场景）普遍存在"丢包率高、带宽充足"的特点，传统拥塞控制（Cubic/BBR）一遇到丢包就降速，导致代理速度远低于实际带宽。TCP Brutal 通过应用指定目标速率、由内核主动控制窗口和发送节奏，可以无视丢包把线路带宽跑满。但它在 OpenWrt 上安装并不简单：内核模块必须与固件严格匹配，定制固件还存在 ABI 布局不一致的深坑，网上缺乏完整、可复现的中文方案。本项目用一套经过实战验证的流程，解决"装不上、装上了不生效、生效了又假死"三类问题。

**项目思路**：

1. 先讲清算法原理（Brutal 与 BBR/Cubic 的本质差异、速率换算机制、双向发送方向）；
2. 梳理三种安装路径（软件源直装 / SDK 编译 / 固件集成）；
3. 重点剖析定制内核的 ABI 兼容性问题（结构体布局差异的检测与修复）；
4. 给出代理端（PassWall / sing-box）的对称速率配置；
5. 提供验证方法与常见问题排查。

**实现路径**：

```text
原理理解 → SDK 编译 brutal.ko → BTF 对拍检测 ABI → 补齐结构体字段 → 修正 this_module
→ 打包安装 → 加载验证 → 代理端配置 → 测速对比 → 上线
```

全文内容基于 OpenWrt 24.10 / Linux 6.6 系列固件的实际部署经验，可直接按步骤复现。

## 一、TCP Brutal 是什么

TCP Brutal 是 [Hysteria](https://github.com/apernet/hysteria) 项目提出的拥塞控制算法，被移植为 Linux 内核模块（`brutal.ko`）后，可以在 OpenWrt 上直接作为 TCP 拥塞控制算法使用（`setsockopt(TCP_CONGESTION, "brutal")`）。

它与 BBR / Cubic 的本质区别：

| 算法 | 控制方式 | 对高丢包线路 |
| --- | --- | --- |
| Cubic | 丢包反馈（窗口减半） | 丢包即降速，国际线路表现差 |
| BBR | 基于瓶颈带宽/RTT 探测 | 抗丢包较好，但收敛偏保守 |
| **Brutal** | **按目标速率主动控制 cwnd / pacing** | **无视丢包，稳定跑满设定带宽** |

Brutal 的核心思想：**不再把丢包当作"网络拥塞"信号，而是由应用直接指定目标速率，内核按速率换算 cwnd 和 pacing rate 持续发送**。这在"线路丢包率高但带宽充足"的国际链路（尤其是代理场景）非常有效。

## 二、工作原理

### 1. 模块注册

`brutal.ko` 加载后向内核注册一个拥塞控制算法：

```c
static struct tcp_congestion_ops tcp_brutal_ops = {
    .flags = TCP_CONG_NON_RESTRICTED,
    .name  = "brutal",
    .init  = brutal_init,
    .cong_control = brutal_main,
    .ssthresh = brutal_ssthresh,
    .undo_cwnd = brutal_undo_cwnd,
};
```

### 2. 速率换算

`brutal_main()` 在每个 ACK 到达时被调用，通过 `rate_sample` 统计 ACK 速率和丢包率，然后按目标速率换算：

```c
cwnd = rate / 1000 * rtt_ms / mss * cwnd_gain;
tcp_snd_cwnd_set(tp, min(cwnd, tp->snd_cwnd_clamp));
WRITE_ONCE(sk->sk_pacing_rate, min(rate, sk_max_pacing_rate));
```

- `rate`：应用通过 `TCP_BRUTAL_PARAMS`（23301）下发的目标速率（字节/秒）；
- `cwnd_gain`：增益系数（默认 20 = 2.0），可调；
- 每次 ACK 后都**直接设置 cwnd 和 pacing rate**，而不是像传统算法那样按 ACK 累计缓慢增长。

### 3. 发送方向

TCP 拥塞控制只作用于**本端到对端的发送方向**：

- 下载方向（对端 → 本机）：由**对端**启用 brutal 控制；
- 上传方向（本机 → 对端）：由**本机**启用 brutal 控制；

因此代理场景需要**两端都启用**（客户端设置上行/下行速率，服务端设置对称速率），才能实现双向加速。

## 三、OpenWrt 安装方案

### 方案总览

| 方案 | 适用场景 | 难度 |
| --- | --- | --- |
| A. 固件/软件源自带 kmod-brutal | 源里有现成包 | 最低 |
| B. 用 SDK 编译 ipk（本文重点） | 绝大多数自编译/第三方固件 | 中 |
| C. 编译固件时集成 | 自己编译固件 | 中高 |

### 方案 B：用 SDK 编译（推荐）

#### 1. 前提

- 一台 Debian/Ubuntu 机器（编译机）；
- 固件版本对应的官方 OpenWrt SDK（`openwrt-sdk-<版本>-<目标>`）；
- 路由器固件信息：

```bash
cat /etc/openwrt_release   # DISTRIB_RELEASE / DISTRIB_TARGET
uname -r                   # 内核版本，如 6.6.93
opkg print-architecture    # 架构，如 x86_64
```

#### 2. 编译 brutal.ko

```bash
# 配置 feed
echo "src-git tcp_brutal https://github.com/haruue-net/openwrt-tcp-brutal.git;master" > feeds.conf.default
./scripts/feeds update -a
./scripts/feeds install -a
make defconfig
make package/feeds/tcp_brutal/tcp-brutal/compile -j$(nproc)
```

产物：`bin/targets/<目标>/packages/kmod-brutal_*.ipk`

#### 3. 安装到路由器

```bash
opkg install --force-reinstall --force-depends kmod-brutal_*.ipk
modprobe brutal
cat /proc/sys/net/ipv4/tcp_allowed_congestion_control
# 输出应包含 brutal：reno cubic bbr brutal
```

> `--force-depends` 用于绕过内核版本哈希不匹配（第三方固件常见），前提是模块与运行内核真实兼容（见下文 ABI 一节）。

#### 4. PassWall / sing-box 配置

以 vless + reality + mux + brutal 为例（客户端）：

```json
{
  "type": "vless",
  "server": "<SERVER_ADDRESS>",
  "server_port": 443,
  "uuid": "<UUID>",
  "tls": {
    "enabled": true,
    "server_name": "<SNI>",
    "reality": {
      "enabled": true,
      "public_key": "<PUBLIC_KEY>",
      "short_id": "<SHORT_ID>"
    }
  },
  "multiplex": {
    "enabled": true,
    "protocol": "h2mux",
    "brutal": {
      "enabled": true,
      "up_mbps": 115,
      "down_mbps": 300
    }
  }
}
```

**速率必须两端对称**：

| 方向 | 客户端 | 服务端 |
| --- | --- | --- |
| 上传（客户端发送） | `up_mbps` | `down_mbps` |
| 下载（客户端接收） | `down_mbps` | `up_mbps` |

客户端 `up=115 / down=300` 时，服务端应配置 `up=300 / down=115`，否则限速异常。

## 四、关键踩坑：定制内核的 ABI 兼容性

这是最容易翻车的地方。**OpenWrt 官方 SDK 编译出的 brutal.ko，在第三方定制固件（如 openwrt.ai 系、Lean 系）上可能"能加载但完全无法工作"**，表现为：

- 客户端设置 brutal 后连接假死（服务端发来的数据收不到、RTO 无限退避）；
- 抓包看到客户端 ACK 停在 `ack 1`、时间戳回显异常；
- dmesg 出现 `tcp_undo_cwnd_reduction` 相关 WARNING。

### 根因：内核结构体布局不一致

部分定制内核给 `struct timer_list` 增加了 `cust_data` 字段（8 字节），导致：

| 结构 | 官方 SDK 视角 | 定制内核真实（BTF） |
| --- | --- | --- |
| struct sock | 768 | 776 |
| struct inet_connection_sock | 1392 | 1416 |
| struct tcp_sock | 2232 | 2256 |

`struct sock` 有 1 个 timer、`inet_connection_sock` 有 2 个 timer，合计差 24 字节。官方 SDK 编译的模块访问 `tp->snd_cwnd` 等字段时，实际写到了错误位置，把 TCP 状态写坏。

### 验证方法：BTF 对拍

定制内核通常开了 BTF（`/sys/kernel/btf/vmlinux`），可以直接读取真实布局：

```bash
opkg install bpftool
bpftool btf dump file /sys/kernel/btf/vmlinux format raw > /tmp/btf.txt
grep -A2 "STRUCT 'tcp_sock'" /tmp/btf.txt   # size 应为 2256
grep -A5 "STRUCT 'timer_list'" /tmp/btf.txt # size 应为 48，含 cust_data
```

### 修复：编译时补齐 ABI

在 SDK 内核树 `include/linux/timer.h` 中给 `struct timer_list` 补上 `cust_data`：

```c
struct timer_list {
    struct hlist_node entry;
    unsigned long expires;
    void (*function)(struct timer_list *);
    u32 flags;
    unsigned long cust_data;   /* 定制内核 ABI 兼容 */
#ifdef CONFIG_LOCKDEP
    struct lockdep_map lockdep_map;
#endif
};
```

同时需要把 `this_module` 段大小修正为与运行内核一致（通过内核配置选项组合凑到目标值，例如开启 KPROBES/BTF/TRACING 等）。`this_module` 不匹配会直接报：

```
module brutal: .gnu.linkonce.this_module section size must match the kernel's built struct module size at run time
```

编译时注意：**不要用 `make package/.../compile` 直接编**，OpenWrt 会先 `clean-build` 重新解压源码、覆盖手工补丁；应直接在内核树上 kbuild：

```bash
make -C <内核树> M=<包源码目录> modules
```

## 五、验证

```bash
# 模块加载
lsmod | grep brutal
cat /proc/sys/net/ipv4/tcp_allowed_congestion_control

# 走代理下载测速（brutal 生效时下载有明显提升）
curl -x socks5h://127.0.0.1:<SOCKS_PORT> -o /dev/null \
  -w "%{speed_download}B/s\n" https://speed.cloudflare.com/__down?bytes=20000000
```

实测对比（同一台服务器、同一线路）：

| 方向 | 未开 brutal | 开启 brutal |
| --- | --- | --- |
| 下载 20MB | 约 10 MB/s | 约 19 MB/s |
| 上传 20MB | 约 4.6 MB/s | 约 9.1 MB/s |

> 具体数值随线路波动，提升约 1.5~2.5 倍属正常。

## 六、常见问题

### Q1：装了模块但 `tcp_allowed_congestion_control` 里没有 brutal

检查模块是否加载：`lsmod | grep brutal`。若加载失败，看 `dmesg` 是否有 `this_module section size` 报错（ABI 问题，见第四节）。

### Q2：能加载但连接假死

优先怀疑 ABI 布局不匹配（尤其第三方定制固件）。用 BTF 对拍 `tcp_sock` 大小，按第四节修复后重新编译。

### Q3：`setsockopt TCP_CONGESTION brutal: no such file or directory`

客户端（sing-box）找不到 brutal 算法，说明模块未加载或固件没有该 CC。先 `modprobe brutal` 并确认列表包含 brutal。

### Q4：速率上不去

检查两端 brutal 速率是否对称（见第三节）；另外确认模块版本与内核匹配（升级固件后必须用新 SDK 重编）。

## 七、参考

- [apernet/tcp-brutal](https://github.com/apernet/tcp-brutal)
- [haruue-net/openwrt-tcp-brutal](https://github.com/haruue-net/openwrt-tcp-brutal)
- [Hysteria 文档](https://v2.hysteria.network/)

---

*本文基于 OpenWrt 24.10 / Linux 6.6 系列固件的实战经验总结。*
