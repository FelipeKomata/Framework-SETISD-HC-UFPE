<template>
  <div class="min-h-screen flex items-center justify-center bg-paper-sidebar p-4">
    <router-view v-slot="{ Component }">
      <Transition name="t-page" mode="out-in">
        <component :is="Component" />
      </Transition>
    </router-view>
  </div>
</template>
