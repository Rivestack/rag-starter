<script setup lang="ts">
import { Zap, Clock, Layers, Search, Info, Box } from 'lucide-vue-next'
import type { PerformanceStats } from '@/types'

defineProps<{
  performance: PerformanceStats
}>()
</script>

<template>
  <div class="w-full rounded-xl border bg-card px-4 py-3 shadow-xs">
    <div class="flex flex-wrap items-center gap-x-4 gap-y-2 text-xs text-muted-foreground">
      <span class="flex items-center gap-1.5">
        <Zap class="h-3.5 w-3.5 text-primary" />
        <span><span class="font-semibold tabular-nums text-foreground">{{ performance.total_time_ms.toFixed(0) }}ms</span> total</span>
      </span>
      <span class="flex items-center gap-1.5">
        <Clock class="h-3.5 w-3.5" />
        <span><span class="tabular-nums">{{ performance.query_time_ms.toFixed(0) }}ms</span> query</span>
      </span>
      <span class="flex items-center gap-1.5">
        <Clock class="h-3.5 w-3.5" />
        <span><span class="tabular-nums">{{ performance.embedding_time_ms.toFixed(0) }}ms</span> embedding</span>
      </span>
      <span class="flex items-center gap-1.5">
        <Box class="h-3.5 w-3.5" />
        <span><span class="tabular-nums">{{ performance.chunks_searched.toLocaleString() }}</span> chunks searched</span>
      </span>
      <span class="flex items-center gap-1.5">
        <Search class="h-3.5 w-3.5" />
        <span><span class="tabular-nums">{{ performance.results_found }}</span> results</span>
      </span>
      <span class="flex items-center gap-1.5">
        <Layers class="h-3.5 w-3.5" />
        <span>{{ performance.index_type.toUpperCase() }} / {{ performance.similarity_metric }}</span>
      </span>
    </div>
    <p class="mt-3 flex items-start gap-1.5 border-t pt-2.5 text-[11px] leading-snug text-muted-foreground">
      <Info class="mt-px h-3 w-3 shrink-0" />
      Running on a shared Rivestack instance. Dedicated instances deliver significantly faster performance.
    </p>
  </div>
</template>
