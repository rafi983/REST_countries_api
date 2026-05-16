<template>
  <section class="toolbar">
    <input
      :value="searchQuery"
      class="search"
      type="text"
      placeholder="Search by country or capital"
      @input="$emit('update:searchQuery', $event.target.value.trim())"
    >
    <select
      :value="selectedRegion"
      class="region-select"
      @change="$emit('update:selectedRegion', $event.target.value)"
    >
      <option value="All">All Regions</option>
      <option v-for="region in regions" :key="region" :value="region">
        {{ region }}
      </option>
    </select>
  </section>
</template>

<script>
export default {
  name: 'FilterBar',
  props: {
    searchQuery: {
      type: String,
      required: true
    },
    selectedRegion: {
      type: String,
      required: true
    },
    regions: {
      type: Array,
      required: true
    }
  },
  emits: ['update:searchQuery', 'update:selectedRegion']
}
</script>
