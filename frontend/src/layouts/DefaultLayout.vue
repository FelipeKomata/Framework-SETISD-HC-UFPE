<template>
  <div class="relative h-screen overflow-hidden flex flex-col md:flex-row">
    <!-- Mobile Menu Header -->
    <div class="bg-paper-sidebar text-slate-100 flex justify-between items-center md:hidden shrink-0 border-b border-white/10">
      <router-link to="/" class="block p-4 text-white font-bold tracking-tight focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/40">
        {{ SYSTEM_TITLE }}
      </router-link>
      <button
        type="button"
        aria-label="Abrir menu"
        @click="sidebarOpen = !sidebarOpen"
        class="p-4 focus-visible:outline-none focus-visible:bg-paper-active-link t-interactive active:scale-95"
      >
        <Bars3Icon class="h-6 w-6" />
      </button>
    </div>

    <!-- Mobile Backdrop -->
    <Transition name="t-backdrop">
      <div
        v-if="sidebarOpen"
        @click="sidebarOpen = false"
        class="fixed inset-0 bg-gray-900/50 backdrop-blur-xs z-10 md:hidden"
      ></div>
    </Transition>

    <!-- Sidebar (Expansível / Recolhível) -->
    <aside
      :class="[
        sidebarOpen ? 'translate-x-0' : '-translate-x-full',
        isCollapsed ? 'md:w-20' : 'md:w-64'
      ]"
      class="bg-paper-sidebar text-slate-100 pt-7 pb-3 px-2.5 absolute inset-y-0 left-0 w-64 transform md:relative md:translate-x-0 t-sidebar-motion z-20 h-full shrink-0 flex flex-col justify-between shadow-lg md:shadow-none"
    >
      <div>
        <!-- Clique em "FilaHC" recolhe/expande a barra lateral -->
        <button
          type="button"
          @click="toggleSidebar"
          title="Clique para recolher / expandir o menu"
          :class="isCollapsed ? 'justify-center px-2' : 'px-3'"
          class="w-full cursor-pointer text-white flex items-center space-x-3 mb-6 hover:opacity-90 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/30 rounded-lg py-1.5 t-interactive group text-left"
        >
          <CubeTransparentIcon class="h-8 w-8 shrink-0 group-hover:scale-105 t-interactive" />
          <span v-if="!isCollapsed" class="text-xl font-extrabold leading-snug break-words select-none truncate">
            {{ SYSTEM_TITLE }}
          </span>
        </button>

        <div class="px-2 my-4">
          <div class="border-t border-white/15"></div>
        </div>

        <!-- Links de Navegação -->
        <nav class="space-y-1.5">
          <router-link
            to="/"
            :title="isCollapsed ? 'Início' : ''"
            :class="[isCollapsed ? 'justify-center px-2' : 'px-3.5']"
            class="flex items-center space-x-3 py-2.5 rounded-lg t-interactive hover:bg-paper-active-link/80 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/30 active:scale-[0.99]"
          >
            <HomeIcon class="h-5 w-5 shrink-0" />
            <span v-if="!isCollapsed" class="truncate text-sm font-medium">Início</span>
          </router-link>

          <router-link
            to="/componentes"
            :title="isCollapsed ? 'Componentes' : ''"
            :class="[isCollapsed ? 'justify-center px-2' : 'px-3.5']"
            class="flex items-center space-x-3 py-2.5 rounded-lg t-interactive hover:bg-paper-active-link/80 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/30 active:scale-[0.99]"
          >
            <CubeIcon class="h-5 w-5 shrink-0" />
            <span v-if="!isCollapsed" class="truncate text-sm font-medium">Componentes</span>
          </router-link>

          <router-link
            v-if="authStore.isAuthenticated"
            to="/exemplo"
            :title="isCollapsed ? 'Exemplo' : ''"
            :class="[isCollapsed ? 'justify-center px-2' : 'px-3.5']"
            class="flex items-center space-x-3 py-2.5 rounded-lg t-interactive hover:bg-paper-active-link/80 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/30 active:scale-[0.99]"
          >
            <DocumentTextIcon class="h-5 w-5 shrink-0" />
            <span v-if="!isCollapsed" class="truncate text-sm font-medium">Exemplo</span>
          </router-link>

          <router-link
            v-if="authStore.isAuthenticated"
            to="/configuracoes"
            :title="isCollapsed ? 'Configurações' : ''"
            :class="[isCollapsed ? 'justify-center px-2' : 'px-3.5']"
            class="flex items-center space-x-3 py-2.5 rounded-lg t-interactive hover:bg-paper-active-link/80 hover:text-white focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/30 active:scale-[0.99]"
          >
            <Cog6ToothIcon class="h-5 w-5 shrink-0" />
            <span v-if="!isCollapsed" class="truncate text-sm font-medium">Configurações</span>
          </router-link>
        </nav>
      </div>

      <!-- Rodapé de Versão da Sidebar -->
      <div v-if="!isCollapsed" class="px-3.5 pt-3 pb-1 border-t border-white/15 text-xs text-slate-300 mt-auto truncate t-interactive">
        <p class="font-semibold text-white truncate">{{ APP_NAME }}</p>
        <p class="text-[11px] text-slate-300 truncate">Versão {{ APP_VERSION }} | HC-UFPE</p>
      </div>
      <div v-else class="px-2 pt-3 pb-1 border-t border-white/15 text-[10px] text-center text-slate-300 mt-auto">
        v{{ APP_VERSION }}
      </div>
    </aside>

    <!-- Content -->
    <div class="flex-1 flex flex-col bg-paper-bg overflow-y-auto h-full">
      <header class="flex justify-between items-center px-6 py-4 bg-white/90 backdrop-blur-md border-b border-slate-200/80 sticky top-0 z-10">
        <div>
          <h1 class="text-xl md:text-2xl font-semibold text-paper-text tracking-tight">{{ $route.name }}</h1>
        </div>
        <div>
          <router-link v-if="!authStore.isAuthenticated" to="/login">
            <Button variant="primary">
              <template #icon>
                <ArrowRightOnRectangleIcon class="h-5 w-5" />
              </template>
              Login
            </Button>
          </router-link>
          <ProfileDropdown v-else />
        </div>
      </header>
      <main class="flex-1">
        <div class="container py-6 md:py-8">
          <router-view v-slot="{ Component }">
            <Transition name="t-page" mode="out-in">
              <component :is="Component" />
            </Transition>
          </router-view>
        </div>
      </main>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, watch } from 'vue';
import { useRoute } from 'vue-router';
import {
  HomeIcon,
  CubeIcon,
  DocumentTextIcon,
  Cog6ToothIcon,
  CubeTransparentIcon,
  Bars3Icon,
  ArrowRightOnRectangleIcon,
} from '@heroicons/vue/24/outline';
import ProfileDropdown from '../components/ProfileDropdown.vue';
import Button from '../components/Button.vue';
import { useAuthStore } from '../stores/auth';
import { APP_VERSION, APP_NAME, SYSTEM_TITLE } from '../config/version';

const sidebarOpen = ref(false);
const isCollapsed = ref(false);

const route = useRoute();
const authStore = useAuthStore();

const toggleSidebar = () => {
  isCollapsed.value = !isCollapsed.value;
};

// Close mobile sidebar on route change
watch(() => route.path, () => {
  sidebarOpen.value = false;
});
</script>
