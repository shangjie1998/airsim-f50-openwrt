# F50 音频物料来源与许可台账（PROVENANCE）

> 最后核对：2026-12-31。
> 本文件只记录“东西从哪来、什么版本、怎么校验、能不能再分发”，**不内置任何专有二进制本体**。
> 件数口径：自编档（6.18.60 / 7.3.1）每档 25 个 `.ko`；r26 官方资产档（7.2.8）30 个 `.ko`（29 个官方 + 1 个本项目构建的 `audio_reserve.ko`）。

## 1. 7.2.8 / r26 档（当前真机验证主线）

| 物料 | 来源 | 版本 / 定位 | 校验 | 许可与分发 |
|---|---|---|---|---|
| 29 个音频 `.ko` | <https://github.com/kanoqwq/mifi-sip-audio-assets> Release `audio-r26`，资产 `mu300-audio-modules-7.2.8-aarch64.tar.gz`（9,062,492 B） | 包内 `BUILD.json`，`modules/*.ko`（29），并附 `source/`（GPL 驱动源码）与 `licenses/` | 落到 `payload/7.2.8/`；目录 `KERNEL`：`KREL=7.2.8`、`CONFIG=96239bfc9e8c0e40b61e19308a7ba16a82f086f3b7eae02de4bef04d60212bee`、`TAG=mu300-linux audio-r26` | 内核驱动 GPL-2.0；上游 Release 公开分发，本项目随 `audio-opt` 包再分发并保留其 `licenses/` 与源码出处 |
| `audio_reserve.ko`（第 30 个） | 本项目为内存预留/判活构建，非 r26 官方包内文件 | vermagic 对齐 `7.2.8`；运行期参数 `/sys/module/audio_reserve/parameters/missing` | 打包前 `make-opt.sh` 强校验 vermagic 与目录名一致 | 本项目构建；开机加载脚本 `opt/integration/airsim-audio-reserve`（装为 `/etc/init.d/airsim-audio-reserve`，S10） |
| `agdsp.bin`（6 MiB DSP 固件） | 现存可下载：同上 `audio-r26` Release 资产 `agdsp.bin`（6,291,456 B）<br>最早来源：`dikeckaan/mu300-audio-firmware` Release `v1.0`（**该仓 2026-12-31 核查已 404**） | 与早期 v1.0 为同一文件 | SHA-256 `378ceea78dbf013e10625e71efd6fab487d727e371884ae8daf078da2828b937`；`mu300-audio-dsp install` 校验大小/AUDCP 头/SHA | Unisoc/ZTE 专有。上游工具包 LICENSE 明确“固件与 vendor 参数不属于任何源码仓或其 Release”。**本项目不提交进公开 git、不传到本项目公开 Release**；仅记录来源与 SHA，由使用者自行从上游或自有底包获取 |
| 4 个 DSP profile：`audio_structure` `dsp_vbc` `cvs` `dsp_smartamp` | **不在** `mu300-audio-modules-7.2.8` 包内（已解包核对，只有 `.ko`/源码/许可）；来自同版本 r26 系统镜像/设备 `/lib/firmware/`，或同 SoC Android `audio_params` XML 自行编译 | 落到设备 `/lib/firmware/` | 页面/rpcd 只探测是否在位（`profiles_present`） | Unisoc/ZTE 专有参数，同上，不公开再分发；建议私有备份 |
| 7.2.8 内核/boot 整包 | <https://github.com/kanoqwq/mu300-linux>（7.2.8 线）；刷机/部署说明见 <https://github.com/kanoqwq/mifi-sip-openwrt> 的 `docs/MU300-PLUGIN-PORT.zh-CN.md`、`docs/T551M-DEPLOYMENT.zh-CN.md` | 设备实测 `uname -r` = `7.2.8`，OpenWrt 25.12.5 | 本仓 `payload/7.2.8/KERNEL` 仅存版本/配置指纹，**不含内核镜像** | 内核源码 GPL；整包/rootfs 来自上游项目，按其许可与发布页为准 |

> 说明：r26 模块包内附 `mu300_dma_core.ko`、`snd-pcm-dmaengine.ko` 等，解决了 7.2.8 内核未内建 dmaengine 框架时的模块依赖；这是“不重编内核也能补齐音频驱动”的关键之一。

## 2. 6.18.60 / 7.3.1 自编档

- 每档 25 个 `.ko`，清单见 `module-list.txt`，由本项目按可用驱动点选/构建，落地 `payload/6.18.60/`、`payload/7.3.1/`。
- 驱动移植来源（GPL-2.0）：
  - `dikeckaan/mu300-linux` 的 `upstream/modules/sprd_audio`（主线移植）；
  - Enceka `linux-lts-e5` 的 vendor AGCP DMA 驱动；
  - 5.4 原始驱动见下节 realme 开源内核。
- 构建套件/交叉编译流程见本仓 `docs/经验库/` 与独立的 `airsim-f50-audio-kits` 构建仓（GitHub Actions）。
- 7.3 档的 `mu300-update` 支持属设备本地补丁，换 rootfs 会被上游脚本覆盖，见 `docs/内核矩阵.md`。

