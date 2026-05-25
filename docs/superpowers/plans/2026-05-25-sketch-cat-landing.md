# 简笔画小猫 Landing Page 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 实现一个纯静态的简笔画小猫滚动绘本式 landing page，9 个 section + 7 个互动玩具 + 跨段贯穿小猫脚印 + 拉灯绳切夜色。

**Architecture:** 单页 HTML + 模块化原生 ES Module JS + 分文件 CSS。无构建步骤、无第三方框架；视觉用 SVG（线条 / 滤镜质感）+ CSS keyframes 实现；进入视口由 IntersectionObserver 触发；夜色靠 CSS custom properties 切换。前端视觉打磨阶段会调用 `frontend-design` 技能复核。

**Tech Stack:** HTML5 / 原生 ES Modules / CSS3（custom properties + animation）/ inline SVG / Google Fonts (`Caveat` + `Patrick Hand`)。本地起服务用 `python -m http.server` 即可，部署可选 Vercel。

**Spec:** `docs/superpowers/specs/2026-05-25-sketch-cat-landing-design.md`

---

## 文件结构（实现前先对齐）

```
claude_study/
├── index.html                       9 个 <section> 骨架 + <svg defs> 全局滤镜
├── styles/
│   ├── base.css                     CSS 变量、字体、纸张底、reset
│   ├── theme.css                    日 / 夜两套主题变量
│   ├── sections.css                 每段的布局 + 入场 keyframes
│   └── toys.css                     7 个玩具的视觉细节（猫、鱼、云…）
├── scripts/
│   ├── main.js                      ES Module 入口；按 DOM 分发 toy
│   ├── observer.js                  IntersectionObserver → 给 section 加 .is-visible
│   ├── theme.js                     拉灯绳切日/夜
│   ├── cat-journey.js               跨段小猫路径动画 + 脚印
│   ├── scroll-driven.js             封面 + 结尾的 scroll-linked 进度
│   ├── reduced-motion.js            探测 prefers-reduced-motion
│   └── toys/
│       ├── pet.js                   摸一下
│       ├── window.js                推开窗
│       ├── fish.js                  戳鱼缸
│       ├── cloud.js                 按住云
│       ├── lamp.js                  拉灯绳（调用 theme.js）
│       ├── stars.js                 划星空
│       └── yarn.js                  拖毛线球（最复杂，最后做）
├── assets/
│   └── svg/
│       ├── cat.svg                  主角小猫（多动作 group）
│       └── filter-rough.svg         全局手绘质感滤镜（也可内联到 index.html）
├── README.md                        本地起服务 + 改文案说明
└── .gitignore
```

**职责切分原则**

- 每个 toy 模块只暴露一个 `init(rootEl)`，由 `main.js` 用 `data-toy="pet"` 这类属性反查并调用。
- DOM 结构在 `index.html` 写死，JS 不创建大段 DOM，只挂事件 + 改 class / 属性。
- 所有跨模块状态（夜色、reduced-motion）都走 `<html>` 上的 class，模块订阅而非互相调用。

---

## 开发顺序总览

| 任务 | 主题 | 产出 |
|------|------|------|
| 1 | 项目脚手架 | 空 9 段骨架，能 `python -m http.server` 看到纸张底 |
| 2 | 主题变量 + 字体 | 日/夜两套色变量，标题用 Caveat |
| 3 | 全局 SVG 滤镜 + 一只主角猫 | 封面那只猫画出来 |
| 4 | IntersectionObserver | 滚到一段时给 section 加 `.is-visible` |
| 5 | 入场动画 keyframes（封面） | 滚到封面线条逐笔画出来 |
| 6 | Toy 1 · 摸一下 | 悬停猫头 → 眯眼 + Z 字 |
| 7 | Toy 2 · 推开窗 | 点窗 → 窗扇推开 |
| 8 | Toy 3 · 戳鱼缸 | 点鱼 → 鱼受惊 + 气泡 |
| 9 | Toy 4 · 按住云 | 按住 → 下雨 |
| 10 | Toy 5 · 拉灯绳 + 主题切换 | 切夜色，复原也能 |
| 11 | Toy 6 · 划星空 | 鼠标轨迹生成星星 |
| 12 | Toy 7 · 拖毛线球 | 拖拽 + 简单物理 + 弹墙 |
| 13 | 跨段小猫脚印贯穿 | 8 个 transition 接通 |
| 14 | 滚动驱动加重头戏（封面 + 结尾） | scrollY → 进度 |
| 15 | 移动端 + reduced-motion + 键盘 | 三类可访问性收口 |
| 16 | 视觉打磨（frontend-design） | 间距 / 字号 / 配色对位 |
| 17 | README + 部署可选 | 文档 + `vercel deploy` 选项 |

每个任务结束都 commit。如果当前目录还不是 git 仓库，任务 1 内会 `git init`。

---

### Task 1: 项目脚手架

**Files:**
- Create: `index.html`
- Create: `styles/base.css`
- Create: `.gitignore`
- Create: `README.md`

- [ ] **Step 1: 初始化 git 仓库（如还不是）**

Run:
```bash
cd D:/Claude/claude_study
git init
```

Expected: `Initialized empty Git repository in D:/Claude/claude_study/.git/`

如果已经是 git 仓库，跳过这步。

- [ ] **Step 2: 写 `.gitignore`**

```
.superpowers/
.DS_Store
node_modules/
.vercel/
```

- [ ] **Step 3: 写 `index.html`（9 段空骨架）**

```html
<!DOCTYPE html>
<html lang="zh-CN" data-theme="day">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>小猫的小世界</title>
    <link rel="stylesheet" href="./styles/base.css" />
  </head>
  <body>
    <main>
      <section id="cover" class="section section--full">
        <h1>封面</h1>
      </section>
      <section id="pet" class="section" data-toy="pet">
        <h2>1 · 摸一下</h2>
      </section>
      <section id="window" class="section" data-toy="window">
        <h2>2 · 推开窗</h2>
      </section>
      <section id="fish" class="section" data-toy="fish">
        <h2>3 · 戳鱼缸</h2>
      </section>
      <section id="yarn" class="section" data-toy="yarn">
        <h2>4 · 拖毛线球</h2>
      </section>
      <section id="cloud" class="section" data-toy="cloud">
        <h2>5 · 按住云</h2>
      </section>
      <section id="lamp" class="section" data-toy="lamp">
        <h2>6 · 拉灯绳</h2>
      </section>
      <section id="stars" class="section section--full" data-toy="stars">
        <h2>7 · 划星空</h2>
      </section>
      <section id="end" class="section section--short">
        <h2>the end</h2>
      </section>
    </main>
  </body>
</html>
```

- [ ] **Step 4: 写 `styles/base.css`**

```css
*,
*::before,
*::after { box-sizing: border-box; }

html, body { margin: 0; padding: 0; }

html {
  background: #F4ECD8;
  color: #3D2817;
  font-family: system-ui, sans-serif;
}

body { min-height: 100vh; }

main { display: block; }

.section {
  min-height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 64px 24px;
}

.section--full { min-height: 100vh; }
.section--short { min-height: 60vh; }

@media (max-width: 768px) {
  .section { min-height: 700px; }
}
```

- [ ] **Step 5: 写 `README.md`**

```markdown
# 小猫的小世界

一只用棕墨线条画在牛皮纸上的小猫，带你滚动着逛它的小世界。

## 本地预览

```bash
python -m http.server 5173
# 然后打开 http://localhost:5173
```

## 目录结构

- `index.html` 主页面
- `styles/` 分模块的 CSS
- `scripts/` 原生 ES Module JS
- `assets/svg/` 可复用 SVG
- `docs/superpowers/specs/` 设计稿
- `docs/superpowers/plans/` 实现计划
```

