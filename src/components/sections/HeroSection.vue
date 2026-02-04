<script setup>
import { Motion } from 'motion-v'
import BaseButton from '../common/BaseButton.vue'

const scrollToPreOrder = () => {
  const el = document.getElementById('pre-order')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

const scrollToFeatures = () => {
  const el = document.getElementById('features')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <section class="hero section-lg" aria-labelledby="hero-heading">
    <div class="hero-container container">
      <div class="hero-content">
        <Motion
          :initial="{ opacity: 0, y: 20 }"
          :animate="{ opacity: 1, y: 0 }"
          :transition="{ duration: 0.6, delay: 0.1 }"
        >
          <span class="hero-label">Now Accepting Founding Contributors</span>
        </Motion>

        <Motion
          :initial="{ opacity: 0, y: 20 }"
          :animate="{ opacity: 1, y: 0 }"
          :transition="{ duration: 0.6, delay: 0.2 }"
        >
          <h1 id="hero-heading" class="hero-title">
            Get Paid for What<br />
            <span class="hero-title-emphasis">You Already Do</span>
          </h1>
        </Motion>

        <Motion
          :initial="{ opacity: 0, y: 20 }"
          :animate="{ opacity: 1, y: 0 }"
          :transition="{ duration: 0.6, delay: 0.3 }"
        >
          <p class="hero-subtitle">
            Every day, you fold towels, open jars, pour coffee. These movements are worth billions to robotics companies. OZ Protocol lets you capture that value.
          </p>
        </Motion>

        <Motion
          :initial="{ opacity: 0, y: 20 }"
          :animate="{ opacity: 1, y: 0 }"
          :transition="{ duration: 0.6, delay: 0.4 }"
        >
          <div class="hero-actions">
            <BaseButton variant="primary" size="lg" @click="scrollToPreOrder">
              Join the Protocol
            </BaseButton>
            <BaseButton variant="secondary" size="lg" @click="scrollToFeatures">
              How It Works
            </BaseButton>
          </div>
        </Motion>

        <Motion
          :initial="{ opacity: 0, y: 20 }"
          :animate="{ opacity: 1, y: 0 }"
          :transition="{ duration: 0.6, delay: 0.5 }"
        >
          <div class="hero-meta">
            <span class="hero-meta-item">10,000 Founding Spots</span>
            <span class="hero-meta-divider">·</span>
            <span class="hero-meta-item">Earn from Day One</span>
          </div>
        </Motion>
      </div>

      <Motion
        :initial="{ opacity: 0, scale: 0.95 }"
        :animate="{ opacity: 1, scale: 1 }"
        :transition="{ duration: 0.8, delay: 0.3 }"
        class="hero-visual-wrapper"
      >
        <div class="hero-visual">
          <div class="device-container">
            <div class="iphone">
              <div class="iphone-notch"></div>
              <div class="iphone-screen">
                <div class="screen-content">
                  <div class="screen-header">
                    <span class="screen-logo">OZ</span>
                    <span class="screen-status">Recording</span>
                  </div>
                  <div class="screen-viewfinder">
                    <div class="viewfinder-grid"></div>
                    <div class="viewfinder-center"></div>
                  </div>
                  <div class="screen-controls">
                    <div class="control-btn"></div>
                    <div class="control-btn control-btn-record"></div>
                    <div class="control-btn"></div>
                  </div>
                </div>
              </div>
            </div>

            <div class="gripper">
              <div class="gripper-arm gripper-arm-left"></div>
              <div class="gripper-arm gripper-arm-right"></div>
              <div class="gripper-base"></div>
              <div class="gripper-connector"></div>
            </div>

            <div class="lens">
              <div class="lens-ring"></div>
              <div class="lens-glass"></div>
            </div>
          </div>
        </div>
      </Motion>
    </div>
  </section>
</template>

<style scoped>
.hero {
  overflow: hidden;
  background: var(--color-pure);
}

.hero-container {
  display: grid;
  gap: 4rem;
  align-items: center;
}

.hero-content {
  text-align: center;
}

.hero-label {
  display: inline-block;
  font-size: 0.6875rem;
  font-weight: 500;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  color: var(--color-gray-400);
  margin-bottom: 2rem;
}

.hero-title {
  font-size: clamp(2.75rem, 8vw, 5rem);
  font-weight: 300;
  line-height: 0.95;
  letter-spacing: -0.04em;
  margin: 0 0 2rem;
  color: var(--color-black);
}

.hero-title-emphasis {
  font-weight: 700;
}

.hero-subtitle {
  font-size: clamp(1rem, 2vw, 1.125rem);
  line-height: 1.7;
  color: var(--color-gray-500);
  max-width: 540px;
  margin: 0 auto 2.5rem;
}

.hero-actions {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  margin-bottom: 3rem;
}

.hero-meta {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 1rem;
}

.hero-meta-item {
  font-size: 0.8125rem;
  color: var(--color-gray-400);
}

.hero-meta-divider {
  color: var(--color-gray-300);
}

.hero-visual-wrapper {
  display: flex;
  justify-content: center;
}

.hero-visual {
  position: relative;
  width: 100%;
  max-width: 400px;
  aspect-ratio: 1;
}

.device-container {
  position: relative;
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.iphone {
  position: relative;
  width: 180px;
  height: 360px;
  background: var(--color-black);
  border-radius: 36px;
  padding: 8px;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.1);
}

.iphone-notch {
  position: absolute;
  top: 12px;
  left: 50%;
  transform: translateX(-50%);
  width: 80px;
  height: 24px;
  background: var(--color-black);
  border-radius: 12px;
  z-index: 10;
}

.iphone-screen {
  width: 100%;
  height: 100%;
  background: var(--color-pure);
  border-radius: 28px;
  overflow: hidden;
}

.screen-content {
  height: 100%;
  display: flex;
  flex-direction: column;
  padding: 40px 12px 16px;
}

.screen-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.screen-logo {
  font-size: 14px;
  font-weight: 700;
  color: var(--color-black);
  letter-spacing: -0.02em;
}

.screen-status {
  font-size: 10px;
  font-weight: 500;
  color: var(--color-pure);
  background: var(--color-black);
  padding: 2px 8px;
  border-radius: 10px;
  animation: pulse 2s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.6; }
}

.screen-viewfinder {
  flex: 1;
  background: var(--color-gray-50);
  border-radius: 8px;
  position: relative;
  overflow: hidden;
}

.viewfinder-grid {
  position: absolute;
  inset: 0;
  background-image: 
    linear-gradient(var(--color-gray-200) 1px, transparent 1px),
    linear-gradient(90deg, var(--color-gray-200) 1px, transparent 1px);
  background-size: 33.33% 33.33%;
}

.viewfinder-center {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 40px;
  height: 40px;
  border: 2px solid var(--color-black);
  border-radius: 50%;
  opacity: 0.6;
}

.screen-controls {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  margin-top: 12px;
}

.control-btn {
  width: 32px;
  height: 32px;
  background: var(--color-gray-100);
  border-radius: 50%;
}

.control-btn-record {
  width: 48px;
  height: 48px;
  background: var(--color-black);
}

.gripper {
  position: absolute;
  bottom: 20px;
  left: 50%;
  transform: translateX(-50%);
}

.gripper-base {
  width: 60px;
  height: 20px;
  background: var(--color-gray-200);
  border-radius: 4px;
  margin: 0 auto;
}

.gripper-connector {
  width: 20px;
  height: 30px;
  background: var(--color-gray-100);
  margin: 0 auto;
  border-radius: 2px;
}

.gripper-arm {
  position: absolute;
  width: 8px;
  height: 50px;
  background: var(--color-gray-200);
  border-radius: 4px;
  bottom: 50px;
}

.gripper-arm-left {
  left: 8px;
  transform: rotate(-15deg);
  transform-origin: bottom center;
}

.gripper-arm-right {
  right: 8px;
  transform: rotate(15deg);
  transform-origin: bottom center;
}

.lens {
  position: absolute;
  top: 80px;
  right: 60px;
}

.lens-ring {
  width: 40px;
  height: 40px;
  background: var(--color-gray-800);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.lens-glass {
  width: 28px;
  height: 28px;
  background: var(--color-gray-300);
  border-radius: 50%;
}

@media (min-width: 768px) {
  .hero-container {
    grid-template-columns: 1fr 1fr;
    gap: 6rem;
  }

  .hero-content {
    text-align: left;
  }

  .hero-subtitle {
    margin: 0 0 2.5rem;
  }

  .hero-actions {
    flex-direction: row;
  }

  .hero-meta {
    justify-content: flex-start;
  }

  .hero-visual {
    max-width: 480px;
  }

  .iphone {
    width: 220px;
    height: 440px;
  }
}

@media (min-width: 1024px) {
  .hero-visual {
    max-width: 520px;
  }

  .iphone {
    width: 240px;
    height: 480px;
  }
}
</style>
