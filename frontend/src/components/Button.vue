<template>
  <button
    :class="[buttonClass, sizeClass, { 'cursor-not-allowed opacity-70': loading || disabled }]"
    :disabled="loading || disabled"
    class="inline-flex items-center justify-center font-semibold rounded-lg shadow-xs hover:shadow-sm focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-paper-primary/50 focus-visible:ring-offset-1 active:scale-[0.98] disabled:active:scale-100 disabled:shadow-none t-interactive"
  >
    <span v-if="$slots.icon" class="mr-2 inline-flex items-center shrink-0">
      <slot name="icon"></slot>
    </span>
    <slot></slot>
  </button>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const props = defineProps({
  variant: {
    type: String,
    default: 'primary',
  },
  size: {
    type: String,
    default: 'md',
  },
  disabled: {
    type: Boolean,
    default: false,
  },
  loading: {
    type: Boolean,
    default: false,
  },
});

const sizeClass = computed(() => {
  switch (props.size) {
    case 'sm':
      return 'py-1.5 px-2.5 text-xs';
    case 'lg':
      return 'py-2.5 px-5 text-base';
    default:
      return 'py-2 px-4 text-sm';
  }
});

const buttonClass = computed(() => {
  if (props.disabled || props.loading) {
    return 'bg-paper-disabled text-slate-600';
  }
  switch (props.variant) {
    case 'primary':
      return 'bg-paper-primary hover:bg-paper-primary-hover text-white';
    case 'info':
      return 'bg-paper-info hover:bg-paper-info-hover text-white';
    case 'success':
      return 'bg-paper-success hover:bg-paper-success-hover text-white';
    case 'warning':
      return 'bg-paper-warning hover:bg-paper-warning-hover text-white';
    case 'danger':
      return 'bg-paper-danger hover:bg-paper-danger-hover text-white';
    case 'secondary':
    default:
      return 'bg-paper-default hover:bg-paper-default-hover text-white';
  }
});
</script>
