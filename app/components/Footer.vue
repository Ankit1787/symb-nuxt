<template>
  <footer class="site-footer">
    <div class="footer-columns">
      <div class="footer-brand">
        <NuxtLink to="/" class="brand" aria-label="uteach home">
          <span class="brand-mark"></span>
          <span>teach</span>
        </NuxtLink>
      </div>
      <section v-for="group in linkGroups" :key="group.title" class="footer-group">
        <h2>{{ group.title }}</h2>
        <a v-for="link in group.links" :key="link" href="#">{{ link }}</a>
      </section>
    </div>
    <div class="footer-bottom">
      <p>uteach @ 2023. All rights reserved.</p>
      <nav aria-label="Footer navigation">
        <a href="#">Terms</a>
        <a href="#">Privacy</a>
        <a href="#">EN</a>
        <a href="#">EUR</a>
      </nav>
    </div>
  </footer>
</template>

<script setup lang="ts">
const linkGroups = [
  { title: 'Product', links: ['Pricing', 'Overview', 'Browse', 'Accessibility'] },
  { title: 'Solutions', links: ['Brainstorming', 'Ideation', 'Wireframing', 'Research'] },
  { title: 'Resources', links: ['Help Center', 'Blog', 'Tutorials', 'FAQs'] },
  { title: 'Support', links: ['Contact Us', 'Developers', 'Documentation', 'Integrations'] },
  { title: 'Company', links: ['About', 'Press', 'Events', 'Request Demo'] },
]
</script>

<style scoped>
.site-footer {
  padding: 0 16px;
  background: #0f172a;
  color: #e2e8f0;
}

.footer-columns {
  display: grid;
  grid-template-columns: 1.4fr repeat(5, 1fr);
  gap: 32px;
  max-width: 1280px;
  margin: 0 auto;
  padding: 48px 0;
  border-bottom: 1px solid #334155;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 2px;
  color: #fff;
  font-size: 32px;
  font-weight: 800;
  line-height: 1.1;
  text-decoration: none;
}

.brand-mark {
  width: 21px;
  height: 21px;
  border: 5px solid #ea580c;
  border-top-color: transparent;
  border-right-color: transparent;
  border-radius: 50%;
  transform: rotate(-45deg);
}

.footer-group {
  display: flex;
  flex-direction: column;
  gap: 18px;
}

.footer-group h2 {
  margin: 0;
  color: #fff;
  font-size: 16px;
  line-height: 1.1;
}

.footer-group a,
.footer-bottom a {
  color: #e2e8f0;
  font-size: 16px;
  line-height: 1.4;
  text-decoration: none;
}

.footer-bottom {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  max-width: 1280px;
  margin: 0 auto;
  padding: 24px 0;
}

.footer-bottom p { margin: 0; }

.footer-bottom nav {
  display: flex;
  align-items: center;
  gap: 32px;
}

@media (max-width: 900px) {
  .footer-columns { grid-template-columns: 1fr; }
  .footer-bottom {
    align-items: flex-start;
    flex-direction: column;
  }
  .footer-bottom nav {
    width: 100%;
    justify-content: space-between;
    gap: 12px;
  }
}
</style>
