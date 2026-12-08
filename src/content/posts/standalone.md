---
title: 独立视频引用页配置
published: 2026-12-08
# updated: 2026-12-08
# author: huxyu
pinned: false
description: 在现有博客系统里，创建脱离博客布局、干净独立的视频播放页面，用于播放B站视频，自带视频导航切换。
tags: [Bilibili, 网页设计, 视频]
category: 技术
image: ./images/standalone.avif
slug: standalone
# series: "系列合集"
# seriesOrder: 系列号
# draft: false
# comment: true
# password: "123456"
# passwordHint: "示例文章密码123456"
---

# 独立视频引用页配置

> 
> 在现有博客系统里，创建脱离博客布局、干净独立的视频播放页面，用于播放 B 站视频，自带视频导航切换。

## 目录结构规划

```
src
├─ pages
│  └─ standalone
│     └─ videos
│        ├─ index.astro        // 视频总列表页（可选）
│        ├─ v01
│        │  └─ index.astro     // 视频 01 独立播放页
│        ├─ v02
│        │  └─ index.astro     // 视频 02 独立播放页
│        └─ v03
│           └─ index.astro     // 视频 03 独立播放页
└─ components
   └─ standalone
      └─ VideoNav.astro        // 公共视频导航组件
```

`standalone` 用来统一标识独立页面，pages 与 components 目录结构对齐，方便维护。

## 公共导航组件

路径：`src/components/standalone/VideoNav.astro`
功能：统一导航菜单、自动高亮当前播放视频、移动端自动换行。新增视频只修改这里的 `videoList`。

```
---
const { currentPath } = Astro.props;

const videoList = [
  { name: "视频 01", path: "/standalone/videos/v01/" },
  { name: "视频 02", path: "/standalone/videos/v02/" },
  { name: "视频 03", path: "/standalone/videos/v03/" },
];
---
<style>
  .video-nav {
    background: #111;
    padding: 0.8rem 1rem;
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 0.8rem;
  }
  .video-nav a {
    color: #ccc;
    text-decoration: none;
    padding: 0.3rem 0.6rem;
    border-radius: 4px;
  }
  .video-nav a.active {
    background: #2266cc;
    color: #fff;
    font-weight: bold;
  }
  .video-nav a:hover:not(.active) {
    background: #222;
    color: #fff;
  }
</style>

<div class="video-nav">
  {videoList.map(item => (
    <a
      href={item.path}
      class:list={[{ active: item.path === currentPath }]}
    >
      {item.name}
    </a>
  ))}
</div>
```

## 单视频播放页面模板

路径示例：`src/pages/standalone/videos/v01/index.astro`
特点：手写完整 HTML，不继承博客原有布局；顶部导航，视频居中；16:9 自适应容器；增加移动端横屏提示与兼容脚本。

```
---
import VideoNav from "@/components/standalone/VideoNav.astro";
---
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
  <title>视频播放</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    html, body {
      width: 100%;
      background: #000;
    }
    body {
      display: flex;
      flex-direction: column;
      padding: 0;
    }
    .video-container {
      flex: 1;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 12px;
    }
    .video-wrap {
      position: relative;
      width: min(100%, 960px);
      padding-top: 56.25%;
      aspect-ratio: 16 / 9;
      cursor: pointer;
    }
    .video-wrap iframe {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      border: 0;
      display: block;
    }
    .rotate-tip {
      color: #aaa;
      font-size: 0.85rem;
      text-align: center;
      padding: 6px;
    }
  </style>
</head>
<body>
  <VideoNav currentPath={Astro.url.pathname} />
  <div class="rotate-tip">提示：手机请开启【自动旋转】，全屏才能横屏播放</div>

  <div class="video-container">
    <div class="video-wrap">
      <iframe
        src="//player.bilibili.com/player.html?isOutside=true&aid=245421571&bvid=BV1kv411t7zY&cid=259022910&p=1&autoplay=0&danmaku=0"
        allowfullscreen
        referrerpolicy="no-referrer-when-downgrade"
        allow="fullscreen; autoplay; encrypted-media; picture-in-picture"
      ></iframe>
    </div>
  </div>

<script>
const videoWrap = document.querySelector('.video-wrap');
videoWrap?.addEventListener('click', async () => {
  try {
    if (screen.orientation?.lock) {
      await screen.orientation.lock('landscape');
    }
  } catch {}
});
</script>
</body>
</html>
```

复制到 v02、v03 时，只更换 iframe 的 src 播放器链接。

## B 站嵌入播放器要点

1. 链接区分
   - `player.bilibili.com/player.html`：外链播放器，适合 iframe 嵌入；
   - `www.bilibili.com/video/BVxxx`：B站完整网页，带大量侧边推荐评论，不适合嵌入。
2. 参数说明
   - `isOutside=true`：标记外部站点嵌入，降低风控拦截概率；
   - `aid`、`bvid`：视频标识；`cid`：对应分 P 资源 ID；`p=1`：指定分 P；
   - `autoplay=0`：关闭自动播放；`danmaku=0`：默认关闭弹幕；
   - `t=xxx`（可选）：指定起始播放秒数。
3. iframe 属性清理
   - `scrolling="no"`、`border="0"`、`frameborder="no"`、`framespacing="0"` 属于老旧属性，可以删除；
   - 保留 `allowfullscreen`、`allow`、`referrerpolicy` 保障功能正常。

## 移动端全屏与横屏限制

- `allowfullscreen` 仅允许 iframe 进入全屏，**不会自动把手机横过来**；
- `screen.orientation.lock('landscape')`：需要 HTTPS、用户点击触发；安卓部分浏览器支持，iOS Safari 不支持；捕获异常静默失败；
- 兜底方案：文字提示用户开启手机系统「自动旋转」；
- B 站内嵌播放器本身无法直接控制设备重力感应。

## 测试与部署

1. 本地：`npm run dev`，访问 `/standalone/videos/v01/`；
2. 推送代码到 GitHub，由 GitHub Pages / Cloudflare Pages 自动构建；
3. 在博客文章中添加跳转链接，打开独立播放页，不会打乱博客原有样式。

## 后续可扩展方向

- 完善 `/standalone/videos/index.astro`，做视频总目录；
- 导航增加返回博客首页链接；
- 修改配色，调整高亮样式；
- 增加播放起始时间、加载状态提示；
- 后续更换视频源，只替换 iframe src。