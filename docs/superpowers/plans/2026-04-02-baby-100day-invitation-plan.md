# 宝宝百日宴邀请函 - 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 创建 Vue 3 + Vite 的宝宝百日宴邀请函 H5 单页应用，支持 URL 参数显示宾客姓名

**Architecture:** 使用 Vue 3 Composition API + Vite，单页全屏滚动布局，CSS 动画实现页面切换效果，配置文件管理邀请函内容

**Tech Stack:** Vue 3, Vite, Vue Router (hash 模式)

---

## 文件结构

```
100days-invitation/
├── index.html
├── package.json
├── vite.config.js
├── src/
│   ├── main.js
│   ├── App.vue
│   ├── config.js
│   ├── style.css
│   └── pages/
│       ├── CoverPage.vue
│       ├── WelcomePage.vue
│       ├── InfoPage.vue
│       ├── MapPage.vue
│       └── EndPage.vue
```

---

## Task 1: 项目初始化

**Files:**
- Create: `package.json`
- Create: `vite.config.js`
- Create: `index.html`

- [ ] **Step 1: 创建 package.json**

```json
{
  "name": "100days-invitation",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "vue": "^3.4.0"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.0.0",
    "vite": "^5.0.0"
  }
}
```

- [ ] **Step 2: 创建 vite.config.js**

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  base: './'
})
```

- [ ] **Step 3: 创建 index.html**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>宝宝百日宴邀请函</title>
</head>
<body>
  <div id="app"></div>
  <script type="module" src="/src/main.js"></script>
</body>
</html>
```

- [ ] **Step 4: 安装依赖**

Run: `npm install`
Expected: 安装 vue, vite, @vitejs/plugin-vue

---

## Task 2: 主入口文件

**Files:**
- Create: `src/main.js`
- Create: `src/App.vue`

- [ ] **Step 1: 创建 src/main.js**

```javascript
import { createApp } from 'vue'
import App from './App.vue'
import './style.css'

createApp(App).mount('#app')
```

- [ ] **Step 2: 创建 src/App.vue**

```vue
<template>
  <div class="app">
    <CoverPage :guest-name="guestName" />
    <WelcomePage />
    <InfoPage />
    <MapPage />
    <EndPage />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import CoverPage from './pages/CoverPage.vue'
import WelcomePage from './pages/WelcomePage.vue'
import InfoPage from './pages/InfoPage.vue'
import MapPage from './pages/MapPage.vue'
import EndPage from './pages/EndPage.vue'
import config from './config'

const guestName = ref('尊敬的宾客')

onMounted(() => {
  const params = new URLSearchParams(window.location.search)
  const guest = params.get('guest')
  if (guest) {
    guestName.value = decodeURIComponent(guest)
  }
})
</script>

<style scoped>
.app {
  width: 100%;
  height: 100vh;
  overflow-y: auto;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
}
</style>
```

---

## Task 3: 配置文件

**Files:**
- Create: `src/config.js`

- [ ] **Step 1: 创建 src/config.js**

```javascript
export default {
  babyName: '毛毛',
  partyDate: '2024年6月1日',
  partyTime: '中午11:00',
  partyAddress: '上海市浦东新区某某酒店',
  mapLink: 'https://uri.amap.com/search?keyword=上海市浦东新区某某酒店',
  contact: '138xxxxx',
}
```

---

## Task 4: 全局样式

**Files:**
- Create: `src/style.css`

- [ ] **Step 1: 创建 src/style.css**

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --color-primary: #A8D8EA;
  --color-secondary: #D4E8F2;
  --color-accent: #7EC8E3;
  --color-text: #4A5568;
  --color-bg: linear-gradient(135deg, #E8F4F8 0%, #D4E8F2 50%, #C5E0ED 100%);
}

html, body {
  width: 100%;
  height: 100%;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
  background: var(--color-bg);
  color: var(--color-text);
  overflow: hidden;
}

