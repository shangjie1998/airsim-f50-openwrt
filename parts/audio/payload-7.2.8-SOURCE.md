# 7.2.8 音频模块物料来源与哈希清单（F50 / UMS9620 / MU300）

> 日期：2026-12-28　状态：**实验性** —— DSP 控制通道应答正常、profile 已入 DSP，但 PCM 数据通路尚未实测出声（53 播放 EIO、16 采集无后端 DAI），真实通话未验。请勿与 6.18.60 / 7.3.1 稳定档混标。

## 一、档位背景

- 设备内核：`7.2.8 #132 SMP PREEMPT Thu Dec 24 15:19:24 UTC 2026`，OpenWrt 25.12.5 armsr/armv8。
- 内核配置：`CONFIG_SOUND=n`、`CONFIG_DMADEVICES=n`（与 6.18.60 / 7.3.1 的 SND=y 档相反），ALSA 基础层与 DMA 框架必须外挂 ko。
- KERNEL 元数据：`CONFIG=96239bfc9e8c0e40b61e19308a7ba16a82f086f3b7eae02de4bef04d60212bee`，`TAG=mu300-linux audio-r26`。
- 全部 30 个 ko 的 `vermagic=7.2.8`（打包前由 make-opt 闸按 audio_reserve.ko 复核）。

## 二、收录清单（共 30 个 ko，现场实测 30/30 哈希一致）

### A. 官方 r26 资产包（29 个，语音通路驱动主体）

- 来源仓库：`kanoqwq/mifi-sip-audio-assets`，release `audio-r26`
- 资产：`mu300-audio-modules-7.2.8-aarch64.tar.gz`（SHA256 `d27f5b52359723f62aa1fd499ba36f673199d9076e9b08af7190a55acc6c54ed`）
- 编译基线：`kanoqwq/mu300-linux` 7.2.8 内核树 + sprd_audio 源码（BUILD.json 记录 .config / Module.symvers / utsrelease.h / Image 哈希）。
- 内含 `mu300_dma_core.ko`，外挂自提供 dmaengine 框架核心，补上内核缺的 DMADEVICES。

| 模块 | SHA256 |
|---|---|
| `agdsp_access.ko` | `b0f40166c99ca7e2e41c4b75dabd642759518dd8d801988d3d63128933af52c5` |
| `audio-dsp-dump.ko` | `d90e89d487fdffb47482b758b58d053c7d367ac9319562fdea194f2e22ec3dd8` |
| `audio-pipe.ko` | `6444459360b4882de5d6ba4646bd164003dc632bbf2a4f8144b20cb5a14e2e88` |
| `audio_mem.ko` | `da0b4d0800e68cb8c623c304216c410fe91d60cfa5ed4b115e1fe0cf5cdf32a9` |
| `audio_sipc.ko` | `83f0a9ab0cdcf4e80b04cf2288c9df5ac9cce4154aba004b66d930b5c54942d3` |
| `mcdt_hw_r2p0.ko` | `de2be0b4b791ba7c74e65af8e171bbef5d4bada2da979166bd8d78d7381ebccc` |
| `mu300_dma_core.ko` | `6ca70a2230a312fe660883b7318bf237d709b2d73eaa5e50671dcee28b455ebb` |
| `snd-compress.ko` | `50ae98fb73a82c3045ca2564cf26b044b9a809d2ad40a1f635a8342abc77eb50` |
| `snd-hwdep.ko` | `aaba8a4e0a39e8bdad9f739b452cac074457abde7c19e1153e98a0a4be409810` |
| `snd-pcm-dmaengine.ko` | `a408863c8804779f3f56a57eead35592a15dbd24d31ab25f5c94aff658f29d2c` |
| `snd-pcm.ko` | `3b23377499f45edd1b5394d4dadd0e33900fe8646b0ce0e2154c3c79edf1e521` |
| `snd-soc-core.ko` | `28a597f061115755d28f2af6348f3f3d0e90617818306e31a046bcc4dd0aa8d9` |
| `snd-soc-sprd-card.ko` | `b6e35f223b14d9c2ac0294f70c4fe3318c709e96efce1c482018ac115fb5e8a7` |
| `snd-soc-sprd-codec-ump9620-power-dev.ko` | `00a060dd30f60f7b6870ccdccb6e0bcfccfe45a4dc091108d46f89b54f2c585b` |
| `snd-soc-sprd-codec-ump9620-power.ko` | `aaf417489e0609bfd9c43af5b92c22475a575d12dff13a5c41331cf96c65717b` |
| `snd-soc-sprd-codec-ump9620.ko` | `df77fe15ca44a654e774d9b35af9a2502c8ca92d3110e6619e278d66cedaf0f5` |
| `snd-soc-sprd-dummy-codec.ko` | `12fce9b9e3c6da7b762b22ec53bc524697c2b854fb743f903936d8a148062e95` |
| `snd-soc-sprd-vbc-fe.ko` | `7c7143e73bdadcf015798102977395ac8213e9e4d383b102bf1ceddbac4be8b0` |
| `snd-soc-sprd-vbc-v4.ko` | `d8cc6efb2881a38c9f8656c0ac3dfe24ebbbbb0a6ee02df811ace837c4c34cc4` |
| `snd-timer.ko` | `925842009fb47e06f140a04cac6fb043d5a81af13e98cea20f65593b83c98dbb` |
| `snd.ko` | `977c0ee7c5a917f15e8a0805b076fca89bb8c61ad77d65eedb9f8781ec5f83e4` |
| `soundcore.ko` | `4b71fdb9d16cd77027674adb12f98d83e2fc3caf8e531ae4df6e769cbb1467e5` |
| `sprd-compr-2stage-dma.ko` | `7c45baa7fd42b84c21474dcc7424373801e7623eaa16f897cf7b984fe135bf46` |
| `sprd-dma.ko` | `a53c3cbcc1138b7e87aef5198e07427c17bc5c896495dd3963b1d6466932ab79` |
| `sprd-dmaengine-pcm.ko` | `0374b629046b3b4def88b5f711c083ff1ae7371fb89a937cc3b39a7533d3c125` |
| `sprd-platform-pcm-routing.ko` | `86aacc4ee650984738c9db4c728df22a1df03fc6dc3483e6e44d9d50dfdee1fd` |
| `sprd_apipe.ko` | `1c719a64e41a5202a446876b088302a6f55f69e5809fbdd8f4fddfbc9b69bb30` |
| `sprd_audcp_boot.ko` | `b1c79cf173e00d49f5a4d713006c16d96ea0fe042524fe1e39cc8fb0df8dfce5` |
| `sprd_audcp_dvfs.ko` | `4aec2f6c8afca37d5cb03455ec437cc8483dbf964db6b537ed304c8e8eda75e9` |

