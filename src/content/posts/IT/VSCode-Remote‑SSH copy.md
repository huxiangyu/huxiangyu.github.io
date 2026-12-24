---
title: VSCode Remote‑SSH 远程开发
published: 2026-12-08
pinned: false
description: 本机硬件存在限制，无法顺畅运行新版前端编译环境。借助 Tailscale 内网组网 + VSCode Remote‑SSH，把博客开发环境全部放在远端机器，本机只负责编辑器界面和浏览器预览，编译、热更新、Git 推送全部交由远端完成，避开硬件短板，流程稳定清爽。
tags: [Tailscale, Remote‑SSH, VSCode]
category: 技术
image: ../images/VSCode-Remote‑SSH.avif
slug: VSCode-Remote‑SSH
series: "VSCode"
seriesOrder: 1
---

# VSCode Remote‑SSH 远程开发方案（适配 Arch + Tailscale 内网）
> 引言：
> 本机硬件存在限制，无法顺畅运行新版前端编译环境。借助 Tailscale 内网组网 + VSCode Remote‑SSH，把博客开发环境全部放在远端机器，本机只负责编辑器界面和浏览器预览，编译、热更新、Git 推送全部交由远端完成，避开硬件短板，流程稳定清爽。

## 方案原理
- 项目文件、`node`、`pnpm`、`git`、`astro dev/build` 全部运行在远端；
- 本机 VSCode 通过 SSH 协议连接远端，只负责编辑界面；
- 预览网页：本机浏览器访问远端 Tailscale IP + 开发端口；
- `git push / pull` 由远端直接和 GitHub 通信，文件不需要来回传到本机。

## 前置准备
### 1. 网络连通（Tailscale）
远端和本机都加入同一个 Tailscale 网络，拿到远端 Tailscale IP，示例：`shturl.cc/GjR23`。
本机终端先测试基础 SSH 连通性：
```bash
ssh <你的用户名>@shturl.cc/GjR23
```
能正常输入密码登录，说明网络和 SSH 服务正常。

### 2. 远端环境准备
远端提前装好依赖：
```bash
# 基础包
sudo pacman -S git nodejs pnpm
# 可选 tmux（后台挂住 dev 服务）
sudo pacman -S tmux
```
- 配置好 GitHub SSH 密钥，保证 `git push` 免密认证；
- 博客项目提前 clone 到远端目录，示例路径：`/home/<你的用户名>/code/你的博客仓库`；
- 确认 `pnpm dev` 可以正常启动。

## 本地 VSCode 配置
1. 本地 VSCode 安装扩展：**Remote - SSH（微软官方）**
2. 打开命令面板 `Ctrl + Shift + P`，选择 `Remote-SSH: Add New SSH Host`
   填入：`<你的用户名>@shturl.cc/GjR23`
3. 保存 SSH 配置文件，一般路径：`~/.ssh/config`
   手动编辑参考：
   ```ssh-config
   Host blog-remote
     HostName shturl.cc/GjR23
     User <你的用户名>
     # IdentityFile ~/.ssh/id_ed25519  # 开启密钥免密时打开
   ```
4. 再次打开命令面板：`Remote-SSH: Connect to Host`，选中 `blog-remote`
   - 首次连接会自动在远端部署 VSCode Server；
   - 输入密码，确认主机指纹；
   - 左下角状态栏出现 `SSH: shturl.cc/GjR23` 代表连接成功。

## 项目开发流程
1. 打开远端项目：`文件 → 打开文件夹`，填写远端博客目录，例如 `/home/<你的用户名>/code/你的博客仓库`
2. 调出内置终端 `Ctrl + ``，这个终端是远端机器的 shell
   ```bash
   # 启动开发服务，监听全部网卡，允许 Tailscale 内网访问
   pnpm dev --host 0.0.0.0
   # 构建静态页面
   pnpm build
   # 版本管理（远端直接和 GitHub 交互）
   git pull
   git push
   ```
3. 预览页面：本机浏览器访问 `http://shturl.cc/GjR23:4321`
   修改 Markdown / 配置保存，HMR 热更新自动生效。

## 可选：SSH 密钥免密登录（推荐）
本机执行：
```bash
ssh-keygen -t ed25519
ssh-copy-id <你的用户名>@shturl.cc/GjR23
```
之后 SSH、VSCode Remote 连接不再需要输入密码。

## 可选：tmux 后台常驻 dev 服务
关闭 VSCode 窗口后，`pnpm dev` 默认会跟着终端退出。用 tmux 挂在后台：
```bash
# 新建会话
tmux new -s blog-dev
# 在会话内启动 dev
pnpm dev --host 0.0.0.0
# 快捷键 Ctrl+b 再按 d 脱离会话，进程后台继续跑

# 后续重新接入
tmux attach -t blog-dev
# 查看全部会话
tmux ls
# 删除会话
tmux kill-session -t blog-dev
```

## 常见问题排查清单
1. **连接失败：Could not establish connection**
   - 命令面板执行 `Remote-SSH: Kill VS Code Server on Host`，重连自动重装服务端；
   - 检查 Tailscale 网络、防火墙放行 22（SSH）和 4321（开发端口）。
2. **HMR 热更新失效**
   - 启动命令务必带上 `--host 0.0.0.0`；
   - 或者在 `astro.config.mjs` / `astro.config.ts` 配置：
     ```js
     export default defineConfig({
       server: { host: "0.0.0.0" }
     })
     ```
3. **终端找不到 pnpm / node**
   - 如果使用版本管理器（nvm / fnm），环境变量加载不全，手动 `source ~/.zshrc` 或者调整 shell 初始化脚本。
4. **git push 认证失败**
   - 在远端配置 GitHub SSH 密钥，而不是本机。

## 方案优缺点总结
✅ 优点
- 避开本机硬件限制（缺少 AVX、性能弱），编译、渲染全部交给远端；
- 代码只存一份在远端，不存在多端文件同步冲突；
- 编辑器体验和本地开发几乎一致，支持 git 图形插件、格式化、语法提示；
- 远端直接推 GitHub，流程简洁。

❌ 缺点
- 依赖 Tailscale 网络稳定，网络卡顿会影响编辑器操作；
- 远端关机、Tailscale 掉线则开发中断；
- 开发服务默认跟着终端关闭，需要 tmux 后台保活。

---

## 命令速查表
| 用途 | 命令 |
| ---- | ---- |
| 测试远端 ssh 连通 | `ssh <你的用户名>@shturl.cc/GjR23` |
| 免密推送公钥 | `ssh-copy-id <你的用户名>@shturl.cc/GjR23` |
| 启动 Astro 开发服务 | `pnpm dev --host 0.0.0.0` |
| 打包静态文件 | `pnpm build` |
| 更新远端代码 | `git pull` |
| 提交推送 | `git push` |
| tmux 新建会话 | `tmux new -s blog-dev` |
| tmux 回到会话 | `tmux attach -t blog-dev` |
| tmux 列出所有会话 | `tmux ls` |
| 清理远端 vscode-server（修复连接异常） | `rm -rf ~/.vscode-server` |
