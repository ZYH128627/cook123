# 食用手册 · 概要设计

## 1. 技术栈与运行模式
- **框架**：Nuxt 3（SPA 模式）+ Ionic Vue，统一输出 `<ion-app>` 容器，适配 Web/PWA/原生。
- **语言与工具**：TypeScript、Pinia、UnoCSS、VueUse、Vitest、Dexie、Capacitor。
- **配置**：`nuxt.config.ts` 统一引入模块、CSS、Netlify 预渲染路由、Ionic 主题、Google Tag Manager。

```28:134:nuxt.config.ts
modules: ['@vueuse/nuxt', '@unocss/nuxt', '@pinia/nuxt', '@nuxtjs/color-mode', '@nuxtjs/ionic']
ssr: false
ionic: { config: { mode: 'ios', backButtonText: '返回' } }
```

## 2. 路由与页面
- `pages/tabs.vue` 构建四大 Tab（做菜、菜谱、发现、我的），并接入 Capacitor 返回键逻辑（根路由最小化应用）。
- 首页 `tabs/home/index.vue`：展示“好的，今天我们来做菜！”入口，载入 `ChooseFood` 完成食材选择。
- `tabs/library/index.vue`：菜谱检索/收藏/历史记录，依赖 IndexedDB 数据。
- 其他页面：`recipes/*`（收藏、历史、新增）、`cookbooks/*`（菜谱集）、`apps/random`（工具页）、`help.vue`、`settings.vue`、`about/*`。

```1:65:app/pages/tabs.vue
<ion-tabs>
  <ion-router-outlet />
  <ion-tab-bar slot="bottom">
    <ion-tab-button tab="home" href="/home" />
    ...
  </ion-tab-bar>
</ion-tabs>
```

## 3. 核心组件与交互
- **ChooseFood**：列出蔬菜/肉类/主食/厨具，调用 `useRecipeStore` 切换选项，结合 `useIncompatibleFoods` 进行相克检测并通过 `ion-toast` 提示，同时触发 emoji 飞行动画与 GTM 埋点。
- **RecipePanel**：包含搜索模式切换、关键字过滤、菜谱结果/提示状态以及反馈链接。
- **辅助组件**：`BasketButton`（悬浮操作）、`ToggleMode`（严格/模糊/生存）、`SearchFoodInput`、`DishTag`（带工具图标的跳转卡片）。

```30:67:app/components/RecipePanel.vue
<Transition>
  <span v-if="showTooltip">你要先选食材或工具哦～</span>
  <div v-else-if="rStore.isSearching" class="magnifying-glass" />
  <div v-else-if="rStore.displayedRecipe.length">
    <DishTag v-for="item in rStore.displayedRecipe" :dish="item" />
  </div>
</Transition>
```

## 4. 状态管理与数据
- **Pinia Stores**：`useRecipeStore` 管理选中食材/厨具/模式/结果，`useAppStore` 存储 PWA 安装提示与用户设置。

```24:181:app/composables/store/recipe.ts
watch(() => [keyword.value, selectedStuff.value, curTool.value, curMode.value], async () => {
  displayedRecipe.value = [...(await searchRecipes())]
})
```

- **本地数据**：Dexie（`app/utils/db.ts`）构建 `cook-db`，`useIndexedDB` 根据 `lastDbUpdated` 判定是否重新导入 `data/recipe.json`。
- **食材/相克**：`data/food.ts`、`incompatible-foods.json` 提供静态数据，`scripts/convert.ts` 把 CSV 转换为 JSON。

```10:32:app/utils/db.ts
this.version(1).stores({ recipes: '++id, name, stuff, bv, difficulty, tags, methods, tools, link, description' })
```

## 5. 样式与主题
- 全局样式在 `styles/index.scss` 与 `css-vars.scss`，UnoCSS 通过快捷类和 safelist 对 `tag`、`btn` 等组件样式抽象。
- `@nuxtjs/color-mode` + 自定义 `DarkToggle` 支持明暗模式切换。

```20:40:uno.config.ts
shortcuts: [['tag', 'text-sm cursor-pointer inline-flex ...']]
presets: [presetWind3(), presetAttributify(), presetIcons(), presetTypography()]
```

## 6. PWA 与原生支持
- `app/config/pwa.ts` 定义 manifest、Workbox 缓存与自动更新策略；`InstallPwa` 组件读取 `deferredPrompt` 呈现“安装到桌面”按钮。
- `android/`、`ios/` 目录为 Capacitor 包装工程，可直接构建原生 App。

```7:79:app/config/pwa.ts
registerType: 'autoUpdate'
workbox: { runtimeCaching: [{ urlPattern: /^https:\/\/fonts.googleapis.com/, handler: 'CacheFirst' }, ...] }
```

## 7. 测试与质量保障
- `test/recipe.test.ts` 使用 Vitest 验证食材/工具切换与各搜索模式的过滤逻辑。
- ESLint、Nuxt Test Utils、Git 信息注入、Netlify/EdgeOne 配置等确保构建与部署质量。

```13:84:test/recipe.test.ts
rStore.toggleStuff('土豆'); expect(rStore.selectedStuff.includes('土豆')).toBe(true)
rStore.setMode('strict'); rStore.displayedRecipe.forEach(item => expect(item.tools?.includes('电饭煲')).toBe(true))
```

---
该文档可直接用于上传，涵盖运行环境、功能模块、组件交互、数据流、样式主题、PWA/原生支持与测试保障，便于审阅者快速了解网站设计。

