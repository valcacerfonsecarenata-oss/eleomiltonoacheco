[index (6).html](https://github.com/user-attachments/files/26845391/index.6.html)
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Eleomilton Pereira Pacheco | Portfólio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --bg:        #0b0f14;
      --surface:   #111720;
      --border:    #1e2a38;
      --accent:    #3bdfb4;
      --accent2:   #5b8dee;
      --text:      #e8edf3;
      --muted:     #7a8fa6;
      --font-head: 'Syne', sans-serif;
      --font-body: 'DM Sans', sans-serif;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: var(--font-body);
      font-size: 16px;
      line-height: 1.7;
      overflow-x: hidden;
    }

    /* ── NOISE OVERLAY ─────────────────────────── */
    body::before {
      content: '';
      position: fixed; inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 999;
      opacity: 0.35;
    }

    /* ── HEADER / NAV ──────────────────────────── */
    header {
      position: fixed; top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex; align-items: center; justify-content: space-between;
      padding: 1.2rem 5vw;
      background: rgba(11, 15, 20, 0.82);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid var(--border);
    }

    .logo {
      font-family: var(--font-head);
      font-size: 1.05rem;
      font-weight: 800;
      letter-spacing: 0.02em;
      color: var(--text);
      text-decoration: none;
    }
    .logo span { color: var(--accent); }

    nav { display: flex; gap: 2rem; }
    nav a {
      font-size: 0.875rem;
      font-weight: 500;
      color: var(--muted);
      text-decoration: none;
      letter-spacing: 0.04em;
      text-transform: uppercase;
      transition: color 0.2s;
      position: relative;
    }
    nav a::after {
      content: '';
      position: absolute; bottom: -3px; left: 0; right: 0; height: 1px;
      background: var(--accent);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.3s;
    }
    nav a:hover { color: var(--text); }
    nav a:hover::after { transform: scaleX(1); }

    /* ── HERO ──────────────────────────────────── */
    #hero {
      min-height: 100vh;
      display: flex; align-items: center;
      padding: 6rem 5vw 4rem;
      position: relative;
      overflow: hidden;
    }

    .hero-glow {
      position: absolute;
      width: 600px; height: 600px;
      border-radius: 50%;
      filter: blur(120px);
      pointer-events: none;
    }
    .hero-glow-1 {
      background: rgba(59, 223, 180, 0.12);
      top: -100px; right: -100px;
      animation: floatA 10s ease-in-out infinite alternate;
    }
    .hero-glow-2 {
      background: rgba(91, 141, 238, 0.1);
      bottom: -80px; left: -80px;
      animation: floatB 12s ease-in-out infinite alternate;
    }

    @keyframes floatA { from { transform: translate(0, 0); } to { transform: translate(-40px, 40px); } }
    @keyframes floatB { from { transform: translate(0, 0); } to { transform: translate(30px, -30px); } }

    .hero-content { position: relative; max-width: 720px; }

    .hero-badge {
      display: inline-flex; align-items: center; gap: 0.5rem;
      background: rgba(59, 223, 180, 0.08);
      border: 1px solid rgba(59, 223, 180, 0.25);
      border-radius: 100px;
      padding: 0.35rem 1rem;
      font-size: 0.8rem;
      font-weight: 500;
      color: var(--accent);
      letter-spacing: 0.06em;
      text-transform: uppercase;
      margin-bottom: 1.8rem;
      animation: fadeUp 0.8s ease both;
    }
    .hero-badge .dot {
      width: 6px; height: 6px; border-radius: 50%;
      background: var(--accent);
      animation: pulse 2s ease infinite;
    }
    @keyframes pulse {
      0%, 100% { opacity: 1; transform: scale(1); }
      50%       { opacity: 0.4; transform: scale(0.7); }
    }

    h1 {
      font-family: var(--font-head);
      font-size: clamp(2.8rem, 7vw, 5.5rem);
      font-weight: 800;
      line-height: 1.05;
      letter-spacing: -0.02em;
      animation: fadeUp 0.8s 0.1s ease both;
    }
    h1 em {
      font-style: normal;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-sub {
      margin-top: 1.4rem;
      font-size: 1.1rem;
      color: var(--muted);
      max-width: 520px;
      animation: fadeUp 0.8s 0.2s ease both;
    }

    .hero-cta {
      margin-top: 2.5rem;
      display: flex; gap: 1rem; flex-wrap: wrap;
      animation: fadeUp 0.8s 0.3s ease both;
    }

    .btn {
      display: inline-flex; align-items: center; gap: 0.5rem;
      padding: 0.75rem 1.75rem;
      border-radius: 8px;
      font-family: var(--font-body);
      font-size: 0.9rem;
      font-weight: 500;
      text-decoration: none;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .btn:hover { transform: translateY(-2px); }

    .btn-primary {
      background: var(--accent);
      color: #0b0f14;
      box-shadow: 0 0 30px rgba(59, 223, 180, 0.3);
    }
    .btn-primary:hover { box-shadow: 0 0 40px rgba(59, 223, 180, 0.5); }

    .btn-ghost {
      border: 1px solid var(--border);
      color: var(--text);
      background: transparent;
    }
    .btn-ghost:hover { border-color: var(--accent); color: var(--accent); }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(20px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    /* ── SECTIONS ──────────────────────────────── */
    section {
      padding: 6rem 5vw;
    }

    .section-label {
      display: inline-block;
      font-size: 0.75rem;
      font-weight: 600;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent);
      margin-bottom: 0.75rem;
    }

    .section-title {
      font-family: var(--font-head);
      font-size: clamp(2rem, 4vw, 3rem);
      font-weight: 800;
      line-height: 1.1;
      letter-spacing: -0.02em;
      margin-bottom: 1rem;
    }

    .divider {
      width: 48px; height: 3px;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      border-radius: 2px;
      margin-bottom: 2.5rem;
    }

    /* ── SOBRE MIM ─────────────────────────────── */
    #sobre {
      background: var(--surface);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }

    .sobre-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 4rem;
      align-items: start;
      max-width: 1100px;
    }

    .sobre-text p {
      color: var(--muted);
      margin-bottom: 1rem;
      font-size: 1rem;
    }

    .chips {
      display: flex; flex-wrap: wrap; gap: 0.6rem;
      margin-top: 2rem;
    }
    .chip {
      background: rgba(59, 223, 180, 0.07);
      border: 1px solid rgba(59, 223, 180, 0.2);
      color: var(--accent);
      border-radius: 6px;
      padding: 0.3rem 0.8rem;
      font-size: 0.82rem;
      font-weight: 500;
    }

    .info-cards {
      display: flex; flex-direction: column; gap: 1rem;
    }
    .info-card {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem 1.5rem;
      display: flex; align-items: center; gap: 1rem;
      transition: border-color 0.2s;
    }
    .info-card:hover { border-color: rgba(59, 223, 180, 0.4); }
    .info-icon {
      font-size: 1.5rem;
      flex-shrink: 0;
    }
    .info-card-text small {
      display: block;
      font-size: 0.75rem;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.08em;
      margin-bottom: 0.15rem;
    }
    .info-card-text strong {
      font-size: 0.95rem;
      font-weight: 500;
    }

    /* ── PROJETOS ──────────────────────────────── */
    #projetos { max-width: 1200px; margin: 0 auto; }

    .projetos-header { max-width: 600px; margin-bottom: 3rem; }

    #projects-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 1.5rem;
    }

    .project-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 2rem;
      display: flex; flex-direction: column;
      gap: 1rem;
      transition: transform 0.25s, border-color 0.25s, box-shadow 0.25s;
      position: relative;
      overflow: hidden;
    }
    .project-card::before {
      content: '';
      position: absolute; top: 0; left: 0; right: 0; height: 2px;
      background: linear-gradient(90deg, var(--accent), var(--accent2));
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.3s;
    }
    .project-card:hover {
      transform: translateY(-4px);
      border-color: rgba(59, 223, 180, 0.3);
      box-shadow: 0 16px 40px rgba(0,0,0,0.3);
    }
    .project-card:hover::before { transform: scaleX(1); }

    .project-icon {
      font-size: 2rem;
      width: 52px; height: 52px;
      background: rgba(59, 223, 180, 0.08);
      border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
    }

    .project-status {
      display: inline-block;
      font-size: 0.72rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 0.2rem 0.6rem;
      border-radius: 100px;
    }
    .status-em-desenvolvimento {
      background: rgba(251, 191, 36, 0.12);
      color: #fbbf24;
      border: 1px solid rgba(251, 191, 36, 0.25);
    }
    .status-concluído {
      background: rgba(59, 223, 180, 0.1);
      color: var(--accent);
      border: 1px solid rgba(59, 223, 180, 0.25);
    }

    .project-title {
      font-family: var(--font-head);
      font-size: 1.15rem;
      font-weight: 700;
      line-height: 1.3;
    }

    .project-desc {
      font-size: 0.9rem;
      color: var(--muted);
      flex: 1;
    }

    .project-tags {
      display: flex; flex-wrap: wrap; gap: 0.4rem;
    }
    .tag {
      background: rgba(91, 141, 238, 0.08);
      border: 1px solid rgba(91, 141, 238, 0.2);
      color: var(--accent2);
      border-radius: 4px;
      padding: 0.2rem 0.55rem;
      font-size: 0.75rem;
    }

    .project-link {
      margin-top: 0.5rem;
      display: inline-flex; align-items: center; gap: 0.4rem;
      color: var(--accent);
      font-size: 0.85rem;
      font-weight: 500;
      text-decoration: none;
      opacity: 0.8;
      transition: opacity 0.2s;
    }
    .project-link:hover { opacity: 1; }

    /* ── FOOTER ────────────────────────────────── */
    footer {
      border-top: 1px solid var(--border);
      padding: 3rem 5vw;
      display: flex; align-items: center; justify-content: space-between;
      flex-wrap: wrap;
      gap: 1.5rem;
    }

    .footer-brand {
      font-family: var(--font-head);
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--muted);
    }
    .footer-brand span { color: var(--accent); }

    .footer-links {
      display: flex; gap: 1.5rem;
    }
    .footer-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.875rem;
      transition: color 0.2s;
    }
    .footer-links a:hover { color: var(--accent); }

    .footer-copy {
      font-size: 0.8rem;
      color: var(--muted);
      width: 100%;
      text-align: center;
      border-top: 1px solid var(--border);
      padding-top: 1.5rem;
    }

    /* ── MOBILE ────────────────────────────────── */
    @media (max-width: 768px) {
      nav { gap: 1.2rem; }
      nav a { font-size: 0.78rem; }

      .sobre-grid {
        grid-template-columns: 1fr;
        gap: 2.5rem;
      }

      footer {
        flex-direction: column;
        align-items: flex-start;
      }

      .hero-cta { flex-direction: column; }
      .btn { width: 100%; justify-content: center; }
    }

    @media (max-width: 480px) {
      header { padding: 1rem 4vw; }
      .logo { font-size: 0.9rem; }
      nav a span { display: none; }
    }
  </style>
