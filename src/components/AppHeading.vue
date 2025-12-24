<script setup lang="ts">
defineProps({
  title: {
    type: String,
    default: 'Title Here',
  },
  subtitle: {
    type: String,
    default: 'Subtitle Here',
  },
})
</script>

<template>
  <div class="space-y-1 text-center">
    <h1 class="font-semibold">{{ title }}</h1>
    <p class="text-foreground-muted">{{ subtitle }}</p>
  </div>
</template>
