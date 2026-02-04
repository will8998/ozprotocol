<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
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
  { threshold: 0.3 }
)

const stats = [
  { value: 2847, label: 'Already Signed Up' },
  { value: 47, prefix: '$', suffix: 'B', label: 'Market Size' },
  { value: 10, suffix: 'K', label: 'Founding Spots' }
]
</script>

<template>
  <section
    ref="sectionRef"
    class="trust-section"
    aria-labelledby="trust-heading"
  >
    <div class="container">
      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6 }"
      >
        <p id="trust-heading" class="trust-label">The Movement Is Growing</p>
      </Motion>

      <div class="stats-grid">
        <Motion
          v-for="(stat, index) in stats"
          :key="stat.label"
          :initial="{ opacity: 0, y: 10 }"
          :animate="isVisible ? { opacity: 1, y: 0 } : {}"
          :transition="{ duration: 0.4, delay: 0.1 + index * 0.1 }"
        >
          <div class="stat-item">
            <div class="stat-value">
              <span v-if="stat.prefix" class="stat-prefix">{{ stat.prefix }}</span>
              <AnimatedCounter
                :target="stat.value"
                :duration="2000"
                :suffix="stat.suffix || ''"
              />
            </div>
            <div class="stat-label">{{ stat.label }}</div>
          </div>
        </Motion>
      </div>
    </div>
  </section>
</template>

<style scoped>
.trust-section {
  padding: 5rem 0;
  background: var(--color-pure);
  border-top: 1px solid var(--color-gray-200);
  border-bottom: 1px solid var(--color-gray-200);
}

.trust-label {
  text-align: center;
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-gray-400);
  margin: 0 0 3rem;
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  max-width: 800px;
  margin: 0 auto;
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
  .trust-section {
    padding: 6rem 0;
  }
}
</style>
