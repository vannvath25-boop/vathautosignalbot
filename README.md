<!DOCTYPE html>
<html lang="km" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <meta name="apple-mobile-web-app-capable" content="yes" />
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />
  <meta name="apple-mobile-web-app-title" content="VATH Signal" />
  <meta name="theme-color" content="#070B14" />
  <title>VATH AUTO Signal | XAUUSD AI Terminal</title>

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- FontAwesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Google Fonts: Kantumruy Pro (Khmer) + Inter + JetBrains Mono -->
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
            gold: {
              400: '#FBBF24',
              500: '#F59E0B',
              600: '#D97706',
            },
            darkbg: '#070B14',
            cardbg: '#0E1525',
          },
          animation: {
            'pulse-slow': 'pulse 3s cubic-bezier(0.4, 0, 0.6, 1) infinite',
            'float': 'float 4s ease-in-out infinite',
            'shimmer': 'shimmer 2.5s linear infinite',
          },
          keyframes: {
            float: {
              '0%, 100%': { transform: 'translateY(0px)' },
              '50%': { transform: 'translateY(-6px)' },
            },
            shimmer: {
              '0%': { backgroundPosition: '-200% 0' },
              '100%': { backgroundPosition: '200% 0' },
            }
          }
        }
      }
    };
  </script>

  <style>
    * {
      -webkit-tap-highlight-color: transparent;
    }

    html {
      touch-action: manipulation;
    }

    body {
      background-color: #070B14;
      background-image: 
        radial-gradient(circle at 15% 15%, rgba(245, 158, 11, 0.08) 0%, transparent 40%),
        radial-gradient(circle at 85% 80%, rgba(16, 185, 129, 0.06) 0%, transparent 40%);
      color: #F8FAFC;
      overflow-x: hidden;
      padding-left: env(safe-area-inset-left);
      padding-right: env(safe-area-inset-right);
    }

    /* iOS Safe Area Utilities */
    .pt-safe {
      padding-top: env(safe-area-inset-top);
    }
    .pb-safe {
      padding-bottom: max(1rem, env(safe-area-inset-bottom));
    }
    .top-toast-safe {
      top: calc(env(safe-area-inset-top) + 1rem);
    }

    /* Prevent iOS Safari Auto-Zoom on Inputs (< 16px triggers zoom) */
    @media screen and (max-width: 768px) {
      input, select, textarea {
        font-size: 16px !important;
      }
    }

    /* Smooth Touch Scrolling */
    .ios-scroll {
      -webkit-overflow-scrolling: touch;
    }

    /* Subtle Trading Grid Background */
    .bg-trading-grid {
      background-size: 36px 36px;
      background-image: 
        linear-gradient(to right, rgba(255, 255, 255, 0.025) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.025) 1px, transparent 1px);
    }

    /* Glassmorphism Card */
    .glass-panel {
      background: rgba(14, 21, 37, 0.78);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border: 1px solid rgba(255, 255, 255, 0.08);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    /* Laser Scanning Effect on Chart */
    @keyframes scanLaser {
      0% { top: 0%; opacity: 0.2; }
      10% { opacity: 1; }
      90% { opacity: 1; }
      100% { top: 100%; opacity: 0.2; }
    }
    .scanner-line {
      position: absolute;
      left: 0;
      right: 0;
      height: 3px;
      background: linear-gradient(90deg, transparent, #FBBF24, #34D399, #FBBF24, transparent);
      box-shadow: 0 0 18px 4px rgba(251, 191, 36, 0.75);
      animation: scanLaser 2s ease-in-out infinite;
      z-index: 20;
    }
    .scanner-grid-overlay {
      background: linear-gradient(180deg, rgba(251, 191, 36, 0.08) 0%, rgba(16, 185, 129, 0.08) 100%);
    }

    /* Glow states for BUY / SELL */
    .glow-buy {
      box-shadow: 0 0 30px rgba(16, 185, 129, 0.28), inset 0 0 20px rgba(16, 185, 129, 0.12);
      border-color: rgba(16, 185, 129, 0.6) !important;
    }
    .glow-sell {
      box-shadow: 0 0 30px rgba(239, 68, 68, 0.28), inset 0 0 20px rgba(239, 68, 68, 0.12);
      border-color: rgba(239, 68, 68, 0.6) !important;
    }
    .glow-gold {
      box-shadow: 0 0 25px rgba(245, 158, 11, 0.25);
    }

    /* Custom Scrollbar */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #070B14;
    }
    ::-webkit-scrollbar-thumb {
      background: #1E293B;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #F59E0B;
    }
  </style>
</head>
<body class="min-h-screen bg-trading-grid flex flex-col justify-between selection:bg-amber-500/30 selection:text-amber-200">

  <!-- Toast Notification Container -->
  <div id="toastContainer" class="fixed top-toast-safe right-0 sm:right-5 z-50 flex flex-col gap-3 max-w-sm w-full pointer-events-none px-4 sm:px-0"></div>

  <!-- Top Navigation Header -->
  <header class="sticky top-0 z-40 border-b border-white/10 bg-[#070B14]/90 backdrop-blur-xl pt-safe">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex items-center justify-between gap-2">
      <!-- Brand Identity -->
      <div class="flex items-center gap-3 min-w-0">
        <div class="relative shrink-0 w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-gradient-to-br from-amber-400 via-amber-500 to-yellow-600 p-[1px] shadow-lg shadow-amber-500/20">
          <div class="w-full h-full bg-[#0B1120] rounded-[11px] flex items-center justify-center">
            <i class="fa-solid fa-chart-line text-amber-400 text-base sm:text-lg"></i>
          </div>
          <span class="absolute -bottom-1 -right-1 w-3.5 h-3.5 rounded-full bg-emerald-500 border-2 border-[#070B14] animate-pulse"></span>
        </div>
        <div class="min-w-0">
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-xl font-extrabold tracking-tight truncate bg-gradient-to-r from-amber-200 via-amber-400 to-yellow-500 bg-clip-text text-transparent">
              VATH AUTO Signal
            </h1>
            <span class="inline-flex shrink-0 items-center gap-1 px-2 py-0.5 rounded-full text-[10px] sm:text-[11px] font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/30">
              <i class="fa-solid fa-coins text-[9px]"></i> XAUUSD
            </span>
          </div>
          <p id="headerSubtitle" class="text-[11px] sm:text-xs text-slate-400 truncate flex items-center gap-1.5">
            <i class="fa-solid fa-microchip text-amber-400/80 text-[10px] shrink-0"></i>
            <span class="truncate">ប្រព័ន្ធ AI Gemini វិភាគទីផ្សារមាស & ផ្ញើទៅ Telegram</span>
          </p>
        </div>
      </div>

      <!-- Right Controls: Connection Status + Settings Button -->
      <div class="flex items-center gap-2 sm:gap-3 shrink-0">
        <!-- Mobile & Desktop Compact Status Dots -->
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

        <!-- Settings Trigger Button (Min 44px touch target) -->
        <button id="openSettingsBtn" type="button"
          class="group min-h-[44px] flex items-center gap-2 px-3.5 sm:px-4 py-2 rounded-xl bg-slate-800/90 hover:bg-amber-500/20 border border-white/10 hover:border-amber-400/50 text-slate-100 hover:text-amber-300 transition-all duration-200 shadow-md active:scale-95">
          <i class="fa-solid fa-gear text-amber-400 group-hover:rotate-90 transition-transform duration-300"></i>
          <span id="settingsBtnText" class="text-xs sm:text-sm font-semibold">ការកំណត់</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace (Single column on iPhone/Mobile < md, 2 columns on Desktop >= md) -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-5 sm:py-8">
    <div class="grid grid-cols-1 md:grid-cols-12 gap-5 sm:gap-6 lg:gap-8 items-start">

      <!-- LEFT COLUMN (7 Cols on Desktop): Chart Upload & Analysis Trigger -->
      <section class="md:col-span-7 flex flex-col gap-5">
        <div class="glass-panel rounded-2xl p-4 sm:p-6 transition-all duration-300">
          <!-- Section Title -->
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <div class="flex items-center gap-2.5">
              <div class="w-8 h-8 rounded-lg bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 shrink-0">
                <i class="fa-solid fa-chart-candlestick"></i>
              </div>
              <div>
                <h2 id="uploadCardTitle" class="text-base sm:text-lg font-bold text-white">រូបភាពក្រាហ្វទីផ្សារ (XAUUSD Chart)</h2>
                <p id="uploadCardDesc" class="text-xs text-slate-400">បញ្ចូលរូបភាពក្រាហ្វ TradingView ឬ MT4/MT5 ដើម្បីឱ្យ AI វិភាគ</p>
              </div>
            </div>

            <button id="clearImageBtn" type="button" class="hidden min-h-[38px] items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-semibold bg-rose-500/15 hover:bg-rose-500/25 text-rose-300 border border-rose-500/30 transition-all active:scale-95">
              <i class="fa-solid fa-trash-can"></i>
              <span id="clearImageText">លុបរូបភាព</span>
            </button>
          </div>

          <!-- Image Upload / Dropzone / Preview Box (No 'capture' attribute so iPhone opens Photos Library + Camera choice) -->
          <div id="dropZone"
            class="relative group rounded-2xl border-2 border-dashed border-slate-700 hover:border-amber-400/70 bg-[#080D19]/90 transition-all duration-300 min-h-[240px] sm:min-h-[340px] flex flex-col items-center justify-center overflow-hidden cursor-pointer">
            
            <input type="file" id="chartFileInput" accept="image/*" class="hidden" />

            <!-- Empty Placeholder State -->
            <div id="uploadPlaceholder" class="p-5 sm:p-6 text-center flex flex-col items-center max-w-md mx-auto">
              <div class="w-14 h-14 sm:w-16 sm:h-16 rounded-2xl bg-gradient-to-br from-amber-500/20 to-amber-600/5 border border-amber-500/30 flex items-center justify-center mb-3.5 animate-float shadow-lg shadow-amber-500/10">
                <i class="fa-solid fa-cloud-arrow-up text-2xl text-amber-400"></i>
              </div>
              <h3 id="dropTitle" class="text-sm sm:text-lg font-bold text-slate-100 mb-1.5">
                ចុចជ្រើសរើស ឬ អូសរូបភាពក្រាហ្វដាក់ទីនេះ
              </h3>
              <p id="dropSub" class="text-xs sm:text-sm text-slate-400 mb-4 leading-relaxed">
                គាំទ្ររូបភាពពី iPhone Photos, Screenshot MT5/TradingView ឬចុចប៊ូតុង Paste ខាងក្រោម
              </p>
              <span id="browseBtnBadge" class="min-h-[44px] inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-amber-500/15 text-amber-300 border border-amber-500/30 text-xs sm:text-sm font-semibold group-hover:bg-amber-500 group-hover:text-slate-950 transition-all">
                <i class="fa-regular fa-image"></i>
                <span>ជ្រើសរើសរូបភាពផ្សារ</span>
              </span>
            </div>

            <!-- Uploaded Chart Preview -->
            <img id="chartPreviewImg" src="" alt="XAUUSD Chart Preview" class="hidden w-full h-full max-h-[420px] object-contain z-10 select-none" />

            <!-- AI Scanning Overlay Animation -->
            <div id="scanningOverlay" class="hidden absolute inset-0 z-20 scanner-grid-overlay backdrop-blur-[1px] flex flex-col items-center justify-center p-4">
              <div class="scanner-line"></div>
              <div class="px-4 py-3 rounded-2xl bg-[#070B14]/95 border border-amber-400/50 shadow-2xl flex items-center gap-3">
                <i class="fa-solid fa-atom fa-spin text-amber-400 text-xl shrink-0"></i>
                <div>
                  <p id="scanningTitle" class="text-xs sm:text-sm font-bold text-amber-300">Gemini AI កំពុងវិភាគក្រាហ្វ...</p>
                  <p id="scanningSub" class="text-[11px] text-slate-400">កំពុងស្វែងរក Trend, Liquidity, Entry, TP & SL</p>
                </div>
              </div>
            </div>
          </div>

          <!-- iPhone One-Tap Clipboard Paste & Photo Upload Bar -->
          <div class="grid grid-cols-2 gap-3 mt-3.5">
            <button id="selectPhotoBtn" type="button"
              class="min-h-[46px] py-2.5 px-3 rounded-xl bg-slate-800/90 hover:bg-slate-700/90 border border-white/10 text-slate-200 font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
              <i class="fa-solid fa-images text-amber-400"></i>
              <span id="selectPhotoBtnText">រើសពី Photos</span>
            </button>

            <button id="pasteClipboardBtn" type="button"
              class="min-h-[46px] py-2.5 px-3 rounded-xl bg-amber-500/15 hover:bg-amber-500/25 border border-amber-400/40 text-amber-300 font-semibold text-xs sm:text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
              <i class="fa-solid fa-paste text-amber-400"></i>
              <span id="pasteBtnText">Paste រូបភាព</span>
            </button>
          </div>

          <!-- Primary Action Button: ANALYSIS -->
          <div class="mt-4">
            <button id="analyzeBtn" type="button"
              class="relative w-full min-h-[54px] py-3.5 px-6 rounded-2xl font-extrabold text-sm sm:text-lg tracking-wide text-slate-950 bg-gradient-to-r from-amber-400 via-yellow-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 shadow-lg shadow-amber-500/25 hover:shadow-amber-500/40 transition-all duration-200 flex items-center justify-center gap-3 active:scale-[0.98] disabled:opacity-60 disabled:cursor-not-allowed overflow-hidden">
              <i id="analyzeBtnIcon" class="fa-solid fa-wand-magic-sparkles text-lg"></i>
              <span id="analyzeBtnText">វិភាគទីផ្សារ (ANALYSIS XAUUSD)</span>
            </button>
          </div>
        </div>

        <!-- AI Technical Reasoning Card -->
        <div class="glass-panel rounded-2xl p-4 sm:p-6">
          <div class="flex items-center justify-between mb-3">
            <div class="flex items-center gap-2">
              <i class="fa-solid fa-brain text-amber-400"></i>
              <h3 id="reasoningTitle" class="text-sm sm:text-base font-bold text-slate-100">ការវិភាគបច្ចេកទេសពី Gemini AI</h3>
            </div>
            <span id="timestampBadge" class="text-[11px] font-mono text-slate-400">--:--:--</span>
          </div>
          <div id="reasoningBox" class="p-4 rounded-xl bg-[#080D19] border border-white/5 text-sm text-slate-300 leading-relaxed min-h-[82px]">
            <span id="reasoningPlaceholder" class="text-slate-500 italic">សូមបញ្ចូលរូបភាពក្រាហ្វ XAUUSD រួចចុចប៊ូតុង Analysis ដើម្បីទទួលបានការវិភាគលម្អិត...</span>
          </div>
        </div>
      </section>

      <!-- RIGHT COLUMN (5 Cols on Desktop): Signal Output Boxes (BUY/SELL, Entry, TP, SL, Winrate) -->
      <section class="md:col-span-5 flex flex-col gap-5">
        <div id="signalResultCard" class="glass-panel rounded-2xl p-4 sm:p-6 transition-all duration-500">
          <!-- Header -->
          <div class="flex items-center justify-between mb-4 sm:mb-5">
            <div class="flex items-center gap-2.5">
              <div class="w-8 h-8 rounded-lg bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400 shrink-0">
                <i class="fa-solid fa-tower-broadcast"></i>
              </div>
              <div>
                <h2 id="signalCardTitle" class="text-base sm:text-lg font-bold text-white">លទ្ធផលសញ្ញាជួញដូរ</h2>
                <p id="signalCardSub" class="text-xs text-slate-400">XAUUSD • ផ្ញើទៅ Telegram ដោយស្វ័យប្រវត្តិ</p>
              </div>
            </div>
            <span class="px-2.5 py-1 rounded-lg bg-amber-500/10 border border-amber-500/30 text-amber-300 font-mono text-xs font-bold shrink-0">
              GOLD / USD
            </span>
          </div>

          <!-- BUY / SELL Prominent Signal Box -->
          <div id="directionBox"
            class="relative rounded-2xl p-4 sm:p-5 mb-4 sm:mb-5 bg-[#080D19] border-2 border-slate-800 flex items-center justify-between transition-all duration-500 overflow-hidden">
            <div>
              <span id="directionLabel" class="text-[11px] sm:text-xs font-semibold uppercase tracking-wider text-slate-400 block mb-1">
                ទិសដៅទីផ្សារ (SIGNAL)
              </span>
              <div class="flex items-center gap-3">
                <span id="signalDirectionText" class="text-3xl sm:text-4xl font-black font-mono tracking-wider text-slate-500">
                  WAITING
                </span>
                <span id="signalLiveDot" class="hidden w-3 h-3 rounded-full animate-ping"></span>
              </div>
            </div>

            <div id="directionIconWrap" class="w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-slate-800/80 border border-white/10 flex items-center justify-center text-xl sm:text-2xl text-slate-500 transition-all duration-300">
              <i id="directionIcon" class="fa-solid fa-minus"></i>
            </div>
          </div>

          <!-- Price Boxes Grid: Entry, TP, SL with One-Tap Copy for iPhone MT5 -->
          <div class="grid grid-cols-1 sm:grid-cols-3 md:grid-cols-1 xl:grid-cols-3 gap-3 mb-4 sm:mb-5">
            <!-- ENTRY BOX -->
            <div class="rounded-xl p-3.5 bg-[#080D19] border border-sky-500/25 hover:border-sky-400/60 transition-all">
              <div class="flex items-center justify-between mb-1.5">
                <span id="entryLabel" class="text-xs font-bold text-sky-400 flex items-center gap-1.5">
                  <i class="fa-solid fa-right-to-bracket"></i> ENTRY
                </span>
                <button type="button" data-copy-target="entryInput" data-copy-label="Entry"
                  class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-sky-500/15 hover:bg-sky-500/30 text-sky-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90"
                  title="Copy Entry">
                  <i class="fa-regular fa-copy"></i>
                </button>
              </div>
              <input id="entryInput" type="text" inputmode="decimal" placeholder="0.00"
                class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-white focus:outline-none focus:text-sky-300 placeholder-slate-600" />
            </div>

            <!-- TP BOX -->
            <div class="rounded-xl p-3.5 bg-[#080D19] border border-emerald-500/25 hover:border-emerald-400/60 transition-all">
              <div class="flex items-center justify-between mb-1.5">
                <span id="tpLabel" class="text-xs font-bold text-emerald-400 flex items-center gap-1.5">
                  <i class="fa-solid fa-bullseye"></i> TP
                </span>
                <button type="button" data-copy-target="tpInput" data-copy-label="TP"
                  class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/30 text-emerald-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90"
                  title="Copy TP">
                  <i class="fa-regular fa-copy"></i>
                </button>
              </div>
              <input id="tpInput" type="text" inputmode="decimal" placeholder="0.00"
                class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-emerald-300 focus:outline-none placeholder-slate-600" />
            </div>

            <!-- SL BOX -->
            <div class="rounded-xl p-3.5 bg-[#080D19] border border-rose-500/25 hover:border-rose-400/60 transition-all">
              <div class="flex items-center justify-between mb-1.5">
                <span id="slLabel" class="text-xs font-bold text-rose-400 flex items-center gap-1.5">
                  <i class="fa-solid fa-shield-halved"></i> SL
                </span>
                <button type="button" data-copy-target="slInput" data-copy-label="SL"
                  class="copy-price-btn min-w-[36px] min-h-[32px] px-2 rounded-lg bg-rose-500/15 hover:bg-rose-500/30 text-rose-300 text-xs flex items-center justify-center gap-1 transition-all active:scale-90"
                  title="Copy SL">
                  <i class="fa-regular fa-copy"></i>
                </button>
              </div>
              <input id="slInput" type="text" inputmode="decimal" placeholder="0.00"
                class="w-full bg-transparent text-lg sm:text-xl font-bold font-mono text-rose-300 focus:outline-none placeholder-slate-600" />
            </div>
          </div>

          <!-- WINRATE BOX -->
          <div class="rounded-2xl p-4 bg-[#080D19] border border-amber-500/25 mb-4 sm:mb-5">
            <div class="flex items-center justify-between mb-2">
              <span id="winrateLabel" class="text-xs sm:text-sm font-bold text-amber-300 flex items-center gap-2">
                <i class="fa-solid fa-trophy text-amber-400"></i>
                <span>ភាគរយឈ្នះ (WINRATE)</span>
              </span>
              <div class="flex items-center gap-1">
                <input id="winrateInput" type="number" inputmode="numeric" min="0" max="100" placeholder="0"
                  class="w-16 text-right bg-transparent font-mono text-xl font-extrabold text-amber-400 focus:outline-none" />
                <span class="font-mono text-lg font-bold text-amber-400">%</span>
              </div>
            </div>
            <!-- Animated Progress Bar -->
            <div class="w-full h-3 rounded-full bg-slate-800/90 overflow-hidden p-0.5 border border-white/5">
              <div id="winrateBar" class="h-full rounded-full bg-gradient-to-r from-amber-500 via-yellow-400 to-emerald-400 transition-all duration-700 ease-out" style="width: 0%"></div>
            </div>
          </div>

          <!-- Manual Telegram & Copy Action Buttons -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <button id="sendTelegramBtn" type="button"
              class="min-h-[48px] py-3 px-4 rounded-xl bg-sky-500/20 hover:bg-sky-500/30 border border-sky-400/40 text-sky-300 font-semibold text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
              <i class="fa-brands fa-telegram text-base"></i>
              <span id="sendTgBtnText">ផ្ញើទៅ Telegram ម្តងទៀត</span>
            </button>

            <button id="copySignalBtn" type="button"
              class="min-h-[48px] py-3 px-4 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/10 text-slate-200 font-semibold text-sm flex items-center justify-center gap-2 transition-all active:scale-95">
              <i class="fa-regular fa-copy text-base"></i>
              <span id="copyBtnText">ចម្លងសញ្ញា (Copy)</span>
            </button>
          </div>
        </div>
      </section>

    </div>
  </main>

  <!-- Footer with iPhone Home Bar Safe Area -->
  <footer class="border-t border-white/10 bg-[#070B14]/95 pt-4 pb-safe px-4 mt-6">
    <div class="max-w-7xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
      <div class="flex items-center gap-2">
        <span class="font-bold text-amber-400">VATH AUTO Signal</span>
        <span>•</span>
        <span id="footerDesc">Powered by Google Gemini Vision & Telegram Bot API</span>
      </div>
      <p id="riskDisclaimer" class="text-[11px] text-slate-500 text-center sm:text-right">
        ការជួញដូរមានហានិភ័យ សូមគ្រប់គ្រងដើមទុន (Risk Management) ឱ្យបានត្រឹមត្រូវ។
      </p>
    </div>
  </footer>

  <!-- SETTINGS MODAL (Optimized for iPhone Screen Height, Touch Scroll & Safe Areas) -->
  <div id="settingsModal" class="hidden fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4 bg-black/80 backdrop-blur-md transition-opacity">
    <div class="glass-panel rounded-t-3xl sm:rounded-3xl max-w-lg w-full max-h-[92vh] flex flex-col border-t sm:border border-amber-500/30 shadow-2xl relative pb-safe">
      <!-- Modal Header -->
      <div class="flex items-center justify-between p-5 sm:px-7 sm:pt-6 pb-4 border-b border-white/10 shrink-0">
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400">
            <i class="fa-solid fa-sliders text-lg"></i>
          </div>
          <div>
            <h3 id="modalTitle" class="text-base sm:text-lg font-extrabold text-white">ការកំណត់ប្រព័ន្ធ (Settings)</h3>
            <p id="modalSubtitle" class="text-xs text-slate-400">កំណត់ Gemini API Key, Telegram Bot & ភាសា</p>
          </div>
        </div>
        <button id="closeSettingsBtn" type="button" class="min-w-[44px] min-h-[44px] rounded-xl bg-slate-800/80 hover:bg-rose-500/20 text-slate-400 hover:text-rose-400 flex items-center justify-center transition-colors">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <!-- Scrollable Modal Form Fields -->
      <div class="p-5 sm:px-7 overflow-y-auto ios-scroll space-y-4 flex-1">
        <!-- Language Switcher -->
        <div>
          <label id="langSettingLabel" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-2">
            <i class="fa-solid fa-language text-amber-400 mr-1.5"></i> ភាសាប្រព័ន្ធ (Language)
          </label>
          <div class="grid grid-cols-2 gap-2.5 p-1 rounded-xl bg-[#080D19] border border-white/10">
            <button type="button" id="langKmBtn"
              class="min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all bg-amber-500 text-slate-950 shadow">
              <span>🇰🇭 ភាសាខ្មែរ</span>
            </button>
            <button type="button" id="langEnBtn"
              class="min-h-[44px] py-2.5 px-3 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition-all text-slate-400 hover:text-white">
              <span>🇺🇸 English</span>
            </button>
          </div>
        </div>

        <!-- Gemini API Key -->
        <div>
          <label id="geminiKeyLabel" for="geminiApiKeyInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5">
            <i class="fa-solid fa-key text-amber-400 mr-1.5"></i> Gemini API Key
          </label>
          <div class="relative">
            <input id="geminiApiKeyInput" type="password" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="AIzaSy..."
              class="w-full min-h-[46px] pl-4 pr-12 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-amber-400 text-base font-mono text-white focus:outline-none transition-colors" />
            <button type="button" id="toggleKeyVisibility" class="min-w-[44px] min-h-[44px] flex items-center justify-center absolute right-1 top-1/2 -translate-y-1/2 text-slate-400 hover:text-amber-400">
              <i class="fa-regular fa-eye"></i>
            </button>
          </div>
          <p id="geminiHelpText" class="text-[11px] text-slate-400 mt-1">
            ទទួលបាន Key ដោយឥតគិតថ្លៃពី Google AI Studio
          </p>
        </div>

        <!-- Gemini Model Selection -->
        <div>
          <label id="modelSelectLabel" for="geminiModelSelect" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5">
            <i class="fa-solid fa-robot text-amber-400 mr-1.5"></i> Gemini AI Model
          </label>
          <select id="geminiModelSelect"
            class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-amber-400 text-base font-mono text-white focus:outline-none">
            <option value="gemini-3.8-flash">gemini-3.8-flash (រហ័ស & ឆ្លាតវៃ - Recommended)</option>
            <option value="gemini-3-flash-preview">gemini-3-flash-preview (Fast Vision)</option>
            <option value="gemini-3.8-pro">gemini-3.8-pro (វិភាគស៊ីជម្រៅ)</option>
          </select>
        </div>

        <!-- Telegram Bot Token -->
        <div>
          <label id="tgTokenLabel" for="tgBotTokenInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5">
            <i class="fa-brands fa-telegram text-sky-400 mr-1.5"></i> Telegram Bot Token
          </label>
          <input id="tgBotTokenInput" type="text" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="1234567890:ABCdefGHIjklMNOpqrsTUVwxyz"
            class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-sky-400 text-base font-mono text-white focus:outline-none transition-colors" />
        </div>

        <!-- Telegram Chat ID -->
        <div>
          <label id="tgChatIdLabel" for="tgChatIdInput" class="block text-xs font-bold uppercase tracking-wider text-slate-300 mb-1.5">
            <i class="fa-solid fa-hashtag text-sky-400 mr-1.5"></i> Telegram Chat ID / Channel ID
          </label>
          <input id="tgChatIdInput" type="text" autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false" placeholder="-1001234567890 ឬ 987654321"
            class="w-full min-h-[46px] px-4 py-3 rounded-xl bg-[#080D19] border border-white/15 focus:border-sky-400 text-base font-mono text-white focus:outline-none transition-colors" />
        </div>
      </div>

      <!-- Modal Footer Actions -->
      <div class="p-5 sm:px-7 pt-4 border-t border-white/10 flex flex-col sm:flex-row gap-3 shrink-0">
        <button id="testTelegramBtn" type="button"
          class="min-h-[48px] flex-1 py-3 px-4 rounded-xl bg-sky-500/15 hover:bg-sky-500/25 border border-sky-400/40 text-sky-300 text-sm font-bold flex items-center justify-center gap-2 transition-all active:scale-95">
          <i class="fa-solid fa-paper-plane"></i>
          <span id="testTgBtnText">សាកល្បង Telegram</span>
        </button>

        <button id="saveSettingsBtn" type="button"
          class="min-h-[48px] flex-1 py-3 px-4 rounded-xl bg-gradient-to-r from-amber-400 to-amber-500 hover:from-amber-300 hover:to-amber-400 text-slate-950 text-sm font-extrabold flex items-center justify-center gap-2 shadow-lg shadow-amber-500/20 transition-all active:scale-95">
          <i class="fa-solid fa-check"></i>
          <span id="saveSettingsBtnText">រក្សាទុក (Save)</span>
        </button>
      </div>
    </div>
  </div>

  <!-- Application JavaScript Logic -->
  <script>
    // =========================================================================
    // 1. BILINGUAL DICTIONARY (KHMER & ENGLISH)
    // =========================================================================
    const i18n = {
      km: {
        headerSubtitle: "ប្រព័ន្ធ AI Gemini វិភាគទីផ្សារមាស & ផ្ញើទៅ Telegram",
        settingsBtnText: "ការកំណត់",
        uploadCardTitle: "រូបភាពក្រាហ្វទីផ្សារ (XAUUSD Chart)",
        uploadCardDesc: "បញ្ចូលរូបភាពក្រាហ្វ TradingView ឬ MT4/MT5 ដើម្បីឱ្យ AI វិភាគ",
        clearImageText: "លុបរូបភាព",
        dropTitle: "ចុចជ្រើសរើស ឬ អូសរូបភាពក្រាហ្វដាក់ទីនេះ",
        dropSub: "គាំទ្ររូបភាពពី iPhone Photos, Screenshot MT5/TradingView ឬចុចប៊ូតុង Paste ខាងក្រោម",
        browseBtnBadge: "ជ្រើសរើសរូបភាពផ្សារ",
        selectPhotoBtnText: "រើសពី Photos",
        pasteBtnText: "Paste រូបភាព",
        scanningTitle: "Gemini AI កំពុងវិភាគក្រាហ្វ...",
        scanningSub: "កំពុងស្វែងរក Trend, Liquidity, Entry, TP & SL",
        analyzeBtnText: "វិភាគទីផ្សារ (ANALYSIS XAUUSD)",
        analyzingBtnText: "កំពុងវិភាគ...",
        reasoningTitle: "ការវិភាគបច្ចេកទេសពី Gemini AI",
        reasoningPlaceholder: "សូមបញ្ចូលរូបភាពក្រាហ្វ XAUUSD រួចចុចប៊ូតុង Analysis ដើម្បីទទួលបានការវិភាគលម្អិត...",
        signalCardTitle: "លទ្ធផលសញ្ញាជួញដូរ",
        signalCardSub: "XAUUSD • ផ្ញើទៅ Telegram ដោយស្វ័យប្រវត្តិ",
        directionLabel: "ទិសដៅទីផ្សារ (SIGNAL)",
        winrateLabel: "ភាគរយឈ្នះ (WINRATE)",
        sendTgBtnText: "ផ្ញើទៅ Telegram ម្តងទៀត",
        copyBtnText: "ចម្លងសញ្ញា (Copy)",
        riskDisclaimer: "ការជួញដូរមានហានិភ័យ សូមគ្រប់គ្រងដើមទុន (Risk Management) ឱ្យបានត្រឹមត្រូវ។",
        modalTitle: "ការកំណត់ប្រព័ន្ធ (Settings)",
        modalSubtitle: "កំណត់ Gemini API Key, Telegram Bot & ភាសា",
        langSettingLabel: "ភាសាប្រព័ន្ធ (Language)",
        geminiKeyLabel: "Gemini API Key",
        geminiHelpText: "ទទួលបាន Key ដោយឥតគិតថ្លៃពី Google AI Studio",
        modelSelectLabel: "Gemini AI Model",
        tgTokenLabel: "Telegram Bot Token",
        tgChatIdLabel: "Telegram Chat ID / Channel ID",
        testTgBtnText: "សាកល្បង Telegram",
        saveSettingsBtnText: "រក្សាទុក (Save)",
        toastInvalidFile: "សូមជ្រើសរើសឯកសាររូបភាព (JPG, PNG, WEBP)។",
        toastNoImage: "សូមបញ្ចូលរូបភាពក្រាហ្វ XAUUSD ជាមុនសិន។",
        toastNoApiKey: "សូមបញ្ចូល Gemini API Key ក្នុង Settings ជាមុនសិន។",
        toastPasteSuccess: "បាន Paste រូបភាពក្រាហ្វជោគជ័យ!",
        toastPasteEmpty: "មិនមានរូបភាពនៅក្នុង Clipboard ទេ។ សូមចម្លងរូបភាព ឬជ្រើសរើសពី Photos។",
        toastAnalysisDone: "វិភាគក្រាហ្វ XAUUSD ដោយ Gemini AI បានជោគជ័យ!",
        toastPriceCopied: "បានចម្លងតម្លៃ",
        toastCopied: "បានចម្លងសញ្ញាទៅ Clipboard រួចរាល់!",
        toastSaved: "បានរក្សាទុកការកំណត់រួចរាល់!",
        toastTgMissing: "សូមបំពេញ Telegram Bot Token និង Chat ID ក្នុង Settings។",
        toastTgSent: "បានផ្ញើសញ្ញាទៅកាន់ Telegram Bot ជោគជ័យ!",
        toastTgTestSuccess: "តភ្ជាប់ Telegram Bot ជោគជ័យ!",
        toastTgError: "បរាជ័យក្នុងការផ្ញើទៅ Telegram"
      },
      en: {
        headerSubtitle: "Gemini AI XAUUSD Gold Chart Analyzer & Telegram Signal Bot",
        settingsBtnText: "Settings",
        uploadCardTitle: "XAUUSD Chart Image",
        uploadCardDesc: "Upload a TradingView or MT4/MT5 chart screenshot for AI analysis",
        clearImageText: "Clear Image",
        dropTitle: "Click to select or drag & drop your chart image here",
        dropSub: "Supports iPhone Photos, MT5/TradingView screenshots, or tap Paste below",
        browseBtnBadge: "Browse Chart Image",
        selectPhotoBtnText: "From Photos",
        pasteBtnText: "Paste Image",
        scanningTitle: "Gemini AI is analyzing chart...",
        scanningSub: "Detecting Trend, Liquidity, Entry, TP & SL",
        analyzeBtnText: "ANALYSIS XAUUSD",
        analyzingBtnText: "Analyzing...",
        reasoningTitle: "Gemini AI Technical Breakdown",
        reasoningPlaceholder: "Upload an XAUUSD chart image and click Analysis to see the technical breakdown...",
        signalCardTitle: "Trading Signal Output",
        signalCardSub: "XAUUSD • Auto-dispatches to Telegram",
        directionLabel: "MARKET SIGNAL",
        winrateLabel: "WINRATE",
        sendTgBtnText: "Send to Telegram",
        copyBtnText: "Copy Signal",
        riskDisclaimer: "Trading involves risk. Always practice proper Risk Management.",
        modalTitle: "System Settings",
        modalSubtitle: "Configure Gemini API Key, Telegram Bot & Language",
        langSettingLabel: "Language",
        geminiKeyLabel: "Gemini API Key",
        geminiHelpText: "Get a free API key from Google AI Studio",
        modelSelectLabel: "Gemini AI Model",
        tgTokenLabel: "Telegram Bot Token",
        tgChatIdLabel: "Telegram Chat ID / Channel ID",
        testTgBtnText: "Test Telegram",
        saveSettingsBtnText: "Save Settings",
        toastInvalidFile: "Please select a valid image file (JPG, PNG, WEBP).",
        toastNoImage: "Please upload an XAUUSD chart image first.",
        toastNoApiKey: "Please enter your Gemini API Key in Settings first.",
        toastPasteSuccess: "Chart image pasted successfully!",
        toastPasteEmpty: "No image found in clipboard. Copy an image or choose from Photos.",
        toastAnalysisDone: "XAUUSD chart analysis completed by Gemini AI!",
        toastPriceCopied: "Copied",
        toastCopied: "Signal copied to clipboard!",
        toastSaved: "Settings saved successfully!",
        toastTgMissing: "Please enter Telegram Bot Token and Chat ID in Settings.",
        toastTgSent: "Signal sent to Telegram successfully!",
        toastTgTestSuccess: "Telegram Bot connection verified!",
        toastTgError: "Failed to send to Telegram"
      }
    };

    // =========================================================================
    // 2. APPLICATION STATE & MULTI-LAYER PERSISTENT STORAGE (API KEY SAFETY)
    // =========================================================================
    const STORAGE_KEY = "vath_auto_signal_config_v1";
    const KEY_BACKUP_NAME_PREFIX = "VATH_SIGNAL_CFG::";
    const SUPPORTED_MODELS = ["gemini-3.8-flash", "gemini-3-flash-preview", "gemini-3.8-pro"];
    let discoveredVisionModels = [];

    let state = {
      lang: "km",
      geminiKey: "",
      geminiModel: "gemini-3.8-flash",
      tgToken: "",
      tgChatId: "",
      imageBase64: "",
      imageMimeType: "image/jpeg",
      imageBlob: null,
      lastSignal: null
    };

    // Safely read from storage layers with automatic fallback
    function readPersistedConfig() {
      let parsed = null;

      // Layer 1: localStorage (Primary persistent storage)
      try {
        const rawLocal = window.localStorage.getItem(STORAGE_KEY);
        if (rawLocal) parsed = JSON.parse(rawLocal);
      } catch (e) {
        console.warn("localStorage read unavailable:", e);
      }

      // Layer 2: sessionStorage (Backup if localStorage was cleared or restricted)
      if (!parsed || !parsed.geminiKey) {
        try {
          const rawSession = window.sessionStorage.getItem(STORAGE_KEY);
          if (rawSession) {
            const sessObj = JSON.parse(rawSession);
            parsed = { ...(parsed || {}), ...sessObj };
          }
        } catch (e) {
          console.warn("sessionStorage read unavailable:", e);
        }
      }

      // Layer 3: window.name fallback (Survives reloads in sandboxed/iOS frames)
      if (!parsed || !parsed.geminiKey) {
        try {
          if (typeof window.name === "string" && window.name.startsWith(KEY_BACKUP_NAME_PREFIX)) {
            const rawName = window.name.slice(KEY_BACKUP_NAME_PREFIX.length);
            const nameObj = JSON.parse(decodeURIComponent(rawName));
            parsed = { ...(parsed || {}), ...nameObj };
          }
        } catch (e) {
          console.warn("window.name read unavailable:", e);
        }
      }

      return parsed;
    }

    // Safely write config across storage layers so API Key is never accidentally lost
    function writePersistedConfig(configToSave) {
      const serialized = JSON.stringify(configToSave);

      try {
        window.localStorage.setItem(STORAGE_KEY, serialized);
      } catch (e) {
        console.warn("localStorage write failed:", e);
      }

      try {
        window.sessionStorage.setItem(STORAGE_KEY, serialized);
      } catch (e) {
        console.warn("sessionStorage write failed:", e);
      }

      try {
        window.name = KEY_BACKUP_NAME_PREFIX + encodeURIComponent(serialized);
      } catch (e) {
        console.warn("window.name write failed:", e);
      }
    }

    // Load saved settings from storage (auto-migrating deprecated models to gemini-3.8-flash)
    function loadSettings() {
      try {
        const saved = readPersistedConfig();
        if (saved) {
          state.lang = saved.lang || "km";
          state.geminiKey = (saved.geminiKey || "").trim();
          const savedModel = saved.geminiModel || "gemini-3.8-flash";
          state.geminiModel = SUPPORTED_MODELS.includes(savedModel) ? savedModel : "gemini-3.8-flash";
          state.tgToken = (saved.tgToken || "").trim();
          state.tgChatId = (saved.tgChatId || "").trim();

          // Re-sync all layers so any recovered key is restored everywhere
          if (state.geminiKey || state.tgToken || state.tgChatId) {
            writePersistedConfig({
              lang: state.lang,
              geminiKey: state.geminiKey,
              geminiModel: state.geminiModel,
              tgToken: state.tgToken,
              tgChatId: state.tgChatId
            });
          }
        }
      } catch (e) {
        console.error("Failed to load settings:", e);
      }
      syncSettingsUI();
      applyLanguage(state.lang);
      updateConnectionBadges();
    }

    // Persist current settings immediately
    function saveSettings() {
      const configToSave = {
        lang: state.lang,
        geminiKey: state.geminiKey.trim(),
        geminiModel: state.geminiModel,
        tgToken: state.tgToken.trim(),
        tgChatId: state.tgChatId.trim()
      };
      writePersistedConfig(configToSave);
      updateConnectionBadges();
    }

    // Auto-save API Key & credentials whenever user types or leaves the input field
    function attachAutoPersistListeners() {
      const persistFromInputs = () => {
        const currentKey = el.geminiApiKeyInput.value.trim();
        // Prevent blanking out an existing saved key if field wasn't intentionally cleared
        if (currentKey || state.geminiKey === "") {
          state.geminiKey = currentKey;
        }
        state.geminiModel = el.geminiModelSelect.value;
        state.tgToken = el.tgBotTokenInput.value.trim();
        state.tgChatId = el.tgChatIdInput.value.trim();
        saveSettings();
      };

      el.geminiApiKeyInput.addEventListener("change", persistFromInputs);
      el.geminiApiKeyInput.addEventListener("blur", persistFromInputs);
      el.geminiModelSelect.addEventListener("change", persistFromInputs);
      el.tgBotTokenInput.addEventListener("change", persistFromInputs);
      el.tgChatIdInput.addEventListener("change", persistFromInputs);

      // Ensure key is flushed to storage if user closes/refreshes or backgrounds iPhone Safari
      window.addEventListener("pagehide", persistFromInputs);
      document.addEventListener("visibilitychange", () => {
        if (document.visibilityState === "hidden") {
          persistFromInputs();
        }
      });
    }

    // =========================================================================
    // 3. DOM ELEMENTS
    // =========================================================================
    const el = {
      dropZone: document.getElementById("dropZone"),
      chartFileInput: document.getElementById("chartFileInput"),
      uploadPlaceholder: document.getElementById("uploadPlaceholder"),
      chartPreviewImg: document.getElementById("chartPreviewImg"),
      clearImageBtn: document.getElementById("clearImageBtn"),
      selectPhotoBtn: document.getElementById("selectPhotoBtn"),
      pasteClipboardBtn: document.getElementById("pasteClipboardBtn"),
      scanningOverlay: document.getElementById("scanningOverlay"),
      analyzeBtn: document.getElementById("analyzeBtn"),
      analyzeBtnIcon: document.getElementById("analyzeBtnIcon"),
      analyzeBtnText: document.getElementById("analyzeBtnText"),
      reasoningBox: document.getElementById("reasoningBox"),
      timestampBadge: document.getElementById("timestampBadge"),

      signalResultCard: document.getElementById("signalResultCard"),
      directionBox: document.getElementById("directionBox"),
      signalDirectionText: document.getElementById("signalDirectionText"),
      signalLiveDot: document.getElementById("signalLiveDot"),
      directionIconWrap: document.getElementById("directionIconWrap"),
      directionIcon: document.getElementById("directionIcon"),

      entryInput: document.getElementById("entryInput"),
      tpInput: document.getElementById("tpInput"),
      slInput: document.getElementById("slInput"),
      winrateInput: document.getElementById("winrateInput"),
      winrateBar: document.getElementById("winrateBar"),

      sendTelegramBtn: document.getElementById("sendTelegramBtn"),
      copySignalBtn: document.getElementById("copySignalBtn"),

      settingsModal: document.getElementById("settingsModal"),
      openSettingsBtn: document.getElementById("openSettingsBtn"),
      closeSettingsBtn: document.getElementById("closeSettingsBtn"),
      langKmBtn: document.getElementById("langKmBtn"),
      langEnBtn: document.getElementById("langEnBtn"),
      geminiApiKeyInput: document.getElementById("geminiApiKeyInput"),
      toggleKeyVisibility: document.getElementById("toggleKeyVisibility"),
      geminiModelSelect: document.getElementById("geminiModelSelect"),
      tgBotTokenInput: document.getElementById("tgBotTokenInput"),
      tgChatIdInput: document.getElementById("tgChatIdInput"),
      testTelegramBtn: document.getElementById("testTelegramBtn"),
      saveSettingsBtn: document.getElementById("saveSettingsBtn"),

      geminiDot: document.getElementById("geminiDot"),
      tgDot: document.getElementById("tgDot"),
      toastContainer: document.getElementById("toastContainer")
    };

    // =========================================================================
    // 4. UI & LANGUAGE UPDATES
    // =========================================================================
    function applyLanguage(lang) {
      state.lang = lang;
      const dict = i18n[lang];

      const textMappings = [
        "headerSubtitle", "settingsBtnText", "uploadCardTitle", "uploadCardDesc",
        "clearImageText", "dropTitle", "dropSub", "browseBtnBadge",
        "selectPhotoBtnText", "pasteBtnText",
        "scanningTitle", "scanningSub", "analyzeBtnText", "reasoningTitle",
        "signalCardTitle", "signalCardSub", "directionLabel", "winrateLabel",
        "sendTgBtnText", "copyBtnText", "riskDisclaimer", "modalTitle",
        "modalSubtitle", "langSettingLabel", "geminiKeyLabel", "geminiHelpText",
        "modelSelectLabel", "tgTokenLabel", "tgChatIdLabel", "testTgBtnText",
        "saveSettingsBtnText"
      ];

      textMappings.forEach((id) => {
        const node = document.getElementById(id);
        if (node && dict[id]) {
          if (id === "winrateLabel" || id === "browseBtnBadge") {
            node.querySelector("span").textContent = dict[id];
          } else {
            node.textContent = dict[id];
          }
        }
      });

      const placeholderNode = document.getElementById("reasoningPlaceholder");
      if (placeholderNode) {
        placeholderNode.textContent = dict.reasoningPlaceholder;
      }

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
    }

    function updateConnectionBadges() {
      const hasKey = state.geminiKey.trim().length > 10;
      if (hasKey) {
        el.geminiDot.className = "w-2 h-2 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]";
        el.geminiStatusBadge.title = `Gemini API Key Saved (${state.geminiKey.slice(0, 6)}...)`;
      } else {
        el.geminiDot.className = "w-2 h-2 rounded-full bg-rose-500";
        el.geminiStatusBadge.title = "Gemini API Key Not Set";
      }

      if (state.tgToken.trim().length > 10 && state.tgChatId.trim().length > 2) {
        el.tgDot.className = "w-2 h-2 rounded-full bg-emerald-400 shadow-[0_0_8px_#34d399]";
      } else {
        el.tgDot.className = "w-2 h-2 rounded-full bg-rose-500";
      }
    }

    // Toast Notification Helper
    function showToast(message, type = "info") {
      const colors = {
        success: "border-emerald-500/50 bg-[#0B1917]/95 text-emerald-200",
        error: "border-rose-500/50 bg-[#1C0D12]/95 text-rose-200",
        warning: "border-amber-500/50 bg-[#1C160B]/95 text-amber-200",
        info: "border-sky-500/50 bg-[#0C1726]/95 text-sky-200"
      };
      const icons = {
        success: "fa-circle-check text-emerald-400",
        error: "fa-circle-exclamation text-rose-400",
        warning: "fa-triangle-exclamation text-amber-400",
        info: "fa-circle-info text-sky-400"
      };

      const toast = document.createElement("div");
      toast.className = `pointer-events-auto flex items-start gap-3 p-3.5 rounded-2xl border backdrop-blur-xl shadow-2xl transition-all duration-300 translate-y-[-10px] opacity-0 ${colors[type] || colors.info}`;
      toast.innerHTML = `
        <i class="fa-solid ${icons[type] || icons.info} mt-0.5 text-base shrink-0"></i>
        <p class="text-xs sm:text-sm font-medium leading-snug flex-1">${message}</p>
      `;

      el.toastContainer.appendChild(toast);
      requestAnimationFrame(() => {
        toast.classList.remove("translate-y-[-10px]", "opacity-0");
      });

      setTimeout(() => {
        toast.classList.add("translate-y-[-10px]", "opacity-0");
        setTimeout(() => toast.remove(), 300);
      }, 3800);
    }

    // Cross-platform Clipboard Copy Helper (Works on iOS Safari & Desktop)
    function copyTextToClipboard(text) {
      const tempArea = document.createElement("textarea");
      tempArea.value = text;
      tempArea.setAttribute("readonly", "");
      tempArea.style.position = "fixed";
      tempArea.style.top = "-9999px";
      document.body.appendChild(tempArea);
      tempArea.focus();
      tempArea.select();
      tempArea.setSelectionRange(0, 99999); // Required for iOS Safari
      document.execCommand("copy");
      document.body.removeChild(tempArea);
    }

    // =========================================================================
    // 5. IMAGE COMPRESSION (FOR FAST 4G/5G IPHONE UPLOADS) & PASTE HANDLING
    // =========================================================================
    function compressAndLoadImage(fileOrBlob) {
      if (!fileOrBlob || !fileOrBlob.type.startsWith("image/")) {
        showToast(i18n[state.lang].toastInvalidFile, "error");
        return;
      }

      const reader = new FileReader();
      reader.onload = (e) => {
        const img = new Image();
        img.onload = () => {
          // Keep higher chart resolution (1280px max width, JPEG 0.90) so Y-axis prices remain sharp and readable
          const MAX_WIDTH = 1280;
          let targetW = img.width;
          let targetH = img.height;

          if (targetW > MAX_WIDTH) {
            const ratio = MAX_WIDTH / targetW;
            targetW = MAX_WIDTH;
            targetH = Math.round(img.height * ratio);
          }

          const canvas = document.createElement("canvas");
          canvas.width = targetW;
          canvas.height = targetH;
          const ctx = canvas.getContext("2d");
          ctx.imageSmoothingEnabled = true;
          ctx.imageSmoothingQuality = "high";
          ctx.drawImage(img, 0, 0, targetW, targetH);

          const compressedDataUrl = canvas.toDataURL("image/jpeg", 0.90);
          state.imageBase64 = compressedDataUrl.split(",")[1];
          state.imageMimeType = "image/jpeg";

          canvas.toBlob((blob) => {
            state.imageBlob = blob;
          }, "image/jpeg", 0.90);

          el.chartPreviewImg.src = compressedDataUrl;
          el.chartPreviewImg.classList.remove("hidden");
          el.uploadPlaceholder.classList.add("hidden");
          el.clearImageBtn.classList.remove("hidden");
          el.clearImageBtn.classList.add("inline-flex");
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(fileOrBlob);
    }

    function clearChartImage() {
      state.imageBase64 = "";
      state.imageMimeType = "image/jpeg";
      state.imageBlob = null;
      el.chartFileInput.value = "";
      el.chartPreviewImg.src = "";
      el.chartPreviewImg.classList.add("hidden");
      el.uploadPlaceholder.classList.remove("hidden");
      el.clearImageBtn.classList.add("hidden");
      el.clearImageBtn.classList.remove("inline-flex");
    }

    el.dropZone.addEventListener("click", () => el.chartFileInput.click());
    el.selectPhotoBtn.addEventListener("click", () => el.chartFileInput.click());

    el.chartFileInput.addEventListener("change", (e) => {
      if (e.target.files && e.target.files[0]) {
        compressAndLoadImage(e.target.files[0]);
      }
    });

    el.clearImageBtn.addEventListener("click", (e) => {
      e.stopPropagation();
      clearChartImage();
    });

    // Dedicated One-Tap Paste Button for iPhone Safari / Mobile Clipboard
    el.pasteClipboardBtn.addEventListener("click", async () => {
      const dict = i18n[state.lang];
      try {
        if (navigator.clipboard && navigator.clipboard.read) {
          const clipboardItems = await navigator.clipboard.read();
          for (const item of clipboardItems) {
            const imageType = item.types.find((t) => t.startsWith("image/"));
            if (imageType) {
              const blob = await item.getType(imageType);
              compressAndLoadImage(blob);
              showToast(dict.toastPasteSuccess, "success");
              return;
            }
          }
        }
        showToast(dict.toastPasteEmpty, "warning");
      } catch (err) {
        console.warn("Clipboard read failed or denied:", err);
        showToast(dict.toastPasteEmpty, "warning");
      }
    });

    // Drag & Drop events
    ["dragenter", "dragover"].forEach((evt) => {
      el.dropZone.addEventListener(evt, (e) => {
        e.preventDefault();
        el.dropZone.classList.add("border-amber-400", "bg-amber-500/5");
      });
    });

    ["dragleave", "drop"].forEach((evt) => {
      el.dropZone.addEventListener(evt, (e) => {
        e.preventDefault();
        el.dropZone.classList.remove("border-amber-400", "bg-amber-500/5");
      });
    });

    el.dropZone.addEventListener("drop", (e) => {
      const files = e.dataTransfer?.files;
      if (files && files[0]) {
        compressAndLoadImage(files[0]);
      }
    });

    // Ctrl+V / Cmd+V Paste image anywhere on page
    window.addEventListener("paste", (e) => {
      const items = e.clipboardData?.items;
      if (!items) return;
      for (const item of items) {
        if (item.type.startsWith("image/")) {
          const file = item.getAsFile();
          if (file) {
            compressAndLoadImage(file);
            showToast(i18n[state.lang].toastPasteSuccess, "success");
            break;
          }
        }
      }
    });

    // =========================================================================
    // 6. SIGNAL DISPLAY RENDERING & ONE-TAP PRICE COPY
    // =========================================================================
    function renderSignalResult(data) {
      const dir = (data.signal || "NEUTRAL").toUpperCase().trim();
      const entry = data.entry ?? "";
      const tp = data.tp ?? "";
      const sl = data.sl ?? "";
      const winrate = Math.min(99, Math.max(1, Number(data.winrate) || 75));
      const reason = data.reasoning || data.reason || "";

      state.lastSignal = { signal: dir, entry, tp, sl, winrate, reason };

      // Populate Inputs
      el.entryInput.value = entry;
      el.tpInput.value = tp;
      el.slInput.value = sl;
      el.winrateInput.value = winrate;
      el.winrateBar.style.width = `${winrate}%`;

      // Update Timestamp
      const now = new Date();
      el.timestampBadge.textContent = now.toLocaleTimeString();

      // Update Reasoning Box
      el.reasoningBox.innerHTML = `<p class="text-slate-200 leading-relaxed">${escapeHtml(reason)}</p>`;

      // Style Direction Box for BUY vs SELL
      el.signalDirectionText.textContent = dir;
      el.signalLiveDot.classList.remove("hidden", "bg-emerald-400", "bg-rose-500", "bg-amber-400");
      el.directionBox.classList.remove("glow-buy", "glow-sell", "border-emerald-500/60", "border-rose-500/60");
      el.signalResultCard.classList.remove("glow-buy", "glow-sell");

      if (dir === "BUY") {
        el.signalDirectionText.className = "text-3xl sm:text-4xl font-black font-mono tracking-wider text-emerald-400";
        el.signalLiveDot.classList.add("bg-emerald-400");
        el.directionBox.classList.add("glow-buy");
        el.signalResultCard.classList.add("glow-buy");
        el.directionIconWrap.className = "w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-emerald-500/20 border border-emerald-400/40 flex items-center justify-center text-xl sm:text-2xl text-emerald-400";
        el.directionIcon.className = "fa-solid fa-arrow-trend-up";
      } else if (dir === "SELL") {
        el.signalDirectionText.className = "text-3xl sm:text-4xl font-black font-mono tracking-wider text-rose-400";
        el.signalLiveDot.classList.add("bg-rose-500");
        el.directionBox.classList.add("glow-sell");
        el.signalResultCard.classList.add("glow-sell");
        el.directionIconWrap.className = "w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-rose-500/20 border border-rose-400/40 flex items-center justify-center text-xl sm:text-2xl text-rose-400";
        el.directionIcon.className = "fa-solid fa-arrow-trend-down";
      } else {
        el.signalDirectionText.className = "text-3xl sm:text-4xl font-black font-mono tracking-wider text-amber-400";
        el.signalLiveDot.classList.add("bg-amber-400");
        el.directionIconWrap.className = "w-12 h-12 sm:w-14 sm:h-14 rounded-2xl bg-amber-500/20 border border-amber-400/40 flex items-center justify-center text-xl sm:text-2xl text-amber-400";
        el.directionIcon.className = "fa-solid fa-pause";
      }
    }

    // Individual One-Tap Copy Buttons for Entry, TP, SL (Great for pasting into iPhone MT5)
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

    // Sync winrate progress bar when user manually edits winrate input
    el.winrateInput.addEventListener("input", () => {
      const val = Math.min(100, Math.max(0, Number(el.winrateInput.value) || 0));
      el.winrateBar.style.width = `${val}%`;
    });

    function escapeHtml(str) {
      const div = document.createElement("div");
      div.textContent = str;
      return div.innerHTML;
    }

    // =========================================================================
    // 7. GEMINI VISION API INTEGRATION (XAUUSD CHART ANALYSIS)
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
      } catch (e) {
        return [];
      }
    }

    async function callGeminiEndpoint(modelName, prompt) {
      const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${encodeURIComponent(modelName)}:generateContent?key=${encodeURIComponent(state.geminiKey.trim())}`;

      // Abort request if a model hangs longer than 15 seconds so fallback triggers immediately
      const controller = new AbortController();
      const timeoutId = setTimeout(() => controller.abort(), 15000);

      // Disable deep thinking delay on Flash models for instant 2-4 second responses
      const genConfig = {
        temperature: 0.1,
        maxOutputTokens: 768,
        responseMimeType: "application/json"
      };
      if (modelName.includes("flash")) {
        genConfig.thinkingConfig = { thinkingBudget: 0 };
      }

      try {
        const response = await fetch(endpoint, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          signal: controller.signal,
          body: JSON.stringify({
            contents: [{
              parts: [
                { text: prompt },
                {
                  inline_data: {
                    mime_type: state.imageMimeType || "image/jpeg",
                    data: state.imageBase64
                  }
                }
              ]
            }],
            generationConfig: genConfig
          })
        });

        const result = await response.json();
        if (!response.ok) {
          const errMsg = result?.error?.message || `HTTP Error ${response.status}`;
          const err = new Error(errMsg);
          err.status = response.status;
          throw err;
        }
        return result;
      } catch (err) {
        if (err.name === "AbortError") {
          const timeoutErr = new Error("Request timed out");
          timeoutErr.status = 503;
          throw timeoutErr;
        }
        throw err;
      } finally {
        clearTimeout(timeoutId);
      }
    }

    async function analyzeChartWithGemini() {
      const dict = i18n[state.lang];

      if (!state.imageBase64) {
        showToast(dict.toastNoImage, "warning");
        return;
      }

      if (!state.geminiKey || state.geminiKey.trim().length < 10) {
        showToast(dict.toastNoApiKey, "warning");
        openSettingsModal();
        return;
      }

      // Set Loading UI with live timer so user sees speed in real-time
      el.analyzeBtn.disabled = true;
      el.analyzeBtnIcon.className = "fa-solid fa-spinner fa-spin text-lg";
      let elapsedSec = 0;
      el.analyzeBtnText.textContent = `${dict.analyzingBtnText} (0s)`;
      const timerInterval = setInterval(() => {
        elapsedSec += 1;
        el.analyzeBtnText.textContent = `${dict.analyzingBtnText} (${elapsedSec}s)`;
      }, 1000);
      el.scanningOverlay.classList.remove("hidden");

      const langInstruction = state.lang === "km"
        ? "Write 'reasoning' in concise Khmer (ភាសាខ្មែរ, 2-3 short sentences), mentioning the exact visible price level on the right Y-axis."
        : "Write 'reasoning' in concise English (2-3 short sentences), mentioning the exact visible price level on the right Y-axis.";

      const prompt = `Carefully read the right vertical price axis (Y-axis) and the latest candlestick on the far right of this XAUUSD chart image.
First identify the current market price shown at the latest candle/price tag on the chart (for example around 3566.17 in this chart, NOT an unrelated or random number), and set Entry, TP, and SL realistically close to that visible price level based on chart structure, support/resistance, and trend.
${langInstruction}
Return ONLY raw JSON:
{"signal":"BUY","entry":3566.00,"tp":3575.00,"sl":3558.00,"winrate":82,"reasoning":"Short analysis"}`;

      try {
        // Fast single-pass failover across models + dynamic ListModels fallback
        const primaryModel = SUPPORTED_MODELS.includes(state.geminiModel) ? state.geminiModel : "gemini-3.8-flash";
        const liveModels = await fetchAvailableModels();
        const modelsToTry = Array.from(new Set([
          primaryModel,
          ...SUPPORTED_MODELS,
          ...liveModels
        ]));

        let result = null;
        let lastError = null;

        for (const modelName of modelsToTry) {
          try {
            result = await callGeminiEndpoint(modelName, prompt);
            if (result) break;
          } catch (err) {
            lastError = err;
            const msg = (err.message || "").toLowerCase();
            const canFallback =
              err.status === 503 ||
              err.status === 429 ||
              err.status === 404 ||
              msg.includes("high demand") ||
              msg.includes("overloaded") ||
              msg.includes("timed out") ||
              msg.includes("unavailable") ||
              msg.includes("not found");

            if (canFallback) {
              // Switch immediately to next model without waiting
              continue;
            }
            throw err;
          }
        }

        if (!result) {
          throw lastError || new Error("Unable to connect to Gemini AI models.");
        }

        const rawText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
        if (!rawText) {
          throw new Error("Empty response received from Gemini AI.");
        }

        // Clean possible markdown code fences if returned
        const cleanedJson = rawText.replace(/```json/gi, "").replace(/```/g, "").trim();
        const parsed = JSON.parse(cleanedJson);

        renderSignalResult(parsed);
        showToast(dict.toastAnalysisDone, "success");

        // Smoothly scroll to Signal Results on mobile/iPhone screens
        if (window.innerWidth < 768) {
          el.signalResultCard.scrollIntoView({ behavior: "smooth", block: "nearest" });
        }

        // Automatically send to Telegram if Token & Chat ID are configured
        if (state.tgToken.trim() && state.tgChatId.trim()) {
          await sendSignalToTelegram(true);
        }
      } catch (error) {
        console.error("Gemini Analysis Error:", error);
        showToast(`Gemini Error: ${error.message}`, "error");
      } finally {
        clearInterval(timerInterval);
        el.analyzeBtn.disabled = false;
        el.analyzeBtnIcon.className = "fa-solid fa-wand-magic-sparkles text-lg";
        el.analyzeBtnText.textContent = i18n[state.lang].analyzeBtnText;
        el.scanningOverlay.classList.add("hidden");
      }
    }

    el.analyzeBtn.addEventListener("click", analyzeChartWithGemini);

    // =========================================================================
    // 8. TELEGRAM BOT INTEGRATION (AUTO & MANUAL DISPATCH)
    // =========================================================================
    function formatTelegramCaption() {
      const dir = el.signalDirectionText.textContent.trim() || "NEUTRAL";
      const entry = el.entryInput.value.trim() || "N/A";
      const tp = el.tpInput.value.trim() || "N/A";
      const sl = el.slInput.value.trim() || "N/A";
      const winrate = el.winrateInput.value.trim() || "0";
      const reason = el.reasoningBox.textContent.trim();
      const emoji = dir === "BUY" ? "🟢" : dir === "SELL" ? "🔴" : "🟡";

      return [
        `🏆 <b>VATH AUTO Signal — XAUUSD</b>`,
        `━━━━━━━━━━━━━━━━━━━━`,
        `${emoji} <b>SIGNAL:</b> <code>${dir}</code>`,
        `🎯 <b>ENTRY:</b> <code>${entry}</code>`,
        `✅ <b>TP:</b> <code>${tp}</code>`,
        `🛑 <b>SL:</b> <code>${sl}</code>`,
        `📊 <b>WINRATE:</b> <code>${winrate}%</code>`,
        `━━━━━━━━━━━━━━━━━━━━`,
        `🧠 <b>AI Analysis:</b>\n${escapeHtml(reason).slice(0, 650)}`
      ].join("\n");
    }

    async function sendSignalToTelegram(isAuto = false) {
      const dict = i18n[state.lang];
      const token = state.tgToken.trim();
      const chatId = state.tgChatId.trim();

      if (!token || !chatId) {
        if (!isAuto) {
          showToast(dict.toastTgMissing, "warning");
          openSettingsModal();
        }
        return;
      }

      const caption = formatTelegramCaption();

      try {
        let sentSuccess = false;

        // Try sending compressed chart image with caption first if image exists
        if (state.imageBlob) {
          const formData = new FormData();
          formData.append("chat_id", chatId);
          formData.append("photo", state.imageBlob, "xauusd_chart.jpg");
          formData.append("caption", caption);
          formData.append("parse_mode", "HTML");

          const photoRes = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {
            method: "POST",
            body: formData
          });
          const photoData = await photoRes.json();
          if (photoRes.ok && photoData.ok) {
            sentSuccess = true;
          }
        }

        // Fallback or text-only sendMessage if sendPhoto wasn't used or failed
        if (!sentSuccess) {
          const msgRes = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              chat_id: chatId,
              text: caption,
              parse_mode: "HTML"
            })
          });
          const msgData = await msgRes.json();
          if (!msgRes.ok || !msgData.ok) {
            throw new Error(msgData.description || "Telegram API error");
          }
        }

        showToast(dict.toastTgSent, "success");
      } catch (error) {
        console.error("Telegram Send Error:", error);
        showToast(`${dict.toastTgError} (${error.message})`, "error");
      }
    }

    el.sendTelegramBtn.addEventListener("click", () => sendSignalToTelegram(false));

    // Copy full formatted signal to clipboard
    el.copySignalBtn.addEventListener("click", () => {
      const dir = el.signalDirectionText.textContent.trim();
      const entry = el.entryInput.value.trim();
      const tp = el.tpInput.value.trim();
      const sl = el.slInput.value.trim();
      const winrate = el.winrateInput.value.trim();

      const plainText = `VATH AUTO Signal | XAUUSD\nSignal: ${dir}\nEntry: ${entry}\nTP: ${tp}\nSL: ${sl}\nWinrate: ${winrate}%`;
      copyTextToClipboard(plainText);

      showToast(i18n[state.lang].toastCopied, "success");
    });

    // =========================================================================
    // 9. SETTINGS MODAL INTERACTIONS
    // =========================================================================
    function openSettingsModal() {
      syncSettingsUI();
      el.settingsModal.classList.remove("hidden");
    }

    function closeSettingsModal() {
      el.settingsModal.classList.add("hidden");
    }

    el.openSettingsBtn.addEventListener("click", openSettingsModal);
    el.closeSettingsBtn.addEventListener("click", closeSettingsModal);
    el.settingsModal.addEventListener("click", (e) => {
      if (e.target === el.settingsModal) closeSettingsModal();
    });

    // Toggle API key visibility
    el.toggleKeyVisibility.addEventListener("click", () => {
      const isPass = el.geminiApiKeyInput.type === "password";
      el.geminiApiKeyInput.type = isPass ? "text" : "password";
      el.toggleKeyVisibility.innerHTML = isPass
        ? '<i class="fa-regular fa-eye-slash"></i>'
        : '<i class="fa-regular fa-eye"></i>';
    });

    // Language buttons inside Settings Modal
    el.langKmBtn.addEventListener("click", () => applyLanguage("km"));
    el.langEnBtn.addEventListener("click", () => applyLanguage("en"));

    // Save Settings Button
    el.saveSettingsBtn.addEventListener("click", () => {
      state.geminiKey = el.geminiApiKeyInput.value.trim();
      state.geminiModel = el.geminiModelSelect.value;
      state.tgToken = el.tgBotTokenInput.value.trim();
      state.tgChatId = el.tgChatIdInput.value.trim();

      saveSettings();
      showToast(i18n[state.lang].toastSaved, "success");
      closeSettingsModal();
    });

    // Test Telegram Connection Button
    el.testTelegramBtn.addEventListener("click", async () => {
      const dict = i18n[state.lang];
      const token = el.tgBotTokenInput.value.trim();
      const chatId = el.tgChatIdInput.value.trim();

      if (!token || !chatId) {
        showToast(dict.toastTgMissing, "warning");
        return;
      }

      el.testTelegramBtn.disabled = true;
      try {
        const res = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({
            chat_id: chatId,
            text: "✅ <b>VATH AUTO Signal</b>: ការតភ្ជាប់ Telegram Bot ជោគជ័យ! (Connection Verified)",
            parse_mode: "HTML"
          })
        });
        const data = await res.json();
        if (res.ok && data.ok) {
          showToast(dict.toastTgTestSuccess, "success");
        } else {
          throw new Error(data.description || "Invalid Token/Chat ID");
        }
      } catch (err) {
        showToast(`${dict.toastTgError} (${err.message})`, "error");
      } finally {
        el.testTelegramBtn.disabled = false;
      }
    });

    // Initialize Application on Load
    window.addEventListener("DOMContentLoaded", () => {
      loadSettings();
      attachAutoPersistListeners();
    });
  </script>
</body>
</html>
