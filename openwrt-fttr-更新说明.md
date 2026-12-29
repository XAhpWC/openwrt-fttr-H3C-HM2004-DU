# 更新说明

- 更新时间：2026-12-30 00:04:38（北京时间）
- 适用仓库：`openwrt-fttr-H3C-HM2004-DU`
- 适用机型：H3C HM2004-DU（`airoha/an7581`，profile：`h3c_hm2004-du`）

## 更新记录

### 2026-12-30 00:04:38
- 新增 OpenVPN Server 一键配置支持（与 OpenONU 构建保持一致）：固件内置 `openvpn-openssl`、`openvpn-easy-rsa`、`openssl-util`、`kmod-tun`、`kmod-ovpn-backports`、`luci-compat`；
- 新增中文 LuCI 界面：`luci-app-openvpn-server` + `luci-i18n-openvpn-server-zh-cn`（源码取自 szwjp/luci-app-openvpn-server，已修复与 `openvpn-openssl` 的 `/etc/config/openvpn` 文件冲突），支持一键生成服务端证书、管理客户端、下载 `.ovpn` 配置；
- 工作流新增拉取 `luci-app-openvpn-server` 源码包步骤，配置断言同步校验上述 OpenVPN 相关软件包，缺失时构建提前失败；
- 使用前请在防火墙放行对应 VPN 端口（默认 UDP 1194）并确认 WAN 侧可访问；
- Release 说明现在自动从本文件按构建时间提取对应更新段（匹配不到则取第一条），并作为 `更新说明.txt` 随固件一起上传到 Release 与 artifact。

### 2026-12-29 23:49:06
- 修复编译出的固件没有 FTTR / Mesh 管理界面的问题：原工作流只启用了后端 `openwrt-fttr`（`fttrd`/`fttrctl`）和 `kmod-h3c-fmcs`，未包含独立的 LuCI 前端包；
- 工作流新增克隆 `LazuliKao/luci-app-fttr` 的 `package` 分支到 `ponwrt/package/luci-app-fttr`；
- 构建配置新增 `luci-app-fttr`、`luci-i18n-fttr-zh-cn`（中文界面）以及 `CONFIG_LUCI_APP_FTTR_TOP_LEVEL_MENU=y`（FTTR 作为 LuCI 一级菜单，便于直接找到入口）；
- 构建配置断言同步增加上述三项校验，缺少时构建会提前失败并输出明确错误；
- 其余 Rust 工具链修补、EasyTier 集成、FTTR 后端编译、产物上传与 GitHub Release 流程保持不变。

#### 使用提示
- 刷入本次 Release 固件后，进入 LuCI 即可看到 FTTR 一级菜单，可管理 FTTR 控制器、下联 ONU 设备及 Mesh/光口相关配置；
- HM2004-DU 的 FTTR 光通信功能需要合法获取的 FPGA 固件并放置到设备 `/lib/firmware/FTTR_TOP.sbit`，本仓库及工作流不提供该固件；缺少该文件时界面可正常显示，但光口/Mesh 功能无法正常工作；
- 升级前建议备份现有 `/etc/config/fttr` 与相关配置。

#### 升级方式
- 下载本次 Release 压缩包中的 `*.itb` 固件，通过原有升级流程刷入；
- 工作流文件位于仓库 `.github/workflows/openwrt-fttr-H3C-HM2004-DU.yml`。
