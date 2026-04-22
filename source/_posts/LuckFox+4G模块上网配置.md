---
title: LuckFox+4G模块联网方案
date: 2025-11-06 18:46:15
tags: ["Linux", "4G模块"]
categories: [技术分享]
---


# LuckFox Lyra Plus + ML307R 4G模块完整配置指南

## 📋 系统概述
- **设备**: LuckFox Lyra Plus
- **4G模块**: ML307R (RNDIS/CDC Ethernet协议)
- **网络拓扑**: 4G WAN → 有线 LAN 路由

## 🔧 硬件接口定义
| 接口   | 类型                 | 用途  | IP地址           |
| ------ | -------------------- | ----- | ---------------- |
| `eth0` | 板载有线网卡         | LAN口 | 192.168.100.1/24 |
| `eth1` | 4G模块(CDC Ethernet) | WAN口 | DHCP获取         |
| `usb0` | 4G模块(RNDIS)        | 备用  | 未使用           |

## 🛠 编译环境配置

### 内核配置
```bash
# 进入内核配置
./build.sh kernel-config
```



需要启用的内核选项：

```yaml
Device Drivers
  → USB support
    → [*] USB Serial Converter support
    	→ [*] USB driver for GSM and CDMA modems
  → Network device support
    → USB Network Adapters
      → [*] Multi-purpose USB Networking Framework
      → [*] CDC Ethernet support
      → [*] HOST for RNDIS and ActiveSync devices
Networking support
  → [*] Networking options
    → [*] Network packet filtering framework (Netfilter)
      → [*] Core Netfilter Configuration
        → [*] Netfilter connection tracking support
        → [*] Netfilter Xtables support (required for ip_tables)
        → [*] Connection tracking events
        → [*] Connection tracking timeout
        → [*] Connection tracking timestamping
        → [*] Connection tracking labels
        → [*] "comment" match support
        → [*] "conntrack" connection mark match support
        → [*] "state" match support
        → [*] "conntrack" connection tracking match support
        → [*] Connection tracking netlink interface
        → [*] Connection tracking netlink interface
      → [*] Advanced netfilter configuration
      → [*] IP virtual server support
        → [*] Netfilter connection tracking
      → [*] IPv4/IPv6 bridge connection tracking support
      → [*] IP: Netfilter Configuration(子项目全选)
```

### 根文件系统配置

```bash
# 进入Buildroot配置
./build.sh rootfs-config
```

需要选择的软件包：

```tex
Target packages
  → Networking applications
    → [*] iptables
    → [*] dnsmasq
    → [*] dhcpcd
```



### 编译和烧录

```bash
# 完整编译
./build.sh

# 生成的镜像文件位置
output/image/luckfox-pico-*.img
```



## ⚙️ 系统网络配置

### 1. 网络接口配置

创建文件 `/etc/network/interfaces`：

```bash
# Loopback接口
auto lo
iface lo inet loopback

# LAN接口 - eth0 (板载网卡)
auto eth0
iface eth0 inet static
    address 192.168.100.1
    netmask 255.255.255.0
    network 192.168.100.0
    broadcast 192.168.100.255

# WAN接口 - eth1 (4G模块)
auto eth1
iface eth1 inet dhcp
```

保存并退出。然后重启网络服务或重启设备。

```bash
# 重启网络
/etc/init.d/S40network restart
# 或者直接重启
reboot
```

重启后，`eth0` 的IP将是 `192.168.100.1`

### 2. NAT和路由配置

创建文件 `/etc/init.d/S99router`：

```bash
#!/bin/sh

case "$1" in
  start)
    echo "Starting 4G Router..."
    
    # 禁用usb0接口(避免冲突)
    ip link set usb0 down 2>/dev/null
    
    # 启用IP转发
    echo 1 > /proc/sys/net/ipv4/ip_forward
    
    # 清空现有iptables规则
    iptables -F
    iptables -t nat -F
    iptables -X
    iptables -t nat -X
    
    # 设置NAT规则
    iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
    iptables -A FORWARD -i eth0 -o eth1 -j ACCEPT
    iptables -A FORWARD -i eth1 -o eth0 -m state --state RELATED,ESTABLISHED -j ACCEPT
    
    echo "NAT setup complete"
    ;;
  stop)
    echo "Stopping router..."
    iptables -F
    iptables -t nat -F
    ;;
  *)
    echo "Usage: $0 {start|stop}"
    exit 1
    ;;
esac

exit 0
```



设置执行权限：

```bash
chmod +x /etc/init.d/S99router
```



### 3. DHCP服务器配置

创建文件 `/etc/dnsmasq.conf`：

```bash
# DNS和DHCP配置
interface=eth0
dhcp-range=192.168.100.100,192.168.100.200,255.255.255.0,24h
dhcp-option=option:router,192.168.100.1
dhcp-option=option:dns-server,8.8.8.8,114.114.114.114
server=8.8.8.8
server=114.114.114.114
log-dhcp
no-resolv
cache-size=1000
```



## 🚀 服务启动和管理

### 手动启动（测试用）

```bash
# 启动网络接口
ifup eth0
ifup eth1

# 启动NAT转发
/etc/init.d/S99router start

# 启动DHCP服务
dnsmasq
```



### 开机自启动配置

```bash
# 方法1：使用init.d
chmod +x /etc/init.d/S99router
update-rc.d S99router defaults

# 方法2：添加到rc.local
echo "/etc/init.d/S99router start" >> /etc/rc.local
echo "dnsmasq" >> /etc/rc.local
chmod +x /etc/rc.local
```



## ✅ 验证和测试

### 在LuckFox设备上验证

```bash
# 检查接口状态
ifconfig
ip addr show

# 测试4G连接
ping -I eth1 8.8.8.8

# 检查NAT规则
iptables -t nat -L -v
iptables -L -v

# 检查DHCP租约
cat /var/lib/misc/dnsmasq.leases

# 检查路由表
route -n
```



### 在连接的客户端上验证

1. 用网线连接电脑到LuckFox网口
2. 设置电脑为自动获取IP(DHCP)
3. 执行以下测试：

```bash
# 测试网关连通性
ping 192.168.100.1

# 测试互联网连接
ping 8.8.8.8
ping www.baidu.com

# 检查获取的IP地址
ipconfig /all    # Windows
ifconfig         # Linux/Mac
```



## 🔧 故障排除

### 常见问题诊断

```bash
# 检查内核模块
lsmod | grep -E "rndis|cdc|usbnet"

# 检查USB设备识别
lsusb
dmesg | grep -i usb

# 检查网络接口详情
ip -d link show
ethtool -i eth1

# 检查系统日志
dmesg | grep -i network
logread | grep -i dnsmasq
```



### 服务重启命令

```bash
# 重启网络服务
/etc/init.d/S40network restart

# 重启路由功能
/etc/init.d/S99router restart

# 重启DHCP服务
killall dnsmasq && dnsmasq
```
