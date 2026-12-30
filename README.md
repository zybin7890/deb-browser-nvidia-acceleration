# deb 浏览器的 NVIDIA 硬件视频加速

记录 Ubuntu 上 deb 安装的 Firefox 和 Chrome 使用 NVIDIA 硬件视频解码的配置、验证方法和已知边界。目标是让一次修复能被复现，并明确哪些结果已验证、哪些仍待确认。

这里公开的是修复方法和原创工具；各浏览器、NVIDIA 驱动与 VA-API 驱动仍遵循各自的许可证。

## 一键安装

在 **Debian/Ubuntu 的普通用户、原生 Wayland 桌面**运行；先确保 `git`、deb 浏览器和 NVIDIA 显卡驱动可用。首次安装可直接复制这一行，下载完整仓库并启动安装：

```bash
git clone --depth 1 https://github.com/zybin7890/deb-browser-nvidia-acceleration.git && bash deb-browser-nvidia-acceleration/setup.sh --install-deps
```

如果已经下载或克隆本仓库，在仓库目录运行：

```bash
bash setup.sh --install-deps
```

默认优先选择 Chrome；只有 Firefox 时会提示必须显式接受 RDD 沙箱取舍。`--install-deps` 仅为 apt 安装依赖调用 sudo，不要用 `sudo bash setup.sh`。已经备好构建依赖可省略该选项。Firefox 或同时安装两种浏览器：

```bash
# 关闭 Firefox RDD 媒体解码沙箱会降低媒体漏洞隔离保护；仅在接受后运行。
bash setup.sh --browser firefox --install-deps --allow-unsandboxed-rdd
bash setup.sh --browser both --install-deps --allow-unsandboxed-rdd
```

安装器从官方仓库下载 **v0.0.18**，校验提交 `982ba1c2464b9cea5a4403df8f2c5a351ca21394`，检查包括 VP9 codecparsers 的构建依赖，只复制编译后的驱动到 `~/.local/share/deb-browser-nvidia/`（遵循 `XDG_DATA_HOME`）。先运行 `vainfo`，成功后才启用新入口。生成独立的 **Chrome / Firefox (NVIDIA VA-API)** 应用菜单入口，保留系统驱动、原浏览器入口及默认浏览器设置。

Firefox 自动配置项目独立 profile，不会读取或修改日常 profile，也不会带入原来的登录状态。重装时保留其现有 `user.js`；不自动修改 HDR 设置。Chrome 沿用自己的默认 profile；请保存工作并正常退出旧浏览器，再从新入口启动，避免复用旧进程而忽略加速参数。显式选择 NVIDIA 可能增加耗电。

```bash
bash setup.sh --dry-run                       # 只看计划，不下载或写入
bash setup.sh --check                         # 只读检查，不能证明实际播放硬解
bash setup.sh --driver-dir /path/to/driver    # 复用已有私有 .so，不编译；版本由使用者确认
bash setup.sh --rollback                      # 回滚最近一次安装的入口
```

`--check` 与 `--dry-run` 也需要在目标 Linux 桌面运行。自定义浏览器可设置 `CHROME_BINARY` / `FIREFOX_BINARY`。安装器排除可识别的 Snap/Flatpak 入口；特殊封装仍须使用者确认安装渠道。它不会安装浏览器、显卡驱动或自动修改内核启动参数。若缺少 NVIDIA render node 的读写权限，请按发行版要求修复权限，不要以 root 启动浏览器。

回滚会恢复上次安装前的项目菜单入口和驱动入口，首次安装则停用这些新入口；保留驱动构建目录、备份和独立 Firefox profile，不卸载 apt 依赖。若安装后手动修改了菜单入口，回滚会停止并提示，避免覆盖新修改。失败且尚未发布入口的构建目录也保留用于排错。

**安装完成仅表示配置就绪。** 仍需按下文逐个 codec 播放确认当前解码器、持续帧输出和 GPU 解码活动。历史测试结果与本次机器的结果应分别记录。

## 当前验证状态

记录日期：2026-10-10。以下结果来自同一测试环境，不代表所有版本或所有网站的视频都可硬解。

| 浏览器 | VA-API 驱动 | 编码格式 | 当前证据 | 状态 |
| --- | --- | --- | --- | --- |
| Chrome 155，deb | 0.0.14 | H.264 | 播放时报告 `VaapiVideoDecoder`，`platform=true` | 已观察到平台解码路径 |
| Chrome 155，deb | 0.0.14 | VP9 | 播放时报告 `VaapiVideoDecoder`，`platform=true` | 已观察到平台解码路径 |
| Chrome 155，deb | 0.0.14 | AV1 | 解码失败后回退到 `Dav1d` | 此测试使用软件解码 |
| Chrome 155，deb | 官方 0.0.18，浏览器专用构建 | H.264 / VP9 / AV1 | 三种样本均报告 `VaapiVideoDecoder`，`platform=true` | 三种格式均已验证平台解码 |
| Firefox 158，deb | 0.0.14，RDD 沙箱保留 | 已测试样本 | 能力信息报告 HWDEC，实际解码器初始化被拒绝 | 未确认实际硬解 |
| Firefox 158，deb | 官方 0.0.18，隔离测试且仅关闭 RDD 沙箱 | H.264 / VP9 / AV1 | 913 个实际 VA-API DMA-BUF 解码表面，三种样本正常播放 | 三种格式均已验证实际硬解 |
| 两种浏览器 | — | 视频编码 | 本项目尚未测试 | 待验证 |

