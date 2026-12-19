<template>
  <div class="min-h-screen bg-[radial-gradient(circle_at_top_right,rgba(60,130,191,0.12),transparent_28%),linear-gradient(180deg,#f8fbfe_0%,#f3f8fc_60%,#eef5fb_100%)] text-slate-800">
    <header class="sticky top-0 z-50 border-b border-[rgba(219,231,241,0.86)] bg-white/82 backdrop-blur-[14px]">
      <div class="mx-auto flex min-h-[66px] w-[min(1120px,calc(100%-28px))] items-center justify-between gap-3 max-sm:w-[min(100%-16px,1120px)]">
        <div class="flex items-center gap-2.5 font-extrabold">
          <RouterLink to="/" class="grid h-10 w-[70px] place-items-center rounded-[14px] bg-gradient-to-br from-[rgb(60,130,191)] to-[rgb(31,77,117)] text-white shadow-[0_10px_20px_rgba(60,130,191,0.22)] max-sm:h-9 max-sm:w-9">
            <span class="text-[11px] font-black tracking-[0.03em] max-sm:hidden">LUFTQI</span>
            <span class="hidden text-sm font-black max-sm:block">L</span>
          </RouterLink>
          <div>
            <strong class="block text-base leading-none max-sm:text-[15px]">管理後台</strong>
            <small class="text-[0.78rem] font-bold text-slate-500 max-sm:hidden">Admin Console</small>
          </div>
        </div>

        <RouterLink to="/" class="rounded-full bg-[rgba(60,130,191,0.1)] px-3 py-2 text-xs font-bold text-[rgb(31,77,117)]">
          返回首頁
        </RouterLink>
      </div>
    </header>

    <main class="py-4 max-sm:py-3">
      <div class="mx-auto w-[min(1120px,calc(100%-28px))] max-sm:w-[min(100%-16px,1120px)]">
        <section v-if="loadingUser" class="rounded-[20px] border border-[rgba(219,231,241,0.96)] bg-white/92 p-6 text-center shadow-[0_12px_24px_rgba(25,55,90,0.08)]">
          <div class="text-sm font-bold text-slate-500">權限檢查中...</div>
        </section>

        <section v-else-if="!canAccessAdmin" class="rounded-[20px] border border-red-200 bg-red-50 p-6 text-center shadow-[0_12px_24px_rgba(25,55,90,0.08)]">
          <div class="text-lg font-black text-red-600">沒有管理後台權限</div>
          <p class="mt-2 text-sm text-red-500">目前帳號角色：{{ currentUser.role || 'staff' }}</p>
        </section>

        <div v-else class="space-y-3">
          <section class="rounded-[20px] border border-[rgba(219,231,241,0.96)] bg-white/92 p-4 shadow-[0_12px_24px_rgba(25,55,90,0.08)]">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <div>
                <h1 class="m-0 text-[1.05rem] font-black text-slate-800">
                  {{ currentUser.employeeName || currentUser.name }}
                </h1>
                <p class="mt-1 text-sm font-bold text-slate-500">
                  {{ currentUser.dept || '尚未建檔' }} ・ {{ currentUser.role }}
                </p>
              </div>

              <div class="flex flex-wrap items-center gap-1 rounded-[18px] bg-slate-100 p-1 text-xs font-bold">
                <button
                  v-for="tab in tabs"
                  :key="tab.key"
                  type="button"
                  @click="activeTab = tab.key"
                  class="flex min-h-[38px] cursor-pointer items-center justify-center rounded-full px-4 py-2 leading-none whitespace-nowrap transition"
                  :class="activeTab === tab.key ? 'bg-[rgb(31,77,117)] text-white shadow-sm' : 'text-slate-500 hover:bg-white'"
                >
                  {{ tab.label }}
                </button>
              </div>
            </div>
          </section>

          <section v-if="message" class="rounded-xl border border-amber-200 bg-amber-50 px-3 py-2 text-sm font-bold text-amber-700">
            {{ message }}
          </section>

          <section v-if="activeTab === 'employees'" class="grid gap-3">
            <div class="rounded-[20px] border border-[rgba(219,231,241,0.96)] bg-white/92 p-4 shadow-[0_12px_24px_rgba(25,55,90,0.08)]">
              <div class="mb-3 grid gap-3 lg:grid-cols-[1fr_180px_auto] lg:items-end">
                <div>
                  <label class="mb-1 block text-[0.78rem] font-bold text-slate-500">搜尋員工</label>
                  <input v-model="keyword" type="text" placeholder="姓名、員工編號、部門、職稱" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-3 text-[0.92rem] outline-none focus:border-sky-300" />
                </div>

                <div>
                  <label class="mb-1 block text-[0.78rem] font-bold text-slate-500">狀態</label>
                  <select v-model="statusFilter" class="w-full rounded-xl border border-slate-200 bg-white px-3 py-3 text-[0.92rem] outline-none focus:border-sky-300">
                    <option value="all">全部</option>
                    <option value="在職">在職</option>
                    <option value="離職">離職</option>
                    <option value="停用">停用</option>
                    <option value="待建檔">待建檔</option>
                  </select>
                </div>

                <button
  type="button"
  @click="clearEmployeeSearch"
  class="flex min-h-[48px] items-center justify-center whitespace-nowrap rounded-xl bg-[rgb(60,130,191)] px-4 py-3 text-sm font-bold leading-none text-white shadow-[0_8px_16px_rgba(60,130,191,0.18)]"
