<template>
  <section id="skills">
    <div class="container">
      <h2 class="section-title">Skills</h2>
      <div class="skills-grid">
        <div v-for="category in skills" :key="category.title" class="card skill-category">
          <div class="skill-cat-header">
            <span class="skill-cat-icon">{{ category.icon }}</span>
            <h3 class="skill-cat-title">{{ category.title }}</h3>
          </div>
          <ul class="skill-list">
            <li v-for="skill in category.items" :key="skill.name" class="skill-item">
              <div class="skill-info">
                <img v-if="skill.icon.includes('http')" :src="skill.icon" :alt="skill.name" class="skill-icon" />
                <span class="skill-name">{{ skill.name }}</span>
              </div>
              <div class="skill-bar-track">
                <div
                  class="skill-bar-fill"
                  :style="{ width: skill.level + '%' }"
                ></div>
              </div>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const skills = [
  {
    title: 'Backend',
    icon: '⚙️',
    items: [
      { name: 'Python',       icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg', level: 85 },
      { name: 'JavaScript',   icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg', level: 60 },
      { name: 'Django / DRF', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/django/django-plain.svg', level: 80 },
      { name: 'FastAPI',      icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/fastapi/fastapi-original.svg', level: 65 },
      { name: 'NestJS',       icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nestjs/nestjs-original.svg', level: 60 },
      { name: 'TypeScript',   icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg', level: 60 },
    ],
  },
  {
    title: 'Frontend',
    icon: '🎨',
    items: [
      { name: 'Vue 3',        icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vuejs/vuejs-original.svg', level: 70 },
      { name: 'JavaScript',   icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg', level: 72 },
      { name: 'React',        icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg', level: 60 },
      { name: 'Tailwind CSS', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg', level: 65 },
    ],
  },
  {
    title: 'Banco de Dados',
    icon: '🐘',
    items: [
      { name: 'PostgreSQL', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg', level: 75 },
      { name: 'MySQL',      icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg', level: 65 },
      { name: 'SQLite',     icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sqlite/sqlite-original.svg', level: 80 },
      { name: 'Redis',      icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redis/redis-original.svg', level: 45 },
    ],
  },
  {
    title: 'Outros',
    icon: '🔧',
    items: [
      { name: 'Docker',     icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg', level: 65 },
      { name: 'Linux',      icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg', level: 70 },
      { name: 'AWS / VPS',  icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/aws/aws-original.svg', level: 50 },
      { name: 'Git / GitHub', icon: 'https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg', level: 80 },
    ],
  },
]
</script>

<style scoped>
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}

.skill-category {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.skill-cat-header {
  display: flex;
  align-items: center;
  gap: 0.65rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--border-subtle);
}

.skill-cat-icon {
  font-size: 1.3rem;
}

.skill-cat-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text-primary);
}

.skill-list {
  list-style: none;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.skill-item {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

.skill-info {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.skill-emoji {
  font-size: 0.95rem;
}

.skill-name {
  font-size: 0.875rem;
  color: var(--text-secondary);
  font-weight: 500;
}

.skill-bar-track {
  height: 4px;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 2px;
  overflow: hidden;
}

.skill-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--accent-cyan-dark), var(--accent-cyan));
  border-radius: 2px;
  box-shadow: 0 0 8px rgba(0, 170, 255, 0.5);
  transition: width 1.2s ease;
}

.skill-icon {
  width: 20px;
  height: 20px;
}
</style>