### B. 自编 kit（1 个，仅内存预留，非语音通路驱动）

| 模块 | SHA256 | 说明 |
|---|---|---|
| `audio_reserve.ko` | `bc056b83e00030fda7187092888ccd16e15b11fe17143090a5dad6998c7555f8` | 预留 DSP 物理内存（DDR32 0xaf700000/0x300000、DSPBIN 0xafa00000/0x600000）；来自 GitHub Actions 7.2.8 自编包。 |

## 三、明确未收录（自编失败 / 未上机 / 受合规约束）

- **自编 kit 其余 29 个 ko**（含 r26 包没有的 snd-aloop / snd-dummy / snd-hrtimer 等）：隔离在现场 `modules/7.2.8.selfbuild/`，未上机、未生效，**不进本配件包**。
- **固件镜像** `agdsp.bin`（6 MiB，SHA256 `378ceea78dbf013e10625e71efd6fab487d727e371884ae8daf078da2828b937`）与 4 个 profile blob（audio_structure / cvs / dsp_vbc / dsp_smartamp，无后缀）：Unisoc 专有产物，**不进公开仓**，走外部归档（Release 资产 + 固定 SHA256），install 时按需取回并校验。
- **闭源 ELF 工具**（mu300-voice / mu300-hfp / ctlset / pcmhost）：不属于本目录，沿用 `thirdparty/mu300-audio-5.4.tar.gz` 外部归档；自研文本脚本 `mu300-audio-dsp` 随 opt/bin 走。

## 四、上游关系（避免混项目）

| 仓库 | 角色 | 与本目录的关系 |
|---|---|---|
| `kanoqwq/mu300-linux` | 固件 / 内核本体 + 7.2.8 构建树 | 29 个 ko 的编译基线，不是直接上机的包 |
| `kanoqwq/mifi-sip-audio-assets` | 独立音频资产仓库 | 29 个 ko 打成 r26 包，即本目录 A 组来源 |
| `kanoqwq/mifi-sip-openwrt` | SIP 网关整包 | 把 assets 驱动 + Go 后端 + agdsp.bin 打成 continuous 整包 |

## 五、复核方式

```sh
# 落地目录与现场逐位比对（现场 SSH 后）
shasum -a 256 payload/7.2.8/*.ko
# vermagic 复核
grep -ao 'vermagic=[^ ]*' payload/7.2.8/*.ko | sort | uniq -c
```
