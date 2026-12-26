# linux-in-browser-pro

> 这是 [linux-in-browser](https://github.com/djsjsdjdk982-cell/linux-in-browser) 的**精美界面版（Pro）**。
> 在浏览器里本地启动 Linux：使用 [v86](https://copy.sh/v86/) x86 模拟器（WebAssembly）加载 Alpine Linux 3.25 内核与官方 ISO，全部内容都在本地运行，不涉及远程服务器。

## 为什么要开新项目？

不是要替代原项目，也不是代码分叉成两个方向 —— 单纯想把**精美版**和**简约风**分开：

- **[linux-in-browser](https://github.com/djsjsdjdk982-cell/linux-in-browser)**：简约风原版，界面朴素直接，适合当参考或嵌入。
- **[linux-in-browser-pro](https://github.com/djsjsdjdk982-cell/linux-in-browser-pro)**（本项目）：把界面做得更精美、更有层次，功能上也更顺手。

两个项目各自独立维护，互不影响。喜欢哪一款就用哪一款。

## 目录结构

- `index.html` — 主页面，嵌入 v86 模拟器并加载 Linux
- `build/libv86.js` — v86 模拟器主脚本
- `build/v86.wasm` — v86 WebAssembly 核心
- `build/v86-fallback.wasm` — v86 备用 WebAssembly 模块
- `bios/seabios.bin`、`bios/vgabios.bin` — 模拟机 BIOS（必需，缺了内核起不来）
- `image/alpine-virt-3.25.1-x86.iso` — Alpine Linux 3.25.1 (x86) 官方 ISO
- `image/alpine-vmlinuz-virt.bin`、`image/alpine-initramfs-virt.bin` — 直接引导用的内核与 initramfs
- `start.sh` — 启动静态服务 + 本地 WISP 网络中转（同一个端口 8080）
- `package.json` — 依赖 `@mercuryworkshop/wisp-js`（本地 WISP 中转）
- `license.txt` — 来源与授权说明

## 如何启动

> 网络：`start.sh` 会同时启动静态服务和一个**本地 WISP 中转**（`@mercuryworkshop/wisp-js`，同一个端口 8080），
> 页面里的 `network_relay_url` 指向 `wisp://<当前主机>:<端口>/`，不需要第三方中转。
> 首次需要执行一次 `npm install`。

```sh
npm install
./start.sh
```

启动后在浏览器打开：

```
http://127.0.0.1:8080/index.html
```

也可以直接用 GitHub Pages（仓库已配置 Pages，推送到 `main`/`master` 后自动发布）：

```
https://djsjsdjdk982-cell.github.io/linux-in-browser-pro/
```

> 注意：Pages 上没有本地 WISP 中转，网络会连不上；虚拟机本体（启动、终端、硬盘）仍可运行。

整个模拟器在浏览器里运行（v86 把 x86 指令翻译成 WebAssembly），服务端只负责静态文件；内核镜像下载完成后就完全离线可跑。手机上点一下屏幕会弹出键盘，输入会传给 Linux 终端。

如 8080 端口已被占用，请修改 `start.sh` 里的端口号，或改用 `python3 -m http.server <端口>`。

## 界面功能

- **启动前设置**：开始前弹窗选择 CPU 频率（200–500 MHz 滑条），确认后才创建虚拟机；内存固定 1024 MB
- **顶部栏**：Logo、标题、Pro 徽标、机器状态灯（等待启动 / 启动中 / 运行中 / 已关机）
- **VGA 终端卡片**：全屏显示、长输出自动滚到底部、手机横屏时上方左右分栏（终端 | 监控台）
- **概览指标**：CPU 频率（带进度条）、内存、硬盘、光驱 四张指标卡
- **工具栏**：重启（回到启动前设置）、关机（先停 VM 再导出硬盘）、下载硬盘（选 raw / qcow2）、
  加载硬盘（自动识别 专属 raw / qcow2 / 普通 raw）、下载 ISO、截图（预览并保存 PNG）、清除串口
- **监控台**：串口 ttyS0（查看输出 + 发送一行）、资源明细（光驱/硬盘读写字节数、指令速率）、设置
- **虚拟硬盘**：浏览器内存里的 256MB 裸盘（hda）；启动时 `pkgs=alpine-conf,alpine-base,ca-certificates-bundle,ca-certificates,curl`，
  可直接 `setup-alpine` 安装到 `/dev/sda`；需要手动格式化时用 `mkfs.ext4 /dev/sda`
- **硬盘导出/加载**：下载可选 raw（带专属文件头 `Deepseek` + 8 字节长度）或 qcow2(v3)；加载自动识别三种格式，
  加载后重建虚拟机；下载优先 `showSaveFilePicker` 分块写入，避免移动端内存不足
- **网络**：`start.sh` 的本地 WISP 中转 + `alpine_repo` 指向 `dl-cdn.alpinelinux.org` 网络源，
  initramfs 阶段 DHCP，guest 内 DNS 经 WISP 隧道转发到 1.1.1.1:53

## 注意事项

- 浏览器需要支持 **WebAssembly** 才能运行 v86 模拟器。
- 请在本地运行（Pages 也可），不要在页面里放敏感数据。
- 如需修改内存或硬盘大小，请编辑 `index.html` 顶部的可调配置区。

## Contributors

- 原项目作者 — [linux-in-browser](https://github.com/djsjsdjdk982-cell/linux-in-browser)
- Pro 界面改造 — 基于原项目重新设计（已同步原项目最新功能：启动前 CPU 滑条、硬盘加载/导出、本地 WISP、终端滚动修复）
