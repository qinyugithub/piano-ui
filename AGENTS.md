# piano-ui

这是一个使用 Vue 3、Vite 与 Tailwind CSS 构建的钢琴练习界面项目。

## 开发服务器

Vite 开发服务器已在 `$PORT`（默认 8443）上运行，无需手动启动。

- 预览地址：用户可通过预览面板访问正在运行的应用
- 热更新：源文件改动会立即反映到页面中

## 项目结构

以下是项目的标准结构。优先从与任务相关的文件开始；仅在确有需要、记录路径不存在或仓库结构与本文不一致时继续追踪其他导入和文件。

- `src/main.ts`：Vue 入口；引入 `src/index.css`，并将 `src/App.vue` 挂载到 `#root`
- `src/App.vue`：主 Vue 单文件组件，也是界面开发的常用起点
- `src/AppIcon.vue`：可复用的界面图标组件
- `src/HandIcon.vue`：可复用的手势图标组件
- `src/index.css`：全局 CSS 入口与 Tailwind CSS v4 引入文件
- `src/fonts.css`：本地字体声明，引用 `src/assets/fonts` 中的 WOFF2 文件
- `src/assets/fonts`：项目自带字体及其开源许可证，不依赖运行时字体网络请求
- `index.html`：包含 `#root` 并加载 `src/main.ts` 的 Vite HTML 外壳
- `package.json`：项目依赖及 Vite 构建、开发、预览和格式化脚本
- `vite.config.ts`：Vue、Tailwind CSS v4 与 `@` 到 `src` 别名的 Vite 配置
- `.mise.toml`：Node.js 与 pnpm 工具链版本

## 依赖

- 运行时：Vue 3
- 样式：Tailwind CSS v4 与 `@tailwindcss/vite` 插件
- 构建工具：Vite 8、TypeScript 5.7 与 `@vitejs/plugin-vue`
- 格式化：oxfmt

## 样式

项目通过 `vite.config.ts` 中配置的 `@tailwindcss/vite` 插件使用 Tailwind CSS v4。`src/index.css` 通过 `@import 'tailwindcss';` 引入 Tailwind。请在 Vue 模板中直接使用 Tailwind 工具类，并将全局 CSS 或 Tailwind v4 主题定制放在 `src/index.css` 中。本项目无需 Tailwind 配置文件或 PostCSS 配置。

`src/main.ts` 会引入 `src/index.css`，因此全局字体配置应放在 `src/index.css` 中。本地字体声明统一放在 `src/fonts.css`，字体文件放在 `src/assets/fonts`。CSS 的 `@import` 语句应位于最前面，之后再添加默认字体设置。

## 代码质量

- 含撇号的字符串使用双引号（如 `"We're here to help"`），或转义单引号字符串中的撇号；未转义的撇号会破坏构建。
- 确保 Vue 模板标签闭合，模板表达式括号平衡。
- 优先使用带 `<script setup lang="ts">` 的 Vue 单文件组件。
