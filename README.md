# ValentimKopp2.github.io

<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#101a2b">
  <title>NÚCLEO — Gestão Empresarial</title>
  <style>
    :root {
      --bg: #f3f5f8;
      --surface: #ffffff;
      --surface-2: #f7f9fb;
      --ink: #172235;
      --muted: #6e7b8e;
      --line: #e4e9f0;
      --nav: #101a2b;
      --nav-2: #19263b;
      --green: #16845d;
      --green-2: #e8f5ef;
      --blue: #3569a8;
      --amber: #a96d17;
      --red: #b94b4b;
      --shadow: 0 8px 24px rgba(22, 34, 53, .06);
      --radius: 14px;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: var(--bg);
      color: var(--ink);
      font: 14px/1.5 Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", sans-serif;
    }
    button, input, select, textarea { font: inherit; }
    button { cursor: pointer; }

    /* Layout Principal */
    .app { display: flex; min-height: 100vh; }
    .sidebar {
      width: 264px;
      background: var(--nav);
      color: #e9eef6;
      padding: 20px 14px;
      display: flex;
      flex-direction: column;
      position: fixed;
      inset: 0 auto 0 0;
      z-index: 10;
      overflow-y: auto;
    }
    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      padding: 3px 10px 18px;
      border-bottom: 1px solid rgba(255, 255, 255, .1);
    }
    .brand-mark {
      width: 36px;
      height: 36px;
      border-radius: 10px;
      background: var(--green);
      display: grid;
      place-items: center;
      color: #fff;
      font-weight: 800;
      font-size: 16px;
      flex-shrink: 0;
    }
    .brand strong { display: block; font-size: 15px; letter-spacing: .12em; }
    .brand small { color: #91a0b5; font-size: 10px; letter-spacing: .12em; }

    /* Cartão de Conta na Aba Esquerda */
    .account-box {
      margin: 14px 4px 4px;
      padding: 12px;
      border-radius: 12px;
      background: rgba(255, 255, 255, .06);
      border: 1px solid rgba(255, 255, 255, .09);
    }
    .account-row {
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .account-avatar {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background: #1e3a39;
      color: #8ee0bf;
      border: 1px solid rgba(142, 224, 191, .35);
      display: grid;
      place-items: center;
      font-weight: 700;
      font-size: 12px;
      flex-shrink: 0;
    }
    .account-info { min-width: 0; flex: 1; }
    .account-name {
      font-size: 12px;
      font-weight: 650;
      color: #fff;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .account-email {
      font-size: 10px;
      color: #91a0b5;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
    .account-actions {
      display: flex;
      gap: 6px;
      margin-top: 10px;
    }
    .account-btn {
      flex: 1;
      padding: 6px 8px;
      font-size: 11px;
      font-weight: 650;
      border-radius: 8px;
      border: 1px solid rgba(255, 255, 255, .14);
      background: rgba(255, 255, 255, .05);
      color: #e9eef6;
    }
    .account-btn:hover { background: rgba(255, 255, 255, .12); }
    .account-btn.primary {
      background: var(--green);
      border-color: var(--green);
      color: #fff;
    }
    .account-btn.primary:hover { background: #116d4c; }

    /* Navegação Lateral */
    .nav-label {
      font-size: 10px;
      color: #8190a6;
      text-transform: uppercase;
      letter-spacing: .14em;
      padding: 18px 11px 6px;
    }
    .nav-btn {
      display: flex;
      align-items: center;
      gap: 11px;
      width: 100%;
      padding: 9px 12px;
      border: 0;
      border-radius: 9px;
      background: transparent;
      color: #b9c4d3;
      text-align: left;
      margin: 2px 0;
      font-size: 13px;
    }
    .nav-btn:hover { background: var(--nav-2); color: #fff; }
    .nav-btn.active { background: #1e3a39; color: #fff; font-weight: 650; }
    .nav-icon { width: 18px; text-align: center; font-size: 14px; opacity: .9; }
    .nav-badge {
      margin-left: auto;
      background: rgba(22, 132, 93, .35);
      color: #a9ecd0;
      font-size: 10px;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 99px;
    }
    .sidebar-foot {
      margin-top: auto;
      padding: 15px 10px 2px;
      color: #8290a4;
      font-size: 11px;
      border-top: 1px solid rgba(255, 255, 255, .1);
    }

    /* Área Principal */
    .main { margin-left: 264px; width: calc(100% - 264px); min-width: 0; }
    .topbar {
      height: 68px;
      background: rgba(255, 255, 255, .92);
      border-bottom: 1px solid var(--line);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 30px;
      position: sticky;
      top: 0;
      z-index: 4;
      backdrop-filter: blur(12px);
    }
    .crumb { color: var(--muted); font-size: 12px; }
    .top-actions { display: flex; align-items: center; gap: 10px; }
    .workspace { max-width: 1500px; margin: auto; padding: 30px; }
    .page-head {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 18px;
      margin-bottom: 24px;
    }
    .eyebrow {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: .15em;
      color: var(--green);
      font-weight: 750;
      margin-bottom: 7px;
    }
    h1 { font-size: 26px; letter-spacing: -.035em; margin: 0 0 6px; font-weight: 750; }
    h2 { font-size: 16px; margin: 0; font-weight: 700; }
    h3 { font-size: 13px; margin: 0 0 12px; }
    .sub { color: var(--muted); margin: 0; font-size: 13px; }

    /* Botões */
    .btn {
      border: 1px solid var(--line);
      background: #fff;
      color: var(--ink);
      border-radius: 9px;
      padding: 9px 13px;
      font-weight: 650;
      font-size: 12px;
    }
    .btn:hover { border-color: #b9c6d6; background: #fbfcfd; }
    .btn.primary { background: var(--green); border-color: var(--green); color: #fff; }
    .btn.primary:hover { background: #116d4c; }
    .btn.danger { color: var(--red); }
    .btn.danger:hover { background: #fdf2f2; border-color: #e8c3c3; }
    .btn.small { padding: 6px 9px; font-size: 11px; }

    /* Grid e Cards */
    .grid { display: grid; gap: 16px; }
    .grid.kpis { grid-template-columns: repeat(4, minmax(0, 1fr)); margin-bottom: 18px; }
    .grid.two { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .grid.three { grid-template-columns: repeat(3, minmax(0, 1fr)); }
    .card {
      background: var(--surface);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 18px;
      box-shadow: var(--shadow);
      min-width: 0;
    }
    .card-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      margin-bottom: 15px;
      flex-wrap: wrap;
    }
    .metric-label { font-size: 11px; color: var(--muted); font-weight: 600; }
    .metric { font-size: 25px; letter-spacing: -.04em; font-weight: 750; margin: 6px 0 3px; }
    .metric-note { font-size: 11px; color: var(--muted); }
    .metric-icon {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: var(--green-2);
      color: var(--green);
      display: grid;
      place-items: center;
      font-size: 16px;
    }

    /* Pills e Badges */
    .pill {
      display: inline-flex;
      align-items: center;
      border-radius: 99px;
      padding: 4px 8px;
      font-size: 10px;
      font-weight: 700;
      background: #edf1f5;
      color: #5c6878;
    }
    .pill.green { background: #e8f5ef; color: #13734f; }
    .pill.amber { background: #fff4df; color: #956018; }
    .pill.red { background: #fcecec; color: #a83d3d; }
    .pill.blue { background: #e8f0fb; color: #2b5a96; }

    /* Tabelas */
    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; font-size: 12px; }
    th {
      text-align: left;
      color: var(--muted);
      font-weight: 650;
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: .07em;
      background: #fafbfd;
    }
    th, td { padding: 11px 10px; border-bottom: 1px solid var(--line); white-space: nowrap; }
    td.wrap { white-space: normal; min-width: 180px; }
    tr:last-child td { border-bottom: 0; }
    .empty { padding: 28px 12px; text-align: center; color: var(--muted); font-size: 12px; }

    /* Formulários */
    .form-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
    .field { display: flex; flex-direction: column; gap: 5px; }
    .field.full { grid-column: 1 / -1; }
    .field label { font-size: 11px; color: var(--muted); font-weight: 650; }
    .field input, .field select, .field textarea {
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 9px 10px;
      background: #fff;
      color: var(--ink);
      outline: none;
      width: 100%;
    }
    .field input:focus, .field select:focus, .field textarea:focus {
      border-color: #6cae93;
      box-shadow: 0 0 0 3px rgba(22, 132, 93, .1);
    }
    .field textarea { min-height: 78px; resize: vertical; }
    .actions { display: flex; gap: 7px; align-items: center; flex-wrap: wrap; }

    /* Seções e Avisos */
    .section { display: none; }
    .section.active { display: block; }
    .notice {
      border: 1px solid #dcebe4;
      background: #f1f8f4;
      padding: 13px 15px;
      border-radius: 10px;
      color: #365d4c;
      font-size: 12px;
      margin-bottom: 16px;
    }
    .notice.neutral { border-color: var(--line); background: #fafbfd; color: var(--muted); }
    .progress { height: 7px; border-radius: 99px; background: #edf0f4; overflow: hidden; }
    .progress span { display: block; height: 100%; background: var(--green); border-radius: 99px; }
    .bar-row {
      display: grid;
      grid-template-columns: 110px 1fr 90px;
      align-items: center;
      gap: 10px;
      margin: 12px 0;
      font-size: 11px;
    }
    .bar { height: 9px; background: #edf1f4; border-radius: 99px; overflow: hidden; }
    .bar span { display: block; height: 100%; background: var(--green); border-radius: 99px; }

    /* Árvore */
    .tree { display: grid; gap: 10px; }
    .tree-node { border: 1px solid var(--line); border-radius: 11px; padding: 14px; background: #fff; }
    .tree-node strong { display: block; font-size: 13px; margin-bottom: 4px; }
    .tree-node p { margin: 0; color: var(--muted); font-size: 11px; }
    .tree-node.root { border-left: 4px solid #98744a; }
    .tree-node.trunk { border-left: 4px solid #477b62; }
    .tree-node.branch { border-left: 4px solid #4b789d; }
    .tree-node.leaf { border-left: 4px solid #8a9b54; }
    .tree-node.fruit { border-left: 4px solid #bd8a3e; }

    /* Registro de Auditoria */
    .diff-box {
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 11px;
      min-width: 220px;
    }
    .diff-item {
      padding: 4px 7px;
      border-radius: 6px;
      background: #f7f9fb;
      border: 1px solid var(--line);
    }
    .diff-old { color: var(--red); text-decoration: line-through; margin-right: 4px; }
    .diff-new { color: var(--green); font-weight: 650; }
    .search-input {
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 8px 11px;
      font-size: 12px;
      min-width: 220px;
      outline: none;
    }
    .search-input:focus { border-color: #6cae93; }

    /* Modais e Toast */
    .modal-back {
      position: fixed;
      inset: 0;
      background: rgba(10, 20, 35, .48);
      z-index: 25;
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
    }
    .modal-back.open { display: flex; }
    .modal {
      background: #fff;
      border-radius: 16px;
      width: min(620px, 100%);
      max-height: 90vh;
      overflow: auto;
      padding: 22px;
      box-shadow: 0 24px 70px rgba(0, 0, 0, .2);
    }
    .modal.sm { width: min(420px, 100%); }
    .modal-head {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
    }
    .modal-head h2 { font-size: 17px; }
    .auth-tabs {
      display: flex;
      background: #f1f5f9;
      padding: 4px;
      border-radius: 10px;
      margin-bottom: 14px;
    }
    .auth-tab {
      flex: 1;
      border: 0;
      background: transparent;
      padding: 8px;
      border-radius: 7px;
      font-size: 12px;
      font-weight: 650;
      color: var(--muted);
    }
    .auth-tab.active {
      background: #fff;
      color: var(--ink);
      box-shadow: 0 2px 6px rgba(0, 0, 0, .06);
    }
    .toast {
      position: fixed;
      right: 22px;
      bottom: 22px;
      background: #142238;
      color: #fff;
      padding: 11px 15px;
      border-radius: 9px;
      font-size: 12px;
      box-shadow: var(--shadow);
      z-index: 40;
      display: none;
    }
    .mobile-menu { display: none; }

    @media (max-width: 1050px) { .grid.kpis { grid-template-columns: repeat(2, 1fr); } }
    @media (max-width: 760px) {
      .sidebar { transform: translateX(-100%); transition: .2s; }
      .sidebar.open { transform: translateX(0); }
      .main { margin-left: 0; width: 100%; }
      .mobile-menu { display: inline-flex; }
      .topbar { padding: 0 16px; }
      .workspace { padding: 20px 15px; }
      .page-head { flex-direction: column; }
      .grid.two, .grid.three { grid-template-columns: 1fr; }
      .grid.kpis { gap: 10px; }
      .card { padding: 15px; }
      .metric { font-size: 21px; }
    }
    @media (max-width: 420px) {
      .grid.kpis { grid-template-columns: 1fr 1fr; }
      .form-grid { grid-template-columns: 1fr; }
      .field.full { grid-column: auto; }
    }
  </style>
</head>
<body>
<div class="app">
  <!-- ABA LATERAL ESQUERDA -->
  <aside class="sidebar" id="sidebar">
    <div class="brand">
      <div class="brand-mark">N</div>
      <div>
        <strong>NÚCLEO</strong>
        <small>GESTÃO EMPRESARIAL</small>
      </div>
    </div>

    <!-- MECANISMO DE CONTA NA ABA ESQUERDA -->
    <div class="account-box" id="accountBox">
      <div class="account-row">
        <div class="account-avatar" id="accountAvatar">?</div>
        <div class="account-info">
          <div class="account-name" id="accountName">Visitante</div>
          <div class="account-email" id="accountEmail">Não conectado</div>
        </div>
      </div>
      <div class="account-actions" id="accountActionsGuest">
        <button class="account-btn primary" type="button" onclick="openAuthModal('login')">Entrar</button>
        <button class="account-btn" type="button" onclick="openAuthModal('register')">Criar conta</button>
      </div>
      <div class="account-actions" id="accountActionsUser" style="display:none">
        <button class="account-btn" type="button" onclick="go('audit')">Ver registros</button>
        <button class="account-btn" type="button" onclick="logout()">Sair</button>
      </div>
    </div>

    <div class="nav-label">Visão geral</div>
    <button class="nav-btn active" data-page="dashboard"><span class="nav-icon">▦</span>Painel geral</button>

    <div class="nav-label">Construção do negócio</div>
    <button class="nav-btn" data-page="strategy"><span class="nav-icon">⌘</span>Estratégia e essência</button>
    <button class="nav-btn" data-page="services"><span class="nav-icon">◇</span>Serviços e portfólio</button>
    <button class="nav-btn" data-page="clients"><span class="nav-icon">◎</span>Clientes e comercial</button>
    <button class="nav-btn" data-page="projects"><span class="nav-icon">▤</span>Projetos e entregas</button>
    <button class="nav-btn" data-page="team"><span class="nav-icon">♧</span>Equipe e responsabilidades</button>

    <div class="nav-label">Gestão</div>
    <button class="nav-btn" data-page="finance"><span class="nav-icon">＄</span>Financeiro</button>
    <button class="nav-btn" data-page="indicators"><span class="nav-icon">▥</span>Indicadores e metas</button>
    <button class="nav-btn" data-page="actions"><span class="nav-icon">☷</span>Plano de ação</button>
    <button class="nav-btn" data-page="growth"><span class="nav-icon">↗</span>Expansão e oportunidades</button>
    <button class="nav-btn" data-page="cases"><span class="nav-icon">▣</span>Estudos de empresas</button>

    <div class="nav-label">Sistema e Auditoria</div>
    <button class="nav-btn" data-page="audit">
      <span class="nav-icon">≡</span>
      <span>Registro de alterações</span>
      <span class="nav-badge" id="auditCountBadge">0</span>
    </button>
    <button class="nav-btn" data-page="settings"><span class="nav-icon">⚙</span>Configurações e dados</button>

    <div class="sidebar-foot">Projeto em estruturação<br>Versão local • Contas e auditoria ativos</div>
  </aside>

  <!-- CONTEÚDO PRINCIPAL -->
  <main class="main">
    <header class="topbar">
      <div class="actions">
        <button class="btn mobile-menu" id="menuBtn" type="button">☰</button>
        <span class="crumb">NÚCLEO / <b id="crumb">Painel geral</b></span>
      </div>
      <div class="top-actions">
        <span class="pill green" id="statusPill">Projeto em estruturação</span>
        <button class="btn small" id="quickAdd" type="button">＋ Novo registro</button>
      </div>
    </header>

    <div class="workspace">
      <!-- PAINEL GERAL -->
      <section class="section active" id="page-dashboard">
        <div class="page-head">
          <div>
            <div class="eyebrow">Visão executiva</div>
            <h1>Painel geral</h1>
            <p class="sub">Resumo da operação, prioridades e situação financeira do projeto.</p>
          </div>
          <div class="actions">
            <button class="btn" type="button" onclick="exportData()">Exportar dados</button>
            <button class="btn primary" type="button" onclick="openModal('action')">＋ Nova tarefa</button>
          </div>
        </div>
        <div class="notice"><b>Estado atual:</b> proposta em desenvolvimento. Nenhuma sociedade, participação, função definitiva ou compromisso financeiro foi definido.</div>
        <div class="grid kpis">
          <div class="card"><div class="card-head"><span class="metric-label">Receita registrada</span><span class="metric-icon">↗</span></div><div class="metric" id="dashRevenue">R$ 0,00</div><div class="metric-note">Entradas cadastradas no financeiro</div></div>
          <div class="card"><div class="card-head"><span class="metric-label">Despesas registradas</span><span class="metric-icon">↘</span></div><div class="metric" id="dashExpenses">R$ 0,00</div><div class="metric-note">Custos e despesas cadastrados</div></div>
          <div class="card"><div class="card-head"><span class="metric-label">Resultado registrado</span><span class="metric-icon">＝</span></div><div class="metric" id="dashResult">R$ 0,00</div><div class="metric-note">Receitas menos saídas cadastradas</div></div>
          <div class="card"><div class="card-head"><span class="metric-label">Tarefas em aberto</span><span class="metric-icon">☷</span></div><div class="metric" id="dashTasks">0</div><div class="metric-note">Itens não concluídos no plano de ação</div></div>
        </div>
        <div class="grid two">
          <div class="card"><div class="card-head"><h2>Movimentação financeira</h2><span class="pill">Registros atuais</span></div><div id="financeBars"><div class="empty">Cadastre receitas e despesas para visualizar a movimentação.</div></div></div>
          <div class="card"><div class="card-head"><h2>Prioridades em andamento</h2><button class="btn small" type="button" onclick="go('actions')">Ver plano</button></div><div id="dashPriorities"><div class="empty">Nenhuma tarefa cadastrada.</div></div></div>
        </div>
        <div class="grid two" style="margin-top:16px">
          <div class="card"><div class="card-head"><h2>Estrutura empresarial</h2><button class="btn small" type="button" onclick="go('strategy')">Abrir estratégia</button></div><div class="tree">
            <div class="tree-node root"><strong>01 · Raízes — Essência</strong><p>Propósito, missão, visão e valores.</p></div>
            <div class="tree-node trunk"><strong>02 · Tronco — Identidade</strong><p>Marca, público, posicionamento e proposta de valor.</p></div>
            <div class="tree-node branch"><strong>03 · Galhos — Modelo de negócio</strong><p>Serviços, clientes, receitas e processos comerciais.</p></div>
            <div class="tree-node leaf"><strong>04 · Folhas — Gestão</strong><p>Equipe, planejamento, metas e indicadores.</p></div>
            <div class="tree-node fruit"><strong>05 · Frutos — Crescimento</strong><p>Resultados, reinvestimento e expansão.</p></div>
          </div></div>
          <div class="card"><div class="card-head"><h2>Próximos registros</h2><span class="pill">Atividade recente</span></div><div id="recentList" class="empty">Ainda não há registros no sistema.</div></div>
        </div>
      </section>

      <!-- ESTRATÉGIA -->
      <section class="section" id="page-strategy">
        <div class="page-head"><div><div class="eyebrow">Fundação do negócio</div><h1>Estratégia e essência</h1><p class="sub">Organize as decisões que definem o que o negócio é, para quem existe e como pretende competir.</p></div><button class="btn primary" type="button" onclick="openModal('strategy')">＋ Adicionar bloco</button></div>
        <div class="notice neutral">A árvore é um mapa de construção. Os campos podem ser preenchidos, alterados e revisados pelo grupo. O conteúdo inicial é apenas referência.</div>
        <div class="grid two">
          <div class="card"><div class="card-head"><h2>Árvore empresarial</h2><span class="pill">Estrutura de referência</span></div><div class="tree">
            <div class="tree-node root"><strong>Raízes · Essência</strong><p>Core / Gist: núcleo e ideia central. Purpose: propósito. Mission: missão. Vision: visão. Values: valores. Culture: cultura. Top of Mind: primeira marca lembrada na categoria.</p></div>
            <div class="tree-node trunk"><strong>Tronco · Identidade e posicionamento</strong><p>Branding: gestão da marca. Naming: nome. Visual Identity: identidade visual. Positioning: posicionamento. Target Audience: público-alvo. Persona: cliente ideal. Value Proposition: proposta de valor. USP: diferencial de venda.</p></div>
            <div class="tree-node branch"><strong>Galhos principais · Modelo de negócio</strong><p>Business Model: modelo de negócio. Core Business: atividade principal. Portfolio: portfólio. Revenue Streams: fontes de receita. B2B/B2C: mercados empresariais e consumidores. Sales Funnel: funil de vendas. Scalability: escalabilidade.</p></div>
            <div class="tree-node leaf"><strong>Galhos secundários e folhas · Organização e desempenho</strong><p>Management: gestão. Leadership: liderança. Workflow: fluxo de trabalho. Delegation: delegação. OKR: objetivos e resultados-chave. KPI: indicador de desempenho. Roadmap: roteiro. Dashboard: painel.</p></div>
            <div class="tree-node fruit"><strong>Frutos · Crescimento e expansão</strong><p>Revenue: receita. Profit: lucro. Cash Flow: fluxo de caixa. ROI: retorno sobre investimento. Reinvestment: reinvestimento. Diversification: diversificação. Expansion: expansão. MVP: versão mínima viável.</p></div>
          </div></div>
          <div class="card"><div class="card-head"><h2>Blocos estratégicos editáveis</h2><span class="pill" id="strategyCount">0 blocos</span></div><div id="strategyList" class="empty">Adicione o primeiro bloco para registrar uma decisão estratégica.</div></div>
        </div>
      </section>

      <!-- SERVIÇOS -->
      <section class="section" id="page-services">
        <div class="page-head"><div><div class="eyebrow">Oferta comercial</div><h1>Serviços e portfólio</h1><p class="sub">Cadastre serviços, descrição, preço de referência e situação de desenvolvimento.</p></div><button class="btn primary" type="button" onclick="openModal('service')">＋ Novo serviço</button></div>
        <div class="notice neutral">Possíveis frentes iniciais: design, programação e marketing. Só ofereça serviços que a equipe consiga executar com qualidade e responsabilidade.</div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Serviço</th><th>Categoria</th><th>Preço de referência</th><th>Status</th><th>Ações</th></tr></thead><tbody id="serviceTable"></tbody></table></div></div>
      </section>

      <!-- CLIENTES -->
      <section class="section" id="page-clients">
        <div class="page-head"><div><div class="eyebrow">Relacionamento comercial</div><h1>Clientes e comercial</h1><p class="sub">Organize contatos, oportunidades e o andamento das negociações.</p></div><button class="btn primary" type="button" onclick="openModal('client')">＋ Novo contato</button></div>
        <div class="grid kpis">
          <div class="card"><div class="metric-label">Contatos cadastrados</div><div class="metric" id="clientCount">0</div></div>
          <div class="card"><div class="metric-label">Oportunidades abertas</div><div class="metric" id="leadCount">0</div></div>
          <div class="card"><div class="metric-label">Em negociação</div><div class="metric" id="negotiationCount">0</div></div>
          <div class="card"><div class="metric-label">Convertidos</div><div class="metric" id="convertedCount">0</div></div>
        </div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Contato / empresa</th><th>Necessidade</th><th>Origem</th><th>Etapa</th><th>Próximo contato</th><th>Ações</th></tr></thead><tbody id="clientTable"></tbody></table></div></div>
      </section>

      <!-- PROJETOS -->
      <section class="section" id="page-projects">
        <div class="page-head"><div><div class="eyebrow">Produção e entrega</div><h1>Projetos e entregas</h1><p class="sub">Acompanhe escopo, responsável, prazo e etapa de cada trabalho.</p></div><button class="btn primary" type="button" onclick="openModal('project')">＋ Novo projeto</button></div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Projeto</th><th>Cliente</th><th>Responsável</th><th>Prazo</th><th>Status</th><th>Ações</th></tr></thead><tbody id="projectTable"></tbody></table></div></div>
      </section>

      <!-- EQUIPE -->
      <section class="section" id="page-team">
        <div class="page-head"><div><div class="eyebrow">Pessoas e colaboração</div><h1>Equipe e responsabilidades</h1><p class="sub">Registre interesses, habilidades e responsabilidades em discussão, sem presumir cargos ou sociedade.</p></div><button class="btn primary" type="button" onclick="openModal('member')">＋ Adicionar pessoa</button></div>
        <div class="notice">A participação, as funções e as responsabilidades ainda precisam ser discutidas. Os registros desta área não representam vínculo societário ou compromisso formal.</div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Pessoa</th><th>Área de interesse</th><th>Habilidades</th><th>Aprendizado desejado</th><th>Responsabilidade em discussão</th><th>Ações</th></tr></thead><tbody id="teamTable"></tbody></table></div></div>
      </section>

      <!-- FINANCEIRO -->
      <section class="section" id="page-finance">
        <div class="page-head"><div><div class="eyebrow">Controle financeiro</div><h1>Financeiro</h1><p class="sub">Registre movimentações e acompanhe o resultado. O sistema não movimenta dinheiro nem administra recursos de terceiros.</p></div><button class="btn primary" type="button" onclick="openModal('transaction')">＋ Lançamento</button></div>
        <div class="grid kpis">
          <div class="card"><div class="metric-label">Receitas</div><div class="metric" id="finRevenue">R$ 0,00</div></div>
          <div class="card"><div class="metric-label">Custos e despesas</div><div class="metric" id="finExpenses">R$ 0,00</div></div>
          <div class="card"><div class="metric-label">Resultado registrado</div><div class="metric" id="finBalance">R$ 0,00</div></div>
          <div class="card"><div class="metric-label">Investimentos / reservas registrados</div><div class="metric" id="finReserve">R$ 0,00</div></div>
        </div>
        <div class="grid two">
          <div class="card"><div class="card-head"><h2>Receitas x saídas</h2></div><div id="financeBreakdown"></div></div>
          <div class="card"><div class="card-head"><h2>Princípios de gestão financeira</h2></div>
            <div class="tree">
              <div class="tree-node"><strong>Separação</strong><p>Não misturar recursos pessoais com os do negócio.</p></div>
              <div class="tree-node"><strong>Registro</strong><p>Registrar toda entrada e saída com data, categoria e descrição.</p></div>
              <div class="tree-node"><strong>Previsão</strong><p>Planejar compromissos e necessidades de caixa.</p></div>
              <div class="tree-node"><strong>Reserva</strong><p>Definir uma política de reserva adequada à realidade do negócio.</p></div>
              <div class="tree-node"><strong>Reinvestimento</strong><p>Avaliar investimentos na operação antes de assumir novos custos.</p></div>
            </div>
          </div>
        </div>
        <div class="card" style="margin-top:16px"><div class="card-head"><h2>Livro-caixa</h2><span class="pill">Todos os lançamentos</span></div><div class="table-wrap"><table><thead><tr><th>Data</th><th>Descrição</th><th>Categoria</th><th>Tipo</th><th>Valor</th><th>Ações</th></tr></thead><tbody id="transactionTable"></tbody></table></div></div>
      </section>

      <!-- INDICADORES -->
      <section class="section" id="page-indicators">
        <div class="page-head"><div><div class="eyebrow">Acompanhamento</div><h1>Indicadores e metas</h1><p class="sub">Defina objetivos mensuráveis e acompanhe a evolução com indicadores simples.</p></div><button class="btn primary" type="button" onclick="openModal('indicator')">＋ Novo indicador</button></div>
        <div class="notice neutral"><b>Conceitos:</b> KPI mede desempenho; OKR conecta um objetivo a resultados-chave; meta define o resultado esperado; métrica é a medida acompanhada.</div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Indicador / objetivo</th><th>Tipo</th><th>Atual</th><th>Meta</th><th>Progresso</th><th>Ações</th></tr></thead><tbody id="indicatorTable"></tbody></table></div></div>
      </section>

      <!-- PLANO DE AÇÃO -->
      <section class="section" id="page-actions">
        <div class="page-head"><div><div class="eyebrow">Execução</div><h1>Plano de ação</h1><p class="sub">Transforme decisões em tarefas, responsáveis e prazos.</p></div><button class="btn primary" type="button" onclick="openModal('action')">＋ Nova tarefa</button></div>
        <div class="grid kpis">
          <div class="card"><div class="metric-label">Total de tarefas</div><div class="metric" id="taskTotal">0</div></div>
          <div class="card"><div class="metric-label">Concluídas</div><div class="metric" id="taskDone">0</div></div>
          <div class="card"><div class="metric-label">Em andamento</div><div class="metric" id="taskDoing">0</div></div>
          <div class="card"><div class="metric-label">A iniciar</div><div class="metric" id="taskTodo">0</div></div>
        </div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Tarefa</th><th>Área</th><th>Responsável</th><th>Prazo</th><th>Status</th><th>Ações</th></tr></thead><tbody id="actionTable"></tbody></table></div></div>
      </section>

      <!-- EXPANSÃO -->
      <section class="section" id="page-growth">
        <div class="page-head"><div><div class="eyebrow">Desenvolvimento futuro</div><h1>Expansão e oportunidades</h1><p class="sub">Avalie novas frentes sem perder o foco e a capacidade de execução.</p></div><button class="btn primary" type="button" onclick="openModal('opportunity')">＋ Nova oportunidade</button></div>
        <div class="notice neutral">A expansão deve ser consequência de demanda validada, capacidade operacional, controle financeiro e planejamento. Não é necessário iniciar várias frentes ao mesmo tempo.</div>
        <div class="card"><div class="table-wrap"><table><thead><tr><th>Oportunidade</th><th>Área</th><th>Potencial / hipótese</th><th>Investimento estimado</th><th>Etapa</th><th>Ações</th></tr></thead><tbody id="growthTable"></tbody></table></div></div>
      </section>

      <!-- ESTUDOS DE EMPRESAS -->
      <section class="section" id="page-cases">
        <div class="page-head"><div><div class="eyebrow">Referências de mercado</div><h1>Estudos de empresas</h1><p class="sub">Analise modelos de negócio, fontes de receita, indicadores e decisões de expansão.</p></div><button class="btn primary" type="button" onclick="openModal('case')">＋ Novo estudo</button></div>
        <div class="grid two">
          <div class="card"><div class="card-head"><h2>BlackRock</h2><span class="pill">Gestão de ativos</span></div><p class="sub">Estudo de uma empresa que desenvolveu serviços de gestão de investimentos, tecnologia de risco e soluções para instituições e investidores.</p><div class="tree-node" style="margin-top:12px"><strong>Ponto de análise</strong><p>Modelo de receita por serviços de gestão e tecnologia. Os ativos sob gestão pertencem aos clientes, não são receita nem caixa da gestora.</p></div><p class="sub" style="margin-top:12px">Perguntas: Qual problema resolveu? Como gera receita? Que capacidades sustentaram a expansão? Como diferencia ativos administrados de receita?</p><a href="https://www.blackrock.com/corporate" target="_blank" rel="noopener">Site institucional ↗</a></div>
          <div class="card"><div class="card-head"><h2>Espaço para novas referências</h2><span class="pill">Pesquisa</span></div><p class="sub">Adicione empresas de serviços, tecnologia, gestão financeira ou negócios que começaram com uma operação enxuta.</p><button class="btn" type="button" style="margin-top:14px" onclick="openModal('case')">Registrar estudo</button></div>
        </div>
        <div class="card" style="margin-top:16px"><div class="card-head"><h2>Biblioteca de estudos</h2></div><div class="table-wrap"><table><thead><tr><th>Empresa</th><th>Setor</th><th>Modelo de receita</th><th>Aprendizado</th><th>Ações</th></tr></thead><tbody id="caseTable"></tbody></table></div></div>
      </section>

      <!-- REGISTRO DE ALTERAÇÕES (AUDITORIA) -->
      <section class="section" id="page-audit">
        <div class="page-head">
          <div>
            <div class="eyebrow">Rastreabilidade e controle</div>
            <h1>Registro de alterações</h1>
            <p class="sub">Histórico automático de quem fez cada alteração, o que foi modificado, e em qual dia e horário.</p>
          </div>
          <div class="actions">
            <input class="search-input" id="auditSearch" type="search" placeholder="Buscar por usuário, área ou campo..." oninput="renderAudit()">
          </div>
        </div>
        <div class="card">
          <div class="card-head">
            <h2>Eventos registrados</h2>
            <span class="pill blue" id="auditTotalPill">0 eventos</span>
          </div>
          <div class="table-wrap">
            <table>
              <thead>
                <tr>
                  <th>Data e hora</th>
                  <th>Usuário</th>
                  <th>Ação</th>
                  <th>Módulo / Item</th>
                  <th>Detalhes da alteração</th>
                </tr>
              </thead>
              <tbody id="auditTable"></tbody>
            </table>
          </div>
        </div>
      </section>

      <!-- CONFIGURAÇÕES -->
      <section class="section" id="page-settings">
        <div class="page-head"><div><div class="eyebrow">Administração do sistema</div><h1>Configurações e dados</h1><p class="sub">Personalize a identificação do projeto e faça cópias de segurança dos registros.</p></div></div>
        <div class="grid two">
          <div class="card"><h2 style="margin-bottom:14px">Identificação do projeto</h2><div class="form-grid">
            <div class="field full"><label>Nome do projeto / negócio</label><input id="companyName" placeholder="Ex.: Nome em definição"></div>
            <div class="field"><label>Situação atual</label><select id="companyStage"><option>Projeto em estruturação</option><option>Validação da ideia</option><option>Operação inicial</option><option>Em desenvolvimento</option></select></div>
            <div class="field"><label>Área principal</label><select id="companyArea"><option>Serviços digitais</option><option>Design</option><option>Programação</option><option>Marketing</option><option>Outra / em definição</option></select></div>
            <div class="field full"><label>Descrição</label><textarea id="companyDescription" placeholder="Descreva brevemente a proposta..."></textarea></div>
          </div><button class="btn primary" type="button" style="margin-top:14px" onclick="saveSettings()">Salvar identificação</button></div>
          <div class="card"><h2 style="margin-bottom:8px">Backup e privacidade</h2><p class="sub" style="margin-bottom:14px">Os dados (incluindo contas e registro de alterações) ficam salvos localmente neste navegador.</p><div class="actions"><button class="btn primary" type="button" onclick="exportData()">Exportar backup (.json)</button><label class="btn" for="importFile">Importar backup</label><input id="importFile" type="file" accept=".json,application/json" hidden></div><div class="notice neutral" style="margin-top:14px">Para trabalhar em conjunto em vários dispositivos, será necessário conectar a um banco de dados em nuvem.</div><button class="btn danger" type="button" onclick="confirmResetData()">Apagar todos os dados locais</button></div>
        </div>
        <div class="card" style="margin-top:16px"><h2 style="margin-bottom:10px">Limites e uso responsável</h2><ul style="color:var(--muted);font-size:12px;line-height:1.9;padding-left:18px"><li>O sistema é uma ferramenta de organização, não um sistema contábil ou bancário.</li><li>Não executa pagamentos, investimentos ou movimentações financeiras.</li><li>Não deve ser usado para custodiar ou administrar dinheiro de terceiros.</li><li>Formalização, contratos e operações comerciais devem ser tratados com os responsáveis legais e profissionais habilitados.</li></ul></div>
      </section>
    </div>
  </main>
</div>

<!-- MODAL DE CADASTRO / EDIÇÃO DE REGISTROS -->
<div class="modal-back" id="modalBack">
  <div class="modal">
    <div class="modal-head">
      <h2 id="modalTitle">Novo registro</h2>
      <button class="btn small" type="button" onclick="closeModal()">✕</button>
    </div>
    <form id="modalForm">
      <div id="modalFields" class="form-grid"></div>
      <div class="actions" style="justify-content:flex-end;margin-top:18px">
        <button type="button" class="btn" onclick="closeModal()">Cancelar</button>
        <button class="btn primary" type="submit">Salvar registro</button>
      </div>
    </form>
  </div>
</div>

<!-- MODAL DE CONTA (LOGIN / CRIAR CONTA) -->
<div class="modal-back" id="authModalBack">
  <div class="modal sm">
    <div class="modal-head">
      <h2 id="authModalTitle">Entrar na conta</h2>
      <button class="btn small" type="button" onclick="closeAuthModal()">✕</button>
    </div>
    <div class="auth-tabs">
      <button type="button" class="auth-tab active" id="authTabLogin" onclick="setAuthMode('login')">Entrar</button>
      <button type="button" class="auth-tab" id="authTabRegister" onclick="setAuthMode('register')">Criar conta</button>
    </div>
    <form id="authForm">
      <div class="form-grid" style="grid-template-columns:1fr">
        <div class="field" id="authNameWrap" style="display:none">
          <label>Nome completo</label>
          <input id="authNameInput" type="text" placeholder="Ex.: Maria Silva">
        </div>
        <div class="field">
          <label>E-mail</label>
          <input id="authEmailInput" type="email" required placeholder="voce@email.com">
        </div>
        <div class="field">
          <label>Senha</label>
          <input id="authPasswordInput" type="password" required minlength="4" placeholder="Mínimo 4 caracteres">
        </div>
      </div>
      <div id="authErrorMsg" style="display:none;margin-top:10px;padding:9px 11px;border-radius:8px;background:#fcecec;color:#a83d3d;font-size:12px;"></div>
      <div class="actions" style="justify-content:flex-end;margin-top:16px">
        <button type="button" class="btn" onclick="closeAuthModal()">Cancelar</button>
        <button type="submit" class="btn primary" id="authSubmitBtn">Entrar</button>
      </div>
    </form>
  </div>
</div>

<!-- MODAL DE CONFIRMAÇÃO (SUBSTITUI confirm()) -->
<div class="modal-back" id="confirmModalBack">
  <div class="modal sm">
    <div class="modal-head">
      <h2 id="confirmTitle">Confirmar ação</h2>
      <button class="btn small" type="button" onclick="closeConfirmModal()">✕</button>
    </div>
    <p class="sub" id="confirmText" style="margin-bottom:18px"></p>
    <div class="actions" style="justify-content:flex-end">
      <button type="button" class="btn" onclick="closeConfirmModal()">Cancelar</button>
      <button type="button" class="btn danger" id="confirmActionBtn">Confirmar</button>
    </div>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
  const KEY = 'nucleo_business_system_v2';
  const ACCOUNTS_KEY = 'nucleo_accounts_v1';
  const SESSION_KEY = 'nucleo_current_user_v1';

  const emptyData = {
    settings: { name: '', stage: 'Projeto em estruturação', area: 'Serviços digitais', description: '' },
    strategy: [],
    services: [],
    clients: [],
    projects: [],
    team: [],
    transactions: [],
    indicators: [],
    actions: [],
    opportunities: [],
    cases: [],
    auditLogs: []
  };

  const MODULE_LABELS = {
    settings: 'Configurações',
    strategy: 'Estratégia',
    services: 'Serviços',
    clients: 'Clientes',
    projects: 'Projetos',
    team: 'Equipe',
    transactions: 'Financeiro',
    indicators: 'Indicadores',
    actions: 'Plano de ação',
    opportunities: 'Expansão',
    cases: 'Estudos'
  };

  let db = loadData();
  let currentUser = loadSession();
  let authMode = 'login';
  let currentType = null;
  let currentEdit = null;
  let confirmCallback = null;

  function loadData() {
    try {
      const parsed = JSON.parse(localStorage.getItem(KEY) || '{}');
      return { ...structuredClone(emptyData), ...parsed };
    } catch (e) {
      return structuredClone(emptyData);
    }
  }

  function saveData() {
    localStorage.setItem(KEY, JSON.stringify(db));
    renderAll();
  }

  function loadAccounts() {
    try {
      return JSON.parse(localStorage.getItem(ACCOUNTS_KEY) || '[]');
    } catch (e) {
      return [];
    }
  }

  function saveAccounts(list) {
    localStorage.setItem(ACCOUNTS_KEY, JSON.stringify(list));
  }

  function loadSession() {
    try {
      return JSON.parse(localStorage.getItem(SESSION_KEY) || 'null');
    } catch (e) {
      return null;
    }
  }

  /* Registro automático de auditoria */
  function logEvent(action, moduleKey, itemLabel, changes = []) {
    if (!Array.isArray(db.auditLogs)) db.auditLogs = [];
    const actor = currentUser
      ? { name: currentUser.name, email: currentUser.email }
      : { name: 'Visitante', email: 'não autenticado' };

    db.auditLogs.unshift({
      id: id(),
      timestamp: new Date().toISOString(),
      userName: actor.name,
      userEmail: actor.email,
      action,
      module: MODULE_LABELS[moduleKey] || moduleKey,
      item: itemLabel || '—',
      changes
    });
  }

  /* Sistema de Contas */
  function updateAccountUI() {
    const avatar = document.getElementById('accountAvatar');
    const nameEl = document.getElementById('accountName');
    const emailEl = document.getElementById('accountEmail');
    const guestActions = document.getElementById('accountActionsGuest');
    const userActions = document.getElementById('accountActionsUser');

    if (currentUser) {
      avatar.textContent = (currentUser.name || 'U').charAt(0).toUpperCase();
      nameEl.textContent = currentUser.name;
      emailEl.textContent = currentUser.email;
      guestActions.style.display = 'none';
      userActions.style.display = 'flex';
    } else {
      avatar.textContent = '?';
      nameEl.textContent = 'Visitante';
      emailEl.textContent = 'Entre para assinar edições';
      guestActions.style.display = 'flex';
      userActions.style.display = 'none';
    }
  }

  function openAuthModal(mode = 'login') {
    setAuthMode(mode);
    document.getElementById('authErrorMsg').style.display = 'none';
    document.getElementById('authForm').reset();
    document.getElementById('authModalBack').classList.add('open');
  }

  function closeAuthModal() {
    document.getElementById('authModalBack').classList.remove('open');
  }

  function setAuthMode(mode) {
    authMode = mode;
    const isReg = mode === 'register';
    document.getElementById('authModalTitle').textContent = isReg ? 'Criar nova conta' : 'Entrar na conta';
    document.getElementById('authTabLogin').classList.toggle('active', !isReg);
    document.getElementById('authTabRegister').classList.toggle('active', isReg);
    document.getElementById('authNameWrap').style.display = isReg ? 'flex' : 'none';
    document.getElementById('authNameInput').required = isReg;
    document.getElementById('authSubmitBtn').textContent = isReg ? 'Criar conta' : 'Entrar';
    document.getElementById('authErrorMsg').style.display = 'none';
  }

  document.getElementById('authForm').addEventListener('submit', e => {
    e.preventDefault();
    const name = document.getElementById('authNameInput').value.trim();
    const email = document.getElementById('authEmailInput').value.trim().toLowerCase();
    const password = document.getElementById('authPasswordInput').value;
    const errBox = document.getElementById('authErrorMsg');
    errBox.style.display = 'none';

    const accounts = loadAccounts();

    if (authMode === 'register') {
      if (accounts.some(a => a.email === email)) {
        errBox.textContent = 'Este e-mail já está cadastrado. Tente entrar.';
        errBox.style.display = 'block';
        return;
      }
      const user = { id: id(), name: name || email.split('@')[0], email, password };
      accounts.push(user);
      saveAccounts(accounts);
      currentUser = { id: user.id, name: user.name, email: user.email };
      localStorage.setItem(SESSION_KEY, JSON.stringify(currentUser));
      updateAccountUI();
      closeAuthModal();
      logEvent('Conta criada', 'settings', user.name, [{ field: 'Usuário', from: '', to: user.email }]);
      saveData();
      toast('Conta criada e conectada!');
    } else {
      const found = accounts.find(a => a.email === email && a.password === password);
      if (!found) {
        errBox.textContent = 'E-mail ou senha incorretos.';
        errBox.style.display = 'block';
        return;
      }
      currentUser = { id: found.id, name: found.name, email: found.email };
      localStorage.setItem(SESSION_KEY, JSON.stringify(currentUser));
      updateAccountUI();
      closeAuthModal();
      toast(`Bem-vindo, ${currentUser.name}!`);
    }
  });

  function logout() {
    currentUser = null;
    localStorage.removeItem(SESSION_KEY);
    updateAccountUI();
    toast('Você saiu da sua conta.');
  }

  /* Utilitários */
  function money(n) { return Number(n || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' }); }
  function esc(s) {
    return String(s ?? '').replace(/[&<>"']/g, c => ({
      '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
    }[c]));
  }
  function id() { return Date.now().toString(36) + Math.random().toString(36).slice(2, 7); }
  function formatDateTime(iso) {
    if (!iso) return '—';
    return new Date(iso).toLocaleString('pt-BR', {
      day: '2-digit', month: '2-digit', year: 'numeric',
      hour: '2-digit', minute: '2-digit', second: '2-digit'
    });
  }
  function toast(t) {
    const e = document.getElementById('toast');
    e.textContent = t;
    e.style.display = 'block';
    clearTimeout(e._timer);
    e._timer = setTimeout(() => { e.style.display = 'none'; }, 2500);
  }

  /* Confirmação customizada */
  function openConfirmModal(title, text, onConfirm) {
    document.getElementById('confirmTitle').textContent = title;
    document.getElementById('confirmText').textContent = text;
    confirmCallback = onConfirm;
    document.getElementById('confirmModalBack').classList.add('open');
  }
  function closeConfirmModal() {
    confirmCallback = null;
    document.getElementById('confirmModalBack').classList.remove('open');
  }
  document.getElementById('confirmActionBtn').addEventListener('click', () => {
    if (typeof confirmCallback === 'function') confirmCallback();
    closeConfirmModal();
  });

  /* Navegação */
  function go(page) {
    document.querySelectorAll('.section').forEach(x => x.classList.remove('active'));
    document.getElementById('page-' + page).classList.add('active');
    document.querySelectorAll('.nav-btn').forEach(x => x.classList.toggle('active', x.dataset.page === page));
    const activeBtn = document.querySelector(`[data-page="${page}"]`);
    document.getElementById('crumb').textContent = activeBtn ? activeBtn.textContent.replace(/\d+$/, '').trim() : page;
    document.getElementById('sidebar').classList.remove('open');
    window.scrollTo(0, 0);
  }
  document.querySelectorAll('.nav-btn').forEach(b => b.addEventListener('click', () => go(b.dataset.page)));
  document.getElementById('menuBtn').onclick = () => document.getElementById('sidebar').classList.toggle('open');
  document.getElementById('quickAdd').onclick = () => openModal('transaction');

  /* Definição dos campos dos modais */
  const fields = {
    strategy: { title: 'Bloco estratégico', arr: [['title', 'Título', 'text'], ['stage', 'Parte da árvore', 'select', 'Essência|Identidade e posicionamento|Modelo de negócio|Equipe e organização|Planejamento e desempenho|Crescimento e expansão'], ['description', 'Descrição / decisão em discussão', 'textarea'], ['status', 'Situação', 'select', 'Em discussão|Aprovado pelo grupo|Em revisão|Arquivado']] },
    service: { title: 'Serviço', arr: [['name', 'Nome do serviço', 'text'], ['category', 'Categoria', 'select', 'Design|Programação|Marketing|Impressão 3D|Produto digital|Outro'], ['price', 'Preço de referência (R$)', 'number'], ['status', 'Situação', 'select', 'Ideia|Em desenvolvimento|Pronto para oferecer|Pausado'], ['description', 'Descrição e escopo', 'textarea']] },
    client: { title: 'Contato comercial', arr: [['name', 'Nome / empresa', 'text'], ['need', 'Necessidade identificada', 'text'], ['source', 'Origem do contato', 'text'], ['stage', 'Etapa comercial', 'select', 'Novo contato|Qualificação|Proposta enviada|Em negociação|Convertido|Sem continuidade'], ['next', 'Próximo contato', 'date'], ['notes', 'Observações', 'textarea']] },
    project: { title: 'Projeto', arr: [['name', 'Nome do projeto', 'text'], ['client', 'Cliente', 'text'], ['owner', 'Responsável', 'text'], ['deadline', 'Prazo', 'date'], ['status', 'Status', 'select', 'A iniciar|Em andamento|Em revisão|Concluído|Pausado'], ['description', 'Escopo / entrega', 'textarea']] },
    member: { title: 'Pessoa / colaborador', arr: [['name', 'Nome', 'text'], ['interest', 'Área de interesse', 'text'], ['skills', 'Habilidades atuais', 'textarea'], ['learning', 'O que deseja aprender', 'textarea'], ['responsibility', 'Responsabilidade em discussão', 'text']] },
    transaction: { title: 'Lançamento financeiro', arr: [['date', 'Data', 'date'], ['description', 'Descrição', 'text'], ['category', 'Categoria', 'select', 'Receita de serviço|Custo direto|Despesa operacional|Reserva|Reinvestimento|Outro'], ['type', 'Tipo', 'select', 'Receita|Saída|Reserva / alocação'], ['amount', 'Valor (R$)', 'number'], ['notes', 'Observações', 'textarea']] },
    indicator: { title: 'Indicador / meta', arr: [['name', 'Indicador ou objetivo', 'text'], ['type', 'Tipo', 'select', 'KPI|OKR|Meta operacional|Financeiro|Comercial'], ['current', 'Valor atual', 'number'], ['target', 'Meta', 'number'], ['unit', 'Unidade (%, R$, unidades...)', 'text'], ['owner', 'Responsável pelo acompanhamento', 'text']] },
    action: { title: 'Tarefa do plano de ação', arr: [['name', 'Tarefa', 'text'], ['area', 'Área', 'select', 'Estratégia|Comercial|Produção|Financeiro|Equipe|Aprendizado|Expansão'], ['owner', 'Responsável', 'text'], ['deadline', 'Prazo', 'date'], ['status', 'Status', 'select', 'A iniciar|Em andamento|Concluída|Pausada'], ['notes', 'Observações', 'textarea']] },
    opportunity: { title: 'Oportunidade de expansão', arr: [['name', 'Oportunidade', 'text'], ['area', 'Área', 'text'], ['potential', 'Hipótese / potencial', 'textarea'], ['investment', 'Investimento estimado (R$)', 'number'], ['stage', 'Etapa', 'select', 'Ideia estacionada|Em avaliação|A validar|Aprovada para teste|Descartada']] },
    case: { title: 'Estudo de empresa', arr: [['name', 'Empresa', 'text'], ['sector', 'Setor', 'text'], ['model', 'Modelo de receita', 'textarea'], ['learning', 'Aprendizados para o projeto', 'textarea']] }
  };

  const TYPE_TO_KEY = {
    action: 'actions', transaction: 'transactions', strategy: 'strategy',
    service: 'services', client: 'clients', project: 'projects',
    member: 'team', indicator: 'indicators', opportunity: 'opportunities', case: 'cases'
  };

  function openModal(type, editId = null) {
    currentType = type;
    currentEdit = editId;
    const def = fields[type];
    const key = TYPE_TO_KEY[type];
    document.getElementById('modalTitle').textContent = (editId ? 'Editar ' : 'Novo ') + def.title.toLowerCase();
    const item = editId ? db[key].find(x => x.id === editId) : {};
    let html = '';

    def.arr.forEach(([k, label, kind, opts]) => {
      const full = kind === 'textarea' ? ' full' : '';
      const val = item?.[k] ?? '';
      let inputHtml = '';
      if (kind === 'textarea') {
        inputHtml = `<textarea name="${k}">${esc(val)}</textarea>`;
      } else if (kind === 'select') {
        inputHtml = `<select name="${k}">${opts.split('|').map(o => `<option ${val === o ? 'selected' : ''}>${o}</option>`).join('')}</select>`;
      } else {
        const numAttrs = kind === 'number' ? 'min="0" step="0.01"' : '';
        const reqAttr = (k === 'name' || k === 'title' || k === 'description') && type !== 'strategy' ? 'required' : (k === 'name' || k === 'title' ? 'required' : '');
        inputHtml = `<input name="${k}" type="${kind}" ${numAttrs} value="${esc(val)}" ${reqAttr}>`;
      }
      html += `<div class="field${full}"><label>${label}</label>${inputHtml}</div>`;
    });

    document.getElementById('modalFields').innerHTML = html;
    document.getElementById('modalBack').classList.add('open');
  }

  function closeModal() {
    document.getElementById('modalBack').classList.remove('open');
  }

  document.getElementById('modalForm').addEventListener('submit', e => {
    e.preventDefault();
    const form = new FormData(e.target);
    const obj = {};
    for (const [k, v] of form.entries()) obj[k] = v;
    for (const k of ['price', 'amount', 'current', 'target', 'investment']) {
      if (k in obj) obj[k] = Number(obj[k] || 0);
    }

    const key = TYPE_TO_KEY[currentType];
    const def = fields[currentType];
    const labelMap = Object.fromEntries(def.arr.map(([k, l]) => [k, l]));
    const itemName = obj.name || obj.title || obj.description || def.title;

    if (currentEdit) {
      const ix = db[key].findIndex(x => x.id === currentEdit);
      if (ix >= 0) {
        const prev = db[key][ix];
        const diffs = [];
        Object.keys(obj).forEach(k => {
          if (String(prev[k] ?? '') !== String(obj[k] ?? '')) {
            diffs.push({ field: labelMap[k] || k, from: String(prev[k] ?? ''), to: String(obj[k] ?? '') });
          }
        });
        db[key][ix] = { ...prev, ...obj, updatedAt: new Date().toISOString() };
        if (diffs.length) logEvent('Editado', key, itemName, diffs);
      }
    } else {
      db[key].push({ id: id(), created: new Date().toISOString(), ...obj });
      const summary = Object.keys(obj)
        .filter(k => obj[k] !== '' && obj[k] !== 0)
        .slice(0, 3)
        .map(k => ({ field: labelMap[k] || k, from: '', to: String(obj[k]) }));
      logEvent('Criado', key, itemName, summary);
    }

    closeModal();
    saveData();
    toast('Registro salvo e registrado no histórico');
  });

  function editItem(type, i) { openModal(type, i); }

  function delItem(key, i) {
    const found = db[key].find(x => x.id === i);
    const label = found ? (found.name || found.title || found.description || 'registro') : 'registro';
    openConfirmModal(
      'Excluir registro',
      `Deseja realmente excluir "${label}"? Esta ação ficará registrada no histórico.`,
      () => {
        db[key] = db[key].filter(x => x.id !== i);
        logEvent('Excluído', key, label, [{ field: 'Item', from: label, to: '(removido)' }]);
        saveData();
        toast('Registro excluído');
      }
    );
  }

  function statusPill(s) {
    const c = ['Concluída', 'Convertido', 'Pronto para oferecer', 'Aprovado pelo grupo'].includes(s) ? 'green'
      : ['Em andamento', 'Em negociação', 'Proposta enviada', 'Em avaliação', 'A validar'].includes(s) ? 'amber'
      : ['Pausada', 'Sem continuidade', 'Descartada'].includes(s) ? 'red' : '';
    return `<span class="pill ${c}">${esc(s || '—')}</span>`;
  }

  function rowActions(type, i, key) {
    return `<button class="btn small" type="button" onclick="editItem('${type}','${i}')">Editar</button> <button class="btn small danger" type="button" onclick="delItem('${key}','${i}')">Excluir</button>`;
  }

  function rows(arr, fn, cols) {
    return arr.length ? arr.map(fn).join('') : `<tr><td colspan="${cols}" class="empty">Nenhum registro cadastrado.</td></tr>`;
  }

  /* Renderizações */
  function renderAll() {
    renderDashboard();
    renderStrategy();
    renderServices();
    renderClients();
    renderProjects();
    renderTeam();
    renderFinance();
    renderIndicators();
    renderActions();
    renderGrowth();
    renderCases();
    renderAudit();
    renderSettings();
    updateAccountUI();
  }

  function renderDashboard() {
    const rev = db.transactions.filter(x => x.type === 'Receita').reduce((a, x) => a + x.amount, 0);
    const out = db.transactions.filter(x => x.type === 'Saída').reduce((a, x) => a + x.amount, 0);
    const open = db.actions.filter(x => x.status !== 'Concluída').length;
    document.getElementById('dashRevenue').textContent = money(rev);
    document.getElementById('dashExpenses').textContent = money(out);
    document.getElementById('dashResult').textContent = money(rev - out);
    document.getElementById('dashTasks').textContent = open;

    const max = Math.max(rev, out, 1);
    document.getElementById('financeBars').innerHTML = `
      <div class="bar-row"><span>Receitas</span><div class="bar"><span style="width:${rev / max * 100}%"></span></div><b>${money(rev)}</b></div>
      <div class="bar-row"><span>Saídas</span><div class="bar"><span style="width:${out / max * 100}%;background:#bd8a3e"></span></div><b>${money(out)}</b></div>
    `;

    const tasks = db.actions.filter(x => x.status !== 'Concluída').slice(0, 4);
    document.getElementById('dashPriorities').innerHTML = tasks.length
      ? tasks.map(x => `<div style="padding:9px 0;border-bottom:1px solid var(--line)"><b>${esc(x.name)}</b><div class="actions" style="justify-content:space-between;margin-top:5px"><span class="sub">${esc(x.owner || 'Sem responsável')} · ${esc(x.deadline || 'Sem prazo')}</span>${statusPill(x.status)}</div></div>`).join('')
      : '<div class="empty">Nenhuma prioridade em aberto.</div>';

    const recent = [...db.actions, ...db.transactions, ...db.clients]
      .sort((a, b) => (b.created || '').localeCompare(a.created || '')).slice(0, 5);
    document.getElementById('recentList').innerHTML = recent.length
      ? recent.map(x => `<div style="padding:8px 0;border-bottom:1px solid var(--line)"><b>${esc(x.name || x.description)}</b><div class="sub">${new Date(x.created).toLocaleDateString('pt-BR')}</div></div>`).join('')
      : 'Ainda não há registros no sistema.';

    document.getElementById('statusPill').textContent = db.settings.stage || 'Projeto em estruturação';
  }

  function renderStrategy() {
    document.getElementById('strategyCount').textContent = db.strategy.length + ' blocos';
    document.getElementById('strategyList').innerHTML = db.strategy.length
      ? db.strategy.map(x => `<div style="padding:12px 0;border-bottom:1px solid var(--line)"><div class="actions" style="justify-content:space-between"><b>${esc(x.title)}</b>${statusPill(x.status)}</div><div class="sub" style="margin:4px 0">${esc(x.stage)}</div><p class="sub">${esc(x.description)}</p><div class="actions" style="margin-top:8px">${rowActions('strategy', x.id, 'strategy')}</div></div>`).join('')
      : '<div class="empty">Adicione o primeiro bloco para registrar uma decisão estratégica.</div>';
  }

  function renderServices() {
    document.getElementById('serviceTable').innerHTML = rows(db.services, x => `<tr><td><b>${esc(x.name)}</b><div class="sub">${esc(x.description || '')}</div></td><td>${esc(x.category)}</td><td>${money(x.price)}</td><td>${statusPill(x.status)}</td><td>${rowActions('service', x.id, 'services')}</td></tr>`, 5);
  }

  function renderClients() {
    document.getElementById('clientCount').textContent = db.clients.length;
    document.getElementById('leadCount').textContent = db.clients.filter(x => !['Convertido', 'Sem continuidade'].includes(x.stage)).length;
    document.getElementById('negotiationCount').textContent = db.clients.filter(x => x.stage === 'Em negociação').length;
    document.getElementById('convertedCount').textContent = db.clients.filter(x => x.stage === 'Convertido').length;
    document.getElementById('clientTable').innerHTML = rows(db.clients, x => `<tr><td><b>${esc(x.name)}</b></td><td>${esc(x.need)}</td><td>${esc(x.source)}</td><td>${statusPill(x.stage)}</td><td>${esc(x.next || '—')}</td><td>${rowActions('client', x.id, 'clients')}</td></tr>`, 6);
  }

  function renderProjects() {
    document.getElementById('projectTable').innerHTML = rows(db.projects, x => `<tr><td><b>${esc(x.name)}</b><div class="sub">${esc(x.description || '')}</div></td><td>${esc(x.client)}</td><td>${esc(x.owner)}</td><td>${esc(x.deadline || '—')}</td><td>${statusPill(x.status)}</td><td>${rowActions('project', x.id, 'projects')}</td></tr>`, 6);
  }

  function renderTeam() {
    document.getElementById('teamTable').innerHTML = rows(db.team, x => `<tr><td><b>${esc(x.name)}</b></td><td>${esc(x.interest)}</td><td class="wrap">${esc(x.skills)}</td><td class="wrap">${esc(x.learning)}</td><td>${esc(x.responsibility)}</td><td>${rowActions('member', x.id, 'team')}</td></tr>`, 6);
  }

  function renderFinance() {
    const rev = db.transactions.filter(x => x.type === 'Receita').reduce((a, x) => a + x.amount, 0);
    const out = db.transactions.filter(x => x.type === 'Saída').reduce((a, x) => a + x.amount, 0);
    const res = db.transactions.filter(x => x.type === 'Reserva / alocação').reduce((a, x) => a + x.amount, 0);
    document.getElementById('finRevenue').textContent = money(rev);
    document.getElementById('finExpenses').textContent = money(out);
    document.getElementById('finBalance').textContent = money(rev - out);
    document.getElementById('finReserve').textContent = money(res);

    const max = Math.max(rev, out, res, 1);
    document.getElementById('financeBreakdown').innerHTML = [
      ['Receitas', rev, '#16845d'],
      ['Custos e despesas', out, '#bd8a3e'],
      ['Reservas / alocações', res, '#477b9d']
    ].map(([n, v, c]) => `<div class="bar-row"><span>${n}</span><div class="bar"><span style="width:${v / max * 100}%;background:${c}"></span></div><b>${money(v)}</b></div>`).join('');

    document.getElementById('transactionTable').innerHTML = rows(db.transactions, x => `<tr><td>${esc(x.date || '—')}</td><td><b>${esc(x.description)}</b></td><td>${esc(x.category)}</td><td>${statusPill(x.type)}</td><td>${money(x.amount)}</td><td>${rowActions('transaction', x.id, 'transactions')}</td></tr>`, 6);
  }

  function renderIndicators() {
    document.getElementById('indicatorTable').innerHTML = rows(db.indicators, x => {
      const p = x.target ? Math.max(0, Math.min(100, x.current / x.target * 100)) : 0;
      return `<tr><td><b>${esc(x.name)}</b><div class="sub">${esc(x.owner || '')}</div></td><td>${esc(x.type)}</td><td>${esc(x.current)} ${esc(x.unit)}</td><td>${esc(x.target)} ${esc(x.unit)}</td><td style="min-width:120px"><div class="progress"><span style="width:${p}%"></span></div><small>${p.toFixed(0)}%</small></td><td>${rowActions('indicator', x.id, 'indicators')}</td></tr>`;
    }, 6);
  }

  function renderActions() {
    const a = db.actions;
    document.getElementById('taskTotal').textContent = a.length;
    document.getElementById('taskDone').textContent = a.filter(x => x.status === 'Concluída').length;
    document.getElementById('taskDoing').textContent = a.filter(x => x.status === 'Em andamento').length;
    document.getElementById('taskTodo').textContent = a.filter(x => x.status === 'A iniciar').length;
    document.getElementById('actionTable').innerHTML = rows(a, x => `<tr><td><b>${esc(x.name)}</b><div class="sub">${esc(x.notes || '')}</div></td><td>${esc(x.area)}</td><td>${esc(x.owner)}</td><td>${esc(x.deadline || '—')}</td><td>${statusPill(x.status)}</td><td>${rowActions('action', x.id, 'actions')}</td></tr>`, 6);
  }

  function renderGrowth() {
    document.getElementById('growthTable').innerHTML = rows(db.opportunities, x => `<tr><td><b>${esc(x.name)}</b></td><td>${esc(x.area)}</td><td class="wrap">${esc(x.potential)}</td><td>${money(x.investment)}</td><td>${statusPill(x.stage)}</td><td>${rowActions('opportunity', x.id, 'opportunities')}</td></tr>`, 6);
  }

  function renderCases() {
    document.getElementById('caseTable').innerHTML = rows(db.cases, x => `<tr><td><b>${esc(x.name)}</b></td><td>${esc(x.sector)}</td><td class="wrap">${esc(x.model)}</td><td class="wrap">${esc(x.learning)}</td><td>${rowActions('case', x.id, 'cases')}</td></tr>`, 5);
  }

  function renderAudit() {
    const logs = Array.isArray(db.auditLogs) ? db.auditLogs : [];
    const q = (document.getElementById('auditSearch')?.value || '').trim().toLowerCase();
    const filtered = logs.filter(l => {
      if (!q) return true;
      const hay = `${l.userName} ${l.userEmail} ${l.action} ${l.module} ${l.item} ${JSON.stringify(l.changes || [])}`.toLowerCase();
      return hay.includes(q);
    });

    document.getElementById('auditCountBadge').textContent = logs.length;
    document.getElementById('auditTotalPill').textContent = `${filtered.length} evento(s)`;

    document.getElementById('auditTable').innerHTML = rows(filtered, l => {
      const actionClass = l.action === 'Criado' || l.action === 'Conta criada' ? 'green'
        : l.action === 'Editado' ? 'amber'
        : l.action === 'Excluído' ? 'red' : 'blue';
      const changesHtml = (l.changes && l.changes.length)
        ? `<div class="diff-box">${l.changes.map(c => `<div class="diff-item"><b>${esc(c.field)}:</b> ${c.from ? `<span class="diff-old">${esc(c.from)}</span> → ` : ''}<span class="diff-new">${esc(c.to || '(vazio)')}</span></div>`).join('')}</div>`
        : '<span class="sub">—</span>';
      return `
        <tr>
          <td>${formatDateTime(l.timestamp)}</td>
          <td><b>${esc(l.userName)}</b><div class="sub">${esc(l.userEmail)}</div></td>
          <td><span class="pill ${actionClass}">${esc(l.action)}</span></td>
          <td><b>${esc(l.module)}</b><div class="sub">${esc(l.item)}</div></td>
          <td class="wrap">${changesHtml}</td>
        </tr>
      `;
    }, 5);
  }

  function renderSettings() {
    document.getElementById('companyName').value = db.settings.name || '';
    document.getElementById('companyStage').value = db.settings.stage || 'Projeto em estruturação';
    document.getElementById('companyArea').value = db.settings.area || 'Serviços digitais';
    document.getElementById('companyDescription').value = db.settings.description || '';
  }

  function saveSettings() {
    const prev = { ...db.settings };
    const next = {
      name: document.getElementById('companyName').value.trim(),
      stage: document.getElementById('companyStage').value,
      area: document.getElementById('companyArea').value,
      description: document.getElementById('companyDescription').value.trim()
    };
    const diffs = [];
    const labels = { name: 'Nome do projeto', stage: 'Situação atual', area: 'Área principal', description: 'Descrição' };
    Object.keys(next).forEach(k => {
      if ((prev[k] || '') !== (next[k] || '')) {
        diffs.push({ field: labels[k], from: prev[k] || '(vazio)', to: next[k] || '(vazio)' });
      }
    });
    db.settings = next;
    if (diffs.length) logEvent('Editado', 'settings', 'Identificação do projeto', diffs);
    saveData();
    toast('Identificação atualizada');
  }

  function exportData() {
    const blob = new Blob([JSON.stringify(db, null, 2)], { type: 'application/json' });
    const a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = 'nucleo-backup-' + new Date().toISOString().slice(0, 10) + '.json';
    a.click();
    URL.revokeObjectURL(a.href);
    toast('Backup exportado');
  }

  document.getElementById('importFile').addEventListener('change', e => {
    const f = e.target.files[0];
    if (!f) return;
    const r = new FileReader();
    r.onload = () => {
      try {
        const x = JSON.parse(r.result);
        if (!x || typeof x !== 'object') throw new Error();
        db = { ...structuredClone(emptyData), ...x };
        logEvent('Importado', 'settings', 'Backup JSON', [{ field: 'Arquivo', from: '', to: f.name }]);
        saveData();
        toast('Backup importado');
      } catch (err) {
        toast('Arquivo inválido. Nenhum dado foi alterado.');
      }
    };
    r.readAsText(f);
  });

  function confirmResetData() {
    openConfirmModal(
      'Apagar todos os dados',
      'Isso apagará todos os registros salvos neste navegador. Exporte um backup antes, se necessário. Deseja continuar?',
      () => {
        db = structuredClone(emptyData);
        saveData();
        toast('Dados locais apagados');
      }
    );
  }

  /* Fechar modais ao clicar fora */
  ['modalBack', 'authModalBack', 'confirmModalBack'].forEach(mid => {
    document.getElementById(mid).addEventListener('click', e => {
      if (e.target.id === mid) {
        if (mid === 'modalBack') closeModal();
        if (mid === 'authModalBack') closeAuthModal();
        if (mid === 'confirmModalBack') closeConfirmModal();
      }
    });
  });

  renderAll();
</script>
</body>
</html>
