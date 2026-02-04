<script setup>
defineProps({
  variant: {
    type: String,
    default: 'primary',
    validator: (v) => ['primary', 'secondary', 'accent'].includes(v)
  },
  size: {
    type: String,
    default: 'md',
    validator: (v) => ['sm', 'md', 'lg'].includes(v)
  },
  disabled: {
    type: Boolean,
    default: false
  },
  loading: {
    type: Boolean,
    default: false
  }
})

defineEmits(['click'])
</script>

<template>
  <button
    :class="[
      'btn',
      `btn-${variant}`,
      `btn-${size}`,
      { 'btn-disabled': disabled || loading }
    ]"
    :disabled="disabled || loading"
    @click="$emit('click', $event)"
  >
    <span v-if="loading" class="btn-spinner" aria-hidden="true"></span>
    <slot />
  </button>
</template>

<style scoped>
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-family: inherit;
  font-weight: 500;
  letter-spacing: 0.02em;
  border-radius: var(--radius-sm);
  transition: all 0.2s ease;
  cursor: pointer;
  border: none;
  white-space: nowrap;
}

.btn-sm {
  padding: 0.75rem 1.5rem;
  font-size: 0.8125rem;
}

.btn-md {
  padding: 1rem 2rem;
  font-size: 0.875rem;
}

.btn-lg {
  padding: 1.125rem 2.5rem;
  font-size: 0.9375rem;
}

.btn-primary {
  background: var(--color-black);
  color: var(--color-pure);
}

.btn-primary:hover:not(:disabled) {
  background: var(--color-gray-800);
}

.btn-secondary {
  background: transparent;
  color: var(--color-black);
  border: 1px solid var(--color-black);
}

.btn-secondary:hover:not(:disabled) {
  background: var(--color-black);
  color: var(--color-pure);
}

.btn-accent {
  background: var(--color-black);
  color: var(--color-pure);
}

.btn-accent:hover:not(:disabled) {
  background: var(--color-gray-800);
}

.btn-disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-spinner {
  width: 1em;
  height: 1em;
  border: 2px solid currentColor;
  border-right-color: transparent;
  border-radius: 50%;
  animation: spin 0.6s linear infinite;
}

@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
</style>
