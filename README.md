<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Benefícios RH · v1.0</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');
    * { font-family: 'Inter', system-ui, sans-serif; }
    body { background: #f8fafc; }
    body.compact .py-3 { padding-top: 0.4rem; padding-bottom: 0.4rem; }
    .nav-btn.active { background: #eff6ff; color: #2563eb; }
    .nav-btn:hover:not(.active) { background: #f1f5f9; color: #334155; }
    .modal-backdrop { background: rgba(15, 23, 42, 0.45); backdrop-filter: blur(3px); }
    .fade-in { animation: fadeIn 0.18s ease-out; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(-8px); } to { opacity: 1; transform: translateY(0); } }
    .status-badge { font-size: 0.68rem; padding: 2px 9px; border-radius: 9999px; font-weight: 600; }
    .table-row:hover { background: #f8fafc; }
    .row-late { background: #fef2f2 !important; }
    .row-late:hover { background: #fee2e2 !important; }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 4px; }
    .card { background: #fff; border: 1px solid #e2e8f0; border-radius: 1rem; box-shadow: 0 1px 2px rgba(0,0,0,.04); }
    .card:hover { box-shadow: 0 4px 12px rgba(0,0,0,.06); }
    #global-search-panel { max-height: 320px; overflow-y: auto; }
    /* Garante que elementos ocultos nao bloqueiem clique (mesmo sem Tailwind) */
    .hidden { display: none !important; }
    .tab-section.hidden { display: none !important; }
    [id$="-modal"].hidden { display: none !important; pointer-events: none !important; }
    button, .nav-btn, a, select, input, label { cursor: pointer; }
    button:disabled { cursor: not-allowed; opacity: 0.6; }
  
    body.role-viewer .write-only { display: none !important; }
    body.role-editor .admin-only { display: none !important; }
    body.role-viewer .admin-only { display: none !important; }
    body.role-viewer input:not([type=checkbox]):not([type=search]):not(#global-search),
    body.role-viewer select:not(#check-company):not(#check-year):not(#check-month):not(#ferias-company):not(#ferias-year):not(#ferias-month):not(#filter-employee-company):not(#filter-employee-status):not(#search-employee):not(#search-company),
    body.role-viewer textarea { pointer-events: none; opacity: 0.85; }
    @media print {
      header, .nav-btn, button, #overdue-banner, #backup-banner, #toast { display: none !important; }
      body { background: white; }
      .card { box-shadow: none; border: 1px solid #ddd; }
    }
  
    #mobile-nav { display: none; }
    #mobile-nav.open { display: block; }
    @media (max-width: 768px) {
      #desktop-nav { display: none !important; }
      #global-search-wrap { display: none !important; }
    }
    .onboard-step { display: none; }
    .onboard-step.active { display: block; }
    .notif-item { border-bottom: 1px solid #f1f5f9; }
    .notif-item:last-child { border-bottom: 0; }
  </style>
</head>
<body class="min-h-screen text-slate-800">

  <!-- LOGIN -->
  <div id="login-screen" class="fixed inset-0 z-[100] bg-slate-100 flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-xl w-full max-w-md border border-slate-200 overflow-hidden">
      <div id="login-brand-bar" class="bg-blue-600 px-6 py-5 text-white">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center"><i id="login-brand-icon" class="fas fa-hand-holding-usd"></i></div>
          <div>
            <h1 id="login-app-name" class="font-bold text-lg leading-tight">Benefícios RH</h1>
            <p id="login-tagline" class="text-blue-100 text-xs">Faça login para continuar</p>
          </div>
        </div>
      </div>
      <form id="login-form" onsubmit="handleLogin(event)" class="p-6 space-y-4">
        <div id="login-error" class="hidden bg-red-50 border border-red-200 text-red-700 text-sm rounded-xl px-3 py-2"></div>
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Usuário ou e-mail</label>
          <input type="text" id="login-user" required autocomplete="username" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" placeholder="admin ou email@empresa.com" />
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Senha</label>
          <input type="password" id="login-pass" required autocomplete="current-password" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
        </div>
        <button type="submit" id="login-submit" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-medium py-2.5 rounded-xl text-sm">Entrar</button>
        <p class="text-[11px] text-slate-400 text-center">Local: usuários em Administração · Online: Supabase Auth</p>
      </form>
    </div>
  </div>


  <!-- TOP BAR -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-40">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <div class="flex items-center gap-3 min-w-0">
        <div id="brand-logo" class="w-10 h-10 bg-blue-600 rounded-xl flex items-center justify-center shadow-sm shrink-0">
          <i id="brand-logo-icon" class="fas fa-hand-holding-usd text-white"></i>
        </div>
        <div class="min-w-0">
          <h1 id="brand-app-name" class="font-bold text-slate-900 leading-tight">Benefícios RH</h1>
          <p id="brand-tagline" class="text-[11px] text-slate-500 truncate">Controle de vales, benefícios e folha</p>
        </div>
      </div>
      <div class="flex items-center gap-2 sm:gap-3 flex-1 justify-end max-w-lg">
        <button type="button" onclick="toggleMobileNav()" class="md:hidden w-9 h-9 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-600" title="Menu">
          <i class="fas fa-bars"></i>
        </button>
        <div id="global-search-wrap" class="relative flex-1 max-w-xs hidden sm:block">
          <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
          <input type="text" id="global-search" oninput="onGlobalSearch()" onfocus="onGlobalSearch()" placeholder="Buscar... (Ctrl+K)" class="w-full pl-9 pr-3 py-2 text-sm border border-slate-200 rounded-xl bg-slate-50 focus:bg-white focus:ring-2 focus:ring-blue-500 focus:border-blue-500" />
          <div id="global-search-panel" class="hidden absolute top-full left-0 right-0 mt-1 bg-white border border-slate-200 rounded-xl shadow-xl z-50 text-sm"></div>
        </div>
        <div class="relative">
          <button type="button" onclick="toggleNotifPanel()" class="relative w-9 h-9 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-600" title="Notificações">
            <i class="fas fa-bell"></i>
            <span id="notif-badge" class="hidden absolute -top-0.5 -right-0.5 min-w-[16px] h-4 px-1 bg-red-500 text-white text-[10px] font-bold rounded-full flex items-center justify-center">0</span>
          </button>
          <div id="notif-panel" class="hidden absolute right-0 mt-1 w-80 max-w-[90vw] bg-white border border-slate-200 rounded-xl shadow-xl z-50 overflow-hidden">
            <div class="px-4 py-3 border-b border-slate-100 flex items-center justify-between">
              <span class="text-sm font-semibold text-slate-800">Notificações</span>
              <button type="button" onclick="toggleNotifPanel()" class="text-slate-400 hover:text-slate-600 text-xs">Fechar</button>
            </div>
            <div id="notif-list" class="max-h-72 overflow-y-auto text-sm"></div>
          </div>
        </div>
        <button type="button" onclick="toggleCompact()" class="hidden md:inline-flex items-center gap-1.5 text-xs text-slate-500 hover:text-slate-700 px-2 py-1.5 rounded-lg hover:bg-slate-100" title="Modo compacto">
          <i class="fas fa-compress-alt"></i>
        </button>
        <div class="relative pl-2 border-l border-slate-200">
          <button type="button" onclick="toggleUserMenu()" class="flex items-center gap-2 hover:bg-slate-50 rounded-lg px-2 py-1">
            <div id="user-avatar" class="w-8 h-8 rounded-full bg-blue-100 text-blue-700 flex items-center justify-center text-xs font-bold">D</div>
            <div class="hidden sm:block text-left">
              <p id="user-name-label" class="text-sm font-medium text-slate-700 leading-tight">Daniel</p>
              <p id="user-role-label" class="text-[10px] text-slate-400 leading-tight">Admin</p>
            </div>
          </button>
          <div id="user-menu" class="hidden absolute right-0 mt-1 w-56 bg-white border border-slate-200 rounded-xl shadow-xl z-50 py-1 text-sm">
            <button type="button" onclick="openAdminModal(); toggleUserMenu();" class="w-full text-left px-4 py-2 hover:bg-slate-50 text-slate-700"><i class="fas fa-user-cog w-5 text-slate-400"></i> Administração</button>
            <button type="button" onclick="exportData(); toggleUserMenu();" class="w-full text-left px-4 py-2 hover:bg-slate-50 text-slate-700"><i class="fas fa-download w-5 text-slate-400"></i> Exportar backup</button>
            <button type="button" onclick="importData(); toggleUserMenu();" class="w-full text-left px-4 py-2 hover:bg-slate-50 text-slate-700"><i class="fas fa-upload w-5 text-slate-400"></i> Importar backup</button>
            <button type="button" onclick="handleLogout(); toggleUserMenu();" class="w-full text-left px-4 py-2 hover:bg-red-50 text-red-600"><i class="fas fa-sign-out-alt w-5"></i> Sair</button>
          </div>
        </div>
      </div>
    </div>
    <div id="overdue-banner" class="hidden bg-red-600 text-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-2 text-sm flex items-center justify-between gap-3">
        <span id="overdue-banner-text"><i class="fas fa-exclamation-triangle mr-2"></i>Tarefas atrasadas no checklist</span>
        <button type="button" onclick="switchTab('checklist')" class="shrink-0 bg-white/20 hover:bg-white/30 px-3 py-1 rounded-lg text-xs font-semibold">Ver checklist</button>
      </div>
    </div>
    <div id="backup-banner" class="hidden bg-amber-50 border-b border-amber-200 text-amber-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 py-2 text-sm flex items-center justify-between gap-3">
        <span id="backup-banner-text"><i class="fas fa-database mr-2"></i>Faça um backup dos dados</span>
        <div class="flex gap-2 shrink-0">
          <button type="button" onclick="exportData(); markBackupDone();" class="bg-amber-600 hover:bg-amber-700 text-white px-3 py-1 rounded-lg text-xs font-semibold">Exportar agora</button>
          <button type="button" onclick="dismissBackupBanner()" class="text-amber-700 hover:underline text-xs">Depois</button>
        </div>
      </div>
    </div>
    <!-- NAV TABS -->
    <div id="desktop-nav" class="max-w-7xl mx-auto px-4 sm:px-6">
      <nav class="flex gap-1 overflow-x-auto pb-px -mb-px">
        <button type="button" onclick="switchTab('resumo')" class="nav-btn active px-4 py-3 text-sm font-medium text-slate-600 rounded-t-lg whitespace-nowrap" data-tab="resumo">
          <i class="fas fa-chart-pie mr-1.5 text-xs"></i>Resumo
        </button>
        <button type="button" onclick="switchTab('empresas')" class="nav-btn px-4 py-3 text-sm font-medium text-slate-600 rounded-t-lg whitespace-nowrap" data-tab="empresas">
          <i class="fas fa-building mr-1.5 text-xs"></i>Empresas
        </button>
        <button type="button" onclick="switchTab('funcionarios')" class="nav-btn px-4 py-3 text-sm font-medium text-slate-600 rounded-t-lg whitespace-nowrap" data-tab="funcionarios">
          <i class="fas fa-users mr-1.5 text-xs"></i>Funcionários
        </button>
        <button type="button" onclick="switchTab('checklist')" class="nav-btn px-4 py-3 text-sm font-medium text-slate-600 rounded-t-lg whitespace-nowrap" data-tab="checklist">
          <i class="fas fa-tasks mr-1.5 text-xs"></i>Checklist RH
        </button>
        <button type="button" onclick="switchTab('ferias')" class="nav-btn px-4 py-3 text-sm font-medium text-slate-600 rounded-t-lg whitespace-nowrap" data-tab="ferias">
          <i class="fas fa-umbrella-beach mr-1.5 text-xs"></i>Férias
        </button>
        <button type="button" onclick="switchTab('admin')" class="nav-btn px-4 py-3 text-sm font-medium text-slate-600 rounded-t-lg whitespace-nowrap" data-tab="admin">
          <i class="fas fa-cog mr-1.5 text-xs"></i>Admin
        </button>
        <div class="flex-1"></div>
        <button type="button" onclick="exportData()" class="px-3 py-3 text-xs text-slate-500 hover:text-blue-600 whitespace-nowrap">
          <i class="fas fa-download mr-1"></i>Exportar
        </button>
        <button type="button" onclick="importData()" class="px-3 py-3 text-xs text-slate-500 hover:text-blue-600 whitespace-nowrap">
          <i class="fas fa-upload mr-1"></i>Importar
        </button>
      </nav>
    </div>
    <div id="mobile-nav" class="border-t border-slate-100 bg-white">
      <div class="max-w-7xl mx-auto px-3 py-2 grid grid-cols-3 gap-1">
        <button type="button" onclick="switchTab('resumo');toggleMobileNav(false)" class="py-2.5 rounded-lg text-xs font-medium text-slate-600 hover:bg-slate-50"><i class="fas fa-chart-pie block mb-1"></i>Resumo</button>
        <button type="button" onclick="switchTab('empresas');toggleMobileNav(false)" class="py-2.5 rounded-lg text-xs font-medium text-slate-600 hover:bg-slate-50"><i class="fas fa-building block mb-1"></i>Empresas</button>
        <button type="button" onclick="switchTab('funcionarios');toggleMobileNav(false)" class="py-2.5 rounded-lg text-xs font-medium text-slate-600 hover:bg-slate-50"><i class="fas fa-users block mb-1"></i>Funcionários</button>
        <button type="button" onclick="switchTab('checklist');toggleMobileNav(false)" class="py-2.5 rounded-lg text-xs font-medium text-slate-600 hover:bg-slate-50"><i class="fas fa-tasks block mb-1"></i>Checklist</button>
        <button type="button" onclick="switchTab('ferias');toggleMobileNav(false)" class="py-2.5 rounded-lg text-xs font-medium text-slate-600 hover:bg-slate-50"><i class="fas fa-umbrella-beach block mb-1"></i>Férias</button>
        <button type="button" onclick="switchTab('admin');toggleMobileNav(false)" class="py-2.5 rounded-lg text-xs font-medium text-slate-600 hover:bg-slate-50"><i class="fas fa-cog block mb-1"></i>Admin</button>
      </div>
    </div>
  </header>

  <main class="max-w-7xl mx-auto px-4 sm:px-6 py-6">
    <div class="mb-5">
      <h2 id="page-title" class="text-xl font-semibold text-slate-900">Resumo</h2>
      <p id="page-subtitle" class="text-sm text-slate-500">Visão consolidada dos dados</p>
    </div>

    <!-- RESUMO -->
    <section id="section-resumo" class="tab-section">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-4">
        <div class="flex flex-wrap items-center gap-2">
          <select id="report-company" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium min-w-[160px]">
            <option value="">Todas as empresas</option>
          </select>
          <select id="report-year" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium"></select>
          <select id="report-month" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium">
            <option value="1">Janeiro</option><option value="2">Fevereiro</option><option value="3">Março</option>
            <option value="4">Abril</option><option value="5">Maio</option><option value="6">Junho</option>
            <option value="7">Julho</option><option value="8">Agosto</option><option value="9">Setembro</option>
            <option value="10">Outubro</option><option value="11">Novembro</option><option value="12">Dezembro</option>
          </select>
        </div>
        <button type="button" onclick="openMonthlyReport()" class="inline-flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white px-4 py-2 rounded-xl text-sm font-medium shadow-sm">
          <i class="fas fa-file-alt text-xs"></i> Relatório mensal
        </button>
      </div>
      <div id="alerts-box" class="space-y-3 mb-5"></div>
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 mb-6" id="summary-cards"></div>
      <div class="card p-4 mb-5 overflow-x-auto">
        <div class="flex items-center justify-between mb-3">
          <h3 class="text-sm font-semibold text-slate-800">Calendário unificado do mês</h3>
          <div class="flex flex-wrap gap-3 text-[10px] text-slate-500">
            <span><i class="fas fa-square text-sky-400"></i> Férias</span>
            <span><i class="fas fa-square text-amber-400"></i> Vencimento RH</span>
            <span><i class="fas fa-square text-red-400"></i> Atrasado</span>
            <span><i class="fas fa-square text-emerald-400"></i> Concluído</span>
          </div>
        </div>
        <div id="unified-calendar" class="min-w-[280px]"></div>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
        <div class="card overflow-hidden">
          <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
            <h3 class="font-semibold text-slate-800 text-sm">Tarefas próximas / atrasadas</h3>
            <button type="button" onclick="switchTab('checklist')" class="text-xs text-blue-600 hover:underline">Ver checklist</button>
          </div>
          <div class="p-5 space-y-2" id="resumo-tarefas"></div>
        </div>
        <div class="card overflow-hidden">
          <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
            <h3 class="font-semibold text-slate-800 text-sm">Férias (semana / mês)</h3>
            <button type="button" onclick="switchTab('ferias')" class="text-xs text-blue-600 hover:underline">Ver férias</button>
          </div>
          <div class="p-5 space-y-2" id="resumo-ferias"></div>
        </div>
        <div class="card overflow-hidden">
          <div class="px-5 py-4 border-b border-slate-100">
            <h3 class="font-semibold text-slate-800 text-sm">Funcionários por empresa</h3>
          </div>
          <div class="p-5 space-y-2" id="resumo-empresas"></div>
        </div>
      </div>
    </section>

    <!-- EMPRESAS -->
    <section id="section-empresas" class="tab-section hidden">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
        <div class="relative">
          <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
          <input type="text" id="search-company" oninput="renderCompanies()" placeholder="Buscar empresa..." class="pl-9 pr-3 py-2 text-sm border border-slate-200 rounded-xl bg-white focus:ring-2 focus:ring-blue-500 w-56" />
        </div>
        <button type="button" onclick="openCompanyModal()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium shadow-sm">
          <i class="fas fa-plus text-xs"></i> Nova Empresa
        </button>
      </div>
      <div class="card overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-sm">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-left">
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Nome</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">CNPJ</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Contato</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Status</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider text-right">Ações</th>
              </tr>
            </thead>
            <tbody id="companies-table-body"></tbody>
          </table>
        </div>
        <div id="companies-empty" class="hidden py-14 text-center px-4">
          <div class="w-14 h-14 bg-blue-50 rounded-full flex items-center justify-center mx-auto mb-3"><i class="fas fa-building text-xl text-blue-500"></i></div>
          <p class="text-slate-800 text-sm font-semibold">Cadastre a primeira empresa</p>
          <p class="text-slate-500 text-xs mt-1 max-w-sm mx-auto">Empresas organizam funcionários, checklist e férias. Comece por aqui.</p>
          <button type="button" onclick="openCompanyModal()" class="mt-4 inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-plus text-xs"></i> Nova empresa</button>
        </div>
      </div>
    </section>

    <!-- FUNCIONÁRIOS -->
    <section id="section-funcionarios" class="tab-section hidden">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 mb-5">
        <div class="flex flex-wrap items-center gap-2">
          <div class="relative">
            <i class="fas fa-search absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
            <input type="text" id="search-employee" oninput="renderEmployees()" placeholder="Buscar funcionário..." class="pl-9 pr-3 py-2 text-sm border border-slate-200 rounded-xl bg-white focus:ring-2 focus:ring-blue-500 w-56" />
          </div>
          <select id="filter-employee-company" onchange="renderEmployees()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium min-w-[180px]">
            <option value="">Todas as empresas</option>
          </select>
          <select id="filter-employee-status" onchange="renderEmployees()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium">
            <option value="">Todos os status</option>
            <option value="Ativo">Ativos</option>
            <option value="Inativo">Inativos</option>
            <option value="Afastado">Afastados</option>
          </select>
        </div>
        <button type="button" onclick="openEmployeeModal()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium shadow-sm">
          <i class="fas fa-plus text-xs"></i> Novo Funcionário
        </button>
      </div>
      <div id="employees-empty" class="hidden card py-14 text-center px-4">
        <div class="w-14 h-14 bg-blue-50 rounded-full flex items-center justify-center mx-auto mb-3"><i class="fas fa-users text-xl text-blue-500"></i></div>
        <p class="text-slate-800 text-sm font-semibold">Nenhum funcionário neste filtro</p>
        <p class="text-slate-500 text-xs mt-1 max-w-sm mx-auto">Cadastre colaboradores e vincule a uma empresa para checklist e férias.</p>
        <button type="button" onclick="openEmployeeModal()" class="mt-4 inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-plus text-xs"></i> Novo funcionário</button>
      </div>
      <div id="employees-by-company" class="space-y-4"></div>
    </section>



    <!-- CHECKLIST RH -->
    <section id="section-checklist" class="tab-section hidden">
      <div class="flex flex-col gap-3 mb-5">
        <div class="flex flex-wrap items-center gap-2">
          <select id="check-company" onchange="renderChecklist()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium min-w-[160px]">
            <option value="">Todas as empresas</option>
          </select>
          <select id="check-year" onchange="onChecklistPeriodChange()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium"></select>
          <select id="check-month" onchange="onChecklistPeriodChange()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium">
            <option value="1">Janeiro</option><option value="2">Fevereiro</option><option value="3">Março</option>
            <option value="4">Abril</option><option value="5">Maio</option><option value="6">Junho</option>
            <option value="7">Julho</option><option value="8">Agosto</option><option value="9">Setembro</option>
            <option value="10">Outubro</option><option value="11">Novembro</option><option value="12">Dezembro</option>
          </select>
          <label class="inline-flex items-center gap-2 text-sm text-slate-600 bg-white border border-slate-200 rounded-xl px-3 py-2 cursor-pointer">
            <input type="checkbox" id="check-only-pending" onchange="renderChecklist()" class="rounded border-slate-300 text-blue-600" />
            Só pendentes
          </label>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="generateChecklistMonth()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium shadow-sm">
            <i class="fas fa-magic text-xs"></i> Gerar tarefas do mês
          </button>
          <button type="button" onclick="duplicateChecklistMonth()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-copy text-xs"></i> Duplicar mês anterior
          </button>
          <button type="button" onclick="openTaskTemplateModal()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-cog text-xs"></i> Modelos de tarefa
          </button>
          <button type="button" onclick="openChecklistTaskModal()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-plus text-xs"></i> Tarefa avulsa
          </button>
          <button type="button" onclick="exportChecklistCSV()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-file-csv text-xs text-emerald-600"></i> Exportar CSV
          </button>
          <button type="button" onclick="openMonthlyReportFromChecklist()" class="inline-flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-file-alt text-xs"></i> Relatório do mês
          </button>
        </div>
        <div class="flex flex-wrap items-center gap-2 pt-1">
          <span class="text-xs font-semibold text-slate-500 uppercase tracking-wide">Em massa:</span>
          <button type="button" onclick="bulkCompleteSelected()" class="inline-flex items-center gap-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-700 border border-emerald-200 px-3 py-1.5 rounded-lg text-xs font-medium">
            <i class="fas fa-check-double"></i> Concluir selecionadas
          </button>
          <button type="button" onclick="bulkCompleteCategory('VT')" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-200 px-3 py-1.5 rounded-lg text-xs font-medium">VT</button>
          <button type="button" onclick="bulkCompleteCategory('VR')" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-200 px-3 py-1.5 rounded-lg text-xs font-medium">VR</button>
          <button type="button" onclick="bulkCompleteCategory('VA')" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-200 px-3 py-1.5 rounded-lg text-xs font-medium">VA</button>
          <button type="button" onclick="bulkCompleteCategory('Folha')" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-700 border border-slate-200 px-3 py-1.5 rounded-lg text-xs font-medium">Folha</button>
          <button type="button" onclick="bulkReopenSelected()" class="inline-flex items-center gap-1.5 bg-white hover:bg-slate-50 text-slate-600 border border-slate-200 px-3 py-1.5 rounded-lg text-xs font-medium">
            Reabrir selecionadas
          </button>
        </div>
      </div>
      <div id="checklist-vacation-alert" class="hidden mb-4 bg-amber-50 border border-amber-200 text-amber-800 rounded-xl px-4 py-3 text-sm"></div>
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-4 mb-5" id="checklist-summary-cards"></div>
      <div class="card overflow-hidden">
        <div class="overflow-x-auto">
          <table class="w-full text-sm">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-left">
                <th class="px-3 py-3 w-10"><input type="checkbox" id="check-select-all" onchange="toggleSelectAllChecklist(this.checked)" class="rounded border-slate-300 text-blue-600" title="Selecionar todas" /></th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Tarefa</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Empresa</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Vencimento</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Categoria</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Status</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Histórico</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider text-right">Ações</th>
              </tr>
            </thead>
            <tbody id="checklist-table-body"></tbody>
          </table>
        </div>
        <div id="checklist-empty" class="hidden py-14 text-center px-4">
          <div class="w-14 h-14 bg-blue-50 rounded-full flex items-center justify-center mx-auto mb-3"><i class="fas fa-tasks text-xl text-blue-500"></i></div>
          <p class="text-slate-800 text-sm font-semibold">Nenhuma tarefa neste período</p>
          <p class="text-slate-500 text-xs mt-1 max-w-sm mx-auto">Gere automaticamente a partir dos modelos (folha 15/30, VT, VR) ou crie uma tarefa avulsa.</p>
          <div class="mt-4 flex flex-wrap justify-center gap-2">
            <button type="button" onclick="generateChecklistMonth()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-magic text-xs"></i> Gerar tarefas do mês</button>
            <button type="button" onclick="openChecklistTaskModal()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">Tarefa avulsa</button>
          </div>
        </div>
      </div>
    </section>

    <!-- FÉRIAS -->
    <section id="section-ferias" class="tab-section hidden">
      <div class="flex flex-col gap-3 mb-5">
        <div class="flex flex-wrap items-center gap-2">
          <select id="ferias-company" onchange="renderVacations()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium min-w-[160px]">
            <option value="">Todas as empresas</option>
          </select>
          <select id="ferias-year" onchange="renderVacations()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium"></select>
          <select id="ferias-month" onchange="renderVacations()" class="text-sm border border-slate-200 rounded-xl px-3 py-2 bg-white font-medium">
            <option value="">Ano inteiro</option>
            <option value="1">Janeiro</option><option value="2">Fevereiro</option><option value="3">Março</option>
            <option value="4">Abril</option><option value="5">Maio</option><option value="6">Junho</option>
            <option value="7">Julho</option><option value="8">Agosto</option><option value="9">Setembro</option>
            <option value="10">Outubro</option><option value="11">Novembro</option><option value="12">Dezembro</option>
          </select>
        </div>
        <div class="flex flex-wrap gap-2">
          <button type="button" onclick="openVacationModal()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium shadow-sm">
            <i class="fas fa-plus text-xs"></i> Agendar férias
          </button>
          <button type="button" onclick="exportVacationsCSV()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-file-csv text-xs text-emerald-600"></i> Exportar CSV
          </button>
          <button type="button" onclick="printVacations()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-print text-xs text-slate-500"></i> Imprimir férias
          </button>
          <button type="button" onclick="openMonthlyReportFromFerias()" class="inline-flex items-center gap-2 bg-slate-900 hover:bg-slate-800 text-white px-4 py-2 rounded-xl text-sm font-medium">
            <i class="fas fa-file-alt text-xs"></i> Relatório do mês
          </button>
        </div>
      </div>
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5 mb-5">
        <div class="card p-4 lg:col-span-1">
          <h3 class="text-sm font-semibold text-slate-800 mb-3">Resumo do período</h3>
          <div id="ferias-summary" class="space-y-2 text-sm text-slate-600"></div>
        </div>
        <div class="card p-4 lg:col-span-2 overflow-x-auto">
          <h3 class="text-sm font-semibold text-slate-800 mb-1">Calendário unificado</h3>
          <p class="text-[10px] text-slate-400 mb-3">Férias + vencimentos de checklist (VT/VR/folha)</p>
          <div id="ferias-calendar" class="min-w-[280px]"></div>
        </div>
      </div>
      <div class="card overflow-hidden">
        <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
          <h3 class="font-semibold text-slate-800 text-sm">Lista de férias</h3>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-sm">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-left">
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Funcionário</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Empresa</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Início</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Fim</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Dias</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider">Status</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase tracking-wider text-right">Ações</th>
              </tr>
            </thead>
            <tbody id="ferias-table-body"></tbody>
          </table>
        </div>
        <div id="ferias-empty" class="hidden py-14 text-center px-4">
          <div class="w-14 h-14 bg-sky-50 rounded-full flex items-center justify-center mx-auto mb-3"><i class="fas fa-umbrella-beach text-xl text-sky-500"></i></div>
          <p class="text-slate-800 text-sm font-semibold">Nenhuma férias neste filtro</p>
          <p class="text-slate-500 text-xs mt-1 max-w-sm mx-auto">Agende períodos por funcionário e acompanhe no calendário mensal.</p>
          <button type="button" onclick="openVacationModal()" class="mt-4 inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-plus text-xs"></i> Agendar férias</button>
        </div>
      </div>
    </section>

  </main>

  <!-- MODALS (same structure, lighter style) -->
  
    <!-- ADMIN -->
    <section id="section-admin" class="tab-section hidden">
      <div class="card p-5 space-y-4 mb-5">
        <div class="flex items-center justify-between gap-3">
          <h3 class="font-semibold text-slate-800 text-sm">Aparência do dashboard</h3>
          <button type="button" onclick="resetBranding()" class="text-xs text-slate-500 hover:text-blue-600 write-only">Restaurar padrão</button>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Nome do sistema *</label>
            <input type="text" id="admin-app-name" maxlength="40" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" placeholder="Benefícios RH" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Subtítulo / tagline</label>
            <input type="text" id="admin-tagline" maxlength="80" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" placeholder="Controle de RH e checklist" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Texto da tela de login</label>
            <input type="text" id="admin-login-message" maxlength="80" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" placeholder="Faça login para continuar" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Cor principal</label>
            <div class="flex items-center gap-2">
              <input type="color" id="admin-primary-color" value="#2563eb" class="h-10 w-14 border border-slate-200 rounded-lg cursor-pointer" />
              <input type="text" id="admin-primary-color-text" value="#2563eb" class="flex-1 border border-slate-200 rounded-xl px-3 py-2.5 text-sm font-mono" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Ícone (Font Awesome)</label>
            <select id="admin-logo-icon" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
              <option value="fa-hand-holding-usd">Benefícios / $</option>
              <option value="fa-users">Usuários</option>
              <option value="fa-building">Empresa</option>
              <option value="fa-clipboard-check">Checklist</option>
              <option value="fa-calendar-check">Agenda</option>
              <option value="fa-briefcase">RH / Trabalho</option>
              <option value="fa-chart-pie">Dashboard</option>
              <option value="fa-shield-halved">Admin / Segurança</option>
            </select>
          </div>
        </div>
        <div>
          <p class="text-xs font-semibold text-slate-600 uppercase mb-2">Módulos visíveis no menu</p>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2 text-sm">
            <label class="inline-flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2"><input type="checkbox" id="mod-resumo" class="rounded border-slate-300 text-blue-600" checked /> Resumo</label>
            <label class="inline-flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2"><input type="checkbox" id="mod-empresas" class="rounded border-slate-300 text-blue-600" checked /> Empresas</label>
            <label class="inline-flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2"><input type="checkbox" id="mod-funcionarios" class="rounded border-slate-300 text-blue-600" checked /> Funcionários</label>
            <label class="inline-flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2"><input type="checkbox" id="mod-checklist" class="rounded border-slate-300 text-blue-600" checked /> Checklist RH</label>
            <label class="inline-flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2"><input type="checkbox" id="mod-ferias" class="rounded border-slate-300 text-blue-600" checked /> Férias</label>
            <label class="inline-flex items-center gap-2 bg-slate-50 border border-slate-200 rounded-xl px-3 py-2"><input type="checkbox" id="mod-admin" class="rounded border-slate-300 text-blue-600" checked /> Admin</label>
          </div>
        </div>
        <button type="button" onclick="saveBrandingSettings()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium write-only">
          <i class="fas fa-palette text-xs"></i> Salvar aparência
        </button>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-5 mb-5">
        <div class="card p-5 space-y-4">
          <h3 class="font-semibold text-slate-800 text-sm">Sessão atual <span id="app-version-label" class="text-xs font-normal text-slate-400">v1.0.0</span></h3>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Nome de exibição</label>
            <input type="text" id="admin-user-name" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Meu perfil (local)</label>
            <select id="admin-user-role" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
              <option value="admin">Admin (editar tudo)</option>
              <option value="editor">Editor (editar dados)</option>
              <option value="viewer">Somente visualização</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Lembrete de backup (dias)</label>
            <input type="number" id="admin-backup-days" min="1" max="90" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
          </div>
          <div class="flex flex-wrap gap-2">
            <button type="button" onclick="saveAdminSettings()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium write-only">
              <i class="fas fa-save text-xs"></i> Salvar
            </button>
            <button type="button" onclick="handleLogout()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-4 py-2 rounded-xl text-sm font-medium">
              <i class="fas fa-sign-out-alt text-xs"></i> Sair
            </button>
          </div>
        </div>
        <div class="card p-5 space-y-4">
          <h3 class="font-semibold text-slate-800 text-sm">Supabase (acesso online)</h3>
          <p class="text-xs text-slate-500">Configure para login real com e-mail no GitHub Pages. Use a <strong>anon key</strong> (nunca a service_role no front).</p>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Project URL</label>
            <input type="url" id="admin-supabase-url" placeholder="https://xxxx.supabase.co" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Anon / Publishable key</label>
            <input type="password" id="admin-supabase-key" placeholder="eyJ..." class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
          </div>
          <div class="flex items-center gap-2">
            <input type="checkbox" id="admin-supabase-enabled" class="rounded border-slate-300 text-blue-600" />
            <label for="admin-supabase-enabled" class="text-sm text-slate-700">Usar Supabase Auth (online)</label>
          </div>
          <p id="admin-supabase-status" class="text-xs text-slate-500">Status: local</p>
          <button type="button" onclick="saveSupabaseConfig()" class="inline-flex items-center gap-2 bg-emerald-600 hover:bg-emerald-700 text-white px-4 py-2 rounded-xl text-sm font-medium write-only">
            <i class="fas fa-plug text-xs"></i> Salvar conexão
          </button>
          <div class="pt-3 border-t border-slate-100 space-y-2">
            <p class="text-sm text-slate-600">Último backup: <span id="admin-last-backup" class="font-medium text-slate-800">nunca</span></p>
            <div class="flex flex-wrap gap-2">
              <button type="button" onclick="exportData()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-3 py-2 rounded-xl text-sm font-medium"><i class="fas fa-download text-xs"></i> Exportar JSON</button>
              <button type="button" onclick="importData()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-3 py-2 rounded-xl text-sm font-medium write-only"><i class="fas fa-upload text-xs"></i> Importar</button>
            </div>
          </div>
        </div>
      </div>

      <div class="card overflow-hidden admin-only">
        <div class="px-5 py-4 border-b border-slate-100 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h3 class="font-semibold text-slate-800 text-sm">Usuários de acesso</h3>
            <p class="text-xs text-slate-500">Somente admin · local ou Supabase</p>
          </div>
          <button type="button" onclick="openUserModal()" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-xl text-sm font-medium write-only">
            <i class="fas fa-user-plus text-xs"></i> Novo usuário
          </button>
        </div>
        <div class="overflow-x-auto">
          <table class="w-full text-sm">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-left">
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase">Usuário / E-mail</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase">Nome</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase">Perfil</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase">Modo</th>
                <th class="px-4 py-3 font-semibold text-slate-600 text-xs uppercase text-right">Ações</th>
              </tr>
            </thead>
            <tbody id="users-table-body"></tbody>
          </table>
        </div>
        <div id="users-empty" class="hidden py-10 text-center text-sm text-slate-400">Nenhum usuário cadastrado</div>
      </div>

      <div class="card p-5 mt-5 space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
          <div>
            <h3 class="font-semibold text-slate-800 text-sm">Sincronização na nuvem</h3>
            <p class="text-xs text-slate-500" id="sync-status-label">Modo local — dados só neste navegador</p>
          </div>
          <div class="flex flex-wrap gap-2 write-only">
            <button type="button" onclick="pullFromCloud()" class="inline-flex items-center gap-2 bg-white border border-slate-200 hover:bg-slate-50 text-slate-700 px-3 py-2 rounded-xl text-sm font-medium">
              <i class="fas fa-cloud-download-alt text-xs"></i> Baixar da nuvem
            </button>
            <button type="button" onclick="pushToCloud(true)" class="inline-flex items-center gap-2 bg-blue-600 hover:bg-blue-700 text-white px-3 py-2 rounded-xl text-sm font-medium">
              <i class="fas fa-cloud-upload-alt text-xs"></i> Enviar para nuvem
            </button>
          </div>
        </div>
        <p class="text-xs text-slate-500">Com Supabase ativo, o sistema salva na nuvem automaticamente. Em equipe, use <strong>Baixar da nuvem</strong> se estiver desatualizado.</p>
        <p class="text-xs text-slate-500">Se a nuvem estiver mais nova, o envio automático é bloqueado. Use <strong>Forçar envio</strong> só se tiver certeza.</p>
        <button type="button" onclick="pushToCloud(true, true)" class="inline-flex items-center gap-2 bg-white border border-amber-300 text-amber-800 hover:bg-amber-50 px-3 py-2 rounded-xl text-xs font-medium write-only">
          <i class="fas fa-exclamation-triangle"></i> Forçar envio (sobrescreve nuvem)
        </button>
      </div>

      <div class="card overflow-hidden mt-5 admin-only">
        <div class="px-5 py-4 border-b border-slate-100 flex items-center justify-between">
          <div>
            <h3 class="font-semibold text-slate-800 text-sm">Auditoria</h3>
            <p class="text-xs text-slate-500">Últimas ações importantes</p>
          </div>
          <button type="button" onclick="clearAuditLog()" class="text-xs text-slate-500 hover:text-red-600 write-only">Limpar</button>
        </div>
        <div id="audit-log-list" class="max-h-64 overflow-y-auto divide-y divide-slate-100 text-sm"></div>
      </div>

      <div class="card p-5 mt-5 text-sm text-slate-600 space-y-2">
        <h3 class="font-semibold text-slate-800 text-sm">SQL no Supabase (rode uma vez no SQL Editor)</h3>
        <pre class="bg-slate-900 text-slate-100 text-xs p-4 rounded-xl overflow-x-auto whitespace-pre-wrap">-- Perfis de acesso
create table if not exists public.rh_profiles (
  id uuid primary key references auth.users on delete cascade,
  email text,
  name text,
  role text default 'editor' check (role in ('admin','editor','viewer')),
  active boolean default true,
  created_at timestamptz default now()
);
alter table public.rh_profiles enable row level security;
drop policy if exists "read profiles" on public.rh_profiles;
drop policy if exists "admin write profiles" on public.rh_profiles;
create policy "read profiles" on public.rh_profiles for select to authenticated using (true);
create policy "admin write profiles" on public.rh_profiles for all to authenticated
  using (exists (select 1 from public.rh_profiles p where p.id = auth.uid() and p.role = 'admin' and p.active))
  with check (exists (select 1 from public.rh_profiles p where p.id = auth.uid() and p.role = 'admin' and p.active));

-- Workspace RH (dados compartilhados)
create table if not exists public.rh_workspace (
  id text primary key default 'main',
  companies jsonb default '[]'::jsonb,
  employees jsonb default '[]'::jsonb,
  benefits jsonb default '[]'::jsonb,
  payroll jsonb default '{}'::jsonb,
  benefit_types jsonb default '[]'::jsonb,
  task_templates jsonb default '[]'::jsonb,
  checklist_tasks jsonb default '[]'::jsonb,
  vacations jsonb default '[]'::jsonb,
  audit_log jsonb default '[]'::jsonb,
  app_settings jsonb default '{}'::jsonb,
  updated_at timestamptz default now(),
  updated_by text
);
alter table public.rh_workspace enable row level security;
drop policy if exists "rh_workspace_select" on public.rh_workspace;
drop policy if exists "rh_workspace_write" on public.rh_workspace;
create policy "rh_workspace_select" on public.rh_workspace for select to authenticated using (true);
create policy "rh_workspace_write" on public.rh_workspace for all to authenticated using (true) with check (true);

insert into public.rh_workspace (id) values ('main') on conflict (id) do nothing;</pre>
        <p class="text-xs text-slate-500">Authentication → Email ativo. Para uso interno, desative “Confirm email”. Nunca use a service_role no front.</p>
      </div>
    </section>

<div id="company-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeCompanyModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="company-modal-title" class="font-semibold text-slate-800">Nova Empresa</h3>
          <button type="button" onclick="closeCompanyModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="company-form" onsubmit="saveCompany(event)" class="p-5 space-y-4">
          <input type="hidden" id="company-id" />
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Nome da Empresa *</label>
            <input type="text" id="company-name" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">CNPJ</label>
            <input type="text" id="company-cnpj" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" placeholder="00.000.000/0000-00" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Contato</label>
              <input type="text" id="company-contact" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Status</label>
              <select id="company-status" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
                <option value="Ativa">Ativa</option>
                <option value="Inativa">Inativa</option>
              </select>
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Observação</label>
            <textarea id="company-notes" rows="2" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500"></textarea>
          </div>
          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" onclick="closeCompanyModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl font-medium">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <div id="employee-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeEmployeeModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="employee-modal-title" class="font-semibold text-slate-800">Novo Funcionário</h3>
          <button type="button" onclick="closeEmployeeModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="employee-form" onsubmit="saveEmployee(event)" class="p-5 space-y-4">
          <input type="hidden" id="employee-id" />
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Nome completo *</label>
            <input type="text" id="employee-name" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Empresa</label>
            <select id="employee-company" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
              <option value="">Sem empresa</option>
            </select>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Cargo</label>
              <input type="text" id="employee-role" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Departamento</label>
              <input type="text" id="employee-dept" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Admissão</label>
              <input type="date" id="employee-admission" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Status</label>
              <select id="employee-status" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
                <option value="Ativo">Ativo</option>
                <option value="Inativo">Inativo</option>
                <option value="Afastado">Afastado</option>
              </select>
            </div>
          </div>
          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" onclick="closeEmployeeModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl font-medium">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <div id="benefit-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeBenefitModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="benefit-modal-title" class="font-semibold text-slate-800">Novo Benefício</h3>
          <button type="button" onclick="closeBenefitModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="benefit-form" onsubmit="saveBenefit(event)" class="p-5 space-y-4">
          <input type="hidden" id="benefit-id" />
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Funcionário *</label>
            <select id="benefit-employee" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
              <option value="">Selecione...</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Tipo de Benefício *</label>
            <select id="benefit-type" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
            </select>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Valor (R$) *</label>
              <input type="number" id="benefit-value" required min="0" step="0.01" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Frequência</label>
              <select id="benefit-frequency" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
                <option value="Mensal">Mensal</option>
                <option value="Quinzenal">Quinzenal</option>
                <option value="Anual">Anual</option>
                <option value="Único">Único</option>
              </select>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Status</label>
              <select id="benefit-status" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
                <option value="Ativo">Ativo</option>
                <option value="Inativo">Inativo</option>
                <option value="Suspenso">Suspenso</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Início</label>
              <input type="date" id="benefit-start" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Observação</label>
            <textarea id="benefit-notes" rows="2" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500"></textarea>
          </div>
          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" onclick="closeBenefitModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl font-medium">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <div id="payroll-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closePayrollModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4 overflow-y-auto">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-lg fade-in relative my-4">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="payroll-modal-title" class="font-semibold text-slate-800">Atualizar Folha</h3>
          <button type="button" onclick="closePayrollModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="payroll-form" onsubmit="savePayroll(event)" class="p-5 space-y-4">
          <input type="hidden" id="payroll-key" />
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Empresa</label>
              <input type="text" id="payroll-company-name" readonly class="w-full border border-slate-200 bg-slate-50 rounded-xl px-3 py-2.5 text-sm text-slate-600" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Mês / Ano</label>
              <input type="text" id="payroll-period" readonly class="w-full border border-slate-200 bg-slate-50 rounded-xl px-3 py-2.5 text-sm text-slate-600" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Status *</label>
            <select id="payroll-status" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500">
              <option value="Pendente">Pendente</option>
              <option value="Enviado">Enviado</option>
              <option value="Confirmado">Confirmado</option>
              <option value="Com Problema">Com Problema</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Checklist da Folha</label>
            <div class="grid grid-cols-2 gap-2 bg-slate-50 rounded-xl p-3 border border-slate-200">
              <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer"><input type="checkbox" id="chk-vt" class="rounded border-slate-300 text-blue-600" /> Vale Transporte</label>
              <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer"><input type="checkbox" id="chk-vr" class="rounded border-slate-300 text-blue-600" /> Vale Refeição</label>
              <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer"><input type="checkbox" id="chk-va" class="rounded border-slate-300 text-blue-600" /> Vale Alimentação</label>
              <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer"><input type="checkbox" id="chk-saude" class="rounded border-slate-300 text-blue-600" /> Plano de Saúde</label>
              <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer"><input type="checkbox" id="chk-odonto" class="rounded border-slate-300 text-blue-600" /> Plano Odontológico</label>
              <label class="flex items-center gap-2 text-sm text-slate-700 cursor-pointer"><input type="checkbox" id="chk-outros" class="rounded border-slate-300 text-blue-600" /> Outros</label>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Data de Envio</label>
              <input type="date" id="payroll-date" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Responsável</label>
              <input type="text" id="payroll-responsible" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" placeholder="Nome" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Observação</label>
            <textarea id="payroll-notes" rows="2" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500"></textarea>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase tracking-wide">Histórico</label>
            <div id="payroll-history" class="max-h-28 overflow-y-auto text-xs text-slate-500 bg-slate-50 rounded-xl p-3 border border-slate-200 space-y-1"></div>
          </div>
          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" onclick="closePayrollModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl font-medium">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <!-- MODAL MODELOS TAREFA RH -->
  <div id="task-template-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeTaskTemplateModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-lg fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 class="font-semibold text-slate-800">Modelos de tarefa RH</h3>
          <button type="button" onclick="closeTaskTemplateModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <div class="p-5 space-y-4">
          <form id="task-template-form" onsubmit="saveTaskTemplate(event)" class="space-y-3">
            <input type="hidden" id="task-template-id" />
            <div class="grid grid-cols-2 gap-2">
              <div class="col-span-2">
                <label class="block text-xs font-semibold text-slate-600 mb-1 uppercase">Título *</label>
                <input type="text" id="task-template-title" required class="w-full border border-slate-200 rounded-xl px-3 py-2 text-sm" placeholder="Ex: Envio folha de pagamento" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1 uppercase">Dia do mês *</label>
                <input type="number" id="task-template-day" required min="1" max="31" value="15" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1 uppercase">Categoria</label>
                <select id="task-template-category" class="w-full border border-slate-200 rounded-xl px-3 py-2 text-sm">
                  <option value="Folha">Folha</option>
                  <option value="VT">VT</option>
                  <option value="VR">VR</option>
                  <option value="VA">VA</option>
                  <option value="Benefícios">Benefícios</option>
                  <option value="Outros">Outros</option>
                </select>
              </div>
            </div>
            <div class="flex justify-end gap-2">
              <button type="button" onclick="resetTaskTemplateForm()" class="px-3 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl">Limpar</button>
              <button type="submit" class="px-4 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar modelo</button>
            </div>
          </form>
          <ul id="task-template-list" class="divide-y divide-slate-100 border border-slate-200 rounded-xl max-h-56 overflow-y-auto"></ul>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL TAREFA AVULSA / EDIT -->
  <div id="checklist-task-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeChecklistTaskModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="checklist-task-modal-title" class="font-semibold text-slate-800">Tarefa</h3>
          <button type="button" onclick="closeChecklistTaskModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="checklist-task-form" onsubmit="saveChecklistTask(event)" class="p-5 space-y-4">
          <input type="hidden" id="checklist-task-id" />
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Título *</label>
            <input type="text" id="checklist-task-title" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Empresa</label>
              <select id="checklist-task-company" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
                <option value="">Todas / Geral</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Categoria</label>
              <select id="checklist-task-category" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
                <option value="Folha">Folha</option>
                <option value="VT">VT</option>
                <option value="VR">VR</option>
                <option value="VA">VA</option>
                <option value="Benefícios">Benefícios</option>
                <option value="Outros">Outros</option>
              </select>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Vencimento *</label>
              <input type="date" id="checklist-task-due" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Status</label>
              <select id="checklist-task-status" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
                <option value="Pendente">Pendente</option>
                <option value="Concluída">Concluída</option>
                <option value="Atrasada">Atrasada</option>
              </select>
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Observação</label>
            <textarea id="checklist-task-notes" rows="2" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm"></textarea>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Anexos (comprovantes)</label>
            <input type="file" id="checklist-task-file" accept="image/*,.pdf,.png,.jpg,.jpeg" class="w-full text-sm text-slate-600" onchange="addChecklistAttachment(event)" />
            <div id="checklist-task-attachments" class="mt-2 space-y-1 text-xs"></div>
            <p class="text-[11px] text-slate-400 mt-1">Arquivos ficam neste navegador (até ~1–2 MB recomendado).</p>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Histórico</label>
            <div id="checklist-task-history" class="max-h-28 overflow-y-auto text-xs text-slate-500 bg-slate-50 rounded-xl p-3 border border-slate-200 space-y-1"></div>
          </div>
          <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
            <button type="button" onclick="closeChecklistTaskModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <!-- MODAL FÉRIAS -->
  <div id="vacation-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeVacationModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="vacation-modal-title" class="font-semibold text-slate-800">Agendar férias</h3>
          <button type="button" onclick="closeVacationModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="vacation-form" onsubmit="saveVacation(event)" class="p-5 space-y-4">
          <input type="hidden" id="vacation-id" />
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Funcionário *</label>
            <select id="vacation-employee" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm"></select>
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Início *</label>
              <input type="date" id="vacation-start" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Fim *</label>
              <input type="date" id="vacation-end" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Status</label>
            <select id="vacation-status" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
              <option value="Agendada">Agendada</option>
              <option value="Em gozo">Em gozo</option>
              <option value="Concluída">Concluída</option>
              <option value="Cancelada">Cancelada</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Observação</label>
            <textarea id="vacation-notes" rows="2" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm"></textarea>
          </div>
          <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
            <button type="button" onclick="closeVacationModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>

  <!-- MODAL TIPOS DE BENEFÍCIO -->
  <div id="benefit-types-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeBenefitTypesModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 class="font-semibold text-slate-800">Tipos de benefício</h3>
          <button type="button" onclick="closeBenefitTypesModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <div class="p-5 space-y-4">
          <form id="benefit-type-form" onsubmit="saveBenefitType(event)" class="flex gap-2">
            <input type="hidden" id="benefit-type-edit-index" value="" />
            <input type="text" id="benefit-type-input" required maxlength="60" placeholder="Nome do tipo..." class="flex-1 border border-slate-200 rounded-xl px-3 py-2.5 text-sm focus:ring-2 focus:ring-blue-500" />
            <button type="submit" id="benefit-type-submit" class="px-4 py-2.5 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium shrink-0">Adicionar</button>
          </form>
          <ul id="benefit-types-list" class="divide-y divide-slate-100 border border-slate-200 rounded-xl overflow-hidden max-h-72 overflow-y-auto"></ul>
          <p class="text-xs text-slate-400">Tipos em uso em benefícios existentes não devem ser excluídos (ou os registros ficam com o nome antigo).</p>
        </div>
      </div>
    </div>
  </div>

  
  <!-- MODAL USUÁRIO -->
  <div id="user-modal" class="fixed inset-0 z-50 hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0" onclick="closeUserModal()"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-md fade-in relative">
        <div class="flex items-center justify-between px-5 py-4 border-b border-slate-100">
          <h3 id="user-modal-title" class="font-semibold text-slate-800">Novo usuário</h3>
          <button type="button" onclick="closeUserModal()" class="w-8 h-8 rounded-lg hover:bg-slate-100 flex items-center justify-center text-slate-400"><i class="fas fa-times"></i></button>
        </div>
        <form id="user-form" onsubmit="saveUser(event)" class="p-5 space-y-4">
          <input type="hidden" id="user-edit-id" />
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Login / E-mail *</label>
            <input type="text" id="user-login" required class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" placeholder="maria ou maria@empresa.com" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Nome</label>
            <input type="text" id="user-display-name" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Senha *</label>
            <input type="password" id="user-password" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm" placeholder="Mín. 6 caracteres" />
            <p class="text-[11px] text-slate-400 mt-1">Na edição local, deixe em branco para manter a senha.</p>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1.5 uppercase">Perfil</label>
            <select id="user-role" class="w-full border border-slate-200 rounded-xl px-3 py-2.5 text-sm">
              <option value="admin">Admin</option>
              <option value="editor" selected>Editor</option>
              <option value="viewer">Visualização</option>
            </select>
          </div>
          <div id="user-supabase-hint" class="hidden text-xs text-amber-700 bg-amber-50 border border-amber-200 rounded-xl px-3 py-2">
            Online (Supabase): cria conta Auth + perfil. O e-mail precisa ser válido. Confirme no painel do Supabase se a confirmação de e-mail estiver ativa.
          </div>
          <div class="flex justify-end gap-2 pt-2 border-t border-slate-100">
            <button type="button" onclick="closeUserModal()" class="px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl">Cancelar</button>
            <button type="submit" class="px-5 py-2 text-sm bg-blue-600 hover:bg-blue-700 text-white rounded-xl font-medium">Salvar</button>
          </div>
        </form>
      </div>
    </div>
  </div>


  <div id="onboarding-modal" class="fixed inset-0 z-[90] hidden" style="display:none">
    <div class="modal-backdrop absolute inset-0"></div>
    <div class="absolute inset-0 flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl shadow-2xl w-full max-w-lg relative overflow-hidden">
        <div class="bg-blue-600 text-white px-6 py-4">
          <p class="text-xs text-blue-100 uppercase tracking-wide font-semibold">Primeiros passos</p>
          <h3 class="font-bold text-lg" id="onboard-title">Bem-vindo</h3>
        </div>
        <div class="p-6">
          <div class="flex gap-2 mb-5" id="onboard-dots"></div>
          <div id="onboard-step-0" class="onboard-step active">
            <p class="text-sm text-slate-600 leading-relaxed">Este painel organiza <strong>empresas</strong>, <strong>funcionários</strong>, <strong>checklist RH</strong> (folha, VT, VR) e <strong>férias</strong>. Vamos configurar o básico em 4 passos.</p>
          </div>
          <div id="onboard-step-1" class="onboard-step">
            <p class="text-sm text-slate-600 mb-3">Cadastre ao menos uma <strong>empresa</strong>. Tudo (checklist e férias) é separado por empresa.</p>
            <button type="button" onclick="openCompanyModal()" class="inline-flex items-center gap-2 bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-building text-xs"></i> Cadastrar empresa</button>
          </div>
          <div id="onboard-step-2" class="onboard-step">
            <p class="text-sm text-slate-600 mb-3">Inclua os <strong>funcionários</strong> e vincule à empresa.</p>
            <button type="button" onclick="openEmployeeModal()" class="inline-flex items-center gap-2 bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-user-plus text-xs"></i> Cadastrar funcionário</button>
          </div>
          <div id="onboard-step-3" class="onboard-step">
            <p class="text-sm text-slate-600 mb-3">No <strong>Checklist RH</strong>, as tarefas do mês (folha 15/30, VT, VR) podem ser geradas automaticamente.</p>
            <button type="button" onclick="finishOnboardingGoChecklist()" class="inline-flex items-center gap-2 bg-blue-600 text-white px-4 py-2 rounded-xl text-sm font-medium"><i class="fas fa-tasks text-xs"></i> Ir ao checklist</button>
          </div>
          <div class="flex items-center justify-between mt-6 pt-4 border-t border-slate-100">
            <button type="button" onclick="skipOnboarding()" class="text-sm text-slate-500 hover:text-slate-700">Pular</button>
            <div class="flex gap-2">
              <button type="button" id="onboard-prev" onclick="onboardPrev()" class="hidden px-4 py-2 text-sm text-slate-600 hover:bg-slate-100 rounded-xl">Voltar</button>
              <button type="button" id="onboard-next" onclick="onboardNext()" class="px-4 py-2 text-sm bg-slate-900 text-white rounded-xl font-medium">Continuar</button>
            </div>
          </div>
          <p class="text-[11px] text-slate-400 mt-3 text-center">Atalhos: Ctrl+K buscar · N novo · Esc fechar</p>
        </div>
      </div>
    </div>
  </div>

  <div id="toast" class="fixed bottom-6 right-6 z-50 hidden">
    <div class="bg-slate-900 text-white px-4 py-3 rounded-xl shadow-xl text-sm flex items-center gap-3 max-w-sm">
      <i id="toast-icon" class="fas fa-check-circle text-emerald-400 shrink-0"></i>
      <span id="toast-message" class="flex-1"></span>
      <button type="button" id="toast-action" class="hidden shrink-0 text-xs font-semibold text-amber-300 hover:text-amber-200 underline"></button>
    </div>
  </div>

<script>
var STORAGE_KEY = 'beneficios_rh_v4';
var APP_VERSION = '1.0.0';
var CURRENT_USER = 'Daniel';
var CURRENT_ROLE = 'admin';
var DEFAULT_BENEFIT_TYPES = ['Vale Transporte','Vale Refeição','Vale Alimentação','Plano de Saúde','Plano Odontológico','Auxílio Home Office','Outro'];
var DEFAULT_TASK_TEMPLATES = [
  { id: 'tpl-folha-15', title: 'Envio da folha de pagamento (1ª quinzena)', day: 15, category: 'Folha' },
  { id: 'tpl-folha-30', title: 'Envio da folha de pagamento (2ª quinzena / mensal)', day: 30, category: 'Folha' },
  { id: 'tpl-vt', title: 'Liberação / conferência Vale Transporte (VT)', day: 25, category: 'VT' },
  { id: 'tpl-vr', title: 'Liberação / conferência Vale Refeição (VR)', day: 25, category: 'VR' }
];
var state = {
  companies: [], employees: [], benefits: [], payroll: {},
  benefitTypes: DEFAULT_BENEFIT_TYPES.slice(),
  taskTemplates: DEFAULT_TASK_TEMPLATES.map(function(t){ return Object.assign({}, t); }),
  checklistTasks: [],
  vacations: [],
  auditLog: [],
  users: [{ id: 'u-admin', user: 'Daniel', pass: 'daniel123', name: 'Daniel', role: 'admin', active: true }],
  settings: {
    lastResponsible: '', compact: false, lateDay: 5,
    userName: 'Daniel', role: 'admin', backupDays: 7, lastBackupAt: '',
    supabaseUrl: '', supabaseAnonKey: '', supabaseEnabled: false,
    appName: 'Benefícios RH',
    tagline: 'Controle de vales, benefícios e folha',
    loginMessage: 'Faça login para continuar',
    primaryColor: '#2563eb',
    logoIcon: 'fa-hand-holding-usd',
    modules: { resumo: true, empresas: true, funcionarios: true, checklist: true, ferias: true, admin: true }
  }
};
var supabaseClient = null;
var sessionUser = null;


function loadState() {
  try {
    var r = localStorage.getItem(STORAGE_KEY);
    if (!r) {
      var oldKeys = ['beneficios_rh_v3', 'beneficios_rh_v2', 'beneficios_dashboard_v1'];
      for (var i = 0; i < oldKeys.length; i++) {
        var old = localStorage.getItem(oldKeys[i]);
        if (old) { r = old; break; }
      }
    }
    if (r) state = JSON.parse(r);
    if (!state.companies) state.companies = [];
    if (!state.employees) state.employees = [];
    if (!state.benefits) state.benefits = [];
    if (!state.payroll) state.payroll = {};
    if (!state.settings) state.settings = { lastResponsible: '', compact: false, lateDay: 5, userName: 'Daniel', role: 'admin', backupDays: 7, lastBackupAt: '' };
    if (state.settings.lateDay == null) state.settings.lateDay = 5;
    if (!state.settings.userName) state.settings.userName = 'Daniel';
    if (!state.settings.role) state.settings.role = 'admin';
    if (!state.settings.backupDays) state.settings.backupDays = 7;
    if (state.settings.lastBackupAt == null) state.settings.lastBackupAt = '';
    if (!state.settings.appName) state.settings.appName = 'Benefícios RH';
    if (!state.settings.tagline) state.settings.tagline = 'Controle de vales, benefícios e folha';
    if (!state.settings.loginMessage) state.settings.loginMessage = 'Faça login para continuar';
    if (!state.settings.primaryColor) state.settings.primaryColor = '#2563eb';
    if (!state.settings.logoIcon) state.settings.logoIcon = 'fa-hand-holding-usd';
    if (!state.settings.modules) state.settings.modules = { resumo: true, empresas: true, funcionarios: true, checklist: true, ferias: true, admin: true };
    CURRENT_USER = state.settings.userName || 'Daniel';
    CURRENT_ROLE = state.settings.role || 'admin';
    if (!state.benefitTypes || !state.benefitTypes.length) state.benefitTypes = DEFAULT_BENEFIT_TYPES.slice();
    if (!state.taskTemplates || !state.taskTemplates.length) state.taskTemplates = DEFAULT_TASK_TEMPLATES.map(function(t){ return Object.assign({}, t); });
    if (!state.checklistTasks) state.checklistTasks = [];
    if (!state.vacations) state.vacations = [];
    if (!state.auditLog) state.auditLog = [];
    if (!state.users || !state.users.length) {
      state.users = [{ id: 'u-admin', user: 'Daniel', pass: 'daniel123', name: 'Daniel', role: 'admin', active: true }];
    }
    // Remove registros de folha anteriores a janeiro/2027
    if (state.payroll) {
      Object.keys(state.payroll).forEach(function(k) {
        // formato: companyId|YYYY-MM
        var parts = k.split('|');
        var ym = parts.length > 1 ? parts[1] : parts[0];
        if (ym && ym < '2027-01') delete state.payroll[k];
      });
    }
    saveState();
  } catch (e) { console.error(e); }
}
var cloudSaveTimer = null;
var cloudSyncing = false;
var lastCloudPullAt = null;

function saveState() {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
  } catch (e) {
    console.error(e);
    showToast('Falha ao salvar localmente (storage cheio?)', 'error');
  }
  if (isSupabaseEnabled() && sessionUser && sessionUser.mode === 'supabase') {
    if (cloudSaveTimer) clearTimeout(cloudSaveTimer);
    cloudSaveTimer = setTimeout(function() { pushToCloud(false); }, 1200);
  }
}

function workspacePayload() {
  var s = state.settings || {};
  // não enviar chaves secretas desnecessárias em app_settings público
  var appSettings = {
    lastResponsible: s.lastResponsible || '',
    compact: !!s.compact,
    lateDay: s.lateDay || 5,
    backupDays: s.backupDays || 7,
    lastBackupAt: s.lastBackupAt || '',
    appName: s.appName || 'Benefícios RH',
    tagline: s.tagline || '',
    loginMessage: s.loginMessage || '',
    primaryColor: s.primaryColor || '#2563eb',
    logoIcon: s.logoIcon || 'fa-hand-holding-usd',
    modules: s.modules || {}
  };
  return {
    id: 'main',
    companies: state.companies || [],
    employees: state.employees || [],
    benefits: state.benefits || [],
    payroll: state.payroll || {},
    benefit_types: state.benefitTypes || [],
    task_templates: state.taskTemplates || [],
    checklist_tasks: state.checklistTasks || [],
    vacations: state.vacations || [],
    audit_log: (state.auditLog || []).slice(0, 200),
    app_settings: appSettings,
    updated_at: new Date().toISOString(),
    updated_by: CURRENT_USER || (sessionUser && sessionUser.user) || ''
  };
}

function applyWorkspaceRow(row) {
  if (!row) return false;
  if (row.companies) state.companies = row.companies;
  if (row.employees) state.employees = row.employees;
  if (row.benefits) state.benefits = row.benefits;
  if (row.payroll) state.payroll = row.payroll;
  if (row.benefit_types) state.benefitTypes = row.benefit_types;
  if (row.task_templates) state.taskTemplates = row.task_templates;
  if (row.checklist_tasks) state.checklistTasks = row.checklist_tasks;
  if (row.vacations) state.vacations = row.vacations;
  if (row.audit_log) state.auditLog = row.audit_log;
  if (row.app_settings && typeof row.app_settings === 'object') {
    if (!state.settings) state.settings = {};
    Object.keys(row.app_settings).forEach(function(k) {
      state.settings[k] = row.app_settings[k];
    });
  }
  lastCloudPullAt = row.updated_at || new Date().toISOString();
  return true;
}

function updateSyncStatusLabel(extra) {
  var el = document.getElementById('sync-status-label');
  if (!el) return;
  if (!isSupabaseEnabled()) {
    el.textContent = 'Modo local — dados só neste navegador';
    return;
  }
  if (!sessionUser || sessionUser.mode !== 'supabase') {
    el.textContent = 'Supabase configurado — faça login online para sincronizar';
    return;
  }
  var base = 'Online · sincronização ativa';
  if (lastCloudPullAt) base += ' · nuvem: ' + formatDateTime(lastCloudPullAt);
  if (extra) base += ' · ' + extra;
  el.textContent = base;
}

function logAudit(action, detail) {
  if (!state.auditLog) state.auditLog = [];
  state.auditLog.unshift({
    at: new Date().toISOString(),
    user: CURRENT_USER || (sessionUser && (sessionUser.name || sessionUser.user)) || '—',
    action: action,
    detail: detail || ''
  });
  if (state.auditLog.length > 200) state.auditLog = state.auditLog.slice(0, 200);
}
function renderAuditLog() {
  var el = document.getElementById('audit-log-list');
  if (!el) return;
  var list = state.auditLog || [];
  if (!list.length) {
    el.innerHTML = '<div class="px-5 py-8 text-center text-slate-400 text-sm">Nenhum evento registrado</div>';
    return;
  }
  el.innerHTML = list.slice(0, 50).map(function(a) {
    return '<div class="px-5 py-2.5 flex items-start justify-between gap-3">' +
      '<div class="min-w-0"><p class="text-slate-800 font-medium truncate">' + esc(a.action) + '</p>' +
      '<p class="text-xs text-slate-400 truncate">' + esc(a.user) + (a.detail ? ' · ' + esc(a.detail) : '') + '</p></div>' +
      '<span class="text-[11px] text-slate-400 shrink-0">' + formatDateTime(a.at) + '</span></div>';
  }).join('');
}
function clearAuditLog() {
  if (!requireWrite()) return;
  if (CURRENT_ROLE !== 'admin') { showToast('Apenas admin', 'error'); return; }
  if (!confirm('Limpar histórico de auditoria?')) return;
  state.auditLog = [];
  logAudit('Auditoria limpa', '');
  saveState();
  renderAuditLog();
  showToast('Auditoria limpa');
}

async function pushToCloud(manual, force) {
  if (!isSupabaseEnabled()) {
    if (manual) showToast('Ative o Supabase em Admin', 'error');
    return false;
  }
  initSupabase();
  if (!supabaseClient) {
    if (manual) showToast('Cliente Supabase indisponível', 'error');
    return false;
  }
  if (!sessionUser || sessionUser.mode !== 'supabase') {
    if (manual) showToast('Entre com login online (Supabase)', 'error');
    return false;
  }
  if (typeof canWrite === 'function' && !canWrite()) {
    if (manual) showToast('Perfil somente visualização', 'error');
    return false;
  }
  if (cloudSyncing) return false;
  cloudSyncing = true;
  updateSyncStatusLabel('enviando...');
  try {
    if (!force) {
      var check = await supabaseClient.from('rh_workspace').select('updated_at, updated_by').eq('id', 'main').maybeSingle();
      if (check.error) throw new Error(check.error.message);
      if (check.data && check.data.updated_at && lastCloudPullAt) {
        var cloudTs = new Date(check.data.updated_at).getTime();
        var localTs = new Date(lastCloudPullAt).getTime();
        if (cloudTs > localTs + 500) {
          updateSyncStatusLabel('conflito — nuvem mais nova');
          if (manual) showToast('Nuvem mais recente (por ' + (check.data.updated_by || 'outro') + '). Baixe ou force o envio.', 'error');
          return false;
        }
      }
    }
    var payload = workspacePayload();
    var res = await supabaseClient.from('rh_workspace').upsert(payload, { onConflict: 'id' });
    if (res.error) throw new Error(res.error.message);
    lastCloudPullAt = payload.updated_at;
    if (force) logAudit('Sync forçado', 'Sobrescreveu a nuvem');
    else if (manual) logAudit('Sync manual', 'Workspace enviado');
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
    updateSyncStatusLabel('salvo na nuvem');
    if (manual) showToast(force ? 'Nuvem sobrescrita com seus dados' : 'Dados enviados para a nuvem');
    renderAuditLog();
    return true;
  } catch (err) {
    console.error(err);
    updateSyncStatusLabel('erro ao enviar');
    if (manual) showToast(err.message || 'Erro ao enviar', 'error');
    return false;
  } finally {
    cloudSyncing = false;
  }
}

async function pullFromCloud(manual) {
  if (manual === undefined) manual = true;
  if (!isSupabaseEnabled()) {
    if (manual) showToast('Ative o Supabase em Admin', 'error');
    return false;
  }
  initSupabase();
  if (!supabaseClient) {
    if (manual) showToast('Cliente Supabase indisponível', 'error');
    return false;
  }
  if (!sessionUser || sessionUser.mode !== 'supabase') {
    if (manual) showToast('Entre com login online (Supabase)', 'error');
    return false;
  }
  cloudSyncing = true;
  updateSyncStatusLabel('baixando...');
  try {
    var res = await supabaseClient.from('rh_workspace').select('*').eq('id', 'main').maybeSingle();
    if (res.error) throw new Error(res.error.message);
    if (!res.data) {
      // cria workspace inicial a partir do local
      await pushToCloud(false);
      if (manual) showToast('Workspace criado na nuvem com dados locais');
      updateSyncStatusLabel('workspace criado');
      return true;
    }
    var hasCloudData = (res.data.companies && res.data.companies.length) ||
      (res.data.employees && res.data.employees.length) ||
      (res.data.checklist_tasks && res.data.checklist_tasks.length);
    var hasLocalData = (state.companies && state.companies.length) ||
      (state.employees && state.employees.length) ||
      (state.checklistTasks && state.checklistTasks.length);
    if (manual && hasLocalData && hasCloudData) {
      if (!confirm('Isso substitui os dados locais pelos da nuvem. Continuar?')) {
        updateSyncStatusLabel('cancelado');
        return false;
      }
    }
    applyWorkspaceRow(res.data);
    // persist local mirror without retriggering cloud loop aggressively
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
    if (typeof renderAll === 'function') renderAll();
    updateSyncStatusLabel('dados da nuvem aplicados');
    if (manual) showToast('Dados baixados da nuvem');
    return true;
  } catch (err) {
    console.error(err);
    updateSyncStatusLabel('erro ao baixar');
    if (manual) showToast(err.message || 'Erro ao baixar. Rode o SQL do workspace no Supabase.', 'error');
    return false;
  } finally {
    cloudSyncing = false;
  }
}

function generateId() { return Date.now().toString(36) + Math.random().toString(36).substr(2, 5); }
function getLateDay() {
  var d = parseInt((state.settings && state.settings.lateDay) || 5, 10);
  if (isNaN(d) || d < 1) d = 1; if (d > 28) d = 28; return d;
}
function setLateDay(val) {
  var d = parseInt(val, 10);
  if (isNaN(d) || d < 1) d = 1; if (d > 28) d = 28;
  if (!state.settings) state.settings = {};
  state.settings.lateDay = d;
  var inp = document.getElementById('late-day-input');
  if (inp) inp.value = d;
  saveState(); renderPayroll(); renderSummary();
  showToast('Atraso configurado após o dia ' + d);
}

var toastTimer = null;
var undoStack = null;
function showToast(msg, type, actionLabel, actionFn) {
  type = type || 'success';
  var t = document.getElementById('toast');
  if (!t) return;
  document.getElementById('toast-message').textContent = msg;
  var icon = type === 'success' ? 'fas fa-check-circle text-emerald-400' : type === 'info' ? 'fas fa-info-circle text-sky-400' : 'fas fa-exclamation-circle text-red-400';
  document.getElementById('toast-icon').className = icon + ' shrink-0';
  var act = document.getElementById('toast-action');
  if (act) {
    if (actionLabel && actionFn) {
      act.textContent = actionLabel;
      act.classList.remove('hidden');
      act.onclick = function() { actionFn(); act.classList.add('hidden'); };
    } else {
      act.classList.add('hidden');
      act.onclick = null;
    }
  }
  t.classList.remove('hidden');
  if (toastTimer) clearTimeout(toastTimer);
  toastTimer = setTimeout(function() { t.classList.add('hidden'); }, actionLabel ? 8000 : 3200);
}
function showUndoToast(msg, undoFn) {
  undoStack = undoFn;
  showToast(msg, 'info', 'Desfazer', function() {
    if (undoStack) { undoStack(); undoStack = null; showToast('Ação desfeita'); }
  });
}
function toggleMobileNav(force) {
  var el = document.getElementById('mobile-nav');
  if (!el) return;
  if (force === false) el.classList.remove('open');
  else if (force === true) el.classList.add('open');
  else el.classList.toggle('open');
}
function toggleNotifPanel() {
  var p = document.getElementById('notif-panel');
  if (!p) return;
  p.classList.toggle('hidden');
  if (!p.classList.contains('hidden')) renderNotifications();
}
function renderNotifications() {
  var list = document.getElementById('notif-list');
  var badge = document.getElementById('notif-badge');
  if (!list) return;
  var items = [];
  if (typeof isTaskOverdue === 'function') {
    (state.checklistTasks || []).filter(function(t){ return isTaskOverdue(t); }).slice(0, 8).forEach(function(t) {
      var c = state.companies.find(function(x){ return x.id === t.companyId; });
      items.push({ type: 'atraso', text: t.title + (c ? ' · ' + c.name : ''), sub: 'Venceu em ' + formatDate(t.due), go: function(){ switchTab('checklist'); } });
    });
  }
  var today = (typeof isoToday === 'function') ? isoToday() : new Date().toISOString().slice(0,10);
  var tomorrow = (typeof addDaysIso === 'function') ? addDaysIso(today, 1) : today;
  (state.checklistTasks || []).filter(function(t){ return t.status !== 'Concluída' && (t.due === today || t.due === tomorrow); }).slice(0, 6).forEach(function(t) {
    items.push({ type: 'hoje', text: t.title, sub: t.due === today ? 'Vence hoje' : 'Vence amanhã', go: function(){ switchTab('checklist'); } });
  });
  if (state.settings && !state.settings.lastBackupAt) {
    items.push({ type: 'backup', text: 'Backup ainda não exportado', sub: 'Proteja seus dados', go: function(){ exportData(); } });
  }
  if (badge) {
    if (items.length) { badge.textContent = String(items.length); badge.classList.remove('hidden'); }
    else badge.classList.add('hidden');
  }
  if (!items.length) {
    list.innerHTML = '<div class="px-4 py-8 text-center text-slate-400 text-sm">Nenhuma notificação</div>';
    return;
  }
  list.innerHTML = items.map(function(it, i) {
    var color = it.type === 'atraso' ? 'text-red-500' : it.type === 'backup' ? 'text-amber-500' : 'text-blue-500';
    return '<button type="button" class="notif-item w-full text-left px-4 py-3 hover:bg-slate-50" data-n="' + i + '">' +
      '<p class="font-medium text-slate-800 text-sm"><i class="fas fa-circle text-[8px] ' + color + ' mr-2"></i>' + esc(it.text) + '</p>' +
      '<p class="text-xs text-slate-400 mt-0.5 ml-4">' + esc(it.sub) + '</p></button>';
  }).join('');
  list.querySelectorAll('button').forEach(function(btn, i) {
    btn.onclick = function() { items[i].go(); document.getElementById('notif-panel').classList.add('hidden'); };
  });
}
var onboardStep = 0;
function shouldShowOnboarding() {
  if (localStorage.getItem('rh_onboard_done') === '1') return false;
  if ((state.companies || []).length > 0) return false;
  return true;
}
function openOnboarding() {
  onboardStep = 0;
  var el = document.getElementById('onboarding-modal');
  if (!el) return;
  el.classList.remove('hidden'); el.style.display = '';
  renderOnboardStep();
}
function closeOnboarding() {
  var el = document.getElementById('onboarding-modal');
  if (!el) return;
  el.classList.add('hidden'); el.style.display = 'none';
}
function skipOnboarding() {
  localStorage.setItem('rh_onboard_done', '1');
  closeOnboarding();
}
function finishOnboardingGoChecklist() {
  localStorage.setItem('rh_onboard_done', '1');
  closeOnboarding();
  switchTab('checklist');
  if (typeof autoGenerateCurrentChecklist === 'function') autoGenerateCurrentChecklist(false);
}
function renderOnboardStep() {
  var titles = ['Bem-vindo ao painel RH', '1 · Empresa', '2 · Funcionários', '3 · Checklist'];
  var t = document.getElementById('onboard-title');
  if (t) t.textContent = titles[onboardStep] || '';
  for (var i = 0; i < 4; i++) {
    var s = document.getElementById('onboard-step-' + i);
    if (s) s.classList.toggle('active', i === onboardStep);
  }
  var dots = document.getElementById('onboard-dots');
  if (dots) {
    dots.innerHTML = [0,1,2,3].map(function(i) {
      return '<span class="h-1.5 flex-1 rounded-full ' + (i <= onboardStep ? 'bg-blue-600' : 'bg-slate-200') + '"></span>';
    }).join('');
  }
  var prev = document.getElementById('onboard-prev');
  var next = document.getElementById('onboard-next');
  if (prev) prev.classList.toggle('hidden', onboardStep === 0);
  if (next) next.textContent = onboardStep >= 3 ? 'Concluir' : 'Continuar';
}
function onboardNext() {
  if (onboardStep >= 3) { skipOnboarding(); showToast('Você já pode usar o painel'); return; }
  onboardStep++;
  renderOnboardStep();
}
function onboardPrev() {
  if (onboardStep <= 0) return;
  onboardStep--;
  renderOnboardStep();
}
function closeTopModal() {
  ['company-modal','employee-modal','benefit-modal','payroll-modal','vacation-modal','checklist-task-modal','task-template-modal','user-modal','benefit-types-modal','onboarding-modal'].forEach(function(id) {
    var el = document.getElementById(id);
    if (!el || el.classList.contains('hidden')) return;
    el.classList.add('hidden');
    el.style.display = 'none';
  });
  if (typeof hideGlobalSearch === 'function') hideGlobalSearch();
  var np = document.getElementById('notif-panel');
  if (np) np.classList.add('hidden');
}
function shortcutNew() {
  if (typeof canWrite === 'function' && !canWrite()) return;
  var sec = document.querySelector('.tab-section:not(.hidden)');
  if (!sec) return;
  var id = sec.id || '';
  if (id.indexOf('empresas') >= 0) openCompanyModal();
  else if (id.indexOf('funcionarios') >= 0) openEmployeeModal();
  else if (id.indexOf('checklist') >= 0) openChecklistTaskModal();
  else if (id.indexOf('ferias') >= 0) openVacationModal();
  else if (id.indexOf('admin') >= 0) openUserModal();
}

function esc(s) {
  if (!s) return '';
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}
function formatCurrency(v) { return new Intl.NumberFormat('pt-BR',{style:'currency',currency:'BRL'}).format(v||0); }
function formatDate(iso) {
  if (!iso) return '—';
  var p = iso.split('-');
  return p[2] + '/' + p[1] + '/' + p[0];
}
function formatDateTime(iso) {
  if (!iso) return '—';
  try {
    var d = new Date(iso);
    return d.toLocaleString('pt-BR', { day:'2-digit', month:'2-digit', year:'numeric', hour:'2-digit', minute:'2-digit' });
  } catch(e) { return iso; }
}

var titles = {
  resumo: ['Resumo', 'Visão consolidada dos dados'],
  empresas: ['Empresas', 'Cadastro de empresas'],
  funcionarios: ['Funcionários', 'Gerencie o cadastro de colaboradores'],
  beneficios: ['Benefícios', 'Controle de vales e benefícios'],
  folha: ['Folha de Pagamento', 'Checklist de envio mensal por empresa'],
  checklist: ['Checklist RH', 'Tarefas recorrentes: folha, VT, VR e outras'],
  ferias: ['Férias', 'Calendário de férias por empresa'],
  admin: ['Administração', 'Usuário, permissões e backup']
};

function switchTab(tab) {
  document.querySelectorAll('.tab-section').forEach(function(s) { s.classList.add('hidden'); });
  document.querySelectorAll('.nav-btn').forEach(function(b) { b.classList.remove('active'); });
  document.getElementById('section-' + tab).classList.remove('hidden');
  var btn = document.querySelector('[data-tab="' + tab + '"]');
  if (btn) btn.classList.add('active');
  document.getElementById('page-title').textContent = titles[tab][0];
  document.getElementById('page-subtitle').textContent = titles[tab][1];
  if (tab === 'empresas') renderCompanies();
  if (tab === 'funcionarios') renderEmployees();
  if (tab === 'checklist') renderChecklist();
  if (tab === 'ferias') renderVacations();
  if (tab === 'resumo') renderSummary();
  if (tab === 'admin') renderAdmin();
  hideGlobalSearch();
}
function toggleCompact() {
  state.settings.compact = !state.settings.compact;
  document.body.classList.toggle('compact', state.settings.compact);
  saveState();
  showToast(state.settings.compact ? 'Modo compacto ativado' : 'Modo compacto desativado');
}

/* COMPANIES */
function openCompanyModal(id) {
  if (!requireWrite()) return;
  document.getElementById('company-form').reset();
  document.getElementById('company-id').value = '';
  document.getElementById('company-modal-title').textContent = 'Nova Empresa';
  if (id) {
    var c = state.companies.find(function(x) { return x.id === id; });
    if (c) {
      document.getElementById('company-id').value = c.id;
      document.getElementById('company-name').value = c.name;
      document.getElementById('company-cnpj').value = c.cnpj || '';
      document.getElementById('company-contact').value = c.contact || '';
      document.getElementById('company-status').value = c.status || 'Ativa';
      document.getElementById('company-notes').value = c.notes || '';
      document.getElementById('company-modal-title').textContent = 'Editar Empresa';
    }
  }
  var el = document.getElementById('company-modal'); el.classList.remove('hidden'); el.style.display = '';
}
function closeCompanyModal() { var el = document.getElementById('company-modal'); el.classList.add('hidden'); el.style.display = 'none'; }
function saveCompany(e) {
  e.preventDefault();
  var id = document.getElementById('company-id').value;
  var data = {
    name: document.getElementById('company-name').value.trim(),
    cnpj: document.getElementById('company-cnpj').value.trim(),
    contact: document.getElementById('company-contact').value.trim(),
    status: document.getElementById('company-status').value,
    notes: document.getElementById('company-notes').value.trim()
  };
  if (id) {
    var idx = state.companies.findIndex(function(x) { return x.id === id; });
    if (idx >= 0) state.companies[idx] = Object.assign({}, state.companies[idx], data);
    logAudit('Empresa atualizada', ''); showToast('Empresa atualizada');
  } else {
    state.companies.push(Object.assign({ id: generateId(), createdAt: new Date().toISOString() }, data));
    logAudit('Empresa criada', ''); showToast('Empresa cadastrada');
  }
  saveState(); closeCompanyModal(); renderCompanies(); populateCompanySelects();
}
function deleteCompany(id) {
  if (typeof requireWrite === 'function' && !requireWrite()) return;
  if (!confirm('Excluir esta empresa? Funcionários vinculados ficarão sem empresa.')) return;
  var company = state.companies.find(function(x){ return x.id === id; });
  if (!company) return;
  var empLinks = state.employees.filter(function(e){ return e.companyId === id; }).map(function(e){ return e.id; });
  state.companies = state.companies.filter(function(x) { return x.id !== id; });
  state.employees.forEach(function(e) { if (e.companyId === id) e.companyId = ''; });
  saveState(); renderCompanies(); populateCompanySelects(); renderSummary();
  logAudit('Empresa excluída', company.name || '');
  showUndoToast('Empresa excluída', function() {
    state.companies.push(company);
    state.employees.forEach(function(e) { if (empLinks.indexOf(e.id) >= 0) e.companyId = id; });
    saveState(); renderCompanies(); populateCompanySelects(); renderSummary();
  });
}
function renderCompanies() {
  var q = ((document.getElementById('search-company') || {}).value || '').toLowerCase();
  var list = state.companies;
  if (q) list = list.filter(function(c) {
    return c.name.toLowerCase().indexOf(q) >= 0 || (c.cnpj || '').indexOf(q) >= 0;
  });
  var tbody = document.getElementById('companies-table-body');
  var empty = document.getElementById('companies-empty');
  if (list.length === 0) { tbody.innerHTML = ''; empty.classList.remove('hidden'); return; }
  empty.classList.add('hidden');
  tbody.innerHTML = list.map(function(c) {
    var sc = c.status === 'Ativa' ? 'bg-emerald-50 text-emerald-700' : 'bg-slate-100 text-slate-600';
    return '<tr class="table-row border-b border-slate-100">' +
      '<td class="px-4 py-3 font-medium text-slate-800">' + esc(c.name) + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(c.cnpj || '—') + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(c.contact || '—') + '</td>' +
      '<td class="px-4 py-3"><span class="status-badge ' + sc + '">' + c.status + '</span></td>' +
      '<td class="px-4 py-3 text-right space-x-1">' +
        '<button type="button" onclick="openCompanyModal(\'' + c.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
        '<button type="button" onclick="deleteCompany(\'' + c.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
      '</td></tr>';
  }).join('');
}

/* EMPLOYEES */
function openEmployeeModal(id) {
  if (!requireWrite()) return;
  document.getElementById('employee-form').reset();
  document.getElementById('employee-id').value = '';
  document.getElementById('employee-modal-title').textContent = 'Novo Funcionário';
  populateCompanySelects();
  if (id) {
    var emp = state.employees.find(function(e) { return e.id === id; });
    if (emp) {
      document.getElementById('employee-id').value = emp.id;
      document.getElementById('employee-name').value = emp.name;
      document.getElementById('employee-company').value = emp.companyId || '';
      document.getElementById('employee-role').value = emp.role || '';
      document.getElementById('employee-dept').value = emp.dept || '';
      document.getElementById('employee-admission').value = emp.admission || '';
      document.getElementById('employee-status').value = emp.status || 'Ativo';
      document.getElementById('employee-modal-title').textContent = 'Editar Funcionário';
    }
  }
  var el = document.getElementById('employee-modal'); el.classList.remove('hidden'); el.style.display = '';
}
function closeEmployeeModal() { var el = document.getElementById('employee-modal'); el.classList.add('hidden'); el.style.display = 'none'; }
function saveEmployee(e) {
  e.preventDefault();
  var id = document.getElementById('employee-id').value;
  var data = {
    name: document.getElementById('employee-name').value.trim(),
    companyId: document.getElementById('employee-company').value,
    role: document.getElementById('employee-role').value.trim(),
    dept: document.getElementById('employee-dept').value.trim(),
    admission: document.getElementById('employee-admission').value,
    status: document.getElementById('employee-status').value
  };
  if (id) {
    var idx = state.employees.findIndex(function(e) { return e.id === id; });
    if (idx >= 0) state.employees[idx] = Object.assign({}, state.employees[idx], data);
    logAudit('Funcionário atualizado', ''); showToast('Funcionário atualizado');
  } else {
    state.employees.push(Object.assign({ id: generateId(), createdAt: new Date().toISOString() }, data));
    logAudit('Funcionário criado', ''); showToast('Funcionário cadastrado');
  }
  saveState(); closeEmployeeModal(); renderEmployees(); populateEmployeeSelects();
}
function deleteEmployee(id) {
  if (typeof requireWrite === 'function' && !requireWrite()) return;
  if (!confirm('Excluir este funcionário e benefícios vinculados?')) return;
  var emp = state.employees.find(function(e){ return e.id === id; });
  if (!emp) return;
  var bens = state.benefits.filter(function(b){ return b.employeeId === id; });
  state.employees = state.employees.filter(function(e) { return e.id !== id; });
  state.benefits = state.benefits.filter(function(b) { return b.employeeId !== id; });
  saveState(); renderEmployees(); populateEmployeeSelects(); renderSummary();
  logAudit('Funcionário excluído', emp.name || '');
  showUndoToast('Funcionário excluído', function() {
    state.employees.push(emp);
    state.benefits = state.benefits.concat(bens);
    saveState(); renderEmployees(); populateEmployeeSelects(); renderSummary();
  });
}
function renderEmployees() {
  var q = ((document.getElementById('search-employee') || {}).value || '').toLowerCase();
  var companyFilter = (document.getElementById('filter-employee-company') || {}).value || '';
  var statusFilter = (document.getElementById('filter-employee-status') || {}).value || '';
  var list = state.employees.slice();
  if (companyFilter === '__none__') {
    list = list.filter(function(e) { return !e.companyId; });
  } else if (companyFilter) {
    list = list.filter(function(e) { return e.companyId === companyFilter; });
  }
  if (statusFilter) {
    list = list.filter(function(e) { return e.status === statusFilter; });
  }
  if (q) list = list.filter(function(e) {
    return e.name.toLowerCase().indexOf(q) >= 0 || (e.role||'').toLowerCase().indexOf(q) >= 0 || (e.dept||'').toLowerCase().indexOf(q) >= 0;
  });
  var empty = document.getElementById('employees-empty');
  var container = document.getElementById('employees-by-company');
  if (!list.length) {
    container.innerHTML = '';
    empty.classList.remove('hidden');
    return;
  }
  empty.classList.add('hidden');
  var groups = {};
  var order = [];
  list.forEach(function(emp) {
    var key = emp.companyId || '__none__';
    if (!groups[key]) { groups[key] = []; order.push(key); }
    groups[key].push(emp);
  });
  order.sort(function(a, b) {
    if (a === '__none__') return 1;
    if (b === '__none__') return -1;
    var ca = state.companies.find(function(c){ return c.id === a; });
    var cb = state.companies.find(function(c){ return c.id === b; });
    return ((ca && ca.name) || '').localeCompare((cb && cb.name) || '', 'pt-BR');
  });
  container.innerHTML = order.map(function(key) {
    var company = key === '__none__' ? null : state.companies.find(function(c){ return c.id === key; });
    var title = company ? company.name : 'Sem empresa';
    var subtitle = company && company.cnpj ? company.cnpj : (key === '__none__' ? 'Funcionários sem vínculo' : '');
    var rows = groups[key].map(function(emp) {
      var sc = emp.status === 'Ativo' ? 'bg-emerald-50 text-emerald-700' : emp.status === 'Inativo' ? 'bg-slate-100 text-slate-600' : 'bg-amber-50 text-amber-700';
      return '<tr class="table-row border-b border-slate-100">' +
        '<td class="px-4 py-3 font-medium text-slate-800">' + esc(emp.name) + '</td>' +
        '<td class="px-4 py-3 text-slate-600">' + esc(emp.role || '—') + '</td>' +
        '<td class="px-4 py-3 text-slate-600">' + esc(emp.dept || '—') + '</td>' +
        '<td class="px-4 py-3"><span class="status-badge ' + sc + '">' + emp.status + '</span></td>' +
        '<td class="px-4 py-3 text-right space-x-1">' +
          '<button type="button" onclick="openEmployeeModal(\'' + emp.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
          '<button type="button" onclick="deleteEmployee(\'' + emp.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
        '</td></tr>';
    }).join('');
    return '<div class="card overflow-hidden">' +
      '<div class="px-5 py-3 border-b border-slate-100 bg-slate-50/80 flex items-center justify-between gap-3">' +
        '<div class="min-w-0">' +
          '<h3 class="font-semibold text-slate-800 text-sm truncate"><i class="fas fa-building text-slate-400 mr-2"></i>' + esc(title) + '</h3>' +
          (subtitle ? '<p class="text-[11px] text-slate-400 mt-0.5">' + esc(subtitle) + '</p>' : '') +
        '</div>' +
        '<span class="text-xs font-semibold bg-white border border-slate-200 text-slate-600 px-2.5 py-1 rounded-full shrink-0">' + groups[key].length + ' func.</span>' +
      '</div>' +
      '<div class="overflow-x-auto"><table class="w-full text-sm">' +
        '<thead><tr class="border-b border-slate-100 text-left">' +
          '<th class="px-4 py-2.5 font-semibold text-slate-500 text-xs uppercase tracking-wider">Nome</th>' +
          '<th class="px-4 py-2.5 font-semibold text-slate-500 text-xs uppercase tracking-wider">Cargo</th>' +
          '<th class="px-4 py-2.5 font-semibold text-slate-500 text-xs uppercase tracking-wider">Departamento</th>' +
          '<th class="px-4 py-2.5 font-semibold text-slate-500 text-xs uppercase tracking-wider">Status</th>' +
          '<th class="px-4 py-2.5 font-semibold text-slate-500 text-xs uppercase tracking-wider text-right">Ações</th>' +
        '</tr></thead><tbody>' + rows + '</tbody></table></div></div>';
  }).join('');
}

/* BENEFITS */
function openBenefitModal(id) {
  document.getElementById('benefit-form').reset();
  document.getElementById('benefit-id').value = '';
  document.getElementById('benefit-modal-title').textContent = 'Novo Benefício';
  populateEmployeeSelects();
  if (id) {
    var ben = state.benefits.find(function(b) { return b.id === id; });
    if (ben) {
      document.getElementById('benefit-id').value = ben.id;
      document.getElementById('benefit-employee').value = ben.employeeId;
      document.getElementById('benefit-type').value = ben.type;
      document.getElementById('benefit-value').value = ben.value;
      document.getElementById('benefit-frequency').value = ben.frequency || 'Mensal';
      document.getElementById('benefit-status').value = ben.status || 'Ativo';
      document.getElementById('benefit-start').value = ben.start || '';
      document.getElementById('benefit-notes').value = ben.notes || '';
      document.getElementById('benefit-modal-title').textContent = 'Editar Benefício';
    }
  }
  var el = document.getElementById('benefit-modal'); el.classList.remove('hidden'); el.style.display = '';
}
function closeBenefitModal() { var el = document.getElementById('benefit-modal'); el.classList.add('hidden'); el.style.display = 'none'; }
function saveBenefit(e) {
  e.preventDefault();
  var id = document.getElementById('benefit-id').value;
  var data = {
    employeeId: document.getElementById('benefit-employee').value,
    type: document.getElementById('benefit-type').value,
    value: parseFloat(document.getElementById('benefit-value').value) || 0,
    frequency: document.getElementById('benefit-frequency').value,
    status: document.getElementById('benefit-status').value,
    start: document.getElementById('benefit-start').value,
    notes: document.getElementById('benefit-notes').value.trim()
  };
  if (id) {
    var idx = state.benefits.findIndex(function(b) { return b.id === id; });
    if (idx >= 0) state.benefits[idx] = Object.assign({}, state.benefits[idx], data);
    showToast('Benefício atualizado');
  } else {
    state.benefits.push(Object.assign({ id: generateId(), createdAt: new Date().toISOString() }, data));
    showToast('Benefício cadastrado');
  }
  saveState(); closeBenefitModal(); renderBenefits();
}
function deleteBenefit(id) {
  if (!confirm('Excluir este benefício?')) return;
  state.benefits = state.benefits.filter(function(b) { return b.id !== id; });
  saveState(); renderBenefits(); showToast('Benefício excluído');
}
function renderBenefits() {
  if (!document.getElementById('benefits-table-body')) return;
  var companyF = document.getElementById('filter-benefit-company').value;
  var empF = document.getElementById('filter-benefit-employee').value;
  var typeF = document.getElementById('filter-benefit-type').value;
  var statusF = document.getElementById('filter-benefit-status').value;
  var list = state.benefits.slice();
  if (companyF) {
    list = list.filter(function(b) {
      var emp = state.employees.find(function(e) { return e.id === b.employeeId; });
      return emp && emp.companyId === companyF;
    });
  }
  if (empF) list = list.filter(function(b) { return b.employeeId === empF; });
  if (typeF) list = list.filter(function(b) { return b.type === typeF; });
  if (statusF) list = list.filter(function(b) { return b.status === statusF; });
  var tbody = document.getElementById('benefits-table-body');
  var empty = document.getElementById('benefits-empty');
  if (list.length === 0) { tbody.innerHTML = ''; empty.classList.remove('hidden'); return; }
  empty.classList.add('hidden');
  tbody.innerHTML = list.map(function(ben) {
    var emp = state.employees.find(function(e) { return e.id === ben.employeeId; });
    var company = emp ? state.companies.find(function(c) { return c.id === emp.companyId; }) : null;
    var sc = ben.status === 'Ativo' ? 'bg-emerald-50 text-emerald-700' : ben.status === 'Inativo' ? 'bg-slate-100 text-slate-600' : 'bg-amber-50 text-amber-700';
    return '<tr class="table-row border-b border-slate-100">' +
      '<td class="px-4 py-3 font-medium text-slate-800">' + esc(emp ? emp.name : '—') + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(company ? company.name : '—') + '</td>' +
      '<td class="px-4 py-3 text-slate-700">' + esc(ben.type) + '</td>' +
      '<td class="px-4 py-3 font-semibold text-slate-800">' + formatCurrency(ben.value) + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(ben.frequency || 'Mensal') + '</td>' +
      '<td class="px-4 py-3"><span class="status-badge ' + sc + '">' + ben.status + '</span></td>' +
      '<td class="px-4 py-3 text-right space-x-1">' +
        '<button type="button" onclick="openBenefitModal(\'' + ben.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
        '<button type="button" onclick="deleteBenefit(\'' + ben.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
      '</td></tr>';
  }).join('');
}

/* PAYROLL */
var MONTHS = ['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
function getPayrollKey(companyId, y, m) { return companyId + '|' + y + '-' + String(m).padStart(2, '0'); }
function companyBenefitsTotal(companyId) {
  return state.benefits.filter(function(b) {
    if (b.status !== 'Ativo') return false;
    var emp = state.employees.find(function(e) { return e.id === b.employeeId; });
    return emp && emp.companyId === companyId && emp.status === 'Ativo';
  }).reduce(function(s, b) { return s + (b.value || 0); }, 0);
}
function isLate(year, month, status) {
  if (status !== 'Pendente') return false;
  var day = getLateDay();
  return new Date() > new Date(year, month - 1, day, 23, 59, 59);
}
function checklistSummary(chk) {
  chk = chk || {};
  var items = ['vt','vr','va','saude','odonto','outros'];
  var done = items.filter(function(k) { return chk[k]; });
  if (done.length === 0) return '<span class="text-slate-400">—</span>';
  return '<span class="text-xs text-slate-600">' + done.length + '/6</span>';
}
function openPayrollModal(companyId, year, month) {
  var key = getPayrollKey(companyId, year, month);
  var data = state.payroll[key] || { status: 'Pendente', date: '', responsible: '', notes: '', checklist: {}, history: [] };
  var company = state.companies.find(function(c) { return c.id === companyId; });
  document.getElementById('payroll-key').value = key;
  document.getElementById('payroll-company-name').value = company ? company.name : '—';
  document.getElementById('payroll-period').value = MONTHS[month - 1] + ' / ' + year;
  document.getElementById('payroll-status').value = data.status || 'Pendente';
  document.getElementById('payroll-date').value = data.date || '';
  document.getElementById('payroll-responsible').value = data.responsible || state.settings.lastResponsible || '';
  document.getElementById('payroll-notes').value = data.notes || '';
  var chk = data.checklist || {};
  document.getElementById('chk-vt').checked = !!chk.vt;
  document.getElementById('chk-vr').checked = !!chk.vr;
  document.getElementById('chk-va').checked = !!chk.va;
  document.getElementById('chk-saude').checked = !!chk.saude;
  document.getElementById('chk-odonto').checked = !!chk.odonto;
  document.getElementById('chk-outros').checked = !!chk.outros;
  document.getElementById('payroll-modal-title').textContent = 'Folha — ' + (company ? company.name : '') + ' · ' + MONTHS[month - 1] + ' ' + year;
  var hist = (data.history || []).slice().reverse();
  var histEl = document.getElementById('payroll-history');
  if (hist.length === 0) histEl.innerHTML = '<p class="text-slate-400">Nenhuma alteração registrada</p>';
  else histEl.innerHTML = hist.map(function(h) {
    return '<div><span class="font-medium text-slate-600">' + esc(h.user) + '</span> · ' + formatDateTime(h.at) +
      ' · <span class="text-slate-700">' + esc(h.from || '—') + ' → ' + esc(h.to) + '</span>' +
      (h.note ? ' <span class="text-slate-400">(' + esc(h.note) + ')</span>' : '') + '</div>';
  }).join('');
  var el = document.getElementById('payroll-modal'); el.classList.remove('hidden'); el.style.display = '';
}
function closePayrollModal() { var el = document.getElementById('payroll-modal'); el.classList.add('hidden'); el.style.display = 'none'; }
function savePayroll(e) {
  e.preventDefault();
  var key = document.getElementById('payroll-key').value;
  var prev = state.payroll[key] || { status: 'Pendente', history: [] };
  var newStatus = document.getElementById('payroll-status').value;
  var responsible = document.getElementById('payroll-responsible').value.trim();
  var checklist = {
    vt: document.getElementById('chk-vt').checked,
    vr: document.getElementById('chk-vr').checked,
    va: document.getElementById('chk-va').checked,
    saude: document.getElementById('chk-saude').checked,
    odonto: document.getElementById('chk-odonto').checked,
    outros: document.getElementById('chk-outros').checked
  };
  var history = (prev.history || []).slice();
  if (prev.status !== newStatus) {
    history.push({ at: new Date().toISOString(), user: CURRENT_USER, from: prev.status || 'Pendente', to: newStatus, note: responsible ? 'Resp: ' + responsible : '' });
  }
  state.payroll[key] = { status: newStatus, date: document.getElementById('payroll-date').value, responsible: responsible, notes: document.getElementById('payroll-notes').value.trim(), checklist: checklist, history: history };
  if (responsible) state.settings.lastResponsible = responsible;
  saveState(); closePayrollModal(); renderPayroll(); renderSummary(); showToast('Folha atualizada');
}
function renderPayroll() {
  if (!document.getElementById('payroll-table-body')) return;
  var year = parseInt(document.getElementById('folha-year').value) || new Date().getFullYear();
  var monthFilter = document.getElementById('folha-month').value;
  var companyFilter = document.getElementById('folha-company').value;
  var onlyPending = document.getElementById('folha-only-pending').checked;
  var tbody = document.getElementById('payroll-table-body');
  var empty = document.getElementById('payroll-empty');
  var companies = state.companies.slice();
  if (companyFilter) companies = companies.filter(function(c) { return c.id === companyFilter; });
  if (companies.length === 0) {
    tbody.innerHTML = '';
    if (empty) empty.classList.remove('hidden');
    document.getElementById('folha-summary-cards').innerHTML = '';
    return;
  }
  if (empty) empty.classList.add('hidden');
  var monthsToShow = monthFilter ? [parseInt(monthFilter)] : [1,2,3,4,5,6,7,8,9,10,11,12];
  var sent = 0, pending = 0, confirmed = 0, problem = 0, lateCount = 0;
  var rows = [];
  companies.forEach(function(company) {
    monthsToShow.forEach(function(month) {
      var key = getPayrollKey(company.id, year, month);
      var data = state.payroll[key] || { status: 'Pendente', checklist: {} };
      if (onlyPending && data.status !== 'Pendente') return;
      if (data.status === 'Enviado') sent++;
      else if (data.status === 'Confirmado') confirmed++;
      else if (data.status === 'Com Problema') problem++;
      else pending++;
      var late = isLate(year, month, data.status);
      if (late) lateCount++;
      var scMap = { 'Pendente': 'bg-slate-100 text-slate-600', 'Enviado': 'bg-blue-50 text-blue-700', 'Confirmado': 'bg-emerald-50 text-emerald-700', 'Com Problema': 'bg-red-50 text-red-700' };
      var sc = scMap[data.status] || 'bg-slate-100 text-slate-600';
      var total = companyBenefitsTotal(company.id);
      rows.push(
        '<tr class="table-row border-b border-slate-100' + (late ? ' row-late' : '') + '">' +
        '<td class="px-4 py-3 font-medium text-slate-800">' + esc(company.name) + (late ? ' <span class="status-badge bg-red-100 text-red-700 ml-1">Atraso</span>' : '') + '</td>' +
        '<td class="px-4 py-3 text-slate-700">' + MONTHS[month - 1] + '</td>' +
        '<td class="px-4 py-3"><span class="status-badge ' + sc + '">' + data.status + '</span></td>' +
        '<td class="px-4 py-3 font-medium text-slate-800">' + formatCurrency(total) + '</td>' +
        '<td class="px-4 py-3">' + checklistSummary(data.checklist) + '</td>' +
        '<td class="px-4 py-3 text-slate-600">' + (data.date ? formatDate(data.date) : '—') + '</td>' +
        '<td class="px-4 py-3 text-slate-600">' + esc(data.responsible || '—') + '</td>' +
        '<td class="px-4 py-3 text-right">' +
          '<button type="button" onclick="openPayrollModal(\'' + company.id + '\',' + year + ',' + month + ')" class="text-blue-600 hover:text-blue-800 text-xs font-semibold hover:underline">Atualizar</button>' +
        '</td></tr>'
      );
    });
  });
  tbody.innerHTML = rows.length ? rows.join('') : '<tr><td colspan="8" class="px-4 py-10 text-center text-slate-400 text-sm">Nenhum registro com os filtros atuais</td></tr>';
  document.getElementById('folha-summary-cards').innerHTML =
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Confirmados</p><p class="text-2xl font-bold text-emerald-600">' + confirmed + '</p></div>' +
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Enviados</p><p class="text-2xl font-bold text-blue-600">' + sent + '</p></div>' +
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Pendentes</p><p class="text-2xl font-bold text-slate-600">' + pending + '</p></div>' +
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Em atraso</p><p class="text-2xl font-bold text-red-600">' + lateCount + '</p></div>';
}
function exportPayrollCSV() {
  var year = parseInt(document.getElementById('folha-year').value) || new Date().getFullYear();
  var monthFilter = document.getElementById('folha-month').value;
  var companyFilter = document.getElementById('folha-company').value;
  var companies = state.companies.slice();
  if (companyFilter) companies = companies.filter(function(c) { return c.id === companyFilter; });
  var monthsToShow = monthFilter ? [parseInt(monthFilter)] : [1,2,3,4,5,6,7,8,9,10,11,12];
  var lines = ['Empresa;CNPJ;Mês;Ano;Status;Valor Benefícios;Data Envio;Responsável;Checklist;Observação'];
  companies.forEach(function(company) {
    monthsToShow.forEach(function(month) {
      var key = getPayrollKey(company.id, year, month);
      var data = state.payroll[key] || { status: 'Pendente', checklist: {} };
      var chk = data.checklist || {};
      var chkStr = ['vt','vr','va','saude','odonto','outros'].filter(function(k){return chk[k];}).join('+');
      var total = companyBenefitsTotal(company.id);
      lines.push([
        '"' + (company.name || '').replace(/"/g,'""') + '"',
        '"' + (company.cnpj || '') + '"',
        MONTHS[month-1], year, data.status,
        String(total).replace('.', ','),
        data.date ? formatDate(data.date) : '',
        '"' + (data.responsible || '') + '"',
        chkStr,
        '"' + (data.notes || '').replace(/"/g,'""') + '"'
      ].join(';'));
    });
  });
  var blob = new Blob(['\ufeff' + lines.join('\n')], { type: 'text/csv;charset=utf-8' });
  var a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'folha-' + year + (monthFilter ? '-' + String(monthFilter).padStart(2,'0') : '') + '.csv';
  a.click();
  showToast('CSV exportado');
}
function copyPreviousMonth() {
  var year = parseInt(document.getElementById('folha-year').value) || new Date().getFullYear();
  var monthFilter = document.getElementById('folha-month').value;
  if (!monthFilter) { showToast('Selecione um mês de destino para copiar', 'error'); return; }
  var month = parseInt(monthFilter);
  var prevMonth = month === 1 ? 12 : month - 1;
  var prevYear = month === 1 ? year - 1 : year;
  if (!confirm('Copiar status/checklist do mês ' + MONTHS[prevMonth-1] + '/' + prevYear + ' para ' + MONTHS[month-1] + '/' + year + '?')) return;
  var companyFilter = document.getElementById('folha-company').value;
  var companies = state.companies.slice();
  if (companyFilter) companies = companies.filter(function(c) { return c.id === companyFilter; });
  var count = 0;
  companies.forEach(function(company) {
    var srcKey = getPayrollKey(company.id, prevYear, prevMonth);
    var dstKey = getPayrollKey(company.id, year, month);
    var src = state.payroll[srcKey];
    if (!src) return;
    var prev = state.payroll[dstKey] || { history: [] };
    var history = (prev.history || []).slice();
    history.push({ at: new Date().toISOString(), user: CURRENT_USER, from: prev.status || 'Pendente', to: src.status, note: 'Copiado de ' + MONTHS[prevMonth-1] + '/' + prevYear });
    state.payroll[dstKey] = {
      status: src.status, date: '', responsible: src.responsible || state.settings.lastResponsible || '',
      notes: src.notes || '', checklist: Object.assign({}, src.checklist || {}), history: history
    };
    count++;
  });
  saveState(); renderPayroll();
  showToast(count ? (count + ' registro(s) copiado(s)') : 'Nada a copiar no mês anterior');
}

/* SUMMARY + ALERTAS RH */
function isoToday() {
  var d = new Date();
  return d.getFullYear() + '-' + String(d.getMonth()+1).padStart(2,'0') + '-' + String(d.getDate()).padStart(2,'0');
}
function addDaysIso(iso, days) {
  var d = new Date(iso + 'T12:00:00');
  d.setDate(d.getDate() + days);
  return d.getFullYear() + '-' + String(d.getMonth()+1).padStart(2,'0') + '-' + String(d.getDate()).padStart(2,'0');
}
function startOfWeekIso(iso) {
  var d = new Date(iso + 'T12:00:00');
  var day = d.getDay(); // 0 sun
  var diff = day === 0 ? -6 : 1 - day; // monday start
  d.setDate(d.getDate() + diff);
  return d.getFullYear() + '-' + String(d.getMonth()+1).padStart(2,'0') + '-' + String(d.getDate()).padStart(2,'0');
}
function employeesOnVacationOn(iso, companyId) {
  if (!state.vacations) return [];
  return state.vacations.filter(function(v) {
    if (v.status === 'Cancelada') return false;
    if (companyId && v.companyId !== companyId) return false;
    return v.start <= iso && v.end >= iso;
  });
}
function taskVacationConflicts(task) {
  var cat = (task.category || '').toUpperCase();
  if (cat !== 'VT' && cat !== 'VR' && cat !== 'VA') return [];
  if (!task.due) return [];
  return employeesOnVacationOn(task.due, task.companyId);
}

function renderSummary() {
  autoGenerateCurrentChecklist(true);
  if (!state.checklistTasks) state.checklistTasks = [];
  if (!state.vacations) state.vacations = [];
    if (!state.auditLog) state.auditLog = [];
  var today = isoToday();
  var tomorrow = addDaysIso(today, 1);
  var weekStart = startOfWeekIso(today);
  var weekEnd = addDaysIso(weekStart, 6);

  var tasksToday = state.checklistTasks.filter(function(t){ return t.due === today && t.status !== 'Concluída'; });
  var tasksTomorrow = state.checklistTasks.filter(function(t){ return t.due === tomorrow && t.status !== 'Concluída'; });
  var tasksLate = state.checklistTasks.filter(function(t){ return isTaskOverdue(t); });
  var vacWeek = state.vacations.filter(function(v) {
    if (v.status === 'Cancelada') return false;
    return v.start <= weekEnd && v.end >= weekStart;
  });
  var conflicts = state.checklistTasks.filter(function(t) {
    if (t.status === 'Concluída') return false;
    return taskVacationConflicts(t).length > 0;
  });

  // Alert boxes
  var alerts = [];
  if (tasksLate.length) {
    alerts.push('<div class="bg-red-50 border border-red-200 text-red-700 rounded-xl px-4 py-3 text-sm flex items-start gap-3"><i class="fas fa-exclamation-triangle mt-0.5"></i><div><p class="font-semibold">Tarefas atrasadas (' + tasksLate.length + ')</p><p class="text-red-600/90">' +
      tasksLate.slice(0,6).map(function(t){
        var c = state.companies.find(function(x){ return x.id === t.companyId; });
        return esc(t.title) + (c ? ' · ' + esc(c.name) : '') + ' (' + formatDate(t.due) + ')';
      }).join(' · ') + (tasksLate.length > 6 ? ' e mais…' : '') +
      '</p></div></div>');
  }
  if (tasksToday.length) {
    alerts.push('<div class="bg-amber-50 border border-amber-200 text-amber-800 rounded-xl px-4 py-3 text-sm flex items-start gap-3"><i class="fas fa-bell mt-0.5"></i><div><p class="font-semibold">Vence hoje (' + tasksToday.length + ')</p><p>' +
      tasksToday.slice(0,6).map(function(t){
        var c = state.companies.find(function(x){ return x.id === t.companyId; });
        return esc(t.title) + (c ? ' · ' + esc(c.name) : '');
      }).join(' · ') +
      '</p></div></div>');
  }
  if (tasksTomorrow.length) {
    alerts.push('<div class="bg-blue-50 border border-blue-200 text-blue-800 rounded-xl px-4 py-3 text-sm flex items-start gap-3"><i class="fas fa-calendar-day mt-0.5"></i><div><p class="font-semibold">Vence amanhã (' + tasksTomorrow.length + ')</p><p>' +
      tasksTomorrow.slice(0,6).map(function(t){
        var c = state.companies.find(function(x){ return x.id === t.companyId; });
        return esc(t.title) + (c ? ' · ' + esc(c.name) : '');
      }).join(' · ') +
      '</p></div></div>');
  }
  if (conflicts.length) {
    alerts.push('<div class="bg-violet-50 border border-violet-200 text-violet-800 rounded-xl px-4 py-3 text-sm flex items-start gap-3"><i class="fas fa-user-clock mt-0.5"></i><div><p class="font-semibold">Conflito férias × VT/VR (' + conflicts.length + ')</p><p>Há funcionários de férias no vencimento de tarefas de VT/VR/VA. Revise o checklist.</p></div></div>');
  }
  document.getElementById('alerts-box').innerHTML = alerts.join('') || '<div class="bg-emerald-50 border border-emerald-200 text-emerald-800 rounded-xl px-4 py-3 text-sm flex items-start gap-3"><i class="fas fa-check-circle mt-0.5"></i><div><p class="font-semibold">Nenhum alerta urgente</p><p>Sem tarefas atrasadas ou vencendo hoje.</p></div></div>';

  var pending = state.checklistTasks.filter(function(t){ return t.status !== 'Concluída'; }).length;
  var activeEmp = state.employees.filter(function(e){ return e.status === 'Ativo'; }).length;

  var near = tasksLate.concat(tasksToday).concat(tasksTomorrow);
  // unique by id
  var seen = {};
  near = near.filter(function(t){ if (seen[t.id]) return false; seen[t.id]=1; return true; }).slice(0, 8);
  document.getElementById('resumo-tarefas').innerHTML = near.length ? near.map(function(t){
    var c = state.companies.find(function(x){ return x.id === t.companyId; });
    var st = isTaskOverdue(t) ? 'Atrasada' : (t.due === today ? 'Hoje' : 'Amanhã');
    var sc = st === 'Atrasada' ? 'bg-red-50 text-red-700' : st === 'Hoje' ? 'bg-amber-50 text-amber-700' : 'bg-blue-50 text-blue-700';
    return '<div class="flex items-center justify-between gap-2 py-1.5 border-b border-slate-50"><div class="min-w-0"><p class="text-sm font-medium text-slate-800 truncate">' + esc(t.title) + '</p><p class="text-[11px] text-slate-400">' + esc(c ? c.name : 'Geral') + ' · ' + formatDate(t.due) + '</p></div><span class="status-badge ' + sc + '">' + st + '</span></div>';
  }).join('') : '<p class="text-sm text-slate-400">Nenhuma tarefa urgente</p>';

  var monthStart = today.slice(0, 7) + '-01';
  var yNow = parseInt(today.slice(0,4), 10);
  var mNow = parseInt(today.slice(5,7), 10);
  var monthEnd = today.slice(0, 7) + '-' + String(daysInMonth(yNow, mNow)).padStart(2,'0');
  var vacMonth = state.vacations.filter(function(v) {
    if (v.status === 'Cancelada') return false;
    return v.start <= monthEnd && v.end >= monthStart;
  });

  var feriasHtml = '';
  if (vacWeek.length) {
    feriasHtml += '<p class="text-[11px] font-semibold text-slate-500 uppercase mb-1">Esta semana</p>';
    feriasHtml += vacWeek.slice(0,5).map(function(v){
      var emp = state.employees.find(function(e){ return e.id === v.employeeId; });
      var c = state.companies.find(function(x){ return x.id === v.companyId; });
      return '<div class="flex items-center justify-between gap-2 py-1.5 border-b border-slate-50"><div class="min-w-0"><p class="text-sm font-medium text-slate-800 truncate">' + esc(emp ? emp.name : '—') + '</p><p class="text-[11px] text-slate-400">' + esc(c ? c.name : '—') + ' · ' + formatDate(v.start) + ' a ' + formatDate(v.end) + '</p></div><span class="status-badge bg-sky-50 text-sky-700">' + esc(v.status) + '</span></div>';
    }).join('');
  }
  feriasHtml += '<p class="text-[11px] font-semibold text-slate-500 uppercase mb-1 mt-3">Neste mês: ' + vacMonth.length + '</p>';
  if (!vacWeek.length && !vacMonth.length) feriasHtml = '<p class="text-sm text-slate-400">Nenhuma férias no período</p>';
  else if (!vacWeek.length) feriasHtml = '<p class="text-sm text-slate-400 mb-2">Ninguém de férias nesta semana</p>' + feriasHtml;
  document.getElementById('resumo-ferias').innerHTML = feriasHtml;

  // funcionários por empresa (ativos)
  var byCo = {};
  state.employees.filter(function(e){ return e.status === 'Ativo'; }).forEach(function(e) {
    var k = e.companyId || '__none__';
    byCo[k] = (byCo[k] || 0) + 1;
  });
  var coRows = state.companies.map(function(c) {
    return { name: c.name, n: byCo[c.id] || 0 };
  }).sort(function(a,b){ return b.n - a.n; });
  if (byCo['__none__']) coRows.push({ name: 'Sem empresa', n: byCo['__none__'] });
  var empEl = document.getElementById('resumo-empresas');
  if (empEl) {
    empEl.innerHTML = coRows.length ? coRows.map(function(r) {
      return '<div class="flex items-center justify-between py-1.5 border-b border-slate-50"><span class="text-sm text-slate-700 truncate">' + esc(r.name) + '</span><span class="text-xs font-bold bg-slate-100 text-slate-700 px-2.5 py-1 rounded-full">' + r.n + '</span></div>';
    }).join('') : '<p class="text-sm text-slate-400">Cadastre empresas e funcionários</p>';
  }

  // update card for ferias do mes
  var cards = document.getElementById('summary-cards');
  if (cards) {
    // rebuild last two metrics already set - replace ferias week card text was already set; also show month in third card label via full rebuild:
  }
  document.getElementById('summary-cards').innerHTML =
    '<div class="card p-5"><div class="flex items-center gap-3"><div class="w-11 h-11 bg-red-50 rounded-xl flex items-center justify-center"><i class="fas fa-exclamation text-red-600"></i></div><div><p class="text-[11px] text-slate-500 uppercase tracking-wide">Atrasadas</p><p class="text-2xl font-bold text-slate-800">' + tasksLate.length + '</p></div></div></div>' +
    '<div class="card p-5"><div class="flex items-center gap-3"><div class="w-11 h-11 bg-amber-50 rounded-xl flex items-center justify-center"><i class="fas fa-tasks text-amber-600"></i></div><div><p class="text-[11px] text-slate-500 uppercase tracking-wide">Pendentes</p><p class="text-2xl font-bold text-slate-800">' + pending + '</p></div></div></div>' +
    '<div class="card p-5"><div class="flex items-center gap-3"><div class="w-11 h-11 bg-sky-50 rounded-xl flex items-center justify-center"><i class="fas fa-umbrella-beach text-sky-600"></i></div><div><p class="text-[11px] text-slate-500 uppercase tracking-wide">Férias no mês</p><p class="text-2xl font-bold text-slate-800">' + vacMonth.length + '</p></div></div></div>' +
    '<div class="card p-5"><div class="flex items-center gap-3"><div class="w-11 h-11 bg-violet-50 rounded-xl flex items-center justify-center"><i class="fas fa-building text-violet-600"></i></div><div><p class="text-[11px] text-slate-500 uppercase tracking-wide">Empresas / Func. ativos</p><p class="text-2xl font-bold text-slate-800">' + state.companies.length + ' / ' + activeEmp + '</p></div></div></div>';
}



/* BENEFIT TYPES */
function ensureBenefitTypes() {
  if (!state.benefitTypes || !state.benefitTypes.length) {
    state.benefitTypes = DEFAULT_BENEFIT_TYPES.slice();
  }
}
function openBenefitTypesModal() {
  ensureBenefitTypes();
  document.getElementById('benefit-type-form').reset();
  document.getElementById('benefit-type-edit-index').value = '';
  document.getElementById('benefit-type-submit').textContent = 'Adicionar';
  renderBenefitTypesList();
  var el = document.getElementById('benefit-types-modal');
  el.classList.remove('hidden');
  el.style.display = '';
  setTimeout(function() { document.getElementById('benefit-type-input').focus(); }, 50);
}
function closeBenefitTypesModal() {
  var el = document.getElementById('benefit-types-modal');
  el.classList.add('hidden');
  el.style.display = 'none';
  populateBenefitTypeSelects();
}
function renderBenefitTypesList() {
  ensureBenefitTypes();
  var list = document.getElementById('benefit-types-list');
  if (!state.benefitTypes.length) {
    list.innerHTML = '<li class="px-4 py-6 text-center text-sm text-slate-400">Nenhum tipo cadastrado</li>';
    return;
  }
  list.innerHTML = state.benefitTypes.map(function(name, idx) {
    var used = state.benefits.some(function(b) { return b.type === name; });
    return '<li class="flex items-center justify-between gap-2 px-4 py-2.5 hover:bg-slate-50">' +
      '<span class="text-sm text-slate-800 font-medium truncate">' + esc(name) + (used ? ' <span class="text-[10px] text-slate-400 font-normal">(em uso)</span>' : '') + '</span>' +
      '<span class="flex gap-1 shrink-0">' +
        '<button type="button" onclick="editBenefitType(' + idx + ')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600" title="Editar"><i class="fas fa-pen text-xs"></i></button>' +
        '<button type="button" onclick="deleteBenefitType(' + idx + ')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600" title="Excluir"><i class="fas fa-trash text-xs"></i></button>' +
      '</span></li>';
  }).join('');
}
function editBenefitType(idx) {
  ensureBenefitTypes();
  var name = state.benefitTypes[idx];
  if (name == null) return;
  document.getElementById('benefit-type-edit-index').value = String(idx);
  document.getElementById('benefit-type-input').value = name;
  document.getElementById('benefit-type-submit').textContent = 'Salvar';
  document.getElementById('benefit-type-input').focus();
}
function saveBenefitType(e) {
  e.preventDefault();
  ensureBenefitTypes();
  var name = document.getElementById('benefit-type-input').value.trim();
  if (!name) return;
  var editIdx = document.getElementById('benefit-type-edit-index').value;
  var exists = state.benefitTypes.some(function(t, i) {
    return t.toLowerCase() === name.toLowerCase() && String(i) !== String(editIdx);
  });
  if (exists) { showToast('Já existe um tipo com esse nome', 'error'); return; }
  if (editIdx !== '') {
    var idx = parseInt(editIdx, 10);
    var oldName = state.benefitTypes[idx];
    state.benefitTypes[idx] = name;
    // rename in existing benefits
    state.benefits.forEach(function(b) {
      if (b.type === oldName) b.type = name;
    });
    showToast('Tipo atualizado');
  } else {
    state.benefitTypes.push(name);
    showToast('Tipo adicionado');
  }
  saveState();
  document.getElementById('benefit-type-form').reset();
  document.getElementById('benefit-type-edit-index').value = '';
  document.getElementById('benefit-type-submit').textContent = 'Adicionar';
  renderBenefitTypesList();
  populateBenefitTypeSelects();
  renderBenefits();
  renderSummary();
}
function deleteBenefitType(idx) {
  ensureBenefitTypes();
  var name = state.benefitTypes[idx];
  if (name == null) return;
  var used = state.benefits.filter(function(b) { return b.type === name; }).length;
  var msg = used
    ? ('O tipo "' + name + '" está em ' + used + ' benefício(s). Excluir mesmo assim? Os benefícios manterão o nome antigo.')
    : ('Excluir o tipo "' + name + '"?');
  if (!confirm(msg)) return;
  state.benefitTypes.splice(idx, 1);
  saveState();
  renderBenefitTypesList();
  populateBenefitTypeSelects();
  showToast('Tipo excluído');
}
function populateBenefitTypeSelects() {
  if (!document.getElementById('filter-benefit-type') && !document.getElementById('benefit-type')) return;
  ensureBenefitTypes();
  var filter = document.getElementById('filter-benefit-type');
  var formSel = document.getElementById('benefit-type');
  if (filter) {
    var cur = filter.value;
    filter.innerHTML = '<option value="">Todos os tipos</option>';
    state.benefitTypes.forEach(function(t) {
      filter.innerHTML += '<option value="' + esc(t) + '">' + esc(t) + '</option>';
    });
    if (cur && state.benefitTypes.indexOf(cur) >= 0) filter.value = cur;
  }
  if (formSel) {
    var cur2 = formSel.value;
    formSel.innerHTML = '';
    if (!state.benefitTypes.length) {
      formSel.innerHTML = '<option value="">Cadastre um tipo primeiro</option>';
    } else {
      state.benefitTypes.forEach(function(t) {
        formSel.innerHTML += '<option value="' + esc(t) + '">' + esc(t) + '</option>';
      });
      if (cur2 && state.benefitTypes.indexOf(cur2) >= 0) formSel.value = cur2;
    }
  }
}


/* ===== CHECKLIST RH ===== */
function ensureTaskTemplates() {
  if (!state.taskTemplates || !state.taskTemplates.length) {
    state.taskTemplates = DEFAULT_TASK_TEMPLATES.map(function(t){ return Object.assign({}, t); });
  }
}
function openTaskTemplateModal() {
  if (!requireWrite()) return;
  ensureTaskTemplates();
  resetTaskTemplateForm();
  renderTaskTemplateList();
  var el = document.getElementById('task-template-modal');
  el.classList.remove('hidden'); el.style.display = '';
}
function closeTaskTemplateModal() {
  var el = document.getElementById('task-template-modal');
  el.classList.add('hidden'); el.style.display = 'none';
}
function resetTaskTemplateForm() {
  document.getElementById('task-template-form').reset();
  document.getElementById('task-template-id').value = '';
  document.getElementById('task-template-day').value = '15';
}
function renderTaskTemplateList() {
  ensureTaskTemplates();
  var list = document.getElementById('task-template-list');
  if (!state.taskTemplates.length) {
    list.innerHTML = '<li class="px-4 py-6 text-center text-sm text-slate-400">Nenhum modelo</li>';
    return;
  }
  list.innerHTML = state.taskTemplates.map(function(t) {
    return '<li class="flex items-center justify-between gap-2 px-4 py-2.5 hover:bg-slate-50">' +
      '<div class="min-w-0"><p class="text-sm font-medium text-slate-800 truncate">' + esc(t.title) + '</p>' +
      '<p class="text-[11px] text-slate-400">Dia ' + t.day + ' · ' + esc(t.category) + '</p></div>' +
      '<span class="flex gap-1 shrink-0">' +
      '<button type="button" onclick="editTaskTemplate(\'' + t.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
      '<button type="button" onclick="deleteTaskTemplate(\'' + t.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
      '</span></li>';
  }).join('');
}
function editTaskTemplate(id) {
  var t = state.taskTemplates.find(function(x){ return x.id === id; });
  if (!t) return;
  document.getElementById('task-template-id').value = t.id;
  document.getElementById('task-template-title').value = t.title;
  document.getElementById('task-template-day').value = t.day;
  document.getElementById('task-template-category').value = t.category || 'Outros';
}
function saveTaskTemplate(e) {
  e.preventDefault();
  ensureTaskTemplates();
  var id = document.getElementById('task-template-id').value;
  var data = {
    title: document.getElementById('task-template-title').value.trim(),
    day: Math.min(31, Math.max(1, parseInt(document.getElementById('task-template-day').value, 10) || 1)),
    category: document.getElementById('task-template-category').value
  };
  if (id) {
    var idx = state.taskTemplates.findIndex(function(x){ return x.id === id; });
    if (idx >= 0) state.taskTemplates[idx] = Object.assign({}, state.taskTemplates[idx], data);
    showToast('Modelo atualizado');
  } else {
    state.taskTemplates.push(Object.assign({ id: generateId() }, data));
    showToast('Modelo criado');
  }
  saveState(); resetTaskTemplateForm(); renderTaskTemplateList();
}
function deleteTaskTemplate(id) {
  if (!confirm('Excluir este modelo?')) return;
  state.taskTemplates = state.taskTemplates.filter(function(x){ return x.id !== id; });
  saveState(); renderTaskTemplateList(); showToast('Modelo excluído');
}

function daysInMonth(y, m) { return new Date(y, m, 0).getDate(); }
function clampDay(y, m, d) { return Math.min(d, daysInMonth(y, m)); }


function autoGenerateCurrentChecklist(silent) {
  ensureTaskTemplates();
  if (!state.companies || !state.companies.length) return 0;
  if (!state.taskTemplates || !state.taskTemplates.length) return 0;
  if (!state.checklistTasks) state.checklistTasks = [];
  var yearEl = document.getElementById('check-year');
  var monthEl = document.getElementById('check-month');
  var year = yearEl && yearEl.value ? parseInt(yearEl.value, 10) : 2027;
  var month = monthEl && monthEl.value ? parseInt(monthEl.value, 10) : 1;
  // if on resumo and no year select yet, use current calendar month if >= 2027 else Jan 2027
  if (!yearEl) {
    var now = new Date();
    year = Math.max(2027, now.getFullYear());
    month = (now.getFullYear() >= 2027) ? (now.getMonth() + 1) : 1;
  }
  var created = 0;
  state.companies.forEach(function(company) {
    state.taskTemplates.forEach(function(tpl) {
      var day = clampDay(year, month, tpl.day || 1);
      var due = year + '-' + String(month).padStart(2,'0') + '-' + String(day).padStart(2,'0');
      var exists = state.checklistTasks.some(function(t) {
        return t.companyId === company.id && t.templateId === tpl.id && t.due === due;
      });
      if (exists) return;
      state.checklistTasks.push({
        id: generateId(),
        templateId: tpl.id,
        title: tpl.title,
        category: tpl.category || 'Outros',
        companyId: company.id,
        due: due,
        status: 'Pendente',
        notes: '',
        createdAt: new Date().toISOString()
      });
      created++;
    });
  });
  if (created) {
    saveState();
    if (!silent) showToast(created + ' tarefa(s) gerada(s) automaticamente');
  }
  return created;
}

function onChecklistPeriodChange() {
  autoGenerateCurrentChecklist(true);
  renderChecklist();
}
function exportChecklistCSV() {
  var year = parseInt(document.getElementById('check-year').value, 10) || 2027;
  var month = parseInt(document.getElementById('check-month').value, 10) || 1;
  var companyFilter = document.getElementById('check-company').value;
  var prefix = year + '-' + String(month).padStart(2,'0');
  var list = (state.checklistTasks || []).filter(function(t) {
    if (!t.due || t.due.indexOf(prefix) !== 0) return false;
    if (companyFilter && t.companyId !== companyFilter) return false;
    return true;
  });
  var lines = ['Tarefa;Empresa;Categoria;Vencimento;Status;Conflito Férias;Observação'];
  list.forEach(function(t) {
    var company = state.companies.find(function(c){ return c.id === t.companyId; });
    var conflicts = taskVacationConflicts(t).map(function(v) {
      var emp = state.employees.find(function(e){ return e.id === v.employeeId; });
      return emp ? emp.name : '';
    }).filter(Boolean).join(', ');
    var st = t.status === 'Concluída' ? 'Concluída' : (isTaskOverdue(t) ? 'Atrasada' : 'Pendente');
    lines.push([
      '"' + (t.title || '').replace(/"/g,'""') + '"',
      '"' + (company ? company.name : 'Geral').replace(/"/g,'""') + '"',
      t.category || '',
      t.due ? formatDate(t.due) : '',
      st,
      '"' + conflicts.replace(/"/g,'""') + '"',
      '"' + (t.notes || '').replace(/"/g,'""') + '"'
    ].join(';'));
  });
  var blob = new Blob(['\ufeff' + lines.join('\n')], { type: 'text/csv;charset=utf-8' });
  var a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'checklist-rh-' + prefix + '.csv';
  a.click();
  showToast('CSV do checklist exportado');
}

function exportVacationsCSV() {
  var year = parseInt(document.getElementById('ferias-year').value, 10) || 2027;
  var month = document.getElementById('ferias-month').value;
  var companyFilter = document.getElementById('ferias-company').value;
  var list = (state.vacations || []).filter(function(v) {
    if (companyFilter && v.companyId !== companyFilter) return false;
    if (!v.start || !v.end) return false;
    if (month) {
      var mm = String(month).padStart(2,'0');
      var startM = year + '-' + mm + '-01';
      var endM = year + '-' + mm + '-' + String(daysInMonth(year, parseInt(month,10))).padStart(2,'0');
      return v.start <= endM && v.end >= startM;
    }
    return v.start.indexOf(String(year)) === 0 || v.end.indexOf(String(year)) === 0 || (v.start < year + '-12-31' && v.end > year + '-01-01');
  });
  var lines = ['Funcionário;Empresa;Início;Fim;Dias;Status;Observação'];
  list.forEach(function(v) {
    var emp = state.employees.find(function(e){ return e.id === v.employeeId; });
    var company = state.companies.find(function(c){ return c.id === v.companyId; });
    lines.push([
      '"' + (emp ? emp.name : '').replace(/"/g,'""') + '"',
      '"' + (company ? company.name : '').replace(/"/g,'""') + '"',
      v.start ? formatDate(v.start) : '',
      v.end ? formatDate(v.end) : '',
      vacationDays(v.start, v.end),
      v.status || '',
      '"' + (v.notes || '').replace(/"/g,'""') + '"'
    ].join(';'));
  });
  var blob = new Blob(['\ufeff' + lines.join('\n')], { type: 'text/csv;charset=utf-8' });
  var a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'ferias-' + year + (month ? '-' + String(month).padStart(2,'0') : '') + '.csv';
  a.click();
  showToast('CSV de férias exportado');
}

function generateChecklistMonth() {
  ensureTaskTemplates();
  var year = parseInt(document.getElementById('check-year').value, 10) || 2027;
  var month = parseInt(document.getElementById('check-month').value, 10) || 1;
  var companyFilter = document.getElementById('check-company').value;
  var companies = companyFilter
    ? state.companies.filter(function(c){ return c.id === companyFilter; })
    : state.companies.slice();
  if (!companies.length) {
    showToast('Cadastre ao menos uma empresa', 'error');
    return;
  }
  if (!state.taskTemplates.length) {
    showToast('Crie modelos de tarefa primeiro', 'error');
    return;
  }
  var created = 0;
  companies.forEach(function(company) {
    state.taskTemplates.forEach(function(tpl) {
      var day = clampDay(year, month, tpl.day || 1);
      var due = year + '-' + String(month).padStart(2,'0') + '-' + String(day).padStart(2,'0');
      var exists = state.checklistTasks.some(function(t) {
        return t.companyId === company.id && t.templateId === tpl.id && t.due === due;
      });
      if (exists) return;
      state.checklistTasks.push({
        id: generateId(),
        templateId: tpl.id,
        title: tpl.title,
        category: tpl.category || 'Outros',
        companyId: company.id,
        due: due,
        status: 'Pendente',
        notes: '',
        createdAt: new Date().toISOString()
      });
      created++;
    });
  });
  saveState();
  renderChecklist();
  showToast(created ? (created + ' tarefa(s) gerada(s)') : 'Tarefas já existiam para este período');
}

function openChecklistTaskModal(id) {
  document.getElementById('checklist-task-form').reset();
  document.getElementById('checklist-task-id').value = '';
  document.getElementById('checklist-task-modal-title').textContent = 'Tarefa avulsa';
  populateChecklistCompanySelect();
  var y = parseInt(document.getElementById('check-year').value, 10) || 2027;
  var m = parseInt(document.getElementById('check-month').value, 10) || 1;
  document.getElementById('checklist-task-due').value = y + '-' + String(m).padStart(2,'0') + '-15';
  if (id) {
    var t = state.checklistTasks.find(function(x){ return x.id === id; });
    if (t) {
      document.getElementById('checklist-task-id').value = t.id;
      document.getElementById('checklist-task-title').value = t.title;
      document.getElementById('checklist-task-company').value = t.companyId || '';
      document.getElementById('checklist-task-category').value = t.category || 'Outros';
      document.getElementById('checklist-task-due').value = t.due || '';
      document.getElementById('checklist-task-status').value = t.status || 'Pendente';
      document.getElementById('checklist-task-notes').value = t.notes || '';
      document.getElementById('checklist-task-modal-title').textContent = 'Editar tarefa';
      var hist = (t.history || []).slice().reverse();
      var histEl = document.getElementById('checklist-task-history');
      if (histEl) {
        histEl.innerHTML = hist.length ? hist.map(function(h) {
          return '<div><span class="font-medium text-slate-600">' + esc(h.user || '—') + '</span> · ' + formatDateTime(h.at) +
            ' · <span class="text-slate-700">' + esc(h.from || '—') + ' → ' + esc(h.to) + '</span>' +
            (h.note ? ' <span class="text-slate-400">(' + esc(h.note) + ')</span>' : '') + '</div>';
        }).join('') : '<p class="text-slate-400">Nenhuma alteração registrada</p>';
      }
      pendingAttachments = (t.attachments || []).map(function(a){ return Object.assign({}, a); });
      renderAttachmentList(pendingAttachments, 'checklist-task-attachments', true);
    }
  } else {
    var histEl2 = document.getElementById('checklist-task-history');
    if (histEl2) histEl2.innerHTML = '<p class="text-slate-400">Nenhuma alteração registrada</p>';
    pendingAttachments = [];
    renderAttachmentList([], 'checklist-task-attachments', true);
  }
  var el = document.getElementById('checklist-task-modal');
  el.classList.remove('hidden'); el.style.display = '';
}
function closeChecklistTaskModal() {
  var el = document.getElementById('checklist-task-modal');
  el.classList.add('hidden'); el.style.display = 'none';
}
function saveChecklistTask(e) {
  e.preventDefault();
  var id = document.getElementById('checklist-task-id').value;
  var data = {
    title: document.getElementById('checklist-task-title').value.trim(),
    companyId: document.getElementById('checklist-task-company').value,
    category: document.getElementById('checklist-task-category').value,
    due: document.getElementById('checklist-task-due').value,
    status: document.getElementById('checklist-task-status').value,
    notes: document.getElementById('checklist-task-notes').value.trim()
  };
  data.attachments = pendingAttachments.slice();
  if (id) {
    var idx = state.checklistTasks.findIndex(function(x){ return x.id === id; });
    if (idx >= 0) {
      var prev = state.checklistTasks[idx];
      var merged = Object.assign({}, prev, data);
      if ((prev.status || 'Pendente') !== data.status) {
        pushTaskHistory(merged, prev.status || 'Pendente', data.status, 'Alterado no formulário');
        if (data.status === 'Concluída') merged.doneAt = new Date().toISOString();
      }
      state.checklistTasks[idx] = merged;
    }
    showToast('Tarefa atualizada');
  } else {
    var t = Object.assign({ id: generateId(), templateId: '', createdAt: new Date().toISOString(), history: [] }, data);
    if (data.status === 'Concluída') {
      t.doneAt = new Date().toISOString();
      pushTaskHistory(t, 'Pendente', 'Concluída', 'Criada já concluída');
    }
    state.checklistTasks.push(t);
    showToast('Tarefa criada');
  }
  pendingAttachments = [];
  saveState(); closeChecklistTaskModal(); renderChecklist(); renderSummary(); updateBanners();
}
function deleteChecklistTask(id) {
  if (typeof requireWrite === 'function' && !requireWrite()) return;
  if (!confirm('Excluir esta tarefa?')) return;
  var task = state.checklistTasks.find(function(x){ return x.id === id; });
  if (!task) return;
  state.checklistTasks = state.checklistTasks.filter(function(x){ return x.id !== id; });
  saveState(); renderChecklist(); if (typeof updateBanners === 'function') updateBanners();
  logAudit('Tarefa excluída', task.title || '');
  showUndoToast('Tarefa excluída', function() {
    state.checklistTasks.push(task);
    saveState(); renderChecklist(); if (typeof updateBanners === 'function') updateBanners();
  });
}
function pushTaskHistory(t, fromStatus, toStatus, note) {
  if (!t.history) t.history = [];
  t.history.push({
    at: new Date().toISOString(),
    user: CURRENT_USER,
    from: fromStatus || '—',
    to: toStatus,
    note: note || ''
  });
}
function toggleChecklistDone(id) {
  var t = state.checklistTasks.find(function(x){ return x.id === id; });
  if (!t) return;
  var prev = t.status || 'Pendente';
  t.status = prev === 'Concluída' ? 'Pendente' : 'Concluída';
  if (t.status === 'Concluída') t.doneAt = new Date().toISOString();
  else t.doneAt = '';
  pushTaskHistory(t, prev, t.status, t.status === 'Concluída' ? 'Marcado como concluída' : 'Reaberto');
  saveState(); renderChecklist(); renderSummary(); updateBanners();
}
function getFilteredChecklistTasks() {
  if (!state.checklistTasks) state.checklistTasks = [];
  var year = parseInt((document.getElementById('check-year') || {}).value, 10) || 2027;
  var month = parseInt((document.getElementById('check-month') || {}).value, 10) || 1;
  var companyFilter = (document.getElementById('check-company') || {}).value || '';
  var onlyPending = !!(document.getElementById('check-only-pending') || {}).checked;
  var prefix = year + '-' + String(month).padStart(2,'0');
  return state.checklistTasks.filter(function(t) {
    if (!t.due || t.due.indexOf(prefix) !== 0) return false;
    if (companyFilter && t.companyId !== companyFilter) return false;
    var st = isTaskOverdue(t) && t.status !== 'Concluída' ? 'Atrasada' : t.status;
    if (onlyPending && t.status === 'Concluída') return false;
    return true;
  });
}
function toggleSelectAllChecklist(checked) {
  document.querySelectorAll('.check-select-row').forEach(function(cb){ cb.checked = checked; });
}
function getSelectedChecklistIds() {
  return Array.prototype.map.call(document.querySelectorAll('.check-select-row:checked'), function(cb){ return cb.value; });
}
function bulkCompleteSelected() {
  var ids = getSelectedChecklistIds();
  if (!ids.length) { showToast('Selecione ao menos uma tarefa', 'error'); return; }
  var n = 0;
  ids.forEach(function(id) {
    var t = state.checklistTasks.find(function(x){ return x.id === id; });
    if (!t || t.status === 'Concluída') return;
    var prev = t.status || 'Pendente';
    t.status = 'Concluída';
    t.doneAt = new Date().toISOString();
    pushTaskHistory(t, prev, 'Concluída', 'Conclusão em massa (selecionadas)');
    n++;
  });
  saveState(); renderChecklist(); renderSummary();
  showToast(n ? (n + ' tarefa(s) concluída(s)') : 'Nada a concluir');
}
function bulkReopenSelected() {
  var ids = getSelectedChecklistIds();
  if (!ids.length) { showToast('Selecione ao menos uma tarefa', 'error'); return; }
  var n = 0;
  ids.forEach(function(id) {
    var t = state.checklistTasks.find(function(x){ return x.id === id; });
    if (!t || t.status !== 'Concluída') return;
    t.status = 'Pendente';
    t.doneAt = '';
    pushTaskHistory(t, 'Concluída', 'Pendente', 'Reabertura em massa');
    n++;
  });
  saveState(); renderChecklist(); renderSummary();
  showToast(n ? (n + ' tarefa(s) reaberta(s)') : 'Nada a reabrir');
}
function bulkCompleteCategory(category) {
  var list = getFilteredChecklistTasks().filter(function(t) {
    return t.status !== 'Concluída' && (t.category || '') === category;
  });
  if (!list.length) { showToast('Nenhuma pendente na categoria ' + category, 'error'); return; }
  if (!confirm('Concluir ' + list.length + ' tarefa(s) de ' + category + ' no filtro atual?')) return;
  list.forEach(function(t) {
    var prev = t.status || 'Pendente';
    t.status = 'Concluída';
    t.doneAt = new Date().toISOString();
    pushTaskHistory(t, prev, 'Concluída', 'Conclusão em massa (' + category + ')');
  });
  saveState(); renderChecklist(); renderSummary();
  showToast(list.length + ' tarefa(s) de ' + category + ' concluída(s)');
}
function isTaskOverdue(t) {
  if (!t.due || t.status === 'Concluída') return false;
  var today = new Date(); today.setHours(0,0,0,0);
  var due = new Date(t.due + 'T00:00:00');
  return due < today;
}
function renderChecklist() {
  if (!document.getElementById('checklist-table-body')) return;
  if (!state.checklistTasks) state.checklistTasks = [];
  autoGenerateCurrentChecklist(true);
  var year = parseInt(document.getElementById('check-year').value, 10) || 2027;
  var month = parseInt(document.getElementById('check-month').value, 10) || 1;
  var companyFilter = document.getElementById('check-company').value;
  var onlyPending = document.getElementById('check-only-pending').checked;
  var prefix = year + '-' + String(month).padStart(2,'0');
  var list = state.checklistTasks.filter(function(t) {
    if (!t.due || t.due.indexOf(prefix) !== 0) return false;
    if (companyFilter && t.companyId !== companyFilter) return false;
    var st = isTaskOverdue(t) && t.status !== 'Concluída' ? 'Atrasada' : t.status;
    if (onlyPending && st === 'Concluída') return false;
    return true;
  });
  list.sort(function(a,b){ return (a.due||'').localeCompare(b.due||'') || (a.title||'').localeCompare(b.title||''); });
  var done = 0, pending = 0, late = 0;
  list.forEach(function(t) {
    if (t.status === 'Concluída') done++;
    else if (isTaskOverdue(t)) late++;
    else pending++;
  });
  document.getElementById('checklist-summary-cards').innerHTML =
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Concluídas</p><p class="text-2xl font-bold text-emerald-600">' + done + '</p></div>' +
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Pendentes</p><p class="text-2xl font-bold text-slate-600">' + pending + '</p></div>' +
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Atrasadas</p><p class="text-2xl font-bold text-red-600">' + late + '</p></div>' +
    '<div class="card p-4"><p class="text-[11px] text-slate-500 uppercase tracking-wide mb-1">Total</p><p class="text-2xl font-bold text-blue-600">' + list.length + '</p></div>';

  var conflictTasks = list.filter(function(t){ return t.status !== 'Concluída' && taskVacationConflicts(t).length; });
  var vacAlert = document.getElementById('checklist-vacation-alert');
  if (vacAlert) {
    if (conflictTasks.length) {
      vacAlert.classList.remove('hidden');
      vacAlert.innerHTML = '<p class="font-semibold mb-1"><i class="fas fa-user-clock mr-1"></i>Conflito com férias (VT/VR/VA)</p><p>' +
        conflictTasks.slice(0, 8).map(function(t){
          var company = state.companies.find(function(c){ return c.id === t.companyId; });
          var names = taskVacationConflicts(t).map(function(v){
            var emp = state.employees.find(function(e){ return e.id === v.employeeId; });
            return emp ? emp.name : '';
          }).filter(Boolean).join(', ');
          return esc(t.title) + (company ? ' · ' + esc(company.name) : '') + (names ? ' → ' + esc(names) : '');
        }).join(' · ') + '</p>';
    } else {
      vacAlert.classList.add('hidden');
      vacAlert.innerHTML = '';
    }
  }

  var tbody = document.getElementById('checklist-table-body');
  var empty = document.getElementById('checklist-empty');
  if (!list.length) {
    tbody.innerHTML = '';
    empty.classList.remove('hidden');
    return;
  }
  empty.classList.add('hidden');
  var selAll = document.getElementById('check-select-all');
  if (selAll) selAll.checked = false;
  tbody.innerHTML = list.map(function(t) {
    var company = state.companies.find(function(c){ return c.id === t.companyId; });
    var overdue = isTaskOverdue(t);
    var st = t.status === 'Concluída' ? 'Concluída' : (overdue ? 'Atrasada' : 'Pendente');
    var sc = st === 'Concluída' ? 'bg-emerald-50 text-emerald-700' : st === 'Atrasada' ? 'bg-red-50 text-red-700' : 'bg-slate-100 text-slate-600';
    var conflicts = taskVacationConflicts(t);
    var confBadge = conflicts.length ? ' <span class="status-badge bg-amber-50 text-amber-700" title="Funcionários de férias neste vencimento">Férias</span>' : '';
    var lastHist = (t.history && t.history.length) ? t.history[t.history.length - 1] : null;
    var histTxt = lastHist
      ? (esc(lastHist.user || '') + ' · ' + formatDateTime(lastHist.at))
      : (t.doneAt ? formatDateTime(t.doneAt) : '—');
    return '<tr class="table-row border-b border-slate-100' + (overdue && t.status !== 'Concluída' ? ' row-late' : '') + '">' +
      '<td class="px-3 py-3"><input type="checkbox" class="check-select-row rounded border-slate-300 text-blue-600" value="' + t.id + '" /></td>' +
      '<td class="px-4 py-3"><label class="inline-flex items-start gap-2 cursor-pointer"><input type="checkbox" ' + (t.status==='Concluída'?'checked':'') + ' onchange="toggleChecklistDone(\'' + t.id + '\')" class="mt-1 rounded border-slate-300 text-blue-600" /><span class="font-medium text-slate-800">' + esc(t.title) + confBadge + '</span></label></td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(company ? company.name : 'Geral') + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + formatDate(t.due) + '</td>' +
      '<td class="px-4 py-3"><span class="status-badge bg-violet-50 text-violet-700">' + esc(t.category || '—') + '</span></td>' +
      '<td class="px-4 py-3"><span class="status-badge ' + sc + '">' + st + '</span></td>' +
      '<td class="px-4 py-3 text-xs text-slate-500 max-w-[140px] truncate" title="' + esc(histTxt) + '">' + histTxt + '</td>' +
      '<td class="px-4 py-3 text-right space-x-1">' +
        '<button type="button" onclick="openChecklistTaskModal(\'' + t.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
        '<button type="button" onclick="deleteChecklistTask(\'' + t.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
      '</td></tr>';
  }).join('');
}
function populateChecklistCompanySelect() {
  var sels = [document.getElementById('check-company'), document.getElementById('checklist-task-company')];
  sels.forEach(function(sel) {
    if (!sel) return;
    var cur = sel.value;
    var isFilter = sel.id === 'check-company';
    sel.innerHTML = isFilter ? '<option value="">Todas as empresas</option>' : '<option value="">Todas / Geral</option>';
    state.companies.forEach(function(c) {
      sel.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    if (cur) sel.value = cur;
  });
}
function populateCheckYearMonth() {
  var ysel = document.getElementById('check-year');
  if (!ysel) return;
  var startYear = 2027;
  var endYear = Math.max(startYear + 5, new Date().getFullYear() + 2);
  var cur = ysel.value || '2027';
  ysel.innerHTML = '';
  for (var y = startYear; y <= endYear; y++) {
    ysel.innerHTML += '<option value="' + y + '">' + y + '</option>';
  }
  ysel.value = cur;
  var msel = document.getElementById('check-month');
  if (msel && !msel.dataset.inited) {
    msel.value = '1';
    msel.dataset.inited = '1';
  }
}

/* ===== FÉRIAS ===== */
function openVacationModal(id) {
  if (!requireWrite()) return;
  document.getElementById('vacation-form').reset();
  document.getElementById('vacation-id').value = '';
  document.getElementById('vacation-modal-title').textContent = 'Agendar férias';
  var esel = document.getElementById('vacation-employee');
  esel.innerHTML = '<option value="">Selecione...</option>';
  state.employees.filter(function(e){ return e.status === 'Ativo'; }).forEach(function(e) {
    var company = state.companies.find(function(c){ return c.id === e.companyId; });
    esel.innerHTML += '<option value="' + e.id + '">' + esc(e.name) + (company ? ' (' + company.name + ')' : '') + '</option>';
  });
  if (id) {
    var v = state.vacations.find(function(x){ return x.id === id; });
    if (v) {
      document.getElementById('vacation-id').value = v.id;
      document.getElementById('vacation-employee').value = v.employeeId;
      document.getElementById('vacation-start').value = v.start || '';
      document.getElementById('vacation-end').value = v.end || '';
      document.getElementById('vacation-status').value = v.status || 'Agendada';
      document.getElementById('vacation-notes').value = v.notes || '';
      document.getElementById('vacation-modal-title').textContent = 'Editar férias';
    }
  }
  var el = document.getElementById('vacation-modal');
  el.classList.remove('hidden'); el.style.display = '';
}
function closeVacationModal() {
  var el = document.getElementById('vacation-modal');
  el.classList.add('hidden'); el.style.display = 'none';
}
function vacationDays(start, end) {
  if (!start || !end) return 0;
  var a = new Date(start + 'T00:00:00');
  var b = new Date(end + 'T00:00:00');
  if (b < a) return 0;
  return Math.round((b - a) / 86400000) + 1;
}
function saveVacation(e) {
  e.preventDefault();
  if (!state.vacations) state.vacations = [];
    if (!state.auditLog) state.auditLog = [];
  var id = document.getElementById('vacation-id').value;
  var empId = document.getElementById('vacation-employee').value;
  var emp = state.employees.find(function(x){ return x.id === empId; });
  var start = document.getElementById('vacation-start').value;
  var end = document.getElementById('vacation-end').value;
  if (end < start) { showToast('Data fim deve ser após o início', 'error'); return; }
  var data = {
    employeeId: empId,
    companyId: emp ? (emp.companyId || '') : '',
    start: start,
    end: end,
    status: document.getElementById('vacation-status').value,
    notes: document.getElementById('vacation-notes').value.trim()
  };
  if (id) {
    var idx = state.vacations.findIndex(function(x){ return x.id === id; });
    if (idx >= 0) state.vacations[idx] = Object.assign({}, state.vacations[idx], data);
    showToast('Férias atualizadas');
  } else {
    state.vacations.push(Object.assign({ id: generateId(), createdAt: new Date().toISOString() }, data));
    showToast('Férias agendadas');
  }
  saveState(); closeVacationModal(); renderVacations();
}
function deleteVacation(id) {
  if (typeof requireWrite === 'function' && !requireWrite()) return;
  if (!confirm('Excluir este período de férias?')) return;
  var v = state.vacations.find(function(x){ return x.id === id; });
  if (!v) return;
  state.vacations = state.vacations.filter(function(x){ return x.id !== id; });
  saveState(); renderVacations();
  logAudit('Férias excluídas', '');
  showUndoToast('Férias excluídas', function() {
    state.vacations.push(v);
    saveState(); renderVacations();
  });
}
function populateFeriasSelects() {
  var ysel = document.getElementById('ferias-year');
  if (ysel) {
    var startYear = 2027;
    var endYear = Math.max(startYear + 5, new Date().getFullYear() + 2);
    var cur = ysel.value || '2027';
    ysel.innerHTML = '';
    for (var y = startYear; y <= endYear; y++) ysel.innerHTML += '<option value="' + y + '">' + y + '</option>';
    ysel.value = cur;
  }
  var csel = document.getElementById('ferias-company');
  if (csel) {
    var curC = csel.value;
    csel.innerHTML = '<option value="">Todas as empresas</option>';
    state.companies.forEach(function(c) {
      csel.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    if (curC) csel.value = curC;
  }
}
function renderVacations() {
  if (!state.vacations) state.vacations = [];
    if (!state.auditLog) state.auditLog = [];
  populateFeriasSelects();
  var year = parseInt(document.getElementById('ferias-year').value, 10) || 2027;
  var month = document.getElementById('ferias-month').value;
  var companyFilter = document.getElementById('ferias-company').value;
  var list = state.vacations.filter(function(v) {
    if (companyFilter && v.companyId !== companyFilter) return false;
    if (!v.start || !v.end) return false;
    var s = v.start, e = v.end;
    if (month) {
      var mm = String(month).padStart(2,'0');
      var startM = year + '-' + mm + '-01';
      var endM = year + '-' + mm + '-' + String(daysInMonth(year, parseInt(month,10))).padStart(2,'0');
      return s <= endM && e >= startM;
    }
    return s.indexOf(String(year)) === 0 || e.indexOf(String(year)) === 0 || (s < year + '-12-31' && e > year + '-01-01');
  });
  list.sort(function(a,b){ return (a.start||'').localeCompare(b.start||''); });

  var agendada = 0, gozo = 0, concluida = 0;
  list.forEach(function(v) {
    if (v.status === 'Agendada') agendada++;
    else if (v.status === 'Em gozo') gozo++;
    else if (v.status === 'Concluída') concluida++;
  });
  document.getElementById('ferias-summary').innerHTML =
    '<div class="flex justify-between"><span>Agendadas</span><strong>' + agendada + '</strong></div>' +
    '<div class="flex justify-between"><span>Em gozo</span><strong class="text-amber-600">' + gozo + '</strong></div>' +
    '<div class="flex justify-between"><span>Concluídas</span><strong class="text-emerald-600">' + concluida + '</strong></div>' +
    '<div class="flex justify-between border-t border-slate-100 pt-2 mt-2"><span>Total no filtro</span><strong>' + list.length + '</strong></div>';

  // Calendar for selected month (or current filter month default 1)
  var calMonth = month ? parseInt(month, 10) : 1;
  renderVacationCalendar(year, calMonth, list, companyFilter);

  var tbody = document.getElementById('ferias-table-body');
  var empty = document.getElementById('ferias-empty');
  if (!list.length) {
    tbody.innerHTML = '';
    empty.classList.remove('hidden');
    return;
  }
  empty.classList.add('hidden');
  tbody.innerHTML = list.map(function(v) {
    var emp = state.employees.find(function(e){ return e.id === v.employeeId; });
    var company = state.companies.find(function(c){ return c.id === v.companyId; });
    var scMap = { 'Agendada': 'bg-blue-50 text-blue-700', 'Em gozo': 'bg-amber-50 text-amber-700', 'Concluída': 'bg-emerald-50 text-emerald-700', 'Cancelada': 'bg-slate-100 text-slate-600' };
    var sc = scMap[v.status] || 'bg-slate-100 text-slate-600';
    return '<tr class="table-row border-b border-slate-100">' +
      '<td class="px-4 py-3 font-medium text-slate-800">' + esc(emp ? emp.name : '—') + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(company ? company.name : '—') + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + formatDate(v.start) + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + formatDate(v.end) + '</td>' +
      '<td class="px-4 py-3 text-slate-700 font-medium">' + vacationDays(v.start, v.end) + '</td>' +
      '<td class="px-4 py-3"><span class="status-badge ' + sc + '">' + esc(v.status) + '</span></td>' +
      '<td class="px-4 py-3 text-right space-x-1">' +
        '<button type="button" onclick="openVacationModal(\'' + v.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
        '<button type="button" onclick="deleteVacation(\'' + v.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
      '</td></tr>';
  }).join('');
}
function getMonthTasks(year, month, companyFilter) {
  var prefix = year + '-' + String(month).padStart(2, '0');
  return (state.checklistTasks || []).filter(function(t) {
    if (!t.due || t.due.indexOf(prefix) !== 0) return false;
    if (companyFilter && t.companyId !== companyFilter) return false;
    return true;
  });
}
function renderUnifiedCalendarInto(el, year, month, vacList, companyFilter) {
  if (!el) return;
  if (!month) {
    el.innerHTML = '<p class="text-sm text-slate-500">Selecione um mês para ver o calendário unificado.</p>';
    return;
  }
  month = parseInt(month, 10);
  var tasks = getMonthTasks(year, month, companyFilter);
  var dim = daysInMonth(year, month);
  var first = new Date(year, month - 1, 1).getDay();
  var htmlCal = '<div class="text-xs font-medium text-slate-500 mb-2">' + MONTHS[month - 1] + ' / ' + year + '</div>';
  htmlCal += '<div class="grid grid-cols-7 gap-1 text-center text-[10px] text-slate-400 mb-1">';
  ['D', 'S', 'T', 'Q', 'Q', 'S', 'S'].forEach(function(d) { htmlCal += '<div>' + d + '</div>'; });
  htmlCal += '</div><div class="grid grid-cols-7 gap-1">';
  var i;
  for (i = 0; i < first; i++) htmlCal += '<div class="h-12"></div>';
  for (var day = 1; day <= dim; day++) {
    var iso = year + '-' + String(month).padStart(2, '0') + '-' + String(day).padStart(2, '0');
    var vacHits = (vacList || []).filter(function(v) {
      return v.start <= iso && v.end >= iso && v.status !== 'Cancelada';
    });
    var taskHits = tasks.filter(function(t) { return t.due === iso; });
    var overdueHits = taskHits.filter(function(t) { return typeof isTaskOverdue === 'function' && isTaskOverdue(t); });
    var doneHits = taskHits.filter(function(t) { return t.status === 'Concluída'; });
    var pendingHits = taskHits.filter(function(t) { return t.status !== 'Concluída' && !(typeof isTaskOverdue === 'function' && isTaskOverdue(t)); });
    var bg = 'bg-slate-50 border-slate-100 text-slate-600';
    if (overdueHits.length) bg = 'bg-red-50 border-red-200 text-red-800';
    else if (vacHits.length && taskHits.length) bg = 'bg-violet-50 border-violet-200 text-violet-800';
    else if (vacHits.length) bg = 'bg-sky-100 border-sky-200 text-sky-800';
    else if (pendingHits.length) bg = 'bg-amber-50 border-amber-200 text-amber-800';
    else if (doneHits.length) bg = 'bg-emerald-50 border-emerald-200 text-emerald-800';
    var tips = [];
    vacHits.forEach(function(v) {
      var emp = state.employees.find(function(e) { return e.id === v.employeeId; });
      tips.push('Férias: ' + (emp ? emp.name : '—'));
    });
    taskHits.forEach(function(t) {
      tips.push((t.status === 'Concluída' ? 'OK' : (overdueHits.indexOf(t) >= 0 ? 'Atraso' : 'Pend')) + ': ' + t.title);
    });
    var marks = '';
    if (vacHits.length) marks += '<span class="w-1.5 h-1.5 rounded-full bg-sky-500 inline-block"></span>';
    if (pendingHits.length) marks += '<span class="w-1.5 h-1.5 rounded-full bg-amber-500 inline-block"></span>';
    if (overdueHits.length) marks += '<span class="w-1.5 h-1.5 rounded-full bg-red-500 inline-block"></span>';
    if (doneHits.length && !pendingHits.length && !overdueHits.length) marks += '<span class="w-1.5 h-1.5 rounded-full bg-emerald-500 inline-block"></span>';
    htmlCal += '<div class="h-12 rounded-lg border text-[11px] flex flex-col items-center justify-center gap-0.5 ' + bg + '" title="' + esc(tips.join(' | ')) + '">' +
      '<span class="font-medium">' + day + '</span>' +
      (marks ? '<span class="flex gap-0.5">' + marks + '</span>' : '') +
      '</div>';
  }
  htmlCal += '</div>';
  el.innerHTML = htmlCal;
}
function renderVacationCalendar(year, month, list, companyFilter) {
  var el = document.getElementById('ferias-calendar');
  if (!month) {
    if (el) el.innerHTML = '<p class="text-sm text-slate-500">Selecione um mês no filtro para ver o calendário unificado. A lista abaixo mostra o período completo.</p>';
    return;
  }
  renderUnifiedCalendarInto(el, year, parseInt(month, 10), list, companyFilter);
}
function renderResumoUnifiedCalendar() {
  var el = document.getElementById('unified-calendar');
  if (!el) return;
  var yearEl = document.getElementById('report-year');
  var monthEl = document.getElementById('report-month');
  var companyEl = document.getElementById('report-company');
  var year = yearEl ? parseInt(yearEl.value, 10) : (new Date().getFullYear());
  var month = monthEl ? parseInt(monthEl.value, 10) : (new Date().getMonth() + 1);
  var companyFilter = companyEl ? companyEl.value : '';
  if (!year || year < 2000) year = new Date().getFullYear();
  if (!month) month = new Date().getMonth() + 1;
  var startM = year + '-' + String(month).padStart(2, '0') + '-01';
  var endM = year + '-' + String(month).padStart(2, '0') + '-' + String(daysInMonth(year, month)).padStart(2, '0');
  var vacList = (state.vacations || []).filter(function(v) {
    if (companyFilter && v.companyId !== companyFilter) return false;
    if (!v.start || !v.end) return false;
    return v.start <= endM && v.end >= startM && v.status !== 'Cancelada';
  });
  renderUnifiedCalendarInto(el, year, month, vacList, companyFilter);
}
function populateReportSelects() {
  var cy = document.getElementById('report-year');
  var cm = document.getElementById('report-month');
  var cc = document.getElementById('report-company');
  if (cy) {
    var cur = cy.value;
    var yNow = new Date().getFullYear();
    cy.innerHTML = '';
    for (var y = yNow - 1; y <= yNow + 2; y++) {
      cy.innerHTML += '<option value="' + y + '">' + y + '</option>';
    }
    // include 2027 default used in app
    if (![yNow - 1, yNow, yNow + 1, yNow + 2].includes(2027)) {
      cy.innerHTML += '<option value="2027">2027</option>';
    }
    cy.value = cur || String(Math.max(yNow, 2027));
  }
  if (cm && !cm.value) cm.value = String(new Date().getMonth() + 1);
  if (cc) {
    var curC = cc.value;
    cc.innerHTML = '<option value="">Todas as empresas</option>';
    (state.companies || []).forEach(function(c) {
      cc.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    if (curC) cc.value = curC;
  }
  ['report-year', 'report-month', 'report-company'].forEach(function(id) {
    var el = document.getElementById(id);
    if (el && !el._boundUnified) {
      el.addEventListener('change', function() { renderResumoUnifiedCalendar(); });
      el._boundUnified = true;
    }
  });
}
function openMonthlyReportFromChecklist() {
  var y = document.getElementById('check-year');
  var m = document.getElementById('check-month');
  var c = document.getElementById('check-company');
  openMonthlyReport(
    y ? parseInt(y.value, 10) : null,
    m ? parseInt(m.value, 10) : null,
    c ? c.value : ''
  );
}
function openMonthlyReportFromFerias() {
  var y = document.getElementById('ferias-year');
  var m = document.getElementById('ferias-month');
  var c = document.getElementById('ferias-company');
  openMonthlyReport(
    y ? parseInt(y.value, 10) : null,
    m ? parseInt(m.value, 10) : null,
    c ? c.value : ''
  );
}
function openMonthlyReport(year, month, companyId) {
  var ry = document.getElementById('report-year');
  var rm = document.getElementById('report-month');
  var rc = document.getElementById('report-company');
  year = year || (ry ? parseInt(ry.value, 10) : new Date().getFullYear());
  month = month || (rm ? parseInt(rm.value, 10) : (new Date().getMonth() + 1));
  if (companyId === undefined || companyId === null) companyId = rc ? rc.value : '';
  if (!month) month = new Date().getMonth() + 1;

  var companyName = 'Todas as empresas';
  if (companyId) {
    var co = state.companies.find(function(x) { return x.id === companyId; });
    companyName = co ? co.name : companyId;
  }
  var prefix = year + '-' + String(month).padStart(2, '0');
  var startM = prefix + '-01';
  var endM = prefix + '-' + String(daysInMonth(year, month)).padStart(2, '0');

  var tasks = (state.checklistTasks || []).filter(function(t) {
    if (!t.due || t.due.indexOf(prefix) !== 0) return false;
    if (companyId && t.companyId !== companyId) return false;
    return true;
  }).slice().sort(function(a, b) { return (a.due || '').localeCompare(b.due || ''); });

  var vacs = (state.vacations || []).filter(function(v) {
    if (companyId && v.companyId !== companyId) return false;
    if (!v.start || !v.end) return false;
    return v.start <= endM && v.end >= startM && v.status !== 'Cancelada';
  }).slice().sort(function(a, b) { return (a.start || '').localeCompare(b.start || ''); });

  var done = tasks.filter(function(t) { return t.status === 'Concluída'; }).length;
  var late = tasks.filter(function(t) { return typeof isTaskOverdue === 'function' && isTaskOverdue(t); }).length;
  var pend = tasks.length - done;
  var brand = (state.settings && state.settings.appName) || 'Benefícios RH';

  var taskRows = tasks.map(function(t) {
    var c = state.companies.find(function(x) { return x.id === t.companyId; });
    var st = t.status === 'Concluída' ? 'Concluída' : (typeof isTaskOverdue === 'function' && isTaskOverdue(t) ? 'Atrasada' : 'Pendente');
    return '<tr><td>' + esc(formatDate(t.due)) + '</td><td>' + esc(t.title) + '</td><td>' + esc(c ? c.name : 'Geral') + '</td><td>' + esc(t.category || '—') + '</td><td>' + st + '</td></tr>';
  }).join('') || '<tr><td colspan="5">Nenhuma tarefa no mês</td></tr>';

  var vacRows = vacs.map(function(v) {
    var emp = state.employees.find(function(e) { return e.id === v.employeeId; });
    var c = state.companies.find(function(x) { return x.id === v.companyId; });
    return '<tr><td>' + esc(emp ? emp.name : '—') + '</td><td>' + esc(c ? c.name : '—') + '</td><td>' + esc(formatDate(v.start)) + '</td><td>' + esc(formatDate(v.end)) + '</td><td>' + vacationDays(v.start, v.end) + '</td><td>' + esc(v.status) + '</td></tr>';
  }).join('') || '<tr><td colspan="6">Nenhuma férias no mês</td></tr>';

  var w = window.open('', '_blank');
  if (!w) { showToast('Permita pop-ups para o relatório', 'error'); return; }
  var css = 'body{font-family:system-ui,sans-serif;padding:28px;color:#111;max-width:960px;margin:0 auto}' +
    'h1{font-size:20px;margin:0 0 4px}h2{font-size:14px;margin:24px 0 8px;border-bottom:1px solid #e5e7eb;padding-bottom:6px}' +
    'p{color:#555;margin:0 0 12px;font-size:13px}.cards{display:flex;gap:12px;flex-wrap:wrap;margin:16px 0}' +
    '.card{border:1px solid #e5e7eb;border-radius:10px;padding:12px 16px;min-width:120px}.card b{display:block;font-size:20px;margin-top:4px}' +
    'table{width:100%;border-collapse:collapse;font-size:12px;margin-top:8px}th,td{border:1px solid #e5e7eb;padding:8px;text-align:left}th{background:#f8fafc}' +
    '@media print{body{padding:12px}}';
  var doc = '<html><head><title>Relatorio ' + MONTHS[month - 1] + '/' + year + '</title><style>' + css + '</style></head><body>';
  doc += '<h1>' + esc(brand) + ' — Relatorio mensal</h1>';
  doc += '<p>' + esc(companyName) + ' · ' + MONTHS[month - 1] + '/' + year + ' · Gerado em ' + new Date().toLocaleString('pt-BR') + '</p>';
  doc += '<div class="cards">';
  doc += '<div class="card">Tarefas<b>' + tasks.length + '</b></div>';
  doc += '<div class="card">Concluidas<b style="color:#059669">' + done + '</b></div>';
  doc += '<div class="card">Pendentes<b style="color:#d97706">' + pend + '</b></div>';
  doc += '<div class="card">Atrasadas<b style="color:#dc2626">' + late + '</b></div>';
  doc += '<div class="card">Ferias<b style="color:#0284c7">' + vacs.length + '</b></div>';
  doc += '</div>';
  doc += '<h2>Checklist RH</h2><table><thead><tr><th>Vencimento</th><th>Tarefa</th><th>Empresa</th><th>Categoria</th><th>Status</th></tr></thead><tbody>' + taskRows + '</tbody></table>';
  doc += '<h2>Ferias</h2><table><thead><tr><th>Funcionario</th><th>Empresa</th><th>Inicio</th><th>Fim</th><th>Dias</th><th>Status</th></tr></thead><tbody>' + vacRows + '</tbody></table>';
  doc += '<p style="margin-top:24px;font-size:11px;color:#888">Use Ctrl+P / Cmd+P e escolha "Salvar como PDF" se desejar.</p>';
  doc += '</body></html>';
  w.document.write(doc);
  w.document.close();
  setTimeout(function() { w.focus(); }, 200);
  showToast('Relatório aberto — use imprimir / PDF se precisar');
}


function populateCompanySelects() {
  var sel = document.getElementById('employee-company');
  if (sel) {
    var cur = sel.value;
    sel.innerHTML = '<option value="">Sem empresa</option>';
    state.companies.filter(function(c) { return c.status === 'Ativa'; }).forEach(function(c) {
      sel.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    if (cur) sel.value = cur;
  }
  var folhaSel = document.getElementById('folha-company');
  if (folhaSel) {
    var curF = folhaSel.value;
    folhaSel.innerHTML = '<option value="">Todas as empresas</option>';
    state.companies.forEach(function(c) {
      folhaSel.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    if (curF) folhaSel.value = curF;
  }
  var benComp = document.getElementById('filter-benefit-company');
  if (benComp) {
    var curB = benComp.value;
    benComp.innerHTML = '<option value="">Todas as empresas</option>';
    state.companies.forEach(function(c) {
      benComp.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    if (curB) benComp.value = curB;
  }
  var empComp = document.getElementById('filter-employee-company');
  if (empComp) {
    var curE = empComp.value;
    empComp.innerHTML = '<option value="">Todas as empresas</option>';
    state.companies.forEach(function(c) {
      empComp.innerHTML += '<option value="' + c.id + '">' + esc(c.name) + '</option>';
    });
    empComp.innerHTML += '<option value="__none__">Sem empresa</option>';
    if (curE) empComp.value = curE;
  }
  populateChecklistCompanySelect();
  populateFeriasSelects();
}
function populateEmployeeSelects() {
  var selects = [document.getElementById('benefit-employee'), document.getElementById('filter-benefit-employee')];
  selects.forEach(function(sel) {
    if (!sel) return;
    var cur = sel.value;
    var isFilter = sel.id === 'filter-benefit-employee';
    sel.innerHTML = isFilter ? '<option value="">Todos os funcionários</option>' : '<option value="">Selecione...</option>';
    state.employees.filter(function(e) { return e.status === 'Ativo' || !isFilter; }).forEach(function(emp) {
      sel.innerHTML += '<option value="' + emp.id + '">' + esc(emp.name) + '</option>';
    });
    if (cur) sel.value = cur;
  });
}
function populateYearSelect() {
  var sel = document.getElementById('folha-year');
  var startYear = 2027;
  var endYear = Math.max(startYear + 5, new Date().getFullYear() + 2);
  sel.innerHTML = '';
  for (var y = startYear; y <= endYear; y++) {
    sel.innerHTML += '<option value="' + y + '"' + (y === startYear ? ' selected' : '') + '>' + y + '</option>';
  }
  var msel = document.getElementById('folha-month');
  if (msel && !msel.dataset.inited) {
    msel.value = '1'; // Janeiro
    msel.dataset.inited = '1';
  }
  // remove opções de mês não usadas na UI de filtro: manter todos, default janeiro
}

function hideGlobalSearch() {
  var p = document.getElementById('global-search-panel');
  if (p) p.classList.add('hidden');
}
function onGlobalSearch() {
  var q = (document.getElementById('global-search').value || '').trim().toLowerCase();
  var panel = document.getElementById('global-search-panel');
  if (!q) { panel.classList.add('hidden'); return; }
  var items = [];
  state.companies.forEach(function(c) {
    if (c.name.toLowerCase().indexOf(q) >= 0 || (c.cnpj||'').indexOf(q) >= 0)
      items.push({ type: 'Empresa', label: c.name, action: function() { switchTab('empresas'); openCompanyModal(c.id); } });
  });
  state.employees.forEach(function(e) {
    if (e.name.toLowerCase().indexOf(q) >= 0)
      items.push({ type: 'Funcionário', label: e.name, action: function() { switchTab('funcionarios'); openEmployeeModal(e.id); } });
  });
  state.benefits.forEach(function(b) {
    var emp = state.employees.find(function(e) { return e.id === b.employeeId; });
    var label = (emp ? emp.name + ' · ' : '') + b.type;
    if (label.toLowerCase().indexOf(q) >= 0)
      items.push({ type: 'Benefício', label: label, action: function() { showToast('Aba Benefícios foi removida'); } });
  });
  if (!items.length) panel.innerHTML = '<div class="px-3 py-3 text-slate-400 text-sm">Nenhum resultado</div>';
  else {
    panel.innerHTML = items.slice(0, 12).map(function(it, i) {
      return '<button type="button" class="w-full text-left px-3 py-2 hover:bg-slate-50 flex items-center gap-2 border-b border-slate-50" data-idx="' + i + '">' +
        '<span class="text-[10px] uppercase tracking-wide text-slate-400 w-16">' + it.type + '</span>' +
        '<span class="text-slate-800 truncate">' + esc(it.label) + '</span></button>';
    }).join('');
    panel.querySelectorAll('button').forEach(function(btn, i) {
      btn.onclick = function() { items[i].action(); hideGlobalSearch(); document.getElementById('global-search').value = ''; };
    });
  }
  panel.classList.remove('hidden');
}


function toggleUserMenu() {
  var m = document.getElementById('user-menu');
  if (m) m.classList.toggle('hidden');
}
document.addEventListener('click', function(e) {
  var menu = document.getElementById('user-menu');
  if (!menu || menu.classList.contains('hidden')) return;
  if (!menu.parentElement.contains(e.target)) menu.classList.add('hidden');
});

function applyUserUI() {
  CURRENT_USER = (state.settings && state.settings.userName) || 'Daniel';
  CURRENT_ROLE = (state.settings && state.settings.role) || 'admin';
  var name = CURRENT_USER;
  var role = CURRENT_ROLE;
  var av = document.getElementById('user-avatar');
  if (av) av.textContent = (name.charAt(0) || 'U').toUpperCase();
  var nl = document.getElementById('user-name-label');
  if (nl) nl.textContent = name;
  var rl = document.getElementById('user-role-label');
  if (rl) rl.textContent = role === 'admin' ? 'Admin' : role === 'editor' ? 'Editor' : 'Visualização';
  document.body.classList.toggle('role-viewer', role === 'viewer');
  document.body.classList.toggle('role-editor', role === 'editor');
  document.body.classList.toggle('role-admin', role === 'admin');
}

function canWrite() {
  return CURRENT_ROLE !== 'viewer';
}
function requireWrite() {
  if (!canWrite()) {
    showToast('Perfil somente visualização', 'error');
    return false;
  }
  return true;
}


function getBranding() {
  var s = state.settings || {};
  return {
    appName: s.appName || 'Benefícios RH',
    tagline: s.tagline || 'Controle de vales, benefícios e folha',
    loginMessage: s.loginMessage || 'Faça login para continuar',
    primaryColor: s.primaryColor || '#2563eb',
    logoIcon: s.logoIcon || 'fa-hand-holding-usd',
    modules: Object.assign({ resumo: true, empresas: true, funcionarios: true, checklist: true, ferias: true, admin: true }, s.modules || {})
  };
}
function applyBranding() {
  var b = getBranding();
  document.title = b.appName;
  var nameEl = document.getElementById('brand-app-name');
  var tagEl = document.getElementById('brand-tagline');
  if (nameEl) nameEl.textContent = b.appName;
  if (tagEl) tagEl.textContent = b.tagline;
  var loginName = document.getElementById('login-app-name');
  var loginTag = document.getElementById('login-tagline');
  if (loginName) loginName.textContent = b.appName;
  if (loginTag) loginTag.textContent = b.loginMessage;
  var logo = document.getElementById('brand-logo');
  if (logo) logo.style.backgroundColor = b.primaryColor;
  var loginBar = document.getElementById('login-brand-bar');
  if (loginBar) loginBar.style.backgroundColor = b.primaryColor;
  var iconClass = 'fas ' + b.logoIcon + ' text-white';
  var logoIcon = document.getElementById('brand-logo-icon');
  var loginIcon = document.getElementById('login-brand-icon');
  if (logoIcon) logoIcon.className = iconClass;
  if (loginIcon) loginIcon.className = 'fas ' + b.logoIcon;
  // modules visibility
  ['resumo','empresas','funcionarios','checklist','ferias','admin'].forEach(function(mod) {
    var btn = document.querySelector('[data-tab="' + mod + '"]');
    if (!btn) return;
    if (b.modules[mod] === false) btn.classList.add('hidden');
    else btn.classList.remove('hidden');
  });
}
function saveBrandingSettings() {
  if (!requireWrite()) return;
  if (CURRENT_ROLE !== 'admin') { showToast('Apenas admin altera a aparência', 'error'); return; }
  if (!state.settings) state.settings = {};
  var name = (document.getElementById('admin-app-name').value || '').trim() || 'Benefícios RH';
  var color = (document.getElementById('admin-primary-color-text').value || document.getElementById('admin-primary-color').value || '#2563eb').trim();
  if (!/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6})$/.test(color)) {
    showToast('Cor inválida. Use formato #RGB ou #RRGGBB', 'error');
    return;
  }
  state.settings.appName = name;
  state.settings.tagline = (document.getElementById('admin-tagline').value || '').trim();
  state.settings.loginMessage = (document.getElementById('admin-login-message').value || '').trim() || 'Faça login para continuar';
  state.settings.primaryColor = color;
  state.settings.logoIcon = document.getElementById('admin-logo-icon').value || 'fa-hand-holding-usd';
  state.settings.modules = {
    resumo: !!(document.getElementById('mod-resumo') || {}).checked,
    empresas: !!(document.getElementById('mod-empresas') || {}).checked,
    funcionarios: !!(document.getElementById('mod-funcionarios') || {}).checked,
    checklist: !!(document.getElementById('mod-checklist') || {}).checked,
    ferias: !!(document.getElementById('mod-ferias') || {}).checked,
    admin: !!(document.getElementById('mod-admin') || {}).checked
  };
  // pelo menos um módulo além de admin
  var any = ['resumo','empresas','funcionarios','checklist','ferias'].some(function(k){ return state.settings.modules[k]; });
  if (!any) {
    state.settings.modules.resumo = true;
    showToast('Mantido ao menos o Resumo visível', 'error');
  }
  saveState();
  applyBranding();
  showToast('Aparência atualizada');
}
function resetBranding() {
  if (!requireWrite()) return;
  if (!confirm('Restaurar nome, cores e módulos padrão?')) return;
  if (!state.settings) state.settings = {};
  state.settings.appName = 'Benefícios RH';
  state.settings.tagline = 'Controle de vales, benefícios e folha';
  state.settings.loginMessage = 'Faça login para continuar';
  state.settings.primaryColor = '#2563eb';
  state.settings.logoIcon = 'fa-hand-holding-usd';
  state.settings.modules = { resumo: true, empresas: true, funcionarios: true, checklist: true, ferias: true, admin: true };
  saveState();
  renderAdmin();
  applyBranding();
  showToast('Padrão restaurado');
}

function renderAdmin() {
  var ver = document.getElementById('app-version-label');
  if (ver && typeof APP_VERSION !== 'undefined') ver.textContent = 'v' + APP_VERSION;

  var s = state.settings || {};
  var br = getBranding();
  var an = document.getElementById('admin-app-name');
  var tg = document.getElementById('admin-tagline');
  var lm = document.getElementById('admin-login-message');
  var pc = document.getElementById('admin-primary-color');
  var pct = document.getElementById('admin-primary-color-text');
  var ic = document.getElementById('admin-logo-icon');
  if (an) an.value = br.appName;
  if (tg) tg.value = br.tagline;
  if (lm) lm.value = br.loginMessage;
  if (pc) pc.value = br.primaryColor;
  if (pct) pct.value = br.primaryColor;
  if (ic) ic.value = br.logoIcon;
  ['resumo','empresas','funcionarios','checklist','ferias','admin'].forEach(function(mod) {
    var el = document.getElementById('mod-' + mod);
    if (el) el.checked = br.modules[mod] !== false;
  });
  var n = document.getElementById('admin-user-name');
  var r = document.getElementById('admin-user-role');
  var b = document.getElementById('admin-backup-days');
  if (n) n.value = s.userName || CURRENT_USER || 'Daniel';
  if (r) r.value = s.role || 'admin';
  if (b) b.value = s.backupDays || 7;
  var lb = document.getElementById('admin-last-backup');
  if (lb) lb.textContent = s.lastBackupAt ? formatDateTime(s.lastBackupAt) : 'nunca';
  var url = document.getElementById('admin-supabase-url');
  var key = document.getElementById('admin-supabase-key');
  var en = document.getElementById('admin-supabase-enabled');
  if (url) url.value = s.supabaseUrl || '';
  if (key) key.value = s.supabaseAnonKey || '';
  if (en) en.checked = !!s.supabaseEnabled;
  var st = document.getElementById('admin-supabase-status');
  if (st) {
    st.textContent = isSupabaseEnabled()
      ? 'Status: online (Supabase configurado)'
      : 'Status: local (usuários no navegador, estilo TaskFlow)';
  }
  renderUsers();
  updateSyncStatusLabel();
}

function saveAdminSettings() {
  if (!requireWrite()) return;
  if (!state.settings) state.settings = {};
  state.settings.userName = (document.getElementById('admin-user-name').value || 'Daniel').trim();
  state.settings.role = document.getElementById('admin-user-role').value || 'admin';
  state.settings.backupDays = parseInt(document.getElementById('admin-backup-days').value, 10) || 7;
  CURRENT_USER = state.settings.userName;
  CURRENT_ROLE = state.settings.role;
  saveState();
  applyUserUI();
  updateBanners();
  showToast('Configurações salvas');
}

function openAdminModal() {
  switchTab('admin');
}

function markBackupDone() {
  if (!state.settings) state.settings = {};
  state.settings.lastBackupAt = new Date().toISOString();
  saveState();
  updateBanners();
  renderAdmin();
}
function dismissBackupBanner() {
  sessionStorage.setItem('backup_dismissed', '1');
  var b = document.getElementById('backup-banner');
  if (b) b.classList.add('hidden');
}

function updateBanners() {
  // overdue from checklist
  if (!state.checklistTasks) state.checklistTasks = [];
  try { if (typeof renderNotifications === 'function') renderNotifications(); } catch (e) {}
  var late = state.checklistTasks.filter(function(t){ return isTaskOverdue(t); });
  var ob = document.getElementById('overdue-banner');
  var ot = document.getElementById('overdue-banner-text');
  if (ob) {
    if (late.length) {
      ob.classList.remove('hidden');
      if (ot) ot.innerHTML = '<i class="fas fa-exclamation-triangle mr-2"></i>' + late.length + ' tarefa(s) atrasada(s) no checklist';
    } else ob.classList.add('hidden');
  }
  // backup
  var days = (state.settings && state.settings.backupDays) || 7;
  var last = state.settings && state.settings.lastBackupAt;
  var need = true;
  if (last) {
    var diff = (Date.now() - new Date(last).getTime()) / (1000*60*60*24);
    need = diff >= days;
  }
  var bb = document.getElementById('backup-banner');
  var bt = document.getElementById('backup-banner-text');
  if (bb) {
    if (need && !sessionStorage.getItem('backup_dismissed')) {
      bb.classList.remove('hidden');
      if (bt) bt.innerHTML = last
        ? '<i class="fas fa-database mr-2"></i>Último backup há mais de ' + days + ' dia(s). Recomendamos exportar o JSON.'
        : '<i class="fas fa-database mr-2"></i>Nenhum backup registrado. Exporte o JSON para não perder dados.';
    } else bb.classList.add('hidden');
  }
}

function duplicateChecklistMonth() {
  if (!requireWrite()) return;
  ensureTaskTemplates();
  var year = parseInt(document.getElementById('check-year').value, 10) || 2027;
  var month = parseInt(document.getElementById('check-month').value, 10) || 1;
  var prevMonth = month - 1;
  var prevYear = year;
  if (prevMonth < 1) { prevMonth = 12; prevYear = year - 1; }
  var prevPrefix = prevYear + '-' + String(prevMonth).padStart(2,'0');
  var curPrefix = year + '-' + String(month).padStart(2,'0');
  var companyFilter = document.getElementById('check-company').value;
  // ensure current month tasks exist
  autoGenerateCurrentChecklist(true);
  var prevTasks = (state.checklistTasks || []).filter(function(t) {
    if (!t.due || t.due.indexOf(prevPrefix) !== 0) return false;
    if (companyFilter && t.companyId !== companyFilter) return false;
    return true;
  });
  if (!prevTasks.length) {
    showToast('Nenhuma tarefa no mês anterior para copiar', 'error');
    return;
  }
  var updated = 0;
  prevTasks.forEach(function(src) {
    // match by templateId or title+company
    var day = src.due ? parseInt(src.due.slice(8,10), 10) : 1;
    day = clampDay(year, month, day);
    var due = curPrefix + '-' + String(day).padStart(2,'0');
    var target = state.checklistTasks.find(function(t) {
      if (t.companyId !== src.companyId) return false;
      if (src.templateId && t.templateId === src.templateId && t.due === due) return true;
      return !src.templateId && t.title === src.title && t.due === due;
    });
    if (!target) {
      target = {
        id: generateId(),
        templateId: src.templateId || '',
        title: src.title,
        category: src.category || 'Outros',
        companyId: src.companyId,
        due: due,
        status: 'Pendente',
        notes: src.notes || '',
        createdAt: new Date().toISOString(),
        history: []
      };
      state.checklistTasks.push(target);
    }
    if (src.status === 'Concluída' && target.status !== 'Concluída') {
      var prev = target.status || 'Pendente';
      target.status = 'Concluída';
      target.doneAt = new Date().toISOString();
      pushTaskHistory(target, prev, 'Concluída', 'Copiado do mês anterior');
      updated++;
    } else if (src.status !== 'Concluída' && target.status === 'Concluída') {
      // keep current
    } else if (src.status !== target.status) {
      var p = target.status;
      target.status = src.status;
      pushTaskHistory(target, p, src.status, 'Status copiado do mês anterior');
      updated++;
    }
  });
  saveState(); renderChecklist(); renderSummary(); updateBanners();
  showToast(updated ? ('Status copiado: ' + updated + ' tarefa(s)') : 'Mês espelhado (sem mudanças de status)');
}

function printVacations() {
  var year = parseInt(document.getElementById('ferias-year').value, 10) || 2027;
  var month = document.getElementById('ferias-month').value;
  var companyFilter = document.getElementById('ferias-company').value;
  var list = (state.vacations || []).filter(function(v) {
    if (companyFilter && v.companyId !== companyFilter) return false;
    if (!v.start || !v.end) return false;
    if (month) {
      var mm = String(month).padStart(2, '0');
      var startM = year + '-' + mm + '-01';
      var endM = year + '-' + mm + '-' + String(daysInMonth(year, parseInt(month, 10))).padStart(2, '0');
      return v.start <= endM && v.end >= startM;
    }
    return true;
  });
  var companyName = 'Todas';
  if (companyFilter) {
    var c = state.companies.find(function(x) { return x.id === companyFilter; });
    companyName = c ? c.name : companyFilter;
  }
  var rows = list.map(function(v) {
    var emp = state.employees.find(function(e) { return e.id === v.employeeId; });
    var co = state.companies.find(function(x) { return x.id === v.companyId; });
    return '<tr><td>' + esc(emp ? emp.name : '—') + '</td><td>' + esc(co ? co.name : '—') + '</td><td>' + formatDate(v.start) + '</td><td>' + formatDate(v.end) + '</td><td>' + vacationDays(v.start, v.end) + '</td><td>' + esc(v.status) + '</td></tr>';
  }).join('');
  var w = window.open('', '_blank');
  if (!w) { showToast('Permita pop-ups para imprimir', 'error'); return; }
  var style = 'body{font-family:system-ui,sans-serif;padding:24px;color:#111}h1{font-size:18px;margin:0 0 4px}p{color:#555;margin:0 0 16px;font-size:13px}table{width:100%;border-collapse:collapse;font-size:12px}th,td{border:1px solid #ddd;padding:8px;text-align:left}th{background:#f5f5f5}';
  var htmlDoc = '<html><head><title>Escala de Ferias</title><style>' + style + '</style></head><body>';
  htmlDoc += '<h1>Escala de Ferias</h1>';
  htmlDoc += '<p>Empresa: ' + esc(companyName) + ' · Periodo: ' + (month ? MONTHS[parseInt(month,10)-1] + '/' : '') + year + '</p>';
  htmlDoc += '<table><thead><tr><th>Funcionario</th><th>Empresa</th><th>Inicio</th><th>Fim</th><th>Dias</th><th>Status</th></tr></thead><tbody>';
  htmlDoc += rows || '<tr><td colspan="6">Nenhum registro</td></tr>';
  htmlDoc += '</tbody></table></body></html>';
  w.document.write(htmlDoc);
  w.document.close();
  setTimeout(function() { w.focus(); w.print(); }, 300);
}
function renderAttachmentList(list, containerId, removable) {
  var el = document.getElementById(containerId);
  if (!el) return;
  if (!list || !list.length) { el.innerHTML = '<p class="text-slate-400">Nenhum anexo</p>'; return; }
  el.innerHTML = list.map(function(a, i) {
    var link = a.data ? '<a href="' + a.data + '" download="' + esc(a.name) + '" class="text-blue-600 hover:underline">' + esc(a.name) + '</a>' : esc(a.name);
    var rm = removable ? ' <button type="button" onclick="removePendingAttachment(' + i + ')" class="text-red-500 hover:underline ml-2">remover</button>' : '';
    return '<div class="flex items-center gap-2">' + link + ' <span class="text-slate-400">(' + Math.round((a.size||0)/1024) + ' KB)</span>' + rm + '</div>';
  }).join('');
}
function addChecklistAttachment(ev) {
  if (!requireWrite()) { ev.target.value = ''; return; }
  var file = ev.target.files && ev.target.files[0];
  if (!file) return;
  if (file.size > 1.5 * 1024 * 1024) {
    showToast('Arquivo muito grande (máx. ~1,5 MB)', 'error');
    ev.target.value = '';
    return;
  }
  var reader = new FileReader();
  reader.onload = function() {
    pendingAttachments.push({ name: file.name, size: file.size, type: file.type, data: reader.result, at: new Date().toISOString() });
    renderAttachmentList(pendingAttachments, 'checklist-task-attachments', true);
    showToast('Anexo adicionado (salve a tarefa)');
  };
  reader.readAsDataURL(file);
  ev.target.value = '';
}
function removePendingAttachment(i) {
  pendingAttachments.splice(i, 1);
  renderAttachmentList(pendingAttachments, 'checklist-task-attachments', true);
}


/* ===== AUTH / USERS / SUPABASE ===== */
function isSupabaseEnabled() {
  var s = state.settings || {};
  return !!(s.supabaseEnabled && s.supabaseUrl && s.supabaseAnonKey && window.supabase);
}
function initSupabase() {
  supabaseClient = null;
  if (!isSupabaseEnabled()) return null;
  try {
    supabaseClient = window.supabase.createClient(state.settings.supabaseUrl, state.settings.supabaseAnonKey);
  } catch (e) {
    console.error(e);
    supabaseClient = null;
  }
  return supabaseClient;
}
function showLogin() {
  var el = document.getElementById('login-screen');
  if (el) el.classList.remove('hidden');
  sessionUser = null;
}
function hideLogin() {
  var el = document.getElementById('login-screen');
  if (el) el.classList.add('hidden');
}
function setLoginError(msg) {
  var el = document.getElementById('login-error');
  if (!el) return;
  if (!msg) { el.classList.add('hidden'); el.textContent = ''; return; }
  el.textContent = msg;
  el.classList.remove('hidden');
}
async function handleLogin(e) {
  e.preventDefault();
  setLoginError('');
  var user = (document.getElementById('login-user').value || '').trim();
  var pass = document.getElementById('login-pass').value || '';
  var btn = document.getElementById('login-submit');
  if (btn) { btn.disabled = true; btn.textContent = 'Entrando...'; }
  try {
    if (isSupabaseEnabled()) {
      initSupabase();
      if (!supabaseClient) throw new Error('Falha ao conectar no Supabase');
      var email = user.indexOf('@') >= 0 ? user : user;
      var res = await supabaseClient.auth.signInWithPassword({ email: email, password: pass });
      if (res.error) throw new Error(res.error.message);
      var uid = res.data.user.id;
      var profile = null;
      try {
        var pr = await supabaseClient.from('rh_profiles').select('*').eq('id', uid).maybeSingle();
        profile = pr.data;
      } catch (err) {}
      if (profile && profile.active === false) {
        await supabaseClient.auth.signOut();
        throw new Error('Usuário desativado');
      }
      sessionUser = {
        id: uid,
        user: (profile && profile.email) || res.data.user.email || user,
        name: (profile && profile.name) || (res.data.user.user_metadata && res.data.user.user_metadata.name) || user,
        role: (profile && profile.role) || 'editor',
        mode: 'supabase'
      };
    } else {
      var found = (state.users || []).find(function(u) {
        return u.active !== false && String(u.user).toLowerCase() === user.toLowerCase() && String(u.pass) === pass;
      });
      if (!found) throw new Error('Usuário ou senha inválidos');
      sessionUser = { id: found.id, user: found.user, name: found.name || found.user, role: found.role || (found.admin ? 'admin' : 'editor'), mode: 'local' };
    }
    CURRENT_USER = sessionUser.name || sessionUser.user;
    CURRENT_ROLE = sessionUser.role || 'editor';
    if (!state.settings) state.settings = {};
    state.settings.userName = CURRENT_USER;
    state.settings.role = CURRENT_ROLE;
    sessionStorage.setItem('rh_session', JSON.stringify(sessionUser));
    hideLogin();
    applyUserUI();
    renderAll();
    showToast('Olá, ' + CURRENT_USER);
    if (sessionUser.mode === 'supabase') {
      pullFromCloud(false).then(function() {
        updateSyncStatusLabel();
      });
    }
  } catch (err) {
    setLoginError(err.message || 'Falha no login');
  } finally {
    if (btn) { btn.disabled = false; btn.textContent = 'Entrar'; }
  }
}
async function handleLogout() {
  try {
    if (supabaseClient) await supabaseClient.auth.signOut();
  } catch (e) {}
  sessionUser = null;
  sessionStorage.removeItem('rh_session');
  showLogin();
  document.getElementById('login-pass').value = '';
}
function restoreSession() {
  try {
    var raw = sessionStorage.getItem('rh_session');
    if (!raw) return false;
    sessionUser = JSON.parse(raw);
    CURRENT_USER = sessionUser.name || sessionUser.user;
    CURRENT_ROLE = sessionUser.role || 'editor';
    if (isSupabaseEnabled()) initSupabase();
    hideLogin();
    applyUserUI();
    if (sessionUser.mode === 'supabase' && isSupabaseEnabled()) {
      setTimeout(function() { pullFromCloud(false); }, 300);
    }
    return true;
  } catch (e) {
    return false;
  }
}

function openUserModal(id) {
  if (!requireWrite()) return;
  if (CURRENT_ROLE !== 'admin') { showToast('Apenas admin gerencia usuários', 'error'); return; }
  document.getElementById('user-form').reset();
  document.getElementById('user-edit-id').value = '';
  document.getElementById('user-modal-title').textContent = 'Novo usuário';
  document.getElementById('user-password').required = true;
  var hint = document.getElementById('user-supabase-hint');
  if (hint) hint.classList.toggle('hidden', !isSupabaseEnabled());
  if (id) {
    var u = (state.users || []).find(function(x){ return x.id === id; });
    if (u) {
      document.getElementById('user-edit-id').value = u.id;
      document.getElementById('user-login').value = u.user;
      document.getElementById('user-display-name').value = u.name || '';
      document.getElementById('user-role').value = u.role || 'editor';
      document.getElementById('user-password').required = false;
      document.getElementById('user-modal-title').textContent = 'Editar usuário';
    }
  }
  var el = document.getElementById('user-modal');
  el.classList.remove('hidden'); el.style.display = '';
}
function closeUserModal() {
  var el = document.getElementById('user-modal');
  el.classList.add('hidden'); el.style.display = 'none';
}
async function saveUser(e) {
  e.preventDefault();
  if (!requireWrite()) return;
  if (CURRENT_ROLE !== 'admin') { showToast('Apenas admin', 'error'); return; }
  var id = document.getElementById('user-edit-id').value;
  var login = document.getElementById('user-login').value.trim();
  var name = document.getElementById('user-display-name').value.trim() || login;
  var pass = document.getElementById('user-password').value;
  var role = document.getElementById('user-role').value || 'editor';
  if (!state.users) state.users = [];

  if (isSupabaseEnabled() && !id) {
    if (!pass || pass.length < 6) { showToast('Senha mínima 6 caracteres', 'error'); return; }
    if (login.indexOf('@') < 0) { showToast('No Supabase use um e-mail válido', 'error'); return; }
    initSupabase();
    try {
      var res = await supabaseClient.auth.signUp({
        email: login,
        password: pass,
        options: { data: { name: name, role: role } }
      });
      if (res.error) throw new Error(res.error.message);
      var uid = res.data.user && res.data.user.id;
      if (uid) {
        await supabaseClient.from('rh_profiles').upsert({
          id: uid, email: login, name: name, role: role, active: true
        });
      }
      // also keep local mirror for admin list offline
      state.users.push({ id: uid || generateId(), user: login, pass: '', name: name, role: role, active: true, supabase: true });
      saveState();
      closeUserModal();
      renderUsers();
      showToast('Usuário criado no Supabase');
    } catch (err) {
      showToast(err.message || 'Erro ao criar no Supabase', 'error');
    }
    return;
  }

  // Local mode
  if (id) {
    var idx = state.users.findIndex(function(x){ return x.id === id; });
    if (idx >= 0) {
      state.users[idx].user = login;
      state.users[idx].name = name;
      state.users[idx].role = role;
      if (pass) state.users[idx].pass = pass;
    }
    showToast('Usuário atualizado');
  } else {
    if (!pass) { showToast('Informe a senha', 'error'); return; }
    if (state.users.some(function(u){ return String(u.user).toLowerCase() === login.toLowerCase(); })) {
      showToast('Já existe este login', 'error'); return;
    }
    state.users.push({ id: generateId(), user: login, pass: pass, name: name, role: role, active: true });
    showToast('Usuário criado');
  }
  saveState(); closeUserModal(); renderUsers();
}
function deleteUser(id) {
  if (!requireWrite()) return;
  if (CURRENT_ROLE !== 'admin') return;
  if (!confirm('Remover este usuário local?')) return;
  state.users = (state.users || []).filter(function(u){ return u.id !== id; });
  saveState(); renderUsers(); showToast('Usuário removido');
}
function renderUsers() {
  var tbody = document.getElementById('users-table-body');
  var empty = document.getElementById('users-empty');
  if (!tbody) return;
  var list = state.users || [];
  if (!list.length) {
    tbody.innerHTML = '';
    if (empty) empty.classList.remove('hidden');
    return;
  }
  if (empty) empty.classList.add('hidden');
  tbody.innerHTML = list.map(function(u) {
    var role = u.role || (u.admin ? 'admin' : 'editor');
    return '<tr class="border-b border-slate-100">' +
      '<td class="px-4 py-3 font-medium text-slate-800">' + esc(u.user) + '</td>' +
      '<td class="px-4 py-3 text-slate-600">' + esc(u.name || '—') + '</td>' +
      '<td class="px-4 py-3"><span class="status-badge bg-slate-100 text-slate-700">' + esc(role) + '</span></td>' +
      '<td class="px-4 py-3 text-xs text-slate-500">' + (u.supabase ? 'Supabase' : 'Local') + '</td>' +
      '<td class="px-4 py-3 text-right space-x-1 write-only">' +
        '<button type="button" onclick="openUserModal(\'' + u.id + '\')" class="w-7 h-7 rounded-lg hover:bg-blue-50 text-slate-400 hover:text-blue-600"><i class="fas fa-pen text-xs"></i></button>' +
        '<button type="button" onclick="deleteUser(\'' + u.id + '\')" class="w-7 h-7 rounded-lg hover:bg-red-50 text-slate-400 hover:text-red-600"><i class="fas fa-trash text-xs"></i></button>' +
      '</td></tr>';
  }).join('');
}
function saveSupabaseConfig() {
  if (!requireWrite()) return;
  if (!state.settings) state.settings = {};
  state.settings.supabaseUrl = (document.getElementById('admin-supabase-url').value || '').trim().replace(/\/$/, '');
  state.settings.supabaseAnonKey = (document.getElementById('admin-supabase-key').value || '').trim();
  state.settings.supabaseEnabled = !!(document.getElementById('admin-supabase-enabled') || {}).checked;
  saveState();
  initSupabase();
  renderAdmin();
  showToast(state.settings.supabaseEnabled ? 'Supabase ativado' : 'Modo local');
}

function exportData() {
  var blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
  var a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'beneficios-rh-backup-' + new Date().toISOString().slice(0, 10) + '.json';
  a.click();
  markBackupDone();
  showToast('Backup exportado');
}
function importData() {
  var input = document.createElement('input');
  input.type = 'file'; input.accept = '.json';
  input.onchange = function(e) {
    var file = e.target.files[0]; if (!file) return;
    var reader = new FileReader();
    reader.onload = function(ev) {
      try {
        var data = JSON.parse(ev.target.result);
        if (data.employees && data.benefits) {
          if (confirm('Isso substituirá todos os dados atuais. Continuar?')) {
            state = data;
            if (!state.companies) state.companies = [];
            if (!state.settings) state.settings = { lastResponsible: '', compact: false, lateDay: 5, userName: 'Daniel', role: 'admin', backupDays: 7, lastBackupAt: '' };
            if (state.settings.lateDay == null) state.settings.lateDay = 5;
            if (!state.settings.userName) state.settings.userName = 'Daniel';
            if (!state.settings.role) state.settings.role = 'admin';
            if (!state.benefitTypes || !state.benefitTypes.length) state.benefitTypes = DEFAULT_BENEFIT_TYPES.slice();
            if (!state.taskTemplates || !state.taskTemplates.length) state.taskTemplates = DEFAULT_TASK_TEMPLATES.map(function(t){ return Object.assign({}, t); });
            if (!state.checklistTasks) state.checklistTasks = [];
            if (!state.vacations) state.vacations = [];
    if (!state.auditLog) state.auditLog = [];
            saveState(); renderAll(); showToast('Dados importados');
          }
        } else showToast('Arquivo inválido', 'error');
      } catch (err) { showToast('Erro ao ler arquivo', 'error'); }
    };
    reader.readAsText(file);
  };
  input.click();
}
function renderAll() {
  applyUserUI();
  applyBranding();
  renderCompanies(); renderEmployees();
  populateCompanySelects(); populateEmployeeSelects();
  populateCheckYearMonth();
  populateFeriasSelects();
  autoGenerateCurrentChecklist(true);
  renderChecklist(); renderVacations(); renderSummary();
  updateBanners();
  document.body.classList.toggle('compact', !!(state.settings && state.settings.compact));
}

document.addEventListener('DOMContentLoaded', function() {
  loadState();
  initSupabase();
  if (typeof populateYearSelect === 'function' && document.getElementById('folha-year')) {
    try { populateYearSelect(); } catch (e) {}
  }
  applyBranding();
  var pc = document.getElementById('admin-primary-color');
  var pct = document.getElementById('admin-primary-color-text');
  if (pc && pct) {
    pc.addEventListener('input', function(){ pct.value = pc.value; });
    pct.addEventListener('change', function(){ if (/^#([0-9a-fA-F]{3}|[0-9a-fA-F]{6})$/.test(pct.value)) pc.value = pct.value; });
  }
  if (!restoreSession()) {
    showLogin();
    applyBranding();
  } else {
    renderAll();
  }
  document.addEventListener('keydown', function(e) {
    var tag = (e.target && e.target.tagName || '').toLowerCase();
    var typing = tag === 'input' || tag === 'textarea' || tag === 'select' || (e.target && e.target.isContentEditable);
    if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') {
      e.preventDefault();
      var inp = document.getElementById('global-search');
      if (inp) { inp.focus(); inp.select(); }
      return;
    }
    if (e.key === 'Escape') { closeTopModal(); return; }
    if (!typing && (e.key === 'n' || e.key === 'N') && !e.ctrlKey && !e.metaKey && !e.altKey) {
      e.preventDefault();
      shortcutNew();
    }
  });
  if (typeof shouldShowOnboarding === 'function' && shouldShowOnboarding()) {
    setTimeout(openOnboarding, 450);
  }
  if (typeof renderNotifications === 'function') renderNotifications();
  document.addEventListener('click', function(e) {
    var panel = document.getElementById('global-search-panel');
    var inp = document.getElementById('global-search');
    if (panel && inp && !panel.contains(e.target) && e.target !== inp) hideGlobalSearch();
  });
});
</script>
</body>
</html>
