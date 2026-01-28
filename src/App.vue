<script setup lang="ts">
import { ref, computed } from 'vue'
import TimeTable from './components/TimeTable.vue'

const mode = ref('lte')
const limit = ref(15)
const value = ref(20)

const limitField = computed(() => (mode.value === 'lte' ? 'min' : 'max'))

const data = ref([
  { from: 'Kharkiv', to: 'Kyiv', price: 17500 },
  { from: 'Kyiv', to: 'Zhytomir', price: 27500 },
  { from: 'Kharkiv', to: 'Zhytomir', price: 7500 },
  { from: 'Kharkiv', to: 'Dnypro', price: 500 },
]) 

const columns = {
  from: {
    title: 'Откуда',
  },
  to: {
    title: 'Куда',
  },
  price: {
    title: 'Цена',
  },
} as const
</script>

<template>
  {{ mode }} {{ limit }}
  <select v-model="mode">
    <option value="lte">меньше или равно чем</option>
    <option value="gte">больше или равно чем</option>
  </select>
  <input type="number" value="15" v-model="limit" />
  <hr />
  Целевое значение:
  <input type="number" v-model="value" :[limitField]="limit" />
  <hr />
  <time-table :data="data" :columns="columns">
    <template #td(price)="{ value }">
      {{ Math.floor(value / 100) }}.<span class="cents">{{ value % 100 }}</span>
    </template>
  </time-table>
  <hr />
</template>
<style scoped>
.cents {
  font-size: 50%;
  color: gray;
}
</style>
