<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>Manuel Pacheco — Digital Marketing & Brand Strategy</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500&family=Space+Mono&display=swap" rel="stylesheet">

  <style>
    /* =========================================
       1. VARIABLES DE COLOR (MODO DÍA / NOCHE)
       ========================================= */
    :root {
      --bg-primary: #EAE7E1;
      --bg-secondary: #DFDCD4;
      --bg-menu-backdrop: #C5C1B9;
      --text-primary: #171615;
      --text-muted: #78756E;
      --border-color: rgba(23, 22, 21, 0.14);
      --curtain-color: #171615;
      --radius-img: 12px;
      --radius-card: 14px;
      --ease-editorial: cubic-bezier(0.22, 1, 0.36, 1);
      --ease-curtain: cubic-bezier(0.76, 0, 0.24, 1);
    }

    body.night-mode {
      --bg-primary: #141413;
      --bg-secondary: #1E1D1B;
      --bg-menu-backdrop: #0B0B0A;
      --text-primary: #EAE7E1;
      --text-muted: #8C8982;
      --border-color: rgba(234, 231, 225, 0.14);
      --curtain-color: #EAE7E1;
    }

    /* =========================================
       2. RESET & TIPOGRAFÍA BASE
       ========================================= */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      transition: background-color 0.5s var(--ease-editorial), color 0.5s var(--ease-editorial);
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    button {
      background: none;
      border: none;
      color: inherit;
      font: inherit;
      cursor: pointer;
    }

    /* =========================================
       3. NAVEGACIÓN SUPERIOR + ANIMACIÓN DE TEXTO
       ========================================= */
    header {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      padding: calc(20px + env(safe-area-inset-top)) 32px 20px;
      display: grid;
      grid-template-columns: 1.2fr 1.5fr 1fr 0.6fr;
      align-items: start;
      z-index: 100;
      font-size: 10px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      line-height: 1.45;
      background: linear-gradient(to bottom, var(--bg-primary) 68%, transparent);
      transition: opacity 0.3s ease;
    }

    .nav-col {
      display: flex;
      flex-direction: column;
      align-items: flex-start;
    }

    .nav-col.right {
      align-items: flex-end;
    }

    .nav-link {
      position: relative;
      text-transform: uppercase;
      transition: opacity 0.25s ease;
      padding: 2px 0;
    }

    .nav-link:hover {
      opacity: 0.5;
    }

    /* Animación tipo wipe/reveal vertical */
    .identity-swap {
      position: relative;
      display: inline-grid;
      text-align: left;
      text-transform: uppercase;
      line-height: 1.45;
      overflow: hidden;
    }

    .identity-swap .swap-layer {
      grid-area: 1 / 1;
      display: block;
      transition: clip-path 0.55s var(--ease-curtain), transform 0.55s var(--ease-curtain), opacity 0.45s ease;
    }

    .identity-swap .layer-primary {
      clip-path: inset(0 0 0 0);
      transform: translateY(0);
      opacity: 1;
    }

    .identity-swap .layer-secondary {
      clip-path: inset(100% 0 0 0);
      transform: translateY(6px);
      opacity: 0;
    }

    .identity-swap:hover .layer-primary,
    .identity-swap.is-swapped .layer-primary {
      clip-path: inset(0 0 100% 0);
      transform: translateY(-6px);
      opacity: 0;
    }

    .identity-swap:hover .layer-secondary,
    .identity-swap.is-swapped .layer-secondary {
      clip-path: inset(0 0 0 0);
      transform: translateY(0);
      opacity: 1;
    }

    .theme-btn {
      display: flex;
      align-items: center;
      gap: 6px;
      opacity: 0.45;
      transition: opacity 0.25s ease;
      padding: 1px 0;
    }

    .theme-btn.active {
      opacity: 1;
    }

    .theme-btn.active::before {
      content: "•";
      font-size: 12px;
      line-height: 0;
    }

    /* =========================================
       4. CORTINA DE TRANSICIÓN ENTRE PÁGINAS
       ========================================= */
    .page-curtain {
      position: fixed;
      inset: 0;
      background-color: var(--curtain-color);
      z-index: 999;
      transform: translateY(105%);
      pointer-events: none;
    }

    .page-curtain::before {
      content: "";
      position: absolute;
      top: -36px;
      left: -5%;
      width: 110%;
      height: 72px;
      background-color: var(--curtain-color);
      border-radius: 50% 50% 0 0;
    }

    .page-curtain.entering {
      animation: curtainIn 0.55s var(--ease-curtain) forwards;
    }

    .page-curtain.leaving {
      animation: curtainOut 0.65s var(--ease-curtain) forwards;
    }

    @keyframes curtainIn {
      from { transform: translateY(105%); }
      to { transform: translateY(0%); }
    }

    @keyframes curtainOut {
      from { transform: translateY(0%); }
      to { transform: translateY(-110%); }
    }

    /* =========================================
       5. CONTENEDOR DE VISTAS
       ========================================= */
    .view-section {
      display: none;
      min-height: 100dvh;
      padding: 124px 32px calc(56px + env(safe-area-inset-bottom));
      animation: fadeUp 0.6s var(--ease-editorial);
    }

    .view-section.active {
      display: block;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(14px); }
      to { opacity: 1; transform: translateY(0); }
    }

    /* =========================================
       6. VISTA 1: WORK (ACORDEÓN HORIZONTAL / VERTICAL)
       ========================================= */
    #view-work {
      padding-top: 136px;
      padding-bottom: calc(28px + env(safe-area-inset-bottom));
      display: none;
      flex-direction: column;
      justify-content: flex-end;
      height: 100dvh;
    }

    #view-work.active {
      display: flex;
    }

    .accordion-gallery {
      display: flex;
      gap: 10px;
      width: 100%;
      height: 68vh;
    }

    .accordion-card {
      position: relative;
      flex: 1;
      height: 100%;
      overflow: hidden;
      cursor: pointer;
      border-radius: var(--radius-card);
      transition: flex 0.75s var(--ease-editorial);
      background-color: var(--bg-secondary);
    }

    .accordion-card.expanded {
      flex: 3.6;
    }

    .accordion-card img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: inherit;
      filter: grayscale(15%) contrast(1.03);
      transition: transform 0.9s var(--ease-editorial), filter 0.5s ease;
    }

    .accordion-card:hover img,
    .accordion-card.expanded img {
      transform: scale(1.03);
      filter: grayscale(0%);
    }

    .accordion-card::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(0, 0, 0, 0.52) 0%, rgba(0, 0, 0, 0) 45%);
      opacity: 0;
      transition: opacity 0.4s ease;
      pointer-events: none;
    }

    .accordion-card.expanded::after {
      opacity: 1;
    }

    .card-overlay-info {
      position: absolute;
      bottom: 22px;
      left: 22px;
      right: 22px;
      z-index: 2;
      color: #FFFFFF;
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 0.4s ease 0.12s, transform 0.4s var(--ease-editorial) 0.12s;
      pointer-events: none;
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 12px;
    }

    .accordion-card.expanded .card-overlay-info {
      opacity: 1;
      transform: translateY(0);
    }

    .card-overlay-info h3 {
      font-size: 20px;
      font-weight: 400;
      letter-spacing: -0.02em;
    }

    .card-overlay-info p {
      font-size: 12px;
      opacity: 0.85;
      margin-top: 2px;
    }

    .card-cta-pill {
      display: none;
      font-size: 10px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 6px 12px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(8px);
      -webkit-backdrop-filter: blur(8px);
      white-space: nowrap;
    }

    /* =========================================
       7. VISTA 2: CASO DE ESTUDIO (PROJECT DETAIL)
       ========================================= */
    .case-kicker {
      font-size: 10px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .case-title {
      font-size: clamp(46px, 9vw, 128px);
      font-weight: 400;
      letter-spacing: -0.04em;
      line-height: 0.96;
      margin-bottom: 40px;
      text-transform: lowercase;
    }

    .case-meta-grid {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      gap: 64px;
      margin-bottom: 64px;
      align-items: start;
    }

    .meta-table {
      width: 100%;
      border-top: 1px solid var(--border-color);
    }

    .meta-row {
      display: grid;
      grid-template-columns: 130px 1fr;
      padding: 12px 0;
      border-bottom: 1px solid var(--border-color);
      font-size: 10px;
      letter-spacing: 0.05em;
      text-transform: uppercase;
      gap: 12px;
    }

    .meta-label {
      color: var(--text-muted);
    }

    .case-summary {
      font-size: clamp(19px, 2.3vw, 30px);
      font-weight: 400;
      line-height: 1.34;
      letter-spacing: -0.02em;
    }

    .case-hero-media {
      width: 100%;
      height: 75vh;
      overflow: hidden;
      margin-bottom: 72px;
      border-radius: var(--radius-card);
      background: var(--bg-secondary);
    }

    .case-hero-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: inherit;
    }

    .case-approach {
      max-width: 540px;
      margin-bottom: 64px;
    }

    .case-approach h4 {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .case-approach p {
      font-size: 18px;
      line-height: 1.5;
      letter-spacing: -0.01em;
    }

    .case-bento-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 28px;
      margin-bottom: 96px;
    }

    .case-bento-grid img {
      width: 100%;
      height: 520px;
      object-fit: cover;
      border-radius: var(--radius-img);
    }

    .case-bento-grid img:nth-child(2) {
      margin-top: 120px;
    }

    .next-project-footer {
      border-top: 1px solid var(--border-color);
      padding-top: 40px;
      cursor: pointer;
    }

    .next-project-footer span {
      font-size: 10px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .next-project-footer h2 {
      font-size: clamp(44px, 8vw, 112px);
      font-weight: 400;
      letter-spacing: -0.04em;
      text-transform: lowercase;
      margin-top: 8px;
      transition: transform 0.4s var(--ease-editorial);
    }

    .next-project-footer:hover h2 {
      transform: translateX(16px);
    }

    /* =========================================
       8. VISTA 3: INDEX (LISTADO CON PREVIEW)
       ========================================= */
    .page-huge-title {
      font-size: clamp(42px, 6vw, 76px);
      font-weight: 400;
      letter-spacing: -0.035em;
      margin-bottom: 44px;
      text-transform: lowercase;
    }

    .index-table-header {
      display: grid;
      grid-template-columns: 70px 2fr 1.5fr 70px;
      padding-bottom: 14px;
      border-bottom: 1px solid var(--border-color);
      font-size: 10px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .index-row {
      display: grid;
      grid-template-columns: 70px 2fr 1.5fr 70px;
      align-items: center;
      padding: 20px 0;
      border-bottom: 1px solid var(--border-color);
      cursor: pointer;
      transition: opacity 0.3s ease;
    }

    @media (hover: hover) {
      .index-list:hover .index-row {
        opacity: 0.35;
      }

      .index-list .index-row:hover {
        opacity: 1;
      }
    }

    .index-num {
      font-size: 11px;
      color: var(--text-muted);
      font-family: 'Space Mono', monospace;
    }

    .index-name {
      font-size: clamp(24px, 3.8vw, 48px);
      font-weight: 400;
      letter-spacing: -0.03em;
    }

    .index-discipline, .index-year {
      font-size: 10px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .index-year {
      text-align: right;
    }

    .floating-preview {
      position: fixed;
      width: 240px;
      height: 280px;
      pointer-events: none;
      z-index: 50;
      opacity: 0;
      border-radius: var(--radius-img);
      transform: scale(0.92);
      transition: opacity 0.25s ease, transform 0.35s var(--ease-editorial);
      overflow: hidden;
      box-shadow: 0 20px 40px rgba(0,0,0,0.18);
    }

    .floating-preview.visible {
      opacity: 1;
      transform: scale(1);
    }

    .floating-preview img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      border-radius: inherit;
    }

    /* =========================================
       9. VISTA 4: PROFILE (BIO & EXPERIENCIA)
       ========================================= */
    .profile-statement {
      font-size: clamp(20px, 2.7vw, 34px);
      font-weight: 400;
      line-height: 1.36;
      letter-spacing: -0.02em;
      max-width: 960px;
      margin-bottom: 72px;
    }

    .profile-bottom-grid {
      display: grid;
      grid-template-columns: 220px 1fr;
      gap: 48px;
      align-items: start;
    }

    .profile-portrait {
      width: 180px;
      height: 225px;
      object-fit: cover;
      border-radius: var(--radius-img);
      background: var(--bg-secondary);
    }

    .cv-columns {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 24px;
    }

    .cv-col h4 {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: var(--text-muted);
      margin-bottom: 14px;
      padding-bottom: 8px;
      border-bottom: 1px solid var(--border-color);
    }

    .cv-col ul {
      list-style: none;
      font-size: 12px;
      line-height: 1.85;
    }

    /* =========================================
       10. OVERLAY DE MENÚ TIPO TARJETAS (3 CARDS)
       ========================================= */
    .menu-overlay {
      position: fixed;
      inset: 0;
      background-color: var(--bg-menu-backdrop);
      z-index: 200;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 40px;
      opacity: 0;
      pointer-events: none;
      transition: opacity 0.45s var(--ease-editorial);
    }

    .menu-overlay.open {
      opacity: 1;
      pointer-events: auto;
    }

    .menu-close-mobile {
      display: none;
    }

    .menu-cards-container {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 28px;
      width: 100%;
      max-width: 1280px;
    }

    .menu-card {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      aspect-ratio: 4 / 4.4;
      padding: 24px;
      border-radius: var(--radius-card);
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      cursor: pointer;
      transform: translateY(24px) scale(0.97);
      transition: transform 0.55s var(--ease-editorial), box-shadow 0.4s ease;
      overflow: hidden;
    }

    .menu-overlay.open .menu-card {
      transform: translateY(0) scale(1);
    }

    .menu-card:hover {
      transform: translateY(-8px) scale(1.015);
      box-shadow: 0 24px 48px rgba(0, 0, 0, 0.14);
    }

    .menu-card-top {
      display: flex;
      justify-content: space-between;
      font-size: 8px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .menu-card-title {
      font-size: 36px;
      font-weight: 400;
      letter-spacing: -0.03em;
      margin-top: 12px;
      text-transform: lowercase;
    }

    .menu-card-preview {
      margin-top: 20px;
      flex: 1;
      overflow: hidden;
    }

    .mini-strips {
      display: flex;
      gap: 4px;
      height: 100%;
    }

    .mini-strips img {
      flex: 1;
      height: 100%;
      object-fit: cover;
      border-radius: 8px;
    }

    .mini-index-list {
      border-top: 1px solid var(--border-color);
      font-size: 16px;
      line-height: 1.9;
    }

    .mini-index-list div {
      border-bottom: 1px solid var(--border-color);
      display: flex;
      gap: 16px;
    }

    .mini-index-list span {
      font-size: 9px;
      color: var(--text-muted);
    }

    .mini-profile-thumb {
      width: 90px;
      height: 115px;
      object-fit: cover;
      border-radius: 8px;
      margin-top: auto;
    }

    /* =========================================
       11. ADAPTACIÓN RESPONSIVE PARA CELULAR
       ========================================= */
    @media (max-width: 768px) {
      header {
        grid-template-columns: 1fr auto 1fr;
        align-items: center;
        padding: calc(14px + env(safe-area-inset-top)) 18px 14px;
        font-size: 10px;
      }

      .nav-col.center-mobile {
        align-items: center;
      }

      .nav-col.desktop-only {
        display: none;
      }

      .view-section {
        padding: calc(88px + env(safe-area-inset-top)) 18px calc(44px + env(safe-area-inset-bottom));
      }

      /* Acordeón vertical optimizado para pulgar */
      #view-work {
        padding-top: calc(82px + env(safe-area-inset-top));
        padding-bottom: calc(18px + env(safe-area-inset-bottom));
        height: 100dvh;
      }

      .accordion-gallery {
        flex-direction: column;
        gap: 8px;
        height: 100%;
      }

      .accordion-card {
        border-radius: 11px;
        flex: 1;
      }

      .accordion-card.expanded {
        flex: 4.5;
      }

      .card-overlay-info {
        bottom: 14px;
        left: 14px;
        right: 14px;
      }

      .card-overlay-info h3 {
        font-size: 18px;
      }

      .card-overlay-info p {
        font-size: 11px;
      }

      .card-cta-pill {
        display: inline-block;
      }

      /* Caso de estudio móvil */
      .case-title {
        margin-bottom: 28px;
      }

      .case-meta-grid {
        grid-template-columns: 1fr;
        gap: 28px;
        margin-bottom: 36px;
      }

      .meta-row {
        grid-template-columns: 95px 1fr;
        padding: 10px 0;
      }

      .case-hero-media {
        height: 46vh;
        margin-bottom: 44px;
      }

      .case-approach {
        margin-bottom: 44px;
      }

      .case-approach p {
        font-size: 16px;
      }

      .case-bento-grid {
        grid-template-columns: 1fr;
        gap: 16px;
        margin-bottom: 56px;
      }

      .case-bento-grid img {
        height: 300px;
      }

      .case-bento-grid img:nth-child(2) {
        margin-top: 0;
      }

      /* Index móvil */
      .page-huge-title {
        margin-bottom: 28px;
      }

      .index-table-header {
        grid-template-columns: 38px 1fr auto;
      }

      .index-row {
        grid-template-columns: 38px 1fr auto;
        padding: 16px 0;
        gap: 8px;
      }

      .index-discipline {
        text-align: right;
        font-size: 9px;
      }

      .index-year {
        display: none;
      }

      .floating-preview {
        display: none !important;
      }

      /* Profile móvil */
      .profile-statement {
        margin-bottom: 44px;
      }

      .profile-bottom-grid {
        grid-template-columns: 1fr;
        gap: 32px;
      }

      .profile-portrait {
        width: 140px;
        height: 175px;
      }

      .cv-columns {
        grid-template-columns: 1fr 1fr;
        gap: 22px 16px;
      }

      /* Menú Overlay como carrusel deslizable en móvil */
      .menu-overlay {
        padding: calc(20px + env(safe-area-inset-top)) 0 calc(24px + env(safe-area-inset-bottom));
        justify-content: space-between;
      }

      .menu-close-mobile {
        display: flex;
        align-self: flex-end;
        margin-right: 18px;
        padding: 8px 14px;
        border-radius: 999px;
        background: var(--bg-primary);
        color: var(--text-primary);
        font-size: 10px;
        letter-spacing: 0.08em;
        text-transform: uppercase;
      }

      .menu-cards-container {
        display: flex;
        overflow-x: auto;
        scroll-snap-type: x mandatory;
        gap: 16px;
        padding: 12px 24px 20px;
        scrollbar-width: none;
      }

      .menu-cards-container::-webkit-scrollbar {
        display: none;
      }

      .menu-card {
        flex: 0 0 82vw;
        max-width: 340px;
        aspect-ratio: 3.6 / 4.4;
        scroll-snap-align: center;
        padding: 20px;
      }

      .menu-card:hover {
        transform: none;
      }
    }
  </style>
</head>
<body>

  <!-- Cortina de transición -->
  <div class="page-curtain" id="pageCurtain"></div>

  <!-- Navegación Superior -->
  <header>
    <div class="nav-col">
      <button class="identity-swap" id="identityBtn" onclick="handleIdentityTap()" aria-label="Manuel Pacheco — Digital Marketer">
        <span class="swap-layer layer-primary">MANUEL<br>PACHECO</span>
        <span class="swap-layer layer-secondary">DIGITAL<br>MARKETER</span>
      </button>
    </div>
    <div class="nav-col center-mobile">
      <button class="nav-link" onclick="toggleMenu()">MENU</button>
    </div>
    <div class="nav-col desktop-only">
      <span style="color:var(--text-muted)">LOCAL TIME</span>
      <span id="localClock">19:02</span>
    </div>
    <div class="nav-col right">
      <button class="theme-btn active" id="btnDay" onclick="setTheme('day')">DAY</button>
      <button class="theme-btn" id="btnNight" onclick="setTheme('night')">NIGHT</button>
    </div>
  </header>

  <!-- VISTA 1: WORK (ACORDEÓN) -->
  <main id="view-work" class="view-section active">
    <div class="accordion-gallery" id="accordionGallery"></div>
  </main>

  <!-- VISTA 2: CASO DE ESTUDIO -->
  <section id="view-case" class="view-section">
    <div class="case-kicker" id="caseKicker">01 — PERFORMANCE & CAMPAIGN</div>
    <h1 class="case-title" id="caseTitle">proyecto</h1>

    <div class="case-meta-grid">
      <div class="meta-table">
        <div class="meta-row">
          <span class="meta-label">CLIENT</span>
          <span id="caseClient">—</span>
        </div>
        <div class="meta-row">
          <span class="meta-label">YEAR</span>
          <span id="caseYear">2026</span>
        </div>
        <div class="meta-row">
          <span class="meta-label">ROLE</span>
          <span id="caseRole">—</span>
        </div>
        <div class="meta-row">
          <span class="meta-label">SERVICES</span>
          <span id="caseServices">—</span>
        </div>
      </div>
      <p class="case-summary" id="caseSummary"></p>
    </div>

    <div class="case-hero-media">
      <img id="caseHeroImg" src="" alt="Case Study Visual" />
    </div>

    <div class="case-approach">
      <h4>APPROACH & RESULTS</h4>
      <p id="caseApproach"></p>
    </div>

    <div class="case-bento-grid">
      <img id="caseGallery1" src="" alt="Detalle campaña 1" />
      <img id="caseGallery2" src="" alt="Detalle campaña 2" />
    </div>

    <div class="next-project-footer" id="nextProjectBtn">
      <span>NEXT PROJECT</span>
      <h2 id="nextProjectTitle">siguiente</h2>
    </div>
  </section>

  <!-- VISTA 3: INDEX -->
  <section id="view-index" class="view-section">
    <h1 class="page-huge-title">index</h1>
    <div class="index-table-header">
      <span>INDEX</span>
      <span>PROJECT</span>
      <span style="text-align:right">DISCIPLINE</span>
      <span class="index-year" style="text-align:right">YEAR</span>
    </div>
    <div class="index-list" id="indexList"></div>
  </section>

  <!-- Imagen flotante del Index (solo desktop) -->
  <div class="floating-preview" id="floatingPreview">
    <img id="floatingPreviewImg" src="" alt="Preview" />
  </div>

  <!-- VISTA 4: PROFILE -->
  <section id="view-profile" class="view-section">
    <h1 class="page-huge-title">profile</h1>
    <p class="profile-statement">
      Especialista en Marketing Digital, Paid Media y Estrategia de Marca con base en Mérida, Yucatán. Combino dirección creativa minimalista, embudos de conversión en Meta Ads y automatización web para escalar marcas y desarrollos inmobiliarios con precisión medible.
    </p>

    <div class="profile-bottom-grid">
      <img class="profile-portrait" src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=600&q=80" alt="Retrato" />
      <div class="cv-columns">
        <div class="cv-col">
          <h4>EXPERIENCE</h4>
          <ul>
            <li>Marketing Digital, MCI Inmobiliaria</li>
            <li>Freelance Brand & Ads Strategist</li>
            <li>Diseño & Contenido, La Estrella</li>
            <li>Gestión Digital, Novedades Kuxo</li>
          </ul>
        </div>
        <div class="cv-col">
          <h4>FOCUS AREAS</h4>
          <ul>
            <li>Meta Ads & Lead Generation</li>
            <li>Real Estate Funnel Strategy</li>
            <li>Brand Identity & Editorial</li>
            <li>Web & CRM Automation</li>
          </ul>
        </div>
        <div class="cv-col">
          <h4>SERVICES</h4>
          <ul>
            <li>Paid Media Campaigns</li>
            <li>Content Direction</li>
            <li>Landing Pages & UI</li>
            <li>Social Media Growth</li>
          </ul>
        </div>
        <div class="cv-col">
          <h4>STACK</h4>
          <ul>
            <li>Meta Business Suite</li>
            <li>WordPress / Elementor</li>
            <li>HTML / CSS / JS / Supabase</li>
            <li>Photoshop & Canva Pro</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- OVERLAY DE MENÚ TIPO TARJETAS -->
  <div class="menu-overlay" id="menuOverlay" onclick="closeMenuOnBackdrop(event)">
    <button class="menu-close-mobile" onclick="toggleMenu()">CERRAR ✕</button>
    <div class="menu-cards-container">
      <div class="menu-card" onclick="selectFromMenu('work')">
        <div>
          <div class="menu-card-top"><span>MANUEL PACHECO</span><span>01</span></div>
          <div class="menu-card-title">work</div>
        </div>
        <div class="menu-card-preview">
          <div class="mini-strips" id="miniStrips"></div>
        </div>
      </div>

      <div class="menu-card" onclick="selectFromMenu('index')">
        <div>
          <div class="menu-card-top"><span>MANUEL PACHECO</span><span>07 CASES</span></div>
          <div class="menu-card-title">index</div>
        </div>
        <div class="menu-card-preview">
          <div class="mini-index-list" id="miniIndexList"></div>
        </div>
      </div>

      <div class="menu-card" onclick="selectFromMenu('profile')">
        <div>
          <div class="menu-card-top"><span>MANUEL PACHECO</span><span>INFO</span></div>
          <div class="menu-card-title">profile</div>
        </div>
        <img class="mini-profile-thumb" src="https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?auto=format&fit=crop&w=400&q=80" alt="Profile" />
      </div>
    </div>
  </div>

  <script>
    const projects = [
      {
        id: "dzemul",
        num: "01",
        title: "Dzemul",
        category: "Real Estate Launch, 2026",
        discipline: "PAID MEDIA & LAUNCH",
        client: "MCI Inmobiliaria",
        year: "2026",
        role: "Digital Marketing & Funnel Strategy",
        services: "Meta Ads, Landing Page, Lead Forms, Copywriting",
        summary: "Estrategia integral de lanzamiento para lotes de inversión en la costa yucateca: arquitectura de pauta en Meta Ads, embudo de calificación y material comercial de alto contraste.",
        approach: "Diseñamos una campaña segmentada por intención de inversión con planes de financiamiento a 12, 24 y 36 meses. La estética editorial limpia elevó la percepción de valor y redujo el costo por lead calificado en un 38%.",
        cover: "https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1600607687939-ce8a6c25118c?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1512917774080-9991f1c4c750?auto=format&fit=crop&w=1000&q=80"
      },
      {
        id: "kuxo",
        num: "02",
        title: "Kuxo",
        category: "Brand Identity, 2026",
        discipline: "BRAND IDENTITY",
        client: "Novedades Kuxo",
        year: "2026",
        role: "Brand Strategist & Designer",
        services: "Identidad Corporativa, Manual de Marca, Google Business",
        summary: "Construcción de identidad visual, manual normativo de uso de logotipo y posicionamiento local para marca comercial.",
        approach: "Establecimos un sistema gráfico sobrio basado en retículas suizas, contraste tipográfico y reglas claras de aplicación tanto en punto de venta físico como en ecosistema digital.",
        cover: "https://images.unsplash.com/photo-1523275335684-37898b6baf30?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1505740420928-5e560c06d30e?auto=format&fit=crop&w=1000&q=80"
      },
      {
        id: "merida-norte",
        num: "03",
        title: "Norte",
        category: "Performance Ads, 2026",
        discipline: "LEAD GENERATION",
        client: "Portafolio Residencial Mérida",
        year: "2026",
        role: "Media Buyer & Content Creator",
        services: "Meta Ads, Remarketing, Fotografía Arquitectónica",
        summary: "Sistema de captación continua y remarketing dinámico para propiedades residenciales en la zona norte de Mérida.",
        approach: "Combinamos fotografía arquitectónica propia con anuncios de formato editorial y formularios nativos optimizados para cierre directo vía WhatsApp.",
        cover: "https://images.unsplash.com/photo-1613490493576-7fde63acd811?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1600566753190-17f0baa2a6c3?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1600585154526-990dced4db0d?auto=format&fit=crop&w=1000&q=80"
      },
      {
        id: "glint",
        num: "04",
        title: "Glint",
        category: "Product Campaign, 2025",
        discipline: "CREATIVE DIRECTION",
        client: "Glint Studio",
        year: "2025",
        role: "Art & Campaign Direction",
        services: "Product Launch, Social Ads, Web Design",
        summary: "Visuales de lanzamiento para producto de cuidado personal: vidrio, luz y geometría limpia trasladados a una campaña digital minimalista.",
        approach: "Tratamos cada pieza gráfica como un objeto de diseño industrial, dejando que el espacio negativo guíe la atención del usuario hacia el llamado a la acción.",
        cover: "https://images.unsplash.com/photo-1618005182384-a83a8bd57fbe?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1634017839464-5c339ebe3cb4?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1550684848-fac1c5b4e853?auto=format&fit=crop&w=1000&q=80"
      },
      {
        id: "la-estrella",
        num: "05",
        title: "Estrella",
        category: "Social & Video, 2025",
        discipline: "CONTENT & VIDEO",
        client: "Dulcería La Estrella",
        year: "2025",
        role: "Multimedia & Social Strategist",
        services: "Reels / TikTok, Campañas de Temporada, Diseño Gráfico",
        summary: "Producción de contenido audiovisual de alto impacto y campañas promocionales estacionales para retail.",
        approach: "Estructuramos piezas cortas con ganchos visuales en los primeros 2 segundos, incrementando el alcance orgánico y el tráfico hacia sucursales.",
        cover: "https://images.unsplash.com/photo-1558618666-fcd25c85cd64?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1563089145-599997674d42?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1579783902614-a3fb3927b6a5?auto=format&fit=crop&w=1000&q=80"
      },
      {
        id: "lead-crm",
        num: "06",
        title: "Pulse CRM",
        category: "MarTech & Web, 2026",
        discipline: "WEB & AUTOMATION",
        client: "Sistema Interno de Ventas",
        year: "2026",
        role: "Frontend & MarTech Developer",
        services: "UI Minimalista, Supabase, Enrutamiento WhatsApp",
        summary: "Plataforma web de gestión de prospectos en tiempo real conectada a campañas de pauta digital.",
        approach: "Eliminamos la fricción entre el clic en el anuncio y la atención comercial mediante filtrado instantáneo, trazabilidad de origen y exportación automática de reportes.",
        cover: "https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1460925895917-afdab827c52f?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1504868584819-f8e8b4b6d7e3?auto=format&fit=crop&w=1000&q=80"
      },
      {
        id: "costa-yucatan",
        num: "07",
        title: "Costa",
        category: "Growth Strategy, 2026",
        discipline: "GROWTH & CONTENT",
        client: "Desarrollos Costeros (Chelem / Telchac)",
        year: "2026",
        role: "Digital Marketing Lead",
        services: "Estrategia Omnicanal, TikTok, Catálogo Interactivo",
        summary: "Posicionamiento digital y catálogo segmentado por zonas de plusvalía en el corredor costero de Yucatán.",
        approach: "Tradujimos datos de plusvalía e infraestructura urbana en narrativas visuales claras para inversionistas nacionales y extranjeros.",
        cover: "https://images.unsplash.com/photo-1507525428034-b723cf961d3e?auto=format&fit=crop&w=1400&q=80",
        g1: "https://images.unsplash.com/photo-1519046904884-53103b34b206?auto=format&fit=crop&w=1000&q=80",
        g2: "https://images.unsplash.com/photo-1473116763249-2faaef81ccda?auto=format&fit=crop&w=1000&q=80"
      }
    ];

    const galleryEl = document.getElementById('accordionGallery');
    const indexListEl = document.getElementById('indexList');
    const miniStripsEl = document.getElementById('miniStrips');
    const miniIndexListEl = document.getElementById('miniIndexList');
    const floatingPreview = document.getElementById('floatingPreview');
    const floatingPreviewImg = document.getElementById('floatingPreviewImg');

    const isTouchDevice = () => window.matchMedia('(max-width: 768px)').matches || ('ontouchstart' in window);

    function initPortfolio() {
      projects.forEach((proj, idx) => {
        const card = document.createElement('div');
        card.className = `accordion-card ${idx === 3 ? 'expanded' : ''}`;
        card.innerHTML = `
          <img src="${proj.cover}" alt="${proj.title}" loading="lazy" />
          <div class="card-overlay-info">
            <div>
              <h3>${proj.title}</h3>
              <p>${proj.category}</p>
            </div>
            <span class="card-cta-pill">Ver caso →</span>
          </div>
        `;

        card.addEventListener('mouseenter', () => {
          if (!isTouchDevice()) {
            document.querySelectorAll('.accordion-card').forEach(c => c.classList.remove('expanded'));
            card.classList.add('expanded');
          }
        });

        card.addEventListener('click', () => {
          // En móvil: primer toque expande la tarjeta; segundo toque abre el caso
          if (isTouchDevice() && !card.classList.contains('expanded')) {
            document.querySelectorAll('.accordion-card').forEach(c => c.classList.remove('expanded'));
            card.classList.add('expanded');
            return;
          }
          openProjectWithCurtain(idx);
        });

        galleryEl.appendChild(card);

        const row = document.createElement('div');
        row.className = 'index-row';
        row.innerHTML = `
          <span class="index-num">${proj.num}</span>
          <span class="index-name">${proj.title}</span>
          <span class="index-discipline">${proj.discipline}</span>
          <span class="index-year">${proj.year}</span>
        `;

        row.addEventListener('mouseenter', () => {
          if (!isTouchDevice()) {
            floatingPreviewImg.src = proj.cover;
            floatingPreview.classList.add('visible');
          }
        });

        row.addEventListener('mouseleave', () => {
          floatingPreview.classList.remove('visible');
        });

        row.addEventListener('mousemove', (e) => {
          if (!isTouchDevice()) {
            floatingPreview.style.left = `${e.clientX + 28}px`;
            floatingPreview.style.top = `${e.clientY - 120}px`;
          }
        });

        row.addEventListener('click', () => {
          floatingPreview.classList.remove('visible');
          openProjectWithCurtain(idx);
        });

        indexListEl.appendChild(row);

        if (idx < 4) {
          const miniImg = document.createElement('img');
          miniImg.src = proj.cover;
          miniStripsEl.appendChild(miniImg);
        }
        const miniRow = document.createElement('div');
        miniRow.innerHTML = `<span>${proj.num}</span> ${proj.title}`;
        miniIndexListEl.appendChild(miniRow);
      });
    }

    function handleIdentityTap() {
      const btn = document.getElementById('identityBtn');
      if (isTouchDevice()) {
        btn.classList.add('is-swapped');
        setTimeout(() => btn.classList.remove('is-swapped'), 900);
      }
      navigateWithCurtain('work');
    }

    function runCurtainTransition(callback) {
      const curtain = document.getElementById('pageCurtain');
      curtain.classList.remove('leaving');
      curtain.classList.add('entering');

      setTimeout(() => {
        callback();
        window.scrollTo(0, 0);
        curtain.classList.remove('entering');
        curtain.classList.add('leaving');
      }, 540);
    }

    function switchView(viewName) {
      document.querySelectorAll('.view-section').forEach(sec => sec.classList.remove('active'));
      document.getElementById(`view-${viewName}`).classList.add('active');
    }

    function navigateWithCurtain(viewName) {
      runCurtainTransition(() => switchView(viewName));
    }

    function openProjectWithCurtain(index) {
      const proj = projects[index];
      const nextIdx = (index + 1) % projects.length;
      const nextProj = projects[nextIdx];

      runCurtainTransition(() => {
        document.getElementById('caseKicker').textContent = `${proj.num} — ${proj.discipline}`;
        document.getElementById('caseTitle').textContent = proj.title;
        document.getElementById('caseClient').textContent = proj.client;
        document.getElementById('caseYear').textContent = proj.year;
        document.getElementById('caseRole').textContent = proj.role;
        document.getElementById('caseServices').textContent = proj.services;
        document.getElementById('caseSummary').textContent = proj.summary;
        document.getElementById('caseHeroImg').src = proj.cover;
        document.getElementById('caseApproach').textContent = proj.approach;
        document.getElementById('caseGallery1').src = proj.g1;
        document.getElementById('caseGallery2').src = proj.g2;

        document.getElementById('nextProjectTitle').textContent = nextProj.title;
        document.getElementById('nextProjectBtn').onclick = () => openProjectWithCurtain(nextIdx);

        switchView('case');
      });
    }

    function toggleMenu() {
      const overlay = document.getElementById('menuOverlay');
      overlay.classList.toggle('open');
      document.body.style.overflow = overlay.classList.contains('open') ? 'hidden' : '';
    }

    function closeMenuOnBackdrop(e) {
      if (e.target.id === 'menuOverlay') toggleMenu();
    }

    function selectFromMenu(viewName) {
      document.getElementById('menuOverlay').classList.remove('open');
      document.body.style.overflow = '';
      switchView(viewName);
      window.scrollTo(0, 0);
    }

    function setTheme(mode) {
      if (mode === 'night') {
        document.body.classList.add('night-mode');
        document.getElementById('btnNight').classList.add('active');
        document.getElementById('btnDay').classList.remove('active');
      } else {
        document.body.classList.remove('night-mode');
        document.getElementById('btnDay').classList.add('active');
        document.getElementById('btnNight').classList.remove('active');
      }
    }

    function updateClock() {
      const now = new Date();
      const options = { timeZone: 'America/Merida', hour: '2-digit', minute: '2-digit', hour12: false };
      document.getElementById('localClock').textContent = new Intl.DateTimeFormat('es-MX', options).format(now);
    }

    initPortfolio();
    updateClock();
    setInterval(updateClock, 15000);
  </script>
</body>
</html>
