<template>
  <div>
    <header class="navbar" :class="{ scrolled: isScrolled }">
      <div class="navbar-inner container">
        <a href="#home" class="navbar-logo">
          <img src="./assets/images/brand.jpeg" alt="Dev TH Logo" class="logo-img" />
        </a>
        <nav class="navbar-links">
          <a v-for="link in navLinks" :key="link.id" :href="'#' + link.id" class="nav-link" :class="{ active: activeSection === link.id }">
            {{ link.label }}
          </a>
        </nav>
        <a href="#contact" class="btn-primary navbar-cta">Contato</a>
        <button class="mobile-menu-btn" @click="menuOpen = !menuOpen" aria-label="Menu">
          <span></span><span></span><span></span>
        </button>
      </div>
      <div class="mobile-menu" :class="{ open: menuOpen }">
        <a v-for="link in navLinks" :key="link.id" :href="'#' + link.id" class="mobile-nav-link" @click="menuOpen = false">
          {{ link.label }}
        </a>
        <a href="#contact" class="btn-primary" style="text-align:center; margin-top: 0.5rem;" @click="menuOpen = false">Contato</a>
      </div>
    </header>

    <main>
      <Hero />
      <About />
      <Projects />
      <Skills />
      <Contact />
    </main>

    <footer class="footer">
      <div class="container footer-inner">
        <img src="./assets/images/brand.jpeg" alt="Dev TH" class="footer-logo" />
        <p class="footer-text">
          &copy; {{ new Date().getFullYear() }} Tiago Hinterholz. Feito com Vue 3.
        </p>
        <p class="footer-sub">Transformando ideias em <span style="color: var(--accent-cyan);">soluções digitais.</span></p>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Projects from './components/Projects.vue'
import Skills from './components/Skills.vue'
import Contact from './components/Contact.vue'

const navLinks = [
  { id: 'home',     label: 'Home' },
  { id: 'about',    label: 'Sobre' },
  { id: 'projects', label: 'Projetos' },
  { id: 'skills',   label: 'Skills' },
]

const isScrolled    = ref(false)
const activeSection = ref('home')
const menuOpen      = ref(false)

function onScroll() {
  isScrolled.value = window.scrollY > 40

  const sections = navLinks.map(l => document.getElementById(l.id)).filter(Boolean)
  const offset = 100
  for (let i = sections.length - 1; i >= 0; i--) {
    if (window.scrollY >= sections[i].offsetTop - offset) {
      activeSection.value = sections[i].id
      break
    }
  }
}

onMounted(() => window.addEventListener('scroll', onScroll))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 1rem 1.5rem;
  transition: all 0.3s ease;
}

.navbar.scrolled {
  background: rgba(10, 22, 40, 0.92);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border-subtle);
  padding: 0.6rem 1.5rem;
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.3);
}

.navbar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.navbar-logo {
  display: flex;
  align-items: center;
}

.logo-img {
  height: 126px;
  width: 126px;
  border-radius: 8px;
  object-fit: cover;
  transition: transform 0.25s ease;
}

.logo-img:hover {
  transform: scale(1.05);
}

.navbar-links {
  display: flex;
  gap: 2rem;
  align-items: center;
}

.nav-link {
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 0.9rem;
  font-weight: 500;
  transition: color 0.2s ease;
  position: relative;
  padding-bottom: 2px;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: var(--accent-cyan);
  transition: width 0.25s ease;
  border-radius: 1px;
}

.nav-link:hover,
.nav-link.active {
  color: var(--text-primary);
}

.nav-link:hover::after,
.nav-link.active::after {
  width: 100%;
}

.navbar-cta {
  font-size: 0.85rem;
  padding: 0.55rem 1.25rem;
  animation: pulse-glow 3s ease-in-out infinite;
}

.mobile-menu-btn {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.mobile-menu-btn span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: all 0.2s ease;
}

.mobile-menu {
  display: none;
  flex-direction: column;
  gap: 0.5rem;
  padding: 1rem 1.5rem 1.5rem;
  background: rgba(10, 22, 40, 0.97);
  border-top: 1px solid var(--border-subtle);
}

.mobile-nav-link {
  color: var(--text-secondary);
  text-decoration: none;
  font-size: 1rem;
  font-weight: 500;
  padding: 0.5rem 0;
  border-bottom: 1px solid var(--border-subtle);
  transition: color 0.2s ease;
}

.mobile-nav-link:hover {
  color: var(--accent-cyan);
}

.footer {
  background: var(--bg-secondary);
  border-top: 1px solid var(--border-subtle);
  padding: 3rem 1.5rem;
}

.footer-inner {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.75rem;
  text-align: center;
}

.footer-logo {
  height: 40px;
  width: 40px;
  border-radius: 8px;
  object-fit: cover;
  opacity: 0.7;
}

.footer-text {
  color: var(--text-muted);
  font-size: 0.875rem;
}

.footer-sub {
  color: var(--text-muted);
  font-size: 0.8rem;
}

@media (max-width: 768px) {
  .navbar-links,
  .navbar-cta {
    display: none;
  }

  .mobile-menu-btn {
    display: flex;
  }

  .mobile-menu.open {
    display: flex;
  }
}
</style>
