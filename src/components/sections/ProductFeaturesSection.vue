<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
import { Grip, Camera, Watch, Package, ArrowRight } from 'lucide-vue-next'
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

const products = [
  {
    id: 'gripper',
    icon: Grip,
    name: 'OZ Gripper',
    price: '$149',
    description: '2-finger parallel gripper with precision force sensing',
    specs: [
      '5N force sensing',
      'Bluetooth LE 5.0',
      '8hr battery life'
    ],
    highlighted: false
  },
  {
    id: 'lens',
    icon: Camera,
    name: 'OZ Lens',
    price: '$39',
    description: 'Wide-angle clip-on lens for comprehensive capture',
    specs: [
      '170° fisheye view',
      'Glass optics',
      'Universal clip mount'
    ],
    highlighted: false
  },
  {
    id: 'mount',
    icon: Watch,
    name: 'OZ Mount',
    price: '$29',
    description: 'Adjustable wrist strap for hands-free recording',
    specs: [
      'Quick-release design',
      'Adjustable fit',
      'Sweat-resistant'
    ],
    highlighted: false
  },
  {
    id: 'starter-kit',
    icon: Package,
    name: 'OZ Starter Kit',
    price: '$199',
    description: 'Everything you need to start collecting data',
    specs: [
      'Gripper + Lens + Mount',
      'Premium carry case',
      'Priority support'
    ],
    highlighted: true
  }
]
</script>

<template>
  <section
    id="features"
    ref="sectionRef"
    class="product-features section"
    aria-labelledby="features-heading"
  >
    <div class="container">
      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6 }"
      >
        <div class="section-header">
          <span class="section-label">Products</span>
          <h2 id="features-heading" class="section-title">
            Hardware Built for Data Collection
          </h2>
          <p class="section-subtitle">
            Precision-engineered tools that transform your iPhone into a professional robot training device.
          </p>
        </div>
      </Motion>

      <div class="products-grid">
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
            class="product-card"
          >
            <div class="product-icon-wrapper">
              <component :is="product.icon" :size="28" class="product-icon" />
            </div>

            <div class="product-header">
              <h3 class="product-name">{{ product.name }}</h3>
              <span class="product-price">{{ product.price }}</span>
            </div>

            <p class="product-description">{{ product.description }}</p>

            <ul class="product-specs">
              <li v-for="spec in product.specs" :key="spec" class="spec-item">
                {{ spec }}
              </li>
            </ul>

            <a :href="`#${product.id}`" class="product-link">
              Learn More
              <ArrowRight :size="16" />
            </a>
          </BaseCard>
        </Motion>
      </div>
    </div>
  </section>
</template>

<style scoped>
.product-features {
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

.products-grid {
  display: grid;
  gap: 1.5rem;
}

.product-card {
  position: relative;
  display: flex;
  flex-direction: column;
}

.product-icon-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  margin-bottom: 1.5rem;
}

.product-icon {
  color: var(--color-black);
}

.product-header {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 0.75rem;
}

.product-name {
  font-size: 1.25rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0;
  color: var(--color-black);
}

.product-price {
  font-size: 1.125rem;
  font-weight: 600;
  color: var(--color-black);
}

.product-description {
  font-size: 0.9375rem;
  line-height: 1.6;
  color: var(--color-gray-500);
  margin: 0 0 1.5rem;
}

.product-specs {
  list-style: none;
  padding: 0;
  margin: 0 0 1.5rem;
  flex: 1;
}

.spec-item {
  position: relative;
  padding-left: 1rem;
  font-size: 0.875rem;
  color: var(--color-gray-500);
  line-height: 1.8;
}

.spec-item::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.6em;
  width: 4px;
  height: 4px;
  background: var(--color-black);
  border-radius: 50%;
}

.product-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--color-black);
  text-decoration: none;
  transition: gap 0.2s ease;
}

.product-link:hover {
  gap: 0.75rem;
}

@media (min-width: 768px) {
  .products-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 2rem;
  }
}

@media (min-width: 1024px) {
  .products-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
</style>
