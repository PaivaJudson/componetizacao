<template>
  <div class="flex flex-col h-full">
    <div 
      :class="[
        'relative p-8 border rounded-lg',
        popular ? 'border-blue-600 bg-gradient-to-b from-blue-50 to-white ring-2 ring-blue-600 transform scale-105' : 'border-gray-200 bg-white'
      ]"
    >
      <!-- Popular Badge -->
      <div v-if="popular" class="absolute -top-4 left-1/2 transform -translate-x-1/2">
        <span class="bg-blue-600 text-white px-4 py-1 rounded-full text-sm font-semibold">
          Mais popular
        </span>
      </div>

      <!-- Plan Name -->
      <h3 class="text-2xl font-bold text-gray-900 mb-2">{{ name }}</h3>

      <!-- Description -->
      <p class="text-gray-600 text-sm mb-6">{{ description }}</p>

      <!-- Price -->
      <div class="mb-6">
        <span class="text-4xl font-bold text-gray-900">{{ price }}</span>
        <span class="text-gray-600 ml-2">{{ currency }}</span>
      </div>

      <!-- CTA Button -->
      <button
        :class="[
          'w-full py-3 px-4 rounded-lg font-semibold mb-8 transition transform hover:scale-105',
          buttonStyle === 'primary'
            ? 'bg-blue-600 text-white hover:bg-blue-700'
            : 'border-2 border-gray-300 text-gray-900 hover:border-gray-400'
        ]"
      >
        {{ buttonText }}
      </button>

      <!-- Features List -->
      <div class="space-y-4 flex-grow">
        <div v-for="(feature, index) in features" :key="index" class="flex items-start">
          <span v-if="!feature.includes('Tudo do')" class="text-blue-600 mr-3 text-lg">✓</span>
          <span v-else class="mr-3 text-gray-400">•</span>
          <span :class="[
            'text-sm',
            feature.includes('Tudo do') ? 'font-semibold text-gray-900' : 'text-gray-700'
          ]">
            {{ feature }}
          </span>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  name: string
  price: string
  currency: string
  description: string
  buttonText: string
  buttonStyle: 'primary' | 'ghost'
  features: string[]
  popular: boolean
}>()
</script>
