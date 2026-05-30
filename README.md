!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="description" content="SanaVida Centro de Bienestar — Psicología, nutrición y bienestar integral en Barranquilla, Colombia." />
  <title>SanaVida Centro de Bienestar | Barranquilla</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --teal:       #2A7F7F;
      --teal-dark:  #1C5C5C;
      --teal-pale:  #E8F5F5;
      --gold:       #C8963E;
      --gold-dark:  #A87830;
      --bg:         #F4F7F6;
      --ink:        #1C2B2B;
      --gray:       #5A6A6A;
      --white:      #FFFFFF;
      --shadow:     0 4px 24px rgba(0,0,0,0.08);
      --radius:     12px;
      --font-head:  'Playfair Display', Georgia, serif;
      --font-body:  'Lato', system-ui, sans-serif;
    }

    html { scroll-behavior: smooth; }

    body {
      font-family: var(--font-body);
      background: var(--bg);
      color: var(--ink);
      line-height: 1.7;
      overflow-x: hidden;
    }

    /* ── NAVBAR ─────────────────────────────────────────────────── */
    .nav {
      position: sticky; top: 0; z-index: 100;
      background: var(--white);
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 5%;
      height: 70px;
      box-shadow: 0 2px 12px rgba(0,0,0,0.06);
      transition: box-shadow 0.3s;
    }
    .nav-logo {
      font-family: var(--font-head);
      font-size: 1.5rem;
      color: var(--teal-dark);
      text-decoration: none;
      font-weight: 700;
    }
    .nav-logo span { color: var(--gold); }
    .nav-links { display: flex; gap: 2rem; list-style: none; }
    .nav-links a {
      text-decoration: none;
      color: var(--ink);
      font-size: 0.9rem;
      font-weight: 400;
      letter-spacing: 0.03em;
      transition: color 0.2s;
    }
    .nav-links a:hover { color: var(--teal); }
    .btn-nav {
      background: var(--gold); color: var(--white);
      padding: 10px 22px; border-radius: 8px;
      font-size: 0.85rem; font-weight: 700;
      text-decoration: none; transition: background 0.2s;
    }
    .btn-nav:hover { background: var(--gold-dark); }

    /* Hamburger */
    .hamburger { display: none; background: none; border: none; cursor: pointer; }
    .hamburger span {
      display: block; width: 24px; height: 2px;
      background: var(--ink); margin: 5px 0;
      transition: all 0.3s;
    }

    @media (max-width: 768px) {
      .nav-links, .btn-nav { display: none; }
      .hamburger { display: block; }
      .nav-links.open {
        display: flex; flex-direction: column;
        position: absolute; top: 70px; left: 0; right: 0;
        background: var(--white); padding: 1.5rem 5%;
        box-shadow: var(--shadow); gap: 1.2rem;
      }
      .nav-links.open + .btn-nav { display: block; }
    }

    /* ── HERO ───────────────────────────────────────────────────── */
    .hero {
      min-height: 90vh;
      display: grid; grid-template-columns: 1fr 1fr;
      align-items: center; gap: 3rem;
      padding: 6rem 10% 4rem;
      background: linear-gradient(135deg, var(--teal-pale) 0%, var(--bg) 60%);
      position: relative; overflow: hidden;
    }
    .hero::before {
      content: '';
      position: absolute; top: -80px; right: -80px;
      width: 400px; height: 400px;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(42,127,127,0.12) 0%, transparent 70%);
      pointer-events: none;
    }
    .hero-tag {
      display: inline-block;
      background: var(--teal-pale);
      color: var(--teal);
      font-size: 0.78rem; font-weight: 700;
      letter-spacing: 0.1em; text-transform: uppercase;
      padding: 6px 14px; border-radius: 20px;
      margin-bottom: 1.2rem;
    }
    .hero h1 {
      font-family: var(--font-head);
      font-size: clamp(2.2rem, 4vw, 3.4rem);
      line-height: 1.2;
      color: var(--teal-dark);
      margin-bottom: 1.2rem;
    }
    .hero h1 em { color: var(--gold); font-style: normal; }
    .hero p {
      font-size: 1.05rem; color: var(--gray);
      max-width: 480px; margin-bottom: 2rem;
    }
    .hero-ctas { display: flex; gap: 1rem; flex-wrap: wrap; }
    .btn-primary {
      background: var(--gold); color: var(--white);
      padding: 14px 30px; border-radius: 8px;
      font-weight: 700; font-size: 0.95rem;
      text-decoration: none; transition: background 0.2s, transform 0.15s;
      display: inline-block;
    }
    .btn-primary:hover { background: var(--gold-dark); transform: translateY(-1px); }
    .btn-secondary {
      border: 2px solid var(--teal); color: var(--teal);
      padding: 12px 28px; border-radius: 8px;
      font-weight: 700; font-size: 0.95rem;
      text-decoration: none; transition: all 0.2s;
      display: inline-block;
    }
    .btn-secondary:hover { background: var(--teal-pale); }

    .hero-visual {
      display: flex; justify-content: center; align-items: center;
    }
    .hero-img-wrap {
      width: 100%; max-width: 460px;
      border-radius: 24px; overflow: hidden;
      box-shadow: 0 20px 60px rgba(42,127,127,0.2);
      position: relative;
    }
    .hero-img-wrap img {
      width: 100%; height: 480px; object-fit: cover;
      display: block;
    }
    .hero-badge {
      position: absolute; bottom: 24px; left: 24px;
      background: var(--white); border-radius: 12px;
      padding: 14px 18px;
      box-shadow: 0 4px 20px rgba(0,0,0,0.12);
    }
    .hero-badge .num {
      font-family: var(--font-head);
      font-size: 1.8rem; font-weight: 700; color: var(--teal);
    }
    .hero-badge .txt {
      font-size: 0.78rem; color: var(--gray); font-weight: 400;
    }

    @media (max-width: 900px) {
      .hero { grid-template-columns: 1fr; padding: 4rem 6% 3rem; text-align: center; }
      .hero-ctas { justify-content: center; }
      .hero p { margin-left: auto; margin-right: auto; }
      .hero-visual { order: -1; }
      .hero-img-wrap img { height: 280px; }
    }

    /* ── SECTIONS COMMON ──────────────────────────────────────────── */
    section { padding: 5rem 10%; }
    .section-tag {
      display: inline-block;
      color: var(--teal); font-size: 0.78rem; font-weight: 700;
      letter-spacing: 0.1em; text-transform: uppercase;
      margin-bottom: 0.8rem;
    }
    .section-title {
      font-family: var(--font-head);
      font-size: clamp(1.8rem, 3vw, 2.6rem);
      color: var(--teal-dark); margin-bottom: 1rem;
    }
    .section-sub {
      font-size: 1rem; color: var(--gray);
      max-width: 560px; margin-bottom: 3rem;
    }

    /* ── SERVICIOS ──────────────────────────────────────────────── */
    #servicios { background: var(--white); }
    .services-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
    }
    .service-card {
      background: var(--bg);
      border-radius: var(--radius);
      padding: 2rem 1.6rem;
      transition: transform 0.2s, box-shadow 0.2s;
      border: 1px solid rgba(42,127,127,0.1);
    }
    .service-card:hover { transform: translateY(-4px); box-shadow: var(--shadow); }
    .service-icon {
      width: 52px; height: 52px;
      background: var(--teal-pale); border-radius: 14px;
      display: flex; align-items: center; justify-content: center;
      margin-bottom: 1.2rem;
    }
    .service-icon svg { width: 26px; height: 26px; stroke: var(--teal); }
    .service-card h3 {
      font-family: var(--font-head);
      font-size: 1.15rem; color: var(--teal-dark);
      margin-bottom: 0.6rem;
    }
    .service-card p { font-size: 0.9rem; color: var(--gray); margin-bottom: 1.2rem; }
    .service-price {
      font-size: 0.85rem; font-weight: 700; color: var(--gold);
      margin-bottom: 1rem;
    }
    .btn-sm {
      border: 1.5px solid var(--teal); color: var(--teal);
      padding: 8px 18px; border-radius: 6px;
      font-size: 0.82rem; font-weight: 700;
      text-decoration: none; transition: all 0.2s;
      display: inline-block;
    }
    .btn-sm:hover { background: var(--teal); color: var(--white); }

    /* ── POR QUÉ ELEGIRNOS ──────────────────────────────────────── */
    #porque {
      background: var(--teal);
    }
    #porque .section-title { color: var(--white); }
    #porque .section-tag { color: rgba(255,255,255,0.7); }
    #porque .section-sub { color: rgba(255,255,255,0.8); }
    .reasons-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 2rem;
    }
    .reason {
      background: rgba(255,255,255,0.1);
      border-radius: var(--radius);
      padding: 2rem 1.5rem;
      text-align: center;
      border: 1px solid rgba(255,255,255,0.15);
    }
    .reason-num {
      font-family: var(--font-head);
      font-size: 2.6rem; font-weight: 700;
      color: var(--gold); margin-bottom: 0.4rem;
    }
    .reason h4 { color: var(--white); font-size: 1rem; margin-bottom: 0.5rem; }
    .reason p { color: rgba(255,255,255,0.75); font-size: 0.88rem; }

    /* ── EQUIPO ─────────────────────────────────────────────────── */
    #equipo { background: var(--bg); }
    .team-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 2rem;
    }
    .team-card {
      background: var(--white);
      border-radius: var(--radius);
      padding: 2.5rem 2rem;
      text-align: center;
      box-shadow: var(--shadow);
      transition: transform 0.2s;
    }
    .team-card:hover { transform: translateY(-4px); }
    .team-avatar {
      width: 110px; height: 110px;
      border-radius: 50%; overflow: hidden;
      margin: 0 auto 1.2rem;
      border: 4px solid var(--teal-pale);
    }
    .team-avatar img { width: 100%; height: 100%; object-fit: cover; }
    .team-card h3 {
      font-family: var(--font-head);
      font-size: 1.1rem; color: var(--teal-dark);
      margin-bottom: 0.3rem;
    }
    .team-title {
      font-size: 0.8rem; font-weight: 700;
      color: var(--gold); text-transform: uppercase;
      letter-spacing: 0.06em; margin-bottom: 0.8rem;
    }
    .team-card p { font-size: 0.88rem; color: var(--gray); }

    /* ── CONTACTO ───────────────────────────────────────────────── */
    #contacto { background: var(--white); }
    .contact-grid {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 3rem; align-items: start;
    }
    .contact-info h3 {
      font-family: var(--font-head);
      font-size: 1.4rem; color: var(--teal-dark);
      margin-bottom: 1.2rem;
    }
    .contact-detail {
      display: flex; align-items: flex-start;
      gap: 0.8rem; margin-bottom: 1rem;
    }
    .contact-detail svg {
      width: 20px; height: 20px;
      stroke: var(--teal); flex-shrink: 0; margin-top: 2px;
    }
    .contact-detail p { font-size: 0.9rem; color: var(--gray); }
    .contact-detail strong { color: var(--ink); display: block; font-size: 0.88rem; }

    .map-wrap {
      margin-top: 1.5rem;
      border-radius: var(--radius); overflow: hidden;
      box-shadow: var(--shadow);
    }
    .map-wrap iframe { display: block; width: 100%; border: none; }

    /* Form */
    .form-wrap {
      background: var(--bg);
      border-radius: var(--radius);
      padding: 2.4rem 2rem;
    }
    .form-wrap h3 {
      font-family: var(--font-head);
      font-size: 1.4rem; color: var(--teal-dark);
      margin-bottom: 1.5rem;
    }
    .form-group { margin-bottom: 1.2rem; }
    .form-group label {
      display: block; font-size: 0.83rem; font-weight: 700;
      color: var(--ink); margin-bottom: 0.4rem;
    }
    .form-group input,
    .form-group textarea,
    .form-group select {
      width: 100%;
      padding: 12px 16px;
      border: 1.5px solid #D0DADA;
      border-radius: 8px;
      font-family: var(--font-body);
      font-size: 0.9rem;
      color: var(--ink);
      background: var(--white);
      transition: border-color 0.2s;
      outline: none;
    }
    .form-group input:focus,
    .form-group textarea:focus { border-color: var(--teal); }
    .form-group input.error,
    .form-group textarea.error { border-color: #E05252; }
    .form-group textarea { resize: vertical; min-height: 120px; }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; }

    /* Honeypot */
    .hp { display: none !important; }

    .privacy-check {
      display: flex; align-items: flex-start; gap: 0.6rem;
      font-size: 0.8rem; color: var(--gray); margin-bottom: 1.4rem;
    }
    .privacy-check input { width: auto; margin-top: 3px; flex-shrink: 0; }
    .privacy-check a { color: var(--teal); }

    .btn-submit {
      width: 100%;
      background: var(--gold); color: var(--white);
      border: none; padding: 14px;
      border-radius: 8px; font-family: var(--font-body);
      font-size: 1rem; font-weight: 700; cursor: pointer;
      transition: background 0.2s, transform 0.15s;
    }
    .btn-submit:hover { background: var(--gold-dark); transform: translateY(-1px); }
    .btn-submit:disabled { opacity: 0.6; cursor: not-allowed; }

    .form-success {
      display: none;
      background: #D4EDDA; border: 1px solid #A8D5B5;
      border-radius: 10px; padding: 1.5rem;
      text-align: center; color: #1E5631;
    }
    .form-success.show { display: block; }
    .form-success strong { font-size: 1.1rem; display: block; margin-bottom: 0.4rem; }

    @media (max-width: 768px) {
      .contact-grid { grid-template-columns: 1fr; }
      .form-row { grid-template-columns: 1fr; }
    }

    /* ── FOOTER ─────────────────────────────────────────────────── */
    footer {
      background: var(--teal-dark);
      color: rgba(255,255,255,0.75);
      padding: 3rem 10% 2rem;
    }
    .footer-grid {
      display: grid; grid-template-columns: 2fr 1fr 1fr;
      gap: 3rem; margin-bottom: 2.5rem;
    }
    .footer-brand .logo {
      font-family: var(--font-head);
      font-size: 1.4rem; font-weight: 700;
      color: var(--white); margin-bottom: 0.8rem;
    }
    .footer-brand .logo span { color: var(--gold); }
    .footer-brand p { font-size: 0.85rem; line-height: 1.7; }
    footer h4 {
      color: var(--white); font-size: 0.9rem;
      font-weight: 700; margin-bottom: 1rem;
      text-transform: uppercase; letter-spacing: 0.06em;
    }
    footer ul { list-style: none; }
    footer ul li { margin-bottom: 0.5rem; }
    footer ul li a {
      color: rgba(255,255,255,0.65); text-decoration: none;
      font-size: 0.85rem; transition: color 0.2s;
    }
    footer ul li a:hover { color: var(--white); }
    .footer-bottom {
      border-top: 1px solid rgba(255,255,255,0.12);
      padding-top: 1.5rem;
      display: flex; justify-content: space-between; align-items: center;
      flex-wrap: wrap; gap: 0.5rem;
      font-size: 0.78rem;
    }
    .privacy-link { color: rgba(255,255,255,0.5); text-decoration: underline; }

    @media (max-width: 768px) {
      .footer-grid { grid-template-columns: 1fr; gap: 2rem; }
      section { padding: 4rem 6%; }
      .footer-bottom { flex-direction: column; text-align: center; }
    }

    /* ── WhatsApp FAB ───────────────────────────────────────────── */
    .wa-fab {
      position: fixed; bottom: 28px; right: 28px; z-index: 999;
      width: 56px; height: 56px;
      background: #25D366; border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 16px rgba(37,211,102,0.45);
      transition: transform 0.2s;
      text-decoration: none;
    }
    .wa-fab:hover { transform: scale(1.08); }
    .wa-fab svg { width: 30px; height: 30px; fill: white; }
  </style>
