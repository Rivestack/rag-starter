<script setup lang="ts">
import { ArrowRight } from 'lucide-vue-next'
</script>

<template>
  <footer class="border-t">
    <div class="mx-auto flex w-full max-w-3xl flex-col gap-4 px-4 py-6 text-sm sm:flex-row sm:items-center sm:justify-between sm:gap-6">
      <a
        href="https://rivestack.io/pricing?utm_source=ask-demo&utm_medium=referral"
        target="_blank"
        rel="noopener"
        class="group font-medium leading-relaxed text-foreground transition-colors hover:text-primary"
      >
        <span class="block sm:inline">Run semantic search on your own tables.</span>
        {{ ' ' }}
        <span class="whitespace-nowrap text-muted-foreground transition-colors group-hover:text-primary">
          Solo is 7 days free, then $29/month.<ArrowRight
            class="ml-1.5 inline-block h-4 w-4 -translate-y-px align-middle transition-transform group-hover:translate-x-0.5"
            aria-hidden="true"
          />
        </span>
      </a>
      <a
        href="https://rivestack.io?utm_source=ask-demo&utm_medium=referral"
        target="_blank"
        rel="noopener"
        class="inline-flex shrink-0 items-center gap-1.5 self-start text-xs text-muted-foreground transition-colors hover:text-foreground sm:self-auto"
      >
        Powered by
        <img src="/logo.svg" alt="" class="h-4 w-4" />
        <span class="font-semibold text-foreground">Rivestack</span>
      </a>
    </div>
  </footer>
</template>