</head>
<body>

  <!-- ── HEADER ─────────────────────────────────── -->
  <header>
    <a href="#hero" class="logo">E<span>.</span>Pacheco</a>
    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#projetos">Projetos</a>
      <a href="mailto:eleomilton@email.com">Contato</a>
    </nav>
  </header>

  <!-- ── HERO ──────────────────────────────────── -->
  <section id="hero">
    <div class="hero-glow hero-glow-1"></div>
    <div class="hero-glow hero-glow-2"></div>
    <div class="hero-content">
      <div class="hero-badge">
        <span class="dot"></span>
        Disponível para projetos
      </div>
      <h1>Eleomilton<br/><em>Pereira Pacheco</em></h1>
      <p class="hero-sub">
        Estudante de <strong>Sistemas para Internet</strong> apaixonado por desenvolvimento web e criação de soluções digitais funcionais e bem projetadas.
      </p>
      <div class="hero-cta">
        <a href="#projetos" class="btn btn-primary">Ver projetos →</a>
        <a href="#sobre" class="btn btn-ghost">Saiba mais</a>
      </div>
    </div>
  </section>

  <!-- ── SOBRE MIM ──────────────────────────────── -->
  <section id="sobre">
    <div class="sobre-grid">
      <div class="sobre-text">
        <span class="section-label">Sobre mim</span>
        <h2 class="section-title">Quem sou eu</h2>
        <div class="divider"></div>
        <p>
          Olá! Me chamo <strong>Eleomilton Pereira Pacheco</strong> e estou em formação no curso de <strong>Sistemas para Internet</strong>. Tenho interesse em desenvolvimento web, tanto no front-end quanto no back-end, e busco constantemente aprender novas tecnologias e boas práticas de programação.
        </p>
        <p>
          Durante a graduação, venho desenvolvendo habilidades práticas por meio de projetos acadêmicos e atividades integradoras, construindo soluções reais que envolvem desde prototipação de interfaces até desenvolvimento de aplicações funcionais.
        </p>
        <p>
          Estou sempre em busca de desafios que me permitam crescer como desenvolvedor e contribuir de forma relevante com equipes e projetos.
        </p>
        <div class="chips">
          <span class="chip">HTML5</span>
          <span class="chip">CSS3</span>
          <span class="chip">JavaScript</span>
          <span class="chip">React</span>
          <span class="chip">Git & GitHub</span>
          <span class="chip">UI/UX</span>
        </div>
      </div>

      <div class="info-cards">
        <div class="info-card">
          <div class="info-icon">🎓</div>
          <div class="info-card-text">
            <small>Formação</small>
            <strong>Sistemas para Internet (em andamento)</strong>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon">📍</div>
          <div class="info-card-text">
            <small>Localização</small>
            <strong>Piauí, Brasil</strong>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon">💡</div>
          <div class="info-card-text">
            <small>Foco atual</small>
            <strong>Desenvolvimento Web Full Stack</strong>
          </div>
        </div>
        <div class="info-card">
          <div class="info-icon">🤝</div>
          <div class="info-card-text">
            <small>Interesses</small>
            <strong>Projetos acadêmicos &amp; colaboração</strong>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ── PROJETOS ───────────────────────────────── -->
  <section id="projetos">
    <div class="projetos-header">
      <span class="section-label">Portfólio</span>
      <h2 class="section-title">Meus Projetos</h2>
      <div class="divider"></div>
    </div>
    <div id="projects-grid"></div>
  </section>

  <!-- ── FOOTER ─────────────────────────────────── -->
  <footer>
    <div class="footer-brand">E<span>.</span>Pacheco</div>
    <nav class="footer-links">
      <a href="#sobre">Sobre</a>
      <a href="#projetos">Projetos</a>
      <a href="https://github.com/" target="_blank" rel="noopener">GitHub</a>
    </nav>
    <p class="footer-copy">
      © 2025 Eleomilton Pereira Pacheco — Sistemas para Internet
    </p>
  </footer>

  <!-- ── JAVASCRIPT ─────────────────────────────── -->
  <script>
    // Array de objetos de projetos acadêmicos
    const projects = [
      {
        icon: "📋",
        title: "Orchestrator – Gerenciador de Tarefas Online",
        description:
          "Aplicação web para gerenciamento de tarefas desenvolvida como Projeto Integrador I. Conta com documentação técnica no formato ABNT e protótipo interativo de interface.",
        tags: ["HTML", "CSS", "JavaScript", "Prototipação"],
        status: "Concluído",
        link: null,
      },
      {
        icon: "🍽️",
        title: "App SNAAC – Sistema de Pedidos de Cantina",
        description:
          "Protótipo navegável em HTML para sistema de pedidos de alimentos em cantinas. Possui landing page de entrada e fluxo completo de pedido do usuário.",
        tags: ["HTML5", "CSS3", "JavaScript", "UX"],
        status: "Concluído",
        link: null,
      },
      {
        icon: "🌐",
        title: "Portfólio Profissional",
        description:
          "Este portfólio, construído com HTML5, CSS3 e JavaScript puro, apresenta minha trajetória acadêmica e projetos desenvolvidos durante o curso de Sistemas para Internet.",
        tags: ["HTML5", "CSS3", "JavaScript", "GitHub Pages"],
        status: "Concluído",
        link: null,
      },
    ];

    function getStatusClass(status) {
      return "status-" + status.toLowerCase().replace(/\s+/g, "-");
    }

    function renderProjects() {
      const grid = document.getElementById("projects-grid");

      projects.forEach((project, i) => {
        const card = document.createElement("article");
        card.className = "project-card";
        card.style.animationDelay = `${i * 0.1}s`;

        card.innerHTML = `
          <div class="project-icon">${project.icon}</div>
          <span class="project-status ${getStatusClass(project.status)}">${project.status}</span>
          <h3 class="project-title">${project.title}</h3>
          <p class="project-desc">${project.description}</p>
          <div class="project-tags">
            ${project.tags.map(t => `<span class="tag">${t}</span>`).join("")}
          </div>
          ${
            project.link
              ? `<a href="${project.link}" target="_blank" rel="noopener" class="project-link">Ver projeto →</a>`
              : ""
          }
        `;

        grid.appendChild(card);
      });
    }

    renderProjects();

    // Intersection Observer para animação ao rolar
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            entry.target.style.opacity = "1";
            entry.target.style.transform = "translateY(0)";
          }
        });
      },
      { threshold: 0.1 }
    );

    document.querySelectorAll(".project-card").forEach((card) => {
      card.style.opacity = "0";
      card.style.transform = "translateY(24px)";
      card.style.transition = "opacity 0.5s ease, transform 0.5s ease, border-color 0.25s, box-shadow 0.25s";
      observer.observe(card);
    });
  </script>
</body>
</html>