- [ ] **Step 6: 本地起服务自测**

Run:
```bash
python -m http.server 5173
```

打开 `http://localhost:5173`，应能看到牛皮纸底色 + 9 个段标题，可以从上滚到下。停掉服务（Ctrl-C）。

- [ ] **Step 7: Commit**

```bash
git add index.html styles/base.css .gitignore README.md
git commit -m "feat(scaffold): 9 段空骨架 + 牛皮纸底色"
```

---

### Task 2: 主题变量 + 字体

**Files:**
- Create: `styles/theme.css`
- Modify: `styles/base.css`（替换硬编码颜色为变量）
- Modify: `index.html`（引入 Google Fonts + 新 css）

- [ ] **Step 1: 写 `styles/theme.css`**

```css
:root,
html[data-theme="day"] {
  --paper: #F4ECD8;
  --ink: #3D2817;
  --accent: #E8B872;
  --accent-soft: #F0CB8E;
  --muted: #B8A88A;
}

html[data-theme="night"] {
  --paper: #1A1F2E;
  --ink: #E8DCC0;
  --accent: #5C7CA8;
  --accent-soft: #6F92BC;
  --muted: #4A5468;
  --star: #F4D77A;
}

html {
  transition: background-color 600ms ease, color 600ms ease;
}
```

- [ ] **Step 2: 修改 `styles/base.css` 用变量**

```css
*,
*::before,
*::after { box-sizing: border-box; }

html, body { margin: 0; padding: 0; }

html {
  background: var(--paper);
  color: var(--ink);
  font-family: 'Patrick Hand', system-ui, sans-serif;
}

body { min-height: 100vh; }

h1, h2, h3 {
  font-family: 'Caveat', 'Patrick Hand', cursive;
  font-weight: 700;
  margin: 0;
  letter-spacing: 0.02em;
}

h1 { font-size: clamp(48px, 8vw, 96px); }
h2 { font-size: clamp(32px, 5vw, 56px); }

main { display: block; }

.section {
  min-height: 80vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 64px 24px;
  font-size: 18px;
}

.section--full { min-height: 100vh; }
.section--short { min-height: 60vh; }

@media (max-width: 768px) {
  .section { min-height: 700px; }
}
```

- [ ] **Step 3: 修改 `index.html` <head>**

在 `<title>` 和 `<link rel="stylesheet" href="./styles/base.css" />` 之间插入：

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  rel="stylesheet"
  href="https://fonts.googleapis.com/css2?family=Caveat:wght@500;700&family=Patrick+Hand&display=swap"
/>
<link rel="stylesheet" href="./styles/theme.css" />
```

注意：`theme.css` 必须在 `base.css` 之前（base 用到变量）。整个顺序应是 fonts → theme → base。

- [ ] **Step 4: 验证**

Run:
```bash
python -m http.server 5173
```

打开页面 → 字体应变成手写体（Caveat 标题、Patrick Hand 正文），颜色看起来一样（变量值一致）。

DevTools Console 试运行：

```js
document.documentElement.dataset.theme = 'night';
```

页面应淡入夜色（深蓝底 + 米色字）。改回 `'day'` 复原。

- [ ] **Step 5: Commit**

```bash
git add styles/theme.css styles/base.css index.html
git commit -m "feat(theme): 日/夜主题变量 + 手写字体"
```

---

### Task 3: 全局 SVG 滤镜 + 主角小猫

**Files:**
- Create: `assets/svg/cat.svg`（参考用，先内联到 index.html 也可）
- Modify: `index.html`（在 body 顶部加全局 `<svg defs>` 含滤镜 + 在封面段放猫的 SVG）
- Modify: `styles/sections.css`（**新建**：封面布局 + cat svg 大小）

- [ ] **Step 1: 在 `index.html` body 最顶部加全局 defs**

紧贴 `<body>` 之后：

```html
<svg width="0" height="0" style="position:absolute" aria-hidden="true">
  <defs>
    <filter id="rough">
      <feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="2" seed="3" />
      <feDisplacementMap in="SourceGraphic" scale="1.5" />
    </filter>
  </defs>
</svg>
```

- [ ] **Step 2: 替换封面 section 内容**

把 `<section id="cover" class="section section--full"><h1>封面</h1></section>` 改成：

```html
<section id="cover" class="section section--full">
  <div class="cover">
    <h1 class="cover__title">小猫的小世界</h1>
    <p class="cover__subtitle">滚一下，看看会发生什么</p>
    <svg class="cover__cat" viewBox="0 0 240 200" xmlns="http://www.w3.org/2000/svg" aria-label="小猫">
      <g filter="url(#rough)">
        <path class="ink" fill="var(--accent)" d="M85 85 L 95 55 L 110 78 L 135 78 L 150 55 L 160 85 Q 175 120 160 150 Q 140 172 122 172 Q 105 172 85 150 Q 70 120 85 85 Z" />
        <circle class="ink" cx="107" cy="105" r="3" fill="var(--ink)" />
        <circle class="ink" cx="138" cy="105" r="3" fill="var(--ink)" />
        <path class="ink" d="M115 122 L 122 128 L 129 122" />
        <path class="ink" d="M93 130 L 78 132 M93 134 L 80 138" />
        <path class="ink" d="M147 130 L 162 132 M147 134 L 160 138" />
        <path class="ink cat__tail" fill="var(--accent)" d="M158 150 Q 195 145 200 115 L 195 130 Q 178 150 158 150 Z" />
      </g>
    </svg>
  </div>
</section>
```

- [ ] **Step 3: 创建 `styles/sections.css`**

```css
.ink {
  fill: none;
  stroke: var(--ink);
  stroke-width: 2.6;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.cover {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 16px;
}

.cover__title { color: var(--ink); }
.cover__subtitle { color: var(--muted); margin: 0; }
.cover__cat { width: min(360px, 70vw); height: auto; margin-top: 24px; }

.cat__tail {
  transform-origin: 168px 145px;
  animation: cat-tail 2.4s ease-in-out infinite;
}

@keyframes cat-tail {
  0%, 100% { transform: rotate(-10deg); }
  50%      { transform: rotate(10deg); }
}
```

- [ ] **Step 4: 在 `index.html` head 引入 sections.css**

在 `theme.css` 和 `base.css` 之后追加：

```html
<link rel="stylesheet" href="./styles/sections.css" />
```

- [ ] **Step 5: 验证**

Run `python -m http.server 5173`。封面应看到：
- "小猫的小世界" 大标题（手写花字）
- 棕色填橙黄主体的小猫
- 线条带轻微毛糙（feTurbulence 生效）
- 尾巴左右摆动

- [ ] **Step 6: Commit**

```bash
git add index.html styles/sections.css assets/svg/cat.svg
git commit -m "feat(cover): 加全局 rough 滤镜与封面小猫"
```

> 备注：`assets/svg/cat.svg` 暂时不做独立外链文件，等后续要在多段复用时再抽。把 SVG 内联到 HTML 是为了滤镜引用最稳。

---

### Task 4: IntersectionObserver 入场标记

**Files:**
- Create: `scripts/observer.js`
- Create: `scripts/main.js`
- Modify: `index.html`（引入 main.js）

- [ ] **Step 1: 写 `scripts/observer.js`**

```js
export function observeSections() {
  const sections = document.querySelectorAll('.section');
  if (!('IntersectionObserver' in window)) {
    sections.forEach((s) => s.classList.add('is-visible'));
    return;
  }

  const io = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          io.unobserve(entry.target);
        }
      }
    },
    { threshold: 0.25 },
  );

  sections.forEach((s) => io.observe(s));
}
```

- [ ] **Step 2: 写 `scripts/main.js`**

```js
import { observeSections } from './observer.js';

