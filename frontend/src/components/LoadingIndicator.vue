<template>
  <Transition name="t-backdrop">
    <div
      v-if="isLoading"
      class="fixed inset-0 bg-gray-900/50 backdrop-blur-xs z-50 flex items-center justify-center"
      role="status"
      aria-live="polite"
      aria-label="Carregando"
    >
      <div class="bg-white/95 p-5 rounded-2xl shadow-xl border border-gray-200/80 flex items-center justify-center">
        <div class="animate-spin rounded-full h-10 w-10 border-4 border-gray-200 border-t-paper-primary"></div>
      </div>
    </div>
  </Transition>
</template>

<script setup lang="ts">
import { useUiStore } from '../stores/ui';
import { storeToRefs } from 'pinia';

const uiStore = useUiStore();
const { isLoading } = storeToRefs(uiStore);
</script>
