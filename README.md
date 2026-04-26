<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VintedPro — Dashboard Vendeur</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&family=Instrument+Sans:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --teal: #00B4A6;
    --teal-dark: #008F84;
    --teal-glow: rgba(0,180,166,0.18);
    --coral: #FF6B6B;
    --gold: #FFD166;
    --bg: #0D0F14;
    --bg2: #13161E;
    --bg3: #1A1E29;
    --border: rgba(255,255,255,0.07);
    --text: #E8EAF0;
    --muted: #6B7280;
    --success: #34D399;
    --warning: #FBBF24;
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  html, body { height:100%; background:var(--bg); color:var(--text); font-family:'Instrument Sans',sans-serif; overflow-x:hidden; }

  /* Noise texture overlay */
  body::before {
    content:'';
    position:fixed; inset:0;
    background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
    pointer-events:none; z-index:0; opacity:0.4;
  }

  /* Ambient glow */
  body::after {
    content:'';
    position:fixed; top:-20%; left:-10%;
    width:60vw; height:60vh;
    background: radial-gradient(ellipse, rgba(0,180,166,0.07) 0%, transparent 70%);
    pointer-events:none; z-index:0;
  }

  .layout { display:grid; grid-template-columns:240px 1fr; min-height:100vh; position:relative; z-index:1; }

  /* SIDEBAR */
  .sidebar {
    background:var(--bg2);
    border-right: 1px solid var(--border);
    padding:0;
    display:flex; flex-direction:column;
    position:sticky; top:0; height:100vh;
  }
  .logo {
    padding:28px 24px 24px;
    border-bottom: 1px solid var(--border);
  }
  .logo-mark {
    font-family:'Syne',sans-serif;
    font-weight:800; font-size:22px;
    letter-spacing:-0.5px;
    color:#fff;
  }
  .logo-mark span { color:var(--teal); }
  .logo-sub {
    font-family:'DM Mono',monospace;
    font-size:10px; color:var(--muted);
    margin-top:3px; letter-spacing:1px;
    text-transform:uppercase;
  }

  .nav { padding:16px 12px; flex:1; }
  .nav-section-label {
    font-family:'DM Mono',monospace;
    font-size:9px; color:var(--muted);
    letter-spacing:2px; text-transform:uppercase;
    padding:0 12px 8px;
    margin-top:8px;
  }
  .nav-item {
    display:flex; align-items:center; gap:10px;
    padding:10px 12px; border-radius:10px;
    cursor:pointer; font-size:14px; font-weight:500;
    color:var(--muted); transition:all 0.2s;
    margin-bottom:2px; position:relative;
  }
  .nav-item:hover { color:var(--text); background:var(--bg3); }
  .nav-item.active {
    color:#fff; background:var(--teal-glow);
    border: 1px solid rgba(0,180,166,0.25);
  }
  .nav-item.active::before {
    content:''; position:absolute; left:-12px; top:50%;
    transform:translateY(-50%);
    width:3px; height:60%; background:var(--teal);
    border-radius:0 3px 3px 0;
  }
  .nav-icon { font-size:16px; width:20px; text-align:center; }
  .nav-badge {
    margin-left:auto; background:var(--coral);
    color:#fff; font-size:10px; font-weight:700;
    padding:2px 7px; border-radius:20px;
    font-family:'DM Mono',monospace;
  }

  .sidebar-footer {
    padding:16px;
    border-top:1px solid var(--border);
  }
  .user-card {
    display:flex; align-items:center; gap:10px;
    padding:10px; border-radius:10px;
    background:var(--bg3);
  }
  .avatar {
    width:34px; height:34px; border-radius:50%;
    background: linear-gradient(135deg, var(--teal), var(--teal-dark));
    display:flex; align-items:center; justify-content:center;
    font-family:'Syne',sans-serif; font-weight:700; font-size:14px; color:#fff;
  }
  .user-info { flex:1; min-width:0; }
  .user-name { font-size:13px; font-weight:600; }
  .user-tier {
    font-family:'DM Mono',monospace; font-size:10px;
    color:var(--gold); letter-spacing:0.5px;
  }

  /* MAIN */
  .main { padding:32px; overflow-y:auto; }

  /* HEADER */
  .header { display:flex; align-items:flex-start; justify-content:space-between; margin-bottom:32px; }
  .header-left h1 { font-family:'Syne',sans-serif; font-weight:800; font-size:26px; letter-spacing:-0.5px; }
  .header-left p { color:var(--muted); font-size:14px; margin-top:4px; }
  .header-right { display:flex; gap:10px; align-items:center; }
  .btn {
    padding:9px 18px; border-radius:10px; border:none;
    cursor:pointer; font-family:'Instrument Sans',sans-serif;
    font-size:13px; font-weight:600; transition:all 0.2s;
  }
  .btn-ghost {
    background:var(--bg3); color:var(--text);
    border:1px solid var(--border);
  }
  .btn-ghost:hover { border-color:rgba(255,255,255,0.2); }
  .btn-primary {
    background:var(--teal); color:#fff;
    box-shadow: 0 0 20px var(--teal-glow);
  }
  .btn-primary:hover { background:var(--teal-dark); transform:translateY(-1px); }

  /* TABS */
  .tabs { display:flex; gap:4px; margin-bottom:28px; background:var(--bg2); padding:4px; border-radius:12px; width:fit-content; border:1px solid var(--border); }
  .tab { padding:8px 18px; border-radius:9px; cursor:pointer; font-size:13px; font-weight:500; color:var(--muted); transition:all 0.2s; }
  .tab.active { background:var(--bg3); color:#fff; border:1px solid var(--border); }
  .tab:hover:not(.active) { color:var(--text); }

  /* STATS GRID */
  .stats-grid { display:grid; grid-template-columns:repeat(4,1fr); gap:16px; margin-bottom:28px; }
  .stat-card {
    background:var(--bg2); border:1px solid var(--border);
    border-radius:16px; padding:20px;
    position:relative; overflow:hidden;
    transition:border-color 0.2s, transform 0.2s;
  }
  .stat-card:hover { border-color:rgba(0,180,166,0.3); transform:translateY(-2px); }
  .stat-card::before {
    content:''; position:absolute; top:0; right:0;
    width:80px; height:80px;
    border-radius:0 16px 0 100%;
    opacity:0.06;
  }
  .stat-card:nth-child(1)::before { background:var(--teal); }
  .stat-card:nth-child(2)::before { background:var(--gold); }
  .stat-card:nth-child(3)::before { background:var(--coral); }
  .stat-card:nth-child(4)::before { background:var(--success); }

  .stat-label { font-size:12px; color:var(--muted); font-weight:500; margin-bottom:10px; text-transform:uppercase; letter-spacing:0.5px; }
  .stat-value { font-family:'Syne',sans-serif; font-weight:800; font-size:28px; letter-spacing:-1px; }
  .stat-change { display:inline-flex; align-items:center; gap:4px; margin-top:6px; font-size:12px; font-family:'DM Mono',monospace; }
  .stat-change.up { color:var(--success); }
  .stat-change.down { color:var(--coral); }
  .stat-icon { position:absolute; top:20px; right:20px; font-size:22px; opacity:0.6; }

  /* TWO COL */
  .two-col { display:grid; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:16px; }
  .three-col { display:grid; grid-template-columns:1.6fr 1fr 1fr; gap:16px; margin-bottom:16px; }

  /* CARD */
  .card {
    background:var(--bg2); border:1px solid var(--border);
    border-radius:16px; padding:22px;
  }
  .card-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:18px; }
  .card-title { font-family:'Syne',sans-serif; font-weight:700; font-size:15px; }
  .card-action { font-size:12px; color:var(--teal); cursor:pointer; font-weight:500; }
  .card-action:hover { text-decoration:underline; }

  /* TABLE */
  .table { width:100%; border-collapse:collapse; }
  .table th { text-align:left; font-size:10px; font-family:'DM Mono',monospace; color:var(--muted); text-transform:uppercase; letter-spacing:1px; padding:0 0 12px; border-bottom:1px solid var(--border); }
  .table td { padding:13px 0; border-bottom:1px solid var(--border); font-size:13px; vertical-align:middle; }
  .table tr:last-child td { border-bottom:none; }
  .table tr:hover td { color:#fff; }

  .item-thumb {
    width:38px; height:38px; border-radius:8px;
    object-fit:cover; margin-right:10px;
    display:inline-flex; align-items:center; justify-content:center;
    font-size:18px; vertical-align:middle;
    background:var(--bg3);
  }
  .item-name { font-weight:500; }
  .item-meta { font-size:11px; color:var(--muted); margin-top:2px; font-family:'DM Mono',monospace; }

  .badge {
    display:inline-block; padding:3px 9px; border-radius:20px;
    font-size:11px; font-weight:600; font-family:'DM Mono',monospace;
  }
  .badge-green { background:rgba(52,211,153,0.12); color:var(--success); }
  .badge-yellow { background:rgba(251,191,36,0.12); color:var(--warning); }
  .badge-red { background:rgba(255,107,107,0.12); color:var(--coral); }
  .badge-gray { background:var(--bg3); color:var(--muted); }
  .badge-teal { background:var(--teal-glow); color:var(--teal); }

  /* MINI CHART */
  .mini-chart { display:flex; align-items:flex-end; gap:4px; height:60px; margin-bottom:4px; }
  .mini-bar {
    flex:1; border-radius:4px 4px 0 0;
    background:var(--bg3);
    transition:background 0.2s;
    cursor:pointer; min-height:4px;
  }
  .mini-bar:hover { background:var(--teal); }
  .mini-bar.active { background:var(--teal); }
  .chart-labels { display:flex; gap:4px; margin-top:6px; }
  .chart-label { flex:1; text-align:center; font-size:9px; color:var(--muted); font-family:'DM Mono',monospace; }

  /* REVENUE CHART */
  .revenue-bars { display:flex; align-items:flex-end; gap:6px; height:120px; padding-top:10px; }
  .rev-bar-wrap { flex:1; display:flex; flex-direction:column; align-items:center; gap:4px; height:100%; justify-content:flex-end; }
  .rev-bar {
    width:100%; border-radius:6px 6px 0 0;
    background: linear-gradient(180deg, var(--teal), var(--teal-dark));
    transition:all 0.3s; cursor:pointer; position:relative;
  }
  .rev-bar:hover { filter:brightness(1.2); }
  .rev-bar.secondary { background: linear-gradient(180deg, var(--bg3), var(--bg3)); border:1px solid var(--border); border-bottom:none; }
  .rev-month { font-size:10px; color:var(--muted); font-family:'DM Mono',monospace; }

  /* MESSAGES */
  .msg-list { display:flex; flex-direction:column; gap:10px; }
  .msg-item {
    display:flex; align-items:flex-start; gap:10px;
    padding:12px; border-radius:12px; background:var(--bg3);
    cursor:pointer; transition:all 0.2s;
    border:1px solid transparent;
  }
  .msg-item:hover { border-color:var(--teal); }
  .msg-item.unread { border-color:rgba(0,180,166,0.2); }
  .msg-avatar {
    width:36px; height:36px; border-radius:50%; flex-shrink:0;
    display:flex; align-items:center; justify-content:center;
    font-weight:700; font-size:14px; color:#fff;
  }
  .msg-body { flex:1; min-width:0; }
  .msg-top { display:flex; justify-content:space-between; align-items:baseline; margin-bottom:3px; }
  .msg-name { font-size:13px; font-weight:600; }
  .msg-time { font-size:10px; color:var(--muted); font-family:'DM Mono',monospace; }
  .msg-preview { font-size:12px; color:var(--muted); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
  .msg-product { font-size:11px; color:var(--teal); margin-top:2px; }
  .unread-dot { width:8px; height:8px; border-radius:50%; background:var(--teal); flex-shrink:0; margin-top:4px; }

  /* AUTO REPLIES */
  .auto-card {
    background:var(--bg3); border-radius:12px; padding:14px 16px;
    display:flex; align-items:center; justify-content:space-between;
    margin-bottom:8px; border:1px solid var(--border);
  }
  .auto-info {}
  .auto-title { font-size:13px; font-weight:500; margin-bottom:3px; }
  .auto-trigger { font-size:11px; color:var(--muted); font-family:'DM Mono',monospace; }
  .toggle {
    width:42px; height:24px; border-radius:20px;
    background:var(--teal); cursor:pointer; position:relative;
    transition:background 0.2s; flex-shrink:0;
  }
  .toggle.off { background:var(--bg2); border:1px solid var(--border); }
  .toggle::after {
    content:''; position:absolute; top:3px; right:3px;
    width:18px; height:18px; border-radius:50%; background:#fff;
    transition:right 0.2s;
  }
  .toggle.off::after { right:unset; left:3px; }

  /* PRICING TOOL */
  .price-item {
    display:flex; align-items:center; justify-content:space-between;
    padding:12px 0; border-bottom:1px solid var(--border);
  }
  .price-item:last-child { border-bottom:none; }
  .price-left { display:flex; align-items:center; gap:12px; }
  .price-thumb { width:40px; height:40px; border-radius:8px; background:var(--bg3); display:flex; align-items:center; justify-content:center; font-size:18px; }
  .price-details {}
  .price-name { font-size:13px; font-weight:500; }
  .price-current { font-size:11px; color:var(--muted); font-family:'DM Mono',monospace; }
  .price-suggestion {
    display:flex; align-items:center; gap:8px;
  }
  .price-new { font-family:'Syne',sans-serif; font-weight:700; font-size:16px; color:var(--teal); }
  .price-arrow { color:var(--muted); font-size:12px; }
  .price-old { font-size:12px; color:var(--muted); text-decoration:line-through; font-family:'DM Mono',monospace; }

  /* ALERT */
  .alert {
    display:flex; align-items:center; gap:12px; padding:12px 16px;
    border-radius:12px; margin-bottom:10px; border:1px solid;
  }
  .alert-info { background:rgba(0,180,166,0.08); border-color:rgba(0,180,166,0.2); }
  .alert-warn { background:rgba(251,191,36,0.08); border-color:rgba(251,191,36,0.2); }
  .alert-icon { font-size:18px; }
  .alert-text { font-size:13px; line-height:1.5; }
  .alert-text strong { color:#fff; }

  /* PROGRESS */
  .progress-bar { height:6px; background:var(--bg3); border-radius:10px; overflow:hidden; margin-top:8px; }
  .progress-fill { height:100%; border-radius:10px; background: linear-gradient(90deg, var(--teal), var(--teal-dark)); transition:width 1s ease; }

  /* SECTION TITLE */
  .section-divider { display:flex; align-items:center; gap:12px; margin:24px 0 16px; }
  .section-divider-title { font-family:'Syne',sans-serif; font-weight:700; font-size:13px; color:var(--muted); text-transform:uppercase; letter-spacing:1px; white-space:nowrap; }
  .section-divider-line { flex:1; height:1px; background:var(--border); }

  /* SCROLL */
  ::-webkit-scrollbar { width:6px; }
  ::-webkit-scrollbar-track { background:transparent; }
  ::-webkit-scrollbar-thumb { background:var(--bg3); border-radius:10px; }

  /* PANEL SWITCHER */
  .panel { display:none; }
  .panel.active { display:block; }

  /* PAGE NAV highlight */
  .nav-item[data-panel="overview"].active,
  .nav-item[data-panel="annonces"].active,
  .nav-item[data-panel="stats"].active,
  .nav-item[data-panel="messages"].active { color:#fff; }

  /* ANIMATIONS */
  @keyframes fadeUp {
    from { opacity:0; transform:translateY(16px); }
    to { opacity:1; transform:translateY(0); }
  }
  .panel.active > * { animation: fadeUp 0.35s ease both; }
  .panel.active > *:nth-child(2) { animation-delay:0.05s; }
  .panel.active > *:nth-child(3) { animation-delay:0.1s; }
  .panel.active > *:nth-child(4) { animation-delay:0.15s; }
  .panel.active > *:nth-child(5) { animation-delay:0.2s; }

  /* Tooltip */
  [title] { position:relative; cursor:default; }
</style>
</head>
<body>
<div class="layout">

  <!-- SIDEBAR -->
  <aside class="sidebar">
    <div class="logo">
      <div class="logo-mark">Vinted<span>Pro</span></div>
      <div class="logo-sub">Gestion vendeur avancée</div>
    </div>
    <nav class="nav">
      <div class="nav-section-label">Principal</div>
      <div class="nav-item active" data-panel="overview" onclick="switchPanel('overview',this)">
        <span class="nav-icon">⬡</span> Vue d'ensemble
      </div>
      <div class="nav-item" data-panel="annonces" onclick="switchPanel('annonces',this)">
        <span class="nav-icon">🏷</span> Annonces
        <span class="nav-badge">312</span>
      </div>
      <div class="nav-item" data-panel="stats" onclick="switchPanel('stats',this)">
        <span class="nav-icon">◈</span> Statistiques
      </div>
      <div class="nav-item" data-panel="messages" onclick="switchPanel('messages',this)">
        <span class="nav-icon">✉</span> Messages
        <span class="nav-badge">7</span>
      </div>
      <div class="nav-section-label" style="margin-top:16px">Outils</div>
      <div class="nav-item" onclick="alert('Fonctionnalité bientôt disponible !')">
        <span class="nav-icon">↻</span> Reposter en masse
      </div>
      <div class="nav-item" onclick="alert('Fonctionnalité bientôt disponible !')">
        <span class="nav-icon">✦</span> Booster les prix
      </div>
      <div class="nav-item" onclick="alert('Fonctionnalité bientôt disponible !')">
        <span class="nav-icon">⬓</span> Export CSV
      </div>
    </nav>
    <div class="sidebar-footer">
      <div class="user-card">
        <div class="avatar">ML</div>
        <div class="user-info">
          <div class="user-name">Marie L.</div>
          <div class="user-tier">★ VENDEUR PRO</div>
        </div>
      </div>
    </div>
  </aside>

  <!-- MAIN -->
  <main class="main">

    <!-- PANEL: OVERVIEW -->
    <div class="panel active" id="panel-overview">

      <div class="header">
        <div class="header-left">
          <h1>Vue d'ensemble</h1>
          <p>Dimanche 26 avril 2026 · Bonjour Marie 👋</p>
        </div>
        <div class="header-right">
          <button class="btn btn-ghost">↓ Exporter</button>
          <button class="btn btn-primary">+ Nouvelle annonce</button>
        </div>
      </div>

      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-icon">💶</div>
          <div class="stat-label">Revenus ce mois</div>
          <div class="stat-value" style="color:var(--teal)">1 847€</div>
          <div class="stat-change up">↑ +18.4% vs mois dernier</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">📦</div>
          <div class="stat-label">Annonces actives</div>
          <div class="stat-value">312</div>
          <div class="stat-change up">↑ +24 cette semaine</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">🛒</div>
          <div class="stat-label">Ventes ce mois</div>
          <div class="stat-value">47</div>
          <div class="stat-change down">↓ -3 vs objectif</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">👁</div>
          <div class="stat-label">Vues totales</div>
          <div class="stat-value">8 941</div>
          <div class="stat-change up">↑ +12.1% cette semaine</div>
        </div>
      </div>

      <!-- Alertes -->
      <div class="alert alert-warn">
        <span class="alert-icon">⚡</span>
        <div class="alert-text"><strong>12 annonces</strong> n'ont eu aucune vue depuis 14 jours — envisagez de baisser le prix ou de reposter.</div>
      </div>
      <div class="alert alert-info">
        <span class="alert-icon">✦</span>
        <div class="alert-text"><strong>7 messages</strong> non répondus — temps de réponse moyen actuel : 2h14. Activez les réponses automatiques.</div>
      </div>

      <div class="three-col">
        <!-- Revenus hebdo -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Revenus — 8 dernières semaines</span>
            <span class="card-action">Détail →</span>
          </div>
          <div class="revenue-bars" id="revChart"></div>
          <div class="chart-labels" id="revLabels"></div>
        </div>

        <!-- Taux conversion -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Performance</span>
          </div>
          <div style="display:flex;flex-direction:column;gap:16px">
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:4px">
                <span style="font-size:12px;color:var(--muted)">Taux de conversion</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--teal)">5.3%</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:53%"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:4px">
                <span style="font-size:12px;color:var(--muted)">Favoris / Vente</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--gold)">68%</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:68%;background:linear-gradient(90deg,var(--gold),#e5a800)"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:4px">
                <span style="font-size:12px;color:var(--muted)">Note vendeur</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--success)">97%</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:97%;background:linear-gradient(90deg,var(--success),#059669)"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:4px">
                <span style="font-size:12px;color:var(--muted)">Objectif mensuel</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--coral)">78%</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:78%;background:linear-gradient(90deg,var(--coral),#d94f4f)"></div></div>
            </div>
          </div>
        </div>

        <!-- Top catégories -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Top catégories</span>
          </div>
          <div style="display:flex;flex-direction:column;gap:12px">
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:5px">
                <span style="font-size:13px">👗 Robes & Jupes</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--teal)">487€</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:80%"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:5px">
                <span style="font-size:13px">👟 Chaussures</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--teal)">312€</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:52%"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:5px">
                <span style="font-size:13px">👜 Sacs & Accessoires</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--teal)">276€</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:45%"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:5px">
                <span style="font-size:13px">🧥 Manteaux</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--teal)">198€</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:32%"></div></div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:5px">
                <span style="font-size:13px">💍 Bijoux</span>
                <span style="font-size:12px;font-family:'DM Mono',monospace;color:var(--teal)">89€</span>
              </div>
              <div class="progress-bar"><div class="progress-fill" style="width:14%"></div></div>
            </div>
          </div>
        </div>
      </div>

      <!-- Dernières ventes -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Dernières ventes</span>
          <span class="card-action">Tout voir →</span>
        </div>
        <table class="table">
          <thead>
            <tr>
              <th>Article</th>
              <th>Acheteur</th>
              <th>Prix</th>
              <th>Date</th>
              <th>Statut</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td><span class="item-thumb">👗</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Robe Zara fleurie S</div><div class="item-meta">REF-2847</div></div></td>
              <td style="color:var(--muted)">@camille_m</td>
              <td style="font-family:'DM Mono',monospace;font-weight:500">24€</td>
              <td style="color:var(--muted);font-size:12px;font-family:'DM Mono',monospace">Aujourd'hui</td>
              <td><span class="badge badge-green">Livré</span></td>
            </tr>
            <tr>
              <td><span class="item-thumb">👟</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Nike Air Max 90 T38</div><div class="item-meta">REF-2831</div></div></td>
              <td style="color:var(--muted)">@julie.w</td>
              <td style="font-family:'DM Mono',monospace;font-weight:500">67€</td>
              <td style="color:var(--muted);font-size:12px;font-family:'DM Mono',monospace">Hier</td>
              <td><span class="badge badge-yellow">En transit</span></td>
            </tr>
            <tr>
              <td><span class="item-thumb">👜</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Sac cuir Mango beige</div><div class="item-meta">REF-2819</div></div></td>
              <td style="color:var(--muted)">@sarah_b</td>
              <td style="font-family:'DM Mono',monospace;font-weight:500">38€</td>
              <td style="color:var(--muted);font-size:12px;font-family:'DM Mono',monospace">24 avr.</td>
              <td><span class="badge badge-green">Livré</span></td>
            </tr>
            <tr>
              <td><span class="item-thumb">🧥</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Manteau laine H&M M</div><div class="item-meta">REF-2804</div></div></td>
              <td style="color:var(--muted)">@lea_paris</td>
              <td style="font-family:'DM Mono',monospace;font-weight:500">45€</td>
              <td style="color:var(--muted);font-size:12px;font-family:'DM Mono',monospace">23 avr.</td>
              <td><span class="badge badge-teal">Expédié</span></td>
            </tr>
            <tr>
              <td><span class="item-thumb">💍</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Collier doré vintage</div><div class="item-meta">REF-2798</div></div></td>
              <td style="color:var(--muted)">@anna_k</td>
              <td style="font-family:'DM Mono',monospace;font-weight:500">12€</td>
              <td style="color:var(--muted);font-size:12px;font-family:'DM Mono',monospace">22 avr.</td>
              <td><span class="badge badge-green">Livré</span></td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- PANEL: ANNONCES -->
    <div class="panel" id="panel-annonces">
      <div class="header">
        <div class="header-left">
          <h1>Gestion des annonces</h1>
          <p>312 annonces actives · Tri et actions en masse</p>
        </div>
        <div class="header-right">
          <button class="btn btn-ghost">Reposter tout</button>
          <button class="btn btn-ghost">Filtrer ↓</button>
          <button class="btn btn-primary">+ Ajouter</button>
        </div>
      </div>

      <div class="tabs">
        <div class="tab active" onclick="switchTab(this)">Toutes (312)</div>
        <div class="tab" onclick="switchTab(this)">Actives (287)</div>
        <div class="tab" onclick="switchTab(this)">Inactives (25)</div>
        <div class="tab" onclick="switchTab(this)">Sans vues (12)</div>
        <div class="tab" onclick="switchTab(this)">En promotion (8)</div>
      </div>

      <!-- Suggestions de prix IA -->
      <div class="card" style="margin-bottom:16px">
        <div class="card-header">
          <span class="card-title">✦ Suggestions de prix intelligentes</span>
          <span class="card-action">Appliquer tout</span>
        </div>
        <p style="font-size:12px;color:var(--muted);margin-bottom:16px">Basé sur les ventes récentes et la demande du marché.</p>
        <div class="price-item">
          <div class="price-left">
            <div class="price-thumb">👗</div>
            <div class="price-details">
              <div class="price-name">Robe Zara bordeaux M</div>
              <div class="price-current">En ligne depuis 21 jours · 0 acheteurs</div>
            </div>
          </div>
          <div class="price-suggestion">
            <div class="price-old">35€</div>
            <div class="price-arrow">→</div>
            <div class="price-new">27€</div>
            <button class="btn btn-primary" style="padding:6px 14px;font-size:12px">Appliquer</button>
          </div>
        </div>
        <div class="price-item">
          <div class="price-left">
            <div class="price-thumb">👟</div>
            <div class="price-details">
              <div class="price-name">Converse Chuck 70 T39</div>
              <div class="price-current">En ligne depuis 35 jours · 2 favoris</div>
            </div>
          </div>
          <div class="price-suggestion">
            <div class="price-old">55€</div>
            <div class="price-arrow">→</div>
            <div class="price-new">44€</div>
            <button class="btn btn-primary" style="padding:6px 14px;font-size:12px">Appliquer</button>
          </div>
        </div>
        <div class="price-item">
          <div class="price-left">
            <div class="price-thumb">🧣</div>
            <div class="price-details">
              <div class="price-name">Écharpe cachemire crème</div>
              <div class="price-current">En ligne depuis 47 jours · 0 favoris</div>
            </div>
          </div>
          <div class="price-suggestion">
            <div class="price-old">28€</div>
            <div class="price-arrow">→</div>
            <div class="price-new">19€</div>
            <button class="btn btn-primary" style="padding:6px 14px;font-size:12px">Appliquer</button>
          </div>
        </div>
      </div>

      <!-- Liste annonces -->
      <div class="card">
        <div class="card-header">
          <span class="card-title">Toutes les annonces</span>
          <div style="display:flex;gap:8px;align-items:center">
            <input type="text" placeholder="🔍 Rechercher..." style="background:var(--bg3);border:1px solid var(--border);border-radius:8px;padding:7px 12px;color:var(--text);font-size:13px;font-family:'Instrument Sans',sans-serif;outline:none;width:200px">
            <span class="card-action">Sélectionner tout</span>
          </div>
        </div>
        <table class="table">
          <thead>
            <tr>
              <th style="width:20px"><input type="checkbox" style="accent-color:var(--teal)"></th>
              <th>Article</th>
              <th>Prix</th>
              <th>Vues</th>
              <th>Favoris</th>
              <th>Publié</th>
              <th>Statut</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody>
            <tr><td><input type="checkbox" style="accent-color:var(--teal)"></td><td><span class="item-thumb">👗</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Robe Sandro noire S</div><div class="item-meta">Robes · Taille S</div></div></td><td style="font-family:'DM Mono',monospace">89€</td><td>234</td><td>18</td><td style="font-size:12px;color:var(--muted);font-family:'DM Mono',monospace">2j</td><td><span class="badge badge-green">Actif</span></td><td style="display:flex;gap:6px;padding-top:13px"><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">✏️</button><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">↻</button></td></tr>
            <tr><td><input type="checkbox" style="accent-color:var(--teal)"></td><td><span class="item-thumb">👠</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Escarpins Minelli T37</div><div class="item-meta">Chaussures · T37</div></div></td><td style="font-family:'DM Mono',monospace">42€</td><td>156</td><td>9</td><td style="font-size:12px;color:var(--muted);font-family:'DM Mono',monospace">5j</td><td><span class="badge badge-green">Actif</span></td><td style="display:flex;gap:6px;padding-top:13px"><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">✏️</button><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">↻</button></td></tr>
            <tr><td><input type="checkbox" style="accent-color:var(--teal)"></td><td><span class="item-thumb">🧥</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Teddy bear jacket M</div><div class="item-meta">Manteaux · Taille M</div></div></td><td style="font-family:'DM Mono',monospace">55€</td><td>89</td><td>4</td><td style="font-size:12px;color:var(--muted);font-family:'DM Mono',monospace">8j</td><td><span class="badge badge-yellow">Peu de vues</span></td><td style="display:flex;gap:6px;padding-top:13px"><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">✏️</button><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">↻</button></td></tr>
            <tr><td><input type="checkbox" style="accent-color:var(--teal)"></td><td><span class="item-thumb">👜</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Tote bag cuir cognac</div><div class="item-meta">Sacs · Accessoires</div></div></td><td style="font-family:'DM Mono',monospace">63€</td><td>412</td><td>31</td><td style="font-size:12px;color:var(--muted);font-family:'DM Mono',monospace">1j</td><td><span class="badge badge-teal">⚡ Promu</span></td><td style="display:flex;gap:6px;padding-top:13px"><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">✏️</button><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">↻</button></td></tr>
            <tr><td><input type="checkbox" style="accent-color:var(--teal)"></td><td><span class="item-thumb">💍</span><div style="display:inline-block;vertical-align:middle"><div class="item-name">Boucles d'oreilles dorées</div><div class="item-meta">Bijoux · Fantaisie</div></div></td><td style="font-family:'DM Mono',monospace">8€</td><td>22</td><td>1</td><td style="font-size:12px;color:var(--muted);font-family:'DM Mono',monospace">21j</td><td><span class="badge badge-red">Inactif</span></td><td style="display:flex;gap:6px;padding-top:13px"><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">✏️</button><button class="btn btn-ghost" style="padding:5px 10px;font-size:11px">↻</button></td></tr>
          </tbody>
        </table>
      </div>
    </div>

    <!-- PANEL: STATS -->
    <div class="panel" id="panel-stats">
      <div class="header">
        <div class="header-left">
          <h1>Statistiques & Revenus</h1>
          <p>Analyse complète de vos performances</p>
        </div>
        <div class="header-right">
          <button class="btn btn-ghost" onclick="setRange(this,'7j')">7j</button>
          <button class="btn btn-ghost" onclick="setRange(this,'30j')">30j</button>
          <button class="btn btn-ghost" onclick="setRange(this,'90j')">90j</button>
          <button class="btn btn-primary" onclick="setRange(this,'12m')">12 mois</button>
        </div>
      </div>

      <div class="stats-grid">
        <div class="stat-card">
          <div class="stat-icon">💶</div>
          <div class="stat-label">Total revenus</div>
          <div class="stat-value" style="color:var(--teal)">9 284€</div>
          <div class="stat-change up">↑ YTD 2026</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">🛒</div>
          <div class="stat-label">Ventes totales</div>
          <div class="stat-value">248</div>
          <div class="stat-change up">↑ +32% vs 2025</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">📊</div>
          <div class="stat-label">Panier moyen</div>
          <div class="stat-value">37€</div>
          <div class="stat-change up">↑ +5€ vs 2025</div>
        </div>
        <div class="stat-card">
          <div class="stat-icon">⏱</div>
          <div class="stat-label">Délai moy. vente</div>
          <div class="stat-value">8j</div>
          <div class="stat-change down">↓ -2j vs mois dernier</div>
        </div>
      </div>

      <div class="two-col">
        <!-- Revenus mensuels -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Revenus mensuels 2026</span>
          </div>
          <div class="revenue-bars" id="monthlyChart" style="height:140px"></div>
          <div class="chart-labels" id="monthlyLabels"></div>
        </div>

        <!-- Ventes par jour de semaine -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Ventes par jour de la semaine</span>
          </div>
          <div class="mini-chart" id="weekChart" style="height:100px;margin-bottom:8px"></div>
          <div class="chart-labels" id="weekLabels"></div>
          <p style="font-size:12px;color:var(--muted);margin-top:12px">💡 <strong style="color:var(--text)">Dimanche</strong> est votre meilleur jour — publiez vos nouvelles annonces en fin de semaine.</p>
        </div>
      </div>

      <div class="two-col">
        <!-- Meilleurs articles -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Top 5 articles les plus rentables</span>
          </div>
          <table class="table">
            <thead><tr><th>#</th><th>Article</th><th>Vendu</th><th>Total</th></tr></thead>
            <tbody>
              <tr><td style="font-family:'DM Mono',monospace;color:var(--gold)">01</td><td>👜 Sacs & Accessoires</td><td style="font-family:'DM Mono',monospace">42 ventes</td><td style="font-family:'DM Mono',monospace;color:var(--teal)">1 247€</td></tr>
              <tr><td style="font-family:'DM Mono',monospace;color:var(--muted)">02</td><td>👗 Robes & Jupes</td><td style="font-family:'DM Mono',monospace">67 ventes</td><td style="font-family:'DM Mono',monospace;color:var(--teal)">987€</td></tr>
              <tr><td style="font-family:'DM Mono',monospace;color:var(--muted)">03</td><td>👟 Chaussures</td><td style="font-family:'DM Mono',monospace">38 ventes</td><td style="font-family:'DM Mono',monospace;color:var(--teal)">876€</td></tr>
              <tr><td style="font-family:'DM Mono',monospace;color:var(--muted)">04</td><td>🧥 Manteaux</td><td style="font-family:'DM Mono',monospace">21 ventes</td><td style="font-family:'DM Mono',monospace;color:var(--teal)">654€</td></tr>
              <tr><td style="font-family:'DM Mono',monospace;color:var(--muted)">05</td><td>💍 Bijoux</td><td style="font-family:'DM Mono',monospace">80 ventes</td><td style="font-family:'DM Mono',monospace;color:var(--teal)">312€</td></tr>
            </tbody>
          </table>
        </div>

        <!-- Objectifs -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Objectifs du mois</span>
            <span class="card-action">Modifier</span>
          </div>
          <div style="display:flex;flex-direction:column;gap:20px">
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:6px">
                <span style="font-size:13px">Revenus</span>
                <span style="font-family:'DM Mono',monospace;font-size:13px">1 847€ <span style="color:var(--muted)">/ 2 400€</span></span>
              </div>
              <div class="progress-bar" style="height:10px"><div class="progress-fill" style="width:77%"></div></div>
              <div style="font-size:11px;color:var(--muted);margin-top:4px;font-family:'DM Mono',monospace">553€ restants · 4 jours</div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:6px">
                <span style="font-size:13px">Nb de ventes</span>
                <span style="font-family:'DM Mono',monospace;font-size:13px">47 <span style="color:var(--muted)">/ 60</span></span>
              </div>
              <div class="progress-bar" style="height:10px"><div class="progress-fill" style="width:78%;background:linear-gradient(90deg,var(--gold),#e5a800)"></div></div>
              <div style="font-size:11px;color:var(--muted);margin-top:4px;font-family:'DM Mono',monospace">13 ventes restantes · 4 jours</div>
            </div>
            <div>
              <div style="display:flex;justify-content:space-between;margin-bottom:6px">
                <span style="font-size:13px">Nouvelles annonces</span>
                <span style="font-family:'DM Mono',monospace;font-size:13px">24 <span style="color:var(--muted)">/ 30</span></span>
              </div>
              <div class="progress-bar" style="height:10px"><div class="progress-fill" style="width:80%;background:linear-gradient(90deg,var(--success),#059669)"></div></div>
              <div style="font-size:11px;color:var(--muted);margin-top:4px;font-family:'DM Mono',monospace">6 annonces restantes · 4 jours</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- PANEL: MESSAGES -->
    <div class="panel" id="panel-messages">
      <div class="header">
        <div class="header-left">
          <h1>Messages & Automatisation</h1>
          <p>7 messages non lus · Réponse automatique active</p>
        </div>
        <div class="header-right">
          <button class="btn btn-primary">+ Nouvelle réponse auto</button>
        </div>
      </div>

      <div class="two-col">
        <!-- Messages -->
        <div class="card">
          <div class="card-header">
            <span class="card-title">Boîte de réception</span>
            <div style="display:flex;gap:6px">
              <span class="badge badge-teal">7 non lus</span>
              <span class="card-action">Tout marquer lu</span>
            </div>
          </div>
          <div class="msg-list">
            <div class="msg-item unread">
              <div class="msg-avatar" style="background:linear-gradient(135deg,#667eea,#764ba2)">C</div>
              <div class="msg-body">
                <div class="msg-top"><span class="msg-name">@camille_m</span><span class="msg-time">Il y a 12 min</span></div>
                <div class="msg-preview">Bonjour ! Est-ce que la robe est encore disponible ?</div>
                <div class="msg-product">📦 Robe Zara fleurie S — 24€</div>
              </div>
              <div class="unread-dot"></div>
            </div>
            <div class="msg-item unread">
              <div class="msg-avatar" style="background:linear-gradient(135deg,#f6d365,#fda085)">J</div>
              <div class="msg-body">
                <div class="msg-top"><span class="msg-name">@julie.w</span><span class="msg-time">Il y a 34 min</span></div>
                <div class="msg-preview">Vous faites des lots ? J'en veux 3 !</div>
                <div class="msg-product">📦 Collier doré vintage — 12€</div>
              </div>
              <div class="unread-dot"></div>
            </div>
            <div class="msg-item unread">
              <div class="msg-avatar" style="background:linear-gradient(135deg,#a8edea,#20b2aa)">S</div>
              <div class="msg-body">
                <div class="msg-top"><span class="msg-name">@sarah_b</span><span class="msg-time">Il y a 1h</span></div>
                <div class="msg-preview">Livraison possible en point relais ?</div>
                <div class="msg-product">📦 Sac cuir Mango beige — 38€</div>
              </div>
              <div class="unread-dot"></div>
            </div>
            <div class="msg-item">
              <div class="msg-avatar" style="background:linear-gradient(135deg,#84fab0,#0fa35b)">L</div>
              <div class="msg-body">
                <div class="msg-top"><span class="msg-name">@lea_paris</span><span class="msg-time">Hier</span></div>
                <div class="msg-preview">Merci pour l'envoi rapide, parfait ! ⭐⭐⭐⭐⭐</div>
                <div class="msg-product">📦 Manteau laine H&M M — 45€</div>
              </div>
            </div>
            <div class="msg-item">
              <div class="msg-avatar" style="background:linear-gradient(135deg,#e0c3fc,#8ec5fc)">A</div>
              <div class="msg-body">
                <div class="msg-top"><span class="msg-name">@anna_k</span><span class="msg-time">Il y a 2j</span></div>
                <div class="msg-preview">Possible d'avoir des photos supplémentaires ?</div>
                <div class="msg-product">📦 Nike Air Max 90 T38 — 67€</div>
              </div>
            </div>
          </div>
          <button class="btn btn-ghost" style="width:100%;margin-top:16px">Charger plus de messages</button>
        </div>

        <!-- Automatisation -->
        <div>
          <div class="card" style="margin-bottom:16px">
            <div class="card-header">
              <span class="card-title">⚡ Réponses automatiques</span>
              <span class="card-action">+ Ajouter</span>
            </div>
            <p style="font-size:12px;color:var(--muted);margin-bottom:16px">Répondez instantanément aux questions fréquentes.</p>

            <div class="auto-card">
              <div class="auto-info">
                <div class="auto-title">Disponibilité de l'article</div>
                <div class="auto-trigger">Déclenché par : "disponible", "encore dispo", "toujours là"</div>
              </div>
              <div class="toggle" onclick="this.classList.toggle('off')"></div>
            </div>
            <div class="auto-card">
              <div class="auto-info">
                <div class="auto-title">Délai de livraison</div>
                <div class="auto-trigger">Déclenché par : "livraison", "envoi", "délai", "combien de temps"</div>
              </div>
              <div class="toggle" onclick="this.classList.toggle('off')"></div>
            </div>
            <div class="auto-card">
              <div class="auto-info">
                <div class="auto-title">Réduction sur les lots</div>
                <div class="auto-trigger">Déclenché par : "lot", "bundle", "plusieurs", "remise"</div>
              </div>
              <div class="toggle off" onclick="this.classList.toggle('off')"></div>
            </div>
            <div class="auto-card">
              <div class="auto-info">
                <div class="auto-title">Message de remerciement</div>
                <div class="auto-trigger">Après chaque achat confirmé</div>
              </div>
              <div class="toggle" onclick="this.classList.toggle('off')"></div>
            </div>
          </div>

          <!-- Modèle de message -->
          <div class="card">
            <div class="card-header">
              <span class="card-title">Modèles de messages</span>
              <span class="card-action">+ Nouveau</span>
            </div>
            <div style="display:flex;flex-direction:column;gap:8px">
              <div class="auto-card" style="flex-direction:column;align-items:flex-start;gap:8px">
                <div style="display:flex;justify-content:space-between;width:100%;align-items:center">
                  <span style="font-size:13px;font-weight:500">🤝 Négociation refusée</span>
                  <button class="btn btn-ghost" style="padding:4px 10px;font-size:11px">Copier</button>
                </div>
                <p style="font-size:12px;color:var(--muted);line-height:1.5">Merci pour votre intérêt ! Le prix est ferme car l'article est en excellent état. N'hésitez pas si vous changez d'avis 😊</p>
              </div>
              <div class="auto-card" style="flex-direction:column;align-items:flex-start;gap:8px">
                <div style="display:flex;justify-content:space-between;width:100%;align-items:center">
                  <span style="font-size:13px;font-weight:500">📦 Envoi confirmé</span>
                  <button class="btn btn-ghost" style="padding:4px 10px;font-size:11px">Copier</button>
                </div>
                <p style="font-size:12px;color:var(--muted);line-height:1.5">Votre colis a été expédié aujourd'hui ! Vous recevrez un numéro de suivi très bientôt. Bonne réception 🎉</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

  </main>
