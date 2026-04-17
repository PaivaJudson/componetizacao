<template>
  <div class="min-h-screen bg-white">
    <!-- Header com padding para fixed nav -->
    <div class="h-16"></div>

    <!-- Hero Section -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gradient-to-r from-blue-50 to-indigo-50 border-b border-gray-200">
      <div class="max-w-7xl mx-auto">
        <h1 class="text-4xl sm:text-5xl font-bold text-gray-900 mb-4">Nossos Produtos</h1>
        <p class="text-xl text-gray-600">Descubra uma seleção premium de produtos carefully curated para você.</p>
      </div>
    </section>

    <!-- Filters Section -->
    <section class="py-8 px-4 sm:px-6 lg:px-8 border-b border-gray-200">
      <div class="max-w-7xl mx-auto flex items-center justify-between flex-wrap gap-4">
        <div class="flex items-center gap-4">
          <button class="px-4 py-2 bg-blue-600 text-white rounded-lg font-medium hover:bg-blue-700 transition">
            Todos
          </button>
          <button class="px-4 py-2 border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50 transition">
            Eletrônicos
          </button>
          <button class="px-4 py-2 border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50 transition">
            Acessórios
          </button>
          <button class="px-4 py-2 border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50 transition">
            Software
          </button>
        </div>
        
        <div class="flex items-center gap-2">
          <label for="sort" class="text-gray-700 font-medium">Ordenar por:</label>
          <select id="sort" class="px-4 py-2 border border-gray-300 rounded-lg hover:border-gray-400">
            <option>Relevância</option>
            <option>Menor Preço</option>
            <option>Maior Preço</option>
            <option>Mais Popular</option>
          </select>
        </div>
      </div>
    </section>

    <!-- Products Grid -->
    <section class="py-16 px-4 sm:px-6 lg:px-8">
      <div class="max-w-7xl mx-auto">
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <ProductCard
            v-for="product in products"
            :key="product.id"
            :id="product.id"
            :name="product.name"
            :price="product.price"
            :image="product.image"
            :description="product.description"
            :rating="product.rating"
            :reviews="product.reviews"
          />
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gradient-to-r from-blue-600 to-indigo-600">
      <div class="max-w-3xl mx-auto text-center">
        <h2 class="text-3xl font-bold text-white mb-4">Não encontrou o que procura?</h2>
        <p class="text-lg text-blue-100 mb-8">
          Explore nossa coleção completa ou entre em contato com nosso time de vendas.
        </p>
        <div class="flex flex-col sm:flex-row gap-4 justify-center">
          <button class="px-8 py-3 bg-white text-blue-600 font-semibold rounded-lg hover:bg-gray-100 transition">
            Ver Tudo
          </button>
          <button class="px-8 py-3 border-2 border-white text-white font-semibold rounded-lg hover:bg-blue-700 transition">
            Falar com Vendedor
          </button>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <Footer />
  </div>
</template>

<script setup lang="ts">
const products = [
  {
    id: 1,
    name: 'MacBook Pro 16"',
    price: 3499.99,
    description: 'Laptop profissional com M4 Pro chip',
    image: '💻',
    rating: 4.9,
    reviews: 328
  },
  {
    id: 2,
    name: 'iPad Air',
    price: 1299.99,
    description: 'Tablet premium com Apple M2',
    image: '📱',
    rating: 4.7,
    reviews: 542
  },
  {
    id: 3,
    name: 'AirPods Pro',
    price: 499.99,
    description: 'Fones de ouvido com cancelamento ativo',
    image: '🎧',
    rating: 4.8,
    reviews: 1204
  },
  {
    id: 4,
    name: 'Apple Watch Series 10',
    price: 799.99,
    description: 'Relógio inteligente com fitness tracking',
    image: '⌚',
    rating: 4.6,
    reviews: 856
  },
  {
    id: 5,
    name: 'Magic Keyboard',
    price: 349.99,
    description: 'Teclado sem fio recarregável',
    image: '⌨️',
    rating: 4.5,
    reviews: 423
  },
  {
    id: 6,
    name: 'Magic Mouse',
    price: 249.99,
    description: 'Mouse sem fio com gesto multi-touch',
    image: '🖱️',
    rating: 4.4,
    reviews: 312
  },
  {
    id: 7,
    name: 'Studio Display',
    price: 4999.99,
    description: 'Monitor 5K com suporte Studio',
    image: '🖥️',
    rating: 4.9,
    reviews: 189
  },
  {
    id: 8,
    name: 'Mac Studio',
    price: 5999.99,
    description: 'Computador de desktop ultra poderoso',
    image: '🎬',
    rating: 4.8,
    reviews: 267
  }
];
</script>
