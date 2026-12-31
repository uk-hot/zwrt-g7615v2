# 深圳电信 IPTV 交接记录

更新于 2026-12-31，适用于电信版 ZTE ZXHN G7615V2、ZWRT 和下级路由器拨号的组合。

**当前进度：宽带正常，IPTV 未启用。** 目标是让原装机顶盒走光猫专口，同时让家庭网络中的电视、手机和电脑能看直播。已完成线路核对和网桥修复的离线验证，尚未验证 IPTV 认证或播放。

> **先解决宽带断线风险。** 在当前 r5 上不要点击「应用专网桥连」或「停用专网并归还端口」。两条路径都可能把 `pon` 从 `br-lan` 移除。下一步是构建并核验包含修复的固件。等待构建期间可以核对机顶盒接入方式和运营商参数。

## 1. 现网与目标接线

```text
深圳电信 10G EPON
  └─ G7615V2（管理地址 192.168.1.1）
       ├─ LAN1 ── home-lede 的 eth1 ── PPPoE 上网 ── 家庭网络（现用）
       ├─ LAN2 ── 电信原装机顶盒（计划）
       └─ LAN3 / LAN4 空闲，留一个口供本地维护

计划的家庭直播路径
IPTV 组播 → 光猫 MSD 转 HTTP → home-lede 的光猫管理路由 → 家庭播放器
```

