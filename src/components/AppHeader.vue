<template>
  <header class="topbar">
    <h1>Atlas of Nations</h1>
    <button class="theme-toggle" @click="$emit('toggle-theme')">
      {{ isDark ? 'Switch to Light' : 'Switch to Dark' }}
    </button>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    isDark: {
      type: Boolean,
      required: true
    }
  },
  emits: ['toggle-theme']
}
</script>
