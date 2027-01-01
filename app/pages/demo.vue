<script setup lang="ts">
useSeoMeta({
  title: 'Interactive Product Demo | Fero Ferto',
  description: 'Explore the Fero Ferto workforce intelligence platform: riders, smart matching, analytics, forecasting and an AI assistant — all on fictional demo data.'
})

const tabs = [
  { label: 'Overview', short: 'Overview', hint: 'The whole workforce at a glance', icon: 'i-lucide-layout-dashboard', value: 'overview' },
  { label: 'Riders', short: 'Riders', hint: 'Profiles, status and workload', icon: 'i-lucide-users', value: 'riders' },
  { label: 'Smart matching', short: 'Matching', hint: 'Find the right riders for a shift', icon: 'i-lucide-git-merge', value: 'matching' },
  { label: 'Insights', short: 'Insights', hint: 'Demand, zones and performance', icon: 'i-lucide-chart-no-axes-combined', value: 'intelligence' },
  { label: 'Forecast', short: 'Forecast', hint: 'Riders needed in the next 7 days', icon: 'i-lucide-chart-line', value: 'forecast' },
  { label: 'AI assistant', short: 'Assistant', hint: 'Ask questions about your workforce', icon: 'i-lucide-sparkles', value: 'assistant' }
] as const

type TabValue = typeof tabs[number]['value']

const active = ref<TabValue>('overview')
const current = computed(() => tabs.find(t => t.value === active.value) || tabs[0])

const today = ref('')
onMounted(() => {
  today.value = new Date().toLocaleDateString('en-GB', { weekday: 'long', day: 'numeric', month: 'long' })
})

function switchTab(v: TabValue) {
  active.value = v
  if (import.meta.client) {
    const el = document.getElementById('console')
    if (el && el.getBoundingClientRect().top < 0) el.scrollIntoView({ behavior: 'smooth', block: 'start' })
  }
}
</script>