</div>

<script>
// Panel switching
function switchPanel(name, el) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
  document.getElementById('panel-' + name).classList.add('active');
  el.classList.add('active');
}

// Tab switching
function switchTab(el) {
  el.closest('.tabs').querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  el.classList.add('active');
}

// Range buttons
function setRange(el, range) {
  el.closest('.header-right').querySelectorAll('.btn').forEach(b => {
    b.className = 'btn btn-ghost';
  });
  el.className = 'btn btn-primary';
  buildMonthlyChart();
}

// Revenue chart (overview)
function buildRevChart() {
  const data = [320,410,280,510,390,620,480,590];
  const labels = ['Mar','Mar','Avr','Avr','Avr','Avr','Avr','Avr'];
  const max = Math.max(...data);
  const container = document.getElementById('revChart');
  const labelContainer = document.getElementById('revLabels');
  if (!container) return;
  container.innerHTML = '';
  labelContainer.innerHTML = '';
  data.forEach((v, i) => {
    const bar = document.createElement('div');
    bar.className = 'rev-bar' + (i === data.length-1 ? '' : ' secondary');
    bar.style.height = (v/max*100) + '%';
    bar.title = v + '€';
    container.appendChild(bar);
    const lbl = document.createElement('div');
    lbl.className = 'chart-label';
    lbl.textContent = labels[i];
    labelContainer.appendChild(lbl);
  });
}

