<!DOCTYPE html>
<html lang="pt-AO">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>HUAMBO CASAS — Só casa verificada. Sem burla.</title>
<style>
:root{--bg-main:#0D0E24;--bg-card:#17193B;--bg-input:#222552;--bg-soft:#191C42;--border-card:#2C2F66;--border-input:#3B3F85;--border-accent:#7C5CFF;--primary:#7C5CFF;--primary-hover:#6A48F5;--primary-soft:rgba(124,92,255,.16);--text-main:#FFF;--text-sub:#B8BCE0;--text-muted:#8A8FB8;--ok-bg:rgba(34,197,94,.16);--ok-text:#4ADE80;--radius-lg:20px;--radius-md:14px;--radius-sm:10px;--radius-pill:999px}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Inter,sans-serif;background:var(--bg-main);color:var(--text-main);min-height:100vh;display:flex;justify-content:center;line-height:1.45}
.app-shell{width:100%;max-width:480px;min-height:100vh;background:var(--bg-main);position:relative;padding-bottom:96px;border-left:1px solid rgba(124,92,255,.14);border-right:1px solid rgba(124,92,255,.14)}
.hidden{display:none!important}
.top-header{padding:18px 18px 12px;background:linear-gradient(180deg,rgba(23,25,59,.96),rgba(13,14,36,.92));border-bottom:1px solid var(--border-card);position:sticky;top:0;z-index:30}
.brand-row{display:flex;align-items:center;justify-content:space-between;gap:10px}
.brand-title{font-size:1.35rem;font-weight:800}.brand-title span{color:var(--primary)}
.brand-motto{font-size:.82rem;color:var(--text-sub);margin-top:2px}
.icon-btn{width:38px;height:38px;border-radius:var(--radius-sm);background:var(--bg-soft);border:1px solid var(--border-input);color:var(--text-main);display:inline-flex;align-items:center;justify-content:center;cursor:pointer}
.zone-pills{display:flex;gap:8px;margin-top:12px;overflow-x:auto;padding-bottom:4px;scrollbar-width:none}.zone-pills::-webkit-scrollbar{display:none}
.zone-pill{flex:0 0 auto;padding:7px 13px;border-radius:var(--radius-pill);font-size:.8rem;font-weight:600;background:var(--bg-soft);color:var(--text-sub);border:1px solid var(--border-input);cursor:pointer;white-space:nowrap}
.zone-pill.active{background:var(--primary-soft);border-color:var(--border-accent);color:var(--text-main)}
.screen{padding:16px}.card{background:var(--bg-card);border:1px solid var(--border-card);border-radius:var(--radius-lg);padding:18px;margin-bottom:14px}
.section-title{font-size:1.05rem;font-weight:700;margin-bottom:4px}.section-sub{font-size:.85rem;color:var(--text-sub);margin-bottom:14px}
.form-group{margin-bottom:14px}.form-label{display:block;font-size:.85rem;font-weight:600;color:var(--text-sub);margin-bottom:6px}
.form-input,.form-select,.form-textarea{width:100%;background:var(--bg-input);border:1.5px solid var(--border-input);border-radius:var(--radius-md);padding:12px 14px;color:var(--text-main);font-size:.94rem;outline:none}
.form-input::placeholder{color:var(--text-muted)}
.btn-primary{width:100%;padding:13px 16px;border:none;border-radius:var(--radius-md);background:var(--primary);color:#FFF;font-size:.96rem;font-weight:700;cursor:pointer}
.btn-secondary{width:100%;padding:12px 16px;border-radius:var(--radius-md);background:var(--bg-soft);border:1.5px solid var(--border-input);color:var(--text-main);font-size:.9rem;font-weight:600;cursor:pointer}
.btn-sm{padding:8px 11px;font-size:.78rem;border-radius:var(--radius-sm);font-weight:600;cursor:pointer;border:1px solid var(--border-input);background:var(--bg-soft);color:var(--text-main)}
.btn-sm.primary{background:var(--primary);border-color:var(--primary);color:#FFF}
.auth-tabs{display:grid;grid-template-columns:1fr 1fr;gap:8px;background:var(--bg-soft);padding:4px;border-radius:var(--radius-md);border:1px solid var(--border-card);margin-bottom:16px}
.auth-tab{padding:9px;border:none;border-radius:var(--radius-sm);background:transparent;color:var(--text-sub);font-weight:700;cursor:pointer}.auth-tab.active{background:var(--primary);color:#FFF}
.ad-banner{background:linear-gradient(135deg,#251F5C,#17193B 65%,#2D1B69);border:1px solid var(--border-accent);border-radius:var(--radius-lg);padding:16px;margin-bottom:14px}
.ad-tag{display:inline-block;font-size:.68rem;font-weight:800;padding:3px 8px;border-radius:var(--radius-pill);background:var(--primary-soft);color:#C7B8FF;border:1px solid rgba(124,92,255,.45);margin-bottom:8px}
.props-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.prop-card{background:var(--bg-card);border:1px solid var(--border-card);border-radius:var(--radius-md);overflow:hidden;display:flex;flex-direction:column}
.prop-thumb{width:100%;height:112px;object-fit:cover;background:var(--bg-soft);display:block}
.prop-body{padding:10px;display:flex;flex-direction:column;gap:6px;flex:1}
.badge-ok{display:inline-block;font-size:.7rem;font-weight:700;padding:2px 8px;border-radius:var(--radius-pill);background:var(--ok-bg);color:var(--ok-text);width:fit-content}
.prop-title{font-size:.9rem;font-weight:700}.prop-price{font-size:.88rem;font-weight:800;color:#A68FFF}.prop-loc{font-size:.76rem;color:var(--text-sub)}
.prop-actions{display:flex;align-items:center;justify-content:space-between;gap:6px;margin-top:auto;padding-top:6px}
.metrics-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.metric-box{background:var(--bg-soft);border:1px solid var(--border-input);border-radius:var(--radius-md);padding:10px 8px;text-align:center}
.metric-val{font-size:1.15rem;font-weight:800}.metric-lbl{font-size:.72rem;color:var(--text-sub);margin-top:2px}
.pending-item{background:var(--bg-soft);border:1px solid var(--border-input);border-radius:var(--radius-md);padding:12px;margin-bottom:10px}
.bottom-nav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;background:rgba(23,25,59,.96);border-top:1px solid var(--border-card);display:grid;grid-template-columns:repeat(5,1fr);padding:8px 4px 10px;z-index:40}
.nav-item{background:none;border:none;color:var(--text-sub);display:flex;flex-direction:column;align-items:center;gap:3px;font-size:.7rem;font-weight:600;cursor:pointer}
.nav-item.active{color:#A68FFF}
.toast{position:fixed;left:50%;bottom:84px;transform:translateX(-50%);background:#23275C;color:#FFF;border:1px solid var(--border-accent);padding:10px 16px;border-radius:var(--radius-pill);font-size:.84rem;font-weight:600;z-index:100;max-width:90%;text-align:center}
</style>
</head>
<body>
<div class="app-shell"><div id="app"></div><div id="toast-box" class="toast hidden"></div></div>
<script>
const DB_KEYS={props:"hc_props_v2",users:"hc_users_v2",session:"hc_session_v2",likes:"hc_likes_v2",stats:"hc_stats_v2",admin:"hc_admin_v2"};
const ADMIN_AUTH={email:"domingosmachado130@gmail.com",pass:"Ausenda130#"};
const SEED_PROPS=[
{id:"prop-1",title:"Casa T3 com quintal vedado",bairro:"Benfica",zone:"Huambo Cidade",tipo:"Arrendamento",preco:150000,plano:"Destaque",pub:true,status:"APROVADO",gostos:24,whatsapp:"244923000111",foto:"https://images.unsplash.com/photo-1568605114967-8130f3a36994?auto=format&fit=crop&w=800&q=70",ref:"HC-SEED-101"},
{id:"prop-2",title:"Apartamento T2 · Quadra 11",bairro:"Bloco 5 · Ap. 12",zone:"Centralidade da Caála",tipo:"Arrendamento",preco:120000,plano:"Mensal",pub:true,status:"APROVADO",gostos:31,whatsapp:"244923000222",foto:"https://images.unsplash.com/photo-1545324418-cc1a3fa10c00?auto=format&fit=crop&w=800&q=70",ref:"HC-SEED-102"},
{id:"prop-3",title:"Vivenda T4 moderna",bairro:"CRC",zone:"Caála",tipo:"Venda",preco:18500000,plano:"Destaque",pub:true,status:"APROVADO",gostos:19,whatsapp:"244923000333",foto:"https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=800&q=70",ref:"HC-SEED-103"}
];
let state={screen:"auth",authMode:"login",tipo:"Arrendamento",zone:"Todas",cent:"Centralidade da Caála",draft:null,comprovativo:""};
function loadData(k,f){try{const r=localStorage.getItem(k);return r?JSON.parse(r):f}catch{return f}}
function saveData(k,v){localStorage.setItem(k,JSON.stringify(v))}
function fmtKz(v){return Number(v||0).toLocaleString("pt-PT")+" Kz"}
function toast(m){const b=document.getElementById("toast-box");b.textContent=m;b.classList.remove("hidden");clearTimeout(window.__t);window.__t=setTimeout(()=>b.classList.add("hidden"),2800)}
function openWA(phone,title){const s=loadData(DB_KEYS.stats,{wa:48});s.wa=(s.wa||0)+1;saveData(DB_KEYS.stats,s);const clean=String(phone||"244923000000").replace(/\D/g,"");window.open(`https://wa.me/${clean}?text=${encodeURIComponent(`Olá, vi "${title}" no HUAMBO CASAS e quero informações.`)}`,"_blank")}
function toggleLike(id,e){if(e)e.stopPropagation();const likes=loadData(DB_KEYS.likes,[]);const props=loadData(DB_KEYS.props,[]);const p=props.find(x=>x.id===id);if(!p)return;if(likes.includes(id)){p.gostos=Math.max(0,(p.gostos||0)-1);saveData(DB_KEYS.likes,likes.filter(x=>x!==id))}else{p.gostos=(p.gostos||0)+1;likes.push(id);saveData(DB_KEYS.likes,likes)}saveData(DB_KEYS.props,props);render()}
function renderAuth(){
return `<section class="screen">
<div class="top-header" style="position:static;border-radius:20px;margin-bottom:14px"><div class="brand-row"><div><div class="brand-title">HUAMBO <span>CASAS</span></div><div class="brand-motto">Só casa verificada. Sem burla.</div></div><div class="icon-btn">🛡️</div></div>
<div class="zone-pills"><span class="zone-pill active">📍 Huambo Cidade</span><span class="zone-pill">📍 Caála</span><span class="zone-pill">🏢 Centralidade</span></div></div>
<div class="card">
<div class="auth-tabs"><button class="auth-tab ${state.authMode==="login"?"active":""}" onclick="state.authMode='login';render()">Entrar</button><button class="auth-tab ${state.authMode==="register"?"active":""}" onclick="state.authMode='register';render()">Criar Conta</button></div>
<h1 class="section-title" style="font-size:1.2rem">${state.authMode==="register"?"Criar conta no Huambo Casas":"Bem-vindo ao Huambo Casas"}</h1>
<p class="section-sub">${state.authMode==="register"?"Registe-se com e-mail ou número para interagir e publicar.":"Entre ou crie conta com e-mail ou número para ver casas verificadas."}</p>
<form onsubmit="handleAuth(event)">
${state.authMode==="register"?`<div class="form-group"><label class="form-label">Nome completo</label><input id="a-nome" class="form-input" placeholder="Ex: António Manuel" /></div>`:""}
<div class="form-group"><label class="form-label">Email ou telefone</label><input id="a-id" class="form-input" placeholder="o.seu@email.com ou 9XX XXX XXX" required /></div>
<div class="form-group"><label class="form-label">Senha</label><input id="a-pw" type="password" class="form-input" placeholder="••••••••" required /></div>
<button type="submit" class="btn-primary">${state.authMode==="register"?"CRIAR CONTA GRÁTIS":"ENTRAR"}</button>
</form>
<div style="text-align:center;font-size:.82rem;color:var(--text-muted);margin:14px 0">Acesso obrigatório com conta por e-mail ou número</div>
<button class="btn-secondary" style="margin-bottom:10px" onclick="state.authMode=state.authMode==='login'?'register':'login';render()">${state.authMode==="login"?"👤+ Criar conta grátis":"🔑 Já tenho conta — Entrar"}</button>
<button class="btn-secondary" onclick="toast('No navegador, toque no menu e escolha Adicionar ao ecrã inicial.')">⬇️ Instalar aplicação no telemóvel</button>
</div><p style="text-align:center;font-size:.78rem;color:var(--text-muted);padding:8px 16px">Huambo Casas · Só casa verificada. Sem burla.</p></section>`}
function handleAuth(e){e.preventDefault();const id=document.getElementById("a-id").value.trim().toLowerCase();const pw=document.getElementById("a-pw").value;const nome=(document.getElementById("a-nome")?.value||"").trim();if(!id||!pw)return;const users=loadData(DB_KEYS.users,[]);let u=users.find(x=>x.identifier===id);if(!u){u={id:"usr-"+Date.now(),name:nome||id.split("@")[0],identifier:id,password:pw};users.push(u);saveData(DB_KEYS.users,users)}saveData(DB_KEYS.session,{userId:u.id,nome:u.name,identifier:u.identifier});state.screen="home";render();toast("Bem-vindo ao Huambo Casas!")}

function renderHome() {
  const approved = loadData(DB_KEYS.props, []).filter((p) => p.status === "APROVADO");
  const liked = loadData(DB_KEYS.likes, []);
  const pubList = approved.filter((p) => p.pub);
  const filtered = approved.filter((p) => p.tipo === state.tipo && (state.zone === "Todas" || p.zone === state.zone || (state.zone === "Centralidade" && p.zone.includes("Centralidade"))));
  return `
    <section class="screen">
      <div class="ad-banner">
        <span class="ad-tag">PUBLICIDADE</span>
        <div style="font-weight:700; margin-bottom:4px;">Destaque o seu imóvel ou produto no Huambo</div>
        <p class="section-sub" style="margin-bottom:10px;">Aprovação verificada e contacto direto no WhatsApp.</p>
        <button class="btn-sm primary" onclick="state.screen='publish'; render();">Promover agora</button>
      </div>
      <div class="card" style="padding:12px;">
        <div style="display:grid; grid-template-columns:1fr 1fr; gap:8px;">
          <button class="btn-sm ${state.tipo === "Arrendamento" ? "primary" : ""}" onclick="state.tipo='Arrendamento'; render();">Arrendamento</button>
          <button class="btn-sm ${state.tipo === "Venda" ? "primary" : ""}" onclick="state.tipo='Venda'; render();">Venda</button>
        </div>
      </div>
      <h2 class="section-title">Em Marketing &amp; Destaque</h2>
      <div class="zone-pills" style="margin-bottom:14px;">
        ${pubList.map((p) => `
          <div class="card" style="flex:0 0 225px; margin:0; padding:12px;">
            <span class="ad-tag">MARKETING · ${p.plano}</span>
            <div class="prop-title">${p.title}</div>
            <div class="prop-price">${fmtKz(p.preco)}</div>
            <div class="prop-loc" style="margin-bottom:8px;">${p.bairro} · ${p.zone}</div>
            <div class="prop-actions">
              <button class="btn-sm" onclick="toggleLike('${p.id}', event)">${liked.includes(p.id) ? "💜" : "🤍"} ${p.gostos || 0}</button>
              <button class="btn-sm primary" onclick="openWA('${p.whatsapp}', '${p.title}')">WhatsApp</button>
            </div>
          </div>
        `).join("")}
      </div>
      <h2 class="section-title" style="margin-bottom:10px;">Casas Verificadas</h2>
      <div class="props-grid">
        ${filtered.map((p) => `
          <article class="prop-card">
            <img class="prop-thumb" src="${p.foto}" alt="${p.title}" />
            <div class="prop-body">
              <span class="badge-ok">✓ Verificada</span>
              <div class="prop-title">${p.title}</div>
              <div class="prop-price">${fmtKz(p.preco)}</div>
              <div class="prop-loc">${p.bairro} · ${p.zone}</div>
              <div class="prop-actions">
                <button class="btn-sm" onclick="toggleLike('${p.id}', event)">${liked.includes(p.id) ? "💜" : "🤍"} ${p.gostos || 0}</button>
                <button class="btn-sm primary" onclick="openWA('${p.whatsapp}', '${p.title}')">WA</button>
              </div>
            </div>
          </article>
        `).join("")}
      </div>
    </section>
  `;
}
function renderCentralidades() {
  const cents = ["Centralidade da Caála", "Centralidade do Lossambo", "Centralidade Halavala"];
  const items = loadData(DB_KEYS.props, []).filter((p) => p.status === "APROVADO" && p.zone === state.cent);
  return `
    <section class="screen">
      <div class="card">
        <h2 class="section-title">Centralidades</h2>
        <div class="zone-pills">
          ${cents.map((c) => `<button class="zone-pill ${state.cent === c ? "active" : ""}" onclick="state.cent='${c}'; render();">${c}</button>`).join("")}
        </div>
      </div>
      ${items.length ? items.map((p) => `
        <div class="card">
          <span class="badge-ok">✓ Verificada</span>
          <h3 class="section-title" style="margin-top:6px;">${p.title}</h3>
          <p class="section-sub">${p.bairro} · ${fmtKz(p.preco)}</p>
          <button class="btn-sm primary" onclick="openWA('${p.whatsapp}', '${p.title}')">Conversar no WhatsApp</button>
        </div>
      `).join("") : `<div class="card"><p class="section-sub" style="margin:0;">Sem imóveis verificados nesta centralidade no momento.</p></div>`}
    </section>
  `;
}
function renderPublish() {
  if (state.draft) {
    return `
      <section class="screen">
        <div class="card">
          <h2 class="section-title">Transferência Express &amp; Comprovativo</h2>
          <p class="section-sub">Plano: <strong>${state.draft.plano}</strong> · Ref: <strong>${state.draft.ref}</strong></p>
          <a href="https://www.multicaixa.ao/pt/particulares/multicaixa-express" target="_blank" rel="noopener noreferrer" class="btn-secondary" style="display:block; text-align:center; text-decoration:none; margin-bottom:12px;">Abrir Multicaixa Express</a>
          <form onsubmit="finishPublish(event)">
            <div class="form-group"><label class="form-label">Anexar comprovativo</label><input type="file" class="form-input" accept="image/*,application/pdf" required onchange="onProofPick(event)" /></div>
            <button type="submit" class="btn-primary">SUBMETER PARA APROVAÇÃO</button>
          </form>
        </div>
      </section>
    `;
  }
  return `
    <section class="screen">
      <div class="card">
        <h2 class="section-title">Publicar Casa / Destaque</h2>
        <form onsubmit="startPayment(event)">
          <div class="form-group"><label class="form-label">Título</label><input id="p-tit" class="form-input" required /></div>
          <div class="form-group"><label class="form-label">Bairro / Bloco</label><input id="p-bai" class="form-input" required /></div>
          <div class="form-group"><label class="form-label">Zona</label><select id="p-zon" class="form-select"><option>Huambo Cidade</option><option>Caála</option><option>Centralidade da Caála</option><option>Centralidade do Lossambo</option><option>Centralidade Halavala</option></select></div>
          <div class="form-group"><label class="form-label">Tipo</label><select id="p-tip" class="form-select"><option>Arrendamento</option><option>Venda</option></select></div>
          <div class="form-group"><label class="form-label">Preço (Kz)</label><input id="p-pre" type="number" class="form-input" required /></div>
          <div class="form-group"><label class="form-label">Plano</label><select id="p-pla" class="form-select"><option value="Normal">Publicação Normal — 2.000 Kz</option><option value="Destaque" selected>Destaque — 4.000 Kz</option><option value="Mensal">Plano Mensal — 10.000 Kz</option></select></div>
          <button type="submit" class="btn-primary">CONTINUAR PARA PAGAMENTO</button>
        </form>
      </div>
    </section>
  `;
}
function startPayment(e) {
  e.preventDefault();
  const sess = loadData(DB_KEYS.session, {});
  state.draft = {id:"h-"+Date.now(),title:document.getElementById("p-tit").value.trim(),bairro:document.getElementById("p-bai").value.trim(),zone:document.getElementById("p-zon").value,tipo:document.getElementById("p-tip").value,preco:Number(document.getElementById("p-pre").value),plano:document.getElementById("p-pla").value,pub:document.getElementById("p-pla").value!=="Normal",status:"PENDENTE",gostos:0,whatsapp:"244923000000",owner:sess.nome||"Anunciante",foto:SEED_PROPS[0].foto,ref:"HC-"+Math.floor(100000+Math.random()*900000)};
  render();
}
function onProofPick(e){const f=e.target.files?.[0];state.comprovativo=f?f.name:""}
function finishPublish(e){e.preventDefault();if(!state.draft||!state.comprovativo)return;const props=loadData(DB_KEYS.props,[]);props.unshift({...state.draft,comprovativo:state.comprovativo});saveData(DB_KEYS.props,props);state.draft=null;state.comprovativo="";state.screen="home";render();toast("Enviado para aprovação no Painel do Dono!")}
function renderAdmin() {
  if (!loadData(DB_KEYS.admin, false)) {
    return `<section class="screen"><div class="card"><h2 clas
