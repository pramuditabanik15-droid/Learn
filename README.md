```html
<!DOCTYPE html>
<html lang="id" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>README.md - Catatan & Eksplorasi Repository GitHub</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
    <!-- Font Awesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        slateDark: '#0b0f13',
                    },
                    animation: {
                        'pulse-slow': 'pulse 8s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                    }
                }
            }
        }
    </script>
</head>
<body class="min-h-screen text-slate-200 antialiased selection:bg-cyan-500/30 selection:text-cyan-200 relative overflow-x-hidden bg-[#070a0d]">

    <!-- Latar Belakang Gradasi Abu Gelap ke Hijau Tua, Biru Tua, dan Hitam -->
    <div class="fixed inset-0 -z-10 pointer-events-none overflow-hidden">
        <!-- Base dark charcoal to black gradient -->
        <div class="absolute inset-0 bg-gradient-to-br from-[#12181f] via-[#091316] to-[#040608]"></div>
        <!-- Ambient Glow: Biru Tua / Laut Gelap (Kiri Atas) -->
        <div class="absolute -top-32 -left-32 w-[32rem] h-[32rem] rounded-full bg-blue-950/50 blur-[130px] animate-pulse-slow"></div>
        <!-- Ambient Glow: Hijau Tua / Teal Gelap (Kanan Tengah) -->
        <div class="absolute top-1/3 -right-32 w-[34rem] h-[34rem] rounded-full bg-emerald-950/45 blur-[140px]"></div>
        <!-- Ambient Glow: Biru-Hijau Gelap (Bawah) -->
        <div class="absolute -bottom-40 left-1/4 w-[36rem] h-[28rem] rounded-full bg-teal-950/40 blur-[130px]"></div>
        <!-- Subtle Grid Pattern Overlay -->
        <div class="absolute inset-0 bg-[linear-gradient(to_right,#ffffff04_1px,transparent_1px),linear-gradient(to_bottom,#ffffff04_1px,transparent_1px)] bg-[size:32px_32px]"></div>
    </div>

    <!-- Main Wrapper -->
    <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12">

        <!-- Top Repository Breadcrumb / Header Bar -->
        <header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-6 pb-4 border-b border-slate-800/80">
            <div class="flex items-center gap-2.5 flex-wrap">
                <span class="inline-flex items-center justify-center w-8 h-8 rounded-lg bg-gradient-to-br from-sky-400/20 to-teal-500/20 border border-cyan-400/30 text-cyan-300">
                    <i class="fa-brands fa-github text-lg"></i>
                </span>
                <div class="flex items-center gap-1.5 text-sm sm:text-base font-medium">
                    <span class="text-sky-400 hover:underline cursor-pointer">developer-journey</span>
                    <span class="text-slate-500">/</span>
                    <span class="font-bold bg-gradient-to-r from-white via-slate-200 to-slate-400 bg-clip-text text-transparent">learning-notes-repo</span>
                </div>
                <span class="ml-1 px-2.5 py-0.5 text-xs font-medium rounded-full bg-slate-800/90 text-slate-300 border border-slate-700/80">
                    Public
                </span>
            </div>

            <!-- Action Buttons (Copy Markdown & Toggle Raw/Preview) -->
            <div class="flex items-center gap-2.5 self-start sm:self-auto">
                <button id="toggleViewBtn" onclick="toggleMarkdownView()" class="inline-flex items-center gap-2 px-3.5 py-2 text-xs sm:text-sm font-medium rounded-xl bg-slate-800/80 hover:bg-slate-800 text-slate-200 border border-slate-700/80 hover:border-cyan-500/40 transition-all duration-200 shadow-sm">
                    <i class="fa-solid fa-code text-cyan-400"></i>
                    <span id="toggleViewText">Lihat Raw Markdown</span>
                </button>

                <button id="copyMarkdownBtn" onclick="copyReadmeMarkdown()" class="inline-flex items-center gap-2 px-4 py-2 text-xs sm:text-sm font-semibold rounded-xl bg-gradient-to-r from-sky-400 to-teal-400 hover:from-sky-300 hover:to-teal-300 text-slate-950 shadow-lg shadow-cyan-500/20 transition-all duration-200 active:scale-95">
                    <i class="fa-regular fa-copy"></i>
                    <span id="copyBtnText">Salin README.md</span>
                </button>
            </div>
        </header>

        <!-- GitHub README.md Container Card -->
        <main class="rounded-2xl bg-[#0d1318]/85 backdrop-blur-xl border border-slate-700/60 shadow-2xl shadow-black/60 overflow-hidden">

            <!-- README Sticky File Header (Gaya Tab GitHub) -->
            <div class="flex flex-wrap items-center justify-between gap-3 px-4 sm:px-6 py-3.5 bg-gradient-to-r from-[#131b22] via-[#111920] to-[#0f171d] border-b border-slate-700/60">
                <div class="flex items-center gap-3">
                    <button class="inline-flex items-center gap-2 px-3 py-1.5 rounded-lg bg-slate-800/90 border border-cyan-500/30 text-slate-100 text-xs sm:text-sm font-mono font-medium shadow-inner">
                        <i class="fa-solid fa-book-open text-cyan-400"></i>
                        <span>README.md</span>
                    </button>
                    <span class="hidden md:inline-block text-xs text-slate-400 font-mono">
                        • Dokumentasi Pembelajaran & Eksperimen Teknis
                    </span>
                </div>

                <!-- Filter Kategori Interaktif -->
                <div id="filterBar" class="flex items-center gap-1.5 flex-wrap">
                    <button onclick="filterCategory('all')" data-filter="all" class="filter-btn active px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-gradient-to-r from-sky-400/20 to-teal-400/20 text-cyan-300 border border-cyan-400/40">
                        Semua (5)
                    </button>
                    <button onclick="filterCategory('coding')" data-filter="coding" class="filter-btn px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200">
                        Coding
                    </button>
                    <button onclick="filterCategory('web-design')" data-filter="web-design" class="filter-btn px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200">
                        Web Design
                    </button>
                    <button onclick="filterCategory('troubleshooting')" data-filter="troubleshooting" class="filter-btn px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200">
                        Troubleshooting
                    </button>
                    <button onclick="filterCategory('minigame')" data-filter="minigame" class="filter-btn px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200">
                        Minigame
                    </button>
                    <button onclick="filterCategory('networking')" data-filter="networking" class="filter-btn px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200">
                        Networking
                    </button>
                </div>
            </div>

            <!-- PREVIEW MODE CONTENT -->
            <div id="previewContainer" class="p-6 sm:p-10 space-y-10">

                <!-- Hero Banner di dalam README.md -->
                <section class="relative rounded-2xl p-6 sm:p-8 bg-gradient-to-br from-sky-500/10 via-teal-500/10 to-slate-900/60 border border-cyan-400/25 overflow-hidden">
                    <div class="absolute top-0 right-0 w-64 h-64 bg-gradient-to-bl from-sky-400/15 to-teal-400/5 rounded-full blur-2xl -mr-16 -mt-16 pointer-events-none"></div>
                    
                    <div class="relative z-10">
                        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-cyan-950/70 border border-cyan-400/30 text-cyan-300 text-xs font-mono mb-4">
                            <span class="w-2 h-2 rounded-full bg-teal-400 animate-ping"></span>
                            <span>Knowledge Base & Learning Roadmap</span>
                        </div>

                        <!-- Judul dengan Gradasi Putih Keabuan & Aksen Biru Muda - Teal -->
                        <h1 class="text-2xl sm:text-4xl font-extrabold tracking-tight mb-3 bg-gradient-to-r from-white via-slate-200 to-slate-400 bg-clip-text text-transparent">
                            Catatan Eksplorasi & Pembelajaran Repository
                        </h1>
                        <p class="text-sm sm:text-base text-slate-300/90 max-w-3xl leading-relaxed mb-6">
                            Selamat datang di dokumentasi pusat! Repository ini berisi kumpulan kode, catatan teknis, studi kasus perbaikan masalah, serta eksperimen interaktif yang saya pelajari dan kembangkan secara bertahap.
                        </p>

                        <!-- Badges Status Ringkas -->
                        <div class="flex flex-wrap items-center gap-2.5 text-xs font-mono">
                            <span class="px-3 py-1.5 rounded-lg bg-slate-900/80 border border-sky-400/30 text-sky-300 flex items-center gap-1.5">
                                <i class="fa-solid fa-layer-group text-teal-400"></i> 5 Bidang Utama
                            </span>
                            <span class="px-3 py-1.5 rounded-lg bg-slate-900/80 border border-teal-400/30 text-teal-300 flex items-center gap-1.5">
                                <i class="fa-solid fa-code text-sky-400"></i> 8 Bahasa & Format
                            </span>
                            <span class="px-3 py-1.5 rounded-lg bg-slate-900/80 border border-slate-600/50 text-slate-300 flex items-center gap-1.5">
                                <i class="fa-solid fa-terminal text-cyan-400"></i> Klik item untuk detail catatan
                            </span>
                        </div>
                    </div>
                </section>

                <!-- Daftar Topik yang Dipelajari -->
                <div class="space-y-8">

                    <!-- 1. CODING -->
                    <article data-category="coding" class="topic-section group rounded-2xl p-5 sm:p-6 bg-gradient-to-b from-slate-800/40 to-slate-900/40 border border-slate-700/60 hover:border-cyan-400/40 transition-all duration-300">
                        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 pb-4 mb-5 border-b border-slate-700/60">
                            <div class="flex items-center gap-3">
                                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-teal-500 flex items-center justify-center text-slate-950 font-bold shadow-md shadow-cyan-500/20">
                                    <i class="fa-solid fa-laptop-code text-lg"></i>
                                </div>
                                <div>
                                    <h2 class="text-lg sm:text-xl font-bold bg-gradient-to-r from-white via-slate-100 to-slate-300 bg-clip-text text-transparent">
                                        1. Coding & Bahasa Pemrograman
                                    </h2>
                                    <p class="text-xs text-slate-400">Fundamental algoritma, struktur data, scripting, dan pemrograman sistem</p>
                                </div>
                            </div>
                            <span class="self-start sm:self-center text-xs font-mono px-2.5 py-1 rounded-md bg-sky-500/10 text-sky-300 border border-sky-400/20">
                                8 Teknologi
                            </span>
                        </div>

                        <!-- Interactive Language Pills -->
                        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                            <button onclick="showDetail('HTML', 'Struktur semantik dokumen web, aksesibilitas (ARIA), formulir modern, dan integrasi multimedia.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-brands fa-html5 text-orange-400 text-lg"></i>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">HTML</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('JavaScript (JS)', 'Manipulasi DOM, Asynchronous programming (Async/Await, Fetch API), ES6+, serta logika interaktif sisi klien.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-brands fa-js text-yellow-400 text-lg"></i>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">JS</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('CSS', 'Styling modern, Custom Properties (Variables), transisi halus, keyframe animations, dan arsitektur stylesheet.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-brands fa-css3-alt text-sky-400 text-lg"></i>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">CSS</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('Python', 'Otomatisasi skrip, pengolahan data, pemrograman berorientasi objek (OOP), serta pembuatan utilitas CLI.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-brands fa-python text-emerald-400 text-lg"></i>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">Python</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('Bahasa C', 'Manajemen memori tingkat rendah, pointer, alokasi dinamis, array, dan dasar arsitektur sistem operasi.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <span class="w-5 h-5 rounded bg-blue-500/20 text-blue-300 font-mono text-xs font-bold flex items-center justify-center">C</span>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">C</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('C++', 'Standard Template Library (STL), pemrograman berorientasi objek, efisiensi performa, dan algoritma kompetitif.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <span class="px-1 h-5 rounded bg-indigo-500/20 text-indigo-300 font-mono text-[11px] font-bold flex items-center justify-center">C++</span>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">C++</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('JSON', 'Pertukaran data terstruktur antar layanan (REST API), skema konfigurasi aplikasi, serta parsing & serialisasi data.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-brackets-curly text-teal-400 text-base"></i>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">JSON</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>

                            <button onclick="showDetail('Julia', 'Komputasi numerik berkecepatan tinggi, pemodelan matematis, analisis ilmiah, dan multiple dispatch.', 'coding')" class="lang-pill flex items-center justify-between p-3 rounded-xl bg-slate-900/75 hover:bg-gradient-to-r hover:from-sky-500/15 hover:to-teal-500/15 border border-slate-700/70 hover:border-cyan-400/50 transition-all text-left group/btn">
                                <div class="flex items-center gap-2.5">
                                    <i class="fa-solid fa-atom text-purple-400 text-base"></i>
                                    <span class="font-mono text-sm font-semibold text-slate-100 group-hover/btn:text-cyan-300">Julia</span>
                                </div>
                                <i class="fa-solid fa-chevron-right text-[10px] text-slate-500 group-hover/btn:text-cyan-300"></i>
                            </button>
                        </div>
                    </article>

                    <!-- Grid 2 Kolom untuk Topik 2, 3, 4, 5 -->
                    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">

                        <!-- 2. WEB DESIGN -->
                        <article data-category="web-design" class="topic-section rounded-2xl p-5 sm:p-6 bg-gradient-to-b from-slate-800/40 to-slate-900/40 border border-slate-700/60 hover:border-cyan-400/40 transition-all duration-300 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center gap-3 pb-3.5 mb-4 border-b border-slate-700/60">
                                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-400 to-teal-400 flex items-center justify-center text-slate-950 shadow-md shadow-teal-500/20">
                                        <i class="fa-solid fa-palette text-lg"></i>
                                    </div>
                                    <div>
                                        <h2 class="text-lg font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
                                            2. Web Design
                                        </h2>
                                        <p class="text-xs text-slate-400">Estetika antarmuka & tata letak adaptif</p>
                                    </div>
                                </div>

                                <ul class="space-y-2.5 text-sm text-slate-300">
                                    <li onclick="showDetail('UI/UX Design', 'Prinsip hierarki visual, kontras warna, keterbacaan tipografi, dan pengalaman pengguna yang intuitif.', 'web-design')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-wand-magic-sparkles text-sky-400 mr-2"></i> Prinsip UI/UX & Hierarki Visual</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('Responsive Layout', 'Pendekatan mobile-first menggunakan media queries, fluid typography, dan unit relatif agar tampil optimal di semua layar.', 'web-design')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-mobile-screen-button text-teal-400 mr-2"></i> Responsive Layout (Mobile-First)</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('CSS Grid & Flexbox', 'Penyusunan komponen dua dimensi yang presisi dengan CSS Grid serta penyelarasan elemen dinamis menggunakan Flexbox.', 'web-design')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-table-cells-large text-cyan-400 mr-2"></i> CSS Grid & Flexbox Mastery</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('Micro-interactions & Animasi', 'Transisi halus CSS, efek glassmorphism, dan umpan balik visual yang meningkatkan interaksi pengguna.', 'web-design')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-sparkles text-sky-300 mr-2"></i> Animasi & Efek Glassmorphism</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                </ul>
                            </div>
                        </article>

                        <!-- 3. TROUBLESHOOTING -->
                        <article data-category="troubleshooting" class="topic-section rounded-2xl p-5 sm:p-6 bg-gradient-to-b from-slate-800/40 to-slate-900/40 border border-slate-700/60 hover:border-cyan-400/40 transition-all duration-300 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center gap-3 pb-3.5 mb-4 border-b border-slate-700/60">
                                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-teal-500 flex items-center justify-center text-slate-950 shadow-md shadow-cyan-500/20">
                                        <i class="fa-solid fa-screwdriver-wrench text-lg"></i>
                                    </div>
                                    <div>
                                        <h2 class="text-lg font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
                                            3. Troubleshooting
                                        </h2>
                                        <p class="text-xs text-slate-400">Analisis akar masalah & resolusi galat</p>
                                    </div>
                                </div>

                                <ul class="space-y-2.5 text-sm text-slate-300">
                                    <li onclick="showDetail('Code Debugging', 'Penggunaan DevTools, breakpoint, pelacakan stack trace, dan isolasi bug pada aplikasi web maupun skrip.', 'troubleshooting')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-bug-slash text-sky-400 mr-2"></i> Systematic Code Debugging</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('System & Environment Error', 'Menangani konflik dependensi, variabel environment (PATH), permission file, dan error saat proses kompilasi/build.', 'troubleshooting')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-terminal text-teal-400 mr-2"></i> System & Dependency Error Resolution</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('Log Analysis & Diagnostics', 'Membaca log sistem dan konsol untuk mengidentifikasi bottleneck performa maupun kegagalan runtime.', 'troubleshooting')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-file-medical-alt text-cyan-400 mr-2"></i> Log Analysis & Root Cause Finding</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                </ul>
                            </div>
                        </article>

                        <!-- 4. MINIGAME WEB -->
                        <article data-category="minigame" class="topic-section rounded-2xl p-5 sm:p-6 bg-gradient-to-b from-slate-800/40 to-slate-900/40 border border-slate-700/60 hover:border-cyan-400/40 transition-all duration-300 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center gap-3 pb-3.5 mb-4 border-b border-slate-700/60">
                                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-teal-400 to-sky-400 flex items-center justify-center text-slate-950 shadow-md shadow-teal-500/20">
                                        <i class="fa-solid fa-gamepad text-lg"></i>
                                    </div>
                                    <div>
                                        <h2 class="text-lg font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
                                            4. Minigame Web
                                        </h2>
                                        <p class="text-xs text-slate-400">Pengembangan game ringan berbasis browser</p>
                                    </div>
                                </div>

                                <ul class="space-y-2.5 text-sm text-slate-300">
                                    <li onclick="showDetail('Browser-based Games', 'Membangun permainan interaktif yang berjalan langsung di peramban tanpa plugin tambahan.', 'minigame')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-window-maximize text-sky-400 mr-2"></i> Browser-based Interactive Games</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('HTML5 Canvas & Game Loop', 'Rendering grafik 2D, pengaturan frame rate (requestAnimationFrame), deteksi tabrakan (collision detection), dan fisika dasar.', 'minigame')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-paintbrush text-teal-400 mr-2"></i> HTML5 Canvas & Animation Loop</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('DOM Game Logic & State', 'Manajemen skor, level, kontrol keyboard/sentuh, dan logika permainan puzzle atau arcade berbasis DOM.', 'minigame')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-chess-knight text-cyan-400 mr-2"></i> DOM Game Logic & Input Controls</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                </ul>
                            </div>
                        </article>

                        <!-- 5. NETWORKING TROUBLE -->
                        <article data-category="networking" class="topic-section rounded-2xl p-5 sm:p-6 bg-gradient-to-b from-slate-800/40 to-slate-900/40 border border-slate-700/60 hover:border-cyan-400/40 transition-all duration-300 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center gap-3 pb-3.5 mb-4 border-b border-slate-700/60">
                                    <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-sky-400 to-teal-400 flex items-center justify-center text-slate-950 shadow-md shadow-cyan-500/20">
                                        <i class="fa-solid fa-network-wired text-lg"></i>
                                    </div>
                                    <div>
                                        <h2 class="text-lg font-bold bg-gradient-to-r from-white to-slate-300 bg-clip-text text-transparent">
                                            5. Networking Trouble
                                        </h2>
                                        <p class="text-xs text-slate-400">Infrastruktur jaringan & diagnostik konektivitas</p>
                                    </div>
                                </div>

                                <ul class="space-y-2.5 text-sm text-slate-300">
                                    <li onclick="showDetail('Network Topology & IP Addressing', 'Perancangan topologi jaringan lokal, subnetting IPv4, VLAN segmentation, dan pemetaan jalur komunikasi antar perangkat.', 'networking')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-diagram-project text-sky-400 mr-2"></i> Network Topology & Subnetting</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('Routing, Switching & CLI Config', 'Konfigurasi perangkat router dan switch melalui antarmuka CLI, static/dynamic routing, serta manajemen port.', 'networking')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-server text-teal-400 mr-2"></i> Routing/Switching & CLI Config</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                    <li onclick="showDetail('Connectivity Diagnostics', 'Pengujian konektivitas menggunakan ping, traceroute, nslookup, netstat, dan identifikasi packet loss atau gangguan DNS.', 'networking')" class="cursor-pointer p-2.5 rounded-xl bg-slate-900/60 hover:bg-cyan-950/40 border border-slate-800 hover:border-cyan-500/40 flex items-center justify-between transition-all">
                                        <span><i class="fa-solid fa-satellite-dish text-cyan-400 mr-2"></i> Connectivity Diagnostics & DNS Check</span>
                                        <i class="fa-solid fa-circle-info text-slate-500 text-xs"></i>
                                    </li>
                                </ul>
                            </div>
                        </article>

                    </div>
                </div>

                <!-- Interactive Detail Drawer / Inspector Box -->
                <section id="detailInspector" class="rounded-2xl p-5 bg-gradient-to-r from-[#0e1921] via-[#0d1c1d] to-[#0e161d] border border-cyan-500/35 shadow-lg transition-all duration-300">
                    <div class="flex items-start gap-3.5">
                        <div class="w-9 h-9 rounded-lg bg-cyan-500/15 border border-cyan-400/30 flex items-center justify-center text-cyan-300 shrink-0 mt-0.5">
                            <i class="fa-solid fa-lightbulb"></i>
                        </div>
                        <div class="flex-1">
                            <div class="flex items-center justify-between gap-2 mb-1">
                                <h3 id="detailTitle" class="text-sm sm:text-base font-bold text-cyan-300">
                                    Catatan Detail Materi
                                </h3>
                                <span id="detailBadge" class="text-[11px] font-mono px-2 py-0.5 rounded bg-slate-800 text-slate-300 border border-slate-700">
                                    Interaktif
                                </span>
                            </div>
                            <p id="detailDescription" class="text-xs sm:text-sm text-slate-300 leading-relaxed">
                                Klik salah satu bahasa pemrograman atau sub-topik di atas untuk melihat ringkasan materi dan fokus eksplorasi yang dipelajari di repository ini.
                            </p>
                        </div>
                    </div>
                </section>

                <!-- Footer Catatan di dalam README -->
                <footer class="pt-6 border-t border-slate-800/80 flex flex-col sm:flex-row items-center justify-between gap-3 text-xs text-slate-400">
                    <div class="flex items-center gap-2">
                        <span class="inline-block w-2 h-2 rounded-full bg-gradient-to-r from-sky-400 to-teal-400"></span>
                        <span>Terus belajar, mendokumentasikan, dan membangun solusi.</span>
                    </div>
                    <div class="font-mono text-slate-500">
                        Generated for GitHub <span class="text-slate-300">README.md</span>
                    </div>
                </footer>
            </div>

            <!-- RAW MARKDOWN MODE CONTENT (Hidden by default) -->
            <div id="rawMarkdownContainer" class="hidden p-6 sm:p-8 bg-[#090d11]">
                <div class="flex items-center justify-between mb-3">
                    <span class="text-xs font-mono text-cyan-400">Kode Markdown Asli (Siap tempel ke GitHub README.md)</span>
                    <button onclick="copyReadmeMarkdown()" class="text-xs font-mono px-3 py-1 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition">
                        <i class="fa-regular fa-copy mr-1"></i> Salin Teks
                    </button>
                </div>
                <pre id="markdownSourceText" class="p-5 rounded-xl bg-[#05080b] border border-slate-800 text-slate-300 font-mono text-xs sm:text-sm overflow-x-auto leading-relaxed whitespace-pre-wrap"></pre>
            </div>

        </main>
    </div>

    <!-- Toast Notification untuk Feedback Salin -->
    <div id="toastNotification" class="fixed bottom-6 right-6 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="flex items-center gap-3 px-4 py-3 rounded-xl bg-slate-900/95 backdrop-blur-md border border-cyan-400/50 text-slate-100 shadow-2xl shadow-cyan-950/50">
            <div class="w-7 h-7 rounded-lg bg-gradient-to-r from-sky-400 to-teal-400 flex items-center justify-center text-slate-950">
                <i class="fa-solid fa-check text-sm"></i>
            </div>
            <div>
                <p class="text-xs sm:text-sm font-semibold text-white">Berhasil Disalin!</p>
                <p class="text-[11px] text-slate-300">Konten README.md siap ditempel ke GitHub.</p>
            </div>
        </div>
    </div>

    <script>
        // Konten Markdown asli yang sesuai dengan tampilan preview
        const rawReadmeContent = `# Catatan Eksplorasi & Pembelajaran Repository

