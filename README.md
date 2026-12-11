<!DOCTYPE html>
<html lang="id" class="dark scroll-smooth">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rizqi Wahyudi | Portfolio Siswa Kelas X TKJ SMK Telkom Malang</title>
  <meta name="description" content="Personal Portfolio Rizqi Wahyudi - Siswa Kelas X Teknik Komputer dan Jaringan (TKJ) SMK Telkom Malang.">
  <link rel="icon" type="image/svg+xml" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' rx='28' fill='%232563EB'/><text x='50' y='65' font-family='sans-serif' font-size='44' font-weight='900' fill='white' text-anchor='middle'>RW</text></svg>">
  
  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          colors: {
            dark: {
              bg: '#0B1120',
              card: '#111827',
              border: '#263449',
              text: '#F8FAFC',
              muted: '#94A3B8'
            },
            accent: '#3B82F6'
          },
          fontFamily: {
            sans: ['"Plus Jakarta Sans"', 'Inter', 'sans-serif']
          }
        }
      }
    }
  </script>

  <!-- Lucide Icons CDN -->
  <script src="https://unpkg.com/lucide@latest"></script>

  <style>
    :root {
      --bg-main: #0B1120;
      --bg-secondary: #111827;
      --accent: #3B82F6;
      --text-primary: #F8FAFC;
      --text-secondary: #94A3B8;
      --border-color: #263449;
    }

    html.light {
      --bg-main: #F8FAFC;
      --bg-secondary: #FFFFFF;
      --accent: #2563EB;
      --text-primary: #0F172A;
      --text-secondary: #475569;
      --border-color: #E2E8F0;
    }

    body {
      background-color: var(--bg-main);
      color: var(--text-primary);
      font-family: 'Plus Jakarta Sans', 'Inter', system-ui, sans-serif;
      overflow-x: hidden;
      transition: background-color 0.3s ease, color 0.3s ease;
    }

    .glass-panel {
      background: rgba(17, 24, 39, 0.7);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(38, 52, 73, 0.8);
    }
    .light .glass-panel {
      background: rgba(255, 255, 255, 0.85);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
      border: 1px solid rgba(226, 232, 240, 0.9);
    }

    .glass-nav {
      background: rgba(11, 17, 32, 0.88);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(38, 52, 73, 0.7);
    }
    .light .glass-nav {
      background: rgba(255, 255, 255, 0.9);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(226, 232, 240, 0.8);
    }

    ::-webkit-scrollbar {
      width: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0B1120;
    }
    .light ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #263449;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #3B82F6;
    }

    .shadow-glow {
      box-shadow: 0 0 25px -5px rgba(59, 130, 246, 0.35);
    }
    .shadow-glow-lg {
      box-shadow: 0 0 45px -5px rgba(59, 130, 246, 0.5);
    }

    @keyframes floatSlow {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }
    .float-slow {
      animation: floatSlow 5s ease-in-out infinite;
    }
  </style>
