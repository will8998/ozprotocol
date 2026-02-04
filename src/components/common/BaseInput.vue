<script setup>
const props = defineProps({
  modelValue: {
    type: [String, Number],
    default: ''
  },
  type: {
    type: String,
    default: 'text'
  },
  placeholder: {
    type: String,
    default: ''
  },
  label: {
    type: String,
    default: ''
  },
  error: {
    type: String,
    default: ''
  },
  required: {
    type: Boolean,
    default: false
  },
  disabled: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update:modelValue'])

const handleInput = (event) => {
  emit('update:modelValue', event.target.value)
}
</script>

<template>
  <div class="input-wrapper">
    <label v-if="label" class="input-label">
      {{ label }}
      <span v-if="required" class="input-required" aria-hidden="true">*</span>
    </label>
    <input
      :type="type"
      :value="modelValue"
      :placeholder="placeholder"
      :required="required"
      :disabled="disabled"
      :class="['input', { 'input-error': error }]"
      :aria-invalid="!!error"
      :aria-describedby="error ? 'input-error-msg' : undefined"
      @input="handleInput"
    />
    <p v-if="error" id="input-error-msg" class="input-error-text" role="alert">
      {{ error }}
    </p>
  </div>
</template>

<style scoped>
.input-wrapper {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.input-label {
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-gray-500);
}

.input-required {
  color: var(--color-black);
  margin-left: 0.125rem;
}

.input {
  width: 100%;
  padding: 1rem 1.25rem;
  font-size: 1rem;
  font-family: inherit;
  background: var(--color-pure);
  border: 1px solid var(--color-gray-300);
  border-radius: var(--radius-sm);
  transition: border-color 0.2s ease;
  color: var(--color-text-primary);
}

.input:focus {
  outline: none;
  border-color: var(--color-black);
  border-width: 2px;
  padding: calc(1rem - 1px) calc(1.25rem - 1px);
}

.input::placeholder {
  color: var(--color-text-tertiary);
}

.input:disabled {
  background: var(--color-gray-50);
  cursor: not-allowed;
  opacity: 0.7;
}

.input-error {
  border-color: var(--color-gray-600);
}

.input-error:focus {
  border-color: var(--color-black);
}

.input-error-text {
  font-size: 0.8125rem;
  color: var(--color-gray-600);
  margin: 0;
}
</style>
