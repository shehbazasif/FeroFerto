<script setup lang="ts">
// Overview Dashboard: live snapshot, utilization, daily & weekly operational view.
import { RIDERS } from '../../utils/demo-data'
import { ridersOnAtHour, workforceStats } from '../../utils/demo-analytics'

const stats = workforceStats(RIDERS)

// Availability by hour. Deterministic demo expansion so weekday/weekend
// shapes stay stable without random data.
const dayBoost = [0.75, 0.85, 0.9, 0.95, 1.15, 1.25, 1.1]
const peak = 28
const currentHour = new Date().getHours()

const hours = Array.from({ length: 16 }, (_, i) => 8 + i)
const todayItems = computed(() => hours.map((h) => {
  const lunch = Math.exp(-Math.pow(h - 13, 2) / 3.5)
  const dinner = Math.exp(-Math.pow(h - 20, 2) / 3)
  const base = ridersOnAtHour(RIDERS, h)
  return {
    label: h === currentHour ? 'Now' : String(h).padStart(2, '0'),
    value: h === currentHour ? base : Math.round(Math.max(base, (lunch * 10 + dinner * 16) * (peak / 40))),
    isCurrent: h === currentHour
  }
}))

const todayIndex = (new Date().getDay() + 6) % 7
const weekItems = computed(() => ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'].map((d, day) => ({
  label: d,
  value: Math.round(peak * (dayBoost[day] || 1)),
  isCurrent: day === todayIndex
})))

const dailyView = ref<'today' | 'week'>('today')

const statusDonut = computed(() => [
  { label: 'Available', value: stats.available, color: '#22a06b' },
  { label: 'On shift', value: stats.assigned, color: '#ef5a1f' },
  { label: 'Off duty', value: stats.unavailable, color: '#a8a29e' }
])

const busyNow = computed(() => ridersOnAtHour(RIDERS, currentHour))
const busyPct = computed(() => Math.round((busyNow.value / Math.max(1, stats.total)) * 100))

const peaks = [
  { title: 'Morning shift', hour: 11, icon: 'i-lucide-sunrise' },
  { title: 'Lunch peak', hour: 13, icon: 'i-lucide-utensils' },
  { title: 'Dinner peak', hour: 20, icon: 'i-lucide-moon' }
].map(p => ({ ...p, riders: ridersOnAtHour(RIDERS, p.hour) }))
const peakMax = Math.max(...peaks.map(p => p.riders), 1)

const nearLimit = [...stats.overloaded]
  .sort((a, b) => b.hoursThisWeek / b.maxHoursPerWeek - a.hoursThisWeek / a.maxHoursPerWeek)
  .slice(0, 3)

const topRiders = [...RIDERS]
  .sort((a, b) => b.rating - a.rating || b.onTimePct - a.onTimePct)
  .slice(0, 3)
</script>