>
  清除
</button>
              </div>

              <div class="mb-3 flex items-center justify-between gap-2.5">
                <h2 class="m-0 text-[1rem] font-bold">員工列表 <span class="text-xs text-slate-500">（{{ filteredEmployees.length }} / {{ employees.length }} 人）</span></h2>
                <button
  @click="fetchEmployees"
  :disabled="loadingEmployees"
  class="flex min-h-[48px] items-center justify-center whitespace-nowrap rounded-xl bg-[rgb(60,130,191)] px-4 py-3 text-sm font-bold leading-none text-white shadow-[0_8px_16px_rgba(60,130,191,0.18)] disabled:opacity-50"
>
  {{ loadingEmployees ? '更新中...' : '重新整理' }}
</button>
              </div>

              <div v-if="employeeWarnings.length" class="mb-3 rounded-xl border border-amber-200 bg-amber-50 px-3 py-2 text-xs text-amber-800">
                <div v-for="(warning, index) in employeeWarnings" :key="index">{{ warning }}</div>
              </div>

              <div v-if="!filteredEmployees.length && !loadingEmployees" class="rounded-xl border border-slate-200 bg-slate-50 px-3 py-4 text-sm text-slate-500">
                目前沒有符合條件的員工資料。
              </div>

              <div class="grid gap-2.5">
                <button
                  v-for="employee in filteredEmployees"
                  :key="employee._listKey"
                  @click="editEmployee(employee)"
                  class="w-full rounded-xl border border-slate-200 bg-[#fbfdff] px-3 py-3 text-left transition hover:border-slate-300 hover:bg-white"
                >
                  <div class="flex items-start justify-between gap-3">
                    <div class="min-w-0 flex-1">
                      <div class="flex flex-wrap items-center gap-2">
                        <strong class="text-[0.95rem] font-bold text-slate-800">{{ employee.employeeName || employee.lineName || '待補姓名' }}</strong>
                        <span class="rounded-full bg-slate-100 px-2 py-0.5 text-[11px] font-bold text-slate-600">{{ employee.employeeCode || '--' }}</span>
                      </div>
                      <div class="mt-1 text-[0.8rem] leading-[1.55] text-slate-500">
                        {{ formatDeptTitle(employee) || '未填部門職稱' }}
                      </div>
                      <div class="mt-1 text-[0.76rem] leading-[1.5] text-slate-400">
                        到職日：{{ employee.hireDate || '--' }} ・ 角色：{{ employee.role || 'staff' }} ・ 狀態：{{ employee.status || '--' }}
                      </div>
                    </div>
                  </div>
                </button>
              </div>
            </div>
          </section>

          <section v-if="activeTab === 'repair'" class="rounded-[20px] border border-[rgba(219,231,241,0.96)] bg-white/92 p-4 shadow-[0_12px_24px_rgba(25,55,90,0.08)]">
            <ReviewBlock
              title="補打卡審核"
              type="repair"
              :records="filteredRepairReviews"
              :filter="reviewFilter"
              :loading="loadingRepairReviews"
              @set-filter="reviewFilter = $event"
              @refresh="fetchRepairReviews"
              :on-review="handleReview"
              @reviewed="applyReviewedRecord"
            />
          </section>

          <section v-if="activeTab === 'leave'" class="rounded-[20px] border border-[rgba(219,231,241,0.96)] bg-white/92 p-4 shadow-[0_12px_24px_rgba(25,55,90,0.08)]">
            <ReviewBlock
  title="假單審核"
  type="leave"
  :records="filteredLeaveReviews"
  :filter="reviewFilter"
  :loading="loadingLeaveReviews"
  :on-review="handleReview"
  @reviewed="applyReviewedRecord"
  @set-filter="reviewFilter = $event"
  @refresh="fetchLeaveReviews"
/>
          </section>

          <section
  v-if="activeTab === 'report'"
  class="rounded-[20px] border border-[rgba(219,231,241,0.96)] bg-white/92 p-4 shadow-[0_12px_24px_rgba(25,55,90,0.08)]"
>
  <div class="mb-3">
    <h2 class="m-0 text-[1rem] font-bold">月報表下載</h2>
  </div>

  <div class="grid gap-3 sm:grid-cols-[220px_auto] sm:items-end">
    <div>
      <label class="mb-1 block text-[0.78rem] font-bold text-slate-500">
        報表月份
      </label>
      <input
        v-model="reportMonth"
        type="month"
        class="w-full rounded-xl border border-slate-200 bg-white px-3 py-3 text-[0.92rem] outline-none focus:border-sky-300"
      />
    </div>

    <button
      @click="downloadMonthlyPdf"
      class="min-h-[48px] rounded-xl bg-[rgb(60,130,191)] px-5 py-3 text-sm font-bold text-white shadow-[0_8px_16px_rgba(60,130,191,0.18)]"
    >
      產生月報表PDF (請使用電腦以便下載列印)
    </button>
  </div>
