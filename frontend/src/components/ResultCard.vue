<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { ExternalLink, User, ArrowUp, Calendar } from 'lucide-vue-next'
import { Badge } from '@/components/ui/badge'
import { Card } from '@/components/ui/card'
import type { SearchResultItem } from '@/types'

defineProps<{
  result: SearchResultItem
}>()

function formatDate(dateStr: string) {
  const d = new Date(dateStr)
  return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })
}

function chunkLabel(type: string) {
  if (type === 'title') return 'Title'
  if (type === 'story_text') return 'Post'
  return 'Comment'
}

function truncate(text: string, max: number) {
  if (text.length <= max) return text
  return text.slice(0, max) + '...'
}

function hostname(url: string) {
  try { return new globalThis.URL(url).hostname } catch { return url }
}
</script>

<template>
  <RouterLink
    :to="{ name: 'story', params: { slug: result.story_slug } }"
    class="group block rounded-xl outline-none focus-visible:ring-[3px] focus-visible:ring-ring/50"
  >
    <Card class="gap-3 px-5 py-4 transition-[border-color,box-shadow] group-hover:border-primary/40 group-hover:shadow-md">
      <div class="flex items-start justify-between gap-3">
        <h3 class="min-w-0 flex-1 text-[15px] font-semibold leading-snug line-clamp-2 transition-colors group-hover:text-primary">
          {{ result.story_title }}
        </h3>
        <Badge
          variant="outline"
          class="shrink-0 border-primary/20 bg-primary/5 text-primary"
          :title="`Similarity ${(result.similarity_score * 100).toFixed(1)}%`"
        >
          {{ (result.similarity_score * 100).toFixed(0) }}% match
        </Badge>
      </div>
      <div class="flex flex-wrap items-center gap-x-3 gap-y-1 text-xs text-muted-foreground">
        <Badge variant="secondary" class="font-medium">{{ chunkLabel(result.chunk_type) }}</Badge>
        <span class="flex items-center gap-1">
          <User class="h-3 w-3" />
          {{ result.story_author }}
        </span>
        <span class="flex items-center gap-1 tabular-nums">
          <ArrowUp class="h-3 w-3" />
          {{ result.story_score }}
        </span>
        <span class="flex items-center gap-1">
          <Calendar class="h-3 w-3" />
          {{ formatDate(result.story_date) }}
        </span>
      </div>
      <p class="text-sm leading-relaxed text-muted-foreground">
        <template v-if="result.chunk_type === 'comment' && result.comment_author">
          <span class="font-medium text-foreground">{{ result.comment_author }}:</span>
          {{ ' ' }}
        </template>
        {{ truncate(result.matched_content, 300) }}
      </p>
      <div v-if="result.story_url" class="flex items-center">
        <span class="inline-flex min-w-0 items-center gap-1 text-xs font-medium text-primary">
          <ExternalLink class="h-3 w-3 shrink-0" />
          <span class="truncate">{{ hostname(result.story_url) }}</span>
        </span>
      </div>
    </Card>
  </RouterLink>
</template>