function boot() {
  observeSections();
}

if (document.readyState === 'loading') {
  document.addEventListener('DOMContentLoaded', boot);
} else {
  boot();
}
```

- [ ] **Step 3: 在 `index.html` body 末尾引入**

`</body>` 之前：

```html
<script type="module" src="./scripts/main.js"></script>
```

- [ ] **Step 4: 验证**

打开页面 → DevTools Elements 面板 → 滚到任一段，看那一段的 `<section>` 上是否多出 `is-visible` 类。

- [ ] **Step 5: Commit**

```bash
git add scripts/observer.js scripts/main.js index.html
git commit -m "feat(observer): 进入视口给 section 加 .is-visible"
```

---

### Task 5: 入场动画 — 封面线条画出来

**Files:**
- Modify: `styles/sections.css`

- [ ] **Step 1: 给 cover 的 `.ink` 加 stroke-dash 起始状态 + 动画**

在 `styles/sections.css` 末尾追加：

```css
#cover .ink {
  stroke-dasharray: 600;
  stroke-dashoffset: 600;
}

#cover.is-visible .ink {
  animation: ink-draw 1.6s ease-out forwards;
}

#cover .ink:nth-child(2),
#cover .ink:nth-child(3),
#cover .ink:nth-child(4),
#cover .ink:nth-child(5),
#cover .ink:nth-child(6) {
  animation-delay: 0.6s;
}

#cover .cat__tail {
  animation-delay: 1.4s;
}

@keyframes ink-draw {
  to { stroke-dashoffset: 0; }
}

#cover .cover__title,
#cover .cover__subtitle {
  opacity: 0;
  transform: translateY(8px);
  transition: opacity 800ms ease, transform 800ms ease;
}

#cover.is-visible .cover__title { opacity: 1; transform: none; }
#cover.is-visible .cover__subtitle { opacity: 1; transform: none; transition-delay: 200ms; }
```

> 注：`stroke-dasharray` 600 是粗略上限，对小猫主体足够；如果某段路径更长以后再调。

- [ ] **Step 2: 验证**

刷新页面 → 封面应看到：
- 标题先淡入
- 小猫线条从无到有逐笔画出来
- 尾巴最后摆起来

如果第一次进入太快没看到（直接已经画完），把页面刷新到顶部再观察。

- [ ] **Step 3: Commit**

```bash
git add styles/sections.css
git commit -m "feat(cover): 入场时线条逐笔画出"
```

---

### Task 6: Toy 1 · 摸一下

**Files:**
- Create: `scripts/toys/pet.js`
- Create: `styles/toys.css`
- Modify: `index.html`（替换 #pet 段）
- Modify: `scripts/main.js`（注册 toy）

- [ ] **Step 1: 替换 `#pet` section**

```html
<section id="pet" class="section" data-toy="pet">
  <div class="toy">
    <h2>摸一下我</h2>
    <svg class="toy__stage pet" viewBox="0 0 300 220" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <g class="pet__head">
          <path class="ink" fill="var(--accent)" d="M105 105 L 115 75 L 130 98 L 155 98 L 170 75 L 180 105 Q 195 140 180 170 Q 160 192 142 192 Q 125 192 105 170 Q 90 140 105 105 Z" />
          <g class="pet__eyes">
            <circle class="ink" cx="127" cy="125" r="3" fill="var(--ink)" />
            <circle class="ink" cx="158" cy="125" r="3" fill="var(--ink)" />
          </g>
          <path class="ink" d="M135 142 L 142 148 L 149 142" />
          <path class="ink" d="M113 150 L 98 152 M113 154 L 100 158" />
          <path class="ink" d="M167 150 L 182 152 M167 154 L 180 158" />
        </g>
        <g class="pet__zzz" aria-hidden="true">
          <path class="ink" d="M210 80 L 230 80 L 210 100 L 230 100" />
        </g>
      </g>
    </svg>
    <p class="toy__hint">把鼠标放到猫头上</p>
  </div>
</section>
```

- [ ] **Step 2: 创建 `styles/toys.css`**

```css
.toy {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 16px;
}

.toy__stage {
  width: min(420px, 80vw);
  height: auto;
}

.toy__hint {
  color: var(--muted);
  font-size: 16px;
}

/* === pet === */
.pet__head { cursor: pointer; }

.pet__zzz {
  opacity: 0;
  transform: translate(0, 0);
  transition: opacity 200ms ease;
}

.pet.is-petting .pet__zzz {
  opacity: 1;
  animation: zzz-float 1.6s ease-out infinite;
}

@keyframes zzz-float {
  0%   { transform: translate(0, 0);   opacity: 0; }
  20%  { opacity: 1; }
  100% { transform: translate(10px, -30px); opacity: 0; }
}

.pet.is-petting .pet__eyes circle {
  transform: scaleY(0.15);
  transform-origin: center;
  transition: transform 200ms ease;
}

.pet__eyes circle {
  transition: transform 200ms ease;
  transform-origin: center;
}
```

- [ ] **Step 3: 在 `index.html` head 引入 toys.css**

在 `sections.css` 之后追加：

```html
<link rel="stylesheet" href="./styles/toys.css" />
```

- [ ] **Step 4: 写 `scripts/toys/pet.js`**

```js
export function initPet(root) {
  const stage = root.querySelector('.pet');
  const head = root.querySelector('.pet__head');
  if (!stage || !head) return;

  const on = () => stage.classList.add('is-petting');
  const off = () => stage.classList.remove('is-petting');

  head.addEventListener('pointerenter', on);
  head.addEventListener('pointerleave', off);
  head.addEventListener('focus', on);
  head.addEventListener('blur', off);
  head.setAttribute('tabindex', '0');
  head.setAttribute('role', 'button');
  head.setAttribute('aria-label', '摸一下小猫');
}
```

- [ ] **Step 5: 修改 `scripts/main.js` 注册 toy**

```js
import { observeSections } from './observer.js';
import { initPet } from './toys/pet.js';

const TOYS = {
  pet: initPet,
};

function bootToys() {
  document.querySelectorAll('[data-toy]').forEach((el) => {
    const name = el.dataset.toy;
    const init = TOYS[name];
    if (init) init(el);
  });
}

function boot() {
  observeSections();
  bootToys();
}

if (document.readyState === 'loading') {
  document.addEventListener('DOMContentLoaded', boot);
} else {
  boot();
}
```

- [ ] **Step 6: 验证**

刷新页面 → 滚到 "摸一下" 段 → 鼠标移到猫头：
- 眼睛眯成一条线
- 右上角 Z 字飘出来循环

移开 → 复原。Tab 键切到猫头按 Enter（focus）也应触发。

- [ ] **Step 7: Commit**

```bash
git add scripts/toys/pet.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/pet): 悬停猫头 → 眯眼 + Z 字咕噜"
```

---

### Task 7: Toy 2 · 推开窗

**Files:**
- Create: `scripts/toys/window.js`
- Modify: `index.html`（替换 #window 段）
- Modify: `styles/toys.css`（追加 window）
- Modify: `scripts/main.js`（注册）

- [ ] **Step 1: 替换 `#window` section**

