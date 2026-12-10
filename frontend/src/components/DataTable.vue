<template>
  <div class="w-full overflow-x-auto rounded-xl border border-gray-200/80 shadow-paper bg-white">
    <table class="w-full whitespace-nowrap">
      <thead>
        <tr class="text-xs font-semibold tracking-wider text-left text-gray-500 uppercase border-b border-gray-200 bg-gray-50/80">
          <th v-for="header in headers" :key="header.value" class="px-5 py-3.5">{{ header.text }}</th>
          <th v-if="$slots.actions" class="px-5 py-3.5 text-right">Ações</th>
        </tr>
      </thead>
      <tbody class="bg-white divide-y divide-gray-100">
        <tr
          v-for="item in items"
          :key="item.id"
          class="text-gray-700 hover:bg-gray-50/90 t-interactive"
        >
          <td v-for="header in headers" :key="header.value" class="px-5 py-3.5 text-sm">
            {{ item[header.value] }}
          </td>
          <td v-if="$slots.actions" class="px-5 py-3.5 text-sm">
            <div class="flex justify-end">
              <slot name="actions" :item="item"></slot>
            </div>
          </td>
        </tr>
        <tr v-if="items.length === 0">
          <td :colspan="headers.length + ($slots.actions ? 1 : 0)" class="px-6 py-8 text-center text-sm text-gray-500">
            Nenhum dado encontrado.
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup lang="ts">
interface Header {
  text: string;
  value: string;
}

interface Item {
  id: number | string;
  [key: string]: any;
}

defineProps({
  headers: {
    type: Array as () => Header[],
    required: true,
  },
  items: {
    type: Array as () => Item[],
    required: true,
  },
});
</script>
