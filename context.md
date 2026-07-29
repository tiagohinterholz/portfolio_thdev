# 📦 Portfólio TH Dev — Arquitetura e Stack

## 🎯 Objetivo

Criar um site de portfólio moderno, responsivo e performático para apresentar projetos, habilidades e contatos, utilizando Vue.js e seguindo uma abordagem simples (landing page com seções).

---

# 🧠 Arquitetura escolhida

## Tipo de aplicação

* Landing Page (Single Page com seções)
* Navegação por scroll (sem múltiplas rotas inicialmente)

## Abordagem

* Componentização com Vue 3
* Estrutura modular e escalável
* Foco em performance e simplicidade

---

# ⚙️ Stack de tecnologia

## Frontend

* Vue 3 (Composition API)
* Vite (build tool)
* JavaScript (ES6+)

## Estilização

* Tailwind CSS (recomendado)
  ou
* CSS puro (caso queira controle total)

## Extras (opcional)

* VueUse (utilitários)
* AOS (Animate on Scroll) ou Framer Motion equivalente

---

# 🚀 Deploy

* Vercel (recomendado)
  ou
* Netlify

---

# 📁 Estrutura do projeto

```
/portfolio-th-dev
│
├── /public
│   └── favicon.ico
│
├── /src
│   │
│   ├── /assets
│   │   ├── images
│   │   └── styles
│   │
│   ├── /components
│   │   ├── Hero.vue
│   │   ├── About.vue
│   │   ├── Projects.vue
│   │   ├── Skills.vue
│   │   └── Contact.vue
│   │
│   ├── App.vue
│   └── main.js
│
├── index.html
├── package.json
└── vite.config.js
```

---

# 🧩 Estrutura da página

## 1. Hero

* Nome
* Slogan
* Botões (Projetos / Contato)

## 2. Sobre

* Breve descrição profissional
* Tecnologias principais

## 3. Projetos

* Cards com:

  * Nome
  * Descrição
  * Stack
  * Links (GitHub / Demo)

## 4. Skills

* Backend
* Frontend
* Banco
* Outros

## 5. Contato

* LinkedIn
* GitHub
* Email

---

# 🎨 Identidade visual

## Cores

* Fundo: azul escuro
* Primária: azul claro (marca)
* Texto: branco
* Secundário: cinza

## Estilo

* Minimalista
* Tech
* Alto contraste
* Tipografia limpa

---

# 🔧 Boas práticas

* Componentes pequenos e reutilizáveis
* Separação de responsabilidades
* Código limpo e legível
* Responsividade desde o início
* Uso de props para dados dinâmicos

---

# 📈 Possíveis evoluções

* Página individual de projetos
* Integração com API (ex: GitHub)
* Animações avançadas
* Dark/Light mode
* Blog técnico
* Internacionalização (i18n)

---

# 🧭 Próximos passos

1. Criar projeto com Vite + Vue
2. Configurar Tailwind
3. Criar estrutura de componentes
4. Implementar Hero
5. Evoluir seção por seção

---

# 💡 Observação final

A prioridade não é complexidade, e sim:

* Clareza
* Qualidade visual
* Boa apresentação dos projetos

Esse portfólio é sua vitrine profissional.
