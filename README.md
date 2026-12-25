<!DOCTYPE html>
<html lang="id" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <meta name="theme-color" content="#0b1120">
    <meta name="mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-capable" content="yes">
    <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
    <meta name="apple-mobile-web-app-title" content="Elbow Reducer">
    <meta name="description" content="Kalkulator fabrikasi Elbow Reducer dengan gambar teknik 2D, pola bentangan, preview 3D, dan ekspor tabel ordinat.">
    <!-- Inline SVG App Icon -->
    <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%230b1120'/%3E%3Cpath d='M112 400h96v-96c0-79.5 64.5-144 144-144h48V96h-48C217.2 96 112 201.2 112 336v64z' fill='none' stroke='%2306b6d4' stroke-width='36' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E">
    <title>Kalkulator Elbow Reducer - CAD/HUD Fabrication</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & JetBrains Mono -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">
    <!-- Three.js r128 -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <!-- OrbitControls for Three.js r128 -->
    <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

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
                        cad: {
                            bg: '#0b1120',
                            panel: '#0f172a',
                            card: '#1e293b',
                            border: '#334155',
                            cyan: '#06b6d4',
                            sky: '#38bdf8',
                            glow: 'rgba(6, 182, 212, 0.15)',
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #0b1120;
            color: #e2e8f0;
            background-image: 
                linear-gradient(to right, rgba(30, 41, 59, 0.35) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(30, 41, 59, 0.35) 1px, transparent 1px);
            background-size: 24px 24px;
        }

        .cad-blueprint-grid {
            background-color: #090e1a;
            background-image: 
                linear-gradient(to right, rgba(6, 182, 212, 0.08) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(6, 182, 212, 0.08) 1px, transparent 1px),
                linear-gradient(to right, rgba(6, 182, 212, 0.16) 1px, transparent 1px),
                linear-gradient(to bottom, rgba(6, 182, 212, 0.16) 1px, transparent 1px);
            background-size: 16px 16px, 16px 16px, 80px 80px, 80px 80px;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #0f172a;
        }
        ::-webkit-scrollbar-thumb {
            background: #334155;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #06b6d4;
        }

        /* Metallic Input Style */
        .cad-input {
            background: #0b1120;
            border: 1px solid #334155;
            color: #38bdf8;
            font-family: 'JetBrains Mono', monospace;
            transition: all 0.2s ease;
        }
        .cad-input:focus {
            outline: none;
            border-color: #06b6d4;
            box-shadow: 0 0 0 2px rgba(6, 182, 212, 0.2);
        }

        /* Print Styles */
        @media print {
            body {
                background: white !important;
                color: black !important;
            }
            .no-print {
                display: none !important;
            }
            .print-only {
                display: block !important;
            }
            .print-table-container {
                background: white !important;
                border: 1px solid #000 !important;
                color: black !important;
            }
            table th, table td {
                border: 1px solid #cbd5e1 !important;
                color: black !important;
            }
        }
    </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-cyan-500/30 selection:text-cyan-200">

    <!-- Header -->
    <header class="no-print border-b border-slate-800 bg-slate-900/90 backdrop-blur-md sticky top-0 z-40">
        <div class="max-w-[1600px] mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-lg bg-gradient-to-br from-cyan-500 to-blue-600 flex items-center justify-center shadow-lg shadow-cyan-500/20">
                    <svg class="w-6 h-6 text-slate-950" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M4 20h4v-4c0-4.4 3.6-8 8-8h4V4h-4C9.4 4 4 9.4 4 16v4z"/>
                        <path d="M4 16l4 0"/>
                        <path d="M16 4l0 4"/>
                    </svg>
                </div>
                <div>
                    <h1 class="text-base sm:text-lg font-bold tracking-tight text-slate-100 leading-tight flex items-center gap-2">
                        Kalkulator Elbow Reducer
                        <span class="hidden sm:inline-block text-[10px] font-mono uppercase tracking-wider px-2 py-0.5 rounded bg-cyan-500/10 text-cyan-400 border border-cyan-500/30">CAD/HUD v2.0</span>
                    </h1>
                    <p class="text-[11px] sm:text-xs text-slate-400">Fabrikasi Pipa &bull; Segment Reducing Elbow &bull; Pola Bentangan</p>
                </div>
            </div>

            <!-- Unit Selector -->
            <div class="flex items-center gap-2">
                <span class="hidden md:inline text-xs text-slate-400 uppercase tracking-wider font-medium">Satuan:</span>
                <div class="flex bg-slate-950 p-1 rounded-lg border border-slate-800" id="unitSelector">
                    <button type="button" data-unit="mm" class="unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold bg-cyan-500 text-slate-950 transition-all">mm</button>
                    <button type="button" data-unit="cm" class="unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold text-slate-400 hover:text-slate-200 transition-all">cm</button>
                    <button type="button" data-unit="m" class="unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold text-slate-400 hover:text-slate-200 transition-all">m</button>
                    <button type="button" data-unit="in" class="unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold text-slate-400 hover:text-slate-200 transition-all">inchi</button>
                </div>
            </div>
        </div>
    </header>

    <!-- Notification Toast -->
    <div id="toast" class="fixed bottom-5 right-5 z-50 transform translate-y-20 opacity-0 transition-all duration-300 pointer-events-none">
        <div class="bg-slate-900 border border-cyan-500/50 text-cyan-300 px-4 py-3 rounded-lg shadow-xl shadow-cyan-950/50 flex items-center gap-2.5 text-sm font-medium">
            <i data-lucide="check-circle-2" class="w-4 h-4 text-cyan-400"></i>
            <span id="toastMsg">Berhasil disalin!</span>
        </div>
    </div>

    <!-- Main Content -->
    <main class="flex-1 max-w-[1600px] w-full mx-auto p-4 sm:p-6 grid grid-cols-1 lg:grid-cols-12 gap-5">
        
        <!-- LEFT PANEL: Input Parameter -->
        <aside class="no-print lg:col-span-4 xl:col-span-3 space-y-4">
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl shadow-xl overflow-hidden">
                <div class="px-4 py-3 border-b border-slate-800 bg-slate-950/50 flex items-center justify-between">
                    <h2 class="text-xs font-bold uppercase tracking-wider text-cyan-400 flex items-center gap-2">
                        <i data-lucide="sliders-horizontal" class="w-4 h-4"></i>
                        Parameter Geometri
                    </h2>
                    <button id="btnReset" class="text-[11px] text-slate-400 hover:text-cyan-400 flex items-center gap-1 transition-colors" title="Reset ke nilai default">
                        <i data-lucide="rotate-ccw" class="w-3 h-3"></i> Reset
                    </button>
                </div>

                <div class="p-4 space-y-4">
                    <!-- Ujung 1 (Besar) -->
                    <div class="p-3 rounded-lg bg-slate-950/60 border border-slate-800/80 space-y-2.5">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-semibold text-slate-200">Ujung 1 (Diameter Besar)</span>
                            <div class="flex bg-slate-900 rounded p-0.5 border border-slate-800 text-[10px]">
                                <button type="button" id="modeD1" class="px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold">OD (D1)</button>
                                <button type="button" id="modeK1" class="px-2 py-0.5 rounded text-slate-400 hover:text-slate-200">Keliling</button>
                            </div>
                        </div>
                        <div class="relative">
                            <input type="number" id="inputD1" value="600" min="1" step="any" class="cad-input w-full rounded-lg px-3 py-2 text-sm pr-12">
                            <span class="unit-label absolute right-3 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-500">mm</span>
                        </div>
                        <div class="flex justify-between text-[11px] font-mono text-slate-400">
                            <span id="subInfo1Label">Keliling 1:</span>
                            <span id="subInfo1Val" class="text-cyan-400">1884.96 mm</span>
                        </div>
                    </div>

                    <!-- Ujung 2 (Kecil) -->
                    <div class="p-3 rounded-lg bg-slate-950/60 border border-slate-800/80 space-y-2.5">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-semibold text-slate-200">Ujung 2 (Diameter Kecil)</span>
                            <div class="flex bg-slate-900 rounded p-0.5 border border-slate-800 text-[10px]">
                                <button type="button" id="modeD2" class="px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold">OD (D2)</button>
                                <button type="button" id="modeK2" class="px-2 py-0.5 rounded text-slate-400 hover:text-slate-200">Keliling</button>
                            </div>
                        </div>
                        <div class="relative">
                            <input type="number" id="inputD2" value="300" min="1" step="any" class="cad-input w-full rounded-lg px-3 py-2 text-sm pr-12">
                            <span class="unit-label absolute right-3 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-500">mm</span>
                        </div>
                        <div class="flex justify-between text-[11px] font-mono text-slate-400">
                            <span id="subInfo2Label">Keliling 2:</span>
                            <span id="subInfo2Val" class="text-cyan-400">942.48 mm</span>
                        </div>
                    </div>

                    <!-- Grid 2 kolom untuk Sudut & Segmen -->
                    <div class="grid grid-cols-2 gap-3">
                        <div class="space-y-1.5">
                            <label for="inputAngle" class="block text-xs font-medium text-slate-300">Sudut Total (&theta;)</label>
                            <div class="relative">
                                <input type="number" id="inputAngle" value="90" min="5" max="180" step="1" class="cad-input w-full rounded-lg px-3 py-2 text-sm pr-8">
                                <span class="absolute right-3 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-500">&deg;</span>
                            </div>
                        </div>
                        <div class="space-y-1.5">
                            <label for="inputSegments" class="block text-xs font-medium text-slate-300">Jml Segmen (N)</label>
                            <input type="number" id="inputSegments" value="4" min="2" max="16" step="1" class="cad-input w-full rounded-lg px-3 py-2 text-sm">
                        </div>
                    </div>

                    <!-- Centerline Radius -->
                    <div class="space-y-1.5">
                        <label for="inputRadius" class="block text-xs font-medium text-slate-300">Radius Tengah / Centerline (R)</label>
                        <div class="relative">
                            <input type="number" id="inputRadius" value="600" min="50" step="any" class="cad-input w-full rounded-lg px-3 py-2 text-sm pr-12">
                            <span class="unit-label absolute right-3 top-1/2 -translate-y-1/2 text-xs font-mono text-slate-500">mm</span>
                        </div>
                        <p id="radiusWarning" class="hidden text-[11px] text-amber-400 flex items-center gap-1">
                            <i data-lucide="alert-triangle" class="w-3 h-3"></i>
                            Radius sebaiknya &gt; D1/2 agar sisi perut tidak terlipat.
                        </p>
                    </div>

                    <!-- Opsi Tambahan -->
                    <div class="grid grid-cols-2 gap-3 pt-1 border-t border-slate-800/80">
                        <div class="space-y-1.5">
                            <label for="inputTangent" class="block text-[11px] font-medium text-slate-400">Tinggi Pondasi (Ext)</label>
                            <div class="relative">
                                <input type="number" id="inputTangent" value="0" min="0" step="any" class="cad-input w-full rounded-lg px-3 py-1.5 text-sm pr-10">
                                <span class="unit-label absolute right-2.5 top-1/2 -translate-y-1/2 text-[10px] font-mono text-slate-500">mm</span>
                            </div>
                        </div>
                        <div class="space-y-1.5">
                            <label for="inputDivisions" class="block text-[11px] font-medium text-slate-400">Pembagian Ordinat</label>
                            <select id="inputDivisions" class="cad-input w-full rounded-lg px-2.5 py-1.5 text-sm cursor-pointer">
                                <option value="12" selected>12 divisi (0-12)</option>
                                <option value="8">8 divisi (0-8)</option>
                                <option value="16">16 divisi (0-16)</option>
                                <option value="24">24 divisi (0-24)</option>
                            </select>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Ringkasan Kalkulasi Cepat -->
            <div class="bg-slate-900/90 border border-slate-800 rounded-xl p-4 space-y-3 shadow-xl">
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300 flex items-center gap-2">
                    <i data-lucide="calculator" class="w-4 h-4 text-cyan-400"></i>
                    Ringkasan Fabrikasi
                </h3>
                <div class="grid grid-cols-2 gap-2.5">
                    <div class="bg-slate-950/70 border border-slate-800/80 rounded-lg p-2.5">
                        <div class="text-[10px] uppercase text-slate-500 tracking-wide">Sudut Mitre (&beta;)</div>
                        <div id="sumMitreAngle" class="text-base font-mono font-bold text-cyan-400 mt-0.5">11.25&deg;</div>
                    </div>
                    <div class="bg-slate-950/70 border border-slate-800/80 rounded-lg p-2.5">
                        <div class="text-[10px] uppercase text-slate-500 tracking-wide">Bukaan Tengah</div>
                        <div id="sumSegAngle" class="text-base font-mono font-bold text-sky-400 mt-0.5">22.50&deg;</div>
                    </div>
                    <div class="bg-slate-950/70 border border-slate-800/80 rounded-lg p-2.5">
                        <div class="text-[10px] uppercase text-slate-500 tracking-wide">Panjang Punggung</div>
                        <div id="sumBackTotal" class="text-sm font-mono font-bold text-slate-200 mt-0.5">-</div>
                    </div>
                    <div class="bg-slate-950/70 border border-slate-800/80 rounded-lg p-2.5">
                        <div class="text-[10px] uppercase text-slate-500 tracking-wide">Panjang Perut</div>
                        <div id="sumThroatTotal" class="text-sm font-mono font-bold text-slate-200 mt-0.5">-</div>
                    </div>
                    <div class="bg-slate-950/70 border border-slate-800/80 rounded-lg p-2.5 col-span-2 flex items-center justify-between">
                        <div>
                            <div class="text-[10px] uppercase text-slate-500 tracking-wide">Est. Luas Material</div>
                            <div id="sumAreaTotal" class="text-base font-mono font-bold text-emerald-400 mt-0.5">- m&sup2;</div>
                        </div>
                        <div class="text-right">
                            <div class="text-[10px] uppercase text-slate-500 tracking-wide">L MAX / P (Seg.1)</div>
                            <div id="sumLMax" class="text-xs font-mono font-semibold text-slate-300 mt-0.5">-</div>
                        </div>
                    </div>
                </div>
            </div>
        </aside>

        <!-- RIGHT PANEL: Visualisasi Tabs -->
        <section class="lg:col-span-8 xl:col-span-9 flex flex-col gap-4 min-w-0">
            <!-- Tab Navigation -->
            <div class="no-print flex flex-wrap gap-2 bg-slate-900/90 border border-slate-800 p-1.5 rounded-xl">
                <button data-tab="tab2d" class="tab-btn flex-1 min-w-[130px] flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-cyan-500 text-slate-950 shadow-lg shadow-cyan-500/20 transition-all">
                    <i data-lucide="drafting-compass" class="w-4 h-4"></i>
                    <span>Gambar 2D (SVG)</span>
                </button>
                <button data-tab="tabPattern" class="tab-btn flex-1 min-w-[130px] flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-400 hover:text-slate-100 hover:bg-slate-800/60 transition-all">
                    <i data-lucide="scissors" class="w-4 h-4"></i>
                    <span>Pola Bentangan</span>
                </button>
                <button data-tab="tab3d" class="tab-btn flex-1 min-w-[130px] flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-400 hover:text-slate-100 hover:bg-slate-800/60 transition-all">
                    <i data-lucide="box" class="w-4 h-4"></i>
                    <span>Preview 3D</span>
                </button>
                <button data-tab="tabTable" class="tab-btn flex-1 min-w-[130px] flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-400 hover:text-slate-100 hover:bg-slate-800/60 transition-all">
                    <i data-lucide="table-2" class="w-4 h-4"></i>
                    <span>Tabel Ordinat</span>
                </button>
            </div>

            <!-- Tab Content Container -->
            <div class="flex-1 bg-slate-900/90 border border-slate-800 rounded-xl overflow-hidden shadow-2xl flex flex-col min-h-[540px]">
                
                <!-- TAB 1: Gambar Teknik 2D (SVG) -->
                <div id="tab2d" class="tab-panel flex-1 flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-800 bg-slate-950/50 flex flex-wrap items-center justify-between gap-2">
                        <div class="text-xs font-mono text-cyan-400 uppercase tracking-wider flex items-center gap-2">
                            <span class="w-2 h-2 rounded-full bg-cyan-400 animate-pulse"></span>
                            Tampak Samping (Elevation View) - Skala Otomatis
                        </div>
                        <div class="flex items-center gap-3 text-[11px] font-mono text-slate-400">
                            <span class="flex items-center gap-1.5"><span class="w-3 h-0.5 bg-cyan-400 inline-block"></span> Kontur</span>
                            <span class="flex items-center gap-1.5"><span class="w-3 h-0.5 border-t border-dashed border-amber-400 inline-block"></span> Centerline</span>
                            <span class="flex items-center gap-1.5"><span class="w-3 h-0.5 bg-rose-400 inline-block"></span> Mitre Cut</span>
                        </div>
                    </div>
                    <div class="flex-1 cad-blueprint-grid relative p-4 flex items-center justify-center min-h-[460px]">
                        <svg id="svg2d" class="w-full h-full max-h-[520px]" viewBox="0 0 800 560" preserveAspectRatio="xMidYMid meet">
                            <!-- Rendered by JS -->
                        </svg>
                    </div>
                </div>

                <!-- TAB 2: Pola Bentangan / Flat Pattern (Canvas) -->
                <div id="tabPattern" class="tab-panel hidden flex-1 flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-800 bg-slate-950/50 flex flex-wrap items-center justify-between gap-3">
                        <div class="flex items-center gap-2 flex-wrap">
                            <label for="selectPatternSeg" class="text-xs text-slate-400">Pilih Segmen:</label>
                            <select id="selectPatternSeg" class="cad-input rounded-lg px-2.5 py-1 text-xs font-semibold cursor-pointer">
                                <!-- Options populated by JS -->
                            </select>
                            <div class="flex bg-slate-950 p-0.5 rounded-lg border border-slate-800 text-[11px] ml-1">
                                <button type="button" id="btnHalfPattern" class="px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 transition-colors">1/2 Bukaan (180&deg;)</button>
                                <button type="button" id="btnFullPattern" class="px-2.5 py-1 rounded bg-cyan-500 text-slate-950 font-semibold transition-colors">Bukaan Penuh (360&deg;)</button>
                            </div>
                        </div>
                        <button type="button" id="btnDownloadPNG" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-cyan-500 hover:text-slate-950 text-cyan-400 border border-cyan-500/30 text-xs font-semibold flex items-center gap-1.5 transition-all">
                            <i data-lucide="download" class="w-3.5 h-3.5"></i>
                            Unduh PNG
                        </button>
                    </div>
                    <div id="patternInfoBar" class="px-4 py-2 bg-slate-950/70 border-b border-slate-800/80 flex flex-wrap gap-x-6 gap-y-1 text-[11px] font-mono text-slate-300">
                        <!-- Populated by JS -->
                    </div>
                    <div class="flex-1 cad-blueprint-grid relative p-4 flex flex-col items-center justify-center overflow-auto min-h-[440px]">
                        <canvas id="patternCanvas" class="max-w-full rounded border border-slate-800/80 shadow-inner"></canvas>
                    </div>
                </div>

                <!-- TAB 3: Preview 3D Interaktif (Three.js) -->
                <div id="tab3d" class="tab-panel hidden flex-1 flex flex-col">
                    <div class="px-4 py-3 border-b border-slate-800 bg-slate-950/50 flex flex-wrap items-center justify-between gap-2">
                        <div class="flex flex-wrap items-center gap-1.5">
                            <span class="text-[11px] text-slate-400 mr-1 hidden sm:inline">Preset:</span>
                            <button type="button" data-view="iso" class="view3d-btn px-2.5 py-1 rounded-md bg-slate-800 hover:bg-cyan-500/20 hover:text-cyan-300 text-slate-200 border border-slate-700 text-[11px] font-semibold transition-all">Isometrik</button>
                            <button type="button" data-view="front" class="view3d-btn px-2.5 py-1 rounded-md bg-slate-800 hover:bg-cyan-500/20 hover:text-cyan-300 text-slate-200 border border-slate-700 text-[11px] font-semibold transition-all">Depan</button>
                            <button type="button" data-view="side" class="view3d-btn px-2.5 py-1 rounded-md bg-slate-800 hover:bg-cyan-500/20 hover:text-cyan-300 text-slate-200 border border-slate-700 text-[11px] font-semibold transition-all">Samping</button>
                            <button type="button" data-view="top" class="view3d-btn px-2.5 py-1 rounded-md bg-slate-800 hover:bg-cyan-500/20 hover:text-cyan-300 text-slate-200 border border-slate-700 text-[11px] font-semibold transition-all">Atas</button>
                        </div>
                        <div class="flex flex-wrap items-center gap-1.5">
                            <button type="button" id="btnToggleWireframe" class="px-2.5 py-1 rounded-md bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-[11px] font-semibold flex items-center gap-1 transition-all">
                                <i data-lucide="grid" class="w-3.5 h-3.5 text-cyan-400"></i>
                                Wireframe
                            </button>
                            <button type="button" id="btnToggleTransparent" class="px-2.5 py-1 rounded-md bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-[11px] font-semibold flex items-center gap-1 transition-all">
                                <i data-lucide="layers" class="w-3.5 h-3.5 text-cyan-400"></i>
                                Transparan
                            </button>
                            <button type="button" id="btnResetCamera" class="px-2.5 py-1 rounded-md bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-[11px] font-semibold flex items-center gap-1 transition-all">
                                <i data-lucide="video" class="w-3.5 h-3.5 text-cyan-400"></i>
                                Reset
                            </button>
                        </div>
                    </div>
                    <div id="canvas3dContainer" class="flex-1 relative bg-[#070b14] min-h-[480px] w-full overflow-hidden">
                        <div class="absolute bottom-3 left-3 z-10 pointer-events-none px-2.5 py-1 rounded bg-slate-950/75 border border-slate-800 text-[10px] font-mono text-slate-400">
                            Seret untuk putar &bull; Scroll/Pinch untuk zoom
                        </div>
                    </div>
                </div>

                <!-- TAB 4: Tabel Ordinat & Ekspor -->
                <div id="tabTable" class="tab-panel hidden flex-1 flex flex-col">
                    <div class="no-print px-4 py-3 border-b border-slate-800 bg-slate-950/50 flex flex-wrap items-center justify-between gap-2">
                        <div class="text-xs font-mono text-cyan-400 uppercase tracking-wider flex items-center gap-2">
                            <i data-lucide="table-2" class="w-4 h-4"></i>
                            Data Segmen &amp; Tabel Ordinat
                        </div>
                        <div class="flex flex-wrap items-center gap-2">
                            <button type="button" id="btnCopyCSV" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-xs font-semibold flex items-center gap-1.5 transition-all">
                                <i data-lucide="copy" class="w-3.5 h-3.5 text-cyan-400"></i>
                                Salin CSV
                            </button>
                            <button type="button" id="btnDownloadCSV" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-cyan-500 hover:text-slate-950 text-cyan-400 border border-cyan-500/30 text-xs font-semibold flex items-center gap-1.5 transition-all">
                                <i data-lucide="download" class="w-3.5 h-3.5"></i>
                                Unduh CSV
                            </button>
                            <button type="button" onclick="window.print()" class="px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 text-xs font-semibold flex items-center gap-1.5 transition-all">
                                <i data-lucide="printer" class="w-3.5 h-3.5 text-cyan-400"></i>
                                Cetak
                            </button>
                        </div>
                    </div>
                    <div class="flex-1 p-4 space-y-5 overflow-auto print-table-container">
                        <div>
                            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-2">Ringkasan Dimensi per Segmen</h3>
                            <div class="overflow-x-auto rounded-lg border border-slate-800">
                                <table id="segmentSummaryTable" class="w-full text-left text-xs font-mono whitespace-nowrap">
                                    <!-- Populated by JS -->
                                </table>
                            </div>
                        </div>
                        <div>
                            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-300 mb-2">Tabel Tinggi Ordinat (X0 - Xn)</h3>
                            <div class="overflow-x-auto rounded-lg border border-slate-800">
                                <table id="ordinatesTable" class="w-full text-left text-xs font-mono whitespace-nowrap">
                                    <!-- Populated by JS -->
                                </table>
                            </div>
                        </div>
                    </div>
                </div>

            </div>
        </section>
    </main>

    <script>
        // Initialize Lucide icons
        lucide.createIcons();

        // Conversion factors relative to millimeters (mm)
        const UNIT_FACTORS = {
            mm: 1,
            cm: 10,
            m: 1000,
            in: 25.4
        };

        const UNIT_DECIMALS = {
            mm: 1,
            cm: 2,
            m: 4,
            in: 3
        };

        // Application State
        const state = {
            unit: 'mm',
            mode1: 'D', // 'D' or 'K'
            mode2: 'D', // 'D' or 'K'
            D1_mm: 600,
            D2_mm: 300,
            totalAngle: 90,
            R_mm: 600,
            N: 4,
            tangent_mm: 0,
            divisions: 12,
            patternFull: true,
            selectedSegmentIndex: 0,
            wireframe: false,
            transparent: false,
            calculated: null
        };

        // DOM Elements
        const els = {
            inputD1: document.getElementById('inputD1'),
            inputD2: document.getElementById('inputD2'),
            inputAngle: document.getElementById('inputAngle'),
            inputSegments: document.getElementById('inputSegments'),
            inputRadius: document.getElementById('inputRadius'),
            inputTangent: document.getElementById('inputTangent'),
            inputDivisions: document.getElementById('inputDivisions'),
            modeD1: document.getElementById('modeD1'),
            modeK1: document.getElementById('modeK1'),
            modeD2: document.getElementById('modeD2'),
            modeK2: document.getElementById('modeK2'),
            subInfo1Label: document.getElementById('subInfo1Label'),
            subInfo1Val: document.getElementById('subInfo1Val'),
            subInfo2Label: document.getElementById('subInfo2Label'),
            subInfo2Val: document.getElementById('subInfo2Val'),
            radiusWarning: document.getElementById('radiusWarning'),
            sumMitreAngle: document.getElementById('sumMitreAngle'),
            sumSegAngle: document.getElementById('sumSegAngle'),
            sumBackTotal: document.getElementById('sumBackTotal'),
            sumThroatTotal: document.getElementById('sumThroatTotal'),
            sumAreaTotal: document.getElementById('sumAreaTotal'),
            sumLMax: document.getElementById('sumLMax'),
            selectPatternSeg: document.getElementById('selectPatternSeg'),
            patternInfoBar: document.getElementById('patternInfoBar'),
            svg2d: document.getElementById('svg2d'),
            patternCanvas: document.getElementById('patternCanvas'),
            segmentSummaryTable: document.getElementById('segmentSummaryTable'),
            ordinatesTable: document.getElementById('ordinatesTable'),
            btnHalfPattern: document.getElementById('btnHalfPattern'),
            btnFullPattern: document.getElementById('btnFullPattern'),
            btnDownloadPNG: document.getElementById('btnDownloadPNG'),
            btnCopyCSV: document.getElementById('btnCopyCSV'),
            btnDownloadCSV: document.getElementById('btnDownloadCSV'),
            btnReset: document.getElementById('btnReset'),
            btnToggleWireframe: document.getElementById('btnToggleWireframe'),
            btnToggleTransparent: document.getElementById('btnToggleTransparent'),
            btnResetCamera: document.getElementById('btnResetCamera'),
            canvas3dContainer: document.getElementById('canvas3dContainer'),
            toast: document.getElementById('toast'),
            toastMsg: document.getElementById('toastMsg')
        };

        // Helper: Show Toast
        let toastTimer = null;
        function showToast(msg) {
            els.toastMsg.textContent = msg;
            els.toast.classList.remove('translate-y-20', 'opacity-0');
            els.toast.classList.add('translate-y-0', 'opacity-100');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                els.toast.classList.add('translate-y-20', 'opacity-0');
                els.toast.classList.remove('translate-y-0', 'opacity-100');
            }, 2500);
        }

        // Helper: Format mm to active unit
        function fromMm(valMm, decimalsOverride = null) {
            const val = valMm / UNIT_FACTORS[state.unit];
            const dec = decimalsOverride !== null ? decimalsOverride : UNIT_DECIMALS[state.unit];
            return Number.isFinite(val) ? val.toFixed(dec) : '0';
        }

        // Helper: Safe parseFloat
        function safeFloat(val, fallback = 0) {
            const n = parseFloat(val);
            return Number.isFinite(n) && n >= 0 ? n : fallback;
        }

        // Calculation Engine
        function calculateGeometry() {
            const f = UNIT_FACTORS[state.unit];
            
            const raw1 = Math.max(1, safeFloat(els.inputD1.value, 600 / f));
            const raw2 = Math.max(1, safeFloat(els.inputD2.value, 300 / f));
            
            state.D1_mm = (state.mode1 === 'D' ? raw1 : raw1 / Math.PI) * f;
            state.D2_mm = (state.mode2 === 'D' ? raw2 : raw2 / Math.PI) * f;
            state.totalAngle = Math.min(180, Math.max(5, safeFloat(els.inputAngle.value, 90)));
            state.N = Math.min(16, Math.max(2, Math.round(safeFloat(els.inputSegments.value, 4))));
            state.R_mm = Math.max(10, safeFloat(els.inputRadius.value, 600 / f) * f);
            state.tangent_mm = Math.max(0, safeFloat(els.inputTangent.value, 0) * f);
            state.divisions = parseInt(els.inputDivisions.value, 10) || 12;

            // Sub-info labels
            if (state.mode1 === 'D') {
                els.subInfo1Label.textContent = 'Keliling 1:';
                els.subInfo1Val.textContent = `${fromMm(state.D1_mm * Math.PI)} ${state.unit}`;
            } else {
                els.subInfo1Label.textContent = 'Diameter 1:';
                els.subInfo1Val.textContent = `${fromMm(state.D1_mm)} ${state.unit}`;
            }

            if (state.mode2 === 'D') {
                els.subInfo2Label.textContent = 'Keliling 2:';
                els.subInfo2Val.textContent = `${fromMm(state.D2_mm * Math.PI)} ${state.unit}`;
            } else {
                els.subInfo2Label.textContent = 'Diameter 2:';
                els.subInfo2Val.textContent = `${fromMm(state.D2_mm)} ${state.unit}`;
            }

            // Radius Warning
            const maxR = Math.max(state.D1_mm, state.D2_mm) / 2;
            if (state.R_mm <= maxR) {
                els.radiusWarning.classList.remove('hidden');
            } else {
                els.radiusWarning.classList.add('hidden');
            }

            // Angles
            const betaDeg = state.totalAngle / (2 * state.N); // Mitre cut angle
            const betaRad = betaDeg * (Math.PI / 180);
            const tanBeta = Math.tan(betaRad);
            const segSweepDeg = 2 * betaDeg;

            // Generate segments
            const segments = [];
            let totalBack = 0;
            let totalThroat = 0;
            let totalAreaM2 = 0;

            for (let i = 0; i < state.N; i++) {
                const tStart = i / state.N;
                const tEnd = (i + 1) / state.N;

                // Linear diameter transition
                const dStart = state.D1_mm + (state.D2_mm - state.D1_mm) * tStart;
                const dEnd = state.D1_mm + (state.D2_mm - state.D1_mm) * tEnd;
                const dMid = (dStart + dEnd) / 2;

                // Angle factor: end segments have 1 mitre cut (if flat ends), middle segments have 2
                // Standard reducing segment elbow: all segments act as mitred frustum sections
                // Centerline length of segment i
                const extStart = (i === 0) ? state.tangent_mm : 0;
                const extEnd = (i === state.N - 1) ? state.tangent_mm : 0;
                const centerLen = 2 * state.R_mm * tanBeta;

                const rMid = dMid / 2;
                const backLen = 2 * (state.R_mm + rMid) * tanBeta;
                const throatLen = 2 * (state.R_mm - rMid) * tanBeta;

                totalBack += backLen + extStart + extEnd;
                totalThroat += throatLen + extStart + extEnd;

                // Surface area in m² (circumference * centerline length / 1,000,000)
                const circum = Math.PI * dMid;
                const segCenterTotal = centerLen + extStart + extEnd;
                const areaM2 = (circum * segCenterTotal) / 1000000;
                totalAreaM2 += areaM2;

                // Ordinates: 0 = throat (inner, cos(0) = 1 -> min), div/2 = back (outer, cos(pi) = -1 -> max)
                const ordinates = [];
                for (let k = 0; k <= state.divisions; k++) {
                    const theta = (k / state.divisions) * Math.PI * 2;
                    const lenAtK = 2 * (state.R_mm - rMid * Math.cos(theta)) * tanBeta + extStart + extEnd;
                    ordinates.push({
                        index: k,
                        deg: Math.round((k / state.divisions) * 360),
                        len: Math.max(0, lenAtK)
                    });
                }

                segments.push({
                    index: i + 1,
                    dStart,
                    dEnd,
                    dMid,
                    centerLen: segCenterTotal,
                    backLen: backLen + extStart + extEnd,
                    throatLen: Math.max(0, throatLen + extStart + extEnd),
                    extStart,
                    extEnd,
                    circumference: circum,
                    areaM2,
                    ordinates
                });
            }

            state.calculated = {
                betaDeg,
                betaRad,
                segSweepDeg,
                segments,
                totalBack,
                totalThroat,
                totalAreaM2
            };

            // Update Summary UI
            els.sumMitreAngle.textContent = `${betaDeg.toFixed(2)}°`;
            els.sumSegAngle.textContent = `${segSweepDeg.toFixed(2)}°`;
            els.sumBackTotal.textContent = `${fromMm(totalBack)} ${state.unit}`;
            els.sumThroatTotal.textContent = `${fromMm(totalThroat)} ${state.unit}`;
            els.sumAreaTotal.textContent = `${totalAreaM2.toFixed(3)} m²`;
            if (segments.length > 0) {
                els.sumLMax.textContent = `${fromMm(segments[0].circumference)} / ${fromMm(segments[0].backLen)} ${state.unit}`;
            }

            // Update Segment Selector Dropdown
            const prevIdx = state.selectedSegmentIndex;
            els.selectPatternSeg.innerHTML = '';
            segments.forEach((seg, idx) => {
                const opt = document.createElement('option');
                opt.value = idx;
                opt.textContent = `Segmen ${seg.index} (Ø${fromMm(seg.dStart, 0)} → Ø${fromMm(seg.dEnd, 0)} ${state.unit})`;
                els.selectPatternSeg.appendChild(opt);
            });
            state.selectedSegmentIndex = prevIdx < segments.length ? prevIdx : 0;
            els.selectPatternSeg.value = state.selectedSegmentIndex;

            // Render all views
            render2DSVG();
            renderPatternCanvas();
            renderTables();
            update3DModel();
        }

        // TAB 1: Render 2D SVG Elevation View
        function render2DSVG() {
            const svg = els.svg2d;
            const c = state.calculated;
            if (!c) return;

            const R = state.R_mm;
            const N = state.N;
            const totalRad = state.totalAngle * (Math.PI / 180);
            const segRad = totalRad / N;
            const tanHalf = Math.tan(segRad / 2);

            // Compute joint centers along the arc & tangent points
            // Center of curvature at (0, 0). Start angle = 0 (positive X axis, pipe goes up)
            const points = [];
            for (let i = 0; i <= N; i++) {
                const ang = i * segRad;
                const d = state.D1_mm + (state.D2_mm - state.D1_mm) * (i / N);
                const r = d / 2;
                const cx = R * Math.cos(ang);
                const cy = R * Math.sin(ang);
                const ox = (R + r) * Math.cos(ang);
                const oy = (R + r) * Math.sin(ang);
                const ix = (R - r) * Math.cos(ang);
                const iy = (R - r) * Math.sin(ang);
                points.push({ cx, cy, ox, oy, ix, iy, d, r, ang });
            }

            // Compute bounding box for auto-scaling
            let minX = 0, maxX = 0, minY = 0, maxY = 0;
            points.forEach(p => {
                minX = Math.min(minX, p.ix, p.ox, 0);
                maxX = Math.max(maxX, p.ix, p.ox);
                minY = Math.min(minY, p.iy, p.oy, 0);
                maxY = Math.max(maxY, p.iy, p.oy);
            });

            const pad = Math.max(maxX - minX, maxY - minY) * 0.22;
            const viewW = (maxX - minX) + pad * 2;
            const viewH = (maxY - minY) + pad * 2;
            const scale = Math.min(680 / viewW, 460 / viewH);

            const transformX = (x) => 100 + (x - minX + pad * 0.5) * scale;
            const transformY = (y) => 480 - (y - minY + pad * 0.3) * scale;

            let html = `
                <defs>
                    <marker id="arrow" viewBox="0 0 10 10" refX="5" refY="5" markerWidth="5" markerHeight="5" orient="auto-start-reverse">
                        <path d="M 0 1 L 10 5 L 0 9 z" fill="#38bdf8" />
                    </marker>
                </defs>
            `;

            // Center of curvature crosshair
            const c0x = transformX(0);
            const c0y = transformY(0);
            html += `<line x1="${c0x - 8}" y1="${c0y}" x2="${c0x + 8}" y2="${c0y}" stroke="#64748b" stroke-width="1"/>`;
            html += `<line x1="${c0x}" y1="${c0y - 8}" x2="${c0x}" y2="${c0y + 8}" stroke="#64748b" stroke-width="1"/>`;

            // Draw segments as polygons
            for (let i = 0; i < N; i++) {
                const p1 = points[i];
                const p2 = points[i + 1];
                const fill = i % 2 === 0 ? 'rgba(6, 182, 212, 0.12)' : 'rgba(56, 189, 248, 0.08)';
                const pts = [
                    `${transformX(p1.ix)},${transformY(p1.iy)}`,
                    `${transformX(p1.ox)},${transformY(p1.oy)}`,
                    `${transformX(p2.ox)},${transformY(p2.oy)}`,
                    `${transformX(p2.ix)},${transformY(p2.iy)}`
                ].join(' ');
                html += `<polygon points="${pts}" fill="${fill}" stroke="#06b6d4" stroke-width="2" />`;

                // Centerline per segment
                html += `<line x1="${transformX(p1.cx)}" y1="${transformY(p1.cy)}" x2="${transformX(p2.cx)}" y2="${transformY(p2.cy)}" stroke="#fbbf24" stroke-width="1.5" stroke-dasharray="6,4" />`;

                // Mitre cut lines at joints
                html += `<line x1="${transformX(p2.ix)}" y1="${transformY(p2.iy)}" x2="${transformX(p2.ox)}" y2="${transformY(p2.oy)}" stroke="#fb7185" stroke-width="1.5" />`;

                // Segment label
                const lx = transformX((p1.cx + p2.cx) / 2);
                const ly = transformY((p1.cy + p2.cy) / 2);
                html += `<text x="${lx}" y="${ly}" fill="#e2e8f0" font-size="11" font-family="JetBrains Mono, monospace" text-anchor="middle" dominant-baseline="middle">S${i + 1}</text>`;
            }

            // Radius dimension line
            const midAng = totalRad / 2;
            const rmx = transformX(R * Math.cos(midAng));
            const rmy = transformY(R * Math.sin(midAng));
            html += `<line x1="${c0x}" y1="${c0y}" x2="${rmx}" y2="${rmy}" stroke="#38bdf8" stroke-width="1" stroke-dasharray="4,4" marker-end="url(#arrow)" />`;
            html += `<text x="${(c0x + rmx) / 2}" y="${(c0y + rmy) / 2 - 8}" fill="#38bdf8" font-size="12" font-family="JetBrains Mono, monospace" text-anchor="middle">R=${fromMm(R)} ${state.unit}</text>`;

            // End diameter labels
            const pStart = points[0];
            const pEnd = points[N];
            html += `<text x="${transformX(pStart.cx)}" y="${transformY(pStart.cy) + 22}" fill="#22d3ee" font-size="12" font-weight="bold" font-family="JetBrains Mono, monospace" text-anchor="middle">Ø${fromMm(state.D1_mm)} ${state.unit}</text>`;
            html += `<text x="${transformX(pEnd.cx) - 24}" y="${transformY(pEnd.cy) - 10}" fill="#22d3ee" font-size="12" font-weight="bold" font-family="JetBrains Mono, monospace" text-anchor="end">Ø${fromMm(state.D2_mm)} ${state.unit}</text>`;

            svg.innerHTML = html;
        }

        // TAB 2: Render Flat Pattern Canvas (Mirror +Y / -Y Chart matching reference)
        function renderPatternCanvas() {
            const c = state.calculated;
            if (!c) return;
            const seg = c.segments[state.selectedSegmentIndex];
            if (!seg) return;

            const canvas = els.patternCanvas;
            const ctx = canvas.getContext('2d');

            const isFull = state.patternFull;
            const rawOrds = isFull ? seg.ordinates : seg.ordinates.slice(0, Math.floor(state.divisions / 2) + 1);
            const totalCircumference = isFull ? seg.circumference : seg.circumference / 2;
            const maxIdx = rawOrds.length - 1;

            // Shift ordinates so phase starts at centerline (0), peaks at 90°, centerline at 180°, valley at 270°, centerline at 360° (matching reference sine curve)
            const rMid = seg.dMid / 2;
            const tanBeta = Math.tan(c.betaRad);
            const extTotal = seg.extStart + seg.extEnd;
            const ords = rawOrds.map((o, idx) => {
                const frac = maxIdx > 0 ? idx / maxIdx : 0;
                const theta = frac * (isFull ? Math.PI * 2 : Math.PI);
                const fullLen = Math.max(0, 2 * (state.R_mm + rMid * Math.sin(theta)) * tanBeta + extTotal);
                const halfY = fullLen / 2;
                const distX = frac * totalCircumference;
                return {
                    index: idx,
                    deg: Math.round(frac * (isFull ? 360 : 180)),
                    fullLen,
                    halfY,
                    distX
                };
            });

            // Update Info Bar
            if (els.patternInfoBar) {
                els.patternInfoBar.innerHTML = `
                    <span>P (Lebar Segmen Max): <strong class="text-cyan-400">${fromMm(seg.backLen)} ${state.unit}</strong></span>
                    <span>L MAX (Keliling Bentangan): <strong class="text-sky-400">${fromMm(totalCircumference)} ${state.unit}</strong></span>
                    <span>Luas Segmen ${seg.index}: <strong class="text-emerald-400">${seg.areaM2.toFixed(3)} m&sup2;</strong></span>
                    <span>Total Luas (${state.N} Segmen): <strong class="text-emerald-300">${c.totalAreaM2.toFixed(3)} m&sup2;</strong></span>
                `;
            }

            // Sizing
            const dpr = window.devicePixelRatio || 1;
            const cssW = Math.max(760, canvas.parentElement.clientWidth - 40);
            const cssH = 440;
            canvas.width = cssW * dpr;
            canvas.height = cssH * dpr;
            canvas.style.width = `${cssW}px`;
            canvas.style.height = `${cssH}px`;
            ctx.scale(dpr, dpr);

            // Background (dark navy matching reference)
            ctx.fillStyle = '#070b18';
            ctx.fillRect(0, 0, cssW, cssH);

            const padL = 78;
            const padR = 40;
            const padT = 48;
            const padB = 108;
            const drawW = cssW - padL - padR;
            const drawH = cssH - padT - padB;
            const midY = padT + drawH / 2;

            // Compute symmetric Y scale in active unit
            const maxHalfMm = Math.max(...ords.map(o => o.halfY), 1);
            const yMaxDisplay = (maxHalfMm / UNIT_FACTORS[state.unit]) * 1.18;
            const scaleY = (drawH / 2) / (yMaxDisplay * UNIT_FACTORS[state.unit]);
            const stepX = drawW / Math.max(1, ords.length - 1);

            // Subtle Grid lines
            ctx.strokeStyle = 'rgba(56, 189, 248, 0.12)';
            ctx.lineWidth = 1;

            // Horizontal Y grid & labels
            const yTicks = 8; // 4 above, 0, 4 below
            ctx.font = '11px "JetBrains Mono", monospace';
            ctx.textAlign = 'right';
            ctx.textBaseline = 'middle';
            for (let t = -4; t <= 4; t++) {
                const yValMm = (t / 4) * yMaxDisplay * UNIT_FACTORS[state.unit];
                const yPos = midY - yValMm * scaleY;

                ctx.strokeStyle = t === 0 ? 'rgba(148, 163, 184, 0.28)' : 'rgba(56, 189, 248, 0.10)';
                ctx.beginPath();
                ctx.moveTo(padL, yPos);
                ctx.lineTo(padL + drawW, yPos);
                ctx.stroke();

                ctx.fillStyle = '#94a3b8';
                ctx.fillText(fromMm(yValMm, UNIT_DECIMALS[state.unit] === 1 ? 1 : 2), padL - 10, yPos);
            }

            // Vertical X grid lines
            for (let i = 0; i < ords.length; i++) {
                const xPos = padL + i * stepX;
                ctx.strokeStyle = 'rgba(56, 189, 248, 0.10)';
                ctx.beginPath();
                ctx.moveTo(xPos, padT);
                ctx.lineTo(xPos, padT + drawH);
                ctx.stroke();
            }

            // Y-axis rotated label ("Ukuran")
            ctx.save();
            ctx.translate(22, midY);
            ctx.rotate(-Math.PI / 2);
            ctx.fillStyle = '#22d3ee';
            ctx.font = '600 13px "Inter", sans-serif';
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.fillText('Ukuran', 0, 0);
            ctx.restore();

            // Compute top (+Y) and bottom (-Y) screen points
            const ptsTop = ords.map((o, idx) => ({
                x: padL + idx * stepX,
                y: midY - o.halfY * scaleY,
                o
            }));
            const ptsBot = ords.map((o, idx) => ({
                x: padL + idx * stepX,
                y: midY + o.halfY * scaleY,
                o
            }));

            // Helper: smooth bezier/quadratic curve through points
            function traceSmooth(points) {
                ctx.moveTo(points[0].x, points[0].y);
                for (let i = 0; i < points.length - 1; i++) {
                    const xc = (points[i].x + points[i + 1].x) / 2;
                    const yc = (points[i].y + points[i + 1].y) / 2;
                    ctx.quadraticCurveTo(points[i].x, points[i].y, xc, yc);
                }
                ctx.lineTo(points[points.length - 1].x, points[points.length - 1].y);
            }

            // Fill +Y area (Red translucent to baseline 0)
            ctx.beginPath();
            traceSmooth(ptsTop);
            ctx.lineTo(ptsTop[ptsTop.length - 1].x, midY);
            ctx.lineTo(ptsTop[0].x, midY);
            ctx.closePath();
            ctx.fillStyle = 'rgba(239, 68, 68, 0.14)';
            ctx.fill();

            // Fill -Y area (Blue translucent to baseline 0)
            ctx.beginPath();
            traceSmooth(ptsBot);
            ctx.lineTo(ptsBot[ptsBot.length - 1].x, midY);
            ctx.lineTo(ptsBot[0].x, midY);
            ctx.closePath();
            ctx.fillStyle = 'rgba(59, 130, 246, 0.16)';
            ctx.fill();

            // Stroke +Y line (Red)
            ctx.beginPath();
            traceSmooth(ptsTop);
            ctx.strokeStyle = '#ef4444';
            ctx.lineWidth = 3;
            ctx.stroke();

            // Stroke -Y line (Blue)
            ctx.beginPath();
            traceSmooth(ptsBot);
            ctx.strokeStyle = '#3b82f6';
            ctx.lineWidth = 3;
            ctx.stroke();

            // Draw dots, top value labels, and X-axis cumulative circumference labels
            ctx.textAlign = 'center';
            ords.forEach((o, idx) => {
                const pt = ptsTop[idx];
                const pb = ptsBot[idx];

                // Top Red Dot
                ctx.fillStyle = '#ef4444';
                ctx.beginPath();
                ctx.arc(pt.x, pt.y, 5.5, 0, Math.PI * 2);
                ctx.fill();

                // Bottom Blue Dot
                ctx.fillStyle = '#3b82f6';
                ctx.beginPath();
                ctx.arc(pb.x, pb.y, 5.5, 0, Math.PI * 2);
                ctx.fill();

                // Value label above top red curve
                ctx.fillStyle = '#fca5a5';
                ctx.font = 'bold 11.5px "JetBrains Mono", monospace';
                ctx.textBaseline = 'bottom';
                ctx.fillText(fromMm(o.halfY, 2), pt.x, pt.y - 10);

                // Cumulative circumference label on X-axis
                ctx.fillStyle = '#cbd5e1';
                ctx.font = '11px "JetBrains Mono", monospace';
                ctx.textBaseline = 'top';
                ctx.fillText(fromMm(o.distX, 2), pt.x, padT + drawH + 10);
            });

            // X-axis title
            ctx.fillStyle = '#22d3ee';
            ctx.font = '600 13px "Inter", sans-serif';
            ctx.textBaseline = 'top';
            ctx.fillText(`Keliling Pipa (0 - ${maxIdx})`, padL + drawW / 2, padT + drawH + 34);

            // Legend (bottom center matching reference)
            const legendY = cssH - 42;
            const centerX = cssW / 2;

            // Legend item 1: Garis +Y (Atas)
            ctx.fillStyle = 'rgba(239, 68, 68, 0.2)';
            ctx.strokeStyle = '#ef4444';
            ctx.lineWidth = 2.5;
            ctx.fillRect(centerX - 185, legendY, 44, 14);
            ctx.strokeRect(centerX - 185, legendY, 44, 14);
            ctx.fillStyle = '#e2e8f0';
            ctx.font = '500 12px "Inter", sans-serif';
            ctx.textAlign = 'left';
            ctx.textBaseline = 'middle';
            ctx.fillText('Garis +Y (Atas)', centerX - 133, legendY + 7);

            // Legend item 2: Garis -Y (Mirror)
            ctx.fillStyle = 'rgba(59, 130, 246, 0.2)';
            ctx.strokeStyle = '#3b82f6';
            ctx.lineWidth = 2.5;
            ctx.fillRect(centerX + 20, legendY, 44, 14);
            ctx.strokeRect(centerX + 20, legendY, 44, 14);
            ctx.fillStyle = '#e2e8f0';
            ctx.fillText('Garis -Y (Mirror)', centerX + 72, legendY + 7);

            // Footer caption
            ctx.fillStyle = '#06b6d4';
            ctx.font = '11px "JetBrains Mono", monospace';
            ctx.textAlign = 'center';
            ctx.fillText('Grafik diperbarui secara otomatis berdasarkan nilai input.', centerX, cssH - 14);
            ctx.textAlign = 'left';
        }

        // TAB 4: Render Tables
        function renderTables() {
            const c = state.calculated;
            if (!c) return;

            // A. Segment Summary Table
            let sumHtml = `
                <thead class="bg-slate-950 text-cyan-400">
                    <tr>
                        <th class="px-3 py-2.5 border-b border-slate-800">Segmen</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Ø Awal</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Ø Akhir</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Ø Tengah</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Keliling (Kll)</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Panjang Perut</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Panjang Tengah</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Panjang Punggung</th>
                    </tr>
                </thead>
                <tbody class="divide-y divide-slate-800/80 text-slate-300">
            `;
            c.segments.forEach(s => {
                sumHtml += `
                    <tr class="hover:bg-slate-800/40">
                        <td class="px-3 py-2 font-bold text-cyan-300">Segmen ${s.index}</td>
                        <td class="px-3 py-2">${fromMm(s.dStart)}</td>
                        <td class="px-3 py-2">${fromMm(s.dEnd)}</td>
                        <td class="px-3 py-2">${fromMm(s.dMid)}</td>
                        <td class="px-3 py-2">${fromMm(s.circumference)}</td>
                        <td class="px-3 py-2">${fromMm(s.throatLen)}</td>
                        <td class="px-3 py-2">${fromMm(s.centerLen)}</td>
                        <td class="px-3 py-2 font-semibold text-sky-300">${fromMm(s.backLen)}</td>
                    </tr>
                `;
            });
            sumHtml += '</tbody>';
            els.segmentSummaryTable.innerHTML = sumHtml;

            // B. Ordinates Table
            let ordHtml = `
                <thead class="bg-slate-950 text-cyan-400">
                    <tr>
                        <th class="px-3 py-2.5 border-b border-slate-800 sticky left-0 bg-slate-950">Titik</th>
                        <th class="px-3 py-2.5 border-b border-slate-800">Sudut</th>
            `;
            c.segments.forEach(s => {
                ordHtml += `<th class="px-3 py-2.5 border-b border-slate-800">Segmen ${s.index}</th>`;
            });
            ordHtml += `</tr></thead><tbody class="divide-y divide-slate-800/80 text-slate-300">`;

            for (let k = 0; k <= state.divisions; k++) {
                const deg = Math.round((k / state.divisions) * 360);
                ordHtml += `<tr class="hover:bg-slate-800/40">
                    <td class="px-3 py-2 font-bold text-cyan-300 sticky left-0 bg-slate-900">${k}</td>
                    <td class="px-3 py-2 text-slate-400">${deg}°</td>`;
                c.segments.forEach(s => {
                    ordHtml += `<td class="px-3 py-2">${fromMm(s.ordinates[k].len)}</td>`;
                });
                ordHtml += `</tr>`;
            }
            ordHtml += '</tbody>';
            els.ordinatesTable.innerHTML = ordHtml;
        }

        // CSV Export helper
        function buildCSV() {
            const c = state.calculated;
            if (!c) return '';
            let lines = [];
            lines.push(`Kalkulator Elbow Reducer - Satuan: ${state.unit}`);
            lines.push(`D1,${fromMm(state.D1_mm)},D2,${fromMm(state.D2_mm)},Sudut,${state.totalAngle},Radius,${fromMm(state.R_mm)},Segmen,${state.N}`);
            lines.push('');
            let header = ['Titik Ordinat', 'Sudut (deg)'];
            c.segments.forEach(s => header.push(`Segmen ${s.index} (${state.unit})`));
            lines.push(header.join(','));

            for (let k = 0; k <= state.divisions; k++) {
                const deg = Math.round((k / state.divisions) * 360);
                let row = [k, deg];
                c.segments.forEach(s => row.push(fromMm(s.ordinates[k].len)));
                lines.push(row.join(','));
            }
            return lines.join('\n');
        }

        // TAB 3: Three.js 3D Preview
        let scene, camera, renderer, controls, elbowGroup;

        function init3D() {
            const container = els.canvas3dContainer;
            if (!container || renderer) return;

            const w = container.clientWidth || 600;
            const h = container.clientHeight || 480;

            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x070b14);

            // Grid helper
            const grid = new THREE.GridHelper(3000, 30, 0x06b6d4, 0x1e293b);
            grid.position.y = -400;
            scene.add(grid);

            camera = new THREE.PerspectiveCamera(45, w / h, 1, 10000);
            camera.position.set(1100, 900, 1400);

            renderer = new THREE.WebGLRenderer({ antialias: true });
            renderer.setSize(w, h);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
            container.appendChild(renderer.domElement);

            controls = new THREE.OrbitControls(camera, renderer.domElement);
            controls.enableDamping = true;
            controls.dampingFactor = 0.06;

            // Lights
            const ambLight = new THREE.AmbientLight(0xffffff, 0.55);
            scene.add(ambLight);
            const dirLight1 = new THREE.DirectionalLight(0x38bdf8, 0.9);
            dirLight1.position.set(1000, 1500, 1000);
            scene.add(dirLight1);
            const dirLight2 = new THREE.DirectionalLight(0x06b6d4, 0.6);
            dirLight2.position.set(-1000, -500, -1000);
            scene.add(dirLight2);

            elbowGroup = new THREE.Group();
            scene.add(elbowGroup);

            update3DModel();
            animate3D();
        }

        function update3DModel() {
            if (!elbowGroup || !state.calculated) return;

            while (elbowGroup.children.length > 0) {
                const obj = elbowGroup.children[0];
                if (obj.geometry) obj.geometry.dispose();
                if (obj.material) obj.material.dispose();
                elbowGroup.remove(obj);
            }

            const R = state.R_mm;
            const N = state.N;
            const totalRad = state.totalAngle * (Math.PI / 180);
            const segRad = totalRad / N;

            const material = new THREE.MeshStandardMaterial({
                color: 0x334155,
                metalness: 0.78,
                roughness: 0.28,
                wireframe: state.wireframe,
                transparent: state.transparent,
                opacity: state.transparent ? 0.45 : 1.0,
                side: THREE.DoubleSide
            });

            const edgeMat = new THREE.LineBasicMaterial({ color: 0x38bdf8, transparent: true, opacity: 0.7 });
            const radialSegs = 48;
            for (let i = 0; i < N; i++) {
                const a1 = i * segRad;
                const a2 = (i + 1) * segRad;
                const d1 = state.D1_mm + (state.D2_mm - state.D1_mm) * (i / N);
                const d2 = state.D1_mm + (state.D2_mm - state.D1_mm) * ((i + 1) / N);
                const r1 = d1 / 2;
                const r2 = d2 / 2;

                const positions = [];
                const indices = [];

                for (let j = 0; j <= radialSegs; j++) {
                    const theta = (j / radialSegs) * Math.PI * 2;
                    const cosT = Math.cos(theta);
                    const sinT = Math.sin(theta);

                    // Ring 1
                    positions.push(
                        (R - r1 * cosT) * Math.cos(a1),
                        (R - r1 * cosT) * Math.sin(a1),
                        r1 * sinT
                    );
                    // Ring 2
                    positions.push(
                        (R - r2 * cosT) * Math.cos(a2),
                        (R - r2 * cosT) * Math.sin(a2),
                        r2 * sinT
                    );
                }

                for (let j = 0; j < radialSegs; j++) {
                    const p0 = j * 2;
                    const p1 = p0 + 1;
                    const p2 = p0 + 2;
                    const p3 = p0 + 3;
                    indices.push(p0, p2, p1);
                    indices.push(p1, p2, p3);
                }

                const geom = new THREE.BufferGeometry();
                geom.setAttribute('position', new THREE.Float32BufferAttribute(positions, 3));
                geom.setIndex(indices);
                geom.computeVertexNormals();

                const mesh = new THREE.Mesh(geom, material);
                elbowGroup.add(mesh);

                // Mitre seam ring
                if (i < N) {
                    const ringPts = [];
                    for (let j = 0; j <= radialSegs; j++) {
                        const theta = (j / radialSegs) * Math.PI * 2;
                        ringPts.push(new THREE.Vector3(
                            (R - r2 * Math.cos(theta)) * Math.cos(a2),
                            (R - r2 * Math.cos(theta)) * Math.sin(a2),
                            r2 * Math.sin(theta)
                        ));
                    }
                    const ringGeom = new THREE.BufferGeometry().setFromPoints(ringPts);
                    elbowGroup.add(new THREE.Line(ringGeom, edgeMat));
                }
            }

            // Center the elbow roughly
            const box = new THREE.Box3().setFromObject(elbowGroup);
            const center = box.getCenter(new THREE.Vector3());
            elbowGroup.position.sub(center);
        }

        function animate3D() {
            requestAnimationFrame(animate3D);
            if (controls && renderer && scene && camera) {
                controls.update();
                renderer.render(scene, camera);
            }
        }

        // Resize handler
        window.addEventListener('resize', () => {
            renderPatternCanvas();
            if (renderer && camera && els.canvas3dContainer) {
                const w = els.canvas3dContainer.clientWidth;
                const h = els.canvas3dContainer.clientHeight;
                if (w > 0 && h > 0) {
                    camera.aspect = w / h;
                    camera.updateProjectionMatrix();
                    renderer.setSize(w, h);
                }
            }
        });

        // Event Listeners: Inputs
        [els.inputD1, els.inputD2, els.inputAngle, els.inputSegments, els.inputRadius, els.inputTangent, els.inputDivisions].forEach(el => {
            el.addEventListener('input', calculateGeometry);
        });

        // Mode toggles D / Keliling
        function setMode(which, mode) {
            const f = UNIT_FACTORS[state.unit];
            if (which === 1) {
                state.mode1 = mode;
                els.modeD1.className = mode === 'D' ? 'px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold' : 'px-2 py-0.5 rounded text-slate-400 hover:text-slate-200';
                els.modeK1.className = mode === 'K' ? 'px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold' : 'px-2 py-0.5 rounded text-slate-400 hover:text-slate-200';
                els.inputD1.value = fromMm(mode === 'D' ? state.D1_mm : state.D1_mm * Math.PI);
            } else {
                state.mode2 = mode;
                els.modeD2.className = mode === 'D' ? 'px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold' : 'px-2 py-0.5 rounded text-slate-400 hover:text-slate-200';
                els.modeK2.className = mode === 'K' ? 'px-2 py-0.5 rounded bg-cyan-500/20 text-cyan-300 font-semibold' : 'px-2 py-0.5 rounded text-slate-400 hover:text-slate-200';
                els.inputD2.value = fromMm(mode === 'D' ? state.D2_mm : state.D2_mm * Math.PI);
            }
            calculateGeometry();
        }
        els.modeD1.addEventListener('click', () => setMode(1, 'D'));
        els.modeK1.addEventListener('click', () => setMode(1, 'K'));
        els.modeD2.addEventListener('click', () => setMode(2, 'D'));
        els.modeK2.addEventListener('click', () => setMode(2, 'K'));

        // Unit selector
        document.querySelectorAll('.unit-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const newUnit = btn.dataset.unit;
                if (newUnit === state.unit) return;
                state.unit = newUnit;

                document.querySelectorAll('.unit-btn').forEach(b => {
                    b.className = b === btn
                        ? 'unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold bg-cyan-500 text-slate-950 transition-all'
                        : 'unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold text-slate-400 hover:text-slate-200 transition-all';
                });
                document.querySelectorAll('.unit-label').forEach(lbl => lbl.textContent = newUnit);

                els.inputD1.value = fromMm(state.mode1 === 'D' ? state.D1_mm : state.D1_mm * Math.PI);
                els.inputD2.value = fromMm(state.mode2 === 'D' ? state.D2_mm : state.D2_mm * Math.PI);
                els.inputRadius.value = fromMm(state.R_mm);
                els.inputTangent.value = fromMm(state.tangent_mm);

                calculateGeometry();
            });
        });

        // Tabs switching
        document.querySelectorAll('.tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const target = btn.dataset.tab;
                document.querySelectorAll('.tab-btn').forEach(b => {
                    b.className = b === btn
                        ? 'tab-btn flex-1 min-w-[130px] flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg text-xs sm:text-sm font-semibold bg-cyan-500 text-slate-950 shadow-lg shadow-cyan-500/20 transition-all'
                        : 'tab-btn flex-1 min-w-[130px] flex items-center justify-center gap-2 px-3 py-2.5 rounded-lg text-xs sm:text-sm font-semibold text-slate-400 hover:text-slate-100 hover:bg-slate-800/60 transition-all';
                });
                document.querySelectorAll('.tab-panel').forEach(p => {
                    p.classList.toggle('hidden', p.id !== target);
                });
                if (target === 'tab3d') {
                    init3D();
                    setTimeout(() => window.dispatchEvent(new Event('resize')), 50);
                } else if (target === 'tabPattern') {
                    setTimeout(renderPatternCanvas, 30);
                }
            });
        });

        // Pattern Controls
        els.selectPatternSeg.addEventListener('change', (e) => {
            state.selectedSegmentIndex = parseInt(e.target.value, 10) || 0;
            renderPatternCanvas();
        });
        els.btnHalfPattern.addEventListener('click', () => {
            state.patternFull = false;
            els.btnHalfPattern.className = 'px-2.5 py-1 rounded bg-cyan-500 text-slate-950 font-semibold transition-colors';
            els.btnFullPattern.className = 'px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 transition-colors';
            renderPatternCanvas();
        });
        els.btnFullPattern.addEventListener('click', () => {
            state.patternFull = true;
            els.btnFullPattern.className = 'px-2.5 py-1 rounded bg-cyan-500 text-slate-950 font-semibold transition-colors';
            els.btnHalfPattern.className = 'px-2.5 py-1 rounded text-slate-400 hover:text-slate-200 transition-colors';
            renderPatternCanvas();
        });
        els.btnDownloadPNG.addEventListener('click', () => {
            const link = document.createElement('a');
            link.download = `pola-elbow-reducer-segmen-${state.selectedSegmentIndex + 1}.png`;
            link.href = els.patternCanvas.toDataURL('image/png');
            link.click();
            showToast('Gambar pola PNG berhasil diunduh!');
        });

        // CSV Buttons
        els.btnCopyCSV.addEventListener('click', () => {
            const csv = buildCSV();
            const ta = document.createElement('textarea');
            ta.value = csv;
            document.body.appendChild(ta);
            ta.select();
            document.execCommand('copy');
            document.body.removeChild(ta);
            showToast('Data CSV berhasil disalin ke clipboard!');
        });
        els.btnDownloadCSV.addEventListener('click', () => {
            const blob = new Blob([buildCSV()], { type: 'text/csv;charset=utf-8;' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = `ordinat-elbow-reducer-${state.totalAngle}deg.csv`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('File CSV berhasil diunduh!');
        });

        // 3D Controls
        els.btnToggleWireframe.addEventListener('click', () => {
            state.wireframe = !state.wireframe;
            els.btnToggleWireframe.classList.toggle('border-cyan-500', state.wireframe);
            els.btnToggleWireframe.classList.toggle('text-cyan-300', state.wireframe);
            update3DModel();
        });
        els.btnToggleTransparent.addEventListener('click', () => {
            state.transparent = !state.transparent;
            els.btnToggleTransparent.classList.toggle('border-cyan-500', state.transparent);
            els.btnToggleTransparent.classList.toggle('text-cyan-300', state.transparent);
            update3DModel();
        });
        document.querySelectorAll('.view3d-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                if (!camera || !controls) return;
                const view = btn.dataset.view;
                const dist = Math.max(state.R_mm, state.D1_mm, 600) * 2.4;
                if (view === 'iso') camera.position.set(dist * 0.7, dist * 0.55, dist * 0.85);
                else if (view === 'front') camera.position.set(0, 0, dist);
                else if (view === 'side') camera.position.set(dist, 0, 0);
                else if (view === 'top') camera.position.set(0, dist, 0.1);
                controls.target.set(0, 0, 0);
                controls.update();
            });
        });
        els.btnResetCamera.addEventListener('click', () => {
            if (camera && controls) {
                camera.position.set(1100, 900, 1400);
                controls.target.set(0, 0, 0);
                controls.update();
            }
        });

        // Reset Button
        els.btnReset.addEventListener('click', () => {
            state.unit = 'mm';
            state.mode1 = 'D';
            state.mode2 = 'D';
            els.inputD1.value = 600;
            els.inputD2.value = 300;
            els.inputAngle.value = 90;
            els.inputSegments.value = 4;
            els.inputRadius.value = 600;
            els.inputTangent.value = 0;
            els.inputDivisions.value = 12;
            document.querySelectorAll('.unit-label').forEach(lbl => lbl.textContent = 'mm');
            document.querySelectorAll('.unit-btn').forEach(b => {
                b.className = b.dataset.unit === 'mm'
                    ? 'unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold bg-cyan-500 text-slate-950 transition-all'
                    : 'unit-btn px-2.5 py-1 rounded text-xs font-mono font-semibold text-slate-400 hover:text-slate-200 transition-all';
            });
            calculateGeometry();
            showToast('Parameter dikembalikan ke default.');
        });

        // Initial run
        window.onload = () => {
            calculateGeometry();

            // Inject Dynamic PWA Manifest (ready for PWABuilder / Install to Home Screen)
            try {
                const iconSvg = "data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 512 512'%3E%3Crect width='512' height='512' rx='96' fill='%230b1120'/%3E%3Cpath d='M112 400h96v-96c0-79.5 64.5-144 144-144h48V96h-48C217.2 96 112 201.2 112 336v64z' fill='none' stroke='%2306b6d4' stroke-width='36' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E";
                const manifestData = {
                    name: "Kalkulator Elbow Reducer",
                    short_name: "Elbow Reducer",
                    description: "Kalkulator fabrikasi Elbow Reducer 2D, Pola Bentangan, 3D & Tabel Ordinat.",
                    start_url: "./",
                    display: "standalone",
                    background_color: "#0b1120",
                    theme_color: "#0b1120",
                    orientation: "any",
                    icons: [
                        { src: iconSvg, sizes: "192x192", type: "image/svg+xml", purpose: "any maskable" },
                        { src: iconSvg, sizes: "512x512", type: "image/svg+xml", purpose: "any maskable" }
                    ]
                };
                const manifestBlob = new Blob([JSON.stringify(manifestData)], { type: 'application/json' });
                const manifestLink = document.createElement('link');
                manifestLink.rel = 'manifest';
                manifestLink.href = URL.createObjectURL(manifestBlob);
                document.head.appendChild(manifestLink);
            } catch (e) {
                console.warn('Manifest injection skipped:', e);
            }
        };
    </script>
</body>
</html>
