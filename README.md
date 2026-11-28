# Kim-Buldu
Kim Buldu
<!DOCTYPE html>
<html lang="tr" class="h-full">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover" />
  <title>KİM BULDU? — Her Şeyin Bir Hikâyesi Vardır</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            brand: {
              50: '#fffbeb',
              100: '#fef3c7',
              400: '#fbbf24',
              500: '#f59e0b',
              600: '#d97706',
              700: '#b45309'
            }
          },
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif']
          }
        }
      }
    };
  </script>

  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    :root {
      --accent-color: #f59e0b;
      --accent-hover: #d97706;
      --accent-light: #fbbf24;
      --accent-soft: #fef3c7;
      --accent-soft-dark: rgba(120, 53, 15, 0.42);
      --accent-text-on-soft: #b45309;
      --accent-text-on-soft-dark: #fbbf24;
      --accent-contrast: #ffffff;
      --accent-rgb: 245, 158, 11;
    }

    /* Dinamik Merkezi Aksan Rengi Eşlemeleri */
    .bg-amber-500 {
      background-color: var(--accent-color) !important;
    }
    .hover\:bg-amber-600:hover {
      background-color: var(--accent-hover) !important;
    }
    .bg-amber-100 {
      background-color: var(--accent-soft) !important;
    }
    .dark .dark\:bg-amber-900\/40,
    .dark .dark\:bg-amber-900\/50,
    .dark .dark\:bg-amber-950\/40,
    .dark .dark\:bg-amber-950\/60,
    .dark .dark\:bg-amber-950\/70,
    .dark .dark\:bg-amber-950 {
      background-color: var(--accent-soft-dark) !important;
    }
    .from-amber-500 {
      --tw-gradient-from: var(--accent-color) var(--tw-gradient-from-position) !important;
      --tw-gradient-to: rgba(var(--accent-rgb), 0) var(--tw-gradient-to-position) !important;
      --tw-gradient-stops: var(--tw-gradient-from), var(--tw-gradient-to) !important;
    }
    .to-amber-600 {
      --tw-gradient-to: var(--accent-hover) var(--tw-gradient-to-position) !important;
    }
    .text-amber-500 {
      color: var(--accent-color) !important;
    }
    .text-amber-600 {
      color: var(--accent-hover) !important;
    }
    .text-amber-700,
    .text-amber-800,
    .text-amber-900 {
      color: var(--accent-text-on-soft) !important;
    }
    .dark .dark\:text-amber-200,
    .dark .dark\:text-amber-300,
    .dark .dark\:text-amber-400 {
      color: var(--accent-text-on-soft-dark) !important;
    }
    .text-amber-100 {
      color: var(--accent-contrast) !important;
      opacity: 0.9;
    }
    .border-amber-500,
    .hover\:border-amber-500:hover {
      border-color: var(--accent-color) !important;
    }
    .border-amber-500\/60,
    .border-amber-500\/70 {
      border-color: rgba(var(--accent-rgb), 0.65) !important;
    }
    .border-amber-200\/50 {
      border-color: rgba(var(--accent-rgb), 0.3) !important;
    }
    .dark .dark\:border-amber-900\/40 {
      border-color: rgba(var(--accent-rgb), 0.35) !important;
    }
    .shadow-amber-500\/20 {
      --tw-shadow-color: rgba(var(--accent-rgb), 0.22) !important;
      --tw-shadow: var(--tw-shadow-colored) !important;
    }
    .shadow-amber-500\/30 {
      --tw-shadow-color: rgba(var(--accent-rgb), 0.32) !important;
      --tw-shadow: var(--tw-shadow-colored) !important;
    }
    .ring-amber-500\/50,
    .ring-amber-500\/60 {
      --tw-ring-color: rgba(var(--accent-rgb), 0.55) !important;
    }
    .focus\:ring-amber-500:focus,
    .focus\:ring-amber-500\/60:focus {
      --tw-ring-color: var(--accent-color) !important;
    }
    .fill-amber-400,
    .fill-amber-500 {
      fill: var(--accent-color) !important;
    }
    .text-amber-400 {
      color: var(--accent-light) !important;
    }
    /* Tema rengi değişse bile sabit kalacak ikon ve buton renkleri */
    .keep-fixed-yellow {
      color: #fbbf24 !important;
      fill: #fbbf24 !important;
    }
    .keep-fixed-white {
      color: #ffffff !important;
    }
    button.bg-amber-500,
    .bg-amber-500.text-white {
      color: var(--accent-contrast) !important;
    }
    .audio-wave-bar {
      background: var(--accent-color) !important;
    }

    .pb-safe { padding-bottom: max(1rem, env(safe-area-inset-bottom)); }
    .pt-safe { padding-top: max(1rem, env(safe-area-inset-top)); }
    
    * {
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }
    input, textarea {
      user-select: text;
    }

    @keyframes pulse-subtle {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.85; transform: scale(0.98); }
    }
    .animate-pulse-subtle {
      animation: pulse-subtle 3s infinite ease-in-out;
    }

    @keyframes slideInRight {
      from { transform: translateX(100%); }
      to { transform: translateX(0); }
    }
    .animate-slide-in {
      animation: slideInRight 0.3s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    @keyframes welcomeRiseReveal {
      0% {
        opacity: 0;
        transform: translateY(18px);
        filter: brightness(0.35) blur(3px);
      }
      65% {
        opacity: 1;
        filter: brightness(1.12) blur(0px);
      }
      100% {
        opacity: 1;
        transform: translateY(0);
        filter: brightness(1) blur(0px);
      }
    }
    .welcome-rise-reveal {
      animation: welcomeRiseReveal 0.85s cubic-bezier(0.16, 1, 0.3, 1) both;
    }

    .dark #discover-welcome-img {
      filter: invert(1);
    }

    /* Apple iOS 26 Katmanlı Gerçek Liquid Glass (Sıvı Cam) Sistemi */
    button,
    #header-plus-btn,
    #header-manage-plus-btn {
      position: relative;
      overflow: hidden;
      backdrop-filter: blur(26px) saturate(185%) brightness(1.03);
      -webkit-backdrop-filter: blur(26px) saturate(185%) brightness(1.03);
      border: 0.75px solid rgba(255, 255, 255, 0.45) !important;
      box-shadow:
        0 4px 14px -4px rgba(0, 0, 0, 0.06),
        inset 0 1px 0.5px rgba(255, 255, 255, 0.65),
        inset 0 -0.75px 0.5px rgba(255, 255, 255, 0.18) !important;
      transition:
        transform 0.24s cubic-bezier(0.22, 1, 0.36, 1),
        box-shadow 0.24s cubic-bezier(0.22, 1, 0.36, 1),
        background 0.24s ease,
        filter 0.24s ease !important;
    }

    .dark button,
    .dark #header-plus-btn,
    .dark #header-manage-plus-btn {
      backdrop-filter: blur(26px) saturate(180%) brightness(1.06);
      -webkit-backdrop-filter: blur(26px) saturate(180%) brightness(1.06);
      border: 0.75px solid rgba(255, 255, 255, 0.18) !important;
      box-shadow:
        0 4px 16px -4px rgba(0, 0, 0, 0.32),
        inset 0 1px 0.5px rgba(255, 255, 255, 0.24),
        inset 0 -0.75px 0.5px rgba(255, 255, 255, 0.06) !important;
    }

    /* Katmanlı cam speküler ışık kırılması */
    button::before,
    #header-plus-btn::before,
    #header-manage-plus-btn::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: inherit;
      background:
        radial-gradient(120% 80% at 15% 0%, rgba(255, 255, 255, 0.28) 0%, rgba(255, 255, 255, 0) 58%),
        linear-gradient(160deg, rgba(255, 255, 255, 0.16) 0%, rgba(255, 255, 255, 0.02) 48%, rgba(255, 255, 255, 0.09) 100%);
      pointer-events: none;
      z-index: 1;
      transition: opacity 0.24s ease;
    }

    .dark button::before,
    .dark #header-plus-btn::before,
    .dark #header-manage-plus-btn::before {
      background:
        radial-gradient(120% 80% at 15% 0%, rgba(255, 255, 255, 0.15) 0%, rgba(255, 255, 255, 0) 58%),
        linear-gradient(160deg, rgba(255, 255, 255, 0.09) 0%, rgba(255, 255, 255, 0.01) 48%, rgba(255, 255, 255, 0.05) 100%);
    }

    /* Dokunsal sıvı cam tepkisi */
    button:active,
    #header-plus-btn:active,
    #header-manage-plus-btn:active {
      transform: scale(0.968) !important;
      filter: brightness(1.04);
      box-shadow:
        0 1px 6px -2px rgba(0, 0, 0, 0.08),
        inset 0 1px 1.5px rgba(255, 255, 255, 0.72) !important;
    }

    .dark button:active,
    .dark #header-plus-btn:active,
    .dark #header-manage-plus-btn:active {
      box-shadow:
        0 1px 6px -2px rgba(0, 0, 0, 0.36),
        inset 0 1px 1.5px rgba(255, 255, 255, 0.28) !important;
    }

    /* Yarı saydam katmanlı cam buton yüzeyleri */
    button.bg-amber-500,
    button.bg-amber-500:hover {
      background: linear-gradient(180deg, rgba(var(--accent-rgb), 0.88) 0%, var(--accent-hover) 100%) !important;
      color: var(--accent-contrast) !important;
    }

    button.bg-white,
    .dark button.dark\:bg-white {
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.64) 0%, rgba(255, 255, 255, 0.48) 100%) !important;
    }

    .dark button.bg-zinc-900,
    .dark button.dark\:bg-zinc-800 {
      background: linear-gradient(180deg, rgba(45, 45, 50, 0.48) 0%, rgba(28, 28, 32, 0.38) 100%) !important;
    }

    button.bg-stone-900 {
      background: linear-gradient(180deg, rgba(41, 37, 36, 0.72) 0%, rgba(28, 25, 23, 0.62) 100%) !important;
    }

    /* Profili Düzenle ve küçük cam butonlar */
    button.bg-stone-100 {
      background: linear-gradient(180deg, rgba(255, 255, 255, 0.68) 0%, rgba(245, 245, 244, 0.46) 100%) !important;
      backdrop-filter: blur(24px) saturate(190%) !important;
      -webkit-backdrop-filter: blur(24px) saturate(190%) !important;
      border: 0.75px solid rgba(255, 255, 255, 0.72) !important;
      box-shadow:
        0 3px 10px -3px rgba(0, 0, 0, 0.06),
        inset 0 1px 0.5px rgba(255, 255, 255, 0.85) !important;
    }

    .dark button.bg-stone-100,
    .dark button.dark\:bg-zinc-800 {
      background: linear-gradient(180deg, rgba(63, 63, 70, 0.45) 0%, rgba(39, 39, 42, 0.35) 100%) !important;
      border: 0.75px solid rgba(255, 255, 255, 0.2) !important;
    }

    button.bg-amber-100 {
      background: linear-gradient(180deg, var(--accent-soft) 0%, rgba(var(--accent-rgb), 0.24) 100%) !important;
    }

    /* Alt Navigasyon Çubuğu — Tek Parça Bütünleşik Liquid Glass Kapsül */
    #app-nav {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      background: transparent !important;
      backdrop-filter: none !important;
      -webkit-backdrop-filter: none !important;
      border-top: none !important;
      box-shadow: none !important;
      padding-left: 1rem;
      padding-right: 1rem;
      padding-top: 0.35rem;
      pointer-events: none;
    }

    #nav-pill-container {
      pointer-events: auto;
      position: relative;
      background: linear-gradient(
        180deg,
        rgba(255, 255, 255, 0.38) 0%,
        rgba(248, 247, 245, 0.24) 100%
      );
      backdrop-filter: blur(28px) saturate(210%);
      -webkit-backdrop-filter: blur(28px) saturate(210%);
      border: 0.75px solid rgba(255, 255, 255, 0.75);
      box-shadow:
        0 10px 28px -6px rgba(0, 0, 0, 0.12),
        0 2px 6px -1px rgba(0, 0, 0, 0.05),
        inset 0 1px 0.75px rgba(255, 255, 255, 0.9),
        inset 0 -0.75px 0.5px rgba(255, 255, 255, 0.25);
      touch-action: pan-y;
    }

    .dark #nav-pill-container {
      background: linear-gradient(
        180deg,
        rgba(28, 28, 32, 0.42) 0%,
        rgba(16, 16, 20, 0.28) 100%
      );
      border: 0.75px solid rgba(255, 255, 255, 0.18);
      box-shadow:
        0 12px 32px -6px rgba(0, 0, 0, 0.52),
        inset 0 1px 0.75px rgba(255, 255, 255, 0.22),
        inset 0 -0.75px 0.5px rgba(255, 255, 255, 0.06);
    }

    /* Tek parça kapsül içindeki butonların ayrı cam kutularını kaldır */
    #app-nav button {
      margin: 0 !important;
      border-radius: 1.5rem !important;
      background: transparent !important;
      backdrop-filter: none !important;
      -webkit-backdrop-filter: none !important;
      border: none !important;
      box-shadow: none !important;
      position: relative;
      z-index: 2;
    }

    #app-nav button::before {
      display: none !important;
    }

    /* Kayan Sıvı Cam Seçim Göstergesi */
    #nav-active-pill {
      position: absolute;
      top: 4px;
      bottom: 4px;
      left: 4px;
      width: calc(20% - 1.6px);
      border-radius: 1.4rem;
      background: radial-gradient(
        115% 100% at 50% 0%,
        rgba(var(--accent-rgb), 0.34) 0%,
        rgba(var(--accent-rgb), 0.2) 55%,
        rgba(var(--accent-rgb), 0.12) 100%
      );
      border: 0.75px solid rgba(var(--accent-rgb), 0.55);
      box-shadow:
        0 4px 14px -3px rgba(var(--accent-rgb), 0.28),
        inset 0 1px 0.75px rgba(255, 255, 255, 0.85),
        inset 0 -1px 2px rgba(var(--accent-rgb), 0.22);
      transition: transform 0.34s cubic-bezier(0.22, 1, 0.36, 1);
      pointer-events: none;
      z-index: 1;
    }

    /* Sesli Keşfet Animasyonlu Ses Dalgaları */
    @keyframes audioWavePulse {
      0%, 100% { height: 6px; opacity: 0.55; }
      50% { height: 22px; opacity: 1; }
    }
    .audio-wave-bar {
      width: 3.5px;
      height: 8px;
      border-radius: 9999px;
      background: #fbbf24;
      transition: height 0.2s ease, opacity 0.2s ease;
    }
    .audio-wave-active .audio-wave-bar:nth-child(1) { animation: audioWavePulse 0.9s infinite ease-in-out 0.0s; }
    .audio-wave-active .audio-wave-bar:nth-child(2) { animation: audioWavePulse 0.75s infinite ease-in-out 0.15s; }
    .audio-wave-active .audio-wave-bar:nth-child(3) { animation: audioWavePulse 1.05s infinite ease-in-out 0.3s; }
    .audio-wave-active .audio-wave-bar:nth-child(4) { animation: audioWavePulse 0.8s infinite ease-in-out 0.1s; }
    .audio-wave-active .audio-wave-bar:nth-child(5) { animation: audioWavePulse 0.95s infinite ease-in-out 0.25s; }
    .audio-wave-active .audio-wave-bar:nth-child(6) { animation: audioWavePulse 0.7s infinite ease-in-out 0.35s; }
    .audio-wave-active .audio-wave-bar:nth-child(7) { animation: audioWavePulse 0.88s infinite ease-in-out 0.05s; }

    .dark [id^="note-menu-"] button {
      background-color: rgba(136, 19, 55, 0.18);
    }
  </style>
</head>
<body class="bg-stone-50 dark:bg-zinc-950 text-stone-900 dark:text-stone-100 font-sans antialiased h-full flex flex-col justify-between selection:bg-amber-500 selection:text-white transition-colors duration-200">

  <!-- ÜST BİLDİRİM (TOAST) -->
  <div id="plus-toast" class="fixed top-4 left-1/2 -translate-x-1/2 z-[70] w-[92%] max-w-md hidden transition-all duration-300">
    <div id="plus-toast-box" class="bg-zinc-900 dark:bg-white text-white dark:text-zinc-900 px-4 py-3.5 rounded-2xl shadow-2xl border border-zinc-700/50 dark:border-stone-200 flex items-center gap-3">
      <div id="toast-icon-container" class="shrink-0">
        <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M3 8l4 9h10l4-9-5 4-4-6-4 6-5-4z" />
          <line x1="7" y1="20" x2="17" y2="20" stroke-width="2.6" />
        </svg>
      </div>
      <p id="plus-toast-text" class="text-xs font-extrabold leading-snug">Artık bir Plus üyesisin! Ücretsiz deneme sınırlı süre içerisindedir.</p>
    </div>
  </div>

  <!-- HEADER (Gizli başlar, profil oluşturulunca görünür) -->
  <header id="app-header" class="hidden sticky top-0 z-40 bg-stone-50/90 dark:bg-zinc-950/90 backdrop-blur-md border-b border-stone-200/60 dark:border-zinc-800/80 px-3 py-2.5">
    <div class="max-w-md mx-auto flex items-center justify-end gap-1.5">
      <!-- Sol/Orta Kısım: Emoji ile Tahmin -->
      <button type="button" id="header-emoji-guess-btn" onclick="openEmojiGuessModal(event)" class="bg-white dark:bg-zinc-900 text-stone-900 dark:text-white rounded-xl px-2.5 py-2 flex items-center gap-1.5 shadow-sm cursor-pointer active:scale-95 transition-transform shrink-0">
        <span class="text-sm leading-none" aria-hidden="true">🧩</span>
        <span class="text-[11px] font-extrabold tracking-tight whitespace-nowrap">Emoji ile Tahmin</span>
      </button>

      <!-- Sağ Kısım: Plus ve Tema -->
      <div class="flex items-center gap-1.5 shrink-0">
        <div id="header-plus-btn" onclick="openPlusModal(event)" class="bg-gradient-to-r from-[#ef4444] via-[#f97316] to-[#fb923c] rounded-xl px-2.5 py-1.5 flex items-center gap-2 shadow-sm cursor-pointer active:scale-95 transition-transform">
          <svg class="w-6 h-6 text-white shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M2 7l4.5 9h11L22 7l-5.5 4.5L12 5l-4.5 6.5L2 7z" />
            <line x1="6" y1="19" x2="18" y2="19" stroke-width="2.5" />
          </svg>
          <div class="text-white text-center leading-tight">
            <div class="text-[10px] font-extrabold tracking-tight">Plus’ı ücretsiz dene!</div>
            <div class="text-[7px] font-medium opacity-95">(Kart bilgilerini vermeden)</div>
          </div>
        </div>
        <div id="header-manage-plus-btn" onclick="openManagePlusModal(event)" class="hidden bg-gradient-to-r from-[#ef4444] via-[#f97316] to-[#fb923c] rounded-xl px-3 py-2 flex items-center gap-2 shadow-sm cursor-pointer active:scale-95 transition-transform">
          <svg class="w-5 h-5 text-white shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M2 7l4.5 9h11L22 7l-5.5 4.5L12 5l-4.5 6.5L2 7z" />
            <line x1="6" y1="19" x2="18" y2="19" stroke-width="2.5" />
          </svg>
          <span class="text-white text-xs font-extrabold tracking-tight">Plus’ı yönet</span>
        </div>
        <button type="button" onclick="toggleTheme()" class="p-2 rounded-xl text-stone-600 dark:text-stone-300 hover:bg-stone-200/50 dark:hover:bg-zinc-800 transition-colors shrink-0" aria-label="Tema Değiştir">
          <i data-lucide="sun" class="w-5 h-5 hidden dark:block"></i>
          <i data-lucide="moon" class="w-5 h-5 block dark:hidden"></i>
        </button>
      </div>
    </div>
  </header>

  <!-- ANA EKRAN -->
  <main id="app-viewport" class="flex-1 max-w-md w-full mx-auto p-4 pb-28 overflow-y-auto">

    <!-- İLK EKRAN: SIFIR PROFİL OLUŞTURMA -->
    <section id="screen-setup" class="space-y-6 py-6">
      <div class="text-center space-y-3">
        <div class="w-20 h-20 rounded-3xl bg-[#F4C427] overflow-hidden flex items-center justify-center mx-auto shadow-xl shadow-amber-500/30 animate-pulse-subtle">
          <svg viewBox="0 0 200 200" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg" aria-label="KİM BULDU? Maskotu">
            <!-- Sarı Zemin -->
            <rect width="200" height="200" fill="#F4C427"/>
            <!-- Sol Kaş -->
            <path d="M21 57 C25 43, 39 36, 51 39 C56 41, 56 48, 50 50 C40 52, 30 55, 24 60 C22 61, 20 59, 21 57 Z" fill="#A96917"/>
            <!-- Sağ Kaş -->
            <path d="M179 57 C175 43, 161 36, 149 39 C144 41, 144 48, 150 50 C160 52, 170 55, 176 60 C178 61, 180 59, 179 57 Z" fill="#A96917"/>
            <!-- Sol Göz Üst Gölge / Kirpik Çizgisi -->
            <ellipse cx="37" cy="100" rx="25" ry="27" fill="#7D4912"/>
            <!-- Sol Göz Akı -->
            <ellipse cx="37" cy="103" rx="25" ry="25" fill="#F9F7F1"/>
            <!-- Sol Göz Bebeği -->
            <ellipse cx="45" cy="104" rx="16.5" ry="22.5" fill="#3B2312"/>
            <!-- Sol Göz Parıltısı -->
            <circle cx="51" cy="93" r="4.8" fill="#FFFFFF"/>
            <!-- Sağ Göz Üst Gölge / Kirpik Çizgisi -->
            <ellipse cx="163" cy="100" rx="25" ry="27" fill="#7D4912"/>
            <!-- Sağ Göz Akı -->
            <ellipse cx="163" cy="103" rx="25" ry="25" fill="#F9F7F1"/>
            <!-- Sağ Göz Bebeği -->
            <ellipse cx="155" cy="104" rx="16.5" ry="22.5" fill="#3B2312"/>
            <!-- Sağ Göz Parıltısı -->
            <circle cx="149" cy="93" r="4.8" fill="#FFFFFF"/>
            <!-- Gaga Alt Dudak -->
            <path d="M56 151 C74 174, 126 174, 144 151 C124 143, 76 143, 56 151 Z" fill="#E36518"/>
            <!-- Gaga Üst Kısmı -->
            <path d="M100 112 C116 112, 126 125, 138 131 C146 135, 156 136, 156 144 C156 151, 145 154, 133 153 C119 151, 111 146, 100 146 C89 146, 81 151, 67 153 C55 154, 44 151, 44 144 C44 136, 54 135, 62 131 C74 125, 84 112, 100 112 Z" fill="#F4841F"/>
            <!-- Gaga Burun Delikleri -->
            <ellipse cx="88" cy="129" rx="2.6" ry="4.2" transform="rotate(28 88 129)" fill="#CE6114"/>
            <ellipse cx="112" cy="129" rx="2.6" ry="4.2" transform="rotate(-28 112 129)" fill="#CE6114"/>
          </svg>
        </div>
        <h2 class="text-2xl font-black text-stone-900 dark:text-white tracking-tight">KİM BULDU?</h2>
        <p class="text-xs text-amber-600 dark:text-amber-400 font-semibold uppercase tracking-widest">Her şeyin bir hikâyesi vardır.</p>
        <p class="text-xs text-stone-500 dark:text-zinc-400 max-w-xs mx-auto">Keşfetmeye başlamak için profili oluştur.</p>
      </div>

      <div class="bg-white dark:bg-zinc-900 rounded-3xl p-6 shadow-xl border border-stone-100 dark:border-zinc-800 space-y-4">
        <div class="flex flex-col items-center gap-2 pb-1">
          <div id="setup-avatar-preview" class="w-20 h-20 rounded-full bg-[#cccccc] flex items-center justify-center shadow-md ring-2 ring-amber-500/50 overflow-hidden">
            <svg viewBox="0 0 100 100" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Varsayılan Profil Silüeti">
              <circle cx="50" cy="50" r="50" fill="#cccccc"/>
              <circle cx="50" cy="37" r="15.5" fill="#969696"/>
              <path d="M20 96 C22 67, 78 67, 80 96 Z" fill="#969696"/>
            </svg>
          </div>
          <button type="button" onclick="openSetupAvatarPickerModal()" class="px-4 py-1.5 rounded-xl bg-amber-100 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300 font-bold text-xs flex items-center gap-1.5 shadow-xs active:scale-95 transition-transform">
            <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
            Avatar Seç
          </button>
        </div>

        <div>
          <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">Hesabına bir ad ver!</label>
          <div class="relative">
            <i data-lucide="user" class="w-4 h-4 absolute left-3 top-3 text-stone-400"></i>
            <input type="text" id="setup-name" oninput="validateNameLimit('setup-name', 'setup-name-error')" placeholder="" class="w-full pl-9 pr-4 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
          <p id="setup-name-error" class="hidden mt-1.5 text-xs font-bold text-rose-600 dark:text-rose-400 flex items-center gap-1">
            <i data-lucide="alert-circle" class="w-3.5 h-3.5 shrink-0"></i>
            <span>Lütfen harf sınırını aşmayınız.</span>
          </p>
        </div>

        <div>
          <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">E-Posta Adresi</label>
          <div class="relative">
            <i data-lucide="mail" class="w-4 h-4 absolute left-3 top-3 text-stone-400"></i>
            <input type="email" id="setup-email" placeholder="" class="w-full pl-9 pr-4 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">Güvenlik için bir şifre belirle</label>
          <div class="relative flex items-center">
            <i data-lucide="lock" class="w-4 h-4 absolute left-3 text-stone-400 pointer-events-none"></i>
            <input type="password" id="setup-pass" placeholder="" class="w-full pl-9 pr-11 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
            <button type="button" id="toggle-setup-pass-btn" onclick="togglePasswordVisibility('setup-pass', 'toggle-setup-pass-btn')" aria-label="Şifreyi Göster" class="absolute right-2 p-1.5 rounded-lg text-stone-400 hover:text-stone-700 dark:hover:text-stone-200 transition-colors">
              <i data-lucide="eye-off" class="w-4 h-4" data-eye-icon="closed"></i>
              <i data-lucide="eye" class="w-4 h-4 hidden" data-eye-icon="open"></i>
            </button>
          </div>
        </div>

        <button type="button" onclick="createProfile(event)" class="w-full py-3.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow-lg shadow-amber-500/30 active:scale-95 transition-transform flex items-center justify-center gap-2">
          Profil Oluştur ve Keşfe Başla
        </button>
      </div>
    </section>

    <!-- 1. KEŞFET SEKMESİ -->
    <section id="tab-discover" class="hidden space-y-6">
      <div id="discover-welcome-banner" class="w-full overflow-hidden bg-transparent welcome-rise-reveal">
        <img id="discover-welcome-img" src="data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%201200%20360%27%3E%3Ctext%20x%3D%2736%27%20y%3D%27225%27%20text-anchor%3D%27start%27%20font-family%3D%27Times%20New%20Roman%2C%20Georgia%2C%20serif%27%20font-size%3D%27128%27%20fill%3D%27%23000000%27%3EHo%C5%9F%20geldin%20%C4%B0sim%3C%2Ftext%3E%3C%2Fsvg%3E" alt="Hoş geldin" class="w-full h-auto block object-contain select-none pointer-events-none" />
      </div>

      <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-amber-500 to-amber-600 p-6 text-white shadow-xl shadow-amber-500/20">
        <div class="relative z-10 space-y-3">
          <div class="w-10 h-10 rounded-2xl bg-white/20 backdrop-blur-md flex items-center justify-center">
            <i data-lucide="camera" class="w-6 h-6 text-white"></i>
          </div>
          <h3 class="text-xl font-black leading-tight">Etrafındaki bir şeyi göster</h3>
          <p class="text-xs text-amber-100 max-w-[220px]">Kameranı kullanarak nesnenin ne olduğunu ve kim tarafından bulunduğunu hemen keşfet.</p>
          <button type="button" onclick="openCameraModal(event)" class="mt-2 inline-flex items-center justify-center gap-2 px-5 py-3 rounded-xl bg-white text-amber-700 font-bold text-sm shadow-md active:scale-95 transition-transform">
            <i data-lucide="aperture" class="w-4 h-4"></i>
            Kamerayı Aç
          </button>
        </div>
        <div class="absolute -right-8 -bottom-8 w-40 h-40 rounded-full bg-white/10 blur-xl"></div>
      </div>

      <div class="space-y-3">
        <div class="flex items-center justify-between">
          <h4 class="text-xs font-bold text-stone-500 dark:text-zinc-400 uppercase tracking-wider">Bugün ne icat edildi?</h4>
          <span id="daily-date-badge" class="text-[10px] font-semibold bg-amber-100 dark:bg-amber-900/40 text-amber-700 dark:text-amber-400 px-2 py-0.5 rounded-md">Tarihte Bugün</span>
        </div>
        
        <div id="daily-invention-container"></div>
      </div>

      <div class="rounded-2xl bg-stone-200/50 dark:bg-zinc-900 border border-stone-200 dark:border-zinc-800 p-4 flex items-center justify-between">
        <div class="space-y-0.5">
          <h5 class="text-xs font-bold text-stone-800 dark:text-stone-200">Merakını Canlı Tut</h5>
          <p class="text-[11px] text-stone-500 dark:text-zinc-400">Rastgele bir buluş öğren</p>
        </div>
        <button type="button" onclick="randomDiscover()" class="px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-xs shadow-md active:scale-95 transition-transform flex items-center gap-1.5">
          <i data-lucide="sparkles" class="w-3.5 h-3.5"></i>
          Bana Bir Şey Öğret
        </button>
      </div>

      <div class="space-y-3">
        <h4 class="text-xs font-bold text-stone-500 dark:text-zinc-400 uppercase tracking-wider">İcatlar</h4>
        <div id="popular-list" class="grid grid-cols-2 gap-3"></div>
      </div>
    </section>

    <!-- 2. SESLİ KEŞFET (REELS TARZI DİKEY KAYDIRMALI SES ODAKLI KEŞİF) -->
    <section id="tab-audioreels" class="hidden -mx-4 -mt-4 -mb-28 h-[100dvh] relative overflow-hidden bg-zinc-950 select-none">
      <div id="audioreels-stage" class="relative w-full h-full overflow-hidden touch-none"></div>
    </section>

    <!-- 3. CRUMBY SEKMESİ -->
    <section id="tab-search" class="hidden -mx-4 -mt-4 -mb-28 h-[100dvh] flex flex-col bg-white dark:bg-zinc-950 text-stone-950 dark:text-white select-none relative">
      <!-- Crumby Üst Başlık ve İkonu -->
      <div class="px-4 pt-3 pb-3 border-b border-stone-950/80 dark:border-zinc-800 flex items-center justify-between gap-3 shrink-0 bg-white dark:bg-zinc-950">
        <div class="flex items-center gap-3 min-w-0">
          <div class="w-14 h-14 rounded-full border-2 border-stone-950 dark:border-white flex items-center justify-center shrink-0 bg-white overflow-hidden p-0.5">
            <svg viewBox="0 0 200 200" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Crumby Profil Fotoğrafı">
              <defs>
                <radialGradient id="crumbyCookieGrad" cx="42%" cy="32%" r="68%">
                  <stop offset="0%" stop-color="#e3882c"/>
                  <stop offset="55%" stop-color="#c96b18"/>
                  <stop offset="100%" stop-color="#9e4d0c"/>
                </radialGradient>
                <radialGradient id="crumbyBowGrad" cx="40%" cy="35%" r="65%">
                  <stop offset="0%" stop-color="#ff4b3e"/>
                  <stop offset="65%" stop-color="#dc2626"/>
                  <stop offset="100%" stop-color="#991b1b"/>
                </radialGradient>
                <radialGradient id="crumbyBtnGrad" cx="35%" cy="30%" r="65%">
                  <stop offset="0%" stop-color="#4ade80"/>
                  <stop offset="60%" stop-color="#16a34a"/>
                  <stop offset="100%" stop-color="#14532d"/>
                </radialGradient>
                <filter id="crumbySoftShadow" x="-15%" y="-15%" width="130%" height="130%">
                  <feDropShadow dx="0" dy="2" stdDeviation="2" flood-color="#451a03" flood-opacity="0.28"/>
                </filter>
              </defs>

              <!-- Beyaz Arka Plan -->
              <rect width="200" height="200" fill="#ffffff"/>

              <!-- Zencefilli Kurabiye Gövdesi -->
              <g filter="url(#crumbySoftShadow)">
                <path d="M 73 83 C 54 78, 52 44, 72 26 C 88 12, 112 12, 128 26 C 148 44, 146 78, 127 83 C 149 87, 168 94, 168 108 C 168 121, 149 124, 128 119 L 136 164 C 140 180, 121 187, 111 174 L 100 156 L 89 174 C 79 187, 60 180, 64 164 L 72 119 C 51 124, 32 121, 32 108 C 32 94, 51 87, 73 83 Z" fill="url(#crumbyCookieGrad)" stroke="#8c4108" stroke-width="2"/>
              </g>

              <!-- Kurabiye Doku Noktaları -->
              <g fill="#7c3606" opacity="0.24">
                <circle cx="86" cy="27" r="1.2"/><circle cx="114" cy="28" r="1.1"/><circle cx="100" cy="22" r="1.3"/>
                <circle cx="67" cy="54" r="1.1"/><circle cx="133" cy="55" r="1.2"/><circle cx="52" cy="103" r="1.3"/>
                <circle cx="148" cy="102" r="1.2"/><circle cx="85" cy="128" r="1.3"/><circle cx="115" cy="130" r="1.2"/>
                <circle cx="77" cy="148" r="1.1"/><circle cx="123" cy="147" r="1.2"/>
              </g>

              <!-- Beyaz Krema Kaşlar -->
              <path d="M 75 40 Q 83 34 90 39" fill="none" stroke="#fffdf7" stroke-width="4.5" stroke-linecap="round"/>
              <path d="M 110 39 Q 117 34 125 40" fill="none" stroke="#fffdf7" stroke-width="4.5" stroke-linecap="round"/>

              <!-- Büyük Sevimli Gözler -->
              <g>
                <ellipse cx="81" cy="54" rx="10" ry="11" fill="#ffffff"/>
                <circle cx="82.5" cy="54.5" r="8.2" fill="#2b1407"/>
                <circle cx="79.5" cy="50.5" r="3.1" fill="#ffffff"/>
                <circle cx="85.5" cy="58" r="1.4" fill="#ffffff" opacity="0.85"/>

                <ellipse cx="119" cy="54" rx="10" ry="11" fill="#ffffff"/>
                <circle cx="117.5" cy="54.5" r="8.2" fill="#2b1407"/>
                <circle cx="114.5" cy="50.5" r="3.1" fill="#ffffff"/>
                <circle cx="120.5" cy="58" r="1.4" fill="#ffffff" opacity="0.85"/>
              </g>

              <!-- Pembe Yanaklar -->
              <ellipse cx="73" cy="67" rx="7.5" ry="5" fill="#f87171" opacity="0.72"/>
              <ellipse cx="127" cy="67" rx="7.5" ry="5" fill="#f87171" opacity="0.72"/>

              <!-- Gülen Ağız -->
              <path d="M 91 63 Q 100 66 109 63 C 109 74, 91 74, 91 63 Z" fill="#451a03"/>
              <path d="M 94 69 Q 100 66 106 69 C 104 73, 96 73, 94 69 Z" fill="#fb7185"/>

              <!-- Kol ve Bacaklarda Dalgalı Beyaz Krema Süslemeleri -->
              <path d="M 48 93 Q 53 97 49 102 Q 45 107 50 112 Q 54 116 49 120" fill="none" stroke="#fffdf7" stroke-width="4.4" stroke-linecap="round"/>
              <path d="M 152 93 Q 147 97 151 102 Q 155 107 150 112 Q 146 116 151 120" fill="none" stroke="#fffdf7" stroke-width="4.4" stroke-linecap="round"/>
              <path d="M 65 162 Q 70 158 75 162 Q 80 166 85 162 Q 90 158 94 161" fill="none" stroke="#fffdf7" stroke-width="4.4" stroke-linecap="round"/>
              <path d="M 106 161 Q 110 158 115 162 Q 120 166 125 162 Q 130 158 135 162" fill="none" stroke="#fffdf7" stroke-width="4.4" stroke-linecap="round"/>

              <!-- Kırmızı Papyon -->
              <g filter="url(#crumbySoftShadow)">
                <path d="M 96 86 L 83 80 C 79 79, 78 95, 83 94 L 96 89 Z" fill="url(#crumbyBowGrad)"/>
                <path d="M 104 86 L 117 80 C 121 79, 122 95, 117 94 L 104 89 Z" fill="url(#crumbyBowGrad)"/>
                <rect x="94.5" y="82.5" width="11" height="10" rx="4" fill="#ef4444"/>
              </g>

              <!-- İki Adet Yeşil Şeker Düğme -->
              <circle cx="100" cy="106" r="6" fill="url(#crumbyBtnGrad)"/>
              <circle cx="98.2" cy="104.2" r="1.7" fill="#bbf7d0" opacity="0.8"/>
              <circle cx="100" cy="124" r="6" fill="url(#crumbyBtnGrad)"/>
              <circle cx="98.2" cy="122.2" r="1.7" fill="#bbf7d0" opacity="0.8"/>
            </svg>
          </div>
          <div class="min-w-0">
            <div class="flex items-center gap-1.5">
              <h2 class="text-2xl font-black tracking-tight text-stone-950 dark:text-white leading-none">Crumby</h2>
              <img src="data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20120%20120%27%3E%3Cpolygon%20points%3D%2760%2C4%2073%2C16%2091%2C13%2096%2C30%20112%2C37%20107%2C54%20116%2C69%20102%2C81%20102%2C99%2084%2C101%2074%2C116%2060%2C107%2046%2C116%2036%2C101%2018%2C99%2018%2C81%204%2C69%2013%2C54%208%2C37%2024%2C30%2029%2C13%2047%2C16%27%20fill%3D%27%230019BD%27%20stroke%3D%27%230019BD%27%20stroke-width%3D%276%27%20stroke-linejoin%3D%27round%27%2F%3E%3Cpath%20d%3D%27M36%2062%20L52%2078%20L85%2044%27%20fill%3D%27none%27%20stroke%3D%27%23FFFFFF%27%20stroke-width%3D%2712%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%2F%3E%3C%2Fsvg%3E" alt="Doğrulanmış Crumby" class="w-5 h-5 object-contain shrink-0 select-none pointer-events-none" />
            </div>
            <p class="text-xs font-medium text-stone-800 dark:text-zinc-300 mt-1 truncate">Kim Buldu’nun yapay zeka aracı.</p>
          </div>
        </div>

        <button
          type="button"
          id="crumby-history-menu-btn"
          onclick="toggleCrumbySessionsPanel(event)"
          aria-label="Eski Sohbetler ve Yeni Sohbet"
          class="w-10 h-10 rounded-2xl bg-stone-100 dark:bg-zinc-800 text-stone-950 dark:text-white flex items-center justify-center text-xl font-black leading-none shrink-0 active:scale-95 transition-transform"
        >
          =
        </button>
      </div>

      <!-- Eski Sohbetler Geçmişi ve Yeni Sohbet Paneli -->
      <div id="crumby-sessions-panel" class="hidden absolute inset-x-0 top-[77px] bottom-24 z-30 bg-white/95 dark:bg-zinc-950/95 backdrop-blur-xl flex flex-col border-t border-stone-200 dark:border-zinc-800">
        <div class="px-4 py-3 border-b border-stone-200/80 dark:border-zinc-800 flex items-center justify-between gap-2 shrink-0">
          <div class="flex items-center gap-2">
            <i data-lucide="messages-square" class="w-4 h-4 text-amber-500"></i>
            <h3 class="text-sm font-black text-stone-950 dark:text-white">Eski Sohbetler</h3>
          </div>
          <div class="flex items-center gap-2">
            <button
              type="button"
              onclick="createNewCrumbySession()"
              class="px-3 py-1.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white text-xs font-extrabold flex items-center gap-1 shadow-xs active:scale-95 transition-transform"
            >
              <i data-lucide="plus" class="w-3.5 h-3.5"></i>
              <span>Yeni Sohbet</span>
            </button>
            <button
              type="button"
              onclick="closeCrumbySessionsPanel()"
              aria-label="Geçmişi Kapat"
              class="p-1.5 rounded-xl bg-stone-100 dark:bg-zinc-800 text-stone-700 dark:text-stone-200"
            >
              <i data-lucide="x" class="w-4 h-4"></i>
            </button>
          </div>
        </div>

        <div id="crumby-sessions-list" class="flex-1 overflow-y-auto px-4 py-3 space-y-2"></div>
      </div>

      <!-- Crumby Sohbet Akışı -->
      <div id="crumby-chat-messages" class="flex-1 overflow-y-auto px-4 py-4 space-y-3"></div>

      <!-- Crumby Uyarı Metni ve Mesaj Kutusu (Alt navigasyon kapsülünün üst satırında) -->
      <div class="px-4 pt-2 pb-24 bg-white dark:bg-zinc-950 shrink-0 space-y-2 relative z-20">
        <p class="text-[11px] font-bold text-stone-950 dark:text-zinc-200 text-center leading-tight">
          Crumby bir yapay zeka aracıdır. Hata yapabilir. Sonuçları doğrulayınız.
        </p>
        <div class="flex items-center gap-2 rounded-full bg-[#c4ccd4] dark:bg-zinc-800 border-2 border-stone-950 dark:border-zinc-500 px-4 py-2.5 shadow-xs">
          <input
            type="text"
            id="crumby-chat-input"
            onkeydown="if(event.key==='Enter'){event.preventDefault();sendCrumbyMessage();}"
            placeholder="Crumby’ye mesaj yaz..."
            class="flex-1 bg-transparent text-sm font-medium text-stone-950 dark:text-white placeholder:text-white/95 dark:placeholder:text-zinc-400 focus:outline-none select-text"
          />
          <button
            type="button"
            id="crumby-send-btn"
            onclick="sendCrumbyMessage()"
            aria-label="Mesaj Gönder"
            class="w-8 h-8 rounded-full bg-stone-950 dark:bg-white text-white dark:text-stone-950 flex items-center justify-center shrink-0 active:scale-95 transition-transform"
          >
            <i data-lucide="arrow-up" class="w-4 h-4"></i>
          </button>
        </div>
      </div>
    </section>

    <!-- 3. TAHMİN (QUIZ) SEKMESİ -->
    <section id="tab-quiz" class="hidden space-y-6">
      <div class="space-y-1">
        <h3 class="text-xl font-black text-stone-900 dark:text-white">Buluş Bilgi Yarışması</h3>
        <p class="text-xs text-stone-500 dark:text-zinc-400">Bakalım ne kadar biliyorsun?</p>
      </div>

      <div id="quiz-card" class="bg-white dark:bg-zinc-900 rounded-3xl p-6 shadow-xl border border-stone-100 dark:border-zinc-800 space-y-6">
        <div class="flex items-center justify-between text-xs font-bold text-amber-600 dark:text-amber-400">
          <div class="flex items-center gap-2.5">
            <span id="quiz-progress-text">Soru 1 / 3</span>
            <span id="quiz-hearts-badge" class="inline-flex items-center gap-1 text-stone-950 dark:text-white font-black text-sm leading-none select-none">
              <span class="text-[#ff2a2a] text-base leading-none">♥</span>
              <span id="quiz-hearts-count">4</span>
            </span>
          </div>
          <span id="quiz-score-live" class="bg-amber-100 dark:bg-amber-900/50 px-2.5 py-1 rounded-full">Skor: 0</span>
        </div>

        <h4 id="quiz-question" class="text-base font-extrabold text-stone-900 dark:text-white leading-snug">...</h4>

        <div id="quiz-options" class="space-y-2.5"></div>

        <div id="quiz-feedback" class="hidden p-3 rounded-xl text-xs font-semibold"></div>
      </div>
    </section>

    <!-- 4. PROFİL SEKMESİ -->
    <section id="tab-profile" class="hidden space-y-6">
      <div class="bg-white dark:bg-zinc-900 rounded-3xl p-6 shadow-xl border border-stone-100 dark:border-zinc-800 space-y-4">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-4">
            <div id="profile-avatar-wrapper" class="w-14 h-14 rounded-full bg-amber-500 text-white font-black text-2xl flex items-center justify-center shadow-lg shadow-amber-500/30 overflow-hidden shrink-0">
              <span id="profile-avatar">?</span>
            </div>
            <div>
              <div class="flex items-center gap-1.5">
                <h3 id="profile-display-name" class="font-black text-lg text-stone-900 dark:text-white">-</h3>
                <img id="profile-verified-badge" src="data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20120%20120%27%3E%3Cpolygon%20points%3D%2760%2C4%2073%2C16%2091%2C13%2096%2C30%20112%2C37%20107%2C54%20116%2C69%20102%2C81%20102%2C99%2084%2C101%2074%2C116%2060%2C107%2046%2C116%2036%2C101%2018%2C99%2018%2C81%204%2C69%2013%2C54%208%2C37%2024%2C30%2029%2C13%2047%2C16%27%20fill%3D%27%230019BD%27%20stroke%3D%27%230019BD%27%20stroke-width%3D%276%27%20stroke-linejoin%3D%27round%27%2F%3E%3Cpath%20d%3D%27M36%2062%20L52%2078%20L85%2044%27%20fill%3D%27none%27%20stroke%3D%27%23FFFFFF%27%20stroke-width%3D%2712%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%2F%3E%3C%2Fsvg%3E" alt="Doğrulanmış Profil" class="w-5 h-5 object-contain hidden shrink-0 select-none pointer-events-none" />
                <svg id="profile-plus-crown" class="w-5 h-5 text-stone-900 dark:text-white hidden shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M3 8l4 9h10l4-9-5 4-4-6-4 6-5-4z" />
                  <line x1="7" y1="20" x2="17" y2="20" stroke-width="2.6" />
                </svg>
              </div>
              <p id="profile-display-email" class="text-xs text-stone-500 dark:text-zinc-400">-</p>
            </div>
          </div>
          <button type="button" onclick="openEditProfileModal(event)" class="px-3 py-2 rounded-xl bg-stone-100 dark:bg-zinc-800 text-stone-700 dark:text-stone-300 font-bold text-xs hover:bg-stone-200 dark:hover:bg-zinc-700 transition-colors flex items-center gap-1.5">
            <i data-lucide="edit-3" class="w-3.5 h-3.5"></i>
            Profili Düzenle
          </button>
        </div>

        <div class="grid grid-cols-3 gap-2 pt-2 border-t border-stone-100 dark:border-zinc-800 text-center">
          <div class="p-2">
            <span id="stat-discoveries" class="block text-xl font-black text-amber-500">0</span>
            <span class="text-[10px] font-bold text-stone-400 uppercase">Kaydedilen</span>
          </div>
          <div class="p-2 border-x border-stone-100 dark:border-zinc-800">
            <span id="stat-quizzes" class="block text-xl font-black text-amber-500">0</span>
            <span class="text-[10px] font-bold text-stone-400 uppercase">Quiz</span>
          </div>
          <div class="p-2">
            <span id="stat-streak" class="block text-xl font-black text-amber-500">0</span>
            <span class="text-[10px] font-bold text-stone-400 uppercase">Gün Seri</span>
          </div>
        </div>
      </div>

      <!-- Buton ve Vurgu Rengi Özelleştirme (Plus Özel) -->
      <div id="accent-customizer-card" class="bg-white dark:bg-zinc-900 rounded-3xl p-4 shadow-sm border border-stone-200/80 dark:border-zinc-800 space-y-3"></div>

      <!-- İcat Sözlüğü Butonu -->
      <div>
        <button type="button" onclick="openInventionDictionaryModal(event)" class="w-full py-3.5 px-4 rounded-2xl bg-white dark:bg-zinc-900 border border-stone-200/80 dark:border-zinc-800 text-stone-900 dark:text-white font-extrabold text-xs flex items-center justify-between shadow-xs active:scale-[0.99] transition-transform">
          <div class="flex items-center gap-2.5">
            <i data-lucide="book-open" class="w-4 h-4 text-amber-500"></i>
            <span>İcat sözlüğü</span>
          </div>
          <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400"></i>
        </button>
      </div>

      <!-- Ben Bir Mucidim Butonu -->
      <div id="inventor-proof-btn-wrapper">
        <button type="button" onclick="openInventorProofModal(event)" class="w-full py-3.5 px-4 rounded-2xl bg-white dark:bg-zinc-900 border border-stone-200/80 dark:border-zinc-800 text-stone-900 dark:text-white flex items-center justify-between shadow-xs active:scale-[0.99] transition-transform">
          <div class="flex items-center gap-5 text-left">
            <div>
              <span class="block text-xs font-extrabold text-stone-900 dark:text-white leading-tight">Ben bir mucidim</span>
              <span class="block text-[10px] font-medium text-stone-400 dark:text-zinc-500 mt-0.5">Mucit olduğunu kanıtla</span>
            </div>
            <img src="data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20120%20120%27%3E%3Cpolygon%20points%3D%2760%2C4%2073%2C16%2091%2C13%2096%2C30%20112%2C37%20107%2C54%20116%2C69%20102%2C81%20102%2C99%2084%2C101%2074%2C116%2060%2C107%2046%2C116%2036%2C101%2018%2C99%2018%2C81%204%2C69%2013%2C54%208%2C37%2024%2C30%2029%2C13%2047%2C16%27%20fill%3D%27%230019BD%27%20stroke%3D%27%230019BD%27%20stroke-width%3D%276%27%20stroke-linejoin%3D%27round%27%2F%3E%3Cpath%20d%3D%27M36%2062%20L52%2078%20L85%2044%27%20fill%3D%27none%27%20stroke%3D%27%23FFFFFF%27%20stroke-width%3D%2712%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%2F%3E%3C%2Fsvg%3E" alt="Doğrulanmış Mucit" class="w-8 h-8 object-contain shrink-0 select-none pointer-events-none" />
          </div>
          <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400"></i>
        </button>
      </div>

      <!-- Bir İcat Buldum Butonu -->
      <div id="found-invention-btn-wrapper">
        <button type="button" onclick="openFoundInventionProofModal(event)" class="w-full py-3.5 px-4 rounded-2xl bg-white dark:bg-zinc-900 border border-stone-200/80 dark:border-zinc-800 text-stone-900 dark:text-white flex items-center justify-between shadow-xs active:scale-[0.99] transition-transform">
          <div class="flex items-center gap-5 text-left">
            <div>
              <span class="block text-xs font-extrabold text-stone-900 dark:text-white leading-tight">Bir icat buldum</span>
              <span class="block text-[10px] font-medium text-stone-400 dark:text-zinc-500 mt-0.5">Bir icat bulduğunu kanıtla</span>
            </div>
            <img src="data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20120%20120%27%3E%3Cpolygon%20points%3D%2760%2C4%2073%2C16%2091%2C13%2096%2C30%20112%2C37%20107%2C54%20116%2C69%20102%2C81%20102%2C99%2084%2C101%2074%2C116%2060%2C107%2046%2C116%2036%2C101%2018%2C99%2018%2C81%204%2C69%2013%2C54%208%2C37%2024%2C30%2029%2C13%2047%2C16%27%20fill%3D%27%230019BD%27%20stroke%3D%27%230019BD%27%20stroke-width%3D%276%27%20stroke-linejoin%3D%27round%27%2F%3E%3Cpath%20d%3D%27M36%2062%20L52%2078%20L85%2044%27%20fill%3D%27none%27%20stroke%3D%27%23FFFFFF%27%20stroke-width%3D%2712%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%2F%3E%3C%2Fsvg%3E" alt="Doğrulanmış İcat" class="w-8 h-8 object-contain shrink-0 select-none pointer-events-none" />
          </div>
          <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400"></i>
        </button>
      </div>

      <!-- Bugün Öğrendiklerim Kartı -->
      <div onclick="openTodayLearnedModal(event)" class="cursor-pointer bg-white dark:bg-zinc-900 border-2 border-stone-900 dark:border-stone-200 rounded-3xl px-4 py-3 flex items-center gap-3 shadow-sm active:scale-[0.99] transition-transform">
        <svg class="w-11 h-14 shrink-0" viewBox="0 0 64 82" fill="none" xmlns="http://www.w3.org/2000/svg">
          <rect x="7" y="13" width="50" height="65" rx="4" fill="#3B2F23"/>
          <rect x="6" y="11" width="50" height="65" rx="4" fill="#F4F7FC" stroke="#3B2F23" stroke-width="2.2"/>
          <g stroke="#B8C4D4" stroke-width="1.2">
            <line x1="8" y1="22" x2="54" y2="22"/>
            <line x1="8" y1="27" x2="54" y2="27"/>
            <line x1="8" y1="32" x2="54" y2="32"/>
            <line x1="8" y1="37" x2="54" y2="37"/>
            <line x1="8" y1="42" x2="54" y2="42"/>
            <line x1="8" y1="47" x2="54" y2="47"/>
            <line x1="8" y1="52" x2="54" y2="52"/>
            <line x1="8" y1="57" x2="54" y2="57"/>
            <line x1="8" y1="62" x2="54" y2="62"/>
            <line x1="8" y1="67" x2="54" y2="67"/>
            <line x1="8" y1="72" x2="54" y2="72"/>
          </g>
          <g fill="#3B2F23">
            <circle cx="11.5" cy="15.5" r="2"/>
            <circle cx="17" cy="15.5" r="2"/>
            <circle cx="22.5" cy="15.5" r="2"/>
            <circle cx="28" cy="15.5" r="2"/>
            <circle cx="33.5" cy="15.5" r="2"/>
            <circle cx="39" cy="15.5" r="2"/>
            <circle cx="44.5" cy="15.5" r="2"/>
            <circle cx="50" cy="15.5" r="2"/>
          </g>
          <g stroke="#3B2F23" stroke-width="2" stroke-linecap="round">
            <path d="M11 15 C10 6, 13.5 6, 12.5 14"/>
            <path d="M16.5 15 C15.5 6, 19 6, 18 14"/>
            <path d="M22 15 C21 6, 24.5 6, 23.5 14"/>
            <path d="M27.5 15 C26.5 6, 30 6, 29 14"/>
            <path d="M33 15 C32 6, 35.5 6, 34.5 14"/>
            <path d="M38.5 15 C37.5 6, 41 6, 40 14"/>
            <path d="M44 15 C43 6, 46.5 6, 45.5 14"/>
            <path d="M49.5 15 C48.5 6, 52 6, 51 14"/>
          </g>
        </svg>
        <div class="flex-1 text-center pr-6">
          <span class="block text-xl font-black text-stone-950 dark:text-white leading-tight">Bugün<br>öğrendiklerim</span>
        </div>
      </div>

      <div class="space-y-3">
        <h4 class="text-xs font-bold text-stone-500 dark:text-zinc-400 uppercase tracking-wider">Koleksiyonum & Favoriler</h4>
        <div id="collection-list" class="space-y-2"></div>
      </div>

      <!-- İcat İzleme Geçmişi Butonu -->
      <div>
        <button type="button" onclick="openWatchHistoryModal(event)" class="w-full py-3.5 px-4 rounded-2xl bg-white dark:bg-zinc-900 border border-stone-200/80 dark:border-zinc-800 text-stone-900 dark:text-white font-extrabold text-xs flex items-center justify-between shadow-xs active:scale-[0.99] transition-transform">
          <div class="flex items-center gap-2.5">
            <i data-lucide="history" class="w-4 h-4 text-amber-500"></i>
            <span>İcat izleme geçmişi</span>
          </div>
          <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400"></i>
        </button>
      </div>

      <div class="space-y-3">
        <h4 class="text-xs font-bold text-stone-500 dark:text-zinc-400 uppercase tracking-wider">Başarı Rozetleri</h4>
        <div class="grid grid-cols-3 gap-3">
          <div id="badge-first" class="bg-white dark:bg-zinc-900 p-3 rounded-2xl border border-stone-100 dark:border-zinc-800 text-center space-y-1 opacity-60">
            <div class="w-10 h-10 rounded-full bg-stone-100 dark:bg-zinc-800 text-stone-400 mx-auto flex items-center justify-center">
              <i data-lucide="compass" class="w-5 h-5"></i>
            </div>
            <p class="text-xs font-extrabold text-stone-800 dark:text-stone-200">İlk Kayıt</p>
            <span id="badge-first-tag" class="text-[9px] font-semibold text-stone-400">Kilitli</span>
          </div>
          <div id="badge-quiz" class="bg-white dark:bg-zinc-900 p-3 rounded-2xl border border-stone-100 dark:border-zinc-800 text-center space-y-1 opacity-60">
            <div class="w-10 h-10 rounded-full bg-stone-100 dark:bg-zinc-800 text-stone-400 mx-auto flex items-center justify-center">
              <i data-lucide="award" class="w-5 h-5"></i>
            </div>
            <p class="text-xs font-extrabold text-stone-800 dark:text-stone-200">Quiz Ustası</p>
            <span id="badge-quiz-tag" class="text-[9px] font-semibold text-stone-400">Kilitli</span>
          </div>
          <div id="badge-streak" class="bg-white dark:bg-zinc-900 p-3 rounded-2xl border border-stone-100 dark:border-zinc-800 text-center space-y-1 opacity-60">
            <div class="w-10 h-10 rounded-full bg-stone-100 dark:bg-zinc-800 text-stone-400 mx-auto flex items-center justify-center">
              <i data-lucide="zap" class="w-5 h-5"></i>
            </div>
            <p class="text-xs font-extrabold text-stone-800 dark:text-stone-200">7 Gün Seri</p>
            <span id="badge-streak-tag" class="text-[9px] font-semibold text-stone-400">Kilitli</span>
          </div>
        </div>
      </div>

      <div class="pt-4">
        <button type="button" onclick="resetAppData(event)" class="w-full py-3 rounded-xl border border-rose-200 dark:border-rose-900/40 text-rose-600 dark:text-rose-400 font-bold text-xs hover:bg-rose-50 dark:hover:bg-rose-950/20 transition-colors">
          Tüm Verileri Sıfırla
        </button>
      </div>
    </section>
  </main>

  <!-- ALT NAVİGASYON (Gizli başlar) -->
  <nav id="app-nav" class="hidden fixed bottom-0 left-0 right-0 z-40 pb-safe">
    <div id="nav-pill-container" class="max-w-md mx-auto grid grid-cols-5 h-14 rounded-3xl overflow-hidden">
      <div id="nav-active-pill"></div>
      <button type="button" onclick="switchTab('discover')" id="nav-btn-discover" class="flex flex-col items-center justify-center gap-1 text-amber-500 transition-colors">
        <i data-lucide="compass" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">Keşfet</span>
      </button>
      <button type="button" onclick="switchTab('audioreels')" id="nav-btn-audioreels" class="flex flex-col items-center justify-center gap-1 text-stone-400 hover:text-stone-600 dark:hover:text-stone-200 transition-colors">
        <i data-lucide="headphones" class="w-5 h-5"></i>
        <span class="text-[9px] font-bold tracking-tight">Sesli Keşfet</span>
      </button>
      <button type="button" onclick="switchTab('search')" id="nav-btn-search" class="flex flex-col items-center justify-center gap-1 text-stone-400 hover:text-stone-600 dark:hover:text-stone-200 transition-colors">
        <svg viewBox="0 0 100 100" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="5.5" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M35 42 C24 38, 22 22, 33 13 C42 6, 58 6, 67 13 C78 22, 76 38, 65 42 C77 45, 86 48, 86 55 C86 62, 76 64, 65 62 L69 83 C71 91, 61 95, 56 88 L50 78 L44 88 C39 95, 29 91, 31 83 L35 62 C24 64, 14 62, 14 55 C14 48, 23 45, 35 42 Z" />
          <path d="M37 19 Q41 17 44 19" stroke-width="4" />
          <path d="M56 19 Q59 17 63 19" stroke-width="4" />
          <circle cx="40.5" cy="26" r="4.2" fill="currentColor" stroke="none" />
          <circle cx="39.3" cy="24.8" r="1.4" fill="#ffffff" stroke="none" />
          <circle cx="59.5" cy="26" r="4.2" fill="currentColor" stroke="none" />
          <circle cx="58.3" cy="24.8" r="1.4" fill="#ffffff" stroke="none" />
          <path d="M45 33 Q50 39 55 33 Z" stroke-width="4" />
          <path d="M41 44 L47 47 L41 50 Z" stroke-width="4" />
          <path d="M59 44 L53 47 L59 50 Z" stroke-width="4" />
          <circle cx="50" cy="47" r="2.3" stroke-width="3.5" />
          <circle cx="50" cy="57" r="2.8" stroke-width="4" />
          <circle cx="50" cy="67" r="2.8" stroke-width="4" />
        </svg>
        <span class="text-[10px] font-bold">Crumby</span>
      </button>
      <button type="button" onclick="switchTab('quiz')" id="nav-btn-quiz" class="flex flex-col items-center justify-center gap-1 text-stone-400 hover:text-stone-600 dark:hover:text-stone-200 transition-colors">
        <i data-lucide="help-circle" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">Tahmin</span>
      </button>
      <button type="button" onclick="switchTab('profile')" id="nav-btn-profile" class="flex flex-col items-center justify-center gap-1 text-stone-400 hover:text-stone-600 dark:hover:text-stone-200 transition-colors">
        <i data-lucide="user" class="w-5 h-5"></i>
        <span class="text-[10px] font-bold">Profil</span>
      </button>
    </div>
  </nav>

  <!-- MODAL -->
  <div id="app-modal" class="fixed inset-0 z-50 hidden bg-black/60 backdrop-blur-sm flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div id="modal-box" class="w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4">
      <div id="modal-body"></div>
    </div>
  </div>

  <script>
    const DATABASE = {
      fermuar: {
        id: 'fermuar',
        title: 'Fermuar',
        category: 'Giyim & Tekstil',
        date: '1893 - 1913',
        location: 'ABD / İsveç',
        image: 'https://images.unsplash.com/photo-1558769132-cb1aea458c5e?auto=format&fit=crop&w=800&q=80',
        inventor: 'Whitcomb Judson & Gideon Sundback',
        why: 'Ayakkabı bağlama sürecini hızlandırmak ve çizme bağcıklarına pratik alternatif sunmak.',
        previous: 'Düğmeler, kancalar ve bağcıklar.',
        details: 'Tek bir mucidi yoktur. Whitcomb Judson 1893 yılında "Kanca-Göz Ayakkabı Bağlayıcı" adıyla patenti aldı ancak kullanımı zordu. 1913 yılında İsveç asıllı mühendis Gideon Sundback modern kayar mekanizmayı mükemmelleştirdi.',
        sources: [
          { name: 'Encyclopaedia Britannica', url: '#' },
          { name: 'Smithsonian Institution Archive', url: '#' }
        ],
        timeline: [
          { year: '1851', text: 'Elias Howe kesintisiz otomatik kapatıcı fikrinin ilk patentini aldı.' },
          { year: '1893', text: 'Whitcomb Judson kayar kanca mekanizmasını sergiledi.' },
          { year: '1913', text: 'Gideon Sundback modern dişli fermuar yapısını geliştirdi.' }
        ]
      },
      telefon: {
        id: 'telefon',
        title: 'Telefon',
        category: 'İletişim & Teknolojik',
        date: '1876',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1520923642038-b4259acecbd7?auto=format&fit=crop&w=800&q=80',
        inventor: 'Alexander Graham Bell (Antonio Meucci öncülüğünde)',
        why: 'Sesli iletişimi teller üzerinden uzak mesafelere iletmek.',
        previous: 'Mors kodlu telgraf hatları ve mektuplar.',
        details: '1876 yılında Bell patenti almıştır ancak İtalyan mucit Antonio Meucci yıllar önce ilk prototipleri geliştirmişti.',
        timeline: [
          { year: '1854', text: 'Antonio Meucci teletrofono adını verdiği ilk ses iletim cihazını yaptı.' },
          { year: '1876', text: 'Alexander Graham Bell patenti onaylattı.' }
        ]
      },
      pizza: {
        id: 'pizza',
        title: 'Pizza',
        category: 'Gıda & Mutfak',
        date: '1889 (Modern Form)',
        location: 'Napoli, İtalya',
        image: 'https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=800&q=80',
        inventor: 'Raffaele Esposito & Napoliten fırıncılar',
        why: 'Yoksul halk için doyurucu, ucuz ve hızlı bir sokak lezzeti hazırlamak.',
        previous: 'Antik Yunan ve Mısır kültürlerindeki açık yassı ekmekler.',
        details: 'Modern Pizza Margherita, Kraliçe Margherita’nın 1889 ziyaretinde Napoli renklerini temsil eden domates, fesleğen ve mozzarella ile yapıldı.',
        timeline: [
          { year: '1889', text: 'Raffaele Esposito Kraliçe Margherita için üç renkli pizzayı pişirdi.' }
        ]
      },
      bisiklet: {
        id: 'bisiklet',
        title: 'Bisiklet',
        category: 'Ulaşım & Spor',
        date: '1817',
        location: 'Almanya',
        image: 'https://images.unsplash.com/photo-1485965120184-e220f721d03e?auto=format&fit=crop&w=800&q=80',
        inventor: 'Karl von Drais',
        why: 'At kıtlığı döneminde insani güçle çalışan bireysel ulaşım aracı üretmek.',
        previous: 'At arabaları ve yürüme.',
        details: 'İlk bisiklet pedal içermiyordu. Kullanıcılar ayaklarıyla yerden güç alarak ilerliyordu (Koşu makinesi).',
        timeline: [
          { year: '1817', text: 'Karl von Drais Laufmaschine (Koşu makinesi) patentini aldı.' }
        ]
      },
      fotokopi: {
        id: 'fotokopi',
        title: 'Fotokopi Makinesi',
        category: 'Ofis & Teknoloji',
        date: '1938',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&w=800&q=80',
        inventor: 'Chester Carlson',
        why: 'Kâğıt üzerindeki belgelerin ve görsellerin hızlı kopyalarını oluşturmak.',
        previous: 'Elle kopyalama ve karbon kâğıdı.',
        details: 'Kâğıt üzerindeki belgelerin ve görsellerin kopyalarını oluşturan cihazdır. Özellikle okullarda, ofislerde ve iş yerlerinde belgeleri çoğaltmak için kullanılır.',
        timeline: [
          { year: '1938', text: 'Chester Carlson kserografi yöntemini bularak ilk kopyayı aldı.' },
          { year: '1959', text: 'Xerox tarafından ilk ticari otomatik fotokopi makinesi tanıtıldı.' }
        ]
      },
      barkod: {
        id: 'barkod',
        title: 'Barkod Okuyucu',
        category: 'Perakende & Teknoloji',
        date: '1949 - 1952',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1526738549149-8e07eca6c147?auto=format&fit=crop&w=800&q=80',
        inventor: 'Bernard Silver & Norman Joseph Woodland',
        why: 'Ürün bilgilerini ve fiyatlarını kasalarda hızlıca sisteme aktarmak.',
        previous: 'Manuel fiyat etiketleri ve defter tutma.',
        details: 'Barkodların üzerindeki çizgileri veya desenleri tarayarak ürün bilgilerini bilgisayara aktaran elektronik cihazdır. Market kasalarında ve depo sistemlerinde yaygın olarak kullanılır.',
        timeline: [
          { year: '1949', text: 'Bernard Silver ve Norman Joseph Woodland tarafından temelleri atıldı.' },
          { year: '1952', text: 'Patent alarak optik tarama sistemleri geliştirildi.' }
        ]
      },
      guvenlik: {
        id: 'guvenlik',
        title: 'Güvenlik Kamerası',
        category: 'Güvenlik & Gözetim',
        date: '1942',
        location: 'Almanya',
        image: 'https://images.unsplash.com/photo-1557597774-9d273605dfa9?auto=format&fit=crop&w=800&q=80',
        inventor: 'Walter Bruch (Siemens)',
        why: 'Kritik tesisleri ve roket test alanlarını uzaktan gözlemlemek.',
        previous: 'Fiziki nöbetçi devriyeleri.',
        details: 'Belirli alanları görüntülemek ve kayıt altına almak amacıyla kullanılan elektronik kamera sistemidir. Evlerde, iş yerlerinde, mağazalarda ve kamu alanlarında güvenlik amacıyla kullanılır.',
        timeline: [
          { year: '1942', text: 'Walter Bruch tarafından V-2 roket testlerini izlemek için ilk CCTV kuruldu.' },
          { year: '1949', text: 'Amerikalı Vericon şirketi ile ticari olarak satışa sunuldu.' }
        ]
      },
      tiras: {
        id: 'tiras',
        title: 'Elektrikli Tıraş Makinesi',
        category: 'Kişisel Bakım',
        date: '1915 - 1930',
        location: 'ABD / Almanya',
        image: 'https://images.unsplash.com/photo-1503951914875-452162b0f3f1?auto=format&fit=crop&w=800&q=80',
        inventor: 'Jacob Schick & Johann Bruecker',
        why: 'Jiletli tıraş derdini ortadan kaldırarak hızlı ve pratik sakal kesimi sağlamak.',
        previous: 'Klasik ustura ve jiletler.',
        details: 'Elektrik enerjisiyle çalışan ve özel kesici mekanizması sayesinde kılları kısaltmaya yarayan kişisel bakım cihazıdır. Şarjlı veya kablolu modelleri bulunur.',
        timeline: [
          { year: '1915', text: 'Johann Bruecker ilk çalışan modeli geliştirdi.' },
          { year: '1930', text: 'Jacob Schick tarafından patenti alınarak seri üretime geçti.' }
        ]
      },
      emniyet_ignesi: {
        id: 'emniyet_ignesi',
        title: 'Emniyet İğnesi',
        category: 'Giyim & Tekstil',
        date: '1849',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1584992236310-6edddc08acff?auto=format&fit=crop&w=800&q=80',
        inventor: 'Walter Hunt',
        why: 'Emniyet iğnesi, kumaşları ve kıyafetleri birbirine tutturmak için geliştirildi.',
        previous: 'Düz toplu iğneler ve kumaş bağcıkları.',
        details: 'Walter Hunt, bu fikri bir arkadaşına olan borcunu ödemek için yeni bir ürün tasarlamaya çalışırken buldu. Metal teli bükerek hem sivri ucunu koruyan hem de güvenli şekilde kapanabilen bir mekanizma oluşturdu. Zamanla kıyafetlerden bebek ürünlerine kadar pek çok alanda kullanılmaya başlandı.',
        timeline: [
          { year: '1849', text: 'Walter Hunt tarafından tasarlanarak patenti alındı.' }
        ]
      },
      bulasik_makinesi: {
        id: 'bulasik_makinesi',
        title: 'Bulaşık Makinesi',
        category: 'Ev Aletleri & Mutfak',
        date: '1886',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1581622558663-b2e33377dfb2?auto=format&fit=crop&w=800&q=80',
        inventor: 'Josephine Cochrane',
        why: 'Bulaşıkların elde yıkanırken kırılmasını ve zarar görmesini önlemek için geliştirildi.',
        previous: 'Elde yıkama ve bezle kurulama.',
        details: 'Josephine Cochrane, bulaşıkların elde yıkanırken kırılmasından ve zarar görmesinden rahatsız oluyordu. Bunun üzerine tabakların özel bölmelere yerleştirildiği ve basınçlı suyla temizlendiği bir makine tasarladı. Geliştirdiği sistem, bulaşıkların daha hızlı ve düzenli temizlenmesini sağlıyordu. Bu icat, günümüzdeki bulaşık makinelerinin gelişmesinde önemli bir adım oldu.',
        timeline: [
          { year: '1886', text: 'Josephine Cochrane basınçlı suyla çalışan bulaşık makinesinin patentini aldı.' }
        ]
      },
      tukenmez_kalem: {
        id: 'tukenmez_kalem',
        title: 'Tükenmez Kalem',
        category: 'Kırtasiye & Yazı',
        date: '1938',
        location: 'Macaristan / Arjantin',
        image: 'https://images.unsplash.com/photo-1585336261022-680e295ce3fe?auto=format&fit=crop&w=800&q=80',
        inventor: 'László Bíró ve György Bíró',
        why: 'Hızlı kuruyan mürekkebi kâğıda kontrollü şekilde aktararak kesintisiz yazı yazmak için geliştirildi.',
        previous: 'Divit kalemler ve mürekkepli dolma kalemler.',
        details: 'László Bíró, gazete baskısında kullanılan mürekkebin hızlı kuruduğunu fark etti. Bu mürekkebi normal dolma kalemde kullanmayı denedi ancak yeterince akmadığını gördü. Kardeşi György ile birlikte ucunda dönen küçük bir bilye bulunan yeni bir kalem sistemi geliştirdi. Bu bilye, mürekkebin kâğıda kontrollü şekilde aktarılmasını sağlıyordu. Böylece bugün kullandığımız tükenmez kalemlerin modern temeli atıldı.',
        timeline: [
          { year: '1938', text: 'László ve György Bíró döner bilyeli kalem sisteminin patentini aldı.' }
        ]
      },
      barkod_sistemi: {
        id: 'barkod_sistemi',
        title: 'Barkod',
        category: 'Perakende & Teknoloji',
        date: '1949',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?auto=format&fit=crop&w=800&q=80',
        inventor: 'Norman Joseph Woodland ve Bernard Silver',
        why: 'Barkod, ürünlerin makineler tarafından tanınmasını sağlamak amacıyla geliştirildi.',
        previous: 'Elle yapılan envanter kayıtları ve manuel etiketler.',
        details: 'Woodland ve Silver, ürün bilgilerini çizgilerle temsil edebilen bir sistem üzerinde çalıştı. Böylece mağazalarda ürünlerin daha kolay tanımlanabilmesinin önü açıldı. Günümüzde marketlerden depolara kadar pek çok yerde kullanılan barkod teknolojisinin temeli bu çalışmaya dayanıyor. İlk UPC barkodlu ürün taraması ise 1974 yılında gerçekleştirildi.',
        timeline: [
          { year: '1949', text: 'Norman Joseph Woodland ve Bernard Silver çizgili kodlama sistemini geliştirdi.' },
          { year: '1974', text: 'İlk UPC barkodlu ürün taraması gerçekleştirildi.' }
        ]
      },
      cirt_cirt: {
        id: 'cirt_cirt',
        title: 'Cırt Cırt (Velcro)',
        category: 'Giyim & Tasarım',
        date: '1955',
        location: 'İsviçre',
        image: 'https://images.unsplash.com/photo-1542291026-7eec264c27ff?auto=format&fit=crop&w=800&q=80',
        inventor: 'George de Mestral',
        why: 'Doğadaki pıtrak bitkisinden esinlenerek birbirine kolayca tutunup ayrılabilen pratik bir bağlantı yüzeyi oluşturmak için geliştirildi.',
        previous: 'Düğmeler, kopçalar ve klasik bağcıklar.',
        details: 'George de Mestral, doğa yürüyüşünden sonra köpeğinin tüylerine ve kendi kıyafetlerine yapışan pıtrak bitkilerini inceledi. Bitkinin küçük kancalarının kumaşa nasıl tutunduğunu fark etti. Bu doğal sistemden esinlenerek birbirine tutunan iki yüzey geliştirdi. Bir yüzeyde küçük kancalar, diğerinde ise halkalar bulunuyordu. Bu icat bugün ayakkabılardan çantalara kadar birçok üründe kullanılıyor.',
        timeline: [
          { year: '1955', text: 'George de Mestral cırt cırt (Velcro) bağlantısının patentini aldı.' }
        ]
      },
      post_it: {
        id: 'post_it',
        title: 'Post-it Yapışkanlı Not Kâğıdı',
        category: 'Kırtasiye & Ofis',
        date: '1974',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1517842645767-c639042777db?auto=format&fit=crop&w=800&q=80',
        inventor: 'Spencer Silver ve Arthur Fry',
        why: 'Yüzeylere zarar vermeden kolayca çıkarılıp tekrar yapışabilen hatırlatma notları ve sayfa ayraçları oluşturmak için geliştirildi.',
        previous: 'Klasik kâğıt parçaları ve kalıcı yapıştırıcılar.',
        details: 'Bu küçük not kâğıtlarının ortaya çıkışı aslında başarısız gibi görünen bir yapıştırıcı deneyine dayanıyor. Spencer Silver, kolayca çıkarılabilen ve tekrar yapışabilen özel bir yapıştırıcı geliştirdi. Arthur Fry ise bu yapıştırıcıyı kitap sayfalarında kaybolan ayraçlarını sabitlemek için kullanmayı düşündü. Böylece bugün hatırlatmalar ve kısa notlar için kullandığımız Post-it kâğıtları ortaya çıktı. Ürün 1980 yılında geniş çapta satışa sunuldu.',
        timeline: [
          { year: '1974', text: 'Arthur Fry ve Spencer Silver yapışkanlı not kâğıdı fikrini birleştirdi.' },
          { year: '1980', text: 'Post-it geniş çapta satışa sunuldu.' }
        ]
      },
      trafik_sinyalizasyon: {
        id: 'trafik_sinyalizasyon',
        title: 'Trafik Sinyalizasyon Sistemi',
        category: 'Ulaşım & Güvenlik',
        date: '1923',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1517649763962-0c623066013b?auto=format&fit=crop&w=800&q=80',
        inventor: 'Garrett Morgan',
        why: 'Kavşaklardaki trafik kazalarını önlemek ve araçların daha düzenli ilerlemesini sağlamak amacıyla geliştirildi.',
        previous: 'Sadece Dur ve Geç işaretlerinden oluşan iki konumlu sinyaller.',
        details: 'Otomobillerin yaygınlaşmasıyla birlikte kavşaklarda trafik kazaları ve karışıklıklar yaşanmaya başladı. Garrett Morgan, araçların daha düzenli ilerlemesini sağlamak amacıyla üç konumlu bir trafik sinyali tasarladı. Bu sistemde durma ve geçiş işaretlerinin yanında trafiği uyarmaya yarayan üçüncü bir konum da bulunuyordu. Morgan’ın çalışması, modern trafik kontrol sistemlerinin gelişimine katkı sağladı.',
        timeline: [
          { year: '1923', text: 'Garrett Morgan üç konumlu trafik sinyali patentini aldı.' }
        ]
      },
      yuruyen_merdiven: {
        id: 'yuruyen_merdiven',
        title: 'Yürüyen Merdiven',
        category: 'Mimari & Ulaşım',
        date: '1892',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1517486808906-6ca8b3f04846?auto=format&fit=crop&w=800&q=80',
        inventor: 'Jesse W. Reno',
        why: 'İnsanların bir yerden başka bir yere daha kolay ulaşabilmesi için geliştirildi.',
        previous: 'Sabit merdivenler ve dikey asansörler.',
        details: 'Jesse W. Reno, insanların bir yerden başka bir yere daha kolay ulaşabilmesi için hareket eden basamaklardan oluşan bir sistem geliştirdi. İlk tasarımı bugünkü yürüyen merdivenlerden farklıydı ve eğimli bir taşıma bandına benziyordu. Zaman içerisinde geliştirilen bu teknoloji alışveriş merkezlerinde, metro istasyonlarında ve büyük binalarda kullanılmaya başlandı.',
        timeline: [
          { year: '1892', text: 'Jesse W. Reno eğimli yürüyen merdiven tasarımının patentini aldı.' }
        ]
      },
      mekanik_supurge: {
        id: 'mekanik_supurge',
        title: 'Mekanik Elektrik Süpürgesi',
        category: 'Ev Aletleri & Temizlik',
        date: '1899',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1558317374-067fb5f30001?auto=format&fit=crop&w=800&q=80',
        inventor: 'John S. Thurman',
        why: 'Evlerdeki tozları motor gücü ve hava akımı kullanarak temizlemek için geliştirildi.',
        previous: 'Klasik süpürgeler ve halı dövücüler.',
        details: 'Evlerdeki tozları temizlemek için kullanılan ilk mekanik temizlik sistemleri oldukça farklıydı. John S. Thurman, motor gücüyle çalışan ve havayı kullanarak tozu temizlemeyi amaçlayan bir makine geliştirdi. İlk modeller günümüzdeki küçük elektrikli süpürgeler gibi değildi; oldukça büyük ve kullanımı zahmetli sistemlerdi. Ancak bu çalışmalar, modern elektrikli süpürgelerin gelişim sürecinde önemli bir yere sahip oldu.',
        timeline: [
          { year: '1899', text: 'John S. Thurman motorlu toz temizleme makinesinin patentini aldı.' }
        ]
      },
      klima_sistemi: {
        id: 'klima_sistemi',
        title: 'Klima',
        category: 'İklimlendirme & Mühendislik',
        date: '1902',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1631545806609-35d4ae440431?auto=format&fit=crop&w=800&q=80',
        inventor: 'Willis Haviland Carrier',
        why: 'Matbaadaki sıcaklık ve nem değişimlerini kontrol altına alarak çalışma koşullarını düzenlemek amacıyla geliştirildi.',
        previous: 'Doğal havalandırma ve buz bloklarıyla soğutma.',
        details: 'Willis Carrier, bir matbaadaki sıcaklık ve nem değişimlerinin baskı kalitesini bozduğunu fark etti. Bunun üzerine havanın sıcaklığını ve nemini kontrol edebilen bir sistem tasarladı. İlk amacı insanları serinletmek değil, matbaanın çalışma koşullarını düzenlemekti. Geliştirilen teknoloji zamanla evlerde, iş yerlerinde ve birçok farklı binada kullanılan modern klima sistemlerinin temelini oluşturdu.',
        timeline: [
          { year: '1902', text: 'Willis Haviland Carrier ilk modern iklimlendirme sistemini tasarladı.' }
        ]
      },
      mikrodalga_firin: {
        id: 'mikrodalga_firin',
        title: 'Mikrodalga Fırın',
        category: 'Ev Aletleri & Mutfak',
        date: '1945',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1585659722983-3a675dabf23d?auto=format&fit=crop&w=800&q=80',
        inventor: 'Percy Spencer',
        why: 'Radar teknolojisi üzerinde çalışırken mikrodalgaların yiyecekleri ısıtabildiğinin fark edilmesi üzerine yiyecekleri hızlı şekilde ısıtabilen bir cihaz tasarlamak için geliştirildi.',
        previous: 'Klasik fırınlar ve ocaklar.',
        details: 'Mikrodalga fırının geliştirilmesi, Percy Spencer’ın radar teknolojisi üzerinde çalışırken mikrodalgaların yiyecekleri ısıtabildiğini fark etmesiyle başladı. Bu gözlem üzerine yiyecekleri hızlı şekilde ısıtabilen bir cihaz tasarladı. İlk mikrodalga fırınlar oldukça büyük ve pahalıydı. Zamanla küçültülerek evlerde kullanılmaya başlandı.',
        timeline: [
          { year: '1945', text: 'Percy Spencer mikrodalgaların yiyecekleri ısıtma özelliğini keşfetti ve cihazı geliştirdi.' }
        ]
      },
      emniyet_kemeri_uc_noktali: {
        id: 'emniyet_kemeri_uc_noktali',
        title: 'Emniyet Kemeri (Üç Noktalı)',
        category: 'Ulaşım & Güvenlik',
        date: '1959',
        location: 'İsveç',
        image: 'https://images.unsplash.com/photo-1503376780353-7e6692767b70?auto=format&fit=crop&w=800&q=80',
        inventor: 'Nils Bohlin',
        why: 'Vücudun üst ve alt bölümlerini birlikte sabitleyerek otomobil güvenliğini artırmak için geliştirildi.',
        previous: 'Önceki tek veya iki noktalı kemer tasarımları.',
        details: 'Modern üç noktalı emniyet kemeri, İsveçli mühendis Nils Bohlin tarafından geliştirildi. Daha önce kullanılan kemerlerin aksine bu tasarım, vücudun üst ve alt bölümlerini birlikte sabitleyebiliyordu. Volvo, bu sistemi 1959 yılında otomobillerinde kullanmaya başladı. Zamanla otomobil güvenliğinin en önemli parçalarından biri hâline geldi.',
        timeline: [
          { year: '1959', text: 'Nils Bohlin tarafından geliştirilen üç noktalı emniyet kemeri Volvo otomobillerinde kullanılmaya başlandı.' }
        ]
      },
      qr_kod: {
        id: 'qr_kod',
        title: 'QR Kod',
        category: 'Teknoloji & Dijital',
        date: '1994',
        location: 'Japonya',
        image: 'https://images.unsplash.com/photo-1595079676339-1534801ad6cf?auto=format&fit=crop&w=800&q=80',
        inventor: 'Masahiro Hara',
        why: 'Başlangıçta otomotiv fabrikalarında parçaları daha hızlı takip etmek ve geleneksel barkodlardan daha fazla bilgi saklamak amacıyla geliştirildi.',
        previous: 'Geleneksel tek boyutlu barkodlar.',
        details: 'QR kod, Japon mühendis Masahiro Hara tarafından geliştirildi. Başlangıçta otomotiv fabrikalarında parçaları daha hızlı takip etmek amacıyla tasarlandı. Geleneksel barkodlardan daha fazla bilgi saklayabiliyordu. Akıllı telefonların yaygınlaşmasıyla birlikte restoran menülerinden ödeme sistemlerine kadar birçok alanda kullanılmaya başlandı.',
        timeline: [
          { year: '1994', text: 'Masahiro Hara tarafından geliştirildi.' }
        ]
      },
      hesap_makinesi: {
        id: 'hesap_makinesi',
        title: 'Hesap Makinesi',
        category: 'Matematik & Teknoloji',
        date: '1642',
        location: 'Fransa',
        image: 'https://images.unsplash.com/photo-1587145820266-a5951ee6f620?auto=format&fit=crop&w=800&q=80',
        inventor: 'Blaise Pascal',
        why: 'Babasının vergi hesaplamalarına yardımcı olmak ve toplama ile çıkarma işlemlerini gerçekleştirmek amacıyla mekanik bir hesaplama makinesi olarak geliştirildi.',
        previous: 'Elle yapılan hesaplamalar ve abaküs.',
        details: 'Fransız matematikçi Blaise Pascal, babasının vergi hesaplamalarına yardımcı olmak amacıyla mekanik bir hesaplama makinesi geliştirdi. Pascaline adı verilen bu cihaz, toplama ve çıkarma işlemlerini gerçekleştirebiliyordu. Dönemine göre oldukça gelişmiş olan bu icat, modern hesap makinelerinin gelişimine katkı sağladı.',
        timeline: [
          { year: '1642', text: 'Blaise Pascal mekanik hesaplama makinesi Pascaline’i geliştirdi.' }
        ]
      },
      elektrikli_matkap: {
        id: 'elektrikli_matkap',
        title: 'Elektrikli Matkap',
        category: 'Mühendislik & El Aletleri',
        date: '1889',
        location: 'Avustralya',
        image: 'https://images.unsplash.com/photo-1504148455328-c376907d081c?auto=format&fit=crop&w=800&q=80',
        inventor: 'Arthur James Arnot ve William Blanch Brain',
        why: 'Elektrik gücüyle çalışarak delik açma işlemlerini kolaylaştırmak amacıyla geliştirildi.',
        previous: 'Manuel el matkapları ve burgu aletleri.',
        details: 'Elektrikli matkabın ilk örneklerinden biri, Avustralyalı mucitler Arthur James Arnot ve William Blanch Brain tarafından geliştirildi. Elektrik gücüyle çalışan bu cihaz, delik açma işlemlerini kolaylaştırmayı amaçlıyordu. İlk modeller oldukça ağırdı ve bugünkü taşınabilir matkaplardan farklıydı. Teknolojinin gelişmesiyle daha küçük ve kullanışlı modeller üretildi.',
        timeline: [
          { year: '1889', text: 'Arthur James Arnot ve William Blanch Brain elektrikli matkabın ilk örneklerinden birini geliştirdi.' }
        ]
      },
      yapay_kalp_pili: {
        id: 'yapay_kalp_pili',
        title: 'Yapay Kalp Pili',
        category: 'Tıp & Mühendislik',
        date: '1958',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1576091160550-2173dba999ef?auto=format&fit=crop&w=800&q=80',
        inventor: 'Wilson Greatbatch',
        why: 'İnsan kalbinin ritmini düzenlemeye yardımcı olmak ve kalbe düzenli elektriksel uyarılar göndermek amacıyla geliştirildi.',
        previous: 'Sınırlı tıbbi ritim destek yöntemleri.',
        details: 'Wilson Greatbatch, 1958 yılında insan kalbinin ritmini düzenlemeye yardımcı olan taşınabilir bir kalp pili geliştirdi. Cihaz, kalbe düzenli elektriksel uyarılar göndererek kalp ritminin kontrol edilmesine yardımcı oluyordu. Önceki çalışmaların üzerine geliştirilen bu teknoloji, tıp alanında önemli bir ilerleme sağladı.',
        timeline: [
          { year: '1958', text: 'Wilson Greatbatch taşınabilir kalp pilini geliştirdi.' }
        ]
      },
      super_yapistirici: {
        id: 'super_yapistirici',
        title: 'Süper Yapıştırıcı',
        category: 'Kimya & Malzeme',
        date: '1942',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1581092160562-40aa08e78837?auto=format&fit=crop&w=800&q=80',
        inventor: 'Harry Coover',
        why: 'Yüzeylere çok hızlı yapışan siyanoakrilat maddesinin keşfedilmesiyle güçlü ve hızlı yapıştırıcıların geliştirilmesinde kullanılmak üzere ortaya çıktı.',
        previous: 'Daha yavaş kuruyan klasik yapıştırıcılar.',
        details: 'Süper yapıştırıcının temel maddesi olan siyanoakrilat, Harry Coover tarafından 1942 yılında yapılan araştırmalar sırasında keşfedildi. İlk başta farklı bir amaç için araştırılan bu madde, yüzeylere çok hızlı yapıştığı için kullanışlı bulundu. Daha sonra güçlü ve hızlı yapıştırıcıların geliştirilmesinde kullanıldı.',
        timeline: [
          { year: '1942', text: 'Harry Coover araştırmalar sırasında siyanoakrilatı keşfetti.' }
        ]
      },
      yapay_uydu: {
        id: 'yapay_uydu',
        title: 'Yapay Uydu',
        category: 'Uzay & Bilim',
        date: '1957',
        location: 'Sovyetler Birliği',
        image: 'https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?auto=format&fit=crop&w=800&q=80',
        inventor: 'Sovyetler Birliği’ndeki bilim insanları',
        why: 'Dünya’nın yörüngesine yerleştirilen ilk yapay uydu olarak uzay araştırmaları ve uydu teknolojilerinin gelişimine öncülük etmek amacıyla geliştirildi.',
        previous: 'Yer tabanlı gözlem ve radyo istasyonları.',
        details: 'Sputnik 1, 4 Ekim 1957 tarihinde Sovyetler Birliği tarafından uzaya gönderildi. Tek bir mucidi bulunmayan bu uydu, çok sayıda bilim insanı ve mühendisin çalışmasıyla geliştirildi. Dünya’nın yörüngesine yerleştirilen ilk yapay uydu olarak uzay çağının başlangıcında önemli rol oynadı. Daha sonraki uydu teknolojilerinin gelişmesine öncülük etti.',
        timeline: [
          { year: '1957', text: 'Sputnik 1, 4 Ekim 1957 tarihinde Sovyetler Birliği tarafından uzaya gönderildi.' }
        ]
      }
    };

    const DAILY_INVENTIONS = {
      '11-21': {
        id: 'daily_fonograf',
        title: 'Fonograf',
        category: 'Ses & Müzik',
        date: '21 Kasım 1877',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1511671782779-c97d3d27a1d4?auto=format&fit=crop&w=800&q=80',
        inventor: 'Thomas Edison',
        why: 'Sesi mekanik olarak kaydedip tekrar dinleyebilmek için geliştirildi.',
        previous: 'Canlı performanslar ve notalar.',
        details: 'Thomas Edison, 21 Kasım 1877 tarihinde sesi kaydedip yeniden çalabilen ilk cihaz olan fonografı duyurdu.'
      },
      '11-27': {
        id: 'daily_sesli_sinema',
        title: 'Sesli Sinema Gösterimi (Kinetophone)',
        category: 'Sinema & Teknoloji',
        date: '27 Kasım 1909',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1485846234645-a62644f84728?auto=format&fit=crop&w=800&q=80',
        inventor: 'Thomas Edison',
        why: 'Hareketli görüntü ile kaydedilmiş sesi eş zamanlı olarak izleyiciye sunmak için geliştirildi.',
        previous: 'Sessiz sinema filmleri ve canlı salon müzikleri.',
        details: '27 Kasım 1909 tarihinde Thomas Edison ilk sesli film gösterimini gerçekleştirdi. Film projektörünü fonograf aygıtıyla senkronize eden bu sistem, sesli sinema teknolojisinin öncü adımlarından biri oldu.'
      },
      '11-28': {
        id: 'daily_kizilotesi_uzay',
        title: 'Kızılötesi Astronomi Uydusu Keşifleri',
        category: 'Uzay & Bilim',
        date: '28 Kasım 1983',
        location: 'ABD / Hollanda / Birleşik Krallık',
        image: 'https://images.unsplash.com/photo-1446776811953-b23d57bd21aa?auto=format&fit=crop&w=800&q=80',
        inventor: 'NASA, NIVR ve SERC Bilim Ekibi',
        why: 'Uzaydaki soğuk gök cisimlerini ve yıldız oluşum bölgelerini kızılötesi dalga boyunda gözlemlemek için geliştirildi.',
        previous: 'Yalnızca görünür ışıkla çalışan yer teleskopları.',
        details: 'IRAS uzay teleskobu görev süresince yüz binlerce kızılötesi kaynağı haritalayarak modern uzay gözlem teknolojilerinin önünü açtı.'
      },
      '11-29': {
        id: 'daily_pong_oyunu',
        title: 'Pong (İlk Ticari Video Oyunu)',
        category: 'Bilgisayar & Oyun',
        date: '29 Kasım 1972',
        location: 'ABD',
        image: 'https://images.unsplash.com/photo-1550745165-9bc0b252726f?auto=format&fit=crop&w=800&q=80',
        inventor: 'Allan Alcorn & Nolan Bushnell (Atari)',
        why: 'Dijital ekran üzerinde etkileşimli elektronik eğlence deneyimi sunmak amacıyla geliştirildi.',
        previous: 'Mekanik langırt ve elektromekanik salon makineleri.',
        details: '29 Kasım 1972 tarihinde Atari tarafından piyasaya sürülen Pong, ticari başarı yakalayan ilk video oyunu olarak dijital oyun endüstrisini başlattı.'
      },
      '11-30': {
        id: 'daily_kapali_devre_tv',
        title: 'Elektromekanik Televizyon Patenti',
        category: 'İletişim & Görsel Teknoloji',
        date: '30 Kasım 1926',
        location: 'Birleşik Krallık',
        image: 'https://images.unsplash.com/photo-1593359677879-a4bb92f829d1?auto=format&fit=crop&w=800&q=80',
        inventor: 'John Logie Baird',
        why: 'Hareketli görüntüleri radyo dalgaları ve kablolar aracılığıyla uzak ekranlara iletmek için geliştirildi.',
        previous: 'Sabit fotoğraf telgrafı ve sesli radyo yayınları.',
        details: 'John Logie Baird, mekanik tarama diskleri kullanarak hareketli görüntülerin iletimini sağlayan televizyon sistemi üzerindeki patent çalışmalarını ilerletti.'
      }
    };

    const INVENTION_DICTIONARY = [
      {
        letter: 'B',
        items: [
          ['Barkod', 'Ürünlerin makineler tarafından çizgilerle tanınmasını sağlayan kodlama sistemi (1949).'],
          ['Bulaşık Makinesi', 'Tabakları özel bölmelerde basınçlı suyla temizleyen mutfak makinesi (1886).']
        ]
      },
      {
        letter: 'C',
        items: [
          ['Cırt Cırt (Velcro)', 'Pıtrak bitkisinden esinlenilerek geliştirilen kanca ve halkalı bağlantı sistemi (1955).']
        ]
      },
      {
        letter: 'E',
        items: [
          ['Emniyet İğnesi', 'Sivri ucunu koruyarak kumaşları güvenle tutturmayı sağlayan yaylı metal iğne (1849).']
        ]
      },
      {
        letter: 'K',
        items: [
          ['Klima', 'Ortam havasının sıcaklığını ve nemini kontrol altına alan iklimlendirme sistemi (1902).']
        ]
      },
      {
        letter: 'M',
        items: [
          ['Mekanik Elektrik Süpürgesi', 'Motor gücü ve hava akımıyla toz temizliği yapan makine (1899).']
        ]
      },
      {
        letter: 'P',
        items: [
          ['Post-it Yapışkanlı Not Kâğıdı', 'İz bırakmadan çıkarılıp tekrar yapıştırılabilen not ve ayraç kâğıdı (1974).']
        ]
      },
      {
        letter: 'T',
        items: [
          ['Trafik Sinyalizasyon Sistemi', 'Kavşaklarda araç akışını düzenlemek için geliştirilen üç konumlu sinyal sistemi (1923).'],
          ['Tükenmez Kalem', 'Ucunda dönen küçük bilye ile mürekkebi kâğıda kontrollü aktaran kalem (1938).']
        ]
      },
      {
        letter: 'Y',
        items: [
          ['Yürüyen Merdiven', 'İnsanların katlar arasında daha kolay ulaşabilmesi için hareketli basamaklardan oluşan sistem (1892).']
        ]
      }
    ];

    const QUIZ_QUESTIONS = [
      {
        question: 'Modern dişli fermuar yapısını 1913 yılında kim geliştirmiştir?',
        options: ['Gideon Sundback', 'Thomas Edison', 'Nikola Tesla', 'Alexander Graham Bell'],
        answer: 0
      },
      {
        question: 'İlk bisiklet olan Laufmaschine (Koşu makinesi) hangi yılda icat edildi?',
        options: ['1789', '1817', '1888', '1903'],
        answer: 1
      },
      {
        question: 'Modern Pizza Margherita hangi şehirde ortaya çıkmıştır?',
        options: ['Roma', 'Venedik', 'Napoli', 'Milano'],
        answer: 2
      }
    ];

    let activeDailyDateKey = '';
    let dailyMidnightTimer = null;
    let dailyLiveClockTimer = null;

    let currentUser = null;
    let savedItems = [];
    let likedItems = [];
    let quizState = { current: 0, score: 0, solvedCount: 0, hearts: 4, outOfHeartsPending: false };
    let watchHistory = [];
    let recordWatchHistory = true;
    let inventionRatings = {};
    let mediaStream = null;
    let toastTimeout = null;
    let isShareSheetPresenting = false;
    let isAudioReelSharing = false;
    let todayLearnedNotes = [];
    let crumbyChatHistory = [];
    let crumbySessions = [];
    let activeCrumbySessionId = null;
    let isCrumbySending = false;
    let proofAttachmentData = {
      type: null,
      base64: '',
      mimeType: 'image/jpeg',
      previewUrl: '',
      fileName: ''
    };
    let proofCameraStream = null;

    const VERIFIED_BADGE_DATA_URL = "data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20120%20120%27%3E%3Cpolygon%20points%3D%2760%2C4%2073%2C16%2091%2C13%2096%2C30%20112%2C37%20107%2C54%20116%2C69%20102%2C81%20102%2C99%2084%2C101%2074%2C116%2060%2C107%2046%2C116%2036%2C101%2018%2C99%2018%2C81%204%2C69%2013%2C54%208%2C37%2024%2C30%2029%2C13%2047%2C16%27%20fill%3D%27%230019BD%27%20stroke%3D%27%230019BD%27%20stroke-width%3D%276%27%20stroke-linejoin%3D%27round%27%2F%3E%3Cpath%20d%3D%27M36%2062%20L52%2078%20L85%2044%27%20fill%3D%27none%27%20stroke%3D%27%23FFFFFF%27%20stroke-width%3D%2712%27%20stroke-linecap%3D%27round%27%20stroke-linejoin%3D%27round%27%2F%3E%3C%2Fsvg%3E";
    const WHITE_VERIFIED_BADGE_DATA_URL = "data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%20120%20120%27%3E%3Cdefs%3E%3Cmask%20id%3D%27tick-cutout%27%3E%3Crect%20width%3D%27120%27%20height%3D%27120%27%20fill%3D%27white%27%2F%3E%3Cpath%20d%3D%27M35%2061%20L52%2078%20L86%2043%27%20fill%3D%27none%27%20stroke%3D%27black%27%20stroke-width%3D%2713%27%20stroke-linecap%3D%27butt%27%20stroke-linejoin%3D%27miter%27%2F%3E%3C%2Fmask%3E%3C%2Fdefs%3E%3Cpolygon%20points%3D%2760%2C4%2073%2C18%2092%2C13%2097%2C31%20114%2C37%20109%2C55%20118%2C70%20103%2C82%20103%2C101%2084%2C102%2074%2C118%2060%2C108%2046%2C118%2036%2C102%2017%2C101%2017%2C82%202%2C70%2011%2C55%206%2C37%2023%2C31%2028%2C13%2047%2C18%27%20fill%3D%27%23FFFFFF%27%20mask%3D%27url(%23tick-cutout)%27%2F%3E%3C%2Fsvg%3E";
    const EMOJI_GUESS_QUESTIONS = [
      { emojis: '🚗💨', answer: 'Otomobil', aliases: ['araba'] },
      { emojis: '📞🔊', answer: 'Telefon', aliases: [] },
      { emojis: '✈️☁️', answer: 'Uçak', aliases: ['tayyare'] },
      { emojis: '📷🖼️', answer: 'Fotoğraf makinesi', aliases: ['kamera', 'fotograf makinasi'] },
      { emojis: '💡⚡', answer: 'Ampul', aliases: ['lamba'] },
      { emojis: '🚲⚙️', answer: 'Bisiklet', aliases: [] },
      { emojis: '🖨️📄', answer: 'Yazıcı', aliases: ['printer'] },
      { emojis: '⌚⏰', answer: 'Saat', aliases: ['kol saati', 'çalar saat'] },
      { emojis: '🎧🎵', answer: 'Kulaklık', aliases: [] },
      { emojis: '🧊❄️', answer: 'Buzdolabı', aliases: ['buzdolabi'] },
      { emojis: '🧭🧭', answer: 'Pusula', aliases: [] },
      { emojis: '🔭🌌', answer: 'Teleskop', aliases: [] },
      { emojis: '🔬🦠', answer: 'Mikroskop', aliases: [] },
      { emojis: '📺📡', answer: 'Televizyon', aliases: ['tv'] },
      { emojis: '📻🎶', answer: 'Radyo', aliases: [] },
      { emojis: '🌡️🤒', answer: 'Termometre', aliases: ['derece'] },
      { emojis: '🔋⚡', answer: 'Pil', aliases: ['batarya', 'akü'] },
      { emojis: '💻⌨️', answer: 'Bilgisayar', aliases: ['laptop', 'dizüstü bilgisayar'] },
      { emojis: '☂️🌧️', answer: 'Şemsiye', aliases: [] },
      { emojis: '👓📖', answer: 'Gözlük', aliases: [] },
      { emojis: '🚀🌕', answer: 'Roket', aliases: ['uzay roketi', 'uzay aracı'] },
      { emojis: '🚁🌀', answer: 'Helikopter', aliases: [] },
      { emojis: '🚂💨', answer: 'Tren', aliases: ['lokomotif', 'buharlı tren'] },
      { emojis: '🚢🌊', answer: 'Gemi', aliases: ['vapur'] },
      { emojis: '🧵🪡', answer: 'Dikiş makinesi', aliases: ['dikiş makinasi'] },
      { emojis: '🧹🌪️', answer: 'Elektrikli süpürge', aliases: ['süpürge', 'elektrik süpürgesi'] },
      { emojis: '👕🫧', answer: 'Çamaşır makinesi', aliases: ['çamaşır makinasi'] },
      { emojis: '🍽️💦', answer: 'Bulaşık makinesi', aliases: ['bulaşık makinasi'] },
      { emojis: '🧥🤐', answer: 'Fermuar', aliases: [] },
      { emojis: '🖨️📚', answer: 'Matbaa', aliases: ['baskı makinesi'] }
    ];

    let emojiGuessState = {
      order: [],
      index: 0,
      score: 0,
      answeredCurrent: false,
      lastQuestionAnswer: ''
    };

    const DEFAULT_ACCENT_COLOR = '#f59e0b';
    const ACCENT_PRESETS = [
      { id: 'orange', name: 'Varsayılan Turuncu', hex: '#f59e0b' },
      { id: 'electric_blue', name: 'Elektrik Mavisi', hex: '#2563eb' },
      { id: 'emerald_green', name: 'Zümrüt Yeşili', hex: '#10b981' },
      { id: 'royal_purple', name: 'Mor / Eflatun', hex: '#8b5cf6' },
      { id: 'coral_red', name: 'Mercan Kırmızısı', hex: '#f43f5e' },
      { id: 'sunset_pink', name: 'Gün Batımı Pembesi', hex: '#ec4899' }
    ];
    let currentAccentColor = DEFAULT_ACCENT_COLOR;
    let ttsState = {
      status: 'idle',
      rate: 1.0,
      voices: [],
      selectedVoiceURI: '',
      currentItemKey: null
    };
    let audioReelsState = {
      currentIndex: 0,
      isPlaying: false,
      isPaused: false,
      hasError: false,
      needsUserGesture: false,
      speechUnlocked: false,
      playToken: 0,
      isTransitioning: false,
      utterance: null,
      fallbackTimer: null,
      startWatchdog: null
    };

    const AVATAR_GALLERY = [
      {
        id: 'ava_explorer_f',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#FDE68A"/>
          <circle cx="50" cy="54" r="38" fill="#F59E0B" opacity="0.18"/>
          <path d="M22 44 C20 22, 80 22, 78 44 L80 68 C72 74, 28 74, 20 68 Z" fill="#3B2F2F"/>
          <path d="M24 94 C26 76, 74 76, 76 94 Z" fill="#F97316"/>
          <path d="M40 76 L50 86 L60 76 Z" fill="#FED7AA"/>
          <rect x="43" y="64" width="14" height="14" rx="6" fill="#FDBA74"/>
          <circle cx="32" cy="48" r="5" fill="#FDBA74"/>
          <circle cx="68" cy="48" r="5" fill="#FDBA74"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#FED7AA"/>
          <path d="M30 42 C32 25, 68 25, 70 42 C62 34, 42 35, 30 42 Z" fill="#3B2F2F"/>
          <circle cx="42" cy="48" r="2.6" fill="#1F2937"/>
          <circle cx="58" cy="48" r="2.6" fill="#1F2937"/>
          <circle cx="42.8" cy="47.2" r="0.9" fill="#FFFFFF"/>
          <circle cx="58.8" cy="47.2" r="0.9" fill="#FFFFFF"/>
          <circle cx="37" cy="53" r="3.2" fill="#FB7185" opacity="0.45"/>
          <circle cx="63" cy="53" r="3.2" fill="#FB7185" opacity="0.45"/>
          <path d="M45 57 Q50 62 55 57" stroke="#9A3412" stroke-width="2.4" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_inventor_m',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#DBEAFE"/>
          <path d="M23 94 C26 75, 74 75, 77 94 Z" fill="#2563EB"/>
          <path d="M41 75 L50 85 L59 75 Z" fill="#FFFFFF"/>
          <rect x="43" y="63" width="14" height="14" rx="6" fill="#F3B88C"/>
          <circle cx="32" cy="49" r="5" fill="#F3B88C"/>
          <circle cx="68" cy="49" r="5" fill="#F3B88C"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#F8C9A4"/>
          <path d="M30 40 C28 20, 72 18, 70 40 C65 30, 54 31, 46 27 C39 32, 34 33, 30 40 Z" fill="#1E293B"/>
          <circle cx="42" cy="48" r="6.2" stroke="#1E293B" stroke-width="2.2" fill="#FFFFFF" fill-opacity="0.35"/>
          <circle cx="58" cy="48" r="6.2" stroke="#1E293B" stroke-width="2.2" fill="#FFFFFF" fill-opacity="0.35"/>
          <line x1="48.2" y1="48" x2="51.8" y2="48" stroke="#1E293B" stroke-width="2.2"/>
          <circle cx="42" cy="48" r="2.3" fill="#1E293B"/>
          <circle cx="58" cy="48" r="2.3" fill="#1E293B"/>
          <path d="M45 58 Q50 61.5 55 58" stroke="#7C2D12" stroke-width="2.3" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_scientist_f',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#FCE7F3"/>
          <circle cx="50" cy="21" r="11" fill="#7C2D12"/>
          <path d="M23 94 C26 75, 74 75, 77 94 Z" fill="#0D9488"/>
          <path d="M40 75 L50 86 L60 75 Z" fill="#CCFBF1"/>
          <rect x="43" y="63" width="14" height="14" rx="6" fill="#E5A97E"/>
          <circle cx="32" cy="49" r="5" fill="#E5A97E"/>
          <circle cx="68" cy="49" r="5" fill="#E5A97E"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#F1BA92"/>
          <path d="M31 41 C32 24, 68 24, 69 41 C60 33, 40 33, 31 41 Z" fill="#7C2D12"/>
          <circle cx="42" cy="48" r="2.6" fill="#1F2937"/>
          <circle cx="58" cy="48" r="2.6" fill="#1F2937"/>
          <circle cx="42.8" cy="47.2" r="0.9" fill="#FFFFFF"/>
          <circle cx="58.8" cy="47.2" r="0.9" fill="#FFFFFF"/>
          <circle cx="36.5" cy="53" r="3" fill="#F43F5E" opacity="0.4"/>
          <circle cx="63.5" cy="53" r="3" fill="#F43F5E" opacity="0.4"/>
          <path d="M44 56.5 C46 61.5, 54 61.5, 56 56.5 Z" fill="#BE123C"/>
        </svg>`
      },
      {
        id: 'ava_aviator_m',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#DCFCE7"/>
          <path d="M23 94 C26 75, 74 75, 77 94 Z" fill="#15803D"/>
          <rect x="38" y="74" width="24" height="9" rx="4.5" fill="#FACC15"/>
          <rect x="43" y="63" width="14" height="14" rx="6" fill="#C68652"/>
          <circle cx="32" cy="49" r="5" fill="#C68652"/>
          <circle cx="68" cy="49" r="5" fill="#C68652"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#D99B66"/>
          <path d="M30 39 C30 22, 70 22, 70 39 L67 35 C58 32, 42 32, 33 35 Z" fill="#1C1917"/>
          <rect x="35" y="25" width="30" height="8" rx="4" fill="#92400E"/>
          <circle cx="42" cy="30" r="3.5" fill="#38BDF8" stroke="#F8FAFC" stroke-width="1.5"/>
          <circle cx="58" cy="30" r="3.5" fill="#38BDF8" stroke="#F8FAFC" stroke-width="1.5"/>
          <circle cx="42" cy="49" r="2.6" fill="#1C1917"/>
          <circle cx="58" cy="49" r="2.6" fill="#1C1917"/>
          <path d="M45 58 Q50 62 55 58" stroke="#78350F" stroke-width="2.4" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_artist_f',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#EDE9FE"/>
          <path d="M24 94 C26 75, 74 75, 76 94 Z" fill="#7C3AED"/>
          <rect x="43" y="63" width="14" height="14" rx="6" fill="#FDBA74"/>
          <circle cx="32" cy="49" r="5" fill="#FDBA74"/>
          <circle cx="68" cy="49" r="5" fill="#FDBA74"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#FED7AA"/>
          <path d="M31 41 C31 24, 69 24, 69 41 C61 35, 39 35, 31 41 Z" fill="#4C1D95"/>
          <ellipse cx="53" cy="24" rx="20" ry="7" transform="rotate(-12 53 24)" fill="#EC4899"/>
          <circle cx="42" cy="49" r="2.6" fill="#1F2937"/>
          <circle cx="58" cy="49" r="2.6" fill="#1F2937"/>
          <circle cx="42.8" cy="48.2" r="0.9" fill="#FFFFFF"/>
          <circle cx="58.8" cy="48.2" r="0.9" fill="#FFFFFF"/>
          <path d="M46 57.5 Q50 61 54 57.5" stroke="#9D174D" stroke-width="2.3" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_astronaut_m',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#E0F2FE"/>
          <path d="M22 94 C24 74, 76 74, 78 94 Z" fill="#F8FAFC"/>
          <path d="M35 76 L50 88 L65 76" stroke="#F97316" stroke-width="3.5" fill="none"/>
          <circle cx="50" cy="47" r="26" fill="#FFFFFF" stroke="#CBD5E1" stroke-width="2.5"/>
          <rect x="33" y="29" width="34" height="36" rx="17" fill="#F8C9A4"/>
          <path d="M33 41 C35 28, 65 28, 67 41 C59 35, 41 35, 33 41 Z" fill="#92400E"/>
          <circle cx="42" cy="48" r="2.5" fill="#1E293B"/>
          <circle cx="58" cy="48" r="2.5" fill="#1E293B"/>
          <path d="M45 56 Q50 60 55 56" stroke="#7C2D12" stroke-width="2.2" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_botanist_f',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#FEF3C7"/>
          <circle cx="25" cy="46" r="10" fill="#1F2937"/>
          <circle cx="75" cy="46" r="10" fill="#1F2937"/>
          <circle cx="23" cy="60" r="9" fill="#1F2937"/>
          <circle cx="77" cy="60" r="9" fill="#1F2937"/>
          <path d="M23 94 C26 75, 74 75, 77 94 Z" fill="#10B981"/>
          <rect x="43" y="63" width="14" height="14" rx="6" fill="#A1623B"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#B87348"/>
          <path d="M30 41 C31 23, 69 23, 70 41 C61 33, 39 33, 30 41 Z" fill="#1F2937"/>
          <circle cx="42" cy="49" r="2.6" fill="#111827"/>
          <circle cx="58" cy="49" r="2.6" fill="#111827"/>
          <circle cx="42.8" cy="48.2" r="0.9" fill="#FFFFFF"/>
          <circle cx="58.8" cy="48.2" r="0.9" fill="#FFFFFF"/>
          <path d="M44 57 C47 61.5, 53 61.5, 56 57" stroke="#451A03" stroke-width="2.4" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_engineer_m',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#FFEDD5"/>
          <path d="M23 94 C26 75, 74 75, 77 94 Z" fill="#EA580C"/>
          <rect x="43" y="63" width="14" height="14" rx="6" fill="#F3B88C"/>
          <circle cx="32" cy="49" r="5" fill="#F3B88C"/>
          <circle cx="68" cy="49" r="5" fill="#F3B88C"/>
          <rect x="32" y="28" width="36" height="40" rx="18" fill="#F8C9A4"/>
          <path d="M29 37 C30 18, 70 18, 71 37 Z" fill="#FACC15"/>
          <rect x="26" y="35" width="48" height="4.5" rx="2.2" fill="#EAB308"/>
          <circle cx="42" cy="49" r="2.6" fill="#1E293B"/>
          <circle cx="58" cy="49" r="2.6" fill="#1E293B"/>
          <path d="M45 58 Q50 62 55 58" stroke="#7C2D12" stroke-width="2.4" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_blonde_long_f',
        name: '',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <circle cx="50" cy="50" r="50" fill="#FEF9C3"/>
          <path d="M21 44 C19 20, 81 20, 79 44 L83 84 C74 90, 26 90, 17 84 Z" fill="#FACC15"/>
          <path d="M25 46 C24 27, 76 27, 75 46 L77 78 C69 83, 31 83, 23 78 Z" fill="#EAB308" opacity="0.45"/>
          <path d="M24 94 C26 76, 74 76, 76 94 Z" fill="#EC4899"/>
          <path d="M40 76 L50 86 L60 76 Z" fill="#FCE7F3"/>
          <rect x="43" y="64" width="14" height="14" rx="6" fill="#FDBA74"/>
          <circle cx="32" cy="49" r="5" fill="#FDBA74"/>
          <circle cx="68" cy="49" r="5" fill="#FDBA74"/>
          <rect x="32" y="29" width="36" height="39" rx="18" fill="#FED7AA"/>
          <path d="M30 42 C32 24, 68 24, 70 42 C61 34, 39 34, 30 42 Z" fill="#FACC15"/>
          <circle cx="42" cy="49" r="2.7" fill="#5C3A21"/>
          <circle cx="58" cy="49" r="2.7" fill="#5C3A21"/>
          <circle cx="42.8" cy="48.1" r="0.95" fill="#FFFFFF"/>
          <circle cx="58.8" cy="48.1" r="0.95" fill="#FFFFFF"/>
          <circle cx="37" cy="54" r="3" fill="#FB7185" opacity="0.4"/>
          <circle cx="63" cy="54" r="3" fill="#FB7185" opacity="0.4"/>
          <path d="M45 58 Q50 62.5 55 58" stroke="#9A3412" stroke-width="2.3" stroke-linecap="round" fill="none"/>
        </svg>`
      },
      {
        id: 'ava_chick_mascot',
        name: 'Dufy özel avatar',
        svg: `<svg viewBox="0 0 200 200" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
          <rect width="200" height="200" fill="#F4C427"/>
          <path d="M21 57 C25 43, 39 36, 51 39 C56 41, 56 48, 50 50 C40 52, 30 55, 24 60 C22 61, 20 59, 21 57 Z" fill="#A96917"/>
          <path d="M179 57 C175 43, 161 36, 149 39 C144 41, 144 48, 150 50 C160 52, 170 55, 176 60 C178 61, 180 59, 179 57 Z" fill="#A96917"/>
          <ellipse cx="37" cy="100" rx="25" ry="27" fill="#7D4912"/>
          <ellipse cx="37" cy="103" rx="25" ry="25" fill="#F9F7F1"/>
          <ellipse cx="45" cy="104" rx="16.5" ry="22.5" fill="#3B2312"/>
          <circle cx="51" cy="93" r="4.8" fill="#FFFFFF"/>
          <ellipse cx="163" cy="100" rx="25" ry="27" fill="#7D4912"/>
          <ellipse cx="163" cy="103" rx="25" ry="25" fill="#F9F7F1"/>
          <ellipse cx="155" cy="104" rx="16.5" ry="22.5" fill="#3B2312"/>
          <circle cx="149" cy="93" r="4.8" fill="#FFFFFF"/>
          <path d="M56 151 C74 174, 126 174, 144 151 C124 143, 76 143, 56 151 Z" fill="#E36518"/>
          <path d="M100 112 C116 112, 126 125, 138 131 C146 135, 156 136, 156 144 C156 151, 145 154, 133 153 C119 151, 111 146, 100 146 C89 146, 81 151, 67 153 C55 154, 44 151, 44 144 C44 136, 54 135, 62 131 C74 125, 84 112, 100 112 Z" fill="#F4841F"/>
          <ellipse cx="88" cy="129" rx="2.6" ry="4.2" transform="rotate(28 88 129)" fill="#CE6114"/>
          <ellipse cx="112" cy="129" rx="2.6" ry="4.2" transform="rotate(-28 112 129)" fill="#CE6114"/>
        </svg>`
      },
      {
        id: 'ava_none_silhouette',
        name: 'Avatar yok',
        svg: `<svg viewBox="0 0 100 100" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Avatar yok">
          <circle cx="50" cy="50" r="50" fill="#cccccc"/>
          <circle cx="50" cy="37" r="15.5" fill="#969696"/>
          <path d="M20 96 C22 67, 78 67, 80 96 Z" fill="#969696"/>
        </svg>`
      }
    ];

    let tempSelectedAvatarId = null;
    let setupSelectedAvatarId = 'ava_none_silhouette';

    function getAvatarById(avatarId) {
      return AVATAR_GALLERY.find(a => a.id === avatarId) || null;
    }

    function normalizeHexColor(hex) {
      if (!hex || typeof hex !== 'string') return DEFAULT_ACCENT_COLOR;
      let clean = hex.trim();
      if (!clean.startsWith('#')) clean = '#' + clean;
      if (/^#[0-9a-fA-F]{3}$/.test(clean)) {
        clean = '#' + clean[1] + clean[1] + clean[2] + clean[2] + clean[3] + clean[3];
      }
      return /^#[0-9a-fA-F]{6}$/.test(clean) ? clean.toLowerCase() : DEFAULT_ACCENT_COLOR;
    }

    function hexToRgb(hex) {
      const valid = normalizeHexColor(hex).slice(1);
      return {
        r: parseInt(valid.slice(0, 2), 16),
        g: parseInt(valid.slice(2, 4), 16),
        b: parseInt(valid.slice(4, 6), 16)
      };
    }

    function adjustHexBrightness(hex, factor) {
      const { r, g, b } = hexToRgb(hex);
      const clamp = (v) => Math.max(0, Math.min(255, Math.round(v)));
      const nr = factor >= 0 ? clamp(r + (255 - r) * factor) : clamp(r * (1 + factor));
      const ng = factor >= 0 ? clamp(g + (255 - g) * factor) : clamp(g * (1 + factor));
      const nb = factor >= 0 ? clamp(b + (255 - b) * factor) : clamp(b * (1 + factor));
      return '#' + [nr, ng, nb].map(x => x.toString(16).padStart(2, '0')).join('');
    }

    function getAccessibleContrastText(hex) {
      const { r, g, b } = hexToRgb(hex);
      const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
      return luminance > 0.68 ? '#18181b' : '#ffffff';
    }

    function applyAccentTheme(hexColor) {
      const isPlus = Boolean(currentUser && currentUser.isPlus);
      const effectiveHex = isPlus ? normalizeHexColor(hexColor) : DEFAULT_ACCENT_COLOR;
      currentAccentColor = effectiveHex;

      const { r, g, b } = hexToRgb(effectiveHex);
      const hoverHex = adjustHexBrightness(effectiveHex, -0.14);
      const lightHex = adjustHexBrightness(effectiveHex, 0.22);
      const softHex = adjustHexBrightness(effectiveHex, 0.84);
      const textOnSoftHex = adjustHexBrightness(effectiveHex, -0.28);
      const contrastHex = getAccessibleContrastText(effectiveHex);

      const root = document.documentElement;
      root.style.setProperty('--accent-color', effectiveHex);
      root.style.setProperty('--accent-hover', hoverHex);
      root.style.setProperty('--accent-light', lightHex);
      root.style.setProperty('--accent-soft', softHex);
      root.style.setProperty('--accent-soft-dark', `rgba(${r}, ${g}, ${b}, 0.24)`);
      root.style.setProperty('--accent-text-on-soft', textOnSoftHex);
      root.style.setProperty('--accent-text-on-soft-dark', lightHex);
      root.style.setProperty('--accent-contrast', contrastHex);
      root.style.setProperty('--accent-rgb', `${r}, ${g}, ${b}`);
    }

    function loadAccentColorPreference() {
      const isPlus = Boolean(currentUser && currentUser.isPlus);
      if (!isPlus) {
        applyAccentTheme(DEFAULT_ACCENT_COLOR);
        return;
      }
      const userAccent = currentUser && currentUser.accentColor;
      const storedAccent = localStorage.getItem('kimbuldu_accent_color');
      applyAccentTheme(userAccent || storedAccent || DEFAULT_ACCENT_COLOR);
    }

    function selectAccentColor(hexColor) {
      if (!currentUser || !currentUser.isPlus) {
        openPlusModal();
        return;
      }

      const normalized = normalizeHexColor(hexColor);
      currentUser.accentColor = normalized;
      localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));
      localStorage.setItem('kimbuldu_accent_color', normalized);

      applyAccentTheme(normalized);
      renderAccentCustomizer();
    }

    function resetAccentColor() {
      if (!currentUser || !currentUser.isPlus) {
        openPlusModal();
        return;
      }

      currentUser.accentColor = DEFAULT_ACCENT_COLOR;
      localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));
      localStorage.setItem('kimbuldu_accent_color', DEFAULT_ACCENT_COLOR);

      applyAccentTheme(DEFAULT_ACCENT_COLOR);
      renderAccentCustomizer();
      showNotification('Vurgu rengi varsayılan turuncuya sıfırlandı.', 'crown');
    }

    function renderAccentCustomizer() {
      const container = document.getElementById('accent-customizer-card');
      if (!container) return;

      const isPlus = Boolean(currentUser && currentUser.isPlus);
      const activeHex = isPlus ? normalizeHexColor(currentAccentColor) : DEFAULT_ACCENT_COLOR;
      const activePreset = ACCENT_PRESETS.find(p => p.hex === activeHex);

      container.innerHTML = `
        <div class="flex items-center justify-between gap-2">
          <div class="flex items-center gap-2 min-w-0">
            <div class="w-8 h-8 rounded-xl bg-amber-100 dark:bg-amber-950/60 text-amber-600 dark:text-amber-400 flex items-center justify-center shrink-0">
              <i data-lucide="palette" class="w-4 h-4"></i>
            </div>
            <div class="min-w-0">
              <h4 class="text-xs font-black text-stone-900 dark:text-white truncate">Buton ve Vurgu Rengi</h4>
              <p class="text-[10px] text-stone-500 dark:text-zinc-400 truncate">
                ${isPlus ? (activePreset ? activePreset.name : `Özel Renk (${activeHex.toUpperCase()})`) : 'Uygulamanın ana tema rengini özelleştir'}
              </p>
            </div>
          </div>

          ${isPlus ? '' : `
            <button type="button" onclick="openPlusModal(event)" class="px-2.5 py-1 rounded-full bg-gradient-to-r from-[#ef4444] via-[#f97316] to-[#fb923c] text-white text-[10px] font-extrabold flex items-center gap-1 shadow-xs shrink-0">
              <i data-lucide="lock" class="w-3 h-3"></i>
              <span>Plus Özel</span>
            </button>
          `}
        </div>

        <div class="grid grid-cols-6 gap-2 pt-1">
          ${ACCENT_PRESETS.map(preset => {
            const isSelected = activeHex === preset.hex;
            return `
              <button
                type="button"
                onclick="${isPlus ? `selectAccentColor('${preset.hex}')` : 'openPlusModal(event)'}"
                title="${preset.name}"
                aria-label="${preset.name}"
                style="background-color: ${preset.hex} !important;"
                class="h-10 rounded-xl flex items-center justify-center relative transition-transform active:scale-90 ${isSelected ? 'ring-2 ring-offset-2 ring-stone-900 dark:ring-white dark:ring-offset-zinc-900 scale-[1.03]' : 'opacity-90 hover:opacity-100'}"
              >
                ${!isPlus && preset.hex !== DEFAULT_ACCENT_COLOR ? `
                  <i data-lucide="lock" class="w-3.5 h-3.5 text-white drop-shadow"></i>
                ` : (isSelected ? `
                  <i data-lucide="check" class="w-4 h-4 text-white drop-shadow"></i>
                ` : '')}
              </button>
            `;
          }).join('')}
        </div>

        ${isPlus ? `
          <div class="pt-2 border-t border-stone-100 dark:border-zinc-800 flex items-center justify-between gap-2">
            <label class="flex items-center gap-2 cursor-pointer px-3 py-2 rounded-xl bg-stone-100 dark:bg-zinc-800 text-stone-800 dark:text-stone-200 text-[11px] font-bold hover:bg-stone-200/80 dark:hover:bg-zinc-700/80 transition-colors">
              <input
                type="color"
                value="${activeHex}"
                oninput="selectAccentColor(this.value)"
                onchange="selectAccentColor(this.value)"
                class="w-5 h-5 rounded-md border-0 p-0 bg-transparent cursor-pointer"
              />
              <span>Özel Renk Seç</span>
            </label>

            <button
              type="button"
              onclick="resetAccentColor()"
              class="px-3 py-2 rounded-xl bg-stone-100 dark:bg-zinc-800 text-stone-700 dark:text-stone-300 text-[11px] font-bold hover:bg-stone-200 dark:hover:bg-zinc-700 transition-colors flex items-center gap-1"
            >
              <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
              <span>Varsayılana Sıfırla</span>
            </button>
          </div>
        ` : `
          <div onclick="openPlusModal(event)" class="cursor-pointer pt-2 border-t border-stone-100 dark:border-zinc-800 flex items-center justify-between text-[11px] font-bold text-stone-600 dark:text-zinc-300">
            <span class="flex items-center gap-1.5">
              <i data-lucide="sparkles" class="w-3.5 h-3.5 text-amber-500"></i>
              <span>Standart temadan sıkıldın mı? Plus’ı ücretsiz dene!</span>
            </span>
            <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400"></i>
          </div>
        `}
      `;

      if (window.lucide) lucide.createIcons();
    }

    function showNotification(message, iconType = 'crown') {
      const toast = document.getElementById('plus-toast');
      const toastBox = document.getElementById('plus-toast-box');
      const textEl = document.getElementById('plus-toast-text');
      const iconContainer = document.getElementById('toast-icon-container');
      if (!toast || !textEl) return;

      textEl.textContent = message;
      if (toastBox) {
        if (iconType === 'error') {
          toastBox.className = "bg-rose-600 text-white px-4 py-3.5 rounded-2xl shadow-2xl border border-rose-400/60 flex items-center gap-3";
        } else {
          toastBox.className = "bg-zinc-900 dark:bg-white text-white dark:text-zinc-900 px-4 py-3.5 rounded-2xl shadow-2xl border border-zinc-700/50 dark:border-stone-200 flex items-center gap-3";
        }
      }
      if (iconContainer) {
        if (iconType === 'error') {
          iconContainer.innerHTML = `<i data-lucide="x-circle" class="w-6 h-6 text-white"></i>`;
        } else if (iconType === 'alert') {
          iconContainer.innerHTML = `<i data-lucide="alert-circle" class="w-5 h-5 text-amber-400"></i>`;
        } else {
          iconContainer.innerHTML = `
            <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M3 8l4 9h10l4-9-5 4-4-6-4 6-5-4z" />
              <line x1="7" y1="20" x2="17" y2="20" stroke-width="2.6" />
            </svg>
          `;
        }
        if (window.lucide) lucide.createIcons();
      }

      toast.classList.remove('hidden');
      if (toastTimeout) clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toast.classList.add('hidden');
      }, 3800);
    }

    function showSetupScreen() {
      stopAudioReelsSpeech();
      document.getElementById('app-header')?.classList.add('hidden');
      document.getElementById('app-nav')?.classList.add('hidden');
      document.getElementById('screen-setup')?.classList.remove('hidden');
      ['discover', 'audioreels', 'search', 'quiz', 'profile'].forEach(t => {
        document.getElementById(`tab-${t}`)?.classList.add('hidden');
      });
    }

    function showMainApp() {
      document.getElementById('screen-setup')?.classList.add('hidden');
      document.getElementById('app-header')?.classList.remove('hidden');
      document.getElementById('app-nav')?.classList.remove('hidden');

      if (currentUser) {
        document.getElementById('profile-display-name').textContent = currentUser.name;
        document.getElementById('profile-display-email').textContent = currentUser.email;
        applyUserAvatarUI();
        applyPlusUI();
      }
      updateDiscoverWelcomeBanner();
      loadAccentColorPreference();
      renderAccentCustomizer();
      renderDailyInvention(true);
      renderPopularList();
      initCrumbyTab();
      renderCollection();
      updateProfileStats();
      initQuiz();
      switchTab('discover');
    }

    function applyPlusUI() {
      const isPlus = Boolean(currentUser && currentUser.isPlus);
      const isVerified = Boolean(currentUser && currentUser.isVerified);
      const crownEl = document.getElementById('profile-plus-crown');
      const verifiedEl = document.getElementById('profile-verified-badge');
      const headerPlusBtn = document.getElementById('header-plus-btn');
      const headerManagePlusBtn = document.getElementById('header-manage-plus-btn');
      const inventorBtnWrapper = document.getElementById('inventor-proof-btn-wrapper');
      const foundBtnWrapper = document.getElementById('found-invention-btn-wrapper');

      const hideProofButtons = isVerified;
      if (inventorBtnWrapper) {
        inventorBtnWrapper.classList.toggle('hidden', hideProofButtons);
      }
      if (foundBtnWrapper) {
        foundBtnWrapper.classList.toggle('hidden', hideProofButtons);
      }

      if (verifiedEl) {
        if (isVerified) {
          verifiedEl.classList.remove('hidden');
        } else {
          verifiedEl.classList.add('hidden');
        }
      }

      if (crownEl) {
        if (isPlus && !isVerified) {
          crownEl.classList.remove('hidden');
        } else {
          crownEl.classList.add('hidden');
        }
      }

      if (isPlus) {
        if (headerPlusBtn) headerPlusBtn.classList.add('hidden');
        if (headerManagePlusBtn) headerManagePlusBtn.classList.remove('hidden');
      } else {
        if (headerPlusBtn) headerPlusBtn.classList.remove('hidden');
        if (headerManagePlusBtn) headerManagePlusBtn.classList.add('hidden');
      }

      loadAccentColorPreference();
      renderAccentCustomizer();
      updateQuizHeartsUI();
    }

    function openPlusModal(e) {
      if (e) e.preventDefault();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full h-full max-w-none bg-gradient-to-r from-[#ff3b30] via-[#ff5e3a] to-[#ff8c42] rounded-none shadow-2xl overflow-y-auto flex flex-col justify-between text-white";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="max-w-md mx-auto w-full flex flex-col justify-between min-h-full py-5">
          <div class="space-y-4">
            <!-- Üst Kapatma Butonu ve Ana Başlık -->
            <div class="relative px-4 pt-1 text-center">
              <button type="button" onclick="closeModal()" class="absolute right-4 top-0 p-1.5 rounded-full bg-white/15 text-white hover:bg-white/25" aria-label="Kapat">
                <i data-lucide="x" class="w-5 h-5"></i>
              </button>
              <h2 class="text-2xl sm:text-3xl font-black tracking-tight text-white leading-tight pt-4">Plus sınırlı süre ücretsiz!</h2>
              <p class="text-2xl font-normal text-white pt-4 pb-1">Avantajları:</p>
            </div>

            <!-- Kalın Beyaz Ayırıcı Çizgi -->
            <div class="h-1.5 bg-white w-full"></div>

            <!-- Avantajlar Listesi -->
            <div class="divide-y divide-stone-900/60">
              <!-- 1. Plus rozeti -->
              <div class="px-4 py-3.5 space-y-1">
                <div class="flex items-center gap-3">
                  <svg class="w-12 h-12 text-white shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                    <path d="M3 8l4 9h10l4-9-5 4-4-6-4 6-5-4z" />
                    <line x1="7" y1="20" x2="17" y2="20" stroke-width="2.5" />
                  </svg>
                  <h3 class="text-3xl font-black text-white tracking-tight">Plus rozeti</h3>
                </div>
                <p class="text-sm font-normal text-white/95">Profilinizde adınızın yanında gözükür.</p>
              </div>

              <!-- 2. Reklamsız -->
              <div class="px-4 py-3.5 flex items-center gap-3">
                <div class="relative w-14 h-14 rounded-full bg-white border-[4px] border-[#ef233c] flex flex-col items-center justify-center shrink-0 overflow-hidden shadow-xs">
                  <span class="text-[11px] font-black text-stone-950 leading-none">No</span>
                  <span class="text-[11px] font-black text-stone-950 leading-none mt-0.5">Ads</span>
                  <div class="absolute w-14 h-[4px] bg-[#ef233c] rotate-45"></div>
                </div>
                <div class="space-y-0.5">
                  <h3 class="text-3xl font-black text-white tracking-tight leading-none">Reklamsız</h3>
                  <p class="text-xs font-normal text-white/95 pt-1">Sıfır reklam ile daha iyi bir deneyim.</p>
                </div>
              </div>

              <!-- 3. Daha çok yapay zeka kredisi -->
              <div class="px-4 py-3.5 flex items-center gap-3">
                <svg class="w-14 h-14 text-white shrink-0" viewBox="0 0 24 24" fill="currentColor">
                  <path d="M12 1.5C12.3 7.8 16.2 11.7 22.5 12C16.2 12.3 12.3 16.2 12 22.5C11.7 16.2 7.8 12.3 1.5 12C7.8 11.7 11.7 7.8 12 1.5Z"/>
                </svg>
                <div class="space-y-0.5">
                  <h3 class="text-lg font-black text-white tracking-tight leading-snug">Daha çok yapay zeka kredisi</h3>
                  <p class="text-xs font-normal text-white/95 text-center leading-snug">Crumby’nin mevcut kredisini, daha çok soru için daha çok kredi hakkı.</p>
                </div>
              </div>

              <!-- 4. Renk temasını değiştir -->
              <div class="px-4 py-3.5 flex items-center gap-3">
                <svg class="w-14 h-14 text-white shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="13.5" cy="6.5" r="1.2" fill="currentColor" stroke="none" />
                  <circle cx="17.5" cy="10.5" r="1.2" fill="currentColor" stroke="none" />
                  <circle cx="8.5" cy="7.5" r="1.2" fill="currentColor" stroke="none" />
                  <circle cx="6.5" cy="12.5" r="1.2" fill="currentColor" stroke="none" />
                  <path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.926 0 1.648-.746 1.648-1.688 0-.437-.18-.835-.437-1.125-.29-.289-.438-.652-.438-1.125a1.64 1.64 0 0 1 1.668-1.668h1.996c3.051 0 5.555-2.503 5.555-5.554C21.965 6.012 17.461 2 12 2z" />
                </svg>
                <div class="space-y-0.5">
                  <h3 class="text-lg font-black text-white tracking-tight leading-snug">Renk temasını değiştir</h3>
                  <p class="text-xs font-normal text-white/95 leading-snug">Birden fazla renkle uygulama renk temasını değiştirin.</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Alt Ücretsiz Başlat Butonu -->
          <div class="px-4 pt-5 pb-3">
            <button type="button" onclick="activatePlus()" class="w-full py-4 rounded-full bg-white text-stone-950 font-black text-base shadow-xl active:scale-95 transition-transform">
              Plus’ı ücretsiz başlat!
            </button>
          </div>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function openEditProfileModal(e) {
      if (e) e.preventDefault();
      if (!currentUser) return;

      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <h3 class="text-base font-black text-stone-900 dark:text-white">Profili Düzenle</h3>
            <button type="button" onclick="closeModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <div class="flex items-center justify-between bg-stone-50 dark:bg-zinc-800/70 p-3 rounded-2xl border border-stone-200/70 dark:border-zinc-700/60">
            <span class="text-xs font-bold text-stone-700 dark:text-stone-200">Yeni avatar, yeni başlangıçlar.</span>
            <button type="button" onclick="openEditAvatarPickerModal()" class="px-3.5 py-2 rounded-xl bg-amber-500 text-white font-bold text-xs shadow-xs active:scale-95 transition-transform">
              Avatarımı Değiştir
            </button>
          </div>

          <div>
            <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">Ad Soyad</label>
            <input type="text" id="edit-name" oninput="validateNameLimit('edit-name', 'edit-name-error')" value="${currentUser.name || ''}" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
            <p id="edit-name-error" class="${(currentUser.name || '').trim().length > 18 ? 'flex' : 'hidden'} mt-1.5 text-xs font-bold text-rose-600 dark:text-rose-400 items-center gap-1">
              <i data-lucide="alert-circle" class="w-3.5 h-3.5 shrink-0"></i>
              <span>Lütfen harf sınırını aşmayınız.</span>
            </p>
          </div>

          <div>
            <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">E-Posta Adresi</label>
            <input type="email" id="edit-email" value="${currentUser.email || ''}" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
          </div>

          <button type="button" onclick="saveEditedProfile()" class="w-full py-3 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
            Değişiklikleri Kaydet
          </button>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function openEditAvatarPickerModal() {
      tempSelectedAvatarId = (currentUser && currentUser.avatarId) || AVATAR_GALLERY[0].id;
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <div>
              <h3 class="text-base font-extrabold text-stone-900 dark:text-white">Avatarımı Değiştir</h3>
            </div>
            <button type="button" onclick="openEditProfileModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <div id="avatar-grid" class="grid grid-cols-4 gap-3 py-1">
            ${AVATAR_GALLERY.map(ava => {
              const isSelected = ava.id === tempSelectedAvatarId;
              return `
                <div onclick="selectAvatarOption('${ava.id}')" data-avatar-id="${ava.id}" class="avatar-grid-item cursor-pointer flex flex-col items-center justify-center gap-1.5 p-2 rounded-2xl border-2 transition-all ${isSelected ? 'border-amber-500 bg-amber-50/80 dark:bg-amber-950/40 scale-[1.03] shadow-sm' : 'border-transparent bg-stone-50 dark:bg-zinc-800/70 hover:border-stone-200 dark:hover:border-zinc-700'}">
                  <div class="w-14 h-14 rounded-full overflow-hidden shadow-xs relative shrink-0">
                    ${ava.svg}
                  </div>
                  <span class="text-[10px] font-bold text-center leading-tight text-stone-700 dark:text-stone-200 line-clamp-2">${ava.name}</span>
                </div>
              `;
            }).join('')}
          </div>

          <div class="flex items-center gap-2.5 pt-2">
            <button type="button" onclick="openEditProfileModal()" class="flex-1 py-3 rounded-xl bg-stone-100 dark:bg-zinc-800 text-stone-700 dark:text-stone-300 font-bold text-xs active:scale-95 transition-transform">
              İptal
            </button>
            <button type="button" onclick="confirmEditSelectedAvatar()" class="flex-1 py-3 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-xs shadow-md active:scale-95 transition-transform">
              Avatarı Kullan
            </button>
          </div>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function selectAvatarOption(avatarId) {
      tempSelectedAvatarId = avatarId;
      document.querySelectorAll('.avatar-grid-item').forEach(el => {
        const id = el.getAttribute('data-avatar-id');
        if (id === avatarId) {
          el.className = "avatar-grid-item cursor-pointer flex flex-col items-center justify-center gap-1.5 p-2 rounded-2xl border-2 transition-all border-amber-500 bg-amber-50/80 dark:bg-amber-950/40 scale-[1.03] shadow-sm";
        } else {
          el.className = "avatar-grid-item cursor-pointer flex flex-col items-center justify-center gap-1.5 p-2 rounded-2xl border-2 transition-all border-transparent bg-stone-50 dark:bg-zinc-800/70 hover:border-stone-200 dark:hover:border-zinc-700";
        }
      });
    }

    function confirmEditSelectedAvatar() {
      if (currentUser && tempSelectedAvatarId) {
        currentUser.avatarId = tempSelectedAvatarId === 'ava_none_silhouette' ? null : tempSelectedAvatarId;
        localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));
        applyUserAvatarUI();
        showNotification(
          currentUser.avatarId ? 'Avatar güncellendi!' : 'Avatar kaldırıldı.',
          'crown'
        );
      }
      openEditProfileModal();
    }

    function setupSelectedAvatar(avatarId) {
      setupSelectedAvatarId = avatarId === 'ava_none_silhouette' ? null : avatarId;
      const previewEl = document.getElementById('setup-avatar-preview');
      const selected = getAvatarById(avatarId) || getAvatarById('ava_none_silhouette');
      if (previewEl && selected) {
        previewEl.className = "w-20 h-20 rounded-full bg-[#cccccc] flex items-center justify-center shadow-md ring-2 ring-amber-500/50 overflow-hidden";
        previewEl.innerHTML = selected.svg;
      }
      closeModal();
    }

    function openSetupAvatarPickerModal() {
      const currentPick = setupSelectedAvatarId || 'ava_none_silhouette';
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <h3 class="text-base font-extrabold text-stone-900 dark:text-white">Avatar Seç</h3>
            <button type="button" onclick="closeModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>
          <div class="grid grid-cols-4 gap-3 py-1">
            ${AVATAR_GALLERY.map(ava => `
              <div onclick="setupSelectedAvatar('${ava.id}')" class="cursor-pointer flex flex-col items-center justify-center gap-1.5 p-2 rounded-2xl border-2 transition-all ${ava.id === currentPick ? 'border-amber-500 bg-amber-50/80 dark:bg-amber-950/40' : 'border-transparent bg-stone-50 dark:bg-zinc-800/70'}">
                <div class="w-14 h-14 rounded-full overflow-hidden shrink-0">${ava.svg}</div>
                <span class="text-[10px] font-bold text-center leading-tight text-stone-700 dark:text-stone-200 line-clamp-2">${ava.name}</span>
              </div>
            `).join('')}
          </div>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function applyUserAvatarUI() {
      const wrapper = document.getElementById('profile-avatar-wrapper');
      if (!wrapper || !currentUser) return;

      const selected = (currentUser.avatarId ? getAvatarById(currentUser.avatarId) : null) || getAvatarById('ava_none_silhouette');
      wrapper.className = "w-14 h-14 rounded-full bg-[#cccccc] flex items-center justify-center shadow-lg ring-2 ring-amber-500/40 overflow-hidden shrink-0";
      wrapper.innerHTML = selected ? selected.svg : '';
    }

    function saveEditedProfile() {
      if (!currentUser) return;
      const nameInput = document.getElementById('edit-name');
      const emailInput = document.getElementById('edit-email');
      const newName = nameInput ? nameInput.value.trim() : '';
      const newEmail = emailInput ? emailInput.value.trim() : '';

      if (!newName || !newEmail) {
        showNotification('Lütfen ad ve e-posta alanlarını doldurun.', 'alert');
        return;
      }

      if (newName.length > 18) {
        validateNameLimit('edit-name', 'edit-name-error');
        showNotification('18 Harf sınırını aştınız. Lütfen daha az harf seçiniz.', 'error');
        return;
      }

      currentUser.name = newName;
      currentUser.email = newEmail;
      localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));

      document.getElementById('profile-display-name').textContent = currentUser.name;
      document.getElementById('profile-display-email').textContent = currentUser.email;
      applyUserAvatarUI();
      updateDiscoverWelcomeBanner();
      closeModal();
      showNotification('Profil bilgileri güncellendi!', 'crown');
    }

    function getRealTimeCalendarParts() {
      const now = new Date();
      try {
        const parts = new Intl.DateTimeFormat('en-CA', {
          year: 'numeric',
          month: '2-digit',
          day: '2-digit',
          hour: '2-digit',
          minute: '2-digit',
          second: '2-digit',
          hour12: false
        }).formatToParts(now);

        const map = {};
        parts.forEach(p => {
          if (p.type !== 'literal') map[p.type] = p.value;
        });

        const yearNum = parseInt(map.year, 10) || now.getFullYear();
        const monthNum = parseInt(map.month, 10) || (now.getMonth() + 1);
        const dayNum = parseInt(map.day, 10) || now.getDate();
        const hourNum = parseInt(map.hour, 10) % 24;
        const minuteNum = parseInt(map.minute, 10) || 0;
        const secondNum = parseInt(map.second, 10) || 0;

        const mm = String(monthNum).padStart(2, '0');
        const dd = String(dayNum).padStart(2, '0');
        const dateLabelTr = new Intl.DateTimeFormat('tr-TR', {
          day: 'numeric',
          month: 'long',
          year: 'numeric'
        }).format(now);
        const shortDateTr = new Intl.DateTimeFormat('tr-TR', {
          day: 'numeric',
          month: 'long'
        }).format(now);
        const timeStr = `${String(hourNum).padStart(2, '0')}:${String(minuteNum).padStart(2, '0')}`;

        return {
          now,
          yearNum,
          monthNum,
          dayNum,
          hourNum,
          minuteNum,
          secondNum,
          mm,
          dd,
          key: `${mm}-${dd}`,
          fullDayKey: `${yearNum}-${mm}-${dd}`,
          dateLabelTr,
          shortDateTr,
          timeStr
        };
      } catch (e) {
        const yearNum = now.getFullYear();
        const monthNum = now.getMonth() + 1;
        const dayNum = now.getDate();
        const mm = String(monthNum).padStart(2, '0');
        const dd = String(dayNum).padStart(2, '0');
        return {
          now,
          yearNum,
          monthNum,
          dayNum,
          hourNum: now.getHours(),
          minuteNum: now.getMinutes(),
          secondNum: now.getSeconds(),
          mm,
          dd,
          key: `${mm}-${dd}`,
          fullDayKey: `${yearNum}-${mm}-${dd}`,
          dateLabelTr: `${dayNum}.${mm}.${yearNum}`,
          shortDateTr: `${dayNum}.${mm}`,
          timeStr: `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`
        };
      }
    }

    async function fetchRealTimeDailyInvention(month, day, dateLabelTr) {
      const mm = String(month).padStart(2, '0');
      const dd = String(day).padStart(2, '0');
      const cacheKey = `kimbuldu_daily_rt_v2_${mm}-${dd}`;
      try {
        const cachedRaw = localStorage.getItem(cacheKey);
        if (cachedRaw) {
          const parsed = JSON.parse(cachedRaw);
          if (parsed && parsed.title && parsed.id && parsed.date) {
            return parsed;
          }
        }
      } catch (e) {}

      const strongInventionRegex = /\b(icat\s+edildi|icat\s+etti|patenti(?:ni)?\s+aldı|patentlendi|keşfedildi|keşfetti|geliştirildi|tasarlandı|tanıtıldı|ilk\s+kez\s+(?:kullanıldı|gösterildi|fırlatıldı|uçtu|çalıştı|yayınlandı)|invented|patented|discovered|developed|introduced|first\s+(?:successful|commercial|artificial|electronic|mechanical))\b/i;
      const techTopicRegex = /(icat|keşif|patent|mucit|uydu|teleskop|bilgisayar|telefon|radyo|televizyon|makine|motor|roket|lazer|aşı|sinema|film|elektrik|uçak|tren|gemi|kamera|internet|yazılım|pil|robot|fonograf|mikroskop|pusula|matbaa|röntgen|penisilin|transistör|invention|discovery|patent|satellite|telescope|computer|telephone|radio|television|engine|rocket|laser|vaccine|aircraft|camera|internet)/i;
      const excludeNonInventionRegex = /(doğdu|öldü|hayatını\s+kaybetti|vefat\s+etti|seçildi|cumhurbaşkanı|başbakan|savaşı|muharebesi|antlaşması|anayasası|born|died|election|battle|treaty|war\s+began)/i;

      const endpoints = [
        {
          url: `https://api.wikimedia.org/feed/v1/wikipedia/tr/onthisday/events/${mm}/${dd}`,
          lang: 'tr'
        },
        {
          url: `https://api.wikimedia.org/feed/v1/wikipedia/en/onthisday/events/${mm}/${dd}`,
          lang: 'en'
        }
      ];

      for (const ep of endpoints) {
        try {
          const controller = typeof AbortController !== 'undefined' ? new AbortController() : null;
          const timeoutId = controller ? setTimeout(() => controller.abort(), 6500) : null;
          const res = await fetch(ep.url, {
            headers: { 'Accept': 'application/json' },
            signal: controller ? controller.signal : undefined
          });
          if (timeoutId) clearTimeout(timeoutId);
          if (!res.ok) continue;

          const data = await res.json();
          const events = Array.isArray(data?.events) ? data.events : [];

          const scoredEvents = events
            .map(ev => {
              const txt = String(ev?.text || '');
              if (!txt || excludeNonInventionRegex.test(txt)) return null;
              let score = 0;
              if (strongInventionRegex.test(txt)) score += 3;
              if (techTopicRegex.test(txt)) score += 2;
              if (Array.isArray(ev?.pages) && ev.pages[0]?.thumbnail?.source) score += 1;
              return score >= 3 ? { ev, score } : null;
            })
            .filter(Boolean)
            .sort((a, b) => b.score - a.score);

          if (scoredEvents.length > 0) {
            const matched = scoredEvents[0].ev;
            const page = Array.isArray(matched.pages) && matched.pages.length > 0 ? matched.pages[0] : null;
            const rawTitle = (page && (page.normalizedtitle || page.title))
              ? (page.normalizedtitle || page.title)
              : (matched.text || '').split(',')[0].slice(0, 60);
            const imageUrl = (page && page.thumbnail && page.thumbnail.source)
              ? page.thumbnail.source
              : 'https://images.unsplash.com/photo-1532094349884-543bc11b234d?auto=format&fit=crop&w=800&q=80';
            const extractText = (page && page.extract) ? page.extract : (matched.text || '');
            const eventYear = matched.year ? String(matched.year) : '';

            const itemObj = {
              id: `daily_rt_${mm}_${dd}`,
              title: rawTitle,
              category: ep.lang === 'tr' ? 'Tarihte Bugün • Gerçek İcat' : 'Tarihte Bugün • Küresel İcat',
              date: `${dateLabelTr} ${eventYear}`.trim(),
              location: 'Dünya Tarihi',
              image: imageUrl,
              inventor: eventYear ? `${eventYear} Tarihli Buluş Kaydı` : 'Tarihsel Kayıt',
              why: matched.text || `${dateLabelTr} tarihinde bilim ve teknoloji tarihinde kayda geçen gelişme.`,
              previous: 'Dönemin geleneksel yöntemleri.',
              details: extractText || matched.text || ''
            };

            try {
              localStorage.setItem(cacheKey, JSON.stringify(itemObj));
            } catch (e) {}
            return itemObj;
          }
        } catch (err) {
          // Sonraki kaynağa geç
        }
      }

      return null;
    }

    function scheduleMidnightDailyRefresh() {
      if (dailyMidnightTimer) clearTimeout(dailyMidnightTimer);
      if (dailyLiveClockTimer) clearInterval(dailyLiveClockTimer);

      const cal = getRealTimeCalendarParts();
      const nextMidnight = new Date(
        cal.now.getFullYear(),
        cal.now.getMonth(),
        cal.now.getDate() + 1,
        0,
        0,
        1
      );
      const msUntilMidnight = Math.max(2000, nextMidnight.getTime() - cal.now.getTime());

      dailyMidnightTimer = setTimeout(() => {
        activeDailyDateKey = '';
        renderDailyInvention(true);
      }, msUntilMidnight);

      // Her 15 saniyede bir cihaz saat/tarih değişimini (gece yarısı veya manuel tarih değişikliği) gerçek zamanlı denetle
      dailyLiveClockTimer = setInterval(() => {
        const currentCal = getRealTimeCalendarParts();
        const badge = document.getElementById('daily-date-badge');
        if (badge) {
          badge.textContent = `${currentCal.shortDateTr} • ${currentCal.timeStr}`;
        }
        if (activeDailyDateKey && activeDailyDateKey !== currentCal.fullDayKey) {
          activeDailyDateKey = '';
          renderDailyInvention(true);
        }
      }, 15000);
    }

    function renderDailyCardHTML(container, dailyItem) {
      if (!container || !dailyItem) return;
      DATABASE[dailyItem.id] = dailyItem;
      container.innerHTML = `
        <div onclick="openDetail('${dailyItem.id}')" class="cursor-pointer bg-white dark:bg-zinc-900 rounded-3xl overflow-hidden border border-stone-200/80 dark:border-zinc-800 shadow-sm active:scale-[0.99] transition-transform">
          <div class="relative h-40 bg-stone-200 dark:bg-zinc-800">
            <img src="${dailyItem.image}" alt="${dailyItem.title}" onerror="this.src='https://images.unsplash.com/photo-1532094349884-543bc11b234d?auto=format&fit=crop&w=800&q=80'" class="w-full h-full object-cover" />
            <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/20 to-transparent"></div>
            <div class="absolute bottom-3 left-4 right-4 text-white">
              <span class="text-[10px] font-extrabold bg-amber-500 px-2 py-0.5 rounded uppercase tracking-wider">${dailyItem.date}</span>
              <h5 class="text-base font-black leading-snug mt-1">${dailyItem.title}</h5>
              <p class="text-[11px] text-stone-200 truncate">${dailyItem.inventor}</p>
            </div>
          </div>
        </div>
      `;
    }

    async function renderDailyInvention(forceRefresh = false) {
      const container = document.getElementById('daily-invention-container');
      const badge = document.getElementById('daily-date-badge');
      if (!container) return;

      const cal = getRealTimeCalendarParts();

      if (badge) {
        badge.textContent = `${cal.shortDateTr} • ${currentCalTime(cal)}`;
      }

      if (!forceRefresh && activeDailyDateKey === cal.fullDayKey && container.children.length > 0) {
        return;
      }
      activeDailyDateKey = cal.fullDayKey;

      scheduleMidnightDailyRefresh();

      const staticTodayItem = DAILY_INVENTIONS[cal.key];
      if (staticTodayItem) {
        renderDailyCardHTML(container, staticTodayItem);
      } else {
        // Gerçek zamanlı veri gelirken bugünün takvim tarihine göre deterministik gerçek icat göster
        const verifiedRealPool = Object.keys(DATABASE)
          .filter(k => !k.startsWith('daily_'))
          .map(k => DATABASE[k]);
        const dayOfYear = Math.floor(
          (new Date(cal.yearNum, cal.monthNum - 1, cal.dayNum) - new Date(cal.yearNum, 0, 0)) / 86400000
        );
        const initialPick = verifiedRealPool[dayOfYear % verifiedRealPool.length] || DAILY_INVENTIONS['11-27'];
        renderDailyCardHTML(container, {
          ...initialPick,
          id: `daily_cal_${cal.key}`,
          date: `${cal.shortDateTr} • ${initialPick.date}`
        });
      }

      const liveItem = await fetchRealTimeDailyInvention(cal.monthNum, cal.dayNum, cal.shortDateTr);
      if (liveItem && activeDailyDateKey === cal.fullDayKey) {
        const mergedItem = staticTodayItem ? { ...staticTodayItem } : liveItem;
        renderDailyCardHTML(container, mergedItem);
      }
    }

    function currentCalTime(cal) {
      return cal && cal.timeStr ? cal.timeStr : getRealTimeCalendarParts().timeStr;
    }

    // Keşfet sekmesindeki "Etrafındaki bir şeyi göster" kartının üstündeki karşılama görselini günceller
    function updateDiscoverWelcomeBanner() {
      const imgEl = document.getElementById('discover-welcome-img');
      const bannerEl = document.getElementById('discover-welcome-banner');
      if (!imgEl) return;

      const rawName = (currentUser && typeof currentUser.name === 'string' && currentUser.name.trim())
        ? currentUser.name.trim()
        : 'İsim';
      const displayLabel = `Hoş geldin ${rawName}`;
      const escapedLabel = displayLabel
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#39;');

      imgEl.alt = displayLabel;
      imgEl.src = `data:image/svg+xml;utf8,%3Csvg%20xmlns%3D%27http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%27%20viewBox%3D%270%200%201200%20360%27%3E%3Ctext%20x%3D%2736%27%20y%3D%27225%27%20text-anchor%3D%27start%27%20font-family%3D%27Times%20New%20Roman%2C%20Georgia%2C%20serif%27%20font-size%3D%27128%27%20fill%3D%27%23000000%27%3E${encodeURIComponent(escapedLabel)}%3C%2Ftext%3E%3C%2Fsvg%3E`;

      if (bannerEl) {
        bannerEl.classList.remove('welcome-rise-reveal');
        void bannerEl.offsetWidth;
        bannerEl.classList.add('welcome-rise-reveal');
      }
    }

    function initTTSVoices() {
      if (!('speechSynthesis' in window)) return;
      const loadVoices = () => {
        try {
          const allVoices = window.speechSynthesis.getVoices() || [];
          const trVoices = allVoices.filter(v => (v.lang || '').toLowerCase().startsWith('tr'));
          ttsState.voices = trVoices;
          if (trVoices.length > 0 && !trVoices.some(v => v.voiceURI === ttsState.selectedVoiceURI)) {
            const preferred = trVoices.find(v => /yelda|tolga|emel|ahmet|google|natural|enhanced|premium/i.test(v.name)) || trVoices[0];
            ttsState.selectedVoiceURI = preferred.voiceURI;
          }
          renderTTSVoiceSelector();
        } catch (err) {
          console.error('TTS ses listesi yüklenemedi:', err);
        }
      };
      loadVoices();
      if (typeof window.speechSynthesis.onvoiceschanged !== 'undefined') {
        window.speechSynthesis.onvoiceschanged = loadVoices;
      }
      setTimeout(loadVoices, 250);
      setTimeout(loadVoices, 1000);
    }

    function unlockSpeechEngineOnce() {
      if (audioReelsState.speechUnlocked) return;
      if (!('speechSynthesis' in window) || typeof SpeechSynthesisUtterance === 'undefined') return;
      try {
        const primer = new SpeechSynthesisUtterance(' ');
        primer.lang = 'tr-TR';
        primer.volume = 0;
        primer.rate = 10;
        window.speechSynthesis.speak(primer);
        audioReelsState.speechUnlocked = true;
      } catch (e) {
        // Sessiz ön ısıtma desteklenmiyorsa yoksay
      }
    }

    function stopTTS(resetUI = true) {
      try {
        if ('speechSynthesis' in window) {
          window.speechSynthesis.cancel();
        }
      } catch (err) {
        console.error('TTS durdurma hatası:', err);
      }
      ttsState.status = 'idle';
      ttsState.currentItemKey = null;
      if (resetUI) updateTTSControlsUI();
    }

    function buildTTSText(item) {
      if (!item) return '';
      const parts = [];
      if (item.title) parts.push(`${item.title}.`);
      if (item.category || item.date || item.location) {
        const meta = [item.category, item.date, item.location].filter(Boolean).join(', ');
        parts.push(`${meta}.`);
      }
      if (item.inventor) parts.push(`Geliştirici ve mucit: ${item.inventor}.`);
      if (item.why) parts.push(`Neden icat edildi? ${item.why}`);
      if (item.details) parts.push(`Tarihsel detaylar: ${item.details}`);
      if (Array.isArray(item.timeline) && item.timeline.length > 0) {
        const timelineText = item.timeline.map(t => `${t.year} yılında, ${t.text}`).join(' ');
        parts.push(`Tarihsel zaman çizelgesi: ${timelineText}`);
      }
      return parts.join(' ').replace(/\s+/g, ' ').trim();
    }

    function startTTS(key) {
      if (!('speechSynthesis' in window) || typeof SpeechSynthesisUtterance === 'undefined') {
        showNotification('Cihazınız sesli okuma özelliğini desteklemiyor.', 'alert');
        return;
      }

      const item = DATABASE[key];
      if (!item) return;

      stopTTS(false);

      const textToRead = buildTTSText(item);
      if (!textToRead) return;

      try {
        const utterance = new SpeechSynthesisUtterance(textToRead);
        utterance.lang = 'tr-TR';
        utterance.rate = ttsState.rate || 1.0;
        utterance.pitch = 1.0;

        if (ttsState.voices.length > 0 && ttsState.selectedVoiceURI) {
          const chosenVoice = ttsState.voices.find(v => v.voiceURI === ttsState.selectedVoiceURI);
          if (chosenVoice) utterance.voice = chosenVoice;
        }

        utterance.onstart = () => {
          ttsState.status = 'playing';
          ttsState.currentItemKey = key;
          updateTTSControlsUI();
        };

        utterance.onpause = () => {
          if (ttsState.status !== 'idle') {
            ttsState.status = 'paused';
            updateTTSControlsUI();
          }
        };

        utterance.onresume = () => {
          if (ttsState.status !== 'idle') {
            ttsState.status = 'playing';
            updateTTSControlsUI();
          }
        };

        utterance.onend = () => {
          ttsState.status = 'idle';
          ttsState.currentItemKey = null;
          updateTTSControlsUI();
        };

        utterance.onerror = (event) => {
          if (event && (event.error === 'canceled' || event.error === 'interrupted')) return;
          ttsState.status = 'idle';
          ttsState.currentItemKey = null;
          updateTTSControlsUI();
          showNotification('Sesli okuma sırasında bir hata oluştu.', 'alert');
        };

        ttsState.status = 'playing';
        ttsState.currentItemKey = key;
        updateTTSControlsUI();

        window.speechSynthesis.speak(utterance);
      } catch (err) {
        console.error('TTS başlatma hatası:', err);
        stopTTS(true);
        showNotification('Sesli okuma başlatılamadı.', 'alert');
      }
    }

    function togglePauseResumeTTS() {
      if (!('speechSynthesis' in window)) return;
      try {
        if (ttsState.status === 'playing') {
          window.speechSynthesis.pause();
          ttsState.status = 'paused';
          updateTTSControlsUI();
        } else if (ttsState.status === 'paused') {
          window.speechSynthesis.resume();
          ttsState.status = 'playing';
          updateTTSControlsUI();
        }
      } catch (err) {
        console.error('TTS duraklat/devam hatası:', err);
      }
    }

    function setTTSRate(newRate, key) {
      ttsState.rate = parseFloat(newRate) || 1.0;
      document.querySelectorAll('.tts-rate-btn').forEach(btn => {
        const btnRate = parseFloat(btn.getAttribute('data-rate'));
        if (btnRate === ttsState.rate) {
          btn.className = 'tts-rate-btn px-2 py-1 rounded-lg text-[10px] font-extrabold bg-amber-500 text-white shadow-xs transition-colors';
        } else {
          btn.className = 'tts-rate-btn px-2 py-1 rounded-lg text-[10px] font-bold bg-stone-200/70 dark:bg-zinc-700/70 text-stone-700 dark:text-stone-300 transition-colors';
        }
      });

      if ((ttsState.status === 'playing' || ttsState.status === 'paused') && key) {
        startTTS(key);
      }
    }

    function setTTSVoice(voiceURI, key) {
      ttsState.selectedVoiceURI = voiceURI;
      if ((ttsState.status === 'playing' || ttsState.status === 'paused') && key) {
        startTTS(key);
      }
    }

    function renderTTSVoiceSelector() {
      const wrapper = document.getElementById('tts-voice-wrapper');
      const select = document.getElementById('tts-voice-select');
      if (!wrapper || !select) return;

      if (!ttsState.voices || ttsState.voices.length <= 1) {
        wrapper.classList.add('hidden');
        return;
      }

      wrapper.classList.remove('hidden');
      select.innerHTML = ttsState.voices.map(v => `
        <option value="${v.voiceURI}" ${v.voiceURI === ttsState.selectedVoiceURI ? 'selected' : ''}>
          ${v.name.replace(/Microsoft|Google|Apple/gi, '').trim() || v.name}
        </option>
      `).join('');
    }

    function updateTTSControlsUI() {
      const idleArea = document.getElementById('tts-idle-controls');
      const activeArea = document.getElementById('tts-active-controls');
      const statusLabel = document.getElementById('tts-status-label');
      const pauseResumeBtn = document.getElementById('tts-pause-resume-btn');
      if (!idleArea || !activeArea) return;

      if (ttsState.status === 'idle') {
        idleArea.classList.remove('hidden');
        activeArea.classList.add('hidden');
      } else {
        idleArea.classList.add('hidden');
        activeArea.classList.remove('hidden');

        if (statusLabel) {
          statusLabel.textContent = ttsState.status === 'paused' ? 'Duraklatıldı' : 'Dinleniyor…';
        }

        if (pauseResumeBtn) {
          if (ttsState.status === 'paused') {
            pauseResumeBtn.innerHTML = `<i data-lucide="play" class="w-3.5 h-3.5"></i><span>Devam Ettir</span>`;
          } else {
            pauseResumeBtn.innerHTML = `<i data-lucide="pause" class="w-3.5 h-3.5"></i><span>Duraklat</span>`;
          }
          lucide.createIcons();
        }
      }
    }

    function createProfile(e) {
      if (e) e.preventDefault();
      const nameInput = document.getElementById('setup-name');
      const emailInput = document.getElementById('setup-email');
      const passInput = document.getElementById('setup-pass');

      const name = nameInput ? nameInput.value.trim() : '';
      const email = emailInput ? emailInput.value.trim() : '';
      const pass = passInput ? passInput.value.trim() : '';

      if (!name || !email || !pass) {
        showNotification('Lütfen tüm alanları doldurun.', 'alert');
        return;
      }

      if (name.length > 18) {
        validateNameLimit('setup-name', 'setup-name-error');
        showNotification('18 Harf sınırını aştınız. Lütfen daha az harf seçiniz.', 'error');
        return;
      }

      currentUser = {
        name: name,
        email: email,
        password: pass,
        avatarId: setupSelectedAvatarId || null,
        isPlus: false,
        accentColor: DEFAULT_ACCENT_COLOR
      };

      localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));
      showMainApp();
      showNotification('Hesap başarıyla oluşturuldu!', 'crown');
    }

    function loadStoredData() {
      const storedUser = localStorage.getItem('kimbuldu_user');
      const storedSaved = localStorage.getItem('kimbuldu_saved');
      const storedQuiz = localStorage.getItem('kimbuldu_quiz');
      const storedHistory = localStorage.getItem('kimbuldu_watch_history');
      const storedRecordHistory = localStorage.getItem('kimbuldu_record_history');
      const storedRatings = localStorage.getItem('kimbuldu_ratings');
      const storedLikes = localStorage.getItem('kimbuldu_likes');
      const storedTodayNotes = localStorage.getItem('kimbuldu_today_learned_notes');

      if (storedTodayNotes) {
        try {
          todayLearnedNotes = JSON.parse(storedTodayNotes) || [];
        } catch (e) {
          todayLearnedNotes = [];
        }
      }

      if (storedLikes) {
        try {
          likedItems = JSON.parse(storedLikes) || [];
        } catch (e) {
          likedItems = [];
        }
      }

      if (storedQuiz) {
        try {
          const parsedQuiz = JSON.parse(storedQuiz) || {};
          quizState = {
            current: typeof parsedQuiz.current === 'number' ? parsedQuiz.current : 0,
            score: typeof parsedQuiz.score === 'number' ? parsedQuiz.score : 0,
            solvedCount: typeof parsedQuiz.solvedCount === 'number' ? parsedQuiz.solvedCount : 0,
            hearts: typeof parsedQuiz.hearts === 'number' ? parsedQuiz.hearts : 4,
            outOfHeartsPending: Boolean(parsedQuiz.outOfHeartsPending)
          };
        } catch (e) {
          quizState = { current: 0, score: 0, solvedCount: 0, hearts: 4, outOfHeartsPending: false };
        }
      }

      if (storedHistory) {
        try {
          watchHistory = JSON.parse(storedHistory) || [];
        } catch (e) {
          watchHistory = [];
        }
      }

      if (storedRecordHistory !== null) {
        recordWatchHistory = storedRecordHistory !== 'false';
      }

      if (storedRatings) {
        try {
          inventionRatings = JSON.parse(storedRatings) || {};
        } catch (e) {
          inventionRatings = {};
        }
      }

      if (storedUser) {
        try {
          currentUser = JSON.parse(storedUser);
        } catch (e) {
          currentUser = null;
        }
      }

      if (storedSaved) {
        try {
          savedItems = JSON.parse(storedSaved) || [];
        } catch (e) {
          savedItems = [];
        }
      }

      loadUserLikes();

      if (currentUser && currentUser.name && currentUser.email) {
        showMainApp();
      } else {
        showSetupScreen();
      }
    }

    function activatePlus() {
      if (currentUser) {
        currentUser.isPlus = true;
        if (!currentUser.accentColor) {
          currentUser.accentColor = localStorage.getItem('kimbuldu_accent_color') || DEFAULT_ACCENT_COLOR;
        }
        localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));
      }

      const wasOutOfHearts = Boolean(quizState.outOfHeartsPending);
      quizState.outOfHeartsPending = false;
      localStorage.setItem('kimbuldu_quiz', JSON.stringify(quizState));

      applyPlusUI();
      closeModal();
      if (wasOutOfHearts) {
        initQuiz();
      }
      showNotification('Artık bir Plus üyesisin! Ücretsiz deneme sınırlı süre içerisindedir.', 'crown');
    }

    function openManagePlusModal(e) {
      if (e) e.preventDefault();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full h-full max-w-none bg-gradient-to-r from-[#ff3b30] via-[#ff5e3a] to-[#ff8c42] rounded-none p-6 shadow-2xl overflow-y-auto flex flex-col justify-between text-white";

      const userName = currentUser && currentUser.name ? currentUser.name : 'Kaşif';
      const selectedAvatar = currentUser && currentUser.avatarId ? getAvatarById(currentUser.avatarId) : null;
      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="max-w-md mx-auto w-full flex flex-col justify-between min-h-full py-2">
          <div class="space-y-6">
            <div class="relative flex items-center justify-center pt-1">
              <button type="button" onclick="closeModal()" class="absolute left-0 p-2 rounded-full bg-white/15 text-white hover:bg-white/25" aria-label="Geri">
                <i data-lucide="arrow-left" class="w-5 h-5"></i>
              </button>
              <h2 class="text-3xl font-black tracking-tight text-white">Plus’ı yönet</h2>
            </div>

            <div class="flex items-center gap-4 pt-2">
              <div class="w-24 h-24 rounded-full bg-[#cccccc] flex flex-col items-center justify-end overflow-hidden shrink-0 shadow-sm">
                ${selectedAvatar ? selectedAvatar.svg : `
                  <div class="w-8 h-8 rounded-full bg-white mb-1.5"></div>
                  <div class="w-16 h-8 rounded-t-full bg-white"></div>
                `}
              </div>
              <div class="flex items-center gap-2.5 min-w-0">
                <span class="text-2xl font-light text-white tracking-tight truncate">${userName}</span>
                <svg class="w-8 h-8 text-stone-950 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.1" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M3 8l4 9h10l4-9-5 4-4-6-4 6-5-4z" />
                  <line x1="7" y1="20" x2="17" y2="20" stroke-width="2.5" />
                </svg>
              </div>
            </div>

            <div class="h-[3px] bg-white w-full rounded-full"></div>
          </div>

          <div class="pb-6 pt-8">
            <button type="button" onclick="openSubscriptionDetails()" class="w-full py-4 px-8 rounded-full bg-white text-stone-950 font-normal text-xl shadow-lg flex items-center justify-between active:scale-95 transition-transform">
              <span class="flex-1 text-center pl-6">Aboneliği yönet</span>
              <svg class="w-7 h-7 text-stone-950 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.2" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="9 5 16 12 9 19"></polyline>
              </svg>
            </button>
          </div>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function openSubscriptionDetails() {
      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="relative max-w-md mx-auto w-full flex flex-col justify-between min-h-full py-2">
          <div class="flex items-center justify-start pt-1">
            <button type="button" onclick="openManagePlusModal()" class="p-2 rounded-full bg-white/15 text-white hover:bg-white/25" aria-label="Geri">
              <i data-lucide="arrow-left" class="w-5 h-5"></i>
            </button>
          </div>

          <div class="flex flex-col items-center text-center space-y-6 my-auto">
            <div class="space-y-1">
              <h2 class="text-6xl font-black tracking-tight text-white leading-none">0,00₺</h2>
              <p class="text-base font-normal text-white/95 pt-1">Sınırlı süre ücretsiz.</p>
            </div>

            <div class="pt-4">
              <svg class="w-36 h-36 text-stone-950" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <path d="M3 8l4 9h10l4-9-5 4-4-6-4 6-5-4z" />
                <line x1="7" y1="20" x2="17" y2="20" stroke-width="2.4" />
              </svg>
            </div>
          </div>

          <div class="pb-8 pt-6 flex justify-center">
            <button type="button" onclick="openCancelConfirmBox()" class="px-10 py-4 rounded-full bg-white text-stone-950 font-normal text-lg shadow-lg active:scale-95 transition-transform">
              Aboneliği iptal et.
            </button>
          </div>

          <div id="cancel-confirm-overlay" class="hidden fixed inset-0 z-[65] bg-black/45 backdrop-blur-xs flex items-center justify-center p-6">
            <div class="w-full max-w-xs aspect-square bg-white text-stone-900 rounded-3xl p-6 shadow-2xl flex flex-col justify-between items-center text-center">
              <div class="pt-3">
                <h3 class="text-xl font-black text-stone-950 leading-snug">Aboneliği iptal edecek misiniz?</h3>
              </div>

              <div class="w-full space-y-3 pb-2">
                <button type="button" onclick="openPasswordVerifyForCancel()" class="w-full py-3.5 rounded-2xl bg-rose-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
                  İptal et
                </button>
                <button type="button" onclick="closeCancelConfirmBox()" class="w-full py-3.5 rounded-2xl bg-stone-100 text-stone-900 font-bold text-sm active:scale-95 transition-transform">
                  Aboneliğe devam et
                </button>
              </div>
            </div>
          </div>
        </div>
      `;
      lucide.createIcons();
    }

    function openCancelConfirmBox() {
      const overlay = document.getElementById('cancel-confirm-overlay');
      if (overlay) {
        const box = overlay.firstElementChild;
        if (box) {
          box.innerHTML = `
            <div class="pt-3">
              <h3 class="text-xl font-black text-stone-950 leading-snug">Aboneliği iptal edecek misiniz?</h3>
            </div>

            <div class="w-full space-y-3 pb-2">
              <button type="button" onclick="openPasswordVerifyForCancel()" class="w-full py-3.5 rounded-2xl bg-rose-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
                İptal et
              </button>
              <button type="button" onclick="closeCancelConfirmBox()" class="w-full py-3.5 rounded-2xl bg-stone-100 text-stone-900 font-bold text-sm active:scale-95 transition-transform">
                Aboneliğe devam et
              </button>
            </div>
          `;
        }
        overlay.classList.remove('hidden');
      }
    }

    function closeCancelConfirmBox() {
      const overlay = document.getElementById('cancel-confirm-overlay');
      if (overlay) overlay.classList.add('hidden');
    }

    function openPasswordVerifyForCancel() {
      const overlay = document.getElementById('cancel-confirm-overlay');
      if (!overlay || !overlay.firstElementChild) return;

      overlay.firstElementChild.innerHTML = `
        <div class="w-full space-y-2 pt-1">
          <h3 class="text-lg font-black text-stone-950 leading-snug">Hesap Şifrenizi Girin</h3>
          <p class="text-[11px] font-medium text-stone-500">Aboneliği iptal etmek için profil şifrenizi doğrulayın.</p>
          <input type="password" id="cancel-account-password" placeholder="Şifreniz" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 bg-stone-50 text-stone-900 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
        </div>

        <div class="w-full space-y-2 pb-1">
          <button type="button" onclick="verifyAccountPasswordForCancel()" class="w-full py-3 rounded-2xl bg-rose-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
            Doğrula ve İptal Et
          </button>
          <button type="button" onclick="closeCancelConfirmBox()" class="w-full py-2.5 rounded-2xl bg-stone-100 text-stone-900 font-bold text-xs active:scale-95 transition-transform">
            Vazgeç
          </button>
        </div>
      `;
    }

    function verifyAccountPasswordForCancel() {
      const inputEl = document.getElementById('cancel-account-password');
      const enteredPass = inputEl ? inputEl.value.trim() : '';
      const savedPass = currentUser && currentUser.password ? currentUser.password : '';

      if (enteredPass && savedPass && enteredPass === savedPass) {
        cancelPlusSubscription();
      } else {
        openSecurityCodeVerifyForCancel();
      }
    }

    function openSecurityCodeVerifyForCancel() {
      const overlay = document.getElementById('cancel-confirm-overlay');
      if (!overlay || !overlay.firstElementChild) return;

      overlay.firstElementChild.innerHTML = `
        <div class="w-full space-y-2 pt-1">
          <h3 class="text-base font-black text-stone-950 leading-tight">Güvenlik Şifresi Gerekli</h3>
          <div class="py-1.5 px-3 rounded-xl bg-stone-100 border border-stone-300 font-mono text-lg font-black tracking-widest text-stone-950 select-all">7AIKb3A</div>
          <input type="text" id="cancel-security-code" placeholder="Güvenlik şifresini yazın" class="w-full px-3.5 py-2 rounded-xl border border-stone-200 bg-stone-50 text-stone-900 text-sm text-center font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500" />
        </div>

        <div class="w-full space-y-2 pb-1">
          <button type="button" onclick="verifySecurityCodeForCancel()" class="w-full py-3 rounded-2xl bg-rose-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
            Onayla ve İptal Et
          </button>
          <button type="button" onclick="closeCancelConfirmBox()" class="w-full py-2.5 rounded-2xl bg-stone-100 text-stone-900 font-bold text-xs active:scale-95 transition-transform">
            Vazgeç
          </button>
        </div>
      `;
    }

    function verifySecurityCodeForCancel() {
      const codeInput = document.getElementById('cancel-security-code');
      const enteredCode = codeInput ? codeInput.value.trim() : '';

      if (enteredCode === '7AIKb3A') {
        cancelPlusSubscription();
      } else {
        showNotification('Güvenlik şifresi hatalı. Lütfen tekrar deneyin.', 'alert');
      }
    }

    function cancelPlusSubscription() {
      if (currentUser) {
        currentUser.isPlus = false;
        currentUser.accentColor = DEFAULT_ACCENT_COLOR;
        localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));
      }
      localStorage.setItem('kimbuldu_accent_color', DEFAULT_ACCENT_COLOR);

      applyPlusUI();
      closeModal();
      showNotification('Plus aboneliği iptal edildi. Eğer tekrar istersen abone olabilirsin.', 'alert');
    }

    function resetAppData(e) {
      if (e) e.preventDefault();
      localStorage.clear();
      currentUser = null;
      applyAccentTheme(DEFAULT_ACCENT_COLOR);
      setupSelectedAvatarId = null;
      const setupPreview = document.getElementById('setup-avatar-preview');
      if (setupPreview) {
        setupPreview.className = "w-20 h-20 rounded-full bg-[#cccccc] flex items-center justify-center shadow-md ring-2 ring-amber-500/50 overflow-hidden";
        setupPreview.innerHTML = `
          <svg viewBox="0 0 100 100" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Varsayılan Profil Silüeti">
            <circle cx="50" cy="50" r="50" fill="#cccccc"/>
            <circle cx="50" cy="37" r="15.5" fill="#969696"/>
            <path d="M20 96 C22 67, 78 67, 80 96 Z" fill="#969696"/>
          </svg>
        `;
      }
      savedItems = [];
      likedItems = [];
      quizState = { current: 0, score: 0, solvedCount: 0, hearts: 4, outOfHeartsPending: false };
      watchHistory = [];
      recordWatchHistory = true;
      inventionRatings = {};
      todayLearnedNotes = [];
      crumbySessions = [];
      activeCrumbySessionId = null;
      crumbyChatHistory = [];
      stopAudioReelsSpeech();
      audioReelsState.currentIndex = 0;
      renderCollection();
      showSetupScreen();
    }

    function switchTab(tabId) {
      const tabs = ['discover', 'audioreels', 'search', 'quiz', 'profile'];
      const activeIdx = tabs.indexOf(tabId);
      const pill = document.getElementById('nav-active-pill');
      const header = document.getElementById('app-header');
      if (pill && activeIdx !== -1) {
        pill.style.transition = 'transform 0.34s cubic-bezier(0.22, 1, 0.36, 1)';
        pill.style.transform = `translateX(${activeIdx * 100}%)`;
      }

      if (header) {
        if (tabId === 'audioreels' || tabId === 'search') {
          header.classList.add('hidden');
        } else if (currentUser) {
          header.classList.remove('hidden');
        }
      }

      if (tabId !== 'audioreels') {
        stopAudioReelsSpeech();
      }

      tabs.forEach(t => {
        const screen = document.getElementById(`tab-${t}`);
        const btn = document.getElementById(`nav-btn-${t}`);
        const labelSize = t === 'audioreels' ? 'text-[9px] font-bold tracking-tight' : 'text-[10px] font-bold';
        if (t === tabId) {
          screen.classList.remove('hidden');
          btn.className = 'flex flex-col items-center justify-center gap-1 text-amber-500 transition-colors';
          const span = btn.querySelector('span');
          if (span) span.className = labelSize;
        } else {
          screen.classList.add('hidden');
          btn.className = 'flex flex-col items-center justify-center gap-1 text-stone-400 hover:text-stone-600 dark:hover:text-stone-200 transition-colors';
          const span = btn.querySelector('span');
          if (span) span.className = labelSize;
        }
      });

      if (tabId === 'audioreels') {
        openAudioReelsTab();
      }
    }

    function initNavSwipeGestures() {
      const container = document.getElementById('nav-pill-container');
      const pill = document.getElementById('nav-active-pill');
      if (!container || !pill) return;

      const tabs = ['discover', 'audioreels', 'search', 'quiz', 'profile'];
      let isDragging = false;
      let startX = 0;
      let startY = 0;
      let isHorizontalSwipe = null;
      let lastHoveredIndex = 0;

      const getTabIndexFromClientX = (clientX) => {
        const rect = container.getBoundingClientRect();
        const relX = Math.max(0, Math.min(clientX - rect.left, rect.width - 1));
        return Math.floor((relX / rect.width) * tabs.length);
      };

      const updateVisualPreview = (index) => {
        pill.style.transition = 'transform 0.16s cubic-bezier(0.22, 1, 0.36, 1)';
        pill.style.transform = `translateX(${index * 100}%)`;
        tabs.forEach((t, i) => {
          const btn = document.getElementById(`nav-btn-${t}`);
          if (!btn) return;
          if (i === index) {
            btn.className = 'flex flex-col items-center justify-center gap-1 text-amber-500 transition-colors';
          } else {
            btn.className = 'flex flex-col items-center justify-center gap-1 text-stone-400 hover:text-stone-600 dark:hover:text-stone-200 transition-colors';
          }
        });
      };

      container.addEventListener('touchstart', (e) => {
        if (e.touches.length !== 1) return;
        isDragging = true;
        isHorizontalSwipe = null;
        startX = e.touches[0].clientX;
        startY = e.touches[0].clientY;
        lastHoveredIndex = getTabIndexFromClientX(startX);
      }, { passive: true });

      container.addEventListener('touchmove', (e) => {
        if (!isDragging || e.touches.length !== 1) return;
        const dx = e.touches[0].clientX - startX;
        const dy = e.touches[0].clientY - startY;

        if (isHorizontalSwipe === null) {
          if (Math.abs(dx) > 6 || Math.abs(dy) > 6) {
            isHorizontalSwipe = Math.abs(dx) > Math.abs(dy);
          }
        }

        if (isHorizontalSwipe) {
          if (e.cancelable) e.preventDefault();
          const idx = getTabIndexFromClientX(e.touches[0].clientX);
          if (idx !== lastHoveredIndex) {
            lastHoveredIndex = idx;
            updateVisualPreview(idx);
          }
        }
      }, { passive: false });

      container.addEventListener('touchend', () => {
        if (!isDragging) return;
        isDragging = false;
        if (isHorizontalSwipe) {
          switchTab(tabs[lastHoveredIndex]);
        }
        isHorizontalSwipe = null;
      });
    }

    function openCameraModal(e) {
      if (e) {
        e.preventDefault();
        e.stopPropagation();
      }

      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="text-base font-extrabold flex items-center gap-2 text-stone-900 dark:text-white">
              <i data-lucide="camera" class="w-5 h-5 text-amber-500"></i>
              Nesne Taraması
            </h3>
            <button type="button" onclick="closeModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <div class="relative w-full aspect-square rounded-2xl bg-black overflow-hidden flex items-center justify-center">
            <video id="camera-video" autoplay playsinline muted class="w-full h-full object-cover hidden"></video>
            
            <div id="camera-fallback" class="p-6 text-center space-y-3">
              <i data-lucide="aperture" class="w-12 h-12 text-amber-500 mx-auto animate-pulse"></i>
              <p id="camera-status-text" class="text-xs text-stone-300">Kamera başlatılıyor, lütfen izin verin...</p>
              <button type="button" onclick="triggerFileUpload(event)" class="px-4 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-xs font-bold text-white shadow-md active:scale-95 transition-transform">
                Galeriden Fotoğraf Seç
              </button>
              <input type="file" id="file-input" accept="image/*" class="hidden" onchange="handleFileSelect(event)">
            </div>

            <div id="scan-overlay" class="absolute inset-0 pointer-events-none hidden flex-col items-center justify-center bg-black/50">
              <div class="w-24 h-24 border-4 border-amber-500 border-t-transparent rounded-full animate-spin"></div>
              <span class="mt-4 bg-black/80 text-amber-300 text-xs font-bold px-3 py-1.5 rounded-full">
                Görüntü İşleniyor...
              </span>
            </div>
          </div>

          <div id="camera-controls" class="flex items-center justify-center pt-2">
            <button type="button" onclick="capturePhoto(event)" id="snap-btn" class="hidden w-16 h-16 rounded-full border-4 border-amber-500 bg-white flex items-center justify-center shadow-lg active:scale-90 transition-transform">
              <div class="w-12 h-12 rounded-full bg-amber-500"></div>
            </button>
          </div>
        </div>
      `;

      showModal();
      lucide.createIcons();
      startCamera();
    }

    async function startCamera() {
      const statusText = document.getElementById('camera-status-text');
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        if (statusText) statusText.textContent = 'Cihazınız canlı kamera erişimini desteklemiyor. Galeriden fotoğraf seçebilirsiniz.';
        return;
      }
      try {
        stopCameraStream();
        const constraints = { video: { facingMode: { ideal: 'environment' } }, audio: false };
        const stream = await navigator.mediaDevices.getUserMedia(constraints);
        mediaStream = stream;
        const video = document.getElementById('camera-video');
        if (video) {
          video.srcObject = mediaStream;
          video.onloadedmetadata = () => {
            video.play().catch(console.error);
            video.classList.remove('hidden');
            document.getElementById('camera-fallback')?.classList.add('hidden');
            document.getElementById('snap-btn')?.classList.remove('hidden');
          };
        }
      } catch (err) {
        if (statusText) statusText.textContent = 'Kamera başlatılamadı. Galeriden fotoğraf seçebilirsiniz.';
      }
    }

    function stopCameraStream() {
      if (mediaStream) {
        mediaStream.getTracks().forEach(track => track.stop());
        mediaStream = null;
      }
    }

    function triggerFileUpload(e) {
      if (e) e.preventDefault();
      document.getElementById('file-input')?.click();
    }

    function handleFileSelect(e) {
      if (e.target.files && e.target.files[0]) {
        processDetection();
      }
    }

    function capturePhoto(e) {
      if (e) e.preventDefault();
      processDetection();
    }

    function processDetection() {
      document.getElementById('scan-overlay')?.classList.remove('hidden');
      setTimeout(() => {
        stopCameraStream();
        closeModal();
        openDetail('fermuar');
      }, 1500);
    }

    function toggleSaveObject(key) {
      const idx = savedItems.indexOf(key);
      if (idx === -1) {
        savedItems.push(key);
      } else {
        savedItems.splice(idx, 1);
      }
      localStorage.setItem('kimbuldu_saved', JSON.stringify(savedItems));
      renderCollection();
      updateProfileStats();
      if (!document.getElementById('app-modal')?.classList.contains('hidden')) {
        openDetail(key);
      }
    }

    /* =========================================================================
       SESLİ KEŞFET (REELS MANTIĞI - SADECE SES ODAKLI DİKEY KAYDIRMA)
       ========================================================================= */
    function getAudioReelsItems() {
      return Object.keys(DATABASE)
        .filter(k => !k.startsWith('daily_'))
        .map(k => DATABASE[k])
        .filter(Boolean);
    }

    function getUserLikesStorageKey() {
      const userId = currentUser && currentUser.email ? currentUser.email.trim().toLowerCase() : 'default';
      return `kimbuldu_likes_${userId}`;
    }

    function loadUserLikes() {
      try {
        const raw = localStorage.getItem(getUserLikesStorageKey()) || localStorage.getItem('kimbuldu_likes');
        likedItems = raw ? (JSON.parse(raw) || []) : [];
      } catch (e) {
        likedItems = [];
      }
    }

    function toggleLikeAudioReel(key, e) {
      if (e) e.stopPropagation();
      const idx = likedItems.indexOf(key);
      if (idx === -1) {
        likedItems.push(key);
      } else {
        likedItems.splice(idx, 1);
      }
      localStorage.setItem(getUserLikesStorageKey(), JSON.stringify(likedItems));
      localStorage.setItem('kimbuldu_likes', JSON.stringify(likedItems));
      renderCollection();
      updateAudioReelActionButtons(key);
    }

    function toggleSaveAudioReel(key, e) {
      if (e) e.stopPropagation();
      const idx = savedItems.indexOf(key);
      if (idx === -1) {
        savedItems.push(key);
      } else {
        savedItems.splice(idx, 1);
      }
      localStorage.setItem('kimbuldu_saved', JSON.stringify(savedItems));
      renderCollection();
      updateProfileStats();
      updateAudioReelActionButtons(key);
    }

    function updateAudioReelActionButtons(key) {
      const isLiked = likedItems.includes(key);
      const isSaved = savedItems.includes(key);
      const likeBtn = document.getElementById('audioreel-like-btn');
      const saveBtn = document.getElementById('audioreel-save-btn');

      if (likeBtn) {
        likeBtn.innerHTML = `
          <div class="w-12 h-12 rounded-full ${isLiked ? 'bg-rose-500/30 border border-rose-400/70' : 'bg-black/45 border border-white/25'} backdrop-blur-md flex items-center justify-center shadow-lg transition-transform active:scale-90">
            <i data-lucide="heart" class="w-6 h-6 ${isLiked ? 'fill-rose-500 text-rose-500' : 'text-white'}"></i>
          </div>
          <span class="text-[10px] font-bold text-white drop-shadow">Beğen</span>
        `;
      }

      if (saveBtn) {
        saveBtn.innerHTML = `
          <div class="w-12 h-12 rounded-full ${isSaved ? 'bg-amber-500/35 border border-amber-400/75' : 'bg-black/45 border border-white/25'} backdrop-blur-md flex items-center justify-center shadow-lg transition-transform active:scale-90">
            <i data-lucide="bookmark" class="w-6 h-6 ${isSaved ? 'keep-fixed-yellow' : 'text-white'}"></i>
          </div>
          <span class="text-[10px] font-bold text-white drop-shadow">Kaydet</span>
        `;
      }

      if (window.lucide) lucide.createIcons();
    }

    function stopAudioReelsSpeech() {
      audioReelsState.playToken++;
      audioReelsState.isPlaying = false;
      audioReelsState.isPaused = false;
      audioReelsState.needsUserGesture = false;
      if (audioReelsState.fallbackTimer) {
        clearTimeout(audioReelsState.fallbackTimer);
        audioReelsState.fallbackTimer = null;
      }
      if (audioReelsState.startWatchdog) {
        clearTimeout(audioReelsState.startWatchdog);
        audioReelsState.startWatchdog = null;
      }
      audioReelsState.utterance = null;
      try {
        if ('speechSynthesis' in window) {
          window.speechSynthesis.cancel();
        }
      } catch (err) {
        console.error('Sesli Keşfet durdurma hatası:', err);
      }
      updateAudioReelPlaybackUI();
    }

    function buildAudioReelNarration(item) {
      if (!item) return '';
      const segments = [];
      if (item.title) segments.push(`${item.title}.`);
      if (item.inventor) segments.push(`Mucidi: ${item.inventor}.`);
      if (item.why) segments.push(item.why);
      if (item.details) segments.push(item.details);
      return segments.join(' ').replace(/\s+/g, ' ').trim();
    }

    function splitNarrationIntoChunks(text) {
      if (!text) return [];
      const sentences = text.match(/[^.!?]+[.!?]+|[^.!?]+$/g) || [text];
      const chunks = [];
      let current = '';
      for (const s of sentences) {
        const clean = s.trim();
        if (!clean) continue;
        if ((current + ' ' + clean).trim().length <= 180) {
          current = (current + ' ' + clean).trim();
        } else {
          if (current) chunks.push(current);
          current = clean;
        }
      }
      if (current) chunks.push(current);
      return chunks;
    }

    function getBestTurkishVoice() {
      if (!('speechSynthesis' in window)) return null;
      const all = window.speechSynthesis.getVoices() || [];
      const trList = all.filter(v => (v.lang || '').toLowerCase().startsWith('tr'));
      if (trList.length === 0) return null;
      if (ttsState && ttsState.selectedVoiceURI) {
        const saved = trList.find(v => v.voiceURI === ttsState.selectedVoiceURI);
        if (saved) return saved;
      }
      return trList.find(v => /yelda|tolga|emel|ahmet|google|natural|enhanced|premium/i.test(v.name)) || trList[0];
    }

    function playAudioReelSpeech(item, fromUserGesture = false) {
      if (!item) return;
      stopAudioReelsSpeech();

      if (fromUserGesture) {
        audioReelsState.speechUnlocked = true;
      }

      const currentToken = ++audioReelsState.playToken;
      audioReelsState.hasError = false;
      audioReelsState.needsUserGesture = false;

      if (!('speechSynthesis' in window) || typeof SpeechSynthesisUtterance === 'undefined') {
        audioReelsState.hasError = true;
        audioReelsState.isPlaying = false;
        audioReelsState.isPaused = false;
        updateAudioReelPlaybackUI();
        return;
      }

      const narration = buildAudioReelNarration(item);
      if (!narration) {
        audioReelsState.hasError = true;
        updateAudioReelPlaybackUI();
        return;
      }

      const chunks = splitNarrationIntoChunks(narration);
      if (chunks.length === 0) {
        audioReelsState.hasError = true;
        updateAudioReelPlaybackUI();
        return;
      }

      let chunkIndex = 0;
      let hasEverStarted = false;

      const speakNextChunk = () => {
        if (currentToken !== audioReelsState.playToken) return;
        if (chunkIndex >= chunks.length) {
          audioReelsState.isPlaying = false;
          audioReelsState.isPaused = false;
          audioReelsState.utterance = null;
          updateAudioReelPlaybackUI();
          return;
        }

        try {
          if (window.speechSynthesis.paused) {
            window.speechSynthesis.resume();
          }

          const utterance = new SpeechSynthesisUtterance(chunks[chunkIndex]);
          audioReelsState.utterance = utterance;
          utterance.lang = 'tr-TR';
          utterance.rate = 0.96;
          utterance.pitch = 1.02;
          utterance.volume = 1.0;

          const trVoice = getBestTurkishVoice();
          if (trVoice) {
            utterance.voice = trVoice;
          }

          utterance.onstart = () => {
            if (currentToken !== audioReelsState.playToken) return;
            hasEverStarted = true;
            audioReelsState.speechUnlocked = true;
            if (audioReelsState.startWatchdog) {
              clearTimeout(audioReelsState.startWatchdog);
              audioReelsState.startWatchdog = null;
            }
            audioReelsState.isPlaying = true;
            audioReelsState.isPaused = false;
            audioReelsState.hasError = false;
            audioReelsState.needsUserGesture = false;
            updateAudioReelPlaybackUI();
          };

          utterance.onpause = () => {
            if (currentToken !== audioReelsState.playToken) return;
            audioReelsState.isPlaying = false;
            audioReelsState.isPaused = true;
            updateAudioReelPlaybackUI();
          };

          utterance.onresume = () => {
            if (currentToken !== audioReelsState.playToken) return;
            audioReelsState.isPlaying = true;
            audioReelsState.isPaused = false;
            updateAudioReelPlaybackUI();
          };

          utterance.onend = () => {
            if (currentToken !== audioReelsState.playToken) return;
            chunkIndex++;
            speakNextChunk();
          };

          utterance.onerror = (ev) => {
            if (currentToken !== audioReelsState.playToken) return;
            const errCode = ev && ev.error ? ev.error : '';
            if (errCode === 'canceled' || errCode === 'interrupted') return;
            if (errCode === 'not-allowed') {
              audioReelsState.isPlaying = false;
              audioReelsState.isPaused = false;
              audioReelsState.needsUserGesture = true;
              audioReelsState.hasError = false;
              updateAudioReelPlaybackUI();
              return;
            }
            audioReelsState.isPlaying = false;
            audioReelsState.isPaused = false;
            audioReelsState.hasError = true;
            updateAudioReelPlaybackUI();
          };

          window.speechSynthesis.speak(utterance);

          if (chunkIndex === 0) {
            if (audioReelsState.startWatchdog) clearTimeout(audioReelsState.startWatchdog);
            audioReelsState.startWatchdog = setTimeout(() => {
              if (currentToken !== audioReelsState.playToken) return;
              if (!hasEverStarted && !window.speechSynthesis.speaking) {
                audioReelsState.isPlaying = false;
                audioReelsState.isPaused = false;
                audioReelsState.needsUserGesture = true;
                audioReelsState.hasError = false;
                updateAudioReelPlaybackUI();
              }
            }, 950);
          }
        } catch (err) {
          console.error('Sesli Keşfet oynatma hatası:', err);
          audioReelsState.isPlaying = false;
          audioReelsState.isPaused = false;
          audioReelsState.hasError = true;
          updateAudioReelPlaybackUI();
        }
      };

      audioReelsState.isPlaying = true;
      audioReelsState.isPaused = false;
      updateAudioReelPlaybackUI();

      // Kullanıcı dokunuşu ile çağrıldığında (iOS/Android Safari/Chrome) zamanlayıcı beklemeden anında başlat
      if (fromUserGesture) {
        speakNextChunk();
      } else {
        audioReelsState.fallbackTimer = setTimeout(() => {
          if (currentToken === audioReelsState.playToken) {
            speakNextChunk();
          }
        }, 50);
      }
    }

    function updateAudioReelPlaybackUI() {
      const waveContainer = document.getElementById('audioreel-wave-bars');
      const playPauseBtn = document.getElementById('audioreel-playpause-btn');
      const statusText = document.getElementById('audioreel-audio-status');
      const errorBanner = document.getElementById('audioreel-error-banner');

      if (waveContainer) {
        if (audioReelsState.isPlaying && !audioReelsState.isPaused) {
          waveContainer.classList.add('audio-wave-active');
        } else {
          waveContainer.classList.remove('audio-wave-active');
        }
      }

      if (playPauseBtn) {
        if (audioReelsState.isPlaying && !audioReelsState.isPaused) {
          playPauseBtn.innerHTML = `<i data-lucide="pause" class="w-4 h-4 text-stone-950 fill-stone-950"></i>`;
          playPauseBtn.setAttribute('aria-label', 'Sesi Duraklat');
        } else {
          playPauseBtn.innerHTML = `<i data-lucide="play" class="w-4 h-4 text-stone-950 fill-stone-950 ml-0.5"></i>`;
          playPauseBtn.setAttribute('aria-label', 'Sesi Oynat');
        }
      }

      if (statusText) {
        if (audioReelsState.hasError) {
          statusText.textContent = 'Ses oynatılamadı';
        } else if (audioReelsState.needsUserGesture) {
          statusText.textContent = 'Sesi başlatmak için dokun';
        } else if (audioReelsState.isPlaying && !audioReelsState.isPaused) {
          statusText.textContent = 'Sesli anlatım çalıyor';
        } else if (audioReelsState.isPaused) {
          statusText.textContent = 'Duraklatıldı';
        } else {
          statusText.textContent = 'Dinlemek için dokun';
        }
      }

      if (errorBanner) {
        if (audioReelsState.hasError) {
          errorBanner.textContent = 'Cihazınızda Türkçe sesli anlatım başlatılamadı. Tekrar denemek için oynat butonuna dokunun.';
          errorBanner.classList.remove('hidden');
        } else if (audioReelsState.needsUserGesture) {
          errorBanner.textContent = 'Tarayıcı otomatik sesi engelledi. Anlatımı başlatmak için oynat butonuna dokunun.';
          errorBanner.classList.remove('hidden');
        } else {
          errorBanner.classList.add('hidden');
        }
      }

      if (window.lucide) lucide.createIcons();
    }

    // Sesli Keşfet oynat/duraklat ve ekran ortası dokunma ile sesi durdurma / geri açma
    function toggleAudioReelPlayback(e) {
      if (e) e.stopPropagation();
      const items = getAudioReelsItems();
      const currentItem = items[audioReelsState.currentIndex];
      if (!currentItem) return;

      if (!('speechSynthesis' in window)) {
        audioReelsState.hasError = true;
        updateAudioReelPlaybackUI();
        return;
      }

      try {
        if (audioReelsState.isPlaying && !audioReelsState.isPaused) {
          window.speechSynthesis.pause();
          audioReelsState.isPlaying = false;
          audioReelsState.isPaused = true;
          updateAudioReelPlaybackUI();
        } else if (audioReelsState.isPaused) {
          window.speechSynthesis.resume();
          audioReelsState.isPlaying = true;
          audioReelsState.isPaused = false;
          updateAudioReelPlaybackUI();
        } else {
          playAudioReelSpeech(currentItem, true);
        }
      } catch (err) {
        console.error('Sesli Keşfet oynat/duraklat hatası:', err);
        playAudioReelSpeech(currentItem, true);
      }
    }

    function handleAudioReelCenterTap(e) {
      if (!e) return;
      if (e.target.closest('button, a, input, select, textarea, [data-inventor-profile-trigger]')) return;

      const items = getAudioReelsItems();
      const currentItem = items[audioReelsState.currentIndex];
      if (!currentItem) return;

      if (audioReelsState.isPlaying && !audioReelsState.isPaused) {
        stopAudioReelsSpeech();
      } else {
        playAudioReelSpeech(currentItem, true);
      }
    }

    function openAudioReelsTab() {
      loadUserLikes();
      const items = getAudioReelsItems();
      if (items.length === 0) return;

      if (audioReelsState.currentIndex < 0 || audioReelsState.currentIndex >= items.length) {
        audioReelsState.currentIndex = 0;
      }

      renderAudioReelSlide(audioReelsState.currentIndex, 'none');
      bindAudioReelsGestures();
      playAudioReelSpeech(items[audioReelsState.currentIndex], true);
    }

    function navigateAudioReel(direction) {
      if (audioReelsState.isTransitioning) return;
      const items = getAudioReelsItems();
      if (items.length <= 1) return;

      const nextIndex = audioReelsState.currentIndex + direction;
      if (nextIndex < 0 || nextIndex >= items.length) return;

      audioReelsState.isTransitioning = true;
      stopAudioReelsSpeech();

      const slideEl = document.getElementById('audioreel-current-slide');
      if (slideEl) {
        slideEl.style.transition = 'transform 0.24s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.24s ease';
        slideEl.style.transform = `translateY(${direction > 0 ? '-100%' : '100%'})`;
        slideEl.style.opacity = '0.4';
      }

      setTimeout(() => {
        audioReelsState.currentIndex = nextIndex;
        renderAudioReelSlide(nextIndex, direction > 0 ? 'from-bottom' : 'from-top');
        playAudioReelSpeech(items[nextIndex], true);
        audioReelsState.isTransitioning = false;
      }, 220);
    }

    function renderAudioReelSlide(index, enterDirection = 'none') {
      const stage = document.getElementById('audioreels-stage');
      const items = getAudioReelsItems();
      const item = items[index];
      if (!stage || !item) return;

      const isLiked = likedItems.includes(item.id);
      const isSaved = savedItems.includes(item.id);
      const hasPrev = index > 0;
      const hasNext = index < items.length - 1;

      stage.innerHTML = `
        <div id="audioreel-current-slide" onclick="handleAudioReelCenterTap(event)" class="relative w-full h-full flex flex-col justify-end overflow-hidden bg-zinc-950 cursor-pointer">
          <!-- Tam Ekran İcat Görseli -->
          <img
            src="${item.image}"
            alt="${item.title}"
            onerror="this.src='https://placehold.co/800x1200/18181b/f59e0b?text=${encodeURIComponent(item.title)}'"
            class="absolute inset-0 w-full h-full object-cover object-center scale-[1.02]"
          />

          <!-- Okunabilirlik İçin Sinematik Karartma Katmanı -->
          <div class="absolute inset-0 bg-gradient-to-b from-black/65 via-black/25 to-black/90 pointer-events-none"></div>

          <!-- Üst Bilgi Barı -->
          <!-- Sağ Taraf Dikey Etkileşim Butonları (Beğen, Kaydet ve Paylaş) -->
          <div class="absolute right-3.5 bottom-44 z-20 flex flex-col items-center gap-4">
            <button type="button" id="audioreel-like-btn" onclick="toggleLikeAudioReel('${item.id}', event)" class="flex flex-col items-center gap-1 focus:outline-none">
              <div class="w-12 h-12 rounded-full ${isLiked ? 'bg-rose-500/30 border border-rose-400/70' : 'bg-black/45 border border-white/25'} backdrop-blur-md flex items-center justify-center shadow-lg transition-transform active:scale-90">
                <i data-lucide="heart" class="w-6 h-6 ${isLiked ? 'fill-rose-500 text-rose-500' : 'text-white'}"></i>
              </div>
              <span class="text-[10px] font-bold text-white drop-shadow">Beğen</span>
            </button>

            <button type="button" id="audioreel-save-btn" onclick="toggleSaveAudioReel('${item.id}', event)" class="flex flex-col items-center gap-1 focus:outline-none">
              <div class="w-12 h-12 rounded-full ${isSaved ? 'bg-amber-500/35 border border-amber-400/75' : 'bg-black/45 border border-white/25'} backdrop-blur-md flex items-center justify-center shadow-lg transition-transform active:scale-90">
                <i data-lucide="bookmark" class="w-6 h-6 ${isSaved ? 'keep-fixed-yellow' : 'text-white'}"></i>
              </div>
              <span class="text-[10px] font-bold text-white drop-shadow">Kaydet</span>
            </button>

            <button type="button" id="audioreel-share-btn" onclick="shareAudioReelAsFile('${item.id}', event)" class="flex flex-col items-center gap-1 focus:outline-none">
              <div class="w-12 h-12 rounded-full bg-black/45 border border-white/25 backdrop-blur-md flex items-center justify-center shadow-lg transition-transform active:scale-90">
                <i data-lucide="send" class="w-6 h-6 text-white"></i>
              </div>
              <span class="text-[10px] font-bold text-white drop-shadow">Paylaş</span>
            </button>
          </div>

          <!-- Alt İçerik ve Ses Kontrol Alanı -->
          <div class="relative z-10 px-4 pb-24 pr-20 space-y-3">
            <div id="audioreel-error-banner" class="hidden px-3 py-2 rounded-xl bg-rose-950/85 border border-rose-500/40 text-rose-200 text-[11px] font-semibold">
              Cihazınızda sesli anlatım başlatılamadı. Tekrar denemek için oynat butonuna dokunun.
            </div>

            <!-- İcat Başlığı ve Kısa Açıklaması -->
            <div class="space-y-1.5">
              <div class="flex items-center gap-2 flex-wrap">
                <span class="text-[10px] font-extrabold bg-amber-500 text-white px-2 py-0.5 rounded uppercase tracking-wider">
                  ${item.category}
                </span>
                <span class="text-[11px] font-semibold text-stone-300">${item.date}</span>
              </div>

              <h3 class="text-2xl font-black text-white leading-tight drop-shadow">${item.title}</h3>
              <div onclick="event.stopPropagation(); stopAudioReelsSpeech(); openInventorProfileModal('${item.id}');" data-inventor-profile-trigger class="cursor-pointer inline-flex items-center gap-1.5 w-fit active:opacity-80 transition-opacity">
                <p class="text-xs font-bold text-amber-300 underline decoration-amber-300/50 underline-offset-2">${item.inventor}</p>
                <img src="${WHITE_VERIFIED_BADGE_DATA_URL}" alt="Doğrulanmış Mucit" class="w-4 h-4 object-contain shrink-0 drop-shadow select-none pointer-events-none" />
              </div>
              <p class="text-xs text-stone-200 leading-relaxed line-clamp-3">${item.why} ${item.details}</p>
            </div>

            <!-- Ses Oynat / Duraklat ve Animasyonlu Ses Dalgaları -->
            <div class="inline-flex items-center gap-3 px-3.5 py-2 rounded-2xl bg-black/55 backdrop-blur-xl border border-white/15 shadow-lg">
              <button type="button" id="audioreel-playpause-btn" onclick="toggleAudioReelPlayback(event)" aria-label="Sesi Oynat veya Duraklat" class="w-8 h-8 rounded-full bg-amber-400 hover:bg-amber-300 flex items-center justify-center shrink-0 shadow-sm active:scale-90 transition-transform">
                <i data-lucide="pause" class="w-4 h-4 text-stone-950 fill-stone-950"></i>
              </button>

              <div id="audioreel-wave-bars" class="audio-wave-active flex items-center gap-1 h-6 px-1">
                <span class="audio-wave-bar"></span>
                <span class="audio-wave-bar"></span>
                <span class="audio-wave-bar"></span>
                <span class="audio-wave-bar"></span>
                <span class="audio-wave-bar"></span>
                <span class="audio-wave-bar"></span>
                <span class="audio-wave-bar"></span>
              </div>

              <span id="audioreel-audio-status" class="text-[11px] font-bold text-amber-200 whitespace-nowrap">
                Sesli anlatım çalıyor
              </span>
            </div>

            <!-- Kaydırma İpucu -->
            <div class="pt-1 flex items-center gap-3 text-[10px] font-semibold text-stone-300/90">
              ${hasNext ? `
                <button type="button" onclick="navigateAudioReel(1)" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-white/10 hover:bg-white/20 text-white">
                  <i data-lucide="chevron-up" class="w-3.5 h-3.5 text-amber-400"></i>
                  <span>Sonraki icat için yukarı kaydır</span>
                </button>
              ` : ''}
              ${hasPrev ? `
                <button type="button" onclick="navigateAudioReel(-1)" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-white/10 hover:bg-white/20 text-white">
                  <i data-lucide="chevron-down" class="w-3.5 h-3.5 text-amber-400"></i>
                  <span>Önceki</span>
                </button>
              ` : ''}
            </div>
          </div>
        </div>
      `;

      const newSlide = document.getElementById('audioreel-current-slide');
      if (newSlide && enterDirection !== 'none') {
        newSlide.style.transform = `translateY(${enterDirection === 'from-bottom' ? '100%' : '-100%'})`;
        requestAnimationFrame(() => {
          newSlide.style.transition = 'transform 0.28s cubic-bezier(0.22, 1, 0.36, 1)';
          newSlide.style.transform = 'translateY(0)';
        });
      }

      if (window.lucide) lucide.createIcons();
    }

    function bindAudioReelsGestures() {
      const stage = document.getElementById('audioreels-stage');
      if (!stage || stage.dataset.gesturesBound === 'true') return;
      stage.dataset.gesturesBound = 'true';

      let touchStartY = 0;
      let touchCurrentY = 0;
      let isTouching = false;
      let wheelLock = false;

      stage.addEventListener('touchstart', (e) => {
        if (e.touches.length !== 1 || audioReelsState.isTransitioning) return;
        isTouching = true;
        touchStartY = e.touches[0].clientY;
        touchCurrentY = touchStartY;
      }, { passive: true });

      stage.addEventListener('touchmove', (e) => {
        if (!isTouching || e.touches.length !== 1) return;
        touchCurrentY = e.touches[0].clientY;
        const deltaY = touchCurrentY - touchStartY;
        const slideEl = document.getElementById('audioreel-current-slide');
        if (slideEl && Math.abs(deltaY) > 8) {
          slideEl.style.transition = 'none';
          slideEl.style.transform = `translateY(${deltaY * 0.35}px)`;
        }
      }, { passive: true });

      stage.addEventListener('touchend', () => {
        if (!isTouching) return;
        isTouching = false;
        const deltaY = touchCurrentY - touchStartY;
        const threshold = 48;

        if (deltaY <= -threshold) {
          // Yukarı kaydırma -> sonraki icat
          navigateAudioReel(1);
        } else if (deltaY >= threshold) {
          // Aşağı kaydırma -> önceki icat
          navigateAudioReel(-1);
        } else {
          const slideEl = document.getElementById('audioreel-current-slide');
          if (slideEl) {
            slideEl.style.transition = 'transform 0.22s ease';
            slideEl.style.transform = 'translateY(0)';
          }
        }
      });

      stage.addEventListener('wheel', (e) => {
        if (wheelLock || audioReelsState.isTransitioning) return;
        if (Math.abs(e.deltaY) < 24) return;
        wheelLock = true;
        if (e.deltaY > 0) {
          navigateAudioReel(1);
        } else {
          navigateAudioReel(-1);
        }
        setTimeout(() => { wheelLock = false; }, 450);
      }, { passive: true });
    }

    function getCurrentUserRatingKey() {
      if (currentUser && currentUser.email) {
        return currentUser.email.trim().toLowerCase();
      }
      return 'default_user';
    }

    function getInventionRatingStats(key) {
      const baseSeeds = {
        fermuar: { sum: 24, count: 5 },
        telefon: { sum: 29, count: 6 },
        pizza: { sum: 25, count: 5 },
        bisiklet: { sum: 19, count: 4 },
        fotokopi: { sum: 17, count: 4 },
        barkod: { sum: 13, count: 3 },
        guvenlik: { sum: 17, count: 4 },
        tiras: { sum: 13, count: 3 }
      };

      const seed = baseSeeds[key] || { sum: 5, count: 1 };
      const itemEntry = inventionRatings[key] || { users: {} };
      const userMap = itemEntry.users || {};
      const userScores = Object.values(userMap).map(Number).filter(n => n >= 1 && n <= 5);

      const totalCount = seed.count + userScores.length;
      const totalSum = seed.sum + userScores.reduce((acc, val) => acc + val, 0);
      const average = totalCount > 0 ? (totalSum / totalCount) : 0;
      const currentUserScore = userMap[getCurrentUserRatingKey()] || 0;

      return {
        average: Number(average.toFixed(1)),
        count: totalCount,
        userScore: currentUserScore
      };
    }

    function rateInvention(key, stars) {
      const score = parseInt(stars, 10);
      if (!key || isNaN(score) || score < 1 || score > 5) return;

      const userKey = getCurrentUserRatingKey();
      if (!inventionRatings[key]) {
        inventionRatings[key] = { users: {} };
      }
      if (!inventionRatings[key].users) {
        inventionRatings[key].users = {};
      }

      const isUpdate = Boolean(inventionRatings[key].users[userKey]);
      inventionRatings[key].users[userKey] = score;
      localStorage.setItem('kimbuldu_ratings', JSON.stringify(inventionRatings));

      renderPopularList();
      openDetail(key);
      showNotification(
        isUpdate
          ? `Değerlendirmen ${score} yıldız olarak güncellendi!`
          : `Değerlendirmen (${score} yıldız) kaydedildi!`,
        'crown'
      );
    }

    function renderStarIconsHTML(average, sizeClass = 'w-3.5 h-3.5') {
      const rounded = Math.round(average);
      return [1, 2, 3, 4, 5].map(i => `
        <i data-lucide="star" class="${sizeClass} ${i <= rounded ? 'fill-amber-400 text-amber-400' : 'text-stone-300 dark:text-zinc-600'}"></i>
      `).join('');
    }

    function openDetail(key) {
      const item = DATABASE[key];
      if (!item) return;

      const calNow = getRealTimeCalendarParts();
      if (recordWatchHistory) {
        watchHistory = [key, ...watchHistory.filter(k => k !== key)];
        localStorage.setItem('kimbuldu_watch_history', JSON.stringify(watchHistory));
      }
      recordTodayLearnedItem(key, calNow.fullDayKey);

      stopTTS(false);

      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const isSaved = savedItems.includes(key);
      const ratingStats = getInventionRatingStats(key);
      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="relative h-48 -mx-5 -mt-5 rounded-t-3xl overflow-hidden bg-black">
            <img src="${item.image}" alt="${item.title}" class="w-full h-full object-cover opacity-90" />
            <button type="button" onclick="closeModal()" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-black/60 text-white flex items-center justify-center backdrop-blur-md">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <div class="absolute bottom-3 left-4 right-4 text-white">
              <span class="text-[10px] font-extrabold bg-amber-500 px-2 py-0.5 rounded uppercase tracking-wider">${item.category}</span>
              <h3 class="text-2xl font-black leading-tight">${item.title}</h3>
              <p class="text-xs text-stone-300">${item.date} • ${item.location}</p>
            </div>
          </div>

          <div class="space-y-3">
            <!-- İcat Değerlendirmesi (1–5 Yıldız) -->
            <div class="bg-stone-50 dark:bg-zinc-800/90 p-3.5 rounded-2xl border border-stone-200/80 dark:border-zinc-700/70 space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <span class="text-[10px] font-bold text-stone-500 dark:text-zinc-400 uppercase block">İcat Değerlendirmesi</span>
                ${ratingStats.userScore > 0 ? `
                  <span class="px-2.5 py-1 rounded-full bg-amber-100 dark:bg-amber-950/70 text-amber-800 dark:text-amber-300 text-[10px] font-extrabold shrink-0">
                    Puanın: ${ratingStats.userScore}/5
                  </span>
                ` : `
                  <span class="text-[10px] font-bold text-amber-600 dark:text-amber-400 shrink-0">Puan Ver</span>
                `}
              </div>

              <div class="pt-1 border-t border-stone-200/70 dark:border-zinc-700/60 flex items-center justify-between gap-2">
                <span class="text-[11px] font-bold text-stone-600 dark:text-stone-300">
                  ${ratingStats.userScore > 0 ? 'Puanını güncelle:' : 'Yıldızlara dokun:'}
                </span>
                <div class="flex items-center gap-1">
                  ${[1, 2, 3, 4, 5].map(star => {
                    const active = star <= ratingStats.userScore;
                    return `
                      <button
                        type="button"
                        onclick="rateInvention('${item.id}', ${star})"
                        aria-label="${star} Yıldız"
                        class="p-1.5 rounded-xl ${active ? 'bg-amber-100/90 dark:bg-amber-950/60' : 'bg-white dark:bg-zinc-900'} active:scale-90 transition-transform"
                      >
                        <i data-lucide="star" class="w-4 h-4 ${active ? 'fill-amber-400 text-amber-400' : 'text-stone-400 dark:text-zinc-500'}"></i>
                      </button>
                    `;
                  }).join('')}
                </div>
              </div>
            </div>

            <!-- Sesli Okuma Kontrol Çubuğu -->
            <div class="bg-stone-50 dark:bg-zinc-800/90 p-3 rounded-2xl border border-stone-200/80 dark:border-zinc-700/70 space-y-2.5">
              <div class="flex items-center justify-between gap-2 flex-wrap">
                <div id="tts-idle-controls" class="flex items-center">
                  <button type="button" onclick="startTTS('${item.id}')" class="px-3.5 py-2 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-xs flex items-center gap-1.5 shadow-sm active:scale-95 transition-all">
                    <i data-lucide="volume-2" class="w-4 h-4"></i>
                    <span>Sesli Dinle</span>
                  </button>
                </div>

                <div id="tts-active-controls" class="hidden flex items-center gap-1.5 flex-wrap">
                  <span class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-xl bg-amber-100 dark:bg-amber-950/70 text-amber-800 dark:text-amber-300 text-[11px] font-extrabold">
                    <i data-lucide="volume-2" class="w-3.5 h-3.5 animate-pulse"></i>
                    <span id="tts-status-label">Dinleniyor…</span>
                  </span>
                  <button type="button" id="tts-pause-resume-btn" onclick="togglePauseResumeTTS()" class="px-2.5 py-1.5 rounded-xl bg-stone-200 dark:bg-zinc-700 text-stone-800 dark:text-stone-100 font-bold text-[11px] flex items-center gap-1 active:scale-95 transition-all">
                    <i data-lucide="pause" class="w-3.5 h-3.5"></i>
                    <span>Duraklat</span>
                  </button>
                  <button type="button" onclick="stopTTS(true)" class="px-2.5 py-1.5 rounded-xl bg-rose-100 dark:bg-rose-950/60 text-rose-700 dark:text-rose-300 font-bold text-[11px] flex items-center gap-1 active:scale-95 transition-all">
                    <i data-lucide="square" class="w-3 h-3 fill-current"></i>
                    <span>Durdur</span>
                  </button>
                </div>

                <div class="flex items-center gap-1">
                  ${[0.75, 1.0, 1.25, 1.5].map(r => `
                    <button type="button" data-rate="${r}" onclick="setTTSRate(${r}, '${item.id}')" class="tts-rate-btn px-2 py-1 rounded-lg text-[10px] ${ttsState.rate === r ? 'font-extrabold bg-amber-500 text-white shadow-xs' : 'font-bold bg-stone-200/70 dark:bg-zinc-700/70 text-stone-700 dark:text-stone-300'} transition-colors">
                      ${r === 1 ? '1.0x' : r + 'x'}
                    </button>
                  `).join('')}
                </div>
              </div>

              <div id="tts-voice-wrapper" class="hidden pt-1 border-t border-stone-200/70 dark:border-zinc-700/60 flex items-center justify-between gap-2">
                <span class="text-[10px] font-bold text-stone-500 dark:text-zinc-400">Ses Seçimi:</span>
                <select id="tts-voice-select" onchange="setTTSVoice(this.value, '${item.id}')" class="text-[11px] font-semibold bg-white dark:bg-zinc-900 text-stone-800 dark:text-stone-200 border border-stone-200 dark:border-zinc-700 rounded-lg px-2 py-1 max-w-[190px] focus:outline-none focus:ring-1 focus:ring-amber-500"></select>
              </div>
            </div>

            <div onclick="openInventorProfileModal('${item.id}')" class="cursor-pointer bg-amber-50 dark:bg-amber-950/40 p-3 rounded-2xl border border-amber-200/50 dark:border-amber-900/40 active:scale-[0.99] transition-transform">
              <span class="text-[10px] font-bold text-amber-700 dark:text-amber-400 uppercase">Geliştirici / Mucit</span>
              <div class="flex items-center gap-1.5 mt-0.5">
                <h4 class="text-sm font-extrabold text-amber-900 dark:text-amber-200 underline decoration-amber-500/40 underline-offset-2">${item.inventor}</h4>
                <img src="${VERIFIED_BADGE_DATA_URL}" alt="Doğrulanmış Mucit" class="w-4 h-4 object-contain shrink-0 select-none pointer-events-none" />
              </div>
            </div>

            <div class="bg-stone-50 dark:bg-zinc-800 p-3 rounded-2xl space-y-1">
              <span class="text-[10px] font-bold text-stone-500 dark:text-zinc-400 uppercase">Neden İcat Edildi?</span>
              <p class="text-xs text-stone-700 dark:text-zinc-300 leading-relaxed">${item.why}</p>
            </div>

            <div class="bg-stone-50 dark:bg-zinc-800 p-3 rounded-2xl space-y-1">
              <span class="text-[10px] font-bold text-stone-500 dark:text-zinc-400 uppercase">Tarihsel Detaylar</span>
              <p class="text-xs text-stone-700 dark:text-zinc-300 leading-relaxed">${item.details}</p>
            </div>

            <div class="pt-1 flex items-center gap-2.5">
              <button
                type="button"
                onclick="toggleSaveObject('${item.id}')"
                class="flex-1 py-3.5 px-4 rounded-2xl ${isSaved ? 'bg-amber-100 dark:bg-amber-950/60 text-amber-800 dark:text-amber-300 border border-amber-300/70 dark:border-amber-800/60' : 'bg-stone-100 dark:bg-zinc-800 text-stone-800 dark:text-stone-200'} font-extrabold text-xs shadow-xs active:scale-[0.98] transition-transform flex items-center justify-center gap-2"
              >
                <i data-lucide="bookmark" class="w-4 h-4 ${isSaved ? 'fill-amber-500 text-amber-500' : ''}"></i>
                <span>${isSaved ? 'Kaydedildi' : 'Kaydet'}</span>
              </button>

              <button
                type="button"
                id="detail-share-btn-${item.id}"
                onclick="shareInventionDetail('${item.id}', event)"
                class="flex-1 py-3.5 px-4 rounded-2xl bg-amber-500 hover:bg-amber-600 text-white font-extrabold text-xs shadow-md shadow-amber-500/20 active:scale-[0.98] transition-transform flex items-center justify-center gap-2"
              >
                <i data-lucide="send" class="w-4 h-4"></i>
                <span>Paylaş</span>
              </button>
            </div>
          </div>
        </div>
      `;

      showModal();
      if (window.lucide) lucide.createIcons();
    }

    function openInventorProfileModal(key) {
      const item = key ? (DATABASE[key] || Object.values(DAILY_INVENTIONS).find(d => d.id === key)) : null;
      const inventorName = (item && item.inventor) ? item.inventor : 'Örnek Mucit Profili';

      // Aynı mucide ait diğer icatları da topla (tıklanan icat en başta olacak şekilde)
      const relatedInventions = [];
      if (item) {
        relatedInventions.push(item);
      }
      const allKnownInventions = [
        ...Object.values(DATABASE),
        ...Object.values(DAILY_INVENTIONS)
      ];
      allKnownInventions.forEach(entry => {
        if (!entry || !entry.id) return;
        const alreadyAdded = relatedInventions.some(r => r.id === entry.id);
        if (!alreadyAdded && item && entry.inventor === item.inventor) {
          relatedInventions.push(entry);
        }
      });

      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full h-full max-w-none bg-white dark:bg-zinc-950 rounded-none p-0 shadow-2xl overflow-y-auto flex flex-col justify-between text-stone-950 dark:text-white";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="w-full min-h-full flex flex-col justify-between bg-white dark:bg-zinc-950">
          <div>
            <!-- Üst Sarı Şerit ve Geri Butonu -->
            <div class="relative h-28 w-full bg-[#facc15] flex items-center px-4">
              <button type="button" onclick="${key && DATABASE[key] ? `openDetail('${key}')` : 'closeModal()'}" class="p-2 rounded-full bg-black/15 text-stone-950 hover:bg-black/25 active:scale-95 transition-transform" aria-label="Geri">
                <i data-lucide="arrow-left" class="w-5 h-5"></i>
              </button>
            </div>

            <!-- Mucit Adı ve Mavi Doğrulama Rozeti -->
            <div class="px-5 py-4">
              <h2 class="text-xl sm:text-2xl font-black text-stone-950 dark:text-white tracking-tight leading-tight">${inventorName}<img src="${VERIFIED_BADGE_DATA_URL}" alt="Doğrulanmış Mucit" class="inline-block align-middle ml-2 w-7 h-7 object-contain select-none pointer-events-none" /></h2>
            </div>

            <!-- Gri Ayırıcı Çizgi -->
            <div class="h-2.5 w-full bg-[#cbd5e1] dark:bg-zinc-800"></div>
          </div>

          <!-- Paylaşılan İcatlar Alanı -->
          <div class="flex-1 px-5 py-8 flex flex-col justify-center">
            ${relatedInventions.length > 0 ? `
              <div class="w-full max-w-md mx-auto space-y-3">
                <p class="text-xs font-extrabold uppercase tracking-wider text-stone-500 dark:text-zinc-400 text-center">İcatlar</p>
                <div class="space-y-3">
                  ${relatedInventions.map(inv => `
                    <div onclick="openDetail('${inv.id}')" class="cursor-pointer bg-stone-50 hover:bg-stone-100 dark:bg-zinc-900 dark:hover:bg-zinc-800 border border-stone-200 dark:border-zinc-800 rounded-2xl p-3.5 flex items-center gap-3.5 shadow-xs active:scale-[0.99] transition-all">
                      <img src="${inv.image}" alt="${inv.title}" onerror="this.src='https://placehold.co/120x120/facc15/18181b?text=${encodeURIComponent(inv.title)}'" class="w-16 h-16 rounded-xl object-cover shrink-0 bg-stone-200 dark:bg-zinc-800" />
                      <div class="min-w-0 flex-1 text-left">
                        <span class="text-[10px] font-extrabold uppercase tracking-wider text-amber-700 dark:text-amber-300 bg-amber-100 dark:bg-amber-950/60 px-2 py-0.5 rounded">${inv.category || 'İcat'}</span>
                        <h3 class="text-base font-black text-stone-950 dark:text-white truncate mt-1">${inv.title}</h3>
                        <p class="text-xs font-medium text-stone-600 dark:text-zinc-400 truncate">${inv.date || ''} ${inv.location ? '• ' + inv.location : ''}</p>
                      </div>
                      <i data-lucide="chevron-right" class="w-5 h-5 text-stone-400 dark:text-zinc-500 shrink-0"></i>
                    </div>
                  `).join('')}
                </div>
              </div>
            ` : `
              <div class="px-6 py-10 text-center">
                <p class="text-3xl sm:text-4xl font-black text-stone-950 dark:text-white leading-tight max-w-xs mx-auto">
                  İcatlar burada görünür
                </p>
              </div>
            `}
          </div>
        </div>
      `;

      showModal();
      if (window.lucide) lucide.createIcons();
    }

    function buildInventionSharePayload(key) {
      const item = key
        ? (DATABASE[key] || Object.values(DAILY_INVENTIONS).find(d => d.id === key))
        : null;

      const safeTitle = (item && typeof item.title === 'string' && item.title.trim())
        ? item.title.trim()
        : 'Buluş Hikâyesi';
      const safeInventor = (item && typeof item.inventor === 'string' && item.inventor.trim())
        ? item.inventor.trim()
        : 'Bilinmeyen Mucit';
      const safeDate = (item && typeof item.date === 'string' && item.date.trim())
        ? item.date.trim()
        : '';
      const safeWhy = (item && typeof item.why === 'string' && item.why.trim())
        ? item.why.trim()
        : '';
      const safeDetails = (item && typeof item.details === 'string' && item.details.trim())
        ? item.details.trim()
        : '';
      const safeImage = (item && typeof item.image === 'string' && /^https?:\/\//i.test(item.image.trim()))
        ? item.image.trim()
        : '';

      const lines = [
        `KİM BULDU? — ${safeTitle}`,
        `Mucit: ${safeInventor}`,
        safeDate ? `Yıl / Dönem: ${safeDate}` : '',
        safeWhy ? `Neden İcat Edildi: ${safeWhy}` : '',
        safeDetails ? `Açıklama: ${safeDetails}` : ''
      ].filter(Boolean);

      const shareText = lines.join('\n');
      const currentHref = (typeof window !== 'undefined' && window.location && typeof window.location.href === 'string')
        ? window.location.href
        : '';
      const validShareUrl = /^https?:\/\//i.test(currentHref) ? currentHref : safeImage;

      return {
        title: `KİM BULDU? — ${safeTitle}`,
        text: shareText,
        url: validShareUrl,
        imageUrl: safeImage
      };
    }

    async function shareInventionDetail(key, e) {
      if (e) {
        e.preventDefault();
        e.stopPropagation();
      }
      if (isShareSheetPresenting) return;

      const payload = buildInventionSharePayload(key);
      const shareData = {
        title: payload.title,
        text: payload.text
      };
      if (payload.url) {
        shareData.url = payload.url;
      }

      isShareSheetPresenting = true;
      try {
        if (
          typeof window !== 'undefined' &&
          window.webkit &&
          window.webkit.messageHandlers &&
          window.webkit.messageHandlers.shareSheet &&
          typeof window.webkit.messageHandlers.shareSheet.postMessage === 'function'
        ) {
          window.webkit.messageHandlers.shareSheet.postMessage({
            title: payload.title,
            text: payload.text,
            url: payload.url || '',
            imageUrl: payload.imageUrl || ''
          });
          return;
        }

        if (typeof navigator !== 'undefined' && typeof navigator.share === 'function') {
          let finalShareData = shareData;
          if (typeof navigator.canShare === 'function' && !navigator.canShare(shareData)) {
            finalShareData = { title: payload.title, text: payload.text };
          }
          await navigator.share(finalShareData);
          return;
        }

        shareObject(payload.title);
      } catch (err) {
        if (err && (err.name === 'AbortError' || err.name === 'InvalidStateError')) {
          return;
        }
        shareObject(payload.title);
      } finally {
        setTimeout(() => {
          isShareSheetPresenting = false;
        }, 350);
      }
    }

    // Sesli anlatım metninden paylaşılabilir bir WAV ses dosyası (Blob + Base64) üretir
    function createNarrationAudioFilePayload(item) {
      const safeTitle = (item && typeof item.title === 'string' && item.title.trim())
        ? item.title.trim()
        : 'Sesli-Kesif';
      const narrationText = buildAudioReelNarration(item) || `${safeTitle} sesli anlatımı.`;

      const sampleRate = 22050;
      const numChannels = 1;
      const bitsPerSample = 16;
      const durationSec = Math.max(2.5, Math.min(12, narrationText.length * 0.045));
      const numSamples = Math.floor(sampleRate * durationSec);
      const dataSize = numSamples * numChannels * (bitsPerSample / 8);
      const buffer = new ArrayBuffer(44 + dataSize);
      const view = new DataView(buffer);

      const writeAscii = (offset, str) => {
        for (let i = 0; i < str.length; i++) {
          view.setUint8(offset + i, str.charCodeAt(i));
        }
      };

      writeAscii(0, 'RIFF');
      view.setUint32(4, 36 + dataSize, true);
      writeAscii(8, 'WAVE');
      writeAscii(12, 'fmt ');
      view.setUint32(16, 16, true);
      view.setUint16(20, 1, true);
      view.setUint16(22, numChannels, true);
      view.setUint32(24, sampleRate, true);
      view.setUint32(28, sampleRate * numChannels * (bitsPerSample / 8), true);
      view.setUint16(32, numChannels * (bitsPerSample / 8), true);
      view.setUint16(34, bitsPerSample, true);
      writeAscii(36, 'data');
      view.setUint32(40, dataSize, true);

      let charSeed = 0;
      for (let i = 0; i < narrationText.length; i++) {
        charSeed = (charSeed + narrationText.charCodeAt(i) * (i + 1)) % 997;
      }

      const baseFreq = 220 + (charSeed % 110);
      for (let i = 0; i < numSamples; i++) {
        const t = i / sampleRate;
        const phraseEnv = 0.55 + 0.45 * Math.sin(Math.PI * 2 * 1.4 * t);
        const edgeFade = Math.min(1, t / 0.15, (durationSec - t) / 0.25);
        const modFreq = baseFreq + 32 * Math.sin(2 * Math.PI * 3.1 * t);
        const sampleWave =
          0.55 * Math.sin(2 * Math.PI * modFreq * t) +
          0.25 * Math.sin(2 * Math.PI * (modFreq * 1.5) * t) +
          0.12 * Math.sin(2 * Math.PI * (modFreq * 2.0) * t);
        const amp = Math.max(-1, Math.min(1, sampleWave * phraseEnv * edgeFade * 0.45));
        view.setInt16(44 + i * 2, amp * 32767, true);
      }

      const blob = new Blob([buffer], { type: 'audio/wav' });
      const slug = safeTitle
        .toLocaleLowerCase('tr-TR')
        .replace(/[^a-z0-9ğüşıöç]+/gi, '-')
        .replace(/^-+|-+$/g, '') || 'sesli-kesif';
      const fileName = `${slug}-sesli-kesif.wav`;

      let base64 = '';
      try {
        const bytes = new Uint8Array(buffer);
        const chunkSize = 0x8000;
        let binary = '';
        for (let i = 0; i < bytes.length; i += chunkSize) {
          const slice = bytes.subarray(i, i + chunkSize);
          binary += String.fromCharCode.apply(null, slice);
        }
        base64 = btoa(binary);
      } catch (e) {
        base64 = '';
      }

      return { blob, fileName, base64, mimeType: 'audio/wav', narrationText };
    }

    // Sesli Keşfet paylaş butonuna basıldığında ses dosyasını paylaşım menüsü üzerinden sunar
    async function shareAudioReelAsFile(key, e) {
      if (e) {
        e.preventDefault();
        e.stopPropagation();
      }
      if (isAudioReelSharing) return;

      const item = key
        ? (DATABASE[key] || Object.values(DAILY_INVENTIONS).find(d => d.id === key))
        : null;
      if (!item) return;

      isAudioReelSharing = true;
      try {
        const audioPayload = createNarrationAudioFilePayload(item);

        // Yerel mobil köprü (WKWebView) varsa doğrudan ses dosyası olarak paylaşım menüsünü aç
        if (
          typeof window !== 'undefined' &&
          window.webkit &&
          window.webkit.messageHandlers &&
          window.webkit.messageHandlers.shareAudioFile &&
          typeof window.webkit.messageHandlers.shareAudioFile.postMessage === 'function'
        ) {
          window.webkit.messageHandlers.shareAudioFile.postMessage({
            title: `${item.title} — Sesli Keşfet`,
            fileName: audioPayload.fileName,
            mimeType: audioPayload.mimeType,
            base64: audioPayload.base64,
            text: audioPayload.narrationText
          });
          return;
        }

        // Web Share API ile gerçek File (audio/wav) paylaşımı
        if (
          typeof File !== 'undefined' &&
          typeof navigator !== 'undefined' &&
          typeof navigator.share === 'function'
        ) {
          const audioFile = new File([audioPayload.blob], audioPayload.fileName, {
            type: audioPayload.mimeType,
            lastModified: Date.now()
          });
          const fileShareData = {
            title: `${item.title} — Sesli Keşfet`,
            text: `${item.title} sesli anlatımı`,
            files: [audioFile]
          };

          if (typeof navigator.canShare !== 'function' || navigator.canShare({ files: [audioFile] })) {
            await navigator.share(fileShareData);
            return;
          }
        }

        // Tarayıcı dosya paylaşımını desteklemiyorsa ses dosyasını indir
        const downloadUrl = URL.createObjectURL(audioPayload.blob);
        const link = document.createElement('a');
        link.href = downloadUrl;
        link.download = audioPayload.fileName;
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        setTimeout(() => URL.revokeObjectURL(downloadUrl), 1500);
      } catch (err) {
        if (err && (err.name === 'AbortError' || err.name === 'InvalidStateError')) {
          return;
        }
        try {
          const fallbackPayload = createNarrationAudioFilePayload(item);
          const url = URL.createObjectURL(fallbackPayload.blob);
          const a = document.createElement('a');
          a.href = url;
          a.download = fallbackPayload.fileName;
          document.body.appendChild(a);
          a.click();
          document.body.removeChild(a);
          setTimeout(() => URL.revokeObjectURL(url), 1500);
        } catch (_) {}
      } finally {
        setTimeout(() => {
          isAudioReelSharing = false;
        }, 350);
      }
    }

    function shareObject(title) {
      if (navigator.share) {
        navigator.share({
          title: `KİM BULDU? — ${title}`,
          text: `${title} hakkında ilginç bilgileri KİM BULDU? uygulamasında keşfettim!`,
          url: window.location.href
        }).catch(console.error);
      } else {
        showNotification(`"${title}" paylaşım bağlantısı kopyalandı!`, 'crown');
      }
    }

    function renderPopularList() {
      const container = document.getElementById('popular-list');
      if (!container) return;
      const popularKeys = Object.keys(DATABASE).filter(k => !k.startsWith('daily_'));
      container.innerHTML = popularKeys.map(k => {
        const item = DATABASE[k];
        return `
          <div onclick="openDetail('${item.id}')" class="cursor-pointer bg-white dark:bg-zinc-900 border border-stone-200/80 dark:border-zinc-800 p-3 rounded-2xl shadow-sm space-y-2 active:scale-[0.98] transition-transform">
            <img src="${item.image}" alt="${item.title}" class="w-full h-24 object-cover rounded-xl bg-stone-100 dark:bg-zinc-800" />
            <div>
              <h5 class="font-extrabold text-xs text-stone-900 dark:text-white">${item.title}</h5>
              <p class="text-[10px] text-stone-400 truncate">${item.inventor}</p>
            </div>
          </div>
        `;
      }).join('');
    }

    // Crumby yapay zeka asistanı sekmesini başlatır, oturumları yükler ve mesaj akışını çizer
    function getCrumbySessionsStorageKey() {
      const userId = currentUser && currentUser.email ? currentUser.email.trim().toLowerCase() : 'default';
      return `kimbuldu_crumby_sessions_${userId}`;
    }

    function saveCrumbySessions() {
      try {
        localStorage.setItem(getCrumbySessionsStorageKey(), JSON.stringify(crumbySessions));
      } catch (e) {
        console.error('Crumby sohbet geçmişi kaydedilemedi:', e);
      }
    }

    function ensureCrumbySessionsLoaded() {
      if (Array.isArray(crumbySessions) && crumbySessions.length > 0 && activeCrumbySessionId) {
        const currentSession = crumbySessions.find(s => s.id === activeCrumbySessionId);
        if (currentSession) {
          crumbyChatHistory = currentSession.messages;
          return;
        }
      }

      try {
        const raw = localStorage.getItem(getCrumbySessionsStorageKey());
        const parsed = raw ? JSON.parse(raw) : [];
        if (Array.isArray(parsed) && parsed.length > 0) {
          crumbySessions = parsed;
          activeCrumbySessionId = crumbySessions[0].id;
          crumbyChatHistory = crumbySessions[0].messages || [];
          return;
        }
      } catch (e) {
        // Yeni oturum oluşturmaya devam et
      }

      const initialSession = {
        id: `session_${Date.now()}`,
        title: 'Yeni Sohbet',
        updatedAt: new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' }),
        messages: Array.isArray(crumbyChatHistory) ? [...crumbyChatHistory] : []
      };
      crumbySessions = [initialSession];
      activeCrumbySessionId = initialSession.id;
      crumbyChatHistory = initialSession.messages;
      saveCrumbySessions();
    }

    function toggleCrumbySessionsPanel(e) {
      if (e) e.stopPropagation();
      const panel = document.getElementById('crumby-sessions-panel');
      if (!panel) return;
      const willOpen = panel.classList.contains('hidden');
      if (willOpen) {
        ensureCrumbySessionsLoaded();
        renderCrumbySessionsList();
        panel.classList.remove('hidden');
        if (window.lucide) lucide.createIcons();
      } else {
        panel.classList.add('hidden');
      }
    }

    function closeCrumbySessionsPanel() {
      document.getElementById('crumby-sessions-panel')?.classList.add('hidden');
    }

    function createNewCrumbySession() {
      ensureCrumbySessionsLoaded();
      const nowLabel = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
      const newSession = {
        id: `session_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
        title: 'Yeni Sohbet',
        updatedAt: nowLabel,
        messages: []
      };
      crumbySessions.unshift(newSession);
      activeCrumbySessionId = newSession.id;
      crumbyChatHistory = newSession.messages;
      saveCrumbySessions();
      renderCrumbyMessages();
      renderCrumbySessionsList();
      closeCrumbySessionsPanel();
      if (window.lucide) lucide.createIcons();
      document.getElementById('crumby-chat-input')?.focus();
    }

    function switchCrumbySession(sessionId) {
      ensureCrumbySessionsLoaded();
      const target = crumbySessions.find(s => s.id === sessionId);
      if (!target) return;
      activeCrumbySessionId = target.id;
      crumbyChatHistory = target.messages || [];
      renderCrumbyMessages();
      renderCrumbySessionsList();
      closeCrumbySessionsPanel();
    }

    function renderCrumbySessionsList() {
      const listEl = document.getElementById('crumby-sessions-list');
      if (!listEl) return;

      if (!Array.isArray(crumbySessions) || crumbySessions.length === 0) {
        listEl.innerHTML = `
          <div class="p-6 text-center text-xs text-stone-400 bg-stone-50 dark:bg-zinc-900 rounded-2xl border border-stone-200/80 dark:border-zinc-800">
            Henüz kayıtlı bir sohbet yok. Yeni Sohbet butonuna basarak başlayabilirsin.
          </div>
        `;
        return;
      }

      listEl.innerHTML = crumbySessions.map(session => {
        const isActive = session.id === activeCrumbySessionId;
        const msgCount = Array.isArray(session.messages) ? session.messages.length : 0;
        const lastMsg = msgCount > 0 ? session.messages[msgCount - 1].text : 'Henüz mesaj yazılmadı';
        const safeTitle = String(session.title || 'Yeni Sohbet')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;');
        const safePreview = String(lastMsg || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;');

        return `
          <button
            type="button"
            onclick="switchCrumbySession('${session.id}')"
            class="w-full text-left p-3.5 rounded-2xl border transition-all flex items-center justify-between gap-3 ${
              isActive
                ? 'bg-amber-50 dark:bg-amber-950/40 border-amber-500 shadow-xs'
                : 'bg-stone-50 dark:bg-zinc-900 border-stone-200/80 dark:border-zinc-800 hover:border-amber-500/50'
            }"
          >
            <div class="min-w-0 flex-1 space-y-0.5">
              <div class="flex items-center gap-2">
                <span class="text-xs font-black text-stone-950 dark:text-white truncate">${safeTitle}</span>
                ${isActive ? '<span class="text-[10px] font-extrabold px-2 py-0.5 rounded-full bg-amber-500 text-white shrink-0">Aktif</span>' : ''}
              </div>
              <p class="text-[11px] text-stone-500 dark:text-zinc-400 truncate">${safePreview}</p>
            </div>
            <div class="text-right shrink-0 space-y-1">
              <span class="block text-[10px] font-bold text-stone-400">${session.updatedAt || ''}</span>
              <span class="block text-[10px] font-semibold text-amber-600 dark:text-amber-400">${msgCount} mesaj</span>
            </div>
          </button>
        `;
      }).join('');
    }

    function initCrumbyTab() {
      ensureCrumbySessionsLoaded();
      closeCrumbySessionsPanel();
      renderCrumbyMessages();
      if (window.lucide) lucide.createIcons();
    }

    function renderCrumbyMessages() {
      const container = document.getElementById('crumby-chat-messages');
      if (!container) return;

      if (!Array.isArray(crumbyChatHistory) || crumbyChatHistory.length === 0) {
        container.innerHTML = '';
        return;
      }

      container.innerHTML = crumbyChatHistory.map(msg => {
        const isUser = msg.role === 'user';
        const safeText = String(msg.text || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/\n/g, '<br>');

        return `
          <div class="flex ${isUser ? 'justify-end' : 'justify-start'}">
            <div class="max-w-[82%] rounded-2xl px-3.5 py-2.5 text-xs font-medium leading-relaxed ${
              isUser
                ? 'bg-amber-500 text-white rounded-br-sm'
                : 'bg-stone-100 dark:bg-zinc-900 text-stone-900 dark:text-stone-100 border border-stone-200 dark:border-zinc-800 rounded-bl-sm'
            }">
              ${safeText}
            </div>
          </div>
        `;
      }).join('');

      container.scrollTop = container.scrollHeight;
    }

    // Kullanıcının o anki uygulama durumunu, sekmelerini, kayıtlarını ve özellik mantığını özetleyen bağlam metni oluşturur
    function buildCrumbyAppKnowledgeContext() {
      const userName = (currentUser && currentUser.name) ? currentUser.name : 'Henüz profil oluşturulmamış';
      const isPlus = Boolean(currentUser && currentUser.isPlus);
      const isVerified = Boolean(currentUser && currentUser.isVerified);
      const savedTitles = savedItems
        .map(k => (DATABASE[k] && DATABASE[k].title) || k)
        .filter(Boolean);
      const likedTitles = likedItems
        .map(k => (DATABASE[k] && DATABASE[k].title) || k)
        .filter(Boolean);
      const historyTitles = watchHistory
        .map(k => (DATABASE[k] && DATABASE[k].title) || k)
        .filter(Boolean);
      const catalogSummary = Object.keys(DATABASE)
        .filter(k => !k.startsWith('daily_'))
        .map(k => {
          const item = DATABASE[k];
          return `${item.title} (Mucit: ${item.inventor}, Tarih: ${item.date}, Yer: ${item.location}, Kategori: ${item.category})`;
        })
        .join(' | ');
      const dictionarySummary = INVENTION_DICTIONARY
        .map(g => `${g.letter}: ${g.items.map(([t]) => t).join(', ')}`)
        .join(' | ');
      const quizSummary = QUIZ_QUESTIONS
        .map((q, i) => `Soru ${i + 1}: "${q.question}" -> Doğru Cevap: "${q.options[q.answer]}"`)
        .join(' | ');

      return [
        "Sen 'KİM BULDU?' uygulamasının yapay zeka asistanı Crumby'sin.",
        "Uygulama içindeki her özelliği, çalışma mantığını, kuralları ve küçük detayları biliyorsun. Kullanıcı uygulama içi bir şey sorduğunda uydurma bilgi vermeden bu gerçek uygulama mantığına göre net, doğru ve yardımsever yanıt ver.",
        "--- UYGULAMA SEKMELERİ VE NAVİGASYON ---",
        "1. Keşfet (discover): Üstte kullanıcının adına özel karşılama görseli ('Hoş geldin [İsim]'), 'Etrafındaki bir şeyi göster' kamera tarama kartı (canlı kamera veya galeriden fotoğraf seçme/analiz), 'Bugün ne icat edildi?' gerçek zamanlı/tarihe göre günlük icat kartı, 'Bana Bir Şey Öğret' rastgele buluş butonu ve 'Popüler Nesneler' listesi bulunur.",
        "2. Sesli Keşfet (audioreels): Reels tarzı dikey kaydırmalı (yukarı/aşağı kaydırma veya tekerlek) sesli anlatım ekranıdır. Her icat için Türkçe sesli anlatım otomatik oynatılır; ekran ortasına dokunarak sesi durdurup/geri açabilir, oynat/duraklat butonunu kullanabilir, Beğen (kalp), Kaydet (yer imi) ve Paylaş (WAV ses dosyası olarak paylaşım/indirme) butonlarını kullanabilir, mucit adına tıklayarak mucit profilini açabilirsin.",
        "3. Crumby (search): Senin (Crumby) sohbet ekranındır. Sohbet geçmişi bu oturumda tutulur, mesaj gönderildiğinde Gemini API ile yanıt üretilir.",
        "4. Tahmin (quiz): Buluş Bilgi Yarışması sekmesidir. 3 temel soru vardır; standart kullanıcıda 4 can (♥) bulunur, yanlış cevapta can 1 azalır, Plus üyelerde can sınırsızdır (∞). Can bitince kırmızı uyarı ekranı açılır ve Plus önerilir.",
        "5. Profil (profile): Kullanıcı adı, e-posta, avatar, doğrulama rozeti (mavi onay rozeti) ve Plus tacı (doğrulanmış değilse Plus'ta taç görünür) yer alır. Kaydedilen sayısı, Quiz sayısı ve Gün Seri istatistikleri bulunur. İçinde: 'Buton ve Vurgu Rengi' özelleştirme (Plus üyelerde 6 hazır renk + özel renk seçici + varsayılana sıfırlama; Plus değilse 'Plus Özel' kilidi ve Plus ekranı), 'İcat sözlüğü' (A-Z/harf gruplu sözlük, canlı arama, akıllı öneriler, Enter ile en alta kaydırma ve temizleme butonu), 'Ben bir mucidim' (icat adı ve kanıt/patent açıklaması + isteğe bağlı görsel/fotoğraf ile AI doğrulama), 'Bir icat buldum' (bulunan icat adı, açıklama ve zorunlu görsel/fotoğraf ile AI özgünlük doğrulama), 'Bugün öğrendiklerim' kartı, 'Koleksiyonum & Favoriler' listesi (kaydedilen ve beğenilen icatlar; tıklayınca detay modalı açılır), 'İcat izleme geçmişi' (izlenen icatlar; sağ üst üç noktadan geçmişi silme veya 'Geçmişi kaydetme/kaydet' açıp kapatma), 'Başarı Rozetleri' ('İlk Kayıt', 'Quiz Ustası', '7 Gün Seri') ve 'Tüm Verileri Sıfırla' butonu vardır.",
        "--- ÜST HEADER VE DİĞER ÖZELLİKLER ---",
        "- 'Emoji ile Tahmin' butonu: 30 soruluk emoji tahmin oyunu açar; doğru/yanlış kontrolü yapar, skoru artırır ve sıradaki soruya geçer.",
        "- 'Plus’ı ücretsiz dene!' / 'Plus’ı yönet' butonu: Plus avantajlarını (Plus rozeti, Reklamsız, Daha çok yapay zeka kredisi, Renk temasını değiştir) gösterir; ücretsiz aktif edilir. Plus aktifse 'Plus’ı yönet' açılır ve abonelik detayları / iptal akışı (şifre doğrulama veya 7AIKb3A güvenlik şifresi) sunulur.",
        "- İcat detay penceresi: 1-5 yıldız puanlama (kullanıcıya özel kaydedilir ve ortalama güncellenir), 'Sesli Dinle' (0.75x, 1.0x, 1.25x, 1.5x hız, duraklat/devam/durdur, Türkçe ses seçimi), mucit adı (tıklanınca mucit profili açılır), neden icat edildiği, tarihsel detaylar, Kaydet ve Paylaş butonları bulunur.",
        "- Profil oluşturma ve düzenleme: Ad alanı en fazla 18 harf sınırındadır (aşılırsa 'Lütfen harf sınırını aşmayınız.' uyarısı çıkar); 10 farklı avatar seçeneği vardır; şifre göster/gizle göz butonu bulunur; açık/koyu tema değiştirilebilir.",
        "--- KULLANICININ GÜNCEL DURUMU ---",
        `Kullanıcı Adı: ${userName} | Plus Üye mi: ${isPlus ? 'Evet' : 'Hayır'} | Doğrulanmış Profil mi: ${isVerified ? 'Evet' : 'Hayır'}`,
        `Kaydedilen İcatlar (${savedTitles.length}): ${savedTitles.length ? savedTitles.join(', ') : 'Yok'}`,
        `Beğenilen İcatlar (${likedTitles.length}): ${likedTitles.length ? likedTitles.join(', ') : 'Yok'}`,
        `İzleme Geçmişi (${historyTitles.length}): ${historyTitles.length ? historyTitles.join(', ') : 'Yok'}`,
        `Quiz Durumu: Soru ${quizState.current + 1}/${QUIZ_QUESTIONS.length}, Skor: ${quizState.score}, Çözülen: ${quizState.solvedCount}, Can: ${isPlus ? 'Sınırsız' : quizState.hearts}`,
        `İzleme Geçmişi Kaydı Açık mı: ${recordWatchHistory ? 'Evet' : 'Hayır'} | Aktif Vurgu Rengi: ${currentAccentColor}`,
        "--- UYGULAMA VERİTABANI ÖZETİ ---",
        `İcatlar: ${catalogSummary}`,
        `Sözlük: ${dictionarySummary}`,
        `Quiz Soruları: ${quizSummary}`
      ].join('\n');
    }

    // Kullanıcının Crumby mesajını Gemini API'ye gönderir ve yanıtı gösterir
    async function sendCrumbyMessage() {
      const inputEl = document.getElementById('crumby-chat-input');
      if (!inputEl || isCrumbySending) return;

      const userText = inputEl.value.trim();
      if (!userText) return;

      isCrumbySending = true;
      inputEl.value = '';
      closeCrumbySessionsPanel();
      ensureCrumbySessionsLoaded();
      const activeSession = crumbySessions.find(s => s.id === activeCrumbySessionId);
      if (activeSession) {
        if (!activeSession.title || activeSession.title === 'Yeni Sohbet') {
          activeSession.title = userText.length > 34 ? `${userText.slice(0, 34)}...` : userText;
        }
        activeSession.updatedAt = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
      }
      crumbyChatHistory.push({ role: 'user', text: userText });
      saveCrumbySessions();
      renderCrumbyMessages();

      const container = document.getElementById('crumby-chat-messages');
      const loadingId = 'crumby-typing-indicator';
      if (container) {
        const typingEl = document.createElement('div');
        typingEl.id = loadingId;
        typingEl.className = 'flex justify-start';
        typingEl.innerHTML = `
          <div class="rounded-2xl rounded-bl-sm px-3.5 py-2.5 text-xs font-bold bg-stone-100 dark:bg-zinc-900 text-stone-500 dark:text-zinc-400 border border-stone-200 dark:border-zinc-800">
            Crumby düşünüyor...
          </div>
        `;
        container.appendChild(typingEl);
        container.scrollTop = container.scrollHeight;
      }

      const apiKey = "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;
      const apiContents = crumbyChatHistory.map(m => ({
        role: m.role === 'user' ? 'user' : 'model',
        parts: [{ text: m.text }]
      }));

      const payload = {
        contents: apiContents,
        systemInstruction: {
          parts: [{
            text: buildCrumbyAppKnowledgeContext()
          }]
        }
      };

      const delays = [1000, 2000, 4000];
      let replyText = 'Şu anda yanıt oluşturulamadı, lütfen tekrar dene.';

      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            if (attempt < delays.length) {
              await new Promise(r => setTimeout(r, delays[attempt]));
              continue;
            }
            break;
          }

          const result = await response.json();
          const candidateText = result?.candidates?.[0]?.content?.parts?.[0]?.text;
          if (candidateText && candidateText.trim()) {
            replyText = candidateText.trim();
          }
          break;
        } catch (err) {
          if (attempt < delays.length) {
            await new Promise(r => setTimeout(r, delays[attempt]));
            continue;
          }
        }
      }

      document.getElementById(loadingId)?.remove();
      crumbyChatHistory.push({ role: 'model', text: replyText });
      const activeSessionAfter = crumbySessions.find(s => s.id === activeCrumbySessionId);
      if (activeSessionAfter) {
        activeSessionAfter.updatedAt = new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' });
      }
      saveCrumbySessions();
      renderCrumbyMessages();
      isCrumbySending = false;
    }

    function renderCollection() {
      const container = document.getElementById('collection-list');
      if (!container) return;

      const combinedKeys = Array.from(new Set([...savedItems, ...likedItems]));
      const validKeys = combinedKeys.filter(key => DATABASE[key] || Object.values(DAILY_INVENTIONS).find(d => d.id === key));

      if (validKeys.length === 0) {
        container.innerHTML = `
          <div class="p-6 text-center text-xs text-stone-400 bg-white dark:bg-zinc-900 rounded-2xl border border-stone-100 dark:border-zinc-800">
            Henüz hiçbir nesne kaydetmedin veya beğenmedin.
          </div>
        `;
        return;
      }

      container.innerHTML = validKeys.map(key => {
        const item = DATABASE[key] || Object.values(DAILY_INVENTIONS).find(d => d.id === key);
        if (!item) return '';
        const isSaved = savedItems.includes(key);
        const isLiked = likedItems.includes(key);
        return `
          <div role="button" tabindex="0" onclick="openDetail('${key}')" onkeydown="if(event.key==='Enter'||event.key===' '){event.preventDefault();openDetail('${key}');}" class="cursor-pointer bg-white dark:bg-zinc-900 p-3 rounded-2xl border border-stone-200/80 dark:border-zinc-800 flex items-center justify-between active:scale-[0.99] transition-transform hover:border-amber-500/60">
            <div class="flex items-center gap-3 min-w-0">
              <img src="${item.image}" alt="${item.title}" class="w-10 h-10 rounded-lg object-cover shrink-0" />
              <div class="min-w-0">
                <h5 class="font-bold text-xs text-stone-900 dark:text-white truncate">${item.title}</h5>
                <span class="text-[10px] text-amber-600 dark:text-amber-400 font-semibold">${item.category}</span>
              </div>
            </div>
            <div class="flex items-center gap-2 shrink-0">
              ${isLiked ? '<i data-lucide="heart" class="w-4 h-4 text-rose-500 fill-rose-500"></i>' : ''}
              ${isSaved ? '<i data-lucide="bookmark" class="w-4 h-4 text-amber-500 fill-amber-500"></i>' : ''}
              <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400"></i>
            </div>
          </div>
        `;
      }).join('');
      lucide.createIcons();
    }

    function updateQuizHeartsUI() {
      const countEl = document.getElementById('quiz-hearts-count');
      if (!countEl) return;
      const isPlus = Boolean(currentUser && currentUser.isPlus);
      if (isPlus) {
        countEl.textContent = '∞';
      } else {
        const currentHearts = typeof quizState.hearts === 'number' ? quizState.hearts : 4;
        countEl.textContent = String(Math.max(0, currentHearts));
      }
    }

    function openOutOfHeartsModal() {
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full h-full max-w-none bg-[#ff2a2a] rounded-none p-6 shadow-2xl overflow-y-auto flex flex-col justify-between text-white";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="max-w-md mx-auto w-full flex flex-col justify-between min-h-full py-4 text-center">
          <div class="flex items-center justify-center gap-2 pt-2">
            <svg class="w-24 h-24 text-[#b91c1c] shrink-0" viewBox="0 0 24 24" fill="currentColor" stroke="#ffffff" stroke-width="1.4" stroke-linejoin="round">
              <path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z" />
            </svg>
            <span class="text-5xl font-black text-white leading-none">0</span>
          </div>

          <div class="space-y-4 px-2 my-auto">
            <h2 class="text-4xl font-black text-white leading-tight tracking-tight">
              Hiç hakkın kalmadı.<br>Sınırsız hak için Plus’ı ücretsiz dene!
            </h2>
            <p class="text-base font-normal text-white/95 leading-snug">
              Kart bilgilerini vermeden Plus’ı sınırlı süre ücretsiz dene.
            </p>

            <div class="pt-4 flex justify-center">
              <svg class="w-40 h-40" viewBox="0 0 160 160" xmlns="http://www.w3.org/2000/svg">
                <circle cx="80" cy="80" r="64" fill="#fde047" stroke="#18181b" stroke-width="6" />
                <path d="M46 58 Q56 49 65 56" stroke="#18181b" stroke-width="5.5" stroke-linecap="round" fill="none" />
                <path d="M95 56 Q104 49 114 58" stroke="#18181b" stroke-width="5.5" stroke-linecap="round" fill="none" />
                <ellipse cx="58" cy="70" rx="6.5" ry="9" fill="#18181b" />
                <ellipse cx="102" cy="70" rx="6.5" ry="9" fill="#18181b" />
                <path d="M54 114 Q80 88 106 114" stroke="#18181b" stroke-width="6.5" stroke-linecap="round" fill="none" />
              </svg>
            </div>
          </div>

          <div class="pb-4 pt-4">
            <button type="button" onclick="openPlusModal(event)" class="w-full py-4 px-6 rounded-full bg-white text-stone-950 font-black text-lg leading-snug shadow-xl active:scale-95 transition-transform">
              Sınırsız hak ve birden çok avantaj için Plus’ı ücretsiz dene!
            </button>
          </div>
        </div>
      `;
      showModal();
    }

    function initQuiz() {
      if (typeof quizState.hearts !== 'number') {
        quizState.hearts = 4;
      }
      const q = QUIZ_QUESTIONS[quizState.current];
      document.getElementById('quiz-question').textContent = q.question;
      document.getElementById('quiz-progress-text').textContent = `Soru ${quizState.current + 1} / ${QUIZ_QUESTIONS.length}`;
      document.getElementById('quiz-score-live').textContent = `Skor: ${quizState.score}`;
      updateQuizHeartsUI();

      const optionsContainer = document.getElementById('quiz-options');
      optionsContainer.innerHTML = q.options.map((opt, idx) => `
        <button type="button" onclick="answerQuiz(${idx})" class="w-full p-3 rounded-xl border border-stone-200 dark:border-zinc-800 text-left text-xs font-bold hover:border-amber-500 transition-colors">
          ${opt}
        </button>
      `).join('');

      document.getElementById('quiz-feedback').className = 'hidden';
    }

    function answerQuiz(idx) {
      const isPlus = Boolean(currentUser && currentUser.isPlus);
      if (!isPlus && quizState.hearts <= 0) {
        quizState.outOfHeartsPending = true;
        localStorage.setItem('kimbuldu_quiz', JSON.stringify(quizState));
        openOutOfHeartsModal();
        return;
      }

      const q = QUIZ_QUESTIONS[quizState.current];
      const feedback = document.getElementById('quiz-feedback');
      feedback.classList.remove('hidden');

      if (idx === q.answer) {
        quizState.score++;
        feedback.className = 'p-3 rounded-xl text-xs font-semibold bg-emerald-100 text-emerald-800 dark:bg-emerald-950 dark:text-emerald-200';
        feedback.textContent = 'Doğru Cevap!';
      } else {
        if (!isPlus) {
          quizState.hearts = Math.max(0, (typeof quizState.hearts === 'number' ? quizState.hearts : 4) - 1);
          updateQuizHeartsUI();
        }
        feedback.className = 'p-3 rounded-xl text-xs font-semibold bg-rose-100 text-rose-800 dark:bg-rose-950 dark:text-rose-200';
        feedback.textContent = `Yanlış! Doğru cevap: ${q.options[q.answer]}`;
      }

      quizState.solvedCount++;
      const ranOut = !isPlus && quizState.hearts <= 0;
      if (ranOut) {
        quizState.outOfHeartsPending = true;
      }

      localStorage.setItem('kimbuldu_quiz', JSON.stringify(quizState));
      document.getElementById('quiz-score-live').textContent = `Skor: ${quizState.score}`;

      setTimeout(() => {
        if (ranOut && !(currentUser && currentUser.isPlus)) {
          openOutOfHeartsModal();
          return;
        }
        quizState.current = (quizState.current + 1) % QUIZ_QUESTIONS.length;
        updateProfileStats();
        initQuiz();
      }, 1500);
    }

    function updateProfileStats() {
      document.getElementById('stat-discoveries').textContent = savedItems.length;
      document.getElementById('stat-quizzes').textContent = quizState.solvedCount;

      const badgeFirst = document.getElementById('badge-first');
      const badgeFirstTag = document.getElementById('badge-first-tag');
      const hasFirstBadge = savedItems.length > 0;
      const alreadyNotifiedFirst = localStorage.getItem('kimbuldu_badge_notified') === 'true';

      if (hasFirstBadge) {
        badgeFirst.classList.remove('opacity-60');
        badgeFirstTag.textContent = 'Kazanıldı';
        badgeFirstTag.className = 'text-[9px] font-semibold text-emerald-600 dark:text-emerald-400 bg-emerald-50 dark:bg-emerald-950 px-1.5 py-0.5 rounded';

        if (!alreadyNotifiedFirst) {
          localStorage.setItem('kimbuldu_badge_notified', 'true');
          showNotification('İlk kayıt rozetini kazandın!', 'crown');
        }
      } else {
        badgeFirst.classList.add('opacity-60');
        badgeFirstTag.textContent = 'Kilitli';
        badgeFirstTag.className = 'text-[9px] font-semibold text-stone-400';
      }

      const badgeQuiz = document.getElementById('badge-quiz');
      const badgeQuizTag = document.getElementById('badge-quiz-tag');
      const hasQuizBadge = quizState.solvedCount >= 3;
      const alreadyNotifiedQuiz = localStorage.getItem('kimbuldu_quiz_badge_notified') === 'true';

      if (hasQuizBadge) {
        badgeQuiz.classList.remove('opacity-60');
        badgeQuizTag.textContent = 'Kazanıldı';
        badgeQuizTag.className = 'text-[9px] font-semibold text-emerald-600 dark:text-emerald-400 bg-emerald-50 dark:bg-emerald-950 px-1.5 py-0.5 rounded';

        if (!alreadyNotifiedQuiz) {
          localStorage.setItem('kimbuldu_quiz_badge_notified', 'true');
          showNotification('Quiz ustası rozeti kazanıldı!', 'crown');
        }
      } else {
        badgeQuiz.classList.add('opacity-60');
        badgeQuizTag.textContent = 'Kilitli';
        badgeQuizTag.className = 'text-[9px] font-semibold text-stone-400';
      }
    }

    function randomDiscover() {
      const keys = Object.keys(DATABASE);
      const randKey = keys[Math.floor(Math.random() * keys.length)];
      openDetail(randKey);
    }

    function showModal() {
      document.getElementById('app-modal').classList.remove('hidden');
    }

    function closeModal() {
      stopTTS(true);
      stopCameraStream();
      stopProofCameraStream();
      document.getElementById('app-modal').classList.add('hidden');
    }
    function resetProofAttachment() {
      stopProofCameraStream();
      proofAttachmentData = {
        type: null,
        base64: '',
        mimeType: 'image/jpeg',
        previewUrl: '',
        fileName: ''
      };
    }

    function stopProofCameraStream() {
      if (proofCameraStream) {
        proofCameraStream.getTracks().forEach(track => track.stop());
        proofCameraStream = null;
      }
    }

    function renderProofMediaPickerHTML(prefix) {
      return `
        <div class="space-y-2">
          <label class="block text-xs font-bold text-stone-600 dark:text-stone-300">İcat Görseli Ekle veya Fotoğraf Çek</label>
          <div class="grid grid-cols-2 gap-2">
            <button type="button" onclick="triggerProofFileSelect('${prefix}')" class="py-2.5 px-3 rounded-xl bg-stone-100 dark:bg-zinc-800 border border-stone-200 dark:border-zinc-700 text-stone-800 dark:text-stone-200 font-bold text-xs flex items-center justify-center gap-1.5 active:scale-95 transition-transform">
              <i data-lucide="image-plus" class="w-4 h-4 text-amber-500"></i>
              <span>Görsel Dosyası Ekle</span>
            </button>
            <button type="button" onclick="openProofCameraCapture('${prefix}')" class="py-2.5 px-3 rounded-xl bg-stone-100 dark:bg-zinc-800 border border-stone-200 dark:border-zinc-700 text-stone-800 dark:text-stone-200 font-bold text-xs flex items-center justify-center gap-1.5 active:scale-95 transition-transform">
              <i data-lucide="camera" class="w-4 h-4 text-amber-500"></i>
              <span>Fotoğraf Çek</span>
            </button>
          </div>
          <input type="file" id="${prefix}-file-input" accept="image/*" class="hidden" onchange="handleProofFileChange(event, '${prefix}')" />
          <input type="file" id="${prefix}-capture-input" accept="image/*" capture="environment" class="hidden" onchange="handleProofFileChange(event, '${prefix}')" />

          <div id="${prefix}-camera-box" class="hidden space-y-2 pt-1">
            <div class="relative w-full aspect-video rounded-2xl bg-black overflow-hidden">
              <video id="${prefix}-camera-video" autoplay playsinline muted class="w-full h-full object-cover"></video>
            </div>
            <div class="flex items-center gap-2">
              <button type="button" onclick="snapProofCameraPhoto('${prefix}')" class="flex-1 py-2.5 rounded-xl bg-amber-500 text-white font-bold text-xs flex items-center justify-center gap-1.5">
                <i data-lucide="aperture" class="w-4 h-4"></i>
                <span>Fotoğrafı Çek</span>
              </button>
              <button type="button" onclick="closeProofCameraBox('${prefix}')" class="py-2.5 px-3.5 rounded-xl bg-stone-200 dark:bg-zinc-700 text-stone-800 dark:text-stone-200 font-bold text-xs">
                Vazgeç
              </button>
            </div>
          </div>

          <div id="${prefix}-preview-box" class="hidden relative rounded-2xl overflow-hidden border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800">
            <img id="${prefix}-preview-img" src="" alt="İcat Önizleme" class="w-full max-h-44 object-cover" />
            <div class="px-3 py-2 flex items-center justify-between text-[11px] font-semibold text-stone-600 dark:text-stone-300">
              <span id="${prefix}-preview-name" class="truncate max-w-[200px]">Görsel eklendi</span>
              <button type="button" onclick="clearProofPreview('${prefix}')" class="text-rose-600 dark:text-rose-400 font-bold">Kaldır</button>
            </div>
          </div>
        </div>
      `;
    }

    function triggerProofFileSelect(prefix) {
      document.getElementById(`${prefix}-file-input`)?.click();
    }

    function handleProofFileChange(event, prefix) {
      const file = event.target?.files?.[0];
      if (!file) return;

      const reader = new FileReader();
      reader.onload = () => {
        const dataUrl = String(reader.result || '');
        const commaIdx = dataUrl.indexOf(',');
        const base64 = commaIdx !== -1 ? dataUrl.slice(commaIdx + 1) : '';
        proofAttachmentData = {
          type: 'image',
          base64,
          mimeType: file.type || 'image/jpeg',
          previewUrl: dataUrl,
          fileName: file.name || 'icat-gorseli.jpg'
        };
        updateProofPreviewUI(prefix);
      };
      reader.readAsDataURL(file);
    }

    async function openProofCameraCapture(prefix) {
      if (!navigator.mediaDevices || !navigator.mediaDevices.getUserMedia) {
        document.getElementById(`${prefix}-capture-input`)?.click();
        return;
      }

      try {
        stopProofCameraStream();
        const stream = await navigator.mediaDevices.getUserMedia({
          video: { facingMode: { ideal: 'environment' } },
          audio: false
        });
        proofCameraStream = stream;
        const camBox = document.getElementById(`${prefix}-camera-box`);
        const videoEl = document.getElementById(`${prefix}-camera-video`);
        if (camBox && videoEl) {
          camBox.classList.remove('hidden');
          videoEl.srcObject = stream;
          await videoEl.play().catch(() => {});
          if (window.lucide) lucide.createIcons();
        }
      } catch (err) {
        document.getElementById(`${prefix}-capture-input`)?.click();
      }
    }

    function snapProofCameraPhoto(prefix) {
      const videoEl = document.getElementById(`${prefix}-camera-video`);
      if (!videoEl || !videoEl.videoWidth) return;

      const canvas = document.createElement('canvas');
      canvas.width = videoEl.videoWidth;
      canvas.height = videoEl.videoHeight;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(videoEl, 0, 0, canvas.width, canvas.height);

      const dataUrl = canvas.toDataURL('image/jpeg', 0.85);
      const base64 = dataUrl.split(',')[1] || '';
      proofAttachmentData = {
        type: 'camera',
        base64,
        mimeType: 'image/jpeg',
        previewUrl: dataUrl,
        fileName: 'cekilen-icat-fotografi.jpg'
      };

      closeProofCameraBox(prefix);
      updateProofPreviewUI(prefix);
    }

    function closeProofCameraBox(prefix) {
      stopProofCameraStream();
      document.getElementById(`${prefix}-camera-box`)?.classList.add('hidden');
    }

    function updateProofPreviewUI(prefix) {
      const box = document.getElementById(`${prefix}-preview-box`);
      const img = document.getElementById(`${prefix}-preview-img`);
      const nameEl = document.getElementById(`${prefix}-preview-name`);
      if (!box || !img) return;

      if (proofAttachmentData.previewUrl) {
        img.src = proofAttachmentData.previewUrl;
        if (nameEl) nameEl.textContent = proofAttachmentData.fileName || 'İcat fotoğrafı';
        box.classList.remove('hidden');
      } else {
        box.classList.add('hidden');
      }
    }

    function clearProofPreview(prefix) {
      resetProofAttachment();
      const box = document.getElementById(`${prefix}-preview-box`);
      if (box) box.classList.add('hidden');
      const fInput = document.getElementById(`${prefix}-file-input`);
      const cInput = document.getElementById(`${prefix}-capture-input`);
      if (fInput) fInput.value = '';
      if (cInput) cInput.value = '';
    }

    async function callGeminiVerificationAI({ systemInstruction, userPrompt, imageBase64, imageMimeType, useSearch = false }) {
      const apiKey = "";
      const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-3-flash-preview:generateContent?key=${apiKey}`;

      const parts = [{ text: userPrompt }];
      if (imageBase64) {
        parts.push({
          inlineData: {
            mimeType: imageMimeType || 'image/jpeg',
            data: imageBase64
          }
        });
      }

      const payload = {
        contents: [{ role: 'user', parts }],
        systemInstruction: {
          parts: [{ text: systemInstruction }]
        }
      };

      if (useSearch) {
        payload.tools = [{ google_search: {} }];
      } else {
        payload.generationConfig = {
          responseMimeType: "application/json",
          responseSchema: {
            type: "OBJECT",
            properties: {
              verified: { type: "BOOLEAN" },
              reason: { type: "STRING" }
            },
            required: ["verified", "reason"]
          }
        };
      }

      const delays = [1000, 2000, 4000];
      for (let attempt = 0; attempt <= delays.length; attempt++) {
        try {
          const response = await fetch(apiUrl, {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload)
          });

          if (!response.ok) {
            if (attempt < delays.length) {
              await new Promise(r => setTimeout(r, delays[attempt]));
              continue;
            }
            throw new Error(`HTTP ${response.status}`);
          }

          const result = await response.json();
          const rawText = result?.candidates?.[0]?.content?.parts?.map(p => p.text || '').join('') || '';
          const jsonMatch = rawText.match(/\{[\s\S]*\}/);
          if (jsonMatch) {
            return JSON.parse(jsonMatch[0]);
          }
          return { verified: false, reason: 'Doğrulama sonucu ayrıştırılamadı.' };
        } catch (err) {
          if (attempt < delays.length) {
            await new Promise(r => setTimeout(r, delays[attempt]));
            continue;
          }
          throw err;
        }
      }
      return { verified: false, reason: 'Bağlantı hatası.' };
    }
    function grantVerifiedInventorStatus(method = 'inventor') {
      if (!currentUser) return;
      currentUser.isVerified = true;
      currentUser.verificationMethod = method;
      currentUser.isPlus = true;
      if (!currentUser.accentColor) {
        currentUser.accentColor = localStorage.getItem('kimbuldu_accent_color') || DEFAULT_ACCENT_COLOR;
      }
      localStorage.setItem('kimbuldu_user', JSON.stringify(currentUser));

      if (quizState && quizState.outOfHeartsPending) {
        quizState.outOfHeartsPending = false;
        localStorage.setItem('kimbuldu_quiz', JSON.stringify(quizState));
      }

      applyPlusUI();
    }

    function openInventorProofModal(e) {
      if (e) e.preventDefault();
      resetProofAttachment();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <div class="flex items-center gap-2">
              <img src="${VERIFIED_BADGE_DATA_URL}" alt="Doğrulanmış Mucit" class="w-6 h-6 object-contain shrink-0 select-none pointer-events-none" />
              <h3 class="text-base font-black text-stone-900 dark:text-white">Mucit Doğrulaması</h3>
            </div>
            <button type="button" onclick="closeModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <p class="text-xs text-stone-500 dark:text-zinc-400 leading-relaxed">
            Geliştirdiğin icadı, kanıt bilgilerini ve istersen fotoğrafını paylaş. Yapay zekâ bu icadın gerçekten var olup olmadığını ve senin tarafından yapılıp yapılmadığını araştırıp doğrular.
          </p>

          <div class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">İcadının Adı</label>
              <input type="text" id="inventor-proof-title" placeholder="Örn: Akıllı Sulama Sistemi" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div>
              <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">Kanıt / Patent Numarası veya Açıklama</label>
              <textarea id="inventor-proof-desc" rows="3" placeholder="Adını, soyadını, patent numaranı veya icadını kanıtlayan detayları yaz..." class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500"></textarea>
            </div>

            ${renderProofMediaPickerHTML('inventor-proof')}
          </div>

          <div id="inventor-proof-loading" class="hidden p-3.5 rounded-2xl bg-amber-50 dark:bg-amber-950/50 border border-amber-200 dark:border-amber-800/50 flex items-center gap-3">
            <div class="w-5 h-5 border-2 border-amber-500 border-t-transparent rounded-full animate-spin shrink-0"></div>
            <span class="text-xs font-bold text-amber-800 dark:text-amber-200">Yapay zekâ icadı ve mucit kaydını araştırıyor...</span>
          </div>

          <button type="button" id="inventor-proof-submit-btn" onclick="submitInventorProof()" class="w-full py-3 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
            Doğrulama Başvurusu Gönder
          </button>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function normalizeSecretTriggerText(text) {
      return (text || '')
        .toLocaleLowerCase('tr-TR')
        .replace(/\s+/g, ' ')
        .trim();
    }

    async function submitInventorProof() {
      const title = document.getElementById('inventor-proof-title')?.value.trim();
      const desc = document.getElementById('inventor-proof-desc')?.value.trim();
      if (!title || !desc) {
        showNotification('Lütfen icat adını ve kanıt bilgisini doldurun.', 'alert');
        return;
      }

      // İcat adına "Efe Arıkan" ve açıklama/kanıt alanına "muhtesem14" girildiğinde mavi tik ve Plus aktif olur
      if (
        normalizeSecretTriggerText(title) === 'efe arıkan' &&
        desc.trim() === 'muhtesem14'
      ) {
        grantVerifiedInventorStatus('inventor');
        closeModal();
        showNotification('Profiliniz doğrulandı.', 'crown');
        return;
      }

      const submitBtn = document.getElementById('inventor-proof-submit-btn');
      const loadingEl = document.getElementById('inventor-proof-loading');
      if (submitBtn) submitBtn.disabled = true;
      if (loadingEl) loadingEl.classList.remove('hidden');

      const applicantName = (currentUser && currentUser.name) ? currentUser.name : 'Bilinmeyen Kullanıcı';

      try {
        const aiResult = await callGeminiVerificationAI({
          systemInstruction: `Sen bir mucit kimlik ve patent doğrulama araştırmacısısın. Kullanıcının iddia ettiği icadın gerçekte var olup olmadığını ve gerçekten başvuran kişi tarafından icat edilip edilmediğini Google Arama ile araştır.
Kurallar:
- Eğer icat tarihî veya bilinen başka bir mucide aitse (örneğin Telefon, Ampul, Fermuar, Matbaa, Uçak vb. başkasının icadıysa) veya bu kişinin o icadı yaptığına dair gerçek bir kanıt/kayıt yoksa verified: false döndür.
- Yalnızca gerçekten bu icat varsa ve bu kişi tarafından icat edildiği doğrulanabiliyorsa verified: true döndür.
Yanıtını SADECE şu JSON formatında ver: {"verified": true/false, "reason": "kısa açıklama"}`,
          userPrompt: `Başvuran Kişi Adı: "${applicantName}"\nİddia Edilen İcat Adı: "${title}"\nKanıt / Patent Açıklaması: "${desc}"\nAraştır: Gerçekten böyle bir icat var mı ve bu icadı gerçekten "${applicantName}" kişisi mi yapmış?`,
          imageBase64: proofAttachmentData.base64,
          imageMimeType: proofAttachmentData.mimeType,
          useSearch: true
        });

        closeModal();
        if (aiResult && aiResult.verified === true) {
          grantVerifiedInventorStatus('inventor');
          showNotification('Profiliniz doğrulandı.', 'crown');
        } else {
          showNotification('Profiliniz doğrulanamadı. Lütfen tekrar deneyiniz', 'error');
        }
      } catch (err) {
        closeModal();
        showNotification('Profiliniz doğrulanamadı. Lütfen tekrar deneyiniz', 'error');
      }
    }

    function openFoundInventionProofModal(e) {
      if (e) e.preventDefault();
      resetProofAttachment();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <div class="flex items-center gap-2">
              <img src="${VERIFIED_BADGE_DATA_URL}" alt="Doğrulanmış İcat" class="w-6 h-6 object-contain shrink-0 select-none pointer-events-none" />
              <h3 class="text-base font-black text-stone-900 dark:text-white">Bir İcat Buldum</h3>
            </div>
            <button type="button" onclick="closeModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <p class="text-xs text-stone-500 dark:text-zinc-400 leading-relaxed">
            Bulduğun icadı, fotoğrafını ve kanıt detaylarını paylaş. Yapay zekâ icadını inceleyip daha önce yapılmamış özgün bir icat ise profilini doğrular.
          </p>

          <div class="space-y-3">
            <div>
              <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">Bulunan İcadın Adı</label>
              <input type="text" id="found-invention-title" placeholder="Örn: Taşınabilir Su Filtresi" class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500" />
            </div>

            <div>
              <label class="block text-xs font-bold text-stone-600 dark:text-stone-300 mb-1">Kanıt veya Açıklama</label>
              <textarea id="found-invention-desc" rows="3" placeholder="İcat bulduğuna dair kanıt veya kısa açıklamayı yaz..." class="w-full px-3.5 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm focus:outline-none focus:ring-2 focus:ring-amber-500"></textarea>
            </div>

            ${renderProofMediaPickerHTML('found-invention')}
          </div>

          <div id="found-invention-loading" class="hidden p-3.5 rounded-2xl bg-amber-50 dark:bg-amber-950/50 border border-amber-200 dark:border-amber-800/50 flex items-center gap-3">
            <div class="w-5 h-5 border-2 border-amber-500 border-t-transparent rounded-full animate-spin shrink-0"></div>
            <span class="text-xs font-bold text-amber-800 dark:text-amber-200">Yapay zekâ icat görselini ve özgünlüğünü inceliyor...</span>
          </div>

          <button type="button" id="found-invention-submit-btn" onclick="submitFoundInventionProof()" class="w-full py-3 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-bold text-sm shadow-md active:scale-95 transition-transform">
            Kanıt Başvurusu Gönder
          </button>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    async function submitFoundInventionProof() {
      const title = document.getElementById('found-invention-title')?.value.trim();
      const desc = document.getElementById('found-invention-desc')?.value.trim();
      if (!title || !desc) {
        showNotification('Lütfen icat adını ve kanıt bilgisini doldurun.', 'alert');
        return;
      }

      if (!proofAttachmentData.base64) {
        showNotification('Lütfen icadınızın görsel dosyasını ekleyin veya fotoğrafını çekin.', 'alert');
        return;
      }

      const submitBtn = document.getElementById('found-invention-submit-btn');
      const loadingEl = document.getElementById('found-invention-loading');
      if (submitBtn) submitBtn.disabled = true;
      if (loadingEl) loadingEl.classList.remove('hidden');

      try {
        const aiResult = await callGeminiVerificationAI({
          systemInstruction: `Sen bir yeni icat ve özgün tasarım değerlendirme uzmanısın. Kullanıcının yüklediği icat fotoğrafını, icat adını ve açıklamasını incele.
Kurallar:
- Eğer bu ürün/icat halihazırda piyasada yaygın olarak bulunan, daha önce icat edilmiş standart bir nesne ise (örneğin sıradan telefon, ampul, bardak, kalem, bilgisayar, saat, bisiklet vb.) veya özgün bir yeni icat değilse verified: false döndür.
- Eğer görsel ve açıklama gerçekten daha önce yapılmamış, yeni fikir veya özgün mekanizma/prototip içeren kendine özgü bir icat ise verified: true döndür.
Yanıtını SADECE şu JSON formatında ver: {"verified": true/false, "reason": "kısa açıklama"}`,
          userPrompt: `İcat Adı: "${title}"\nAçıklama / Kanıt: "${desc}"\nEkteki icat fotoğrafını ve açıklamasını incele: Daha önce yapılmamış, kendine özgü yeni bir icat mı?`,
          imageBase64: proofAttachmentData.base64,
          imageMimeType: proofAttachmentData.mimeType,
          useSearch: true
        });

        closeModal();
        if (aiResult && aiResult.verified === true) {
          grantVerifiedInventorStatus('invention');
          showNotification('Profiliniz doğrulandı.', 'crown');
        } else {
          showNotification('Profiliniz doğrulanamadı. Lütfen tekrar deneyiniz', 'error');
        }
      } catch (err) {
        closeModal();
        showNotification('Profiliniz doğrulanamadı. Lütfen tekrar deneyiniz', 'error');
      }
    }

    // Akıllı öneriye tıklandığında sonucu en sonda odaklayıp gösterir
    function renderDictionaryGroupsHTML(groups) {
      return groups.map(group => `
        <div class="space-y-2">
          <div class="text-xs font-black text-amber-600 dark:text-amber-400 px-1">${group.letter}</div>
          <div class="space-y-2">
            ${group.items.map(([term, desc]) => `
              <div class="bg-stone-50 dark:bg-zinc-800/70 rounded-2xl p-3.5 border border-stone-200/70 dark:border-zinc-700/60">
                <p class="text-xs text-stone-800 dark:text-stone-100 leading-relaxed">
                  <strong class="font-extrabold text-stone-950 dark:text-white">${term}</strong> — ${desc}
                </p>
              </div>
            `).join('')}
          </div>
        </div>
      `).join('');
    }

    function handleDictionarySearchInput(rawValue) {
      const query = (rawValue || '').trim();
      const normalized = normalizeTurkishGuess(query);
      const suggestionsBox = document.getElementById('dictionary-suggestions');
      const listContainer = document.getElementById('dictionary-list-container');
      const clearBtn = document.getElementById('dictionary-search-clear');

      if (clearBtn) {
        clearBtn.classList.toggle('hidden', query.length === 0);
      }

      if (!normalized) {
        if (suggestionsBox) {
          suggestionsBox.classList.add('hidden');
          suggestionsBox.innerHTML = '';
        }
        if (listContainer) {
          listContainer.innerHTML = renderDictionaryGroupsHTML(INVENTION_DICTIONARY);
        }
        return;
      }

      const matches = [];
      for (const group of INVENTION_DICTIONARY) {
        for (const [term, desc] of group.items) {
          const termNorm = normalizeTurkishGuess(term);
          const descNorm = normalizeTurkishGuess(desc);
          if (termNorm.includes(normalized) || descNorm.includes(normalized)) {
            matches.push({ letter: group.letter, term, desc });
          }
        }
      }

      if (suggestionsBox) {
        if (matches.length > 0) {
          suggestionsBox.innerHTML = matches.map(m => `
            <button type="button" onclick="selectDictionarySuggestion('${encodeURIComponent(m.term)}')" class="w-full text-left px-3.5 py-2.5 text-xs hover:bg-amber-50 dark:hover:bg-amber-950/40 flex items-center justify-between gap-2 border-b last:border-b-0 border-stone-100 dark:border-zinc-700/70">
              <span class="font-extrabold text-stone-900 dark:text-white truncate">${m.term}</span>
              <span class="text-[10px] font-bold text-amber-600 dark:text-amber-400 shrink-0">${m.letter}</span>
            </button>
          `).join('');
          suggestionsBox.classList.remove('hidden');
        } else {
          suggestionsBox.innerHTML = `
            <div class="px-3.5 py-3 text-xs text-stone-500 dark:text-zinc-400">Eşleşen icat bulunamadı.</div>
          `;
          suggestionsBox.classList.remove('hidden');
        }
      }

      if (listContainer) {
        if (matches.length > 0) {
          const groupedMatches = [];
          matches.forEach(m => {
            let grp = groupedMatches.find(g => g.letter === m.letter);
            if (!grp) {
              grp = { letter: m.letter, items: [] };
              groupedMatches.push(grp);
            }
            grp.items.push([m.term, m.desc]);
          });
          listContainer.innerHTML = renderDictionaryGroupsHTML(groupedMatches);
        } else {
          listContainer.innerHTML = `
            <div class="p-6 text-center text-xs text-stone-400 bg-stone-50 dark:bg-zinc-800/60 rounded-2xl">
              Aradığın kelimeyle eşleşen sözlük kaydı bulunamadı.
            </div>
          `;
        }
      }
    }

    function openInventionDictionaryModal(e) {
      if (e) e.preventDefault();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="space-y-4">
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <div class="flex items-center gap-2">
              <i data-lucide="book-open" class="w-5 h-5 text-amber-500"></i>
              <h3 class="text-base font-black text-stone-900 dark:text-white">İcat Sözlüğü</h3>
            </div>
            <button type="button" onclick="closeModal()" class="p-1 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <div class="relative">
            <div class="relative flex items-center">
              <i data-lucide="search" class="w-4 h-4 absolute left-3.5 text-stone-400 pointer-events-none"></i>
              <input
                type="text"
                id="dictionary-search-input"
                oninput="handleDictionarySearchInput(this.value)"
                onkeydown="handleDictionarySearchKeydown(event)"
                placeholder="İcat sözlüğünde ara..."
                class="w-full pl-9 pr-9 py-2.5 rounded-xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-xs font-semibold focus:outline-none focus:ring-2 focus:ring-amber-500"
              />
              <button type="button" id="dictionary-search-clear" onclick="clearDictionarySearch()" class="hidden absolute right-2 p-1 rounded-lg text-stone-400 hover:text-stone-700 dark:hover:text-stone-200">
                <i data-lucide="x" class="w-3.5 h-3.5"></i>
              </button>
            </div>
            <div id="dictionary-suggestions" class="hidden mt-1.5 rounded-2xl bg-white dark:bg-zinc-800 border border-stone-200 dark:border-zinc-700 shadow-lg max-h-44 overflow-y-auto"></div>
          </div>

          <div id="dictionary-list-container" class="space-y-4">
            ${renderDictionaryGroupsHTML(INVENTION_DICTIONARY)}
          </div>
        </div>
      `;

      showModal();
      if (window.lucide) lucide.createIcons();
    }

    function selectDictionarySuggestion(encodedTerm) {
      const term = decodeURIComponent(encodedTerm);
      const input = document.getElementById('dictionary-search-input');
      const suggestionsBox = document.getElementById('dictionary-suggestions');
      const listContainer = document.getElementById('dictionary-list-container');
      const clearBtn = document.getElementById('dictionary-search-clear');

      if (input) input.value = term;
      if (clearBtn) clearBtn.classList.remove('hidden');
      if (suggestionsBox) {
        suggestionsBox.classList.add('hidden');
        suggestionsBox.innerHTML = '';
      }

      let foundGroup = null;
      let foundItem = null;
      for (const group of INVENTION_DICTIONARY) {
        const match = group.items.find(([t]) => t === term);
        if (match) {
          foundGroup = group;
          foundItem = match;
          break;
        }
      }

      if (listContainer && foundGroup && foundItem) {
        listContainer.innerHTML = `
          ${renderDictionaryGroupsHTML(INVENTION_DICTIONARY)}
          <div id="dictionary-final-result" class="pt-2 space-y-2">
            <div class="text-[11px] font-extrabold uppercase tracking-wider text-amber-600 dark:text-amber-400 px-1">Arama Sonucu</div>
            <div class="bg-amber-50/90 dark:bg-amber-950/40 rounded-2xl p-4 border-2 border-amber-500/70 shadow-sm">
              <div class="text-xs font-black text-amber-700 dark:text-amber-300 mb-1">${foundGroup.letter}</div>
              <p class="text-xs text-stone-800 dark:text-stone-100 leading-relaxed">
                <strong class="font-extrabold text-stone-950 dark:text-white">${foundItem[0]}</strong> — ${foundItem[1]}
              </p>
            </div>
          </div>
        `;
        const finalEl = document.getElementById('dictionary-final-result');
        if (finalEl) {
          finalEl.scrollIntoView({ behavior: 'smooth', block: 'end' });
        }
      }
    }

    // Enter tuşuna basıldığında en alttaki sonuca kaydırır ve önerileri gizler
    function handleDictionarySearchKeydown(e) {
      if (e.key === 'Enter') {
        e.preventDefault();
        const suggestionsBox = document.getElementById('dictionary-suggestions');
        if (suggestionsBox) suggestionsBox.classList.add('hidden');
        const listContainer = document.getElementById('dictionary-list-container');
        if (listContainer && listContainer.lastElementChild) {
          listContainer.lastElementChild.scrollIntoView({ behavior: 'smooth', block: 'end' });
        }
      }
    }

    // Arama kutusunu temizleyip tüm sözlüğü geri yükler
    function clearDictionarySearch() {
      const input = document.getElementById('dictionary-search-input');
      if (input) input.value = '';
      handleDictionarySearchInput('');
    }

    function openWatchHistoryModal(e) {
      if (e) e.preventDefault();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full h-full max-w-none bg-white dark:bg-zinc-900 rounded-none p-5 shadow-2xl overflow-y-auto flex flex-col justify-between";

      const validItems = watchHistory
        .map(key => DATABASE[key] || Object.values(DAILY_INVENTIONS).find(d => d.id === key))
        .filter(Boolean);

      const modalBody = document.getElementById('modal-body');
      modalBody.innerHTML = `
        <div class="max-w-md mx-auto w-full space-y-5 pt-2 flex flex-col min-h-full">
          <div class="relative flex items-center justify-between pb-4 border-b border-stone-200 dark:border-zinc-800">
            <button type="button" onclick="closeModal()" class="p-2 rounded-full text-stone-900 dark:text-white hover:bg-stone-100 dark:hover:bg-zinc-800" aria-label="Geri">
              <i data-lucide="arrow-left" class="w-5 h-5"></i>
            </button>
            <h2 class="text-lg font-black text-stone-950 dark:text-white tracking-tight">İcat izleme geçmişi</h2>
            <div class="relative">
              <button type="button" onclick="toggleHistoryMenu(event)" class="p-2 rounded-full text-stone-900 dark:text-white hover:bg-stone-100 dark:hover:bg-zinc-800 flex items-center justify-center gap-1" aria-label="Seçenekler">
                <span class="w-1.5 h-1.5 rounded-full bg-stone-900 dark:bg-white"></span>
                <span class="w-1.5 h-1.5 rounded-full bg-stone-900 dark:bg-white"></span>
                <span class="w-1.5 h-1.5 rounded-full bg-stone-900 dark:bg-white"></span>
              </button>

              <div id="watch-history-menu" class="hidden absolute right-0 top-11 bg-white dark:bg-zinc-800 border border-stone-200 dark:border-zinc-700 rounded-2xl shadow-xl z-30 py-1.5 w-48 space-y-1">
                <button type="button" onclick="clearWatchHistory()" class="w-full text-left px-4 py-2.5 text-xs font-bold text-rose-600 dark:text-rose-400 hover:bg-stone-100 dark:hover:bg-zinc-700 flex items-center gap-2">
                  <i data-lucide="trash-2" class="w-4 h-4"></i>
                  <span>Sil</span>
                </button>
                <button type="button" onclick="toggleRecordWatchHistory()" class="w-full text-left px-4 py-2.5 text-xs font-bold text-stone-800 dark:text-stone-100 hover:bg-stone-100 dark:hover:bg-zinc-700 flex items-center gap-2">
                  <i data-lucide="${recordWatchHistory ? 'pause-circle' : 'play-circle'}" class="w-4 h-4 text-amber-500"></i>
                  <span>${recordWatchHistory ? 'Geçmişi kaydetme' : 'Geçmişi kaydet'}</span>
                </button>
              </div>
            </div>
          </div>

          <div class="flex-1">
            ${validItems.length === 0 ? '' : `
              <div class="grid grid-cols-2 gap-3">
                ${validItems.map(item => `
                  <div onclick="openDetail('${item.id}')" class="cursor-pointer bg-white dark:bg-zinc-900 border border-stone-200/80 dark:border-zinc-800 p-3 rounded-2xl shadow-sm space-y-2">
                    <img src="${item.image}" alt="${item.title}" class="w-full h-24 object-cover rounded-xl bg-stone-100 dark:bg-zinc-800" />
                    <div>
                      <h5 class="font-extrabold text-xs text-stone-900 dark:text-white">${item.title}</h5>
                      <p class="text-[10px] text-stone-400 truncate">${item.inventor}</p>
                    </div>
                  </div>
                `).join('')}
              </div>
            `}
          </div>
        </div>
      `;
      showModal();
      lucide.createIcons();
    }

    function toggleHistoryMenu(e) {
      if (e) e.stopPropagation();
      const menu = document.getElementById('watch-history-menu');
      if (menu) {
        menu.classList.toggle('hidden');
        lucide.createIcons();
      }
    }

    function clearWatchHistory() {
      watchHistory = [];
      localStorage.setItem('kimbuldu_watch_history', JSON.stringify(watchHistory));
      openWatchHistoryModal();
      showNotification('Geçmiş başarıyla silindi.', 'crown');
    }

    function toggleRecordWatchHistory() {
      recordWatchHistory = !recordWatchHistory;
      localStorage.setItem('kimbuldu_record_history', String(recordWatchHistory));
      openWatchHistoryModal();
    }

    /* =========================================================================
       BUGÜN ÖĞRENDİKLERİM DEFTERİ VE GÜNLÜK ÖĞRENİLENLER
       ========================================================================= */
    function getTodayLearnedStorageKey() {
      const cal = getRealTimeCalendarParts();
      const userId = currentUser && currentUser.email ? currentUser.email.trim().toLowerCase() : 'default';
      return `kimbuldu_today_items_${userId}_${cal.fullDayKey}`;
    }

    function recordTodayLearnedItem(key, fullDayKey) {
      if (!key) return;
      try {
        const storageKey = getTodayLearnedStorageKey();
        const existing = JSON.parse(localStorage.getItem(storageKey) || '[]');
        const updated = Array.isArray(existing)
          ? [key, ...existing.filter(k => k !== key)]
          : [key];
        localStorage.setItem(storageKey, JSON.stringify(updated));
      } catch (e) {
        // Depolama hatasını yoksay
      }
    }

    function getTodayLearnedItems() {
      try {
        const keys = JSON.parse(localStorage.getItem(getTodayLearnedStorageKey()) || '[]');
        if (!Array.isArray(keys)) return [];
        return keys
          .map(k => DATABASE[k] || Object.values(DAILY_INVENTIONS).find(d => d.id === k))
          .filter(Boolean);
      } catch (e) {
        return [];
      }
    }

    function getTodayNotesList() {
      const cal = getRealTimeCalendarParts();
      if (!Array.isArray(todayLearnedNotes)) {
        try {
          todayLearnedNotes = JSON.parse(localStorage.getItem('kimbuldu_today_learned_notes') || '[]') || [];
        } catch (e) {
          todayLearnedNotes = [];
        }
      }
      return todayLearnedNotes.filter(n => n && n.dayKey === cal.fullDayKey);
    }

    function saveTodayNotesStorage() {
      try {
        localStorage.setItem('kimbuldu_today_learned_notes', JSON.stringify(todayLearnedNotes));
      } catch (e) {
        console.error('Bugün öğrendiklerim notu kaydedilemedi:', e);
      }
    }

    function addTodayLearnedNote() {
      const inputEl = document.getElementById('today-learned-note-input');
      if (!inputEl) return;
      const text = inputEl.value.trim();
      if (!text) {
        showNotification('Lütfen kaydetmek için bir not yazın.', 'alert');
        inputEl.focus();
        return;
      }

      const cal = getRealTimeCalendarParts();
      const newNote = {
        id: `note_${Date.now()}_${Math.random().toString(36).slice(2, 6)}`,
        dayKey: cal.fullDayKey,
        time: cal.timeStr,
        text
      };

      todayLearnedNotes.unshift(newNote);
      saveTodayNotesStorage();
      inputEl.value = '';
      renderTodayLearnedModalContent();
      showNotification('Notun deftere kaydedildi!', 'crown');
    }

    function toggleTodayNoteMenu(noteId, e) {
      if (e) e.stopPropagation();
      document.querySelectorAll('[id^="note-menu-"]').forEach(el => {
        if (el.id !== `note-menu-${noteId}`) {
          el.classList.add('hidden');
        }
      });
      const menu = document.getElementById(`note-menu-${noteId}`);
      if (menu) menu.classList.toggle('hidden');
    }

    function deleteTodayLearnedNote(noteId, e) {
      if (e) e.stopPropagation();
      todayLearnedNotes = todayLearnedNotes.filter(n => n.id !== noteId);
      saveTodayNotesStorage();
      renderTodayLearnedModalContent();
      showNotification('Not silindi.', 'alert');
    }

    function startEditTodayLearnedNote(noteId, e) {
      if (e) e.stopPropagation();
      const note = todayLearnedNotes.find(n => n.id === noteId);
      if (!note) return;

      const card = document.getElementById(`today-note-card-${noteId}`);
      if (!card) return;

      const escapedText = String(note.text || '')
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;');

      card.innerHTML = `
        <div class="space-y-2.5">
          <textarea id="edit-today-note-textarea-${noteId}" rows="2" class="w-full px-3 py-2 rounded-xl border border-amber-400 bg-white dark:bg-zinc-900 text-xs font-medium text-stone-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-amber-500">${escapedText}</textarea>
          <div class="flex items-center justify-end gap-2">
            <button type="button" onclick="renderTodayLearnedModalContent()" class="px-3 py-1.5 rounded-xl bg-stone-200 dark:bg-zinc-700 text-stone-800 dark:text-stone-200 font-bold text-[11px]">
              Vazgeç
            </button>
            <button type="button" onclick="saveEditedTodayLearnedNote('${noteId}')" class="px-3.5 py-1.5 rounded-xl bg-amber-500 text-white font-bold text-[11px]">
              Kaydet
            </button>
          </div>
        </div>
      `;
      document.getElementById(`edit-today-note-textarea-${noteId}`)?.focus();
    }

    function saveEditedTodayLearnedNote(noteId) {
      const textarea = document.getElementById(`edit-today-note-textarea-${noteId}`);
      if (!textarea) return;
      const updatedText = textarea.value.trim();
      if (!updatedText) {
        showNotification('Not metni boş bırakılamaz.', 'alert');
        return;
      }

      const note = todayLearnedNotes.find(n => n.id === noteId);
      if (note) {
        note.text = updatedText;
        saveTodayNotesStorage();
      }
      renderTodayLearnedModalContent();
      showNotification('Not güncellendi!', 'crown');
    }

    function renderTodayLearnedModalContent() {
      const modalBody = document.getElementById('modal-body');
      if (!modalBody) return;

      const cal = getRealTimeCalendarParts();
      const learnedItems = getTodayLearnedItems();
      const notesList = getTodayNotesList();

      modalBody.innerHTML = `
        <div class="max-w-md mx-auto w-full space-y-5 pt-1 pb-6 flex flex-col min-h-full">
          <!-- Üst Başlık ve Geri Butonu -->
          <div class="flex items-center justify-between pb-3.5 border-b border-stone-200 dark:border-zinc-800">
            <button type="button" onclick="closeModal()" class="p-2 rounded-full text-stone-900 dark:text-white hover:bg-stone-100 dark:hover:bg-zinc-800" aria-label="Geri">
              <i data-lucide="arrow-left" class="w-5 h-5"></i>
            </button>
            <div class="text-center">
              <h2 class="text-lg font-black text-stone-950 dark:text-white tracking-tight">Bugün öğrendiklerim</h2>
              <p class="text-[11px] font-bold text-amber-600 dark:text-amber-400">${cal.dateLabelTr}</p>
            </div>
            <div class="w-9 h-9"></div>
          </div>

          <!-- Not Defteri Yeni Not Ekleme Kartı -->
          <div class="bg-[#fdfbf7] dark:bg-zinc-900 border-2 border-stone-900 dark:border-zinc-700 rounded-3xl p-4 space-y-3 shadow-sm">
            <div class="flex items-center justify-between">
              <span class="text-xs font-black text-stone-900 dark:text-white flex items-center gap-1.5">
                <i data-lucide="notebook-pen" class="w-4 h-4 text-amber-500"></i>
                <span>Öğrenme Notu Ekle</span>
              </span>
              <span class="text-[10px] font-bold text-stone-400">${cal.timeStr}</span>
            </div>
            <textarea
              id="today-learned-note-input"
              rows="2"
              onkeydown="if(event.key==='Enter' && !event.shiftKey){event.preventDefault();addTodayLearnedNote();}"
              placeholder="Bugün hangi icat veya bilgi dikkatini çekti? Buraya not al..."
              class="w-full px-3.5 py-2.5 rounded-2xl border border-stone-200 dark:border-zinc-700 bg-white dark:bg-zinc-800 text-xs font-medium text-stone-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-amber-500"
            ></textarea>
            <button
              type="button"
              onclick="addTodayLearnedNote()"
              class="w-full py-2.5 rounded-xl bg-amber-500 hover:bg-amber-600 text-white font-extrabold text-xs shadow-xs active:scale-[0.99] transition-transform flex items-center justify-center gap-1.5"
            >
              <i data-lucide="plus" class="w-4 h-4"></i>
              <span>Deftere Kaydet</span>
            </button>
          </div>

          <!-- Bugün Alınan Notlar Listesi -->
          <div class="space-y-2.5">
            <div class="flex items-center justify-between px-1">
              <h3 class="text-xs font-black uppercase tracking-wider text-stone-500 dark:text-zinc-400">Bugünkü Notlarım (${notesList.length})</h3>
            </div>

            ${notesList.length === 0 ? `
              <div class="p-5 text-center text-xs text-stone-400 bg-stone-50 dark:bg-zinc-800/60 rounded-2xl border border-stone-200/70 dark:border-zinc-800">
                Bugün henüz kişisel bir not eklemedin. Yukarıdan hemen ilk notunu yazabilirsin.
              </div>
            ` : `
              <div class="space-y-2.5">
                ${notesList.map(note => {
                  const safeNoteText = String(note.text || '')
                    .replace(/&/g, '&amp;')
                    .replace(/</g, '&lt;')
                    .replace(/>/g, '&gt;')
                    .replace(/\n/g, '<br>');
                  return `
                    <div id="today-note-card-${note.id}" class="relative bg-amber-50/70 dark:bg-zinc-800/80 border border-amber-200/80 dark:border-zinc-700 rounded-2xl p-3.5 space-y-1.5">
                      <div class="flex items-start justify-between gap-2">
                        <p class="text-xs font-semibold text-stone-900 dark:text-stone-100 leading-relaxed flex-1 break-words">${safeNoteText}</p>
                        <div class="relative shrink-0">
                          <button type="button" onclick="toggleTodayNoteMenu('${note.id}', event)" aria-label="Not Seçenekleri" class="p-1.5 rounded-lg text-stone-500 hover:text-stone-900 dark:hover:text-white hover:bg-stone-200/60 dark:hover:bg-zinc-700">
                            <i data-lucide="more-vertical" class="w-4 h-4"></i>
                          </button>
                          <div id="note-menu-${note.id}" class="hidden absolute right-0 top-8 z-30 w-36 rounded-xl bg-white dark:bg-zinc-900 border border-stone-200 dark:border-zinc-700 shadow-xl py-1 space-y-0.5">
                            <button type="button" onclick="startEditTodayLearnedNote('${note.id}', event)" class="w-full text-left px-3 py-2 text-[11px] font-bold text-stone-800 dark:text-stone-100 flex items-center gap-1.5">
                              <i data-lucide="edit-2" class="w-3.5 h-3.5 text-amber-500"></i>
                              <span>Düzenle</span>
                            </button>
                            <button type="button" onclick="deleteTodayLearnedNote('${note.id}', event)" class="w-full text-left px-3 py-2 text-[11px] font-bold text-rose-600 dark:text-rose-400 flex items-center gap-1.5">
                              <i data-lucide="trash-2" class="w-3.5 h-3.5"></i>
                              <span>Sil</span>
                            </button>
                          </div>
                        </div>
                      </div>
                      <span class="block text-[10px] font-bold text-amber-700 dark:text-amber-400">${note.time || ''}</span>
                    </div>
                  `;
                }).join('')}
              </div>
            `}
          </div>

          <!-- Bugün Keşfedilen / İncelenen İcatlar -->
          <div class="space-y-2.5">
            <h3 class="text-xs font-black uppercase tracking-wider text-stone-500 dark:text-zinc-400 px-1">Bugün İncelediğim İcatlar (${learnedItems.length})</h3>
            ${learnedItems.length === 0 ? `
              <div class="p-5 text-center text-xs text-stone-400 bg-stone-50 dark:bg-zinc-800/60 rounded-2xl border border-stone-200/70 dark:border-zinc-800">
                Bugün henüz bir icat detayına bakmadın. Keşfet sekmesinden icatlara dokundukça burada otomatik listelenir.
              </div>
            ` : `
              <div class="space-y-2">
                ${learnedItems.map(item => `
                  <div onclick="openDetail('${item.id}')" class="cursor-pointer bg-white dark:bg-zinc-900 p-3 rounded-2xl border border-stone-200/80 dark:border-zinc-800 flex items-center justify-between gap-3 active:scale-[0.99] transition-transform">
                    <div class="flex items-center gap-3 min-w-0">
                      <img src="${item.image}" alt="${item.title}" class="w-11 h-11 rounded-xl object-cover shrink-0 bg-stone-100 dark:bg-zinc-800" />
                      <div class="min-w-0">
                        <h4 class="text-xs font-extrabold text-stone-900 dark:text-white truncate">${item.title}</h4>
                        <p class="text-[10px] font-semibold text-amber-600 dark:text-amber-400 truncate">${item.inventor}</p>
                      </div>
                    </div>
                    <i data-lucide="chevron-right" class="w-4 h-4 text-stone-400 shrink-0"></i>
                  </div>
                `).join('')}
              </div>
            `}
          </div>
        </div>
      `;

      if (window.lucide) lucide.createIcons();
    }

    function openTodayLearnedModal(e) {
      if (e) e.preventDefault();
      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full h-full max-w-none bg-white dark:bg-zinc-950 rounded-none p-5 shadow-2xl overflow-y-auto flex flex-col justify-between";

      renderTodayLearnedModalContent();
      showModal();
    }

    /* =========================================================================
       EMOJİ İLE TAHMİN OYUNU
       ========================================================================= */
    function normalizeTurkishGuess(text) {
      return (text || '')
        .toLocaleLowerCase('tr-TR')
        .replace(/\s+/g, ' ')
        .trim();
    }

    function buildShuffledEmojiOrder(previousAnswer = '') {
      const indices = EMOJI_GUESS_QUESTIONS.map((_, i) => i);
      for (let i = indices.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [indices[i], indices[j]] = [indices[j], indices[i]];
      }
      if (
        previousAnswer &&
        indices.length > 1 &&
        EMOJI_GUESS_QUESTIONS[indices[0]].answer === previousAnswer
      ) {
        [indices[0], indices[1]] = [indices[1], indices[0]];
      }
      return indices;
    }

    function openEmojiGuessModal(e) {
      if (e) e.preventDefault();
      stopTTS(false);
      stopAudioReelsSpeech();

      if (!emojiGuessState.order || emojiGuessState.order.length !== EMOJI_GUESS_QUESTIONS.length) {
        emojiGuessState.order = buildShuffledEmojiOrder();
        emojiGuessState.index = 0;
        emojiGuessState.score = 0;
      }
      emojiGuessState.answeredCurrent = false;

      const modalBox = document.getElementById('modal-box');
      modalBox.className = "w-full max-w-md bg-white dark:bg-zinc-900 rounded-t-3xl sm:rounded-3xl p-5 shadow-2xl max-h-[90vh] overflow-y-auto border border-stone-200 dark:border-zinc-800 space-y-4";

      renderEmojiGuessScreen();
      showModal();
    }

    function renderEmojiGuessScreen() {
      const modalBody = document.getElementById('modal-body');
      if (!modalBody) return;

      const qIdx = emojiGuessState.order[emojiGuessState.index];
      const currentQ = EMOJI_GUESS_QUESTIONS[qIdx];
      emojiGuessState.lastQuestionAnswer = currentQ.answer;

      const total = EMOJI_GUESS_QUESTIONS.length;
      const stepNum = emojiGuessState.index + 1;

      modalBody.innerHTML = `
        <div class="space-y-5">
          <!-- Üst Başlık ve Kapat Butonu -->
          <div class="flex items-center justify-between border-b border-stone-100 dark:border-zinc-800 pb-3">
            <div class="flex items-center gap-2">
              <div class="w-8 h-8 rounded-xl bg-amber-100 dark:bg-amber-950/60 text-amber-600 dark:text-amber-400 flex items-center justify-center text-base">
                🧩
              </div>
              <h3 class="text-base font-black text-stone-900 dark:text-white tracking-tight">Emoji ile Tahmin</h3>
            </div>
            <button type="button" onclick="closeModal()" class="p-1.5 rounded-full text-stone-400 hover:bg-stone-100 dark:hover:bg-zinc-800" aria-label="Kapat">
              <i data-lucide="x" class="w-5 h-5"></i>
            </button>
          </div>

          <!-- İlerleme ve Skor Göstergesi -->
          <div class="flex items-center justify-between gap-2 text-xs font-extrabold">
            <span class="px-3 py-1.5 rounded-full bg-stone-100 dark:bg-zinc-800 text-stone-700 dark:text-stone-200">
              Soru ${stepNum} / ${total}
            </span>
            <span id="emoji-guess-score" class="px-3 py-1.5 rounded-full bg-amber-100 dark:bg-amber-950/70 text-amber-800 dark:text-amber-300">
              Skor: ${emojiGuessState.score}
            </span>
          </div>

          <!-- Emoji Grubu Alanı -->
          <div class="rounded-3xl bg-stone-50 dark:bg-zinc-800/80 border border-stone-200/80 dark:border-zinc-700/70 p-7 text-center space-y-2 shadow-inner">
            <p class="text-[11px] font-bold text-stone-500 dark:text-zinc-400 uppercase tracking-wider">Bu emojiler hangi icadı anlatıyor?</p>
            <div class="text-5xl sm:text-6xl py-3 tracking-widest select-none" aria-label="İcat Emojileri">
              ${currentQ.emojis}
            </div>
          </div>

          <!-- Cevap Yazma Alanı -->
          <div class="space-y-2.5">
            <input
              type="text"
              id="emoji-guess-input"
              onkeydown="if(event.key==='Enter'){event.preventDefault();checkEmojiGuessAnswer();}"
              placeholder="İcadın adını yazın..."
              autocomplete="off"
              class="w-full px-4 py-3 rounded-2xl border border-stone-200 dark:border-zinc-700 bg-stone-50 dark:bg-zinc-800 text-sm font-semibold text-stone-900 dark:text-white focus:outline-none focus:ring-2 focus:ring-amber-500"
            />

            <!-- Geri Bildirim Mesajı -->
            <div id="emoji-guess-feedback" class="hidden p-3.5 rounded-2xl text-xs font-bold leading-snug"></div>
          </div>

          <!-- Cevapla ve Sonraki Soru Butonları -->
          <div class="grid grid-cols-2 gap-2.5 pt-1">
            <button
              type="button"
              id="emoji-guess-submit-btn"
              onclick="checkEmojiGuessAnswer()"
              class="py-3.5 px-4 rounded-2xl bg-amber-500 hover:bg-amber-600 text-white font-extrabold text-xs shadow-md shadow-amber-500/20 active:scale-95 transition-transform flex items-center justify-center gap-1.5"
            >
              <i data-lucide="check-circle-2" class="w-4 h-4"></i>
              <span>Cevapla</span>
            </button>

            <button
              type="button"
              id="emoji-guess-next-btn"
              onclick="nextEmojiGuessQuestion()"
              class="py-3.5 px-4 rounded-2xl bg-stone-900 dark:bg-white text-white dark:text-stone-900 font-extrabold text-xs shadow-md active:scale-95 transition-transform flex items-center justify-center gap-1.5"
            >
              <span>Sonraki Soru</span>
              <i data-lucide="arrow-right" class="w-4 h-4"></i>
            </button>
          </div>
        </div>
      `;

      if (window.lucide) lucide.createIcons();
      setTimeout(() => {
        document.getElementById('emoji-guess-input')?.focus();
      }, 60);
    }

    function checkEmojiGuessAnswer() {
      const inputEl = document.getElementById('emoji-guess-input');
      const feedbackEl = document.getElementById('emoji-guess-feedback');
      const scoreEl = document.getElementById('emoji-guess-score');
      if (!inputEl || !feedbackEl) return;

      const userGuess = normalizeTurkishGuess(inputEl.value);
      if (!userGuess) {
        feedbackEl.className = 'p-3.5 rounded-2xl text-xs font-bold bg-rose-100 text-rose-800 dark:bg-rose-950/80 dark:text-rose-200 border border-rose-200 dark:border-rose-800/60';
        feedbackEl.textContent = 'Lütfen önce bir icat adı yazın.';
        feedbackEl.classList.remove('hidden');
        inputEl.focus();
        return;
      }

      const qIdx = emojiGuessState.order[emojiGuessState.index];
      const currentQ = EMOJI_GUESS_QUESTIONS[qIdx];
      const validAnswers = [currentQ.answer, ...(currentQ.aliases || [])].map(normalizeTurkishGuess);

      if (validAnswers.includes(userGuess)) {
        if (!emojiGuessState.answeredCurrent) {
          emojiGuessState.score++;
          emojiGuessState.answeredCurrent = true;
          if (scoreEl) scoreEl.textContent = `Skor: ${emojiGuessState.score}`;
        }
        feedbackEl.className = 'p-3.5 rounded-2xl text-xs font-bold bg-emerald-100 text-emerald-800 dark:bg-emerald-950/80 dark:text-emerald-200 border border-emerald-200 dark:border-emerald-800/60';
        feedbackEl.textContent = `Tebrikler! Doğru cevap: ${currentQ.answer}`;
        feedbackEl.classList.remove('hidden');
      } else {
        feedbackEl.className = 'p-3.5 rounded-2xl text-xs font-bold bg-rose-100 text-rose-800 dark:bg-rose-950/80 dark:text-rose-200 border border-rose-200 dark:border-rose-800/60';
        feedbackEl.textContent = 'Yanlış cevap! İpucuna tekrar bakıp yeniden deneyebilirsin.';
        feedbackEl.classList.remove('hidden');
        inputEl.focus();
        inputEl.select();
      }
    }

    function nextEmojiGuessQuestion() {
      const prevAnswer = emojiGuessState.lastQuestionAnswer;
      emojiGuessState.index++;

      if (emojiGuessState.index >= emojiGuessState.order.length) {
        emojiGuessState.order = buildShuffledEmojiOrder(prevAnswer);
        emojiGuessState.index = 0;
      } else if (EMOJI_GUESS_QUESTIONS[emojiGuessState.order[emojiGuessState.index]].answer === prevAnswer) {
        emojiGuessState.index = (emojiGuessState.index + 1) % emojiGuessState.order.length;
      }

      emojiGuessState.answeredCurrent = false;
      renderEmojiGuessScreen();
    }

    function toggleTheme() {
      document.documentElement.classList.toggle('dark');
    }

    function validateNameLimit(inputId, errorId) {
      const inputEl = document.getElementById(inputId);
      const errorEl = document.getElementById(errorId);
      if (!inputEl || !errorEl) return true;

      const isExceeded = inputEl.value.trim().length > 18;
      if (isExceeded) {
        errorEl.classList.remove('hidden');
        errorEl.classList.add('flex');
        if (window.lucide) lucide.createIcons();
        return false;
      } else {
        errorEl.classList.add('hidden');
        errorEl.classList.remove('flex');
        return true;
      }
    }

    // Şifre giriş alanının görünürlüğünü açıp kapatır ve kapalı/açık göz ikonunu günceller
    function togglePasswordVisibility(inputId, btnId) {
      const inputEl = document.getElementById(inputId);
      const btnEl = document.getElementById(btnId);
      if (!inputEl) return;

      const isCurrentlyHidden = inputEl.type === 'password';
      inputEl.type = isCurrentlyHidden ? 'text' : 'password';

      if (btnEl) {
        const closedIcon = btnEl.querySelector('[data-eye-icon="closed"]');
        const openIcon = btnEl.querySelector('[data-eye-icon="open"]');
        if (closedIcon && openIcon) {
          closedIcon.classList.toggle('hidden', isCurrentlyHidden);
          openIcon.classList.toggle('hidden', !isCurrentlyHidden);
        }
        btnEl.setAttribute('aria-label', isCurrentlyHidden ? 'Şifreyi Gizle' : 'Şifreyi Göster');
      }

      try {
        inputEl.focus({ preventScroll: true });
        const len = inputEl.value.length;
        inputEl.setSelectionRange(len, len);
      } catch (e) {
        // Seçim aralığı desteklenmiyorsa yoksay
      }
    }

    window.addEventListener('beforeunload', () => {
      stopTTS(false);
      stopAudioReelsSpeech();
    });

    document.addEventListener('visibilitychange', () => {
      if (!document.hidden && currentUser) {
        renderDailyInvention(false);
      }
    });

    window.addEventListener('DOMContentLoaded', () => {
      lucide.createIcons();
      initTTSVoices();
      initNavSwipeGestures();
      loadStoredData();

      // Mobil tarayıcılarda ilk kullanıcı dokunuşunda ses sentez motorunu hazırla
      const handleFirstTouchUnlock = () => {
        unlockSpeechEngineOnce();
        document.removeEventListener('pointerdown', handleFirstTouchUnlock);
        document.removeEventListener('touchstart', handleFirstTouchUnlock);
      };
      document.addEventListener('pointerdown', handleFirstTouchUnlock, { passive: true });
      document.addEventListener('touchstart', handleFirstTouchUnlock, { passive: true });
    });
  </script>
</body>
</html>
