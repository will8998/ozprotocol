<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useIntersectionObserver } from '@vueuse/core'

const props = defineProps({
  target: {
    type: Number,
    required: true
  },
  duration: {
    type: Number,
    default: 2000
  },
  prefix: {
    type: String,
    default: ''
  },
  suffix: {
    type: String,
    default: ''
  },
  decimals: {
    type: Number,
    default: 0
  }
})

const counterRef = ref(null)
const currentValue = ref(0)
const hasAnimated = ref(false)
let animationFrame = null

const displayValue = computed(() => {
  const formatted = currentValue.value.toFixed(props.decimals)
  return `${props.prefix}${formatted}${props.suffix}`
})

const easeOutQuart = (t) => 1 - Math.pow(1 - t, 4)

const animateCounter = () => {
  if (hasAnimated.value) return
  hasAnimated.value = true

  const startTime = performance.now()
  const startValue = 0
  const endValue = props.target

  const animate = (currentTime) => {
    const elapsed = currentTime - startTime
    const progress = Math.min(elapsed / props.duration, 1)
    const easedProgress = easeOutQuart(progress)

    currentValue.value = startValue + (endValue - startValue) * easedProgress

    if (progress < 1) {
      animationFrame = requestAnimationFrame(animate)
    } else {
      currentValue.value = endValue
    }
  }

  animationFrame = requestAnimationFrame(animate)
}

const { stop } = useIntersectionObserver(
  counterRef,
  ([{ isIntersecting }]) => {
    if (isIntersecting && !hasAnimated.value) {
      animateCounter()
    }
  },
  { threshold: 0.5 }
)

onUnmounted(() => {
  stop()
  if (animationFrame) {
    cancelAnimationFrame(animationFrame)
  }
})
</script>

<template>
  <span ref="counterRef" class="counter" aria-live="polite">
    {{ displayValue }}
  </span>
</template>

<style scoped>
.counter {
  font-variant-numeric: tabular-nums;
  font-feature-settings: 'tnum';
}
</style>
