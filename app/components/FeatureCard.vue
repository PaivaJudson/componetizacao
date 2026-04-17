<template>
  <div class="bg-slate-700/50 backdrop-blur-sm border border-slate-600 rounded-lg p-8 hover:border-blue-500 transition transform hover:scale-105">
    <div class="text-4xl mb-4">{{ icon }}</div>
    <h3 class="text-xl font-bold text-white mb-3">{{ title }}</h3>
    <p class="text-slate-300">{{ description }}</p>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  icon: string
  title: string
  description: string
}>()
</script>
