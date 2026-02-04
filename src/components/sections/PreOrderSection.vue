<script setup>
import { ref, computed } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
import { Send, CheckCircle, AlertCircle, Lock } from 'lucide-vue-next'
import emailjs from '@emailjs/browser'
import BaseButton from '../common/BaseButton.vue'
import BaseInput from '../common/BaseInput.vue'
import BaseCard from '../common/BaseCard.vue'

const sectionRef = ref(null)
const isVisible = ref(false)

useIntersectionObserver(
  sectionRef,
  ([{ isIntersecting }]) => {
    if (isIntersecting) {
      isVisible.value = true
    }
  },
  { threshold: 0.2 }
)

const formData = ref({
  name: '',
  email: '',
  product: ''
})

const formState = ref('idle')
const errorMessage = ref('')

const products = [
  { value: '', label: 'Select a product' },
  { value: 'gripper', label: 'OZ Gripper - $149' },
  { value: 'lens', label: 'OZ Lens - $39' },
  { value: 'mount', label: 'OZ Mount - $29' },
  { value: 'starter-kit', label: 'OZ Starter Kit - $199' }
]

const isFormValid = computed(() => {
  return formData.value.name.trim() !== '' &&
    formData.value.email.trim() !== '' &&
    formData.value.product !== ''
})

const handleSubmit = async () => {
  if (!isFormValid.value) return

  formState.value = 'loading'
  errorMessage.value = ''

  try {
    const serviceId = import.meta.env.VITE_EMAILJS_SERVICE_ID
    const templateId = import.meta.env.VITE_EMAILJS_TEMPLATE_ID
    const publicKey = import.meta.env.VITE_EMAILJS_PUBLIC_KEY

    if (serviceId && templateId && publicKey) {
      await emailjs.send(
        serviceId,
        templateId,
        {
          from_name: formData.value.name,
          from_email: formData.value.email,
          product: formData.value.product,
          message: `Pre-order request for ${formData.value.product}`
        },
        publicKey
      )
    } else {
      await new Promise(resolve => setTimeout(resolve, 1500))
    }

    formState.value = 'success'
    formData.value = { name: '', email: '', product: '' }
  } catch (error) {
    formState.value = 'error'
    errorMessage.value = 'Something went wrong. Please try again.'
    console.error('Form submission error:', error)
  }
}

const resetForm = () => {
  formState.value = 'idle'
  errorMessage.value = ''
}
</script>

<template>
  <section
    id="pre-order"
    ref="sectionRef"
    class="pre-order section"
    aria-labelledby="pre-order-heading"
  >
    <div class="container">
      <div class="pre-order-grid">
        <Motion
          :initial="{ opacity: 0, x: -20 }"
          :animate="isVisible ? { opacity: 1, x: 0 } : {}"
          :transition="{ duration: 0.6 }"
        >
          <div class="pre-order-content">
            <span class="section-label">Join the Protocol</span>
            <h2 id="pre-order-heading" class="section-title">
              Secure Your Spot
            </h2>
            <p class="section-description">
              10,000 founding contributor spots. Once they're gone, they're gone. 
              Your hardware ships Q2 2026. Your earning potential starts the day it arrives.
            </p>

            <ul class="benefits-list">
              <li class="benefit-item">
                <CheckCircle :size="18" class="benefit-icon" />
                <span>Founding contributor status (permanent)</span>
              </li>
              <li class="benefit-item">
                <CheckCircle :size="18" class="benefit-icon" />
                <span>Priority in the earnings queue</span>
              </li>
              <li class="benefit-item">
                <CheckCircle :size="18" class="benefit-icon" />
                <span>Lifetime profit sharing on protocol fees</span>
              </li>
              <li class="benefit-item">
                <CheckCircle :size="18" class="benefit-icon" />
                <span>Full refund if you change your mind</span>
              </li>
            </ul>
          </div>
        </Motion>

        <Motion
          :initial="{ opacity: 0, x: 20 }"
          :animate="isVisible ? { opacity: 1, x: 0 } : {}"
          :transition="{ duration: 0.6, delay: 0.2 }"
        >
          <BaseCard padding="lg" :hoverable="false" class="form-card">
            <div v-if="formState === 'success'" class="form-success">
              <div class="success-icon-wrapper">
                <CheckCircle :size="40" class="success-icon" />
              </div>
              <h3 class="success-title">You're on the list</h3>
              <p class="success-message">
                Thank you for your interest in OZ Protocol. We'll be in touch soon with updates on your pre-order.
              </p>
              <BaseButton variant="secondary" @click="resetForm">
                Submit Another
              </BaseButton>
            </div>

            <form v-else @submit.prevent="handleSubmit" class="pre-order-form">
              <h3 class="form-title">Pre-Order Form</h3>

              <div class="form-fields">
                <BaseInput
                  v-model="formData.name"
                  label="Full Name"
                  placeholder="John Doe"
                  required
                  :disabled="formState === 'loading'"
                />

                <BaseInput
                  v-model="formData.email"
                  type="email"
                  label="Email Address"
                  placeholder="john@example.com"
                  required
                  :disabled="formState === 'loading'"
                />

                <div class="select-wrapper">
                  <label class="select-label">
                    Product
                    <span class="select-required" aria-hidden="true">*</span>
                  </label>
                  <select
                    v-model="formData.product"
                    class="select-input"
                    required
                    :disabled="formState === 'loading'"
                  >
                    <option
                      v-for="product in products"
                      :key="product.value"
                      :value="product.value"
                      :disabled="product.value === ''"
                    >
                      {{ product.label }}
                    </option>
                  </select>
                </div>
              </div>

              <div v-if="formState === 'error'" class="form-error" role="alert">
                <AlertCircle :size="16" />
                <span>{{ errorMessage }}</span>
              </div>

              <BaseButton
                variant="primary"
                class="submit-btn"
                :loading="formState === 'loading'"
                :disabled="!isFormValid || formState === 'loading'"
              >
                <Send :size="18" />
                {{ formState === 'loading' ? 'Submitting...' : 'Submit Pre-Order' }}
              </BaseButton>

              <p class="privacy-note">
                <Lock :size="14" />
                <span>Your information is secure and will never be shared.</span>
              </p>
            </form>
          </BaseCard>
        </Motion>
      </div>
    </div>
  </section>
