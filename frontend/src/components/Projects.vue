<template>
  <section id="projects" style="background: var(--bg-secondary);">
    <div class="container">
      <h2 class="section-title">Projetos</h2>
      <div class="projects-grid">
        <div v-for="project in projects" :key="project.title" class="card project-card">
          <div class="project-header">
            <span class="project-icon">{{ project.icon }}</span>
            <div class="project-links">
              <a :href="project.githubBackend" target="_blank" rel="noopener" class="btn-ghost">
                <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.44 9.8 8.2 11.39.6.11.82-.26.82-.58v-2.17c-3.34.72-4.04-1.61-4.04-1.61-.54-1.37-1.33-1.74-1.33-1.74-1.09-.74.08-.73.08-.73 1.2.08 1.84 1.24 1.84 1.24 1.07 1.83 2.8 1.3 3.48.99.11-.78.42-1.3.76-1.6-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.13-.3-.54-1.52.12-3.17 0 0 1.01-.32 3.3 1.23a11.5 11.5 0 0 1 3-.4c1.02 0 2.04.13 3 .4 2.28-1.55 3.29-1.23 3.29-1.23.66 1.65.25 2.87.12 3.17.77.84 1.24 1.91 1.24 3.22 0 4.61-2.81 5.63-5.48 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.22.7.83.58C20.56 21.8 24 17.3 24 12c0-6.63-5.37-12-12-12z"/></svg>
                Backend
              </a>
              <a :href="project.githubFrontend" target="_blank" rel="noopener" class="btn-ghost">
                <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.3 3.44 9.8 8.2 11.39.6.11.82-.26.82-.58v-2.17c-3.34.72-4.04-1.61-4.04-1.61-.54-1.37-1.33-1.74-1.33-1.74-1.09-.74.08-.73.08-.73 1.2.08 1.84 1.24 1.84 1.24 1.07 1.83 2.8 1.3 3.48.99.11-.78.42-1.3.76-1.6-2.67-.3-5.47-1.33-5.47-5.93 0-1.31.47-2.38 1.24-3.22-.13-.3-.54-1.52.12-3.17 0 0 1.01-.32 3.3 1.23a11.5 11.5 0 0 1 3-.4c1.02 0 2.04.13 3 .4 2.28-1.55 3.29-1.23 3.29-1.23.66 1.65.25 2.87.12 3.17.77.84 1.24 1.91 1.24 3.22 0 4.61-2.81 5.63-5.48 5.92.43.37.81 1.1.81 2.22v3.29c0 .32.22.7.83.58C20.56 21.8 24 17.3 24 12c0-6.63-5.37-12-12-12z"/></svg>
                Frontend
              </a>
              <button v-if="project.demo" type="button" class="btn-ghost" @click="activeVideo = project">
                <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M18 13v6a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h6"/><polyline points="15 3 21 3 21 9"/><line x1="10" y1="14" x2="21" y2="3"/></svg>
                Demo
              </button>
              <span v-else class="btn-ghost btn-ghost-disabled">
                <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><polygon points="5 3 19 12 5 21 5 3"/></svg>
                Vídeo em breve
              </span>
            </div>
          </div>
          <h3 class="project-title">{{ project.title }}</h3>
          <p class="project-desc">{{ project.description }}</p>
          <div class="project-stack">
            <span v-for="tech in project.stack" :key="tech" class="stack-tag">{{ tech }}</span>
          </div>
        </div>
      </div>
    </div>

    <div v-if="activeVideo" class="video-modal-backdrop" @click.self="activeVideo = null">
      <div class="video-modal">
        <button type="button" class="video-modal-close" @click="activeVideo = null" aria-label="Fechar">✕</button>
        <h3 class="video-modal-title">{{ activeVideo.title }}</h3>
        <video :src="activeVideo.demo" controls autoplay class="video-modal-player"></video>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const activeVideo = ref(null)

const projects = [
  {
    icon: '🔧',
    title: 'Sistema de Gestão para Oficinas',
    description: 'Plataforma de gestão para oficinas e prestadoras de serviço automotivo: orçamentos, ordens de serviço, veículos por cliente, fornecedores e catálogo de produtos/serviços, com API REST em Django + DRF e painel administrativo customizado.',
    stack: ['Django', 'DRF', 'PostgreSQL', 'React', 'Docker'],
    githubBackend: 'https://github.com/tiagohinterholz/factory_backend',
    githubFrontend: 'https://github.com/tiagohinterholz/factory_frontend',
    demo: 'https://res.cloudinary.com/okkjzc4a/video/upload/v1785352361/factory-demo_zrj5fx.webm',
  },
  {
    icon: '🔨',
    title: 'Plataforma de Leilões em Tempo Real',
    description: 'Leilões com lances via WebSocket, extensão automática de tempo (anti-sniping), lock distribuído no Redis para concorrência e processamento assíncrono com Celery. Arquitetura de monólito modular orientado a domínio (DDD) em FastAPI.',
    stack: ['FastAPI', 'PostgreSQL', 'Redis', 'Celery', 'WebSocket', 'Vue 3'],
    githubBackend: 'https://github.com/tiagohinterholz/auction_platform_fast_api',
    githubFrontend: 'https://github.com/tiagohinterholz/auction_platform_frontend',
    demo: 'https://res.cloudinary.com/okkjzc4a/video/upload/v1785352345/auction-demo_ktleol.webm',
  },
  {
    icon: '✅',
    title: 'Taskly — Gestão de Tarefas',
    description: 'Projetos e tarefas com kanban drag-and-drop, tags e anexos. Autenticação própria via JWT em cookie httpOnly, storage desacoplado (local/S3) e testes de integração contra Postgres real.',
    stack: ['FastAPI', 'SQLAlchemy', 'PostgreSQL', 'React', 'TanStack Query'],
    githubBackend: 'https://github.com/tiagohinterholz/taskly-backend',
    githubFrontend: 'https://github.com/tiagohinterholz/taskly-frontend',
    demo: 'https://res.cloudinary.com/okkjzc4a/video/upload/v1785352627/taskly-demo_rympjn.webm',
  }
]
</script>

<style scoped>
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 1.5rem;
}

.project-card {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.project-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.project-icon {
  font-size: 2rem;
}

.project-links {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.btn-ghost-disabled {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  opacity: 0.5;
  cursor: default;
}

.project-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
}

.project-desc {
  color: var(--text-secondary);
  font-size: 0.9rem;
  line-height: 1.7;
  flex: 1;
}

.project-stack {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
  margin-top: auto;
}

.stack-tag {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--accent-cyan);
  background: rgba(0, 170, 255, 0.08);
  border: 1px solid rgba(0, 170, 255, 0.2);
  padding: 0.2rem 0.6rem;
  border-radius: 4px;
}

.video-modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 1.5rem;
  z-index: 1000;
}

.video-modal {
  position: relative;
  width: 100%;
  max-width: 900px;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 1.5rem;
}

.video-modal-title {
  color: var(--text-primary);
  font-size: 1.1rem;
  font-weight: 700;
  margin-bottom: 1rem;
  padding-right: 2rem;
}

.video-modal-player {
  width: 100%;
  max-height: 70vh;
  border-radius: 8px;
  display: block;
  background: #000;
}

.video-modal-close {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid var(--border-subtle);
  color: var(--text-secondary);
  border-radius: 6px;
  width: 2rem;
  height: 2rem;
  cursor: pointer;
  line-height: 1;
}

.video-modal-close:hover {
  color: var(--accent-cyan);
  border-color: var(--border-glow);
}
</style>
