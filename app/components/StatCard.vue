<template>
  <div class="bg-gradient-to-br from-blue-600/20 to-purple-600/20 border border-blue-500/30 rounded-lg p-6 text-center">
    <div class="text-3xl font-bold bg-gradient-to-r from-blue-400 to-purple-400 bg-clip-text text-transparent mb-2">
      {{ number }}
    </div>
    <p class="text-slate-300 font-medium">{{ label }}</p>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  number: string
  label: string
}>()
</script>