## 3. 5.4 厂商档与闭源用户态工具

来源记录沿用 `src/plugin/packaging/openwrt-audio/sources.json`（5.4 独立音频层，勿与 7.2.8 主线混用）：

- 5.4 内核源码：<https://github.com/Enceka/android_kernel_zte_ums9620_mifi_u30air>，commit `b50db5b6224c11db42a246e8fcdaad1e1d59f478`，归档 SHA `857c5fd7…a81ef1`。
- 5.4 音频驱动：`kai-wu-cortex/mu300-audio` commit `53cbe6a7344b7fa175ff87a73630f05e5862f483`，原作者 dikeckaan 及贡献者；补丁 `guard-reservation.patch`、`startup-check.patch`；GPL-2.0 驱动 / MIT 脚本。
- 闭源/预编译用户态工具归档 `mu300-audio-5.4.tar.gz`（含 `mu300-voice`、`mu300-hfp`、`ctlset`、`pcmhost`、`mu300-audio-dsp` 旧版、service/hooks 与 `licence/`）：
  - 归档版本 v1.0.5，SHA-256 `8e2eb2774c485a2df4e28e4e77592a457ffbb626f1dace3b6d1cdc338b786e2b`；
  - `sources.json` 记录的历史保存地址：`https://github.com/kai-wu-cortex/airsim-mu300/releases/download/v0.1.0-r12/mu300-audio-5.4.tar.gz`（仅取用户态二进制与许可，**不使用其中的内核模块**）；
  - 本仓留存：`parts/audio/thirdparty/mu300-audio-5.4.tar.gz`（git 跟踪）与自有 Release `audio-opt-v1.0.5` 资产；`audio-opt 1.1.0` 的安装器 `TOOLS_TAG` 指向 `audio-opt-v1.1.0`，发版时需把同一 tar 挂到新 tag。
  - 包内 `licence/LICENSE` 口径：内核驱动 GPL-2.0（含 realme 开源发布的 `kernel/5.4/audio_driver`，revision `4381465ccaf87fcf3215b9cd42f4a685df40e5e0`），脚本/工具 MIT（Copyright (c) 2026 dikeckaan）；**AGDSP 固件与 vendor 参数不在该许可覆盖范围内**。

## 4. 本项目自研/自维护件

- `parts/audio/opt/bin/mu300-audio-dsp`：DSP 场景编排/安装脚本（权威 SHA-256 `dc787b25370a004758f1db2253132f081c6911ae42ffd26f67ff81178913ab07`），`make-opt.sh` 打包时逐位校验。
- `parts/audio/opt/install.sh`、`parts/audio/opt/integration/airsim-audio-reserve`、`make-opt.sh`、`build-krel.sh`。
- 主插件开机选择逻辑 `src/plugin/packaging/openwrt/root/usr/lib/airsim/prepare`、rpcd `overlay/f50/files/usr/libexec/rpcd/airsim-audio`、一键安装器 `airsim-audioopt-install`、刷机自检 `airsim-postflash-check`、LuCI 音频页 `www/.../view/airsim/audio.js`。
- 通话后端 Go 源码 `src/plugin/internal/audio/`、`src/plugin/cmd/airsim-mu300d/`（编译产物不入库，随主包 Release 发布）。
- `mu300-at` 是本项目维护的 POSIX shell 包装脚本，底层仍依赖厂商 modem/RIL 提供的 AT 通道。

## 5. 上游可达性核查（2026-12-31，未登录匿名访问）

| 地址 | 状态 |
|---|---|
| <https://github.com/kanoqwq/mifi-sip-openwrt> | 200 |
| <https://github.com/kanoqwq/mifi-sip-audio-assets> 与 Release `audio-r26` | 200 |
| <https://github.com/kanoqwq/mu300-linux> | 200 |
| <https://github.com/dikeckaan/mu300-linux> | 200 |
| <https://github.com/dikeckaan/mu300-audio-firmware>（旧固件源） | **404** |
| <https://api.github.com/repos/shangjie1998/airsim-f50-openwrt/releases/tags/audio-opt-v1.0.5> | 200（含旧两内核包与 `mu300-audio-5.4.tar.gz`） |

## 6. 分发与留存口径

1. GPL 的 `.ko`/驱动源码与 MIT 脚本：可随 `audio-opt` 包和 Release 分发，保留上游许可、版本与本台账链接。
2. `agdsp.bin`、4 个 profile：版权归 Unisoc/ZTE，上游许可明确不授权再分发；**不写入本项目公开 git 历史、不上传本项目公开 Release**。个人恢复走：上游公开搬运地址（仅 `agdsp.bin`，SHA 锁定）、自有 r26 底包提取、或私有备份。若需要“全部从自己的地址下载”，应使用**私有仓库/私有 Release**，不要放进当前公开仓。
3. `mu300-audio-5.4.tar.gz` 为历史已入库/已发 Release 的预编译归档，沿用固定 SHA；其内部许可以包内 `licence/` 为准，后续如上游主张权利再改为仅私有留存。
4. 内核/rootfs 整包不由本仓构建发布；重刷 7.2.8 需先具备 kanoqwq r26 线底包。
