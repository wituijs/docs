<p align="center">
  <img alt="logo" src="https://www.wit-ui.com/logo.png" width="160">
</p>

<h1 align="center">Wit-ui</h1>

<p align="center">
  <strong>Large-Scale System Micro-Frontend Architecture · Multi-Platform</strong><br>
  Precise Skill Control · AI Code Generation · Screenshot-to-Code · 8x Development Efficiency
</p>

<p align="center">
  <a href="https://www.wit-ui.com"><img src="https://img.shields.io/badge/Website-wit--ui.com-4e88f3?logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://www.wit-ui.com/introduction.html"><img src="https://img.shields.io/badge/Docs-introduction-4e88f3?logo=readme&logoColor=white" alt="Docs"></a>
  <a href="README.md"><img src="https://img.shields.io/badge/%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E5%88%87%E6%8D%A2-4e88f3?logo=translate&logoColor=white" alt="简体中文"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Vue-3.x-42b883?logo=vuedotjs&logoColor=white" alt="Vue3">
  <img src="https://img.shields.io/badge/Pinia-2.x-f7d336?logo=vue&logoColor=black" alt="Pinia">
  <img src="https://img.shields.io/badge/Vite-5.x-646cff?logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/TypeScript-5.x-3178c6?logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Element_Plus-2.x-409eff?logo=element&logoColor=white" alt="Element Plus">
</p>

> **100k+ enterprise internal system frontend architecture**, proven by dozens of well-known enterprise mid-to-back-end practices. The latest 2026 architecture improves development efficiency by **8–10 times**.
>
> Rome was not built in a day; mountains are formed by accumulated earth. Ten years of grinding the sword to achieve sharpness — knowledge from books is shallow, true understanding comes from practice.

> ⚠️ **Disclaimer**: This project is provided for **architectural reference and learning purposes only**. No source code, downloads, or commercial licenses are available. Thank you for your understanding.

---

## 🔊 Multi-Platform Support

| Platform | Tech Stack | Editor |
| --- | --- | --- |
| **Web Frontend** | Vue3 + Pinia + Vite + TS + Element Plus | VSCode |
| **Mobile Solution 1** | Uniapp + Vue3 + Pinia + Vite + TS | VSCode |
| **Mobile Solution 2** | Flutter + GetX | VSCode |
| **Mobile Solution 3** | ReactNative + Expo | VSCode |
| **Desktop** | Electron + Vue3 + Pinia + Vite + TS + Element Plus | VSCode |
| **Desktop (XP Supported)** | Nwjs + Vue2 + Vuex + Vite + JS + Element UI | VSCode |

> All solutions are deeply integrated with the AI programming assistant Skill specification library.
>
> 📖 Development documentation official website: <https://www.wit-ui.com>

## 🔊 Installation Instructions

```bash
# ========== Environment Preparation ==========
# Windows 10 install node: node-v20.19.1-x64.msi(https://nodejs.org/download/release/v20.19.1/node-v20.19.1-x64.msi)
# VSCode Chinese language plugin: Chinese (Simplified) (must install)
# VSCode quick syntax sugar template generation: element-plus-helper (enter wit- command in vue page to quickly generate syntax sugar template / enter el- to quickly generate code) (must install)
# VSCode code linting: Eslint (must install)
# CSS compilation format validation: stylelint (must install)
# Vue3 TS formatting: Vue - Official (must install)
# Import auto-completion: Auto Import (must install)
# Auto-complete HTML tags: Auto Close Tag (recommended)
# Auto-rename HTML tags: Auto Rename Tag (recommended)
# View imported dependency module sizes: Import Cost (optional)
# View git commit history: Git History (optional)

# ========== Clone Project ==========
git clone https://github.com/wituijs/wit-admin.git

# ========== Package Managers & Registry ==========
npm install -g pnpm                                  # Install pnpm
npm install -g cnpm --registry=https://registry.npmmirror.com  # Install Taobao mirror
npm install -g yarn                                  # Install yarn

npm config get registry                              # View current npm registry
npm set registry https://registry.npmmirror.com/     # Set npm registry
pnpm config get registry                             # View current pnpm registry
pnpm set config registry https://registry.npmmirror.com/  # Set pnpm registry
yarn config get registry                             # View current yarn registry
yarn config set registry https://registry.npmmirror.com/  # Set yarn registry

# ========== Install & Run ==========
pnpm i                                               # Install dependencies (pnpm, yarn, cnpm, npm all work, pnpm or cnpm recommended)
npm run dev                                          # Local development
npm run build                                        # Production build

# ========== Cache Management ==========
npm config get cache                                 # npm view cache path
npm cache clean --force                              # npm clear cache
pnpm store path                                      # pnpm view cache path
pnpm store prune                                     # pnpm clear cache
yarn cache dir                                       # yarn view cache path
yarn cache clean                                     # yarn clear cache
```

## 🔊 Startup Process

Understanding the entire framework workflow will greatly help our future development. The following is the framework workflow for accessing a webpage, logic code `src/wit/plugins/permissions.js`.

![Route guard permission flow](https://www.wit-ui.com/flowchart.svg)

- After the website starts, it loads global configuration
- When a user visits a page (e.g., `/index`), it verifies if there is a token, if not, redirects to `/login` page
- After holding the token, it gets user information through `/userInfo` interface (including: username, avatar, guard)
- According to global configuration, choose frontend export routes or backend export routes, filter based on user roles and ability, put into vue router
- Open `/index` page

## 🔊 Browser Support

Modern browsers and Internet Explorer 11+.

| [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/edge/edge_48x48.png" alt="IE / Edge" width="24px" height="24px" />](http://godban.github.io/browser-support-badge/)</br>IE / Edge | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" alt="Firefox" width="24px" height="24px" />](http://godban.github.io/browser-support-badge/)</br>Firefox | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" alt="Chrome" width="24px" height="24px" />](http://godban.github.io/browser-support-badge/)</br>Chrome | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/safari/safari_48x48.png" alt="Safari" width="24px" height="24px" />](http://godban.github.io/browser-support-badge/)</br>Safari |
| --------- | --------- | --------- | --------- |
| IE11, Edge | last 2 versions | last 2 versions | last 2 versions |

## 🔊 License

[MIT](https://github.com/wituijs/wit-admin/blob/main/LICENSE)

Copyright (c) 2019-present Wit-ui