```html
<section id="window" class="section" data-toy="window">
  <div class="toy">
    <h2>推开窗</h2>
    <svg class="toy__stage window" viewBox="0 0 320 240" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <g class="window__far" aria-hidden="true">
          <path class="ink" d="M40 130 L 70 110 L 90 130 L 110 100 L 140 130 L 165 105 L 200 130 L 230 110 L 270 130" />
          <circle class="ink" cx="240" cy="80" r="14" fill="var(--accent-soft)" />
        </g>
        <g class="window__frame">
          <rect class="ink" x="80" y="40" width="160" height="160" fill="var(--paper)" />
          <line class="ink" x1="160" y1="40" x2="160" y2="200" />
          <line class="ink" x1="80" y1="120" x2="240" y2="120" />
        </g>
        <g class="window__pane window__pane--left">
          <rect class="ink" x="80" y="40" width="80" height="160" fill="var(--accent-soft)" />
          <line class="ink" x1="80" y1="120" x2="160" y2="120" />
        </g>
        <g class="window__pane window__pane--right">
          <rect class="ink" x="160" y="40" width="80" height="160" fill="var(--accent-soft)" />
          <line class="ink" x1="160" y1="120" x2="240" y2="120" />
        </g>
      </g>
    </svg>
    <p class="toy__hint">点一下窗</p>
  </div>
</section>
```

- [ ] **Step 2: 在 `styles/toys.css` 追加 window**

```css
/* === window === */
.window__pane {
  transform-origin: 160px 120px;
  transition: transform 800ms cubic-bezier(0.5, 0, 0.2, 1);
  cursor: pointer;
}

.window__pane--left  { transform-origin: 80px 120px; }
.window__pane--right { transform-origin: 240px 120px; }

.window.is-open .window__pane--left  { transform: perspective(600px) rotateY(-95deg); }
.window.is-open .window__pane--right { transform: perspective(600px) rotateY( 95deg); }

.window__far {
  opacity: 0;
  transition: opacity 800ms ease 200ms;
}

.window.is-open .window__far {
  opacity: 1;
}
```

- [ ] **Step 3: 写 `scripts/toys/window.js`**

```js
export function initWindow(root) {
  const stage = root.querySelector('.window');
  const frame = root.querySelector('.window__frame');
  if (!stage || !frame) return;

  const toggle = () => stage.classList.toggle('is-open');

  stage.addEventListener('click', (e) => {
    if (e.target.closest('.window__pane') || e.target.closest('.window__frame')) {
      toggle();
    }
  });

  frame.setAttribute('tabindex', '0');
  frame.setAttribute('role', 'button');
  frame.setAttribute('aria-label', '推开窗');
  frame.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      toggle();
    }
  });
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注册**

把：

```js
import { initPet } from './toys/pet.js';

const TOYS = {
  pet: initPet,
};
```

改成：

```js
import { initPet } from './toys/pet.js';
import { initWindow } from './toys/window.js';

const TOYS = {
  pet: initPet,
  window: initWindow,
};
```

- [ ] **Step 5: 验证**

刷新页面 → 滚到"推开窗"段 → 点窗户：两扇玻璃向外打开，远处地平线 + 太阳淡入。再点一下复原。

- [ ] **Step 6: Commit**

```bash
git add scripts/toys/window.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/window): 点击推开窗扇 + 远景淡入"
```

---

### Task 8: Toy 3 · 戳鱼缸

**Files:**
- Create: `scripts/toys/fish.js`
- Modify: `index.html`（替换 #fish 段）
- Modify: `styles/toys.css`（追加 fish）
- Modify: `scripts/main.js`

- [ ] **Step 1: 替换 `#fish` section**

```html
<section id="fish" class="section" data-toy="fish">
  <div class="toy">
    <h2>戳鱼缸</h2>
    <svg class="toy__stage fish" viewBox="0 0 320 240" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <path class="ink" fill="var(--paper)" d="M50 50 Q 160 38 270 50 L 270 200 Q 160 212 50 200 Z" />
        <g class="fish__body" tabindex="0" role="button" aria-label="戳一下鱼">
          <path class="ink" fill="var(--accent)" d="M140 120 Q 155 105 175 120 Q 155 135 140 120 Z" />
          <path class="ink" fill="var(--accent)" d="M175 120 L 188 110 L 188 130 Z" />
          <circle cx="148" cy="118" r="1.6" fill="var(--ink)" />
        </g>
        <g class="fish__bubbles" aria-hidden="true">
          <circle class="ink fish__bubble" cx="80" cy="180" r="0" fill="var(--paper)" />
          <circle class="ink fish__bubble" cx="100" cy="190" r="0" fill="var(--paper)" />
          <circle class="ink fish__bubble" cx="120" cy="180" r="0" fill="var(--paper)" />
        </g>
      </g>
    </svg>
    <p class="toy__hint">点一下小鱼</p>
  </div>
</section>
```

- [ ] **Step 2: 在 `styles/toys.css` 追加 fish**

```css
/* === fish === */
.fish__body {
  cursor: pointer;
  animation: fish-swim 5s ease-in-out infinite;
  transform-origin: center;
}

@keyframes fish-swim {
  0%   { transform: translateX(-30px); }
  50%  { transform: translateX(30px); }
  100% { transform: translateX(-30px); }
}

.fish.is-poked .fish__body {
  animation: fish-dart 800ms ease-out;
}

@keyframes fish-dart {
  0%   { transform: translateX(0); }
  40%  { transform: translateX(-60px) translateY(-10px); }
  100% { transform: translateX(-30px); }
}

.fish__bubble { r: 0; }

.fish.is-poked .fish__bubble {
  animation: bubble-up 1.4s ease-out forwards;
}

.fish.is-poked .fish__bubble:nth-child(2) { animation-delay: 200ms; }
.fish.is-poked .fish__bubble:nth-child(3) { animation-delay: 400ms; }

@keyframes bubble-up {
  0%   { r: 0;    opacity: 0; transform: translateY(0); }
  20%  { r: 4;    opacity: 1; }
  100% { r: 4;    opacity: 0; transform: translateY(-90px); }
}
```

> 注：CSS 直接动画 `r` 是 SVG 2 才稳。多数现代浏览器（Chrome/Edge/Firefox）已支持。Safari 旧版不支持，下个版本可改成 `transform: scale()`。

- [ ] **Step 3: 写 `scripts/toys/fish.js`**

```js
export function initFish(root) {
  const stage = root.querySelector('.fish');
  const body = root.querySelector('.fish__body');
  if (!stage || !body) return;

  const poke = () => {
    stage.classList.remove('is-poked');
    void stage.offsetWidth; // restart animation
    stage.classList.add('is-poked');
  };

  body.addEventListener('click', poke);
  body.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      poke();
    }
  });
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注册**

追加导入和映射：

```js
import { initFish } from './toys/fish.js';

// ...
const TOYS = {
  pet: initPet,
  window: initWindow,
  fish: initFish,
};
```

- [ ] **Step 5: 验证**

刷新页面 → 滚到"戳鱼缸" → 鱼缓慢左右游动；点一下鱼 → 鱼快速逃窜，三个气泡冒上去。

- [ ] **Step 6: Commit**

```bash
git add scripts/toys/fish.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/fish): 点鱼受惊 + 气泡上浮"
```

---

### Task 9: Toy 4 · 按住云

**Files:**
- Create: `scripts/toys/cloud.js`
- Modify: `index.html`（替换 #cloud 段）
- Modify: `styles/toys.css`
- Modify: `scripts/main.js`

- [ ] **Step 1: 替换 `#cloud` section**

