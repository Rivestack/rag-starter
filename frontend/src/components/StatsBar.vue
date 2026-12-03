<script setup lang="ts">
import type { DbStats } from '@/types'

defineProps<{
  stats: DbStats
}>()

function formatDate(dateStr: string | null) {
  if (!dateStr) return 'n/a'
  const d = new Date(dateStr)
  return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' })
}
</script>

<template>
  <!-- Two no-wrap groups, stacked on phones, so a narrow screen never leaves a stray separator. -->
  <p class="flex flex-col items-center justify-center gap-y-1 text-xs text-muted-foreground sm:flex-row sm:flex-wrap sm:gap-x-2">
    <span class="inline-flex items-center gap-x-2 whitespace-nowrap">
      <span><span class="font-medium tabular-nums text-foreground">{{ stats.total_stories.toLocaleString() }}</span> stories</span>
      <span aria-hidden="true" class="text-muted-foreground/40">&bull;</span>
      <span><span class="font-medium tabular-nums text-foreground">{{ stats.total_chunks.toLocaleString() }}</span> chunks</span>
    </span>
    <span aria-hidden="true" class="hidden text-muted-foreground/40 sm:inline">&bull;</span>
    <span class="inline-flex items-center gap-x-2 whitespace-nowrap">
      <span>{{ formatDate(stats.oldest_story) }} to {{ formatDate(stats.newest_story) }}</span>
      <span aria-hidden="true" class="text-muted-foreground/40">&bull;</span>
      <span>{{ stats.index_type.toUpperCase() }} index</span>
    </span>
  </p>
</template>
