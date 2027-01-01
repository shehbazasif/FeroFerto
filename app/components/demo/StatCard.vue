<template>
  <div class="panel flex flex-col p-4 sm:p-5">
    <div class="flex items-start justify-between gap-3">
      <p class="text-sm font-medium text-muted">
        {{ label }}
      </p>
      <span
        v-if="icon"
        class="grid size-8 shrink-0 place-items-center rounded-lg"
        :class="chip"
      >
        <UIcon
          :name="icon"
          class="size-4"
        />
      </span>
    </div>
    <div class="mt-3 flex items-baseline gap-2">
      <p
        class="text-3xl font-semibold tracking-tight tabular-nums"
        :class="accent || 'text-highlighted'"
      >
        {{ value }}
      </p>
      <span
        v-if="trend"
        class="inline-flex items-center gap-0.5 rounded-full px-1.5 py-0.5 text-xs font-medium"
        :class="trendUp === false ? 'bg-error/10 text-error' : 'bg-success/10 text-success'"
      >
        <UIcon
          :name="trendUp === false ? 'i-lucide-arrow-down-right' : 'i-lucide-arrow-up-right'"
          class="size-3"
        />
        {{ trend }}
      </span>
    </div>
    <p
      v-if="sub"
      class="mt-1 text-xs text-muted sm:text-sm"
    >
      {{ sub }}
    </p>
    <slot />
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  label: string
  value: string | number
  icon?: string
  sub?: string
  accent?: string
  trend?: string
  trendUp?: boolean
  tone?: 'brand' | 'ink' | 'success' | 'neutral'
}>()

const chip = computed(() => ({
  brand: 'bg-primary/10 text-primary',
  ink: 'bg-secondary/10 text-secondary',
  success: 'bg-success/10 text-success',
  neutral: 'bg-muted text-muted'
})[props.tone || 'neutral'])
</script>
