<template>
  <section class="details">
    <button class="back" @click="$emit('close')">Back</button>
    <div class="details-grid">
      <img
        class="details-flag"
        :src="country.flags?.svg || country.flags?.png"
        :alt="`Flag of ${country.name.common}`"
      >
      <div>
        <h3>{{ country.name.common }}</h3>
        <div class="meta">
          <p><span>Native Name:</span> {{ nativeName(country) }}</p>
          <p><span>Sub Region:</span> {{ country.subregion || 'N/A' }}</p>
          <p><span>Top Level Domain:</span> {{ country.tld?.join(', ') || 'N/A' }}</p>
          <p><span>Population:</span> {{ formatPopulation(country.population) }}</p>
          <p><span>Region:</span> {{ country.region || 'Unknown' }}</p>
          <p><span>Capital:</span> {{ country.capital?.[0] || 'N/A' }}</p>
          <p><span>Currencies:</span> {{ currencyNames(country) }}</p>
          <p><span>Languages:</span> {{ languageNames(country) }}</p>
        </div>

        <div class="borders" v-if="country.borders?.length">
          <span>Border Countries:</span>
          <button
            v-for="code in country.borders"
            :key="code"
            @click="$emit('open-border-code', code)"
          >
            {{ countryNameByCode(code) }}
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'CountryDetails',
  props: {
    country: {
      type: Object,
      required: true
    },
    formatPopulation: {
      type: Function,
      required: true
    },
    nativeName: {
      type: Function,
      required: true
    },
    currencyNames: {
      type: Function,
      required: true
    },
    languageNames: {
      type: Function,
      required: true
    },
    countryNameByCode: {
      type: Function,
      required: true
    }
  },
  emits: ['close', 'open-border-code']
}
</script>