```html
<section id="cloud" class="section" data-toy="cloud">
  <div class="toy">
    <h2>按住云</h2>
    <svg class="toy__stage cloud" viewBox="0 0 320 240" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <g class="cloud__body" tabindex="0" role="button" aria-label="按住云">
          <path class="ink" fill="var(--paper)" d="M80 100 Q 90 70 130 70 Q 165 60 185 90 Q 215 90 220 115 Q 240 115 240 135 Q 240 152 220 152 L 100 152 Q 70 152 70 130 Q 70 110 80 100 Z" />
        </g>
        <g class="cloud__rain" aria-hidden="true">
          <line class="ink rain rain--1" x1="105" y1="160" x2="100" y2="180" />
          <line class="ink rain rain--2" x1="135" y1="160" x2="130" y2="180" />
          <line class="ink rain rain--3" x1="165" y1="160" x2="160" y2="180" />
          <line class="ink rain rain--4" x1="195" y1="160" x2="190" y2="180" />
          <line class="ink rain rain--5" x1="225" y1="160" x2="220" y2="180" />
        </g>
      </g>
    </svg>
    <p class="toy__hint">长按云朵看看</p>
  </div>
</section>
```

- [ ] **Step 2: 在 `styles/toys.css` 追加 cloud**

```css
/* === cloud === */
.cloud__body { cursor: pointer; }

.cloud .rain {
  opacity: 0;
}

.cloud.is-raining .rain {
  animation: rain-fall 1s linear infinite;
}

.cloud.is-raining .rain--2 { animation-delay: 0.2s; }
.cloud.is-raining .rain--3 { animation-delay: 0.4s; }
.cloud.is-raining .rain--4 { animation-delay: 0.6s; }
.cloud.is-raining .rain--5 { animation-delay: 0.8s; }

@keyframes rain-fall {
  0%   { opacity: 0; transform: translateY(-10px); }
  20%  { opacity: 1; }
  100% { opacity: 0; transform: translateY(40px); }
}

.cloud.is-raining .cloud__body {
  animation: cloud-shake 0.4s ease-in-out infinite;
  transform-origin: 150px 100px;
}

@keyframes cloud-shake {
  0%, 100% { transform: translateX(0); }
  50%      { transform: translateX(2px); }
}
```

- [ ] **Step 3: 写 `scripts/toys/cloud.js`**

```js
export function initCloud(root) {
  const stage = root.querySelector('.cloud');
  const body = root.querySelector('.cloud__body');
  if (!stage || !body) return;

  const start = () => stage.classList.add('is-raining');
  const stop = () => stage.classList.remove('is-raining');

  body.addEventListener('pointerdown', (e) => {
    body.setPointerCapture(e.pointerId);
    start();
  });
  body.addEventListener('pointerup', stop);
  body.addEventListener('pointercancel', stop);
  body.addEventListener('pointerleave', stop);

  body.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      start();
    }
  });
  body.addEventListener('keyup', (e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      stop();
    }
  });
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注册**

追加 `initCloud`，加入 `TOYS` 映射。

- [ ] **Step 5: 验证**

刷新 → 滚到"按住云" → 鼠标按住云朵 → 雨滴循环掉落 + 云轻微抖动；松开 → 雨停。

- [ ] **Step 6: Commit**

```bash
git add scripts/toys/cloud.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/cloud): 按住云朵触发循环下雨"
```

---

### Task 10: Toy 5 · 拉灯绳 + 主题切换

**Files:**
- Create: `scripts/theme.js`
- Create: `scripts/toys/lamp.js`
- Modify: `index.html`（替换 #lamp 段）
- Modify: `styles/toys.css`
- Modify: `scripts/main.js`

- [ ] **Step 1: 写 `scripts/theme.js`**

```js
export function setTheme(name) {
  document.documentElement.dataset.theme = name;
}

export function toggleTheme() {
  const cur = document.documentElement.dataset.theme || 'day';
  setTheme(cur === 'day' ? 'night' : 'day');
}

export function getTheme() {
  return document.documentElement.dataset.theme || 'day';
}
```

- [ ] **Step 2: 替换 `#lamp` section**

```html
<section id="lamp" class="section" data-toy="lamp">
  <div class="toy">
    <h2>拉一下灯绳</h2>
    <svg class="toy__stage lamp" viewBox="0 0 240 280" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <line class="ink" x1="120" y1="0" x2="120" y2="60" />
        <path class="ink" fill="var(--accent)" d="M85 60 L 155 60 L 142 110 L 98 110 Z" />
        <line class="ink lamp__cord" x1="120" y1="110" x2="120" y2="180" tabindex="0" role="button" aria-label="拉灯绳" />
        <circle class="ink lamp__pull" cx="120" cy="184" r="6" fill="var(--accent)" />
        <g class="lamp__glow" aria-hidden="true">
          <line class="ink" x1="120" y1="120" x2="120" y2="135" />
          <line class="ink" x1="100" y1="124" x2="92"  y2="134" />
          <line class="ink" x1="140" y1="124" x2="148" y2="134" />
        </g>
      </g>
    </svg>
    <p class="toy__hint">拉一下，世界换个时间</p>
  </div>
</section>
```

- [ ] **Step 3: 在 `styles/toys.css` 追加 lamp**

```css
/* === lamp === */
.lamp__cord { cursor: pointer; stroke-width: 1.6; }
.lamp__pull { cursor: pointer; }

.lamp.is-pulled .lamp__pull {
  animation: lamp-pull 600ms ease-out;
}

@keyframes lamp-pull {
  0%   { transform: translateY(0); }
  40%  { transform: translateY(14px); }
  100% { transform: translateY(0); }
}

.lamp__glow line {
  opacity: 0;
  transition: opacity 400ms ease;
}

html[data-theme="night"] .lamp__glow line {
  opacity: 1;
}
```

- [ ] **Step 4: 写 `scripts/toys/lamp.js`**

```js
import { toggleTheme } from '../theme.js';

export function initLamp(root) {
  const stage = root.querySelector('.lamp');
  const cord = root.querySelector('.lamp__cord');
  const pull = root.querySelector('.lamp__pull');
  if (!stage || !cord || !pull) return;

  const trigger = () => {
    stage.classList.remove('is-pulled');
    void stage.offsetWidth;
    stage.classList.add('is-pulled');
    toggleTheme();
  };

  cord.addEventListener('click', trigger);
  pull.addEventListener('click', trigger);
  cord.addEventListener('keydown', (e) => {
    if (e.key === 'Enter' || e.key === ' ') {
      e.preventDefault();
      trigger();
    }
  });
}
```

- [ ] **Step 5: 在 `scripts/main.js` 注册**

追加 `initLamp`。

- [ ] **Step 6: 验证**

刷新 → 滚到"拉灯绳" → 点灯绳/拉绳球 → 整页 600ms 平滑过渡到夜色（深蓝底 + 米色字 + 灯下光线变亮）。再点一次复原回白天。

- [ ] **Step 7: Commit**

```bash
git add scripts/theme.js scripts/toys/lamp.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/lamp): 拉灯绳触发日/夜主题切换"
```

---

### Task 11: Toy 6 · 划星空

**Files:**
- Create: `scripts/toys/stars.js`
- Modify: `index.html`（替换 #stars 段）
- Modify: `styles/toys.css`
- Modify: `scripts/main.js`

- [ ] **Step 1: 替换 `#stars` section**

```html
<section id="stars" class="section section--full" data-toy="stars">
  <div class="toy">
    <h2>划过夜空</h2>
    <svg class="toy__stage stars" viewBox="0 0 600 360" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <path class="ink" fill="var(--accent-soft)" d="M420 60 Q 380 80 380 130 Q 380 180 420 200 Q 395 175 395 130 Q 395 85 420 60 Z" />
      </g>
      <g class="stars__layer" aria-hidden="true"></g>
    </svg>
    <p class="toy__hint">把鼠标在夜空里划一划</p>
  </div>
</section>
```

- [ ] **Step 2: 在 `styles/toys.css` 追加 stars**

