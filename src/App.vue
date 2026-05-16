<template>
  <div :class="['page', { 'theme-dark': isDark }]">
    <app-header :is-dark="isDark" @toggle-theme="toggleTheme" />

    <filter-bar
      v-if="!selectedCountry"
      :search-query="searchQuery"
      :selected-region="selectedRegion"
      :regions="regions"
      @update:search-query="searchQuery = $event"
      @update:selected-region="selectedRegion = $event"
    />

    <main>
      <p v-if="loading" class="status">Fetching countries...</p>
      <p v-else-if="error" class="status status-error">{{ error }}</p>

      <country-details
        v-else-if="selectedCountry"
        :country="selectedCountry"
        :format-population="formatPopulation"
        :native-name="nativeName"
        :currency-names="currencyNames"
        :language-names="languageNames"
        :country-name-by-code="countryNameByCode"
        @close="closeDetails"
        @open-border-code="openByBorderCode"
      />

      <template v-else>
        <country-grid
          :countries="paginatedCountries"
          :format-population="formatPopulation"
          @select-country="openDetails"
        />

        <pagination-controls
          v-if="filteredCountries.length"
          :current-page="currentPage"
          :total-pages="totalPages"
          :visible-pages="visiblePages"
          @go-to-page="goToPage"
        />

        <p v-if="filteredCountries.length === 0" class="status">
          No countries match your filters.
        </p>
      </template>
    </main>
  </div>
</template>

<script>
import countriesData from '../data.json'
import AppHeader from './components/AppHeader.vue'
import CountryDetails from './components/CountryDetails.vue'
import CountryGrid from './components/CountryGrid.vue'
import FilterBar from './components/FilterBar.vue'
import PaginationControls from './components/PaginationControls.vue'