</section>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup>
import { computed, defineComponent, h, onMounted, ref } from 'vue'
import { RouterLink } from 'vue-router'
import { GAS_WEB_APP_URL, LIFF_ID, DEV_MODE } from '@/config'

const REQUEST_STATUS = {
  PENDING: '待審核',
  APPROVED: '已核准',
  REJECTED: '已退回',
  CANCELED: '已取消'
}

const REVIEW_FILTER = {
  PENDING: 'pending',
  REVIEWED: 'reviewed'
}

const reportMonth = ref(new Date().toISOString().slice(0, 7))
const activeTab = ref('employees')
const reviewFilter = ref(REVIEW_FILTER.PENDING)
const message = ref('')
const loadingUser = ref(false)

const currentUser = ref({
  userId: '',
  name: '',
  employeeName: '',
  employeeCode: '',
  dept: '',
  role: 'staff'
})

const keyword = ref('')
const statusFilter = ref('all')
const employees = ref([])
const employeeWarnings = ref([])
const loadingEmployees = ref(false)
const savingEmployee = ref(false)
const editingMode = ref('create')

const repairReviews = ref([])
const leaveReviews = ref([])
const loadingRepairReviews = ref(false)
const loadingLeaveReviews = ref(false)

const tabs = [
  { key: 'employees', label: '員工管理' },
  { key: 'repair', label: '補打卡審核' },
  { key: 'leave', label: '假單審核' },
  { key: 'report', label: '月報表' }
]

const canAccessAdmin = computed(() =>
  currentUser.value.role === 'manager' || currentUser.value.role === 'admin'
)

const emptyForm = () => ({
  employeeCode: '',
  userId: '',
  lineName: '',
  employeeName: '',
  department: '',
  title: '',
  hireDate: '',
  status: '在職',
  role: 'staff',
  managerId: ''
})

const form = ref(emptyForm())

function isReviewedStatus(status) {
  return status === REQUEST_STATUS.APPROVED || status === REQUEST_STATUS.REJECTED
}

function isSelfRecord(record) {
  return String(record.userId || '').trim() === String(currentUser.value.userId || '').trim()
}

function filterReviewRecords(records) {
  const withoutSelf = records.filter(record => !isSelfRecord(record))

  if (reviewFilter.value === REVIEW_FILTER.PENDING) {
    return withoutSelf.filter(record => record.status === REQUEST_STATUS.PENDING)
  }

  return withoutSelf.filter(record => isReviewedStatus(record.status))
}

const employeeText = value => String(value ?? '').trim()
const statusRank = status => ({ '在職': 0, '待建檔': 1, '停用': 2, '離職': 4 }[status] ?? 3)
const codeRank = code => /^SC/i.test(code) ? 0 : /^PT/i.test(code) ? 1 : code ? 2 : 3

function prepareEmployeeList(records) {
  const seen = new Set()
  const fields = ['employeeCode', 'userId', 'employeeName', 'lineName', 'department', 'title', 'hireDate', 'status', 'role']
  return records.flatMap((record, index) => {
    if (!record || typeof record !== 'object' || Array.isArray(record)) return []
    const employee = { ...record }
    fields.forEach(field => { employee[field] = employeeText(employee[field]) })
    if (!employee.employeeCode && !employee.userId && !employee.employeeName && !employee.lineName) return []
    const key = employee.employeeCode
      ? 'code:' + employee.employeeCode.toUpperCase()
      : employee.userId ? 'uid:' + employee.userId : 'row:' + index
    if (seen.has(key)) return []
    seen.add(key)
    return [{ ...employee, _listKey: employee._listKey || 'local:' + index }]
  }).sort((a, b) =>
    statusRank(a.status) - statusRank(b.status) ||
    codeRank(a.employeeCode) - codeRank(b.employeeCode) ||
    a.employeeCode.localeCompare(b.employeeCode, 'en', { numeric: true, sensitivity: 'base' }) ||
    a.employeeName.localeCompare(b.employeeName, 'zh-TW')
  )
}

const filteredEmployees = computed(() => {
  const q = keyword.value.trim().toLowerCase()

  return employees.value.filter((employee) => {
    const passStatus = statusFilter.value === 'all' || (employee.status || '') === statusFilter.value
    if (!passStatus) return false
    if (!q) return true

    return [
      employee.employeeCode,
      employee.lineName,
      employee.employeeName,
      employee.department,
      employee.title,
      employee.userId
    ].filter(Boolean).join(' ').toLowerCase().includes(q)
  })
})

const filteredRepairReviews = computed(() => filterReviewRecords(repairReviews.value))
const filteredLeaveReviews = computed(() => filterReviewRecords(leaveReviews.value))

