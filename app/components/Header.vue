<template>
  <header class="fixed top-0 w-full bg-white border-b border-gray-200 z-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16">
        <!-- Logo -->
        <div class="flex-shrink-0">
          <a href="#" class="text-2xl font-bold text-blue-600">
            Nuxt 4
          </a>
        </div>

        <!-- Navigation -->
        <nav class="hidden md:flex space-x-8">
          <a href="#" class="text-gray-700 hover:text-blue-600 font-medium transition">Planos</a>
          <a href="#" class="text-gray-700 hover:text-blue-600 font-medium transition">Documentação</a>
          <a href="#" class="text-gray-700 hover:text-blue-600 font-medium transition">Comunidade</a>
          <a href="#" class="text-gray-700 hover:text-blue-600 font-medium transition">Sobre</a>
        </nav>

        <!-- CTA Button -->
        <div class="hidden md:flex items-center space-x-4">
          <a href="#" class="text-gray-700 hover:text-blue-600 font-medium transition">Entrar</a>
          <button class="px-6 py-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-lg transition">
            Começar
          </button>
        </div>

        <!-- Mobile Menu Button -->
        <div class="md:hidden">
          <button class="p-2 rounded-md text-gray-600 hover:text-gray-900 hover:bg-gray-100">
            ☰
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Spacer para padding top do conteúdo -->
  <div class="h-16"></div>
</template>

<script setup lang="ts">
// Header logic here
</script>
