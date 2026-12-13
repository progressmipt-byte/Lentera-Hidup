<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <meta name="theme-color" content="#0284C7" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="default" />
  <meta name="apple-mobile-web-app-title" content="LenteraHidup" />
  <title>LenteraHidup — Ruang Ide, Target & Keuangan</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            skysoft: {
              50: '#F0F9FF',
              100: '#E0F2FE',
              200: '#BAE6FD',
              300: '#7DD3FC',
              500: '#0EA5E9',
              600: '#0284C7',
              700: '#0369A1',
              800: '#075985',
            },
            sunsoft: {
              50: '#FFFBEB',
              100: '#FEF3C7',
              200: '#FDE68A',
              300: '#FCD34D',
              400: '#FBBF24',
              500: '#F59E0B',
              600: '#D97706',
            }
          }
        }
      }
    };
  </script>

  <style>
    body {
      background: linear-gradient(135deg, #F0F9FF 0%, #FFFBEB 100%);
      min-height: 100vh;
      color: #1E293B;
      -webkit-tap-highlight-color: transparent;
    }
    .glass-card {
      background: rgba(255, 255, 255, 0.88);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(186, 230, 253, 0.7);
      box-shadow: 0 8px 24px -6px rgba(2, 132, 199, 0.08);
    }
    .glass-header {
      background: rgba(255, 255, 255, 0.92);
      backdrop-filter: blur(14px);
      border-bottom: 1px solid rgba(186, 230, 253, 0.8);
    }
    .nav-active {
      background: linear-gradient(135deg, #E0F2FE 0%, #FEF3C7 100%);
      color: #0369A1;
      font-weight: 600;
      border: 1px solid #BAE6FD;
    }
    .mobile-nav-active {
      color: #0284C7;
    }
    .mobile-nav-active .icon-pill {
      background: linear-gradient(135deg, #E0F2FE 0%, #FEF3C7 100%);
      color: #0369A1;
    }
    /* Custom scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F0F9FF;
    }
    ::-webkit-scrollbar-thumb {
      background: #BAE6FD;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #7DD3FC;
    }
    input[type="range"] {
      accent-color: #0284C7;
    }
  </style>
</head>
<body class="antialiased selection:bg-sunsoft-200 selection:text-skysoft-800">

  <!-- Toast Notification Banner -->
  <div id="toast-container" class="fixed top-4 right-4 z-50 flex flex-col gap-2 max-w-sm w-[calc(100%-2rem)] pointer-events-none"></div>

  <!-- Main App Shell -->
  <div class="flex min-h-screen flex-col lg:flex-row">

    <!-- Desktop / Laptop Left Sidebar -->
    <aside class="hidden lg:flex lg:w-72 lg:flex-col lg:fixed lg:inset-y-0 glass-header border-r border-skysoft-200 z-30">
      <!-- Brand Header -->
      <div class="p-6 flex items-center gap-3 border-b border-skysoft-100">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-skysoft-600 to-skysoft-500 flex items-center justify-center text-white shadow-md shadow-skysoft-200 relative">
          <i data-lucide="sun" class="w-6 h-6 text-sunsoft-300"></i>
          <span class="absolute -bottom-1 -right-1 w-4 h-4 rounded-full bg-sunsoft-400 border-2 border-white"></span>
        </div>
        <div>
          <h1 class="font-display font-extrabold text-xl text-skysoft-800 tracking-tight">LenteraHidup</h1>
          <p class="text-xs text-slate-500 font-medium">Ide • Progress • Keuangan</p>
        </div>
      </div>

      <!-- Mode Switcher (Pribadi vs Komunitas) -->
      <div class="px-4 pt-5 pb-2">
        <div class="p-1.5 rounded-2xl bg-skysoft-50 border border-skysoft-200 grid grid-cols-2 gap-1">
          <button onclick="switchSpace('pribadi')" id="sidebar-space-pribadi" class="py-2 px-3 rounded-xl text-xs font-semibold flex items-center justify-center gap-1.5 transition-all">
            <i data-lucide="user" class="w-3.5 h-3.5"></i> Pribadi
          </button>
          <button onclick="switchSpace('komunitas')" id="sidebar-space-komunitas" class="py-2 px-3 rounded-xl text-xs font-semibold flex items-center justify-center gap-1.5 transition-all">
            <i data-lucide="users" class="w-3.5 h-3.5"></i> Komunitas
          </button>
        </div>
      </div>

      <!-- Navigation Menu -->
      <nav class="flex-1 px-4 py-3 space-y-1.5 overflow-y-auto">
        <button onclick="navigate('dashboard')" data-nav="dashboard" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm text-slate-600 hover:bg-skysoft-50 transition-all">
          <i data-lucide="layout-dashboard" class="w-5 h-5"></i>
          <span>Beranda & Ringkasan</span>
        </button>
        <button onclick="navigate('ideas')" data-nav="ideas" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm text-slate-600 hover:bg-skysoft-50 transition-all">
          <i data-lucide="lightbulb" class="w-5 h-5"></i>
          <span>Bank Ide & Program</span>
        </button>
        <button onclick="navigate('targets')" data-nav="targets" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm text-slate-600 hover:bg-skysoft-50 transition-all">
          <i data-lucide="target" class="w-5 h-5"></i>
          <span>Target & Progress</span>
        </button>
        <button onclick="navigate('finance')" data-nav="finance" class="nav-btn w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm text-slate-600 hover:bg-skysoft-50 transition-all">
          <i data-lucide="wallet" class="w-5 h-5"></i>
          <span>Keuangan & Arus Kas</span>
        </button>
        <button onclick="openSyncModal()" class="w-full flex items-center gap-3 px-4 py-3 rounded-2xl text-sm text-slate-600 hover:bg-sunsoft-50 transition-all">
          <i data-lucide="cloud" class="w-5 h-5 text-skysoft-600"></i>
          <span>Sinkron Google & Backup</span>
        </button>
      </nav>

      <!-- Active User & Storage Status Card -->
      <div class="p-4 border-t border-skysoft-100 bg-gradient-to-b from-white to-skysoft-50/70">
        <button onclick="openProfileModal()" class="w-full flex items-center gap-3 p-2.5 rounded-2xl hover:bg-white border border-transparent hover:border-skysoft-200 transition-all text-left">
          <div id="sidebar-avatar" class="w-10 h-10 rounded-full bg-gradient-to-tr from-skysoft-600 to-sunsoft-400 text-white font-bold flex items-center justify-center text-sm shadow-sm shrink-0">
            AH
          </div>
          <div class="min-w-0 flex-1">
            <p id="sidebar-username" class="text-sm font-semibold text-slate-800 truncate">Ahmad Hidayat</p>
            <p id="sidebar-storage-badge" class="text-[11px] text-skysoft-700 flex items-center gap-1 truncate">
              <span class="w-2 h-2 rounded-full bg-emerald-500 inline-block"></span> Memori Perangkat
            </p>
          </div>
          <i data-lucide="chevrons-up-down" class="w-4 h-4 text-slate-400"></i>
        </button>
      </div>
    </aside>

    <!-- Main Content Area -->
    <div class="flex-1 lg:pl-72 flex flex-col pb-24 lg:pb-10">

      <!-- Top Header (Mobile, Tablet & Desktop Context Bar) -->
      <header class="sticky top-0 z-20 glass-header px-4 sm:px-6 lg:px-8 py-3.5">
        <div class="max-w-6xl mx-auto flex items-center justify-between gap-3">
          <!-- Mobile/Tablet Brand + Mode Switcher -->
          <div class="flex items-center gap-2.5 lg:hidden">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-skysoft-600 to-skysoft-500 flex items-center justify-center text-white shadow-sm">
              <i data-lucide="sun" class="w-5 h-5 text-sunsoft-300"></i>
            </div>
            <div>
              <h1 class="font-display font-bold text-base text-skysoft-800 leading-tight">LenteraHidup</h1>
              <div class="flex items-center gap-1 mt-0.5">
                <button onclick="switchSpace('pribadi')" id="mobile-space-pribadi" class="text-[11px] px-2 py-0.5 rounded-full font-semibold transition-all">Pribadi</button>
                <button onclick="switchSpace('komunitas')" id="mobile-space-komunitas" class="text-[11px] px-2 py-0.5 rounded-full font-semibold transition-all">Komunitas</button>
              </div>
            </div>
          </div>

          <!-- Desktop Page Title & Space Indicator -->
          <div class="hidden lg:flex items-center gap-3">
            <span id="header-space-pill" class="px-3 py-1 rounded-full text-xs font-semibold bg-skysoft-100 text-skysoft-700 border border-skysoft-200">
              Ruang Pribadi
            </span>
            <span class="text-slate-300">|</span>
            <p id="header-date" class="text-xs text-slate-500 font-medium"></p>
          </div>

          <!-- Right Actions: Sync Status, Notification Bell, Profile -->
          <div class="flex items-center gap-2 sm:gap-3">
            <!-- Google Sync Pill -->
            <button onclick="openSyncModal()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-skysoft-50 hover:bg-skysoft-100 text-skysoft-700 border border-skysoft-200 text-xs font-medium transition-all" title="Pengaturan Sinkronisasi Google & Perangkat">
              <i data-lucide="cloud" class="w-4 h-4 text-skysoft-600"></i>
              <span id="header-sync-label" class="hidden sm:inline">Lokal</span>
            </button>

            <!-- Notification Bell -->
            <button onclick="openNotifModal()" class="relative p-2.5 rounded-xl bg-sunsoft-50 hover:bg-sunsoft-100 text-sunsoft-600 border border-sunsoft-200 transition-all" title="Notifikasi & Pengingat Target">
              <i data-lucide="bell" class="w-5 h-5"></i>
              <span id="notif-badge" class="hidden absolute -top-1 -right-1 min-w-[18px] h-[18px] px-1 rounded-full bg-rose-500 text-white text-[10px] font-bold flex items-center justify-center shadow-sm">0</span>
            </button>

            <!-- Profile Switcher (Mobile/Tablet) -->
            <button onclick="openProfileModal()" class="lg:hidden flex items-center gap-1.5 pl-1.5 pr-2.5 py-1 rounded-full bg-white border border-skysoft-200 shadow-xs">
              <div id="mobile-avatar" class="w-7 h-7 rounded-full bg-gradient-to-tr from-skysoft-600 to-sunsoft-400 text-white text-xs font-bold flex items-center justify-center">AH</div>
              <i data-lucide="chevron-down" class="w-3.5 h-3.5 text-slate-500"></i>
            </button>
          </div>
        </div>
      </header>

      <!-- Main Dynamic View Container -->
      <main class="flex-1 px-4 sm:px-6 lg:px-8 py-6 max-w-6xl w-full mx-auto">
        <!-- SECTION: DASHBOARD -->
        <section id="view-dashboard" class="space-y-6">
          <!-- Welcome Hero Banner -->
          <div class="rounded-3xl p-6 sm:p-7 bg-gradient-to-r from-skysoft-600 via-skysoft-500 to-skysoft-600 text-white shadow-lg shadow-skysoft-200/70 relative overflow-hidden">
            <div class="absolute -right-10 -top-10 w-44 h-44 rounded-full bg-sunsoft-300/20 blur-xl"></div>
            <div class="absolute right-12 -bottom-12 w-36 h-36 rounded-full bg-white/10"></div>
            <div class="relative z-10 flex flex-col md:flex-row md:items-center md:justify-between gap-4">
              <div>
                <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-white/15 text-sunsoft-200 text-xs font-semibold mb-2 backdrop-blur-xs">
                  <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
                  <span id="hero-mode-text">Ruang Pribadi Aktif</span>
                </div>
                <h2 class="font-display text-2xl sm:text-3xl font-bold tracking-tight">
                  Assalamu'alaikum, <span id="hero-username" class="text-sunsoft-200">Ahmad</span>!
                </h2>
                <p id="hero-subtitle" class="text-skysoft-100 text-sm mt-1 max-w-xl">
                  Catat ide kebaikan, pantau langkah menuju target, dan kelola amanah keuangan dengan tenang.
                </p>
              </div>
              <div class="flex flex-wrap gap-2">
                <button onclick="openIdeaModal()" class="px-4 py-2.5 rounded-2xl bg-sunsoft-400 hover:bg-sunsoft-300 text-slate-900 font-semibold text-xs sm:text-sm flex items-center gap-1.5 shadow-sm transition-all cursor-pointer">
                  <i data-lucide="plus" class="w-4 h-4"></i> Ide Baru
                </button>
                <button onclick="openFinanceModal()" class="px-4 py-2.5 rounded-2xl bg-white/15 hover:bg-white/25 text-white font-semibold text-xs sm:text-sm flex items-center gap-1.5 border border-white/25 transition-all cursor-pointer">
                  <i data-lucide="wallet" class="w-4 h-4"></i> Catat Keuangan
                </button>
              </div>
            </div>
          </div>

          <!-- 4 Summary Cards -->
          <div class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-4 gap-4">
            <!-- Card 1: Total Ide -->
            <div onclick="navigate('ideas')" class="glass-card rounded-3xl p-5 cursor-pointer hover:border-skysoft-400 transition-all">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Bank Ide & Program</span>
                <div class="w-10 h-10 rounded-2xl bg-skysoft-100 text-skysoft-600 flex items-center justify-center">
                  <i data-lucide="lightbulb" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="stat-ideas-count" class="font-display text-3xl font-extrabold text-slate-800 mt-3">0</p>
              <p id="stat-ideas-sub" class="text-xs text-skysoft-700 mt-1 font-medium">0 ide siap dijalankan</p>
            </div>

            <!-- Card 2: Rata-rata Progress -->
            <div onclick="navigate('targets')" class="glass-card rounded-3xl p-5 cursor-pointer hover:border-sunsoft-400 transition-all">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Rata-rata Progress</span>
                <div class="w-10 h-10 rounded-2xl bg-sunsoft-100 text-sunsoft-600 flex items-center justify-center">
                  <i data-lucide="trending-up" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="stat-progress-avg" class="font-display text-3xl font-extrabold text-slate-800 mt-3">0%</p>
              <div class="w-full bg-slate-100 h-2 rounded-full mt-2 overflow-hidden">
                <div id="stat-progress-bar" class="bg-gradient-to-r from-skysoft-500 to-sunsoft-400 h-full rounded-full transition-all duration-500" style="width: 0%"></div>
              </div>
            </div>

            <!-- Card 3: Saldo Bersih -->
            <div onclick="navigate('finance')" class="glass-card rounded-3xl p-5 cursor-pointer hover:border-emerald-300 transition-all">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Saldo Keuangan</span>
                <div class="w-10 h-10 rounded-2xl bg-emerald-50 text-emerald-600 flex items-center justify-center">
                  <i data-lucide="coins" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="stat-balance" class="font-display text-2xl sm:text-2xl font-extrabold text-slate-800 mt-3 truncate">Rp 0</p>
              <p id="stat-finance-sub" class="text-xs text-slate-500 mt-1">Pemasukan - Pengeluaran</p>
            </div>

            <!-- Card 4: Pengingat Aktif -->
            <div onclick="openNotifModal()" class="glass-card rounded-3xl p-5 cursor-pointer hover:border-amber-300 transition-all">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase tracking-wider">Pengingat Target</span>
                <div class="w-10 h-10 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center">
                  <i data-lucide="bell-ring" class="w-5 h-5"></i>
                </div>
              </div>
              <p id="stat-reminders-count" class="font-display text-3xl font-extrabold text-slate-800 mt-3">0</p>
              <p id="stat-reminders-sub" class="text-xs text-amber-700 mt-1 font-medium">Cek tenggat waktu</p>
            </div>
          </div>

          <!-- Dashboard 2-Column Highlight: Priority Targets & Recent Transactions -->
          <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <!-- Priority Targets Preview -->
            <div class="glass-card rounded-3xl p-6">
              <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-6 rounded-full bg-sunsoft-400"></span>
                  <h3 class="font-display font-bold text-lg text-slate-800">Progress Target Utama</h3>
                </div>
                <button onclick="navigate('targets')" class="text-xs font-semibold text-skysoft-600 hover:text-skysoft-800 flex items-center gap-1">
                  Semua <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                </button>
              </div>
              <div id="dashboard-targets-list" class="space-y-3"></div>
            </div>

            <!-- Recent Financial Flow Preview -->
            <div class="glass-card rounded-3xl p-6">
              <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-2">
                  <span class="w-2.5 h-6 rounded-full bg-skysoft-500"></span>
                  <h3 class="font-display font-bold text-lg text-slate-800">Arus Kas Terakhir</h3>
                </div>
                <button onclick="navigate('finance')" class="text-xs font-semibold text-skysoft-600 hover:text-skysoft-800 flex items-center gap-1">
                  Detail <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                </button>
              </div>
              <div id="dashboard-finance-list" class="space-y-3"></div>
            </div>
          </div>
        </section>

        <!-- SECTION: IDEAS & PROGRAMS -->
        <section id="view-ideas" class="hidden space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div>
              <h2 class="font-display text-2xl font-bold text-slate-800">Bank Ide & Rencana Program</h2>
              <p class="text-sm text-slate-500">Simpan gagasan kajian kitab, program Ramadhan, konten pribadi, maupun agenda kebaikan.</p>
            </div>
            <button onclick="openIdeaModal()" class="px-5 py-3 rounded-2xl bg-gradient-to-r from-skysoft-600 to-skysoft-500 hover:from-skysoft-700 hover:to-skysoft-600 text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-md shadow-skysoft-200 transition-all">
              <i data-lucide="plus-circle" class="w-4 h-4"></i> Tambah Ide Baru
            </button>
          </div>

          <!-- Category Filter Pills & Search -->
          <div class="glass-card rounded-3xl p-4 flex flex-col md:flex-row gap-3 items-stretch md:items-center justify-between">
            <div class="flex items-center gap-2 overflow-x-auto pb-1 md:pb-0" id="idea-category-filters">
              <button onclick="setIdeaFilter('Semua')" class="idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-600 text-white">Semua</button>
              <button onclick="setIdeaFilter('Program Kitab')" class="idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Program Kitab</button>
              <button onclick="setIdeaFilter('Program Ramadhan')" class="idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Program Ramadhan</button>
              <button onclick="setIdeaFilter('Konten Pribadi')" class="idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Konten Pribadi</button>
              <button onclick="setIdeaFilter('Komunitas')" class="idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Komunitas</button>
              <button onclick="setIdeaFilter('Lainnya')" class="idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Lainnya</button>
            </div>
            <div class="relative min-w-[220px]">
              <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
              <input type="text" id="idea-search" oninput="renderIdeas()" placeholder="Cari judul atau konsep..." class="w-full pl-9 pr-4 py-2 rounded-xl bg-white border border-skysoft-200 text-xs focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
            </div>
          </div>

          <!-- Ideas Grid -->
          <div id="ideas-grid" class="grid grid-cols-1 md:grid-cols-2 xl:grid-cols-3 gap-4"></div>
        </section>

        <!-- SECTION: TARGETS & PROGRESS -->
        <section id="view-targets" class="hidden space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div>
              <h2 class="font-display text-2xl font-bold text-slate-800">Target & Pelacak Progress</h2>
              <p class="text-sm text-slate-500">Pantau langkah pencapaian tujuanmu dan aktifkan pengingat otomatis mendekati tenggat.</p>
            </div>
            <div class="flex flex-wrap gap-2">
              <button onclick="requestBrowserNotifPermission()" class="px-4 py-3 rounded-2xl bg-sunsoft-100 hover:bg-sunsoft-200 text-sunsoft-800 font-semibold text-xs sm:text-sm flex items-center gap-2 border border-sunsoft-300 transition-all">
                <i data-lucide="bell-ring" class="w-4 h-4"></i> Aktifkan Notifikasi HP/Laptop
              </button>
              <button onclick="openTargetModal()" class="px-5 py-3 rounded-2xl bg-gradient-to-r from-skysoft-600 to-skysoft-500 hover:from-skysoft-700 hover:to-skysoft-600 text-white font-semibold text-xs sm:text-sm flex items-center gap-2 shadow-md shadow-skysoft-200 transition-all">
                <i data-lucide="plus-circle" class="w-4 h-4"></i> Target Baru
              </button>
            </div>
          </div>

          <!-- Targets List -->
          <div id="targets-grid" class="grid grid-cols-1 lg:grid-cols-2 gap-5"></div>
        </section>

        <!-- SECTION: FINANCE (PEMASUKAN & PENGELUARAN) -->
        <section id="view-finance" class="hidden space-y-6">
          <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
            <div>
              <h2 class="font-display text-2xl font-bold text-slate-800">Catatan Keuangan Pribadi & Amanah</h2>
              <p class="text-sm text-slate-500">Catat setiap pemasukan dan pengeluaran lengkap dengan keterangan dari mana dan untuk apa.</p>
            </div>
            <button onclick="openFinanceModal()" class="px-5 py-3 rounded-2xl bg-gradient-to-r from-skysoft-600 to-skysoft-500 hover:from-skysoft-700 hover:to-skysoft-600 text-white font-semibold text-sm flex items-center justify-center gap-2 shadow-md shadow-skysoft-200 transition-all">
              <i data-lucide="plus-circle" class="w-4 h-4"></i> Catat Transaksi
            </button>
          </div>

          <!-- Finance Summary Cards -->
          <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div class="glass-card rounded-3xl p-5 border-l-4 border-l-emerald-500">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase">Total Pemasukan</span>
                <span class="p-2 rounded-xl bg-emerald-50 text-emerald-600"><i data-lucide="arrow-down-left" class="w-4 h-4"></i></span>
              </div>
              <p id="fin-total-in" class="font-display text-2xl font-extrabold text-emerald-600 mt-2">Rp 0</p>
              <p class="text-xs text-slate-400 mt-1">Sumber dana masuk</p>
            </div>

            <div class="glass-card rounded-3xl p-5 border-l-4 border-l-rose-500">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase">Total Pengeluaran</span>
                <span class="p-2 rounded-xl bg-rose-50 text-rose-600"><i data-lucide="arrow-up-right" class="w-4 h-4"></i></span>
              </div>
              <p id="fin-total-out" class="font-display text-2xl font-extrabold text-rose-600 mt-2">Rp 0</p>
              <p class="text-xs text-slate-400 mt-1">Keperluan & penggunaan dana</p>
            </div>

            <div class="glass-card rounded-3xl p-5 border-l-4 border-l-skysoft-600 bg-gradient-to-br from-white to-skysoft-50">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-500 uppercase">Saldo Akhir</span>
                <span class="p-2 rounded-xl bg-skysoft-100 text-skysoft-700"><i data-lucide="wallet" class="w-4 h-4"></i></span>
              </div>
              <p id="fin-balance" class="font-display text-2xl font-extrabold text-skysoft-800 mt-2">Rp 0</p>
              <p class="text-xs text-skysoft-700 mt-1 font-medium">Selisih pemasukan & pengeluaran</p>
            </div>
          </div>

          <!-- Visual Ratio Bar -->
          <div class="glass-card rounded-3xl p-5">
            <div class="flex items-center justify-between text-xs font-semibold mb-2">
              <span class="text-emerald-700" id="fin-ratio-in-label">Pemasukan: 0%</span>
              <span class="text-rose-700" id="fin-ratio-out-label">Pengeluaran: 0%</span>
            </div>
            <div class="w-full h-3.5 rounded-full bg-slate-100 overflow-hidden flex">
              <div id="fin-ratio-in-bar" class="bg-emerald-500 h-full transition-all duration-500" style="width: 50%"></div>
              <div id="fin-ratio-out-bar" class="bg-rose-400 h-full transition-all duration-500" style="width: 50%"></div>
            </div>
          </div>

          <!-- Filter & Transaction List -->
          <div class="glass-card rounded-3xl p-5 space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div class="flex items-center gap-2">
                <button onclick="setFinanceFilter('Semua')" class="fin-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-skysoft-600 text-white">Semua</button>
                <button onclick="setFinanceFilter('pemasukan')" class="fin-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Pemasukan</button>
                <button onclick="setFinanceFilter('pengeluaran')" class="fin-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-skysoft-50 text-slate-600 hover:bg-skysoft-100">Pengeluaran</button>
              </div>
              <div class="relative sm:w-64">
                <i data-lucide="search" class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2"></i>
                <input type="text" id="fin-search" oninput="renderFinance()" placeholder="Cari keterangan dari/untuk..." class="w-full pl-9 pr-4 py-2 rounded-xl bg-white border border-skysoft-200 text-xs focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
              </div>
            </div>

            <div id="finance-list" class="divide-y divide-skysoft-100"></div>
          </div>
        </section>
      </main>
    </div>

    <!-- Mobile / Tablet Bottom Navigation Bar -->
    <nav class="lg:hidden fixed bottom-0 inset-x-0 z-30 glass-header border-t border-skysoft-200 px-2 py-1.5">
      <div class="max-w-md mx-auto grid grid-cols-4 gap-1">
        <button onclick="navigate('dashboard')" data-nav="dashboard" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-[11px] font-medium text-slate-500">
          <span class="icon-pill p-1.5 rounded-xl mb-0.5 transition-all"><i data-lucide="layout-dashboard" class="w-5 h-5"></i></span>
          <span>Beranda</span>
        </button>
        <button onclick="navigate('ideas')" data-nav="ideas" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-[11px] font-medium text-slate-500">
          <span class="icon-pill p-1.5 rounded-xl mb-0.5 transition-all"><i data-lucide="lightbulb" class="w-5 h-5"></i></span>
          <span>Ide</span>
        </button>
        <button onclick="navigate('targets')" data-nav="targets" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-[11px] font-medium text-slate-500">
          <span class="icon-pill p-1.5 rounded-xl mb-0.5 transition-all"><i data-lucide="target" class="w-5 h-5"></i></span>
          <span>Target</span>
        </button>
        <button onclick="navigate('finance')" data-nav="finance" class="mobile-nav-btn flex flex-col items-center justify-center py-1.5 rounded-2xl text-[11px] font-medium text-slate-500">
          <span class="icon-pill p-1.5 rounded-xl mb-0.5 transition-all"><i data-lucide="wallet" class="w-5 h-5"></i></span>
          <span>Keuangan</span>
        </button>
      </div>
    </nav>
  </div>

  <!-- ==================== MODALS ==================== -->

  <!-- 1. Modal Tambah/Edit Ide -->
  <div id="modal-idea" class="hidden fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl p-6 shadow-2xl border border-skysoft-200 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-skysoft-100">
        <h3 id="modal-idea-title" class="font-display text-lg font-bold text-slate-800">Tambah Ide / Program Baru</h3>
        <button onclick="closeModal('modal-idea')" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form id="form-idea" onsubmit="saveIdea(event)" class="space-y-4 mt-4">
        <input type="hidden" id="idea-id" />
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Judul Ide / Program *</label>
          <input type="text" id="idea-title" required placeholder="Contoh: Kajian Kitab Riyadhus Shalihin Pekanan" class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori</label>
            <select id="idea-category" class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-skysoft-400">
              <option value="Program Kitab">Program Kitab</option>
              <option value="Program Ramadhan">Program Ramadhan</option>
              <option value="Konten Pribadi">Konten Pribadi</option>
              <option value="Komunitas">Komunitas</option>
              <option value="Lainnya">Lainnya</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Status</label>
            <select id="idea-status" class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-skysoft-400">
              <option value="Draft">Draft / Gagasan</option>
              <option value="Direncanakan">Direncanakan</option>
              <option value="Berjalan">Sedang Berjalan</option>
              <option value="Selesai">Selesai</option>
            </select>
          </div>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Estimasi Waktu / Jadwal</label>
            <input type="text" id="idea-timeframe" placeholder="Contoh: Ramadhan 1448 H / Pekan Depan" class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Prioritas</label>
            <select id="idea-priority" class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-skysoft-400">
              <option value="Tinggi">Tinggi (Utama)</option>
              <option value="Sedang" selected>Sedang</option>
              <option value="Santai">Santai</option>
            </select>
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Deskripsi & Konsep Singkat</label>
          <textarea id="idea-desc" rows="3" placeholder="Tuliskan poin-poin konsep, tujuan, atau bahan yang dibutuhkan..." class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400"></textarea>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('modal-idea')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">Batal</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-skysoft-600 hover:bg-skysoft-700 text-white shadow-sm">Simpan Ide</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 2. Modal Tambah/Edit Target & Progress -->
  <div id="modal-target" class="hidden fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl p-6 shadow-2xl border border-skysoft-200 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-skysoft-100">
        <h3 id="modal-target-title" class="font-display text-lg font-bold text-slate-800">Buat Target Baru</h3>
        <button onclick="closeModal('modal-target')" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form id="form-target" onsubmit="saveTarget(event)" class="space-y-4 mt-4">
        <input type="hidden" id="target-id" />
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Nama Target / Tujuan *</label>
          <input type="text" id="target-title" required placeholder="Contoh: Khatam Ringkasan Kitab & 12 Video Konten" class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Tenggat Waktu (Deadline) *</label>
            <input type="date" id="target-deadline" required class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Progress Saat Ini (<span id="target-progress-val">0</span>%)</label>
            <input type="range" id="target-progress" min="0" max="100" value="0" oninput="document.getElementById('target-progress-val').textContent=this.value" class="w-full mt-2" />
          </div>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Langkah / Tahapan Kecil (Pisahkan dengan koma)</label>
          <input type="text" id="target-milestones" placeholder="Contoh: Susun materi, Rekaman awal, Editing, Publikasi" class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          <p class="text-[11px] text-slate-400 mt-1">Opsional: akan tampil sebagai daftar centang di kartu target.</p>
        </div>
        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Catatan Motivasi / Keterangan</label>
          <textarea id="target-note" rows="2" placeholder="Kenapa target ini penting untukmu atau komunitas?" class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400"></textarea>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('modal-target')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">Batal</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-skysoft-600 hover:bg-skysoft-700 text-white shadow-sm">Simpan Target</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 3. Modal Catat Keuangan -->
  <div id="modal-finance" class="hidden fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl p-6 shadow-2xl border border-skysoft-200 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-skysoft-100">
        <h3 class="font-display text-lg font-bold text-slate-800">Catat Pemasukan / Pengeluaran</h3>
        <button onclick="closeModal('modal-finance')" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <form id="form-finance" onsubmit="saveFinance(event)" class="space-y-4 mt-4">
        <div class="grid grid-cols-2 gap-2 p-1 rounded-2xl bg-slate-100">
          <label class="cursor-pointer">
            <input type="radio" name="fin-type" value="pemasukan" checked onchange="updateFinanceTypeHint()" class="peer sr-only" />
            <div class="py-2.5 text-center rounded-xl text-xs font-bold text-slate-600 peer-checked:bg-emerald-500 peer-checked:text-white transition-all">
              + Pemasukan
            </div>
          </label>
          <label class="cursor-pointer">
            <input type="radio" name="fin-type" value="pengeluaran" onchange="updateFinanceTypeHint()" class="peer sr-only" />
            <div class="py-2.5 text-center rounded-xl text-xs font-bold text-slate-600 peer-checked:bg-rose-500 peer-checked:text-white transition-all">
              - Pengeluaran
            </div>
          </label>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Nominal (Rp) *</label>
            <input type="number" id="fin-amount" required min="1" placeholder="Contoh: 250000" class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm font-semibold focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 mb-1">Tanggal *</label>
            <input type="date" id="fin-date" required class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 mb-1">Kategori</label>
          <select id="fin-category" class="w-full px-3.5 py-2.5 rounded-xl border border-skysoft-200 text-sm bg-white focus:outline-none focus:ring-2 focus:ring-skysoft-400">
            <option value="Gaji / Honor">Gaji / Honor</option>
            <option value="Infaq / Donasi">Infaq / Donasi</option>
            <option value="Konsumsi & Harian">Konsumsi & Harian</option>
            <option value="Program & Dakwah">Program & Dakwah</option>
            <option value="Alat & Konten">Alat & Konten</option>
            <option value="Tabungan / Cadangan">Tabungan / Cadangan</option>
            <option value="Lainnya">Lainnya</option>
          </select>
        </div>

        <div>
          <label id="fin-desc-label" class="block text-xs font-semibold text-slate-700 mb-1">Deskripsi Singkat (Dari mana / Untuk apa) *</label>
          <input type="text" id="fin-desc" required placeholder="Contoh: Honor mengisi kajian & pelatihan di sekolah" class="w-full px-4 py-2.5 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
        </div>

        <div class="flex justify-end gap-2 pt-2">
          <button type="button" onclick="closeModal('modal-finance')" class="px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100">Batal</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl text-sm font-semibold bg-skysoft-600 hover:bg-skysoft-700 text-white shadow-sm">Simpan Catatan</button>
        </div>
      </form>
    </div>
  </div>

  <!-- 4. Modal Profil Pengguna & Komunitas -->
  <div id="modal-profile" class="hidden fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-md rounded-t-3xl sm:rounded-3xl p-6 shadow-2xl border border-skysoft-200 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-skysoft-100">
        <h3 class="font-display text-lg font-bold text-slate-800">Akun Pengguna & Ruang</h3>
        <button onclick="closeModal('modal-profile')" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>

      <div class="mt-4 space-y-4">
        <p class="text-xs text-slate-500">Pilih profil pengguna aktif atau tambahkan anggota baru (cocok dipakai bergantian atau bersama tim komunitas):</p>

        <div id="users-list" class="space-y-2"></div>

        <form onsubmit="addNewUser(event)" class="pt-3 border-t border-skysoft-100 space-y-2.5">
          <p class="text-xs font-bold text-slate-700">Tambah Pengguna / Anggota Baru</p>
          <input type="text" id="new-user-name" required placeholder="Nama lengkap / panggilan" class="w-full px-3.5 py-2 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          <input type="email" id="new-user-email" placeholder="Email Google (opsional, misal: nama@gmail.com)" class="w-full px-3.5 py-2 rounded-xl border border-skysoft-200 text-sm focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
          <button type="submit" class="w-full py-2.5 rounded-xl bg-skysoft-600 hover:bg-skysoft-700 text-white text-xs font-semibold">Tambah & Gunakan Profil</button>
        </form>
      </div>
    </div>
  </div>

  <!-- 5. Modal Sinkronisasi Google Sheets & Penyimpanan -->
  <div id="modal-sync" class="hidden fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-2xl rounded-t-3xl sm:rounded-3xl p-6 shadow-2xl border border-skysoft-200 max-h-[90vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-skysoft-100">
        <div class="flex items-center gap-2.5">
          <div class="w-9 h-9 rounded-xl bg-skysoft-100 text-skysoft-600 flex items-center justify-center">
            <i data-lucide="cloud" class="w-5 h-5"></i>
          </div>
          <div>
            <h3 class="font-display text-lg font-bold text-slate-800">Sinkronisasi Google & Penyimpanan</h3>
            <p class="text-xs text-slate-500">Sambungkan HP, Tab, dan Laptop lewat Google Sheets atau simpan di perangkat</p>
          </div>
        </div>
        <button onclick="closeModal('modal-sync')" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>

      <div class="mt-4 space-y-5">
        <!-- Storage Mode Selection -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div onclick="setStorageMode('local')" id="card-mode-local" class="p-4 rounded-2xl border-2 cursor-pointer transition-all">
            <div class="flex items-center justify-between mb-1">
              <span class="font-bold text-sm text-slate-800 flex items-center gap-1.5"><i data-lucide="smartphone" class="w-4 h-4 text-skysoft-600"></i> Memori Perangkat</span>
              <span id="badge-mode-local" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700">Aktif</span>
            </div>
            <p class="text-xs text-slate-500">Data tersimpan cepat & offline langsung di browser HP/Tab/Laptop ini.</p>
          </div>

          <div onclick="setStorageMode('gsheet')" id="card-mode-gsheet" class="p-4 rounded-2xl border-2 cursor-pointer transition-all">
            <div class="flex items-center justify-between mb-1">
              <span class="font-bold text-sm text-slate-800 flex items-center gap-1.5"><i data-lucide="table" class="w-4 h-4 text-emerald-600"></i> Google Sheets (Cloud)</span>
              <span id="badge-mode-gsheet" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-600">Opsional</span>
            </div>
            <p class="text-xs text-slate-500">Sinkron antar HP, Tab & Laptop lewat akun Google & Google Spreadsheet.</p>
          </div>
        </div>

        <!-- Google Sheets Setup Section -->
        <div class="p-4 rounded-2xl bg-skysoft-50/70 border border-skysoft-200 space-y-3">
          <label class="block text-xs font-bold text-skysoft-800">URL Web App Google Apps Script (Untuk Sync Otomatis ke Google Sheet)</label>
          <div class="flex flex-col sm:flex-row gap-2">
            <input type="url" id="gsheet-url-input" placeholder="https://script.google.com/macros/s/.../exec" class="flex-1 px-3.5 py-2.5 rounded-xl bg-white border border-skysoft-200 text-xs focus:outline-none focus:ring-2 focus:ring-skysoft-400" />
            <button onclick="saveGsheetUrl()" class="px-4 py-2.5 rounded-xl bg-skysoft-600 hover:bg-skysoft-700 text-white text-xs font-semibold whitespace-nowrap">Simpan URL</button>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="syncPushToGoogleSheet()" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold flex items-center gap-1.5">
              <i data-lucide="upload-cloud" class="w-3.5 h-3.5"></i> Kirim Data ke Google Sheet
            </button>
            <button onclick="syncPullFromGoogleSheet()" class="px-3.5 py-2 rounded-xl bg-white hover:bg-skysoft-100 text-skysoft-700 border border-skysoft-200 text-xs font-semibold flex items-center gap-1.5">
              <i data-lucide="download-cloud" class="w-3.5 h-3.5"></i> Ambil Data dari Google Sheet
            </button>
          </div>

          <!-- Collapsible Guide for Apps Script -->
          <details class="pt-2">
            <summary class="text-xs font-semibold text-skysoft-700 cursor-pointer hover:underline">Lihat Cara Menghubungkan ke Google Sheet (Cukup 2 Menit)</summary>
            <div class="mt-2 p-3 rounded-xl bg-white border border-skysoft-100 text-xs text-slate-600 space-y-2">
              <ol class="list-decimal list-inside space-y-1">
                <li>Buka <b>Google Drive</b> lewat akun Google-mu, buat <b>Google Spreadsheet</b> baru.</li>
                <li>Klik menu <b>Ekstensi (Extensions) &rarr; Apps Script</b>.</li>
                <li>Hapus kode bawaan, lalu tempel kode di bawah ini dan klik <b>Terapkan (Deploy) &rarr; Deployment baru &rarr; Aplikasi Web</b> (Akses: <i>Siapa saja / Anyone</i>).</li>
                <li>Salin URL Web App yang muncul dan tempel di kolom atas!</li>
              </ol>
              <div class="relative">
                <pre id="apps-script-snippet" class="p-3 rounded-xl bg-slate-900 text-skysoft-100 text-[11px] overflow-x-auto leading-relaxed">function doGet(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  var val = sheet.getRange("A1").getValue();
  return ContentService.createTextOutput(val || "{}").setMimeType(ContentService.MimeType.JSON);
}
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheets()[0];
  sheet.getRange("A1").setValue(e.postData.contents);
  return ContentService.createTextOutput(JSON.stringify({status:"ok"})).setMimeType(ContentService.MimeType.JSON);
}</pre>
                <button onclick="copyAppsScript()" class="mt-2 px-3 py-1.5 rounded-lg bg-sunsoft-400 hover:bg-sunsoft-300 text-slate-900 font-semibold text-[11px]">Salin Kode Apps Script</button>
              </div>
            </div>
          </details>
        </div>

        <!-- Manual Backup / Restore / Reset -->
        <div class="pt-2 border-t border-skysoft-100 flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap gap-2">
            <button onclick="exportBackupJSON()" class="px-3.5 py-2 rounded-xl bg-sunsoft-100 hover:bg-sunsoft-200 text-sunsoft-800 text-xs font-semibold flex items-center gap-1.5">
              <i data-lucide="download" class="w-3.5 h-3.5"></i> Unduh File Backup
            </button>
            <label class="px-3.5 py-2 rounded-xl bg-skysoft-100 hover:bg-skysoft-200 text-skysoft-800 text-xs font-semibold flex items-center gap-1.5 cursor-pointer">
              <i data-lucide="upload" class="w-3.5 h-3.5"></i> Pulihkan Backup
              <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
            </label>
          </div>
          <button onclick="resetDemoData()" class="px-3 py-2 rounded-xl text-xs font-semibold text-rose-600 hover:bg-rose-50">
            Reset Data Contoh
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 6. Modal Notifikasi & Pengingat -->
  <div id="modal-notif" class="hidden fixed inset-0 z-50 bg-slate-900/40 backdrop-blur-xs flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-white w-full sm:max-w-md rounded-t-3xl sm:rounded-3xl p-6 shadow-2xl border border-skysoft-200 max-h-[85vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-4 border-b border-skysoft-100">
        <div class="flex items-center gap-2">
          <i data-lucide="bell-ring" class="w-5 h-5 text-sunsoft-500"></i>
          <h3 class="font-display text-lg font-bold text-slate-800">Pusat Pengingat Target</h3>
        </div>
        <button onclick="closeModal('modal-notif')" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <div id="notif-list" class="mt-4 space-y-3"></div>
      <div class="mt-4 pt-3 border-t border-skysoft-100 flex justify-between items-center">
        <button onclick="requestBrowserNotifPermission()" class="text-xs font-semibold text-skysoft-600 hover:underline">Izinkan Notifikasi Perangkat</button>
        <button onclick="closeModal('modal-notif')" class="px-4 py-2 rounded-xl bg-skysoft-600 text-white text-xs font-semibold">Tutup</button>
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    const STORAGE_KEY = 'lenterahidup_app_v1';

    // Default Initial State with Relatable Indonesian Examples
    function getDefaultState() {
      const today = new Date();
      const plusDays = (d) => {
        const dt = new Date(today);
        dt.setDate(dt.getDate() + d);
        return dt.toISOString().split('T')[0];
      };
      const minusDays = (d) => {
        const dt = new Date(today);
        dt.setDate(dt.getDate() - d);
        return dt.toISOString().split('T')[0];
      };

      return {
        activeSpace: 'pribadi', // 'pribadi' | 'komunitas'
        activeUserId: 'u1',
        storageMode: 'local', // 'local' | 'gsheet'
        gsheetUrl: '',
        users: [
          { id: 'u1', name: 'Ahmad Hidayat', email: 'ahmad@gmail.com', role: 'Admin Pribadi & Koordinator' },
          { id: 'u2', name: 'Siti Aminah', email: 'siti.aminah@gmail.com', role: 'Anggota Tim Kajian' }
        ],
        pribadi: {
          ideas: [
            {
              id: 'i1',
              title: 'Program Kajian Kitab Adabul Mufrad Pekanan',
              category: 'Program Kitab',
              status: 'Berjalan',
              timeframe: 'Setiap Ahad Pagi',
              priority: 'Tinggi',
              desc: 'Merangkum 3 hadits adab setiap pekan untuk dibagikan dalam bentuk catatan ringkas dan audio 5 menit.'
            },
            {
              id: 'i2',
              title: 'Rangkaian Konten Reels & Kultum Ramadhan',
              category: 'Program Ramadhan',
              status: 'Direncanakan',
              timeframe: 'Menjelang Ramadhan',
              priority: 'Tinggi',
              desc: '30 topik singkat seputar fiqih praktis puasa, manajemen waktu ibadah, dan refleksi ayat pilihan.'
            },
            {
              id: 'i3',
              title: 'Seri Tulisan Refleksi Harian & Pengembangan Diri',
              category: 'Konten Pribadi',
              status: 'Draft',
              timeframe: '2x Sebulan',
              priority: 'Sedang',
              desc: 'Menulis catatan hikmah dari buku yang dibaca dan pengalaman keseharian agar bermanfaat untuk orang lain.'
            }
          ],
          targets: [
            {
              id: 't1',
              title: 'Menyelesaikan 15 Modul Ringkasan Kitab & Konten',
              deadline: plusDays(5),
              progress: 70,
              milestones: [
                { text: 'Menentukan daftar bab utama', done: true },
                { text: 'Menulis 10 ringkasan pertama', done: true },
                { text: 'Desain slide infografis lembut', done: true },
                { text: 'Finalisasi 5 modul terakhir', done: false }
              ],
              note: 'Konsisten 30 menit setiap selesai Subuh.'
            },
            {
              id: 't2',
              title: 'Dana Darurat & Tabungan Program Ramadhan',
              deadline: plusDays(25),
              progress: 45,
              milestones: [
                { text: 'Buka pos tabungan terpisah', done: true },
                { text: 'Sisihkan 20% dari pemasukan bulanan', done: false }
              ],
              note: 'Supaya persiapan kegiatan sosial lebih tenang.'
            }
          ],
          finance: [
            {
              id: 'f1',
              type: 'pemasukan',
              amount: 3500000,
              category: 'Gaji / Honor',
              date: minusDays(4),
              desc: 'Gaji & honor mengajar bulan ini'
            },
            {
              id: 'f2',
              type: 'pengeluaran',
              amount: 450000,
              category: 'Program & Dakwah',
              date: minusDays(2),
              desc: 'Membeli 3 kitab rujukan kajian & buku catatan'
            },
            {
              id: 'f3',
              type: 'pengeluaran',
              amount: 600000,
              category: 'Konsumsi & Harian',
              date: minusDays(1),
              desc: 'Belanja kebutuhan dapur & transportasi pekan ini'
            },
            {
              id: 'f4',
              type: 'pemasukan',
              amount: 750000,
              category: 'Gaji / Honor',
              date: minusDays(0),
              desc: 'Honor mengisi pelatihan & pembuatan modul'
            }
          ]
        },
        komunitas: {
          ideas: [
            {
              id: 'ci1',
              title: 'Tebar Takjil & Buka Bersama Jamaah Muda',
              category: 'Program Ramadhan',
              status: 'Direncanakan',
              timeframe: 'Pekan ke-2 Ramadhan',
              priority: 'Tinggi',
              desc: 'Kolaborasi pemuda dan donatur sekitar untuk membagikan 200 paket berbuka sehat.'
            },
            {
              id: 'ci2',
              title: 'Kelas Tahsin & Diskusi Kitab Dasar Bersama',
              category: 'Komunitas',
              status: 'Berjalan',
              timeframe: 'Setiap Malam Jumat',
              priority: 'Tinggi',
              desc: 'Membuka ruang belajar nyaman untuk semua kalangan usia.'
            }
          ],
          targets: [
            {
              id: 'ct1',
              title: 'Himpun 200 Paket Sembako & Takjil Komunitas',
              deadline: plusDays(12),
              progress: 60,
              milestones: [
                { text: 'Bentuk panitia kecil', done: true },
                { text: 'Sebar poster donasi soft biru-kuning', done: true },
                { text: 'Belanja logistik & pengemasan', done: false }
              ],
              note: 'Transparansi pemasukan & pengeluaran dicatat rutin.'
            }
          ],
          finance: [
            {
              id: 'cf1',
              type: 'pemasukan',
              amount: 2500000,
              category: 'Infaq / Donasi',
              date: minusDays(3),
              desc: 'Infaq awal dari jamaah & anggota komunitas'
            },
            {
              id: 'cf2',
              type: 'pengeluaran',
              amount: 850000,
              category: 'Program & Dakwah',
              date: minusDays(1),
              desc: 'DP konsumsi kajian & cetak buku panduan peserta'
            }
          ]
        }
      };
    }

    let state = loadState();
    let currentView = 'dashboard';
    let ideaFilter = 'Semua';
    let financeFilter = 'Semua';

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (parsed && parsed.pribadi && parsed.komunitas) return parsed;
        }
      } catch (e) {
        console.error('Gagal memuat data lokal:', e);
      }
      return getDefaultState();
    }

    function saveState(autoPush = true) {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch (e) {
        showToast('Memori perangkat penuh, silakan unduh backup.', 'warning');
      }
      renderAll();
      if (autoPush && state.storageMode === 'gsheet' && state.gsheetUrl) {
        syncPushToGoogleSheet(true);
      }
    }

    function getCurrentSpaceData() {
      return state[state.activeSpace];
    }

    function getActiveUser() {
      return state.users.find(u => u.id === state.activeUserId) || state.users[0];
    }

    // Formatting Helpers
    function formatRupiah(num) {
      return 'Rp ' + Number(num || 0).toLocaleString('id-ID');
    }

    function getInitials(name) {
      return (name || 'U')
        .split(' ')
        .map(w => w[0])
        .slice(0, 2)
        .join('')
        .toUpperCase();
    }

    function getDaysRemaining(dateStr) {
      if (!dateStr) return 999;
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const target = new Date(dateStr + 'T00:00:00');
      const diff = target - today;
      return Math.ceil(diff / (1000 * 60 * 60 * 24));
    }

    function escapeHtml(str) {
      return String(str || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');
    }

    // Navigation & Space Switching
    function navigate(view) {
      currentView = view;
      ['dashboard', 'ideas', 'targets', 'finance'].forEach(v => {
        const el = document.getElementById('view-' + v);
        if (el) el.classList.toggle('hidden', v !== view);
      });

      document.querySelectorAll('.nav-btn').forEach(btn => {
        btn.classList.toggle('nav-active', btn.dataset.nav === view);
      });
      document.querySelectorAll('.mobile-nav-btn').forEach(btn => {
        btn.classList.toggle('mobile-nav-active', btn.dataset.nav === view);
      });

      window.scrollTo({ top: 0, behavior: 'smooth' });
      lucide.createIcons();
    }

    function switchSpace(space) {
      state.activeSpace = space;
      saveState(false);
      showToast(space === 'pribadi' ? 'Beralih ke Ruang Pribadi' : 'Beralih ke Ruang Komunitas', 'info');
    }

    // Render Everything
    function renderAll() {
      updateHeaderAndSidebar();
      renderDashboard();
      renderIdeas();
      renderTargets();
      renderFinance();
      renderNotifications();
      lucide.createIcons();
    }

    function updateHeaderAndSidebar() {
      const user = getActiveUser();
      const initials = getInitials(user.name);
      const isPribadi = state.activeSpace === 'pribadi';

      // Avatars & Names
      document.getElementById('sidebar-avatar').textContent = initials;
      document.getElementById('mobile-avatar').textContent = initials;
      document.getElementById('sidebar-username').textContent = user.name;
      document.getElementById('hero-username').textContent = user.name.split(' ')[0];

      // Date
      const now = new Date();
      document.getElementById('header-date').textContent = now.toLocaleDateString('id-ID', {
        weekday: 'long', day: 'numeric', month: 'long', year: 'numeric'
      });

      // Space Pills
      const sPribadi = document.getElementById('sidebar-space-pribadi');
      const sKomunitas = document.getElementById('sidebar-space-komunitas');
      const mPribadi = document.getElementById('mobile-space-pribadi');
      const mKomunitas = document.getElementById('mobile-space-komunitas');

      if (isPribadi) {
        sPribadi.className = 'py-2 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-1.5 bg-skysoft-600 text-white shadow-xs transition-all';
        sKomunitas.className = 'py-2 px-3 rounded-xl text-xs font-semibold flex items-center justify-center gap-1.5 text-slate-600 hover:bg-white transition-all';
        mPribadi.className = 'text-[11px] px-2.5 py-0.5 rounded-full font-bold bg-skysoft-600 text-white';
        mKomunitas.className = 'text-[11px] px-2.5 py-0.5 rounded-full font-semibold bg-skysoft-50 text-slate-600';
        document.getElementById('header-space-pill').textContent = 'Ruang Pribadi';
        document.getElementById('header-space-pill').className = 'px-3 py-1 rounded-full text-xs font-semibold bg-skysoft-100 text-skysoft-700 border border-skysoft-200';
        document.getElementById('hero-mode-text').textContent = 'Ruang Pribadi Aktif';
        document.getElementById('hero-subtitle').textContent = 'Catat ide kebaikan, pantau langkah menuju target, dan kelola keuangan pribadimu dengan tenang.';
      } else {
        sKomunitas.className = 'py-2 px-3 rounded-xl text-xs font-bold flex items-center justify-center gap-1.5 bg-sunsoft-400 text-slate-900 shadow-xs transition-all';
        sPribadi.className = 'py-2 px-3 rounded-xl text-xs font-semibold flex items-center justify-center gap-1.5 text-slate-600 hover:bg-white transition-all';
        mKomunitas.className = 'text-[11px] px-2.5 py-0.5 rounded-full font-bold bg-sunsoft-400 text-slate-900';
        mPribadi.className = 'text-[11px] px-2.5 py-0.5 rounded-full font-semibold bg-skysoft-50 text-slate-600';
        document.getElementById('header-space-pill').textContent = 'Ruang Komunitas';
        document.getElementById('header-space-pill').className = 'px-3 py-1 rounded-full text-xs font-semibold bg-sunsoft-100 text-sunsoft-800 border border-sunsoft-300';
        document.getElementById('hero-mode-text').textContent = 'Ruang Komunitas • Kolaborasi Kebaikan';
        document.getElementById('hero-subtitle').textContent = 'Kelola ide program bersama, pantau target kegiatan jamaah/tim, dan catat amanah kas secara transparan.';
      }

      // Sync Status Labels
      const isGsheet = state.storageMode === 'gsheet';
      document.getElementById('header-sync-label').textContent = isGsheet ? 'Google Sheet' : 'Lokal';
      document.getElementById('sidebar-storage-badge').innerHTML = isGsheet
        ? '<span class="w-2 h-2 rounded-full bg-skysoft-500 inline-block"></span> Google Sheets Sync'
        : '<span class="w-2 h-2 rounded-full bg-emerald-500 inline-block"></span> Memori Perangkat';
    }

    // Dashboard Rendering
    function renderDashboard() {
      const data = getCurrentSpaceData();
      const ideas = data.ideas || [];
      const targets = data.targets || [];
      const finance = data.finance || [];

      // Stats
      document.getElementById('stat-ideas-count').textContent = ideas.length;
      const activeIdeas = ideas.filter(i => i.status !== 'Selesai').length;
      document.getElementById('stat-ideas-sub').textContent = `${activeIdeas} ide aktif direncanakan/berjalan`;

      const avgProgress = targets.length
        ? Math.round(targets.reduce((acc, t) => acc + Number(t.progress || 0), 0) / targets.length)
        : 0;
      document.getElementById('stat-progress-avg').textContent = avgProgress + '%';
      document.getElementById('stat-progress-bar').style.width = avgProgress + '%';

      const totalIn = finance.filter(f => f.type === 'pemasukan').reduce((s, f) => s + Number(f.amount), 0);
      const totalOut = finance.filter(f => f.type === 'pengeluaran').reduce((s, f) => s + Number(f.amount), 0);
      const balance = totalIn - totalOut;
      document.getElementById('stat-balance').textContent = formatRupiah(balance);
      document.getElementById('stat-finance-sub').textContent = `Masuk ${formatRupiah(totalIn)}`;

      // Priority Targets Preview
      const tList = document.getElementById('dashboard-targets-list');
      if (targets.length === 0) {
        tList.innerHTML = `<p class="text-xs text-slate-400 py-6 text-center">Belum ada target ditetapkan. Klik "Target & Progress" untuk memulai.</p>`;
      } else {
        tList.innerHTML = targets.slice(0, 3).map(t => {
          const days = getDaysRemaining(t.deadline);
          const badge = t.progress >= 100
            ? '<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700">Tercapai</span>'
            : days < 0
              ? '<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-rose-100 text-rose-700">Terlewat</span>'
              : days <= 7
                ? `<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-700">${days} hari lagi</span>`
                : `<span class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-skysoft-100 text-skysoft-700">${days} hari lagi</span>`;

          return `
            <div class="p-3.5 rounded-2xl bg-skysoft-50/60 border border-skysoft-100">
              <div class="flex items-center justify-between gap-2 mb-1.5">
                <p class="text-sm font-semibold text-slate-800 truncate">${escapeHtml(t.title)}</p>
                ${badge}
              </div>
              <div class="flex items-center gap-3">
                <div class="flex-1 bg-white h-2.5 rounded-full overflow-hidden border border-skysoft-100">
                  <div class="bg-gradient-to-r from-skysoft-500 to-sunsoft-400 h-full rounded-full" style="width: ${t.progress}%"></div>
                </div>
                <span class="text-xs font-bold text-skysoft-800 w-9 text-right">${t.progress}%</span>
              </div>
            </div>
          `;
        }).join('');
      }

      // Recent Finance Preview
      const fList = document.getElementById('dashboard-finance-list');
      if (finance.length === 0) {
        fList.innerHTML = `<p class="text-xs text-slate-400 py-6 text-center">Belum ada catatan transaksi keuangan.</p>`;
      } else {
        const sortedFin = [...finance].sort((a, b) => (b.date || '').localeCompare(a.date || ''));
        fList.innerHTML = sortedFin.slice(0, 4).map(f => {
          const isIn = f.type === 'pemasukan';
          return `
            <div class="flex items-center justify-between gap-3 p-3 rounded-2xl bg-white/80 border border-skysoft-100">
              <div class="flex items-center gap-3 min-w-0">
                <div class="w-9 h-9 rounded-xl flex items-center justify-center shrink-0 ${isIn ? 'bg-emerald-50 text-emerald-600' : 'bg-rose-50 text-rose-600'}">
                  <i data-lucide="${isIn ? 'arrow-down-left' : 'arrow-up-right'}" class="w-4 h-4"></i>
                </div>
                <div class="min-w-0">
                  <p class="text-xs sm:text-sm font-semibold text-slate-800 truncate">${escapeHtml(f.desc)}</p>
                  <p class="text-[11px] text-slate-400">${escapeHtml(f.category)} • ${f.date}</p>
                </div>
              </div>
              <span class="text-xs sm:text-sm font-bold whitespace-nowrap ${isIn ? 'text-emerald-600' : 'text-rose-600'}">
                ${isIn ? '+' : '-'} ${formatRupiah(f.amount)}
              </span>
            </div>
          `;
        }).join('');
      }
    }

    // Ideas Module
    function setIdeaFilter(cat) {
      ideaFilter = cat;
      document.querySelectorAll('.idea-filter-btn').forEach(btn => {
        const active = btn.textContent.trim() === cat;
        btn.className = active
          ? 'idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-600 text-white'
          : 'idea-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold whitespace-nowrap bg-skysoft-50 text-slate-600 hover:bg-skysoft-100';
      });
      renderIdeas();
    }

    function renderIdeas() {
      const data = getCurrentSpaceData();
      const query = (document.getElementById('idea-search')?.value || '').toLowerCase();
      const grid = document.getElementById('ideas-grid');

      const filtered = (data.ideas || []).filter(item => {
        const matchCat = ideaFilter === 'Semua' || item.category === ideaFilter;
        const matchQuery = !query || item.title.toLowerCase().includes(query) || (item.desc || '').toLowerCase().includes(query);
        return matchCat && matchQuery;
      });

      if (filtered.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full glass-card rounded-3xl p-10 text-center">
            <div class="w-12 h-12 rounded-2xl bg-sunsoft-100 text-sunsoft-600 flex items-center justify-center mx-auto mb-3">
              <i data-lucide="lightbulb" class="w-6 h-6"></i>
            </div>
            <p class="font-display font-bold text-slate-700">Belum ada ide di kategori ini</p>
            <p class="text-xs text-slate-400 mt-1">Klik tombol "Tambah Ide Baru" untuk mencatat gagasan program atau kontenmu.</p>
          </div>
        `;
        lucide.createIcons();
        return;
      }

      const catBadgeColors = {
        'Program Kitab': 'bg-skysoft-100 text-skysoft-800 border-skysoft-200',
        'Program Ramadhan': 'bg-sunsoft-100 text-sunsoft-800 border-sunsoft-300',
        'Konten Pribadi': 'bg-indigo-50 text-indigo-700 border-indigo-200',
        'Komunitas': 'bg-emerald-50 text-emerald-700 border-emerald-200',
        'Lainnya': 'bg-slate-100 text-slate-700 border-slate-200'
      };

      const statusColors = {
        'Draft': 'bg-slate-100 text-slate-600',
        'Direncanakan': 'bg-sunsoft-100 text-sunsoft-800',
        'Berjalan': 'bg-skysoft-100 text-skysoft-700',
        'Selesai': 'bg-emerald-100 text-emerald-700'
      };

      grid.innerHTML = filtered.map(item => `
        <div class="glass-card rounded-3xl p-5 flex flex-col justify-between hover:border-skysoft-400 transition-all">
          <div>
            <div class="flex items-start justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-xl text-[11px] font-semibold border ${catBadgeColors[item.category] || catBadgeColors['Lainnya']}">
                ${escapeHtml(item.category)}
              </span>
              <span class="px-2.5 py-1 rounded-xl text-[11px] font-bold ${statusColors[item.status] || statusColors['Draft']}">
                ${escapeHtml(item.status)}
              </span>
            </div>
            <h3 class="font-display font-bold text-base text-slate-800 leading-snug mb-2">${escapeHtml(item.title)}</h3>
            <p class="text-xs text-slate-600 leading-relaxed mb-4">${escapeHtml(item.desc || 'Belum ada deskripsi rinci.')}</p>
          </div>

          <div class="pt-3 border-t border-skysoft-100 space-y-3">
            <div class="flex items-center justify-between text-[11px] text-slate-500">
              <span class="flex items-center gap-1"><i data-lucide="calendar" class="w-3.5 h-3.5 text-skysoft-500"></i> ${escapeHtml(item.timeframe || 'Fleksibel')}</span>
              <span class="font-semibold text-amber-700">Prioritas: ${escapeHtml(item.priority || 'Sedang')}</span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <button onclick="promoteIdeaToTarget('${item.id}')" class="flex-1 py-2 px-3 rounded-xl bg-sunsoft-100 hover:bg-sunsoft-200 text-sunsoft-900 font-semibold text-xs flex items-center justify-center gap-1.5 transition-all" title="Jadikan Target Terukur">
                <i data-lucide="target" class="w-3.5 h-3.5"></i> Jadikan Target
              </button>
              <button onclick="openIdeaModal('${item.id}')" class="p-2 rounded-xl bg-skysoft-50 hover:bg-skysoft-100 text-skysoft-700" title="Edit Ide">
                <i data-lucide="pencil" class="w-4 h-4"></i>
              </button>
              <button onclick="deleteIdea('${item.id}')" class="p-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-600" title="Hapus Ide">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        </div>
      `).join('');
      lucide.createIcons();
    }

    function openIdeaModal(id = null) {
      const form = document.getElementById('form-idea');
      form.reset();
      document.getElementById('idea-id').value = id || '';
      document.getElementById('modal-idea-title').textContent = id ? 'Edit Ide / Program' : 'Tambah Ide / Program Baru';

      if (id) {
        const item = getCurrentSpaceData().ideas.find(i => i.id === id);
        if (item) {
          document.getElementById('idea-title').value = item.title;
          document.getElementById('idea-category').value = item.category;
          document.getElementById('idea-status').value = item.status;
          document.getElementById('idea-timeframe').value = item.timeframe || '';
          document.getElementById('idea-priority').value = item.priority || 'Sedang';
          document.getElementById('idea-desc').value = item.desc || '';
        }
      }
      openModal('modal-idea');
    }

    function saveIdea(e) {
      e.preventDefault();
      const id = document.getElementById('idea-id').value;
      const payload = {
        id: id || 'idea_' + Date.now(),
        title: document.getElementById('idea-title').value.trim(),
        category: document.getElementById('idea-category').value,
        status: document.getElementById('idea-status').value,
        timeframe: document.getElementById('idea-timeframe').value.trim(),
        priority: document.getElementById('idea-priority').value,
        desc: document.getElementById('idea-desc').value.trim()
      };

      const list = getCurrentSpaceData().ideas;
      if (id) {
        const idx = list.findIndex(i => i.id === id);
        if (idx > -1) list[idx] = payload;
        showToast('Ide berhasil diperbarui!', 'success');
      } else {
        list.unshift(payload);
        showToast('Ide baru berhasil disimpan!', 'success');
      }
      closeModal('modal-idea');
      saveState();
    }

    function deleteIdea(id) {
      const data = getCurrentSpaceData();
      data.ideas = data.ideas.filter(i => i.id !== id);
      saveState();
      showToast('Ide telah dihapus.', 'info');
    }

    function promoteIdeaToTarget(id) {
      const idea = getCurrentSpaceData().ideas.find(i => i.id === id);
      if (!idea) return;
      const nextWeek = new Date();
      nextWeek.setDate(nextWeek.getDate() + 14);
      const deadline = nextWeek.toISOString().split('T')[0];

      getCurrentSpaceData().targets.unshift({
        id: 'target_' + Date.now(),
        title: idea.title,
        deadline,
        progress: 10,
        milestones: [
          { text: 'Matangkan konsep & jadwal', done: true },
          { text: 'Eksekusi tahap pertama', done: false },
          { text: 'Evaluasi & penyelesaian', done: false }
        ],
        note: idea.desc || 'Diangkat dari Bank Ide (' + idea.category + ')'
      });

      idea.status = 'Berjalan';
      saveState();
      navigate('targets');
      showToast('Ide berhasil dijadikan Target Terukur!', 'success');
    }

    // Targets & Progress Module
    function renderTargets() {
      const targets = getCurrentSpaceData().targets || [];
      const grid = document.getElementById('targets-grid');

      if (targets.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full glass-card rounded-3xl p-10 text-center">
            <div class="w-12 h-12 rounded-2xl bg-skysoft-100 text-skysoft-600 flex items-center justify-center mx-auto mb-3">
              <i data-lucide="target" class="w-6 h-6"></i>
            </div>
            <p class="font-display font-bold text-slate-700">Belum ada target aktif</p>
            <p class="text-xs text-slate-400 mt-1">Tetapkan target pertamamu agar progress lebih terukur dan teringat.</p>
          </div>
        `;
        lucide.createIcons();
        return;
      }

      grid.innerHTML = targets.map(t => {
        const days = getDaysRemaining(t.deadline);
        let statusTag = '';
        if (t.progress >= 100) {
          statusTag = '<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-700">Alhamdulillah Tercapai!</span>';
        } else if (days < 0) {
          statusTag = `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-rose-100 text-rose-700">Terlewat ${Math.abs(days)} hari</span>`;
        } else if (days <= 7) {
          statusTag = `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-amber-100 text-amber-800">Segera! ${days} hari lagi</span>`;
        } else {
          statusTag = `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-skysoft-100 text-skysoft-700">Tenggat: ${t.deadline} (${days} hr)</span>`;
        }

        const milestonesHtml = (t.milestones || []).map((m, idx) => `
          <label class="flex items-center gap-2.5 text-xs text-slate-700 cursor-pointer py-1">
            <input type="checkbox" ${m.done ? 'checked' : ''} onchange="toggleMilestone('${t.id}', ${idx})" class="w-4 h-4 rounded text-skysoft-600 focus:ring-skysoft-400" />
            <span class="${m.done ? 'line-through text-slate-400' : ''}">${escapeHtml(m.text)}</span>
          </label>
        `).join('');

        return `
          <div class="glass-card rounded-3xl p-6 space-y-4">
            <div class="flex items-start justify-between gap-3">
              <div>
                <div class="mb-2">${statusTag}</div>
                <h3 class="font-display font-bold text-lg text-slate-800">${escapeHtml(t.title)}</h3>
              </div>
              <div class="flex items-center gap-1">
                <button onclick="openTargetModal('${t.id}')" class="p-2 rounded-xl hover:bg-skysoft-50 text-skysoft-700" title="Edit Target">
                  <i data-lucide="pencil" class="w-4 h-4"></i>
                </button>
                <button onclick="deleteTarget('${t.id}')" class="p-2 rounded-xl hover:bg-rose-50 text-rose-600" title="Hapus Target">
                  <i data-lucide="trash-2" class="w-4 h-4"></i>
                </button>
              </div>
            </div>

            <!-- Progress Bar & Quick Step Controls -->
            <div class="p-4 rounded-2xl bg-gradient-to-r from-skysoft-50 to-sunsoft-50 border border-skysoft-100 space-y-2.5">
              <div class="flex items-center justify-between">
                <span class="text-xs font-semibold text-slate-600">Capaian Progress</span>
                <span class="font-display text-lg font-extrabold text-skysoft-800">${t.progress}%</span>
              </div>
              <div class="w-full h-3.5 bg-white rounded-full overflow-hidden border border-skysoft-200">
                <div class="h-full bg-gradient-to-r from-skysoft-600 via-skysoft-500 to-sunsoft-400 rounded-full transition-all duration-300" style="width: ${t.progress}%"></div>
              </div>
              <div class="flex items-center justify-between pt-1">
                <div class="flex gap-1.5">
                  <button onclick="adjustTargetProgress('${t.id}', -10)" class="px-2.5 py-1 rounded-lg bg-white hover:bg-slate-100 border border-slate-200 text-xs font-bold text-slate-600">-10%</button>
                  <button onclick="adjustTargetProgress('${t.id}', 10)" class="px-2.5 py-1 rounded-lg bg-skysoft-600 hover:bg-skysoft-700 text-xs font-bold text-white">+10%</button>
                </div>
                <button onclick="adjustTargetProgress('${t.id}', 100)" class="px-3 py-1 rounded-lg bg-sunsoft-300 hover:bg-sunsoft-400 text-slate-900 text-xs font-bold">Tandai 100%</button>
              </div>
            </div>

            ${milestonesHtml ? `<div class="pt-1"><p class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-1">Tahapan Langkah</p>${milestonesHtml}</div>` : ''}
            ${t.note ? `<p class="text-xs text-slate-500 italic bg-white/70 p-3 rounded-xl border border-skysoft-100">"${escapeHtml(t.note)}"</p>` : ''}
          </div>
        `;
      }).join('');
      lucide.createIcons();
    }

    function openTargetModal(id = null) {
      const form = document.getElementById('form-target');
      form.reset();
      document.getElementById('target-id').value = id || '';
      document.getElementById('modal-target-title').textContent = id ? 'Edit Target' : 'Buat Target Baru';
      document.getElementById('target-progress-val').textContent = '0';

      if (id) {
        const t = getCurrentSpaceData().targets.find(item => item.id === id);
        if (t) {
          document.getElementById('target-title').value = t.title;
          document.getElementById('target-deadline').value = t.deadline;
          document.getElementById('target-progress').value = t.progress;
          document.getElementById('target-progress-val').textContent = t.progress;
          document.getElementById('target-milestones').value = (t.milestones || []).map(m => m.text).join(', ');
          document.getElementById('target-note').value = t.note || '';
        }
      } else {
        const defDate = new Date();
        defDate.setDate(defDate.getDate() + 14);
        document.getElementById('target-deadline').value = defDate.toISOString().split('T')[0];
      }
      openModal('modal-target');
    }

    function saveTarget(e) {
      e.preventDefault();
      const id = document.getElementById('target-id').value;
      const rawMilestones = document.getElementById('target-milestones').value.trim();
      const milestones = rawMilestones
        ? rawMilestones.split(',').map(s => s.trim()).filter(Boolean).map(text => ({ text, done: false }))
        : [];

      const list = getCurrentSpaceData().targets;
      if (id) {
        const idx = list.findIndex(t => t.id === id);
        if (idx > -1) {
          list[idx] = {
            ...list[idx],
            title: document.getElementById('target-title').value.trim(),
            deadline: document.getElementById('target-deadline').value,
            progress: Number(document.getElementById('target-progress').value),
            milestones: milestones.length ? milestones : list[idx].milestones,
            note: document.getElementById('target-note').value.trim()
          };
        }
        showToast('Target berhasil diperbarui!', 'success');
      } else {
        list.unshift({
          id: 'target_' + Date.now(),
          title: document.getElementById('target-title').value.trim(),
          deadline: document.getElementById('target-deadline').value,
          progress: Number(document.getElementById('target-progress').value),
          milestones,
          note: document.getElementById('target-note').value.trim()
        });
        showToast('Target baru berhasil ditambahkan!', 'success');
      }
      closeModal('modal-target');
      saveState();
    }

    function adjustTargetProgress(id, delta) {
      const t = getCurrentSpaceData().targets.find(item => item.id === id);
      if (!t) return;
      if (delta === 100) {
        t.progress = 100;
      } else {
        t.progress = Math.max(0, Math.min(100, Number(t.progress) + delta));
      }
      if (t.progress === 100) {
        showToast(`Selamat! Target "${t.title}" telah mencapai 100%!`, 'success');
        sendBrowserNotification('Target Tercapai 100%!', `Alhamdulillah, target "${t.title}" telah selesai.`);
      }
      saveState();
    }

    function toggleMilestone(targetId, mIdx) {
      const t = getCurrentSpaceData().targets.find(item => item.id === targetId);
      if (!t || !t.milestones[mIdx]) return;
      t.milestones[mIdx].done = !t.milestones[mIdx].done;
      const doneCount = t.milestones.filter(m => m.done).length;
      t.progress = Math.round((doneCount / t.milestones.length) * 100);
      saveState();
    }

    function deleteTarget(id) {
      const data = getCurrentSpaceData();
      data.targets = data.targets.filter(t => t.id !== id);
      saveState();
      showToast('Target telah dihapus.', 'info');
    }

    // Finance Module
    function setFinanceFilter(type) {
      financeFilter = type;
      document.querySelectorAll('.fin-filter-btn').forEach(btn => {
        const label = btn.textContent.trim().toLowerCase();
        const active = (type === 'Semua' && label === 'semua') || label === type;
        btn.className = active
          ? 'fin-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-skysoft-600 text-white'
          : 'fin-filter-btn px-3.5 py-2 rounded-xl text-xs font-semibold bg-skysoft-50 text-slate-600 hover:bg-skysoft-100';
      });
      renderFinance();
    }

    function renderFinance() {
      const finance = getCurrentSpaceData().finance || [];
      const query = (document.getElementById('fin-search')?.value || '').toLowerCase();

      const totalIn = finance.filter(f => f.type === 'pemasukan').reduce((s, f) => s + Number(f.amount), 0);
      const totalOut = finance.filter(f => f.type === 'pengeluaran').reduce((s, f) => s + Number(f.amount), 0);
      const balance = totalIn - totalOut;

      document.getElementById('fin-total-in').textContent = formatRupiah(totalIn);
      document.getElementById('fin-total-out').textContent = formatRupiah(totalOut);
      document.getElementById('fin-balance').textContent = formatRupiah(balance);

      const sumAll = totalIn + totalOut;
      const inPct = sumAll > 0 ? Math.round((totalIn / sumAll) * 100) : 50;
      const outPct = sumAll > 0 ? 100 - inPct : 50;
      document.getElementById('fin-ratio-in-label').textContent = `Pemasukan: ${inPct}%`;
      document.getElementById('fin-ratio-out-label').textContent = `Pengeluaran: ${outPct}%`;
      document.getElementById('fin-ratio-in-bar').style.width = inPct + '%';
      document.getElementById('fin-ratio-out-bar').style.width = outPct + '%';

      const filtered = finance
        .filter(f => {
          const matchType = financeFilter === 'Semua' || f.type === financeFilter;
          const matchQ = !query || (f.desc || '').toLowerCase().includes(query) || (f.category || '').toLowerCase().includes(query);
          return matchType && matchQ;
        })
        .sort((a, b) => (b.date || '').localeCompare(a.date || ''));

      const listEl = document.getElementById('finance-list');
      if (filtered.length === 0) {
        listEl.innerHTML = `<p class="text-xs text-slate-400 py-8 text-center">Belum ada transaksi yang sesuai filter.</p>`;
        return;
      }

      listEl.innerHTML = filtered.map(f => {
        const isIn = f.type === 'pemasukan';
        return `
          <div class="py-3.5 flex items-center justify-between gap-3">
            <div class="flex items-start sm:items-center gap-3 min-w-0">
              <div class="w-10 h-10 rounded-2xl flex items-center justify-center shrink-0 ${isIn ? 'bg-emerald-50 text-emerald-600' : 'bg-rose-50 text-rose-600'}">
                <i data-lucide="${isIn ? 'arrow-down-left' : 'arrow-up-right'}" class="w-5 h-5"></i>
              </div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-md ${isIn ? 'bg-emerald-100 text-emerald-800' : 'bg-rose-100 text-rose-800'}">
                    ${isIn ? 'Dari' : 'Untuk'}
                  </span>
                  <p class="text-sm font-semibold text-slate-800 truncate">${escapeHtml(f.desc)}</p>
                </div>
                <p class="text-xs text-slate-400 mt-0.5">${escapeHtml(f.category)} • ${f.date}</p>
              </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              <span class="font-display text-sm sm:text-base font-bold ${isIn ? 'text-emerald-600' : 'text-rose-600'}">
                ${isIn ? '+' : '-'} ${formatRupiah(f.amount)}
              </span>
              <button onclick="deleteFinance('${f.id}')" class="p-1.5 rounded-lg text-slate-400 hover:text-rose-600 hover:bg-rose-50" title="Hapus Catatan">
                <i data-lucide="trash-2" class="w-4 h-4"></i>
              </button>
            </div>
          </div>
        `;
      }).join('');
      lucide.createIcons();
    }

    function openFinanceModal() {
      document.getElementById('form-finance').reset();
      document.getElementById('fin-date').value = new Date().toISOString().split('T')[0];
      updateFinanceTypeHint();
      openModal('modal-finance');
    }

    function updateFinanceTypeHint() {
      const type = document.querySelector('input[name="fin-type"]:checked')?.value || 'pemasukan';
      const label = document.getElementById('fin-desc-label');
      const input = document.getElementById('fin-desc');
      if (type === 'pemasukan') {
        label.textContent = 'Deskripsi Singkat: Pemasukan ini DARI MANA? *';
        input.placeholder = 'Contoh: Gaji bulanan / Honor kajian / Infaq donatur';
      } else {
        label.textContent = 'Deskripsi Singkat: Pengeluaran ini UNTUK APA? *';
        input.placeholder = 'Contoh: Beli buku referensi / Konsumsi rapat / Sedekah';
      }
    }

    function saveFinance(e) {
      e.preventDefault();
      const type = document.querySelector('input[name="fin-type"]:checked').value;
      const amount = Number(document.getElementById('fin-amount').value);
      const date = document.getElementById('fin-date').value;
      const category = document.getElementById('fin-category').value;
      const desc = document.getElementById('fin-desc').value.trim();

      getCurrentSpaceData().finance.unshift({
        id: 'fin_' + Date.now(),
        type,
        amount,
        date,
        category,
        desc
      });

      closeModal('modal-finance');
      saveState();
      showToast(type === 'pemasukan' ? 'Pemasukan berhasil dicatat!' : 'Pengeluaran berhasil dicatat!', 'success');
    }

    function deleteFinance(id) {
      const data = getCurrentSpaceData();
      data.finance = data.finance.filter(f => f.id !== id);
      saveState();
      showToast('Catatan keuangan dihapus.', 'info');
    }

    // Notifications & Reminders
    function getUpcomingReminders() {
      const reminders = [];
      ['pribadi', 'komunitas'].forEach(spaceKey => {
        const labelSpace = spaceKey === 'pribadi' ? 'Pribadi' : 'Komunitas';
        (state[spaceKey].targets || []).forEach(t => {
          if (t.progress >= 100) return;
          const days = getDaysRemaining(t.deadline);
          if (days <= 7) {
            reminders.push({
              space: labelSpace,
              title: t.title,
              days,
              progress: t.progress,
              deadline: t.deadline
            });
          }
        });
      });
      return reminders;
    }

    function renderNotifications() {
      const reminders = getUpcomingReminders();
      const badge = document.getElementById('notif-badge');
      document.getElementById('stat-reminders-count').textContent = reminders.length;
      document.getElementById('stat-reminders-sub').textContent = reminders.length
        ? `${reminders.length} target mendekati tenggat`
        : 'Semua target aman terkendali';

      if (reminders.length > 0) {
        badge.textContent = reminders.length;
        badge.classList.remove('hidden');
      } else {
        badge.classList.add('hidden');
      }

      const list = document.getElementById('notif-list');
      if (reminders.length === 0) {
        list.innerHTML = `
          <div class="p-6 text-center rounded-2xl bg-skysoft-50/70">
            <p class="text-sm font-semibold text-slate-700">Tidak ada tenggat mendesak</p>
            <p class="text-xs text-slate-500 mt-1">Target dengan tenggat &le; 7 hari akan otomatis muncul di sini.</p>
          </div>
        `;
      } else {
        list.innerHTML = reminders.map(r => `
          <div class="p-3.5 rounded-2xl bg-sunsoft-50 border border-sunsoft-200 flex items-start gap-3">
            <div class="p-2 rounded-xl bg-sunsoft-200 text-sunsoft-800 shrink-0">
              <i data-lucide="clock" class="w-4 h-4"></i>
            </div>
            <div>
              <span class="text-[10px] font-bold uppercase px-2 py-0.5 rounded-full bg-white text-skysoft-700">${r.space}</span>
              <p class="text-sm font-bold text-slate-800 mt-1">${escapeHtml(r.title)}</p>
              <p class="text-xs text-amber-800 mt-0.5">
                ${r.days < 0 ? `Terlewat ${Math.abs(r.days)} hari` : r.days === 0 ? 'Jatuh tempo HARI INI!' : `Sisa waktu ${r.days} hari lagi`} • Progress ${r.progress}%
              </p>
            </div>
          </div>
        `).join('');
      }
    }

    function requestBrowserNotifPermission() {
      if (!('Notification' in window)) {
        showToast('Browser ini tidak mendukung notifikasi sistem.', 'warning');
        return;
      }
      Notification.requestPermission().then(perm => {
        if (perm === 'granted') {
          showToast('Notifikasi pengingat aktif di perangkat ini!', 'success');
          sendBrowserNotification('LenteraHidup Aktif', 'Pengingat target dan jadwal siap menemanimu.');
        } else {
          showToast('Izin notifikasi belum diaktifkan di browser.', 'warning');
        }
      });
    }

    function sendBrowserNotification(title, body) {
      if ('Notification' in window && Notification.permission === 'granted') {
        try {
          new Notification(title, { body });
        } catch (e) {}
      }
    }

    // Multi-User Profile Management
    function openProfileModal() {
      renderUsersList();
      openModal('modal-profile');
    }

    function renderUsersList() {
      const container = document.getElementById('users-list');
      container.innerHTML = state.users.map(u => {
        const active = u.id === state.activeUserId;
        return `
          <div onclick="selectUser('${u.id}')" class="p-3 rounded-2xl border flex items-center justify-between cursor-pointer transition-all ${active ? 'bg-skysoft-50 border-skysoft-400' : 'bg-white border-slate-200 hover:bg-slate-50'}">
            <div class="flex items-center gap-3">
              <div class="w-9 h-9 rounded-full bg-gradient-to-tr from-skysoft-600 to-sunsoft-400 text-white font-bold text-xs flex items-center justify-center">
                ${getInitials(u.name)}
              </div>
              <div>
                <p class="text-sm font-bold text-slate-800">${escapeHtml(u.name)}</p>
                <p class="text-[11px] text-slate-500">${escapeHtml(u.email || 'Pengguna Lokal')}</p>
              </div>
            </div>
            ${active ? '<span class="text-[11px] font-bold px-2.5 py-1 rounded-full bg-skysoft-600 text-white">Aktif</span>' : ''}
          </div>
        `;
      }).join('');
    }

    function selectUser(id) {
      state.activeUserId = id;
      saveState(false);
      closeModal('modal-profile');
      showToast('Profil pengguna diganti.', 'info');
    }

    function addNewUser(e) {
      e.preventDefault();
      const name = document.getElementById('new-user-name').value.trim();
      const email = document.getElementById('new-user-email').value.trim();
      if (!name) return;
      const newUser = {
        id: 'u_' + Date.now(),
        name,
        email,
        role: 'Anggota'
      };
      state.users.push(newUser);
      state.activeUserId = newUser.id;
      document.getElementById('new-user-name').value = '';
      document.getElementById('new-user-email').value = '';
      saveState();
      closeModal('modal-profile');
      showToast(`Profil ${name} berhasil ditambahkan!`, 'success');
    }

    // Google Sheets & Local Storage Sync Modal
    function openSyncModal() {
      document.getElementById('gsheet-url-input').value = state.gsheetUrl || '';
      updateSyncModalCards();
      openModal('modal-sync');
    }

    function updateSyncModalCards() {
      const isLocal = state.storageMode === 'local';
      document.getElementById('card-mode-local').className = isLocal
        ? 'p-4 rounded-2xl border-2 border-skysoft-600 bg-skysoft-50/50 cursor-pointer transition-all'
        : 'p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer transition-all';
      document.getElementById('badge-mode-local').className = isLocal
        ? 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700'
        : 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-500';
      document.getElementById('badge-mode-local').textContent = isLocal ? 'Aktif' : 'Pilih';

      document.getElementById('card-mode-gsheet').className = !isLocal
        ? 'p-4 rounded-2xl border-2 border-skysoft-600 bg-skysoft-50/50 cursor-pointer transition-all'
        : 'p-4 rounded-2xl border-2 border-slate-200 bg-white cursor-pointer transition-all';
      document.getElementById('badge-mode-gsheet').className = !isLocal
        ? 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-700'
        : 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-slate-100 text-slate-500';
      document.getElementById('badge-mode-gsheet').textContent = !isLocal ? 'Aktif' : 'Pilih';
    }

    function setStorageMode(mode) {
      if (mode === 'gsheet' && !state.gsheetUrl) {
        showToast('Masukkan URL Google Apps Script terlebih dahulu ya.', 'warning');
      }
      state.storageMode = mode;
      updateSyncModalCards();
      saveState(false);
    }

    function saveGsheetUrl() {
      const url = document.getElementById('gsheet-url-input').value.trim();
      state.gsheetUrl = url;
      if (url) state.storageMode = 'gsheet';
      updateSyncModalCards();
      saveState(false);
      showToast('URL Google Sheet tersimpan!', 'success');
    }

    async function syncPushToGoogleSheet(silent = false) {
      if (!state.gsheetUrl) {
        if (!silent) showToast('Isi URL Web App Google Sheet dulu.', 'warning');
        return;
      }
      try {
        await fetch(state.gsheetUrl, {
          method: 'POST',
          mode: 'no-cors',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify(state)
        });
        if (!silent) showToast('Data berhasil dikirim ke Google Sheet!', 'success');
      } catch (err) {
        if (!silent) showToast('Gagal mengirim ke Google Sheet. Periksa koneksi/URL.', 'warning');
      }
    }

    async function syncPullFromGoogleSheet() {
      if (!state.gsheetUrl) {
        showToast('Isi URL Web App Google Sheet dulu.', 'warning');
        return;
      }
      try {
        const res = await fetch(state.gsheetUrl);
        const remote = await res.json();
        if (remote && remote.pribadi && remote.komunitas) {
          state = { ...state, ...remote, gsheetUrl: state.gsheetUrl };
          saveState(false);
          showToast('Data terbaru berhasil ditarik dari Google Sheet!', 'success');
        } else {
          showToast('Google Sheet masih kosong. Kirim data dari perangkat ini dulu.', 'info');
        }
      } catch (err) {
        showToast('Gagal mengambil data. Pastikan akses Web App diset "Anyone".', 'warning');
      }
    }

    function copyAppsScript() {
      const code = document.getElementById('apps-script-snippet').textContent;
      const ta = document.createElement('textarea');
      ta.value = code;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand('copy');
      document.body.removeChild(ta);
      showToast('Kode Apps Script berhasil disalin!', 'success');
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `LenteraHidup_Backup_${new Date().toISOString().split('T')[0]}.json`;
      a.click();
      URL.revokeObjectURL(url);
      showToast('File backup berhasil diunduh.', 'success');
    }

    function importBackupJSON(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (e) => {
        try {
          const imported = JSON.parse(e.target.result);
          if (imported && imported.pribadi && imported.komunitas) {
            state = imported;
            saveState();
            closeModal('modal-sync');
            showToast('Data backup berhasil dipulihkan!', 'success');
          } else {
            showToast('Format file backup tidak sesuai.', 'warning');
          }
        } catch (err) {
          showToast('File backup rusak atau tidak valid.', 'warning');
        }
      };
      reader.readAsText(file);
    }

    function resetDemoData() {
      state = getDefaultState();
      saveState();
      closeModal('modal-sync');
      showToast('Data dikembalikan ke contoh awal.', 'info');
    }

    // Modal Helpers
    function openModal(id) {
      document.getElementById(id).classList.remove('hidden');
      lucide.createIcons();
    }

    function closeModal(id) {
      document.getElementById(id).classList.add('hidden');
    }

    function openNotifModal() {
      renderNotifications();
      openModal('modal-notif');
    }

    // Custom Non-Blocking Toast
    function showToast(message, type = 'info') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const styles = {
        success: 'bg-emerald-600 text-white',
        warning: 'bg-amber-500 text-slate-900',
        info: 'bg-skysoft-700 text-white'
      };
      toast.className = `pointer-events-auto px-4 py-3 rounded-2xl shadow-lg text-xs sm:text-sm font-semibold flex items-center justify-between gap-3 transition-all duration-300 ${styles[type] || styles.info}`;
      toast.innerHTML = `<span>${escapeHtml(message)}</span>`;
      container.appendChild(toast);
      setTimeout(() => {
        toast.style.opacity = '0';
        toast.style.transform = 'translateY(-8px)';
        setTimeout(() => toast.remove(), 300);
      }, 3200);
    }

    // App Initialization
    window.addEventListener('DOMContentLoaded', () => {
      navigate('dashboard');
      renderAll();

      // Trigger subtle startup reminder if any target is near deadline
      const reminders = getUpcomingReminders();
      if (reminders.length > 0) {
        setTimeout(() => {
          showToast(`Ada ${reminders.length} target yang mendekati tenggat waktu.`, 'warning');
        }, 1000);
      }
    });
  </script>
</body>
</html>