function formatDeptTitle(employee) {
  const department = employee.department || ''
  const title = employee.title || ''
  return `${department}${department && title ? '｜' : ''}${title}`
}

function resetForm() {
  form.value = emptyForm()
  editingMode.value = 'create'
}

function clearEmployeeSearch() {
  keyword.value = ''
  statusFilter.value = 'all'
}

function editEmployee(employee) {
  form.value = { ...emptyForm(), ...employee }
  editingMode.value = 'edit'
}

function formatHoursToDayHourText(hours) {
  const total = Math.max(0, Number(hours) || 0)
  const days = Math.floor(total / 8)
  const remainHours = total % 8

  if (days > 0 && remainHours > 0) return `${days} 天 ${remainHours} 小時`
  if (days > 0) return `${days} 天`
  return `${remainHours} 小時`
}

function getLeaveBalanceText(record) {
  const amount = Number(record.amount || 0)

  if (record.leaveType === '特休') {
  const remain = Number(record.annualLeaveDefault || 0) - Number(record.annualLeaveUsed || 0)
  return `特休剩餘 ${formatHoursToDayHourText(remain)}，核准後剩 ${formatHoursToDayHourText(remain - amount)}`
}

if (record.leaveType === '補休') {
  const remain = Number(record.compOffDefault || 0) - Number(record.compOffUsed || 0)
  return `補休剩餘 ${formatHoursToDayHourText(remain)}，核准後剩 ${formatHoursToDayHourText(remain - amount)}`
}

  if (record.leaveType === '病假') return `病假 ${record.sickLeaveUsed || 0} 小時`
  if (record.leaveType === '事假') return `事假 ${record.personalLeaveUsed || 0} 小時`

  return `${record.leaveType || '假別'} 已用紀錄：${amount || 0} ${record.unit || ''}`
}

function isLeaveBalanceInsufficient(record) {
  const amount = Number(record.amount || 0)

  if (record.leaveType === '特休') {
    const remain = Number(record.annualLeaveDefault || 0) - Number(record.annualLeaveUsed || 0)
    return amount > remain
  }

  if (record.leaveType === '補休') {
    const remain = Number(record.compOffDefault || 0) - Number(record.compOffUsed || 0)
    return amount > remain
  }

  return false
}