```css
/* === stars === */
.stars__layer line {
  stroke: var(--star, var(--accent));
  stroke-width: 2;
  stroke-linecap: round;
  opacity: 0;
  animation: star-twinkle 1.6s ease-out forwards;
}

@keyframes star-twinkle {
  0%   { opacity: 0; transform: scale(0.4); }
  20%  { opacity: 1; transform: scale(1.2); }
  60%  { opacity: 0.7; transform: scale(1); }
  100% { opacity: 0; transform: scale(0.6); }
}
```

- [ ] **Step 3: 写 `scripts/toys/stars.js`**

```js
const SVG_NS = 'http://www.w3.org/2000/svg';
const MIN_DIST = 28;

export function initStars(root) {
  const svg = root.querySelector('.stars');
  const layer = root.querySelector('.stars__layer');
  if (!svg || !layer) return;

  let lastX = null;
  let lastY = null;

  const toSvgPoint = (clientX, clientY) => {
    const pt = svg.createSVGPoint();
    pt.x = clientX;
    pt.y = clientY;
    return pt.matrixTransform(svg.getScreenCTM().inverse());
  };

  const sprinkle = (x, y) => {
    const g = document.createElementNS(SVG_NS, 'g');
    g.setAttribute('transform', `translate(${x} ${y})`);
    const v = document.createElementNS(SVG_NS, 'line');
    v.setAttribute('x1', 0); v.setAttribute('y1', -6);
    v.setAttribute('x2', 0); v.setAttribute('y2', 6);
    const h = document.createElementNS(SVG_NS, 'line');
    h.setAttribute('x1', -6); h.setAttribute('y1', 0);
    h.setAttribute('x2', 6);  h.setAttribute('y2', 0);
    g.appendChild(v);
    g.appendChild(h);
    layer.appendChild(g);
    setTimeout(() => g.remove(), 1700);
  };

  svg.addEventListener('pointermove', (e) => {
    const p = toSvgPoint(e.clientX, e.clientY);
    if (lastX === null || Math.hypot(p.x - lastX, p.y - lastY) > MIN_DIST) {
      sprinkle(p.x, p.y);
      lastX = p.x; lastY = p.y;
    }
  });

  svg.addEventListener('pointerleave', () => {
    lastX = null; lastY = null;
  });
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注册**

追加 `initStars`。

- [ ] **Step 5: 验证**

先在拉灯绳那段切到夜色 → 滚到"划过夜空" → 鼠标在 SVG 区域内移动 → 沿轨迹按距离阈值生成十字星，闪一下后淡出。

- [ ] **Step 6: Commit**

```bash
git add scripts/toys/stars.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/stars): 鼠标轨迹生成闪烁星星"
```

---

### Task 12: Toy 7 · 拖毛线球

**Files:**
- Create: `scripts/toys/yarn.js`
- Modify: `index.html`（替换 #yarn 段）
- Modify: `styles/toys.css`
- Modify: `scripts/main.js`

- [ ] **Step 1: 替换 `#yarn` section**

```html
<section id="yarn" class="section" data-toy="yarn">
  <div class="toy">
    <h2>拖一下毛线球</h2>
    <svg class="toy__stage yarn" viewBox="0 0 600 320" xmlns="http://www.w3.org/2000/svg">
      <g filter="url(#rough)">
        <rect class="ink" x="20" y="20" width="560" height="280" fill="var(--paper)" />
        <path class="ink yarn__trail" fill="none" />
        <g class="yarn__ball" tabindex="0" role="button" aria-label="拖动毛线球">
          <circle class="ink" cx="0" cy="0" r="22" fill="var(--accent)" />
          <path class="ink" d="M-16 -4 Q 0 -16 16 -4 M-16 2 Q 0 -10 16 2 M-16 8 Q 0 -4 16 8" />
        </g>
      </g>
    </svg>
    <p class="toy__hint">按住小球拖一下，撞墙会弹</p>
  </div>
</section>
```

- [ ] **Step 2: 在 `styles/toys.css` 追加 yarn**

```css
/* === yarn === */
.yarn__ball { cursor: grab; }
.yarn.is-dragging .yarn__ball { cursor: grabbing; }
.yarn__trail { stroke: var(--accent); stroke-width: 1.8; opacity: 0.6; }
```

- [ ] **Step 3: 写 `scripts/toys/yarn.js`**

```js
const W = 600, H = 320, R = 22;
const FRICTION = 0.985;
const RESTITUTION = 0.7;
const TRAIL_MAX = 30;

export function initYarn(root) {
  const stage = root.querySelector('.yarn');
  const svg = stage;
  const ball = root.querySelector('.yarn__ball');
  const trail = root.querySelector('.yarn__trail');
  if (!stage || !ball || !trail) return;

  let x = 80, y = 160;
  let vx = 0, vy = 0;
  let dragging = false;
  let lastPointer = null;
  let trailPts = [];

  const toSvg = (clientX, clientY) => {
    const pt = svg.createSVGPoint();
    pt.x = clientX; pt.y = clientY;
    return pt.matrixTransform(svg.getScreenCTM().inverse());
  };

  const apply = () => {
    ball.setAttribute('transform', `translate(${x} ${y})`);
    if (trailPts.length > 1) {
      const d = trailPts.map((p, i) => `${i === 0 ? 'M' : 'L'} ${p.x} ${p.y}`).join(' ');
      trail.setAttribute('d', d);
    } else {
      trail.removeAttribute('d');
    }
  };

  const pushTrail = () => {
    trailPts.push({ x, y });
    if (trailPts.length > TRAIL_MAX) trailPts.shift();
  };

  ball.addEventListener('pointerdown', (e) => {
    dragging = true;
    stage.classList.add('is-dragging');
    ball.setPointerCapture(e.pointerId);
    lastPointer = toSvg(e.clientX, e.clientY);
    vx = vy = 0;
  });

  ball.addEventListener('pointermove', (e) => {
    if (!dragging) return;
    const p = toSvg(e.clientX, e.clientY);
    vx = p.x - lastPointer.x;
    vy = p.y - lastPointer.y;
    x = p.x; y = p.y;
    lastPointer = p;
    pushTrail();
    apply();
  });

  const release = () => {
    dragging = false;
    stage.classList.remove('is-dragging');
  };

  ball.addEventListener('pointerup', release);
  ball.addEventListener('pointercancel', release);

  function tick() {
    if (!dragging) {
      x += vx; y += vy;
      vx *= FRICTION; vy *= FRICTION;

      if (x < R)        { x = R;       vx = -vx * RESTITUTION; }
      if (x > W - R)    { x = W - R;   vx = -vx * RESTITUTION; }
      if (y < R)        { y = R;       vy = -vy * RESTITUTION; }
      if (y > H - R)    { y = H - R;   vy = -vy * RESTITUTION; }

      if (Math.hypot(vx, vy) > 0.4) pushTrail();
      else if (trailPts.length > 0) trailPts.shift();

      apply();
    }
    requestAnimationFrame(tick);
  }

  apply();
  tick();
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注册**

追加 `initYarn`。

- [ ] **Step 5: 验证**

刷新 → 滚到"拖毛线球" → 按住小球拖动 → 球跟着鼠标，松开后会带速度滑出去，撞到边框反弹，逐渐停下；轨迹尾迹随之消散。

- [ ] **Step 6: Commit**

```bash
git add scripts/toys/yarn.js styles/toys.css index.html scripts/main.js
git commit -m "feat(toy/yarn): 拖拽毛线球 + 简单物理 + 弹墙"
```

---

### Task 13: 跨段小猫脚印贯穿

**Files:**
- Create: `scripts/cat-journey.js`
- Modify: `index.html`（每两段间插一个 .transition）
- Modify: `styles/sections.css`（追加 .transition + paw）
- Modify: `scripts/main.js`

- [ ] **Step 1: 在每两段之间插入过渡条**

在 8 个交界处加：

```html
<div class="transition" aria-hidden="true">
  <svg viewBox="0 0 1200 80" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
    <path class="transition__path" d="M-20 60 Q 300 30 600 50 Q 900 70 1220 40" fill="none" stroke="transparent" />
    <g class="transition__cat">
      <circle class="ink" cx="0" cy="0" r="14" fill="var(--accent)" />
      <line class="ink" x1="-6" y1="-12" x2="-3" y2="-3" />
      <line class="ink" x1="6"  y1="-12" x2="3"  y2="-3" />
      <line class="ink" x1="14" y1="2"  x2="22" y2="-2" />
    </g>
    <g class="transition__paws"></g>
  </svg>
