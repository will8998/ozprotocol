<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
import { ChevronDown } from 'lucide-vue-next'

const sectionRef = ref(null)
const isVisible = ref(false)
const openIndex = ref(null)

useIntersectionObserver(
  sectionRef,
  ([{ isIntersecting }]) => {
    if (isIntersecting) {
      isVisible.value = true
    }
  },
  { threshold: 0.2 }
)

const toggleFaq = (index) => {
  openIndex.value = openIndex.value === index ? null : index
}

const faqs = [
  {
    question: 'When will products ship?',
    answer: 'We are targeting Q2 2026 for initial shipments. Pre-order customers will receive priority fulfillment in the order they placed their orders. We\'ll send regular updates on production progress via email.'
  },
  {
    question: 'What\'s the return policy?',
    answer: 'We offer a 30-day money-back guarantee on all products. If you\'re not satisfied for any reason, simply return the product in its original packaging for a full refund. Shipping costs for returns are covered by us.'
  },
  {
    question: 'Do I need coding experience?',
    answer: 'No coding experience is required! Our mobile app guides you through the entire data collection process with simple, intuitive controls. Just attach the hardware, open the app, and start recording tasks.'
  },
  {
    question: 'How do OZ tokens work?',
    answer: 'OZ tokens are earned by contributing quality training data to the network. The amount you earn depends on data quality, task rarity, and demand from researchers. Tokens can be redeemed for hardware, premium features, or exchanged on supported platforms.'
  },
  {
    question: 'What devices are supported?',
    answer: 'Currently, we support iPhone 12 and newer models running iOS 16+. The OZ Lens is compatible with most smartphones with a camera. Android support is planned for late 2026.'
  },
  {
    question: 'Is my data secure?',
    answer: 'Absolutely. All data is encrypted end-to-end and stored securely. You maintain full ownership of your data and can delete it at any time. We never share personal information with third parties. Data contributed to the network is anonymized before being made available to researchers.'
  }
]
</script>

<template>
  <section
    id="faq"
    ref="sectionRef"
    class="faq section"
    aria-labelledby="faq-heading"
  >
    <div class="container">
      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6 }"
      >
        <div class="section-header">
          <span class="section-label">FAQ</span>
          <h2 id="faq-heading" class="section-title">
            Frequently Asked Questions
          </h2>
          <p class="section-subtitle">
            Everything you need to know about OZ Protocol.
          </p>
        </div>
      </Motion>

      <div class="faq-list">
        <Motion
          v-for="(faq, index) in faqs"
          :key="index"
          :initial="{ opacity: 0, y: 20 }"
          :animate="isVisible ? { opacity: 1, y: 0 } : {}"
          :transition="{ duration: 0.5, delay: 0.1 + index * 0.05 }"
        >
          <div
            class="faq-item"
            :class="{ 'faq-item-open': openIndex === index }"
          >
            <button
              class="faq-trigger"
              :aria-expanded="openIndex === index"
              :aria-controls="`faq-content-${index}`"
              @click="toggleFaq(index)"
            >
              <span class="faq-question">{{ faq.question }}</span>
              <ChevronDown :size="20" class="faq-icon" />
            </button>
            <div
              :id="`faq-content-${index}`"
              class="faq-content"
              :aria-hidden="openIndex !== index"
            >
              <p class="faq-answer">{{ faq.answer }}</p>
            </div>
          </div>
        </Motion>
      </div>
    </div>
  </section>
</template>

<style scoped>
.faq {
  background: var(--color-pure);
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

.faq-list {
  max-width: 800px;
  margin: 0 auto;
}

.faq-item {
  border-bottom: 1px solid var(--color-gray-200);
}

.faq-item:first-child {
  border-top: 1px solid var(--color-gray-200);
}

.faq-trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  padding: 1.75rem 0;
  background: none;
  border: none;
  cursor: pointer;
  text-align: left;
}

.faq-question {
  font-size: 1.0625rem;
  font-weight: 500;
  color: var(--color-black);
  letter-spacing: -0.01em;
  padding-right: 1rem;
}

.faq-icon {
  color: var(--color-gray-400);
  flex-shrink: 0;
  transition: transform 0.3s ease;
}

.faq-item-open .faq-icon {
  transform: rotate(180deg);
}

.faq-content {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}

.faq-item-open .faq-content {
  grid-template-rows: 1fr;
}

.faq-answer {
  overflow: hidden;
  font-size: 1rem;
  line-height: 1.75;
  color: var(--color-gray-500);
  margin: 0;
  padding-bottom: 1.75rem;
}

@media (min-width: 768px) {
  .faq-trigger {
    padding: 2rem 0;
  }

  .faq-question {
    font-size: 1.125rem;
  }
}
</style>