const ReviewBlock = defineComponent({
  props: {
    title: String,
    type: String,
    records: Array,
    filter: String,
    loading: Boolean,
    onReview: Function
  },
  emits: ['set-filter', 'refresh', 'reviewed'],
  setup(props, { emit }) {
    const notes = ref({})
    const processingId = ref('')
    const successId = ref('')
    const successStatus = ref('')
    const toast = ref('')

    const badgeClass = (status) => {
      if (status === REQUEST_STATUS.APPROVED) return 'bg-green-100 text-green-700'
      if (status === REQUEST_STATUS.REJECTED) return 'bg-red-100 text-red-700'
      return 'bg-amber-100 text-amber-700'
    }

    async function submitReview(record, status) {
      if (processingId.value) return

      const payload = {
        type: props.type,
        requestId: record.requestId,
        status,
        reviewNote: notes.value[record.requestId] || ''
      }

      processingId.value = record.requestId
      successId.value = ''
      successStatus.value = ''
      toast.value = ''

      try {
        const updatedRecord = await props.onReview(payload)

        successId.value = record.requestId
        successStatus.value = status
        toast.value = status === REQUEST_STATUS.APPROVED ? '已核准申請' : '已退回申請'

        await new Promise(resolve => setTimeout(resolve, 700))

        emit('reviewed', {
          payload,
          record: updatedRecord
        })

        toast.value = ''
        successId.value = ''
        successStatus.value = ''
      } finally {
        processingId.value = ''
      }
    }

    const renderSpinner = () => h('span', {
      class: 'mr-1 inline-block h-3 w-3 animate-spin rounded-full border-2 border-white/60 border-t-white align-[-2px]'
    })

    return () => h('div', [
      toast.value
        ? h('div', {
          class: `mb-3 rounded-xl px-3 py-2 text-sm font-bold shadow-sm ${
            successStatus.value === REQUEST_STATUS.APPROVED
              ? 'border border-green-200 bg-green-50 text-green-700'
              : 'border border-red-200 bg-red-50 text-red-700'
          }`
        }, toast.value)
        : null,

      h('div', { class: 'mb-3 flex flex-wrap items-center justify-between gap-2.5' }, [
        h('h2', { class: 'm-0 text-[1rem] font-bold' }, props.title),
        h('div', { class: 'flex items-center gap-2' }, [
          h('button', {
            onClick: () => emit('set-filter', REVIEW_FILTER.PENDING),
            class: `rounded-full px-3 py-1.5 text-xs font-bold ${
              props.filter === REVIEW_FILTER.PENDING
                ? 'bg-[rgb(31,77,117)] text-white'
                : 'bg-slate-100 text-slate-500'
            }`
          }, '未審核'),
          h('button', {
            onClick: () => emit('set-filter', REVIEW_FILTER.REVIEWED),
            class: `rounded-full px-3 py-1.5 text-xs font-bold ${
              props.filter === REVIEW_FILTER.REVIEWED
                ? 'bg-[rgb(31,77,117)] text-white'
                : 'bg-slate-100 text-slate-500'
            }`
          }, '已審核'),
          h('button', {
            disabled: props.loading,
            onClick: () => emit('refresh'),
            class: 'rounded-full bg-slate-100 px-3 py-1.5 text-xs font-bold text-slate-600 disabled:opacity-50'
          }, props.loading ? '更新中...' : '重新整理')
        ])
      ]),

      h('div', { class: 'mb-3 text-xs text-slate-500' }, `共 ${props.records?.length || 0} 筆`),

      !props.records?.length
        ? h('div', { class: 'rounded-xl border border-slate-200 bg-slate-50 px-3 py-4 text-sm text-slate-500' }, '目前此分類沒有資料。')
        : h('div', { class: 'grid gap-2.5' }, props.records.map((record) => {
          const title = props.type === 'repair'
            ? (record.type || '補打卡申請')
            : (record.leaveType || '請假申請')

          const isProcessing = processingId.value === record.requestId
          const isSuccess = successId.value === record.requestId
          const successClass = successStatus.value === REQUEST_STATUS.APPROVED
            ? 'border-green-300 bg-green-50/70 translate-x-6 opacity-0 scale-[0.98]'
            : 'border-red-300 bg-red-50/70 translate-x-6 opacity-0 scale-[0.98]'

          return h('div', {
            key: record.requestId,
            class: `rounded-xl border px-3 py-3 transition-all duration-700 ease-out ${
              isSuccess
                ? successClass
                : isProcessing
                  ? 'border-slate-300 bg-slate-50 opacity-70'
                  : 'border-slate-200 bg-[#fbfdff]'
            }`
          }, [
            h('div', { class: 'flex items-start justify-between gap-3' }, [
              h('div', { class: 'min-w-0 flex-1' }, [
                h('div', { class: 'flex flex-wrap items-center gap-2' }, [
                  h('strong', { class: 'text-[0.95rem] font-bold text-slate-800' }, title),
                  h('span', { class: 'text-[0.78rem] text-slate-400' }, record.applyDate || '')
                ]),
                h('div', { class: 'mt-1 text-[0.82rem] leading-[1.55] text-slate-500' }, `申請人：${record.employeeName || '--'}（${record.employeeCode || '--'}）`),
                props.type === 'repair'
                  ? h('div', { class: 'mt-1 text-[0.82rem] leading-[1.55] text-slate-500' }, `補卡日期：${record.targetDate || '--'} ${record.targetTime || ''}`)
                  : h('div', { class: 'mt-1 text-[0.82rem] leading-[1.55] text-slate-500' }, `區間：${record.startDate || '--'} ~ ${record.endDate || '--'}｜${record.amount || '--'} ${record.unit || ''}`),

                props.type === 'leave'
                  ? h('div', {
                    class: `mt-2 rounded-xl px-3 py-2 text-[0.8rem] font-bold ${
                      isLeaveBalanceInsufficient(record)
                        ? 'bg-red-50 text-red-700 border border-red-200'
                        : 'bg-green-50 text-green-700 border border-green-200'
                    }`
                  }, isLeaveBalanceInsufficient(record)
                    ? `⚠️ ：${getLeaveBalanceText(record)}`
                    : `累積時數：${getLeaveBalanceText(record)}`
                  )
                  : null,

                h('div', { class: 'mt-1 text-[0.82rem] leading-[1.55] text-slate-500' }, `原因：${record.reason || '--'}`),

                record.attachmentUrl
                  ? h('a', {
                    href: record.attachmentUrl,
                    target: '_blank',
                    rel: 'noopener noreferrer',
                    class: 'mt-2 block overflow-hidden rounded-xl border border-slate-200 bg-white'
                  }, [
                    h('div', { class: 'px-2 py-1 text-[0.75rem] font-bold text-slate-500' }, `附件：${record.attachmentName || '查看附件'}`),
                    h('img', {
                      src: record.attachmentUrl,
                      alt: '附件預覽',
                      class: 'max-h-48 w-full object-contain'
                    })
                  ])
                  : null,

                props.filter === REVIEW_FILTER.REVIEWED
                  ? h('div', { class: 'mt-2 rounded-xl bg-slate-50 px-3 py-2 text-[0.8rem] text-slate-500' }, [
                    h('div', `審核時間：${record.reviewTime || '--'}`),
                    h('div', `審核備註：${record.reviewNote || '無'}`)
                  ])
                  : h('div', [
                    h('textarea', {
                      disabled: isProcessing,
                      value: notes.value[record.requestId] || '',
                      onInput: (event) => { notes.value[record.requestId] = event.target.value },
                      placeholder: '審核備註（可空白）',
                      rows: 2,
                      class: 'mt-2 w-full rounded-xl border border-slate-200 bg-white px-3 py-2 text-[0.86rem] outline-none focus:border-sky-300 disabled:opacity-50'
                    }),
                    h('div', { class: 'mt-2 flex gap-2' }, [
                      h('button', {
                        disabled: isProcessing || !!processingId.value,
                        onClick: () => submitReview(record, REQUEST_STATUS.APPROVED),
                        class: 'rounded-xl bg-green-600 px-3 py-2 text-xs font-bold text-white transition disabled:cursor-not-allowed disabled:opacity-50'
                      }, [
                        isProcessing ? renderSpinner() : null,
                        isProcessing ? '處理中...' : '核准'
                      ]),
                      h('button', {
                        disabled: isProcessing || !!processingId.value,
                        onClick: () => submitReview(record, REQUEST_STATUS.REJECTED),
                        class: 'rounded-xl bg-red-500 px-3 py-2 text-xs font-bold text-white transition disabled:cursor-not-allowed disabled:opacity-50'
                      }, [
                        isProcessing ? renderSpinner() : null,
                        isProcessing ? '處理中...' : '退回'
                      ])
                    ])
                  ])
              ]),
              h('span', {
                class: `whitespace-nowrap rounded-full px-2.5 py-1 text-[11px] font-bold ${badgeClass(record.status)}`
              }, record.status || REQUEST_STATUS.PENDING)
            ])
          ])
        }))
    ])
  }
})

