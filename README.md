<!DOCTYPE html>
<html lang="km" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="VATH Signal" />
  <meta name="theme-color" content="#070B14" />
  <title>VATH AUTO Signal | XAUUSD & BTCUSD AI Terminal</title>

  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600;700&family=Kantumruy+Pro:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Kantumruy Pro"', 'Inter', 'sans-serif'],
            mono: ['"JetBrains Mono"', 'monospace'],
          },
          colors: {
            gold: { 400: '#FBBF24', 500: '#F59E0B', 600: '#D97706' },
            darkbg: '#070B14',
            cardbg: '#0E1525',
          },
          animation: {
            'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
            'float': 'float 4s ease-in-out infinite',
            'shimmer': 'shimmer 2.5s linear infinite',
          },
          keyframes: {
            float: { '0%, 100%': { transform: 'translateY(0px)' }, '50%': { transform: 'translateY(-6px)' } },
            shimmer: { '0%': { backgroundPosition: '-200% 0' }, '100%': { backgroundPosition: '200% 0' } }
          }
        }
      }
    };
  </script>

  <style>
    * { -webkit-tap-highlight-color: transparent; }
    html { touch-action: manipulation; }
    body {
      background-color: #070B14;
      background-image: radial-gradient(circle at 15% 15%, rgba(245, 158, 11, 0.08) 0%, transparent 40%),
                        radial-gradient(circle at 85% 80%, rgba(16, 185, 129, 0.06) 0%, transparent 40%);
      color: #F8FAFC;
      overflow-x: hidden;
      padding-left: env(safe-area-inset-left);
      padding-right: env(safe-area-inset-right);
    }
    .pt-safe { padding-top: env(safe-area-inset-top); }
    .pb-safe { padding-bottom: max(1rem, env(safe-area-inset-bottom)); }
    .top-toast-safe { top: calc(env(safe-area-inset-top) + 1rem); }
    @media screen and (max-width: 768px) { input, select, textarea { font-size: 16px !important; } }
    .ios-scroll { -webkit-overflow-scrolling: touch; }
    .bg-trading-grid {
      background-size: 36px 36px;
      background-image: linear-gradient(to right, rgba(255, 255, 255, 0.025) 1px, transparent 1px),
                        linear-gradient(to bottom, rgba(255, 255, 255, 0.025) 1px, transparent 1px);
    }
    .glass-panel {
      background: rgba(14, 21, 37, 0.78);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.08);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }
    @keyframes scanLaser { 0% { top: 0%; opacity: 0.2; } 10% { opacity: 1; } 90% { opacity: 1; } 100% { top: 100%; opacity: 0.2; } }
    .scanner-line {
      position: absolute; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, transparent, #FBBF24, #34D399, #FBBF24, transparent);
      box-shadow: 0 0 18px 4px rgba(251, 191, 36, 0.75);
      animation: scanLaser 2s ease-in-out infinite; z-index: 20;
    }
    .scanner-grid-overlay { background: linear-gradient(180deg, rgba(251, 191, 36, 0.08) 0%, rgba(16, 185, 129, 0.08) 100%); }
    .glow-buy { box-shadow: 0 0 30px rgba(16, 185, 129, 0.28), inset 0 0 20px rgba(16, 185, 129, 0.12); border-color: rgba(16, 185, 129, 0.6) !important; }
    .glow-sell { box-shadow: 0 0 30px rgba(239, 68, 68, 0.28), inset 0 0 20px rgba(239, 68, 68, 0.12); border-color: rgba(239, 68, 68, 0.6) !important; }
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: #070B14; }
    ::-webkit-scrollbar-thumb { background: #1E293B; border-radius: 999px; }
    ::-webkit-scrollbar-thumb:hover { background: #F59E0B; }

    #menuDropdown {
      transition: opacity 0.2s ease, transform 0.2s ease;
      opacity: 0;
      transform: translateY(-8px) scale(0.96);
      pointer-events: none;
    }
    #menuDropdown.active {
      opacity: 1;
      transform: translateY(0) scale(1);
      pointer-events: auto;
    }

    .view-hidden { display: none !important; }
    .view-active { display: block !important; }

    .chat-bubble-user { background: linear-gradient(135deg, #F59E0B, #D97706); color: #070B14; border-radius: 18px 18px 4px 18px; }
    .chat-bubble-ai { background: rgba(14, 21, 37, 0.95); border: 1px solid rgba(255,255,255,0.08); color: #F8FAFC; border-radius: 18px 18px 18px 4px; }
    .typing-dot { animation: typingBounce 1.4s infinite ease-in-out both; }
    .typing-dot:nth-child(1) { animation-delay: -0.32s; }
    .typing-dot:nth-child(2) { animation-delay: -0.16s; }
    @keyframes typingBounce { 0%, 80%, 100% { transform: scale(0); } 40% { transform: scale(1); } }

    @keyframes priceFlash { 0% { background-color: rgba(251, 191, 36, 0.3); } 100% { background-color: transparent; } }
    .price-flash { animation: priceFlash 0.6s ease-out; }

    .toggle-switch { position: relative; display: inline-block; width: 44px; height: 24px; }
    .toggle-switch input { opacity: 0; width: 0; height: 0; }
    .toggle-slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background-color: #1E293B; transition: .3s; border-radius: 24px; }
    .toggle-slider:before { position: absolute; content: ""; height: 18px; width: 18px; left: 3px; bottom: 3px; background-color: #94A3B8; transition: .3s; border-radius: 50%; }
    .toggle-switch input:checked + .toggle-slider { background-color: #10B981; }
    .toggle-switch input:checked + .toggle-slider:before { transform: translateX(20px); background-color: #fff; }

    .symbol-tab { transition: all 0.2s ease; }
    .symbol-tab.active {
      background: linear-gradient(135deg, #F59E0B, #D97706);
      color: #070B14;
      box-shadow: 0 4px 12px rgba(245, 158, 11, 0.3);
    }
    .symbol-tab.active.btc {
      background: linear-gradient(135deg, #F97316, #EA580C);
      color: #fff;
      box-shadow: 0 4px 12px rgba(249, 115, 22, 0.3);
    }

    .symbol-select-card {
      transition: all 0.2s ease;
      cursor: pointer;
    }
    .symbol-select-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.3);
    }
    .symbol-select-card.selected {
      border-color: #10B981 !important;
      background: rgba(16, 185, 129, 0.1);
      box-shadow: 0 0 20px rgba(16, 185, 129, 0.2);
    }
    .symbol-select-card.selected .check-icon {
      opacity: 1;
      transform: scale(1);
    }
    .check-icon {
      opacity: 0;
      transform: scale(0.5);
      transition: all 0.2s ease;
    }
  </style>

  <style id="vath-premium-ui">
    :root {
      --vath-cyan: #22d3ee;
      --vath-blue: #6366f1;
      --vath-gold: #fbbf24;
      --vath-glass: rgba(13, 22, 40, .78);
    }
    html { scroll-behavior: smooth; }
    body {
      background-image:
        radial-gradient(ellipse at 12% 8%, rgba(34,211,238,.11), transparent 34%),
        radial-gradient(ellipse at 88% 18%, rgba(99,102,241,.13), transparent 36%),
        radial-gradient(ellipse at 55% 100%, rgba(245,158,11,.07), transparent 38%),
        linear-gradient(145deg,#060a13 0%,#0a1020 48%,#070b14 100%);
      background-attachment: fixed;
    }
    body::before, body::after {
      content:""; position:fixed; pointer-events:none; z-index:0; border-radius:50%;
      filter:blur(70px); opacity:.16; animation:vathDrift 18s ease-in-out infinite alternate;
    }
    body::before { width:260px;height:260px;top:18%;left:-120px;background:#06b6d4; }
    body::after { width:300px;height:300px;right:-150px;bottom:8%;background:#6366f1;animation-delay:-7s; }
    @keyframes vathDrift { from{transform:translate3d(0,-12px,0) scale(.92)} to{transform:translate3d(45px,35px,0) scale(1.12)} }
    #mainView, #aiqpPage, #settingsModal, #aboutModal, #toastContainer { isolation:isolate; }
    #mainView > header, #aiqpPage > div > div:first-child {
      border-color:rgba(148,163,184,.16)!important;
      box-shadow:0 8px 35px rgba(0,0,0,.22);
    }
    .glass-panel {
      background:linear-gradient(145deg,rgba(17,29,51,.88),rgba(9,16,30,.86));
      border:1px solid rgba(103,232,249,.16);
      box-shadow:0 18px 55px rgba(0,0,0,.28), inset 0 1px 0 rgba(255,255,255,.045);
      transition:border-color .3s ease, box-shadow .3s ease, transform .3s ease;
    }
    .glass-panel:hover { border-color:rgba(103,232,249,.28); box-shadow:0 22px 65px rgba(0,0,0,.34),0 0 24px rgba(34,211,238,.055); }
    button, .symbol-tab, .symbol-select-card, #menuDropdown a {
      transition:transform .22s ease, box-shadow .22s ease, border-color .22s ease, background-color .22s ease, filter .22s ease;
    }
    button:not(:disabled):hover { filter:brightness(1.08); }
    button:not(:disabled):active { transform:translateY(1px) scale(.985); }
    button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible {
      outline:2px solid rgba(34,211,238,.8); outline-offset:3px;
    }
    #menuBtn { background:linear-gradient(135deg,rgba(30,41,59,.95),rgba(15,23,42,.9)); }
    #menuDropdown { border-color:rgba(103,232,249,.2); box-shadow:0 24px 65px rgba(0,0,0,.55); }
    #aboutModal:not(.hidden) { animation:vathFadeIn .24s ease both; }
    #aboutModal:not(.hidden) > div { animation:vathModalIn .38s cubic-bezier(.2,.8,.2,1) both; border:1px solid rgba(129,140,248,.24); box-shadow:0 30px 90px rgba(0,0,0,.65),0 0 45px rgba(99,102,241,.1); }
    #aiqpPage:not(.hidden) { animation:vathFadeIn .28s ease both; }
    #aiqpPage .glass-panel { position:relative; overflow:hidden; }
    #aiqpPage .glass-panel::before {
      content:"";position:absolute;inset:0 0 auto;height:1px;
      background:linear-gradient(90deg,transparent,rgba(34,211,238,.7),rgba(129,140,248,.65),transparent);
      opacity:.8;
    }
    #aiqpChooseBtn { background:linear-gradient(135deg,rgba(8,145,178,.13),rgba(79,70,229,.12)); border-color:rgba(34,211,238,.42); min-height:76px; }
    #aiqpChooseBtn:hover { background:linear-gradient(135deg,rgba(8,145,178,.22),rgba(79,70,229,.2)); box-shadow:0 0 28px rgba(34,211,238,.1); }
    #aiqpAnalyzeBtn:not(:disabled) { box-shadow:0 9px 28px rgba(8,145,178,.2); }
    #aiqpSendBtn:not(:disabled) { box-shadow:0 9px 28px rgba(14,165,233,.12); }
    #aiqpPreviewWrap { box-shadow:0 16px 45px rgba(0,0,0,.35); }
    #aiqpPlaceholder { background:radial-gradient(circle at 50% 35%,rgba(34,211,238,.08),transparent 55%),rgba(5,10,20,.72); }
    #aiqpPlaceholder i { color:#67e8f9; filter:drop-shadow(0 0 14px rgba(34,211,238,.3)); animation:vathFloat 3.5s ease-in-out infinite; }
    #geminiStatusBadge, #tgStatusBadge { backdrop-filter:blur(12px); }
    #geminiDot, #tgDot { box-shadow:0 0 10px currentColor; }
    .symbol-tab.active { box-shadow:0 7px 22px rgba(245,158,11,.24); }
    .symbol-select-card:hover { border-color:rgba(34,211,238,.38); }
    .chat-bubble-ai { box-shadow:0 8px 24px rgba(0,0,0,.16); }
    input,select,textarea { transition:border-color .2s ease,box-shadow .2s ease; }
    input:focus,select:focus,textarea:focus { border-color:rgba(34,211,238,.55)!important; box-shadow:0 0 0 3px rgba(34,211,238,.08); }
    @keyframes vathFadeIn { from{opacity:0} to{opacity:1} }
    @keyframes vathModalIn { from{opacity:0;transform:translateY(18px) scale(.975)} to{opacity:1;transform:translateY(0) scale(1)} }
    @keyframes vathFloat { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-7px)} }
    @keyframes vathShine { 0%{background-position:180% 0} 100%{background-position:-180% 0} }
    .vath-live-glow { background:linear-gradient(100deg,rgba(34,211,238,.08),rgba(99,102,241,.16),rgba(34,211,238,.08));background-size:220% 100%;animation:vathShine 7s linear infinite; }
    @media (prefers-reduced-motion: reduce) {
      *,*::before,*::after { scroll-behavior:auto!important; animation-duration:.01ms!important; animation-iteration-count:1!important; transition-duration:.01ms!important; }
    }
    @media (max-width:640px) {
      .glass-panel { border-radius:18px; }
      #aiqpPage > div { padding-left:14px;padding-right:14px; }
      #aiqpPage .glass-panel { padding:15px; }
    }
  </style>

</head>
<body class="min-h-screen bg-trading-grid flex flex-col justify-between selection:bg-amber-500/30 selection:text-amber-200">
<div id="animatedTradingBg" aria-hidden="true">
  <svg viewBox="0 0 1440 900" preserveAspectRatio="none" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient id="chartStroke" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="#8b5cf6" stop-opacity="0.05"/><stop offset=".48" stop-color="#7657f5" stop-opacity=".72"/><stop offset="1" stop-color="#2491ff" stop-opacity=".24"/></linearGradient>
      <linearGradient id="chartFill" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#8b5cf6" stop-opacity=".14"/><stop offset="1" stop-color="#8b5cf6" stop-opacity="0"/></linearGradient>
      <filter id="chartGlow"><feGaussianBlur stdDeviation="5" result="blur"/><feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge></filter>
    </defs>
    <g class="chart-grid">
      <path d="M0 150H1440 M0 300H1440 M0 450H1440 M0 600H1440 M0 750H1440 M180 0V900 M360 0V900 M540 0V900 M720 0V900 M900 0V900 M1080 0V900 M1260 0V900"/>
    </g>
    <g class="chart-candles">
      <g transform="translate(90 0)"><path d="M0 280V390 M0 520V610 M95 210V350 M95 390V470 M190 360V500 M190 530V640 M285 250V370 M285 410V500 M380 180V310 M380 350V420 M475 300V430 M475 460V550 M570 220V340 M570 370V450 M665 160V280 M665 315V400 M760 270V390 M760 420V500 M855 190V320 M855 350V430 M950 120V250 M950 280V360 M1045 220V350 M1045 380V470 M1140 140V260 M1140 290V370 M1235 90V210 M1235 240V330" stroke="#8c72ee" stroke-width="3" opacity=".24"/>
      <path d="M-13 315h26v55h-26z M82 280h26v75h-26z M177 430h26v62h-26z M272 290h26v85h-26z M367 225h26v82h-26z M462 350h26v80h-26z M557 265h26v70h-26z M652 205h26v75h-26z M747 315h26v75h-26z M842 230h26v90h-26z M937 155h26v95h-26z M1032 275h26v75h-26z M1127 175h26v85h-26z M1222 125h26v85h-26z" fill="#8b5cf6" opacity=".12"/>
      <path d="M0 315h0v55 M95 280v75 M190 430v62 M285 290v85 M380 225v82 M475 350v80 M570 265v70 M665 205v75 M760 315v75 M855 230v90 M950 155v95 M1045 275v75 M1140 175v85 M1235 125v85" stroke="#6d4aff" stroke-width="8" stroke-linecap="round" opacity=".2"/>
      </g>
    </g>
    <path class="chart-area" d="M0 650 L90 620 180 665 270 560 360 585 450 480 540 520 630 390 720 430 810 335 900 390 990 270 1080 310 1170 205 1260 245 1350 130 1440 165 V900 H0Z"/>
    <path class="chart-line chart-line-glow" d="M0 650 L90 620 180 665 270 560 360 585 450 480 540 520 630 390 720 430 810 335 900 390 990 270 1080 310 1170 205 1260 245 1350 130 1440 165"/>
    <path class="chart-line chart-line-main" d="M0 650 L90 620 180 665 270 560 360 585 450 480 540 520 630 390 720 430 810 335 900 390 990 270 1080 310 1170 205 1260 245 1350 130 1440 165"/>
    <circle class="chart-pulse" cx="1350" cy="130" r="8"/>
  </svg>
  <div class="chart-scanline"></div>
</div>

  <div id="toastContainer" class="fixed top-toast-safe right-0 sm:right-5 z-50 flex flex-col gap-3 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <div id="mainView" class="flex flex-col min-h-screen w-full view-active">
    <header class="sticky top-0 z-40 border-b border-white/10 bg-[#070B14]/90 backdrop-blur-xl pt-safe">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between gap-2">
        <div class="flex items-center gap-3 min-w-0">
          <div class="relative shrink-0 w-10 h-10 sm:w-12 sm:h-12 rounded-xl overflow-hidden border border-amber-500/30 shadow-lg shadow-amber-500/20">
            <img src="https://i.postimg.cc/3RFf3HcF/Vath-Auto-Signal-Gold-Trading-Banner.png" alt="VATH Logo" class="w-full h-full object-cover" />
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-2">
              <h1 class="text-base sm:text-xl font-extrabold tracking-tight truncate bg-gradient-to-r from-amber-200 via-amber-400 to-yellow-500 bg-clip-text text-transparent">
                VATH AUTO Signal
              </h1>
              <span id="symbolBadge" class="inline-flex shrink-0 items-center gap-1 px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/30">
                <i class="fa-solid fa-coins text-[9px]"></i> XAUUSDv5
              </span>
            </div>
            <p id="headerSubtitle" class="text-[11px] sm:text-xs text-slate-400 truncate flex items-center gap-1.5">
              <i class="fa-solid fa-microchip text-amber-400/80 text-[10px] shrink-0"></i>
              <span class="truncate">មានកាវិភាគដោយ AI ជាច្រើនក្នុងពេលតែមួយ</span>
            </p>
          </div>
        </div>
        <div class="flex items-center gap-2 sm:gap-3 shrink-0 relative">
          <div class="flex items-center gap-1.5 sm:gap-2">
            <span id="geminiStatusBadge" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-xl text-[11px] sm:text-xs font-medium bg-slate-800/80 border border-white/10 text-slate-300">
              <span class="w-2 h-2 rounded-full bg-rose-500" id="geminiDot"></span>
              <span class="hidden sm:inline">Gemini AI</span>
              <span class="sm:hidden">AI</span>
            </span>
            <span id="tgStatusBadge" class="inline-flex items-center gap-1.5 px-2.5 sm:px-3 py-1.5 rounded-xl text-[11px] sm:text-xs font-medium bg-slate-800/80 border border-white/10 text-slate-300">
              <span class="w-2 h-2 rounded-full bg-rose-500" id="tgDot"></span>
              <span class="hidden sm:inline">Telegram</span>
              <span class="sm:hidden">TG</span>
            </span>
          </div>
          
          <button id="menuBtn" type="button"
            class="group min-h-[44px] min-w-[44px] flex items-center justify-center px-3 py-2 rounded-xl bg-slate-800/90 hover:bg-amber-500/20 border border-white/10 hover:border-amber-400/50 text-slate-100 hover:text-amber-300 transition-all duration-200 shadow-md active:scale-95">
            <i class="fa-solid fa-bars text-lg"></i>
          </button>

          <div id="menuDropdown" class="absolute top-full right-0 mt-2 w-56 rounded-xl bg-[#0E1525]/95 backdrop-blur-xl border border-white/10 shadow-2xl overflow-hidden z-50">
            <div class="p-1.5 space-y-0.5">
              <div class="flex items-center justify-between gap-3 px-3 py-2.5 rounded-lg hover:bg-emerald-500/10 text-slate-200 transition-all">
                <div class="flex items-center gap-3">
                  <i class="fa-solid fa-robot text-emerald-400 w-5 text-center"></i>
                  <div>
                    <span class="text-sm font-semibold block">Auto Signal</span>
                    <span id="autoStatusText" class="text-[10px] text-slate-500">OFF</span>
                  </div>
                </div>
                <label class="toggle-switch">
                  <input type="checkbox" id="autoSignalToggle" />
                  <span class="toggle-slider"></span>
                </label>
              </div>
              <div class="border-t border-white/5 my-1"></div>
              <button id="indicatorsBtn" type="button" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-amber-500/20 text-slate-200 hover:text-amber-300 transition-all text-left">
                <i class="fa-solid fa-chart-simple text-amber-400 w-5 text-center"></i>
                <span class="text-sm font-semibold">Indicators</span>
              </button>
              <button id="chatAiBtn" type="button" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-emerald-500/20 text-slate-200 hover:text-emerald-300 transition-all text-left">
                <i class="fa-solid fa-comments text-emerald-400 w-5 text-center"></i>
                <span class="text-sm font-semibold">Chat AI</span>
              </button>
              <button id="eaBtn" type="button" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-purple-500/20 text-slate-200 hover:text-purple-300 transition-all text-left">
                <i class="fa-solid fa-robot text-purple-400 w-5 text-center"></i>
                <span class="text-sm font-semibold">EA</span>
              </button>
              <button id="aboutBtn" type="button" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-indigo-500/20 text-slate-200 hover:text-indigo-300 transition-all text-left">
                <i class="fa-solid fa-circle-info text-indigo-400 w-5 text-center"></i>
                <span class="text-sm font-semibold">About</span>
              </button>
              <a href="https://www.forexfactory.com" target="_blank" rel="noopener noreferrer" id="newsBtn" class="w-full flex items-center gap-3 px-3 py-2.5 rounded-lg hover:bg-sky-500/20 text-slate-200 hover:text-sky-300 transition-all text-left">
                <i class="fa-solid fa-newspaper text-sky-400 w-5 text-center"></i>
                <span class="text-sm font-semibold">News</span>
              </a>
            </div>
          </div>

          <button id="openSettingsBtn" type="button"
            class="group min-h-[44px] flex items-center gap-2 px-3.5 sm:px-4 py-2 rounded-xl bg-slate-800/90 hover:bg-amber-500/20 border border-white/10 hover:border-amber-400/50 text-slate-100 hover:text-amber-300 transition-all duration-200 shadow-md active:scale-95">
            <i class="fa-solid fa-gear text-amber-400 group-hover:rotate-90 transition-transform duration-300"></i>
            <span id="settingsBtnText" class="text-xs sm:text-sm font-semibold hidden sm:inline">ការកំណត់</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Symbol Selector Tabs -->
    <div class="bg-[#0E1525]/95 border-b border-white/10 px-4 py-2">
      <div class="max-w-7xl mx-auto">
        <div class="grid grid-cols-2 gap-2 p-1 rounded-xl bg-[#080D19] border border-white/10">
          <button id="tabXAUUSD" type="button" class="symbol-tab active min-h-[42px] py-2 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2">
            <i class="fa-solid fa-coins"></i>
            <span>XAUUSD</span>
            <span class="text-[10px] opacity-70 hidden sm:inline">(Gold)</span>
          </button>
          <button id="tabBTCUSD" type="button" class="symbol-tab btc min-h-[42px] py-2 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 text-slate-300">
            <i class="fa-brands fa-bitcoin"></i>
            <span>BTCUSD</span>
            <span class="text-[10px] opacity-70 hidden sm:inline">(Bitcoin)</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Live Price Ticker Bar -->
    <div class="bg-[#0E1525]/95 border-b border-white/10 py-2.5 px-4">
      <div class="max-w-7xl mx-auto flex items-center justify-between gap-3 overflow-x-auto">
        <div class="flex items-center gap-2 sm:gap-4 shrink-0">
          <div class="flex items-center gap-1.5">
            <i class="fa-solid fa-circle text-[6px] text-emerald-400 animate-pulse"></i>
            <span id="livePriceLabel" class="text-[10px] sm:text-xs text-slate-400 font-semibold uppercase tracking-wider">LIVE XAUUSD</span>
          </div>
          <div class="flex items-baseline gap-1.5">
            <span id="livePrice" class="text-lg sm:text-xl font-bold font-mono text-white">--.--</span>
            <span id="livePriceChange" class="text-[10px] sm:text-xs font-mono text-slate-400">--</span>
          </div>
        </div>
        <div class="flex items-center gap-2 sm:gap-4 shrink-0">
          <div class="text-center">
            <div class="text-[9px] sm:text-[10px] text-slate-500 uppercase">RSI</div>
            <div id="liveRSI" class="text-xs sm:text-sm font-bold font-mono text-slate-300">--</div>
          </div>
          <div class="text-center">
            <div class="text-[9px] sm:text-[10px] text-slate-500 uppercase">EMA20</div>
            <div id="liveEMA20" class="text-xs sm:text-sm font-bold font-mono text-slate-300">--</div>
          </div>
          <div class="text-center">
            <div class="text-[9px] sm:text-[10px] text-slate-500 uppercase">MACD</div>
            <div id="liveMACD" class="text-xs sm:text-sm font-bold font-mono text-slate-300">--</div>
          </div>
          <div class="text-center">
            <div class="text-[9px] sm:text-[10px] text-slate-500 uppercase">TREND</div>
            <div id="liveTrend" class="text-xs sm:text-sm font-bold font-mono text-slate-400">--</div>
          </div>
        </div>
      </div>
    </div>

    <!-- Auto Signal Active Banner -->
    <div id="autoSignalBanner" class="hidden bg-gradient-to-r from-emerald-500/15 via-emerald-500/10 to-transparent border-b border-emerald-500/30 py-2 px-4">
      <div class="max-w-7xl mx-auto flex items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="relative flex h-3 w-3">
            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
            <span class="relative inline-flex rounded-full h-3 w-3 bg-emerald-500"></span>
          </span>
          <span class="text-xs sm:text-sm font-bold text-emerald-300">AUTO SIGNAL កំពុងដំណើរការ</span>
          <span id="autoSymbolsActive" class="text-[10px] sm:text-xs text-emerald-400/70 font-mono">--</span>
          <span id="autoCountdown" class="text-[10px] sm:text-xs text-emerald-400/70 font-mono">--s</span>
        </div>
        <span id="autoLastRun" class="text-[10px] sm:text-xs text-emerald-400/70 font-mono">--:--:--</span>
      </div>
    </div>

    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5 sm:py-8">
      <div class="grid grid-cols-1 md:grid-cols-12 gap-5 sm:gap-6 lg:gap-8 items-start">
        <section class="md:col-span-7 flex flex-col gap-5">
          <div class="glass-panel rounded-2xl p-4 sm:p-6 transition-all duration-300">
            <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
              <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 shrink-0">
                  <i class="fa-solid fa-chart-candlestick"></i>
                </div>
                <div>
                  <h2 id="uploadCardTitle" class="text-base sm:text-lg font-bold text-white">រូបភាពក្រាហ្វទីផ្សារ (Chart)</h2>
                  <p id="uploadCardDesc" class="text-xs text-slate-400">បញ្ចូលរូបភាពក្រាហ្វ TradingView ឬ MT4/MT5 ដើម្បីឱ្យ AI វិភាគ</p>
                </div>
              </div>
              <button id="clearImageBtn" type="button" class="hidden min-h-[38px] items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 transition-all active:scale-95">
                <i class="fa-solid fa-trash-can"></i>
                <span id="clearImageText">លុបរូបភាព</span>
              </button>
            </div>

            <div id="dropZone"
              class="relative group rounded-2xl border-2 border-dashed border-slate-700 hover:border-amber-400/70 bg-[#080D19]/90 transition-all duration-300 min-h-[240px] sm:min-h-[340px] flex flex-col items-center justify-center overflow-hidden cursor-pointer">
              <input type="file" id="chartFileInput" accept="image/*" class="hidden" />
              <div id="uploadPlaceholder" class="p-5 sm:p-6 text-center flex flex-col items-center max-w-md mx-auto">
                <div class="w-14 h-14 sm:w-16 sm:h-16 rounded-2xl bg-gradient-to-br from-amber-500/20 to-amber-600/5 border border-amber-500/30 flex items-center justify-center mb-3.5 animate-float shadow-lg shadow-amber-500/10">
                  <i class="fa-solid fa-cloud-arrow-up text-2xl text-amber-400"></i>
                </div>
                <h3 id="dropTitle" class="text-sm sm:text-lg font-bold text-slate-100 mb-1.5">ចុចជ្រើសរើស ឬ អូសរូបភាពក្រាហ្វដាក់ទីនេះ</h3>
                <p id="dropSub" class="text-xs sm:text-sm text-slate-400 mb-4 leading-relaxed">គាំទ្ររូបភាពពី iPhone Photos, Screenshot MT5/TradingView ឬចុចប៊ូតុង Paste ខាងក្រោម</p>
                <span id="browseBtnBadge" class="min-h-[44px] inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-amber-500/15 text-amber-300 border border-amber-500/30 text-xs sm:text-sm font-semibold group-hover:bg-amber-500 group-hover:text-slate-950 transition-all">
                  <i class="fa-regular fa-image"></i>
                  <span>ជ្រើសរើសរូបភាពផ្សារ</span>
                </span>
              </div>
              <img id="chartPreviewImg" src="" alt="Chart Preview" class="hidden w-full h-full max-h-[420px] object-contain z-10 select-none" />
              <div id="scanningOverlay" class="hidden absolute inset-0 z-20 scanner-grid-overlay backdrop-blur-[1px] flex flex-col items-center justify-center p-4">
                <div class="scanner-line"></div>
                <div class="px-4 py-3 rounded-2xl bg-[#070B14]/95 border border-amber-400/50 shadow-2xl flex items-center gap-3">
                  <i class="fa-solid fa-atom fa-spin text-amber-400 text-xl shrink-0"></i>
                  <div>
                    <p id="scanningTitle" class="text-xs sm:text-sm font-bold text-amber-300"></p> AI កំពុងវិភាគក្រាហ្វ...</p>
                    <p id="scanningSub" class="text-[11px] text-slate-400">កំពុងស្វែងរក Trend, Liquidity, Entry, TP & SL</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-3 mt-3.5">
              <button id="selectPhotoBtn" type="button" class="min-h-[46px] py-2.5 px-3 rounded-xl bg-slate-800/90 hover:bg-slate-700/90 border border-white/10 text-slate-200 font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
                <i class="fa-solid fa-images text-amber-400"></i>
                <span id="selectPhotoBtnText">រើសពី Photos</span>
              </button>
              <button id="pasteClipboardBtn" type="button" class="min-h-[46px] py-2.5 px-3 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/40 text-amber-300 font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
                <i class="fa-solid fa-paste text-amber-400"></i>
                <span id="pasteBtnText">Paste រូបភាព</span>
              </button>
            </div>

            <div class="mt-4">
              <button id="analyzeBtn" type="button"
                class="relative w-full min-h-[54px] py-3.5 px-6 rounded-2xl font-extrabold text-sm sm:text-lg tracking-wide text-slate-950 bg-gradient-to-r from-amber-400 via-yellow-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 shadow-lg shadow-amber-500/25 hover:shadow-amber-500/40 transition-all duration-200 flex items-center justify-center gap-3 active:scale-[0.98] disabled:opacity-60 disabled:cursor-not-allowed overflow-hidden">
                <i id="analyzeBtnIcon" class="fa-solid fa-wand-magic-sparkles text-lg"></i>
                <span id="analyzeBtnText">(ANALYSIS)</span>
              </button>
            </div>
          </div>

          <div class="glass-panel rounded-2xl p-4 sm:p-6">
            <div class="flex items-center justify-between mb-3">
              <div class="flex items-center gap-2">
                <i class="fa-solid fa-brain text-amber-400"></i>
                <h3 id="reasoningTitle" class="text-sm sm:text-base font-bold text-slate-100">ការវិភាគបច្ចេកទេសពី AI</h3>
              </div>
              <span id="timestampBadge" class="text-[11px] font-mono text-slate-400">--:--:--</span>
            </div>
            <div id="reasoningBox" class="p-4 rounded-xl bg-[#080D19] border border-white/5 text-sm text-slate-300 leading-relaxed min-h-[82px]">
              <span id="reasoningPlaceholder" class="text-slate-500 italic">សូមបញ្ចូលរូបភាពក្រាហ្វ រួចចុចប៊ូតុង Analysis ដើម្បីទទួលបានការវិភាគលម្អិត...</span>
            </div>
          </div>
        </section>

        <section class="md:col-span-5 flex flex-col gap-5">
          <div id="signalResultCard" class="glass-panel rounded-2xl p-4 sm:p-6 transition-all duration-500">
            <div class="flex items-center justify-between mb-4 sm:mb-5">
              <div class="flex items-center gap-2.5">
                <div class="w-8 h-8 rounded-lg bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400 shrink-0">
                  <i class="fa-solid fa-tower-broadcast"></i>
                </div>
                <div>
                  <h2 id="signalCardTitle" class="text-base sm:text-lg font-bold text-white">លទ្ធផលសញ្ញាជួញដូរ</h2>
                  <p id="signalCardSub" class="text-xs text-slate-400">Auto-dispatch to Telegram</p>
                </div>
              </div>
              <span id="signalSymbolBadge" class="px-2.5 py-1 rounded-lg bg-amber-500/10 border border-amber-500/30 text-amber-300 font-mono text-xs font-bold shrink-0">XAUUSD</span>
            </div>

            <div id="directionBox" class="relative rounded-2xl p-4 sm:p-5 mb-4 sm:mb-5 bg-[#080D19] border-2 border-slate-800 flex items-center justify-between transition-all duration-500 overflow-hidden">
              <div>
                <span id="directionLabel" class="text-[11px] sm:text-xs font-semibold uppercase tracking-wider text-slate-400 block mb-1">ទិសដៅទីផ្សារ (SIGNAL)</span>
                <div class="flex items-center gap-3">
                  <span id="signalDirectionText" class="text-3xl sm:text-4xl font-black font-mono tracking-wider text-slate-500">WAITING</span>
                  <span id="signalLiveDot" class="hidden w-3 h-3 rounded-full animate-ping"></span>
                </div>
              </div>
              <div id="directionIconWrap" class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-slate-800/80 border border-white/10 flex items-center justify-center text-xl sm:text-2xl text-slate-500 transition-all duration-300">
                <i id="directionIcon" class="fa-solid fa-minus"></i>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 mb-4">
              <div class="rounded-xl p-3.5 bg-[#080D19] border border-sky-500/25 hover:border-sky-400/60 transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <span id="entryLabel" class="text-xs font-bold text-sky-400 flex items-center gap-1.5"><i class="fa-solid fa-right-to-bracket"></i> ENTRY 1</span>
                  <button type="button" data-copy-target="entryInput" data-copy-label="Entry 1" class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-sky-500/15 hover:bg-sky-500/30 text-sky-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90" title="Copy Entry 1"><i class="fa-regular fa-copy"></i></button>
                </div>
                <input id="entryInput" type="text" inputmode="decimal" placeholder="0.00" class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-white focus:outline-none focus:text-sky-300 placeholder-slate-600" />
              </div>
              <div class="rounded-xl p-3.5 bg-[#080D19] border border-sky-500/25 hover:border-sky-400/60 transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <span id="entry2Label" class="text-xs font-bold text-sky-400 flex items-center gap-1.5"><i class="fa-solid fa-right-to-bracket"></i> ENTRY 2</span>
                  <button type="button" data-copy-target="entry2Input" data-copy-label="Entry 2" class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-sky-500/15 hover:bg-sky-500/30 text-sky-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90" title="Copy Entry 2"><i class="fa-regular fa-copy"></i></button>
                </div>
                <input id="entry2Input" type="text" inputmode="decimal" placeholder="Optional..." class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-sky-300 focus:outline-none placeholder-slate-600" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-4">
              <div class="rounded-xl p-3.5 bg-[#080D19] border border-emerald-500/25 hover:border-emerald-400/60 transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <span id="tpLabel" class="text-xs font-bold text-emerald-400 flex items-center gap-1.5"><i class="fa-solid fa-bullseye"></i> TP 1</span>
                  <button type="button" data-copy-target="tpInput" data-copy-label="TP 1" class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/30 text-emerald-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90" title="Copy TP 1"><i class="fa-regular fa-copy"></i></button>
                </div>
                <input id="tpInput" type="text" inputmode="decimal" placeholder="0.00" class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-emerald-300 focus:outline-none placeholder-slate-600" />
              </div>
              <div class="rounded-xl p-3.5 bg-[#080D19] border border-emerald-500/25 hover:border-emerald-400/60 transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <span id="tp2Label" class="text-xs font-bold text-emerald-400 flex items-center gap-1.5"><i class="fa-solid fa-bullseye"></i> TP 2</span>
                  <button type="button" data-copy-target="tp2Input" data-copy-label="TP 2" class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/30 text-emerald-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90" title="Copy TP 2"><i class="fa-regular fa-copy"></i></button>
                </div>
                <input id="tp2Input" type="text" inputmode="decimal" placeholder="Optional..." class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-emerald-400 focus:outline-none placeholder-slate-600" />
              </div>
              <div class="rounded-xl p-3.5 bg-[#080D19] border border-rose-500/25 hover:border-rose-400/60 transition-all">
                <div class="flex items-center justify-between mb-1.5">
                  <span id="slLabel" class="text-xs font-bold text-rose-400 flex items-center gap-1.5"><i class="fa-solid fa-shield-halved"></i> SL</span>
                  <button type="button" data-copy-target="slInput" data-copy-label="SL" class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-rose-500/15 hover:bg-rose-500/30 text-rose-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90" title="Copy SL"><i class="fa-regular fa-copy"></i></button>
                </div>
                <input id="slInput" type="text" inputmode="decimal" placeholder="0.00" class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-rose-300 focus:outline-none placeholder-slate-600" />
              </div>
            </div>

            <div class="rounded-2xl p-4 bg-[#080D19] border border-amber-500/25 mb-4 sm:mb-5">
              <div class="flex items-center justify-between mb-2">
                <span id="winrateLabel" class="text-xs sm:text-sm font-bold text-amber-300 flex items-center gap-2"><i class="fa-solid fa-trophy text-amber-400"></i><span>ភាគរយឈ្នះ (WINRATE)</span></span>
                <div class="flex items-center gap-1">
                  <input id="winrateInput" type="number" inputmode="numeric" min="0" max="100" placeholder="0" class="w-16 text-right bg-transparent font-mono text-xl font-extrabold text-amber-400 focus:outline-none" />
                  <span class="font-mono text-lg font-bold text-amber-400">%</span>
                </div>
              </div>
              <div class="w-full h-3 rounded-full bg-slate-800/90 overflow-hidden p-0.5 border border-white/5">
                <div id="winrateBar" class="h-full rounded-full bg-gradient-to-r from-amber-500 via-yellow-400 to-emerald-400 transition-all duration-700 ease-out" style="width: 0%"></div>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <button id="sendTelegramBtn" type="button" class="min-h-[48px] py-3 px-4 rounded-xl bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/40 text-sky-300 font-semibold text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
                <i class="fa-brands fa-telegram text-base"></i>
                <span id="sendTgBtnText">ផ្ញើទៅ Telegram ម្តងទៀត</span>
              </button>
              <button id="copySignalBtn" type="button" class="min-h-[48px] py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 text-slate-200 font-semibold text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
                <i class="fa-regular fa-copy text-base"></i>
                <span id="copyBtnText">ចម្លងសញ្ញា (Copy)</span>
              </button>
            </div>
          </div>
        </section>
      </div>
    </main>

    <footer class="border-t border-white/10 bg-[#070B14]/95 pt-4 pb-safe px-4 mt-6">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <div class="flex items-center gap-2">
          <span class="font-bold text-amber-400">VATH AUTO Signal</span>
          <span>•</span>
          <span>Powered by Google Gemini Vision & Telegram Bot API</span>
        </div>
        <p id="riskDisclaimer" class="text-[11px] text-slate-500 text-center sm:text-right">ការជួញដូរមានហានិភ័យ សូមគ្រប់គ្រងដើមទុន (Risk Management) ឱ្យបានត្រឹមត្រូវ។</p>
      </div>
    </footer>
  </div>

  <!-- Indicators View -->
  <div id="indicatorsView" class="view-hidden flex flex-col min-h-screen w-full">
    <header class="sticky top-0 z-40 border-b border-white/10 bg-[#070B14]/90 backdrop-blur-xl pt-safe">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between gap-2">
        <div class="flex items-center gap-3">
          <button id="backFromIndicatorsBtn" type="button"
            class="min-h-[44px] min-w-[44px] flex items-center justify-center px-3 py-2 rounded-xl bg-slate-800/90 hover:bg-amber-500/20 border border-white/10 hover:border-amber-400/50 text-slate-100 hover:text-amber-300 transition-all active:scale-95">
            <i class="fa-solid fa-arrow-left text-lg"></i>
          </button>
          <div>
            <h1 class="text-base sm:text-xl font-extrabold text-white">TradingView Indicators</h1>
            <p class="text-xs text-slate-400">ពិនិត្យក្រាហ្វផ្ទាល់ពី TradingView</p>
          </div>
        </div>
      </div>
    </header>
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5 sm:py-8">
      <div class="glass-panel rounded-2xl p-2 sm:p-4 overflow-hidden h-[600px] sm:h-[700px] w-full">
        <div id="tradingview_widget" class="w-full h-full rounded-xl overflow-hidden"></div>
      </div>
    </main>
    <footer class="border-t border-white/10 bg-[#070B14]/95 pt-4 pb-safe px-4 mt-6">
      <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
        <div class="flex items-center gap-2">
          <span class="font-bold text-amber-400">VATH AUTO Signal</span>
          <span>•</span>
          <span>TradingView Live Widget</span>
        </div>
        <p class="text-[11px] text-slate-500 text-center sm:text-right">ការជួញដូរមានហានិភ័យ សូមគ្រប់គ្រងដើមទុន (Risk Management) ឱ្យបានត្រឹមត្រូវ។</p>
      </div>
    </footer>
  </div>

  <!-- Chat AI View -->
  <div id="chatAiView" class="view-hidden flex flex-col h-screen w-full relative">
    <header class="sticky top-0 z-40 border-b border-white/10 bg-[#070B14]/90 backdrop-blur-xl pt-safe shrink-0">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between gap-2">
        <div class="flex items-center gap-3">
          <button id="backFromChatBtn" type="button"
            class="min-h-[44px] min-w-[44px] flex items-center justify-center px-3 py-2 rounded-xl bg-slate-800/90 hover:bg-emerald-500/20 border border-white/10 hover:border-emerald-400/50 text-slate-100 hover:text-emerald-300 transition-all active:scale-95">
            <i class="fa-solid fa-arrow-left text-lg"></i>
          </button>
          <div class="flex items-center gap-2.5">
            <div class="w-9 h-9 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
              <i class="fa-solid fa-robot text-base"></i>
            </div>
            <div>
              <h1 class="text-base font-extrabold text-white">VATH AI Assistant</h1>
              <p class="text-[11px] text-emerald-400 flex items-center gap-1">
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                Online • Expert in XAUUSD & BTCUSD
              </p>
            </div>
          </div>
        </div>
        <button id="clearChatBtn" type="button" title="Clear Chat" class="min-h-[44px] min-w-[44px] flex items-center justify-center px-3 py-2 rounded-xl bg-slate-800/90 hover:bg-rose-500/20 border border-white/10 text-slate-400 hover:text-rose-400 transition-all active:scale-95">
          <i class="fa-solid fa-trash-can text-base"></i>
        </button>
      </div>
    </header>

    <div id="chatMessages" class="flex-1 overflow-y-auto ios-scroll w-full max-w-4xl mx-auto px-4 py-5 space-y-4 pb-4">
      <div class="flex items-start gap-2.5">
        <div class="w-8 h-8 rounded-full bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-emerald-400 shrink-0">
          <i class="fa-solid fa-robot text-sm"></i>
        </div>
        <div class="chat-bubble-ai p-3.5 max-w-[85%] sm:max-w-[75%]">
          <p class="text-sm leading-relaxed">សួស្តី! ខ្ញុំគឺជាជំនួយការ AI របស់ VATH ដែលឯកទេសខាង <b class="text-amber-400">XAUUSD (មាស)</b> និង <b class="text-orange-400">BTCUSD (Bitcoin)</b>។</p>
          <p class="text-sm leading-relaxed mt-2">អ្នកអាចសួរខ្ញុំអំពី៖</p>
          <ul class="text-sm mt-1.5 space-y-1 text-slate-300">
            <li>• ការវិភាគបច្ចេកទេស XAUUSD និង BTCUSD</li>
            <li>• យុទ្ធសាស្ត្រ ICT / Smart Money Concepts</li>
            <li>• ការគ្រប់គ្រងហានិភ័យ (Risk Management)</li>
            <li>• ចិត្តវិទ្យាពាណិជ្ជករ (Trading Psychology)</li>
          </ul>
        </div>
      </div>
    </div>

    <div class="w-full border-t border-white/10 bg-[#070B14]/95 backdrop-blur-xl shrink-0 pb-safe">
      <div class="max-w-4xl mx-auto px-4 py-3">
        <form id="chatForm" class="flex items-end gap-2">
          <div class="flex-1 relative">
            <textarea id="chatInput" rows="1" placeholder="សួរអំពី XAUUSD ឬ BTCUSD..." 
              class="w-full min-h-[46px] max-h-[120px] py-3 pl-4 pr-4 rounded-2xl bg-[#080D19] border border-white/15 focus:border-emerald-400 text-base text-white focus:outline-none transition-colors resize-none ios-scroll"></textarea>
          </div>
          <button id="sendChatBtn" type="submit"
            class="min-h-[46px] min-w-[46px] flex items-center justify-center rounded-2xl bg-gradient-to-br from-emerald-500 to-emerald-600 hover:from-emerald-400 hover:to-emerald-500 text-white shadow-lg shadow-emerald-500/30 transition-all active:scale-95 disabled:opacity-50 disabled:cursor-not-allowed">
            <i class="fa-solid fa-paper-plane text-base"></i>
          </button>
        </form>
        <p class="text-[10px] text-slate-500 text-center mt-1.5">AI អាចធ្វើខុសបាន។ សូមផ្ទៀងផ្ទាត់ព័ត៌មានសំខាន់ៗដោយខ្លួនឯង។</p>
      </div>
    </div>
  </div>

  <!-- Settings Modal -->
  <div id="settingsModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4 bg-black/80 backdrop-blur-md transition-opacity">
    <div class="glass-panel rounded-t-3xl sm:rounded-3xl max-w-lg w-full max-h-[92vh] flex flex-col border-t sm:border border-amber-500/30 shadow-2xl relative pb-safe">
      <div class="flex items-center justify-between p-5 sm:px-7 sm:pt-6 pb-4 border-b border-white/10 shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400"><i class="fa-solid fa-sliders text-lg"></i></div>
          <div>
            <h3 id="modalTitle" class="text-base sm:text-lg font-extrabold text-white">ការកំណត់ប្រព័ន្ធ (Settings)</h3>
            <p id="modalSubtitle" class="text-xs text-slate-400">កំណត់ Gemini API Key, Telegram Bot & ភាសា</p>
          </div>
        </div>
        <button id="closeSettingsBtn" type="button" class="min-w-[44px] min-h-[44px] rounded-xl bg-slate-800/80 hover:bg-rose-500/20 text-slate-400 hover:text-rose-400 flex items-center justify-center transition-colors"><i class="fa-solid fa-xmark text-lg"></i></button>
      </div>

      <div class="p-5 sm:px-7 overflow-y-auto ios-scroll space-y-4 flex-1">
        <div>
          <label id="langSettingLabel" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-2"><i class="fa-solid fa-language text-amber-400 mr-1.5"></i> ភាសាប្រព័ន្ធ (Language)</label>
          <div class="grid grid-cols-2 gap-2.5 p-1 rounded-xl bg-[#080D19] border border-white/10">
            <button type="button" id="langKmBtn" class="min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all bg-amber-500 text-slate-950 shadow"><span>🇰🇭 ភាសាខ្មែរ</span></button>
            <button type="button" id="langEnBtn" class="min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all text-slate-400 hover:text-white"><span>🇺🇸 English</span></button>
          </div>
        </div>
        <div>
          <label id="geminiKeyLabel" for="geminiApiKeyInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5"><i class="fa-solid fa-key text-amber-400 mr-1.5"></i> Gemini API Key</label>
          <div class="relative">
            <input id="geminiApiKeyInput" type="password" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="AIzaSy..." class="w-full min-h-[46px] pl-4 pr-12 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-amber-400 text-base font-mono text-white focus:outline-none transition-colors" />
            <button type="button" id="toggleKeyVisibility" class="min-w-[44px] min-h-[44px] flex items-center justify-center absolute right-1 top-1/2 -translate-y-1/2 text-slate-400 hover:text-amber-400"><i class="fa-regular fa-eye"></i></button>
          </div>
          <p id="geminiHelpText" class="text-[11px] text-slate-400 mt-1">ទទួលបាន Key ដោយឥតគិតថ្លៃពី Google AI Studio</p>
        </div>
        <div>
          <label for="twelveDataKeyInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5"><i class="fa-solid fa-database text-sky-400 mr-1.5"></i> Twelve Data API Key</label>
          <input id="twelveDataKeyInput" type="text" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="ឧ. abc123def456..." class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-sky-400 text-base font-mono text-white focus:outline-none transition-colors" />
          <p class="text-[11px] text-slate-400 mt-1">សម្រាប់ Real-time Price & Indicators (ឥតគិតថ្លៃ 800 req/day)</p>
        </div>
        <div>
          <label id="modelSelectLabel" for="geminiModelSelect" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5"><i class="fa-solid fa-robot text-amber-400 mr-1.5"></i> Gemini AI Model</label>
          <select id="geminiModelSelect" class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-amber-400 text-base font-mono text-white focus:outline-none">
            <option value="gemini-2.5-flash">gemini-2.5-flash (រហ័ស & ឆ្លាតវៃ - Recommended)</option>
            <option value="gemini-2.5-flash-lite">gemini-2.5-flash-lite (លឿនបំផុត)</option>
            <option value="gemini-2.5-pro">gemini-2.5-pro (វិភាគស៊ីជម្រៅ)</option>
          </select>
        </div>
        <div>
          <label id="tgTokenLabel" for="tgBotTokenInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5"><i class="fa-brands fa-telegram text-sky-400 mr-1.5"></i> Telegram Bot Token</label>
          <input id="tgBotTokenInput" type="text" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="1234567890:ABCdefGHIjklMNOpqrsTUVwxyz" class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-sky-400 text-base font-mono text-white focus:outline-none transition-colors" />
        </div>
        <div>
          <label id="tgChatIdLabel" for="tgChatIdInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5"><i class="fa-solid fa-hashtag text-sky-400 mr-1.5"></i> Telegram Chat ID / Channel ID</label>
          <input id="tgChatIdInput" type="text" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="-1001234567890 ឬ 987654321" class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-sky-400 text-base font-mono text-white focus:outline-none transition-colors" />
        </div>
      </div>

      <div class="p-5 sm:px-7 pt-4 border-t border-white/10 flex flex-col sm:flex-row gap-3 shrink-0">
        <button id="testTelegramBtn" type="button" class="min-h-[48px] flex-1 py-3 px-4 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 border border-sky-400/40 text-sky-300 text-sm font-bold flex items-center justify-center gap-2 transition-all active:scale-95">
          <i class="fa-solid fa-paper-plane"></i><span id="testTgBtnText">សាកល្បង Telegram</span>
        </button>
        <button id="saveSettingsBtn" type="button" class="min-h-[48px] flex-1 py-3 px-4 rounded-xl bg-gradient-to-r from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-slate-950 text-sm font-extrabold flex items-center justify-center gap-2 shadow-lg shadow-amber-500/20 transition-all active:scale-95">
          <i class="fa-solid fa-check"></i><span id="saveSettingsBtnText">រក្សាទុក (Save)</span>
        </button>
      </div>
    </div>
  </div>

  <!-- Auto Signal Symbol Selection Modal -->
  <div id="autoSignalSymbolModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4 bg-black/80 backdrop-blur-md transition-opacity">
    <div class="glass-panel rounded-t-3xl sm:rounded-3xl max-w-lg w-full max-h-[92vh] flex flex-col border-t sm:border border-emerald-500/30 shadow-2xl relative pb-safe">
      <div class="flex items-center justify-between p-5 sm:px-7 sm:pt-6 pb-4 border-b border-white/10 shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400">
            <i class="fa-solid fa-robot text-lg"></i>
          </div>
          <div>
            <h3 class="text-base sm:text-lg font-extrabold text-white">Auto Signal - ជ្រើសរើស Symbol</h3>
            <p class="text-xs text-slate-400">ជ្រើសរើស Symbol ដែលអ្នកចង់ឱ្យ AI វិភាគស្វ័យប្រវត្តិ</p>
          </div>
        </div>
        <button id="closeAutoSignalModalBtn" type="button" class="min-w-[44px] min-h-[44px] rounded-xl bg-slate-800/80 hover:bg-rose-500/20 text-slate-400 hover:text-rose-400 flex items-center justify-center transition-colors"><i class="fa-solid fa-xmark text-lg"></i></button>
      </div>

      <div class="p-5 sm:px-7 overflow-y-auto ios-scroll space-y-4 flex-1">
        <p class="text-sm text-slate-300 leading-relaxed">ជ្រើសរើស Symbol មួយ ឬច្រើនដែលអ្នកចង់ឱ្យ Auto Signal វិភាគរៀងរាល់ 5 នាទី ។</p>
        
        <div class="space-y-3">
          <div id="autoSelectXAUUSD" class="symbol-select-card rounded-xl p-4 bg-[#080D19] border-2 border-white/10 hover:border-amber-400/50">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400">
                  <i class="fa-solid fa-coins text-xl"></i>
                </div>
                <div>
                  <h4 class="text-base font-bold text-white">XAUUSD</h4>
                  <p class="text-xs text-slate-400">Gold / US Dollar</p>
                </div>
              </div>
              <div class="check-icon w-8 h-8 rounded-full bg-emerald-500 flex items-center justify-center text-white">
                <i class="fa-solid fa-check text-sm"></i>
              </div>
            </div>
          </div>

          <div id="autoSelectBTCUSD" class="symbol-select-card rounded-xl p-4 bg-[#080D19] border-2 border-white/10 hover:border-orange-400/50">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-3">
                <div class="w-12 h-12 rounded-xl bg-orange-500/15 border border-orange-500/30 flex items-center justify-center text-orange-400">
                  <i class="fa-brands fa-bitcoin text-xl"></i>
                </div>
                <div>
                  <h4 class="text-base font-bold text-white">BTCUSD</h4>
                  <p class="text-xs text-slate-400">Bitcoin / US Dollar</p>
                </div>
              </div>
              <div class="check-icon w-8 h-8 rounded-full bg-emerald-500 flex items-center justify-center text-white">
                <i class="fa-solid fa-check text-sm"></i>
              </div>
            </div>
          </div>
        </div>
        
        <p class="text-[11px] text-slate-500 text-center">ចុចលើ Symbol ដើម្បីជ្រើស/មិនជ្រើស ។ អ្នកអាចជ្រើសទាំងពីរបាន ។</p>
      </div>

      <div class="p-5 sm:px-7 pt-4 border-t border-white/10 flex flex-col sm:flex-row gap-3 shrink-0">
        <button id="cancelAutoSignalBtn" type="button" class="min-h-[48px] flex-1 py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 text-slate-300 text-sm font-bold flex items-center justify-center gap-2 transition-all active:scale-95">
          <i class="fa-solid fa-xmark"></i>
          <span>បោះបង់</span>
        </button>
        <button id="startAutoSignalBtn" type="button" class="min-h-[48px] flex-1 py-3 px-4 rounded-xl bg-gradient-to-r from-emerald-500 to-emerald-600 hover:from-emerald-400 hover:to-emerald-500 text-white text-sm font-extrabold flex items-center justify-center gap-2 shadow-lg shadow-emerald-500/30 transition-all active:scale-95">
          <i class="fa-solid fa-play"></i>
          <span>ចាប់ផ្តើម Auto Signal</span>
        </button>
      </div>
    </div>
  </div>

  <!-- EA Coming Soon Modal -->
  <div id="eaModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md transition-opacity">
    <div class="glass-panel rounded-3xl max-w-sm w-full flex flex-col border border-purple-500/30 shadow-2xl relative pb-safe">
      <div class="p-6 sm:p-8 text-center">
        <div class="w-20 h-20 mx-auto mb-5 rounded-full bg-purple-500/15 border-2 border-purple-500/30 flex items-center justify-center text-purple-400 animate-pulse">
          <i class="fa-solid fa-robot text-4xl"></i>
        </div>
        <h3 class="text-xl sm:text-2xl font-extrabold text-white mb-2">EA - Expert Advisor</h3>
        <p class="text-sm text-slate-300 leading-relaxed mb-1">មុខងារនេះ</p>
        <p class="text-lg font-bold text-purple-400 mb-4">មិនទាន់មាន សូមរង់ចាំ</p>
        <p class="text-xs text-slate-500 leading-relaxed">យើងកំពុងអភិវឌ្ឍន៍ EA ដើម្បីឱ្យអ្នកអាចធ្វើការជួញដូរដោយស្វ័យប្រវត្តិ ។ សូមរង់ចាំការអាប់ដេតនៅពេលខាងមុខ ។</p>
      </div>
      
      <div class="p-5 pt-0">
        <button id="closeEaModalBtn" type="button" class="w-full min-h-[48px] py-3 px-4 rounded-xl bg-gradient-to-r from-purple-500 to-purple-600 hover:from-purple-400 hover:to-purple-500 text-white text-sm font-extrabold flex items-center justify-center gap-2 shadow-lg shadow-purple-500/30 transition-all active:scale-95">
          <i class="fa-solid fa-check"></i>
          <span>យល់ព្រម</span>
        </button>
      </div>
    </div>
  </div>

  <!-- About Modal -->
  <div id="aboutModal" class="hidden fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/80 backdrop-blur-md transition-opacity">
    <div class="glass-panel rounded-3xl max-w-md w-full flex flex-col border border-indigo-500/30 shadow-2xl relative pb-safe max-h-[92vh]">
      <!-- Header -->
      <div class="p-5 sm:p-6 text-center border-b border-white/10 shrink-0">
        <div class="w-16 h-16 mx-auto mb-3 rounded-2xl bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500 flex items-center justify-center text-white shadow-lg shadow-indigo-500/30">
          <i class="fa-solid fa-chart-line text-3xl"></i>
        </div>
        <h3 class="text-lg sm:text-xl font-extrabold bg-gradient-to-r from-amber-200 via-amber-400 to-yellow-500 bg-clip-text text-transparent">VATH AUTO SIGNAL</h3>
        <p class="text-[11px] text-slate-400 mt-1">AI-Powered Trading Analysis Platform</p>
      </div>

      <!-- Content -->
      <div class="p-5 sm:p-6 overflow-y-auto ios-scroll flex-1 space-y-5">
        <!-- AI QP Feature: placed at the top so it is immediately visible in About -->
        <!-- AI QP Feature -->
        <button id="openAIQPBtn" type="button" class="w-full rounded-xl p-4 bg-gradient-to-r from-cyan-500/15 to-indigo-500/15 border border-cyan-400/40 hover:border-cyan-300/70 hover:from-cyan-500/20 hover:to-indigo-500/20 text-left transition-all">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-xl bg-cyan-500/20 flex items-center justify-center text-cyan-300"><i class="fa-solid fa-wand-magic-sparkles text-xl"></i></div>
            <div class="flex-1 min-w-0"><p class="text-sm font-extrabold text-cyan-200">AI QP</p><p class="text-[11px] text-slate-400">Upload Chart · ICT Analysis · Draw Chart · Telegram</p></div>
            <i class="fa-solid fa-chevron-right text-cyan-300"></i>
          </div>
        </button>

        <!-- Team Section -->
        <div class="text-center">
          <p class="text-xs font-bold text-indigo-300 uppercase tracking-wider mb-3">បង្កើតឡើងដោយស្នាដៃ</p>
          <div class="grid grid-cols-3 gap-2">
            <!-- VATH ជាមួយរូបភាព -->
            <div class="rounded-xl p-3 bg-[#080D19] border border-indigo-500/30">
              <div class="w-12 h-12 mx-auto mb-2 rounded-full bg-indigo-500/20 border border-indigo-400/40 overflow-hidden">
                <img src="https://i.postimg.cc/c4mJ2fjg/photo-2026-12-06-00-49-28.jpg" alt="VATH" class="w-full h-full object-cover" />
              </div>
              <p class="text-xs font-bold text-white">VATH</p>
            </div>
            <!-- YATHY ជាមួយរូបភាព -->
            <div class="rounded-xl p-3 bg-[#080D19] border border-purple-500/30">
              <div class="w-12 h-12 mx-auto mb-2 rounded-full bg-purple-500/20 border border-purple-400/40 overflow-hidden">
                <img src="https://i.postimg.cc/7hjVQGp8/photo-2026-12-07-09-43-30.jpg" alt="YATHY" class="w-full h-full object-cover" />
              </div>
              <p class="text-xs font-bold text-white">YATHY</p>
            </div>
            <!-- NARITH ជាមួយរូបភាព -->
            <div class="rounded-xl p-3 bg-[#080D19] border border-pink-500/30">
              <div class="w-12 h-12 mx-auto mb-2 rounded-full bg-pink-500/20 border border-pink-400/40 overflow-hidden">
                <img src="https://i.postimg.cc/C5wBMFk7/photo-2026-12-07-09-46-19.jpg" alt="NARITH" class="w-full h-full object-cover" />
              </div>
              <p class="text-xs font-bold text-white">NARITH</p>
            </div>
          </div>
        </div>

        <!-- Purpose Section -->
        <div class="rounded-xl p-4 bg-gradient-to-br from-indigo-500/10 to-purple-500/10 border border-indigo-500/20">
          <div class="flex items-start gap-2 mb-2">
            <i class="fa-solid fa-bullseye text-indigo-400 mt-0.5"></i>
            <p class="text-xs font-bold text-indigo-300 uppercase tracking-wider">គោលបំណង</p>
          </div>
          <p class="text-sm text-slate-200 leading-relaxed">
            បង្កើតឡើងក្នុងគោលបំណងជួយអ្នកដែលចូលមកវិស័យនេះដំបូង ដែលមិនទាន់ចេះវិភាគទីផ្សារ និងមិនងាយខាតបង់ទៅលើវិស័យនេះ ។ ទើបយើងទាំងបីនាក់បានបង្កើតវាឡើងមក ។
          </p>
        </div>

        <!-- AI Systems -->
        <div class="rounded-xl p-4 bg-[#080D19] border border-emerald-500/20">
          <div class="flex items-start gap-2 mb-2">
            <i class="fa-solid fa-microchip text-emerald-400 mt-0.5"></i>
            <p class="text-xs font-bold text-emerald-300 uppercase tracking-wider">ប្រព័ន្ធ AI ដែលប្រើប្រាស់</p>
          </div>
          <p class="text-xs text-slate-300 leading-relaxed mb-3">ប្រព័ន្ធនេះប្រើ AI ច្រើនដំណាលគ្នា ដើម្បីធ្វើការក្នុងពេលតែមួយ ៖</p>
          <div class="grid grid-cols-2 gap-1.5">
            <div class="flex items-center gap-1.5 px-2 py-1.5 rounded-lg bg-emerald-500/10 border border-emerald-500/20">
              <span class="w-1.5 h-1.5 rounded-full bg-emerald-400"></span>
              <span class="text-xs font-semibold text-emerald-200">Gemini</span>
            </div>
            <div class="flex items-center gap-1.5 px-2 py-1.5 rounded-lg bg-sky-500/10 border border-sky-500/20">
              <span class="w-1.5 h-1.5 rounded-full bg-sky-400"></span>
              <span class="text-xs font-semibold text-sky-200">Kimi</span>
            </div>
            <div class="flex items-center gap-1.5 px-2 py-1.5 rounded-lg bg-purple-500/10 border border-purple-500/20">
              <span class="w-1.5 h-1.5 rounded-full bg-purple-400"></span>
              <span class="text-xs font-semibold text-purple-200">GPT</span>
            </div>
            <div class="flex items-center gap-1.5 px-2 py-1.5 rounded-lg bg-amber-500/10 border border-amber-500/20">
              <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
              <span class="text-xs font-semibold text-amber-200">Manus</span>
            </div>
            <div class="flex items-center gap-1.5 px-2 py-1.5 rounded-lg bg-indigo-500/10 border border-indigo-500/20 col-span-2">
              <span class="w-1.5 h-1.5 rounded-full bg-indigo-400"></span>
              <span class="text-xs font-semibold text-indigo-200">DeepSeek</span>
            </div>
          </div>
        </div>

        <!-- Features -->
        <div class="rounded-xl p-4 bg-[#080D19] border border-amber-500/20">
          <div class="flex items-start gap-2 mb-3">
            <i class="fa-solid fa-star text-amber-400 mt-0.5"></i>
            <p class="text-xs font-bold text-amber-300 uppercase tracking-wider">មុខងារដែលមាន</p>
          </div>
          <div class="space-y-1.5">
            <div class="flex items-center gap-2 text-xs text-slate-300">
              <i class="fa-solid fa-check text-emerald-400 text-[10px]"></i>
              <span>ភាសាខ្មែរ & អង់គ្លេស</span>
            </div>
            <div class="flex items-center gap-2 text-xs text-slate-300">
              <i class="fa-solid fa-check text-emerald-400 text-[10px]"></i>
              <span>Indicators (TradingView Live)</span>
            </div>
            <div class="flex items-center gap-2 text-xs text-slate-300">
              <i class="fa-solid fa-check text-emerald-400 text-[10px]"></i>
              <span>News (Forex Factory)</span>
            </div>
            <div class="flex items-center gap-2 text-xs text-slate-300">
              <i class="fa-solid fa-check text-emerald-400 text-[10px]"></i>
              <span>AI Chat (សន្ទនាជាមួយ AI)</span>
            </div>
            <div class="flex items-center gap-2 text-xs text-slate-300">
              <i class="fa-solid fa-check text-emerald-400 text-[10px]"></i>
              <span>Auto Signal (វិភាគស្វ័យប្រវត្តិ)</span>
            </div>
            <div class="flex items-center gap-2 text-xs text-slate-300">
              <i class="fa-solid fa-check text-emerald-400 text-[10px]"></i>
              <span>XAUUSD & BTCUSD</span>
            </div>
          </div>
        </div>

        <!-- Disclaimer -->
        <div class="rounded-xl p-4 bg-rose-500/10 border border-rose-500/30">
          <div class="flex items-start gap-2 mb-2">
            <i class="fa-solid fa-triangle-exclamation text-rose-400 mt-0.5"></i>
            <p class="text-xs font-bold text-rose-300 uppercase tracking-wider">ការជូនដំណឹងសំខាន់</p>
          </div>
          <p class="text-xs text-rose-200/90 leading-relaxed">
            យើងមិនធានាថា Winrate នឹងឈានដល់ 100% នោះទេ ។ ការជួញដូរតែងតែមានហានិភ័យ ។ សូមប្រើប្រាស់ដោយការយល់ដឹង និងគ្រប់គ្រងដើមទុនឱ្យបានត្រឹមត្រូវ ។
          </p>
        </div>
      </div>

      <!-- Footer Button -->
      <div class="p-5 pt-0 shrink-0">
        <button id="closeAboutModalBtn" type="button" class="w-full min-h-[48px] py-3 px-4 rounded-xl bg-gradient-to-r from-indigo-500 to-purple-600 hover:from-indigo-400 hover:to-purple-500 text-white text-sm font-extrabold flex items-center justify-center gap-2 shadow-lg shadow-indigo-500/30 transition-all active:scale-95">
          <i class="fa-solid fa-heart"></i>
          <span>អរគុណសម្រាប់ការគាំទ្រ</span>
        </button>
      </div>
    </div>
  </div>

  <!-- AI QP Chart Analysis Page -->
  <div id="aiqpPage" class="hidden fixed inset-0 z-[80] bg-[#070B14] overflow-y-auto">
    <div class="max-w-5xl mx-auto min-h-full p-4 sm:p-6 pb-10">
      <div class="flex items-center justify-between gap-3 mb-5">
        <button id="aiqpBackBtn" type="button" class="min-h-[42px] px-3 rounded-xl bg-slate-800 border border-white/10 text-slate-200 flex items-center gap-2"><i class="fa-solid fa-arrow-left"></i><span>ត្រឡប់ទៅ About</span></button>
        <div class="text-right"><h2 class="text-xl font-black text-cyan-300">AI QP</h2><p class="text-[10px] text-slate-500">ICT Chart Vision & Annotation</p></div>
      </div>
      <div class="glass-panel rounded-2xl border border-cyan-500/25 p-4 sm:p-5 space-y-4">
        <div><h3 class="font-bold text-white">បញ្ចូលរូបភាពក្រាហ្វ</h3><p class="text-xs text-slate-400 mt-1">Upload រូបភាព TradingView ឬ MT5 ដើម្បីឱ្យ AI ពិនិត្យ និងគូសសញ្ញាលើក្រាហ្វ។</p></div>
        <input id="aiqpFileInput" type="file" accept="image/png,image/jpeg,image/webp" class="hidden" />
        <button id="aiqpChooseBtn" type="button" class="w-full min-h-[54px] rounded-xl border border-dashed border-cyan-400/50 bg-cyan-500/5 text-cyan-200 font-semibold flex items-center justify-center gap-2"><i class="fa-regular fa-image"></i> ជ្រើសរើសរូបភាពក្រាហ្វ</button>
        <div id="aiqpPreviewWrap" class="hidden rounded-xl overflow-hidden border border-white/10 bg-black/30"><canvas id="aiqpCanvas" class="block w-full h-auto"></canvas></div>
        <div id="aiqpPlaceholder" class="rounded-xl min-h-[170px] border border-white/10 bg-[#080D19] flex flex-col items-center justify-center text-slate-500 gap-2"><i class="fa-solid fa-chart-candlestick text-4xl"></i><span class="text-xs">រូបភាពវិភាគនឹងបង្ហាញនៅទីនេះ</span></div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
          <button id="aiqpAnalyzeBtn" type="button" disabled class="min-h-[50px] rounded-xl bg-gradient-to-r from-cyan-600 to-indigo-600 disabled:opacity-40 text-white font-bold flex items-center justify-center gap-2"><i class="fa-solid fa-brain"></i><span>AI វិភាគ និងគូសក្រាហ្វ</span></button>
          <button id="aiqpSendBtn" type="button" disabled class="min-h-[50px] rounded-xl bg-sky-500/15 border border-sky-400/40 disabled:opacity-40 text-sky-200 font-bold flex items-center justify-center gap-2"><i class="fa-brands fa-telegram"></i><span>ផ្ញើរូបភាពទៅ Telegram</span></button>
        </div>
        <div id="aiqpStatus" class="text-xs text-slate-400" aria-live="polite">សូមជ្រើសរើសរូបភាពមុនចាប់ផ្តើមវិភាគ។</div>
        <div id="aiqpAnalysis" class="hidden rounded-xl p-4 bg-[#080D19] border border-emerald-500/20 text-sm text-slate-200 whitespace-pre-wrap leading-relaxed"></div>
        <p class="text-[10px] text-rose-300/80">ចំណាំ៖ ការគូសក្រាហ្វ និងការវិភាគ AI អាចមានកំហុស។ សូមពិនិត្យកម្រិតតម្លៃដោយខ្លួនឯង មុនធ្វើការជួញដូរ។</p>
      </div>
    </div>
  </div>

  <script src="https://s3.tradingview.com/tv.js"></script>
  <script>
    // =========================================================================
    // 1. BILINGUAL DICTIONARY
    // =========================================================================
    const i18n = {
      km: {
        headerSubtitle: "ប្រព័ន្ធ AI Gemini វិភាគទីផ្សារមាស & Bitcoin",
        settingsBtnText: "ការកំណត់", uploadCardTitle: "រូបភាពក្រាហ្វទីផ្សារ (Chart)",
        uploadCardDesc: "បញ្ចូលរូបភាពក្រាហ្វ TradingView ឬ MT4/MT5 ដើម្បីឱ្យ AI វិភាគ",
        clearImageText: "លុបរូបភាព", dropTitle: "ចុចជ្រើសរើស ឬ អូសរូបភាពក្រាហ្វដាក់ទីនេះ",
        dropSub: "គាំទ្ររូបភាពពី iPhone Photos, Screenshot MT5/TradingView ឬចុចប៊ូតុង Paste ខាងក្រោម",
        browseBtnBadge: "ជ្រើសរើសរូបភាពផ្សារ", selectPhotoBtnText: "រើសពី Photos",
        pasteBtnText: "Paste រូបភាព", scanningTitle: "Gemini AI កំពុងវិភាគក្រាហ្វ...",
        scanningSub: "កំពុងស្វែងរក Trend, Liquidity, Entry, TP & SL",
        analyzeBtnText: "វិភាគទីផ្សារ (ANALYSIS)", analyzingBtnText: "កំពុងវិភាគ...",
        reasoningTitle: "ការវិភាគបច្ចេកទេសពី Gemini AI",
        reasoningPlaceholder: "សូមបញ្ចូលរូបភាពក្រាហ្វ រួចចុចប៊ូតុង Analysis ដើម្បីទទួលបានការវិភាគលម្អិត...",
        signalCardTitle: "លទ្ធផលសញ្ញាជួញដូរ", signalCardSub: "Auto-dispatch to Telegram",
        directionLabel: "ទិសដៅទីផ្សារ (SIGNAL)", winrateLabel: "ភាគរយឈ្នះ (WINRATE)",
        sendTgBtnText: "ផ្ញើទៅ Telegram ម្តងទៀត", copyBtnText: "ចម្លងសញ្ញា (Copy)",
        riskDisclaimer: "ការជួញដូរមានហានិភ័យ សូមគ្រប់គ្រងដើមទុន (Risk Management) ឱ្យបានត្រឹមត្រូវ។",
        modalTitle: "ការកំណត់ប្រព័ន្ធ (Settings)", modalSubtitle: "កំណត់ Gemini API Key, Telegram Bot & ភាសា",
        langSettingLabel: "ភាសាប្រព័ន្ធ (Language)", geminiKeyLabel: "Gemini API Key",
        geminiHelpText: "ទទួលបាន Key ដោយឥតគិតថ្លៃពី Google AI Studio",
        modelSelectLabel: "Gemini AI Model", tgTokenLabel: "Telegram Bot Token",
        tgChatIdLabel: "Telegram Chat ID / Channel ID", testTgBtnText: "សាកល្បង Telegram",
        saveSettingsBtnText: "រក្សាទុក (Save)",
        toastInvalidFile: "សូមជ្រើសរើសឯកសាររូបភាព (JPG, PNG, WEBP)។",
        toastNoImage: "សូមបញ្ចូលរូបភាពក្រាហ្វជាមុនសិន។",
        toastNoApiKey: "សូមបញ្ចូល Gemini API Key ក្នុង Settings ជាមុនសិន។",
        toastPasteSuccess: "បាន Paste រូបភាពក្រាហ្វជោគជ័យ!",
        toastPasteEmpty: "មិនមានរូបភាពនៅក្នុង Clipboard ទេ។",
        toastAnalysisDone: "វិភាគក្រាហ្វដោយ Gemini AI បានជោគជ័យ!",
        toastPriceCopied: "បានចម្លងតម្លៃ", toastCopied: "បានចម្លងសញ្ញាទៅ Clipboard រួចរាល់!",
        toastSaved: "បានរក្សាទុកការកំណត់រួចរាល់!",
        toastTgMissing: "សូមបំពេញ Telegram Bot Token និង Chat ID ក្នុង Settings។",
        toastTgSent: "បានផ្ញើសញ្ញាទៅកាន់ Telegram Bot ជោគជ័យ!",
        toastTgTestSuccess: "តភ្ជាប់ Telegram Bot ជោគជ័យ!", toastTgError: "បរាជ័យក្នុងការផ្ញើទៅ Telegram",
        toastJsonError: "AI បានត្រឡប់ទម្រង់មិនត្រឹមត្រូវ សូមព្យាយាមម្តងទៀត។",
        toastChatNoApiKey: "សូមបញ្ចូល Gemini API Key ដើម្បីប្រើ Chat AI ។",
        toastChatCleared: "សន្ទនាត្រូវបានលុប!",
        toastAutoOn: "✅ Auto Signal ត្រូវបានបើក! (រៀងរាល់ 5 នាទី)",
        toastAutoOff: "⏸️ Auto Signal ត្រូវបានបិទ!",
        toastAutoNeedKey: "សូមបញ្ចូល Gemini API Key & Twelve Data Key ដើម្បីប្រើ Auto Signal ។",
        toastAutoAnalysisStart: "🤖 ចាប់ផ្តើមវិភាគដោយស្វ័យប្រវត្តិ...",
        toastAutoSent: "✅ បានផ្ញើសញ្ញា {signal} ទៅ Telegram រួចរាល់!",
        toastAutoNeutral: "⚠️ AI មិនរកឃើញសញ្ញាច្បាស់លាស់ (NEUTRAL) ។",
        toastSymbolSwitched: "បានប្តូរទៅ {symbol}",
        toastAutoSelectSymbol: "⚠️ សូមជ្រើសរើសយ៉ាងហោចណាស់ 1 Symbol",
        toastAutoStarted: "✅ Auto Signal ចាប់ផ្តើមសម្រាប់: {symbols}"
      },
      en: {
        headerSubtitle: "Gemini AI XAUUSD & BTCUSD Analyzer",
        settingsBtnText: "Settings", uploadCardTitle: "Chart Image",
        uploadCardDesc: "Upload a TradingView or MT4/MT5 chart screenshot for AI analysis",
        clearImageText: "Clear Image", dropTitle: "Click to select or drag & drop your chart image here",
        dropSub: "Supports iPhone Photos, MT5/TradingView screenshots, or tap Paste below",
        browseBtnBadge: "Browse Chart Image", selectPhotoBtnText: "From Photos",
        pasteBtnText: "Paste Image", scanningTitle: "Gemini AI is analyzing chart...",
        scanningSub: "Detecting Trend, Liquidity, Entry, TP & SL", analyzeBtnText: "ANALYSIS",
        analyzingBtnText: "Analyzing...", reasoningTitle: "Gemini AI Technical Breakdown",
        reasoningPlaceholder: "Upload a chart image and click Analysis to see the technical breakdown...",
        signalCardTitle: "Trading Signal Output", signalCardSub: "Auto-dispatch to Telegram",
        directionLabel: "MARKET SIGNAL", winrateLabel: "WINRATE", sendTgBtnText: "Send to Telegram",
        copyBtnText: "Copy Signal", riskDisclaimer: "Trading involves risk. Always practice proper Risk Management.",
        modalTitle: "System Settings", modalSubtitle: "Configure Gemini API Key, Telegram Bot & Language",
        langSettingLabel: "Language", geminiKeyLabel: "Gemini API Key",
        geminiHelpText: "Get a free API key from Google AI Studio", modelSelectLabel: "Gemini AI Model",
        tgTokenLabel: "Telegram Bot Token", tgChatIdLabel: "Telegram Chat ID / Channel ID",
        testTgBtnText: "Test Telegram", saveSettingsBtnText: "Save Settings",
        toastInvalidFile: "Please select a valid image file (JPG, PNG, WEBP).",
        toastNoImage: "Please upload a chart image first.",
        toastNoApiKey: "Please enter your Gemini API Key in Settings first.",
        toastPasteSuccess: "Chart image pasted successfully!",
        toastPasteEmpty: "No image found in clipboard.",
        toastAnalysisDone: "Chart analysis completed by Gemini AI!",
        toastPriceCopied: "Copied", toastCopied: "Signal copied to clipboard!",
        toastSaved: "Settings saved successfully!", toastTgMissing: "Please enter Telegram Bot Token and Chat ID in Settings.",
        toastTgSent: "Signal sent to Telegram successfully!", toastTgTestSuccess: "Telegram Bot connection verified!",
        toastTgError: "Failed to send to Telegram",
        toastJsonError: "AI returned invalid format. Please try again.",
        toastChatNoApiKey: "Please enter your Gemini API Key to use Chat AI.",
        toastChatCleared: "Chat conversation cleared!",
        toastAutoOn: "✅ Auto Signal is ON! (Every 5 minutes)",
        toastAutoOff: "⏸️ Auto Signal is OFF!",
        toastAutoNeedKey: "Please enter Gemini API Key & Twelve Data Key to use Auto Signal.",
        toastAutoAnalysisStart: "🤖 Starting auto analysis...",
        toastAutoSent: "✅ Sent {signal} signal to Telegram!",
        toastAutoNeutral: "⚠️ AI did not find a clear signal (NEUTRAL).",
        toastSymbolSwitched: "Switched to {symbol}",
        toastAutoSelectSymbol: "⚠️ Please select at least 1 Symbol",
        toastAutoStarted: "✅ Auto Signal started for: {symbols}"
      }
    };

    // =========================================================================
    // 2. STATE & STORAGE
    // =========================================================================
    const STORAGE_KEY = "vath_auto_signal_config_v1";
    const KEY_BACKUP_NAME_PREFIX = "VATH_SIGNAL_CFG::";
    const SUPPORTED_MODELS = ["gemini-2.5-flash", "gemini-2.5-flash-lite", "gemini-2.5-pro"];
    const AUTO_SIGNAL_INTERVAL = 5 * 60;
    
    const SYMBOLS = {
      XAUUSD: {
        name: "XAUUSD", displayName: "XAUUSD", fullName: "Gold / US Dollar",
        twelveDataSymbol: "XAU/USD", tradingViewSymbol: "OANDA:XAUUSD",
        icon: "fa-coins", color: "amber",
        badgeBg: "bg-amber-500/15", badgeText: "text-amber-300", badgeBorder: "border-amber-500/30"
      },
      BTCUSD: {
        name: "BTCUSD", displayName: "BTCUSD", fullName: "Bitcoin / US Dollar",
        twelveDataSymbol: "BTC/USD", tradingViewSymbol: "BITSTAMP:BTCUSD",
        icon: "fa-bitcoin", color: "orange",
        badgeBg: "bg-orange-500/15", badgeText: "text-orange-300", badgeBorder: "border-orange-500/30"
      }
    };
    
    let discoveredVisionModels = [];
    let tvWidgetInitialized = false;
    let liveDataInterval = null;
    let autoSignalCountdownInterval = null;
    let autoSignalCountdown = 0;
    let autoSignalAnalysisInProgress = false;

    let state = {
      lang: "km", geminiKey: "", geminiModel: "gemini-2.5-flash",
      tgToken: "", tgChatId: "", imageBase64: "", imageMimeType: "image/jpeg",
      imageBlob: null, lastSignal: null,
      chatHistory: [],
      twelveDataKey: "",
      liveData: null, lastPrice: null,
      autoSignalEnabled: false, autoSignalLastRun: null,
      currentSymbol: "XAUUSD",
      autoSignalSymbols: ["XAUUSD"],
      pendingAutoSymbols: []
    };

    function readPersistedConfig() {
      let parsed = null;
      try { const rawLocal = window.localStorage.getItem(STORAGE_KEY); if (rawLocal) parsed = JSON.parse(rawLocal); } catch (e) {}
      if (!parsed || !parsed.geminiKey) {
        try { const rawSession = window.sessionStorage.getItem(STORAGE_KEY); if (rawSession) { const sessObj = JSON.parse(rawSession); parsed = { ...(parsed || {}), ...sessObj }; } } catch (e) {}
      }
      if (!parsed || !parsed.geminiKey) {
        try { if (typeof window.name === "string" && window.name.startsWith(KEY_BACKUP_NAME_PREFIX)) { const rawName = window.name.slice(KEY_BACKUP_NAME_PREFIX.length); const nameObj = JSON.parse(decodeURIComponent(rawName)); parsed = { ...(parsed || {}), ...nameObj }; } } catch (e) {}
      }
      return parsed;
    }

    function writePersistedConfig(configToSave) {
      const serialized = JSON.stringify(configToSave);
      try { window.localStorage.setItem(STORAGE_KEY, serialized); } catch (e) {}
      try { window.sessionStorage.setItem(STORAGE_KEY, serialized); } catch (e) {}
      try { window.name = KEY_BACKUP_NAME_PREFIX + encodeURIComponent(serialized); } catch (e) {}
    }

    function loadSettings() {
      try {
        const saved = readPersistedConfig();
        if (saved) {
          state.lang = saved.lang || "km";
          state.geminiKey = (saved.geminiKey || "").trim();
          const savedModel = saved.geminiModel || "gemini-2.5-flash";
          state.geminiModel = SUPPORTED_MODELS.includes(savedModel) ? savedModel : "gemini-2.5-flash";
          state.tgToken = (saved.tgToken || "").trim();
          state.tgChatId = (saved.tgChatId || "").trim();
          state.twelveDataKey = (saved.twelveDataKey || "").trim();
          state.currentSymbol = saved.currentSymbol || "XAUUSD";
          state.autoSignalSymbols = saved.autoSignalSymbols || ["XAUUSD"];
          
          if (state.geminiKey || state.tgToken || state.tgChatId || state.twelveDataKey) {
            writePersistedConfig({ 
              lang: state.lang, geminiKey: state.geminiKey, geminiModel: state.geminiModel, 
              tgToken: state.tgToken, tgChatId: state.tgChatId, twelveDataKey: state.twelveDataKey,
              currentSymbol: state.currentSymbol, autoSignalSymbols: state.autoSignalSymbols
            });
          }
        }
      } catch (e) { console.error("Failed to load settings:", e); }
      syncSettingsUI();
      applyLanguage(state.lang);
      updateConnectionBadges();
      updateSymbolUI();
    }

    function saveSettings() {
      writePersistedConfig({ 
        lang: state.lang, geminiKey: state.geminiKey.trim(), geminiModel: state.geminiModel, 
        tgToken: state.tgToken.trim(), tgChatId: state.tgChatId.trim(), twelveDataKey: state.twelveDataKey.trim(),
        currentSymbol: state.currentSymbol, autoSignalSymbols: state.autoSignalSymbols
      });
      updateConnectionBadges();
    }

    function attachAutoPersistListeners() {
      const persistFromInputs = () => {
        const currentKey = el.geminiApiKeyInput.value.trim();
        if (currentKey || state.geminiKey === "") state.geminiKey = currentKey;
        state.geminiModel = el.geminiModelSelect.value;
        state.tgToken = el.tgBotTokenInput.value.trim();
        state.tgChatId = el.tgChatIdInput.value.trim();
        state.twelveDataKey = el.twelveDataKeyInput.value.trim();
        saveSettings();
      };
      el.geminiApiKeyInput.addEventListener("change", persistFromInputs);
      el.geminiApiKeyInput.addEventListener("blur", persistFromInputs);
      el.geminiModelSelect.addEventListener("change", persistFromInputs);
      el.tgBotTokenInput.addEventListener("change", persistFromInputs);
      el.tgChatIdInput.addEventListener("change", persistFromInputs);
      el.twelveDataKeyInput.addEventListener("change", persistFromInputs);
      window.addEventListener("pagehide", persistFromInputs);
      document.addEventListener("visibilitychange", () => { if (document.visibilityState === "hidden") persistFromInputs(); });
    }

    // =========================================================================
    // 3. DOM ELEMENTS
    // =========================================================================
    const el = {
      dropZone: document.getElementById("dropZone"), chartFileInput: document.getElementById("chartFileInput"),
      uploadPlaceholder: document.getElementById("uploadPlaceholder"), chartPreviewImg: document.getElementById("chartPreviewImg"),
      clearImageBtn: document.getElementById("clearImageBtn"), selectPhotoBtn: document.getElementById("selectPhotoBtn"),
      pasteClipboardBtn: document.getElementById("pasteClipboardBtn"), scanningOverlay: document.getElementById("scanningOverlay"),
      analyzeBtn: document.getElementById("analyzeBtn"), analyzeBtnIcon: document.getElementById("analyzeBtnIcon"),
      analyzeBtnText: document.getElementById("analyzeBtnText"), reasoningBox: document.getElementById("reasoningBox"),
      timestampBadge: document.getElementById("timestampBadge"), signalResultCard: document.getElementById("signalResultCard"),
      directionBox: document.getElementById("directionBox"), signalDirectionText: document.getElementById("signalDirectionText"),
      signalLiveDot: document.getElementById("signalLiveDot"), directionIconWrap: document.getElementById("directionIconWrap"),
      directionIcon: document.getElementById("directionIcon"), 
      entryInput: document.getElementById("entryInput"),
      entry2Input: document.getElementById("entry2Input"),
      tpInput: document.getElementById("tpInput"),
      tp2Input: document.getElementById("tp2Input"),
      slInput: document.getElementById("slInput"),
      winrateInput: document.getElementById("winrateInput"), winrateBar: document.getElementById("winrateBar"),
      sendTelegramBtn: document.getElementById("sendTelegramBtn"), copySignalBtn: document.getElementById("copySignalBtn"),
      settingsModal: document.getElementById("settingsModal"), openSettingsBtn: document.getElementById("openSettingsBtn"),
      closeSettingsBtn: document.getElementById("closeSettingsBtn"), langKmBtn: document.getElementById("langKmBtn"),
      langEnBtn: document.getElementById("langEnBtn"), geminiApiKeyInput: document.getElementById("geminiApiKeyInput"),
      toggleKeyVisibility: document.getElementById("toggleKeyVisibility"), geminiModelSelect: document.getElementById("geminiModelSelect"),
      tgBotTokenInput: document.getElementById("tgBotTokenInput"), tgChatIdInput: document.getElementById("tgChatIdInput"),
      testTelegramBtn: document.getElementById("testTelegramBtn"), saveSettingsBtn: document.getElementById("saveSettingsBtn"),
      geminiDot: document.getElementById("geminiDot"), tgDot: document.getElementById("tgDot"), toastContainer: document.getElementById("toastContainer"),
      
      livePrice: document.getElementById("livePrice"),
      livePriceChange: document.getElementById("livePriceChange"),
      livePriceLabel: document.getElementById("livePriceLabel"),
      liveRSI: document.getElementById("liveRSI"),
      liveEMA20: document.getElementById("liveEMA20"),
      liveMACD: document.getElementById("liveMACD"),
      liveTrend: document.getElementById("liveTrend"),
      twelveDataKeyInput: document.getElementById("twelveDataKeyInput"),
      
      autoSignalToggle: document.getElementById("autoSignalToggle"),
      autoStatusText: document.getElementById("autoStatusText"),
      autoSignalBanner: document.getElementById("autoSignalBanner"),
      autoCountdown: document.getElementById("autoCountdown"),
      autoLastRun: document.getElementById("autoLastRun"),
      autoSymbolsActive: document.getElementById("autoSymbolsActive"),
      
      autoSignalSymbolModal: document.getElementById("autoSignalSymbolModal"),
      closeAutoSignalModalBtn: document.getElementById("closeAutoSignalModalBtn"),
      cancelAutoSignalBtn: document.getElementById("cancelAutoSignalBtn"),
      startAutoSignalBtn: document.getElementById("startAutoSignalBtn"),
      autoSelectXAUUSD: document.getElementById("autoSelectXAUUSD"),
      autoSelectBTCUSD: document.getElementById("autoSelectBTCUSD"),
      
      eaBtn: document.getElementById("eaBtn"),
      eaModal: document.getElementById("eaModal"),
      closeEaModalBtn: document.getElementById("closeEaModalBtn"),
      
      aboutBtn: document.getElementById("aboutBtn"),
      aboutModal: document.getElementById("aboutModal"),
      closeAboutModalBtn: document.getElementById("closeAboutModalBtn"),
      openAIQPBtn: document.getElementById("openAIQPBtn"), aiqpPage: document.getElementById("aiqpPage"),
      aiqpBackBtn: document.getElementById("aiqpBackBtn"), aiqpFileInput: document.getElementById("aiqpFileInput"),
      aiqpChooseBtn: document.getElementById("aiqpChooseBtn"), aiqpCanvas: document.getElementById("aiqpCanvas"),
      aiqpPreviewWrap: document.getElementById("aiqpPreviewWrap"), aiqpPlaceholder: document.getElementById("aiqpPlaceholder"),
      aiqpAnalyzeBtn: document.getElementById("aiqpAnalyzeBtn"), aiqpSendBtn: document.getElementById("aiqpSendBtn"),
      aiqpStatus: document.getElementById("aiqpStatus"), aiqpAnalysis: document.getElementById("aiqpAnalysis"),
      
      tabXAUUSD: document.getElementById("tabXAUUSD"),
      tabBTCUSD: document.getElementById("tabBTCUSD"),
      symbolBadge: document.getElementById("symbolBadge"),
      signalSymbolBadge: document.getElementById("signalSymbolBadge"),
      
      mainView: document.getElementById("mainView"),
      indicatorsView: document.getElementById("indicatorsView"),
      chatAiView: document.getElementById("chatAiView"),
      menuBtn: document.getElementById("menuBtn"),
      menuDropdown: document.getElementById("menuDropdown"),
      indicatorsBtn: document.getElementById("indicatorsBtn"),
      chatAiBtn: document.getElementById("chatAiBtn"),
      newsBtn: document.getElementById("newsBtn"),
      backFromIndicatorsBtn: document.getElementById("backFromIndicatorsBtn"),
      backFromChatBtn: document.getElementById("backFromChatBtn"),
      tradingviewWidget: document.getElementById("tradingview_widget"),
      
      chatMessages: document.getElementById("chatMessages"),
      chatForm: document.getElementById("chatForm"),
      chatInput: document.getElementById("chatInput"),
      sendChatBtn: document.getElementById("sendChatBtn"),
      clearChatBtn: document.getElementById("clearChatBtn")
    };

    // =========================================================================
    // 4. UI HELPERS
    // =========================================================================
    function applyLanguage(lang) {
      state.lang = lang;
      const dict = i18n[lang];
      const textMappings = ["headerSubtitle","settingsBtnText","uploadCardTitle","uploadCardDesc","clearImageText","dropTitle","dropSub","browseBtnBadge","selectPhotoBtnText","pasteBtnText","scanningTitle","scanningSub","analyzeBtnText","reasoningTitle","signalCardTitle","signalCardSub","directionLabel","winrateLabel","sendTgBtnText","copyBtnText","riskDisclaimer","modalTitle","modalSubtitle","langSettingLabel","geminiKeyLabel","geminiHelpText","modelSelectLabel","tgTokenLabel","tgChatIdLabel","testTgBtnText","saveSettingsBtnText"];
      textMappings.forEach((id) => {
        const node = document.getElementById(id);
        if (node && dict[id]) {
          if (id === "winrateLabel" || id === "browseBtnBadge") node.querySelector("span").textContent = dict[id];
          else node.textContent = dict[id];
        }
      });
      const placeholderNode = document.getElementById("reasoningPlaceholder");
      if (placeholderNode) placeholderNode.textContent = dict.reasoningPlaceholder;
      if (lang === "km") {
        el.langKmBtn.className = "min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all bg-amber-500 text-slate-950 shadow";
        el.langEnBtn.className = "min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all text-slate-400 hover:text-white";
      } else {
        el.langEnBtn.className = "min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all bg-amber-500 text-slate-950 shadow";
        el.langKmBtn.className = "min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all text-slate-400 hover:text-white";
      }
    }

    function syncSettingsUI() {
      el.geminiApiKeyInput.value = state.geminiKey;
      el.geminiModelSelect.value = state.geminiModel;
      el.tgBotTokenInput.value = state.tgToken;
      el.tgChatIdInput.value = state.tgChatId;
      el.twelveDataKeyInput.value = state.twelveDataKey;
    }

    function updateConnectionBadges() {
      const hasKey = state.geminiKey.trim().length > 10;
      if (hasKey) el.geminiDot.className = "w-2 h-2 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]";
      else el.geminiDot.className = "w-2 h-2 rounded-full bg-rose-500";
      if (state.tgToken.trim().length > 10 && state.tgChatId.trim().length > 2) el.tgDot.className = "w-2 h-2 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]";
      else el.tgDot.className = "w-2 h-2 rounded-full bg-rose-500";
    }

    function updateSymbolUI() {
      const sym = SYMBOLS[state.currentSymbol];
      
      if (state.currentSymbol === "XAUUSD") {
        el.tabXAUUSD.className = "symbol-tab active min-h-[42px] py-2 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2";
        el.tabBTCUSD.className = "symbol-tab btc min-h-[42px] py-2 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 text-slate-300";
      } else {
        el.tabBTCUSD.className = "symbol-tab btc active min-h-[42px] py-2 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2";
        el.tabXAUUSD.className = "symbol-tab min-h-[42px] py-2 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 text-slate-300";
      }
      
      const badgeClass = `${sym.badgeBg} ${sym.badgeText} ${sym.badgeBorder}`;
      el.symbolBadge.className = `inline-flex shrink-0 items-center gap-1 px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-semibold border ${badgeClass}`;
      el.symbolBadge.innerHTML = `<i class="fa-solid ${sym.icon} text-[9px]"></i> ${sym.displayName}`;
      
      el.signalSymbolBadge.className = `px-2.5 py-1 rounded-lg ${sym.badgeBg} border ${sym.badgeBorder} ${sym.badgeText} font-mono text-xs font-bold shrink-0`;
      el.signalSymbolBadge.textContent = sym.displayName;
      
      el.livePriceLabel.textContent = `LIVE ${sym.displayName}`;
      el.analyzeBtnText.textContent = `វិភាគ ${sym.displayName} (ANALYSIS)`;
      el.chatInput.placeholder = `សួរអំពី ${sym.displayName}...`;
    }

    function updateAutoSignalSymbolsUI() {
      if (state.autoSignalSymbols.length === 0) {
        el.autoSymbolsActive.textContent = "";
      } else if (state.autoSignalSymbols.length === 2) {
        el.autoSymbolsActive.textContent = "[XAUUSD + BTCUSD]";
      } else {
        el.autoSymbolsActive.textContent = `[${state.autoSignalSymbols[0]}]`;
      }
    }

    function updateAutoSymbolCards() {
      if (state.pendingAutoSymbols.includes("XAUUSD")) {
        el.autoSelectXAUUSD.classList.add("selected");
      } else {
        el.autoSelectXAUUSD.classList.remove("selected");
      }
      
      if (state.pendingAutoSymbols.includes("BTCUSD")) {
        el.autoSelectBTCUSD.classList.add("selected");
      } else {
        el.autoSelectBTCUSD.classList.remove("selected");
      }
    }

    function showToast(message, type = "info") {
      const colors = { success: "border-emerald-500/50 bg-[#0B1917]/95 text-emerald-200", error: "border-rose-500/50 bg-[#1C0D12]/95 text-rose-200", warning: "border-amber-500/50 bg-[#1C160B]/95 text-amber-200", info: "border-sky-500/50 bg-[#0C1726]/95 text-sky-200" };
      const icons = { success: "fa-circle-check text-emerald-400", error: "fa-circle-exclamation text-rose-400", warning: "fa-triangle-exclamation text-amber-400", info: "fa-circle-info text-sky-400" };
      const toast = document.createElement("div");
      toast.className = `pointer-events-auto flex items-start gap-3 p-3.5 rounded-2xl border backdrop-blur-xl shadow-2xl transition-all duration-300 translate-y-[-10px] opacity-0 ${colors[type] || colors.info}`;
      toast.innerHTML = `<i class="fa-solid ${icons[type] || icons.info} mt-0.5 text-base shrink-0"></i><p class="text-xs sm:text-sm font-medium leading-snug flex-1">${message}</p>`;
      el.toastContainer.appendChild(toast);
      requestAnimationFrame(() => { toast.classList.remove("translate-y-[-10px]", "opacity-0"); });
      setTimeout(() => { toast.classList.add("translate-y-[-10px]", "opacity-0"); setTimeout(() => toast.remove(), 300); }, 3800);
    }

    function copyTextToClipboard(text) {
      const tempArea = document.createElement("textarea");
      tempArea.value = text; tempArea.setAttribute("readonly", ""); tempArea.style.position = "fixed"; tempArea.style.top = "-9999px";
      document.body.appendChild(tempArea); tempArea.focus(); tempArea.select(); tempArea.setSelectionRange(0, 99999);
      document.execCommand("copy"); document.body.removeChild(tempArea);
    }

    // =========================================================================
    // 5. SYMBOL SWITCHING
    // =========================================================================
    function switchSymbol(newSymbol) {
      if (state.currentSymbol === newSymbol) return;
      
      state.currentSymbol = newSymbol;
      state.liveData = null;
      state.lastPrice = null;
      
      el.livePrice.textContent = "--.--";
      el.livePriceChange.textContent = "--";
      el.liveRSI.textContent = "--";
      el.liveEMA20.textContent = "--";
      el.liveMACD.textContent = "--";
      el.liveTrend.textContent = "--";
      
      updateSymbolUI();
      saveSettings();
      
      if (state.twelveDataKey) fetchLiveXAUUSDData();
      
      if (state.currentSymbol === "BTCUSD" && tvWidgetInitialized) {
        tvWidgetInitialized = false;
        el.tradingviewWidget.innerHTML = "";
      }
      
      showToast(i18n[state.lang].toastSymbolSwitched.replace("{symbol}", SYMBOLS[newSymbol].displayName), "success");
    }

    // =========================================================================
    // 6. LIVE DATA FETCHING
    // =========================================================================
    async function fetchLiveXAUUSDData() {
      if (!state.twelveDataKey || state.twelveDataKey.trim().length < 5) return;
      
      const sym = SYMBOLS[state.currentSymbol];
      
      try {
        const priceRes = await fetch(`https://api.twelvedata.com/price?symbol=${encodeURIComponent(sym.twelveDataSymbol)}&apikey=${state.twelveDataKey}`);
        const priceData = await priceRes.json();
        
        if (priceData.status === "error" || !priceData.price) {
          console.warn("Twelve Data API error:", priceData.message);
          return;
        }
        
        const currentPrice = parseFloat(priceData.price);
        
        const candlesRes = await fetch(`https://api.twelvedata.com/time_series?symbol=${encodeURIComponent(sym.twelveDataSymbol)}&interval=15min&outputsize=5000&timezone=UTC&apikey=${state.twelveDataKey}`);
        const candlesData = await candlesRes.json();
        
        if (candlesData.status !== "error" && candlesData.values) {
          const candles = candlesData.values.map(v => ({
            open: parseFloat(v.open), high: parseFloat(v.high), low: parseFloat(v.low), close: parseFloat(v.close), time: v.datetime || v.date || null
          })).reverse();
          
          const rsi = calculateRSI(candles, 14);
          const ema20 = calculateEMA(candles, 20);
          const ema50 = calculateEMA(candles, 50);
          const macd = calculateMACD(candles);
          const trend = currentPrice > ema20 && ema20 > ema50 ? "BULLISH" : (currentPrice < ema20 && ema20 < ema50 ? "BEARISH" : "NEUTRAL");
          
          state.liveData = { price: currentPrice, rsi, ema20, ema50, macd, trend, candles, symbol: state.currentSymbol };
          updateLiveDataUI(currentPrice, rsi, ema20, macd, trend);
        } else {
          state.liveData = { price: currentPrice, symbol: state.currentSymbol };
          updateLiveDataUI(currentPrice, null, null, null, null);
        }
      } catch (e) {
        console.error("Live data fetch failed:", e);
      }
    }

    async function fetchSymbolData(symbolName) {
      if (!state.twelveDataKey || state.twelveDataKey.trim().length < 5) return null;
      const sym = SYMBOLS[symbolName];
      
      try {
        const priceRes = await fetch(`https://api.twelvedata.com/price?symbol=${encodeURIComponent(sym.twelveDataSymbol)}&apikey=${state.twelveDataKey}`);
        const priceData = await priceRes.json();
        if (priceData.status === "error" || !priceData.price) return null;
        
        const currentPrice = parseFloat(priceData.price);
        const candlesRes = await fetch(`https://api.twelvedata.com/time_series?symbol=${encodeURIComponent(sym.twelveDataSymbol)}&interval=15min&outputsize=5000&timezone=UTC&apikey=${state.twelveDataKey}`);
        const candlesData = await candlesRes.json();
        
        if (candlesData.status !== "error" && candlesData.values) {
          const candles = candlesData.values.map(v => ({
            open: parseFloat(v.open), high: parseFloat(v.high), low: parseFloat(v.low), close: parseFloat(v.close), time: v.datetime || v.date || null
          })).reverse();
          
          const rsi = calculateRSI(candles, 14);
          const ema20 = calculateEMA(candles, 20);
          const ema50 = calculateEMA(candles, 50);
          const macd = calculateMACD(candles);
          const trend = currentPrice > ema20 && ema20 > ema50 ? "BULLISH" : (currentPrice < ema20 && ema20 < ema50 ? "BEARISH" : "NEUTRAL");
          
          return { price: currentPrice, rsi, ema20, ema50, macd, trend, candles, symbol: symbolName };
        }
        return { price: currentPrice, symbol: symbolName };
      } catch (e) {
        console.error(`Fetch data for ${symbolName} failed:`, e);
        return null;
      }
    }

    function updateLiveDataUI(price, rsi, ema20, macd, trend) {
      if (state.lastPrice !== null && state.lastPrice !== price) {
        el.livePrice.classList.add("price-flash");
        setTimeout(() => el.livePrice.classList.remove("price-flash"), 600);
      }
      state.lastPrice = price;
      
      if (state.currentSymbol === "BTCUSD") {
        el.livePrice.textContent = price.toLocaleString('en-US', { minimumFractionDigits: 0, maximumFractionDigits: 0 });
      } else {
        el.livePrice.textContent = price.toFixed(2);
      }
      
      if (state.liveData && state.liveData.prevPrice) {
        const change = price - state.liveData.prevPrice;
        el.livePriceChange.textContent = `${change >= 0 ? '+' : ''}${change.toFixed(state.currentSymbol === "BTCUSD" ? 0 : 2)}`;
        el.livePriceChange.className = `text-[10px] sm:text-xs font-mono ${change >= 0 ? 'text-emerald-400' : 'text-rose-400'}`;
      }
      if (state.liveData) state.liveData.prevPrice = price;
      
      if (rsi !== null) {
        el.liveRSI.textContent = rsi.toFixed(1);
        el.liveRSI.className = `text-xs sm:text-sm font-bold font-mono ${rsi > 70 ? 'text-rose-400' : rsi < 30 ? 'text-emerald-400' : 'text-slate-300'}`;
      }
      if (ema20 !== null) {
        el.liveEMA20.textContent = state.currentSymbol === "BTCUSD" ? ema20.toFixed(0) : ema20.toFixed(2);
        el.liveEMA20.className = `text-xs sm:text-sm font-bold font-mono ${price > ema20 ? 'text-emerald-400' : 'text-rose-400'}`;
      }
      if (macd !== null) {
        el.liveMACD.textContent = state.currentSymbol === "BTCUSD" ? macd.toFixed(0) : macd.toFixed(2);
        el.liveMACD.className = `text-xs sm:text-sm font-bold font-mono ${macd > 0 ? 'text-emerald-400' : 'text-rose-400'}`;
      }
      if (trend !== null) {
        el.liveTrend.textContent = trend;
        el.liveTrend.className = `text-xs sm:text-sm font-bold font-mono ${trend === 'BULLISH' ? 'text-emerald-400' : trend === 'BEARISH' ? 'text-rose-400' : 'text-amber-400'}`;
      }
    }

    function calculateRSI(candles, period = 14) {
      if (!candles || candles.length < period + 1) return null;
      let gains = 0, losses = 0;
      for (let i = 1; i <= period; i++) {
        const diff = candles[i].close - candles[i - 1].close;
        if (diff > 0) gains += diff;
        else losses -= diff;
      }
      const avgGain = gains / period;
      const avgLoss = losses / period;
      if (avgLoss === 0) return 100;
      const rs = avgGain / avgLoss;
      return 100 - (100 / (1 + rs));
    }

    function calculateEMA(candles, period) {
      if (!candles || candles.length < period) return null;
      const multiplier = 2 / (period + 1);
      let ema = candles[0].close;
      for (let i = 1; i < candles.length; i++) {
        ema = (candles[i].close - ema) * multiplier + ema;
      }
      return ema;
    }

    function calculateMACD(candles) {
      if (!candles || candles.length < 26) return null;
      const ema12 = calculateEMA(candles, 12);
      const ema26 = calculateEMA(candles, 26);
      if (ema12 === null || ema26 === null) return null;
      return ema12 - ema26;
    }

    function startLiveDataRefresh() {
      if (liveDataInterval) clearInterval(liveDataInterval);
      fetchLiveXAUUSDData();
      liveDataInterval = setInterval(fetchLiveXAUUSDData, 15000);
    }

    // =========================================================================
    // 7. AUTO SIGNAL LOGIC
    // =========================================================================
    function updateAutoSignalUI() {
      if (state.autoSignalEnabled) {
        el.autoSignalBanner.classList.remove("hidden");
        el.autoStatusText.textContent = "ON";
        el.autoStatusText.className = "text-[10px] text-emerald-400 font-semibold";
        updateAutoSignalSymbolsUI();
        if (state.autoSignalLastRun) {
          el.autoLastRun.textContent = new Date(state.autoSignalLastRun).toLocaleTimeString();
        }
      } else {
        el.autoSignalBanner.classList.add("hidden");
        el.autoStatusText.textContent = "OFF";
        el.autoStatusText.className = "text-[10px] text-slate-500";
      }
    }

    function openAutoSignalModal() {
      if (!state.geminiKey || state.geminiKey.trim().length < 10 || !state.twelveDataKey || state.twelveDataKey.trim().length < 5) {
        showToast(i18n[state.lang].toastAutoNeedKey, "warning");
        el.autoSignalToggle.checked = false;
        return;
      }
      
      state.pendingAutoSymbols = [...state.autoSignalSymbols];
      updateAutoSymbolCards();
      el.autoSignalSymbolModal.classList.remove("hidden");
    }

    function closeAutoSignalModal() {
      el.autoSignalSymbolModal.classList.add("hidden");
      el.autoSignalToggle.checked = false;
    }

    function startAutoSignalWithSymbols() {
      if (state.pendingAutoSymbols.length === 0) {
        showToast(i18n[state.lang].toastAutoSelectSymbol, "warning");
        return;
      }
      
      state.autoSignalSymbols = [...state.pendingAutoSymbols];
      state.autoSignalEnabled = true;
      saveSettings();
      
      closeAutoSignalModal();
      updateAutoSignalUI();
      
      const symbolList = state.autoSignalSymbols.join(" + ");
      showToast(i18n[state.lang].toastAutoStarted.replace("{symbols}", symbolList), "success");
      
      runAutoSignalAnalysis();
      startAutoCountdown();
    }

    function stopAutoSignal() {
      state.autoSignalEnabled = false;
      if (autoSignalCountdownInterval) {
        clearInterval(autoSignalCountdownInterval);
        autoSignalCountdownInterval = null;
      }
      updateAutoSignalUI();
      showToast(i18n[state.lang].toastAutoOff, "info");
    }

    function startAutoCountdown() {
      if (autoSignalCountdownInterval) clearInterval(autoSignalCountdownInterval);
      autoSignalCountdown = AUTO_SIGNAL_INTERVAL;
      
      const mins = Math.floor(autoSignalCountdown / 60);
      const secs = autoSignalCountdown % 60;
      el.autoCountdown.textContent = `${mins}:${secs.toString().padStart(2, '0')}`;
      
      autoSignalCountdownInterval = setInterval(() => {
        autoSignalCountdown--;
        const mins = Math.floor(autoSignalCountdown / 60);
        const secs = autoSignalCountdown % 60;
        el.autoCountdown.textContent = `${mins}:${secs.toString().padStart(2, '0')}`;
        
        if (autoSignalCountdown <= 0) {
          autoSignalCountdown = AUTO_SIGNAL_INTERVAL;
          if (!autoSignalAnalysisInProgress) {
            runAutoSignalAnalysis();
          }
        }
      }, 1000);
    }

    async function runAutoSignalAnalysis() {
      if (!state.autoSignalEnabled || autoSignalAnalysisInProgress) return;
      
      autoSignalAnalysisInProgress = true;
      console.log(`🤖 Auto Signal: Analyzing ${state.autoSignalSymbols.join(", ")}...`);
      showToast(i18n[state.lang].toastAutoAnalysisStart, "info");
      
      try {
        autoSignalCountdown = AUTO_SIGNAL_INTERVAL;
        
        for (const symbolName of state.autoSignalSymbols) {
          if (!state.autoSignalEnabled) break;
          
          const sym = SYMBOLS[symbolName];
          const liveData = await fetchSymbolData(symbolName);
          
          if (!liveData || !liveData.candles) {
            console.warn(`No data for ${symbolName}`);
            continue;
          }
          
          const activeFVG = detectFVG(liveData.candles, 0.0015);
          const ictEngine = calculateICTFramework(liveData.candles);
          const ictContext = formatICTContext(ictEngine);
          let fvgContext = "";
          if (activeFVG.length > 0) {
            const fvgSummary = activeFVG.slice(0, 3).map(g => `${g.type.toUpperCase()} FVG: ${g.bottom.toFixed(2)} - ${g.top.toFixed(2)}`).join("; ");
            fvgContext = `\n\n[FVG Data]: ${fvgSummary}`;
          }
          
          const liveIndicatorContext = `
[LIVE MARKET DATA - ${sym.displayName}]:
- Current Price: ${liveData.price.toFixed(2)}
- RSI(14): ${liveData.rsi ? liveData.rsi.toFixed(1) : "N/A"}
- EMA20: ${liveData.ema20 ? liveData.ema20.toFixed(2) : "N/A"}
- EMA50: ${liveData.ema50 ? liveData.ema50.toFixed(2) : "N/A"}
- MACD: ${liveData.macd ? liveData.macd.toFixed(2) : "N/A"}
- Trend: ${liveData.trend}`;

          const langInstruction = state.lang === "km"
            ? `Write 'reasoning' in concise Khmer (ភាសាខ្មែរ, 2-3 short sentences). Do NOT use Thai script.`
            : `Write 'reasoning' in concise English (2-3 short sentences).`;

          const prompt = `You are an expert ICT analyst. Analyze ${sym.displayName} (${sym.fullName}) using this data:
${liveIndicatorContext}
${fvgContext}
${ictContext}

Provide a trading signal based on the deterministic ICT engine first, then use indicators only as secondary confirmation:
1. Price vs EMA20/EMA50 (trend direction)
2. RSI (overbought >70, oversold <30)
3. MACD (bullish/bearish momentum)
4. FVG zones (entry points)
5. Market structure
6. BOS/CHoCH/MSS, Premium/Discount, displacement, liquidity sweep and POI confluence from the ICT engine
7. If engine direction is NEUTRAL or score < 65, return NEUTRAL. Never invent a confirmed structure event. If engine has valid Entry/SL/TP liquidity levels, use them as primary levels.

Entry: At FVG or current price
SL: Below swing low (BUY) / above swing high (SELL)
TP1: Nearest liquidity (1.5R-2.5R)
TP2: Next liquidity (3R-5R)

${langInstruction}
Return ONLY raw JSON:
{"signal":"BUY|SELL|NEUTRAL","entry":0,"entry2":null,"tp":0,"tp2":null,"sl":0,"winrate":0,"reasoning":"..."}

CRITICAL: Return ONLY raw JSON, no markdown, no explanations.`;

          try {
            const result = await callGeminiTextEndpoint(state.geminiModel, prompt);
            const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
            if (!rawText) continue;
            
            const parsed = JSON.parse(cleanGeminiOutput(rawText));
            parsed.symbol = symbolName;
            parsed.ictScore = ictEngine.score;
            parsed.winrate = 0; // No backtest: never present an invented win probability.
            if (ictEngine.direction === "NEUTRAL" || ictEngine.score < 65 || parsed.signal !== ictEngine.direction || ictEngine.entry == null || ictEngine.sl == null) {
              parsed.signal = "NEUTRAL";
              parsed.reasoning = (parsed.reasoning || "") + (state.lang === "km" ? ` | មិនមានសញ្ញា ICT គ្រប់លក្ខខណ្ឌទេ (ពិន្ទុ ${ictEngine.score}/100)។` : ` | ICT rules not fully aligned (score ${ictEngine.score}/100).`);
            } else {
              parsed.entry = ictEngine.entry;
              parsed.sl = ictEngine.sl;
              if (ictEngine.tp != null) parsed.tp = ictEngine.tp;
              parsed.reasoning = (parsed.reasoning || "") + ` | ICT rule score ${ictEngine.score}/100.`;
            }
            
            if (state.currentSymbol === symbolName) {
              renderSignalResult(parsed);
            }
            
            if (parsed.signal === "BUY" || parsed.signal === "SELL") {
              if (state.tgToken.trim() && state.tgChatId.trim()) {
                await sendAutoSignalToTelegram(parsed, symbolName);
                showToast(`✅ ${symbolName}: ${parsed.signal} @ ${parsed.entry} → Telegram`, "success");
              }
            }
          } catch (err) {
            console.error(`Analysis failed for ${symbolName}:`, err);
          }
        }
        
        state.autoSignalLastRun = Date.now();
        updateAutoSignalUI();
      } catch (error) {
        console.error("Auto Signal Error:", error);
        showToast(`Auto Signal Error: ${error.message}`, "error");
      } finally {
        autoSignalAnalysisInProgress = false;
      }
    }

    async function sendAutoSignalToTelegram(parsed, symbolName) {
      const sym = SYMBOLS[symbolName];
      const token = state.tgToken.trim(), chatId = state.tgChatId.trim();
      if (!token || !chatId) return;
      
      const dir = (parsed.signal || "").toUpperCase();
      const emoji = dir === "BUY" ? "🟢" : dir === "SELL" ? "🔴" : "🟡";
      const icon = sym.icon === "fa-bitcoin" ? "₿" : "🥇";
      
      let entryText = `🎯 <b>ENTRY 1:</b> <code>${parsed.entry || "N/A"}</code>`;
      if (parsed.entry2) entryText += `\n🎯 <b>ENTRY 2:</b> <code>${parsed.entry2}</code>`;
      
      let tpText = `✅ <b>TP 1:</b> <code>${parsed.tp || "N/A"}</code>`;
      if (parsed.tp2) tpText += `\n✅ <b>TP 2:</b> <code>${parsed.tp2}</code>`;
      
      const caption = [
        `🏆 <b>🤖 AUTO Signal — ${icon} ${sym.displayName}</b>`,
        `━━━━━━━━━━━━━━━━━━━━`,
        `${emoji} <b>SIGNAL:</b> <code>${dir}</code>`,
        entryText,
        tpText,
        `🛑 <b>SL:</b> <code>${parsed.sl || "N/A"}</code>`,
        `📊 <b>WINRATE:</b> <code>${parsed.winrate || 0}%</code>`,
        `━━━━━━━━━━━━━━━━━━━━`,
        `🧠 <b>AI Analysis:</b>\n${escapeHtml(parsed.reasoning || "").slice(0, 650)}`
      ].join("\n");
      
      try {
        await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ chat_id: chatId, text: caption, parse_mode: "HTML" })
        });
      } catch (err) {
        console.error(`Telegram send failed for ${symbolName}:`, err);
      }
    }

    async function callGeminiTextEndpoint(modelName, prompt) {
      const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(modelName)}:generateContent?key=${encodeURIComponent(state.geminiKey.trim())}`;
      const controller = new AbortController();
      const timeoutId = setTimeout(() => controller.abort(), 25000);
      
      try {
        const response = await fetch(endpoint, {
          method: "POST", headers: { "Content-Type": "application/json" }, signal: controller.signal,
          body: JSON.stringify({
            contents: [{ parts: [{ text: prompt }] }],
            generationConfig: { temperature: 0.1, maxOutputTokens: 1024, responseMimeType: "application/json" }
          })
        });
        const result = await response.json();
        if (!response.ok) { const err = new Error(result?.error?.message || `HTTP ${response.status}`); err.status = response.status; throw err; }
        return result;
      } catch (err) {
        if (err.name === "AbortError") { const e = new Error("Timeout"); e.status = 503; throw e; }
        throw err;
      } finally { clearTimeout(timeoutId); }
    }

    // =========================================================================
    // 8. IMAGE HANDLING
    // =========================================================================
    function compressAndLoadImage(fileOrBlob) {
      if (!fileOrBlob || !fileOrBlob.type.startsWith("image/")) { showToast(i18n[state.lang].toastInvalidFile, "error"); return; }
      const reader = new FileReader();
      reader.onload = (e) => {
        const img = new Image();
        img.onload = () => {
          const MAX_WIDTH = 1280;
          let targetW = img.width, targetH = img.height;
          if (targetW > MAX_WIDTH) { const ratio = MAX_WIDTH / targetW; targetW = MAX_WIDTH; targetH = Math.round(img.height * ratio); }
          const canvas = document.createElement("canvas"); canvas.width = targetW; canvas.height = targetH;
          const ctx = canvas.getContext("2d"); ctx.imageSmoothingEnabled = true; ctx.imageSmoothingQuality = "high"; ctx.drawImage(img, 0, 0, targetW, targetH);
          const compressedDataUrl = canvas.toDataURL("image/jpeg", 0.90);
          state.imageBase64 = compressedDataUrl.split(",")[1]; state.imageMimeType = "image/jpeg";
          canvas.toBlob((blob) => { state.imageBlob = blob; }, "image/jpeg", 0.90);
          el.chartPreviewImg.src = compressedDataUrl; el.chartPreviewImg.classList.remove("hidden");
          el.uploadPlaceholder.classList.add("hidden"); el.clearImageBtn.classList.remove("hidden"); el.clearImageBtn.classList.add("inline-flex");
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(fileOrBlob);
    }

    function clearChartImage() {
      state.imageBase64 = ""; state.imageMimeType = "image/jpeg"; state.imageBlob = null;
      el.chartFileInput.value = ""; el.chartPreviewImg.src = ""; el.chartPreviewImg.classList.add("hidden");
      el.uploadPlaceholder.classList.remove("hidden"); el.clearImageBtn.classList.add("hidden"); el.clearImageBtn.classList.remove("inline-flex");
    }

    el.dropZone.addEventListener("click", () => el.chartFileInput.click());
    el.selectPhotoBtn.addEventListener("click", () => el.chartFileInput.click());
    el.chartFileInput.addEventListener("change", (e) => { if (e.target.files && e.target.files[0]) compressAndLoadImage(e.target.files[0]); });
    el.clearImageBtn.addEventListener("click", (e) => { e.stopPropagation(); clearChartImage(); });

    el.pasteClipboardBtn.addEventListener("click", async () => {
      const dict = i18n[state.lang];
      try {
        if (navigator.clipboard && navigator.clipboard.read) {
          const clipboardItems = await navigator.clipboard.read();
          for (const item of clipboardItems) {
            const imageType = item.types.find((t) => t.startsWith("image/"));
            if (imageType) { const blob = await item.getType(imageType); compressAndLoadImage(blob); showToast(dict.toastPasteSuccess, "success"); return; }
          }
        }
        showToast(dict.toastPasteEmpty, "warning");
      } catch (err) { showToast(dict.toastPasteEmpty, "warning"); }
    });

    ["dragenter", "dragover"].forEach((evt) => { el.dropZone.addEventListener(evt, (e) => { e.preventDefault(); el.dropZone.classList.add("border-amber-400", "bg-amber-500/5"); }); });
    ["dragleave", "drop"].forEach((evt) => { el.dropZone.addEventListener(evt, (e) => { e.preventDefault(); el.dropZone.classList.remove("border-amber-400", "bg-amber-500/5"); }); });
    el.dropZone.addEventListener("drop", (e) => { const files = e.dataTransfer?.files; if (files && files[0]) compressAndLoadImage(files[0]); });
    window.addEventListener("paste", (e) => {
      const items = e.clipboardData?.items; if (!items) return;
      for (const item of items) { if (item.type.startsWith("image/")) { const file = item.getAsFile(); if (file) { compressAndLoadImage(file); showToast(i18n[state.lang].toastPasteSuccess, "success"); break; } } }
    });

    // =========================================================================
    // 9. ICT CORE: STRUCTURE, FVG, ORDER BLOCK, LIQUIDITY & SWEEP DETECTION
    // =========================================================================
    function calculateATR(candles, period = 14) {
      if (candles.length < period + 1) return 0;
      let sumTR = 0;
      for (let i = candles.length - period; i < candles.length; i++) {
        const tr = Math.max(
          candles[i].high - candles[i].low,
          Math.abs(candles[i].high - candles[i - 1].close),
          Math.abs(candles[i].low - candles[i - 1].close)
        );
        sumTR += tr;
      }
      return sumTR / period;
    }

    function detectFVG(candles, minGapPercent = 0.0015) {
      const gaps = [];
      if (!candles || candles.length < 3) return gaps;
      const atr = calculateATR(candles, 14);

      for (let i = 1; i < candles.length - 1; i++) {
        const prev = candles[i - 1], current = candles[i], next = candles[i + 1];
        if (prev.high < next.low) {
          const gapSize = next.low - prev.high;
          const gapPercent = gapSize / current.close;
          const candleBody = Math.abs(current.close - current.open);
          if (gapPercent >= minGapPercent && gapSize > atr * 0.3 && candleBody > atr * 0.5) {
            gaps.push({ type: "bullish", top: next.low, bottom: prev.high, midpoint: (next.low + prev.high) / 2, startIndex: i, mitigated: false });
          }
        }
        if (prev.low > next.high) {
          const gapSize = prev.low - next.high;
          const gapPercent = gapSize / current.close;
          const candleBody = Math.abs(current.close - current.open);
          if (gapPercent >= minGapPercent && gapSize > atr * 0.3 && candleBody > atr * 0.5) {
            gaps.push({ type: "bearish", top: prev.low, bottom: next.high, midpoint: (prev.low + next.high) / 2, startIndex: i, mitigated: false });
          }
        }
      }

      for (const gap of gaps) {
        for (let j = gap.startIndex + 2; j < candles.length; j++) {
          const candle = candles[j];
          if (gap.type === "bullish") { if (candle.low <= gap.bottom) { gap.mitigated = true; break; } }
          else { if (candle.high >= gap.top) { gap.mitigated = true; break; } }
        }
      }
      return gaps.filter(g => !g.mitigated);
    }

    function detectOrderBlocks(candles, atr) {
      const obs = [];
      if (!candles || candles.length < 5) return obs;
      
      const isBullish = (i) => {
        const candle = candles[i];
        const next1 = candles[i + 1];
        const next2 = candles[i + 2];
        if (!next1 || !next2) return false;
        const isDownCandle = candle.close < candle.open;
        const strongMove = next1.close > next1.open && next2.close > next2.open;
        const breaksHigh = next2.close > candle.high;
        return isDownCandle && strongMove && breaksHigh;
      };
      
      const isBearish = (i) => {
        const candle = candles[i];
        const next1 = candles[i + 1];
        const next2 = candles[i + 2];
        if (!next1 || !next2) return false;
        const isUpCandle = candle.close > candle.open;
        const strongMove = next1.close < next1.open && next2.close < next2.open;
        const breaksLow = next2.close < candle.low;
        return isUpCandle && strongMove && breaksLow;
      };

      for (let i = 1; i < candles.length - 2; i++) {
        const candle = candles[i];
        const bodySize = Math.abs(candle.close - candle.open);
        
        if (bodySize < atr * 0.3) continue;

        if (isBullish(i)) {
          obs.push({
            type: "bullish",
            top: candle.high,
            bottom: candle.low,
            midpoint: (candle.high + candle.low) / 2,
            startIndex: i,
            mitigated: false
          });
        }
        if (isBearish(i)) {
          obs.push({
            type: "bearish",
            top: candle.high,
            bottom: candle.low,
            midpoint: (candle.high + candle.low) / 2,
            startIndex: i,
            mitigated: false
          });
        }
      }

      for (const ob of obs) {
        for (let j = ob.startIndex + 3; j < candles.length; j++) {
          const candle = candles[j];
          if (ob.type === "bullish") {
            if (candle.low <= ob.bottom) { ob.mitigated = true; break; }
          } else {
            if (candle.high >= ob.top) { ob.mitigated = true; break; }
          }
        }
      }

      return obs.filter(ob => !ob.mitigated);
    }

    function detectLiquidity(candles, atr) {
      const liquidityLevels = { bsl: [], ssl: [] };
      if (!candles || candles.length < 10) return liquidityLevels;

      // Find swing highs and lows
      const swingHighs = [];
      const swingLows = [];

      for (let i = 2; i < candles.length - 2; i++) {
        const current = candles[i];
        const prev1 = candles[i - 1];
        const prev2 = candles[i - 2];
        const next1 = candles[i + 1];
        const next2 = candles[i + 2];

        // Swing High: Higher than 2 candles on each side
        if (current.high > prev1.high && current.high > prev2.high && current.high > next1.high && current.high > next2.high) {
          swingHighs.push({ price: current.high, index: i, type: "swingHigh" });
        }

        // Swing Low: Lower than 2 candles on each side
        if (current.low < prev1.low && current.low < prev2.low && current.low < next1.low && current.low < next2.low) {
          swingLows.push({ price: current.low, index: i, type: "swingLow" });
        }
      }

      // Find Equal Highs (BSL) and Equal Lows (SSL) with tolerance
      const tolerance = atr * 0.05; // 5% of ATR as tolerance
      
      for (let i = 0; i < swingHighs.length; i++) {
        for (let j = i + 1; j < swingHighs.length; j++) {
          if (Math.abs(swingHighs[i].price - swingHighs[j].price) <= tolerance) {
            liquidityLevels.bsl.push({
              price: Math.max(swingHighs[i].price, swingHighs[j].price),
              type: "equalHighs",
              startIndex: swingHighs[i].index,
              endIndex: swingHighs[j].index,
              swept: false
            });
          }
        }
      }

      for (let i = 0; i < swingLows.length; i++) {
        for (let j = i + 1; j < swingLows.length; j++) {
          if (Math.abs(swingLows[i].price - swingLows[j].price) <= tolerance) {
            liquidityLevels.ssl.push({
              price: Math.min(swingLows[i].price, swingLows[j].price),
              type: "equalLows",
              startIndex: swingLows[i].index,
              endIndex: swingLows[j].index,
              swept: false
            });
          }
        }
      }

      // Check if liquidity has been swept (broken by subsequent candles)
      const lastIndex = candles.length - 1;

      for (const bsl of liquidityLevels.bsl) {
        for (let k = bsl.endIndex + 1; k <= lastIndex; k++) {
          if (candles[k].high > bsl.price) { bsl.swept = true; break; }
        }
      }

      for (const ssl of liquidityLevels.ssl) {
        for (let k = ssl.endIndex + 1; k <= lastIndex; k++) {
          if (candles[k].low < ssl.price) { ssl.swept = true; break; }
        }
      }

      // Filter out swept liquidity
      liquidityLevels.bsl = liquidityLevels.bsl.filter(b => !b.swept);
      liquidityLevels.ssl = liquidityLevels.ssl.filter(s => !s.swept);

      return liquidityLevels;
    }

    // Liquidity sweep must run beyond a previously confirmed pool and close back through it.
    function detectLiquiditySweep(candles, atr, recentCandlesCount = 10) {
      const sweeps=[];
      if(!candles||candles.length<12||!atr)return sweeps;
      const start=Math.max(5,candles.length-recentCandlesCount);
      for(let i=start;i<candles.length;i++){
        const c=candles[i], prior=candles.slice(Math.max(0,i-40),i);
        const highs=[],lows=[];
        for(let j=2;j<prior.length-2;j++){
          const x=prior[j];
          if(x.high>prior[j-1].high&&x.high>prior[j-2].high&&x.high>prior[j+1].high&&x.high>prior[j+2].high)highs.push(x.high);
          if(x.low<prior[j-1].low&&x.low<prior[j-2].low&&x.low<prior[j+1].low&&x.low<prior[j+2].low)lows.push(x.low);
        }
        const targetHigh=highs.filter(v=>c.high>v&&c.close<v).sort((a,b)=>b-a)[0];
        const targetLow=lows.filter(v=>c.low<v&&c.close>v).sort((a,b)=>a-b)[0];
        const body=Math.abs(c.close-c.open);
        if(targetLow!=null&&c.low<targetLow&&c.close>targetLow&&body>=atr*.15){
          const size=targetLow-c.low;
          sweeps.push({type:'bullish',sweepPrice:c.low,sweptLevel:targetLow,candleIndex:i,strength:size>=atr*.3?'strong':'moderate',timestamp:c.time||null});
        }
        if(targetHigh!=null&&c.high>targetHigh&&c.close<targetHigh&&body>=atr*.15){
          const size=c.high-targetHigh;
          sweeps.push({type:'bearish',sweepPrice:c.high,sweptLevel:targetHigh,candleIndex:i,strength:size>=atr*.3?'strong':'moderate',timestamp:c.time||null});
        }
      }
      return sweeps;
    }

    // ICT helpers: timestamp-aware sessions, HTF aggregation, dealing ranges and PD arrays.
    function parseCandleTime(c) {
      if (!c || !c.time) return null;
      const d = new Date(c.time);
      return Number.isNaN(d.getTime()) ? null : d;
    }

    function aggregateCandles(candles, minutes) {
      const bucketMs = minutes * 60000, out = [], map = new Map();
      for (const c of candles || []) {
        const d = parseCandleTime(c);
        if (!d) continue;
        const key = Math.floor(d.getTime() / bucketMs) * bucketMs;
        let b = map.get(key);
        if (!b) { b = { open:c.open, high:c.high, low:c.low, close:c.close, time:new Date(key).toISOString(), count:0 }; map.set(key,b); }
        b.high = Math.max(b.high,c.high); b.low = Math.min(b.low,c.low); b.close = c.close; b.count++;
      }
      for (const [k,v] of [...map.entries()].sort((a,b)=>a[0]-b[0])) out.push(v);
      return out;
    }

    function structureBias(candles) {
      if (!candles || candles.length < 12) return {bias:'unavailable', lastHigh:null, lastLow:null};
      const highs=[], lows=[];
      for (let i=2;i<candles.length-2;i++) {
        const c=candles[i];
        if (c.high>candles[i-1].high && c.high>candles[i-2].high && c.high>candles[i+1].high && c.high>candles[i+2].high) highs.push({price:c.high,index:i});
        if (c.low<candles[i-1].low && c.low<candles[i-2].low && c.low<candles[i+1].low && c.low<candles[i+2].low) lows.push({price:c.low,index:i});
      }
      if (highs.length<2 || lows.length<2) return {bias:'neutral',lastHigh:highs.at(-1)||null,lastLow:lows.at(-1)||null};
      const h1=highs.at(-1), h0=highs.at(-2), l1=lows.at(-1), l0=lows.at(-2);
      const bias=h1.price>h0.price && l1.price>l0.price ? 'bullish' : h1.price<h0.price && l1.price<l0.price ? 'bearish' : 'neutral';
      return {bias,lastHigh:h1,lastLow:l1};
    }

    function getICTSessions(candle) {
      const d=parseCandleTime(candle);
      if (!d) return {available:false,session:'unavailable',killZone:false,silverBullet:false,nyTime:null};
      const parts=new Intl.DateTimeFormat('en-US',{timeZone:'America/New_York',hour:'2-digit',minute:'2-digit',hourCycle:'h23'}).formatToParts(d);
      const h=Number(parts.find(x=>x.type==='hour')?.value), m=Number(parts.find(x=>x.type==='minute')?.value), t=h*60+m;
      const inRange=(a,b)=>t>=a && t<b;
      const london=inRange(120,300), nyAm=inRange(420,600), nyPm=inRange(840,900);
      const session=london?'London Kill Zone':nyAm?'New York AM Kill Zone':nyPm?'New York PM':'Outside primary Kill Zones';
      const silverBullet=inRange(180,240)||inRange(600,660)||inRange(840,900);
      return {available:true,session,killZone:london||nyAm||nyPm,silverBullet,nyTime:`${String(h).padStart(2,'0')}:${String(m).padStart(2,'0')}`};
    }

    function getPeriodLiquidity(candles) {
      const rows=(candles||[]).map(c=>({c,d:parseCandleTime(c)})).filter(x=>x.d);
      if (!rows.length) return {pdh:null,pdl:null,pwh:null,pwl:null,asiaHigh:null,asiaLow:null};
      const keyDay=d=>new Intl.DateTimeFormat('en-CA',{timeZone:'America/New_York',year:'numeric',month:'2-digit',day:'2-digit'}).format(d);
      const days=new Map();
      for (const x of rows) { const k=keyDay(x.d); if(!days.has(k)) days.set(k,{high:-Infinity,low:Infinity}); const v=days.get(k); v.high=Math.max(v.high,x.c.high); v.low=Math.min(v.low,x.c.low); }
      const dayKeys=[...days.keys()].sort();
      const prev=dayKeys.length>1?days.get(dayKeys.at(-2)):null;
      const lastDay=dayKeys.at(-1);
      const latestDate=rows.at(-1).d;
      const latestNYHour=Number(new Intl.DateTimeFormat('en-US',{timeZone:'America/New_York',hour:'2-digit',hourCycle:'h23'}).format(latestDate));
      const asiaDate=new Date(latestDate); if(latestNYHour<5) asiaDate.setDate(asiaDate.getDate()-1);
      const asiaDay=keyDay(asiaDate);
      const weekKey=d=>{const z=new Date(d); const day=(z.getUTCDay()+6)%7; z.setUTCDate(z.getUTCDate()-day); return z.toISOString().slice(0,10);};
      const weeks=new Map();
      for(const x of rows){const k=weekKey(x.d);if(!weeks.has(k))weeks.set(k,{high:-Infinity,low:Infinity});const v=weeks.get(k);v.high=Math.max(v.high,x.c.high);v.low=Math.min(v.low,x.c.low);}
      const weekKeys=[...weeks.keys()].sort(), prevWeek=weekKeys.length>1?weeks.get(weekKeys.at(-2)):null;
      const asia=rows.filter(x=>keyDay(x.d)===asiaDay && Number(new Intl.DateTimeFormat('en-US',{timeZone:'America/New_York',hour:'2-digit',hourCycle:'h23'}).format(x.d))>=20);
      // Approximate ICT Asian range from 20:00 New York time onward; missing candles remain unavailable.
      const asiaHigh=asia.length?Math.max(...asia.map(x=>x.c.high)):null, asiaLow=asia.length?Math.min(...asia.map(x=>x.c.low)):null;
      return {pdh:prev?.high??null,pdl:prev?.low??null,pwh:prevWeek?.high??null,pwl:prevWeek?.low??null,asiaHigh,asiaLow};
    }

    function detectOTE(candles, bias, atr) {
      const swings=[];
      for(let i=2;i<candles.length-2;i++){
        const c=candles[i];
        if(c.high>candles[i-1].high&&c.high>candles[i-2].high&&c.high>candles[i+1].high&&c.high>candles[i+2].high) swings.push({type:'high',price:c.high,index:i});
        if(c.low<candles[i-1].low&&c.low<candles[i-2].low&&c.low<candles[i+1].low&&c.low<candles[i+2].low) swings.push({type:'low',price:c.low,index:i});
      }
      if(swings.length<2) return null;
      const a=swings.at(-2), b=swings.at(-1), last=candles.at(-1);
      if(bias==='bullish' && a.type==='low' && b.type==='high') {
        const range=b.price-a.price, low=b.price-range*.79, high=b.price-range*.62;
        return {direction:'bullish',low,high,mid:(low+high)/2,valid:last.close>=low-atr*.25&&last.close<=high+atr*.25,from:a.price,to:b.price};
      }
      if(bias==='bearish' && a.type==='high' && b.type==='low') {
        const range=a.price-b.price, low=b.price+range*.62, high=b.price+range*.79;
        return {direction:'bearish',low,high,mid:(low+high)/2,valid:last.close>=low-atr*.25&&last.close<=high+atr*.25,from:a.price,to:b.price};
      }
      return null;
    }

    function detectAdvancedPD(candles, fvg, orderBlocks, atr) {
      const last=candles.at(-1), ifvg=[];
      // Inverse FVG: an existing gap is invalidated by a close through its far boundary.
      for(let i=0;i<fvg.length;i++) {
        const g=fvg[i];
        const later=candles.slice(g.startIndex+2);
        const invalid=later.some(c=>g.type==='bullish'?c.close<g.bottom:c.close>g.top);
        if(invalid) ifvg.push({...g,type:g.type==='bullish'?'bearish':'bullish',kind:'IFVG'});
      }
      const bpr=[];
      const bull=fvg.filter(x=>x.type==='bullish'), bear=fvg.filter(x=>x.type==='bearish');
      for(const a of bull) for(const b of bear) { const low=Math.max(a.bottom,b.bottom), high=Math.min(a.top,b.top); if(high>low) bpr.push({low,high,mid:(low+high)/2}); }
      const activeOB=orderBlocks.filter(x=>last.close>=x.bottom-atr*.5&&last.close<=x.top+atr*.5);
      return {ifvg:ifvg.slice(-6),bpr:bpr.slice(-6),activeOB};
    }

    // ICT framework engine. Deterministic heuristics, not a claim of perfect interpretation.
    function calculateICTFramework(candles) {
      const empty={bias:'neutral',structure:'undetermined',bos:null,choch:null,mss:null,dealingRange:null,equilibrium:null,pdZone:'unknown',displacement:false,fvg:[],orderBlocks:[],bsl:[],ssl:[],sweeps:[],score:0,direction:'NEUTRAL',entry:null,sl:null,tp:null,checklist:[],mtf:{h1:'unavailable',h4:'unavailable',d1:'unavailable'},ote:null,sessions:{available:false},periodLiquidity:{},advancedPD:{ifvg:[],bpr:[],activeOB:[]},entryModel:'none'};
      if(!Array.isArray(candles)||candles.length<30) return empty;
      const atr=calculateATR(candles,14); if(!atr)return empty;
      const last=candles.at(-1), prev=candles.at(-2);
      const h1=aggregateCandles(candles,60), h4=aggregateCandles(candles,240), d1=aggregateCandles(candles,1440);
      const mtf={h1:structureBias(h1).bias,h4:structureBias(h4).bias,d1:structureBias(d1).bias};
      const swings=[];
      for(let i=2;i<candles.length-2;i++){const c=candles[i];if(c.high>candles[i-1].high&&c.high>candles[i-2].high&&c.high>candles[i+1].high&&c.high>candles[i+2].high)swings.push({type:'high',price:c.high,index:i});if(c.low<candles[i-1].low&&c.low<candles[i-2].low&&c.low<candles[i+1].low&&c.low<candles[i+2].low)swings.push({type:'low',price:c.low,index:i});}
      const highs=swings.filter(x=>x.type==='high'), lows=swings.filter(x=>x.type==='low');
      const h1s=highs.at(-1), h0=highs.at(-2), l1=lows.at(-1), l0=lows.at(-2);
      let priorBias='neutral'; if(h1s&&h0&&l1&&l0){if(h1s.price>h0.price&&l1.price>l0.price)priorBias='bullish';else if(h1s.price<h0.price&&l1.price<l0.price)priorBias='bearish';}
      // Use most recent confirmed swing points as the local dealing range.
      let rangeHigh=h1s?.price??Math.max(...candles.slice(-50).map(c=>c.high)), rangeLow=l1?.price??Math.min(...candles.slice(-50).map(c=>c.low));
      if(rangeHigh<rangeLow)[rangeHigh,rangeLow]=[rangeLow,rangeHigh];
      const eq=(rangeHigh+rangeLow)/2, pdZone=last.close>eq?'premium':last.close<eq?'discount':'equilibrium';
      const displacement=Math.abs(last.close-last.open)>=atr*1.0 && (last.high-last.low)>=atr*1.2;
      const breakHigh=!!h1s&&last.close>h1s.price, breakLow=!!l1&&last.close<l1.price;
      const bos=breakHigh?'bullish BOS':breakLow?'bearish BOS':null;
      const choch=priorBias==='bullish'&&breakLow?'bearish CHoCH':priorBias==='bearish'&&breakHigh?'bullish CHoCH':null;
      const mss=displacement&&(breakHigh||breakLow)?(breakHigh?'bullish MSS':'bearish MSS'):null;
      const fvg=detectFVG(candles,0.0005).slice(-12), orderBlocks=detectOrderBlocks(candles,atr).slice(-12), liq=detectLiquidity(candles,atr), sweeps=detectLiquiditySweep(candles,atr,20).slice(-8);
      // Add unswept confirmed swing points to liquidity pools, not only equal highs/lows.
      const lastIdx=candles.length-1;
      for(const x of highs.slice(-8)) if(x.index<lastIdx-2&&!candles.slice(x.index+1).some(c=>c.high>x.price)) liq.bsl.push({price:x.price,type:'swingHigh',startIndex:x.index,swept:false});
      for(const x of lows.slice(-8)) if(x.index<lastIdx-2&&!candles.slice(x.index+1).some(c=>c.low<x.price)) liq.ssl.push({price:x.price,type:'swingLow',startIndex:x.index,swept:false});
      const bullishSweep=sweeps.some(x=>x.type==='bullish'), bearishSweep=sweeps.some(x=>x.type==='bearish');
      const bullishPOI=[...fvg.filter(x=>x.type==='bullish'),...orderBlocks.filter(x=>x.type==='bullish')].filter(x=>last.close>=x.bottom-atr*.5&&last.close<=x.top+atr*.5);
      const bearishPOI=[...fvg.filter(x=>x.type==='bearish'),...orderBlocks.filter(x=>x.type==='bearish')].filter(x=>last.close>=x.bottom-atr*.5&&last.close<=x.top+atr*.5);
      const ote=detectOTE(candles,priorBias,atr), sessions=getICTSessions(last), periodLiquidity=getPeriodLiquidity(candles), advancedPD=detectAdvancedPD(candles,fvg,orderBlocks,atr);
      if(periodLiquidity.pdh!=null&&!liq.bsl.some(x=>Math.abs(x.price-periodLiquidity.pdh)<atr*.03))liq.bsl.push({price:periodLiquidity.pdh,type:'PDH',swept:false});
      if(periodLiquidity.pwh!=null&&!liq.bsl.some(x=>Math.abs(x.price-periodLiquidity.pwh)<atr*.03))liq.bsl.push({price:periodLiquidity.pwh,type:'PWH',swept:false});
      if(periodLiquidity.pdl!=null&&!liq.ssl.some(x=>Math.abs(x.price-periodLiquidity.pdl)<atr*.03))liq.ssl.push({price:periodLiquidity.pdl,type:'PDL',swept:false});
      if(periodLiquidity.pwl!=null&&!liq.ssl.some(x=>Math.abs(x.price-periodLiquidity.pwl)<atr*.03))liq.ssl.push({price:periodLiquidity.pwl,type:'PWL',swept:false});
      if(periodLiquidity.asiaHigh!=null&&!liq.bsl.some(x=>Math.abs(x.price-periodLiquidity.asiaHigh)<atr*.03))liq.bsl.push({price:periodLiquidity.asiaHigh,type:'Asia High',swept:false});
      if(periodLiquidity.asiaLow!=null&&!liq.ssl.some(x=>Math.abs(x.price-periodLiquidity.asiaLow)<atr*.03))liq.ssl.push({price:periodLiquidity.asiaLow,type:'Asia Low',swept:false});
      let buy=0,sell=0;
      if(priorBias==='bullish')buy+=12;if(priorBias==='bearish')sell+=12;
      if(mtf.h4==='bullish')buy+=8;if(mtf.h4==='bearish')sell+=8;
      if(mtf.h1==='bullish')buy+=6;if(mtf.h1==='bearish')sell+=6;
      if(bos==='bullish BOS')buy+=12;if(bos==='bearish BOS')sell+=12;
      if(choch==='bullish CHoCH')buy+=10;if(choch==='bearish CHoCH')sell+=10;
      if(mss==='bullish MSS')buy+=10;if(mss==='bearish MSS')sell+=10;
      if(bullishSweep)buy+=12;if(bearishSweep)sell+=12;
      if(bullishPOI.length)buy+=10;if(bearishPOI.length)sell+=10;
      if(pdZone==='discount')buy+=8;if(pdZone==='premium')sell+=8;
      if(ote?.valid&&ote.direction==='bullish')buy+=8;if(ote?.valid&&ote.direction==='bearish')sell+=8;
      if(sessions.killZone){if(last.close>last.open)buy+=3;else sell+=3;}
      if(displacement&&last.close>last.open)buy+=4;if(displacement&&last.close<last.open)sell+=4;
      const direction=buy>=65&&buy>sell?'BUY':sell>=65&&sell>buy?'SELL':'NEUTRAL', score=Math.max(buy,sell);
      let entry=null,sl=null,tp=null,entryModel='none';
      if(direction==='BUY'){
        const zone=bullishPOI.at(-1); entry=ote?.valid&&ote.direction==='bullish'?ote.mid:zone?(zone.bottom+zone.top)/2:null;
        const swing=lows.filter(x=>x.index<lastIdx).at(-1);sl=swing?swing.price-atr*.15:null;
        tp=liq.bsl.filter(x=>x.price>last.close).sort((a,b)=>a.price-b.price)[0]?.price??(periodLiquidity.pdh>last.close?periodLiquidity.pdh:null);
        if(bullishSweep&&mss==='bullish MSS'&&fvg.some(x=>x.type==='bullish'))entryModel='Sweep → MSS → Bullish FVG';
      } else if(direction==='SELL'){
        const zone=bearishPOI.at(-1);entry=ote?.valid&&ote.direction==='bearish'?ote.mid:zone?(zone.bottom+zone.top)/2:null;
        const swing=highs.filter(x=>x.index<lastIdx).at(-1);sl=swing?swing.price+atr*.15:null;
        tp=liq.ssl.filter(x=>x.price<last.close).sort((a,b)=>b.price-a.price)[0]?.price??(periodLiquidity.pdl<last.close?periodLiquidity.pdl:null);
        if(bearishSweep&&mss==='bearish MSS'&&fvg.some(x=>x.type==='bearish'))entryModel='Sweep → MSS → Bearish FVG';
      }
      const checklist=[`Structure bias: ${priorBias}`,`HTF bias H1/H4/D1: ${mtf.h1}/${mtf.h4}/${mtf.d1}`,`BOS: ${bos||'not confirmed'}`,`CHoCH: ${choch||'not confirmed'}`,`MSS: ${mss||'not confirmed'}`,`Dealing range: ${rangeLow.toFixed(2)}-${rangeHigh.toFixed(2)}`,`EQ: ${eq.toFixed(2)}; ${pdZone}`,`OTE: ${ote?`${ote.low.toFixed(2)}-${ote.high.toFixed(2)} (${ote.valid?'in zone':'not in zone'})`:'unavailable'}`,`Session: ${sessions.session}; Silver Bullet: ${sessions.silverBullet?'yes':'no'}`,`Sweeps: ${sweeps.map(x=>x.type).join(',')||'none'}`,`PD Arrays: FVG ${fvg.length}, OB ${orderBlocks.length}, IFVG ${advancedPD.ifvg.length}, BPR ${advancedPD.bpr.length}`,`Period liquidity PDH/PDL/PWH/PWL: ${periodLiquidity.pdh??'N/A'}/${periodLiquidity.pdl??'N/A'}/${periodLiquidity.pwh??'N/A'}/${periodLiquidity.pwl??'N/A'}`,`Entry model: ${entryModel}`,`Confluence score: ${score}/100 (heuristic, NOT win rate)`];
      return {bias:priorBias,structure:bos||priorBias,bos,choch,mss,dealingRange:{high:rangeHigh,low:rangeLow},equilibrium:eq,pdZone,displacement,fvg,orderBlocks,bsl:liq.bsl,ssl:liq.ssl,sweeps,score,direction,entry,sl,tp,checklist,mtf,ote,sessions,periodLiquidity,advancedPD,entryModel};
    }

    function formatICTContext(ict) {
      const p=ict.periodLiquidity||{}, m=ict.mtf||{}, o=ict.ote, ss=ict.sessions||{};
      return `\n[DETERMINISTIC ICT FRAMEWORK - rule-based candle analysis]\n- Bias: ${ict.bias}\n- MTF H1/H4/D1: ${m.h1||'N/A'} / ${m.h4||'N/A'} / ${m.d1||'N/A'}\n- Structure: ${ict.structure}\n- BOS: ${ict.bos||'none'}; CHoCH: ${ict.choch||'none'}; MSS: ${ict.mss||'none'}\n- Premium/Discount: ${ict.pdZone}; EQ: ${ict.equilibrium==null?'N/A':ict.equilibrium.toFixed(2)}\n- OTE: ${o?`${o.low.toFixed(2)}-${o.high.toFixed(2)} (${o.valid?'price in zone':'price outside zone'})`:'not available'}\n- Session: ${ss.session||'unavailable'}; Kill Zone: ${ss.killZone?'yes':'no'}; Silver Bullet: ${ss.silverBullet?'yes':'no'}\n- Displacement: ${ict.displacement?'confirmed':'not confirmed'}\n- Liquidity sweeps: ${ict.sweeps.map(x=>x.type).join(', ')||'none'}\n- PDH/PDL/PWH/PWL: ${p.pdh??'N/A'} / ${p.pdl??'N/A'} / ${p.pwh??'N/A'} / ${p.pwl??'N/A'}\n- PD Arrays: FVG ${ict.fvg.length}; OB ${ict.orderBlocks.length}; IFVG ${(ict.advancedPD?.ifvg||[]).length}; BPR ${(ict.advancedPD?.bpr||[]).length}\n- Entry model: ${ict.entryModel}\n- Rule-based setup: ${ict.direction}; confluence score ${ict.score}/100 (NOT win rate)\n- Engine levels: Entry ${ict.entry??'N/A'}, SL ${ict.sl??'N/A'}, TP liquidity ${ict.tp??'N/A'}\n- Checklist: ${ict.checklist.join(' | ')}`;
    }

    // =========================================================================
    // 10. GEMINI API INTEGRATION
    // =========================================================================
    async function fetchAvailableModels() {
      if (discoveredVisionModels.length > 0) return discoveredVisionModels;
      try {
        const listUrl = `https://generativelanguage.googleapis.com/v1beta/models?key=${encodeURIComponent(state.geminiKey.trim())}`;
        const res = await fetch(listUrl);
        if (!res.ok) return [];
        const data = await res.json();
        const models = Array.isArray(data.models) ? data.models : [];
        discoveredVisionModels = models
          .filter((m) => Array.isArray(m.supportedGenerationMethods) && m.supportedGenerationMethods.includes("generateContent"))
          .map((m) => (m.name || "").replace(/^models\//, ""))
          .filter((name) => name && !name.includes("embedding") && !name.includes("tts") && !name.includes("imagen"));
        return discoveredVisionModels;
      } catch (e) { return []; }
    }

    async function callGeminiEndpoint(modelName, prompt) {
      const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(modelName)}:generateContent?key=${encodeURIComponent(state.geminiKey.trim())}`;
      const controller = new AbortController();
      const timeoutId = setTimeout(() => controller.abort(), 25000);
      const genConfig = { temperature: 0.1, maxOutputTokens: 1024, responseMimeType: "application/json" };

      try {
        const response = await fetch(endpoint, {
          method: "POST", headers: { "Content-Type": "application/json" }, signal: controller.signal,
          body: JSON.stringify({
            contents: [{ parts: [{ text: prompt }, { inline_data: { mime_type: state.imageMimeType || "image/jpeg", data: state.imageBase64 } }] }],
            generationConfig: genConfig
          })
        });
        const result = await response.json();
        if (!response.ok) { const errMsg = result?.error?.message || `HTTP Error ${response.status}`; const err = new Error(errMsg); err.status = response.status; throw err; }
        return result;
      } catch (err) {
        if (err.name === "AbortError") { const timeoutErr = new Error("Request timed out"); timeoutErr.status = 503; throw timeoutErr; }
        throw err;
      } finally { clearTimeout(timeoutId); }
    }

    function cleanGeminiOutput(raw) {
      if (typeof raw !== 'string') return raw;
      let text = raw.trim();
      text = text.replace(/^```(?:json)?\s*/i, '').replace(/\s*```$/, '').trim();
      const firstBrace = text.indexOf('{');
      const lastBrace = text.lastIndexOf('}');
      if (firstBrace !== -1 && lastBrace !== -1 && lastBrace > firstBrace) {
        text = text.slice(firstBrace, lastBrace + 1);
      }
      return text;
    }

    function sanitizeReasoningLanguage(text, targetLang) {
      if (!text || typeof text !== 'string') return text;
      const thaiRegex = /[\u0E00-\u0E7F]/;
      const khmerRegex = /[\u1780-\u17FF]/;
      const hasThai = thaiRegex.test(text);
      const hasKhmer = khmerRegex.test(text);
      if (targetLang === "km" && hasThai && !hasKhmer) return null;
      if (hasThai && hasKhmer) return text.replace(/[\u0E00-\u0E7F]+/g, "").replace(/\s+/g, " ").trim();
      return text;
    }

    async function translateThaiToKhmer(thaiText) {
      try {
        const translatePrompt = `Translate the following Thai text to natural Khmer (ភាសាខ្មែរ). Return ONLY the translated text:\n\n${thaiText}`;
        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(state.geminiModel)}:generateContent?key=${encodeURIComponent(state.geminiKey.trim())}`;
        const response = await fetch(endpoint, {
          method: "POST", headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            contents: [{ parts: [{ text: translatePrompt }] }],
            generationConfig: { temperature: 0.2, maxOutputTokens: 512 }
          })
        });
        if (!response.ok) return null;
        const result = await response.json();
        const translated = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        return translated ? translated.trim() : null;
      } catch (e) { return null; }
    }

    async function analyzeChartWithGemini() {
      const dict = i18n[state.lang];
      const sym = SYMBOLS[state.currentSymbol];
      
      if (!state.imageBase64) { showToast(dict.toastNoImage, "warning"); return; }
      if (!state.geminiKey || state.geminiKey.trim().length < 10) { showToast(dict.toastNoApiKey, "warning"); openSettingsModal(); return; }

      el.analyzeBtn.disabled = true;
      el.analyzeBtnIcon.className = "fa-solid fa-spinner fa-spin text-lg";
      let elapsedSec = 0;
      el.analyzeBtnText.textContent = `${dict.analyzingBtnText} (0s)`;
      const timerInterval = setInterval(() => { elapsedSec += 1; el.analyzeBtnText.textContent = `${dict.analyzingBtnText} (${elapsedSec}s)`; }, 1000);
      el.scanningOverlay.classList.remove("hidden");

      let candles = [];
      if (state.liveData && state.liveData.candles && state.liveData.symbol === state.currentSymbol) {
        candles = state.liveData.candles;
      }
      // The ICT engine requires at least 30 valid candles. Missing data is not a confirmed NEUTRAL setup.
      const hasCandleData = Array.isArray(candles) && candles.length >= 30 &&
        candles.every(c => Number.isFinite(c.open) && Number.isFinite(c.high) &&
          Number.isFinite(c.low) && Number.isFinite(c.close));
      const atr = calculateATR(candles, 14);
      const activeFVG = detectFVG(candles, 0.0015);
      const activeOB = detectOrderBlocks(candles, atr);
      const liquidity = detectLiquidity(candles, atr);
      const recentSweeps = detectLiquiditySweep(candles, atr, 15);
      const ictEngine = calculateICTFramework(candles);

      let structureContext = formatICTContext(ictEngine);
      if (activeFVG.length > 0) {
        const fvgSummary = activeFVG.slice(0, 3).map(g => `${g.type.toUpperCase()} FVG: ${g.bottom.toFixed(2)} - ${g.top.toFixed(2)}`).join("; ");
        structureContext += `\n\n[FVG Data]: ${fvgSummary}`;
      }
      
      if (activeOB.length > 0) {
        const obSummary = activeOB.slice(0, 3).map(ob => `${ob.type.toUpperCase()} OB: ${ob.bottom.toFixed(2)} - ${ob.top.toFixed(2)}`).join("; ");
        structureContext += `\n\n[Order Block Data]: ${obSummary}`;
      }

      if (liquidity.bsl.length > 0) {
        const bslSummary = liquidity.bsl.slice(0, 3).map(l => `BSL @ ${l.price.toFixed(2)}`).join("; ");
        structureContext += `\n\n[Buy-Side Liquidity (BSL) - Above Price]: ${bslSummary}`;
      }
      
      if (liquidity.ssl.length > 0) {
        const sslSummary = liquidity.ssl.slice(0, 3).map(l => `SSL @ ${l.price.toFixed(2)}`).join("; ");
        structureContext += `\n\n[Sell-Side Liquidity (SSL) - Below Price]: ${sslSummary}`;
      }

      if (recentSweeps.length > 0) {
        const sweepSummary = recentSweeps.slice(0, 3).map(s => 
          `${s.type.toUpperCase()} SWEEP @ ${s.sweepPrice.toFixed(2)} (${s.strength}, swept level: ${s.sweptLevel.toFixed(2)})`
        ).join("; ");
        structureContext += `\n\n[Recent Liquidity Sweeps]: ${sweepSummary}`;
      } else {
        structureContext += `\n\n[Recent Liquidity Sweeps]: No recent sweeps detected in last 15 candles.`;
      }

      let liveIndicatorContext = "";
      if (state.liveData && state.liveData.symbol === state.currentSymbol) {
        const ld = state.liveData;
        liveIndicatorContext = `\n\n[LIVE MARKET DATA - ${sym.displayName}]:
- Current Price: ${ld.price ? ld.price.toFixed(2) : "N/A"}
- RSI(14): ${ld.rsi ? ld.rsi.toFixed(1) : "N/A"}
- EMA20: ${ld.ema20 ? ld.ema20.toFixed(2) : "N/A"}
- EMA50: ${ld.ema50 ? ld.ema50.toFixed(2) : "N/A"}
- MACD: ${ld.macd ? ld.macd.toFixed(2) : "N/A"}
- Trend: ${ld.trend || "N/A"}`;
      }

      const langInstruction = state.lang === "km"
        ? `CRITICAL LANGUAGE REQUIREMENT: Write 'reasoning' ONLY in KHMER (ភាសាខ្មែរ) using Khmer Unicode. Do NOT use Thai script.`
        : `Write 'reasoning' in concise English.`;

      const languageWarning = state.lang === "km" ? `
🚨 LANGUAGE WARNING: You MUST write 'reasoning' in KHMER ONLY. NEVER use Thai characters.` : "";

      const prompt = `You are an expert ICT (Inner Circle Trader) analyst. Analyze this ${sym.displayName} (${sym.fullName}) chart:
${liveIndicatorContext}

1. MARKET STRUCTURE: Use the deterministic candle-derived ICT engine below; do not claim BOS/CHoCH/MSS unless engine confirms it.
2. LIQUIDITY: Identify recent sweeps and next liquidity pool (BSL/SSL)
3. STRUCTURE:
${structureContext}
4. ENTRY/TP/SL RULES:
   - Entry: At valid FVG or Order Block that aligns with BOS
   - SL: Below swing low (BUY) / above swing high (SELL), NOT inside the FVG/OB
   - TP1: Nearest liquidity (BSL for BUY, SSL for SELL) - aim 1.5R-2.5R
   - TP2: Next major liquidity - aim 3R-5R
   - If recent LIQUIDITY SWEEP occurred (Bullish Sweep at SSL → look for BUY; Bearish Sweep at BSL → look for SELL), it strengthens your signal
   - For BUY: TP should be at BSL (Buy-Side Liquidity above current price)
   - For SELL: TP should be at SSL (Sell-Side Liquidity below current price)
   - If valid candle data is available, follow the deterministic ICT engine: if it confirms NEUTRAL or score < 65, output NEUTRAL. Do not invent an ICT setup. If it provides Entry/SL/TP, use those as primary levels.
   - Always complete the chart analysis when the image is readable. Give the clearest directional bias (BUY or SELL) when price structure supports one, even if the ICT engine does not confirm it; clearly label it PROVISIONAL / AI BIAS, not an ICT-confirmed entry. Use NEUTRAL only when the chart is unreadable, contradictory, or genuinely has no directional edge.
   - Never invent exact Entry/SL/TP prices. If a price cannot be read or calculated from reliable market data, leave that field null and explain why in reasoning. A directional bias can still be displayed without trade levels.
   - Winrate must be 0 unless a real historical backtest result is supplied; confluence score is not winrate.

Note: This is ${sym.displayName}. Price scale differs (Bitcoin 5-6 digits, Gold 4 digits).

${langInstruction}
${languageWarning}

Return ONLY raw JSON:
{"signal":"BUY|SELL|NEUTRAL","entry":0,"entry2":null,"tp":0,"tp2":null,"sl":0,"winrate":0,"reasoning":"..."}

CRITICAL: Return ONLY valid raw JSON. No markdown. Start with { end with }.`;

      try {
        const primaryModel = SUPPORTED_MODELS.includes(state.geminiModel) ? state.geminiModel : "gemini-2.5-flash";
        const liveModels = await fetchAvailableModels();
        const modelsToTry = Array.from(new Set([primaryModel, ...SUPPORTED_MODELS, ...liveModels]));
        let result = null, lastError = null;

        for (const modelName of modelsToTry) {
          try {
            result = await callGeminiEndpoint(modelName, prompt);
            if (result) break;
          } catch (err) {
            lastError = err;
            const msg = (err.message || "").toLowerCase();
            const canFallback = err.status === 503 || err.status === 429 || err.status === 404 || msg.includes("high demand") || msg.includes("overloaded") || msg.includes("timed out") || msg.includes("unavailable") || msg.includes("not found");
            if (canFallback) continue;
            throw err;
          }
        }

        if (!result) throw lastError || new Error("Unable to connect to Gemini AI.");
        const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!rawText) throw new Error("Empty response");
        
        let parsed;
        try {
          const cleanedJson = cleanGeminiOutput(rawText);
          parsed = JSON.parse(cleanedJson);
        } catch (parseError) {
          console.error("JSON Parse Error:", rawText);
          throw new Error(dict.toastJsonError);
        }

        parsed.winrate = 0; // No verified backtest is implemented in this client.
        let dir = String(parsed.signal || "NEUTRAL").toUpperCase().trim();
        if (!["BUY", "SELL", "NEUTRAL"].includes(dir)) dir = "NEUTRAL";

        const hasValidImageLevels = (() => {
          const e = Number(parsed.entry), s = Number(parsed.sl), t = Number(parsed.tp);
          if (![e, s, t].every(v => Number.isFinite(v) && v > 0)) return false;
          return (dir === "BUY" && s < e && e < t) || (dir === "SELL" && t < e && e < s);
        })();

        if (hasCandleData && ictEngine.direction !== "NEUTRAL" &&
            ictEngine.score >= 65 && dir === ictEngine.direction &&
            ictEngine.entry != null && ictEngine.sl != null) {
          // ICT-confirmed setup: use deterministic engine prices.
          dir = ictEngine.direction;
          parsed.entry = ictEngine.entry;
          parsed.sl = ictEngine.sl;
          if (ictEngine.tp != null) parsed.tp = ictEngine.tp;
          parsed.reasoning = (parsed.reasoning || "") + (state.lang === "km"
            ? ` | ICT បានបញ្ជាក់ setup (${ictEngine.score}/100)។`
            : ` | ICT-confirmed setup (${ictEngine.score}/100).`);
        } else if (dir === "BUY" || dir === "SELL") {
          // Keep a clear AI directional bias visible even when ICT/live candles do not confirm it.
          // Never manufacture levels: keep only levels that form a valid risk structure.
          if (!hasValidImageLevels) {
            parsed.entry = ""; parsed.entry2 = null;
            parsed.tp = ""; parsed.tp2 = null; parsed.sl = "";
          }
          parsed.reasoning = (parsed.reasoning || "") + (state.lang === "km"
            ? (hasCandleData
                ? ` | ទិសដៅនេះជាការវាយតម្លៃបឋមរបស់ AI ប៉ុណ្ណោះ; ICT មិនទាន់បញ្ជាក់ទេ (ពិន្ទុ ${ictEngine.score}/100)។`
                : " | ទិសដៅនេះជាការវាយតម្លៃបឋមពីរូបភាព; មិនទាន់ផ្ទៀងផ្ទាត់ដោយ Live Candles ទេ។")
            : (hasCandleData
                ? ` | Provisional AI bias only; ICT has not confirmed it (score ${ictEngine.score}/100).`
                : " | Provisional image-only bias; not verified by live candles."));
        } else {
          // No defensible direction: still render a complete NEUTRAL analysis, not a blank result.
          dir = "NEUTRAL";
          parsed.entry = ""; parsed.entry2 = null;
          parsed.tp = ""; parsed.tp2 = null; parsed.sl = "";
          parsed.reasoning = (parsed.reasoning || "") + (state.lang === "km"
            ? " | មិនទាន់មានទិសដៅ BUY/SELL ដែលមានភស្តុតាងគ្រប់គ្រាន់ទេ។ សូមរង់ចាំ setup ច្បាស់។"
            : " | No sufficiently supported BUY/SELL direction yet. Wait for a clearer setup.");
        }
        parsed.signal = dir;
        const numEntry = parseFloat(parsed.entry);
        const numSL = parseFloat(parsed.sl);
        let numTP = parseFloat(parsed.tp);

        if (!isNaN(numEntry) && !isNaN(numSL) && !isNaN(numTP)) {
          const slDistance = Math.abs(numEntry - numSL);
          const tpDistance = Math.abs(numTP - numEntry);
          if (tpDistance > slDistance * 3 || tpDistance < slDistance) {
            const targetRR = 2;
            if (dir === "BUY") { numTP = numEntry + (slDistance * targetRR); }
            else if (dir === "SELL") { numTP = numEntry - (slDistance * targetRR); }
            parsed.tp = parseFloat(numTP.toFixed(2));
            parsed.reasoning += " (TP adjusted for safe R:R 1:2)";
          }
        }

        let finalReasoning = parsed.reasoning || parsed.reason || "";
        if (state.lang === "km" && finalReasoning) {
          const sanitized = sanitizeReasoningLanguage(finalReasoning, "km");
          if (sanitized === null) {
            const translated = await translateThaiToKhmer(finalReasoning);
            finalReasoning = translated || "សូមទោស AI បានផ្តល់ការវិភាគជាភាសាថៃ។ សូមព្យាយាមម្តងទៀត។";
          } else {
            finalReasoning = sanitized;
          }
          parsed.reasoning = finalReasoning;
        }

        renderSignalResult(parsed);
        showToast(dict.toastAnalysisDone, "success");
        if (window.innerWidth < 768) el.signalResultCard.scrollIntoView({ behavior: "smooth", block: "nearest" });
        if (state.tgToken.trim() && state.tgChatId.trim()) await sendSignalToTelegram(true);
      } catch (error) {
        console.error("Gemini Analysis Error:", error);
        showToast(`Gemini Error: ${error.message}`, "error");
      } finally {
        clearInterval(timerInterval); el.analyzeBtn.disabled = false;
        el.analyzeBtnIcon.className = "fa-solid fa-wand-magic-sparkles text-lg";
        el.analyzeBtnText.textContent = `វិភាគ ${sym.displayName} (ANALYSIS)`;
        el.scanningOverlay.classList.add("hidden");
      }
    }

    el.analyzeBtn.addEventListener("click", analyzeChartWithGemini);

    // =========================================================================
    // 11. SIGNAL RENDERING & TELEGRAM
    // =========================================================================
    function renderSignalResult(data) {
      const dir = (data.signal || "NEUTRAL").toUpperCase().trim();
      const entry1 = data.entry ?? "", entry2 = data.entry2 ?? "", tp1 = data.tp ?? "", tp2 = data.tp2 ?? "", sl = data.sl ?? "";
      const winrate = Math.min(100, Math.max(0, Number(data.winrate) || 0));
      const reason = data.reasoning || data.reason || "";
      state.lastSignal = { signal: dir, entry1, entry2, tp1, tp2, sl, winrate, reason, symbol: data.symbol || state.currentSymbol };

      el.entryInput.value = entry1;
      el.entry2Input.value = entry2 !== null && entry2 !== undefined ? entry2 : "";
      el.tpInput.value = tp1;
      el.tp2Input.value = tp2 !== null && tp2 !== undefined ? tp2 : "";
      el.slInput.value = sl;

      el.winrateInput.value = winrate; el.winrateBar.style.width = `${winrate}%`;
      el.timestampBadge.textContent = new Date().toLocaleTimeString();
      el.reasoningBox.innerHTML = `<p class="text-slate-200 leading-relaxed">${escapeHtml(reason)}</p>`;
      el.signalDirectionText.textContent = dir;
      el.signalLiveDot.classList.remove("hidden", "bg-emerald-400", "bg-rose-500", "bg-amber-400");
      el.directionBox.classList.remove("glow-buy", "glow-sell", "border-emerald-500/60", "border-rose-500/60");
      el.signalResultCard.classList.remove("glow-buy", "glow-sell");

      if (dir === "BUY") {
        el.signalDirectionText.className = "text-3xl sm:text-4xl font-black font-mono tracking-wider text-emerald-400";
        el.signalLiveDot.classList.add("bg-emerald-400");
        el.directionBox.classList.add("glow-buy"); el.signalResultCard.classList.add("glow-buy");
        el.directionIconWrap.className = "w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-xl sm:text-2xl text-emerald-400";
        el.directionIcon.className = "fa-solid fa-arrow-trend-up";
      } else if (dir === "SELL") {
        el.signalDirectionText.className = "text-3xl sm:text-4xl font-black font-mono tracking-wider text-rose-400";
        el.signalLiveDot.classList.add("bg-rose-500");
        el.directionBox.classList.add("glow-sell"); el.signalResultCard.classList.add("glow-sell");
        el.directionIconWrap.className = "w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-rose-500/20 border border-rose-400/40 flex items-center justify-center text-xl sm:text-2xl text-rose-400";
        el.directionIcon.className = "fa-solid fa-arrow-trend-down";
      } else {
        el.signalDirectionText.className = "text-3xl sm:text-4xl font-black font-mono tracking-wider text-amber-400";
        el.signalLiveDot.classList.add("bg-amber-400");
        el.directionIconWrap.className = "w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-xl sm:text-2xl text-amber-400";
        el.directionIcon.className = "fa-solid fa-pause";
      }
    }

    document.querySelectorAll(".copy-price-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        const targetId = btn.getAttribute("data-copy-target");
        const label = btn.getAttribute("data-copy-label");
        const inputEl = document.getElementById(targetId);
        const val = inputEl ? inputEl.value.trim() : "";
        if (!val) return;
        copyTextToClipboard(val);
        showToast(`${i18n[state.lang].toastPriceCopied} ${label}: ${val}`, "success");
      });
    });

    el.winrateInput.addEventListener("input", () => {
      const val = Math.min(100, Math.max(0, Number(el.winrateInput.value) || 0));
      el.winrateBar.style.width = `${val}%`;
    });

    function escapeHtml(str) { const div = document.createElement("div"); div.textContent = str; return div.innerHTML; }

    function formatTelegramCaption() {
      const sym = SYMBOLS[state.currentSymbol];
      const dir = el.signalDirectionText.textContent.trim() || "NEUTRAL";
      const entry1 = el.entryInput.value.trim() || "N/A";
      const entry2 = el.entry2Input.value.trim();
      const tp1 = el.tpInput.value.trim() || "N/A";
      const tp2 = el.tp2Input.value.trim();
      const sl = el.slInput.value.trim() || "N/A";
      const winrate = el.winrateInput.value.trim() || "0";
      const reason = el.reasoningBox.textContent.trim();
      const emoji = dir === "BUY" ? "🟢" : dir === "SELL" ? "🔴" : "🟡";
      const icon = sym.icon === "fa-bitcoin" ? "₿" : "🥇";

      let entryText = `🎯 <b>ENTRY 1:</b> <code>${entry1}</code>`;
      if (entry2) entryText += `\n🎯 <b>ENTRY 2:</b> <code>${entry2}</code>`;

      let tpText = `✅ <b>TP 1:</b> <code>${tp1}</code>`;
      if (tp2) tpText += `\n✅ <b>TP 2:</b> <code>${tp2}</code>`;

      return [
        `🏆 <b>VATH AUTO Signal — ${icon} ${sym.displayName}</b>`, 
        `━━━━━━━━━━━━━━━━━━━━`, 
        `${emoji} <b>SIGNAL:</b> <code>${dir}</code>`, 
        entryText,
        tpText,
        `🛑 <b>SL:</b> <code>${sl}</code>`, 
        `📊 <b>WINRATE:</b> <code>${winrate}%</code>`, 
        `━━━━━━━━━━━━━━━━━━━━`, 
        `🧠 <b>AI Analysis:</b>\n${escapeHtml(reason).slice(0, 650)}`
      ].join("\n");
    }

    async function sendSignalToTelegram(isAuto = false) {
      const dict = i18n[state.lang];
      const token = state.tgToken.trim(), chatId = state.tgChatId.trim();
      if (!token || !chatId) { if (!isAuto) { showToast(dict.toastTgMissing, "warning"); openSettingsModal(); } return; }
      const caption = formatTelegramCaption();
      try {
        let sentSuccess = false;
        if (state.imageBlob && !isAuto) {
          const formData = new FormData();
          formData.append("chat_id", chatId); formData.append("photo", state.imageBlob, "chart.jpg");
          formData.append("caption", caption); formData.append("parse_mode", "HTML");
          const photoRes = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, { method: "POST", body: formData });
          const photoData = await photoRes.json();
          if (photoRes.ok && photoData.ok) sentSuccess = true;
        }
        if (!sentSuccess) {
          const msgRes = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ chat_id: chatId, text: caption, parse_mode: "HTML" }) });
          const msgData = await msgRes.json();
          if (!msgRes.ok || !msgData.ok) throw new Error(msgData.description || "Telegram API error");
        }
        showToast(dict.toastTgSent, "success");
      } catch (error) { showToast(`${dict.toastTgError} (${error.message})`, "error"); }
    }

    el.sendTelegramBtn.addEventListener("click", () => sendSignalToTelegram(false));

    el.copySignalBtn.addEventListener("click", () => {
      const sym = SYMBOLS[state.currentSymbol];
      const dir = el.signalDirectionText.textContent.trim(), entry = el.entryInput.value.trim(), tp = el.tpInput.value.trim(), sl = el.slInput.value.trim(), winrate = el.winrateInput.value.trim();
      copyTextToClipboard(`VATH AUTO Signal | ${sym.displayName}\nSignal: ${dir}\nEntry: ${entry}\nTP: ${tp}\nSL: ${sl}\nWinrate: ${winrate}%`);
      showToast(i18n[state.lang].toastCopied, "success");
    });

    // =========================================================================
    // 12. SETTINGS MODAL
    // =========================================================================
    function openSettingsModal() { syncSettingsUI(); el.settingsModal.classList.remove("hidden"); }
    function closeSettingsModal() { el.settingsModal.classList.add("hidden"); }
    el.openSettingsBtn.addEventListener("click", openSettingsModal);
    el.closeSettingsBtn.addEventListener("click", closeSettingsModal);
    el.settingsModal.addEventListener("click", (e) => { if (e.target === el.settingsModal) closeSettingsModal(); });

    el.toggleKeyVisibility.addEventListener("click", () => {
      const isPass = el.geminiApiKeyInput.type === "password";
      el.geminiApiKeyInput.type = isPass ? "text" : "password";
      el.toggleKeyVisibility.innerHTML = isPass ? '<i class="fa-regular fa-eye-slash"></i>' : '<i class="fa-regular fa-eye"></i>';
    });

    el.langKmBtn.addEventListener("click", () => applyLanguage("km"));
    el.langEnBtn.addEventListener("click", () => applyLanguage("en"));

    el.saveSettingsBtn.addEventListener("click", () => {
      state.geminiKey = el.geminiApiKeyInput.value.trim();
      state.geminiModel = el.geminiModelSelect.value;
      state.tgToken = el.tgBotTokenInput.value.trim();
      state.tgChatId = el.tgChatIdInput.value.trim();
      state.twelveDataKey = el.twelveDataKeyInput.value.trim();
      saveSettings(); showToast(i18n[state.lang].toastSaved, "success"); closeSettingsModal();
      if (state.twelveDataKey) startLiveDataRefresh();
    });

    el.testTelegramBtn.addEventListener("click", async () => {
      const dict = i18n[state.lang];
      const token = el.tgBotTokenInput.value.trim(), chatId = el.tgChatIdInput.value.trim();
      if (!token || !chatId) { showToast(dict.toastTgMissing, "warning"); return; }
      el.testTelegramBtn.disabled = true;
      try {
        const res = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, { method: "POST", headers: { "Content-Type": "application/json" }, body: JSON.stringify({ chat_id: chatId, text: "✅ <b>VATH AUTO Signal</b>: ការតភ្ជាប់ Telegram Bot ជោគជ័យ!", parse_mode: "HTML" }) });
        const data = await res.json();
        if (res.ok && data.ok) showToast(dict.toastTgTestSuccess, "success");
        else throw new Error(data.description || "Invalid Token/Chat ID");
      } catch (err) { showToast(`${dict.toastTgError} (${err.message})`, "error"); }
      finally { el.testTelegramBtn.disabled = false; }
    });

    // =========================================================================
    // 13. MENU & VIEW NAVIGATION
    // =========================================================================
    el.menuBtn.addEventListener("click", (e) => {
      e.stopPropagation();
      el.menuDropdown.classList.toggle("active");
    });

    document.addEventListener("click", (e) => {
      if (!el.menuDropdown.contains(e.target) && e.target !== el.menuBtn && !el.menuBtn.contains(e.target)) {
        el.menuDropdown.classList.remove("active");
      }
    });

    el.autoSignalToggle.addEventListener("change", (e) => {
      if (e.target.checked) {
        openAutoSignalModal();
      } else {
        stopAutoSignal();
      }
    });

    el.autoSelectXAUUSD.addEventListener("click", () => {
      const idx = state.pendingAutoSymbols.indexOf("XAUUSD");
      if (idx > -1) {
        state.pendingAutoSymbols.splice(idx, 1);
      } else {
        state.pendingAutoSymbols.push("XAUUSD");
      }
      updateAutoSymbolCards();
    });

    el.autoSelectBTCUSD.addEventListener("click", () => {
      const idx = state.pendingAutoSymbols.indexOf("BTCUSD");
      if (idx > -1) {
        state.pendingAutoSymbols.splice(idx, 1);
      } else {
        state.pendingAutoSymbols.push("BTCUSD");
      }
      updateAutoSymbolCards();
    });

    el.closeAutoSignalModalBtn.addEventListener("click", closeAutoSignalModal);
    el.cancelAutoSignalBtn.addEventListener("click", closeAutoSignalModal);
    el.autoSignalSymbolModal.addEventListener("click", (e) => { if (e.target === el.autoSignalSymbolModal) closeAutoSignalModal(); });
    el.startAutoSignalBtn.addEventListener("click", startAutoSignalWithSymbols);

    el.eaBtn.addEventListener("click", () => {
      el.menuDropdown.classList.remove("active");
      el.eaModal.classList.remove("hidden");
    });

    el.closeEaModalBtn.addEventListener("click", () => {
      el.eaModal.classList.add("hidden");
    });

    el.eaModal.addEventListener("click", (e) => {
      if (e.target === el.eaModal) el.eaModal.classList.add("hidden");
    });

    el.aboutBtn.addEventListener("click", () => {
      el.menuDropdown.classList.remove("active");
      el.aboutModal.classList.remove("hidden");
    });

    el.closeAboutModalBtn.addEventListener("click", () => {
      el.aboutModal.classList.add("hidden");
    });

    el.aboutModal.addEventListener("click", (e) => {
      if (e.target === el.aboutModal) el.aboutModal.classList.add("hidden");
    });

    // =========================================================================
    // AI QP: independent chart upload, Gemini visual analysis, canvas annotation,
    // and Telegram photo delivery. Uses existing Settings API credentials.
    // =========================================================================
    let aiqpSourceImage = null;
    let aiqpAnnotatedBlob = null;
    let aiqpReport = "";

    el.openAIQPBtn.addEventListener("click", () => {
      el.aboutModal.classList.add("hidden");
      el.aiqpPage.classList.remove("hidden");
      el.menuDropdown.classList.remove("active");
    });
    el.aiqpBackBtn.addEventListener("click", () => {
      el.aiqpPage.classList.add("hidden");
      el.aboutModal.classList.remove("hidden");
    });
    el.aiqpChooseBtn.addEventListener("click", () => el.aiqpFileInput.click());
    el.aiqpFileInput.addEventListener("change", (event) => {
      const file = event.target.files && event.target.files[0];
      if (!file) return;
      if (!/^image\/(png|jpeg|webp)$/.test(file.type)) { showToast("សូមជ្រើសរើសរូបភាព PNG, JPG ឬ WEBP។", "warning"); return; }
      const reader = new FileReader();
      reader.onload = () => {
        const img = new Image();
        img.onload = () => {
          const maxW = 1600, scale = Math.min(1, maxW / img.width);
          const w = Math.round(img.width * scale), h = Math.round(img.height * scale);
          const base = document.createElement("canvas"); base.width = w; base.height = h;
          base.getContext("2d").drawImage(img, 0, 0, w, h);
          aiqpSourceImage = base;
          aiqpAnnotatedBlob = null; aiqpReport = "";
          const ctx = el.aiqpCanvas.getContext("2d"); el.aiqpCanvas.width = w; el.aiqpCanvas.height = h;
          ctx.clearRect(0, 0, w, h); ctx.drawImage(base, 0, 0);
          el.aiqpPreviewWrap.classList.remove("hidden"); el.aiqpPlaceholder.classList.add("hidden");
          el.aiqpAnalyzeBtn.disabled = false; el.aiqpSendBtn.disabled = true;
          el.aiqpAnalysis.classList.add("hidden"); el.aiqpStatus.textContent = `រូបភាពរួចរាល់ (${w} × ${h})។ ចុច AI វិភាគ ដើម្បីបន្ត។`;
        };
        img.src = reader.result;
      };
      reader.readAsDataURL(file);
    });

    function aiqpDrawAnnotations(imageCanvas, annotations) {
      const out = document.createElement("canvas"); out.width = imageCanvas.width; out.height = imageCanvas.height;
      const ctx = out.getContext("2d"); ctx.drawImage(imageCanvas, 0, 0);
      const W = out.width, H = out.height;
      ctx.lineWidth = Math.max(2, Math.round(W / 500)); ctx.font = `bold ${Math.max(13, Math.round(W / 55))}px Arial`;
      (Array.isArray(annotations) ? annotations : []).slice(0, 35).forEach(a => {
        const x = Math.max(0, Math.min(1, Number(a.x) || 0)) * W;
        const y = Math.max(0, Math.min(1, Number(a.y) || 0)) * H;
        const x2 = Math.max(0, Math.min(1, Number(a.x2) || 0)) * W;
        const y2 = Math.max(0, Math.min(1, Number(a.y2) || 0)) * H;
        const color = a.color && /^#[0-9a-f]{6}$/i.test(a.color) ? a.color : "#22d3ee";
        ctx.strokeStyle = color; ctx.fillStyle = color;
        if (a.type === "line" || a.type === "arrow") {
          ctx.beginPath(); ctx.moveTo(x, y); ctx.lineTo(x2, y2); ctx.stroke();
          if (a.type === "arrow") { const ang = Math.atan2(y2-y, x2-x), len = Math.max(10, W/65); ctx.beginPath(); ctx.moveTo(x2,y2); ctx.lineTo(x2-len*Math.cos(ang-.45),y2-len*Math.sin(ang-.45)); ctx.lineTo(x2-len*Math.cos(ang+.45),y2-len*Math.sin(ang+.45)); ctx.closePath(); ctx.fill(); }
        } else if (a.type === "rect") {
          const rw = Math.max(1, Math.abs(x2-x)), rh = Math.max(1, Math.abs(y2-y));
          ctx.globalAlpha = .16; ctx.fillRect(Math.min(x,x2), Math.min(y,y2), rw, rh); ctx.globalAlpha = 1; ctx.strokeRect(Math.min(x,x2), Math.min(y,y2), rw, rh);
        } else if (a.type === "text" && a.label) {
          const label = String(a.label).slice(0, 48); const pad = 5, tw = ctx.measureText(label).width;
          ctx.globalAlpha = .82; ctx.fillRect(x, Math.max(0,y-22), tw+pad*2, 24); ctx.globalAlpha = 1; ctx.fillStyle = "#07111f"; ctx.fillText(label, x+pad, Math.max(17,y-5)); ctx.fillStyle = color;
        }
      });
      return out;
    }

    el.aiqpAnalyzeBtn.addEventListener("click", async () => {
      if (!aiqpSourceImage) return;
      if (!state.geminiKey || state.geminiKey.trim().length < 10) { showToast("សូមបញ្ចូល Gemini API Key ក្នុង Settings ជាមុនសិន។", "warning"); openSettingsModal(); return; }
      el.aiqpAnalyzeBtn.disabled = true; el.aiqpSendBtn.disabled = true;
      el.aiqpStatus.textContent = "Gemini AI កំពុងអានក្រាហ្វ និងកំណត់ទីតាំងសម្រាប់គូស...";
      try {
        const inputData = aiqpSourceImage.toDataURL("image/jpeg", .9).split(",")[1];
        const prompt = `You are an ICT chart analyst. Inspect the supplied trading chart image only. Do not invent unreadable prices or claim certainty. Identify visible market structure, liquidity pools/sweeps, FVG, order blocks, premium/discount if identifiable, possible entry/SL/TP zones, and explain uncertainty. Return ONLY JSON with this schema: {"symbol":"...","timeframe":"...","bias":"BULLISH|BEARISH|RANGE|UNCLEAR","analysis":"plain text concise analysis","annotations":[{"type":"rect|line|arrow|text","x":0.0,"y":0.0,"x2":0.0,"y2":0.0,"color":"#22d3ee","label":"short label"}]}. Coordinates must be normalized 0..1 relative to the full image (origin top-left). Use rectangles for zones (FVG/OB/liquidity), arrows for likely direction, lines for structure levels, and text labels such as BOS, CHoCH, FVG, OB, BSL, SSL, ENTRY, SL, TP. Maximum 18 annotations. Only annotate levels that are actually visible or reasonably identifiable. If unclear, say so. Write analysis in ${state.lang === "km" ? "Khmer" : "English"}.`;
        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(state.geminiModel)}:generateContent?key=${encodeURIComponent(state.geminiKey.trim())}`;
        const response = await fetch(endpoint, { method:"POST", headers:{"Content-Type":"application/json"}, body:JSON.stringify({contents:[{parts:[{text:prompt},{inline_data:{mime_type:"image/jpeg",data:inputData}}]}],generationConfig:{temperature:.15,maxOutputTokens:1800,responseMimeType:"application/json"}}) });
        const result = await response.json();
        if (!response.ok) throw new Error(result?.error?.message || `Gemini HTTP ${response.status}`);
        const raw = result?.candidates?.[0]?.content?.parts?.map(p=>p.text||"").join("") || "";
        const clean = cleanGeminiOutput(raw); const data = JSON.parse(clean);
        const annotated = aiqpDrawAnnotations(aiqpSourceImage, data.annotations || []);
        const ctx = el.aiqpCanvas.getContext("2d"); el.aiqpCanvas.width = annotated.width; el.aiqpCanvas.height = annotated.height; ctx.drawImage(annotated,0,0);
        aiqpReport = `🧠 AI QP — ${data.symbol || state.currentSymbol} (${data.timeframe || "TF មិនស្គាល់"})\nBias: ${data.bias || "UNCLEAR"}\n\n${data.analysis || "មិនមានការពន្យល់ពី AI"}`;
        el.aiqpAnalysis.textContent = aiqpReport; el.aiqpAnalysis.classList.remove("hidden");
        aiqpAnnotatedBlob = await new Promise(resolve => el.aiqpCanvas.toBlob(resolve, "image/jpeg", .92));
        if (!aiqpAnnotatedBlob) throw new Error("មិនអាចបង្កើតរូបភាពដែលបានគូសបានទេ");
        el.aiqpSendBtn.disabled = false; el.aiqpStatus.textContent = `វិភាគរួចរាល់ · គូសសញ្ញា ${Math.min((data.annotations||[]).length,35)} កន្លែង។ សូមពិនិត្យមុនផ្ញើ។`;
        showToast("AI QP វិភាគ និងគូសក្រាហ្វរួចរាល់!", "success");
      } catch (err) {
        console.error("AI QP error", err); el.aiqpStatus.textContent = `មានបញ្ហា៖ ${err.message}`; showToast(`AI QP Error: ${err.message}`, "error");
      } finally { el.aiqpAnalyzeBtn.disabled = false; }
    });

    el.aiqpSendBtn.addEventListener("click", async () => {
      const token = (state.tgToken || "").trim(), chatId = (state.tgChatId || "").trim();
      if (!token || !chatId) { showToast("សូមកំណត់ Telegram Bot Token និង Chat ID ក្នុង Settings ជាមុនសិន។", "warning"); openSettingsModal(); return; }
      if (!aiqpAnnotatedBlob) { showToast("សូមវិភាគរូបភាពជាមុនសិន។", "warning"); return; }
      el.aiqpSendBtn.disabled = true; el.aiqpStatus.textContent = "កំពុងផ្ញើរូបភាពដែលបានគូសទៅ Telegram...";
      try {
        const form = new FormData(); form.append("chat_id", chatId); form.append("photo", aiqpAnnotatedBlob, "AI_QP_ICT_Analysis.jpg");
        form.append("caption", aiqpReport.slice(0, 950));
        const res = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {method:"POST",body:form});
        const data = await res.json(); if (!res.ok || !data.ok) throw new Error(data.description || `Telegram HTTP ${res.status}`);
        el.aiqpStatus.textContent = "បានផ្ញើរូបភាពវិភាគទៅ Telegram ជោគជ័យ។"; showToast("បានផ្ញើ AI QP ទៅ Telegram ជោគជ័យ!", "success");
      } catch (err) { el.aiqpStatus.textContent = `Telegram Error: ${err.message}`; showToast(`Telegram Error: ${err.message}`, "error"); }
      finally { el.aiqpSendBtn.disabled = false; }
    });

    el.tabXAUUSD.addEventListener("click", () => switchSymbol("XAUUSD"));
    el.tabBTCUSD.addEventListener("click", () => switchSymbol("BTCUSD"));

    function hideAllViews() {
      el.mainView.classList.add("view-hidden"); el.mainView.classList.remove("view-active");
      el.indicatorsView.classList.add("view-hidden"); el.indicatorsView.classList.remove("view-active");
      el.chatAiView.classList.add("view-hidden"); el.chatAiView.classList.remove("view-active");
    }

    function initTradingViewWidget() {
      if (tvWidgetInitialized) return;
      const sym = SYMBOLS[state.currentSymbol];
      new TradingView.widget({
        "autosize": true, "symbol": sym.tradingViewSymbol, "interval": "15",
        "timezone": "Asia/Phnom_Penh", "theme": "dark", "style": "1", "locale": "en",
        "toolbar_bg": "#f1f3f6", "enable_publishing": false, "hide_side_toolbar": false,
        "allow_symbol_change": true, "container_id": "tradingview_widget"
      });
      tvWidgetInitialized = true;
    }

    el.indicatorsBtn.addEventListener("click", () => {
      el.menuDropdown.classList.remove("active");
      hideAllViews();
      el.indicatorsView.classList.remove("view-hidden"); el.indicatorsView.classList.add("view-active");
      setTimeout(() => { initTradingViewWidget(); }, 100);
    });
    el.backFromIndicatorsBtn.addEventListener("click", () => {
      hideAllViews();
      el.mainView.classList.remove("view-hidden"); el.mainView.classList.add("view-active");
    });

    // =========================================================================
    // 14. CHAT AI LOGIC
    // =========================================================================
    el.chatAiBtn.addEventListener("click", () => {
      el.menuDropdown.classList.remove("active");
      if (!state.geminiKey || state.geminiKey.trim().length < 10) {
        showToast(i18n[state.lang].toastChatNoApiKey, "warning");
        openSettingsModal();
        return;
      }
      hideAllViews();
      el.chatAiView.classList.remove("view-hidden"); el.chatAiView.classList.add("view-active");
      setTimeout(() => el.chatMessages.scrollTop = el.chatMessages.scrollHeight, 100);
    });

    el.backFromChatBtn.addEventListener("click", () => {
      hideAllViews();
      el.mainView.classList.remove("view-hidden"); el.mainView.classList.add("view-active");
    });

    el.chatInput.addEventListener("input", () => {
      el.chatInput.style.height = "auto";
      el.chatInput.style.height = Math.min(el.chatInput.scrollHeight, 120) + "px";
    });

    el.chatInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter" && !e.shiftKey) {
        e.preventDefault();
        el.chatForm.requestSubmit();
      }
    });

    el.clearChatBtn.addEventListener("click", () => {
      state.chatHistory = [];
      const welcomeMsg = el.chatMessages.firstElementChild;
      el.chatMessages.innerHTML = "";
      if (welcomeMsg) el.chatMessages.appendChild(welcomeMsg);
      showToast(i18n[state.lang].toastChatCleared, "success");
    });

    function appendChatMessage(role, text) {
      const isUser = role === "user";
      const wrapper = document.createElement("div");
      wrapper.className = `flex items-start gap-2.5 ${isUser ? 'flex-row-reverse' : ''}`;
      
      const avatar = document.createElement("div");
      avatar.className = isUser 
        ? "w-8 h-8 rounded-full bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-amber-400 shrink-0"
        : "w-8 h-8 rounded-full bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-emerald-400 shrink-0";
      avatar.innerHTML = isUser ? '<i class="fa-solid fa-user text-sm"></i>' : '<i class="fa-solid fa-robot text-sm"></i>';
      
      const bubble = document.createElement("div");
      bubble.className = isUser 
        ? "chat-bubble-user p-3.5 max-w-[85%] sm:max-w-[75%]"
        : "chat-bubble-ai p-3.5 max-w-[85%] sm:max-w-[75%]";
      
      const formattedText = escapeHtml(text)
        .replace(/\*\*(.+?)\*\*/g, '<b class="text-amber-400">$1</b>')
        .replace(/\n/g, '<br>');
      bubble.innerHTML = `<p class="text-sm leading-relaxed">${formattedText}</p>`;
      
      wrapper.appendChild(avatar);
      wrapper.appendChild(bubble);
      el.chatMessages.appendChild(wrapper);
      el.chatMessages.scrollTop = el.chatMessages.scrollHeight;
    }

    function showTypingIndicator() {
      const wrapper = document.createElement("div");
      wrapper.id = "typingIndicator";
      wrapper.className = "flex items-start gap-2.5";
      wrapper.innerHTML = `
        <div class="w-8 h-8 rounded-full bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-emerald-400 shrink-0">
          <i class="fa-solid fa-robot text-sm"></i>
        </div>
        <div class="chat-bubble-ai p-3.5 flex items-center gap-1.5">
          <span class="typing-dot w-2 h-2 rounded-full bg-emerald-400"></span>
          <span class="typing-dot w-2 h-2 rounded-full bg-emerald-400"></span>
          <span class="typing-dot w-2 h-2 rounded-full bg-emerald-400"></span>
        </div>
      `;
      el.chatMessages.appendChild(wrapper);
      el.chatMessages.scrollTop = el.chatMessages.scrollHeight;
    }

    function removeTypingIndicator() {
      const ind = document.getElementById("typingIndicator");
      if (ind) ind.remove();
    }

    async function sendChatMessage(userMessage) {
      if (!userMessage.trim()) return;
      if (!state.geminiKey || state.geminiKey.trim().length < 10) {
        showToast(i18n[state.lang].toastChatNoApiKey, "warning");
        return;
      }

      appendChatMessage("user", userMessage);
      state.chatHistory.push({ role: "user", parts: [{ text: userMessage }] });
      el.chatInput.value = "";
      el.chatInput.style.height = "auto";

      showTypingIndicator();
      el.sendChatBtn.disabled = true;

      try {
        let liveContext = "";
        if (state.liveData && state.liveData.symbol === state.currentSymbol) {
          const ld = state.liveData;
          const sym = SYMBOLS[state.currentSymbol];
          liveContext = `
LIVE DATA - ${sym.displayName} (${new Date().toLocaleTimeString()}):
- Current Price: ${ld.price ? ld.price.toFixed(2) : "N/A"}
- RSI(14): ${ld.rsi ? ld.rsi.toFixed(1) : "N/A"}
- EMA20: ${ld.ema20 ? ld.ema20.toFixed(2) : "N/A"}
- EMA50: ${ld.ema50 ? ld.ema50.toFixed(2) : "N/A"}
- MACD: ${ld.macd ? ld.macd.toFixed(2) : "N/A"}
- Trend: ${ld.trend || "N/A"}
`;
        }

        const systemPrompt = `You are VATH AI, an expert trading assistant specialized in XAUUSD (Gold), BTCUSD (Bitcoin) and ICT/Smart Money Concepts. 
${liveContext}
Always respond in ${state.lang === "km" ? "Khmer (ភាសាខ្មែរ)" : "English"}. 
Keep responses concise, practical, and focused on helping traders make informed decisions.
When discussing trades, ALWAYS reference the current price and indicators above.
If asked about specific price predictions, emphasize risk management and never guarantee profits.`;

        const contents = [
          { role: "user", parts: [{ text: systemPrompt }] },
          { role: "model", parts: [{ text: state.lang === "km" ? "ខ្ញុំយល់ហើយ។ ខ្ញុំជាជំនួយការ AI របស់ VATH ឯកទេសខាង XAUUSD, BTCUSD និង ICT។ តើខ្ញុំអាចជួយអ្នកយ៉ាងដូចម្តេច?" : "Understood. I am VATH AI, specialized in XAUUSD, BTCUSD and ICT. How can I help you?" }] },
          ...state.chatHistory
        ];

        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(state.geminiModel)}:generateContent?key=${encodeURIComponent(state.geminiKey.trim())}`;
        
        const response = await fetch(endpoint, {
          method: "POST", headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ contents: contents, generationConfig: { temperature: 0.7, maxOutputTokens: 1024 } })
        });

        const result = await response.json();
        removeTypingIndicator();

        if (!response.ok) throw new Error(result?.error?.message || `HTTP ${response.status}`);

        const aiText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!aiText) throw new Error("Empty response");

        appendChatMessage("model", aiText.trim());
        state.chatHistory.push({ role: "model", parts: [{ text: aiText.trim() }] });

      } catch (error) {
        removeTypingIndicator();
        appendChatMessage("model", `⚠️ សូមទោស មានបញ្ហាបច្ចេកទេស៖ ${error.message}`);
      } finally {
        el.sendChatBtn.disabled = false;
        el.chatInput.focus();
      }
    }

    el.chatForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const msg = el.chatInput.value.trim();
      if (msg) sendChatMessage(msg);
    });

    window.addEventListener("DOMContentLoaded", () => { 
      loadSettings(); 
      attachAutoPersistListeners();
      updateAutoSignalUI();
      if (state.twelveDataKey) startLiveDataRefresh();
    });
  </script>