</div>
```

需要插在以下 8 个位置：cover/pet、pet/window、window/fish、fish/yarn、yarn/cloud、cloud/lamp、lamp/stars、stars/end。

- [ ] **Step 2: 在 `styles/sections.css` 追加**

```css
.transition {
  height: 80px;
  width: 100%;
  position: relative;
  overflow: hidden;
}
.transition svg { width: 100%; height: 100%; display: block; }

.transition__paws ellipse {
  opacity: 0;
  fill: var(--ink);
}

.transition.is-walked .transition__paws ellipse {
  animation: paw-fade 1.6s ease-out forwards;
}

.transition.is-walked .transition__paws ellipse:nth-child(2) { animation-delay: 0.4s; }
.transition.is-walked .transition__paws ellipse:nth-child(3) { animation-delay: 0.8s; }
.transition.is-walked .transition__paws ellipse:nth-child(4) { animation-delay: 1.2s; }

@keyframes paw-fade {
  0%   { opacity: 0; }
  20%  { opacity: 0.85; }
  100% { opacity: 0.85; }
}

.transition__cat {
  offset-rotate: 0deg;
  opacity: 0;
}

.transition.is-walked .transition__cat {
  opacity: 1;
  animation: cat-walk 2.4s ease-in-out forwards;
}

@keyframes cat-walk {
  from { offset-distance: 0%; }
  to   { offset-distance: 100%; }
}
```

- [ ] **Step 3: 写 `scripts/cat-journey.js`**

```js
const SVG_NS = 'http://www.w3.org/2000/svg';

export function setupJourneys() {
  document.querySelectorAll('.transition').forEach((box) => {
    const path = box.querySelector('.transition__path');
    const cat = box.querySelector('.transition__cat');
    const paws = box.querySelector('.transition__paws');
    if (!path || !cat || !paws) return;

    cat.style.offsetPath = `path('${path.getAttribute('d')}')`;
    cat.style.offsetDistance = '0%';

    const total = path.getTotalLength();
    const ratios = [0.1, 0.35, 0.6, 0.85];
    ratios.forEach((r) => {
      const p = path.getPointAtLength(total * r);
      const e = document.createElementNS(SVG_NS, 'ellipse');
      e.setAttribute('cx', p.x);
      e.setAttribute('cy', p.y + 8);
      e.setAttribute('rx', 4);
      e.setAttribute('ry', 6);
      paws.appendChild(e);
    });
  });

  if (!('IntersectionObserver' in window)) {
    document.querySelectorAll('.transition').forEach((b) => b.classList.add('is-walked'));
    return;
  }

  const io = new IntersectionObserver(
    (entries) => {
      for (const entry of entries) {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-walked');
          io.unobserve(entry.target);
        }
      }
    },
    { threshold: 0.5 },
  );
  document.querySelectorAll('.transition').forEach((b) => io.observe(b));
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注入**

```js
import { setupJourneys } from './cat-journey.js';

// ...
function boot() {
  observeSections();
  bootToys();
  setupJourneys();
}
```

- [ ] **Step 5: 验证**

刷新 → 滚到任意两段之间 → 一只小猫沿曲线从左走到右，沿途留下 4 个脚印。

> 注：`offset-path` / `offset-distance` 是现代浏览器特性。Chrome/Firefox/Edge/Safari 16+ 都支持。

- [ ] **Step 6: Commit**

```bash
git add scripts/cat-journey.js styles/sections.css index.html scripts/main.js
git commit -m "feat(journey): 跨段小猫沿路径行走 + 留脚印"
```

---

### Task 14: 滚动驱动加重头戏（封面 + 结尾）

**Files:**
- Create: `scripts/scroll-driven.js`
- Modify: `styles/sections.css`（封面 cat 缩放属性）
- Modify: `index.html`（end 段加结尾文字 + 回顶按钮）
- Modify: `scripts/main.js`

- [ ] **Step 1: 替换 #end section**

```html
<section id="end" class="section section--short">
  <div class="toy">
    <h2 class="end__title">the end</h2>
    <p class="toy__hint">也可以重头来一遍</p>
    <button class="end__back" type="button">回到顶部</button>
  </div>
</section>
```

- [ ] **Step 2: 在 `styles/sections.css` 追加**

```css
.cover__cat {
  transform-origin: center;
  --cover-progress: 0;
  transform: scale(calc(1 - var(--cover-progress) * 0.4)) translateY(calc(var(--cover-progress) * -40px));
  opacity: calc(1 - var(--cover-progress) * 0.6);
  transition: transform 60ms linear, opacity 60ms linear;
}

#stars {
  --stars-progress: 0;
}
#stars .toy__stage path {
  filter: drop-shadow(0 0 calc(var(--stars-progress) * 8px) var(--star, var(--accent)));
}

.end__title { font-size: clamp(40px, 6vw, 80px); }
.end__back {
  margin-top: 16px;
  font-family: 'Patrick Hand', system-ui, sans-serif;
  font-size: 18px;
  background: transparent;
  color: var(--ink);
  border: 1.6px solid var(--ink);
  padding: 8px 20px;
  border-radius: 28px;
  cursor: pointer;
  transition: background 200ms ease, color 200ms ease;
}
.end__back:hover { background: var(--ink); color: var(--paper); }
```

- [ ] **Step 3: 写 `scripts/scroll-driven.js`**

```js
export function setupScrollDriven() {
  const cover = document.getElementById('cover');
  const stars = document.getElementById('stars');
  const back = document.querySelector('.end__back');

  if (back) {
    back.addEventListener('click', () => {
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });
  }

  if (!cover && !stars) return;

  const tick = () => {
    if (cover) {
      const rect = cover.getBoundingClientRect();
      const total = cover.offsetHeight;
      const scrolled = Math.min(Math.max(-rect.top, 0), total);
      const p = scrolled / total;
      cover.style.setProperty('--cover-progress', p.toFixed(3));
    }
    if (stars) {
      const rect = stars.getBoundingClientRect();
      const total = rect.height + window.innerHeight;
      const scrolled = Math.min(Math.max(window.innerHeight - rect.top, 0), total);
      const p = scrolled / total;
      stars.style.setProperty('--stars-progress', p.toFixed(3));
    }
  };

  let ticking = false;
  window.addEventListener('scroll', () => {
    if (!ticking) {
      requestAnimationFrame(() => {
        tick();
        ticking = false;
      });
      ticking = true;
    }
  }, { passive: true });

  tick();
}
```

- [ ] **Step 4: 在 `scripts/main.js` 注入**

```js
import { setupScrollDriven } from './scroll-driven.js';

// ...
function boot() {
  observeSections();
  bootToys();
  setupJourneys();
  setupScrollDriven();
}
```