function applyReviewedRecord({ payload, record }) {
  const updatedRecord = {
    ...record,
    status: payload.status,
    reviewNote: payload.reviewNote || record?.reviewNote || '',
    reviewTime: record?.reviewTime || new Date().toLocaleString('zh-TW', { hour12: false })
  }

  const targetList = payload.type === 'repair' ? repairReviews : leaveReviews

  targetList.value = targetList.value.map((item) =>
    item.requestId === payload.requestId
      ? { ...item, ...updatedRecord }
      : item
  )

  message.value = `已更新為 ${payload.status}`
}

async function fetchEmployeeProfile(userId) {
  const response = await fetch(`${GAS_WEB_APP_URL}?action=getEmployee&userId=${encodeURIComponent(userId)}`, { cache: 'no-store' })
  const result = await response.json()
  if (!result.ok) throw new Error(result.message || '讀取員工資料失敗')
  return result.employee || null
}

async function initLiff() {
  loadingUser.value = true

  try {
    if (DEV_MODE) {
      currentUser.value = {
        userId: 'DEV-MODE-USER',
        name: '測試使用者',
        employeeName: '測試主管',
        employeeCode: 'A001',
        dept: '營運管理部｜主管',
        role: 'manager'
      }
      return
    }

    if (!window.liff) throw new Error('LIFF SDK 未載入')

    await window.liff.init({ liffId: LIFF_ID })

    if (!window.liff.isLoggedIn()) {
      window.liff.login()
      return
    }

    const profile = await window.liff.getProfile()
    const employee = await fetchEmployeeProfile(profile.userId)

    const department = employee?.department || ''
    const title = employee?.title || ''
    const deptText = `${department}${department && title ? '｜' : ''}${title}`

    currentUser.value = {
      userId: profile.userId,
      name: profile.displayName || '',
      employeeName: employee?.employeeName || profile.displayName || '',
      employeeCode: employee?.employeeCode || '',
      dept: deptText || '尚未建檔',
      role: employee?.role || 'staff'
    }
  } catch (error) {
    message.value = `權限檢查失敗：${error.message}`
  } finally {
    loadingUser.value = false
  }
}

async function fetchEmployees() {
  if (loadingEmployees.value) return
  loadingEmployees.value = true
  employeeWarnings.value = []
  message.value = ''

  try {
    const response = await fetch(`${GAS_WEB_APP_URL}?action=getEmployees`, { cache: 'no-store' })
    const result = await response.json()

    if (!result.ok || !Array.isArray(result.records)) {
      throw new Error(result.message || '讀取員工資料失敗')
    }

    employees.value = prepareEmployeeList(result.records)
    employeeWarnings.value = Array.isArray(result.warnings) ? result.warnings : []
    if (result.duplicates) {
      employeeWarnings.value = [`已略過 ${result.duplicates} 筆重複識別值，原試算表保留不變。`, ...employeeWarnings.value]
    }
    if (result.records.length > employees.value.length) {
      employeeWarnings.value = [...employeeWarnings.value, '已略過空白或重複列；請同步更新 GAS 員工 API。']
    }
  } catch (error) {
    message.value = error.message || '讀取員工資料失敗'
    employees.value = []
  } finally {
    loadingEmployees.value = false
  }
}

async function saveEmployee() {
  savingEmployee.value = true
  message.value = ''

  try {
    const response = await fetch(GAS_WEB_APP_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
      body: JSON.stringify({
        action: 'saveEmployee',
        ...form.value
      })
    })

    const result = await response.json()
    if (!result.ok) throw new Error(result.message || '儲存失敗')

    message.value = '員工資料已儲存。'
    await fetchEmployees()
    resetForm()
  } catch (error) {
    message.value = error.message || '儲存失敗'
  } finally {
    savingEmployee.value = false
  }
}