</head>
<body>

  <!-- NAVBAR -->
  <nav class="nav" role="navigation" aria-label="Menú principal">
    <a href="#inicio" class="nav-logo" style="display:flex;align-items:center;gap:0px;"><img src="data:image/jpeg;base64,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" alt="SanaVida logo" style="height:38px;width:auto;object-fit:contain;vertical-align:middle;margin-right:8px;" />Sana<span>Vida</span></a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#inicio">Inicio</a></li>
      <li><a href="#servicios">Servicios</a></li>
      <li><a href="#equipo">Equipo</a></li>
      <li><a href="#contacto">Contacto</a></li>
    </ul>
    <a href="#contacto" class="btn-nav">Agendar cita</a>
    <button class="hamburger" id="hamburger" aria-label="Abrir menú" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </nav>

  <!-- HERO -->
  <section class="hero" id="inicio">
    <div class="hero-text">
      <span class="hero-tag">Centro de Bienestar · Barranquilla</span>
      <h1>Tu bienestar<br/>empieza <em>hoy</em></h1>
      <p>Acompañamos tu salud mental y nutricional con calidez y rigor profesional. Un equipo que te escucha, entiende y guía hacia una vida más plena.</p>
      <div class="hero-ctas">
        <a href="#contacto" class="btn-primary">Escríbenos</a>
        <a href="#servicios" class="btn-secondary">Ver servicios</a>
      </div>
    </div>
    <div class="hero-visual">
      <div class="hero-img-wrap">
        <img
          src="https://images.unsplash.com/photo-1516574187841-cb9cc2ca948b?w=800&q=80"
          alt="Profesional de salud mental en consulta cálida y acogedora"
          loading="eager"
        />
        <div class="hero-badge">
          <div class="num">+200</div>
          <div class="txt">pacientes acompañados</div>
        </div>
      </div>
    </div>
  </section>

  <!-- SERVICIOS -->
  <section id="servicios">
    <span class="section-tag">Lo que ofrecemos</span>
    <h2 class="section-title">Nuestros servicios</h2>
    <p class="section-sub">Atención personalizada en psicología y nutrición, diseñada para acompañarte en cada etapa de tu vida.</p>
    <div class="services-grid">

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M20.84 4.61a5.5 5.5 0 0 0-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 0 0-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 0 0 0-7.78z"/>
          </svg>
        </div>
        <h3>Psicología clínica</h3>
        <p>Proceso terapéutico individual para ansiedad, depresión, duelo, estrés y bienestar emocional general.</p>
        <div class="service-price">Desde $80.000 COP · 50 min</div>
        <a href="#contacto" class="btn-sm">Contactar</a>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 0 0-3-3.87"/><path d="M16 3.13a4 4 0 0 1 0 7.75"/>
          </svg>
        </div>
        <h3>Terapia de pareja</h3>
        <p>Espacio seguro para trabajar la comunicación, resolver conflictos y fortalecer el vínculo de pareja.</p>
        <div class="service-price">Desde $120.000 COP · 60 min</div>
        <a href="#contacto" class="btn-sm">Contactar</a>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
          </svg>
        </div>
        <h3>Consulta nutricional</h3>
        <p>Plan alimentario personalizado según tus objetivos: pérdida de peso, rendimiento deportivo o salud digestiva.</p>
        <div class="service-price">Desde $90.000 COP · 45 min</div>
        <a href="#contacto" class="btn-sm">Contactar</a>
      </div>

      <div class="service-card">
        <div class="service-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/>
          </svg>
        </div>
        <h3>Talleres de bienestar</h3>
        <p>Sesiones grupales mensuales sobre manejo del estrés, hábitos saludables e inteligencia emocional.</p>
        <div class="service-price">Desde $40.000 COP · 90 min</div>
        <a href="#contacto" class="btn-sm">Contactar</a>
      </div>

    </div>
  </section>

  <!-- POR QUÉ ELEGIRNOS -->
  <section id="porque">
    <span class="section-tag">¿Por qué SanaVida?</span>
    <h2 class="section-title">Más que una consulta</h2>
    <p class="section-sub">Un centro que pone tu bienestar por encima de todo, con atención real y seguimiento constante.</p>
    <div class="reasons-grid">
      <div class="reason">
        <div class="reason-num">100%</div>
        <h4>Atención personalizada</h4>
        <p>El mismo profesional en cada sesión. Sin rotaciones, sin impersonalidad.</p>
      </div>
      <div class="reason">
        <div class="reason-num">&lt;24h</div>
        <h4>Respuesta garantizada</h4>
        <p>Respondemos tu consulta en menos de 24 horas hábiles.</p>
      </div>
      <div class="reason">
        <div class="reason-num">3+</div>
        <h4>Profesionales certificados</h4>
        <p>Psicólogas clínicas y nutricionista con registro profesional vigente.</p>
      </div>
      <div class="reason">
        <div class="reason-num">2 años</div>
        <h4>Experiencia en Barranquilla</h4>
        <p>Conocemos el contexto caribeño y lo integramos en cada proceso.</p>
      </div>
    </div>
  </section>

  <!-- EQUIPO -->
  <section id="equipo">
    <span class="section-tag">Nuestro equipo</span>
    <h2 class="section-title">Las personas detrás de SanaVida</h2>
    <p class="section-sub">Profesionales comprometidos con tu salud y bienestar desde el primer día.</p>
    <div class="team-grid">

      <div class="team-card">
        <div class="team-avatar">
          <img src="https://images.unsplash.com/photo-1559839734-2b71ea197ec2?w=300&q=80" alt="Dra. Valeria Ospino, psicóloga clínica" />
        </div>
        <h3>Dra. Valeria Ospino</h3>
        <div class="team-title">Psicóloga Clínica</div>
        <p>Magíster en Neuropsicología. 8 años de experiencia en ansiedad, depresión y procesos de duelo. Reg. Col. Psicólogos #45802.</p>
      </div>

      <div class="team-card">
        <div class="team-avatar">
          <img src="https://images.unsplash.com/photo-1594824476967-48c8b964273f?w=300&q=80" alt="Lic. Mónica Herrera, nutricionista" />
        </div>
        <h3>Lic. Mónica Herrera</h3>
        <div class="team-title">Nutricionista Dietista</div>
        <p>Especialista en nutrición clínica y deportiva. Egresada de la Universidad del Norte. Reg. ICBF #31247.</p>
      </div>

      <div class="team-card">
        <div class="team-avatar">
          <img src="https://images.unsplash.com/photo-1582750433449-648ed127bb54?w=300&q=80" alt="Dra. Sara Mejía, psicóloga infantil" />
        </div>
        <h3>Dra. Sara Mejía</h3>
        <div class="team-title">Psicóloga Infantil</div>
        <p>Especialista en desarrollo infantil y crianza positiva. Atiende niños de 4 a 14 años. Reg. Col. Psicólogos #61033.</p>
      </div>

    </div>
  </section>

  <!-- CONTACTO -->
  <section id="contacto">
    <span class="section-tag">Contáctanos</span>
    <h2 class="section-title">Da el primer paso</h2>
    <p class="section-sub">Escríbenos y te respondemos en menos de 24 horas. Sin compromisos, con toda la calidez.</p>
    <div class="contact-grid">

      <div class="contact-info">
        <h3>Información de contacto</h3>

        <div class="contact-detail">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/>
          </svg>
          <div>
            <strong>Dirección</strong>
            <p>Universidad de la Costa CUC<br/>Barranquilla, Atlántico</p>
          </div>
        </div>

        <div class="contact-detail">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07A19.5 19.5 0 0 1 4.69 12 19.79 19.79 0 0 1 1.59 3.41 2 2 0 0 1 3.56 1.23h3a2 2 0 0 1 2 1.72c.127.96.361 1.903.7 2.81a2 2 0 0 1-.45 2.11L7.91 8.84a16 16 0 0 0 5.89 5.89l.87-.87a2 2 0 0 1 2.11-.45c.907.339 1.85.573 2.81.7a2 2 0 0 1 1.72 2.01z"/>
          </svg>
          <div>
            <strong>Teléfono / WhatsApp</strong>
            <p>+57 317 1904387</p>
          </div>
        </div>

        <div class="contact-detail">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/>
          </svg>
          <div>
            <strong>Correo electrónico</strong>
            <p>Sanavida@ejemplo.com</p>
          </div>
        </div>

        <div class="contact-detail">
          <svg viewBox="0 0 24 24" fill="none" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <circle cx="12" cy="12" r="10"/><polyline points="12,6 12,12 16,14"/>
          </svg>
          <div>
            <strong>Horario de atención</strong>
            <p>Lunes a Viernes: 8:00 a.m. – 6:00 p.m.<br/>Sábados: 9:00 a.m. – 1:00 p.m.</p>
          </div>
        </div>

        <div class="map-wrap">

            src="<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d2690.604433306156!2d-74.79233865521557!3d10.99452266344136!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x8ef42d7974b945fd%3A0x58d2cc28a018ba1!2sUniversidad%20De%20La%20Costa%2C%20CUC!5e0!3m2!1ses-419!2sco!4v1779281359087!5m2!1ses-419!2sco" width="400" height="300" style="border:0;" allowfullscreen="" loading="lazy" referrerpolicy="no-referrer-when-downgrade"></iframe>"
            
        </div>
      </div>

      <!-- FORM -->
      <div class="form-wrap">
        <h3>Envíanos un mensaje</h3>

        <div class="form-success" id="formSuccess" role="alert">
          <strong>¡Mensaje enviado!</strong>
          Te responderemos en menos de 24 horas. Gracias por contactar a SanaVida.
        </div>

        <form id="contactForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST" novalidate>

          <!-- Honeypot anti-spam -->
          <div class="hp" aria-hidden="true">
            <input type="text" name="_gotcha" tabindex="-1" autocomplete="off" />
          </div>

          <div class="form-row">
            <div class="form-group">
              <label for="name">Nombre completo *</label>
              <input type="text" id="name" name="name" required placeholder="Tu nombre" autocomplete="name" />
            </div>
            <div class="form-group">
              <label for="email">Correo electrónico *</label>
              <input type="email" id="email" name="email" required placeholder="tu@correo.com" autocomplete="email" />
            </div>
          </div>

          <div class="form-group">
            <label for="asunto">Asunto *</label>
            <input type="text" id="asunto" name="asunto" required placeholder="¿En qué podemos ayudarte?" />
          </div>

          <div class="form-group">
            <label for="mensaje">Mensaje *</label>
            <textarea id="mensaje" name="mensaje" required placeholder="Cuéntanos un poco sobre lo que necesitas..."></textarea>
          </div>

          <div class="privacy-check">
            <input type="checkbox" id="privacidad" name="privacidad" required />
            <label for="privacidad">
              Acepto el <a href="#politica" target="_blank">tratamiento de mis datos personales</a>
            </label>
          </div>

          <button type="submit" class="btn-submit" id="submitBtn">Enviar mensaje</button>
        </form>
      </div>

    </div>
  </section>

  <!-- FOOTER -->
  <footer>
    <div class="footer-grid">
      <div class="footer-brand">
        <div class="logo" style="display:flex;align-items:center;"><img src="data:image/jpeg;base64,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" alt="SanaVida logo" style="height:36px;width:auto;object-fit:contain;vertical-align:middle;margin-right:8px;" />Sana<span>Vida</span></div>
        <p>Centro de Bienestar en Barranquilla. Psicología, nutrición y talleres para una vida más plena. Atención cálida y profesional desde 2024.</p>
      </div>
      <div>
        <h4>Servicios</h4>
        <ul>
          <li><a href="#servicios">Psicología clínica</a></li>
          <li><a href="#servicios">Terapia de pareja</a></li>
          <li><a href="#servicios">Nutrición</a></li>
          <li><a href="#servicios">Talleres de bienestar</a></li>
        </ul>
      </div>
      <div>
        <h4>Contacto</h4>
        <ul>
          <li><a href="#contacto">Escríbenos</a></li>
          <li><a href="https://wa.me/qr/WKRKATTC5OIEC1" target="_blank" rel="noopener">WhatsApp</a></li>
          <li><a href="mailto:sanavida@ejemplo.com">Correo</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span>© 2026 Jhoseph Torreblanca, Geryuris Vanegas, Oswin Mendoza, Luis Ripoll.</span>
      <a href="#politica" class="privacy-link" id="politica">Politica de privacidad</a>
    </div>
  </footer>

  <!-- WhatsApp FAB -->
  <a
    class="wa-fab"
    href="https://wa.me/qr/WKRKATTC5OIEC1"
    target="_blank" rel="noopener"
    aria-label="Contactar por WhatsApp"
  >
    <svg viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" aria-hidden="true">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/>
      <path d="M12 0C5.373 0 0 5.373 0 12c0 2.127.558 4.122 1.532 5.854L0 24l6.338-1.508A11.945 11.945 0 0 0 12 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.882a9.877 9.877 0 0 1-5.034-1.377l-.36-.214-3.732.888.918-3.638-.235-.374A9.843 9.843 0 0 1 2.118 12C2.118 6.538 6.538 2.118 12 2.118S21.882 6.538 21.882 12 17.462 21.882 12 21.882z"/>
    </svg>
  </a>

  <script>
    // Hamburger menu
    const hamburger = document.getElementById('hamburger');
    const navLinks = document.getElementById('navLinks');
    hamburger.addEventListener('click', () => {
      const open = navLinks.classList.toggle('open');
      hamburger.setAttribute('aria-expanded', open);
    });

    // Close menu on link click
    navLinks.querySelectorAll('a').forEach(a => {
      a.addEventListener('click', () => navLinks.classList.remove('open'));
    });

    // Form submit
    const form = document.getElementById('contactForm');
    const successMsg = document.getElementById('formSuccess');
    const submitBtn = document.getElementById('submitBtn');

    form.addEventListener('submit', async (e) => {
      e.preventDefault();

      // Basic validation
      let valid = true;
      ['name','email','asunto','mensaje'].forEach(id => {
        const el = document.getElementById(id);
        if (!el.value.trim()) { el.classList.add('error'); valid = false; }
        else el.classList.remove('error');
      });
      const privCheck = document.getElementById('privacidad');
      if (!privCheck.checked) { valid = false; alert('Debes aceptar el tratamiento de datos para continuar.'); }
      if (!valid) return;

      submitBtn.disabled = true;
      submitBtn.textContent = 'Enviando...';

      try {
        const res = await fetch(form.action, {
          method: 'POST',
          headers: { 'Accept': 'application/json' },
          body: new FormData(form)
        });
        if (res.ok) {
          form.style.display = 'none';
          successMsg.classList.add('show');
        } else {
          throw new Error('Error en el envío');
        }
      } catch {
        submitBtn.disabled = false;
        submitBtn.textContent = 'Enviar mensaje';
        alert('Hubo un problema al enviar tu mensaje. Por favor intenta de nuevo o escríbenos directamente a sanavida@ejemplo.com');
      }
    });

    // Remove error class on input
    document.querySelectorAll('input, textarea').forEach(el => {
      el.addEventListener('input', () => el.classList.remove('error'));
    });
  </script>

</body>
</html>
