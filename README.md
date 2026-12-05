# ToolRoam HyperFrames 短片源文件

用 HyperFrames 把四段 HTML 渲染成一条 16 秒短片的项目源文件。

## 成片参数

| 项 | 值 |
|---|---|
| 时长 | 16 秒，480 帧 |
| 分辨率 | 1920×1080 |
| 帧率 | 30fps |
| 声音 | 无声，无音轨 |
| 文件大小 | 767,259 字节（约 0.8 MB） |
| 渲染耗时 | 5.4 秒（命令行报出的渲染耗时，M4 Max 本地渲染） |

## 目录

| 文件 | 内容 |
|---|---|
| `index.html` | 主合成：1920×1080、16 秒，挂载四个镜头并给出各自起止时间 |
| `compositions/s1.html`～`s4.html` | 四个镜头：标题、三步流程、实测数字、结尾（开源与仓库地址） |
| `assets/vendor/gsap.min.js` | 动画库 GSAP 3.14.2，本目录不附带，获取办法见「用法」 |
| `package.json` | 预设命令，HyperFrames 版本固定为 0.10.10 |
| `hyperframes.json` | HyperFrames 项目配置 |
| `meta.json` | 项目 id 与名称 |

## 用法

1. 前提：Node 22.19 以上版本与 FFmpeg。把 npm 包 `gsap@3.14.2` 里的 `dist/gsap.min.js` 放到 `assets/vendor/`（`index.html` 从这个位置加载），例如：`npm install --no-save gsap@3.14.2 && mkdir -p assets/vendor && cp node_modules/gsap/dist/gsap.min.js assets/vendor/`。
2. 检查：`npm run check`，即 `npx --yes hyperframes@0.10.10 check`。
3. 渲染：`npx --yes hyperframes@0.10.10 render --fps 30 -o renders/out.mp4`。`npm run render` 运行同一命令的不带参数版本。

另有 `npm run dev`（`hyperframes@0.10.10 preview`）用于预览。HyperFrames 命令行默认开启使用数据上报，关闭用 `npx --yes hyperframes@0.10.10 telemetry disable`。

## 改法

| 镜头 | 文件 | 起止 |
|---|---|---|
| 标题 | `compositions/s1.html` | 0–3.5 秒 |
| 三步流程 | `compositions/s2.html` | 3.5–8 秒 |
| 实测数字 | `compositions/s3.html` | 8–12 秒 |
| 结尾 | `compositions/s4.html` | 12–16 秒 |

- 文字、字号、配色在各镜头文件的 `<style>` 与正文里。
- 起止时间在 `index.html` 里对应 `<div>`（`id` 为 `s1`～`s4`）的 `data-start`（开始秒数）与 `data-duration`（持续秒数）属性；总长在 `#main` 的 `data-duration="16"`。
- s1～s3 末尾的淡出时刻写在镜头文件内 GSAP 时间线的 `tl.to(...)` 位置参数里，改镜头时长时一并调整。

## 已知的坑

- GSAP 从外网 CDN 加载时，检查与渲染用的无头 Chrome 需要联网。制作这条片子的机器装有出站防火墙，无头 Chrome 的连接被它挂起等确认，检查等待 60 秒后超时（`Navigation timeout of 60000 ms exceeded`）；在防火墙里允许后检查通过。本目录改用项目内本地文件 `assets/vendor/gsap.min.js`，检查与渲染都不需要联网。
- 镜头交叉淡入（后一镜头提前进场）会让两个镜头的文字叠在一起，检查报 `content_overlap`；本片改为首尾相接：前镜头在末尾 0.25 秒淡出，后镜头从第 0 秒淡入。
- 中文字体用 `@font-face` 只指向 macOS 自带的 PingFang SC（苹方），静态检查报 `font_face_local_only`；换系统或云端渲染会换字体，需改各镜头文件里的字体设置。
- 检查报 `film_silent` 警告，建议加音乐与音效；本片按设计无声，未处理。

## 许可

- 本目录中由 ToolRoam 编写的文件按 MIT 许可发布，见 `LICENSE`。
- GSAP 按其自身许可（Standard "No Charge" GSAP License）：https://gsap.com/community/standard-license/
- HyperFrames 按其自身许可（Apache 2.0）：https://github.com/heygen-com/hyperframes

ToolRoam