async function fetchRepairReviews() {
  if (!currentUser.value.userId) return
  loadingRepairReviews.value = true

  try {
    const query = currentUser.value.role === 'admin'
      ? `${GAS_WEB_APP_URL}?action=getRepairRequests`
      : `${GAS_WEB_APP_URL}?action=getRepairRequests&managerUserId=${encodeURIComponent(currentUser.value.userId)}`

    const response = await fetch(query)
    const result = await response.json()

    if (!result.ok || !Array.isArray(result.records)) {
      throw new Error(result.message || '讀取補打卡審核資料失敗')
    }

    repairReviews.value = result.records
  } catch (error) {
    message.value = error.message || '讀取補打卡審核資料失敗'
    repairReviews.value = []
  } finally {
    loadingRepairReviews.value = false
  }
}

async function fetchLeaveReviews() {
  if (!currentUser.value.userId) return
  loadingLeaveReviews.value = true

  try {
    const query = currentUser.value.role === 'admin'
      ? `${GAS_WEB_APP_URL}?action=getLeaveRequests`
      : `${GAS_WEB_APP_URL}?action=getLeaveRequests&managerUserId=${encodeURIComponent(currentUser.value.userId)}`

    const response = await fetch(query)
    const result = await response.json()

    if (!result.ok || !Array.isArray(result.records)) {
      throw new Error(result.message || '讀取假單審核資料失敗')
    }

    leaveReviews.value = result.records
  } catch (error) {
    message.value = error.message || '讀取假單審核資料失敗'
    leaveReviews.value = []
  } finally {
    loadingLeaveReviews.value = false
  }
}

async function handleReview(payload) {
  try {
    const action = payload.type === 'repair'
      ? 'reviewRepairRequest'
      : 'reviewLeaveRequest'

    const response = await fetch(GAS_WEB_APP_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'text/plain;charset=utf-8' },
      body: JSON.stringify({
        action,
        requestId: payload.requestId,
        status: payload.status,
        reviewNote: payload.reviewNote
      })
    })

    const result = await response.json()
    if (!result.ok) throw new Error(result.message || '審核失敗')

    return result.record
  } catch (error) {
    message.value = error.message || '審核失敗'
    throw error
  }
}

function safeText(value) {
  return String(value ?? '')
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll("'", '&#039;')
}

