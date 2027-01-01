<script setup lang="ts">
const props = defineProps<{
  items: { label: string, value: number, isCurrent?: boolean }[]
  height?: number
  accent?: string
}>()

const max = computed(() => Math.max(...props.items.map(i => i.value), 1))
const hasCurrent = computed(() => props.items.some(i => i.isCurrent))
</script>

<template>
  <div class="space-y-2">
    <div
      class="flex items-end gap-1 sm:gap-1.5"
      :style="{ height: (height || 120) + 'px' }"
    >
      <div
        v-for="(item, i) in items"
        :key="item.label"
        class="group relative flex h-full flex-1 items-end justify-center"
      >
        <div
          class="relative w-full"
          :style="{ height: Math.max(4, (item.value / max) * 100) + '%' }"
        >
          <span
            class="pointer-events-none absolute bottom-full left-1/2 mb-1 -translate-x-1/2 rounded-md bg-inverted px-1.5 py-0.5 text-[11px] font-medium text-inverted opacity-0 transition group-hover:opacity-100"
            :class="item.isCurrent ? 'opacity-100' : ''"
          >{{ item.value }}</span>
          <div
            class="grow h-full w-full rounded-md transition-colors"
            :class="item.isCurrent ? 'bg-primary' : hasCurrent ? 'bg-secondary/25 group-hover:bg-secondary/50' : 'bg-secondary/70 group-hover:bg-secondary'"
            :style="{ '--d': 0.2 + i * 0.04 + 's' }"
            :title="`${item.label}: ${item.value}`"
          />
        </div>
      </div>
    </div>
    <div class="flex gap-1 sm:gap-1.5">
      <span
        v-for="item in items"
        :key="item.label"
        class="flex-1 truncate text-center text-[10px] tabular-nums"
        :class="item.isCurrent ? 'font-semibold text-primary' : 'text-muted'"
      >{{ item.label }}</span>
    </div>
  </div>
</template>