#app {
  width: 100%;
  height: 100%;
}

.page {
  width: 100%;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  scroll-snap-align: start;
  position: relative;
  padding: 20px;
}

.page-title {
  font-size: 2rem;
  color: var(--color-accent);
  margin-bottom: 1rem;
  text-align: center;
}

.page-content {
  font-size: 1.1rem;
  line-height: 1.8;
  text-align: center;
  max-width: 600px;
}
```

---

## Task 5: 封面页

**Files:**
- Create: `src/pages/CoverPage.vue`

- [ ] **Step 1: 创建 src/pages/CoverPage.vue**

```vue
<template>
  <div class="page cover-page">
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>
    <div class="decorative-circle circle-3"></div>

    <div class="cover-content">
      <p class="guest-name">{{ guestName }}</p>
      <p class="invite-text">诚邀您参加</p>
      <h1 class="title">{{ config.babyName }}百日宴</h1>
      <p class="subtitle">Baby's 100th Day Celebration</p>
    </div>

    <div class="scroll-hint">
      <span>向下滑动</span>
      <div class="arrow"></div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'

defineProps({
  guestName: {
    type: String,
    default: '尊敬的宾客'
  }
})
</script>

<style scoped>
.cover-page {
  background: linear-gradient(135deg, #E8F4F8 0%, #D4E8F2 50%, #C5E0ED 100%);
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(168, 216, 234, 0.3);
}

.circle-1 {
  width: 200px;
  height: 200px;
  top: -50px;
  right: -50px;
  animation: float 6s ease-in-out infinite;
}

.circle-2 {
  width: 150px;
  height: 150px;
  bottom: 100px;
  left: -30px;
  animation: float 5s ease-in-out infinite reverse;
}

.circle-3 {
  width: 80px;
  height: 80px;
  bottom: 200px;
  right: 50px;
  animation: float 4s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}

.cover-content {
  text-align: center;
  z-index: 1;
}

.guest-name {
  font-size: 1.2rem;
  color: #666;
  margin-bottom: 1rem;
}

.invite-text {
  font-size: 1rem;
  color: #888;
  margin-bottom: 0.5rem;
}

.title {
  font-size: 2.5rem;
  color: var(--color-accent);
  margin-bottom: 0.5rem;
}

.subtitle {
  font-size: 0.9rem;
  color: #999;
  letter-spacing: 2px;
}

.scroll-hint {
  position: absolute;
  bottom: 40px;
  display: flex;
  flex-direction: column;
  align-items: center;
  color: #999;
  font-size: 0.8rem;
}

.arrow {
  width: 20px;
  height: 20px;
  border-right: 2px solid #999;
  border-bottom: 2px solid #999;
  transform: rotate(45deg);
  margin-top: 8px;
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 100% { transform: rotate(45deg) translateY(0); }
  50% { transform: rotate(45deg) translateY(5px); }
}
</style>
```

---

## Task 6: 欢迎页

**Files:**
- Create: `src/pages/WelcomePage.vue`

- [ ] **Step 1: 创建 src/pages/WelcomePage.vue**

```vue
<template>
  <div class="page welcome-page">
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>

    <div class="welcome-content">
      <div class="photo-frame">
        <div class="photo-placeholder">
          <span>宝宝照片</span>
        </div>
      </div>

      <h2 class="welcome-title">欢迎来到这个世界</h2>
      <p class="welcome-text">
        感谢您见证 {{ config.babyName }} 的成长<br>
        100天的旅程，因有您而更加温暖
      </p>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.welcome-page {
  background: linear-gradient(180deg, #F0F7FA 0%, #E8F4F8 100%);
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(168, 216, 234, 0.2);
}

.circle-1 {
  width: 180px;
  height: 180px;
  top: 50px;
  left: -60px;
}

.circle-2 {
  width: 120px;
  height: 120px;
  bottom: 80px;
  right: -40px;
}

.welcome-content {
  text-align: center;
  z-index: 1;
}

.photo-frame {
  margin-bottom: 2rem;
}

.photo-placeholder {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-accent) 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto;
  box-shadow: 0 10px 30px rgba(126, 200, 227, 0.3);
}

.photo-placeholder span {
  color: white;
  font-size: 0.9rem;
  opacity: 0.8;
}

.welcome-title {
  font-size: 1.8rem;
  color: var(--color-accent);
  margin-bottom: 1rem;
}

.welcome-text {
  font-size: 1rem;
  line-height: 1.8;
  color: #666;
}
</style>
```

---

## Task 7: 时间地点页

**Files:**
- Create: `src/pages/InfoPage.vue`

- [ ] **Step 1: 创建 src/pages/InfoPage.vue**

```vue
<template>
  <div class="page info-page">
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>

    <h2 class="page-title">宴会信息</h2>

    <div class="info-cards">
      <div class="info-card">
        <div class="info-icon">📅</div>
        <div class="info-label">日期</div>
        <div class="info-value">{{ config.partyDate }}</div>
      </div>

      <div class="info-card">
        <div class="info-icon">⏰</div>
        <div class="info-label">时间</div>
        <div class="info-value">{{ config.partyTime }}</div>
      </div>

      <div class="info-card">
        <div class="info-icon">📍</div>
        <div class="info-label">地点</div>
        <div class="info-value">{{ config.partyAddress }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.info-page {
  background: linear-gradient(180deg, #E8F4F8 0%, #D4E8F2 100%);
}

.info-cards {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-top: 2rem;
  width: 100%;
  max-width: 320px;
}

.info-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  text-align: center;
  box-shadow: 0 4px 20px rgba(126, 200, 227, 0.15);
}

.info-icon {
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.info-label {
  font-size: 0.85rem;
  color: #999;
  margin-bottom: 0.3rem;
}

.info-value {
  font-size: 1.1rem;
  color: var(--color-text);
  font-weight: 500;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(168, 216, 234, 0.15);
}

.circle-1 {
  width: 250px;
  height: 250px;
  top: -80px;
  right: -80px;
}

.circle-2 {
  width: 150px;
  height: 150px;
  bottom: -50px;
  left: -50px;
}
</style>
```

---

## Task 8: 地图页

**Files:**
- Create: `src/pages/MapPage.vue`

- [ ] **Step 1: 创建 src/pages/MapPage.vue**

```vue
<template>
  <div class="page map-page">
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>

    <h2 class="page-title">导航指引</h2>

    <div class="map-content">
      <div class="map-card" @click="openMap">
        <div class="map-icon">🗺️</div>
        <div class="map-text">
          <p class="map-label">点击查看地图</p>
          <p class="map-address">{{ config.partyAddress }}</p>
        </div>
        <div class="map-arrow">→</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'

const openMap = () => {
  window.open(config.mapLink, '_blank')
}
</script>

<style scoped>
.map-page {
  background: linear-gradient(180deg, #D4E8F2 0%, #C5E0ED 100%);
}

.map-content {
  margin-top: 2rem;
  width: 100%;
  max-width: 360px;
}

.map-card {
  background: white;
  border-radius: 16px;
  padding: 1.5rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  box-shadow: 0 4px 20px rgba(126, 200, 227, 0.15);
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}

.map-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(126, 200, 227, 0.25);
}

.map-icon {
  font-size: 2.5rem;
}

.map-text {
  flex: 1;
}

.map-label {
  font-size: 0.9rem;
  color: var(--color-accent);
  font-weight: 500;
  margin-bottom: 0.3rem;
}

.map-address {
  font-size: 0.85rem;
  color: #666;
  line-height: 1.4;
}

.map-arrow {
  font-size: 1.5rem;
  color: var(--color-accent);
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(168, 216, 234, 0.2);
}

.circle-1 {
  width: 200px;
  height: 200px;
  top: -60px;
  left: -60px;
}

.circle-2 {
  width: 180px;
  height: 180px;
  bottom: -60px;
  right: -60px;
}
</style>
```

---

## Task 9: 结尾页

**Files:**
- Create: `src/pages/EndPage.vue`

- [ ] **Step 1: 创建 src/pages/EndPage.vue**

```vue
<template>
  <div class="page end-page">
    <div class="decorative-circle circle-1"></div>
    <div class="decorative-circle circle-2"></div>

    <div class="end-content">
      <div class="thank-you">感恩有你</div>
      <p class="end-text">
        期待与您相见<br>
        共同庆祝这特别的日子
      </p>

      <div class="contact-section">
        <p class="contact-label">联系我们</p>
        <p class="contact-value">{{ config.contact }}</p>
      </div>

      <div class="footer">
        <p>{{ config.babyName }}的百日宴</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import config from '../config'
</script>

<style scoped>
.end-page {
  background: linear-gradient(180deg, #C5E0ED 0%, #B8D8E8 100%);
}

.end-content {
  text-align: center;
}

.thank-you {
  font-size: 2.2rem;
  color: var(--color-accent);
  margin-bottom: 1.5rem;
  font-weight: 600;
}

.end-text {
  font-size: 1rem;
  line-height: 1.8;
  color: #666;
  margin-bottom: 2rem;
}

.contact-section {
  background: white;
  border-radius: 16px;
  padding: 1.5rem 2rem;
  margin-bottom: 2rem;
  box-shadow: 0 4px 20px rgba(126, 200, 227, 0.15);
}

.contact-label {
  font-size: 0.85rem;
  color: #999;
  margin-bottom: 0.3rem;
}

.contact-value {
  font-size: 1.1rem;
  color: var(--color-text);
}

.footer {
  color: #999;
  font-size: 0.85rem;
}

.decorative-circle {
  position: absolute;
  border-radius: 50%;
  background: rgba(168, 216, 234, 0.2);
}

.circle-1 {
  width: 220px;
  height: 220px;
  top: -70px;
  right: -70px;
}

.circle-2 {
  width: 160px;
  height: 160px;
  bottom: 100px;
  left: -50px;
}
</style>
```

---

## Task 10: 验证与测试

**Files:**
- Modify: `src/style.css` (添加 scroll-snap 样式支持)

- [ ] **Step 1: 更新 style.css 添加 scroll-snap 支持**

Run: Read `src/style.css`

- [ ] **Step 2: 添加页面滚动样式**

在 `.page` 样式后添加:

```css
.app {
  width: 100%;
  height: 100vh;
  overflow-y: auto;
  scroll-snap-type: y mandatory;
  scroll-behavior: smooth;
  -webkit-overflow-scrolling: touch;
}

.page {
  width: 100%;
  height: 100vh;
  flex-shrink: 0;
  scroll-snap-align: start;
  scroll-snap-stop: always;
}
```

- [ ] **Step 3: 测试项目运行**

Run: `npm run dev`
Expected: 项目启动，浏览器打开 http://localhost:5173

- [ ] **Step 4: 测试 URL 参数**

1. 访问 http://localhost:5173/?guest=张三
2. 验证首页显示 "张三"

- [ ] **Step 5: 构建生产版本**

Run: `npm run build`
Expected: 生成 dist 目录

---

## 自检清单

- [ ] Spec 覆盖：每个设计需求都有对应任务实现
- [ ] 无占位符：所有代码完整，无 TODO/TBD
- [ ] 类型一致性：组件 props、导入导出均匹配

---

## 部署说明

构建完成后，`dist` 目录可部署到任意静态服务器。

**URL 参数使用方式：**
```
https://yourdomain.com/?guest=宾客姓名
```

**配置文件更新：**
修改 `src/config.js` 中的内容，重新构建即可。
