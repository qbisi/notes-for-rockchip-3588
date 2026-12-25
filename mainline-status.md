RK3588 Mainline Kernel support
==============================

This table lists the hardware features available by RK3588/RK3588S. The SoC
(System on a Chip) column is about kernel driver support. Then there is one
column for each board used by Collabora's engineers. Those are about the
current status of the board DT (device tree). Note, that we are mainly
focusing on the Rock 5B.

If a version is provided, that's the first kernel version supporting this
feature. "n/a" means "not available/applicable". For example the Rock 5A
is based on RK3588S and that does not have HDMI-RX. Other than that there
is "sent" used when things have been sent to the upstream mailinglists for
review and "ready" for things available from our integration branch. Those
are close to upstream quality and either close to being send upstream for
review or blocked by a missing feature.

|                              | SoC            | Rock 5A        | Rock 5B        | Rock 5B+       | EVB1           | Notes |
| ---------------------------- | -------------- | -------------- | -------------- | -------------- | -------------- | ----- |
| PHY naneng combphy           | {+ 6.4-rc1 +}  | {+ 6.8-rc1 +}  | {+ 6.8-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.7-rc1 +}  | DONE  |
| PHY SNPS PCIe3               | {+ 6.6-rc1 +}  | `n/a`          | {+ 6.7-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.7-rc1 +}  | DONE  |
| PHY inno usb2                | {+ 6.6-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.6-rc1 +}  | DONE  |
| PHY usbdp                    | {+ 6.10-rc1 +} | {+ 6.10-rc1 +} | {+ 6.10-rc1 +} | {+ 6.16-rc1 +} | {+ 6.10-rc1 +} | DONE  |
| PHY MIPI CSI DPHY (inno)     | {+ 6.18-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| PHY MIPI CSI DCPHY (samsung) | sent           | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv10](https://lore.kernel.org/linux-rockchip/20261224-dcphy-rx-v1-v10-0-cbec238464e8@gmail.com/) |
| PMIC (rk806)                 | `n/a`          | {+ 6.6-rc1 +}  | {+ 6.5-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.5-rc1 +}  | DONE  |
| I2C Regulator (rk8602)       | `n/a`          | {+ 6.6-rc1 +}  | {+ 6.4-rc1 +}  | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| cpufreq                      | {+ 6.11-rc1 +} | {+ 6.11-rc1 +} | {+ 6.11-rc1 +} | {+ 6.16-rc1 +} | {+ 6.11-rc1 +} | DONE  |
| PCIe3                        | {+ 6.6-rc1 +}  | `n/a`          | {+ 6.7-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.7-rc1 +}  | DONE  |
| PCIe2                        | {+ 6.6-rc1 +}  | {+ 6.12-rc1 +} | {+ 6.7-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.7-rc1 +}  | DONE  |
| Ethernet                     | {+ 6.1-rc1 +}  | {+ 6.3-rc1 +}  | `n/a`          | `n/a`          | {+ 6.3-rc1 +}  | DONE  |
| USB 2                        | {+ 6.5-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.6-rc1 +}  | DONE  |
| USB 3 DRD                    | {+ 6.10-rc1 +} | {+ 6.10-rc1 +} | {+ 6.10-rc1 +} | {+ 6.16-rc1 +} | {+ 6.10-rc1 +} | DONE  |
| USB 3 Host                   | {+ 6.7-rc1 +}  | {+ 6.8-rc1 +}  | {+ 6.8-rc1 +}  | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| USB-C (fusb302)              | `n/a`          | `n/a`          | {+ 6.18-rc1 +} | {+ 6.18-rc1 +} | {+ 6.10-rc1 +} | DONE  |
| eMMC                         | {+ 6.0-rc1 +}  | {+ 6.3-rc1 +}  | {+ 6.3-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.3-rc1 +}  | DONE  |
| SD Card                      | {+ 6.4-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.5-rc1 +}  | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| SDIO                         | {+ 6.5-rc1 +}  | `n/a`          | {+ 6.7-rc1 +}  | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| SATA                         | {+ 6.5-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | {+ 6.6-rc1 +}  | DONE  |
| Timer                        | {+ 6.4-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| OTP                          | {+ 6.5-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| **Display Controller (VOP)** | {+ 6.8-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| - 8K support                 | sent           | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv3](https://lore.kernel.org/linux-rockchip/20261116084555.1061-1-kernel@airkyi.com/) |
| - HDMI                       | {+ 6.13-rc1 +} | {+ 6.13-rc1 +} | {+ 6.13-rc1 +} | {+ 6.16-rc1 +} | {+ 6.13-rc1 +} |       |
|  -- HDMI PHY                 | {+ 6.9-rc1 +}  | {+ 6.13-rc1 +} | {+ 6.13-rc1 +} | {+ 6.16-rc1 +} | {+ 6.13-rc1 +} | DONE  |
|  -- HDMI Bridge              | {+ 6.13-rc1 +} | {+ 6.13-rc1 +} | {+ 6.13-rc1 +} | {+ 6.16-rc1 +} | {+ 6.13-rc1 +} | DONE  |
|  -- HDMI Second Port         | {+ 6.15-rc1 +} | {- TODO -}     | {+ 6.15-rc1 +} | {+ 6.16-rc1 +} | {+ 6.15-rc1 +} |       |
|  -- HDMI 4K30 support        | {+ 6.15-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  -- HDMI 4K60 support        | {+ 7.5-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  -- HDMI FRL support         | sent           | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv1](https://lore.kernel.org/linux-rockchip/20261223-hdmi21-frl-v1-0-ec4c74878c2e@collabora.com/); Fixed Rate Link is needed for resolutions above 4K60 (HDMI 2.1) |
|  -- HDMI Audio               | {+ 6.15-rc1 +} | {- TODO -}     | {+ 6.15-rc1 +} | {+ 6.16-rc1 +} | {+ 7.5-rc1 +}  |       |
|  -- HDMI CEC                 | {+ 6.19-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  -- HDMI ARC                 | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|  -- HDCP                     | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
| - eDP                        | {+ 6.16-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  -- eDP PHY                  | {+ 6.15-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| - DSI                        | {+ 6.16-rc1 +} | `n/a`          | `n/a`          | `n/a`          | {+ 7.5-rc1 +}  | DONE  |
|  -- DSI PHY                  | {+ 6.15-rc1 +} | `n/a`          | `n/a`          | `n/a`          | {+ 7.5-rc1 +}  | DONE  |
|  -- DSI Bridge               | {+ 6.14-rc1 +} | `n/a`          | `n/a`          | `n/a`          | {+ 7.5-rc1 +}  | DONE  |
| - DP1.4 USB-C AltMode        | WIP            | `n/a`          | {- TODO -}     | {- TODO -}     | {- TODO -}     | [PATCHv13](https://lore.kernel.org/dri-devel/20261212-synopsys-dw-dp-improvements-v13-0-0570a9844237@collabora.com/) |
|  -- DP Bridge                | {+ 6.18-rc1 +} | `n/a`          | {- TODO -}     | {- TODO -}     | {- TODO -}     | DONE, some DT binding updates required for proper USB-C AltMode support |
|    -- Audio                  | sent           | `n/a`          | {- TODO -}     | {- TODO -}     | {- TODO -}     | [PATCHv13](https://lore.kernel.org/dri-devel/20261212-synopsys-dw-dp-improvements-v13-0-0570a9844237@collabora.com/) |
| M2 E                         | `n/a`          | {+ 6.12-rc1 +} | {+ 6.7-rc1 +}  | `n/a`          | `n/a`          | DONE  |
| M2 M                         | `n/a`          | `n/a`          | {+ 6.7-rc1 +}  | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| Headphone Jack Playback      | `n/a`          | {+ 6.6-rc1 +}  | {+ 6.4-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.8-rc1 +}  | DONE  |
| Headphone Jack Record        | `n/a`          | {+ 6.6-rc1 +}  | {+ 6.4-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.8-rc1 +}  | DONE  |
| Real Time Clock (RTC)        | `n/a`          | `n/a`          | {+ 6.4-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.3-rc1 +}  | DONE  |
| HW crypto engine             | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [slower than ARMv8 cryptographic extensions](https://lore.kernel.org/linux-rockchip/20260818185810.GA7030@quark/) |
| Random Number Generator      | {+ 6.15-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| UART                         | {+ 6.0-rc1 +}  | {+ 6.3-rc1 +}  | {+ 6.3-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.3-rc1 +}  | DONE  |
| GPIO                         | {+ 6.0-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| Pinmux                       | {+ 5.19-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| Interrupts                   | {+ 6.3-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| GICv3 ITS support            | {+ 6.4-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| PWM                          | {+ 6.3-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| PWM FAN                      | `n/a`          | {+ 6.6-rc1 +}  | {+ 6.4-rc1 +}  | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| SPI                          | {+ 6.1-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| I2C                          | {+ 6.0-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| I2S                          | {+ 6.2-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.4-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.8-rc1 +}  | DONE  |
| CAN                          | {+ 7.3-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| SPDIF                        | {+ 6.15-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| SFC (Flash Controller)       | {+ 6.7-rc1 +}  | {+ 6.11-rc1 +} | {+ 6.11-rc1 +} | {+ 6.16-rc1 +} | `n/a`          | DONE  |
| DFI                          | {+ 6.7-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE (DDR memory utilization for perf) |
| DMC                          | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          | Dynamic Memory Controller (memory frequency scaling) |
| ADC                          | {+ 6.5-rc1 +}  | {+ 6.6-rc1 +}  | {+ 6.5-rc1 +}  | {+ 6.16-rc1 +} | {+ 6.7-rc1 +}  | DONE  |
| Thermal ADC                  | {+ 6.4-rc1 +}  | {+ 6.11-rc1 +} | {+ 6.11-rc1 +} | {+ 6.16-rc1 +} | {+ 6.11-rc1 +} | DONE  |
| Watchdog                     | {+ 6.4-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| Mailbox                      | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          | compatible driver since v4.6-rc1, but missing DT binding for RK3588 |
| GPU                          | {+ 6.10-rc1 +} | {+ 6.13-rc1 +} | {+ 6.10-rc1 +} | {+ 6.16-rc1 +} | {+ 6.10-rc1 +} | DONE  |
| NPU                          | {+ 6.18-rc1 +} | {- TODO -}     | {+ 6.18-rc1 +} | {+ 6.18-rc1 +} | {+ 7.5-rc1 +}  |       |
| ISP                          | sent           | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv3](https://lore.kernel.org/linux-media/20260827-rkisp2-v3-0-e91ff0a604d6@ideasonboard.com/) |
| Fish Eye Correction (FEC)    | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
| RGA2                         | {+ 6.12-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
| RGA3                         | {+ 7.2-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv2 for multi-core support](https://lore.kernel.org/linux-media/20260916-spu-rga3multicore-v2-0-23aa2cb74e61@pengutronix.de/) |
| Image Enhancement Processor (IEP2) | sent     | `n/a`        | `n/a`          | `n/a`          | `n/a`          | [PATCHv2](https://lore.kernel.org/linux-media/20261128-iep2-v6-0-5f4f10a0dbeb@gmail.com/) |
| HDMI Input                   | {+ 6.15-rc1 +} | `n/a`          | {+ 6.15-rc1 +} | {+ 6.16-rc1 +} | {+ 6.17-rc1 +} |       |
|  - CEC                       | {+ 6.15-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  - Audio                     | {+ 7.4-rc1 +}  | `n/a`          | {- TODO -}     | {- TODO -}     | {- TODO -}     | [PATCHv4](https://lore.kernel.org/linux-media/20260721064115.64809-1-royalnet026@gmail.com/) (DT side still missing) |
|  - HDCP                      | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
| **Video Capture (VICAP)**    | {+ 7.2-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  - Digital Video Port (DVP)  | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          | Note: is there HW that exposes that? |
|  - MIPI CSI Hosts            | {+ 7.2-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|  - MUX/TOISP                 | WIP            | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|  - SCALER                    | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
| **Media Encoder**            | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|  - **VEPU121**               | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- H.264                   | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- JPEG                    | {+ 6.12-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | missing multi-core support |
|  - **VEPU580**               | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- H.265                   | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- H.264                   | WIP            | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [Detlev Casanova and Daniel Almeida are working on rkvenc, which will use Mesa and Vulkan Video API and thus it will be quite different from existing V4L2 codec drivers.](https://lore.kernel.org/linux-media/082e1141c38205222a91abf13b1a97d9a00e117a.camel@collabora.com/), [LPC talk from Nicolas](https://lpc.events/event/20/contributions/2354/) |
| **Media Decoder**            | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|  - **VDPU121**               | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- VC1                     | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- VP8                     | {+ 6.12-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|   -- MPEG-1                  | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- MPEG-2                  | {+ 6.12-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|   -- MPEG-4                  | {+ 6.12-rc1 +} | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|   -- H.263                   | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- JPEG                    | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|  - **VDPU381**               | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|   -- H.264                   | {+ 7.0-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE, missing multi-core support (see improvements section) |
|   -- H.265                   | {+ 7.0-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE, missing multi-core support (see improvements section) |
|   -- VP9                     | sent           | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv1](https://lore.kernel.org/linux-media/20260726-b4-add-rkvdec2-vp9-vdpu381-v1-0-180fb2d1f10c@gmail.com/) |
|   -- AVS2                    | {- TODO -}     | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|  - **VDPU720**               | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- JPEG                    | sent           | `n/a`          | `n/a`          | `n/a`          | `n/a`          | [PATCHv8](https://lore.kernel.org/linux-media/20261123-rockchip-jpegdec-v8-0-3316cd31b043@pengutronix.de/) |
|  - **VDPU981**               | `n/a`          | `n/a`          | `n/a`          | `n/a`          | `n/a`          |       |
|   -- AV1                     | {+ 6.7-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |
|    - AV1 IOMMU               | {+ 7.2-rc1 +}  | `n/a`          | `n/a`          | `n/a`          | `n/a`          | DONE  |

Git branch with basic rk3588 hardware enablement (**WILL BE REBASED!**):
 * https://gitlab.collabora.com/hardware-enablement/rockchip-3588/linux

RK3588 Improvements (pending)
=============================

 * NPU: Support standalone DPU/PPU tasks and pipelined workloads: [PATCHv1](https://lore.kernel.org/linux-kernel/20260217-accel-rocket-clean-base-v1-0-d72354325a25@r-sc.ca/)
 * NPU: DVFS support: [PATCHv2](https://lore.kernel.org/linux-rockchip/20260922080114.44662-1-royalnet026@gmail.com/)
 * V4L2 stateless codec tracepoint support: [PATCHv6](https://lore.kernel.org/linux-rockchip/20261211-v4l2-add-ftrace-v6-0-6204ba8e0db8@collabora.com/)
 * USBDP PHY fixes for DisplayPort usage - part 4: [PATCHv17](https://lore.kernel.org/linux-phy/20261114-b4-rockchip-usbdp-cleanup-part3-v17-0-1af5f566408e@collabora.com/)
 * I2C SCL Debounce support: [PATCHv3](https://lore.kernel.org/linux-rockchip/20260402141927.7216-1-linux.amoon@gmail.com/)
 * VDPU381 multi-core support for H.264/H.265: [PATCHv3](https://lore.kernel.org/linux-media/20261211-rkvdec-multicore-v3-0-4046795546a1@collabora.com/)
 * HDMI Variable Refresh Rate (VRR): [PATCHv2](https://lore.kernel.org/linux-rockchip/20261105-vrr-limiter-uapi-v2-0-55f4215be2c2@collabora.com/)
 * HDMI PHY supplies: [PATCHv1](https://lore.kernel.org/linux-rockchip/20261224-rk3576-hdmi-supplies-v1-0-de2670cf7eb9@flipper.net/)
 * V4L2 HW usage stats for rkvdec and hantro: [PATCHv7](https://lore.kernel.org/linux-media/20261209-v4l2-add-fdinfo-v7-0-ae4a290985b7@collabora.com/)
 * Support for GPIO based HPD in ePD controller: [PATCHv9](https://lore.kernel.org/linux-rockchip/20261207110112.2487420-1-damon.ding@rock-chips.com/)
 * CAN TX stall fix: [PATCHv10](https://lore.kernel.org/linux-rockchip/20261119-rockchip-canfd-restart-close-v10-0-df23913aa33a@qq.com/)
 * Designware DisplayPort HDR support: [PATCHv1](https://lore.kernel.org/linux-rockchip/20260808095749.9428-1-royalnet026@gmail.com/)
 * ARM SMMU v3 power management: [PATCHv11](https://lore.kernel.org/linux-arm-kernel/20260929034510.2023173-1-praan@google.com/)
 * GPIO hibernation restore fix: [PATCHv2](https://lore.kernel.org/linux-rockchip/20261108-b4-gpio-rockchip-hib-v2-1-27d3d510cb73@iav.lv/)
 * Generic USB-C DP-AltMode Hotplug bridge: [PATCHv13](https://lore.kernel.org/linux-rockchip/20251208015500.94-1-kernel@airkyi.com/)
 * PCIe IOMMU runtime PM support: [PATCHv11](https://lore.kernel.org/linux-pci/20260929034510.2023173-1-praan@google.com/)
 * VOP2 clocking, sync polarity and window fixes: [PATCHv4](https://lore.kernel.org/linux-rockchip/20261119-vop2-fixes-v4-0-4b8f5e7148c9@gmail.com/)
 * Pair different USB controllers for USB2 and USB3: [PATCHv6](https://lore.kernel.org/linux-usb/20261119-usb-port-pairing-v6-0-32bd7e36e426@gmail.com/)
 * Recover the Rockchip VPUs from faults and timeouts: [PATCHv4](https://lore.kernel.org/linux-rockchip/20261206-hantro-robust-v4-0-b99d33a5ec6d@gmail.com/)
 * PHP IOMMU support: [PATCHv1](https://lore.kernel.org/linux-rockchip/20261113-mmu600-php-v1-0-231196049a3b@gmail.com/)

RK3588 Improvements (merged)
============================

 * FUSB302 race condition fix (6.17-rc1): [PATCHv1](https://lore.kernel.org/all/20250704-fusb302-race-condition-fix-v1-1-239012c0e27a@kernel.org/)
 * PCIe ASPM L0S capability (6.16-rc1): [PATCHv4](https://lore.kernel.org/linux-rockchip/1744850111-236269-1-git-send-email-shawn.lin@rock-chips.com/)
 * AV1 4K support (6.17-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20250217-b4-hantro-av1-clock-rate-v2-1-e179fad52641@collabora.com/)
 * HDMI DDC drive strength (6.17-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20250522020537.1884771-1-andyshrk@163.com/)
 * HDMI YUV420 support infrastructure (6.17-rc1): [PATCHv5](https://lore.kernel.org/dri-devel/20250527-hdmi-conn-yuv-v5-0-74c9c4a8ac0c@collabora.com/)
 * HDMI PHY color depth management (6.16-rc1): [PATCHv6](https://lore.kernel.org/linux-rockchip/20250318-phy-sam-hdptx-bpc-v6-0-8cb1678e7663@collabora.com/)
 * GPU Power Domain fix (6.16-rc1): [PATCHv6](https://lore.kernel.org/linux-rockchip/20250220-rk3588-gpu-pwr-domain-regulator-v6-0-a4f9c24e5b81@kernel.org/)
 * eMMC command queuing engine support (6.11-rc1): [PATCHv1 CQE](https://lore.kernel.org/all/20240530215547.2192457-1-heiko@sntech.de/)
 * PCIe endpoint mode support (6.11-rc1): [PATCHv5](https://lore.kernel.org/all/20240607-rockchip-pcie-ep-v1-v5-0-0a042d6b0049@kernel.org/)
 * Improved linked clock gate support (6.14-rc1): [PATCHv12](https://lore.kernel.org/linux-rockchip/20241211165957.94922-1-sebastian.reichel@collabora.com/)
 * Unified `HIWORD_UPDATE` macros (6.18-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/20250825-byeword-update-v3-0-947b841cdb29@collabora.com/)
 * Fix Thermal GRF warning (6.18-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20250820-thermal-rockchip-grf-warning-v2-0-c7e2d35017b8@kernel.org/)
 * HDMI PHY fixes (6.19-rc1): [PATCH](https://lore.kernel.org/linux-rockchip/20251028-phy-hdptx-fixes-v1-0-ecc642a59d94@collabora.com/)
 * HDMI high color depth support (6.19-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/20251021-rk3588-10bpc-v3-0-3d3eed00a6db@collabora.com/)
 * HDMI PHY 461.10125 MHz fix (7.0-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20251221-phy-hdptx-pll-fix-v2-0-ae4abf7f75a1@collabora.com/)
 * HDMI PHY FRL support (7.0-rc1): [PATCHv6](https://lore.kernel.org/linux-rockchip/20260113-phy-hdptx-frl-v6-0-8d5f97419c0b@collabora.com/)
 * VOP2 atomic uAPI cleanup (7.0-rc1): [PATCHv5](https://lore.kernel.org/linux-rockchip/20251215-vop2-atomic-fixups-v5-0-83463c075a8d@collabora.com/)
 * Expand S/PDIF Features needed for DP audio (7.0-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/177033773886.236064.14543193521688333504.b4-ty@kernel.org/)
 * HDMI-RX TF-A detection (7.0-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/20251210160006.528997-1-dmitry.osipenko@collabora.com/)
 * Network GMAC cleanups (7.0-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/aYMN2gZMfLPKuukG@shell.armlinux.org.uk/)
 * AV1 CDEF computation fix (7.0-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20251209103401.21943-1-benjamin.gaignard@collabora.com/)
 * AV1 tx mode bit fix (7.0-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20251209103417.21966-1-benjamin.gaignard@collabora.com/)
 * AV1 file info buffer size fix (7.0-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/20260114090710.71473-1-benjamin.gaignard@collabora.com/)
 * Limit HDMI infoframes (7.0-rc1): [PATCHv4](https://lore.kernel.org/linux-rockchip/20260107-limit-infoframes-2-v4-0-213d0d3bd490@oss.qualcomm.com/)
 * Improve handling missing short/long term RPS in rkvdec (7.0-rc6): [PATCHv1](https://lore.kernel.org/linux-rockchip/20260123192244.1441637-1-detlev.casanova@collabora.com/)
 * Synopsys CSI2 receiver fixes (7.0-rc6): [PATCHv1](https://lore.kernel.org/linux-media/20260216-snps-csi2rx-v1-0-747bc7408f87@collabora.com/)
 * USB-C mux fixes for Rockchip USBDP (7.1-rc1): [PATCHv2](https://lore.kernel.org/linux-usb/20260223-typec-mux-duplication-fix-v2-0-0402fefc222e@collabora.com/)
 * fusb302 support for DRM (7.1-rc1): [PATCHv1](https://lore.kernel.org/linux-usb/20260310-fusb302-drm-dp-hpd-bridge-v1-1-ffd41ef9afe3@collabora.com/)
 * Background color support (7.1-rc1): [PATCHv8](https://lore.kernel.org/linux-rockchip/20260303-rk3588-bgcolor-v8-0-fee377037ad1@collabora.com/)
 * VOP Mode Filtering (7.1-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260117020738.294825-1-andyshrk@163.com/)
 * HDMI VSI & SPD InfoFrames (7.1-rc1): [PATCHv2](https://lore.kernel.org/lkml/20260129-dw-hdmi-qp-iframe-v2-0-0157ad05232c@collabora.com/)
 * PCIe LTSSM tracepoint support (7.1-rc1): [PATCHv5](https://lore.kernel.org/linux-rockchip/1774403912-210670-1-git-send-email-shawn.lin@rock-chips.com/)
 * Use dynamic GPIO numberspace (7.1-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/1774864401-177149-1-git-send-email-shawn.lin@rock-chips.com/)
 * Hynetek HUSB311 support (7.1-rc1): [PATCHv4](https://lore.kernel.org/lkml/20260318-husb311-v4-0-69e029255430@flipper.net/)
 * eMMC driver platform data refactoring (7.1-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/1774620875-18258-1-git-send-email-shawn.lin@rock-chips.com/)
 * eMMC driver DLL clock quirk (7.1-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/1775632729-22841-1-git-send-email-shawn.lin@rock-chips.com/)
 * SAI slot width fix (7.1-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/5445638.31r3eYUQgx@workhorse/)
 * Rockchip Camera Interface fixes (7.1-rc1): [PATCHv2](https://lore.kernel.org/linux-media/20260216-rkcif-fixes-v2-0-ee40931fe0ff@collabora.com/)
 * TCPM fix for some USB-C DP adapters (7.1-rc6): [PATCHv4](https://lore.kernel.org/linux-usb/20260429-tcpm-discover-modes-nak-fix-v4-1-75945d0ed30f@collabora.com/)
 * Add support for I2S MCLK output gate clocks (7.2-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/20260320-rk3588-mclk-gate-grf-v3-0-980338eacd2c@superkali.me/)
 * HDMI data line voltage bias (7.2-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260428-dts-rk-frl-enable-gpios-v2-0-924df9db884a@collabora.com/)
 * Disable fetch dte time limit in IOMMU (7.2-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260428-spu-iommudtefix-v2-1-f592f579e508@pengutronix.de/)
 * HDMI-RX EDID fix (7.2-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260325105742.63236-1-dmitry.osipenko@collabora.com/)
 * PCIe SSC tuning cleanup in naneng combphy (7.2-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/1772696450-139583-1-git-send-email-shawn.lin@rock-chips.com/)
 * Move rkvdec from bitfield to bitwriter (7.2-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/20260402-rkvdec-use-bitwriter-v3-0-2072474ceaf4@collabora.com/)
 * VOP2 fixes for multi-output setups (7.3-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/20260504-vop2-layer-cfg-tmout-v1-0-730226a7331e@collabora.com/)
 * YUV support for background color (7.3-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260601-vop2-bg-yuv-v2-0-e5aef1d16fec@collabora.com/)
 * Force color format support (7.3-rc1): [PATCHv17](https://lore.kernel.org/linux-rockchip/20260609-color-format-v17-0-35739b5782cc@collabora.com/)
 * Always configure SSC spread direction (7.3-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/20260714-naneng-ssc-fix-v1-1-1c40a58061ae@flipper.net/)
 * HDMI PHY clock fixes (7.3-rc1): [PATCHv6](https://lore.kernel.org/linux-rockchip/20260811-hdptx-clk-fixes-v6-0-75bca0ee5753@collabora.com/)
 * PCIe wake signal support (7.3-rc1): [PATCHv12](https://lore.kernel.org/linux-pci/20260707-wakeirq_support-v12-1-b4453f5bcc97@oss.qualcomm.com/)
 * CSI D-PHY 2500 Mbps support (7.3-rc1): [PATCHv4](https://lore.kernel.org/linux-phy/20260725-feature-mipi-csi-dphy-4k60-v4-0-5b2c4626d31e@wolfvision.net/)
 * Race condition fix for DP AltMode negotiation (7.3-rc1): [PATCHv5](https://lore.kernel.org/all/20260717232612.3671978-2-rdbabiera@google.com/)
 * PCIe slot reset on link down - Generic infrastructure (7.3-rc1): [PATCHv9](https://lore.kernel.org/linux-pci/20260729-pci-port-reset-v9-0-53570b92064d@oss.qualcomm.com/)
 * PCIe slot reset on link down - Rockchip driver change (7.3-rc1): [PATCHv1](https://lore.kernel.org/linux-pci/20260727172654.605988-3-cassel@kernel.org/)
 * VDPU381 H265 fixes (7.3-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260527194737.1999409-1-michael.bommarito@gmail.com/)
 * Rockchip Power Domain fixes (7.3-rc7, 7.4-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/1789973573-151146-1-git-send-email-shawn.lin@rock-chips.com/)
 * SCDC information to connector debugfs (7.4-rc1): [PATCHv9](https://lore.kernel.org/dri-devel/20260724-scdc-link-health-v9-0-bdda406d016d@collabora.com/)
 * HDMI QP audio N/CTS cleanup and fix (7.4-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/86fcf349-0a7a-4618-9001-612371b0f71b@symple.nz/)
 * HDMI PHY FRL TxFFE level control (7.4-rc1): [PATCHv2](https://lore.kernel.org/linux-rockchip/20260901-hdptx-ffe-v2-0-3a5922c76fc5@collabora.com/)
 * TX detect RX termination errata fix in naneng combphy (7.4-rc1): [PATCHv1](https://lore.kernel.org/linux-rockchip/1788158204-161347-1-git-send-email-shawn.lin@rock-chips.com/)
 * USBDP PHY fixes for DisplayPort usage - part 1 (7.4-rc1): [PATCHv15](https://lore.kernel.org/linux-phy/20260915-rockchip-usbdp-cleanup-v15-0-80e2c11d1ce8@collabora.com/)
 * USBDP PHY fixes for DisplayPort usage - part 2 (7.4-rc1): [PATCHv15](https://lore.kernel.org/linux-phy/20260915-rockchip-usbdp-cleanup-part2-v15-0-8d507cb1174f@collabora.com/)
 * RK3588 EVB1 WLAN suspend fix (7.4-rc1): [PATCHv2](https://lore.kernel.org/linux-wireless/20260915-brcmfmac-bcm43752-suspend-fix-v2-1-1bd84914998b@collabora.com/)
 * DSI Controller improvements (7.4-rc1): [PATCHv5](https://lore.kernel.org/linux-rockchip/20260914013331.108-1-kernel@airkyi.com/)
 * HDMI-RX pixelclock fix and input status reporting (7.4-rc1): [PATCHv1](https://lore.kernel.org/linux-media/20260921-hdmirx-fixes-v1-0-495be0beaf93@pengutronix.de/)
 * HDMI 10-bit YUV422 and YUV420 support (7.5-rc1): [PATCHv6](https://lore.kernel.org/linux-rockchip/20261105-dw-hdmi-qp-yuv-v6-0-1bb63ef5766e@collabora.com/)
 * PCIe System PM support: [PATCHv9](https://lore.kernel.org/linux-pci/20261105-rockchip-pcie-system-suspend-v9-0-a2e55846649e@collabora.com/)
 * USB2 SError fix for resume after system suspend (7.5-rc1): [PATCHv5](https://lore.kernel.org/linux-phy/20261110-phy-rockchip-inno-usb2-clock-fix-v5-0-d2e24582ab22@collabora.com/)
 * Support MAC address takeover from bootloader via DT on multiple boards (7.5-rc1): [PATCHv6](https://lore.kernel.org/linux-rockchip/20261109-rk3588-dts-rtl-eth-describe-dt-alias-v6-0-91f1efefba0b@pardini.net/)
 * Fix errors prints from HDMI audio on unconnected cable (v7.5-rc1): [PATCHv1](https://lore.kernel.org/lkml/20260519-fix-hdmi-audio-warnings-v1-1-9608966c993f@collabora.com/)
 * SPI atomic transfer support (7.5-rc1): [PATCHv4](https://lore.kernel.org/linux-rockchip/20261119135808.2377849-1-heiko@sntech.de/)
 * PCIe IOMMU clock support (7.5-rc1): [PATCHv5](https://lore.kernel.org/linux-rockchip/20261210-smmu-v3-pcie-pd-v5-0-05caafd9401b@gmail.com/)
 * USBDP PHY fixes for DisplayPort usage - part 3 (7.5-rc1): [PATCHv19](https://lore.kernel.org/linux-phy/20261114-b4-rockchip-dwc3-rockchip-glue-v19-0-b79fb5f4b42a@collabora.com/)
 * DFI clocks (7.5-rc1): [PATCHv3](https://lore.kernel.org/linux-rockchip/20261126-dfi-clocks-and-rk3576-support-v3-0-0f33c1b8df48@collabora.com/)
 * HDMI-RX bridge support preparations (7.5-rc1): [PATCHv4](https://lore.kernel.org/linux-media/20261116-hdmirx-media-v4-0-7aee4a0a273e@pengutronix.de/)
 * VICAP and CSI pixel format support for Y8/Y10 (7.5-rc1): [PATCHv2](https://lore.kernel.org/linux-media/20261102-v4l-y8-y10-csi-vicap-v2-0-0a4149d96dae@cherry.de/)
