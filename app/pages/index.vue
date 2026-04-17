<template>
  <div class="min-h-screen bg-white">
    <!-- Header -->
    <Header />

    <!-- Hero Section -->
    <section class="pt-24 pb-12 px-4 sm:px-6 lg:px-8 text-center">
      <div class="max-w-3xl mx-auto">
        <h1 class="text-5xl sm:text-6xl font-bold text-gray-900 mb-6 leading-tight">
          Alce voo com o <span class="text-blue-600">Nuxt 4</span>
        </h1>
        <p class="text-xl text-gray-600 mb-8">
          Escolha o plano perfeito para suas necessidades. Comece gratuitamente, escale quando precisar.
        </p>
      </div>
    </section>

    <!-- Pricing Plans Section -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gray-50">
      <div class="max-w-7xl mx-auto">
        <h2 class="text-3xl font-bold text-gray-900 text-center mb-12">Planos de preços</h2>
        
        <div class="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <!-- Free Plan -->
          <PricingCard
            name="Free"
            price="$0"
            currency="USD"
            description="Uma maneira rápida de começar a usar Nuxt 4."
            buttonText="Começar a usar"
            buttonStyle="ghost"
            :features="[
              '2.000 conclusões por mês',
              'Acesso ao suporte comunitário',
              'Documentação completa',
              'Templates básicos',
              'Sem necessidade de cartão de crédito'
            ]"
            :popular="false"
          />

          <!-- Pro Plan -->
          <PricingCard
            name="Pro"
            price="$10"
            currency="USD/mês"
            description="Acelere seus fluxos de trabalho com recursos profissionais."
            buttonText="Começar a usar"
            buttonStyle="primary"
            :features="[
              'Tudo do Free e:',
              'Sugestões ilimitadas de código',
              'Code review assistido',
              'Prioridade de suporte',
              'Integrações avançadas',
              'Análise de performance'
            ]"
            :popular="true"
          />

          <!-- Pro+ Plan -->
          <PricingCard
            name="Pro+"
            price="$39"
            currency="USD/mês"
            description="Dimensione com recursos enterprise e suporte dedicado."
            buttonText="Começar a usar"
            buttonStyle="ghost"
            :features="[
              'Tudo do Pro e:',
              'SSO e controle de acesso',
              'Análise avançada',
              'Suporte 24/7 dedicado',
              'Custom integrations',
              'SLA garantido'
            ]"
            :popular="false"
          />
        </div>
      </div>
    </section>

    <!-- Platforms Section -->
    <section class="py-16 px-4 sm:px-6 lg:px-8">
      <div class="max-w-6xl mx-auto">
        <h2 class="text-3xl font-bold text-gray-900 text-center mb-12">
          Comece a usar o Nuxt 4 em suas plataformas favoritas
        </h2>
        
        <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-6">
          <PlatformButton label="Visual Studio Code" icon="💻" />
          <PlatformButton label="Visual Studio" icon="🔧" />
          <PlatformButton label="WebStorm" icon="⚡" />
          <PlatformButton label="Sublime Text" icon="✨" />
          <PlatformButton label="Vim/Neovim" icon="📝" />
          <PlatformButton label="Atom" icon="🚀" />
          <PlatformButton label="Emacs" icon="🎯" />
          <PlatformButton label="Eclipse" icon="🌟" />
        </div>
      </div>
    </section>

    <!-- CTA Section -->
    <section class="py-16 px-4 sm:px-6 lg:px-8 bg-gradient-to-r from-blue-600 to-blue-700">
      <div class="max-w-3xl mx-auto text-center">
        <h2 class="text-3xl font-bold text-white mb-4">Pronto para começar?</h2>
        <p class="text-lg text-blue-100 mb-8">
          Junte-se a milhares de desenvolvedores usando Nuxt 4 para criar aplicações web modernas.
        </p>
        <button class="px-8 py-3 bg-white text-blue-600 font-semibold rounded-lg hover:bg-gray-100 transition transform hover:scale-105">
          Criar Conta Gratuita
        </button>
      </div>
    </section>

    <!-- Footer -->
    <Footer />
  </div>
</template>

<script setup lang="ts">
// Componentes são auto-importados no Nuxt 4
</script>