</head>
<body class="bg-[#0B1120] text-[#F8FAFC]">

  <!-- Top Scroll Progress Bar -->
  <div class="fixed top-0 left-0 right-0 h-[3px] bg-transparent z-[70]">
    <div id="scroll-progress" class="h-full bg-gradient-to-r from-blue-600 via-cyan-400 to-blue-500 w-0 transition-all duration-100 shadow-glow"></div>
  </div>

  <!-- NAVBAR -->
  <header id="main-nav" class="fixed top-0 left-0 right-0 z-50 py-5 transition-all duration-300">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex items-center justify-between">
      <!-- Logo Initial -->
      <a href="#home" class="flex items-center gap-3 group">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-tr from-blue-600 to-cyan-500 flex items-center justify-center text-white font-bold text-lg shadow-md group-hover:scale-105 group-hover:shadow-glow transition-all">
          RW
        </div>
        <div class="flex flex-col">
          <span class="font-bold text-base sm:text-lg tracking-tight text-white group-hover:text-blue-400 transition-colors">
            Rizqi Wahyudi
          </span>
          <span class="text-[11px] text-slate-400 uppercase tracking-wider font-medium">
            Kelas X TKJ 2 • SMK Telkom Malang
          </span>
        </div>
      </a>

      <!-- Desktop Nav Menu -->
      <nav class="hidden lg:flex items-center gap-1 xl:gap-2">
        <a href="#home" class="nav-item px-3 py-2 rounded-lg text-sm font-semibold text-blue-400 bg-blue-500/10 transition-all">Home</a>
        <a href="#about" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">About</a>
        <a href="#skills" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">Skills</a>
        <a href="#projects" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">Projects</a>
        <a href="#pelatihan" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">Pelatihan</a>
        <a href="#education" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">Education</a>
        <a href="#experience" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">Experience</a>
        <a href="#contact" class="nav-item px-3 py-2 rounded-lg text-sm font-medium text-slate-300 hover:text-white hover:bg-slate-800/40 transition-all">Contact</a>
      </nav>

      <!-- Action Buttons: Theme Toggle -->
      <div class="hidden sm:flex items-center gap-3">
        <button onclick="toggleTheme()" aria-label="Toggle Theme" class="p-2.5 rounded-xl border border-slate-700/60 bg-slate-800/40 text-slate-300 hover:text-white hover:border-blue-500 transition-all" title="Ganti Mode Terang / Gelap">
          <i id="theme-icon" data-lucide="sun" class="w-4 h-4 text-amber-400"></i>
        </button>
        <a href="#contact" class="flex items-center gap-2 px-4 py-2 rounded-xl text-sm font-semibold text-white bg-blue-600 hover:bg-blue-500 shadow-md hover:shadow-glow transition-all">
          <i data-lucide="mail" class="w-4 h-4"></i>
          <span>Hubungi Saya</span>
        </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>
      </div>

      <!-- Mobile Button -->
      <div class="flex items-center gap-2 lg:hidden">
        <button onclick="toggleTheme()" class="p-2 rounded-lg text-slate-300 bg-slate-800 border border-slate-700">
          <i id="theme-icon-mobile" data-lucide="sun" class="w-4 h-4 text-amber-400"></i>
        </button>
        <button onclick="toggleMobileMenu()" class="p-2 rounded-lg text-slate-300 bg-slate-800/60 border border-slate-700">
          <i data-lucide="menu" class="w-5 h-5"></i>
        </button>
      </div>
    </div>

    <!-- Mobile Dropdown Menu -->
    <div id="mobile-menu" class="hidden lg:hidden mt-3 px-4 py-4 max-w-7xl mx-auto glass-panel rounded-2xl border border-slate-700/80 shadow-2xl flex flex-col gap-1 text-sm">
      <a href="#home" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-blue-400 bg-blue-500/10 font-semibold">Home</a>
      <a href="#about" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">About</a>
      <a href="#skills" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">Skills</a>
      <a href="#projects" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">Projects</a>
      <a href="#pelatihan" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">Pelatihan</a>
      <a href="#education" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">Education</a>
      <a href="#experience" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">Experience</a>
      <a href="#contact" onclick="toggleMobileMenu()" class="px-3 py-2 rounded-lg text-slate-300 hover:text-white">Contact</a>
    </div>
  </header>

  <!-- MAIN WRAPPER -->
  <main class="space-y-24 sm:space-y-32 pt-28 pb-20">

    <!-- 1. HOME SECTION -->
    <section id="home" class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-8 sm:pt-12 scroll-mt-28">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
        <!-- Kiri -->
        <div class="lg:col-span-7 space-y-6 text-left">
          <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full text-xs font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20 backdrop-blur-sm">
            <span class="w-2 h-2 rounded-full bg-blue-400 animate-ping"></span>
            <span>Siswa Kelas X TKJ 2 • SMK Telkom Malang</span>
          </div>

          <div>
            <p class="text-base sm:text-lg text-slate-300 font-medium">Hello, I'm</p>
            <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold text-white tracking-tight mt-1">
              Rizqi Wahyudi
            </h1>
            <div class="text-xl sm:text-2xl lg:text-3xl font-bold mt-2 text-slate-300 flex items-center flex-wrap gap-2">
              <span>Focus on</span>
              <span id="typing-text" class="text-blue-400 font-semibold"></span>
              <span class="w-1 h-6 bg-blue-400 animate-pulse"></span>
            </div>
          </div>

          <p class="text-sm sm:text-base text-slate-400 max-w-xl leading-relaxed">
            Siswa kelas 10 TKJ 2 di SMK Telkom Malang asal Kabupaten Kediri, Jawa Timur. Memiliki antusiasme tinggi dalam mempelajari arsitektur jaringan komputer, protokol TCP/IP, sistem server Linux, serta teknologi informasi modern.
          </p>

          <div class="flex flex-wrap items-center gap-3 pt-2">
            <a href="#projects" class="flex items-center gap-2 px-5 py-3 rounded-xl text-xs sm:text-sm font-semibold text-white bg-gradient-to-r from-blue-600 to-blue-500 hover:from-blue-500 hover:to-blue-600 shadow-md hover:shadow-glow transition-all">
              <span>View Projects</span>
              <i data-lucide="arrow-right" class="w-4 h-4"></i>
            </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>
            <a href="https://www.instagram.com/unamed111114/" target="_blank" rel="noreferrer" class="flex items-center gap-2 px-5 py-3 rounded-xl text-xs sm:text-sm font-semibold text-white bg-gradient-to-r from-pink-600 to-rose-500 hover:from-pink-500 hover:to-rose-600 shadow-md transition-all">
              <i data-lucide="instagram" class="w-4 h-4"></i>
              <span>Instagram</span>
            </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>
            <a href="#contact" class="flex items-center gap-2 px-5 py-3 rounded-xl text-xs sm:text-sm font-semibold text-slate-200 bg-slate-800/80 hover:bg-slate-700 border border-slate-700 transition-all">
              <i data-lucide="mail" class="w-4 h-4"></i>
              <span>Hubungi Saya</span>
            </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>
          </div>

          <div class="pt-4 flex items-center gap-3">
            <span class="text-xs uppercase tracking-wider text-slate-400 font-medium mr-2">Hubungi Langsung:</span>
            <a href="https://www.instagram.com/unamed111114/" target="_blank" rel="noreferrer" class="p-2.5 rounded-xl bg-slate-800/80 border border-slate-700 text-pink-400 hover:text-white hover:bg-pink-600 transition-all" title="Instagram @unamed111114"><i data-lucide="instagram" class="w-4 h-4"></i></a>
            <a href="https://wa.me/6281252886719" target="_blank" rel="noreferrer" class="p-2.5 rounded-xl bg-slate-800/80 border border-slate-700 text-emerald-400 hover:text-white hover:bg-emerald-600 transition-all" title="WhatsApp 081252886719"><i data-lucide="phone" class="w-4 h-4"></i></a>
            <a href="mailto:unamed111114@gmail.com" class="p-2.5 rounded-xl bg-slate-800/80 border border-slate-700 text-blue-400 hover:text-white hover:bg-blue-600 transition-all" title="Email unamed111114@gmail.com"><i data-lucide="mail" class="w-4 h-4"></i></a>
          </div>
        </div>

        <!-- Kanan: Foto Profil & Badges -->
        <div class="lg:col-span-5 flex justify-center">
          <div class="relative w-full max-w-sm sm:max-w-md">
            <div class="relative glass-panel rounded-3xl p-5 border border-slate-700/70 shadow-2xl bg-slate-900/60">
              <!-- Foto Profil Siswa (Permanen / Tetap) -->
              <div class="relative w-full aspect-[4/5] rounded-2xl overflow-hidden bg-gradient-to-b from-slate-800 to-slate-950 border border-slate-700/80 shadow-inner">
                <img 
                  id="user-profile-img" 
                  src="foto-profil.jpg" 
                  alt="Foto Rizqi Wahyudi - Siswa SMK Telkom Malang" 
                  onerror="this.onerror=null; this.src='rizqi-wahyudi.jpg';" 
                  class="w-full h-full object-cover object-center"
                >

                <!-- Overlay Identitas Tetap -->
                <div class="absolute inset-0 bg-gradient-to-t from-slate-950/95 via-slate-950/20 to-transparent flex flex-col justify-end p-5 pointer-events-none">
                  <h3 class="font-bold text-white text-lg drop-shadow">Rizqi Wahyudi</h3>
                  <p class="text-xs text-blue-400 font-medium">Siswa Kelas X TKJ 2</p>
                  <p class="text-[11px] text-slate-300">SMK Telkom Malang • Asal Kab. Kediri</p>
                </div>
              </div>

              <!-- Badges -->
              <div class="mt-4 flex flex-wrap gap-2 justify-center">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-slate-800 border border-slate-700 text-slate-200">
                  <i data-lucide="user-check" class="w-3 h-3 text-emerald-400"></i> Pelajar Aktif
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-slate-800 border border-slate-700 text-slate-200">
                  <i data-lucide="network" class="w-3 h-3 text-blue-400"></i> Kelas 10 TKJ 2
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-semibold bg-slate-800 border border-slate-700 text-slate-200">
                  <i data-lucide="map-pin" class="w-3 h-3 text-cyan-400"></i> Asal Kab. Kediri, Jatim
                </span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 2. ABOUT SECTION -->
    <section id="about" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8 scroll-mt-28">
      <div class="space-y-2">
        <span class="text-xs font-bold uppercase tracking-wider text-blue-400">About Me</span>
        <h2 class="text-2xl sm:text-4xl font-extrabold text-white">Profil & Perjalanan Belajar</h2>
        <p class="text-sm text-slate-400 max-w-2xl">Mengenal lebih dekat dedikasi, latar belakang pendidikan di SMK Telkom Malang, minat eksplorasi IT, serta visi karier.</p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        <!-- Personal Info Table (Kiri) -->
        <div class="lg:col-span-5 glass-panel rounded-3xl p-6 sm:p-8 border border-slate-800 space-y-4">
          <h3 class="text-base font-bold text-white flex items-center gap-2">
            <i data-lucide="user" class="w-4 h-4 text-blue-400"></i>
            <span>Identitas Diri</span>
          </h3>
          <div class="space-y-3 text-xs">
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Nama Lengkap</span>
              <span class="font-semibold text-white">Rizqi Wahyudi</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Nama Panggilan</span>
              <span class="font-semibold text-white">Rizqi</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Sekolah</span>
              <span class="font-semibold text-white">SMK Telkom Malang</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Kelas</span>
              <span class="font-semibold text-white">X (Sepuluh)</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Jurusan</span>
              <span class="font-semibold text-white">Teknik Komputer dan Jaringan (TKJ)</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Domisili</span>
              <span class="font-semibold text-white">Malang, Jawa Timur</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Status</span>
              <span class="font-semibold text-emerald-400">Pelajar Aktif</span>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">Instagram</span>
              <a href="https://www.instagram.com/unamed111114/" target="_blank" class="font-semibold text-pink-400 hover:underline">@unamed111114</a>
            </div>
            <div class="p-3 rounded-xl bg-slate-850/80 border border-slate-800 flex justify-between">
              <span class="text-slate-400">WhatsApp</span>
              <a href="https://wa.me/6281252886719" target="_blank" class="font-semibold text-emerald-400 hover:underline">081252886719</a>
            </div>
          </div>
        </div>

        <!-- Story & Goals (Kanan) -->
        <div class="lg:col-span-7 glass-panel rounded-3xl p-6 sm:p-8 border border-slate-800 space-y-4 text-sm text-slate-300 leading-relaxed">
          <h3 class="text-lg font-bold text-white">Deskripsi Personal</h3>
          <p>
            Halo! Saya <strong>Rizqi Wahyudi</strong>, pelajar aktif kelas X program keahlian <strong>Teknik Komputer dan Jaringan (TKJ) di SMK Telkom Malang</strong>. Berdomisili di Malang, Jawa Timur, saya memiliki minat mendalam pada dunia teknologi informasi, khususnya rekayasa jaringan, konfigurasi perangkat jaringan, dan sistem operasi Linux.
          </p>
          <p>
            Di SMK Telkom Malang, saya mendalami fondasi protokol jaringan (TCP/IP), pengkabelan jaringan LAN (crimping UTP), simulasi jaringan dengan Cisco Packet Tracer, konfigurasi dasar router MikroTik, serta eksplorasi hardware komputer.
          </p>
          <div class="pt-4 border-t border-slate-800 space-y-2">
            <h4 class="text-xs font-bold uppercase tracking-wider text-blue-400">Tujuan & Minat Belajar</h4>
            <div class="space-y-1.5 text-xs text-slate-300">
              <p>• Menguasai konfigurasi routing, switching, dan keamanan jaringan komputer secara profesional.</p>
              <p>• Memperdalam administrasi sistem server berbasis Linux dan otomasi teknologi.</p>
              <p>• Berperan aktif dalam kegiatan praktikum laboratorium dan proyek teknologi di lingkungan sekolah.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. SKILLS SECTION -->
    <section id="skills" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8 scroll-mt-28">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-blue-400">Proficiency</span>
          <h2 class="text-2xl sm:text-4xl font-extrabold text-white">Kemampuan & Keahlian Teknis</h2>
        </div>
        <!-- Filter Tabs -->
        <div class="flex flex-wrap gap-2 text-xs">
          <button onclick="filterSkills('all')" class="skill-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-blue-600 text-white">All</button>
          <button onclick="filterSkills('networking')" class="skill-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">Networking</button>
          <button onclick="filterSkills('programming')" class="skill-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">Programming</button>
          <button onclick="filterSkills('system')" class="skill-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">SysAdmin & Cloud</button>
          <button onclick="filterSkills('other')" class="skill-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">Other</button>
        </div>
      </div>

      <!-- Skills Cards Grid -->
      <div id="skills-container" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
        <!-- Networking -->
        <div class="skill-card networking glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Computer Networking</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">OSI Layer, Subnetting VLSM, VLAN, Routing Switch</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card networking glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">TCP/IP Protocols</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">DNS, DHCP, NAT, FTP, HTTP/S, Packet Analysis</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card networking glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Cisco Packet Tracer</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">Simulasi topologi jaringan, routing OSPF & Static</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card networking glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">MikroTik RouterOS</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">Winbox, Firewall Filter, Queue Limiter, Hotspot</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <!-- Programming -->
        <div class="skill-card programming glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">HTML & Semantic Web</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">Advanced</span></div>
          <p class="text-xs text-slate-400 mt-2">HTML5, struktur semantik, aksesibilitas web</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-emerald-500 h-1.5 rounded-full w-full"></div></div>
        </div>

        <div class="skill-card programming glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">CSS & Tailwind CSS</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">Responsive layout, glassmorphism, flexbox/grid</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card programming glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">JavaScript (ES6+)</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">DOM manipulation, fetch API, asynchronous JS</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card programming glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Python</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-amber-500/10 text-amber-400 border border-amber-500/20">Beginner</span></div>
          <p class="text-xs text-slate-400 mt-2">Scripting dasar, logika algoritma, automasi</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-amber-500 h-1.5 rounded-full w-1/3"></div></div>
        </div>

        <!-- System & Cloud -->
        <div class="skill-card system glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Linux Server</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">Ubuntu Server, Debian, CLI navigation, Nginx, SSH</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card system glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Proxmox Virtualization</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">VM management, bridged networking, storage backup</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card system glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Docker & Containers</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-amber-500/10 text-amber-400 border border-amber-500/20">Beginner</span></div>
          <p class="text-xs text-slate-400 mt-2">Container lifecycle, Dockerfile, docker-compose</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-amber-500 h-1.5 rounded-full w-1/3"></div></div>
        </div>

        <!-- Other -->
        <div class="skill-card other glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Arduino & IoT</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">Mikrokontroler, sensor ultrasonic/DHT11, relay</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card other glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Hardware Troubleshooting</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-blue-500/10 text-blue-400 border border-blue-500/20">Intermediate</span></div>
          <p class="text-xs text-slate-400 mt-2">Perakitan PC lab, crimping kabel UTP TIA/EIA-568B</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-blue-500 h-1.5 rounded-full w-2/3"></div></div>
        </div>

        <div class="skill-card other glass-panel p-4 rounded-xl border border-slate-800 flex flex-col justify-between">
          <div class="flex items-center justify-between"><h4 class="font-bold text-white text-sm">Problem Solving</h4><span class="px-2 py-0.5 rounded text-[10px] font-semibold bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">Advanced</span></div>
          <p class="text-xs text-slate-400 mt-2">Analisis akar masalah teknis, debugging sistematis</p>
          <div class="mt-3 w-full bg-slate-800 h-1.5 rounded-full"><div class="bg-emerald-500 h-1.5 rounded-full w-full"></div></div>
        </div>
      </div>
    </section>

    <!-- 4. PROJECTS SECTION -->
    <section id="projects" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8 scroll-mt-28">
      <div class="flex flex-col sm:flex-row sm:items-end justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-blue-400">Portfolio</span>
          <h2 class="text-2xl sm:text-4xl font-extrabold text-white">Proyek & Hasil Karya</h2>
        </div>
        <!-- Filter Tabs -->
        <div class="flex flex-wrap gap-2 text-xs">
          <button onclick="filterProjects('all')" class="project-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-blue-600 text-white">All Projects</button>
          <button onclick="filterProjects('web')" class="project-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">Web Dev</button>
          <button onclick="filterProjects('linux')" class="project-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">Linux & Server</button>
          <button onclick="filterProjects('iot')" class="project-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">IoT & Arduino</button>
          <button onclick="filterProjects('network')" class="project-filter-btn px-3.5 py-1.5 rounded-xl font-semibold bg-slate-800 text-slate-300 hover:text-white">Networking</button>
        </div>
      </div>

      <div id="projects-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <!-- Project 1: DUNIA GORDEN -->
        <div class="project-card web glass-panel rounded-2xl overflow-hidden border border-slate-800 hover:border-blue-500 transition-all flex flex-col justify-between">
          <div class="p-6 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-[10px] font-semibold uppercase px-2.5 py-0.5 rounded-full bg-blue-500/10 text-blue-400 border border-blue-500/20">Web Development</span>
              <span class="text-[10px] font-semibold text-emerald-400">Completed</span>
            </div>
            <h3 class="text-lg font-bold text-white">DUNIA GORDEN</h3>
            <p class="text-xs text-slate-400 leading-relaxed">Website e-commerce katalog produk kain gorden modern dan kalkulator estimasi ukuran jendela interaktif terintegrasi WhatsApp.</p>
            <div class="flex flex-wrap gap-1 text-[11px] text-blue-300 pt-1">
              <span class="px-2 py-0.5 rounded bg-slate-800">React</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">Tailwind CSS</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">JavaScript</span>
            </div>
          </div>
          <div class="p-6 pt-0 border-t border-slate-800 flex items-center justify-between">
            <button onclick="openProjectDetail('dunia-gorden')" class="text-xs font-semibold text-blue-400 hover:underline">View Details</button>
            <a href="https://github.com" target="_blank" class="p-2 text-slate-400 hover:text-white"><i data-lucide="github" class="w-4 h-4"></i></a>
          </div>
        </div>

        <!-- Project 2: Linux Homelab -->
        <div class="project-card linux glass-panel rounded-2xl overflow-hidden border border-slate-800 hover:border-blue-500 transition-all flex flex-col justify-between">
          <div class="p-6 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-[10px] font-semibold uppercase px-2.5 py-0.5 rounded-full bg-blue-500/10 text-blue-400 border border-blue-500/20">Linux & Server</span>
              <span class="text-[10px] font-semibold text-emerald-400">Completed</span>
            </div>
            <h3 class="text-lg font-bold text-white">Linux Homelab & Virtualization</h3>
            <p class="text-xs text-slate-400 leading-relaxed">Infrastruktur server mandiri berbasis Proxmox VE dengan Pi-hole DNS sinkhole, Nginx reverse proxy, dan deployment service via Docker.</p>
            <div class="flex flex-wrap gap-1 text-[11px] text-blue-300 pt-1">
              <span class="px-2 py-0.5 rounded bg-slate-800">Proxmox</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">Linux</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">Docker</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">Nginx</span>
            </div>
          </div>
          <div class="p-6 pt-0 border-t border-slate-800 flex items-center justify-between">
            <button onclick="openProjectDetail('linux-homelab')" class="text-xs font-semibold text-blue-400 hover:underline">View Details</button>
            <a href="https://github.com" target="_blank" class="p-2 text-slate-400 hover:text-white"><i data-lucide="github" class="w-4 h-4"></i></a>
          </div>
        </div>

        <!-- Project 3: Arduino -->
        <div class="project-card iot glass-panel rounded-2xl overflow-hidden border border-slate-800 hover:border-blue-500 transition-all flex flex-col justify-between">
          <div class="p-6 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-[10px] font-semibold uppercase px-2.5 py-0.5 rounded-full bg-blue-500/10 text-blue-400 border border-blue-500/20">IoT & Arduino</span>
              <span class="text-[10px] font-semibold text-emerald-400">Completed</span>
            </div>
            <h3 class="text-lg font-bold text-white">Arduino Smart Environment</h3>
            <p class="text-xs text-slate-400 leading-relaxed">Sistem monitoring suhu dan kelembaban ruangan dengan sensor DHT11, tampilan LCD 16x2 I2C, serta relay pemicu exhaust fan otomatis.</p>
            <div class="flex flex-wrap gap-1 text-[11px] text-blue-300 pt-1">
              <span class="px-2 py-0.5 rounded bg-slate-800">Arduino</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">C++</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">Sensor DHT11</span>
            </div>
          </div>
          <div class="p-6 pt-0 border-t border-slate-800 flex items-center justify-between">
            <button onclick="openProjectDetail('arduino')" class="text-xs font-semibold text-blue-400 hover:underline">View Details</button>
            <a href="https://github.com" target="_blank" class="p-2 text-slate-400 hover:text-white"><i data-lucide="github" class="w-4 h-4"></i></a>
          </div>
        </div>

        <!-- Project 4: Personal Website -->
        <div class="project-card web glass-panel rounded-2xl overflow-hidden border border-slate-800 hover:border-blue-500 transition-all flex flex-col justify-between">
          <div class="p-6 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-[10px] font-semibold uppercase px-2.5 py-0.5 rounded-full bg-blue-500/10 text-blue-400 border border-blue-500/20">Web Development</span>
              <span class="text-[10px] font-semibold text-emerald-400">Completed</span>
            </div>
            <h3 class="text-lg font-bold text-white">Personal Portfolio Website</h3>
            <p class="text-xs text-slate-400 leading-relaxed">Website portofolio digital modern dengan tema dark minimalis, glassmorphism, responsive UI, dan integrasi modal interaktif.</p>
            <div class="flex flex-wrap gap-1 text-[11px] text-blue-300 pt-1">
              <span class="px-2 py-0.5 rounded bg-slate-800">HTML5</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">Tailwind CSS</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">JavaScript</span>
            </div>
          </div>
          <div class="p-6 pt-0 border-t border-slate-800 flex items-center justify-between">
            <button onclick="openProjectDetail('portfolio')" class="text-xs font-semibold text-blue-400 hover:underline">View Details</button>
            <a href="https://github.com" target="_blank" class="p-2 text-slate-400 hover:text-white"><i data-lucide="github" class="w-4 h-4"></i></a>
          </div>
        </div>

        <!-- Project 5: Cisco Network -->
        <div class="project-card network glass-panel rounded-2xl overflow-hidden border border-slate-800 hover:border-blue-500 transition-all flex flex-col justify-between">
          <div class="p-6 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-[10px] font-semibold uppercase px-2.5 py-0.5 rounded-full bg-blue-500/10 text-blue-400 border border-blue-500/20">Networking</span>
              <span class="text-[10px] font-semibold text-emerald-400">Completed</span>
            </div>
            <h3 class="text-lg font-bold text-white">Enterprise Network Topology</h3>
            <p class="text-xs text-slate-400 leading-relaxed">Perancangan arsitektur jaringan multi-cabang kantor dengan routing protokol OSPF dinamis, VLAN 802.1Q, DHCP relay, dan ACL.</p>
            <div class="flex flex-wrap gap-1 text-[11px] text-blue-300 pt-1">
              <span class="px-2 py-0.5 rounded bg-slate-800">Packet Tracer</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">OSPF</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">VLAN</span>
              <span class="px-2 py-0.5 rounded bg-slate-800">ACL</span>
            </div>
          </div>
          <div class="p-6 pt-0 border-t border-slate-800 flex items-center justify-between">
            <button onclick="openProjectDetail('cisco')" class="text-xs font-semibold text-blue-400 hover:underline">View Details</button>
            <a href="https://github.com" target="_blank" class="p-2 text-slate-400 hover:text-white"><i data-lucide="github" class="w-4 h-4"></i></a>
          </div>
        </div>
      </div>
    </section>

    <!-- 5. CERTIFICATES SECTION -->
    

    <!-- 6. EDUCATION SECTION -->
    <section id="education" class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8 scroll-mt-28">
      <div class="space-y-2">
        <span class="text-xs font-bold uppercase tracking-wider text-blue-400">Academic Background</span>
        <h2 class="text-2xl sm:text-4xl font-extrabold text-white">Riwayat Pendidikan & Vokasi</h2>
      </div>

      <div class="relative pl-8 border-l-2 border-slate-800 space-y-10 ml-2">
        <!-- SMK -->
        <div class="relative">
          <div class="absolute -left-[41px] top-1.5 w-8 h-8 rounded-xl bg-slate-900 border-2 border-blue-500 flex items-center justify-center text-blue-400 shadow-glow">
            <i data-lucide="graduation-cap" class="w-4 h-4"></i>
          </div>
          <div class="glass-panel rounded-2xl p-6 border border-slate-800 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs text-blue-400 font-semibold">Kelas X — Teknik Komputer dan Jaringan (TKJ)</span>
              <span class="text-xs text-emerald-400 font-medium">Pelajar Aktif</span>
            </div>
            <h3 class="text-xl font-bold text-white">SMK Telkom Malang</h3>
            <p class="text-xs text-slate-400">Jl. Danau Ranau, Sawojajar, Kota Malang, Jawa Timur</p>
            <p class="text-sm text-slate-300 leading-relaxed">
              Menempuh pendidikan vokasi di SMK Telkom Malang dengan fokus keahlian Teknik Komputer dan Jaringan (TKJ): dasar jaringan komputer, protokol komunikasi data, Cisco Packet Tracer, administrasi sistem Linux, dan perangkat keras jaringan.
            </p>
          </div>
        </div>

        <!-- SMP -->
        <div class="relative">
          <div class="absolute -left-[41px] top-1.5 w-8 h-8 rounded-xl bg-slate-900 border-2 border-slate-700 flex items-center justify-center text-slate-400">
            <i data-lucide="book" class="w-4 h-4"></i>
          </div>
          <div class="glass-panel rounded-2xl p-6 border border-slate-800 space-y-3">
            <div class="flex items-center justify-between">
              <span class="text-xs text-slate-400 font-semibold">Sekolah Menengah Pertama (SMP)</span>
              <span class="text-xs text-slate-400">2020 — 2023</span>
            </div>
            <h3 class="text-xl font-bold text-white">Sekolah Menengah Pertama</h3>
            <p class="text-xs text-slate-400">Jawa Timur, Indonesia</p>
            <p class="text-sm text-slate-300 leading-relaxed">
              Membangun ketertarikan awal pada ilmu komputer, logika matematika, serta eksperimen perangkat keras dan software dasar.
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- 7. EXPERIENCE SECTION -->
    <section id="experience" class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8 scroll-mt-28">
      <div class="space-y-2">
        <span class="text-xs font-bold uppercase tracking-wider text-blue-400">Track Record</span>
        <h2 class="text-2xl sm:text-4xl font-extrabold text-white">Pengalaman & Praktik Lapangan</h2>
      </div>

      <div class="space-y-6">
        <div class="glass-panel rounded-2xl p-6 border border-slate-800 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs text-blue-400 font-semibold">Personal Projects</span>
            <span class="text-xs text-slate-400">2024 — Sekarang</span>
          </div>
          <h3 class="text-lg font-bold text-white">Lead Creator & System Builder</h3>
          <p class="text-xs text-slate-400">Independent Homelab & Network Infrastructure</p>
          <p class="text-sm text-slate-300 leading-relaxed">
            Membangun dan mengelola server lokal dengan Proxmox VE, DNS sinkhole lokal (Pi-hole), Nginx Reverse Proxy, dan deployment service via Docker.
          </p>
        </div>

        <div class="glass-panel rounded-2xl p-6 border border-slate-800 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs text-blue-400 font-semibold">Extracurricular Activities</span>
            <span class="text-xs text-slate-400">2023 — Sekarang</span>
          </div>
          <h3 class="text-lg font-bold text-white">Anggota Tim Praktik Lab Jaringan</h3>
          <p class="text-xs text-slate-400">Laboratorium Komputer & Jaringan SMK Telkom Malang</p>
          <p class="text-sm text-slate-300 leading-relaxed">
            Berpartisipasi aktif dalam sesi praktikum crimping kabel UTP (TIA/EIA-568B), konfigurasi router MikroTik fisik via Winbox, dan troubleshooting jaringan lab.
          </p>
        </div>

        <div class="glass-panel rounded-2xl p-6 border border-slate-800 space-y-3">
          <div class="flex items-center justify-between">
            <span class="text-xs text-blue-400 font-semibold">Organization</span>
            <span class="text-xs text-slate-400">2023 — Sekarang</span>
          </div>
          <h3 class="text-lg font-bold text-white">Peserta Komunitas Belajar Teknologi Moklet</h3>
          <p class="text-xs text-slate-400">Study Group IT & Coding SMK Telkom Malang</p>
          <p class="text-sm text-slate-300 leading-relaxed">
            Mengikuti sesi sharing rutin seputar perkembangan dunia IT, sharing wawasan persiapan sertifikasi kompetensi, dan challenge problem solving bersama rekan tim.
          </p>
        </div>
      </div>
    </section>

    <!-- 8. CONTACT SECTION -->
    <section id="contact" class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8 scroll-mt-28">
      <div class="space-y-2">
        <span class="text-xs font-bold uppercase tracking-wider text-blue-400">Get In Touch</span>
        <h2 class="text-2xl sm:text-4xl font-extrabold text-white">Hubungi Saya</h2>
        <p class="text-xs text-slate-400">Terbuka untuk diskusi proyek teknologi, kolaborasi jaringan, atau tawaran kesempatan PKL / Magang.</p>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
        <!-- Direct Contacts (Kiri) -->
        <div class="lg:col-span-5 space-y-4">
          <!-- WhatsApp Card -->
          <a href="https://wa.me/6281252886719" target="_blank" rel="noreferrer" class="glass-panel p-5 rounded-2xl border border-slate-800 flex items-center justify-between hover:border-emerald-500 transition-all block group">
            <div class="flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-emerald-500/10 text-emerald-400 flex items-center justify-center group-hover:scale-105 group-hover:bg-emerald-600 group-hover:text-white transition-all">
                <i data-lucide="phone" class="w-5 h-5"></i>
              </div>
              <div>
                <span class="text-xs text-slate-400 font-medium uppercase">WhatsApp (Chat Langsung)</span>
                <p class="text-sm font-bold text-white group-hover:text-emerald-300 transition-colors">081252886719</p>
              </div>
            </div>
            <i data-lucide="external-link" class="w-4 h-4 text-slate-500 group-hover:text-emerald-400 transition-colors"></i>
          </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>

          <!-- Instagram Card -->
          <a href="https://www.instagram.com/unamed111114/" target="_blank" rel="noreferrer" class="glass-panel p-5 rounded-2xl border border-slate-800 flex items-center justify-between hover:border-pink-500 transition-all block group">
            <div class="flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-pink-500/10 text-pink-400 flex items-center justify-center group-hover:scale-105 group-hover:bg-pink-600 group-hover:text-white transition-all">
                <i data-lucide="instagram" class="w-5 h-5"></i>
              </div>
              <div>
                <span class="text-xs text-slate-400 font-medium uppercase">Instagram</span>
                <p class="text-sm font-bold text-white group-hover:text-pink-300 transition-colors">@unamed111114</p>
              </div>
            </div>
            <i data-lucide="external-link" class="w-4 h-4 text-slate-500 group-hover:text-pink-400 transition-colors"></i>
          </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>

          <!-- Email Card -->
          <a href="mailto:unamed111114@gmail.com" class="glass-panel p-5 rounded-2xl border border-slate-800 flex items-center justify-between hover:border-blue-500 transition-all block group">
            <div class="flex items-center gap-4">
              <div class="w-12 h-12 rounded-xl bg-blue-500/10 text-blue-400 flex items-center justify-center group-hover:scale-105 group-hover:bg-blue-600 group-hover:text-white transition-all">
                <i data-lucide="mail" class="w-5 h-5"></i>
              </div>
              <div>
                <span class="text-xs text-slate-400 font-medium uppercase">Email Pribadi</span>
                <p class="text-sm font-bold text-white group-hover:text-blue-300 transition-colors">unamed111114@gmail.com</p>
              </div>
            </div>
            <i data-lucide="external-link" class="w-4 h-4 text-slate-500 group-hover:text-blue-400 transition-colors"></i>
          </a>
          <a href="https://www.instagram.com/unamed111114/" target="_blank" class="ml-2 text-pink-400 hover:text-pink-300" title="Instagram"><i data-lucide="instagram" class="w-5 h-5"></i></a>

          <!-- Domisili & Sekolah -->
          <div class="glass-panel p-5 rounded-2xl border border-slate-800 space-y-2 text-xs text-slate-400">
            <div class="flex items-center gap-2 text-slate-200 font-semibold">
              <i data-lucide="map-pin" class="w-4 h-4 text-blue-400"></i>
              <span>Malang, Jawa Timur</span>
            </div>
            <p class="pl-6 text-slate-400">SMK Telkom Malang — Jl. Danau Ranau, Sawojajar, Kota Malang</p>
          </div>
        </div>

        <!-- Contact Form (Kanan) -->
        <div class="lg:col-span-7 glass-panel p-8 rounded-3xl border border-slate-800 space-y-4">
          <h3 class="text-lg font-bold text-white">Kirim Pesan Langsung</h3>
          <form onsubmit="handleFormSubmit(event)" class="space-y-4">
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Nama Lengkap *</label>
              <input id="input-name" required type="text" placeholder="Nama Anda" class="w-full px-4 py-2.5 rounded-xl bg-slate-850 border border-slate-700 text-xs text-white focus:outline-none focus:border-blue-500">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Email *</label>
              <input id="input-email" required type="email" placeholder="nama@email.com" class="w-full px-4 py-2.5 rounded-xl bg-slate-850 border border-slate-700 text-xs text-white focus:outline-none focus:border-blue-500">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Subjek *</label>
              <input id="input-subject" required type="text" placeholder="Misal: Diskusi Proyek Web / Peluang PKL" class="w-full px-4 py-2.5 rounded-xl bg-slate-850 border border-slate-700 text-xs text-white focus:outline-none focus:border-blue-500">
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Pesan *</label>
              <textarea id="input-message" required rows="4" placeholder="Tuliskan pesan Anda di sini..." class="w-full px-4 py-2.5 rounded-xl bg-slate-850 border border-slate-700 text-xs text-white focus:outline-none focus:border-blue-500 resize-none"></textarea>
            </div>
            <button type="submit" class="w-full py-3 rounded-xl text-xs font-semibold text-white bg-blue-600 hover:bg-blue-500 shadow-md transition-all flex items-center justify-center gap-2">
              <i data-lucide="send" class="w-4 h-4"></i>
              <span>Kirim Pesan Sekarang</span>
            </button>
          </form>
          <div id="form-alert" class="hidden p-3 rounded-xl bg-emerald-950/40 border border-emerald-500/30 text-emerald-300 text-xs">
            Pesan Anda telah siap dan diarahkan ke email tujuan. Terima kasih!
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- FOOTER -->
  <footer class="border-t border-slate-800/80 bg-[#0B1120] text-slate-400 py-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-4">
      <div class="flex items-center justify-center gap-2">
        <div class="w-8 h-8 rounded-lg bg-blue-600 flex items-center justify-center text-white font-bold text-sm">RW</div>
        <span class="text-white font-bold text-base">Rizqi Wahyudi</span>
      </div>
      <p class="text-xs text-slate-400 max-w-md mx-auto">
        Personal Portfolio • Siswa Kelas X Teknik Komputer dan Jaringan (TKJ) SMK Telkom Malang.
      </p>
      <div class="pt-4 border-t border-slate-800 text-xs text-slate-500">
        © 2026 Rizqi Wahyudi. All rights reserved.
      </div>
    </div>
  </footer>

  <!-- BACK TO TOP BUTTON -->
  <button id="back-to-top" onclick="window.scrollTo({top:0, behavior:'smooth'})" class="fixed bottom-6 right-6 z-40 hidden p-3 rounded-xl bg-blue-600 text-white shadow-glow hover:scale-110 transition-all">
    <i data-lucide="chevron-up" class="w-5 h-5"></i>
  </button>

  <!-- MODAL: CERTIFICATE LIGHTBOX -->
  <div id="cert-modal" class="fixed inset-0 z-50 hidden bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-lg w-full p-6 space-y-4">
      <div class="flex items-center justify-between border-b border-slate-800 pb-3">
        <h3 id="cert-modal-title" class="font-bold text-white text-base">Sertifikat</h3>
        <button onclick="closeCertModal()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <div class="p-6 bg-slate-950 rounded-xl text-center space-y-2 border border-slate-800">
        <div class="text-xs text-blue-400 font-semibold" id="cert-modal-issuer"></div>
        <div class="text-xs text-slate-400" id="cert-modal-date"></div>
        <div class="text-xs font-mono text-slate-300 pt-2" id="cert-modal-id"></div>
      </div>
      <div class="flex justify-end">
        <button onclick="closeCertModal()" class="px-4 py-2 rounded-xl text-xs text-slate-300 bg-slate-800">Tutup</button>
      </div>
    </div>
  </div>

  <!-- MODAL: PROJECT DETAIL -->
  <div id="project-modal" class="fixed inset-0 z-50 hidden bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
    <div class="bg-slate-900 border border-slate-700 rounded-2xl max-w-2xl w-full p-6 space-y-4 max-h-[85vh] overflow-y-auto">
      <div class="flex items-center justify-between border-b border-slate-800 pb-3">
        <h3 id="proj-title" class="font-bold text-white text-base">Detail Proyek</h3>
        <button onclick="closeProjectDetail()" class="text-slate-400 hover:text-white"><i data-lucide="x" class="w-5 h-5"></i></button>
      </div>
      <div class="space-y-3 text-xs text-slate-300">
        <p id="proj-desc" class="leading-relaxed"></p>
        <div class="p-3 rounded-xl bg-slate-950 border border-slate-800 space-y-1">
          <span class="text-slate-400 font-semibold uppercase text-[10px]">Latar Belakang:</span>
          <p id="proj-bg"></p>
        </div>
        <div class="p-3 rounded-xl bg-slate-950 border border-slate-800 space-y-1">
          <span class="text-slate-400 font-semibold uppercase text-[10px]">Hasil & Pembelajaran:</span>
          <p id="proj-res"></p>
        </div>
      </div>
      <div class="flex justify-end pt-2 border-t border-slate-800">
        <button onclick="closeProjectDetail()" class="px-4 py-2 rounded-xl text-xs text-slate-300 bg-slate-800">Tutup</button>
      </div>
    </div>
  </div>

  <!-- JAVASCRIPT LOGIC (ALL IN ONE) -->
  <script>
    // Inisialisasi ikon
    lucide.createIcons();

    // Scroll Progress & Navbar & Back to Top
    window.addEventListener('scroll', () => {
      const progressBar = document.getElementById('scroll-progress');
      if (progressBar) {
        const totalHeight = document.documentElement.scrollHeight - window.innerHeight;
        const progress = totalHeight > 0 ? (window.scrollY / totalHeight) * 100 : 0;
        progressBar.style.width = `${progress}%`;
      }

      const nav = document.getElementById('main-nav');
      if (nav) {
        if (window.scrollY > 20) {
          nav.classList.add('glass-nav', 'shadow-lg', 'py-3');
          nav.classList.remove('py-5');
        } else {
          nav.classList.remove('glass-nav', 'shadow-lg', 'py-3');
          nav.classList.add('py-5');
        }
      }

      const backToTop = document.getElementById('back-to-top');
      if (backToTop) {
        if (window.scrollY > 300) {
          backToTop.classList.remove('hidden');
        } else {
          backToTop.classList.add('hidden');
        }
      }
    });

    // Mobile Menu
    function toggleMobileMenu() {
      const menu = document.getElementById('mobile-menu');
      if (menu) menu.classList.toggle('hidden');
    }

    // Theme Toggle (Dark/Light)
    function toggleTheme() {
      const html = document.documentElement;
      html.classList.toggle('dark');
      html.classList.toggle('light');
    }

    // Handle User Photo Upload & Preview
    function handleUserPhotoUpload(event) {
      const file = event.target.files[0];
      if (file) {
        const reader = new FileReader();
        reader.onload = function(e) {
          const img = document.getElementById('user-profile-img');
          if (img) {
            img.src = e.target.result;
            try {
              localStorage.setItem('user_profile_photo', e.target.result);
            } catch(err) {
              console.log('Local storage photo save skipped or quota exceeded');
            }
          }
        };
        reader.readAsDataURL(file);
      }
    }

    // Restore saved photo if exists
    document.addEventListener('DOMContentLoaded', () => {
      const savedPhoto = localStorage.getItem('user_profile_photo');
      if (savedPhoto) {
        const img = document.getElementById('user-profile-img');
        if (img) img.src = savedPhoto;
      }
    });

    // Cert Modal
    function openCertModal(title, issuer, date, certId) {
      document.getElementById('cert-modal-title').innerText = title;
      document.getElementById('cert-modal-issuer').innerText = issuer;
      document.getElementById('cert-modal-date').innerText = date;
      document.getElementById('cert-modal-id').innerText = certId ? `ID: ${certId}` : '';
      document.getElementById('cert-modal').classList.remove('hidden');
    }
    function closeCertModal() {
      document.getElementById('cert-modal').classList.add('hidden');
    }

    // Project Details Data
    const projectDetails = {
      'dunia-gorden': {
        title: 'DUNIA GORDEN — E-Commerce & Kalkulator Kain',
        desc: 'Aplikasi web katalog digital dan penjualan untuk toko gorden dengan kalkulator estimasi meteran bahan otomatis dan pemesanan direct WhatsApp.',
        bg: 'Banyak calon pembeli kesulitan mengukur kebutuhan kain dan mengestimasi harga sebelum berkunjung ke toko fisik.',
        res: 'Mempercepat proses konsultasi dan perhitungan bahan pelanggan hingga 60%.'
      },
      'linux-homelab': {
        title: 'Linux Homelab & Server Virtualization',
        desc: 'Eksperimen infrastruktur server mandiri menggunakan Proxmox VE hypervisor, Pi-hole DNS sinkhole, dan Nginx Reverse Proxy containerized.',
        bg: 'Kebutuhan lingkungan praktikum mandiri tanpa bergantung pada cloud berbayar.',
        res: 'Memperdalam keahlian Linux CLI, manajemen firewall, dan arsitektur container Docker.'
      },
      'arduino': {
        title: 'Arduino Smart Environment & Monitoring',
        desc: 'Sistem kendali otomatis sirkulasi pendingin udara berbasis mikrokontroler Arduino Uno, sensor DHT11, dan relay kipas.',
        bg: 'Mencegah overheating pada perangkat rack server lokal.',
        res: 'Suhu ruangan server terjaga stabil di bawah ambang batas 28°C secara otomatis.'
      },
      'portfolio': {
        title: 'Personal Portfolio Website',
        desc: 'Website representasi digital profesional dengan multi-section, glassmorphism, dan responsivitas mobile-first.',
        bg: 'Menyajikan profil kompetensi IT yang terstandarisasi untuk persiapan magang / PKL industri.',
        res: 'Memiliki identitas digital modern yang siap dibagikan ke LinkedIn dan calon tempat PKL.'
      },
      'cisco': {
        title: 'Enterprise Multi-Branch Network Topology',
        desc: 'Simulasi topologi jaringan korporat multi-cabang dengan perutean dinamis OSPF, segmentasi VLAN, dan filter keamanan ACL.',
        bg: 'Tugas studi kasus perancangan infrastruktur jaringan cabang kantor.',
        res: 'Seluruh cabang dan subnet departemen terhubung secara aman dengan konvergensi otomatis.'
      }
    };

    function openProjectDetail(key) {
      const data = projectDetails[key];
      if (!data) return;
      document.getElementById('proj-title').innerText = data.title;
      document.getElementById('proj-desc').innerText = data.desc;
      document.getElementById('proj-bg').innerText = data.bg;
      document.getElementById('proj-res').innerText = data.res;
      document.getElementById('project-modal').classList.remove('hidden');
    }
    function closeProjectDetail() {
      document.getElementById('project-modal').classList.add('hidden');
    }

    // Skills Filter
    function filterSkills(cat) {
      document.querySelectorAll('.skill-filter-btn').forEach(b => {
        b.classList.remove('bg-blue-600', 'text-white');
        b.classList.add('bg-slate-800', 'text-slate-300');
      });
      event.target.classList.add('bg-blue-600', 'text-white');
      event.target.classList.remove('bg-slate-800', 'text-slate-300');

      document.querySelectorAll('.skill-card').forEach(card => {
        if (cat === 'all' || card.classList.contains(cat)) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    // Projects Filter
    function filterProjects(cat) {
      document.querySelectorAll('.project-filter-btn').forEach(b => {
        b.classList.remove('bg-blue-600', 'text-white');
        b.classList.add('bg-slate-800', 'text-slate-300');
      });
      event.target.classList.add('bg-blue-600', 'text-white');
      event.target.classList.remove('bg-slate-800', 'text-slate-300');

      document.querySelectorAll('.project-card').forEach(card => {
        if (cat === 'all' || card.classList.contains(cat)) {
          card.classList.remove('hidden');
        } else {
          card.classList.add('hidden');
        }
      });
    }

    // Contact Form Handler
    function handleFormSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('input-name').value;
      const email = document.getElementById('input-email').value;
      const subject = document.getElementById('input-subject').value;
      const message = document.getElementById('input-message').value;

      const mailto = `mailto:unamed111114@gmail.com?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent("Nama: " + name + " (" + email + ")\n\n" + message)}`;
      window.open(mailto, '_blank');

      const alert = document.getElementById('form-alert');
      alert.classList.remove('hidden');
    }

    // Typing Animation
    document.addEventListener('DOMContentLoaded', () => {
      const typingElement = document.getElementById('typing-text');
      if (typingElement) {
        const roles = [
          "Siswa Kelas X TKJ",
          "Computer Network Enthusiast",
          "SMK Telkom Malang Student",
          "Linux & Hardware Explorer"
        ];
        let roleIdx = 0;
        let charIdx = 0;
        let isDeleting = false;

        function type() {
          const currentRole = roles[roleIdx];
          if (isDeleting) {
            typingElement.innerText = currentRole.substring(0, charIdx - 1);
            charIdx--;
          } else {
            typingElement.innerText = currentRole.substring(0, charIdx + 1);
            charIdx++;
          }

          let speed = isDeleting ? 40 : 80;
          if (!isDeleting && charIdx === currentRole.length) {
            speed = 1800;
            isDeleting = true;
          } else if (isDeleting && charIdx === 0) {
            isDeleting = false;
            roleIdx = (roleIdx + 1) % roles.length;
            speed = 300;
          }

          setTimeout(type, speed);
        }
        type();
      }
    });
  </script>
</body>
</html>
