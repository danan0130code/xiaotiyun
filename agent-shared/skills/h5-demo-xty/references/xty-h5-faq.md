# 常见问题修复记录

## TabBar 不显示或不切换

**原因**：`MainLayout.vue` 中 `v-model` 绑定的 `activeTab` 与路由不同步。

**修复**：
```js
// 在 MainLayout.vue 中添加 watch 同步
watch(() => route.path, (newPath) => {
  activeTab.value = newPath
})
```

## TabBar 高亮异常

**原因**：`van-tabbar-item` 的 `name` 与 Vue Router 的 `path` 不一致。

**修复**：确保两者完全一致，包括前导斜杠：

```vue
<van-tabbar-item icon="home-o" name="/home">首页</van-tabbar-item>
```

```js
{ path: '/home', component: () => import('@/layouts/MainLayout.vue') }
```

## Vant 样式不生效

**原因**：未在入口文件导入 `vant/lib/index.css`。

**修复**：确保 `main.js` 中有 `import 'vant/lib/index.css'`。

## 页面横向滚动

**原因**：某元素宽度超过屏幕。

**修复**：检查是否有固定宽度超过 100vw 的元素，使用 `overflow-x: hidden` 或调整布局。

## 底部 TabBar 遮挡内容

**原因**：内容区底部未留 padding。

**修复**：在 MainLayout 的 `.content` 设置 `padding-bottom: 50px`，或给页面组件设置 `padding-bottom: 60px`。

## Vite 热更新不生效

**原因**：文件改动未被 Vite 检测到。

**修复**：重启 dev server：`pkill -9 -f vite && npm run dev`

## 路由 404

**原因**：Vue Router 使用 `createWebHistory` 模式，直接访问子路由会 404。

**修复**：确保所有路由都有对应的 Route 配置，开发环境会自动处理。

## 筛选后列表 finished 状态未重置

**原因**：筛选条件变化后没有重置 `page`，或 `finished` 仍按原始列表长度判断。

**修复**：筛选变化后将 `page.value = 1`，并让 `finished` 基于 `filteredData.length` 计算。

```js
watch([keyword, status], () => {
  page.value = 1
})

const finished = computed(() =>
  page.value * pageSize >= filteredData.value.length
)
```

## 页面在手机上字体过小

**原因**：viewport meta 未正确设置。

**修复**：确保 `index.html` 中有正确的 viewport meta：
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
```

## Vue 组件未注册

**原因**：使用了 Vant 组件但未按需导入。

**修复**：在 `main.js` 中全局注册 Vant：`app.use(Vant)`，或在组件中单独导入。

## findRouteTitle / findTabLabel 查找误判

**原因**：递归查找路由标题或 Tab 名称时，找不到却返回了 path。path 是 truthy 值，会让外层逻辑误以为找到了标题。

**修复**：找不到必须返回 `null`，不要返回 path。

```js
function findRouteTitle(path, routes) {
  for (const route of routes) {
    if (route.path === path) return route.meta?.title || null
    if (route.children) {
      const found = findRouteTitle(path, route.children)
      if (found) return found
    }
  }
  return null
}
```
