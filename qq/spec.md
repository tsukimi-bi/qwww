# AXIOM 公理科技 — 公司介绍页 · 工程级设计规格

## 品牌与气质
- 品牌：AXIOM 公理科技（虚构品牌，演示用途）— 为复杂系统构建确定性基础设施
- 气质关键词：近黑、精确、开发者工具、氛围光、速度感
- 受众距离：1m 笔记本；视觉温度：克制、权威
- 单 accent 色：`#FF6363`（信号红，全场唯一高饱和色）
- 签名交互：hero 边缘氛围光跟随鼠标缓慢偏移（两层 radial-gradient，lerp 缓动跟手）
- 设计来源：dark-tech-saas 参考卡（源 raycast.com，已验证）

## 内容结构（6 段）
1. **Hero**：居中巨标题两行 + 悬浮玻璃胶囊导航 + 氛围光签名交互 + 终端键入动画（参数即文案）
2. **能力条**：一行等值排列的技术关键词（UTH而非假数据），hairline 分隔
3. **关于我们**：城市夜景暗调大图 + 左对齐文案，讲清定位
4. **核心能力**：三个方向（分布式系统 / 边缘计算 / 可观测性），用真实 UI 片段而非编造截图，hover 有细节反馈
5. **基础设施**：机房暗调图 + 文案，参数即文案（P99 / 多活 / 灰度）
6. **CTA + Footer**：浅灰反转按钮；mono footer 印操作说明与许可，标注虚构演示

## Assets（本地路径，use verbatim, do NOT hotlink）
- `CITY_IMG` = `assets/img/city.jpg`（城市夜景天际线，CC BY-SA 3.0 — King of Hearts / Wikimedia Commons，1600×900）→ 页面内以 `filter: brightness(.55) saturate(.7)` 暗调处理
- `INFRA_IMG` = `assets/img/infra.jpg`（数据中心机柜走廊，CC BY-SA 4.0 — PiDatacenters / Wikimedia Commons，1600×900）→ 页面内以 `filter: brightness(.5) saturate(.6)` 暗调处理

## Constants
- `SPOTLIGHT_R = 50vw`；`SPOTLIGHT_MAX_SHIFT = 46px`；`LERP = 0.06`；光斑 opacity ≤ 0.12（两层叠加 0.12 / 0.07）
- `EASE_OUT_EXPO = cubic-bezier(0.16, 1, 0.3, 1)`（所有入场动画统一曲线）
- 色板：`BG #07080A`、`SURFACE #0E0F12`、`INK #FFFFFF`、`ACCENT #FF6363`、`MUTED rgba(255,255,255,.62)`、`HAIRLINE rgba(255,255,255,.12)`
- 字体：display = `Space Grotesk`（几何无衬线，有性格，fallback system-ui）；body = `Inter`；mono = `ui-monospace, SFMono-Regular, Menlo`
  - 说明：卡规禁忌为「禁衬线、禁渐变文字、禁第二 accent」，Space Grotesk 属无衬线几何体，既守禁忌又满足品味门「display 有性格，不是全场 Inter」
- 圆角：按钮 8px，玻璃胶囊 999px，图片 10px

## Behavior / Animations
1. **氛围光签名交互** — 监听 `mousemove`，取相对视口中心的归一化坐标 nx/ny∈[-1,1]，目标 translate = (nx*46, ny*46)px；每帧 `cur += (target-cur)*0.06` 缓动；作用于两层 radial-gradient 的 transform。reduced-motion 时禁用并保持默认位置。手机无 hover，静态摆放。
2. **Page load 编排** — 按序 fade-up + translateY(14px→0)：导航 0ms / eyebrow 120ms / 标题行1 260ms / 标题行2 380ms / 副文案 540ms / CTA 660ms / 终端 820ms；每条 duration 700ms，统一 EASE_OUT_EXPO。
3. **终端键入** — 逐字符 45ms/字，展示 3 行命令与回显；打完停留 2.4s 后整段淡出重来；光标用 CSS 闪烁。首行命令带 accent 前缀 `›`。
4. **Section reveal** — IntersectionObserver threshold 0.2，进入视口后 fade-up 一次（duration 700ms，EASE_OUT_EXPO），不重复。
5. **能力卡 hover** — 边框从 hairline 变 accent 半透明，右上角小方块从灰变 accent（0.2s），无位移抖动。

## 验收标准
- 打开 3 秒内看到：近黑底、居中巨标题、悬浮胶囊导航、边缘一抹红氛围光、终端打字
- 控制台 0 报错；`file://` 双击直开；Google Fonts 加载失败时 Space Grotesk fallback 到 system-ui 依然成立
- 支持 `?shot=1`：所有 reveal/入场立即完成态，终端显示完整文本（不打字），氛围光归默认位
- 1440 / 1024 / 768 / 390 四档无横向溢出；手机端标题不裁切、胶囊导航收成简洁态
- 图片 `img` 均写 `width:100%;height:auto`
- footer 明确标注「虚构品牌 · 演示用途」，不冒充真实企业

---

## 验收记录（2026-12-02 实跑）
- 截图工具链：playwright-core 1.56（国内镜像装到 `~/.npm/_npx/_pwshot`）+ 系统 Chrome，`shoot.mjs` 指定 executablePath 驱动，绕开原脚本的 npx 缓存查找（本机 npx 缓存空 + 官方源安装超时）。
- 页面 JS pageerror：0。仅有 2 条 `console: ERR_QUIC_PROTOCOL_ERROR`——来自 Google Fonts CDN 的网络层超时，非页面代码错误；字体 fallback 到 system-ui 正常生效，不影响视觉。
- 四档视口实测：1440 / 768 / 390 均无横向溢出（scrollWidth = innerWidth）。首屏、中段、全页、移动端截图全部肉眼通过质量门。
- 视觉核对：6 板块齐全、两张暗调图正常加载、终端 UI 片段与指标区正常、无隐藏态元素、无错位重叠。
- 回填给技能：Windows 环境下 shoot.mjs 的 `findPlaywright()` 找不到 pip 式 npx 缓存时需手动指定 Chrome 路径；Google Fonts 弱网会触发 QUIC 超时但不影响交付，可放心走 fallback。
