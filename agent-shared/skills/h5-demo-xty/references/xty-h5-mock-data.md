# Mock 数据规范

## 通用原则

- 使用工厂函数生成模拟数据
- 列表数据默认生成 30-50 条；只有测试长列表加载时才生成 100 条
- 字段命名贴合业务场景
- 不使用 `test1`、`aaa` 等无意义占位数据
- ID 使用递增数字或带业务前缀的编号，如 `SPT20260001`、`RUN20260001`、`LEAVE20260001`
- 使用枚举对象表示状态，包含 `value`、`label`、`color` 或适配 Vant 标签的展示字段
- 时间、距离、分数、成绩、消耗热量等字段必须符合校体云体育场景常识

## K12学生H5 Mock 示例

```js
// src/mock/sportsRecords.js
import dayjs from 'dayjs'

const sportTypes = ['跳绳', '仰卧起坐', '50米跑', '坐位体前屈', '肺活量']

export const SPORT_GRADE = {
  EXCELLENT: { value: 'excellent', label: '优秀', color: 'success' },
  GOOD: { value: 'good', label: '良好', color: 'primary' },
  PASS: { value: 'pass', label: '及格', color: 'warning' },
}

const genRecordNo = (id) => `SPT${String(id).padStart(6, '0')}`

function generateSportRecord(id) {
  const grade = Object.values(SPORT_GRADE)[id % Object.values(SPORT_GRADE).length]
  return {
    id,
    recordNo: genRecordNo(id),
    date: dayjs().subtract(id, 'day').format('YYYY-MM-DD'),
    type: sportTypes[id % sportTypes.length],
    duration: Math.floor(Math.random() * 30 + 10), // 分钟
    calories: Math.floor(Math.random() * 200 + 50),
    score: Math.floor(Math.random() * 40 + 60),
    grade: grade.value,
  }
}

export function generateSportList(count = 50) {
  return Array.from({ length: count }, (_, i) => generateSportRecord(i + 1))
}

export const sportList = generateSportList()
```

## K12教师端 Mock 示例

```js
// src/mock/studentList.js
const classes = ['三年级1班', '三年级2班', '四年级1班', '四年级2班']

function generateStudent(id) {
  return {
    id,
    name: ['张三', '李四', '王五', '赵六', '钱七'][id % 5],
    class: classes[id % classes.length],
    totalScore: Math.floor(Math.random() * 40 + 60),
    grade: ['优秀', '良好', '及格'][Math.floor(Math.random() * 3)],
  }
}

export const studentList = Array.from({ length: 30 }, (_, i) => generateStudent(i + 1))
```

## 高校H5 Mock 示例

```js
// src/mock/runRecords.js
import dayjs from 'dayjs'

export const RUN_STATUS = {
  NORMAL: { value: 'normal', label: '正常', color: 'success' },
  ABNORMAL: { value: 'abnormal', label: '异常', color: 'danger' },
  APPEALING: { value: 'appealing', label: '申诉中', color: 'warning' },
  APPROVED: { value: 'approved', label: '已通过', color: 'primary' },
}

const genRunNo = (id) => `RUN${String(id).padStart(6, '0')}`

function generateRunRecord(id) {
  const status = Object.values(RUN_STATUS)[id % Object.values(RUN_STATUS).length]
  return {
    id,
    runNo: genRunNo(id),
    date: dayjs().subtract(id, 'day').format('YYYY-MM-DD'),
    distance: (Math.random() * 3 + 1).toFixed(2),
    duration: Math.floor(Math.random() * 1200 + 600),
    pace: (Math.random() * 3 + 4).toFixed(2),
    calories: Math.floor(Math.random() * 400 + 100),
    status: status.value,
  }
}

export function generateRunList(count = 50) {
  return Array.from({ length: count }, (_, i) => generateRunRecord(i + 1))
}

export const runList = generateRunList()
```

## 筛选与加载处理

H5 列表使用 `van-list` 加载更多，数据处理顺序固定为：`allData -> filteredData -> currentData`。

- 顶部轻筛选使用 `van-search`、`van-dropdown-menu` 或 `van-tabs`
- 复杂筛选使用 `van-popup` 或 `van-action-sheet`
- 不使用 PC 端的 Drawer 作为默认筛选方案
- 筛选条件变化后重置 `page = 1`
- `finished` 必须基于 `filteredData.length` 判断

```vue
<script setup>
import { ref, computed, watch } from 'vue'

const page = ref(1)
const pageSize = 20
const keyword = ref('')
const status = ref('')

const allData = sportList

const filteredData = computed(() => {
  return allData.filter(item => {
    const matchedKeyword = !keyword.value ||
      item.type.includes(keyword.value) ||
      item.recordNo.includes(keyword.value)
    const matchedStatus = !status.value || item.grade === status.value
    return matchedKeyword && matchedStatus
  })
})

const currentData = computed(() =>
  filteredData.value.slice(0, page.value * pageSize)
)

const finished = computed(() =>
  page.value * pageSize >= filteredData.value.length
)

const onLoad = () => {
  if (!finished.value) {
    page.value++
  }
}

watch([keyword, status], () => {
  page.value = 1
})
</script>
```
