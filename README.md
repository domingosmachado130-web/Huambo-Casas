<!DOCTYPE html>
<html lang="pt-AO">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="theme-color" content="#04783B" />
  <title>HUAMBO CASAS — Imóveis e Produtos em Huambo e Caála</title>
  <style>
    :root {
      --emerald-dark: #04783B;
      --emerald-mid: #138A4B;
      --emerald-pastel: #DDF3E4;
      --emerald-soft: #ECF9F0;
      --accent-gold: #F4E8C1;
      --accent-rose: #FBE4E6;
      --bg-page: #F6FBF8;
      --bg-card: #FFFFFF;
      --text-main: #12261B;
      --text-muted: #4C6356;
      --border-soft: #C6E5D0;
      --radius-lg: 18px;
      --radius-md: 12px;
      --radius-sm: 8px;
      --shadow-card: 0 8px 24px rgba(4, 120, 59, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg-page);
      color: var(--text-main);
      line-height: 1.5;
      padding-bottom: 48px;
    }

    header {
      background: linear-gradient(135deg, var(--emerald-dark), var(--emerald-mid));
      color: #FFFFFF;
      padding: 18px 16px 22px;
      position: sticky;
      top: 0;
      z-index: 30;
      box-shadow: 0 4px 16px rgba(4, 120, 59, 0.2);
    }

    .header-top {
      max-width: 1120px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-badge {
      width: 42px;
      height: 42px;
      border-radius: 12px;
      background: var(--emerald-pastel);
      color: var(--emerald-dark);
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 18px;
    }

    .brand-title {
      font-size: 20px;
      font-weight: 800;
      letter-spacing: 0.4px;
    }

    .brand-sub {
      font-size: 12px;
      color: var(--emerald-pastel);
    }

    .header-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    button, .btn {
      border: none;
      border-radius: var(--radius-sm);
      padding: 10px 14px;
      font-size: 13px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.12s ease, opacity 0.15s ease, background 0.15s ease;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      text-decoration: none;
    }

    button:active, .btn:active {
      transform: scale(0.98);
    }

    .btn-primary {
      background: #FFFFFF;
      color: var(--emerald-dark);
    }

    .btn-secondary {
      background: rgba(255, 255, 255, 0.16);
      color: #FFFFFF;
      border: 1px solid rgba(255, 255, 255, 0.35);
    }

    .btn-emerald {
      background: var(--emerald-dark);
      color: #FFFFFF;
    }

    .btn-emerald-light {
      background: var(--emerald-pastel);
      color: var(--emerald-dark);
    }

    .btn-danger {
      background: var(--accent-rose);
      color: #8E1B24;
    }

    .container {
      max-width: 1120px;
      margin: 18px auto 0;
      padding: 0 14px;
    }

    .safety-banner {
      background: var(--emerald-soft);
      border: 1px solid var(--border-soft);
      border-left: 5px solid var(--emerald-dark);
      border-radius: var(--radius-md);
      padding: 14px 16px;
      margin-bottom: 18px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .safety-banner strong {
      color: var(--emerald-dark);
      display: block;
      font-size: 14px;
      margin-bottom: 2px;
    }

    .safety-banner p {
      font-size: 13px;
      color: var(--text-muted);
    }

    .plans-strip {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 10px;
      margin-bottom: 18px;
    }

    .plan-chip {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-md);
      padding: 12px;
      box-shadow: var(--shadow-card);
    }

    .plan-chip.destaque {
      background: var(--emerald-soft);
      border-color: var(--emerald-mid);
    }

    .plan-chip.promo {
      background: var(--accent-gold);
      border-color: #DFC887;
    }

    .plan-name {
      font-size: 12px;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--emerald-dark);
    }

    .plan-price {
      font-size: 17px;
      font-weight: 800;
      color: var(--text-main);
      margin-top: 2px;
    }

    .filters-card {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-lg);
      padding: 16px;
      box-shadow: var(--shadow-card);
      margin-bottom: 20px;
    }

    .filters-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 12px;
    }

    .field {
      display: flex;
      flex-direction: column;
      gap: 5px;
    }

    label {
      font-size: 12px;
      font-weight: 700;
      color: var(--emerald-dark);
    }

    input, select, textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-soft);
      background: #FFFFFF;
      color: var(--text-main);
      font-size: 14px;
    }

    input:focus, select:focus, textarea:focus {
      outline: 2px solid var(--emerald-mid);
      border-color: var(--emerald-mid);
    }

    .listings-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(290px, 1fr));
      gap: 16px;
    }

    .listing-card {
      background: var(--bg-card);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-lg);
      overflow: hidden;
      box-shadow: var(--shadow-card);
      display: flex;
      flex-direction: column;
    }

    .listing-media {
      position: relative;
      height: 195px;
      background: var(--emerald-soft);
      overflow: hidden;
    }

    .listing-media img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .photo-counter {
      position: absolute;
      bottom: 8px;
      right: 8px;
      background: rgba(4, 120, 59, 0.88);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      padding: 4px 8px;
      border-radius: 999px;
    }

    .tag-row {
      position: absolute;
      top: 8px;
      left: 8px;
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
    }

    .pill {
      font-size: 11px;
      font-weight: 800;
      padding: 4px 9px;
      border-radius: 999px;
      background: var(--emerald-pastel);
      color: var(--emerald-dark);
    }

    .pill.destaque {
      background: var(--accent-gold);
      color: #5C4706;
    }

    .listing-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      flex: 1;
    }

    .listing-price {
      font-size: 18px;
      font-weight: 800;
      color: var(--emerald-dark);
    }

    .listing-title {
      font-size: 16px;
      font-weight: 700;
      color: var(--text-main);
    }

    .listing-zone {
      font-size: 13px;
      font-weight: 600;
      color: var(--emerald-mid);
    }

    .listing-desc {
      font-size: 13px;
      color: var(--text-muted);
      flex: 1;
    }

    .listing-footer {
      display: flex;
      gap: 8px;
      padding-top: 8px;
      border-top: 1px solid var(--emerald-soft);
    }

    .listing-footer .btn, .listing-footer button {
      flex: 1;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(10, 28, 18, 0.58);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 60;
      overflow-y: auto;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-card {
      background: #FFFFFF;
      border-radius: var(--radius-lg);
      max-width: 640px;
      width: 100%;
      max-height: 90vh;
      overflow-y: auto;
      padding: 20px;
      box-shadow: 0 18px 44px rgba(0, 0, 0, 0.25);
    }

    .modal-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-soft);
    }

    .modal-header h2 {
      font-size: 18px;
      color: var(--emerald-dark);
    }

    .close-btn {
      background: var(--emerald-soft);
      color: var(--emerald-dark);
      width: 34px;
      height: 34px;
      border-radius: 50%;
      padding: 0;
      font-size: 18px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 12px;
    }

    .form-full {
      grid-column: 1 / -1;
    }

    .preview-strip {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 8px;
    }

    .preview-thumb {
      width: 72px;
      height: 72px;
      border-radius: var(--radius-sm);
      object-fit: cover;
      border: 1px solid var(--border-soft);
    }

    .payment-box {
      background: var(--emerald-soft);
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-md);
      padding: 12px;
      margin-top: 10px;
      font-size: 13px;
    }

    .payment-box strong {
      color: var(--emerald-dark);
    }

    .admin-section {
      margin-top: 16px;
      padding-top: 14px;
      border-top: 1px solid var(--border-soft);
    }

    .admin-item {
      border: 1px solid var(--border-soft);
      border-radius: var(--radius-md);
      padding: 12px;
      margin-bottom: 10px;
      background: var(--bg-page);
    }

    .admin-item-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
    }

    .admin-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .toast {
      position: fixed;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%) translateY(90px);
      background: var(--emerald-dark);
      color: #FFFFFF;
      padding: 11px 18px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 700;
      z-index: 90;
      transition: transform 0.22s ease;
      box-shadow: 0 8px 20px rgba(4, 120, 59, 0.3);
    }

    .toast.show {
      transform: translateX(-50%) translateY(0);
    }

    .empty-state {
      background: var(--bg-card);
      border: 1px dashed var(--emerald-mid);
      border-radius: var(--radius-lg);
      padding: 32px 18px;
      text-align: center;
      color: var(--text-muted);
      grid-column: 1 / -1;
    }
  </style>
