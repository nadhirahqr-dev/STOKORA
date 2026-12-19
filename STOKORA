<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>STOKORA | Jualan Lebih Pintar, Stok Terkendali</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');
        body { font-family: 'Plus Jakarta Sans', sans-serif; }

        @keyframes mascotFloat {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .mascot-float { animation: mascotFloat 3.6s ease-in-out infinite; }

        @media print {
            body * { visibility: hidden; }
            #receiptArea, #receiptArea * { visibility: visible; }
            #receiptArea { position: absolute; left: 0; top: 0; width: 58mm; font-family: monospace; font-size: 12px; color: black; background: white; padding: 10px; }
        }
    </style>
</head>
<body class="bg-blue-50 text-slate-800 antialiased min-h-screen selection:bg-blue-600 selection:text-white">

    <!-- Banner Skema Lisensi Tahunan -->
    <div class="bg-gradient-to-r from-blue-900 via-blue-700 to-sky-600 text-white px-4 py-2.5 text-center text-xs sm:text-sm font-semibold shadow-md flex items-center justify-center gap-2 relative z-50">
        <span class="bg-slate-950 text-sky-300 text-[10px] font-mono px-2 py-0.5 rounded-full uppercase tracking-wider">Skema Lisensi Tahunan</span>
        <span>Hemat dan praktis! Bayar sekali untuk setahun penuh, bebas tagihan bulanan yang merepotkan.</span>
    </div>

    <!-- ================= PAGE 1: LANDING PAGE ================= -->
    <div id="landingPage" class="min-h-screen bg-[#0b2545] text-white flex flex-col justify-between">
        <nav class="max-w-7xl w-full mx-auto px-6 py-6 flex items-center justify-between">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-2xl bg-gradient-to-tr from-blue-600 via-sky-500 to-cyan-400 flex items-center justify-center shadow-lg shadow-blue-500/30 border border-sky-300/30">
                    <svg class="w-6 h-6 text-slate-950" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
                    </svg>
                </div>
                <span class="font-extrabold text-xl tracking-tight">STOK<span class="text-sky-400">ORA</span></span>
            </div>
            <div class="hidden md:flex gap-8 text-sm font-medium opacity-80">
                <a href="#harga" class="hover:text-sky-300 transition">Skema Harga Tahunan</a>
            </div>
            <button onclick="goToDashboard()" class="bg-sky-500 hover:bg-sky-400 text-slate-950 font-bold px-6 py-2.5 rounded-full text-sm transition shadow-lg shadow-sky-500/25">
                Buka Dasbor
            </button>
        </nav>

        <main class="max-w-7xl mx-auto px-6 py-12 space-y-16">
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div class="space-y-6">
                    <span class="inline-block px-3.5 py-1 bg-sky-500/20 text-sky-300 rounded-full text-xs font-semibold tracking-wide border border-sky-400/30">
                        Solusi Pintar Pengelolaan Warung & UMKM
                    </span>
                    <h1 class="text-4xl md:text-6xl font-extrabold leading-tight">
                        Jualan Lebih Pintar, <br><span class="text-sky-400">Stok Terkendali</span>
                    </h1>
                    <p class="text-base md:text-lg opacity-80 leading-relaxed max-w-lg">
                        Platform kasir modern dengan sistem langganan tahunan ekonomis. Dilengkapi indikator status merah, kuning, hijau, rincian merek per produk, dan analitik stok & tren pembeli secara real-time.
                    </p>

                    <!-- Maskot Mini STOKORA -->
                    <div class="inline-flex items-center gap-3.5 bg-[#13315c]/90 border border-sky-400/25 rounded-2xl px-4 py-3 shadow-lg mascot-float">
                        <svg class="w-12 h-12 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
                            <circle cx="32" cy="34" r="22" fill="#0ea5e9" fill-opacity="0.18"/>
                            <rect x="15" y="18" width="34" height="30" rx="11" fill="#1d4ed8" stroke="#7dd3fc" stroke-width="2"/>
                            <circle cx="26" cy="32" r="3.5" fill="#e0f2fe"/>
                            <circle cx="38" cy="32" r="3.5" fill="#e0f2fe"/>
                            <circle cx="27" cy="32" r="1.5" fill="#0b2545"/>
                            <circle cx="39" cy="32" r="1.5" fill="#0b2545"/>
                            <path d="M26 40C28.5 43 35.5 43 38 40" stroke="#7dd3fc" stroke-width="2.4" stroke-linecap="round"/>
                            <line x1="32" y1="10" x2="32" y2="18" stroke="#7dd3fc" stroke-width="2.5" stroke-linecap="round"/>
                            <circle cx="32" cy="9" r="3.5" fill="#34d399"/>
                        </svg>
                        <div class="text-left">
                            <p class="text-xs font-bold text-sky-200">Ora · Asisten Stok Warung</p>
                            <p class="text-[11px] text-slate-300">Pantau expired, merek, & restock otomatis.</p>
                        </div>
                    </div>
                </div>

                <div class="bg-[#13315c] p-6 rounded-3xl border border-sky-400/20 shadow-2xl">
                    <div class="bg-[#0b2545] rounded-2xl p-6 border border-white/10 space-y-4">
                        <div class="flex justify-between items-center text-xs opacity-60 font-mono">
                            <span>SYSTEM ONLINE</span>
                            <span>BLUETOOTH READY</span>
                        </div>
                        <div class="bg-rose-500/15 border border-rose-400/35 p-4 rounded-xl text-rose-200">
                            <h3 class="font-bold text-xs">PERINGATAN KEDALUWARSA / STOK HABIS</h3>
                            <p class="text-[11px] opacity-90 mt-0.5">Cek produk berstatus merah & kuning agar restock dan promo lebih cepat.</p>
                        </div>
                        <div class="grid grid-cols-3 gap-2.5">
                            <div class="bg-emerald-500/15 p-3 rounded-xl text-center border border-emerald-400/30">
                                <div class="text-xl font-bold text-emerald-300">Aman</div>
                                <div class="text-[10px] opacity-75 mt-0.5">Hijau</div>
                            </div>
                            <div class="bg-amber-500/15 p-3 rounded-xl text-center border border-amber-400/30">
                                <div class="text-xl font-bold text-amber-300">Mau Exp</div>
                                <div class="text-[10px] opacity-75 mt-0.5">Kuning</div>
                            </div>
                            <div class="bg-rose-500/15 p-3 rounded-xl text-center border border-rose-400/30">
                                <div class="text-xl font-bold text-rose-300">Expired</div>
                                <div class="text-[10px] opacity-75 mt-0.5">Merah</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <section id="harga" class="py-12 border-t border-white/10 space-y-10">
                <div class="text-center max-w-2xl mx-auto space-y-3">
                    <div class="w-16 h-1 mx-auto rounded-full bg-gradient-to-r from-sky-400 via-cyan-300 to-teal-300"></div>
                    <h2 class="text-3xl font-bold tracking-tight">Investasi Paket Berlangganan Tahunan STOKORA</h2>
                    <p class="text-sm opacity-80">Tanpa beban tagihan bulanan yang merepotkan. Tahun berikutnya cukup bayar biaya perpanjangan server, domain, dan pemeliharaan sistem.</p>
                </div>

                <div class="grid md:grid-cols-3 gap-6 max-w-6xl mx-auto">
                    <!-- Starter -->
                    <div class="bg-[#13315c] border border-cyan-400/30 border-t-4 border-t-cyan-400 rounded-3xl p-8 flex flex-col justify-between space-y-6 shadow-xl">
                        <div class="space-y-4">
                            <span class="text-xs font-mono uppercase bg-cyan-400/15 text-cyan-200 px-3 py-1 rounded-full border border-cyan-300/30">Paket Pemula</span>
                            <h3 class="text-xl font-bold">UMKM Starter</h3>
                            <div class="text-3xl font-extrabold text-cyan-300">Rp 299rb <span class="text-xs font-normal opacity-70">/ tahun</span></div>
                            <p class="text-xs opacity-75">Solusi pas dan hemat untuk warung kelontong kecil yang ingin go-digital.</p>
                            <ul class="space-y-2.5 text-xs opacity-90 pt-3 border-t border-cyan-300/20">
                                <li>✓ Hosting & Subdomain 1 Tahun</li>
                                <li>✓ Kasir Digital & Cetak Struk Bluetooth</li>
                                <li>✓ Manajemen Stok Dasar (Hingga 300 produk)</li>
                                <li>✓ Indikator Status Merah, Kuning & Hijau</li>
                                <li class="text-cyan-300 font-medium">• Perpanjangan Tahun ke-2: Rp 199rb/thn</li>
                            </ul>
                        </div>
                        <button onclick="goToDashboard()" class="w-full bg-cyan-400/15 hover:bg-cyan-400/25 text-cyan-100 font-semibold py-3 rounded-xl text-xs transition border border-cyan-300/35">
                            Pilih Starter Tahunan
                        </button>
                    </div>

                    <!-- Pro Growth -->
                    <div class="bg-gradient-to-b from-blue-700/90 to-[#13315c] border-2 border-sky-400 border-t-4 border-t-sky-300 rounded-3xl p-8 flex flex-col justify-between space-y-6 shadow-2xl shadow-sky-950/60 relative md:scale-105 z-10">
                        <div class="absolute -top-3.5 left-1/2 -translate-x-1/2 bg-sky-400 text-slate-950 font-bold text-[10px] uppercase tracking-wider px-3 py-1 rounded-full">
                            Paling Direkomendasikan
                        </div>
                        <div class="space-y-4">
                            <span class="text-xs font-mono uppercase bg-sky-300/20 text-sky-200 px-3 py-1 rounded-full border border-sky-300/35">Paket Bisnis</span>
                            <h3 class="text-xl font-bold">Pro Growth</h3>
                            <div class="text-3xl font-extrabold text-sky-300">Rp 799rb <span class="text-xs font-normal opacity-75">/ tahun</span></div>
                            <p class="text-xs opacity-85">Solusi lengkap untuk toko grosir atau minimarket berkembang.</p>
                            <ul class="space-y-2.5 text-xs opacity-95 pt-3 border-t border-sky-300/30">
                                <li>✓ Hosting, Domain (.id/.com) & Setup Awal</li>
                                <li>✓ Semua Fitur Starter + Analitik Prediksi</li>
                                <li>✓ Multi-Kasir (Hingga 3 perangkat) & Multi-Merek</li>
                                <li>✓ Prioritas Dukungan Teknis</li>
                                <li class="text-sky-200 font-semibold">• Perpanjangan Tahun ke-2: Rp 549rb/thn</li>
                            </ul>
                        </div>
                        <button onclick="goToDashboard()" class="w-full bg-sky-400 hover:bg-sky-300 text-slate-950 font-bold py-3 rounded-xl text-xs transition shadow-lg shadow-sky-500/25">
                            Pilih Pro Growth Tahunan
                        </button>
                    </div>

                    <!-- Enterprise -->
                    <div class="bg-[#13315c] border border-teal-400/30 border-t-4 border-t-teal-300 rounded-3xl p-8 flex flex-col justify-between space-y-6 shadow-xl">
                        <div class="space-y-4">
                            <span class="text-xs font-mono uppercase bg-teal-400/15 text-teal-200 px-3 py-1 rounded-full border border-teal-300/30">Paket Jaringan Luas</span>
                            <h3 class="text-xl font-bold">Enterprise Jaringan</h3>
                            <div class="text-3xl font-extrabold text-teal-300">Rp 1.85 Juta <span class="text-xs font-normal opacity-70">/ tahun</span></div>
                            <p class="text-xs opacity-75">Dikhususkan untuk distributor dan rantai pasok grosir skala besar.</p>
                            <ul class="space-y-2.5 text-xs opacity-90 pt-3 border-t border-teal-300/20">
                                <li>✓ Multi-Cabang & Sinkronisasi Stok Pusat</li>
                                <li>✓ Integrasi Kustom Sistem ERP / POS</li>
                                <li>✓ Kustomisasi Fitur Laporan Khusus</li>
                                <li>✓ Pendampingan Onboarding Tim</li>
                                <li class="text-teal-300 font-medium">• Perpanjangan Tahun ke-2: Rp 1.25 Juta/thn</li>
                            </ul>
                        </div>
                        <button onclick="goToDashboard()" class="w-full bg-teal-400/15 hover:bg-teal-400/25 text-teal-100 font-semibold py-3 rounded-xl text-xs transition border border-teal-300/35">
                            Pilih Enterprise Tahunan
                        </button>
                    </div>
                </div>
            </section>
        </main>

        <footer class="max-w-7xl w-full mx-auto px-6 py-6 text-center text-xs opacity-60 border-t border-white/10">
            © 2026 STOKORA Indonesia. All rights reserved.
        </footer>
    </div>

    <!-- ================= PAGE 2: DASHBOARD KASIR & INVENTARIS ================= -->
    <div id="dashboardPage" class="hidden min-h-screen flex flex-col justify-between bg-blue-50">
        <div>
            <nav class="border-b border-blue-200 bg-blue-950 text-white sticky top-0 z-40 shadow-sm">
                <div class="max-w-7xl mx-auto px-6 h-16 flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="w-10 h-10 rounded-2xl bg-gradient-to-tr from-blue-600 via-sky-500 to-cyan-400 flex items-center justify-center shadow-md text-slate-950">
                            <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M20 7l-8-4-8 4m16 0l-8 4m8-4v10l-8 4m0-10L4 7m8 4v10M4 7v10l8 4"/>
                            </svg>
                        </div>
                        <div>
                            <span class="font-extrabold tracking-tight text-base text-white">STOK<span class="text-sky-400">ORA</span></span>
                            <p class="text-[10px] text-sky-300 font-semibold tracking-wide">Jualan Lebih Pintar, Stok Terkendali</p>
                        </div>
                    </div>
                    <div class="flex items-center gap-3">
                        <button onclick="connectBluetoothPrinter()" id="btButton" class="text-xs bg-blue-900 hover:bg-blue-800 text-sky-200 px-3 py-2 rounded-xl border border-blue-700 font-medium transition flex items-center gap-1.5">
                            Sambung Bluetooth
                        </button>
                        <button onclick="goToLanding()" class="text-xs bg-sky-500 hover:bg-sky-400 text-slate-950 px-4 py-2 rounded-xl font-bold transition">
                            Kembali ke Beranda
                        </button>
                    </div>
                </div>
            </nav>

            <main class="max-w-7xl mx-auto px-6 py-8 space-y-6">
                <!-- Kontrol Alarm Audio -->
                <div class="flex flex-wrap items-center justify-between gap-2 bg-white border border-blue-200/80 rounded-2xl px-4 py-2.5 shadow-xs">
                    <div class="flex items-center gap-2 text-xs text-blue-950 font-medium">
                        <span id="alarmStatusDot" class="w-2.5 h-2.5 rounded-full bg-slate-300"></span>
                        <span>Sistem Alarm Stok & Kedaluwarsa</span>
                    </div>
                    <div class="flex items-center gap-2">
                        <button onclick="playAlarmBySeverity('both', true)" class="text-xs bg-blue-50 hover:bg-blue-100 text-blue-900 px-3 py-1.5 rounded-lg border border-blue-200 font-semibold transition">
                            Tes Bunyi Alarm
                        </button>
                        <button onclick="toggleAlarmSound()" id="muteBtn" class="text-xs bg-blue-950 hover:bg-blue-900 text-white px-3 py-1.5 rounded-lg font-semibold transition">
                            Suara: ON
                        </button>
                    </div>
                </div>

                <!-- Banner Merah: Kedaluwarsa / Stok Habis -->
                <div id="alarmDangerBox" class="hidden rounded-2xl p-4 md:p-5 items-start gap-4 shadow-sm border border-rose-300 bg-rose-50 ring-2 ring-rose-500/20 animate-pulse">
                    <div class="p-2.5 rounded-xl text-sm font-bold bg-rose-600 text-white shrink-0">!</div>
                    <div class="flex-1">
                        <h3 class="font-bold text-sm text-rose-950">Alarm Merah: Kedaluwarsa / Stok Habis</h3>
                        <p id="alarmDangerText" class="text-xs text-rose-800 mt-0.5"></p>
                    </div>
                    <div class="flex items-center gap-2 self-center shrink-0">
                        <button onclick="playAlarmBySeverity('danger', true)" class="text-[11px] bg-rose-600 hover:bg-rose-500 text-white px-2.5 py-1 rounded-md font-semibold">Alarm Merah</button>
                        <span class="text-[10px] font-mono bg-rose-100 text-rose-800 border border-rose-200 px-2.5 py-1 rounded-md font-semibold">Critical Alert</span>
                    </div>
                </div>

                <!-- Banner Kuning: Menipis / Mau Expired -->
                <div id="alarmWarningBox" class="hidden rounded-2xl p-4 md:p-5 items-start gap-4 shadow-sm border border-amber-300 bg-amber-50 ring-2 ring-amber-400/20 animate-[pulse_2.2s_ease-in-out_infinite]">
                    <div class="p-2.5 rounded-xl text-sm font-bold bg-amber-400 text-slate-950 shrink-0">!</div>
                    <div class="flex-1">
                        <h3 class="font-bold text-sm text-amber-950">Alarm Kuning: Menipis / Mau Expired</h3>
                        <p id="alarmWarningText" class="text-xs text-amber-900 mt-0.5"></p>
                    </div>
                    <div class="flex items-center gap-2 self-center shrink-0">
                        <button onclick="playAlarmBySeverity('warning', true)" class="text-[11px] bg-amber-400 hover:bg-amber-300 text-slate-950 px-2.5 py-1 rounded-md font-semibold">Alarm Kuning</button>
                        <span class="text-[10px] font-mono bg-amber-100 text-amber-900 border border-amber-200 px-2.5 py-1 rounded-md font-semibold">Warning Alert</span>
                    </div>
                </div>

                <div class="flex flex-col md:flex-row justify-between items-start md:items-center gap-4 pt-2">
                    <div>
                        <h1 class="text-2xl font-bold tracking-tight text-blue-950">Dashboard Toko Pintar</h1>
                        <p class="text-blue-900/70 text-sm mt-1">Klik tanda panah pada produk untuk membuka mereknya, lalu klik "Jual & Cetak".</p>
                    </div>
                    <button onclick="openModal()" class="bg-blue-700 hover:bg-blue-600 text-white font-semibold px-4 py-2.5 rounded-xl text-sm transition-all shadow-lg shadow-blue-700/20 flex items-center gap-2">
                        <span>+</span> Tambah Barang Toko
                    </button>
                </div>

                <!-- Rekomendasi Pintar Otomatis -->
                <div class="relative overflow-hidden rounded-3xl bg-gradient-to-r from-blue-950 via-blue-900 to-blue-800 text-white p-6 md:p-8 shadow-xl">
                    <div class="relative z-10 flex flex-col md:flex-row justify-between items-start md:items-center gap-6">
                        <div class="space-y-2">
                            <span class="text-xs font-mono bg-sky-400/20 text-sky-200 px-3 py-1 rounded-full border border-sky-300/30">Rekomendasi Pintar</span>
                            <h2 class="text-xl md:text-2xl font-bold">Saran Belanja Besok: <span id="smartBuyTitle" class="text-sky-300">Memuat...</span></h2>
                            <p id="smartBuyDesc" class="text-blue-100/85 text-sm max-w-xl">Menghitung barang paling laku dan paling mendesak untuk di-restock.</p>
                        </div>
                        <div class="bg-white/10 border border-white/20 rounded-2xl p-5 min-w-[230px] backdrop-blur-md">
                            <div class="flex justify-between text-xs mb-2 text-blue-100">
                                <span>Skor Prioritas Beli:</span>
                                <span id="smartBuyScore" class="text-sky-300 font-bold">85%</span>
                            </div>
                            <div class="w-full bg-blue-950/70 rounded-full h-2.5 overflow-hidden">
                                <div id="smartBuyBar" class="bg-sky-400 h-2.5 rounded-full transition-all" style="width: 85%"></div>
                            </div>
                            <span class="text-[10px] text-blue-200/75 mt-2 block text-right">Real-time dari penjualan</span>
                        </div>
                    </div>
                </div>

                <!-- Metric Summary: Hijau, Kuning, Merah -->
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
                    <div class="bg-white border border-blue-200/80 rounded-2xl p-5 shadow-xs">
                        <p class="text-xs font-medium text-slate-500 mb-1">Stok Aman & Tersedia</p>
                        <h3 id="countAman" class="text-3xl font-bold text-emerald-600">0</h3>
                        <span class="text-[11px] text-slate-400 mt-2 block">Siap dijual ke pembeli</span>
                    </div>
                    <div class="bg-white border border-blue-200/80 rounded-2xl p-5 shadow-xs">
                        <p class="text-xs font-medium text-slate-500 mb-1">Menipis / Mau Expired</p>
                        <h3 id="countWarning" class="text-3xl font-bold text-amber-500">0</h3>
                        <span class="text-[11px] text-slate-400 mt-2 block">Perlu restock atau promo</span>
                    </div>
                    <div class="bg-white border border-blue-200/80 rounded-2xl p-5 shadow-xs">
                        <p class="text-xs font-medium text-slate-500 mb-1">Habis / Kedaluwarsa</p>
                        <h3 id="countDanger" class="text-3xl font-bold text-rose-600">0</h3>
                        <span class="text-[11px] text-slate-400 mt-2 block">Perlu tindakan segera</span>
                    </div>
                </div>

                <!-- Grafik Batang Naik-Turun Live + Rekomendasi Barang Harus Dibeli -->
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                    <div class="lg:col-span-2 bg-white border border-blue-200/80 rounded-2xl p-6 shadow-xs space-y-4">
                        <div class="flex flex-wrap justify-between items-center gap-2">
                            <div>
                                <h3 class="font-semibold text-sm text-blue-950">Grafik Batang Stok, Beli Banyak & Harus Dibeli</h3>
                                <p class="text-xs text-slate-500">Batang naik-turun otomatis sesuai arus pembeli & kebutuhan restock.</p>
                            </div>
                            <div class="flex items-center gap-2">
                                <button onclick="toggleSimMotion()" id="simBtn" class="text-[11px] bg-blue-950 hover:bg-blue-900 text-white px-2.5 py-1 rounded-md font-semibold transition">
                                    Gerak: ON
                                </button>
                                <span class="text-[11px] font-mono bg-blue-50 text-blue-700 border border-blue-200 px-2.5 py-1 rounded-md flex items-center gap-1.5">
                                    <span class="w-2 h-2 rounded-full bg-sky-500 animate-ping"></span>
                                    Live Stream
                                </span>
                            </div>
                        </div>
                        <div class="h-72 relative">
                            <canvas id="telemetryChart"></canvas>
                        </div>
                    </div>

                    <div class="bg-white border border-blue-200/80 rounded-2xl p-6 shadow-xs flex flex-col justify-between space-y-4">
                        <div class="space-y-3">
                            <div class="flex items-center justify-between">
                                <h3 class="font-semibold text-sm text-blue-950">Wajib Dibeli (Laku Banyak)</h3>
                                <span class="text-[10px] font-mono bg-amber-50 text-amber-800 border border-amber-200 px-2 py-0.5 rounded-full font-semibold">Auto Restock</span>
                            </div>
                            <p class="text-xs text-slate-500">Diurutkan dari produk dengan penjualan tinggi & sisa stok paling kritis.</p>
                            <div id="restockList" class="space-y-2.5"></div>
                        </div>
                        <div class="pt-3 border-t border-blue-100 text-[11px] text-slate-500 flex items-center justify-between">
                            <span>Traffic Pembeli Saat Ini:</span>
                            <span id="currentTrafficLabel" class="font-mono font-bold text-blue-900">72 org</span>
                        </div>
                    </div>
                </div>

                <!-- Daftar Inventaris & Kasir Pintar -->
                <div class="bg-white border border-blue-200/80 rounded-2xl overflow-hidden shadow-xs">
                    <div class="p-6 border-b border-blue-100 flex flex-wrap justify-between items-center gap-2">
                        <h3 class="font-semibold text-sm text-blue-950">Daftar Inventaris & Kasir Pintar</h3>
                        <span class="text-xs text-slate-400 font-mono">Klik ▸/▾ pada produk untuk lihat merek</span>
                    </div>
                    <div class="overflow-x-auto">
                        <table class="w-full text-left text-sm">
                            <thead class="bg-blue-50 text-blue-950 text-xs uppercase tracking-wider font-mono">
                                <tr>
                                    <th class="p-4">Nama Produk</th>
                                    <th class="p-4">Harga Satuan</th>
                                    <th class="p-4">Stok Tersedia</th>
                                    <th class="p-4">Tanggal Expired</th>
                                    <th class="p-4">Status Kelayakan</th>
                                    <th class="p-4">Aksi Kasir & Struk</th>
                                </tr>
                            </thead>
                            <tbody id="inventoryTable" class="divide-y divide-blue-50 text-slate-700"></tbody>
                        </table>
                    </div>
                </div>
            </main>
        </div>

        <footer class="border-t border-blue-200 bg-blue-950 py-6 text-center text-xs text-blue-200/80">
            STOKORA Ecosystem © 2026 — Jualan Lebih Pintar, Stok Terkendali.
        </footer>
    </div>

    <!-- Modal Kelola Merek Produk -->
    <div id="brandModal" class="fixed inset-0 bg-blue-950/60 backdrop-blur-xs hidden items-center justify-center z-50 p-4">
        <div class="bg-white border border-blue-200 p-6 rounded-2xl w-full max-w-2xl space-y-4 shadow-2xl">
            <div class="flex items-center justify-between border-b border-blue-100 pb-3">
                <div>
                    <span class="text-[10px] font-mono uppercase text-blue-700 font-semibold">Tambah Varian Merek</span>
                    <h3 id="brandModalTitle" class="text-lg font-bold text-blue-950">Produk</h3>
                </div>
                <button onclick="closeBrandModal()" class="text-xs bg-blue-50 hover:bg-blue-100 text-blue-900 px-3 py-1.5 rounded-lg font-medium">Tutup</button>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                    <label class="block text-xs text-slate-600 mb-1 font-medium">Nama Merek</label>
                    <input type="text" id="brandNameInput" placeholder="Contoh: Frisian Flag" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-2.5 text-sm">
                </div>
                <div>
                    <label class="block text-xs text-slate-600 mb-1 font-medium">Harga Satuan (Rp)</label>
                    <input type="number" id="brandPriceInput" placeholder="14500" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-2.5 text-sm">
                </div>
                <div>
                    <label class="block text-xs text-slate-600 mb-1 font-medium">Jumlah Stok</label>
                    <input type="number" id="brandStockInput" placeholder="6" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-2.5 text-sm">
                </div>
                <div>
                    <label class="block text-xs text-slate-600 mb-1 font-medium">Tanggal Kedaluwarsa</label>
                    <input type="date" id="brandExpiryInput" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-2.5 text-sm">
                </div>
            </div>
            <div class="flex justify-end gap-2 pt-2">
                <button onclick="closeBrandModal()" class="px-4 py-2 text-xs bg-blue-50 hover:bg-blue-100 text-blue-900 rounded-xl font-medium">Batal</button>
                <button onclick="addBrandVariant()" class="px-4 py-2 text-xs bg-blue-700 hover:bg-blue-600 text-white rounded-xl font-semibold">Simpan Merek</button>
            </div>
        </div>
    </div>

    <!-- Area Struk Thermal 58mm -->
    <div id="receiptArea" class="hidden">
        <div style="text-align: center; font-weight: bold; font-size: 14px;">STOKORA RETAIL</div>
        <div style="text-align: center; font-size: 10px; margin-bottom: 5px;">Toko Pintar</div>
        <div style="border-bottom: 1px dashed black; margin-bottom: 5px;"></div>
        <div id="receiptDate" style="font-size: 10px;">Waktu: -</div>
        <div style="border-bottom: 1px dashed black; margin-bottom: 5px; margin-top: 5px;"></div>
        <div id="receiptItem" style="font-size: 11px;">1x Produk</div>
        <div id="receiptPrice" style="font-size: 11px; font-weight: bold;">Total: Rp 0</div>
        <div style="border-bottom: 1px dashed black; margin-top: 5px; margin-bottom: 5px;"></div>
        <div style="text-align: center; font-size: 10px;">Terima Kasih Telah Berbelanja!</div>
        <div style="text-align: center; font-size: 9px; margin-top: 3px;">Jualan Lebih Pintar, Stok Terkendali</div>
    </div>

    <!-- Modal Tambah Produk -->
    <div id="productModal" class="fixed inset-0 bg-blue-950/60 backdrop-blur-xs hidden items-center justify-center z-50 p-4">
        <div class="bg-white border border-blue-200 p-6 rounded-2xl w-full max-w-md space-y-4 shadow-2xl">
            <h3 class="text-lg font-bold text-blue-950">Tambah Produk Baru</h3>
            <div>
                <label class="block text-xs text-slate-600 mb-1 font-medium">Nama Produk</label>
                <input type="text" id="inputName" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-3 text-sm text-slate-900 focus:outline-none focus:border-blue-600 transition" placeholder="Contoh: Susu Kotak 250ml">
            </div>
            <div>
                <label class="block text-xs text-slate-600 mb-1 font-medium">Merek Awal</label>
                <input type="text" id="inputBrand" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-3 text-sm text-slate-900 focus:outline-none focus:border-blue-600 transition" placeholder="Contoh: Ultra Milk">
            </div>
            <div>
                <label class="block text-xs text-slate-600 mb-1 font-medium">Harga Satuan (Rp)</label>
                <input type="number" id="inputPrice" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-3 text-sm text-slate-900 focus:outline-none focus:border-blue-600 transition" placeholder="6000">
            </div>
            <div>
                <label class="block text-xs text-slate-600 mb-1 font-medium">Jumlah Stok</label>
                <input type="number" id="inputStock" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-3 text-sm text-slate-900 focus:outline-none focus:border-blue-600 transition" placeholder="10">
            </div>
            <div>
                <label class="block text-xs text-slate-600 mb-1 font-medium">Tanggal Kedaluwarsa</label>
                <input type="date" id="inputDate" class="w-full bg-blue-50/50 border border-blue-200 rounded-xl p-3 text-sm text-slate-900 focus:outline-none focus:border-blue-600 transition">
            </div>
            <div class="flex justify-end gap-3 pt-2">
                <button onclick="closeModal()" class="px-4 py-2 text-xs bg-blue-50 hover:bg-blue-100 text-blue-900 rounded-xl transition font-medium">Batal</button>
                <button onclick="addProduct()" class="px-4 py-2 text-xs bg-blue-700 hover:bg-blue-600 text-white font-semibold rounded-xl transition">Simpan Produk</button>
            </div>
        </div>
    </div>

    <script>
        let alarmSoundEnabled = true;
        let lastAlarmSignature = "";
        let audioCtx = null;
        let simMotionEnabled = true;
        let demandPulse = [10, 14, 16, 12];

        function getAudioContext() {
            if (!audioCtx) {
                const AudioContextClass = window.AudioContext || window.webkitAudioContext;
                if (AudioContextClass) audioCtx = new AudioContextClass();
            }
            if (audioCtx && audioCtx.state === "suspended") {
                audioCtx.resume().catch(() => {});
            }
            return audioCtx;
        }

        function playTone(freq, duration, delay, type = "sine", gainVal = 0.08) {
            const ctx = getAudioContext();
            if (!ctx) return;

            const startTime = ctx.currentTime + delay;
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();

            osc.type = type;
            osc.frequency.setValueAtTime(freq, startTime);

            gain.gain.setValueAtTime(0.0001, startTime);
            gain.gain.exponentialRampToValueAtTime(gainVal, startTime + 0.02);
            gain.gain.exponentialRampToValueAtTime(0.0001, startTime + duration);

            osc.connect(gain);
            gain.connect(ctx.destination);

            osc.start(startTime);
            osc.stop(startTime + duration + 0.03);
        }

        function playAlarmBySeverity(severity, force = false) {
            if (!alarmSoundEnabled && !force) return;

            if (severity === "danger" || severity === "both") {
                playTone(880, 0.14, 0.00, "sawtooth", 0.07);
                playTone(880, 0.14, 0.20, "sawtooth", 0.07);
                playTone(1046, 0.20, 0.40, "sawtooth", 0.08);
            }

            if (severity === "warning" || severity === "both") {
                const baseDelay = severity === "both" ? 0.75 : 0.00;
                playTone(587, 0.18, baseDelay, "triangle", 0.08);
                playTone(659, 0.24, baseDelay + 0.22, "triangle", 0.08);
            }
        }

        function toggleAlarmSound() {
            alarmSoundEnabled = !alarmSoundEnabled;
            document.getElementById("muteBtn").textContent = alarmSoundEnabled ? "Suara: ON" : "Suara: OFF";
            if (alarmSoundEnabled) getAudioContext();
        }

        function toggleSimMotion() {
            simMotionEnabled = !simMotionEnabled;
            document.getElementById("simBtn").textContent = simMotionEnabled ? "Gerak: ON" : "Gerak: OFF";
        }

        function goToDashboard() {
            getAudioContext();
            document.getElementById('landingPage').classList.add('hidden');
            document.getElementById('dashboardPage').classList.remove('hidden');
            window.scrollTo(0, 0);
            if (window.telemetryChartInstance) window.telemetryChartInstance.resize();
            const hasDanger = document.getElementById('countDanger').innerText !== "0";
            const hasWarning = document.getElementById('countWarning').innerText !== "0";
            if (hasDanger && hasWarning) playAlarmBySeverity('both', false);
            else if (hasDanger) playAlarmBySeverity('danger', false);
            else if (hasWarning) playAlarmBySeverity('warning', false);
        }

        function goToLanding() {
            document.getElementById('dashboardPage').classList.add('hidden');
            document.getElementById('landingPage').classList.remove('hidden');
            window.scrollTo(0, 0);
        }

        let inventory = [
            {
                id: 1,
                name: "Beras Premium 5kg",
                expanded: false,
                brands: [
                    { name: "Raja Lele", price: 68000, stock: 6, soldCount: 28, expiry: "2027-06-10" },
                    { name: "Sania", price: 65000, stock: 6, soldCount: 22, expiry: "2027-04-20" }
                ]
            },
            {
                id: 2,
                name: "Minyak Goreng 1L",
                expanded: false,
                brands: [
                    { name: "Bimoli", price: 19500, stock: 1, soldCount: 44, expiry: "2027-02-15" },
                    { name: "Fortune", price: 17500, stock: 1, soldCount: 36, expiry: "2026-12-26" }
                ]
            },
            {
                id: 3,
                name: "Susu Kental Manis",
                expanded: true,
                brands: [
                    { name: "Frisian Flag", price: 14500, stock: 4, soldCount: 31, expiry: "2027-05-20" },
                    { name: "Indomilk", price: 14000, stock: 0, soldCount: 49, expiry: "2027-03-10" },
                    { name: "Carnation", price: 13500, stock: 2, soldCount: 19, expiry: "2026-12-25" },
                    { name: "Nestle", price: 15000, stock: 5, soldCount: 14, expiry: "2027-07-01" }
                ]
            },
            {
                id: 4,
                name: "Roti Tawar Gandum",
                expanded: false,
                brands: [
                    { name: "Sari Roti", price: 16000, stock: 3, soldCount: 39, expiry: "2026-12-23" }
                ]
            }
        ];

        let activeBrandProductIndex = null;

        function getBrandStatus(brand) {
            const today = new Date();
            today.setHours(0, 0, 0, 0);
            const expiryDate = new Date(brand.expiry);
            const diffDays = Math.ceil((expiryDate - today) / (1000 * 60 * 60 * 24));

            if (brand.stock <= 0 || diffDays < 0) {
                return { type: "danger", label: "Habis / Expired", badge: "bg-rose-50 text-rose-700 border-rose-200" };
            }
            if (brand.stock <= 3 || diffDays <= 7) {
                return { type: "warning", label: "Mau Habis / Exp", badge: "bg-amber-50 text-amber-700 border-amber-200" };
            }
            return { type: "aman", label: "Aman", badge: "bg-emerald-50 text-emerald-700 border-emerald-200" };
        }

        function toggleBrands(pIndex) {
            inventory[pIndex].expanded = !inventory[pIndex].expanded;
            renderTable();
        }

        function updateAnalyticsAndChart() {
            const labels = [];
            const stockData = [];
            const buyManyData = [];
            const mustBuyData = [];
            const stockColors = [];
            const candidates = [];

            inventory.forEach((product, idx) => {
                const totalStock = product.brands.reduce((s, b) => s + b.stock, 0);
                const totalSold = product.brands.reduce((s, b) => s + (b.soldCount || 0), 0);

                const shortName = product.name
                    .replace(" Premium 5kg", "")
                    .replace(" Goreng 1L", "")
                    .replace(" Kental Manis", "")
                    .replace(" Tawar Gandum", "");

                const pulse = demandPulse[idx % demandPulse.length] || 10;
                const liveBuyMany = Math.max(4, Math.round((totalSold * 0.45) + pulse));
                const suggestedQty = Math.max(4, Math.ceil(liveBuyMany * 0.65) - Math.floor(totalStock * 0.35));

                labels.push(shortName);
                stockData.push(totalStock);
                buyManyData.push(liveBuyMany);
                mustBuyData.push(suggestedQty);

                if (totalStock === 0) stockColors.push("rgba(225, 29, 72, 0.85)");
                else if (totalStock <= 4) stockColors.push("rgba(245, 158, 11, 0.85)");
                else stockColors.push("rgba(29, 78, 216, 0.85)");

                const urgency = (liveBuyMany * 1.6) + Math.max(0, 12 - totalStock) * 6;
                candidates.push({
                    name: product.name,
                    topBrand: [...product.brands].sort((a, b) => (b.soldCount || 0) - (a.soldCount || 0))[0]?.name || "-",
                    stock: totalStock,
                    sold: totalSold,
                    buyMany: liveBuyMany,
                    urgency,
                    suggestedQty
                });
            });

            candidates.sort((a, b) => b.urgency - a.urgency);

            const top = candidates[0];
            if (top) {
                document.getElementById('smartBuyTitle').innerText = `${top.name} (+${top.suggestedQty} unit)`;
                document.getElementById('smartBuyDesc').innerText = `Arus beli tinggi (${top.buyMany} unit/sesi, merek terlaris ${top.topBrand}) dengan sisa stok ${top.stock} unit.`;
                const score = Math.min(99, Math.max(55, Math.round(top.urgency)));
                document.getElementById('smartBuyScore').innerText = `${score}%`;
                document.getElementById('smartBuyBar').style.width = `${score}%`;
            }

            document.getElementById('restockList').innerHTML = candidates.slice(0, 4).map((item, idx) => {
                const badgeClass = item.stock === 0
                    ? "bg-rose-50 text-rose-700 border-rose-200"
                    : item.stock <= 4
                        ? "bg-amber-50 text-amber-800 border-amber-200"
                        : "bg-blue-50 text-blue-800 border-blue-200";
                return `
                    <div class="p-3 rounded-xl border border-blue-100 bg-blue-50/40 flex items-center justify-between gap-2">
                        <div>
                            <p class="text-xs font-bold text-blue-950">${idx + 1}. ${item.name}</p>
                            <p class="text-[11px] text-slate-500">Beli: <strong>${item.buyMany}</strong> · Sisa: <strong>${item.stock}</strong></p>
                        </div>
                        <span class="text-[11px] font-mono font-semibold px-2 py-1 rounded-lg border ${badgeClass} shrink-0">
                            Beli +${item.suggestedQty}
                        </span>
                    </div>
                `;
            }).join('');

            if (window.telemetryChartInstance) {
                const chart = window.telemetryChartInstance;
                chart.data.labels = labels;
                chart.data.datasets[0].data = stockData;
                chart.data.datasets[0].backgroundColor = stockColors;
                chart.data.datasets[1].data = buyManyData;
                chart.data.datasets[2].data = mustBuyData;
                chart.update();
            }
        }

        function renderTable() {
            const tbody = document.getElementById('inventoryTable');
            tbody.innerHTML = '';

            let aman = 0, warning = 0, danger = 0;
            let dangerMessages = [];
            let warningMessages = [];

            inventory.forEach((product, pIndex) => {
                const totalStock = product.brands.reduce((s, b) => s + b.stock, 0);
                const prices = product.brands.map(b => b.price);
                const minP = Math.min(...prices);
                const maxP = Math.max(...prices);
                const priceLabel = minP === maxP
                    ? `Rp ${minP.toLocaleString('id-ID')}`
                    : `Rp ${minP.toLocaleString('id-ID')} - ${maxP.toLocaleString('id-ID')}`;

                const nearestExpiry = product.brands.map(b => b.expiry).sort()[0] || "-";
                const brandStatuses = product.brands.map(b => getBrandStatus(b));

                brandStatuses.forEach((st, bIdx) => {
                    const b = product.brands[bIdx];
                    if (st.type === "danger") {
                        danger++;
                        dangerMessages.push(`<strong>${product.name} (${b.name})</strong> habis atau kedaluwarsa`);
                    } else if (st.type === "warning") {
                        warning++;
                        warningMessages.push(`<strong>${product.name} (${b.name})</strong> menipis atau mau exp`);
                    } else {
                        aman++;
                    }
                });

                let summaryBadge = `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">Aman</span>`;
                if (brandStatuses.some(s => s.type === "danger")) {
                    summaryBadge = `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-rose-50 text-rose-700 border border-rose-200">Habis / Expired</span>`;
                } else if (brandStatuses.some(s => s.type === "warning")) {
                    summaryBadge = `<span class="px-2.5 py-1 rounded-full text-xs font-semibold bg-amber-50 text-amber-700 border border-amber-200">Mau Habis / Exp</span>`;
                }

                const arrow = product.expanded ? "▾" : "▸";
                const firstAvailableIdx = product.brands.findIndex(b => b.stock > 0);

                tbody.innerHTML += `
                    <tr class="hover:bg-blue-50/50 transition">
                        <td class="p-4">
                            <button onclick="toggleBrands(${pIndex})" class="flex items-center gap-2 text-left group">
                                <span class="w-5 h-5 inline-flex items-center justify-center rounded bg-blue-100 text-blue-800 border border-blue-200 text-xs font-bold">${arrow}</span>
                                <div>
                                    <span class="font-semibold text-blue-950 group-hover:text-blue-700">${product.name}</span>
                                    <span class="ml-2 text-[11px] font-mono bg-blue-100 text-blue-900 px-2 py-0.5 rounded-full">${product.brands.length} merek</span>
                                </div>
                            </button>
                        </td>
                        <td class="p-4 text-slate-600 font-mono text-xs">${priceLabel}</td>
                        <td class="p-4 font-medium">${totalStock} unit</td>
                        <td class="p-4 text-slate-500 font-mono text-xs">${nearestExpiry}</td>
                        <td class="p-4">${summaryBadge}</td>
                        <td class="p-4 flex items-center gap-2">
                            <button onclick="openBrandModal(${pIndex})" class="bg-blue-50 hover:bg-blue-100 text-blue-900 text-xs font-semibold px-2.5 py-1.5 rounded-lg border border-blue-200 transition">
                                + Merek
                            </button>
                            <button onclick="sellAndPrint(${pIndex}, ${firstAvailableIdx})" class="bg-blue-700 hover:bg-blue-600 text-white text-xs font-semibold px-3 py-1.5 rounded-lg transition shadow-xs flex items-center gap-1">
                                Jual & Cetak
                            </button>
                            <button onclick="deleteItem(${pIndex})" class="text-rose-700 hover:text-rose-800 text-xs font-medium bg-rose-50 px-2.5 py-1.5 rounded-lg border border-rose-200 transition">
                                Hapus
                            </button>
                        </td>
                    </tr>
                `;

                if (product.expanded) {
                    const brandRows = product.brands.map((brand, bIndex) => {
                        const st = getBrandStatus(brand);
                        return `
                            <div class="flex flex-wrap items-center justify-between gap-3 py-2.5 px-3 bg-white rounded-xl border border-blue-200/70">
                                <div class="min-w-[160px]">
                                    <p class="text-xs font-bold text-blue-950">${brand.name}</p>
                                    <p class="text-[11px] text-slate-500 font-mono">Exp: ${brand.expiry} · Terjual: ${brand.soldCount || 0}</p>
                                </div>
                                <div class="text-xs font-mono text-slate-700">Rp ${brand.price.toLocaleString('id-ID')}</div>
                                <div class="text-xs font-semibold text-blue-950">${brand.stock} unit</div>
                                <span class="px-2 py-0.5 rounded-full text-[11px] font-semibold border ${st.badge}">${st.label}</span>
                                <div class="flex items-center gap-1.5">
                                    <button onclick="sellAndPrint(${pIndex}, ${bIndex})" ${brand.stock <= 0 ? 'disabled' : ''} class="bg-blue-700 hover:bg-blue-600 disabled:opacity-40 text-white text-[11px] font-semibold px-2.5 py-1 rounded-lg transition">
                                        Jual & Cetak
                                    </button>
                                    <button onclick="deleteBrand(${pIndex}, ${bIndex})" class="text-rose-700 bg-rose-50 border border-rose-200 text-[11px] px-2 py-1 rounded-lg">
                                        Hapus
                                    </button>
                                </div>
                            </div>
                        `;
                    }).join('');

                    tbody.innerHTML += `
                        <tr class="bg-blue-50/70">
                            <td colspan="6" class="px-6 py-3">
                                <div class="grid grid-cols-1 gap-2">${brandRows}</div>
                            </td>
                        </tr>
                    `;
                }
            });

            document.getElementById('countAman').innerText = aman;
            document.getElementById('countWarning').innerText = warning;
            document.getElementById('countDanger').innerText = danger;

            const dangerBox = document.getElementById("alarmDangerBox");
            const dangerText = document.getElementById("alarmDangerText");
            const warningBox = document.getElementById("alarmWarningBox");
            const warningText = document.getElementById("alarmWarningText");
            const statusDot = document.getElementById("alarmStatusDot");

            if (dangerMessages.length > 0) {
                dangerBox.classList.remove("hidden");
                dangerBox.classList.add("flex");
                dangerText.innerHTML = dangerMessages.join(" | ");
            } else {
                dangerBox.classList.add("hidden");
                dangerBox.classList.remove("flex");
            }

            if (warningMessages.length > 0) {
                warningBox.classList.remove("hidden");
                warningBox.classList.add("flex");
                warningText.innerHTML = warningMessages.join(" | ");
            } else {
                warningBox.classList.add("hidden");
                warningBox.classList.remove("flex");
            }

            if (dangerMessages.length > 0) {
                statusDot.className = "w-2.5 h-2.5 rounded-full bg-rose-600 animate-ping";
            } else if (warningMessages.length > 0) {
                statusDot.className = "w-2.5 h-2.5 rounded-full bg-amber-400 animate-pulse";
            } else {
                statusDot.className = "w-2.5 h-2.5 rounded-full bg-emerald-500";
            }

            const currentSignature = `${dangerMessages.join(";")}||${warningMessages.join(";")}`;
            if ((dangerMessages.length > 0 || warningMessages.length > 0) && currentSignature !== lastAlarmSignature) {
                lastAlarmSignature = currentSignature;
                if (dangerMessages.length > 0 && warningMessages.length > 0) {
                    playAlarmBySeverity("both", false);
                } else if (dangerMessages.length > 0) {
                    playAlarmBySeverity("danger", false);
                } else {
                    playAlarmBySeverity("warning", false);
                }
            }

            updateAnalyticsAndChart();
        }

        function openBrandModal(pIndex) {
            activeBrandProductIndex = pIndex;
            document.getElementById('brandModalTitle').innerText = inventory[pIndex].name;
            document.getElementById('brandModal').classList.remove('hidden');
            document.getElementById('brandModal').classList.add('flex');
        }

        function closeBrandModal() {
            document.getElementById('brandModal').classList.add('hidden');
            document.getElementById('brandModal').classList.remove('flex');
            activeBrandProductIndex = null;
        }

        function addBrandVariant() {
            if (activeBrandProductIndex === null) return;
            const name = document.getElementById('brandNameInput').value.trim();
            const price = parseInt(document.getElementById('brandPriceInput').value, 10);
            const stock = parseInt(document.getElementById('brandStockInput').value, 10);
            const expiry = document.getElementById('brandExpiryInput').value;

            if (!name || isNaN(price) || isNaN(stock) || !expiry) {
                alert("Mohon lengkapi seluruh kolom merek!");
                return;
            }

            inventory[activeBrandProductIndex].brands.push({ name, price, stock, soldCount: 0, expiry });
            inventory[activeBrandProductIndex].expanded = true;

            document.getElementById('brandNameInput').value = '';
            document.getElementById('brandPriceInput').value = '';
            document.getElementById('brandStockInput').value = '';
            document.getElementById('brandExpiryInput').value = '';

            closeBrandModal();
            renderTable();
        }

        function deleteBrand(pIndex, bIndex) {
            if (inventory[pIndex].brands.length === 1) {
                alert("Minimal harus ada 1 merek pada produk ini.");
                return;
            }
            inventory[pIndex].brands.splice(bIndex, 1);
            renderTable();
        }

        function sellAndPrint(pIndex, bIndex) {
            const product = inventory[pIndex];
            if (bIndex === -1 || !product.brands[bIndex] || product.brands[bIndex].stock <= 0) {
                alert("Stok barang ini sudah habis! Tidak dapat dijual.");
                return;
            }

            const brand = product.brands[bIndex];
            brand.stock -= 1;
            brand.soldCount = (brand.soldCount || 0) + 1;
            demandPulse[pIndex % demandPulse.length] = (demandPulse[pIndex % demandPulse.length] || 10) + 4;

            const now = new Date();
            document.getElementById('receiptDate').innerText = `Waktu: ${now.toLocaleString('id-ID')}`;
            document.getElementById('receiptItem').innerText = `1x ${product.name} - ${brand.name}`;
            document.getElementById('receiptPrice').innerText = `Total: Rp ${brand.price.toLocaleString('id-ID')}`;

            renderTable();

            setTimeout(() => {
                window.print();
            }, 200);
        }

        function openModal() {
            document.getElementById('productModal').classList.remove('hidden');
            document.getElementById('productModal').classList.add('flex');
        }

        function closeModal() {
            document.getElementById('productModal').classList.add('hidden');
            document.getElementById('productModal').classList.remove('flex');
        }

        function addProduct() {
            const name = document.getElementById('inputName').value.trim();
            const brand = document.getElementById('inputBrand').value.trim() || "Standar";
            const price = parseInt(document.getElementById('inputPrice').value, 10);
            const stock = parseInt(document.getElementById('inputStock').value, 10);
            const expiry = document.getElementById('inputDate').value;

            if (!name || isNaN(price) || isNaN(stock) || !expiry) {
                alert("Mohon lengkapi seluruh kolom formulir!");
                return;
            }

            inventory.push({
                id: Date.now(),
                name,
                expanded: true,
                brands: [{ name: brand, price, stock, soldCount: 0, expiry }]
            });
            demandPulse.push(12);

            closeModal();
            renderTable();

            document.getElementById('inputName').value = '';
            document.getElementById('inputBrand').value = '';
            document.getElementById('inputPrice').value = '';
            document.getElementById('inputStock').value = '';
            document.getElementById('inputDate').value = '';
        }

        function deleteItem(index) {
            inventory.splice(index, 1);
            renderTable();
        }

        async function connectBluetoothPrinter() {
            const btn = document.getElementById('btButton');
            try {
                btn.innerText = "Mencari Printer...";
                const device = await navigator.bluetooth.requestDevice({
                    acceptAllDevices: true,
                    optionalServices: ['000018f0-0000-1000-8000-00805f9b34fb']
                });
                btn.innerText = "Terhubung: " + device.name;
                alert("Berhasil terhubung ke perangkat Bluetooth: " + device.name);
            } catch (error) {
                console.error("Koneksi dibatalkan / gagal:", error);
                btn.innerText = "Sambung Bluetooth";
            }
        }

        const ctx = document.getElementById('telemetryChart').getContext('2d');
        const telemetryChart = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: [],
                datasets: [
                    {
                        label: 'Sisa Stok',
                        data: [],
                        backgroundColor: [],
                        borderRadius: 7
                    },
                    {
                        label: 'Beli Banyak (Live)',
                        data: [],
                        backgroundColor: 'rgba(14, 165, 233, 0.82)',
                        borderRadius: 7
                    },
                    {
                        label: 'Harus Dibeli',
                        data: [],
                        backgroundColor: 'rgba(245, 158, 11, 0.88)',
                        borderRadius: 7
                    }
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                animation: { duration: 650, easing: 'easeOutQuart' },
                plugins: {
                    legend: { position: 'top', labels: { font: { family: 'Plus Jakarta Sans', size: 11 } } }
                },
                scales: {
                    x: { grid: { display: false }, ticks: { color: '#1e3a8a', font: { family: 'Plus Jakarta Sans', size: 11, weight: '600' } } },
                    y: { beginAtZero: true, grid: { color: '#eff6ff' }, ticks: { color: '#64748b', font: { family: 'Plus Jakarta Sans', size: 11 } } }
                }
            }
        });
        window.telemetryChartInstance = telemetryChart;

        renderTable();

        setInterval(() => {
            if (!simMotionEnabled) return;

            const traffic = Math.floor(Math.random() * (95 - 45 + 1)) + 45;
            document.getElementById('currentTrafficLabel').innerText = `${traffic} org`;

            demandPulse = inventory.map((_, i) => {
                const prev = demandPulse[i] ?? 12;
                const delta = Math.floor(Math.random() * 13) - 6;
                return Math.max(2, Math.min(35, prev + delta));
            });

            updateAnalyticsAndChart();
        }, 1800);
    </script>
</body>
</html>
