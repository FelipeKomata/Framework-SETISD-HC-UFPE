<template>
  <component :is="layout">
    <router-view v-slot="{ Component }">
      <Transition name="t-page" mode="out-in">
        <component :is="Component" />
      </Transition>
    </router-view>
  </component>
</template>

<script setup lang="ts">
import { useRoute } from 'vue-router';
import { onMounted, computed } from 'vue';
import { useAuthStore } from './stores/auth';
import DefaultLayout from './layouts/DefaultLayout.vue';
import LoginLayout from './layouts/LoginLayout.vue';

const route = useRoute();

const layout = computed(() => {
  return route.meta.layout === 'LoginLayout' ? LoginLayout : DefaultLayout;
});

const authStore = useAuthStore();
onMounted(async () => {
  await authStore.initializeAuth();
});
</script>
