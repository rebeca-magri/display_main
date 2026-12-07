# 🎨 Display Main: HTML5 Semântico & CSS3 Moderno

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Acessibilidade](https://img.shields.io/badge/Acessibilidade-ARIA-2E7D32?style=for-the-badge)
![Design System](https://img.shields.io/badge/Arquitetura-Design%20Tokens-6A1B9A?style=for-the-badge)

## 1. Sobre o Projeto

Este repositório reúne uma coletânea de projetos e interfaces desenvolvidos como parte da minha jornada prática de aprendizado em **Desenvolvimento de Sistemas**, com foco em arquitetura Front-End, design responsivo e acessibilidade web. 

Ao longo desses exercícios, construí desde landing pages temáticas e guias interativos até vitrines de produtos, aplicando metodologias profissionais de organização de código (como **BEM** e **Design Tokens**) para entregar interfaces limpas, escaláveis e preparadas para o mundo real.

---

## 2. O que o Projeto Faz

O repositório está organizado em módulos independentes que exploram diferentes desafios de layout e interação na web:

* **HubIA (`index_2.html`):** Landing page institucional sobre Inteligência Artificial (Visão Computacional, PLN, IA Generativa e IA Preditiva) com cabeçalho fixo com efeito *glassmorphism* (`backdrop-filter: blur`), navegação por âncoras, alternância de direção de conteúdo, acordeão de FAQ nativo e layout 100% responsivo.
* **Guia Interativo de Modelos de Cores (`modo-cores.html`):** Painel interativo de tela cheia com menu lateral fixo que explora os sistemas de cores **RGB**, **CMYK** e as identidades visuais de grandes marcas (**Netflix**, **Google** e **Facebook**), incluindo paletas visuais com *hover* e perguntas frequentes estilizadas com efeito neon.
* **Showcase de Marcas — Natura (`index (1).html`):** Grade flexível e responsiva de cartões de produtos (*Kaiak*, *Essencial* e *Luna*) com bordas assimétricas, tipografia do Google Fonts (*Inter* e *Montserrat*) e botões interativos.
* **Seção de Produto — Motorola (`index_3.html`):** Layout dividido em duas colunas destacando especificações técnicas de bateria e carregamento rápido com hierarquia tipográfica clara.
* **Hero Sections & Página de Receita (`hero-section.html`, `fontes.html`):** Estruturas de treino focadas em alinhamento com Flexbox, listas ordenadas e organização visual.

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3 (Flexbox, Media Queries, Variáveis CSS, Animações e Pseudo-elementos)**

**Por que escolhi construir com base nativa (HTML5 e CSS3 puros)?**
Antes de adotar bibliotecas de componentes ou frameworks CSS, fiz a escolha intencional de dominar os fundamentos da web. Construir tudo com código nativo me garantiu controle total sobre o *box model*, especificidade de seletores, responsividade fluida e performance — resultando em páginas leves, de carregamento instantâneo e com **zero dependência externa**. Além disso, estruturei os estilos em arquivos modulares (`reset.css`, `design-system.css` / `variable.css`, `global.css` e `responsive.css`) utilizando **Design Tokens** (`:root`) e a metodologia **BEM** (Block Element Modifier) para facilitar a manutenção.

---

## 4. Boas Práticas (HTML Semântico e `aria-label`)

A qualidade estrutural e a inclusão digital foram pilares centrais no desenvolvimento dessas páginas:

* **HTML5 Semântico:** Substituí marcações genéricas por tags com significado claro para navegadores e motores de busca (SEO), utilizando `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` e listas estruturadas (`<ul>`, `<ol>`). Também utilizei as tags nativas `<details>` e `<summary>` para criar componentes de FAQ interativos sem precisar de JavaScript.
* **Acessibilidade com `aria-label` e `aria-labelledby`:** Para garantir uma navegação clara para pessoas que utilizam leitores de tela, apliquei atributos ARIA descritivos nas regiões visuais — como `aria-label="Visualização da Paleta RGB"` (e nas demais paletas de cores) — além de vincular títulos às suas respectivas seções de perguntas frequentes por meio de `aria-labelledby`, textos alternativos (`alt`) em imagens e escalas relativas (`rem`) que respeitam as preferências de zoom do usuário.

---

## 5. Como Executar Localmente

Como este projeto utiliza tecnologias web nativas, você não precisa instalar nenhuma dependência ou servidor complexo para visualizá-lo.

1. **Clone este repositório** no seu terminal:
   ```bash
   git clone [https://github.com/rebeca-magri/nome-do-repositorio.git](https://github.com/rebeca-magri/nome-do-repositorio.git)
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd nome-do-repositorio
   ```

3. **Abra no navegador:**
   * **Opção 1 (Direta):** Dê um duplo clique em qualquer um dos arquivos `.html` (como `modo-cores.html` ou `index_2.html`) para abri-lo diretamente no seu navegador padrão.
   * **Opção 2 (Com Live Server no VS Code — Recomendado):**
     1. Abra a pasta do projeto no **Visual Studio Code**.
     2. Vá até a aba de **Extensões** no menu lateral esquerdo (ou pressione `Ctrl + Shift + X`).
     3. Pesquise por **Live Server** (desenvolvido por *Ritwick Dey*) e clique em **Install**.
     4. Com o arquivo `.html` desejado aberto, clique no botão **Go Live** no canto inferior direito do VS Code para abrir o projeto com recarregamento automático.

---

## 6. Contato

Ficou com alguma dúvida ou quer conversar sobre oportunidades na área de desenvolvimento? Vamos nos conectar!

* **GitHub:** [github.com/rebeca-magri](https://github.com/rebeca-magri)
