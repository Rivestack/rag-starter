<script setup lang="ts">
import { RouterLink } from 'vue-router'
import ThemeToggle from '@/components/ThemeToggle.vue'
import AppFooter from '@/components/AppFooter.vue'
</script>

<template>
  <div class="min-h-screen flex flex-col">
    <!-- Header -->
    <header class="sticky top-0 z-20 border-b bg-background/80 backdrop-blur supports-[backdrop-filter]:bg-background/70">
      <div class="mx-auto flex h-14 w-full max-w-3xl items-center justify-between gap-3 px-4">
        <RouterLink to="/" class="flex min-w-0 items-center gap-2.5 rounded-md outline-none focus-visible:ring-[3px] focus-visible:ring-ring/50">
          <img src="/logo.svg" alt="Rivestack" class="h-7 w-7 shrink-0" />
          <span class="flex min-w-0 items-baseline gap-2">
            <span class="text-[15px] font-bold tracking-tight">Ask HN</span>
            <span class="truncate text-sm text-muted-foreground">Semantic search</span>
          </span>
        </RouterLink>
        <ThemeToggle />
      </div>
    </header>

    <!-- Main -->
    <main class="flex-1 flex flex-col items-center px-4 pt-8 pb-16 gap-5 max-w-3xl mx-auto w-full">
      <router-view />
    </main>

    <AppFooter />
  </div>
</template>
