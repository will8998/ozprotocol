<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
import { Check } from 'lucide-vue-next'
import BaseButton from '../common/BaseButton.vue'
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
  { threshold: 0.15 }
)

const scrollToPreOrder = () => {
  const el = document.getElementById('pre-order')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

const products = [
  {
    id: 'gripper',
    name: 'OZ Gripper',
    price: 149,
    originalPrice: 186,
    description: 'Core capture device',
    features: [
      'Protocol access included',
      'Precision force sensing',
      'Wireless sync to app',
      'Start earning immediately'
    ],
    highlighted: false
  },
  {
    id: 'lens',
    name: 'OZ Lens',
    price: 39,
    originalPrice: 49,
    description: 'Enhanced capture quality',
    features: [
      '170° wide-angle view',
      'Higher quality = higher earnings',
      'Universal iPhone fit',
      'Add to any kit'
    ],
    highlighted: false
  },
  {
    id: 'mount',
    name: 'OZ Mount',
    price: 29,
    originalPrice: 36,
    description: 'Hands-free recording',
    features: [
      'Record while you work',
      'Comfortable all-day wear',
      'More tasks = more earnings',
      'Quick-release design'
    ],
    highlighted: false
  },
  {
    id: 'starter-kit',
    name: 'Founding Member Kit',
    price: 199,
    originalPrice: 249,
    description: 'Full protocol access',
    features: [
      'Complete hardware bundle',
      'Founding contributor status',
      'Priority earnings queue',
      'Lifetime profit sharing'
    ],
    highlighted: true
  }
]
</script>

<template>
  <section
    id="pricing"
    ref="sectionRef"
    class="pricing section"
    aria-labelledby="pricing-heading"
  >
    <div class="container">
      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6 }"
      >
        <div class="section-header">
          <span class="section-label">Your Access</span>
          <h2 id="pricing-heading" class="section-title">
            Choose How You Enter
          </h2>
          <p class="section-subtitle">
            Your hardware is your ticket to the OZ Protocol economy. Choose what works for you.
          </p>
        </div>
      </Motion>

      <div class="pricing-grid">
        <Motion
          v-for="(product, index) in products"
          :key="product.id"
          :initial="{ opacity: 0, y: 30 }"
          :animate="isVisible ? { opacity: 1, y: 0 } : {}"
          :transition="{ duration: 0.6, delay: 0.15 + index * 0.1 }"
        >
          <BaseCard
            :highlighted="product.highlighted"
            padding="lg"
            class="pricing-card"
          >
            <h3 class="product-name">{{ product.name }}</h3>
            <p class="product-description">{{ product.description }}</p>

            <div class="price-wrapper">
              <span class="price-current">${{ product.price }}</span>
              <span class="price-original">${{ product.originalPrice }}</span>
            </div>

            <ul class="features-list">
              <li v-for="feature in product.features" :key="feature" class="feature-item">
                <Check :size="16" class="feature-icon" />
                {{ feature }}
              </li>
            </ul>

            <BaseButton
              :variant="product.highlighted ? 'primary' : 'secondary'"
              class="pricing-cta"
              @click="scrollToPreOrder"
            >
              Pre-Order Now
            </BaseButton>
          </BaseCard>
        </Motion>
      </div>
    </div>
  </section>
</template>

<style scoped>
.pricing {
  background: var(--color-gray-50);
}

.section-header {
  text-align: center;
  max-width: 600px;
  margin: 0 auto 5rem;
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

.section-subtitle {
  font-size: 1.0625rem;
  color: var(--color-gray-500);
  margin: 0;
  line-height: 1.7;
}

.pricing-grid {
  display: grid;
  gap: 1.5rem;
}

.pricing-card {
  position: relative;
  display: flex;
  flex-direction: column;
  text-align: center;
}

.product-name {
  font-size: 1.25rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0 0 0.5rem;
  color: var(--color-black);
}

.product-description {
  font-size: 0.9375rem;
  color: var(--color-gray-500);
  margin: 0 0 1.5rem;
}

.price-wrapper {
  display: flex;
  align-items: baseline;
  justify-content: center;
  gap: 0.75rem;
  margin-bottom: 2rem;
}

.price-current {
  font-size: 3rem;
  font-weight: 200;
  letter-spacing: -0.04em;
  color: var(--color-black);
  line-height: 1;
}

.price-original {
  font-size: 1rem;
  color: var(--color-gray-400);
  text-decoration: line-through;
}

.features-list {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem;
  flex: 1;
  text-align: left;
}

.feature-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 0.9375rem;
  color: var(--color-gray-500);
  padding: 0.625rem 0;
  border-bottom: 1px solid var(--color-gray-100);
}

.feature-item:last-child {
  border-bottom: none;
}

.feature-icon {
  color: var(--color-black);
  flex-shrink: 0;
}

.pricing-cta {
  width: 100%;
}

@media (min-width: 768px) {
  .pricing-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 2rem;
  }
}

@media (min-width: 1024px) {
  .pricing-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
</style>