</template>

<style scoped>
.pre-order {
  background: var(--color-gray-50);
}

.pre-order-grid {
  display: grid;
  gap: 4rem;
  align-items: center;
}

.pre-order-content {
  max-width: 500px;
}

.section-label {
  display: inline-block;
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-gray-400);
  margin-bottom: 1.5rem;
}

.section-title {
  font-size: clamp(2rem, 5vw, 3rem);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.0;
  margin: 0 0 1.25rem;
  color: var(--color-black);
}

.section-description {
  font-size: 1.0625rem;
  line-height: 1.75;
  color: var(--color-gray-500);
  margin: 0 0 2.5rem;
}

.benefits-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.benefit-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1rem;
  color: var(--color-black);
  padding: 0.75rem 0;
}

.benefit-icon {
  color: var(--color-black);
  flex-shrink: 0;
}

.form-card {
  max-width: 480px;
  margin: 0 auto;
}

.form-title {
  font-size: 1.25rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0 0 2rem;
  text-align: center;
  color: var(--color-black);
}

.form-fields {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  margin-bottom: 2rem;
}

.select-wrapper {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.select-label {
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-gray-500);
}

.select-required {
  color: var(--color-black);
  margin-left: 0.125rem;
}

.select-input {
  width: 100%;
  padding: 1rem 1.25rem;
  font-size: 1rem;
  font-family: inherit;
  background: var(--color-pure);
  border: 1px solid var(--color-gray-300);
  border-radius: var(--radius-sm);
  transition: border-color 0.2s ease;
  color: var(--color-text-primary);
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='16' height='16' viewBox='0 0 24 24' fill='none' stroke='%23525252' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='m6 9 6 6 6-6'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 1rem center;
  padding-right: 2.5rem;
}

.select-input:focus {
  outline: none;
  border-color: var(--color-black);
  border-width: 2px;
  padding: calc(1rem - 1px) calc(1.25rem - 1px);
  padding-right: calc(2.5rem - 1px);
}

.select-input:disabled {
  background: var(--color-gray-50);
  cursor: not-allowed;
  opacity: 0.7;
}

.form-error {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1rem;
  font-size: 0.875rem;
  color: var(--color-gray-600);
  background: var(--color-gray-100);
  border-radius: var(--radius-sm);
  margin-bottom: 1.5rem;
}

.submit-btn {
  width: 100%;
  margin-bottom: 1.5rem;
}

.privacy-note {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  font-size: 0.8125rem;
  color: var(--color-gray-400);
  margin: 0;
}

.form-success {
  text-align: center;
  padding: 1rem 0;
}

.success-icon-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 72px;
  height: 72px;
  background: var(--color-gray-100);
  border-radius: 50%;
  margin-bottom: 1.5rem;
}

.success-icon {
  color: var(--color-black);
}

.success-title {
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0 0 0.75rem;
  color: var(--color-black);
}

.success-message {
  font-size: 1rem;
  line-height: 1.7;
  color: var(--color-gray-500);
  margin: 0 0 2rem;
}

@media (min-width: 768px) {
  .pre-order-grid {
    grid-template-columns: 1fr 1fr;
    gap: 5rem;
  }

  .form-card {
    margin: 0;
  }
}

@media (min-width: 1024px) {
  .pre-order-grid {
    gap: 7rem;
  }
}
</style>