</head>
<body>
  <header>
    <div class="header-top">
      <div class="brand">
        <div class="brand-badge">HC</div>
        <div>
          <div class="brand-title">HUAMBO CASAS</div>
          <div class="brand-sub">Imóveis e Produtos Seguros · Huambo e Caála</div>
        </div>
      </div>
      <div class="header-actions">
        <button type="button" class="btn-primary" id="openPublishBtn">+ Publicar Anúncio</button>
        <button type="button" class="btn-secondary" id="openAdminBtn">Painel do Proprietário</button>
      </div>
    </div>
  </header>

  <main class="container">
    <section class="safety-banner" aria-label="Segurança e Pagamentos">
      <div>
        <strong>Ambiente Seguro · Pagamento Exclusivo via Multicaixa Express</strong>
        <p>Não usamos IBAN nem contas bancárias. Envie sempre o comprovativo do Multicaixa Express para o WhatsApp <strong>933977529</strong>.</p>
      </div>
      <a class="btn btn-emerald" id="directWhatsappBtn" href="https://wa.me/244933977529?text=Ol%C3%A1%20HUAMBO%20CASAS%2C%20quero%20enviar%20comprovativo%20Multicaixa%20Express." target="_blank" rel="noopener">
        Enviar Comprovativo (933977529)
      </a>
    </section>

    <section class="plans-strip" aria-label="Planos de Publicação">
      <div class="plan-chip">
        <div class="plan-name">Plano Normal</div>
        <div class="plan-price">2,500 Kz</div>
      </div>
      <div class="plan-chip destaque">
        <div class="plan-name">Plano Destaque</div>
        <div class="plan-price">5,000 Kz</div>
      </div>
      <div class="plan-chip">
        <div class="plan-name">Plano Mensal</div>
        <div class="plan-price">10,000 Kz</div>
      </div>
      <div class="plan-chip promo">
        <div class="plan-name">Publicidade 1 dia</div>
        <div class="plan-price">1,000 Kz</div>
      </div>
    </section>

    <section class="filters-card" aria-label="Filtros de Pesquisa">
      <div class="filters-grid">
        <div class="field">
          <label for="filterCity">Município</label>
          <select id="filterCity">
            <option value="TODAS">Huambo e Caála</option>
            <option value="Huambo">Huambo</option>
            <option value="Caála">Caála</option>
          </select>
        </div>
        <div class="field">
          <label for="filterZone">Bairro / Zona</label>
          <select id="filterZone">
            <option value="TODAS">Todos os bairros</option>
          </select>
        </div>
        <div class="field">
          <label for="filterCategory">Categoria</label>
          <select id="filterCategory">
            <option value="TODAS">Imóveis e Produtos</option>
            <option value="Imóvel">Imóveis</option>
            <option value="Produto">Produtos Diversos</option>
          </select>
        </div>
        <div class="field">
          <label for="filterQuery">Pesquisar</label>
          <input type="search" id="filterQuery" placeholder="Ex.: vivenda, terreno, móvel..." />
        </div>
      </div>
    </section>

    <section class="listings-grid" id="listingsGrid" aria-live="polite"></section>
  </main>

  <!-- Modal: Publicar Anúncio -->
  <div class="modal-backdrop" id="publishModal" role="dialog" aria-modal="true" aria-labelledby="publishTitle">
    <div class="modal-card">
      <div class="modal-header">
        <h2 id="publishTitle">Publicar Novo Anúncio</h2>
        <button type="button" class="close-btn" data-close="publishModal" aria-label="Fechar">&times;</button>
      </div>
      <form id="publishForm">
        <div class="form-grid">
          <div class="field">
            <label for="pubTitle">Título do Anúncio</label>
            <input type="text" id="pubTitle" required placeholder="Ex.: Casa T3 com quintal" />
          </div>
          <div class="field">
            <label for="pubPrice">Preço (Kz)</label>
            <input type="number" id="pubPrice" min="0" step="100" required placeholder="Ex.: 450000" />
          </div>
          <div class="field">
            <label for="pubCity">Município</label>
            <select id="pubCity" required>
              <option value="Huambo">Huambo</option>
              <option value="Caála">Caála</option>
            </select>
          </div>
          <div class="field">
            <label for="pubZone">Bairro / Zona</label>
            <select id="pubZone" required></select>
          </div>
          <div class="field">
            <label for="pubCategory">Categoria</label>
            <select id="pubCategory" required>
              <option value="Imóvel">Imóvel</option>
              <option value="Produto">Produto</option>
            </select>
          </div>
          <div class="field">
            <label for="pubPlan">Plano Escolhido</label>
            <select id="pubPlan" required>
              <option value="Normal (2,500 Kz)">Normal — 2,500 Kz</option>
              <option value="Destaque (5,000 Kz)">Destaque — 5,000 Kz</option>
              <option value="Mensal (10,000 Kz)">Mensal — 10,000 Kz</option>
              <option value="Publicidade 1 dia (1,000 Kz)">Publicidade 1 dia — 1,000 Kz</option>
            </select>
          </div>
          <div class="field">
            <label for="pubPhone">Seu Contacto / WhatsApp</label>
            <input type="tel" id="pubPhone" required placeholder="Ex.: 923000000" />
          </div>
          <div class="field">
            <label for="pubPhotos">Fotos (até 5 imagens, comprimidas automaticamente)</label>
            <input type="file" id="pubPhotos" accept="image/*" multiple />
          </div>
          <div class="field form-full">
            <label for="pubDesc">Descrição</label>
            <textarea id="pubDesc" rows="3" required placeholder="Descreva os detalhes, estado, localização de referência e condições..."></textarea>
          </div>
          <div class="form-full preview-strip" id="photoPreviewStrip"></div>
          <div class="form-full payment-box">
            <strong>Pagamento: Multicaixa Express</strong> — Após submeter, envie o comprovativo do Multicaixa Express para o WhatsApp <strong>933977529</strong> para aprovação do anúncio.
          </div>
          <div class="form-full listing-footer">
            <button type="submit" class="btn btn-emerald">Submeter e Enviar Comprovativo</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal: Painel do Proprietário -->
  <div class="modal-backdrop" id="adminModal" role="dialog" aria-modal="true" aria-labelledby="adminTitle">
    <div class="modal-card">
      <div class="modal-header">
        <h2 id="adminTitle">Painel do Proprietário</h2>
        <button type="button" class="close-btn" data-close="adminModal" aria-label="Fechar">&times;</button>
      </div>

      <div id="adminLoginBox">
        <form id="adminLoginForm" class="form-grid">
          <div class="field form-full">
            <label for="adminEmail">E-mail do Proprietário</label>
            <input type="email" id="adminEmail" required placeholder="domingosmachdado130@gmail.com" />
          </div>
          <div class="field form-full">
            <label for="adminPass">Senha</label>
            <input type="password" id="adminPass" required placeholder="Digite a senha" />
          </div>
          <div class="form-full">
            <button type="submit" class="btn btn-emerald" style="width:100%;">Entrar no Painel</button>
          </div>
        </form>
      </div>

      <div id="adminDashboardBox" style="display:none;">
        <div class="admin-section" style="margin-top:0; padding-top:0; border-top:none;">
          <h3 style="font-size:15px; color:var(--emerald-dark); margin-bottom:8px;">Configurações do Sistema</h3>
          <div class="form-grid">
            <div class="field">
              <label for="cfgWhatsapp">WhatsApp para Comprovativos (Multicaixa Express)</label>
              <input type="text" id="cfgWhatsapp" />
            </div>
            <div class="field">
              <label for="cfgNotice">Aviso de Segurança na Página Principal</label>
              <input type="text" id="cfgNotice" />
            </div>
            <div class="form-full">
              <button type="button" class="btn btn-emerald-light" id="saveConfigBtn">Guardar Configurações</button>
              <button type="button" class="btn btn-danger" id="logoutAdminBtn">Sair</button>
            </div>
          </div>
        </div>

        <div class="admin-section">
          <h3 style="font-size:15px; color:var(--emerald-dark); margin-bottom:10px;">Gestão de Anúncios (Aprovar, Editar ou Remover)</h3>
          <div id="adminListingsContainer"></div>
        </div>
      </div>
    </div>
  </div>

  <div class="toast" id="toastBox" role="status" aria-live="polite"></div>

  <script>
    const ZONES_BY_CITY = {
      "Huambo": [
        "São João",
        "Benfica",
        "Kussava",
        "Fátima",
        "Santo António",
        "Camussamba",
        "Chiva",
        "Calomanda"
      ],
      "Caála": [
        "Centro da Caála",
        "Bairro Comercial",
        "Bairro Popular",
        "Calenga",
        "Cuima",
        "Catata"
      ]
    };

    const OWNER_EMAIL = "domingosmachdado130@gmail.com";
    const OWNER_PASS = "Ausenda130#";

    const STORAGE_KEY_LISTINGS = "huambo_casas_listings_v1";
    const STORAGE_KEY_CONFIG = "huambo_casas_config_v1";

    const DEFAULT_CONFIG = {
      whatsapp: "933977529",
      notice: "Não usamos IBAN nem contas bancárias. Envie sempre o comprovativo do Multicaixa Express para o WhatsApp 933977529."
    };

    const DEFAULT_LISTINGS = [
      {
        id: "hc-1",
        title: "Vivenda T3 com Quintal Murado",
        price: 650000,
        city: "Huambo",
        zone: "São João",
        category: "Imóvel",
        plan: "Destaque (5,000 Kz)",
        phone: "923450112",
        desc: "Casa pronta a habitar em zona tranquila, água canalizada, depósito e amplo quintal.",
        photos: [],
        approved: true
      },
      {
        id: "hc-2",
        title: "Terreno Vedado para Construção",
        price: 380000,
        city: "Caála",
        zone: "Centro da Caála",
        category: "Imóvel",
        plan: "Normal (2,500 Kz)",
        phone: "931882410",
        desc: "Espaço plano de fácil acesso junto à estrada principal, ideal para residência ou comércio.",
        photos: [],
        approved: true
      },
      {
        id: "hc-3",
        title: "Conjunto de Sala em Madeira Maciça",
        price: 145000,
        city: "Huambo",
        zone: "Benfica",
        category: "Produto",
        plan: "Mensal (10,000 Kz)",
        phone: "945119023",
        desc: "Sofá de três lugares e duas poltronas estofadas em excelente estado de conservação.",
        photos: [],
        approved: true
      }
    ];

    let state = {
      listings: loadListings(),
      config: loadConfig(),
      draftPhotos: [],
      adminLoggedIn: false
    };

    function loadListings() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY_LISTINGS);
        if (!raw) return [...DEFAULT_LISTINGS];
        const parsed = JSON.parse(raw);
        return Array.isArray(parsed) ? parsed : [...DEFAULT_LISTINGS];
      } catch {
        return [...DEFAULT_LISTINGS];
      }
    }

    function saveListings() {
      localStorage.setItem(STORAGE_KEY_LISTINGS, JSON.stringify(state.listings));
    }

    function loadConfig() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY_CONFIG);
        if (!raw) return { ...DEFAULT_CONFIG };
        return { ...DEFAULT_CONFIG, ...JSON.parse(raw) };
      } catch {
        return { ...DEFAULT_CONFIG };
      }
    }

    function saveConfig() {
      localStorage.setItem(STORAGE_KEY_CONFIG, JSON.stringify(state.config));
    }

    function showToast(msg) {
      const box = document.getElementById("toastBox");
      box.textContent = msg;
      box.classList.add("show");
      setTimeout(() => box.classList.remove("show"), 2800);
    }

    function formatKz(value) {
      const num = Number(value) || 0;
      return num.toLocaleString("pt-AO") + " Kz";
    }

    function buildWhatsAppLink(phoneDigits, message) {
      const clean = String(phoneDigits || "").replace(/\D/g, "");
      const fullNumber = clean.startsWith("244") ? clean : "244" + clean;
      return `https://wa.me/${fullNumber}?text=${encodeURIComponent(message)}`;
    }

    function populateFilterZones() {
      const cityVal = document.getElementById("filterCity").value;
      const zoneSelect = document.getElementById("filterZone");
      const current = zoneSelect.value;
      zoneSelect.innerHTML = `<option value="TODAS">Todos os bairros</option>`;

      const cities = cityVal === "TODAS" ? Object.keys(ZONES_BY_CITY) : [cityVal];
      const allZones = new Set();
      cities.forEach(c => (ZONES_BY_CITY[c] || []).forEach(z => allZones.add(z)));

      allZones.forEach(z => {
        const opt = document.createElement("option");
        opt.value = z;
        opt.textContent = z;
        zoneSelect.appendChild(opt);
      });

      if ([...zoneSelect.options].some(o => o.value === current)) {
        zoneSelect.value = current;
      }
    }

    function populatePublishZones() {
      const cityVal = document.getElementById("pubCity").value;
      const zoneSelect = document.getElementById("pubZone");
      zoneSelect.innerHTML = "";
      (ZONES_BY_CITY[cityVal] || []).forEach(z => {
        const opt = document.createElement("option");
        opt.value = z;
        opt.textContent = z;
        zoneSelect.appendChild(opt);
      });
    }

    function applySafetyBanner() {
      const bannerText = document.querySelector(".safety-banner p");
      const directWa = document.getElementById("directWhatsappBtn");
      if (bannerText) {
        bannerText.innerHTML = `${state.config.notice.replace(
          state.config.whatsapp,
          `<strong>${state.config.whatsapp}</strong>`
        )}`;
      }
      if (directWa) {
        directWa.textContent = `Enviar Comprovativo (${state.config.whatsapp})`;
        directWa.href = buildWhatsAppLink(
          state.config.whatsapp,
          "Olá HUAMBO CASAS, envio aqui o meu comprovativo do Multicaixa Express."
        );
      }
    }

    function getFallbackImage(category) {
      const label = category === "Imóvel" ? "HUAMBO CASAS · IMÓVEL" : "HUAMBO CASAS · PRODUTO";
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="600" height="360" viewBox="0 0 600 360">
        <rect width="600" height="360" fill="#DDF3E4"/>
        <path d="M300 72L165 182H205V282H275V212H325V282H395V182H435L300 72Z" fill="#04783B"/>
        <text x="300" y="324" font-family="Arial, sans-serif" font-size="20" font-weight="bold" fill="#04783B" text-anchor="middle">${label}</text>
      </svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    function renderListings() {
      const grid = document.getElementById("listingsGrid");
      const cityFilter = document.getElementById("filterCity").value;
      const zoneFilter = document.getElementById("filterZone").value;
      const catFilter = document.getElementById("filterCategory").value;
      const qFilter = document.getElementById("filterQuery").value.trim().toLowerCase();

      const visible = state.listings.filter(item => {
        if (!item.approved) return false;
        if (cityFilter !== "TODAS" && item.city !== cityFilter) return false;
        if (zoneFilter !== "TODAS" && item.zone !== zoneFilter) return false;
        if (catFilter !== "TODAS" && item.category !== catFilter) return false;
        if (qFilter) {
          const hay = `${item.title} ${item.zone} ${item.city} ${item.desc}`.toLowerCase();
          if (!hay.includes(qFilter)) return false;
        }
        return true;
      });

      if (!visible.length) {
        grid.innerHTML = `
          <div class="empty-state">
            <h3>Nenhum anúncio encontrado</h3>
            <p style="margin-top:6px;">Altere os filtros de bairro, município ou categoria, ou publique um novo anúncio.</p>
          </div>
        `;
        return;
      }

      grid.innerHTML = visible.map(item => {
        const imgSrc = (item.photos && item.photos.length > 0)
          ? item.photos[0]
          : getFallbackImage(item.category);
        const isFeatured = item.plan.includes("Destaque") || item.plan.includes("Mensal") || item.plan.includes("Publicidade");
        const photoCount = item.photos ? item.photos.length : 0;
        const waMsg = `Olá, vi o anúncio "${item.title}" (${formatKz(item.price)}) em ${item.zone}, ${item.city} no HUAMBO CASAS.`;

        return `
          <article class="listing-card">
            <div class="listing-media">
              <img src="${imgSrc}" alt="${item.title}" loading="lazy" />
              <div class="tag-row">
                <span class="pill ${isFeatured ? "destaque" : ""}">${item.plan}</span>
                <span class="pill">${item.category}</span>
              </div>
              ${photoCount > 0 ? `<span class="photo-counter">${photoCount} foto(s)</span>` : ""}
            </div>
            <div class="listing-body">
              <div class="listing-price">${formatKz(item.price)}</div>
              <div class="listing-title">${item.title}</div>
              <div class="listing-zone">${item.zone} · ${item.city}</div>
              <p class="listing-desc">${item.desc}</p>
              <div class="listing-footer">
                <a class="btn btn-emerald" href="${buildWhatsAppLink(item.phone, waMsg)}" target="_blank" rel="noopener">
                  Contactar (${item.phone})
                </a>
              </div>
            </div>
          </article>
        `;
      }).join("");
    }

    function compressImageFile(file, maxWidth = 960, quality = 0.72) {
      return new Promise((resolve, reject) => {
        const reader = new FileReader();
        reader.onload = ev => {
          const img = new Image();
          img.onload = () => {
            let w = img.width;
            let h = img.height;
            if (w > maxWidth) {
              h = Math.round((h * maxWidth) / w);
              w = maxWidth;
            }
            const canvas = document.createElement("canvas");
            canvas.width = w;
            canvas.height = h;
            const ctx = canvas.getContext("2d");
            ctx.drawImage(img, 0, 0, w, h);
            resolve(canvas.toDataURL("image/jpeg", quality));
          };
          img.onerror = reject;
          img.src = ev.target.result;
        };
        reader.onerror = reject;
        reader.readAsDataURL(file);
      });
    }

    async function handlePhotosInput(e) {
      const files = Array.from(e.target.files || []).slice(0, 5);
      if (files.length === 0) {
        state.draftPhotos = [];
        renderPhotoPreviews();
        return;
      }
      if ((e.target.files || []).length > 5) {
        showToast("Limite máximo de 5 fotos por anúncio.");
      }
      const compressed = [];
      for (const f of files) {
        try {
          const dataUrl = await compressImageFile(f);
          compressed.push(dataUrl);
        } catch {
          // Ignora imagem inválida
        }
      }
      state.draftPhotos = compressed;
      renderPhotoPreviews();
    }

    function renderPhotoPreviews() {
      const strip = document.getElementById("photoPreviewStrip");
      strip.innerHTML = state.draftPhotos
        .map(src => `<img src="${src}" class="preview-thumb" alt="Pré-visualização" />`)
        .join("");
    }

    function openModal(id) {
      document.getElementById(id).classList.add("open");
    }

    function closeModal(id) {
      document.getElementById(id).classList.remove("open");
    }

    function renderAdminDashboard() {
      const loginBox = document.getElementById("adminLoginBox");
      const dashBox = document.getElementById("adminDashboardBox");

      if (!state.adminLoggedIn) {
        loginBox.style.display = "block";
        dashBox.style.display = "none";
        return;
      }

      loginBox.style.display = "none";
      dashBox.style.display = "block";

      document.getElementById("cfgWhatsapp").value = state.config.whatsapp;
      document.getElementById("cfgNotice").value = state.config.notice;

      const listContainer = document.getElementById("adminListingsContainer");
      if (!state.listings.length) {
        listContainer.innerHTML = `<p style="font-size:13px; color:var(--text-muted);">Não há anúncios registados.</p>`;
        return;
      }

      listContainer.innerHTML = state.listings.map(item => `
        <div class="admin-item" data-id="${item.id}">
          <div class="admin-item-top">
            <div>
              <strong>${item.title}</strong> — <span>${formatKz(item.price)}</span>
              <div style="font-size:12px; color:var(--text-muted);">
                ${item.zone}, ${item.city} · ${item.category} · ${item.plan} · Tel: ${item.phone}
              </div>
            </div>
            <span class="pill ${item.approved ? "" : "destaque"}">
              ${item.approved ? "Aprovado" : "Pendente"}
            </span>
          </div>
          <div class="admin-actions">
            <button type="button" class="btn btn-emerald-light" data-action="toggle-approve" data-id="${item.id}">
              ${item.approved ? "Colocar Pendente" : "Aprovar Anúncio"}
            </button>
            <button type="button" class="btn btn-emerald-light" data-action="edit-price" data-id="${item.id}">
              Alterar Preço
            </button>
            <button type="button" class="btn btn-danger" data-action="delete" data-id="${item.id}">
              Remover
            </button>
          </div>
        </div>
      `).join("");
    }

    document.addEventListener("DOMContentLoaded", () => {
      populateFilterZones();
      populatePublishZones();
      applySafetyBanner();
      renderListings();

      document.getElementById("filterCity").addEventListener("change", () => {
        populateFilterZones();
        renderListings();
      });
      document.getElementById("filterZone").addEventListener("change", renderListings);
      document.getElementById("filterCategory").addEventListener("change", renderListings);
      document.getElementById("filterQuery").addEventListener("input", renderListings);

      document.getElementById("pubCity").addEventListener("change", populatePublishZones);
      document.getElementById("pubPhotos").addEventListener("change", handlePhotosInput);

      document.getElementById("openPublishBtn").addEventListener("click", () => {
        populatePublishZones();
        openModal("publishModal");
      });

      document.getElementById("openAdminBtn").addEventListener("click", () => {
        renderAdminDashboard();
        openModal("adminModal");
      });

      document.querySelectorAll("[data-close]").forEach(btn => {
        btn.addEventListener("click", () => closeModal(btn.getAttribute("data-close")));
      });

      document.querySelectorAll(".modal-backdrop").forEach(backdrop => {
        backdrop.addEventListener("click", e => {
          if (e.target === backdrop) closeModal(backdrop.id);
        });
      });

      document.getElementById("publishForm").addEventListener("submit", e => {
        e.preventDefault();
        const title = document.getElementById("pubTitle").value.trim();
        const price = Number(document.getElementById("pubPrice").value);
        const city = document.getElementById("pubCity").value;
        const zone = document.getElementById("pubZone").value;
        const category = document.getElementById("pubCategory").value;
        const plan = document.getElementById("pubPlan").value;
        const phone = document.getElementById("pubPhone").value.trim();
        const desc = document.getElementById("pubDesc").value.trim();

        const newItem = {
          id: "hc-" + Date.now(),
          title,
          price,
          city,
          zone,
          category,
          plan,
          phone,
          desc,
          photos: [...state.draftPhotos],
          approved: false
        };

        state.listings.unshift(newItem);
        saveListings();

        const receiptMsg = `Olá HUAMBO CASAS, submeti o anúncio "${title}" (${formatKz(price)}) em ${zone}, ${city} no plano ${plan}. Contacto: ${phone}. Segue o comprovativo Multicaixa Express.`;
        const waUrl = buildWhatsAppLink(state.config.whatsapp, receiptMsg);

        e.target.reset();
        state.draftPhotos = [];
        renderPhotoPreviews();
        populatePublishZones();
        closeModal("publishModal");
        renderListings();
        showToast("Anúncio registado! Envie o comprovativo no WhatsApp.");

        window.open(waUrl, "_blank", "noopener");
      });

      document.getElementById("adminLoginForm").addEventListener("submit", e => {
        e.preventDefault();
        const email = document.getElementById("adminEmail").value.trim().toLowerCase();
        const pass = document.getElementById("adminPass").value;
        if (email === OWNER_EMAIL.toLowerCase() && pass === OWNER_PASS) {
          state.adminLoggedIn = true;
          renderAdminDashboard();
          showToast("Sessão do proprietário iniciada.");
        } else {
          showToast("Credenciais inválidas.");
        }
      });

      document.getElementById("logoutAdminBtn").addEventListener("click", () => {
        state.adminLoggedIn = false;
        renderAdminDashboard();
      });

      document.getElementById("saveConfigBtn").addEventListener("click", () => {
        const wa = document.getElementById("cfgWhatsapp").value.trim();
        const notice = document.getElementById("cfgNotice").value.trim();
        if (wa) state.config.whatsapp = wa;
        if (notice) state.config.notice = notice;
        saveConfig();
        applySafetyBanner();
        showToast("Configurações guardadas.");
      });

      document.getElementById("adminListingsContainer").addEventListener("click", e => {
        const btn = e.target.closest("button[data-action]");
        if (!btn) return;
        const id = btn.getAttribute("data-id");
        const action = btn.getAttribute("data-action");
        const idx = state.listings.findIndex(x => x.id === id);
        if (idx === -1) return;

        if (action === "toggle-approve") {
          state.listings[idx].approved = !state.listings[idx].approved;
          saveListings();
          renderListings();
          renderAdminDashboard();
          showToast(state.listings[idx].approved ? "Anúncio aprovado." : "Anúncio movido para pendente.");
        } else if (action === "edit-price") {
          const nextPrice = prompt("Novo preço em Kz:", state.listings[idx].price);
          if (nextPrice !== null && !Number.isNaN(Number(nextPrice)) && Number(nextPrice) >= 0) {
            state.listings[idx].price = Number(nextPrice);
            saveListings();
            renderListings();
            renderAdminDashboard();
            showToast("Preço atualizado.");
          }
        } else if (action === "delete") {
          state.listings.splice(idx, 1);
          saveListings();
          renderListings();
          renderAdminDashboard();
          showToast("Anúncio removido.");
        }
      });
    });
  </script>
</body>
</html>

Huambo casas