环境基线：Ubuntu 26.04.1、NVIDIA 615-open 驱动、系统 `nvidia-vaapi-driver` 0.0.14。Chrome 的浏览器专用 0.0.18 驱动和启动器已安装，三种编码格式均通过测试；没有据此替换所有应用使用的系统 VA-API 驱动。

本次 Chrome 测试报告 GPU 进程 `sandboxed=false`，同时渲染进程的 seccomp 已启用。启动器没有添加禁用沙箱参数；这些事实不等于 GPU 沙箱已启用。解码结果与各进程的沙箱状态分别记录。

Firefox 的 0.0.18 结果来自隔离测试，并包含关闭 RDD 沙箱这一例外。用户明确接受该取舍后，Firefox 日常入口已安装，并保存回滚备份。已有浏览器进程需要正常退出再启动，才会采用新环境。

## 先分清三种加速

| 路径 | 典型任务 | 需要确认的证据 |
| --- | --- | --- |
| GPU 渲染 | 网页合成、WebGL、页面动画 | 渲染器和合成后端确实使用 NVIDIA GPU |
| 硬件视频解码 | 播放 H.264、VP9、AV1 视频 | 当前播放的解码器，以及对应 GPU 的解码活动 |
| 硬件视频编码 | WebRTC、录制、视频导出 | 当前编码器，以及对应 GPU 的编码活动 |

浏览器出现在 `nvidia-smi` 中、GPU 内存增加，或页面显示“Hardware accelerated”，都不能单独证明当前视频在硬解。`nvidia-vaapi-driver` 使用 NVDEC 提供 VA-API 解码；其上游明确说明它不提供视频编码。[上游说明](https://github.com/elFarto/nvidia-vaapi-driver#codec-support)

## 如何验证

1. 检查驱动及 VA-API 能力：`nvidia-smi`，然后运行 `LIBVA_DRIVER_NAME=nvidia NVD_BACKEND=direct vainfo`。这确认驱动加载和声明的编码格式，不等于浏览器已经使用它。
2. Firefox 查看 `about:support` 的图形与媒体信息；Chrome 查看 `chrome://gpu`，再在播放时检查 `chrome://media-internals` 中当前播放器的解码器。
3. 使用已知编码格式的测试视频逐项播放，记录解码器和平台解码标志；同时用 `nvidia-smi dmon -s u` 观察 `dec` 活动。将播放、暂停和关闭测试视频的变化对应起来。
4. 可用 [合成测试视频生成脚本](scripts/generate-test-media.sh) 准备 H.264、VP9、AV1 样本。对每个浏览器、编码格式分别记录结果。AV1 成功不自动证明 H.264 成功，反之亦然。

NVIDIA 的监控指标会因 GPU、驱动和采样方式而不同；`N/A` 或一次 0% 读数不足以否定硬解，需要结合浏览器的运行时证据。[NVIDIA SMI 文档](https://docs.nvidia.com/deploy/nvidia-smi/)

## 文档

- [诊断步骤与证据判读](docs/diagnosis.md)
- [Firefox Wayland DMA-BUF 崩溃的对照验证与 SDR 调整](docs/firefox-wayland-dmabuf.md)。
- [Firefox 专项配置与验证](docs/firefox.md)，[显式选择的启动示例](scripts/firefox-nvidia.sh)，[脱敏验证摘要](examples/firefox-validation.json)。
- [Chrome 专项配置与验证](docs/chrome.md)，[启动器](scripts/chrome-nvidia.sh)，[脱敏验证摘要](examples/chrome-validation.json)。

配置应优先局限于浏览器自身的启动器与设置。专项文档会记录所需版本、修改项、验证方法和回滚方式；主文档不把未验证的参数组合当作通用解法。

## 发布和贡献

脚本验证：`bash -n setup.sh`、`shellcheck setup.sh scripts/*.sh tests/*.sh`、普通用户运行 `bash tests/smoke.sh`。隔离测试模拟 GPU、VA-API 和浏览器，只验证安装/入口/回滚控制逻辑；Git Bash 下另模拟缺失的 `flock`，不验证内核文件锁。GitHub Actions 在 Linux 上执行同组检查，不能替代 NVIDIA 桌面实际播放验收。

提交问题时请提供操作系统、浏览器、GPU、驱动、VA-API 驱动版本，以及视频编码格式和脱敏后的解码器摘要。使用公开测试视频或自己生成的样本，保留可复现的步骤。

仓库仅收录原创说明、配置示例和脚本。浏览器 profile、登录信息、个人播放地址、完整诊断日志与内存转储都不应提交。

## 许可

自有部分适用[自定义许可](LICENSE)，以 **AGPL-3.0-or-later** 为基础。**禁止商用，禁止用 Rust 改写或移植全部或部分内容。** 分发修改版须保留相同条款，分发二进制须按许可提供对应源码。通过网络提供修改版时，须向远程用户提供免费的对应源码下载。

Claude 相关限制参照 [MITNC-1.0 第 2 节](https://github.com/the-shop/mitnc/blob/main/versions/MITNC-1.0/LICENSE#L23-L79)。Anthropic、其关联方及为其利益运行的 Claude 等系统不获授权。独立用户在遵守其余条款、用途与 Anthropic 无关时可自选工具。Anthropic 不因此获得留存、训练或评测权。

范围限于原创说明、配置示例和脚本。第三方内容沿用各自许可。此前版本已经授予的权利不变。
