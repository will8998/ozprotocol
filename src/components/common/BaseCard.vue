<script setup>
defineProps({
  hoverable: {
    type: Boolean,
    default: true
  },
  padding: {
    type: String,
    default: 'md',
    validator: (v) => ['none', 'sm', 'md', 'lg'].includes(v)
  },
  highlighted: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <article
    :class="[
      'card',
      `card-padding-${padding}`,
      { 'card-hoverable': hoverable },
      { 'card-highlighted': highlighted }
    ]"
  >
    <slot />
  </article>
</template>

<style scoped>
.card {
  background: var(--color-pure);
  border: 1px solid var(--color-gray-200);
  border-radius: var(--radius-lg);
  transition: border-color 0.2s ease;
}

.card-padding-none {
  padding: 0;
}

.card-padding-sm {
  padding: 1.5rem;
}

.card-padding-md {
  padding: 2rem;
}

.card-padding-lg {
  padding: 2.5rem;
}

.card-hoverable:hover {
  border-color: var(--color-gray-300);
}

.card-highlighted {
  border: 2px solid var(--color-black);
}

@media (min-width: 768px) {
  .card-padding-md {
    padding: 2.5rem;
  }

  .card-padding-lg {
    padding: 3rem;
  }
}
</style>
