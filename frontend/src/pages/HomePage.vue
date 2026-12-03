<script setup lang="ts">
import { computed, onMounted, watch } from 'vue'
import { AlertCircle } from 'lucide-vue-next'
import { useRoute, useRouter } from 'vue-router'
import SearchBox from '@/components/SearchBox.vue'
import SearchResults from '@/components/SearchResults.vue'
import PerformanceStats from '@/components/PerformanceStats.vue'
import StatsBar from '@/components/StatsBar.vue'
import { useSearch } from '@/composables/useSearch'
import { useStats } from '@/composables/useStats'

const route = useRoute()
const router = useRouter()
const { query, results, performance, isSearching, error, search } = useSearch()
const { stats, fetchStats } = useStats()

const hasSearched = computed(() => performance.value !== null)

function handleSearch() {
  const q = query.value.trim()
  if (!q) return
  // Update URL with ?q= param
  router.replace({ query: { q } })
  search()
}

// On mount, if ?q= is present, run the search
onMounted(() => {
  if (route.query.q && typeof route.query.q === 'string') {
    query.value = route.query.q
    search()
  }
})

fetchStats()
</script>

<template>
  <!-- Hero (before first search) -->
  <div v-if="!hasSearched && !isSearching" class="w-full pt-6 pb-1 text-center sm:pt-10">
    <span class="inline-flex items-center gap-1.5 rounded-full border border-primary/20 bg-primary/5 px-2.5 py-0.5 text-xs font-medium text-primary">
      <span class="size-1.5 rounded-full bg-primary" />
      Live demo
    </span>
    <h2 class="mt-4 text-3xl font-bold tracking-tight sm:text-4xl">Search Hacker News</h2>
    <p class="mx-auto mt-3 max-w-lg text-[15px] leading-relaxed text-balance text-muted-foreground">
      Semantic search over stories and comments, powered by Rivestack pgvector.
    </p>
  </div>

  <SearchBox v-model="query" :is-searching="isSearching" @search="handleSearch" />
  <!-- Without this the composable set `error` and nothing ever rendered it, so a
       failed search looked identical to a search that returned no results. -->
  <div
    v-if="error && !isSearching"
    role="alert"
    class="flex w-full items-start gap-2.5 rounded-lg border border-destructive/30 bg-destructive/5 px-4 py-3 text-sm text-destructive"
  >
    <AlertCircle class="mt-0.5 h-4 w-4 shrink-0" />
    <span>{{ error }}</span>
  </div>
  <StatsBar v-if="stats" :stats="stats" />
  <PerformanceStats v-if="performance" :performance="performance" />
  <SearchResults :results="results" :is-searching="isSearching" :has-searched="hasSearched" />
</template>
