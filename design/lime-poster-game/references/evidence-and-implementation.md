# 逆向证据与实现参考

预设站：lastcountry.pages.dev（Last country standing，每日投票淘汰一个国家的
地图游戏，2026-12 中旬上线）。以下为 2026-12-18 用 REA
（morluto/rea，rea-agents 7.2.0）做的被动运行时逆向记录：浏览器场景捕获
（桌面 1440×1000 与移动 443×900 两视口，抓 DOM / 无障碍树 / 网络事件 /
截图）+ 脚本响应体静态分析。未投票、未提交表单、未登录。

## 技术构成（实测）

- **零框架原生 JS**：无 React/Vue/Svelte 痕迹。站点自有脚本为
  `theme.js`（约 0.4KB，首帧定主题）、`quick.js`（约 2.4KB，快速状态）、
  `app.js`（约 51KB，主玩法）、`nw.js`（约 25KB，新世界模式）、
  `nw-geo.js`（约 5.9KB）；第三方仅 `vendor/d3.min.js` 与
  `vendor/topojson-client.min.js`。
- **CSS 全内联**：文档内 8 个 `<style>` 块共约 28KB，无独立样式表请求
  （唯一 stylesheet 是 Google Fonts）。Token 以 CSS 变量组织，
  默认深色、 `[data-theme="light"]` 覆盖浅色（见
  [Token 与组件规范](tokens-and-components.md)）。
- **字体**：Google Fonts `Anton` + `Inter:wght@400;500;600;700`，
  `display=swap`；等宽走系统栈。
- **地图**：TopoJSON 数据（`world.json`，另有 `uk.json`、`kosovo.json`
  补丁）+ D3 `geoEqualEarth`（主图）/`geoMercator`、`geoPath` 渲染为
  内联 SVG 路径，`d3.zoom` 做缩放平移；页面零 `<img>`，国旗用 emoji。
- **数据接口**：同源 JSON API（`/api/lcs/state`、`feed`、`winner` 等，
  新世界模式在 `/api/lcs/nw/*`），前端轮询刷新在线人数、票数与实时流；
  提交类动作挂 Cloudflare Turnstile（`render=explicit`），浏览不挡。
- **托管**：Cloudflare Pages（`*.pages.dev`）+ Cloudflare Web Analytics；
  未知路径走 SPA fallback（`/robots.txt`、`/manifest.webmanifest`
  均返回应用本身）。

## 布局实测

- 桌面：左地图约 72% 宽，右栏信息栈（我的选择 / 今日揭晓 / 墓地 /
  实时流）；顶部莱姆横幅、标题与统计带横贯，揭晓弹窗居中。
- 移动：单列居中，统计带自动换行（倒计时独占一行），CTA 与搜索全宽，
  模式控件两等分，选中详情以底部栏升起，悬浮药丸避开右下安全区。
- DOM 语义完整：`h1–h3`、`nav`、`main`、`tablist/tab`、`combobox`、
  `dialog` 及缩放/复位/主题钮的 `aria-label` 齐全。

## 复刻路径（同等量级）

1. 单 HTML 文档：内联 CSS（变量双主题）+ Anton/Inter 字体链接，
   `theme.js` 同步小脚本在首帧前写 `data-theme`。
2. 地图：TopoJSON 世界数据 + D3 投影生成 SVG 路径，状态用填充色区分
   （存活/淘汰/悬停/选中），`d3.zoom` 处理缩放与选中定位动画。
3. 状态：一个 `state` JSON 接口供首屏与轮询（在线数、票数、榜单、
   墓地），`feed` 接口供实时流增量；提交动作单独挂人机验证。
4. 动效按 [动效清单](tokens-and-components.md#动效清单) 实现，
   叙事节点用弹性缓动，日常交互 `.15–.3s` 线性/ ease。
5. 无障碍：语义标签、焦点可见、`prefers-reduced-motion` 关脉冲与入场。

## 局限与未验证项

- Token 与字体为运行时实测；脚本为压缩前的可读原生 JS，但本文只记录
  结构与行为事实，不复述其代码。
- 捕获时点为上线第 7 天、揭晓弹窗在场的状态；投票提交后的完整流程
  未实际触发（被动观察边界），确认态细节来自 DOM 与样式推断。
- 后端实现（存储、计票、防刷规则）不在前端证据范围内，未做推断。
- 捕获经 VM 出网代理完成，浏览器侧忽略了代理证书校验；内容与公开
  访问一致性已由 DOM/截图交叉核对，但严格取证场景应直连复核。

## 出处与边界

本 skill 是对公开站点设计系统的研究性总结，Token 数值为事实性测量结果；
文案、布局代码与视觉资产不属于本 skill，复刻时应做独立实现，
不要冒充原站或复制其品牌与内容。
