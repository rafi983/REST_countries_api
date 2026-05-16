<template>
  <section class="pagination">
    <button :disabled="currentPage === 1" @click="$emit('go-to-page', currentPage - 1)">Prev</button>
    <button
      v-for="page in visiblePages"
      :key="page"
      :class="{ active: page === currentPage }"
      @click="$emit('go-to-page', page)"
    >
      {{ page }}
    </button>
    <button :disabled="currentPage === totalPages" @click="$emit('go-to-page', currentPage + 1)">Next</button>
  </section>
</template>

<script>
export default {
  name: 'PaginationControls',
  props: {
    currentPage: {
      type: Number,
      required: true
    },
    totalPages: {
      type: Number,
      required: true
    },
    visiblePages: {
      type: Array,
      required: true
    }
  },
  emits: ['go-to-page']
}
</script>