- [ ] **Step 5: 验证**

刷新 → 在封面段往下滚 → 小猫渐渐缩小、上飘、淡出（不是离开屏幕才动，而是滚多少动多少）。滚到结尾 → 最后一段星星辉光增强；点"回到顶部"平滑回顶。

- [ ] **Step 6: Commit**

```bash
git add scripts/scroll-driven.js styles/sections.css index.html scripts/main.js
git commit -m "feat(scroll): 封面滚动渐隐 + 结尾辉光增强 + 回顶按钮"
```

---

### Task 15: 移动端 + reduced-motion + 键盘可访问性

**Files:**
- Create: `scripts/reduced-motion.js`
- Modify: `styles/base.css`（reduced-motion 媒体查询）
- Modify: `scripts/main.js`

- [ ] **Step 1: 在 `styles/base.css` 末尾追加**

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.001ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.001ms !important;
  }
  html { scroll-behavior: auto; }
}

@media (max-width: 768px) {
  .toy__stage { width: 100%; }
  h1 { font-size: clamp(36px, 9vw, 64px); }
}

.toy:focus-visible,
[tabindex="0"]:focus-visible {
  outline: 2px dashed var(--ink);
  outline-offset: 6px;
}

.yarn,
.stars { touch-action: none; }
```

- [ ] **Step 2: 写 `scripts/reduced-motion.js`**

```js
export function applyReducedMotion() {
  const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
  const apply = () => {
    document.documentElement.classList.toggle('reduced-motion', mq.matches);
  };
  apply();
  mq.addEventListener?.('change', apply);
}
```

- [ ] **Step 3: 在 `scripts/main.js` 注入**

```js
import { applyReducedMotion } from './reduced-motion.js';

// ...
function boot() {
  applyReducedMotion();
  observeSections();
  bootToys();
  setupJourneys();
  setupScrollDriven();
}
```

- [ ] **Step 4: 验证**

桌面：DevTools → Rendering → "Emulate CSS prefers-reduced-motion: reduce" → 刷新 → 入场动画不再播放，但仍可点击玩具触发反馈。

移动：Chrome DevTools 切到手机视口 → 检查每段是否布局合理（每段最低 700px、SVG 不溢出）。Tab 键 应能在玩具间跳转，关键玩具（猫头、窗、灯绳、毛线球）能聚焦并 Enter 触发。

- [ ] **Step 5: Commit**

```bash
git add scripts/reduced-motion.js styles/base.css scripts/main.js
git commit -m "feat(a11y): reduced-motion 兼容 + 移动端尺寸 + 键盘聚焦样式"
```

---

### Task 16: 视觉打磨（调用 frontend-design）

**Files:**
- 由 frontend-design 评审决定（可能涉及任意 css）

- [ ] **Step 1: 调用 superpowers `frontend-design` 技能**

进入实现这一步时，调用 `Skill` 工具调用 `frontend-design`，把当前已完成的页面截图（用 Playwright 或浏览器截图）+ 设计稿内容传过去，让它给出视觉细节意见。

重点关注：
- 字号字距 / 行高
- section 之间垂直节奏（padding / margin）
- 主体橙黄填色饱和度是否过冲（要"暖"，不要"亮"）
- 夜色对比度是否符合 WCAG AA（用 axe DevTools 扫一遍）
- "rough" 滤镜 baseFrequency 在不同 SVG 尺寸下是否一致毛糙

- [ ] **Step 2: 按 frontend-design 反馈逐条改 css**

每条改动改完都本地预览确认。

- [ ] **Step 3: 用 Playwright 截图 9 段（白天 + 夜晚）做视觉回归**

Run（先确保已装 Playwright；若未装，可用 mcp playwright 截图，或手动截图）：

```js
// 用 mcp__plugin_playwright_playwright__browser_navigate 打开 http://localhost:5173
// 依次滚到每段，调用 browser_take_screenshot 保存到 docs/screenshots/
```

把截图存到 `docs/screenshots/`（不是必需，但有就方便回看）。

- [ ] **Step 4: Commit**

```bash
git add styles
git commit -m "polish(visual): 按 frontend-design 反馈打磨配色与节奏"
```

---

### Task 17: README + 部署可选

**Files:**
- Modify: `README.md`
- Create: `vercel.ts`（如果选 Vercel 部署）

- [ ] **Step 1: 完善 `README.md`**

```markdown
# 小猫的小世界

一只用棕墨线条画在牛皮纸上的小猫，带你滚动着逛它的小世界。
9 段绘本式 landing page；7 个互动小玩具；拉灯绳整页切夜色。

## 本地预览

```bash
python -m http.server 5173
# 然后打开 http://localhost:5173
```

## 文件结构

- `index.html` — 主页面、9 段 section、全局 SVG defs
- `styles/` — base / theme / sections / toys
- `scripts/` — main 入口 + observer + theme + cat-journey + scroll-driven + 7 个 toy
- `assets/svg/` — 可复用 SVG
- `docs/superpowers/specs/` — 设计稿
- `docs/superpowers/plans/` — 实现计划

## 怎么改文案

- 封面标题：`index.html` 中 `.cover__title`
- 每段小标题：搜 `<h2>`
- 尾页：搜 `the end`

## 部署到 Vercel（可选）

```bash
npx vercel deploy
```
```

- [ ] **Step 2（可选）: 如要部署 Vercel，写 `vercel.ts`**

```ts
import type { VercelConfig } from '@vercel/config/v1';

export const config: VercelConfig = {
  framework: null,
  buildCommand: null,
  outputDirectory: '.',
};
```

> 纯静态项目其实直接 `vercel deploy` 就行，可不写 vercel.ts。

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "docs: 完善 README 与部署说明"
```

---

## 自检（已做）

**1. 规范覆盖度**

- 视觉风格（spec §3）→ Task 2、3、6~12 中的 ink + filter
- 主角与叙事（§4）→ Task 3 + 13
- 9 段骨架（§5）→ Task 1
- 跨段贯穿小猫脚印（§5）→ Task 13
- 全局尺寸 / 移动端（§5）→ Task 2 + 15
- 文件结构（§6.2）→ Task 1~14
- 关键技术点（§6.3）→ 滤镜 = Task 3；stroke-dash = Task 5；脚印路径 = Task 13；拖毛线 = Task 12；划星空 = Task 11；日夜主题 = Task 2 + 10；scroll-linked = Task 14
- 性能 & 可访问性（§6.4）→ Task 15
- 7 步开发顺序（§7）→ 已对应到 Task 1~14
- 验收（§8）→ 由各任务 Step 验收 + Task 16 视觉回归覆盖

**2. 占位符扫描**：无 TBD/TODO；每段代码块都给了真实代码。

**3. 类型 / 命名一致性**：
- `data-toy` 属性键：`pet / window / fish / yarn / cloud / lamp / stars` —— 跨任务统一
- CSS class 前缀：`.pet__ / .window__ / .fish__ / .cloud__ / .lamp__ / .stars__ / .yarn__` —— 跨任务统一
- 主题切换：`html[data-theme="day|night"]` —— 跨 theme.css / theme.js / lamp.js / stars.css 统一
- toy 入口：`init<Name>(rootEl)` 一致

---

## 执行交接

Plan complete and saved to `docs/superpowers/plans/2026-05-25-sketch-cat-landing.md`. Two execution options:

1. **Subagent-Driven (recommended)** — 每个任务我派一个新 subagent 执行，做完我审一道，问题我让它返工，再进下一个；上下文洁净、迭代快。
2. **Inline Execution** — 在当前会话按顺序批量执行，期间设几个 checkpoint 让你审。

Which approach?
