<template>
  <div class="bg-white border border-gray-200/80 shadow-paper rounded-xl overflow-hidden t-interactive">
    <div v-if="$slots.header" class="px-6 py-4 border-b border-gray-100 bg-gray-50/40">
      <slot name="header"></slot>
    </div>
    <div class="p-6">
      <slot></slot>
    </div>
    <div v-if="$slots.footer" class="px-6 py-4 border-t border-gray-100 bg-gray-50/40">
      <slot name="footer"></slot>
    </div>
  </div>
</template>

<script setup lang="ts">
</script>
