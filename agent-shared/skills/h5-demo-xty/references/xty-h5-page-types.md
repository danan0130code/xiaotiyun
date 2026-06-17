# 页面类型规范

## 占位页面

新建平台时，先用占位页面快速占住路由，确保基本可用。

```vue
<template>
  <div class="placeholder-page">
    <van-empty description="页面开发中" />
  </div>
</template>

<style scoped>
.placeholder-page {
  padding-top: 100px;
}
</style>
```

## Tab 首页（K12学生端）

包含功能入口、卡片、列表等。

```vue
<template>
  <div class="home-page">
    <!-- 顶部 Logo -->
    <div class="top-bar">
      <span class="logo-text">小猴运动</span>
    </div>

    <!-- 用户信息卡片 -->
    <div class="user-card">
      <div class="avatar"></div>
      <div class="user-info">
        <div class="name">{{ userInfo.name }}</div>
        <div class="school">{{ userInfo.school }}</div>
      </div>
    </div>

    <!-- 功能卡片列表... -->
  </div>
</template>

<script setup>
import { ref } from 'vue'

const userInfo = ref({
  name: '测试学生',
  school: '杭州市滨河区第二中学',
})
</script>
```

## Tab 首页（K12教师端）

包含功能入口网格、管理卡片等。

```vue
<template>
  <div class="home-page">
    <!-- 教师头部 -->
    <div class="header-bg">
      <div class="teacher-info">
        <div class="avatar"></div>
        <div class="info">
          <div class="teacher-name">{{ userInfo.name }}</div>
          <div class="teacher-school">{{ userInfo.school }}</div>
        </div>
      </div>
      <div class="mascot">
        <!-- 小猴子 IP -->
      </div>
    </div>

    <!-- 功能菜单网格 -->
    <div class="menu-grid">
      <van-grid :column-num="4" clickable>
        <van-grid-item icon="records-o" text="体测录入" />
        <van-grid-item icon="friends-o" text="体测名单" />
        <van-grid-item icon="orders-o" text="运动作业" />
        <van-grid-item icon="notes-o" text="请假管理" />
        <!-- 更多... -->
      </van-grid>
    </div>
  </div>
</template>
```

## 列表页

移动端列表页从上到下包含：搜索区、轻筛选区、卡片列表、加载状态和空状态。使用 Vant List 实现加载更多：

```vue
<template>
  <div class="list-page">
    <van-search v-model="keyword" placeholder="搜索运动记录" />
    <van-dropdown-menu>
      <van-dropdown-item v-model="grade" :options="gradeOptions" />
    </van-dropdown-menu>

    <van-list
      v-model:loading="loading"
      :finished="finished"
      finished-text="没有更多了"
      @load="onLoad"
    >
      <van-empty v-if="!currentData.length" description="暂无数据" />
      <div
        class="list-item"
        v-for="item in currentData"
        :key="item.id"
        @click="goDetail(item.id)"
      >
        <div class="item-title">{{ item.date }}</div>
        <div class="item-desc">{{ item.type }} · {{ item.duration }}分钟</div>
      </div>
    </van-list>
  </div>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { useRouter } from 'vue-router'
import { sportList } from '@/mock/sportsRecords'

const router = useRouter()
const page = ref(1)
const pageSize = 20
const keyword = ref('')
const grade = ref('')
const gradeOptions = [
  { text: '全部等级', value: '' },
  { text: '优秀', value: 'excellent' },
  { text: '良好', value: 'good' },
  { text: '及格', value: 'pass' },
]

const filteredData = computed(() => {
  return sportList.filter(item => {
    const matchedKeyword = !keyword.value || item.type.includes(keyword.value)
    const matchedGrade = !grade.value || item.grade === grade.value
    return matchedKeyword && matchedGrade
  })
})

const currentData = computed(() =>
  filteredData.value.slice(0, page.value * pageSize)
)

const finished = computed(() =>
  page.value * pageSize >= filteredData.value.length
)

const loading = ref(false)

const onLoad = () => {
  if (!finished.value) {
    page.value++
  }
  loading.value = false
}

const goDetail = (id) => {
  router.push(`/detail/${id}`)
}

watch([keyword, grade], () => {
  page.value = 1
})
</script>
```

复杂筛选使用 `van-popup` 或 `van-action-sheet`，不要使用 PC 后台的 Drawer。筛选条件变化后必须重置页码，`finished` 必须基于筛选后的数据长度判断。

## 详情页

详情页用于运动记录、体测结果、任务详情等子页面：

- 顶部使用 `van-nav-bar`，开启 `fixed` + `placeholder`
- 首屏展示核心指标卡，如距离、时长、分数、完成状态
- 详情内容按分组展示，可使用 `van-cell-group`
- 高频操作使用底部固定操作栏，避免放在页面中部

## 表单页

表单页用于申诉、请假、体测录入、任务发布等场景：

- 使用 `van-form` 组织字段，按业务分组
- 必填、格式、数值范围要给出明确校验反馈
- 提交按钮固定在底部或表单底部安全区域内
- 提交成功后使用 `showToast` 或 `showDialog` 给出反馈

## 看板页

看板页用于首页统计、教师管理概览、高校校园跑概览：

- 使用轻量统计卡展示关键指标
- 趋势区域优先展示简洁折线/柱状占位或数据卡片
- 榜单、待办、异常提醒使用卡片列表，不使用 PC 表格

## 个人中心页

```vue
<template>
  <div class="profile-page">
    <!-- 用户信息头部 -->
    <div class="header-bg">
      <div class="user-card">
        <div class="avatar"></div>
        <div class="user-name">{{ userInfo.name }}</div>
        <div class="user-school">{{ userInfo.school }}</div>
      </div>
    </div>

    <!-- 菜单列表 -->
    <div class="menu-section">
      <div
        class="menu-item"
        v-for="item in menuItems"
        :key="item.label"
        @click="onMenuClick(item)"
      >
        <span>{{ item.label }}</span>
        <van-icon name="arrow" />
      </div>
    </div>
  </div>
</template>
```

## 明确不借鉴的 PC 后台模式

- 不迁移 AntD `Table`、`Pagination`、`Descriptions`、`Tabs`
- 不迁移 PC 左侧菜单、多标签页、右键菜单
- 不迁移 PC 的 Drawer 作为默认筛选方案
- 不强制所有 H5 列表生成 100 条数据
