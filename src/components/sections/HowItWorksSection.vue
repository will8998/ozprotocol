<script setup>
import { ref } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'
import { Motion } from 'motion-v'
import { Link, Video, Coins } from 'lucide-vue-next'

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

const steps = [
  {
    icon: Link,
    number: '01',
    title: 'Join',
    description: 'Secure your founding contributor spot. Your access kit arrives, and you\'re in the network.'
  },
  {
    icon: Video,
    number: '02',
    title: 'Live',
    description: 'Do what you already do. Fold laundry, cook dinner, organize your desk. Our app captures the value.'
  },
  {
    icon: Coins,
    number: '03',
    title: 'Earn',
    description: 'Every time a researcher trains a model on your data, you get paid. Your daily life becomes passive income.'
  }
]
</script>

<template>
  <section
    id="how-it-works"
    ref="sectionRef"
    class="how-it-works section"
    aria-labelledby="how-it-works-heading"
  >
    <div class="container">
      <Motion
        :initial="{ opacity: 0, y: 20 }"
        :animate="isVisible ? { opacity: 1, y: 0 } : {}"
        :transition="{ duration: 0.6 }"
      >
        <div class="section-header">
          <span class="section-label">How It Works</span>
          <h2 id="how-it-works-heading" class="section-title">
            Your Path to Earning
          </h2>
          <p class="section-subtitle">
            Turn your everyday routine into a new income stream.
          </p>
        </div>
      </Motion>

      <div class="steps-grid">
        <Motion
          v-for="(step, index) in steps"
          :key="step.number"
          :initial="{ opacity: 0, y: 30 }"
          :animate="isVisible ? { opacity: 1, y: 0 } : {}"
          :transition="{ duration: 0.6, delay: 0.2 + index * 0.15 }"
        >
          <article class="step-card">
            <span class="step-number">{{ step.number }}</span>
            <div class="step-icon-wrapper">
              <component :is="step.icon" :size="24" class="step-icon" />
            </div>
            <h3 class="step-title">{{ step.title }}</h3>
            <p class="step-description">{{ step.description }}</p>
            
            <div v-if="index < steps.length - 1" class="step-connector" aria-hidden="true"></div>
          </article>
        </Motion>
      </div>
    </div>
  </section>
</template>

<style scoped>
.how-it-works {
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

.steps-grid {
  display: grid;
  gap: 3rem;
}

.step-card {
  position: relative;
  text-align: center;
  padding: 2rem 1.5rem;
}

.step-number {
  display: block;
  font-size: 3rem;
  font-weight: 200;
  letter-spacing: -0.04em;
  color: var(--color-gray-200);
  margin-bottom: 1.5rem;
  line-height: 1;
}

.step-icon-wrapper {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 48px;
  height: 48px;
  margin-bottom: 1.5rem;
}

.step-icon {
  color: var(--color-black);
}

.step-title {
  font-size: 1.5rem;
  font-weight: 600;
  letter-spacing: -0.02em;
  margin: 0 0 1rem;
  color: var(--color-black);
}

.step-description {
  font-size: 1rem;
  line-height: 1.7;
  color: var(--color-gray-500);
  margin: 0;
  max-width: 280px;
  margin-left: auto;
  margin-right: auto;
}

.step-connector {
  display: none;
}

@media (min-width: 768px) {
  .steps-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
  }

  .step-card {
    padding: 2rem 1rem;
  }

  .step-connector {
    display: block;
    position: absolute;
    top: 5rem;
    right: -50%;
    width: 100%;
    height: 1px;
    background: var(--color-gray-200);
  }
}

@media (min-width: 1024px) {
  .steps-grid {
    gap: 3rem;
  }

  .step-card {
    padding: 2.5rem 2rem;
  }
}
</style>
