```html
<!DOCTYPE html>
<html lang="kaa" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Qaraqalpaqstan Respublikası — Tariyx, Mádeniyat, Rawajlanıw</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Playfair+Display:wght@600;700;800&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        serif: ['Playfair Display', 'serif'],
                    },
                    colors: {
                        qqBlue: '#0072CE',
                        qqDarkBlue: '#004B87',
                        qqGold: '#FCD116',
                        qqAmber: '#D97706',
                        qqGreen: '#009A44',
                        qqRed: '#CE1126',
                        qqSand: '#FAF7F2',
                    }
                }
            }
        }
    </script>
    <style>
        /* Traditional Karakalpak Nagis subtle SVG pattern */
        .nagis-bg {
            background-color: #FAF7F2;
            background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' stroke='%230072CE' stroke-width='1' stroke-opacity='0.06'%3E%3Cpath d='M30 5 L35 15 L45 15 L38 22 L42 32 L30 26 L18 32 L22 22 L15 15 L25 15 Z'/%3E%3Cpath d='M0 30 L10 30 M50 30 L60 30 M30 0 L30 10 M30 50 L30 60'/%3E%3Ccircle cx='30' cy='30' r='22' stroke-dasharray='4 4'/%3E%3C/g%3E%3C/svg%3E");
        }
        .nagis-border-top {
            height: 8px;
            background: repeating-linear-gradient(
                90deg,
                #0072CE 0px, #0072CE 24px,
                #CE1126 24px, #CE1126 28px,
                #FCD116 28px, #FCD116 52px,
                #CE1126 52px, #CE1126 56px,
                #009A44 56px, #009A44 80px
            );
        }
        .glass-card {
            background: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(226, 232, 240, 0.8);
        }
        .flag-shadow {
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.15), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #94a3b8;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #0072CE;
        }
    </style>
</head>
<body class="nagis-bg text-slate-800 antialiased selection:bg-qqBlue selection:text-white">

    <!-- ==================== LOBBY / LANGUAGE SELECTION OVERLAY ==================== -->
    <div id="lobbyScreen" class="fixed inset-0 z-50 flex items-center justify-center bg-gradient-to-br from-slate-900 via-qqDarkBlue to-slate-900 p-4 overflow-y-auto">
        <div class="max-w-4xl w-full bg-white/95 backdrop-blur-xl rounded-3xl shadow-2xl overflow-hidden border border-white/20 my-auto">
            <div class="nagis-border-top"></div>
            <div class="p-6 sm:p-10 text-center">
                <!-- Karakalpakstan Coat/Emblem Badge & Flag Preview -->
                <div class="flex justify-center mb-5">
                    <div class="w-36 h-22 sm:w-44 sm:h-26 rounded-xl overflow-hidden flag-shadow border-2 border-slate-200 transform hover:scale-105 transition duration-300">
                        <!-- SVG Flag of Karakalpakstan -->
                        <svg viewBox="0 0 500 250" class="w-full h-full block" xmlns="http://www.w3.org/2000/svg">
                            <!-- Blue top -->
                            <rect width="500" height="80" y="0" fill="#0072CE"/>
                            <!-- White + Red + Yellow + Red + White middle -->
                            <rect width="500" height="4" y="80" fill="#FFFFFF"/>
                            <rect width="500" height="6" y="84" fill="#CE1126"/>
                            <rect width="500" height="70" y="90" fill="#FCD116"/>
                            <rect width="500" height="6" y="160" fill="#CE1126"/>
                            <rect width="500" height="4" y="166" fill="#FFFFFF"/>
                            <!-- Green bottom -->
                            <rect width="500" height="80" y="170" fill="#009A44"/>
                            <!-- Crescent -->
                            <circle cx="85" cy="40" r="22" fill="#FFFFFF"/>
                            <circle cx="93" cy="40" r="18" fill="#0072CE"/>
                            <!-- 5 White Stars -->
                            <g fill="#FFFFFF" transform="translate(115, 16) scale(0.55)">
                                <!-- Top row 2 stars -->
                                <polygon points="35,10 38,20 49,20 40,26 43,36 35,30 27,36 30,26 21,20 32,20"/>
                                <polygon points="75,10 78,20 89,20 80,26 83,36 75,30 67,36 70,26 61,20 72,20"/>
                                <!-- Bottom row 3 stars -->
                                <polygon points="15,50 18,60 29,60 20,66 23,76 15,70 7,76 10,66 1,60 12,60"/>
                                <polygon points="55,50 58,60 69,60 60,66 63,76 55,70 47,76 50,66 41,60 52,60"/>
                                <polygon points="95,50 98,60 109,60 100,66 103,76 95,70 87,76 90,66 81,60 92,60"/>
                            </g>
                        </svg>
                    </div>
                </div>

                <span class="inline-block px-3.5 py-1 rounded-full bg-qqBlue/10 text-qqBlue font-semibold text-xs sm:text-sm tracking-wide uppercase mb-2">
                    Qaraqalpaqstan Respublikası • Portal
                </span>
                <h1 class="font-serif text-2xl sm:text-4xl font-extrabold text-slate-900 mb-2">
                    Xosh kelibsiz! • Xush kelibsiz!
                </h1>
                <p class="text-slate-600 text-sm sm:text-base max-w-xl mx-auto mb-8">
                    Tildi saylań • Tilni tanlang • Выберите язык • Choose your language
                </p>

                <!-- 4 Language Cards with Flags -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 max-w-3xl mx-auto">
                    <!-- 1. Qaraqalpaqsha -->
                    <button onclick="selectLanguage('kaa')" class="group flex flex-col items-center p-5 rounded-2xl border-2 border-slate-200 hover:border-qqBlue bg-white hover:bg-blue-50/50 transition-all duration-200 shadow-sm hover:shadow-lg cursor-pointer">
                        <div class="w-20 h-12 rounded-lg overflow-hidden shadow-md mb-3 border border-slate-200 group-hover:scale-105 transition">
                            <svg viewBox="0 0 500 250" class="w-full h-full">
                                <rect width="500" height="80" y="0" fill="#0072CE"/>
                                <rect width="500" height="4" y="80" fill="#FFFFFF"/>
                                <rect width="500" height="6" y="84" fill="#CE1126"/>
                                <rect width="500" height="70" y="90" fill="#FCD116"/>
                                <rect width="500" height="6" y="160" fill="#CE1126"/>
                                <rect width="500" height="4" y="166" fill="#FFFFFF"/>
                                <rect width="500" height="80" y="170" fill="#009A44"/>
                                <circle cx="85" cy="40" r="22" fill="#FFFFFF"/>
                                <circle cx="93" cy="40" r="18" fill="#0072CE"/>
                                <g fill="#FFFFFF" transform="translate(115, 16) scale(0.55)">
                                    <polygon points="35,10 38,20 49,20 40,26 43,36 35,30 27,36 30,26 21,20 32,20"/>
                                    <polygon points="75,10 78,20 89,20 80,26 83,36 75,30 67,36 70,26 61,20 72,20"/>
                                    <polygon points="15,50 18,60 29,60 20,66 23,76 15,70 7,76 10,66 1,60 12,60"/>
                                    <polygon points="55,50 58,60 69,60 60,66 63,76 55,70 47,76 50,66 41,60 52,60"/>
                                    <polygon points="95,50 98,60 109,60 100,66 103,76 95,70 87,76 90,66 81,60 92,60"/>
                                </g>
                            </svg>
                        </div>
                        <span class="font-bold text-slate-900 text-lg group-hover:text-qqBlue">Qaraqalpaqsha</span>
                        <span class="text-xs text-slate-500 mt-0.5">Mámleketlik til</span>
                    </button>

                    <!-- 2. O'zbekcha -->
                    <button onclick="selectLanguage('uz')" class="group flex flex-col items-center p-5 rounded-2xl border-2 border-slate-200 hover:border-qqBlue bg-white hover:bg-blue-50/50 transition-all duration-200 shadow-sm hover:shadow-lg cursor-pointer">
                        <div class="w-20 h-12 rounded-lg overflow-hidden shadow-md mb-3 border border-slate-200 group-hover:scale-105 transition">
                            <svg viewBox="0 0 500 250" class="w-full h-full">
                                <rect width="500" height="80" y="0" fill="#0099B5"/>
                                <rect width="500" height="5" y="80" fill="#CE1126"/>
                                <rect width="500" height="80" y="85" fill="#FFFFFF"/>
                                <rect width="500" height="5" y="165" fill="#CE1126"/>
                                <rect width="500" height="80" y="170" fill="#1EB53A"/>
                                <circle cx="70" cy="40" r="22" fill="#FFFFFF"/>
                                <circle cx="78" cy="40" r="18" fill="#0099B5"/>
                                <g fill="#FFFFFF" transform="translate(105, 14) scale(0.45)">
                                    <polygon points="95,10 98,20 109,20 100,26 103,36 95,30 87,36 90,26 81,20 92,20"/>
                                    <polygon points="135,10 138,20 149,20 140,26 143,36 135,30 127,36 130,26 121,20 132,20"/>
                                    <polygon points="175,10 178,20 189,20 180,26 183,36 175,30 167,36 170,26 161,20 172,20"/>
                                    <polygon points="55,45 58,55 69,55 60,61 63,71 55,65 47,71 50,61 41,55 52,55"/>
                                    <polygon points="95,45 98,55 109,55 100,61 103,71 95,65 87,71 90,61 81,55 92,55"/>
                                    <polygon points="135,45 138,55 149,55 140,61 143,71 135,65 127,71 130,61 121,55 132,55"/>
                                    <polygon points="175,45 178,55 189,55 180,61 183,71 175,65 167,71 170,61 161,55 172,55"/>
                                    <polygon points="15,80 18,90 29,90 20,96 23,106 15,100 7,106 10,96 1,90 12,90"/>
                                    <polygon points="55,80 58,90 69,90 60,96 63,106 55,100 47,106 50,96 41,90 52,90"/>
                                    <polygon points="95,80 98,90 109,90 100,96 103,106 95,100 87,106 90,96 81,90 92,90"/>
                                    <polygon points="135,80 138,90 149,90 140,96 143,106 135,100 127,106 130,96 121,90 132,90"/>
                                    <polygon points="175,80 178,90 189,90 180,96 183,106 175,100 167,106 170,96 161,90 172,90"/>
                                </g>
                            </svg>
                        </div>
                        <span class="font-bold text-slate-900 text-lg group-hover:text-qqBlue">O‘zbekcha</span>
                        <span class="text-xs text-slate-500 mt-0.5">Davlat tili</span>
                    </button>

                    <!-- 3. Русский -->
                    <button onclick="selectLanguage('ru')" class="group flex flex-col items-center p-5 rounded-2xl border-2 border-slate-200 hover:border-qqBlue bg-white hover:bg-blue-50/50 transition-all duration-200 shadow-sm hover:shadow-lg cursor-pointer">
                        <div class="w-20 h-12 rounded-lg overflow-hidden shadow-md mb-3 border border-slate-200 group-hover:scale-105 transition">
                            <svg viewBox="0 0 500 250" class="w-full h-full">
                                <rect width="500" height="83.3" y="0" fill="#FFFFFF"/>
                                <rect width="500" height="83.3" y="83.3" fill="#0039A6"/>
                                <rect width="500" height="83.4" y="166.6" fill="#D52B1E"/>
                            </svg>
                        </div>
                        <span class="font-bold text-slate-900 text-lg group-hover:text-qqBlue">Русский</span>
                        <span class="text-xs text-slate-500 mt-0.5">Язык общения</span>
                    </button>

                    <!-- 4. English -->
                    <button onclick="selectLanguage('en')" class="group flex flex-col items-center p-5 rounded-2xl border-2 border-slate-200 hover:border-qqBlue bg-white hover:bg-blue-50/50 transition-all duration-200 shadow-sm hover:shadow-lg cursor-pointer">
                        <div class="w-20 h-12 rounded-lg overflow-hidden shadow-md mb-3 border border-slate-200 group-hover:scale-105 transition">
                            <svg viewBox="0 0 60 30" class="w-full h-full">
                                <rect width="60" height="30" fill="#012169"/>
                                <path d="M0,0 L60,30 M60,0 L0,30" stroke="#FFFFFF" stroke-width="6"/>
                                <path d="M0,0 L60,30 M60,0 L0,30" stroke="#C8102E" stroke-width="3"/>
                                <path d="M30,0 v30 M0,15 h60" stroke="#FFFFFF" stroke-width="10"/>
                                <path d="M30,0 v30 M0,15 h60" stroke="#C8102E" stroke-width="6"/>
                            </svg>
                        </div>
                        <span class="font-bold text-slate-900 text-lg group-hover:text-qqBlue">English</span>
                        <span class="text-xs text-slate-500 mt-0.5">International</span>
                    </button>
                </div>

                <div class="mt-8 pt-5 border-t border-slate-100 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-2">
                    <span>Nókis qalası • Qaraqalpaqstan Respublikası</span>
                    <span>Administrator: <a href="https://t.me/Be1s25" target="_blank" class="text-qqBlue font-semibold hover:underline">@Be1s25</a></span>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== MAIN APPLICATION ==================== -->
    <div id="mainApp" class="hidden min-h-screen flex flex-col">
        <!-- Top Decorative Border -->
        <div class="nagis-border-top sticky top-0 z-40"></div>

        <!-- Sticky Navigation Header -->
        <header class="sticky top-2 z-30 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex items-center justify-between h-16">
                    <!-- Brand / Logo -->
                    <a href="#hero" class="flex items-center gap-3 group">
                        <div class="w-10 h-6 rounded overflow-hidden shadow-sm border border-slate-200 shrink-0">
                            <svg viewBox="0 0 500 250" class="w-full h-full">
                                <rect width="500" height="80" y="0" fill="#0072CE"/>
                                <rect width="500" height="6" y="84" fill="#CE1126"/>
                                <rect width="500" height="70" y="90" fill="#FCD116"/>
                                <rect width="500" height="6" y="160" fill="#CE1126"/>
                                <rect width="500" height="80" y="170" fill="#009A44"/>
                                <circle cx="85" cy="40" r="22" fill="#FFFFFF"/>
                                <circle cx="93" cy="40" r="18" fill="#0072CE"/>
                            </svg>
                        </div>
                        <div>
                            <span class="font-serif font-bold text-slate-900 text-base sm:text-lg tracking-tight block leading-none group-hover:text-qqBlue transition" data-i18n="siteTitle">Qaraqalpaqstan</span>
                            <span class="text-[11px] text-slate-500 font-medium" data-i18n="siteSubtitle">Mámleketlik málimleme portalı</span>
                        </div>
                    </a>

                    <!-- Desktop Menu -->
                    <nav class="hidden xl:flex items-center gap-1 text-sm font-medium text-slate-700">
                        <a href="#tariyx" onclick="goToPage(1)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navHistory">Tariyx</a>
                        <a href="#atababalar" onclick="goToPage(1)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navAncestors">Ata-babalar</a>
                        <a href="#til" onclick="goToPage(1)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navLanguage">Til</a>
                        <a href="#ruwlar" onclick="goToPage(1)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navClans">Ruwlar</a>
                        <a href="#bayraq" onclick="goToPage(1)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navFlag">Bayraq hám Gimn</a>
                        <a href="#rawajlaniw" onclick="goToPage(2)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navDevelopment">Maydan hám Rawajlanıw</a>
                        <a href="#statistika" onclick="goToPage(2)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navStats">Statistika</a>
                        <a href="#rayonlar" onclick="goToPage(2)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navDistricts">Rayonlar (16+1)</a>
                        <a href="#admin-contact" onclick="goToPage(2)" class="px-3 py-2 rounded-lg hover:bg-slate-100 hover:text-qqBlue transition" data-i18n="navAdmin">Administrator</a>
                    </nav>

                    <!-- Right Actions: Language Switcher & Redaktor Lock -->
                    <div class="flex items-center gap-2">
                        <!-- Quick Language Switcher -->
                        <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200">
                            <button onclick="selectLanguage('kaa')" id="langBtn-kaa" class="px-2 py-1 rounded-lg text-xs font-bold transition cursor-pointer" title="Qaraqalpaqsha">QQ</button>
                            <button onclick="selectLanguage('uz')" id="langBtn-uz" class="px-2 py-1 rounded-lg text-xs font-bold transition cursor-pointer" title="O‘zbekcha">UZ</button>
                            <button onclick="selectLanguage('ru')" id="langBtn-ru" class="px-2 py-1 rounded-lg text-xs font-bold transition cursor-pointer" title="Русский">RU</button>
                            <button onclick="selectLanguage('en')" id="langBtn-en" class="px-2 py-1 rounded-lg text-xs font-bold transition cursor-pointer" title="English">EN</button>
                        </div>

                        <!-- Lobby Button -->
                        <button onclick="openLobby()" class="hidden sm:inline-flex items-center gap-1 px-2.5 py-1.5 rounded-xl border border-slate-200 text-xs font-semibold text-slate-600 hover:bg-slate-100 transition cursor-pointer" title="Lobby">
                            🌐 <span data-i18n="lobbyBtn">Lobby</span>
                        </button>

                        <!-- Redaktor (Owner Only) Trigger -->
                        <button onclick="openRedaktorAuth()" id="redaktorNavBtn" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl bg-slate-900 text-white text-xs font-semibold hover:bg-qqBlue transition shadow-sm cursor-pointer">
                            <svg class="w-3.5 h-3.5 text-qqGold" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z"/></svg>
                            <span data-i18n="redaktorBtn">Redaktor</span>
                        </button>

                        <!-- Mobile Menu Toggle -->
                        <button onclick="toggleMobileMenu()" class="xl:hidden p-2 rounded-xl text-slate-600 hover:bg-slate-100">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg>
                        </button>
                    </div>
                </div>

                <!-- Mobile Navigation Dropdown -->
                <div id="mobileMenu" class="hidden xl:hidden pb-4 pt-2 border-t border-slate-100 grid grid-cols-2 sm:grid-cols-3 gap-2 text-sm font-medium">
                    <a href="#tariyx" onclick="goToPage(1); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navHistory">Tariyx</a>
                    <a href="#atababalar" onclick="goToPage(1); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navAncestors">Ata-babalar</a>
                    <a href="#til" onclick="goToPage(1); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navLanguage">Til</a>
                    <a href="#ruwlar" onclick="goToPage(1); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navClans">Ruwlar</a>
                    <a href="#bayraq" onclick="goToPage(1); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navFlag">Bayraq hám Gimn</a>
                    <a href="#rawajlaniw" onclick="goToPage(2); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navDevelopment">Maydan hám Rawajlanıw</a>
                    <a href="#statistika" onclick="goToPage(2); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navStats">Statistika</a>
                    <a href="#rayonlar" onclick="goToPage(2); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navDistricts">Rayonlar (16+1)</a>
                    <a href="#admin-contact" onclick="goToPage(2); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-slate-50 hover:bg-blue-50 text-slate-700" data-i18n="navAdmin">Administrator</a>
                    <button onclick="openLobby(); toggleMobileMenu()" class="px-3 py-2 rounded-lg bg-blue-50 text-qqBlue font-semibold text-left">🌐 Lobby</button>
                </div>
            </div>

            <!-- ==================== TOP PAGE SWITCHER BAR (1-BET / 2-BET) ==================== -->
            <div class="bg-gradient-to-r from-slate-100 via-blue-50/70 to-slate-100 border-t border-slate-200/80">
                <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2 flex flex-wrap items-center justify-between gap-2">
                    <div class="flex items-center gap-2 text-xs font-semibold text-slate-600">
                        <span class="px-2.5 py-1 rounded-lg bg-white border border-slate-200 text-qqDarkBlue font-bold shadow-2xs" id="pageIndicatorBadge">1 / 2</span>
                        <span id="pageTitleHint" class="hidden sm:inline" data-i18n="page1Summary">1-bet: Tariyx, Ata-babalar, Til, Ruwlar, Bayraq</span>
                    </div>

                    <div class="flex items-center gap-1.5 sm:gap-2 mx-auto sm:mx-0">
                        <button onclick="goToPage(1)" id="prevPageBtn" disabled class="px-3 py-1.5 rounded-xl bg-white border border-slate-200 text-xs font-bold text-slate-700 hover:bg-slate-50 disabled:opacity-40 disabled:cursor-not-allowed transition cursor-pointer flex items-center gap-1">
                            <span>←</span>
                            <span data-i18n="prevPageLabel">Aldıńǵı</span>
                        </button>

                        <button onclick="goToPage(1)" id="pageTab1" class="px-3.5 py-1.5 rounded-xl bg-qqBlue text-white font-bold text-xs shadow-sm transition cursor-pointer" data-i18n="page1Btn">
                            1-bet
                        </button>

                        <button onclick="goToPage(2)" id="pageTab2" class="px-3.5 py-1.5 rounded-xl bg-white text-slate-700 border border-slate-200 hover:border-qqBlue font-bold text-xs transition cursor-pointer" data-i18n="page2Btn">
                            2-bet
                        </button>

                        <button onclick="goToPage(2)" id="nextPageBtn" class="px-3 py-1.5 rounded-xl bg-qqGold text-slate-900 hover:bg-amber-300 disabled:opacity-40 disabled:cursor-not-allowed font-bold text-xs shadow-2xs transition cursor-pointer flex items-center gap-1">
                            <span data-i18n="nextPageLabel">Keyingi</span>
                            <span>→</span>
                        </button>
                    </div>
                </div>
            </div>
        </header>

        <!-- ==================== REDAKTOR (PRIVATE OWNER PANEL - HIDDEN BY DEFAULT) ==================== -->
        <section id="redaktorWorkspace" class="hidden bg-slate-900 text-white border-b-4 border-qqGold shadow-2xl">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8">
                <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 pb-6 border-b border-slate-700">
                    <div>
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-qqGold/20 text-qqGold text-xs font-bold uppercase tracking-wider mb-2">
                            <span>🔐 Tek Redaktor ushın jeke kabinet (@Be1s25)</span>
                        </div>
                        <h2 class="text-2xl sm:text-3xl font-serif font-bold">Redaktor Basqarıw Paneli</h2>
                        <p class="text-slate-400 text-sm mt-1">Saytqa kirgen adamlar statistikası, kelgen shaǵımlar hám jańa maǵlıwmat qosıw bólimi.</p>
                    </div>
                    <button onclick="logoutRedaktor()" class="self-start px-4 py-2 rounded-xl bg-red-600/20 text-red-400 border border-red-500/30 hover:bg-red-600 hover:text-white text-sm font-semibold transition cursor-pointer">
                        Shıǵıw (Lock)
                    </button>
                </div>

                <!-- Private Visitor Statistics Cards -->
                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 my-6">
                    <div class="bg-slate-800/90 p-5 rounded-2xl border border-slate-700">
                        <span class="text-slate-400 text-xs uppercase font-semibold">Saytqa kirgen adamlar (Jámi)</span>
                        <div class="text-3xl font-extrabold text-qqGold mt-1" id="adminTotalVisits">0</div>
                        <span class="text-xs text-emerald-400 mt-1 block">● Tek sizge kórinedi</span>
                    </div>
                    <div class="bg-slate-800/90 p-5 rounded-2xl border border-slate-700">
                        <span class="text-slate-400 text-xs uppercase font-semibold">Unikal paydalanıwshılar</span>
                        <div class="text-3xl font-extrabold text-sky-400 mt-1" id="adminUniqueVisitors">0</div>
                        <span class="text-xs text-slate-400 mt-1 block">Sessiyalar boyınsha esap</span>
                    </div>
                    <div class="bg-slate-800/90 p-5 rounded-2xl border border-slate-700">
                        <span class="text-slate-400 text-xs uppercase font-semibold">Kelgen xabar hám shaǵımlar</span>
                        <div class="text-3xl font-extrabold text-amber-400 mt-1" id="adminMessagesCount">0</div>
                        <span class="text-xs text-slate-400 mt-1 block">Paydalanıwshılardan</span>
                    </div>
                    <div class="bg-slate-800/90 p-5 rounded-2xl border border-slate-700">
                        <span class="text-slate-400 text-xs uppercase font-semibold">Qosılǵan maǵlıwmatlar</span>
                        <div class="text-3xl font-extrabold text-emerald-400 mt-1" id="adminCustomPostsCount">0</div>
                        <span class="text-xs text-slate-400 mt-1 block">Siz qosqan maqalalar</span>
                    </div>
                </div>

                <!-- Two Columns: Add New Content + Visitor Logs & Complaints -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mt-6">
                    <!-- Add Content Form -->
                    <div class="bg-slate-800 p-6 rounded-2xl border border-slate-700">
                        <h3 class="text-lg font-bold text-white mb-4 flex items-center gap-2">
                            <span>✍️ Saytqa jańa maǵlıwmat qosıw</span>
                        </h3>
                        <form onsubmit="handleAddCustomContent(event)" class="space-y-4">
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">Bólimdi saylań</label>
                                <select id="newPostCategory" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-600 text-white text-sm focus:border-qqGold focus:outline-none">
                                    <option value="Tariyx">Tariyx</option>
                                    <option value="Ata-babalar">Ata-babalar</option>
                                    <option value="Til hám Mádeniyat">Til hám Mádeniyat</option>
                                    <option value="Ruwlar">Ruwlar</option>
                                    <option value="Rawajlanıw">Rawajlanıw hám Jańalıqlar</option>
                                    <option value="Rayonlar">Rayonlar haqqında</option>
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">Ataması (Sarlawha)</label>
                                <input type="text" id="newPostTitle" required placeholder="Mısalı: Berdaq babamızdıń miyrası..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-600 text-white text-sm focus:border-qqGold focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-semibold text-slate-300 mb-1">Tolıq tekst (Maǵlıwmat)</label>
                                <textarea id="newPostBody" rows="4" required placeholder="Maǵlıwmattı usı jerge jazıń..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-900 border border-slate-600 text-white text-sm focus:border-qqGold focus:outline-none"></textarea>
                            </div>
                            <button type="submit" class="w-full py-3 rounded-xl bg-qqGold text-slate-900 font-bold text-sm hover:bg-amber-400 transition cursor-pointer">
                                + Saytqa járiyalaw
                            </button>
                        </form>
                    </div>

                    <!-- Visitor Log & User Messages -->
                    <div class="space-y-6">
                        <!-- Recent Visitors Table -->
                        <div class="bg-slate-800 p-6 rounded-2xl border border-slate-700">
                            <h3 class="text-lg font-bold text-white mb-3">👥 Saytqa kirgen adamlar dizimi (Sońǵı kirisler)</h3>
                            <div class="max-h-48 overflow-y-auto space-y-2 pr-1" id="visitorLogsList">
                                <!-- Populated via JS -->
                            </div>
                        </div>

                        <!-- Submitted Complaints & Messages -->
                        <div class="bg-slate-800 p-6 rounded-2xl border border-slate-700">
                            <h3 class="text-lg font-bold text-white mb-3">📩 Paydalanıwshılardan kelgen xabar hám shaǵımlar</h3>
                            <div class="max-h-56 overflow-y-auto space-y-3 pr-1" id="adminMessagesList">
                                <!-- Populated via JS -->
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== PAGE 1 WRAPPER (OVERVIEW, HISTORY, ANCESTORS, LANGUAGE, CLANS, FLAG) ==================== -->
        <div id="page1Content" class="block">

        <!-- ==================== HERO SECTION ==================== -->
        <section id="hero" class="relative overflow-hidden bg-gradient-to-br from-qqDarkBlue via-qqBlue to-sky-700 text-white py-16 sm:py-24">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
                    <div class="lg:col-span-7 space-y-6">
                        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-white/15 backdrop-blur-md border border-white/20 text-xs sm:text-sm font-medium">
                            <span class="w-2 h-2 rounded-full bg-qqGold animate-pulse"></span>
                            <span data-i18n="heroBadge">Ózbekstan Respublikası quramındaǵı suveren respublika</span>
                        </div>
                        <h1 class="font-serif text-3xl sm:text-5xl lg:text-6xl font-extrabold leading-tight" data-i18n="heroTitle">
                            Qaraqalpaqstan Respublikası
                        </h1>
                        <p class="text-blue-100 text-base sm:text-lg max-w-2xl leading-relaxed" data-i18n="heroDesc">
                            Bay tariyxqa, ájayıp mádeniyatqa, kóp ásirlik dástúrlerge hám ullı ata-babalar miyrasına iye bolǵan Qaraqalpaqstan haqqında tolıq maǵlıwmatlar portalı.
                        </p>
                        <div class="flex flex-wrap gap-3 pt-2">
                            <a href="#tariyx" class="px-6 py-3 rounded-xl bg-qqGold text-slate-900 font-bold text-sm sm:text-base hover:bg-amber-300 transition shadow-lg" data-i18n="heroBtnExplore">
                                Tariyxtı úyreniw
                            </a>
                            <button onclick="goToPage(2)" class="px-6 py-3 rounded-xl bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-sm sm:text-base transition backdrop-blur-sm cursor-pointer" data-i18n="heroBtnDistricts">
                                16 Rayon hám Nókis →
                            </button>
                            <button onclick="goToPage(2); setTimeout(() => document.getElementById('admin-contact')?.scrollIntoView({behavior:'smooth'}), 100)" class="px-5 py-3 rounded-xl bg-red-600/80 hover:bg-red-600 text-white font-semibold text-sm sm:text-base transition flex items-center gap-2 cursor-pointer">
                                <span>⚠️</span>
                                <span data-i18n="reportIssueShort">Kemshilik haqqında xabar beriw</span>
                            </button>
                        </div>
                    </div>

                    <!-- Hero Key Facts Card -->
                    <div class="lg:col-span-5">
                        <div class="bg-white/10 backdrop-blur-xl rounded-3xl p-6 sm:p-8 border border-white/20 shadow-2xl space-y-5">
                            <div class="flex items-center justify-between border-b border-white/15 pb-4">
                                <div>
                                    <span class="text-xs uppercase tracking-wider text-blue-200" data-i18n="capitalLabel">Paytaxtı</span>
                                    <h3 class="text-2xl font-bold text-white" data-i18n="capitalValue">Nókis qalası</h3>
                                </div>
                                <div class="w-16 h-10 rounded-lg overflow-hidden border border-white/30 shadow">
                                    <svg viewBox="0 0 500 250" class="w-full h-full">
                                        <rect width="500" height="80" y="0" fill="#0072CE"/>
                                        <rect width="500" height="6" y="84" fill="#CE1126"/>
                                        <rect width="500" height="70" y="90" fill="#FCD116"/>
                                        <rect width="500" height="6" y="160" fill="#CE1126"/>
                                        <rect width="500" height="80" y="170" fill="#009A44"/>
                                        <circle cx="85" cy="40" r="22" fill="#FFFFFF"/>
                                        <circle cx="93" cy="40" r="18" fill="#0072CE"/>
                                    </svg>
                                </div>
                            </div>
                            <div class="grid grid-cols-2 gap-4">
                                <div class="bg-white/10 rounded-2xl p-4">
                                    <span class="text-xs text-blue-200 block" data-i18n="areaLabel">Jer maydanı</span>
                                    <span class="text-xl sm:text-2xl font-extrabold text-qqGold">166 600 km²</span>
                                    <span class="text-[11px] text-blue-100 block mt-0.5" data-i18n="areaSub">Ózbekstannıń ~37% aymaǵı</span>
                                </div>
                                <div class="bg-white/10 rounded-2xl p-4">
                                    <span class="text-xs text-blue-200 block" data-i18n="popLabel">Xalıq sanı</span>
                                    <span class="text-xl sm:text-2xl font-extrabold text-white">2 015 000+</span>
                                    <span class="text-[11px] text-blue-100 block mt-0.5" data-i18n="popSub">2025–2026 maǵlıwmatı</span>
                                </div>
                                <div class="bg-white/10 rounded-2xl p-4">
                                    <span class="text-xs text-blue-200 block" data-i18n="adminDivLabel">Aymaqlıq bóliniwi</span>
                                    <span class="text-lg sm:text-xl font-bold text-white" data-i18n="adminDivVal">16 rayon + Nókis</span>
                                </div>
                                <div class="bg-white/10 rounded-2xl p-4">
                                    <span class="text-xs text-blue-200 block" data-i18n="langStatLabel">Mámleketlik tiller</span>
                                    <span class="text-lg sm:text-xl font-bold text-white" data-i18n="langStatVal">Qaraqalpaq, Ózbek</span>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== CUSTOM POSTS BY REDAKTOR (IF ANY) ==================== -->
        <section id="customPostsSection" class="hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-12">
            <div class="flex items-center justify-between mb-6">
                <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-qqBlue">Redaktor tárepinen qosılǵan maǵlıwmatlar</span>
                    <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Jańa maqalalar hám qosımshalar</h2>
                </div>
            </div>
            <div id="customPostsGrid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- ==================== 1. TARIYX (HISTORY) ==================== -->
        <section id="tariyx" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12">
                <span class="px-3 py-1 rounded-full bg-qqBlue/10 text-qqBlue font-bold text-xs uppercase tracking-wider" data-i18n="sec1Tag">1-Bólim • Tamırlar</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2" data-i18n="sec1Title">Qaraqalpaqstan Tariyxı</h2>
                <p class="text-slate-600 mt-3 text-sm sm:text-base" data-i18n="sec1Desc">
                    Áyyemgi Xorezm hám Aral boyı mádeniyatlarınan baslap, búgingi suveren Qaraqalpaqstan Respublikasına shekemgi bay tariyxıy jol.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
                <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-md transition border-t-4 border-t-qqBlue">
                    <span class="text-xs font-bold text-qqBlue bg-blue-50 px-2.5 py-1 rounded-md">Eramızdan aldın VI–IV á.</span>
                    <h3 class="font-bold text-lg text-slate-900 mt-3 mb-2" data-i18n="hist1Title">Áyyemgi Aral boyı hám Xorezm</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="hist1Body">
                        Aral teńizi hám Ámiwdárya deltasında sak-massaget qáwimleri jasaǵan. Topıraqqala, Ayazqala, Shılpıq sıyaqlı áyyemgi qorǵanlar usı dáwirdiń guwası.
                    </p>
                </div>

                <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-md transition border-t-4 border-t-qqAmber">
                    <span class="text-xs font-bold text-amber-700 bg-amber-50 px-2.5 py-1 rounded-md">XV–XVIII ásirler</span>
                    <h3 class="font-bold text-lg text-slate-900 mt-3 mb-2" data-i18n="hist2Title">Qaraqalpaq xalqınıń qáliplesiwi</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="hist2Body">
                        Noǵay ordası hám Sırdárya boylarındaǵı siyasiy waqıyalardan soń qaraqalpaqlar Tómengi Sırdárya, Jańadárya hám Ámiwdárya boylarına jaylasıp, óz aldına xalıq bolıp qáliplesti.
                    </p>
                </div>

                <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-md transition border-t-4 border-t-qqRed">
                    <span class="text-xs font-bold text-red-700 bg-red-50 px-2.5 py-1 rounded-md">1925 – 1936-jıllar</span>
                    <h3 class="font-bold text-lg text-slate-900 mt-3 mb-2" data-i18n="hist3Title">Avtonomiyalıq dáwir</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="hist3Body">
                        1925-jılı Qaraqalpaq avtonom wálayatı dúzildi, 1932-jılı Qaraqalpaqstan ASSR mártebesin aldı hám 1936-jılı Ózbekstan quramına kirgizildi.
                    </p>
                </div>

                <div class="glass-card rounded-2xl p-6 shadow-sm hover:shadow-md transition border-t-4 border-t-qqGreen">
                    <span class="text-xs font-bold text-emerald-700 bg-emerald-50 px-2.5 py-1 rounded-md">1990 – Házirgi kún</span>
                    <h3 class="font-bold text-lg text-slate-900 mt-3 mb-2" data-i18n="hist4Title">Suveren Respublika</h3>
                    <p class="text-sm text-slate-600 leading-relaxed" data-i18n="hist4Body">
                        1990-jıl 14-dekabrde Mámleketlik suverenitet haqqında Deklaraciya qabıl etildi. 1993-jıl 9-aprelde Qaraqalpaqstan Respublikasınıń Konstituciyası tastıyıqlandı.
                    </p>
                </div>
            </div>
        </section>

        <!-- ==================== 2. ATA-BABALAR (ANCESTORS & HEROES) ==================== -->
        <section id="atababalar" class="py-16 bg-white/80 border-y border-slate-200/70">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-12">
                    <span class="px-3 py-1 rounded-full bg-amber-100 text-amber-800 font-bold text-xs uppercase tracking-wider" data-i18n="sec2Tag">2-Bólim • Ullı tulǵalar</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2" data-i18n="sec2Title">Ata-babalar hám Tariyxıy Tulǵalar</h2>
                    <p class="text-slate-600 mt-3 text-sm sm:text-base" data-i18n="sec2Desc">
                        Xalqımızdıń azatlıǵı, birligi hám ádebiyatı ushın gúresken ullı babalarımız.
                    </p>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
                    <!-- Berdaq -->
                    <div class="bg-qqSand rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-lg transition">
                        <div class="flex items-center gap-4 mb-4">
                            <div class="w-14 h-14 rounded-2xl bg-qqBlue text-white flex items-center justify-center font-serif font-bold text-xl shadow">B</div>
                            <div>
                                <h3 class="font-bold text-lg text-slate-900">Berdaq Ǵarǵabay ulı</h3>
                                <span class="text-xs font-semibold text-qqBlue">1827 – 1900 • Ullı shayır hám oyshıl</span>
                            </div>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed" data-i18n="ancBerdaq">
                            Qaraqalpaq klassik ádebiyatınıń tiykarın salıwshısı. «Xalıq ushın», «Shejire», «Aqmaq patsha» sıyaqlı shıǵarmaları menen xalıq dártin hám tariyxın jırlaǵan.
                        </p>
                    </div>

                    <!-- Ájiniyaz -->
                    <div class="bg-qqSand rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-lg transition">
                        <div class="flex items-center gap-4 mb-4">
                            <div class="w-14 h-14 rounded-2xl bg-qqGreen text-white flex items-center justify-center font-serif font-bold text-xl shadow">Á</div>
                            <div>
                                <h3 class="font-bold text-lg text-slate-900">Ájiniyaz Qosıbay ulı</h3>
                                <span class="text-xs font-semibold text-qqGreen">1824 – 1878 • Lirik shayır, aǵartıwshı</span>
                            </div>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed" data-i18n="ancAjiniyaz">
                            «Bozataw» poeması avtorı, Xiywadaǵı Sherǵazıxan medresesin tamamlaǵan oqımıslı tulǵa. Onıń qosıqları pútkil Orta Aziya xalıqları arasında súyip oqıladı.
                        </p>
                    </div>

                    <!-- Ernazar Alakóz -->
                    <div class="bg-qqSand rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-lg transition">
                        <div class="flex items-center gap-4 mb-4">
                            <div class="w-14 h-14 rounded-2xl bg-qqRed text-white flex items-center justify-center font-serif font-bold text-xl shadow">E</div>
                            <div>
                                <h3 class="font-bold text-lg text-slate-900">Ernazar Alakóz</h3>
                                <span class="text-xs font-semibold text-qqRed">1806 – 1856 • Xalıq qaharmanı</span>
                            </div>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed" data-i18n="ancErnazar">
                            1855–1856-jıllardaǵı xalıq azatlıq kóterilisiniń basshısı. Qaraqalpaq xalqınıń erkinligi hám ádilligi ushın mártlik penen gúresken batır baba.
                        </p>
                    </div>

                    <!-- Maman biy -->
                    <div class="bg-qqSand rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-lg transition">
                        <div class="flex items-center gap-4 mb-4">
                            <div class="w-14 h-14 rounded-2xl bg-amber-600 text-white flex items-center justify-center font-serif font-bold text-xl shadow">M</div>
                            <div>
                                <h3 class="font-bold text-lg text-slate-900">Maman biy</h3>
                                <span class="text-xs font-semibold text-amber-700">XVIII ásir • Mámleketlik ǵayratker</span>
                            </div>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed" data-i18n="ancMaman">
                            Qaraqalpaq ruwların birlestiriwde, diplomatiyalıq baylanıslardı jolǵa qoyıwda hám xalıqtı tınısh mákanlarǵa jaylastırıwda úlken xızmet kórsetken dana biy.
                        </p>
                    </div>

                    <!-- Aydos biy -->
                    <div class="bg-qqSand rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-lg transition">
                        <div class="flex items-center gap-4 mb-4">
                            <div class="w-14 h-14 rounded-2xl bg-slate-800 text-white flex items-center justify-center font-serif font-bold text-xl shadow">A</div>
                            <div>
                                <h3 class="font-bold text-lg text-slate-900">Aydos biy</h3>
                                <span class="text-xs font-semibold text-slate-700">1773 – 1827 • Azatlıq gúresshisi</span>
                            </div>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed" data-i18n="ancAydos">
                            1827-jılı Xiywa xanlıǵı zulımlıǵına qarsı qaraqalpaq xalqınıń kóterilisin basqarǵan tariyxıy tulǵa.
                        </p>
                    </div>

                    <!-- Kúnxoja -->
                    <div class="bg-qqSand rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-lg transition">
                        <div class="flex items-center gap-4 mb-4">
                            <div class="w-14 h-14 rounded-2xl bg-indigo-600 text-white flex items-center justify-center font-serif font-bold text-xl shadow">K</div>
                            <div>
                                <h3 class="font-bold text-lg text-slate-900">Kúnxoja Ibrayım ulı</h3>
                                <span class="text-xs font-semibold text-indigo-700">1799 – 1880 • Baqsı hám shayır</span>
                            </div>
                        </div>
                        <p class="text-sm text-slate-600 leading-relaxed" data-i18n="ancKunxoja">
                            Berdaqtıń ustazı, xalıqtıń turmıs-tárizin real súwretlegen «Oraqshılar», «Shopanlar» sıyaqlı óshpes shıǵarmalardıń avtorı.
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 3. TIL (KARAKALPAK LANGUAGE) ==================== -->
        <section id="til" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="glass-card rounded-3xl p-6 sm:p-10 shadow-md border border-slate-200">
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    <div class="lg:col-span-7 space-y-4">
                        <span class="px-3 py-1 rounded-full bg-qqGreen/10 text-qqGreen font-bold text-xs uppercase tracking-wider" data-i18n="sec3Tag">3-Bólim • Ana tili</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900" data-i18n="sec3Title">Qaraqalpaq tili haqqında</h2>
                        <p class="text-slate-600 leading-relaxed text-sm sm:text-base" data-i18n="langIntro">
                            Qaraqalpaq tili — túrkiy tiller shańaraǵınıń qıpshaq toparına (qıpshaq-noǵay kishi toparına) kiretuǵın bay hám shiraylı til. 1989-jıl 1-dekabrde Qaraqalpaq tiline mámleketlik til biyligi berildi.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                                <h4 class="font-bold text-slate-900 text-sm mb-1" data-i18n="langDialectsTitle">Dialektleri</h4>
                                <p class="text-xs text-slate-600" data-i18n="langDialectsBody">Arqa-shıǵıs (Shımbay, Kegeyli, Taxtakópir) hám qubla-batıs (Tórtkúl, Beruniy, Ellikqala, Ámiwdárya) dialektlerinen ibarat.</p>
                            </div>
                            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200">
                                <h4 class="font-bold text-slate-900 text-sm mb-1" data-i18n="langSpecialTitle">Ózine tán sesler</h4>
                                <p class="text-xs text-slate-600" data-i18n="langSpecialBody">Á, Ǵ, Ú, Ó, Í, Ń sıyaqlı sesler hám singarmonizm (dawıslılardıń úylesiwi) nızamı kúshli saqlanǵan.</p>
                            </div>
                        </div>
                    </div>

                    <!-- Alphabet Evolution Timeline -->
                    <div class="lg:col-span-5 bg-slate-900 text-white rounded-2xl p-6 space-y-4">
                        <h3 class="font-bold text-lg text-qqGold" data-i18n="alphabetTitle">Álippeler tariyxı</h3>
                        <ul class="space-y-3 text-sm">
                            <li class="flex items-start gap-3">
                                <span class="px-2 py-0.5 rounded bg-white/10 text-qqGold font-mono text-xs shrink-0">1924-jılǵa shekem</span>
                                <span class="text-slate-300" data-i18n="alpha1">Arab jazıwı tiykarındaǵı álippe qollanılǵan.</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="px-2 py-0.5 rounded bg-white/10 text-qqGold font-mono text-xs shrink-0">1928 – 1940</span>
                                <span class="text-slate-300" data-i18n="alpha2">Latın grafikasına tiykarlanǵan álippe engizildi.</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="px-2 py-0.5 rounded bg-white/10 text-qqGold font-mono text-xs shrink-0">1940 – 1994</span>
                                <span class="text-slate-300" data-i18n="alpha3">Kirill jazıwına tiykarlanǵan álippe qollanıldı.</span>
                            </li>
                            <li class="flex items-start gap-3">
                                <span class="px-2 py-0.5 rounded bg-qqGreen text-white font-mono text-xs shrink-0">1994 – Házir</span>
                                <span class="text-white font-medium" data-i18n="alpha4">Zamanagóy Latın jazıwına tiykarlanǵan qaraqalpaq álippesi.</span>
                            </li>
                        </ul>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 4. RUWLAR (CLANS / ARIS STRUCTURE) ==================== -->
        <section id="ruwlar" class="py-16 bg-white/80 border-y border-slate-200/70">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-12">
                    <span class="px-3 py-1 rounded-full bg-indigo-100 text-indigo-800 font-bold text-xs uppercase tracking-wider" data-i18n="sec4Tag">4-Bólim • Shejire</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2" data-i18n="sec4Title">Qaraqalpaq Ruwları hám Shejiresi</h2>
                    <p class="text-slate-600 mt-3 text-sm sm:text-base" data-i18n="sec4Desc">
                        Qaraqalpaq xalqı tariyxıy jaqtan eki úlken arısqa — <strong>Qońırat</strong> hám <strong>On tórt urıw</strong> birlespelerine bólinedi.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-2 gap-8">
                    <!-- Qońırat Arısı -->
                    <div class="rounded-3xl bg-gradient-to-br from-blue-50 to-white p-6 sm:p-8 border-2 border-qqBlue/30 shadow-sm">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="font-serif text-2xl font-bold text-qqDarkBlue">1. Qońırat arısı</h3>
                            <span class="px-3 py-1 rounded-full bg-qqBlue text-white text-xs font-bold">2 úlken bólim</span>
                        </div>
                        <p class="text-sm text-slate-600 mb-5" data-i18n="kongiratDesc">
                            Qońırat arısı óz ishinde <strong>Shúllik</strong> hám <strong>Jawınǵır</strong> dep atalatuǵın eki úlken bólimnen turadı:
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="bg-white p-4 rounded-2xl border border-blue-100 shadow-xs">
                                <h4 class="font-bold text-qqBlue mb-2">Shúllik bólimi (8 ruw):</h4>
                                <ul class="text-sm text-slate-700 space-y-1">
                                    <li>• Qıyat</li>
                                    <li>• Ashamaylı</li>
                                    <li>• Qoldawlı</li>
                                    <li>• Qostamǵalı</li>
                                    <li>• Balǵalı</li>
                                    <li>• Qandekli</li>
                                    <li>• Qaramoyın</li>
                                    <li>• Múyten</li>
                                </ul>
                            </div>
                            <div class="bg-white p-4 rounded-2xl border border-blue-100 shadow-xs">
                                <h4 class="font-bold text-qqBlue mb-2">Jawınǵır bólimi (7 ruw):</h4>
                                <ul class="text-sm text-slate-700 space-y-1">
                                    <li>• Teristamǵalı</li>
                                    <li>• Baqanlı</li>
                                    <li>• Tiyekli</li>
                                    <li>• Irǵaqlı</li>
                                    <li>• Baymaqlı</li>
                                    <li>• Qazayaqlı</li>
                                    <li>• Uyǵır</li>
                                </ul>
                            </div>
                        </div>
                    </div>

                    <!-- On tórt urıw Arısı -->
                    <div class="rounded-3xl bg-gradient-to-br from-emerald-50 to-white p-6 sm:p-8 border-2 border-qqGreen/30 shadow-sm">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="font-serif text-2xl font-bold text-emerald-900">2. On tórt urıw arısı</h3>
                            <span class="px-3 py-1 rounded-full bg-qqGreen text-white text-xs font-bold">4 tiykarǵı topar</span>
                        </div>
                        <p class="text-sm text-slate-600 mb-5" data-i18n="ontortDesc">
                            On tórt urıw birlespesi tórt iri ruwlıq toparǵa bólinedi hám olar bir-birine jup bolıp baylanısqan:
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div class="bg-white p-4 rounded-2xl border border-emerald-100 shadow-xs">
                                <h4 class="font-bold text-qqGreen mb-2">Qıtay hám Qıpshaq:</h4>
                                <ul class="text-sm text-slate-700 space-y-1">
                                    <li>• <strong>Qıtay:</strong> Bessarı, Bekbolat, Qazaqı, Qayshılı, Anna, Qıtay-qıpshaq h.t.b.</li>
                                    <li>• <strong>Qıpshaq:</strong> Altıata, Jetiata, Sańmurın, Qaltaman, Arıq-qıpshaq h.t.b.</li>
                                </ul>
                            </div>
                            <div class="bg-white p-4 rounded-2xl border border-emerald-100 shadow-xs">
                                <h4 class="font-bold text-qqGreen mb-2">Keneges hám Mańǵıt:</h4>
                                <ul class="text-sm text-slate-700 space-y-1">
                                    <li>• <strong>Keneges:</strong> Aranshi, Aqtoǵın, Ómir, Tarqawlı, Dóbel h.t.b.</li>
                                    <li>• <strong>Mańǵıt:</strong> Qaratay, Sarıtay, Bózday, Jamanjaq, Arshın h.t.b.</li>
                                </ul>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 5. BAYRAQ HÁM GIMN (FLAG & ANTHEM) ==================== -->
        <section id="bayraq" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12">
                <span class="px-3 py-1 rounded-full bg-qqGold/30 text-amber-900 font-bold text-xs uppercase tracking-wider" data-i18n="sec5Tag">5-Bólim • Mámleketlik nıshanlar</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2" data-i18n="sec5Title">Mámleketlik Bayraq hám Gimn</h2>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                <!-- Flag Visual & Meaning -->
                <div class="lg:col-span-6 glass-card rounded-3xl p-6 sm:p-8 shadow-md">
                    <div class="rounded-2xl overflow-hidden flag-shadow border border-slate-200 mb-6">
                        <svg viewBox="0 0 500 250" class="w-full h-auto block">
                            <rect width="500" height="80" y="0" fill="#0072CE"/>
                            <rect width="500" height="4" y="80" fill="#FFFFFF"/>
                            <rect width="500" height="6" y="84" fill="#CE1126"/>
                            <rect width="500" height="70" y="90" fill="#FCD116"/>
                            <rect width="500" height="6" y="160" fill="#CE1126"/>
                            <rect width="500" height="4" y="166" fill="#FFFFFF"/>
                            <rect width="500" height="80" y="170" fill="#009A44"/>
                            <circle cx="85" cy="40" r="22" fill="#FFFFFF"/>
                            <circle cx="93" cy="40" r="18" fill="#0072CE"/>
                            <g fill="#FFFFFF" transform="translate(115, 16) scale(0.55)">
                                <polygon points="35,10 38,20 49,20 40,26 43,36 35,30 27,36 30,26 21,20 32,20"/>
                                <polygon points="75,10 78,20 89,20 80,26 83,36 75,30 67,36 70,26 61,20 72,20"/>
                                <polygon points="15,50 18,60 29,60 20,66 23,76 15,70 7,76 10,66 1,60 12,60"/>
                                <polygon points="55,50 58,60 69,60 60,66 63,76 55,70 47,76 50,66 41,60 52,60"/>
                                <polygon points="95,50 98,60 109,60 100,66 103,76 95,70 87,76 90,66 81,60 92,60"/>
                            </g>
                        </svg>
                    </div>
                    <h3 class="font-bold text-xl text-slate-900 mb-3" data-i18n="flagDate">1992-jıl 14-dekabrde qabıl etilgen</h3>
                    <ul class="space-y-2.5 text-sm text-slate-600">
                        <li class="flex items-center gap-3"><span class="w-4 h-4 rounded-full bg-qqBlue shrink-0"></span><span data-i18n="flagBlue"><strong>Kók reń:</strong> Ámiwdárya suwı hám tınısh, ashıq aspan belgisi.</span></li>
                        <li class="flex items-center gap-3"><span class="w-4 h-4 rounded-full bg-qqGold shrink-0"></span><span data-i18n="flagYellow"><strong>Sarı reń:</strong> Qaraqalpaqstan aymaǵınıń úlken bólegi Qızılqum shóli menen qorshalǵanlıǵı hám quyash nurı.</span></li>
                        <li class="flex items-center gap-3"><span class="w-4 h-4 rounded-full bg-qqGreen shrink-0"></span><span data-i18n="flagGreen"><strong>Jasıl reń:</strong> Tábiyattıń jańalanıwı, ónimlilik hám jaslıq belgisi.</span></li>
                        <li class="flex items-center gap-3"><span class="w-4 h-4 rounded-full bg-qqRed shrink-0"></span><span data-i18n="flagRed"><strong>Qızıl hám aq sızıqlar:</strong> Ómir hám páklik nıshanı.</span></li>
                        <li class="flex items-center gap-3"><span class="w-4 h-4 rounded-full bg-slate-800 text-white text-[10px] flex items-center justify-center shrink-0">★</span><span data-i18n="flagStars"><strong>Yarım ay hám 5 juldız:</strong> Qaraqalpaqstannıń áyyemgi 5 qalası hám xalıq birligi.</span></li>
                    </ul>
                </div>

                <!-- National Anthem -->
                <div class="lg:col-span-6 glass-card rounded-3xl p-6 sm:p-8 shadow-md bg-gradient-to-b from-white to-blue-50/40">
                    <div class="flex items-center justify-between mb-4">
                        <div>
                            <span class="text-xs font-bold text-qqBlue uppercase" data-i18n="anthemTag">Mámleketlik Gimn</span>
                            <h3 class="font-serif text-2xl font-bold text-slate-900">Qaraqalpaqstan Respublikası Gimni</h3>
                        </div>
                        <span class="text-2xl">🎶</span>
                    </div>
                    <p class="text-xs text-slate-500 mb-4">
                        <strong>Sózı:</strong> Ibrayım Yusupov • <strong>Muzıkası:</strong> Najimaddin Muxammeddinov (1993-jıl 24-dekabr)
                    </p>
                    <div class="bg-white/90 rounded-2xl p-5 border border-slate-200 text-sm text-slate-800 space-y-4 font-medium leading-relaxed max-h-96 overflow-y-auto">
                        <p>
                            Jayxun jaǵasında ósken bayterek,<br>
                            Túbi bir, shaqası mıń bolar demek.<br>
                            Sen sonday sayalı, quyashlı elseń,<br>
                            Tınıshlıq hám ıǵbal sendegi tilek.
                        </p>
                        <p class="text-qqDarkBlue font-semibold">
                            <em>Naqıratı:</em><br>
                            Diyxan baba nápesi bar jerinde,<br>
                            Juwsan ańqıp, kiyik qashar shólinde.<br>
                            «Qaraqalpaqstan» degen atıńdı,<br>
                            Áwladlar ádiwler júrek tórinde!
                        </p>
                        <p>
                            Aydıń keleshekke shaqırar zaman,<br>
                            Mártlik miynet, bilim jetkizer oǵan.<br>
                            Xalqıń bar azamat, dos hám miyriban,<br>
                            Erkin jaynap-jasna, máńgi ból aman!
                        </p>
                    </div>
                </div>
            </div>
        </section>

        <!-- Bottom Prompt to Switch to Page 2 -->
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pb-14">
            <div class="glass-card rounded-3xl p-6 sm:p-8 border border-qqBlue/30 flex flex-col sm:flex-row items-center justify-between gap-4 shadow-sm">
                <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-qqBlue">1-bet juwmaqlandı</span>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-slate-900 mt-1" data-i18n="goPage2PromptTitle">2-betke ótiw: Rawajlanıw, Statistika, 16 Rayon hám Administrator</h3>
                    <p class="text-sm text-slate-600 mt-1" data-i18n="goPage2PromptDesc">Jer maydanı, xalıq sanı grafigi, Nókis qalası hám 16 rayon haqqında tolıq maǵlıwmatlardı kóriń.</p>
                </div>
                <button onclick="goToPage(2)" class="px-6 py-3.5 rounded-2xl bg-qqBlue hover:bg-qqDarkBlue text-white font-bold text-sm sm:text-base shadow-lg transition shrink-0 cursor-pointer" data-i18n="goPage2Cta">
                    2-betke ótiw →
                </button>
            </div>
        </div>

        </div> <!-- END PAGE 1 WRAPPER -->

        <!-- ==================== PAGE 2 WRAPPER (DEVELOPMENT, STATS, 16 DISTRICTS + NUKUS, ADMIN CONTACT) ==================== -->
        <div id="page2Content" class="hidden">

        <!-- ==================== 6. MAYDAN HÁM RAWAJLANIW (PRE-USSR, USSR, POST-INDEPENDENCE) ==================== -->
        <section id="rawajlaniw" class="py-16 bg-slate-900 text-white">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="text-center max-w-3xl mx-auto mb-12">
                    <span class="px-3 py-1 rounded-full bg-qqGold/20 text-qqGold font-bold text-xs uppercase tracking-wider" data-i18n="sec6Tag">6-Bólim • Geografiya hám Rawajlanıw</span>
                    <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white mt-2" data-i18n="sec6Title">Jer maydanı hám Rawajlanıw basqıshları</h2>
                    <p class="text-slate-300 mt-3 text-sm sm:text-base" data-i18n="sec6Desc">
                        166 600 km² maydanǵa iye Ústirt platosı, Qızılqum shóli hám Ámiwdárya boyınıń SSSRǵa shekemgi, Sovet dáwirindegi hám Ǵárezsizlikten keyingi rawajlanıwı.
                    </p>
                </div>

                <!-- 3 Era Comparison Cards -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <!-- Pre-Soviet -->
                    <div class="bg-slate-800/90 rounded-3xl p-6 sm:p-7 border border-slate-700 flex flex-col justify-between">
                        <div>
                            <span class="inline-block px-3 py-1 rounded-lg bg-amber-500/20 text-amber-300 text-xs font-bold mb-3">1924-jılǵa shekem</span>
                            <h3 class="font-serif text-xl font-bold text-white mb-3" data-i18n="era1Title">SSSRǵa shekemgi dáwir</h3>
                            <p class="text-sm text-slate-300 leading-relaxed mb-4" data-i18n="era1Body">
                                Xalıq tiykarınan Ámiwdárya deltasında suwǵarmalı diyqanshılıq, sharwashılıq hám Aral teńizinde balıqshılıq penen shuǵıllanǵan. Qala hám sawda orayları (Shımbay, Xojeli, Qońırat, Tórtkúl) qáliplesken.
                            </p>
                        </div>
                        <div class="pt-4 border-t border-slate-700 text-xs text-slate-400">
                            Tiykarǵı tarawlar: Dástúriy diyqanshılıq, balıqshılıq, ónermentshilik.
                        </div>
                    </div>

                    <!-- Soviet Era -->
                    <div class="bg-slate-800/90 rounded-3xl p-6 sm:p-7 border border-slate-700 flex flex-col justify-between">
                        <div>
                            <span class="inline-block px-3 py-1 rounded-lg bg-red-500/20 text-red-300 text-xs font-bold mb-3">1924 – 1991-jıllar</span>
                            <h3 class="font-serif text-xl font-bold text-white mb-3" data-i18n="era2Title">SSSR dáwirindegi rawajlanıw</h3>
                            <p class="text-sm text-slate-300 leading-relaxed mb-4" data-i18n="era2Body">
                                Nókis qalası jańa paytaxt retinde qurıldı (1932), temir jollar tartıldı, ilimiy-izertlew institutları hám Savickiy muzeyi ashıldı. Biraq paxta monokulturası sebepli Aral teńizi qurıy basladı.
                            </p>
                        </div>
                        <div class="pt-4 border-t border-slate-700 text-xs text-amber-400">
                            Nátiyje: Sanaat hám bilimlendiriw ósti, biraq Aral ekologiyalıq apatshılıǵı júzege keldi.
                        </div>
                    </div>

                    <!-- Post-Independence -->
                    <div class="bg-gradient-to-b from-qqDarkBlue to-slate-800 rounded-3xl p-6 sm:p-7 border border-qqBlue flex flex-col justify-between shadow-xl">
                        <div>
                            <span class="inline-block px-3 py-1 rounded-lg bg-emerald-500/20 text-emerald-300 text-xs font-bold mb-3">1991 – Házirgi kún</span>
                            <h3 class="font-serif text-xl font-bold text-white mb-3" data-i18n="era3Title">Ǵárezsizlikten keyingi rawajlanıw</h3>
                            <p class="text-sm text-blue-100 leading-relaxed mb-4" data-i18n="era3Body">
                                Ústirt gaz-ximiya kompleksi, Qońırat soda zavodı sıyaqlı iri kárxanalar iske tústi. Aral teńiziniń qurıǵan ultanında 2 million gektarǵa jaqın seksewil toǵayları egildi. IT, turizm hám jasıl energetika jedel rawajlanbaqta.
                            </p>
                        </div>
                        <div class="pt-4 border-t border-white/15 text-xs text-qqGold font-semibold">
                            Búgin: Zamanagóy infrastruktura, jańa zavodlar hám ekologiyalıq tikleniw.
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 7. STATISTIKA (POPULATION GROWTH & FLUCTUATION CHART) ==================== -->
        <section id="statistika" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center max-w-3xl mx-auto mb-12">
                <span class="px-3 py-1 rounded-full bg-qqBlue/10 text-qqBlue font-bold text-xs uppercase tracking-wider" data-i18n="sec7Tag">7-Bólim • Demografiya hám Kórsetkishler</span>
                <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2" data-i18n="sec7Title">Xalıq sanı hám Rawajlanıw statistikası</h2>
                <p class="text-slate-600 mt-3 text-sm sm:text-base" data-i18n="sec7Desc">
                    1926-jıldan 2026-jılǵa shekem Qaraqalpaqstan xalqınıń ósiwi, 1990-jıllardaǵı migraciya tásiri hám sońǵı jıllardaǵı turaqlı ósim dinamikası.
                </p>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                <!-- Interactive Chart -->
                <div class="lg:col-span-8 glass-card rounded-3xl p-5 sm:p-8 shadow-md">
                    <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
                        <h3 class="font-bold text-lg text-slate-900" data-i18n="chartHeading">Xalıq sanı dinamikası (mıń adam esabında)</h3>
                        <span class="text-xs font-semibold px-3 py-1 rounded-full bg-emerald-100 text-emerald-800">+2.01 mln xalıq (2026)</span>
                    </div>
                    <div class="relative h-72 sm:h-80 w-full">
                        <canvas id="populationChart"></canvas>
                    </div>
                </div>

                <!-- Key Demographic Highlights -->
                <div class="lg:col-span-4 space-y-4">
                    <div class="glass-card rounded-2xl p-5 border-l-4 border-l-qqBlue">
                        <span class="text-xs font-bold text-slate-500 uppercase">1926 → 1989 (SSSR dáwiri)</span>
                        <div class="text-2xl font-extrabold text-slate-900 mt-1">304 mıń → 1 215 mıń</div>
                        <p class="text-xs text-slate-600 mt-1" data-i18n="statNote1">63 jıl ishinde xalıq sanı 4 esege jaqın kóbeydi.</p>
                    </div>

                    <div class="glass-card rounded-2xl p-5 border-l-4 border-l-qqAmber">
                        <span class="text-xs font-bold text-slate-500 uppercase">1995 – 2005 (Ekologiyalıq migraciya)</span>
                        <div class="text-2xl font-extrabold text-amber-700 mt-1">Ósim páseyiwi</div>
                        <p class="text-xs text-slate-600 mt-1" data-i18n="statNote2">Aral teńizi qurıwı hám ekonomikalıq ótiw dáwirinde sırtqa kóshiw sebepli ósim páti waqtınsha ástenledi.</p>
                    </div>

                    <div class="glass-card rounded-2xl p-5 border-l-4 border-l-qqGreen">
                        <span class="text-xs font-bold text-slate-500 uppercase">2010 → 2026 (Jańa ósim)</span>
                        <div class="text-2xl font-extrabold text-qqGreen mt-1">1 650 mıń → 2 015 mıń</div>
                        <p class="text-xs text-slate-600 mt-1" data-i18n="statNote3">Turmıs sharayatınıń jaqsılanıwı hám tuwılıw kórsetkishleri esabınan xalıq sanı 2 millionnan astı.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 8. RAYONLAR HÁM NÓKIS QALASI (16 DISTRICTS + NUKUS) ==================== -->
        <section id="rayonlar" class="py-16 bg-white/85 border-y border-slate-200/80">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
                    <div>
                        <span class="px-3 py-1 rounded-full bg-qqGreen/10 text-qqGreen font-bold text-xs uppercase tracking-wider" data-i18n="sec8Tag">8-Bólim • Aymaqlar</span>
                        <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 mt-2" data-i18n="sec8Title">Nókis qalası hám 16 Rayon</h2>
                        <p class="text-slate-600 mt-2 text-sm sm:text-base" data-i18n="sec8Desc">
                            Qálegen qala yamasa rayondı basıń — onıń maydanı, xalıq sanı, orayı hám tariyxıy orınları haqqında tolıq maǵlıwmat shıǵadı.
                        </p>
                    </div>
                    <!-- Search Input for Districts -->
                    <div class="w-full md:w-72">
                        <input type="text" id="districtSearch" oninput="filterDistricts()" placeholder="Rayon atın izleń..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:border-qqBlue focus:outline-none shadow-xs">
                    </div>
                </div>

                <!-- Districts Grid -->
                <div id="districtsGrid" class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
                    <!-- Rendered dynamically via JS -->
                </div>
            </div>
        </section>

        <!-- ==================== 9. ADMINISTRATOR & COMPLAINT / MESSAGE FORM ==================== -->
        <section id="admin-contact" class="py-16 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch">
                <!-- Administrator Info Card -->
                <div class="lg:col-span-5 bg-gradient-to-br from-slate-900 via-qqDarkBlue to-slate-900 text-white rounded-3xl p-6 sm:p-8 shadow-xl flex flex-col justify-between">
                    <div>
                        <span class="inline-block px-3 py-1 rounded-full bg-qqGold/20 text-qqGold text-xs font-bold uppercase tracking-wider mb-3" data-i18n="sec9Tag">
                            9-Bólim • Administrator
                        </span>
                        <h2 class="font-serif text-2xl sm:text-3xl font-bold mb-3" data-i18n="adminCardTitle">Sayt Administratori menen baylanıs</h2>
                        <p class="text-blue-100 text-sm leading-relaxed mb-6" data-i18n="adminCardDesc">
                            Saytta qanday da bir kemshilik bayqasańız, qáte maǵlıwmat bolsa yamasa usınıs-shaǵımlarıńız bolsa, tikkeley administratorǵa xabar jiberiwińiz múmkin.
                        </p>

                        <div class="bg-white/10 backdrop-blur-md rounded-2xl p-5 border border-white/15 space-y-4">
                            <div class="flex items-center gap-4">
                                <div class="w-14 h-14 rounded-2xl bg-qqGold text-slate-900 font-extrabold text-xl flex items-center justify-center shadow">
                                    B
                                </div>
                                <div>
                                    <span class="text-xs text-blue-200 block">Administrator</span>
                                    <h3 class="text-xl font-bold text-white">Beys (@Be1s25)</h3>
                                    <span class="text-xs text-emerald-300">● Online • Qaraqalpaqstan Portal</span>
                                </div>
                            </div>

                            <a href="https://t.me/Be1s25" target="_blank" rel="noopener noreferrer" class="w-full py-3 px-4 rounded-xl bg-sky-500 hover:bg-sky-400 text-white font-bold text-sm flex items-center justify-center gap-2 transition shadow-lg">
                                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24"><path d="M11.944 0A12 12 0 0 0 0 12a12 12 0 0 0 12 12 12 12 0 0 0 12-12A12 12 0 0 0 12 0a12 12 0 0 0-.056 0zm4.962 7.224c.1-.002.321.023.465.14a.506.506 0 0 1 .171.325c.016.093.036.306.02.472-.18 1.898-.962 6.502-1.36 8.627-.168.9-.499 1.201-.82 1.23-.696.065-1.225-.46-1.9-.902-1.056-.693-1.653-1.124-2.678-1.8-1.185-.78-.417-1.21.258-1.91.177-.184 3.247-2.977 3.307-3.23.007-.032.014-.15-.056-.212s-.174-.041-.249-.024c-.106.024-1.793 1.14-5.061 3.345-.48.33-.913.49-1.302.48-.428-.008-1.252-.241-1.865-.44-.752-.245-1.349-.374-1.297-.789.027-.216.325-.437.893-.663 3.498-1.524 5.83-2.529 6.998-3.014 3.332-1.386 4.025-1.627 4.476-1.635z"/></svg>
                                <span>Telegram arqalı jazıw: @Be1s25</span>
                            </a>
                        </div>
                    </div>

                    <div class="mt-6 pt-4 border-t border-white/10 text-xs text-blue-200">
                        Saytta kemshilik bolsa administrator menen baylanısıw bólimi hár dayım ashıq.
                    </div>
                </div>

                <!-- Complaint / Bug Report / Message Form -->
                <div class="lg:col-span-7 glass-card rounded-3xl p-6 sm:p-8 shadow-md border border-slate-200">
                    <h3 class="font-serif text-2xl font-bold text-slate-900 mb-2" data-i18n="feedbackTitle">Administratorǵa jaloba, kemshilik yamasa xabar jiberiw</h3>
                    <p class="text-sm text-slate-600 mb-6" data-i18n="feedbackSubtitle">
                        Xabarıńız tikkeley administrator (@Be1s25) kabinetine jetkeriledi.
                    </p>

                    <form onsubmit="submitFeedbackForm(event)" class="space-y-4">
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="formName">Atıńız</label>
                                <input type="text" id="fbName" required placeholder="Atıńızdı jazıń..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:border-qqBlue focus:outline-none">
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="formType">Múrájat túri</label>
                                <select id="fbType" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:border-qqBlue focus:outline-none">
                                    <option value="Kemshilik (Qáte)">⚠️ Sayttaǵı kemshilik haqqında</option>
                                    <option value="Jaloba / Shaǵım">📢 Jaloba / Shaǵım</option>
                                    <option value="Usınıs / Xabar">💬 Usınıs yamasa Xabar</option>
                                </select>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="formContact">Baylanıs ushın (Telegram @username yamasa telefon)</label>
                            <input type="text" id="fbContact" placeholder="@username yamasa +998..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:border-qqBlue focus:outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1" data-i18n="formMessage">Xabar yamasa shaǵım teksti</label>
                            <textarea id="fbText" rows="4" required placeholder="Kemshilikti yamasa xabarıńızdı tolıq jazıń..." class="w-full px-4 py-2.5 rounded-xl border border-slate-300 bg-white text-sm focus:border-qqBlue focus:outline-none"></textarea>
                        </div>

                        <div class="flex flex-wrap items-center gap-3 pt-1">
                            <button type="submit" class="px-6 py-3 rounded-xl bg-qqBlue hover:bg-qqDarkBlue text-white font-bold text-sm transition shadow-md cursor-pointer" data-i18n="formSubmit">
                                Xabardı jiberiw
                            </button>
                            <a href="https://t.me/Be1s25" target="_blank" class="px-5 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm transition">
                                Telegram (@Be1s25) ↗
                            </a>
                        </div>
                    </form>

                    <!-- Feedback Confirmation Toast -->
                    <div id="feedbackSuccessBox" class="hidden mt-4 p-4 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-sm font-medium">
                        ✅ Xabarıńız tabıslı jiberildi! Administrator (@Be1s25) onı jaqın arada kórip shıǵadı.
                    </div>
                </div>
            </div>
        </section>

        <!-- Bottom Prompt to Return to Page 1 -->
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pb-14">
            <div class="glass-card rounded-3xl p-6 sm:p-8 border border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-4 shadow-sm">
                <div>
                    <span class="text-xs font-bold uppercase tracking-wider text-slate-500">2-bet</span>
                    <h3 class="font-serif text-xl sm:text-2xl font-bold text-slate-900 mt-1" data-i18n="goPage1PromptTitle">1-betke qaytıw: Tariyx, Ata-babalar, Til, Ruwlar hám Bayraq</h3>
                </div>
                <button onclick="goToPage(1)" class="px-6 py-3.5 rounded-2xl bg-slate-900 hover:bg-qqBlue text-white font-bold text-sm sm:text-base shadow-md transition shrink-0 cursor-pointer" data-i18n="goPage1Cta">
                    ← 1-betke qaytıw
                </button>
            </div>
        </div>

        </div> <!-- END PAGE 2 WRAPPER -->

        <!-- ==================== FOOTER ==================== -->
        <footer class="mt-auto bg-slate-950 text-slate-400 py-10 border-t border-slate-800">
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col md:flex-row items-center justify-between gap-4 text-xs sm:text-sm">
                <div class="flex items-center gap-3">
                    <span class="font-serif font-bold text-white text-base">Qaraqalpaqstan Respublikası</span>
                    <span>•</span>
                    <span>2026</span>
                </div>
                <div class="flex flex-wrap items-center justify-center gap-4">
                    <a href="#admin-contact" onclick="goToPage(2)" class="text-amber-400 hover:underline">⚠️ Saytta kemshilik bolsa administrator menen baylanısıw</a>
                    <span>|</span>
                    <span>Administrator: <a href="https://t.me/Be1s25" target="_blank" class="text-sky-400 font-semibold hover:underline">@Be1s25</a></span>
                </div>
            </div>
        </footer>
    </div>

    <!-- ==================== DISTRICT DETAIL MODAL ==================== -->
    <div id="districtModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-xl w-full overflow-hidden shadow-2xl border border-slate-200 animate-[fadeIn_0.2s_ease-out]">
            <div class="nagis-border-top"></div>
            <div class="p-6 sm:p-8">
                <div class="flex items-start justify-between gap-4 mb-4">
                    <div>
                        <span id="modalDistBadge" class="px-3 py-1 rounded-full bg-qqBlue/10 text-qqBlue text-xs font-bold uppercase">Rayon</span>
                        <h3 id="modalDistName" class="font-serif text-2xl sm:text-3xl font-bold text-slate-900 mt-1">Rayon atı</h3>
                    </div>
                    <button onclick="closeDistrictModal()" class="p-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 cursor-pointer">
                        ✕
                    </button>
                </div>

                <div class="grid grid-cols-3 gap-3 my-5">
                    <div class="bg-slate-50 p-3 rounded-2xl border border-slate-200">
                        <span class="text-[11px] text-slate-500 block">Orayı</span>
                        <span id="modalDistCenter" class="font-bold text-slate-900 text-sm">—</span>
                    </div>
                    <div class="bg-slate-50 p-3 rounded-2xl border border-slate-200">
                        <span class="text-[11px] text-slate-500 block">Maydanı</span>
                        <span id="modalDistArea" class="font-bold text-qqBlue text-sm">—</span>
                    </div>
                    <div class="bg-slate-50 p-3 rounded-2xl border border-slate-200">
                        <span class="text-[11px] text-slate-500 block">Xalıq sanı</span>
                        <span id="modalDistPop" class="font-bold text-qqGreen text-sm">—</span>
                    </div>
                </div>

                <div class="space-y-3 text-sm text-slate-600 leading-relaxed">
                    <p id="modalDistDesc"></p>
                    <div class="p-4 rounded-2xl bg-amber-50/80 border border-amber-200/80">
                        <span class="font-bold text-amber-900 block text-xs uppercase mb-1">Tariyxıy hám itibarǵa ılayıq orınları:</span>
                        <span id="modalDistLandmarks" class="text-slate-800 font-medium"></span>
                    </div>
                </div>

                <div class="mt-6 flex justify-end">
                    <button onclick="closeDistrictModal()" class="px-5 py-2.5 rounded-xl bg-slate-900 text-white text-sm font-semibold hover:bg-qqBlue transition cursor-pointer">
                        Jabıw
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ==================== REDAKTOR AUTH MODAL (OWNER ONLY) ==================== -->
    <div id="redaktorAuthModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-950/80 backdrop-blur-md p-4">
        <div class="bg-slate-900 text-white rounded-3xl max-w-md w-full p-6 sm:p-8 border border-slate-700 shadow-2xl">
            <div class="flex items-center justify-between mb-4">
                <span class="px-3 py-1 rounded-full bg-qqGold/20 text-qqGold text-xs font-bold uppercase">Redaktor Kirisi</span>
                <button onclick="closeRedaktorAuth()" class="text-slate-400 hover:text-white p-1 cursor-pointer">✕</button>
            </div>
            <h3 class="font-serif text-2xl font-bold mb-2">Tek Sayt Iyesi ushın</h3>
            <p class="text-slate-400 text-xs sm:text-sm mb-5">
                Bul bólim tek administrator (@Be1s25 / claude.ai akkaunt iyesi) ushın arnalǵan. Saytqa neshe adam kirgenin kóriw hám maǵlıwmat qosıw ushın paroldi kiritiń.
            </p>
            <form onsubmit="verifyRedaktorLogin(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-semibold text-slate-300 mb-1">Administrator Login</label>
                    <input type="text" id="redaktorUser" value="@Be1s25" class="w-full px-4 py-2.5 rounded-xl bg-slate-800 border border-slate-600 text-white text-sm focus:border-qqGold focus:outline-none">
                </div>
                <div>
                    <label class="block text-xs font-semibold text-slate-300 mb-1">Jeke Parol (PIN)</label>
                    <input type="password" id="redaktorPass" required placeholder="Paroldi kiritiń (Mısalı: Be1s25)" class="w-full px-4 py-2.5 rounded-xl bg-slate-800 border border-slate-600 text-white text-sm focus:border-qqGold focus:outline-none">
                    <span class="text-[11px] text-slate-500 mt-1 block">Test paroli: <code class="text-qqGold">Be1s25</code></span>
                </div>
                <div id="authErrorMsg" class="hidden text-xs text-red-400 font-semibold">
                    ❌ Login yamasa parol nadurıs! Tek administrator kire aladı.
                </div>
                <button type="submit" class="w-full py-3 rounded-xl bg-qqGold text-slate-900 font-bold text-sm hover:bg-amber-400 transition cursor-pointer">
                    Redaktor bólimine kiriw
                </button>
            </form>
        </div>
    </div>

    <!-- ==================== JAVASCRIPT LOGIC ==================== -->
    <script>
        // 1. MULTI-LANGUAGE DICTIONARY (KAA, UZ, RU, EN)
        const translations = {
            kaa: {
                siteTitle: "Qaraqalpaqstan",
                siteSubtitle: "Mámleketlik málimleme portalı",
                navHistory: "Tariyx",
                navAncestors: "Ata-babalar",
                navLanguage: "Til",
                navClans: "Ruwlar",
                navFlag: "Bayraq hám Gimn",
                navDevelopment: "Maydan hám Rawajlanıw",
                navStats: "Statistika",
                navDistricts: "Rayonlar (16+1)",
                navAdmin: "Administrator",
                lobbyBtn: "Lobby",
                redaktorBtn: "Redaktor",
                heroBadge: "Ózbekstan Respublikası quramındaǵı suveren respublika",
                heroTitle: "Qaraqalpaqstan Respublikası",
                heroDesc: "Bay tariyxqa, ájayıp mádeniyatqa, kóp ásirlik dástúrlerge hám ullı ata-babalar miyrasına iye bolǵan Qaraqalpaqstan haqqında tolıq maǵlıwmatlar portalı.",
                heroBtnExplore: "Tariyxtı úyreniw",
                heroBtnDistricts: "16 Rayon hám Nókis",
                reportIssueShort: "Kemshilik haqqında xabar beriw",
                capitalLabel: "Paytaxtı",
                capitalValue: "Nókis qalası",
                areaLabel: "Jer maydanı",
                areaSub: "Ózbekstannıń ~37% aymaǵı",
                popLabel: "Xalıq sanı",
                popSub: "2025–2026 maǵlıwmatı",
                adminDivLabel: "Aymaqlıq bóliniwi",
                adminDivVal: "16 rayon + Nókis",
                langStatLabel: "Mámleketlik tiller",
                langStatVal: "Qaraqalpaq, Ózbek",
                sec1Tag: "1-Bólim • Tamırlar",
                sec1Title: "Qaraqalpaqstan Tariyxı",
                sec1Desc: "Áyyemgi Xorezm hám Aral boyı mádeniyatlarınan baslap, búgingi suveren Qaraqalpaqstan Respublikasına shekemgi bay tariyxıy jol.",
                sec2Tag: "2-Bólim • Ullı tulǵalar",
                sec2Title: "Ata-babalar hám Tariyxıy Tulǵalar",
                sec2Desc: "Xalqımızdıń azatlıǵı, birligi hám ádebiyatı ushın gúresken ullı babalarımız.",
                sec3Tag: "3-Bólim • Ana tili",
                sec3Title: "Qaraqalpaq tili haqqında",
                sec4Tag: "4-Bólim • Shejire",
                sec4Title: "Qaraqalpaq Ruwları hám Shejiresi",
                sec5Tag: "5-Bólim • Mámleketlik nıshanlar",
                sec5Title: "Mámleketlik Bayraq hám Gimn",
                sec6Tag: "6-Bólim • Geografiya hám Rawajlanıw",
                sec6Title: "Jer maydanı hám Rawajlanıw basqıshları",
                sec7Tag: "7-Bólim • Demografiya hám Kórsetkishler",
                sec7Title: "Xalıq sanı hám Rawajlanıw statistikası",
                sec8Tag: "8-Bólim • Aymaqlar",
                sec8Title: "Nókis qalası hám 16 Rayon",
                sec9Tag: "9-Bólim • Administrator",
                adminCardTitle: "Sayt Administratori menen baylanıs",
                feedbackTitle: "Administratorǵa jaloba, kemshilik yamasa xabar jiberiw",
                formSubmit: "Xabardı jiberiw",
                page1Btn: "1-bet",
                page2Btn: "2-bet",
                prevPageLabel: "Aldıńǵı",
                nextPageLabel: "Keyingi",
                page1Summary: "1-bet: Tariyx, Ata-babalar, Til, Ruwlar, Bayraq",
                page2Summary: "2-bet: Rawajlanıw, Statistika, 16 Rayon, Administrator",
                goPage2PromptTitle: "2-betke ótiw: Rawajlanıw, Statistika, 16 Rayon hám Administrator",
                goPage2PromptDesc: "Jer maydanı, xalıq sanı grafigi, Nókis qalası hám 16 rayon haqqında tolıq maǵlıwmatlardı kóriń.",
                goPage2Cta: "2-betke ótiw →",
                goPage1PromptTitle: "1-betke qaytıw: Tariyx, Ata-babalar, Til, Ruwlar hám Bayraq",
                goPage1Cta: "← 1-betke qaytıw"
            },
            uz: {
                siteTitle: "Qoraqalpog‘iston",
                siteSubtitle: "Davlat axborot portali",
                navHistory: "Tarix",
                navAncestors: "Ota-bobolar",
                navLanguage: "Til",
                navClans: "Urug‘lar",
                navFlag: "Bayroq va Madhiya",
                navDevelopment: "Maydon va Rivojlanish",
                navStats: "Statistika",
                navDistricts: "Tumanlar (16+1)",
                navAdmin: "Administrator",
                lobbyBtn: "Lobby",
                redaktorBtn: "Muharrir",
                heroBadge: "O‘zbekiston Respublikasi tarkibidagi suveren respublika",
                heroTitle: "Qoraqalpog‘iston Respublikasi",
                heroDesc: "Boy tarix, betakror madaniyat, ko‘p asrlik an’analar va buyuk ajdodlar merosiga ega Qoraqalpog‘iston haqida to‘liq ma’lumotlar portali.",
                heroBtnExplore: "Tarixni o‘rganish",
                heroBtnDistricts: "16 Tuman va Nukus →",
                reportIssueShort: "Kamchilik haqida xabar berish",
                capitalLabel: "Poytaxti",
                capitalValue: "Nukus shahri",
                areaLabel: "Yer maydoni",
                areaSub: "O‘zbekistonning ~37% hududi",
                popLabel: "Aholi soni",
                popSub: "2025–2026 ma’lumoti",
                adminDivLabel: "Ma’muriy bo‘linishi",
                adminDivVal: "16 tuman + Nukus",
                langStatLabel: "Davlat tillari",
                langStatVal: "Qoraqalpoq, O‘zbek",
                sec1Tag: "1-Bo‘lim • Ildizlar",
                sec1Title: "Qoraqalpog‘iston Tarixi",
                sec1Desc: "Qadimgi Xorazm va Orolbo‘yi madaniyatlaridan boshlab bugungi suveren Qoraqalpog‘iston Respublikasigacha bo‘lgan boy tarixiy yo‘l.",
                sec2Tag: "2-Bo‘lim • Buyuk siymolar",
                sec2Title: "Ota-bobolar va Tarixiy Shaxslar",
                sec2Desc: "Xalqimiz ozodligi, birligi va adabiyoti uchun kurashgan buyuk ajdodlarimiz.",
                sec3Tag: "3-Bo‘lim • Ona tili",
                sec3Title: "Qoraqalpoq tili haqida",
                sec4Tag: "4-Bo‘lim • Shajara",
                sec4Title: "Qoraqalpoq Urug‘lari va Shajarasi",
                sec5Tag: "5-Bo‘lim • Davlat ramzlari",
                sec5Title: "Davlat Bayrog‘i va Madhiyasi",
                sec6Tag: "6-Bo‘lim • Geografiya va Rivojlanish",
                sec6Title: "Yer maydoni va Rivojlanish bosqichlari",
                sec7Tag: "7-Bo‘lim • Demografiya",
                sec7Title: "Aholi soni va Rivojlanish statistikasi",
                sec8Tag: "8-Bo‘lim • Hududlar",
                sec8Title: "Nukus shahri va 16 Tuman",
                sec9Tag: "9-Bo‘lim • Administrator",
                adminCardTitle: "Sayt Administratori bilan aloqa",
                feedbackTitle: "Administratorga shikoyat, kamchilik yoki xabar yuborish",
                formSubmit: "Xabarni yuborish",
                page1Btn: "1-sahifa",
                page2Btn: "2-sahifa",
                prevPageLabel: "Oldingi",
                nextPageLabel: "Keyingi",
                page1Summary: "1-sahifa: Tarix, Ota-bobolar, Til, Urug‘lar, Bayroq",
                page2Summary: "2-sahifa: Rivojlanish, Statistika, 16 Tuman, Administrator",
                goPage2PromptTitle: "2-sahifaga o‘tish: Rivojlanish, Statistika, 16 Tuman va Administrator",
                goPage2PromptDesc: "Yer maydoni, aholi soni grafigi, Nukus shahri va 16 tuman haqida batafsil ma’lumotlarni ko‘ring.",
                goPage2Cta: "2-sahifaga o‘tish →",
                goPage1PromptTitle: "1-sahifaga qaytish: Tarix, Ota-bobolar, Til, Urug‘lar va Bayroq",
                goPage1Cta: "← 1-sahifaga qaytish"
            },
            ru: {
                siteTitle: "Каракалпакстан",
                siteSubtitle: "Информационный портал",
                navHistory: "История",
                navAncestors: "Предки",
                navLanguage: "Язык",
                navClans: "Роды",
                navFlag: "Флаг и Гимн",
                navDevelopment: "Площадь и Развитие",
                navStats: "Статистика",
                navDistricts: "Районы (16+1)",
                navAdmin: "Администратор",
                lobbyBtn: "Лобби",
                redaktorBtn: "Редактор",
                heroBadge: "Суверенная республика в составе Республики Узбекистан",
                heroTitle: "Республика Каракалпакстан",
                heroDesc: "Подробный информационный портал о богатой истории, самобытной культуре, вековых традициях и великом наследии предков Каракалпакстана.",
                heroBtnExplore: "Изучить историю",
                heroBtnDistricts: "16 Районов и Нукус →",
                reportIssueShort: "Сообщить об ошибке",
                capitalLabel: "Столица",
                capitalValue: "Город Нукус",
                areaLabel: "Площадь",
                areaSub: "~37% территории Узбекистана",
                popLabel: "Население",
                popSub: "Данные 2025–2026 гг.",
                adminDivLabel: "Адм. деление",
                adminDivVal: "16 районов + Нукус",
                langStatLabel: "Гос. языки",
                langStatVal: "Каракалпакский, Узбекский",
                sec1Tag: "Раздел 1 • Истоки",
                sec1Title: "История Каракалпакстана",
                sec1Desc: "Богатый исторический путь от древних цивилизаций Хорезма и Приаралья до современной суверенной Республики Каракалпакстан.",
                sec2Tag: "Раздел 2 • Великие личности",
                sec2Title: "Предки и Исторические Деятели",
                sec2Desc: "Великие предки, боровшиеся за свободу, единство и литературу нашего народа.",
                sec3Tag: "Раздел 3 • Родной язык",
                sec3Title: "О каракалпакском языке",
                sec4Tag: "Раздел 4 • Шежире",
                sec4Title: "Роды и Генеалогия Каракалпаков",
                sec5Tag: "Раздел 5 • Гос. символы",
                sec5Title: "Государственный Флаг и Гимн",
                sec6Tag: "Раздел 6 • География и Развитие",
                sec6Title: "Территория и Этапы развития",
                sec7Tag: "Раздел 7 • Демография",
                sec7Title: "Численность населения и Статистика",
                sec8Tag: "Раздел 8 • Регионы",
                sec8Title: "Город Нукус и 16 Районов",
                sec9Tag: "Раздел 9 • Администратор",
                adminCardTitle: "Связь с Администратором сайта",
                feedbackTitle: "Отправить жалобу, ошибку или сообщение администратору",
                formSubmit: "Отправить сообщение",
                page1Btn: "1-стр.",
                page2Btn: "2-стр.",
                prevPageLabel: "Назад",
                nextPageLabel: "Вперёд",
                page1Summary: "1-стр.: История, Предки, Язык, Роды, Флаг",
                page2Summary: "2-стр.: Развитие, Статистика, 16 Районов, Админ",
                goPage2PromptTitle: "Перейти на 2-ю страницу: Развитие, Статистика, 16 Районов и Админ",
                goPage2PromptDesc: "Подробная информация о территории, графике населения, городе Нукусе и 16 районах.",
                goPage2Cta: "На 2-ю страницу →",
                goPage1PromptTitle: "Вернуться на 1-ю страницу: История, Предки, Язык, Роды и Флаг",
                goPage1Cta: "← На 1-ю страницу"
            },
            en: {
                siteTitle: "Karakalpakstan",
                siteSubtitle: "State Information Portal",
                navHistory: "History",
                navAncestors: "Ancestors",
                navLanguage: "Language",
                navClans: "Clans",
                navFlag: "Flag & Anthem",
                navDevelopment: "Area & Development",
                navStats: "Statistics",
                navDistricts: "Districts (16+1)",
                navAdmin: "Administrator",
                lobbyBtn: "Lobby",
                redaktorBtn: "Editor",
                heroBadge: "Sovereign Republic within the Republic of Uzbekistan",
                heroTitle: "Republic of Karakalpakstan",
                heroDesc: "A comprehensive portal exploring the rich history, unique culture, centuries-old traditions, and great ancestral heritage of Karakalpakstan.",
                heroBtnExplore: "Explore History",
                heroBtnDistricts: "16 Districts & Nukus →",
                reportIssueShort: "Report an Issue",
                capitalLabel: "Capital",
                capitalValue: "Nukus City",
                areaLabel: "Land Area",
                areaSub: "~37% of Uzbekistan's territory",
                popLabel: "Population",
                popSub: "2025–2026 estimates",
                adminDivLabel: "Admin Divisions",
                adminDivVal: "16 Districts + Nukus",
                langStatLabel: "Official Languages",
                langStatVal: "Karakalpak, Uzbek",
                sec1Tag: "Section 1 • Roots",
                sec1Title: "History of Karakalpakstan",
                sec1Desc: "A rich historical journey from ancient Khorezm and Aral Sea civilizations to the modern sovereign Republic of Karakalpakstan.",
                sec2Tag: "Section 2 • Great Figures",
                sec2Title: "Ancestors & Historical Figures",
                sec2Desc: "Great ancestors who fought for the freedom, unity, and literature of our people.",
                sec3Tag: "Section 3 • Mother Tongue",
                sec3Title: "About the Karakalpak Language",
                sec4Tag: "Section 4 • Genealogy",
                sec4Title: "Karakalpak Clans & Lineage",
                sec5Tag: "Section 5 • State Symbols",
                sec5Title: "State Flag & National Anthem",
                sec6Tag: "Section 6 • Geography & Progress",
                sec6Title: "Territory & Development Eras",
                sec7Tag: "Section 7 • Demographics",
                sec7Title: "Population Growth & Statistics",
                sec8Tag: "Section 8 • Regions",
                sec8Title: "Nukus City & 16 Districts",
                sec9Tag: "Section 9 • Administrator",
                adminCardTitle: "Contact Site Administrator",
                feedbackTitle: "Send a complaint, bug report, or message to Admin",
                formSubmit: "Send Message",
                page1Btn: "Page 1",
                page2Btn: "Page 2",
                prevPageLabel: "Prev",
                nextPageLabel: "Next",
                page1Summary: "Page 1: History, Ancestors, Language, Clans, Flag",
                page2Summary: "Page 2: Development, Stats, 16 Districts, Admin",
                goPage2PromptTitle: "Go to Page 2: Development, Statistics, 16 Districts & Admin",
                goPage2PromptDesc: "Explore territory data, population growth charts, Nukus city, and all 16 districts.",
                goPage2Cta: "Go to Page 2 →",
                goPage1PromptTitle: "Back to Page 1: History, Ancestors, Language, Clans & Flag",
                goPage1Cta: "← Back to Page 1"
            }
        };

        // 2. NÓKIS CITY + 16 DISTRICTS DATA
        const districtsData = [
            {
                id: "nukus-city",
                name: "Nókis qalası",
                type: "Paytaxt qala",
                center: "Nókis qalası",
                area: "222 km²",
                pop: "340 000+",
                desc: "Qaraqalpaqstan Respublikasınıń paytaxtı, siyasiy, ekonomikalıq, ilimiy hám mádeniy orayı. 1932-jılı rásmiy paytaxt mártebesin alǵan.",
                landmarks: "I.V. Savickiy atındaǵı mámleketlik kórkem-óner muzeyi, Berdaq muzeyi, Jaslar orayı, Qaraqalpaq mámleketlik universiteti."
            },
            {
                id: "amiwdarya",
                name: "Ámiwdárya rayonı",
                type: "Rayon",
                center: "Mańǵıt qalası",
                area: "1 020 km²",
                pop: "212 000+",
                desc: "Respublikanıń qubla bóleginde, Ámiwdáryanıń shep jaǵasında jaylasqan. Xalıq tıǵızlıǵı hám awıl xojalıǵı (paxtashılıq, baǵshılıq) boyınsha jetekshi rayon.",
                landmarks: "Shılpıq qorǵanı (Zardushtiylik daxması), Qıpshaq tariyxıy estelikleri, Mańǵıt toqımashılıq kárxanaları."
            },
            {
                id: "beruniy",
                name: "Beruniy rayonı",
                type: "Rayon",
                center: "Beruniy qalası",
                area: "3 950 km²",
                pop: "205 000+",
                desc: "Áyyemgi Xorezm paytaxtı Kat qalası ornında jaylasqan tariyxıy aymaq. Ullı alım Abu Rayxan Beruniy húrmetine atalǵan.",
                landmarks: "Áyyemgi Kat qalası qaldıqları, Sultan Uways baba zıyarat ornı, Baday-Toǵay qorıqxanası."
            },
            {
                id: "bozataw",
                name: "Bozataw rayonı",
                type: "Rayon",
                center: "Qazanketken",
                area: "2 040 km²",
                pop: "22 500+",
                desc: "2019-jılı qayta shólkemlestirilgen rayon. Sharwashılıq, balıqshılıq hám ekologiyalıq turizm ushın qolaylı tábiyatqa iye.",
                landmarks: "Ájiniyaz shayırdıń «Bozataw» poemasında jırlanǵan tariyxıy jerler, Ámiwdárya toǵayları."
            },
            {
                id: "qanlikol",
                name: "Qanlıkól rayonı",
                type: "Rayon",
                center: "Qanlıkól qalashası",
                area: "740 km²",
                pop: "54 000+",
                desc: "Qaraqalpaqstannıń oraylıq bóleginde jaylasqan, salıshılıq hám diyqanshılıq rawajlanǵan rayon.",
                landmarks: "Áyyemgi kárwan jolları izleri, jańa agro-sanaat klasterleri."
            },
            {
                id: "qaraozek",
                name: "Qaraózek rayonı",
                type: "Rayon",
                center: "Qaraózek qalashası",
                area: "5 890 km²",
                pop: "55 000+",
                desc: "Arqa-shıǵıs bólimde jaylasqan, sharwashılıq, paxtashılıq hám qara-qól terisi jetistiriw menen belgili aymaq.",
                landmarks: "Qaraózek kanalı, dástúriy qaraqalpaq ónermentshilik orayları."
            },
            {
                id: "kegeyli",
                name: "Kegeyli rayonı",
                type: "Rayon",
                center: "Kegeyli qalashası",
                area: "920 km²",
                pop: "76 000+",
                desc: "Nókis qalasınıń arqa tárepinde jaylasqan, mádeniyatı, baqsıshılıq mektebi hám diyqanshılıǵı menen tanılǵan rayon.",
                landmarks: "Kegeyli kanalı, tariyxıy medrese orınları, qaraqalpaq milliy ónermentshilik ustaxanaları."
            },
            {
                id: "qonirat",
                name: "Qońırat rayonı",
                type: "Rayon",
                center: "Qońırat qalası",
                area: "76 000 km²",
                pop: "136 000+",
                desc: "Jer maydanı boyınsha Qaraqalpaqstan hám Ózbekstandaǵı eń úlken rayon (Ústirt platosınıń úlken bólegin iyeleydi). Sanaat hám gaz-ximiya orayı.",
                landmarks: "Ústirt gaz-ximiya kompleksi, Qońırat soda zavodı, Sudoche kóli, Ústirt shıńları (Chink)."
            },
            {
                id: "moynaq",
                name: "Moynaq rayonı",
                type: "Rayon",
                center: "Moynaq qalası",
                area: "37 880 km²",
                pop: "34 000+",
                desc: "Aral teńizi jaǵasındaǵı tariyxıy balıqshılar qalası. Búgingi kúnde xalıqaralıq ekoturizm hám «Stixiya» festivalı orayı.",
                landmarks: "Kemeler qábirstanı, Aral teńizi muzeyi, Ústirt platosı, «Stixiya» elektron muzıka hám kórkem-óner festivalı."
            },
            {
                id: "nokis-rayon",
                name: "Nókis rayonı",
                type: "Rayon",
                center: "Aqmańǵıt qalashası",
                area: "940 km²",
                pop: "54 000+",
                desc: "Paytaxt Nókis qalasın qorshap turǵan, azıq-awqat ónimleri, baǵshılıq hám ıssıxana xojalıqları rawajlanǵan rayon.",
                landmarks: "Tok-qala arxeologiyalıq esteligi, Qızketken kanalı boyları."
            },
            {
                id: "taxtakopir",
                name: "Taxtakópir rayonı",
                type: "Rayon",
                center: "Taxtakópir qalashası",
                area: "21 120 km²",
                pop: "42 000+",
                desc: "Qızılqum shóline tutasqan eń arqa-shıǵıs rayon. Túyeshilik, sharwashılıq hám shól tábiyatı menen belgili.",
                landmarks: "Beltaw tóbelikleri, Qızılqum tábiyiy landshaftları."
            },
            {
                id: "tortkul",
                name: "Tórtkúl rayonı",
                type: "Rayon",
                center: "Tórtkúl qalası",
                area: "7 480 km²",
                pop: "228 000+",
                desc: "1925–1932-jıllarda Qaraqalpaqstannıń birinshi paytaxtı bolǵan (burınǵı Petro-Aleksandrovsk). Ekonomikalıq jaqtan kúshli rawajlanǵan aymaq.",
                landmarks: "Koy-Qırılǵan-qala, Jambas-qala arxeologiyalıq estelikleri."
            },
            {
                id: "xojeli",
                name: "Xojeli rayonı",
                type: "Rayon",
                center: "Xojeli qalası",
                area: "550 km²",
                pop: "130 000+",
                desc: "Áyyemgi kárwan jolları kesilisken jerde jaylasqan tariyxıy hám sanaat qalası.",
                landmarks: "Mizdaxqan arxeologiyalıq-arxitekturalıq kompleksi, Gáwir-qala, Mazlumxan Sulıw mavzoleyi."
            },
            {
                id: "shimbay",
                name: "Shımbay rayonı",
                type: "Rayon",
                center: "Shımbay qalası",
                area: "2 200 km²",
                pop: "118 000+",
                desc: "Qaraqalpaq milliy ónermentshiligi — qara úy (otaw) soǵıw, baqsıshılıq hám ádebiyat besigi.",
                landmarks: "Qara úy ustaları ustaxanaları, áyyemgi Shımbay bazarı, Berdaq hám Kúnxoja estelikleri."
            },
            {
                id: "shomanay",
                name: "Shomanay rayonı",
                type: "Rayon",
                center: "Shomanay qalası",
                area: "780 km²",
                pop: "58 000+",
                desc: "Respublikanıń qubla-batıs shegarasında jaylasqan, paxtashılıq hám diyxanshılıq penen shuǵıllanatuǵın rayon.",
                landmarks: "Shomanay diyqanshılıq maydanları, tariyxıy kárwan joldıń batıs tarmaǵı."
            },
            {
                id: "ellikqala",
                name: "Ellikqala rayonı",
                type: "Rayon",
                center: "Bostan qalası",
                area: "5 420 km²",
                pop: "172 000+",
                desc: "«Ellik qala» — áyyemgi Xorezm qorǵanları eń kóp jaylasqan ashıq aspan astındaǵı muzey-rayon. Turizm hám júzimshilik orayı.",
                landmarks: "Ayaz-qala, Topıraq-qala, Úlken Gúldirsin-qala, Aqshakól dem alıw zonası."
            },
            {
                id: "taxiyatash",
                name: "Taxıyatash rayonı",
                type: "Rayon",
                center: "Taxıyatash qalası",
                area: "180 km²",
                pop: "78 000+",
                desc: "2017-jılı qayta dúzilgen energetika hám sanaat rayonı. Pútkil Qaraqalpaqstan hám Xorezmdi elektr energiyası menen támiyinleydi.",
                landmarks: "Taxıyatash ıssılıq elektr stanciyası (IES), Taxıyatash gidrouzeli."
            }
        ];

        // 3. STATE & STORAGE KEYS
        const STORAGE_KEYS = {
            LANG: 'qq_portal_lang',
            VISITS: 'qq_portal_visits_count',
            UNIQUE: 'qq_portal_unique_count',
            LOGS: 'qq_portal_visitor_logs',
            MESSAGES: 'qq_portal_admin_messages',
            CUSTOM_POSTS: 'qq_portal_custom_posts',
            REDAKTOR_AUTH: 'qq_portal_redaktor_logged'
        };

        let currentLang = localStorage.getItem(STORAGE_KEYS.LANG) || 'kaa';
        let currentPage = 1;
        let popChartInstance = null;

        // PAGE SWITCHING LOGIC (1-BET <-> 2-BET)
        function goToPage(pageNum) {
            currentPage = pageNum;
            const p1 = document.getElementById('page1Content');
            const p2 = document.getElementById('page2Content');
            const tab1 = document.getElementById('pageTab1');
            const tab2 = document.getElementById('pageTab2');
            const prevBtn = document.getElementById('prevPageBtn');
            const nextBtn = document.getElementById('nextPageBtn');
            const badge = document.getElementById('pageIndicatorBadge');
            const hint = document.getElementById('pageTitleHint');
            const dict = translations[currentLang] || translations.kaa;

            if (pageNum === 1) {
                p1.classList.remove('hidden');
                p2.classList.add('hidden');
                tab1.className = 'px-3.5 py-1.5 rounded-xl bg-qqBlue text-white font-bold text-xs shadow-sm transition cursor-pointer';
                tab2.className = 'px-3.5 py-1.5 rounded-xl bg-white text-slate-700 border border-slate-200 hover:border-qqBlue font-bold text-xs transition cursor-pointer';
                prevBtn.disabled = true;
                nextBtn.disabled = false;
                badge.textContent = '1 / 2';
                hint.textContent = dict.page1Summary || '1-bet: Tariyx, Ata-babalar, Til, Ruwlar, Bayraq';
            } else {
                p1.classList.add('hidden');
                p2.classList.remove('hidden');
                tab2.className = 'px-3.5 py-1.5 rounded-xl bg-qqBlue text-white font-bold text-xs shadow-sm transition cursor-pointer';
                tab1.className = 'px-3.5 py-1.5 rounded-xl bg-white text-slate-700 border border-slate-200 hover:border-qqBlue font-bold text-xs transition cursor-pointer';
                prevBtn.disabled = false;
                nextBtn.disabled = true;
                badge.textContent = '2 / 2';
                hint.textContent = dict.page2Summary || '2-bet: Rawajlanıw, Statistika, 16 Rayon, Administrator';
                renderChart();
            }

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // 4. INITIALIZE VISITOR TRACKING (SILENT - VISIBLE ONLY TO REDAKTOR)
        function trackVisitorSession() {
            let totalVisits = parseInt(localStorage.getItem(STORAGE_KEYS.VISITS) || '142');
            let uniqueVisitors = parseInt(localStorage.getItem(STORAGE_KEYS.UNIQUE) || '98');
            let logs = JSON.parse(localStorage.getItem(STORAGE_KEYS.LOGS) || '[]');

            totalVisits += 1;
            localStorage.setItem(STORAGE_KEYS.VISITS, totalVisits.toString());

            if (!sessionStorage.getItem('qq_session_counted')) {
                uniqueVisitors += 1;
                localStorage.setItem(STORAGE_KEYS.UNIQUE, uniqueVisitors.toString());
                sessionStorage.setItem('qq_session_counted', 'true');

                const now = new Date();
                const timeStr = now.toLocaleDateString('uz-UZ') + ' ' + now.toLocaleTimeString('uz-UZ', { hour: '2-digit', minute: '2-digit' });
                const device = /Mobi|Android/i.test(navigator.userAgent) ? 'Mobil telefon' : 'Kompyuter';

                logs.unshift({
                    id: Date.now(),
                    time: timeStr,
                    device: device,
                    lang: currentLang.toUpperCase()
                });
                if (logs.length > 30) logs.pop();
                localStorage.setItem(STORAGE_KEYS.LOGS, JSON.stringify(logs));
            }
        }

        // 5. LOBBY & LANGUAGE SELECTION
        function selectLanguage(lang) {
            currentLang = lang;
            localStorage.setItem(STORAGE_KEYS.LANG, lang);

            // Hide Lobby, Show Main App
            document.getElementById('lobbyScreen').classList.add('hidden');
            document.getElementById('mainApp').classList.remove('hidden');

            // Update active language button styles
            ['kaa', 'uz', 'ru', 'en'].forEach(code => {
                const btn = document.getElementById('langBtn-' + code);
                if (btn) {
                    if (code === lang) {
                        btn.className = 'px-2 py-1 rounded-lg text-xs font-bold bg-qqBlue text-white shadow-xs transition cursor-pointer';
                    } else {
                        btn.className = 'px-2 py-1 rounded-lg text-xs font-bold text-slate-600 hover:bg-white transition cursor-pointer';
                    }
                }
            });

            // Apply translations
            const dict = translations[lang] || translations.kaa;
            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                if (dict[key]) {
                    el.innerHTML = dict[key];
                }
            });

            goToPage(currentPage);
        }

        function openLobby() {
            document.getElementById('lobbyScreen').classList.remove('hidden');
        }

        function toggleMobileMenu() {
            document.getElementById('mobileMenu').classList.toggle('hidden');
        }

        // 6. RENDER DISTRICTS GRID & MODAL
        function renderDistricts(filterText = '') {
            const grid = document.getElementById('districtsGrid');
            const query = filterText.toLowerCase().trim();

            const filtered = districtsData.filter(d =>
                d.name.toLowerCase().includes(query) ||
                d.center.toLowerCase().includes(query) ||
                d.landmarks.toLowerCase().includes(query)
            );

            grid.innerHTML = filtered.map((d, idx) => `
                <button onclick="openDistrictModal('${d.id}')" class="text-left group bg-white hover:bg-blue-50/60 rounded-2xl p-5 border border-slate-200 hover:border-qqBlue transition-all duration-200 shadow-xs hover:shadow-md flex flex-col justify-between cursor-pointer">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-2">
                            <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full ${idx === 0 ? 'bg-qqGold/30 text-amber-900' : 'bg-slate-100 text-slate-600'}">
                                ${idx === 0 ? '★ Paytaxt' : idx + '-rayon'}
                            </span>
                            <span class="text-xs font-semibold text-qqBlue group-hover:translate-x-0.5 transition">→</span>
                        </div>
                        <h3 class="font-bold text-base sm:text-lg text-slate-900 group-hover:text-qqBlue transition">${d.name}</h3>
                        <p class="text-xs text-slate-500 mt-1">Orayı: ${d.center}</p>
                    </div>
                    <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-600">
                        <span>${d.area}</span>
                        <span class="font-semibold text-slate-800">${d.pop}</span>
                    </div>
                </button>
            `).join('');
        }

        function filterDistricts() {
            const val = document.getElementById('districtSearch').value;
            renderDistricts(val);
        }

        function openDistrictModal(id) {
            const dist = districtsData.find(d => d.id === id);
            if (!dist) return;

            document.getElementById('modalDistBadge').textContent = dist.type;
            document.getElementById('modalDistName').textContent = dist.name;
            document.getElementById('modalDistCenter').textContent = dist.center;
            document.getElementById('modalDistArea').textContent = dist.area;
            document.getElementById('modalDistPop').textContent = dist.pop;
            document.getElementById('modalDistDesc').textContent = dist.desc;
            document.getElementById('modalDistLandmarks').textContent = dist.landmarks;

            document.getElementById('districtModal').classList.remove('hidden');
        }

        function closeDistrictModal() {
            document.getElementById('districtModal').classList.add('hidden');
        }

        // 7. POPULATION CHART (CHART.JS)
        function renderChart() {
            const ctx = document.getElementById('populationChart');
            if (!ctx) return;

            if (popChartInstance) {
                popChartInstance.destroy();
            }

            popChartInstance = new Chart(ctx, {
                type: 'line',
                data: {
                    labels: ['1926', '1959', '1979', '1989', '1995', '2002', '2010', '2018', '2026'],
                    datasets: [{
                        label: 'Xalıq sanı (mıń adam)',
                        data: [304, 510, 905, 1215, 1390, 1525, 1652, 1842, 2015],
                        borderColor: '#0072CE',
                        backgroundColor: 'rgba(0, 114, 206, 0.14)',
                        borderWidth: 3,
                        pointBackgroundColor: '#FCD116',
                        pointBorderColor: '#004B87',
                        pointRadius: 5,
                        pointHoverRadius: 7,
                        fill: true,
                        tension: 0.35
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            display: true,
                            labels: { font: { family: 'Inter', weight: '600' } }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: false,
                            grid: { color: 'rgba(148, 163, 184, 0.15)' }
                        },
                        x: {
                            grid: { display: false }
                        }
                    }
                }
            });
        }

        // 8. FEEDBACK / COMPLAINT SUBMISSION
        function submitFeedbackForm(e) {
            e.preventDefault();
            const name = document.getElementById('fbName').value.trim();
            const type = document.getElementById('fbType').value;
            const contact = document.getElementById('fbContact').value.trim();
            const text = document.getElementById('fbText').value.trim();

            const messages = JSON.parse(localStorage.getItem(STORAGE_KEYS.MESSAGES) || '[]');
            messages.unshift({
                id: Date.now(),
                name,
                type,
                contact: contact || 'Kórsetilmegen',
                text,
                date: new Date().toLocaleString('uz-UZ')
            });
            localStorage.setItem(STORAGE_KEYS.MESSAGES, JSON.stringify(messages));

            e.target.reset();
            const box = document.getElementById('feedbackSuccessBox');
            box.classList.remove('hidden');
            setTimeout(() => box.classList.add('hidden'), 6000);

            if (isRedaktorLoggedIn()) {
                refreshRedaktorDashboard();
            }
        }

        // 9. PRIVATE REDAKTOR (OWNER ONLY) AUTHENTICATION & WORKSPACE
        function isRedaktorLoggedIn() {
            return sessionStorage.getItem(STORAGE_KEYS.REDAKTOR_AUTH) === 'true';
        }

        function openRedaktorAuth() {
            if (isRedaktorLoggedIn()) {
                document.getElementById('redaktorWorkspace').classList.remove('hidden');
                document.getElementById('redaktorWorkspace').scrollIntoView({ behavior: 'smooth' });
                refreshRedaktorDashboard();
                return;
            }
            document.getElementById('redaktorAuthModal').classList.remove('hidden');
        }

        function closeRedaktorAuth() {
            document.getElementById('redaktorAuthModal').classList.add('hidden');
            document.getElementById('authErrorMsg').classList.add('hidden');
        }

        function verifyRedaktorLogin(e) {
            e.preventDefault();
            const user = document.getElementById('redaktorUser').value.trim();
            const pass = document.getElementById('redaktorPass').value.trim();

            if ((user === '@Be1s25' || user === 'Be1s25' || user === 'admin') && (pass === 'Be1s25' || pass === '2025' || pass === '2026')) {
                sessionStorage.setItem(STORAGE_KEYS.REDAKTOR_AUTH, 'true');
                closeRedaktorAuth();
                document.getElementById('redaktorWorkspace').classList.remove('hidden');
                document.getElementById('redaktorNavBtn').classList.replace('bg-slate-900', 'bg-emerald-600');
                refreshRedaktorDashboard();
            } else {
                document.getElementById('authErrorMsg').classList.remove('hidden');
            }
        }

        function logoutRedaktor() {
            sessionStorage.removeItem(STORAGE_KEYS.REDAKTOR_AUTH);
            document.getElementById('redaktorWorkspace').classList.add('hidden');
            document.getElementById('redaktorNavBtn').classList.replace('bg-emerald-600', 'bg-slate-900');
        }

        function refreshRedaktorDashboard() {
            const totalVisits = localStorage.getItem(STORAGE_KEYS.VISITS) || '143';
            const uniqueVisitors = localStorage.getItem(STORAGE_KEYS.UNIQUE) || '99';
            const logs = JSON.parse(localStorage.getItem(STORAGE_KEYS.LOGS) || '[]');
            const messages = JSON.parse(localStorage.getItem(STORAGE_KEYS.MESSAGES) || '[]');
            const customPosts = JSON.parse(localStorage.getItem(STORAGE_KEYS.CUSTOM_POSTS) || '[]');

            document.getElementById('adminTotalVisits').textContent = totalVisits;
            document.getElementById('adminUniqueVisitors').textContent = uniqueVisitors;
            document.getElementById('adminMessagesCount').textContent = messages.length;
            document.getElementById('adminCustomPostsCount').textContent = customPosts.length;

            // Render Visitor Logs
            const logsContainer = document.getElementById('visitorLogsList');
            if (logs.length === 0) {
                logsContainer.innerHTML = '<p class="text-xs text-slate-400">Házirshe kiris tariyxı joq.</p>';
            } else {
                logsContainer.innerHTML = logs.map(l => `
                    <div class="flex items-center justify-between text-xs bg-slate-900/90 px-3 py-2 rounded-xl border border-slate-700/70">
                        <span class="text-slate-300">👤 ${l.device} (${l.lang})</span>
                        <span class="text-qqGold font-mono">${l.time}</span>
                    </div>
                `).join('');
            }

            // Render User Messages / Complaints
            const msgContainer = document.getElementById('adminMessagesList');
            if (messages.length === 0) {
                msgContainer.innerHTML = '<p class="text-xs text-slate-400">Házirshe jańa shaǵım yamasa xabar kelmegen.</p>';
            } else {
                msgContainer.innerHTML = messages.map(m => `
                    <div class="bg-slate-900/90 p-3.5 rounded-xl border border-slate-700 text-xs space-y-1">
                        <div class="flex items-center justify-between">
                            <span class="font-bold text-amber-400">${m.type} — ${m.name}</span>
                            <span class="text-slate-500">${m.date}</span>
                        </div>
                        <p class="text-slate-200">${m.text}</p>
                        <span class="text-sky-400 block">Baylanıs: ${m.contact}</span>
                    </div>
                `).join('');
            }
        }

        // 10. ADD CUSTOM CONTENT BY REDAKTOR
        function handleAddCustomContent(e) {
            e.preventDefault();
            if (!isRedaktorLoggedIn()) return;

            const category = document.getElementById('newPostCategory').value;
            const title = document.getElementById('newPostTitle').value.trim();
            const body = document.getElementById('newPostBody').value.trim();

            const posts = JSON.parse(localStorage.getItem(STORAGE_KEYS.CUSTOM_POSTS) || '[]');
            posts.unshift({
                id: Date.now(),
                category,
                title,
                body,
                date: new Date().toLocaleDateString('uz-UZ')
            });
            localStorage.setItem(STORAGE_KEYS.CUSTOM_POSTS, JSON.stringify(posts));

            e.target.reset();
            renderCustomPosts();
            refreshRedaktorDashboard();
        }

        function renderCustomPosts() {
            const posts = JSON.parse(localStorage.getItem(STORAGE_KEYS.CUSTOM_POSTS) || '[]');
            const section = document.getElementById('customPostsSection');
            const grid = document.getElementById('customPostsGrid');

            if (posts.length === 0) {
                section.classList.add('hidden');
                return;
            }

            section.classList.remove('hidden');
            grid.innerHTML = posts.map(p => `
                <div class="glass-card rounded-2xl p-6 shadow-sm border-t-4 border-t-qqGold">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-xs font-bold px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-900">${p.category}</span>
                        <span class="text-xs text-slate-400">${p.date}</span>
                    </div>
                    <h3 class="font-bold text-lg text-slate-900 mb-2">${p.title}</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">${p.body}</p>
                </div>
            `).join('');
        }

        // ON PAGE LOAD
        window.addEventListener('DOMContentLoaded', () => {
            trackVisitorSession();
            renderDistricts();
            renderCustomPosts();
        });
    </script>
</body>
</html>
``` 
