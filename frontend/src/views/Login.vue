<template>
  <div class="w-full max-w-md">
    <Card>
      <template #header>
        <h1 class="text-xl font-bold text-center text-paper-text">Login</h1>
      </template>
      <form @submit.prevent="handleLogin" class="space-y-4">
        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-1.5" for="username">
            Usuário
          </label>
          <input v-model="username" class="form-control" id="username" type="text" placeholder="E.g., EBSERHNET\\user">
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700 mb-1.5" for="password">
            Senha
          </label>
          <div class="relative">
            <input v-model="password" class="form-control pr-10" id="password" :type="passwordFieldType" placeholder="******************">
            <button
              type="button"
              @click="togglePasswordVisibility"
              aria-label="Mostrar ou ocultar senha"
              class="absolute inset-y-0 right-0 px-3 flex items-center text-slate-500 hover:text-paper-primary focus-visible:outline-none focus-visible:text-paper-primary t-interactive"
            >
              <component :is="passwordFieldType === 'password' ? EyeIcon : EyeSlashIcon" class="h-5 w-5" />
            </button>
          </div>
        </div>
        <div class="pt-1">
          <label class="inline-flex items-center cursor-pointer select-none">
            <input type="checkbox" v-model="rememberMe" class="form-checkbox h-4 w-4 rounded border-slate-300 text-paper-primary focus:ring-paper-primary/40 t-interactive">
            <span class="ml-2 text-sm text-slate-700">Lembrar de mim</span>
          </label>
        </div>
        <div class="flex items-center justify-center space-x-3 pt-2">
          <Button type="button" variant="secondary" @click="clearForm" class="w-1/2">
            <template #icon>
              <XCircleIcon class="h-5 w-5" />
            </template>
            Limpar
          </Button>
          <Button type="submit" variant="primary" :disabled="loading" class="w-1/2">
            <template #icon>
              <ArrowRightOnRectangleIcon class="h-5 w-5" />
            </template>
            Entrar
          </Button>
        </div>
      </form>
    </Card>
    <Transition name="t-panel">
      <div v-if="error" class="mt-4 bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded-xl relative shadow-xs" role="alert">
        <strong class="font-bold">Erro: </strong>
        <span class="block sm:inline">{{ error }}</span>
      </div>
    </Transition>

    <!-- Rodapé de Versão -->
    <div class="mt-6 text-center text-xs text-slate-300 space-y-1">
      <p class="font-semibold text-slate-100">{{ HOSPITAL_NAME }}</p>
      <p class="text-slate-300">{{ DEPARTMENT_NAME }} | Versão {{ APP_VERSION }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { useRouter } from 'vue-router';
import { useAuthStore } from '../stores/auth';
import Card from '../components/Card.vue';
import Button from '../components/Button.vue';
import { ArrowRightOnRectangleIcon, EyeIcon, EyeSlashIcon, XCircleIcon } from '@heroicons/vue/24/outline';
import { APP_VERSION, HOSPITAL_NAME, DEPARTMENT_NAME } from '../config/version';

const username = ref('');
const password = ref('');
const rememberMe = ref(false);
const error = ref('');
const loading = ref(false);
const passwordVisible = ref(false);

const router = useRouter();
const authStore = useAuthStore();

const passwordFieldType = computed(() => passwordVisible.value ? 'text' : 'password');

const togglePasswordVisibility = () => {
  passwordVisible.value = !passwordVisible.value;
};

const clearForm = () => {
  username.value = '';
  password.value = '';
  rememberMe.value = false;
  error.value = '';
};

const handleLogin = async () => {
  loading.value = true;
  error.value = '';
  try {
    await authStore.login(username.value, password.value, rememberMe.value);
    await router.push('/');
  } catch (e: any) {
    error.value = e.response?.data?.detail || e.message || 'An unknown error occurred';
  } finally {
    loading.value = false;
  }
};
</script>
