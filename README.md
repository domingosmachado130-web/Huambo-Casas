<!DOCTYPE html>
<html lang="pt-AO">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#04783B" />
  <title>HUAMBO CASAS — Huambo · Caála · Centralidade</title>
  <style>
    :root {
      --green-dark: #04783B;
      --green-main: #138A4B;
      --green-soft: #E8F6EE;
      --green-mint: #D5EFE0;
      --gold-banner: #F5C400;
      --amber-soft: #FFF4CC;
      --bg-page: #F5F7F6;
      --bg-card: #FFFFFF;
      --text-main: #18221D;
      --text-muted: #5A6962;
      --border: #DCE5E0;
      --danger: #C62828;
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --shadow: 0 4px 16px rgba(15, 35, 25, 0.06);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg-page);
      color: var(--text-main);
      padding-bottom: 84px;
    }

    .app-shell {
      max-width: 540px;
      margin: 0 auto;
      min-height: 100vh;
      background: var(--bg-page);
    }

    .topbar {
      background: var(--green-dark);
      color: #FFFFFF;
      padding: 14px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      position: sticky;
      top: 0;
      z-index: 30;
    }

    .topbar-light {
      background: #FFFFFF;
      color: var(--text-main);
      border-bottom: 1px solid var(--border);
    }

    .topbar-left {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .icon-btn {
      background: transparent;
      border: none;
      color: inherit;
      font-size: 20px;
      cursor: pointer;
      padding: 4px 6px;
      border-radius: 8px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
    }

    .brand-logo {
      display: flex;
      align-items: center;
      gap: 8px;
      font-weight: 800;
      font-size: 18px;
      line-height: 1.05;
    }

    .brand-logo.dark { color: var(--green-dark); }

    .screen { display: none; padding: 14px; }
    .screen.active { display: block; }

    /* Barra de localização e botão Filtros */
    .search-row {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }

    .location-pill {
      flex: 1;
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 10px 12px;
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 14px;
      font-weight: 600;
    }

    .location-pill select {
      border: none;
      background: transparent;
      font-size: 14px;
      font-weight: 600;
      color: var(--text-main);
      width: 100%;
      outline: none;
    }

    .filter-trigger {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 10px 14px;
      font-size: 14px;
      font-weight: 700;
      color: var(--text-main);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .section-heading {
      font-size: 18px;
      font-weight: 800;
      margin-bottom: 12px;
      color: var(--text-main);
    }

    /* Cartões horizontais no feed (como IMG-20261207-WA9721) */
    .feed-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .property-row-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-lg);
      padding: 10px;
      display: flex;
      gap: 12px;
      align-items: center;
      box-shadow: var(--shadow);
      cursor: pointer;
    }

    .property-thumb {
      width: 102px;
      height: 102px;
      border-radius: var(--radius-md);
      object-fit: cover;
      flex-shrink: 0;
      background: var(--green-soft);
    }

    .property-meta { flex: 1; min-width: 0; }

    .property-title-line {
      font-size: 16px;
      font-weight: 800;
      color: var(--text-main);
      margin-bottom: 2px;
    }

    .property-sub-line {
      font-size: 13px;
      color: var(--text-muted);
      margin-bottom: 6px;
    }

    .property-price-line {
      font-size: 18px;
      font-weight: 800;
      color: var(--green-dark);
      margin-bottom: 3px;
    }

    .property-loc-line {
      font-size: 12px;
      color: var(--text-muted);
    }

    /* Banner amarelo de publicidade no feed */
    .promo-banner-card {
      background: var(--gold-banner);
      border-radius: var(--radius-lg);
      padding: 18px 16px;
      text-align: center;
      box-shadow: var(--shadow);
    }

    .promo-banner-card h3 {
      font-size: 20px;
      font-weight: 800;
      color: #111111;
      margin-bottom: 6px;
    }

    .promo-banner-card p {
      font-size: 15px;
      font-weight: 700;
      color: #111111;
      margin-bottom: 4px;
    }

    .promo-banner-card .call-line {
      font-size: 17px;
      font-weight: 800;
      margin: 6px 0 12px;
      display: block;
    }

    .promo-btn {
      width: 100%;
      background: #F9D63B;
      border: 1px solid rgba(0, 0, 0, 0.12);
      color: #111111;
      font-weight: 800;
      font-size: 15px;
      padding: 11px;
      border-radius: var(--radius-md);
      cursor: pointer;
    }

    /* Detalhe do imóvel (como IMG-20261207-WA4095) */
    .hero-photo-wrap {
      position: relative;
      border-radius: var(--radius-lg);
      overflow: hidden;
      margin-bottom: 14px;
      background: var(--green-soft);
    }

    .hero-photo-wrap img {
      width: 100%;
      height: 220px;
      object-fit: cover;
      display: block;
    }

    .verified-badge {
      position: absolute;
      bottom: 10px;
      left: 10px;
      background: var(--green-main);
      color: #FFFFFF;
      font-size: 12px;
      font-weight: 700;
      padding: 6px 10px;
      border-radius: var(--radius-sm);
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .fav-circle {
      position: absolute;
      top: 10px;
      right: 10px;
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: rgba(255, 255, 255, 0.92);
      border: none;
      font-size: 18px;
      cursor: pointer;
      display: grid;
      place-items: center;
      color: var(--green-dark);
    }

    .detail-price {
      font-size: 26px;
      font-weight: 800;
      color: var(--green-dark);
    }

    .detail-mode {
      font-size: 15px;
      font-weight: 600;
      color: var(--text-main);
      margin-bottom: 4px;
    }

    .detail-addr {
      font-size: 14px;
      color: var(--text-muted);
      margin-bottom: 14px;
    }

    .specs-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 10px;
    }

    .spec-box {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px 8px;
      text-align: center;
      font-size: 13px;
      font-weight: 700;
      color: var(--text-main);
    }

    .spec-box .ico {
      display: block;
      font-size: 20px;
      color: var(--green-main);
      margin-bottom: 4px;
    }

    .type-strip {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 10px 12px;
      font-size: 13px;
      font-weight: 600;
      color: var(--text-main);
      margin-bottom: 14px;
    }

    .wa-cta-btn {
      width: 100%;
      background: var(--green-main);
      color: #FFFFFF;
      border: none;
      border-radius: var(--radius-md);
      padding: 14px 16px;
      font-size: 17px;
      font-weight: 800;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      text-decoration: none;
    }

    .status-footnote {
      text-align: center;
      font-size: 12px;
      color: var(--text-muted);
      margin-top: 8px;
    }

    /* Planos em 3 colunas (como IMG-20261207-WA2055) */
    .plans-three-col {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 16px;
      align-items: stretch;
    }

    .plan-box {
      position: relative;
      background: #FFFFFF;
      border: 1.5px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px 8px;
      text-align: center;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .plan-box.selected {
      border-color: var(--green-main);
      background: var(--green-soft);
    }

    .popular-tag {
      position: absolute;
      top: -10px;
      left: 50%;
      transform: translateX(-50%);
      background: var(--green-main);
      color: #FFFFFF;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 8px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .plan-box-title {
      font-size: 13px;
      font-weight: 800;
      margin-top: 4px;
    }

    .plan-box-price {
      font-size: 16px;
      font-weight: 800;
      color: var(--text-main);
      margin: 6px 0;
    }

    .plan-box-sub {
      font-size: 11px;
      color: var(--text-muted);
      line-height: 1.25;
    }

    /* Formulário horizontal de publicação (como IMG-20261207-WA2055) */
    .form-row-inline {
      display: grid;
      grid-template-columns: 105px 1fr;
      align-items: center;
      gap: 10px;
      margin-bottom: 10px;
    }

    .form-row-inline label {
      font-size: 14px;
      font-weight: 700;
      color: var(--text-main);
    }

    .input-control, .select-control {
      width: 100%;
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      font-size: 14px;
      color: var(--text-main);
    }

    .photo-drop-box {
      border: 1.5px dashed #B5C7BD;
      background: #FFFFFF;
      border-radius: var(--radius-md);
      padding: 14px;
      text-align: center;
      cursor: pointer;
      margin-bottom: 12px;
    }

    .photo-drop-box strong {
      display: block;
      font-size: 15px;
      color: var(--text-main);
    }

    .photo-drop-box span {
      font-size: 12px;
      color: var(--text-muted);
    }

    .thumbs-row {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
      margin-bottom: 12px;
    }

    .thumbs-row img {
      width: 58px;
      height: 58px;
      border-radius: 8px;
      object-fit: cover;
      border: 1px solid var(--border);
    }

    .primary-action-btn {
      width: 100%;
      background: var(--green-main);
      color: #FFFFFF;
      border: none;
      border-radius: var(--radius-md);
      padding: 14px;
      font-size: 16px;
      font-weight: 800;
      cursor: pointer;
    }

    /* Ecrã Pagamento (como IMG-20261207-WA5834) */
    .pay-summary-card {
      background: var(--green-soft);
      border: 1.5px solid var(--green-main);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 14px;
    }

    .method-card {
      background: #FFFFFF;
      border: 1.5px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px 14px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
      cursor: pointer;
    }

    .method-card.active {
      border-color: var(--green-main);
      background: var(--green-soft);
    }

    .method-badge {
      background: var(--green-dark);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 800;
      padding: 6px 8px;
      border-radius: 8px;
      text-align: center;
      line-height: 1.1;
    }

    .details-box {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 14px;
      margin-bottom: 12px;
      font-size: 14px;
    }

    .ref-pill {
      display: inline-block;
      background: var(--bg-page);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 12px;
      font-weight: 700;
      margin-top: 6px;
    }

    .outline-wa-btn {
      width: 100%;
      background: #FFFFFF;
      border: 1.5px solid var(--green-main);
      color: var(--green-dark);
      border-radius: var(--radius-md);
      padding: 12px;
      font-size: 15px;
      font-weight: 700;
      text-decoration: none;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      margin-bottom: 10px;
    }

    .amber-note {
      background: var(--amber-soft);
      border-radius: var(--radius-md);
      padding: 12px;
      font-size: 13px;
      color: #3D3208;
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    /* Modal de Filtros (como IMG-20261207-WA6654) */
    .sheet-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 25, 20, 0.52);
      display: none;
      justify-content: center;
      align-items: flex-start;
      z-index: 50;
      overflow-y: auto;
    }

    .sheet-backdrop.open { display: flex; }

    .sheet-card {
      width: 100%;
      max-width: 540px;
      min-height: 100vh;
      background: #FFFFFF;
      padding: 16px;
    }

    .chip-group {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin: 8px 0 14px;
    }

    .chip-btn {
      background: var(--green-main);
      color: #FFFFFF;
      border: 1.5px solid var(--green-main);
      border-radius: var(--radius-sm);
      padding: 8px 14px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
    }

    .chip-btn.outline {
      background: #FFFFFF;
      color: var(--text-main);
      border-color: var(--border);
    }

    .dual-toggle {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin: 8px 0 14px;
    }

    .check-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
      margin: 10px 0 16px;
      font-size: 14px;
    }

    /* Painel do Dono (como IMG-20261207-WA9358) */
    .stats-three {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 16px;
    }

    .stat-card {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px 8px;
      text-align: center;
      box-shadow: var(--shadow);
    }

    .stat-num {
      font-size: 26px;
      font-weight: 800;
      color: var(--text-main);
      margin-top: 4px;
    }

    .stat-lbl {
      font-size: 12px;
      color: var(--text-muted);
    }

    .pending-card {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px;
      margin-bottom: 10px;
      box-shadow: var(--shadow);
    }

    .badge-pendente {
      display: inline-block;
      background: #F48C06;
      color: #FFFFFF;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 6px;
      margin-bottom: 4px;
    }

    .badge-aprovado {
      display: inline-block;
      background: var(--green-main);
      color: #FFFFFF;
      font-size: 10px;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 6px;
      margin-bottom: 4px;
    }

    .approve-btn {
      flex: 1;
      background: var(--green-main);
      color: #FFFFFF;
      border: none;
      border-radius: var(--radius-sm);
      padding: 9px;
      font-weight: 700;
      cursor: pointer;
    }

    .reject-btn {
      flex: 1;
      background: #FFFFFF;
      color: var(--danger);
      border: 1.5px solid var(--danger);
      border-radius: var(--radius-sm);
      padding: 9px;
      font-weight: 700;
      cursor: pointer;
    }

    .quick-toolbar {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 6px;
      margin: 12px 0;
    }

    .tool-chip {
      background: #FFFFFF;
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 8px 4px;
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      text-align: center;
    }

    .tool-chip.primary {
      border-color: var(--green-main);
      color: var(--green-dark);
    }

    /* Barra de navegação inferior */
    .bottom-nav {
      position: fixed;
      bottom: 0;
      left: 50%;
      transform: translateX(-50%);
      width: 100%;
      max-width: 540px;
      background: #FFFFFF;
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      padding: 8px 4px;
      z-index: 40;
    }

    .nav-item {
      background: transparent;
      border: none;
      color: var(--text-muted);
      font-size: 12px;
      font-weight: 700;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 3px;
    }

    .nav-item.active { color: var(--green-dark); }
    .nav-item span:first-child { font-size: 18px; }

    .toast {
      position: fixed;
      bottom: 76px;
      left: 50%;
      transform: translateX(-50%) translateY(40px);
      opacity: 0;
      background: var(--green-dark);
      color: #FFFFFF;
      padding: 10px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      transition: all 0.2s ease;
      z-index: 70;
      pointer-events: none;
    }

    .toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }
  </style>
