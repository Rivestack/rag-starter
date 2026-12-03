<script setup lang="ts">
import { computed } from 'vue'
import { useMediaQuery } from '@vueuse/core'
import { Loader2, Search } from 'lucide-vue-next'
import { Button } from '@/components/ui/button'

const query = defineModel<string>({ required: true })

defineProps<{
  isSearching: boolean
}>()

// The full example query does not fit next to the button on phones.
const isWide = useMediaQuery('(min-width: 640px)')
const placeholder = computed(() =>
  isWide.value ? 'Search Hacker News, e.g. best programming languages 2026' : 'Search Hacker News',
)

const emit = defineEmits<{
  search: []
}>()

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Enter' && !e.shiftKey) {
    e.preventDefault()
    emit('search')
  }
}
</script>

<template>
  <div class="w-full">
    <div class="relative">
      <Search
        class="pointer-events-none absolute left-4 top-1/2 h-[18px] w-[18px] -translate-y-1/2 text-muted-foreground"
        aria-hidden="true"
      />
      <input
        v-model="query"
        type="text"
        aria-label="Search Hacker News"
        :placeholder="placeholder"
        class="h-13 w-full min-w-0 rounded-xl border border-input bg-card pl-11 pr-[6.5rem] text-base shadow-xs transition-[color,box-shadow,border-color] outline-none placeholder:text-muted-foreground/80 focus-visible:border-ring focus-visible:ring-[3px] focus-visible:ring-ring/20 dark:bg-input/30"
        @keydown="handleKeydown"
      />
      <Button
        class="absolute right-1.5 top-1/2 h-10 -translate-y-1/2 rounded-lg px-4"
        :disabled="!query.trim() || isSearching"
        @click="emit('search')"
      >
        <Loader2 v-if="isSearching" class="h-4 w-4 animate-spin" />
        Search
      </Button>
    </div>
  </div>
</template>