<template>
  <section class="space-y-4">
    <header class="flex flex-wrap items-end justify-between gap-3 pb-1">
      <div>
        <h2 class="text-xl font-semibold tracking-tight text-highlighted">
          Overview
        </h2>
        <p class="mt-1 text-sm text-muted">
          A live snapshot of the rider network.
        </p>
      </div>
    </header>

    <!-- Row 1: the numbers that matter right now -->
    <div class="grid grid-cols-2 gap-4 lg:grid-cols-4">
      <div class="relative col-span-2 overflow-hidden rounded-2xl bg-primary p-5 text-white shadow-sm sm:p-6">
        <div class="pointer-events-none absolute -top-16 -right-16 size-56 rounded-full bg-white/10" />
        <div class="pointer-events-none absolute -right-4 -bottom-24 size-48 rounded-full bg-white/10" />
        <div class="relative">
          <p class="flex items-center gap-2 text-sm font-medium text-white/85">
            <UIcon
              name="i-lucide-bike"
              class="size-4"
            />
            Riders on the road now
          </p>
          <div class="mt-3 flex items-baseline gap-3">
            <p class="text-5xl font-semibold tracking-tight tabular-nums">
              {{ busyNow }}
            </p>
            <p class="text-sm text-white/85">
              of {{ stats.total }} riders · {{ busyPct }}%
            </p>
          </div>
          <div class="mt-5 h-2 overflow-hidden rounded-full bg-white/20">
            <div
              class="fill-x h-full rounded-full bg-white"
              :style="{ width: busyPct + '%' }"
            />
          </div>
          <p class="mt-3 text-xs text-white/80">
            Busiest today: lunch at 13:00 and dinner at 20:00.
          </p>
        </div>
      </div>

      <DemoStatCard
        label="Available now"
        :value="stats.available"
        icon="i-lucide-user-round-check"
        tone="success"
        trend="+3"
        sub="ready to dispatch"
      />
      <DemoStatCard
        label="Utilization"
        :value="stats.utilization + '%'"
        icon="i-lucide-gauge"
        tone="brand"
        sub="of contracted hours"
      >
        <div class="mt-3 h-1.5 overflow-hidden rounded-full bg-muted">
          <div
            class="fill-x h-full rounded-full bg-primary"
            :style="{ width: stats.utilization + '%' }"
          />
        </div>
      </DemoStatCard>
    </div>

    <!-- Row 2: activity chart + status -->
    <div class="grid gap-4 lg:grid-cols-3">
      <div class="panel p-5 lg:col-span-2">
        <div class="mb-6 flex flex-wrap items-center justify-between gap-3">
          <div>
            <p class="font-semibold text-highlighted">
              Riders on the road
            </p>
            <p class="text-xs text-muted">
              {{ dailyView === 'today' ? 'By hour, today' : 'Evening peak, by day' }}
            </p>
          </div>
          <div
            class="inline-flex rounded-full bg-muted p-1"
            role="tablist"
          >
            <button
              v-for="v in (['today', 'week'] as const)"
              :key="v"
              role="tab"
              :aria-selected="dailyView === v"
              class="cursor-pointer rounded-full px-3.5 py-1 text-xs font-medium capitalize transition"
              :class="dailyView === v ? 'bg-default text-highlighted shadow-sm' : 'text-muted hover:text-highlighted'"
              @click="dailyView = v"
            >
              {{ v }}
            </button>
          </div>
        </div>
        <DemoChartBars
          :items="dailyView === 'today' ? todayItems : weekItems"
          :height="160"
        />
      </div>

      <div class="panel p-5">
        <p class="font-semibold text-highlighted">
          Workforce status
        </p>
        <p class="text-xs text-muted">
          Across 16 neighbourhoods
        </p>
        <div class="mt-5">
          <DemoChartDonut
            :segments="statusDonut"
            :size="120"
            center-label="riders"
          />
        </div>
      </div>
    </div>

    <!-- Row 3: peaks, attention, top riders -->
    <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
      <div class="panel p-5">
        <p class="font-semibold text-highlighted">
          Today's peaks
        </p>
        <ul class="mt-4 space-y-4">
          <li
            v-for="p in peaks"
            :key="p.title"
            class="flex items-center gap-3"
          >
            <span class="grid size-9 shrink-0 place-items-center rounded-lg bg-muted text-muted">
              <UIcon
                :name="p.icon"
                class="size-4"
              />
            </span>
            <div class="min-w-0 flex-1">
              <div class="flex items-baseline justify-between gap-2 text-sm">
                <span class="font-medium text-highlighted">{{ p.title }}</span>
                <span class="text-xs text-muted tabular-nums">{{ String(p.hour).padStart(2, '0') }}:00</span>
              </div>
              <div class="mt-1.5 flex items-center gap-2">
                <div class="h-1.5 flex-1 overflow-hidden rounded-full bg-muted">
                  <div
                    class="fill-x h-full rounded-full bg-secondary"
                    :style="{ width: (p.riders / peakMax) * 100 + '%' }"
                  />
                </div>
                <span class="w-14 text-right text-xs tabular-nums text-muted">{{ p.riders }} riders</span>
              </div>
            </div>
          </li>
        </ul>
      </div>

      <div class="panel p-5">
        <div class="flex items-center justify-between gap-2">
          <p class="font-semibold text-highlighted">
            Needs attention
          </p>
          <UBadge
            color="warning"
            variant="subtle"
            size="sm"
          >
            {{ stats.overloaded.length }} riders
          </UBadge>
        </div>
        <p class="text-xs text-muted">
          Close to their weekly hour limit
        </p>
        <ul class="mt-4 divide-y divide-default">
          <li
            v-for="r in nearLimit"
            :key="r.id"
            class="flex items-center gap-3 py-2.5 first:pt-0 last:pb-0"
          >
            <DemoRiderAvatar
              :name="r.name"
              :status="r.status"
              size="sm"
            />
            <div class="min-w-0 flex-1">
              <p class="truncate text-sm font-medium text-highlighted">
                {{ r.name }}
              </p>
              <p class="truncate text-xs text-muted">
                {{ r.location }}
              </p>
            </div>
            <span class="text-xs font-medium tabular-nums text-warning">{{ r.hoursThisWeek }}/{{ r.maxHoursPerWeek }}h</span>
          </li>
          <li
            v-if="!nearLimit.length"
            class="py-2 text-sm text-muted"
          >
            Everyone has hours to spare.
          </li>
        </ul>
      </div>

      <div class="panel p-5 md:col-span-2 lg:col-span-1">
        <div class="flex items-center justify-between gap-2">
          <p class="font-semibold text-highlighted">
            Top riders
          </p>
          <span class="inline-flex items-center gap-1 text-xs text-muted">
            <UIcon
              name="i-lucide-star"
              class="size-3.5 text-amber-500"
            />
            {{ stats.avgRating }} average
          </span>
        </div>
        <p class="text-xs text-muted">
          Best rated this week
        </p>
        <ul class="mt-4 divide-y divide-default">
          <li
            v-for="(r, i) in topRiders"
            :key="r.id"
            class="flex items-center gap-3 py-2.5 first:pt-0 last:pb-0"
          >
            <span class="w-4 text-xs font-semibold text-dimmed tabular-nums">{{ i + 1 }}</span>
            <DemoRiderAvatar
              :name="r.name"
              :status="r.status"
              size="sm"
            />
            <div class="min-w-0 flex-1">
              <p class="truncate text-sm font-medium text-highlighted">
                {{ r.name }}
              </p>
              <p class="truncate text-xs text-muted">
                {{ r.onTimePct }}% on time
              </p>
            </div>
            <span class="inline-flex items-center gap-1 text-sm font-medium tabular-nums text-highlighted">
              <UIcon
                name="i-lucide-star"
                class="size-3.5 text-amber-500"
              />
              {{ r.rating }}
            </span>
          </li>
        </ul>
      </div>
    </div>
  </section>
</template>
