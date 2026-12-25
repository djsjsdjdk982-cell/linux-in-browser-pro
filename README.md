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
- `start.sh` — 启动本地静态服务器的脚本
- `license.txt` — 来源与授权说明

## 如何启动

```sh
sh start.sh
# 或者：./start.sh
```

启动后在浏览器打开：

```
http://127.0.0.1:8080/index.html
```

也可以直接用 GitHub Pages（仓库已配置 Pages，推送到 `main`/`master` 后自动发布）：

```
https://djsjsdjdk982-cell.github.io/linux-in-browser-pro/
```

整个模拟器在浏览器里运行（v86 把 x86 指令翻译成 WebAssembly），服务端只负责静态文件；内核镜像下载完成后就完全离线可跑。手机上点一下屏幕会弹出键盘，输入会传给 Linux 终端。

如 8080 端口已被占用，请修改 `start.sh` 里的端口号，或改用 `python3 -m http.server <端口>`。

## 界面功能

- **顶部栏**：Logo、标题、Pro 徽标、机器状态灯（运行中 / 已关机）
- **VGA 终端卡片**：全屏按钮，手机横屏时自动变为左右分栏
- **概览指标**：CPU 频率、内存、硬盘、光驱 四张指标卡，带进度条
- **工具栏**：重启、关机（自动导出硬盘 `.img`）、下载硬盘、下载 ISO、截图（预览并保存 PNG）
- **监控台**：串口 ttyS0（查看输出 + 发送一行）、资源明细（光驱/硬盘读写字节数、指令速率）、设置
- **虚拟硬盘**：浏览器内存里的 256MB 裸盘（hda），可在 Alpine 里 `mkfs.ext4 /dev/sda` 格式化使用
- **网络**：通过 `alpine_repo` 指向 `dl-cdn.alpinelinux.org` 网络源，initramfs 阶段 DHCP 获取网络

## 注意事项

- 浏览器需要支持 **WebAssembly** 才能运行 v86 模拟器。
- 请在本地运行（Pages 也可），不要在页面里放敏感数据。
- 如需修改内存或硬盘大小，请编辑 `index.html` 顶部的可调配置区。

## Contributors

- 原项目作者 — [linux-in-browser](https://github.com/djsjsdjdk982-cell/linux-in-browser)
- Pro 界面改造 — 基于原项目重新设计
