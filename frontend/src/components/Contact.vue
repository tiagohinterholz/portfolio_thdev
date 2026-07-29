<template>
  <section id="contact" style="background: var(--bg-secondary);">
    <div class="container">
      <h2 class="section-title">Contato</h2>
      <p class="contact-subtitle">
        Quer conversar sobre um projeto ou oportunidade? Me chama!
      </p>
      <div class="contact-grid">
        <a
          v-for="link in contacts"
          :key="link.label"
          :href="link.href"
          target="_blank"
          rel="noopener"
          class="contact-card card"
        >
          <div class="contact-icon-wrap">
            <span class="contact-icon" v-html="link.svg"></span>
          </div>
          <div class="contact-info">
            <span class="contact-label">{{ link.label }}</span>
            <span class="contact-handle">{{ link.handle }}</span>
          </div>
          <svg class="contact-arrow" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path d="M5 12h14M12 5l7 7-7 7"/>
          </svg>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
const contacts = [
  {
    label: 'LinkedIn',
    handle: 'in/tiago-hinterholz',
    href: 'https://linkedin.com/in/tiago-hinterholz',
    svg: `<svg width="26" height="26" fill="currentColor" viewBox="0 0 24 24"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 0 1-2.063-2.065 2.064 2.064 0 1 1 2.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>`,
  },
  {
    label: 'GitHub',
    handle: 'tiagohinterholz',
    href: 'https://github.com/tiagohinterholz',
    svg: `<svg width="26" height="26" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.44 9.8 8.2 11.39.6.11.82-.26.82-.58v-2.17c-3.34.72-4.04-1.61-4.04-1.61-.54-1.37-1.33-1.74-1.33-1.74-1.09-.74.08-.73.08-.73 1.2.08 1.84 1.24 1.84 1.24 1.07 1.83 2.8 1.3 3.48.99.11-.78.42-1.3.76-1.6-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.12-.3-.54-1.52.12-3.17 0 0 1.01-.32 3.3 1.23a11.5 11.5 0 0 1 3-.4c1.02 0 2.04.13 3 .4 2.28-1.55 3.29-1.23 3.29-1.23.66 1.65.25 2.87.12 3.17.77.84 1.24 1.91 1.24 3.22 0 4.61-2.81 5.63-5.48 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.22.7.83.58C20.56 21.8 24 17.3 24 12c0-6.63-5.37-12-12-12z"/></svg>`,
  },
  {
    label: 'Email',
    handle: 'fh.tiago@gmail.com',
    href: 'mailto:fh.tiago@gmail.com',
    svg: `<svg width="26" height="26" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>`,
  },
]
</script>

<style scoped>
.contact-subtitle {
  text-align: center;
  color: var(--text-secondary);
  font-size: 1.05rem;
  margin-top: -1.5rem;
  margin-bottom: 3rem;
}

.contact-grid {
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 600px;
  margin: 0 auto;
}

.contact-card {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  text-decoration: none;
  cursor: pointer;
  padding: 1.25rem 1.5rem;
}

.contact-icon-wrap {
  width: 52px;
  height: 52px;
  border-radius: 12px;
  background: rgba(0, 170, 255, 0.08);
  border: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-cyan);
  flex-shrink: 0;
  transition: all 0.25s ease;
}

.contact-card:hover .contact-icon-wrap {
  background: rgba(0, 170, 255, 0.15);
  border-color: var(--border-glow);
  box-shadow: 0 0 16px rgba(0, 170, 255, 0.2);
}

.contact-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.contact-label {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-muted);
  text-transform: uppercase;
  letter-spacing: 0.08em;
}

.contact-handle {
  font-size: 1rem;
  font-weight: 600;
  color: var(--text-primary);
}

.contact-arrow {
  color: var(--text-muted);
  transition: transform 0.2s ease, color 0.2s ease;
}

.contact-card:hover .contact-arrow {
  transform: translateX(4px);
  color: var(--accent-cyan);
}
</style>
