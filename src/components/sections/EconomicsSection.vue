<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
import { ArrowRight } from 'lucide-vue-next'
import AnimatedCounter from '../common/AnimatedCounter.vue'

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

const forCollectors = [
  'Average $500/month for 5 hrs/week',
  'Get paid every time your data is used',
  'Bonus multipliers for unique scenarios',
  'Founding contributor profit sharing'
]

const forResearchers = [
  'Real-world data, not lab simulations',
  'Diverse environments and edge cases',
  'Semantically searchable index',
  'Enterprise SLA & support'
]

const stats = [
  { value: 500, prefix: '$', suffix: '+', label: 'Avg Monthly Earnings' },
  { value: 10, suffix: 'K', label: 'Founding Spots' },
  { value: 47, prefix: '$', suffix: 'B', label: 'Market Opportunity' }
]
</script>

<template>
  <section
    ref="sectionRef"
    class="economics section"
    aria-labelledby="economics-heading"
  >
    <div class="container">
      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6 }"
      >
        <div class="section-header">
          <span class="section-label">The Opportunity</span>
          <h2 id="economics-heading" class="section-title">
            Your Everyday Movements Have Value
          </h2>
          <p class="section-subtitle">
            Robotics companies pay billions for the kind of data you generate every day. OZ Protocol puts that value in your pocket.
          </p>
        </div>
      </Motion>

      <div class="economics-grid">
        <Motion
          :initial="{ opacity: 0, x: -20 }"
          :animate="isVisible ? { opacity: 1, x: 0 } : {}"
          :transition="{ duration: 0.6, delay: 0.2 }"
        >
          <article class="economics-card">
            <h3 class="card-title">Earn From Your Daily Life</h3>
            <p class="card-description">
              Your morning routine, your household chores, your everyday tasks - they're all worth money. We just make it easy to capture.
            </p>
            <ul class="benefits-list">
              <li v-for="item in forCollectors" :key="item" class="benefit-item">
                {{ item }}
              </li>
            </ul>
            <a href="#pre-order" class="card-link">
              Become a Contributor
              <ArrowRight :size="16" />
            </a>
          </article>
        </Motion>

        <Motion
          :initial="{ opacity: 0, x: 20 }"
          :animate="isVisible ? { opacity: 1, x: 0 } : {}"
          :transition="{ duration: 0.6, delay: 0.3 }"
        >
          <article class="economics-card">
            <h3 class="card-title">Why Your Data Matters</h3>
            <p class="card-description">
              Robot companies need millions of real-world examples. Labs can't provide the diversity of actual homes. You can.
            </p>
            <ul class="benefits-list">
              <li v-for="item in forResearchers" :key="item" class="benefit-item">
                {{ item }}
              </li>
            </ul>
            <a href="#" class="card-link">
              Learn About the Protocol
              <ArrowRight :size="16" />
            </a>
          </article>
        </Motion>
      </div>

      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6, delay: 0.4 }"
      >
        <div class="stats-row">
          <div v-for="stat in stats" :key="stat.label" class="stat-item">
            <div class="stat-value">
              <span v-if="stat.prefix" class="stat-prefix">{{ stat.prefix }}</span>
              <AnimatedCounter
                :target="stat.value"
                :duration="2000"
                :suffix="stat.suffix"
              />
            </div>
            <div class="stat-label">{{ stat.label }}</div>
          </div>
        </div>
      </Motion>
    </div>
  </section>
</template>

<style scoped>
.economics {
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

.economics-grid {
  display: grid;
  gap: 2rem;
  margin-bottom: 5rem;
}

.economics-card {
  background: var(--color-gray-50);
  border: 1px solid var(--color-gray-200);
  border-radius: var(--radius-lg);
  padding: 2.5rem;
}

.card-title {
  font-size: 1.375rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0 0 1rem;
  color: var(--color-black);
}

.card-description {
  font-size: 1rem;
  line-height: 1.7;
  color: var(--color-gray-500);
  margin: 0 0 2rem;
}

.benefits-list {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem;
}

.benefit-item {
  position: relative;
  padding-left: 1.25rem;
  font-size: 0.9375rem;
  color: var(--color-gray-500);
  line-height: 2;
}

.benefit-item::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.75em;
  width: 4px;
  height: 4px;
  background: var(--color-black);
  border-radius: 50%;
}

.card-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  font-size: 0.9375rem;
  font-weight: 500;
  color: var(--color-black);
  text-decoration: none;
  transition: gap 0.2s ease;
}

.card-link:hover {
  gap: 0.75rem;
}

.stats-row {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  padding: 3rem 2rem;
  border-top: 1px solid var(--color-gray-200);
  border-bottom: 1px solid var(--color-gray-200);
}

.stat-item {
  text-align: center;
}

.stat-value {
  font-size: clamp(2.5rem, 6vw, 4rem);
  font-weight: 200;
  letter-spacing: -0.04em;
  color: var(--color-black);
  line-height: 1;
  margin-bottom: 0.75rem;
}

.stat-prefix {
  font-weight: 200;
}

.stat-label {
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--color-gray-400);
}

@media (min-width: 768px) {
  .economics-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .economics-card {
    padding: 3rem;
  }

  .stats-row {
    padding: 4rem 3rem;
  }
}
</style>