| 项目 | 上次实机核对结果 |
| --- | --- |
| 固件 | [r5](https://github.com/uk-hot/zwrt-g7615v2/releases/tag/zwrt-g7615v2-20261229-357a899-r5)，`r0-357a899`，Linux 7.3.10，`zte/zx279133` |
| 光口 | `EPON_LINK_UP`，`service_ready=1`。IPTV 状态中业务和组播 VLAN 候选均为空 |
| 上网桥 | `br-lan` 含 `lan1 lan2 lan3 lan4 fttr0 pon`，只有 LAN1 有网线链路 |
| 主路由 | `home-lede` 直接在 `eth1` 上发起无标签 PPPoE，已有到光猫管理地址的路由。保持现有拨号和 NAT1 规则 |
| IPTV | `luci-app-zte-iptv`、`zte-iptv-omcproxy`、`zte-iptv-msd` 已内置，三项服务均未启用。入口为 LuCI → 网络 → IPTV 专网 |

光口在线只能确认宽带链路可用。未识别到 VLAN 也无法据此判断 iTV 是否开通。此前短时被动观察没有取得可用的 VLAN 证据。

## 2. 先核实深圳这条线路的参数

优先查原光猫的 IPTV 业务连接、公共组播设置和原装机顶盒的网络设置。若资料缺失，请电信装维核对业务开通状态、接入方式、业务及组播 VLAN、优先级和并发会话限制。

| 参数 | 当前依据与处理方式 |
| --- | --- |
| IPTV 业务 VLAN | `45` 是 r5 预填值，也是[深圳 IPoE 案例](https://www.right.com.cn/forum/thread-8345613-1-1.html)和[深圳桥接案例](https://www.v2ex.com/t/981253)的取值。可作为首个候选，尚未在本线路确认 |
| 独立组播 VLAN | 初始留空。[广州案例](https://www.v2ex.com/t/1026203)记录了 `50`，只有查到本线路的独立组播配置后才填写。避免套用上海 A+B 预设 |
| 802.1p 优先级 | 深圳桥接案例使用 `5`。没有本线路记录时保留默认值 |
| 认证 | 深圳有 IPoE 和 [PPPoE 实例](https://www.right.com.cn/forum/thread-8462537-1-1.html)。先让原装机顶盒自行认证，确认前不在光猫发起第二个会话 |
| 直播方式 | 待确认是 IGMP 组播、带鉴权的 RTSP 单播，还是两者并存。直播、回看和点播需要分别验收 |

用户已提供电视业务资料，字段含义尚未核实。不要凭编号格式猜测用户名、密码或业务标识。账号、密钥、设备标识、含令牌的播放链接和配置备份均留在仓库外。

## 3. 网桥缺陷与修复交付

上游 [Issue #716](https://github.com/fxfall/ZWRT/issues/716) 已由上游修复并关闭，包含可离线运行的最小复现。r5 上的 `/usr/sbin/zte-iptv-ctl` 与上游 [next @ 28403c4](https://github.com/fxfall/ZWRT/blob/28403c4c975c84918144d3f47fed3b26c84a7bdc/package/zte/luci-app-zte-iptv/root/usr/sbin/zte-iptv-ctl#L611-L632) 内容相同。

`get_full_lan_pool()` 排除了不能分配给机顶盒的 `pon`。原来的 `set_bridge_ports()` 用候选端口重写整个网桥，连纯上游模式也会丢掉光口。上游 `master` 现在会在写回时保留原有非候选成员及端口标记。它不会向原本没有 `pon` 的网桥添加光口，也无法自行恢复已丢失的成员。

本地补丁（提交 `08f06f1`）与上游实现相同，已于 2026-12-31 移除，工作流同时改为克隆 `master`。当初补丁的 BusyBox ash 模拟 UCI 和系统服务的 20 项断言通过。下表是离线预期，尚未在线路上执行。

| 操作 | 预期 br-lan 成员 |
| --- | --- |
| 初始、纯上游或停用后 | `lan1 lan2 lan3 lan4 fttr0 pon` |
| 将 LAN2 分给机顶盒 | `lan1 lan3 lan4 fttr0 pon` |
| 从 LAN2 改绑 LAN3 | `lan1 lan2 lan4 fttr0 pon` |

**构建与部署时按以下顺序检查。**

1. 确认触发 Actions 的提交已改为克隆上游 `master`（见[工作流](../.github/workflows/build-zwrt-g7615v2.yml)），修复由上游自带。
2. 核对构建日志、固件 SHA-256 和镜像内的控制脚本。仅凭 manifest 里存在 IPTV 包无法确认修复。r5 旧脚本的 SHA-256 为 `57b88ea278317b953332edf50bb2c1c30248b94062dde4a52b53a41c799ff803`。若仍是此值，停止测试。哈希变化后也要核对写回逻辑。
3. 上次升级的配置备份已清理。变更前重新备份到本地受限目录，确认备份可读，准备好独立维护口和已验证的回退固件。保留配置升级后，先确认宽带和管理路径正常。

## 4. 分阶段开通

### A. 原装机顶盒优先

在已确认包含修复的固件上，进入「网络 → IPTV 专网 → 专网桥连」。选择「二层 VLAN 桥接透传」即 `ipoe_bridge`，上游父接口选 `pon`，只绑定 `lan2`。按第 2 节核对 VLAN。保留 LAN1 给主路由器。

初次关闭「桥接同时启用路由器旁路拨号」、桥接 IGMP Snooping、OMCProxy 和 MSD。应用后先核对 `br-lan` 仍有 `pon` 和 `lan1`，主路由 WAN 在线，再接机顶盒。业务 VLAN 若为 45，单 VLAN 桥接时预期 `br-iptv` 包含 `pon.45` 和 `lan2`。

依次验证机顶盒网络认证、业务登录、直播换台、持续播放、回看和点播。记录每项结果。若认证失败，先复核 VLAN、优先级和接入方式，暂缓家庭直播配置。

### B. 家庭网络看直播

确认线路提供组播后，再启用「单播转换」中的 MSD。先用一个已授权频道验证，成功后再整理 M3U。

| 选项 | 起始设置 |
| --- | --- |
| HTTP 监听 | 仅主 LAN 地址，端口 `4022`。限制为可信家庭网络可访问，检查访问控制，避免公网暴露 |
| 组播和 IGMP 接口 | 先选自动。纯桥接时检查是否选到 `br-iptv`。若加组与收流使用不同 VLAN，按实际方向分别设置，参见[上游双 VLAN 说明](https://github.com/fxfall/ZWRT/issues/23) |
| IGMP 版本 | 先自动，必要时再按局端要求测试 V2 |
| 其他 | 先关闭 FCC、RTSP 和 OMCProxy。通过 HTTP 看直播时无需同时向整个家庭 LAN 转发原始组播 |

家庭播放器测试地址示例为 `http://192.168.1.1:4022/rtp/<组播地址>:<端口>`，需替换为本线路有效的 RTP 频道参数。管理页能打开不代表 4022 可达。若机顶盒正常而播放器无画面，先查 MSD 监听、家庭网络到光猫的路由和访问控制，再查 IGMP 加组及入流计数。

若线路只提供鉴权单播，或回看、点播需要专网地址，先确认运营商授权和并发会话限制，再考虑在原桥上开启旁路认证，使用独立路由表 `108`，保留主宽带默认路由。仅启用 MSD 无法完成运营商鉴权。

## 5. 只读复核与回退

在光猫执行以下命令，分别核对固件、配置中的端口和内核实际桥成员。

```sh
grep DISTRIB_REVISION /etc/openwrt_release
sha256sum /usr/sbin/zte-iptv-ctl
zte-iptv-ctl status | jsonfilter -e '@.enabled' -e '@.mode' -e '@.br_lan.current_ports' -e '@.br_iptv.ports'
ls /sys/class/net/br-lan/brif/
readlink /sys/class/net/pon/master
/etc/init.d/zte-iptv-msd status
```

在主路由器执行以下命令，确认 WAN 在线、仍由 PPPoE 拨号，光猫管理路由走 `eth1`。

```sh
ubus call network.interface.wan status | jsonfilter -e '@.up' -e '@.proto' -e '@.l3_device'
ip -4 route get 192.168.1.1
```

- **宽带中断或光口脱桥**：立即停止调参。通过保留的维护口直连光猫，恢复变更前的网桥和 IPTV 配置，确认 `pon`、`lan1` 都回到 `br-lan`，再检查主路由拨号。不要依赖 r5 的停用按钮恢复宽带。
- **只有家庭播放失败**：先停 MSD，保留已验证的机顶盒桥接。若第二路认证挤掉机顶盒，撤销旁路认证。
- **最终验收**：在维护窗口验证重启后宽带重连、管理页可达、机顶盒和家庭播放器能同时播放。将固件版本、实际 VLAN、认证方式、接口选择及各项结果补回本文，省略凭据。
