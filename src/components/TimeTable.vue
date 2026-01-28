<script setup lang="ts" generic="T extends Record<string, unknown>">

type Cols = keyof T & string

const props = defineProps<{
  data: Record<Cols, unknown>[]
  columns: Record<Cols, { title: string }>
}>()
</script>

<template>
  <table>
    <thead>
      <tr>
        <th v-for="[name, col] in Object.entries(columns)" :key="name">
          {{ col.title }}
        </th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="(item, index) in data" :key="index">
        <td v-for="[name, col] in Object.entries(columns)" :key="name">
          <slot :name="`td(${col})`" :item="item" :value="item[name as Cols]">
            {{ item[name as Cols] }}
          </slot>
        </td>
      </tr>
    </tbody>
  </table>
  <div>
    <slot />
  </div>
</template>
<style scoped>
td {
  border: solid black 1px;
}
</style>