<style id="vath-complete-pearl-violet-theme">

/* VATH AUTO Signal — complete Pearl / Violet theme refresh */
:root {
  color-scheme: light;
  --vath-bg: #f4f5fb;
  --vath-surface: #ffffff;
  --vath-surface-soft: #f7f7ff;
  --vath-ink: #17213b;
  --vath-muted: #64708a;
  --vath-primary: #6d4aff;
  --vath-primary-2: #9a55ff;
  --vath-line: #e2e5f0;
}
html, body { background-color: var(--vath-bg) !important; color: var(--vath-ink) !important; }
body {
  background-image:
    radial-gradient(ellipse at 10% 0%, rgba(109,74,255,.13), transparent 34%),
    radial-gradient(ellipse at 92% 18%, rgba(36,145,255,.10), transparent 33%),
    radial-gradient(ellipse at 50% 100%, rgba(185,117,255,.10), transparent 42%),
    linear-gradient(145deg,#f8f8ff 0%,#eef1fa 52%,#f8f7ff 100%) !important;
  background-attachment: fixed;
}
body::before { background:#8b5cf6 !important; opacity:.10 !important; }
body::after { background:#38bdf8 !important; opacity:.10 !important; }
.bg-trading-grid {
  background-image:linear-gradient(to right,rgba(83,95,130,.055) 1px,transparent 1px),linear-gradient(to bottom,rgba(83,95,130,.055) 1px,transparent 1px) !important;
}
.glass-panel {
  background:linear-gradient(145deg,rgba(255,255,255,.97),rgba(247,248,255,.96)) !important;
  border:1px solid rgba(109,74,255,.13) !important;
  box-shadow:0 14px 38px rgba(46,53,94,.09),inset 0 1px 0 rgba(255,255,255,.95) !important;
}
.glass-panel:hover { border-color:rgba(109,74,255,.28) !important; box-shadow:0 18px 44px rgba(75,62,145,.13),0 0 22px rgba(109,74,255,.06) !important; }
/* Replace the old near-black surfaces with clean white / lavender surfaces. */
[class~="bg-[#070B14]"], [class~="bg-[#070B14]/90"], [class~="bg-[#070B14]/95"],
[class~="bg-[#080D19]"], [class~="bg-[#080D19]/90"], [class~="bg-[#0E1525]/95"],
[class~="bg-slate-800"], [class~="bg-slate-800/80"], [class~="bg-slate-800/90"] {
  background-color:#f0f1fa !important;
}
[class~="bg-black/30"], [class~="bg-black/80"] { background-color:rgba(31,38,65,.42) !important; }
/* Main brand accent: amber / gold becomes violet. */
[class~="bg-amber-400"], [class~="bg-amber-500"], [class~="bg-amber-500/10"], [class~="bg-amber-500/15"] { background-color:#eee9ff !important; }
[class~="text-amber-200"], [class~="text-amber-300"], [class~="text-amber-400"], [class~="text-amber-400/80"] { color:#6845e8 !important; }
[class~="border-amber-400/40"], [class~="border-amber-400/50"], [class~="border-amber-500/20"], [class~="border-amber-500/25"], [class~="border-amber-500/30"] { border-color:rgba(109,74,255,.28) !important; }
[class~="from-amber-200"], [class~="from-amber-400"], [class~="from-amber-500"], [class~="from-amber-500/20"] { --tw-gradient-from:#8b5cf6 var(--tw-gradient-from-position) !important; --tw-gradient-to:rgb(139 92 246 / 0) var(--tw-gradient-to-position) !important; }
[class~="shadow-amber-500/10"], [class~="shadow-amber-500/20"], [class~="shadow-amber-500/25"] { --tw-shadow-color:rgba(109,74,255,.18) !important; }
/* Cool accent shades become coordinated periwinkle / blue. */
[class~="bg-cyan-500/20"], [class~="bg-cyan-500/5"], [class~="bg-indigo-500/10"], [class~="bg-indigo-500/20"], [class~="bg-purple-500/10"], [class~="bg-purple-500/15"], [class~="bg-purple-500/20"] { background-color:#eeeaff !important; }
[class~="text-cyan-200"], [class~="text-cyan-300"], [class~="text-indigo-200"], [class~="text-indigo-300"], [class~="text-indigo-400"], [class~="text-purple-200"], [class~="text-purple-400"] { color:#6044d8 !important; }
[class~="border-cyan-400/40"], [class~="border-cyan-400/50"], [class~="border-cyan-500/25"], [class~="border-indigo-400/40"], [class~="border-indigo-500/20"], [class~="border-indigo-500/30"], [class~="border-purple-400/40"], [class~="border-purple-500/20"], [class~="border-purple-500/30"] { border-color:rgba(109,74,255,.24) !important; }
/* Neutral text and borders tuned for the light theme. */
[class~="text-white"], [class~="text-slate-100"], [class~="text-slate-200"], [class~="text-slate-300"] { color:#202944 !important; }
[class~="text-slate-400"], [class~="text-slate-500"] { color:#68748e !important; }
[class~="border-slate-700"], [class~="border-slate-800"], [class~="border-white/5"], [class~="border-white/10"], [class~="border-white/15"] { border-color:#e0e4f0 !important; }
[class~="bg-white/5"], [class~="bg-white/10"] { background-color:rgba(109,74,255,.045) !important; }
/* Header, menus, modals, forms and chat surfaces. */
#mainView > header, #aiqpPage > div > div:first-child { background:rgba(255,255,255,.88) !important; border-color:#e2e5f0 !important; box-shadow:0 8px 30px rgba(45,54,92,.08) !important; }
#menuBtn { background:linear-gradient(135deg,#eeeaff,#e8edff) !important; color:#5e43d4 !important; border:1px solid #ddd6ff !important; }
#menuDropdown { background:#fff !important; border:1px solid #ddd8f5 !important; box-shadow:0 22px 55px rgba(44,42,91,.16) !important; }
#aboutModal:not(.hidden) > div, #settingsModal:not(.hidden) > div { background:#fff !important; color:#202944 !important; border-color:#ded8ff !important; box-shadow:0 28px 80px rgba(47,43,94,.22) !important; }
input, select, textarea { background:#fff !important; color:#202944 !important; border-color:#d9deeb !important; }
input::placeholder, textarea::placeholder { color:#98a1b6 !important; }
.chat-bubble-user { background:linear-gradient(135deg,#7657f5,#9a63f5) !important; color:#fff !important; }
.chat-bubble-ai { background:#f0f1fa !important; border-color:#e1e3f0 !important; color:#202944 !important; }
#aiqpChooseBtn { background:linear-gradient(135deg,#f0edff,#edf4ff) !important; border-color:#b9aaff !important; color:#6247db !important; }
#aiqpChooseBtn:hover { background:linear-gradient(135deg,#e8e1ff,#e4efff) !important; }
#aiqpPlaceholder { background:radial-gradient(circle at 50% 35%,rgba(109,74,255,.09),transparent 55%),#f5f5fc !important; color:#66708a !important; }
#aiqpPlaceholder i { color:#7757ed !important; filter:drop-shadow(0 0 12px rgba(109,74,255,.22)) !important; }
#aiqpPage .glass-panel::before { background:linear-gradient(90deg,transparent,rgba(109,74,255,.65),rgba(56,150,255,.55),transparent) !important; }
#aiqpAnalyzeBtn:not(:disabled), #aiqpSendBtn:not(:disabled) { box-shadow:0 8px 24px rgba(109,74,255,.16) !important; }
.symbol-tab.active { background:linear-gradient(135deg,#7657f5,#9a63f5) !important; color:#fff !important; box-shadow:0 7px 22px rgba(109,74,255,.22) !important; }
.symbol-tab.active.btc { background:linear-gradient(135deg,#4285f4,#6b63ef) !important; color:#fff !important; }
.symbol-select-card.selected { border-color:#7657f5 !important; background:rgba(118,87,245,.08) !important; box-shadow:0 0 18px rgba(109,74,255,.12) !important; }
button:focus-visible, input:focus-visible, select:focus-visible, textarea:focus-visible { outline-color:rgba(109,74,255,.75) !important; }
input:focus, select:focus, textarea:focus { border-color:rgba(109,74,255,.55) !important; box-shadow:0 0 0 3px rgba(109,74,255,.09) !important; }
::-webkit-scrollbar-track { background:#f0f1fa !important; }
::-webkit-scrollbar-thumb { background:#c7c3e6 !important; }
::-webkit-scrollbar-thumb:hover { background:#8067ed !important; }
@media (prefers-reduced-motion: no-preference) {
  .glass-panel { transition:background .25s ease,border-color .25s ease,box-shadow .25s ease,transform .25s ease !important; }
}


/* Animated market-chart background layer */
#animatedTradingBg{position:fixed;inset:0;z-index:-1;pointer-events:none;overflow:hidden;opacity:.72;isolation:isolate}
#animatedTradingBg svg{width:100%;height:100%;display:block}
#animatedTradingBg .chart-grid path{fill:none;stroke:rgba(109,74,255,.09);stroke-width:1;stroke-dasharray:3 10}
#animatedTradingBg .chart-area{fill:url(#chartFill);opacity:.7}
#animatedTradingBg .chart-line{fill:none;stroke:url(#chartStroke);stroke-width:3;stroke-linecap:round;stroke-linejoin:round;stroke-dasharray:1900;stroke-dashoffset:1900}
#animatedTradingBg .chart-line-main{animation:marketLineDraw 13s ease-in-out infinite alternate}
#animatedTradingBg .chart-line-glow{stroke:#8b5cf6;stroke-width:10;opacity:.12;filter:url(#chartGlow);animation:marketLineDraw 13s ease-in-out infinite alternate}
#animatedTradingBg .chart-pulse{fill:#8b5cf6;filter:url(#chartGlow);opacity:.65;transform-box:fill-box;transform-origin:center;animation:marketPulse 2.8s ease-in-out infinite}
#animatedTradingBg .chart-candles{transform-origin:center;animation:candleDrift 18s ease-in-out infinite alternate}
#animatedTradingBg .chart-scanline{position:absolute;left:0;right:0;top:-12%;height:2px;background:linear-gradient(90deg,transparent,rgba(109,74,255,.26),rgba(56,150,255,.2),transparent);box-shadow:0 0 18px rgba(109,74,255,.22);animation:marketScan 11s linear infinite}
@keyframes marketLineDraw{0%{stroke-dashoffset:1900;opacity:.25}45%{opacity:.8}100%{stroke-dashoffset:0;opacity:.65}}
@keyframes marketPulse{0%,100%{r:6;opacity:.35}50%{r:13;opacity:.8}}
@keyframes candleDrift{0%{transform:translateY(8px)}100%{transform:translateY(-9px)}}
@keyframes marketScan{0%{top:-5%}100%{top:105%}}
@media(max-width:700px){#animatedTradingBg{opacity:.38}#animatedTradingBg .chart-grid path{stroke-width:1.5}}
@media(prefers-reduced-motion:reduce){#animatedTradingBg *{animation:none!important;stroke-dashoffset:0!important}}
</style>
</body>
</html>
