<script setup>
import { Twitter, MessageCircle, Github } from 'lucide-vue-next'

const currentYear = new Date().getFullYear()

const socialLinks = [
  { icon: Twitter, label: 'Twitter', href: '#' },
  { icon: MessageCircle, label: 'Discord', href: '#' },
  { icon: Github, label: 'GitHub', href: '#' }
]

const footerLinks = [
  { label: 'Privacy Policy', href: '#' },
  { label: 'Terms of Service', href: '#' },
  { label: 'Contact', href: '#' }
]
</script>

<template>
  <footer class="footer">
    <div class="footer-container container">
      <div class="footer-main">
        <div class="footer-brand">
          <a href="/" class="logo" aria-label="OZ Protocol Home">
            <span class="logo-text">OZ</span>
            <span class="logo-protocol">PROTOCOL</span>
          </a>
          <p class="footer-tagline">
            The Hugging Face of Physical AI
          </p>
        </div>

        <div class="footer-social">
          <a
            v-for="social in socialLinks"
            :key="social.label"
            :href="social.href"
            :aria-label="social.label"
            class="social-link"
          >
            <component :is="social.icon" :size="18" />
          </a>
        </div>
      </div>

      <hr class="divider" />

      <div class="footer-bottom">
        <p class="copyright">
          &copy; {{ currentYear }} OZ Protocol. All rights reserved.
        </p>
        <nav class="footer-links" aria-label="Footer navigation">
          <a
            v-for="link in footerLinks"
            :key="link.label"
            :href="link.href"
            class="footer-link"
          >
            {{ link.label }}
          </a>
        </nav>
      </div>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background: var(--color-gray-50);
  padding: 4rem 0 2.5rem;
}

.footer-container {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

.footer-main {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 2rem;
  text-align: center;
}

.logo {
  display: flex;
  align-items: baseline;
  gap: 0.375rem;
  text-decoration: none;
  color: var(--color-black);
}

.logo-text {
  font-size: 1.25rem;
  font-weight: 700;
  letter-spacing: -0.04em;
}

.logo-protocol {
  font-size: 0.5625rem;
  font-weight: 500;
  letter-spacing: 0.15em;
  color: var(--color-gray-400);
  text-transform: uppercase;
}

.footer-tagline {
  font-size: 0.875rem;
  color: var(--color-gray-500);
  margin: 0.5rem 0 0;
}

.footer-social {
  display: flex;
  gap: 1rem;
}

.social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: 50%;
  background: var(--color-pure);
  color: var(--color-gray-500);
  border: 1px solid var(--color-gray-200);
  transition: all 0.2s ease;
}

.social-link:hover {
  color: var(--color-black);
  border-color: var(--color-black);
}

.divider {
  height: 1px;
  background: var(--color-gray-200);
  border: none;
  margin: 0;
}

.footer-bottom {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  text-align: center;
}

.copyright {
  font-size: 0.8125rem;
  color: var(--color-gray-400);
  margin: 0;
}

.footer-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 2rem;
}

.footer-link {
  font-size: 0.8125rem;
  color: var(--color-gray-500);
  text-decoration: none;
  transition: color 0.2s ease;
}

.footer-link:hover {
  color: var(--color-black);
}

@media (min-width: 768px) {
  .footer {
    padding: 5rem 0 3rem;
  }

  .footer-main {
    flex-direction: row;
    justify-content: space-between;
    align-items: flex-start;
    text-align: left;
  }

  .footer-bottom {
    flex-direction: row;
    justify-content: space-between;
    text-align: left;
  }
}
</style>
