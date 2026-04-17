<template>
  <a 
    href="#"
    class="flex flex-col items-center justify-center p-6 bg-gray-50 border border-gray-200 rounded-lg hover:border-blue-600 hover:bg-blue-50 transition group"
  >
    <div class="text-4xl mb-3 group-hover:scale-110 transition transform">{{ icon }}</div>
    <span class="text-sm font-medium text-gray-900 text-center group-hover:text-blue-600 transition">
      {{ label }}
    </span>
  </a>
</template>

<script setup lang="ts">
defineProps<{
  label: string
  icon: string
}>()
</script>