<template>
  <div class="relative">
    <div class="pointer-events-none absolute inset-x-0 top-0 -z-0 h-80 grid-bg" />

    <!-- Intro: short, one clear action -->
    <section class="relative mx-auto max-w-7xl px-4 pt-10 pb-6 sm:px-6 lg:pt-14">
      <div class="flex flex-wrap items-end justify-between gap-5">
        <div class="max-w-2xl">
          <span class="inline-flex items-center gap-2 rounded-full border border-default bg-default px-3 py-1 text-xs font-medium text-muted">
            <span class="relative flex size-2">
              <span class="absolute inline-flex size-full animate-ping rounded-full bg-primary opacity-60" />
              <span class="relative inline-flex size-2 rounded-full bg-primary" />
            </span>
            Live demo · fictional data
          </span>
          <h1 class="mt-4 text-3xl font-semibold tracking-tight text-highlighted sm:text-4xl">
            Workforce console
          </h1>
          <p class="mt-2 text-base text-muted">
            See how delivery companies hire and track riders, and how riders get matched to work. Click around, nothing here is real.
          </p>
        </div>
        <UButton
          to="/contact?as=company"
          label="Get this for your company"
          trailing-icon="i-lucide-arrow-right"
          class="hidden sm:inline-flex"
        />
      </div>
    </section>

    <!-- Mobile and tablet: sticky pill tabs -->
    <nav
      class="sticky top-(--ui-header-height) z-20 border-y border-default bg-default/90 backdrop-blur lg:hidden"
      aria-label="Demo sections"
    >
      <div class="flex snap-x gap-2 overflow-x-auto px-4 py-2.5 [scrollbar-width:none] sm:px-6">
        <button
          v-for="t in tabs"
          :key="t.value"
          class="flex shrink-0 cursor-pointer snap-start items-center gap-1.5 rounded-full px-3.5 py-2 text-sm font-medium transition focus:outline-none focus-visible:ring-2 focus-visible:ring-primary/60"
          :class="active === t.value ? 'bg-inverted text-inverted' : 'bg-elevated text-muted ring-1 ring-default hover:text-highlighted'"
          :aria-current="active === t.value ? 'page' : undefined"
          @click="switchTab(t.value)"
        >
          <UIcon
            :name="t.icon"
            class="size-4"
          />
          {{ t.short }}
        </button>
      </div>
    </nav>

    <!-- Console: sidebar on desktop, content on the right -->
    <section
      id="console"
      class="relative mx-auto max-w-7xl scroll-mt-24 px-4 pt-6 pb-20 sm:px-6 lg:pt-2"
    >
      <div class="lg:grid lg:grid-cols-[15rem_1fr] lg:overflow-hidden lg:rounded-2xl lg:border lg:border-default lg:bg-default lg:shadow-sm">
        <aside class="hidden border-r border-default bg-muted/50 p-4 lg:flex lg:flex-col">
          <div class="flex items-center gap-2.5 px-2 py-1.5">
            <span class="grid size-8 place-items-center rounded-lg bg-primary text-white">
              <UIcon
                name="i-lucide-bike"
                class="size-4"
              />
            </span>
            <div class="leading-tight">
              <p class="text-sm font-semibold text-highlighted">
                Fero Ferto
              </p>
              <p class="text-xs text-muted">
                Workforce console
              </p>
            </div>
          </div>

          <p class="mt-6 px-2 text-xs font-medium text-dimmed">
            Menu
          </p>
          <ul class="mt-2 space-y-1">
            <li
              v-for="t in tabs"
              :key="t.value"
            >
              <button
                class="group flex w-full cursor-pointer items-center gap-3 rounded-lg px-2.5 py-2 text-left text-sm font-medium transition focus:outline-none focus-visible:ring-2 focus-visible:ring-primary/60"
                :class="active === t.value ? 'bg-default text-highlighted shadow-sm ring-1 ring-default' : 'text-muted hover:bg-default/60 hover:text-highlighted'"
                :aria-current="active === t.value ? 'page' : undefined"
                @click="switchTab(t.value)"
              >
                <span
                  class="grid size-7 place-items-center rounded-md transition"
                  :class="active === t.value ? 'bg-primary/10 text-primary' : 'text-dimmed group-hover:text-default'"
                >
                  <UIcon
                    :name="t.icon"
                    class="size-4"
                  />
                </span>
                {{ t.label }}
              </button>
            </li>
          </ul>

          <div class="mt-8 rounded-xl border border-default bg-default p-4 lg:mt-auto">
            <p class="text-sm font-semibold text-highlighted">
              Like what you see?
            </p>
            <p class="mt-1 text-xs leading-relaxed text-muted">
              Book a short call and we'll show it with your own zones and shifts.
            </p>
            <UButton
              to="https://rantevou.feroferto.com/book/fero-ferto"
              target="_blank"
              size="sm"
              block
              class="mt-3"
              label="Book appointment"
              icon="i-lucide-calendar-check"
            />
          </div>
        </aside>

        <div class="min-w-0">
          <!-- Top bar -->
          <div class="hidden items-center justify-between gap-4 border-b border-default px-6 py-4 lg:flex">
            <div>
              <p class="text-xs text-dimmed">
                Console / {{ current.label }}
              </p>
              <p class="mt-0.5 text-sm text-muted">
                {{ current.hint }}
              </p>
            </div>
            <div class="flex items-center gap-2">
              <span
                v-if="today"
                class="inline-flex items-center gap-1.5 rounded-full bg-muted px-3 py-1 text-xs text-muted"
              >
                <UIcon
                  name="i-lucide-calendar"
                  class="size-3.5"
                />
                {{ today }}
              </span>
              <span class="inline-flex items-center gap-1.5 rounded-full bg-success/10 px-3 py-1 text-xs font-medium text-success">
                <span class="size-1.5 rounded-full bg-success" />
                Live
              </span>
            </div>
          </div>

          <main class="lg:p-6">
            <DemoOverview v-if="active === 'overview'" />
            <DemoRiders v-else-if="active === 'riders'" />
            <DemoMatching v-else-if="active === 'matching'" />
            <DemoIntelligence v-else-if="active === 'intelligence'" />
            <DemoForecast v-else-if="active === 'forecast'" />
            <DemoAssistant v-else />
          </main>
        </div>
      </div>
    </section>
  </div>
</template>
