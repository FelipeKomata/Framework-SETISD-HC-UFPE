<template>
  <teleport to="body">
    <!-- Overlay com Blur -->
    <Transition name="t-backdrop">
      <div
        v-if="show"
        class="fixed inset-0 bg-gray-900/55 backdrop-blur-sm z-40"
        @click="close"
      ></div>
    </Transition>

    <!-- Container do Modal -->
    <Transition name="t-modal">
      <div
        v-if="show"
        class="fixed inset-0 z-50 flex items-center justify-center p-4 sm:p-6 pointer-events-none"
        role="dialog"
        aria-modal="true"
      >
        <div
          class="bg-white rounded-2xl shadow-2xl border border-gray-200/80 w-full max-w-lg overflow-hidden pointer-events-auto"
          @click.stop
        >
          <!-- Header -->
          <div class="px-6 py-4 border-b border-gray-100 flex justify-between items-center bg-gray-50/60">
            <h2 class="text-lg font-bold text-gray-800">
              <slot name="header">Título do Modal</slot>
            </h2>
            <button
              type="button"
              aria-label="Fechar"
              @click="close"
              class="p-1.5 rounded-full text-gray-400 hover:text-gray-600 hover:bg-gray-100 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-paper-primary/40 t-interactive active:scale-95"
            >
              <XMarkIcon class="h-5 w-5" />
            </button>
          </div>

          <!-- Body -->
          <div class="px-6 py-5 text-gray-600 leading-relaxed">
            <slot></slot>
          </div>

          <!-- Footer -->
          <div v-if="$slots.footer" class="px-6 py-4 border-t border-gray-100 bg-gray-50/60 flex justify-end space-x-3">
            <slot name="footer"></slot>
          </div>
        </div>
      </div>
    </Transition>
  </teleport>
</template>

<script setup lang="ts">
import { onMounted, onUnmounted, watch } from 'vue';
import { XMarkIcon } from '@heroicons/vue/24/outline';

const props = defineProps({
  show: { type: Boolean, default: false },
});

const emit = defineEmits(['close']);
const close = () => emit('close');

// Bloqueia o scroll do corpo quando o modal abre
watch(() => props.show, (newVal) => {
  if (newVal) {
    document.body.style.overflow = 'hidden';
  } else {
    document.body.style.overflow = '';
  }
});

const handleEscape = (e: KeyboardEvent) => {
  if (e.key === 'Escape' && props.show) close();
};

onMounted(() => document.addEventListener('keydown', handleEscape));
onUnmounted(() => {
  document.removeEventListener('keydown', handleEscape);
  document.body.style.overflow = '';
});
</script>