export default {
  name: 'App',
  components: {
    AppHeader,
    FilterBar,
    CountryGrid,
    PaginationControls,
    CountryDetails
  },
  data() {
    return {
      countries: [],
      loading: true,
      error: '',
      searchQuery: '',
      selectedRegion: 'All',
      currentPage: 1,
      itemsPerPage: 20,
      selectedCountry: null,
      isDark: false
    }
  },
  computed: {
    regions() {
      return [...new Set(this.countries.map((country) => country.region).filter(Boolean))].sort()
    },
    filteredCountries() {
      const search = this.searchQuery.toLowerCase()

      return this.countries.filter((country) => {
        const inRegion = this.selectedRegion === 'All' || country.region === this.selectedRegion
        const text = `${country.name?.common || ''} ${country.name?.official || ''} ${country.capital?.[0] || ''}`.toLowerCase()
        const inSearch = !search || text.includes(search)
        return inRegion && inSearch
      })
    },
    totalPages() {
      return Math.max(1, Math.ceil(this.filteredCountries.length / this.itemsPerPage))
    },
    paginatedCountries() {
      const start = (this.currentPage - 1) * this.itemsPerPage
      return this.filteredCountries.slice(start, start + this.itemsPerPage)
    },
    visiblePages() {
      const pages = []
      const start = Math.max(1, this.currentPage - 2)
      const end = Math.min(this.totalPages, start + 4)

      for (let page = Math.max(1, end - 4); page <= end; page += 1) {
        pages.push(page)
      }

      return pages
    }
  },
  watch: {
    searchQuery() {
      this.currentPage = 1
    },
    selectedRegion() {
      this.currentPage = 1
    },
    filteredCountries() {
      if (this.currentPage > this.totalPages) {
        this.currentPage = this.totalPages
      }
    }
  },
  mounted() {
    this.isDark = localStorage.getItem('theme') === 'dark'
    this.loadCountries()
  },
  methods: {
    async loadCountries() {
      this.loading = true
      this.error = ''

      try {
        const payload = Array.isArray(countriesData) ? countriesData : []

        if (!payload.length) {
          throw new Error('Local country dataset is empty.')
        }

        this.countries = payload
          .map((country) => this.normalizeCountry(country))
          .filter((country) => country.name?.common)
          .sort((a, b) => a.name.common.localeCompare(b.name.common))
      } catch (err) {
        this.error = err.message || 'Something went wrong while loading data.'
      } finally {
        this.loading = false
      }
    },
    normalizeCountry(country) {
      const name = country.name || {}
      const common = name.common || name.official || country.commonName || country.name || 'Unknown'
      const official = name.official || common
      const normalizedPopulation = this.parsePopulation(country.population)
      const normalizedFlags = this.normalizeFlags(country.flags || country.flag)

      return {
        ...country,
        name: {
          ...name,
          common,
          official
        },
        flags: normalizedFlags,
        population: normalizedPopulation,
        region: country.region || 'Unknown',
        subregion: country.subregion || '',
        capital: Array.isArray(country.capital) ? country.capital : (country.capital ? [country.capital] : []),
        tld: Array.isArray(country.tld)
          ? country.tld
          : (Array.isArray(country.topLevelDomain) ? country.topLevelDomain : (country.tld ? [country.tld] : [])),
        currencies: country.currencies || {},
        languages: country.languages || {},
        borders: country.borders || [],
        nativeName: country.nativeName || '',
        cca3: country.cca3 || country.alpha3Code || country.cca2 || country.alpha2Code || country.cioc || common.slice(0, 3).toUpperCase()
      }
    },
    normalizeFlags(value) {
      if (!value) {
        return {}
      }

      if (typeof value === 'string') {
        return { svg: value, png: value }
      }

      if (Array.isArray(value)) {
        const [first, second] = value
        return { svg: first || second || '', png: second || first || '' }
      }

      if (typeof value === 'object') {
        const svg = value.svg || value[0] || value.png || ''
        const png = value.png || value[1] || value.svg || ''
        return { ...value, svg, png }
      }

      return {}
    },
    parsePopulation(value) {
      if (typeof value === 'number' && Number.isFinite(value)) {
        return value
      }

      if (typeof value === 'string') {
        const digits = value.replace(/[^\d]/g, '')
        return digits ? Number(digits) : 0
      }

      if (value && typeof value === 'object') {
        const fromCommonKeys = value.total || value.count || value.value
        if (typeof fromCommonKeys === 'number' && Number.isFinite(fromCommonKeys)) {
          return fromCommonKeys
        }
      }

      return 0
    },
    toggleTheme() {
      this.isDark = !this.isDark
      localStorage.setItem('theme', this.isDark ? 'dark' : 'light')
    },
    formatPopulation(value) {
      return Number(value || 0).toLocaleString()
    },
    openDetails(country) {
      this.selectedCountry = country
      window.scrollTo({ top: 0, behavior: 'smooth' })
    },
    closeDetails() {
      this.selectedCountry = null
    },
    openByBorderCode(code) {
      const match = this.countries.find((country) => country.cca3 === code)
      if (match) {
        this.openDetails(match)
      }
    },
    goToPage(page) {
      const safePage = Math.min(this.totalPages, Math.max(1, page))
      this.currentPage = safePage
      window.scrollTo({ top: 0, behavior: 'smooth' })
    },
    countryNameByCode(code) {
      return this.countries.find((country) => country.cca3 === code)?.name?.common || code
    },
    nativeName(country) {
      if (country.nativeName) {
        return country.nativeName
      }

      const values = Object.values(country.name?.nativeName || {})
      return values[0]?.common || country.name?.common || 'N/A'
    },
    currencyNames(country) {
      const values = Array.isArray(country.currencies)
        ? country.currencies.map((item) => item?.name || item?.code).filter(Boolean)
        : Object.values(country.currencies || {}).map((item) => item.name)
      return values.length ? values.join(', ') : 'N/A'
    },
    languageNames(country) {
      const values = Array.isArray(country.languages)
        ? country.languages.map((item) => item?.name || item?.nativeName).filter(Boolean)
        : Object.values(country.languages || {})
      return values.length ? values.join(', ') : 'N/A'
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap');

* {
  box-sizing: border-box;
}

body {
  margin: 0;
}

.page {
  --bg: linear-gradient(180deg, #ffffff 0%, #f7fafc 55%, #eef2f6 100%);
  --surface: #ffffff;
  --text: #1f2d33;
  --muted: #5f737e;
  --accent: #0f8b8d;
  --outline: #d3e0e4;
  min-height: 100vh;
  padding: 1.25rem 1.1rem 3rem;
  background: var(--bg);
  color: var(--text);
  font-family: 'Space Grotesk', 'Avenir Next', 'Futura', sans-serif;
}

.theme-dark {
  --bg: radial-gradient(circle at 10% 0%, #203944 0%, #142329 50%, #0f1a20 100%);
  --surface: #1a2a31;
  --text: #e5f4f5;
  --muted: #a2c1c4;
  --accent: #5dd6ca;
  --outline: #2e4a54;
}

.topbar {
  max-width: 1140px;
  margin: 0 auto 1.2rem;
  display: flex;
  gap: 1rem;
  align-items: center;
  justify-content: space-between;
}

h1 {
  margin: 0;
  font-size: clamp(1.3rem, 3vw, 2rem);
  letter-spacing: 0.02em;
}

.theme-toggle,
.region-select,
.back,
.borders button {
  border: 1px solid var(--outline);
  background: var(--surface);
  color: var(--text);
  border-radius: 12px;
  padding: 0.62rem 0.9rem;
  font: inherit;
  cursor: pointer;
}

.toolbar {
  max-width: 1140px;
  margin: 0 auto 1.5rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
  justify-content: space-between;
}

.search {
  flex: 1;
  min-width: 240px;
  border: 1px solid var(--outline);
  background: var(--surface);
  color: var(--text);
  border-radius: 12px;
  padding: 0.72rem 0.9rem;
  font: inherit;
}

.region-select {
  min-width: 180px;
}

.status {
  text-align: center;
  color: var(--muted);
  margin: 2rem 0;
}

.status-error {
  color: #cf3e3e;
}

.pagination {
  max-width: 1140px;
  margin: 1rem auto 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  justify-content: center;
}

.pagination button {
  border: 1px solid var(--outline);
  background: var(--surface);
  color: var(--text);
  border-radius: 10px;
  padding: 0.45rem 0.75rem;
  font: inherit;
  cursor: pointer;
}

.pagination button.active {
  background: var(--accent);
  color: #fff;
  border-color: transparent;
}

.pagination button:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}

.grid {
  max-width: 1140px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 1rem;
}

.card {
  background: var(--surface);
  border: 1px solid var(--outline);
  border-radius: 18px;
  overflow: hidden;
  cursor: pointer;
  transform: translateY(0);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  animation: rise 0.45s ease both;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 14px 24px rgba(8, 40, 45, 0.16);
}

.card img {
  width: 100%;
  aspect-ratio: 16 / 10;
  object-fit: cover;
  display: block;
}

.card-body {
  padding: 1rem;
}

.card-body h2 {
  margin: 0 0 0.55rem;
  font-size: 1.02rem;
}

p {
  margin: 0.32rem 0;
  color: var(--muted);
}

span {
  color: var(--text);
  font-weight: 600;
}

.details {
  width: 100%;
  max-width: 1140px;
  margin: 1.6rem auto 0;
  background: transparent;
  border: none;
  border-radius: 0;
  padding: 0;
  animation: fade-in 0.35s ease;
}

.back {
  margin-bottom: 2rem;
}

.details-grid {
  display: grid;
  grid-template-columns: minmax(320px, 560px) 1fr;
  gap: 2.2rem;
  align-items: start;
}

.details-flag {
  width: 100%;
  border-radius: 14px;
  border: 1px solid var(--outline);
}

h3 {
  margin: 0 0 1rem;
  font-size: 1.55rem;
}

.meta {
  display: grid;
  grid-template-columns: repeat(2, minmax(180px, 1fr));
  gap: 0.45rem 1.2rem;
}

.borders {
  margin-top: 1rem;
  display: flex;
  flex-wrap: wrap;
  gap: 0.45rem;
  align-items: center;
}

.borders span {
  margin-right: 0.2rem;
}

@keyframes rise {
  from {
    opacity: 0;
    transform: translateY(10px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fade-in {
  from {
    opacity: 0;
  }

  to {
    opacity: 1;
  }
}

@media (max-width: 820px) {
  .details-grid {
    grid-template-columns: 1fr;
  }

  .meta {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 540px) {
  .page {
    padding-left: 0.8rem;
    padding-right: 0.8rem;
  }

  .theme-toggle,
  .region-select,
  .search {
    width: 100%;
  }

  .toolbar {
    gap: 0.65rem;
  }
}
</style>
