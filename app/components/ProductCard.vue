<template>
  <div class="bg-white border border-gray-200 rounded-lg overflow-hidden hover:shadow-lg hover:border-blue-300 transition transform hover:scale-105 flex flex-col">
    <!-- Product Image -->
    <div class="bg-gradient-to-br from-gray-100 to-gray-200 h-48 flex items-center justify-center text-6xl hover:from-blue-100 hover:to-blue-200 transition">
      {{ image }}
    </div>

    <!-- Product Info -->
    <div class="p-6 flex flex-col flex-grow">
      <!-- Product Name -->
      <h3 class="text-lg font-bold text-gray-900 mb-2 line-clamp-2">{{ name }}</h3>

      <!-- Description -->
      <p class="text-sm text-gray-600 mb-4 line-clamp-2">{{ description }}</p>

      <!-- Rating -->
      <div class="flex items-center gap-2 mb-4">
        <div class="flex text-yellow-400">
          <span v-for="i in 5" :key="i" :class="i <= Math.round(rating) ? 'text-yellow-400' : 'text-gray-300'">
            ★
          </span>
        </div>
        <span class="text-sm font-medium text-gray-700">{{ rating }}</span>
        <span class="text-sm text-gray-500">({{ reviews }} avaliações)</span>
      </div>

      <!-- Price -->
      <div class="mb-6 flex-grow">
        <span class="text-3xl font-bold text-gray-900">
          ${{ price.toFixed(2) }}
        </span>
      </div>

      <!-- Buy Button -->
      <button class="w-full py-3 px-4 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-lg transition transform hover:scale-105">
        Comprar Agora
      </button>

      <!-- Add to Cart -->
      <button class="w-full mt-2 py-2 px-4 border border-gray-300 text-gray-700 font-medium rounded-lg hover:bg-gray-50 transition">
        Adicionar ao Carrinho
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  id: number
  name: string
  price: number
  image: string
  description: string
  rating: number
  reviews: number
}>()
</script>
