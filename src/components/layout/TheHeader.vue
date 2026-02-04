<script setup>
import { ref } from 'vue'
import { Menu, X } from 'lucide-vue-next'
import BaseButton from '../common/BaseButton.vue'

const isMenuOpen = ref(false)

const navLinks = [
  { label: 'Features', href: '#features' },
  { label: 'How It Works', href: '#how-it-works' },
  { label: 'Pricing', href: '#pricing' },
  { label: 'FAQ', href: '#faq' }
]

const toggleMenu = () => {
  isMenuOpen.value = !isMenuOpen.value
}

const closeMenu = () => {
  isMenuOpen.value = false
}

const scrollToPreOrder = () => {
  closeMenu()
  const el = document.getElementById('pre-order')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}
</script>

<template>
  <header class="header">
    <div class="header-container container">
      <a href="/" class="logo" aria-label="OZ Protocol Home">
        <span class="logo-text">OZ</span>
        <span class="logo-protocol">PROTOCOL</span>
      </a>

      <nav class="nav-desktop" aria-label="Main navigation">
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="nav-link"
        >
          {{ link.label }}
        </a>
      </nav>

      <div class="header-cta">
        <BaseButton variant="primary" size="sm" @click="scrollToPreOrder">
          Pre-Order
        </BaseButton>
      </div>

      <button
        class="menu-toggle"
        :aria-expanded="isMenuOpen"
        aria-controls="mobile-menu"
        aria-label="Toggle menu"
        @click="toggleMenu"
      >
        <Menu v-if="!isMenuOpen" :size="24" />
        <X v-else :size="24" />
      </button>
    </div>

    <Transition name="slide">
      <nav
        v-if="isMenuOpen"
        id="mobile-menu"
        class="nav-mobile"
        aria-label="Mobile navigation"
      >
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="nav-link-mobile"
          @click="closeMenu"
        >
          {{ link.label }}
        </a>
        <BaseButton
          variant="primary"
          class="mobile-cta"
          @click="scrollToPreOrder"
        >
          Pre-Order
        </BaseButton>
      </nav>
    </Transition>
  </header>
</template>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255, 255, 255, 0.98);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-gray-200);
}

.header-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 4.5rem;
}

.logo {
  display: flex;
  align-items: baseline;
  gap: 0.375rem;
  text-decoration: none;
  color: var(--color-black);
}

.logo-text {
  font-size: 1.5rem;
  font-weight: 700;
  letter-spacing: -0.04em;
}

.logo-protocol {
  font-size: 0.625rem;
  font-weight: 500;
  letter-spacing: 0.15em;
  color: var(--color-gray-400);
  text-transform: uppercase;
}

.nav-desktop {
  display: none;
  align-items: center;
  gap: 2.5rem;
}

.nav-link {
  font-size: 0.8125rem;
  font-weight: 500;
  color: var(--color-gray-500);
  text-decoration: none;
  transition: color 0.2s ease;
  letter-spacing: 0.01em;
}

.nav-link:hover {
  color: var(--color-black);
}

.header-cta {
  display: none;
}

.menu-toggle {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 0.5rem;
  background: none;
  border: none;
  color: var(--color-black);
  cursor: pointer;
}

.nav-mobile {
  display: flex;
  flex-direction: column;
  padding: 2rem;
  background: var(--color-pure);
  border-bottom: 1px solid var(--color-gray-200);
}

.nav-link-mobile {
  display: block;
  padding: 1rem 0;
  font-size: 1rem;
  font-weight: 500;
  color: var(--color-black);
  text-decoration: none;
  border-bottom: 1px solid var(--color-gray-100);
}

.nav-link-mobile:last-of-type {
  border-bottom: none;
}

.mobile-cta {
  margin-top: 2rem;
  width: 100%;
}

.slide-enter-active,
.slide-leave-active {
  transition: all 0.3s ease;
}

.slide-enter-from,
.slide-leave-to {
  opacity: 0;
  transform: translateY(-0.5rem);
}

@media (min-width: 768px) {
  .header-container {
    height: 5rem;
  }

  .nav-desktop {
    display: flex;
  }

  .header-cta {
    display: block;
  }

  .menu-toggle {
    display: none;
  }

  .nav-mobile {
    display: none;
  }
}
</style>