// Monthly revenue chart (stats)
function buildMonthlyChart() {
  const data = [680,920,1100,820,1450,1320,980,1670,1230,1580,1847,0];
  const labels = ['Jan','Fév','Mar','Avr','Mai','Jun','Jul','Aoû','Sep','Oct','Nov','Déc'];
  const max = Math.max(...data.filter(v=>v>0));
  const container = document.getElementById('monthlyChart');
  const labelContainer = document.getElementById('monthlyLabels');
  if (!container) return;
  container.innerHTML = '';
  labelContainer.innerHTML = '';
  data.forEach((v, i) => {
    const wrap = document.createElement('div');
    wrap.className = 'rev-bar-wrap';
    const bar = document.createElement('div');
    bar.className = 'rev-bar';
    if (v === 0) { bar.className += ' secondary'; bar.style.height = '4px'; }
    else { bar.style.height = (v/max*100) + '%'; }
    bar.title = v > 0 ? v + '€' : 'À venir';
    if (i === 10) { bar.style.boxShadow = '0 0 16px rgba(0,180,166,0.5)'; }
    wrap.appendChild(bar);
    container.appendChild(wrap);
    const lbl = document.createElement('div');
    lbl.className = 'chart-label';
    lbl.textContent = labels[i];
    labelContainer.appendChild(lbl);
  });
}

// Week chart
function buildWeekChart() {
  const data = [8,12,9,11,14,18,22];
  const labels = ['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'];
  const max = Math.max(...data);
  const container = document.getElementById('weekChart');
  const labelContainer = document.getElementById('weekLabels');
  if (!container) return;
  container.innerHTML = '';
  labelContainer.innerHTML = '';
  data.forEach((v, i) => {
    const bar = document.createElement('div');
    bar.className = 'mini-bar' + (i === 6 ? ' active' : '');
    bar.style.height = (v/max*100) + '%';
    bar.title = v + ' ventes';
    container.appendChild(bar);
    const lbl = document.createElement('div');
    lbl.className = 'chart-label';
    lbl.textContent = labels[i];
    labelContainer.appendChild(lbl);
  });
}

// Init
buildRevChart();
buildMonthlyChart();
buildWeekChart();
</script>
</body>
</html>