Selamat datang di dokumentasi pusat! Repository ini berisi kumpulan kode, catatan teknis, studi kasus perbaikan masalah, serta eksperimen interaktif yang saya pelajari dan kembangkan secara bertahap.

---

## 📚 Topik yang Dipelajari

### 1. 💻 Coding & Bahasa Pemrograman
Eksplorasi fundamental algoritma, struktur data, scripting, dan pemrograman sistem menggunakan berbagai bahasa dan format:
- **HTML**: Struktur semantik dokumen web, aksesibilitas, dan integrasi multimedia.
- **JavaScript (JS)**: Manipulasi DOM, Asynchronous programming (\`Async/Await\`, \`Fetch API\`), dan logika interaktif.
- **CSS**: Styling modern, CSS Variables, transisi halus, dan arsitektur stylesheet.
- **Python**: Otomatisasi skrip, pengolahan data, OOP, dan utilitas CLI.
- **C**: Manajemen memori tingkat rendah, pointer, dan dasar arsitektur sistem.
- **C++**: Standard Template Library (STL), pemrograman berorientasi objek, dan efisiensi performa.
- **JSON**: Pertukaran data terstruktur antar layanan (REST API) dan konfigurasi aplikasi.
- **Julia**: Komputasi numerik berkecepatan tinggi, pemodelan matematis, dan analisis ilmiah.

### 2. 🎨 Web Design
- **UI/UX**: Prinsip hierarki visual, kontras warna, tipografi, dan pengalaman pengguna yang intuitif.
- **Responsive Layout**: Pendekatan *mobile-first* agar tampilan optimal di berbagai ukuran layar.
- **CSS Grid & Flexbox**: Penyusunan tata letak komponen dua dimensi dan penyelarasan elemen dinamis.
- **Animasi**: Transisi halus, efek *glassmorphism*, dan mikro-interaksi web.

### 3. 🛠️ Troubleshooting
- **Debugging**: Penggunaan DevTools, pelacakan *stack trace*, dan isolasi bug pada aplikasi.
- **System & Code Error Resolution**: Penanganan konflik dependensi, konfigurasi *environment*, dan analisis log sistem.

### 4. 🎮 Minigame Web
- **Browser-based Games**: Pembuatan permainan ringan yang berjalan langsung di peramban.
- **Canvas & DOM Game Logic**: Rendering grafik 2D dengan HTML5 Canvas, *game loop*, deteksi tabrakan (*collision*), serta manajemen skor dan kontrol input.

### 5. 🌐 Networking Trouble
- **Network Topology**: Perancangan topologi jaringan lokal, subnetting IPv4, dan pemetaan jalur komunikasi.
- **Routing & Switching**: Konfigurasi perangkat jaringan melalui antarmuka CLI dan manajemen lalu lintas data.
- **Connectivity Diagnostics**: Pengujian konektivitas (\`ping\`, \`traceroute\`, \`nslookup\`) serta penyelesaian kendala DNS dan *packet loss*.

---

> *"Terus belajar, mendokumentasikan, dan membangun solusi."*
`;

        // Inisialisasi teks raw markdown saat halaman dimuat
        document.addEventListener('DOMContentLoaded', () => {
            document.getElementById('markdownSourceText').textContent = rawReadmeContent;
        });

        // Fungsi menampilkan detail materi di Inspector Box
        function showDetail(title, description, category) {
            const inspector = document.getElementById('detailInspector');
            const titleEl = document.getElementById('detailTitle');
            const descEl = document.getElementById('detailDescription');
            const badgeEl = document.getElementById('detailBadge');

            const categoryLabels = {
                'coding': 'Coding',
                'web-design': 'Web Design',
                'troubleshooting': 'Troubleshooting',
                'minigame': 'Minigame Web',
                'networking': 'Networking Trouble'
            };

            titleEl.textContent = title;
            descEl.textContent = description;
            badgeEl.textContent = categoryLabels[category] || 'Detail';

            // Efek highlight singkat agar pengguna menyadari perubahan
            inspector.classList.add('ring-2', 'ring-cyan-400/60');
            setTimeout(() => {
                inspector.classList.remove('ring-2', 'ring-cyan-400/60');
            }, 450);
        }

        // Fungsi filter kategori
        function filterCategory(category) {
            const sections = document.querySelectorAll('.topic-section');
            const buttons = document.querySelectorAll('.filter-btn');

            // Update status aktif pada tombol filter
            buttons.forEach(btn => {
                if (btn.dataset.filter === category) {
                    btn.className = 'filter-btn active px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-gradient-to-r from-sky-400/20 to-teal-400/20 text-cyan-300 border border-cyan-400/40';
                } else {
                    btn.className = 'filter-btn px-2.5 py-1 rounded-lg text-xs font-medium transition-all bg-slate-800/60 text-slate-400 border border-slate-700/60 hover:text-slate-200';
                }
            });

            // Tampilkan atau sembunyikan kartu topik
            sections.forEach(sec => {
                if (category === 'all' || sec.dataset.category === category) {
                    sec.classList.remove('hidden');
                } else {
                    sec.classList.add('hidden');
                }
            });
        }

        // Fungsi beralih antara Preview UI dan Raw Markdown
        let isRawView = false;
        function toggleMarkdownView() {
            isRawView = !isRawView;
            const previewEl = document.getElementById('previewContainer');
            const rawEl = document.getElementById('rawMarkdownContainer');
            const toggleText = document.getElementById('toggleViewText');
            const filterBar = document.getElementById('filterBar');

            if (isRawView) {
                previewEl.classList.add('hidden');
                rawEl.classList.remove('hidden');
                filterBar.classList.add('opacity-40', 'pointer-events-none');
                toggleText.textContent = 'Kembali ke Preview';
            } else {
                rawEl.classList.add('hidden');
                previewEl.classList.remove('hidden');
                filterBar.classList.remove('opacity-40', 'pointer-events-none');
                toggleText.textContent = 'Lihat Raw Markdown';
            }
        }

        // Fungsi menyalin Markdown asli ke clipboard
        function copyReadmeMarkdown() {
            const tempTextarea = document.createElement('textarea');
            tempTextarea.value = rawReadmeContent;
            tempTextarea.style.position = 'fixed';
            tempTextarea.style.opacity = '0';
            document.body.appendChild(tempTextarea);
            tempTextarea.select();

            try {
                document.execCommand('copy');
                showToast();
            } catch (err) {
                console.error('Gagal menyalin teks:', err);
            } finally {
                document.body.removeChild(tempTextarea);
            }
        }

        // Menampilkan notifikasi toast
        let toastTimeout;
        function showToast() {
            const toast = document.getElementById('toastNotification');
            toast.classList.remove('translate-y-20', 'opacity-0');
            toast.classList.add('translate-y-0', 'opacity-100');

            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.remove('translate-y-0', 'opacity-100');
                toast.classList.add('translate-y-20', 'opacity-0');
            }, 3000);
        }
    </script>
</body>
</html>
```