</head>
<body>
  <div class="app-shell">
    <!-- ECRÃ 1: INÍCIO / CASAS DISPONÍVEIS -->
    <section id="screen-home" class="screen active" style="padding:0;">
      <div class="topbar topbar-light">
        <div class="brand-logo dark">
          <span>🏠</span>
          <span>Huambo<br/>Casas</span>
        </div>
        <div style="display:flex; gap:12px; font-size:20px; color:var(--text-main);">
          <button type="button" class="icon-btn" id="focusSearchBtn" title="Pesquisar">🔍</button>
          <button type="button" class="icon-btn" id="openAdminFromTopBtn" title="Painel do Dono">🔔</button>
        </div>
      </div>

      <div style="padding:14px;">
        <div class="search-row">
          <div class="location-pill">
            <span>📍</span>
            <select id="homeCitySelect">
              <option value="TODAS">Huambo, Angola</option>
              <option value="Huambo">Huambo</option>
              <option value="Caála">Caála</option>
              <option value="Centralidade">Centralidade</option>
            </select>
          </div>
          <button type="button" class="filter-trigger" id="openFiltersBtn">☰ Filtros</button>
        </div>

        <h2 class="section-heading">Casas disponíveis</h2>
        <div id="homeFeed" class="feed-list"></div>
      </div>
    </section>

    <!-- ECRÃ 2: DETALHE DO IMÓVEL -->
    <section id="screen-detail" class="screen" style="padding:0;">
      <div class="topbar">
        <div class="topbar-left">
          <button type="button" class="icon-btn" id="backFromDetailBtn">←</button>
          <div class="brand-logo">HUAMBO<br/>CASAS</div>
        </div>
        <button type="button" class="icon-btn" id="shareDetailBtn">⤴</button>
      </div>
      <div id="detailContent" style="padding:14px;"></div>
    </section>

    <!-- ECRÃ 3: PUBLICAR MINHA CASA -->
    <section id="screen-publish" class="screen" style="padding:0;">
      <div class="topbar">
        <div class="topbar-left">
          <button type="button" class="icon-btn" id="backFromPublishBtn">‹</button>
          <div style="font-size:18px; font-weight:800;">🏠 Publicar Minha Casa</div>
        </div>
      </div>

      <div style="padding:14px;">
        <div class="plans-three-col" id="plansSelector">
          <div class="plan-box selectindex.