async function downloadMonthlyPdf() {
  try {
    message.value = '月報表產生中...'

    const response = await fetch(
      `${GAS_WEB_APP_URL}?action=monthlyReport&month=${encodeURIComponent(reportMonth.value)}`
    )

    const result = await response.json()
    if (!result.ok) throw new Error(result.message || '月報表資料讀取失敗')

    const summaryRows = result.summary || []
    const detailRows = result.details || []

    const summaryHtml = summaryRows.map(row => `
      <tr>
        <td>${safeText(row.employeeCode || '-')}</td>
        <td>${safeText(row.employeeName || '-')}</td>
        <td>${safeText(row.department || '-')}</td>
        <td>${safeText(row.attendanceDays || 0)} 天</td>
        <td>${safeText(row.totalWorkHours || '0 小時 0 分')}</td>
        <td>${safeText(row.abnormalDays || 0)} 天</td>
        <td>${safeText(row.repairDays || 0)} 天</td>
        <td>${safeText(row.leaveDays || 0)} 天</td>
      </tr>
    `).join('')

    const detailGroups = detailRows.reduce((groups, row) => {
      const key = `${row.employeeCode || ''}_${row.employeeName || ''}`

      if (!groups[key]) {
        groups[key] = {
          employeeCode: row.employeeCode || '-',
          employeeName: row.employeeName || '-',
          department: row.department || '-',
          rows: []
        }
      }

      groups[key].rows.push(row)
      return groups
    }, {})

    const detailHtml = Object.values(detailGroups).map(group => `
      <section class="employee-page">
        <h2>每日出勤明細</h2>
        <div class="employee-meta">
          ${safeText(group.employeeCode)}｜${safeText(group.employeeName)}｜${safeText(group.department)}
        </div>

        <table>
          <colgroup>
            <col style="width:12%">
            <col style="width:10%">
            <col style="width:10%">
            <col style="width:10%">
            <col style="width:12%">
            <col style="width:18%">
            <col style="width:18%">
            <col style="width:10%">
          </colgroup>
          <thead>
            <tr>
              <th>日期</th>
              <th>上班</th>
              <th>下班</th>
              <th>工時</th>
              <th>狀態</th>
              <th>補卡說明</th>
              <th>請假</th>
              <th>備註</th>
            </tr>
          </thead>
          <tbody>
            ${group.rows.map(row => `
              <tr class="row-${row.rowType || 'normal'}">
                <td>${safeText(row.date || '-')}</td>
                <td>${safeText(row.clockInTime || '--')}</td>
                <td>${safeText(row.clockOutTime || '--')}</td>
                <td>${safeText(row.workHours || '0 小時 0 分')}</td>
                <td>${safeText(row.status || '-')}</td>
                <td>
  ${row.repairNote
    ? `<span class="tag tag-repair">${safeText(row.repairNote)}</span>`
    : '-'}
</td>
                <td>${safeText(row.leaveNote || '-')}</td>
                <td>${safeText(row.reviewNote || '-')}</td>
              </tr>
            `).join('')}
          </tbody>
        </table>
      </section>
    `).join('')

    const html = `
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<title>出勤月報表-${safeText(result.month)}</title>
<style>
@page {
  size: A4 landscape;
  margin: 10mm;
}

body{
  font-family:"Microsoft JhengHei","Noto Sans TC",sans-serif;
  padding:24px;
  color:#0f172a;
}

h1{
  color:#1f4d75;
  margin-bottom:6px;
}

h2{
  margin-top:30px;
  color:#1f4d75;
}

.meta{
  color:#64748b;
  font-size:13px;
  margin-bottom:8px;
}

table{
  width:100%;
  border-collapse:collapse;
  margin-top:10px;
  font-size:12px;
  table-layout:fixed;
}

th, td{
  border:1px solid #dbe7f1;
  padding:7px 6px;
  text-align:center;
  vertical-align:middle;
  word-break:break-word;
  overflow-wrap:break-word;
}

th{
  background:#1f4d75;
  color:#fff;
}

tr:nth-child(even) td{
  background:#f8fbfe;
}

.note{
  margin-top:18px;
  font-size:11px;
  color:#64748b;
}

.employee-page{
  break-before:page;
  page-break-before:always;
  break-inside:avoid;
  page-break-inside:avoid;
}

.employee-meta{
  margin-bottom:10px;
  color:#64748b;
  font-size:13px;
  font-weight:700;
}

.tag {
  display: inline-block;
  padding: 2px 6px;
  border-radius: 6px;
  font-size: 11px;
  font-weight: 700;
}

.tag-repair {
  background: #dbeafe;
  color: #1d4ed8;
}

@media print{
  body{padding:10mm;}
}
</style>
</head>

<body>
<h1>LUFTQI 出勤月報表</h1>
<div class="meta">月份：${safeText(result.month)}</div>
<div class="meta">產生時間：${new Date().toLocaleString('zh-TW',{hour12:false})}</div>

<h2>一、月報總表</h2>

<table>
<colgroup>
  <col style="width:12%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:10%">
  <col style="width:12%">
  <col style="width:14%">
  <col style="width:14%">
  <col style="width:18%">
</colgroup>
<thead>
<tr>
<th>員工編號</th>
<th>姓名</th>
<th>部門</th>
<th>出勤天數</th>
<th>總工時</th>
<th>需補卡天數</th>
<th>補打卡天數</th>
<th>請假天數</th>
</tr>
</thead>
<tbody>
${summaryHtml || '<tr><td colspan="8">本月無資料</td></tr>'}
</tbody>
</table>

${detailHtml || '<section class="employee-page"><h2>二、每日出勤明細</h2><p>本月無資料</p></section>'}

<div class="note">
備註：工時依整點 / 半點制度計算，午休 12:00-13:00。
</div>
</body>
</html>
`

    const printWindow = window.open('', '_blank')

    if (!printWindow) {
      message.value = '手機瀏覽器阻擋開新視窗，請改用外部瀏覽器或電腦下載月報表。'
      return
    }

    printWindow.document.open()
    printWindow.document.write(html)
    printWindow.document.close()

    setTimeout(() => {
      printWindow.focus()
      printWindow.print()
    }, 500)

    message.value = '月報表已開啟'
  } catch (error) {
    message.value = error.message || '月報表產生失敗'
  }
}

onMounted(async () => {
  await initLiff()

  if (canAccessAdmin.value) {
    await Promise.all([
      fetchEmployees(),
      fetchRepairReviews(),
      fetchLeaveReviews()
    ])
  }
})
</script>

<style scoped>
.input {
  width: 100%;
  border-radius: 0.75rem;
  border: 1px solid rgb(226 232 240);
  background: white;
  padding: 0.75rem;
  font-size: 0.92rem;
  outline: none;
}
/* 正常 */
.row-normal td {
  background-color: #f8fbfe;
}

/* 補卡（藍） */
.row-repair td {
  background-color: #e6f2ff;
}

/* 請假（紫） */
.row-leave td {
  background-color: #f3e8ff;
}

/* 異常（紅） */
.row-abnormal td {
  background-color: #ffeaea;
}

/* 狀態文字加強 */
.row-repair td:nth-child(5) {
  color: #2563eb;
  font-weight: 700;
}

.row-leave td:nth-child(5) {
  color: #7c3aed;
  font-weight: 700;
}

.row-abnormal td:nth-child(5) {
  color: #dc2626;
  font-weight: 700;
}
</style>