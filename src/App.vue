<script setup>
// Layout Components
import TheHeader from './components/layout/TheHeader.vue'
import TheFooter from './components/layout/TheFooter.vue'

// Section Components
import HeroSection from './components/sections/HeroSection.vue'
import TrustSection from './components/sections/TrustSection.vue'
import HowItWorksSection from './components/sections/HowItWorksSection.vue'
import ProductFeaturesSection from './components/sections/ProductFeaturesSection.vue'
import EconomicsSection from './components/sections/EconomicsSection.vue'
import PricingSection from './components/sections/PricingSection.vue'
import FAQSection from './components/sections/FAQSection.vue'
import PreOrderSection from './components/sections/PreOrderSection.vue'
</script>

<template>
  <div class="app">
    <TheHeader />
    
    <main>
      <HeroSection />
      <TrustSection />
      <HowItWorksSection />
      <ProductFeaturesSection />
      <EconomicsSection />
      <PricingSection />
      <FAQSection />
      <PreOrderSection />
    </main>
    
    <TheFooter />
  </div>
</template>

<style>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
}
</style>
