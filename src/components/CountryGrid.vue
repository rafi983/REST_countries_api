<template>
  <section class="grid" aria-live="polite">
    <article
      v-for="country in countries"
      :key="country.cca3"
      class="card"
      @click="$emit('select-country', country)"
    >
      <img :src="country.flags?.svg || country.flags?.png" :alt="`Flag of ${country.name.common}`">
      <div class="card-body">
        <h2>{{ country.name.common }}</h2>
        <p><span>Population:</span> {{ formatPopulation(country.population) }}</p>
        <p><span>Region:</span> {{ country.region || 'Unknown' }}</p>
        <p><span>Capital:</span> {{ country.capital?.[0] || 'N/A' }}</p>
      </div>
    </article>
  </section>
</template>

<script>
export default {
  name: 'CountryGrid',
  props: {
    countries: {
      type: Array,
      required: true
    },
    formatPopulation: {
      type: Function,
      required: true
    }
  },
  emits: ['select-country']
}
</script>
