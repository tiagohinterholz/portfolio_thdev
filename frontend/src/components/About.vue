<template>
  <section id="about">
    <div class="container about-grid">
      <div class="about-text">
        <h2 class="section-title" style="text-align:left; margin-bottom: 1.5rem;">Sobre Mim</h2>
        <p class="about-desc">
          Desenvolvedor Fullstack, especializado em Backend, com foco em
          <span class="highlight">Python e JavaScript</span>, <span class="highlight">APIs REST</span> e sistemas escaláveis.
          Apaixonado por resolver problemas reais com tecnologia limpa e eficiente.
        </p>
        <p class="about-desc" style="margin-top: 1rem;">
          Atualmente construindo projetos fullstack com <span class="highlight">Django e/ou NestJS jutamente com React ou VueJS</span>,
          explorando arquiteturas robustas e integrações em tempo real.
        </p>
        <div class="about-badges">
          <span v-for="tech in techs" :key="tech.name" class="badge">
            <img v-if="tech.icon.includes('http')" :src="tech.icon" :alt="tech.name" class="icon-img" />
            {{ tech.name }}
          </span>
        </div>
      </div>
      <div class="about-visual">
        <div class="about-img-wrapper">
          <div class="about-img-glow"></div>
          <div class="about-img-placeholder">
            <div class="about-img-wrapper">
              <img src="/src/assets/images/eu.png" alt="Tiago Hinterholz" class="about-img" />
            </div>
          </div>
        </div>
        <div class="about-stats">
          <div class="stat-card" v-for="s in stats" :key="s.label">
            <span class="stat-num">{{ s.value }}</span>
            <span class="stat-label">{{ s.label }}</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const techs = [
  { name: 'Python', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg' },
  { name: 'Django', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/django/django-plain.svg' },
  { name: 'FastAPI', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg' },
  { name: 'JavaScript', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg' },
  { name: 'NestJS', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nestjs/nestjs-original.svg' },
  { name: 'React', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg' },
  { name: 'VueJS', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vuejs/vuejs-original.svg' },
  { name: 'PostgreSQL', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg' },
  { name: 'Docker', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg' },
  { name: 'Git', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg' },
]

const stats = [
  { value: '3+', label: 'Anos de estudo' },
  { value: '10+', label: 'Projetos' },
  { value: '100%', label: 'Dedicação' },
]
</script>

<style scoped>
.about-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 12px;
}

.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
}

.about-desc {
  color: var(--text-secondary);
  font-size: 1.05rem;
  line-height: 1.8;
}

.highlight {
  color: var(--accent-cyan);
  font-weight: 600;
}

.about-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 2rem;
}

.about-visual {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.about-img-wrapper {
  position: relative;
  border-radius: 16px;
  overflow: hidden;
  aspect-ratio: 4/3;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  display: flex;
  align-items: center;
  justify-content: center;
}

.about-img-glow {
  position: absolute;
  inset: -30px;
  background: radial-gradient(circle at 50% 50%, rgba(0, 170, 255, 0.08), transparent 70%);
}

.about-img-placeholder {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  color: var(--text-muted);
  font-size: 0.85rem;
  z-index: 1;
}

.about-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.icon-img {
  width: 20px;
  height: 20px;
}

.stat-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 1.25rem 1rem;
  text-align: center;
  transition: all 0.25s ease;
}

.stat-card:hover {
  border-color: var(--border-glow);
  background: var(--bg-card-hover);
}

.stat-num {
  display: block;
  font-size: 1.8rem;
  font-weight: 800;
  color: var(--accent-cyan);
  line-height: 1;
}

.stat-label {
  display: block;
  font-size: 0.75rem;
  color: var(--text-muted);
  margin-top: 0.35rem;
}

@media (max-width: 768px) {
  .about-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .section-title {
    text-align: center !important;
  }
}
</style>
