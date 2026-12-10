<template>
  <div class="space-y-6">
    <Card>
      <template #header>
        <div class="flex items-center space-x-3">
          <HomeIcon class="h-7 w-7 text-paper-text" />
          <h1 class="text-2xl font-bold text-paper-text">Página Inicial</h1>
        </div>
      </template>
      <div class="space-y-4">
        <p class="text-slate-700 leading-relaxed">
          Bem-vindo ao <strong>FilaHC</strong>! Esta é a página inicial padrão do seu novo sistema.
        </p>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 pt-2">
          <!-- Card Clicável Componentes -->
          <router-link to="/componentes" class="p-5 bg-slate-50/80 hover:bg-white border border-slate-200 hover:border-paper-primary/40 rounded-xl space-y-1.5 hover:shadow-md hover:-translate-y-0.5 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-paper-primary/40 t-interactive group block">
            <h3 class="font-bold text-paper-text group-hover:text-paper-primary flex items-center gap-2">
              <CubeIcon class="h-5 w-5 text-paper-primary group-hover:text-paper-primary-hover t-interactive" />
              Componentes
            </h3>
            <p class="text-xs text-slate-600 leading-relaxed">Acesse o menu <strong>Componentes</strong> para visualizar botões, modais, cards e formulários reusáveis.</p>
          </router-link>

          <!-- Card Clicável Exemplo -->
          <router-link to="/exemplo" class="p-5 bg-slate-50/80 hover:bg-white border border-slate-200 hover:border-paper-primary/40 rounded-xl space-y-1.5 hover:shadow-md hover:-translate-y-0.5 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-paper-primary/40 t-interactive group block">
            <h3 class="font-bold text-paper-text group-hover:text-paper-primary flex items-center gap-2">
              <DocumentTextIcon class="h-5 w-5 text-paper-primary group-hover:text-paper-primary-hover t-interactive" />
              Exemplo
            </h3>
            <p class="text-xs text-slate-600 leading-relaxed">Acesse o menu <strong>Exemplo</strong> para ver uma demonstração de consulta de dados via PostgreSQL ou CSV.</p>
          </router-link>

          <!-- Card Clicável Configurações -->
          <router-link to="/configuracoes" class="p-5 bg-slate-50/80 hover:bg-white border border-slate-200 hover:border-paper-primary/40 rounded-xl space-y-1.5 hover:shadow-md hover:-translate-y-0.5 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-paper-primary/40 t-interactive group block">
            <h3 class="font-bold text-paper-text group-hover:text-paper-primary flex items-center gap-2">
              <Cog6ToothIcon class="h-5 w-5 text-paper-primary group-hover:text-paper-primary-hover t-interactive" />
              Configurações
            </h3>
            <p class="text-xs text-slate-600 leading-relaxed">Acesse <strong>Configurações</strong> para gerenciar o perfil do usuário, grupos de acesso e informações do sistema.</p>
          </router-link>
        </div>
      </div>
    </Card>
  </div>
</template>

<script setup lang="ts">
import Card from '../components/Card.vue';
import { HomeIcon, CubeIcon, DocumentTextIcon, Cog6ToothIcon } from '@heroicons/vue/24/outline';
</script>
