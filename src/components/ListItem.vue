<script setup>
import { Icon } from '@iconify/vue'

defineProps({
  title: {
    type: String,
    required: true,
  },
  description: {
    type: String,
    required: true,
  },
  icon: {
    type: String,
    required: false,
    default: null,
  },
})
</script>

<template>
  <div class="benefit-card">
    <div class="benefit-header">
      <Icon :icon="icon" class="icon-lg" />
      <h3>{{ title }}</h3>
    </div>
    <p>{{ description }}</p>
  </div>
</template>

<style scoped>
.benefit-header {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
}
.icon-lg {
  font-size: 2.5rem;
  color: var(--primary-lighter);
}
</style>
