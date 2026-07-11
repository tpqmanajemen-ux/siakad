<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aplikasi Web LPQ Al-Islam</title>
    <!-- Tailwind CSS untuk Styling Cepat dan Responsif -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome untuk Ikon -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- SheetJS untuk Ekspor Excel -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
    <!-- Chart.js untuk Grafik Dashboard -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        /* Styling Tambahan */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; background-color: #f3f4f6; }
        .sidebar-item { transition: all 0.3s ease; }
        .sidebar-item:hover, .sidebar-item.active { background-color: #047857; color: white; }
        .loader { border-top-color: #10b981; -webkit-animation: spinner 1.5s linear infinite; animation: spinner 1.5s linear infinite; }
        @keyframes spinner { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
        /* Transisi Modal */
        .modal-enter { opacity: 0; transform: scale(0.9); }
        .modal-enter-active { opacity: 1; transform: scale(1); transition: opacity 300ms, transform 300ms; }
    </style>
</head>
<body class="text-gray-800 antialiased overflow-hidden h-screen flex bg-gray-100">

    <!-- OVERLAY LOADING GLOBAL -->
    <div id="global-loader" class="fixed inset-0 bg-white bg-opacity-90 z-50 flex flex-col items-center justify-center hidden">
        <div class="loader ease-linear rounded-full border-4 border-t-4 border-gray-200 h-16 w-16 mb-4"></div>
        <h2 class="text-xl font-semibold text-gray-700" id="loader-text">Memuat Sistem...</h2>
    </div>

    <!-- LAYAR LOGIN -->
    <div id="login-screen" class="fixed inset-0 bg-green-800 z-40 flex items-center justify-center bg-cover bg-center" style="background-image: url('https://images.unsplash.com/photo-1590402494587-44b71d7772f6?q=80&w=2070&auto=format&fit=crop');">
        <div class="absolute inset-0 bg-green-900 opacity-80"></div>
        <div class="bg-white p-8 rounded-xl shadow-2xl w-full max-w-md z-10 relative">
            <div class="text-center mb-8">
                <div class="inline-block bg-green-100 p-3 rounded-full mb-3">
                    <i class="fas fa-quran text-4xl text-green-600"></i>
                </div>
                <h1 class="text-2xl font-bold text-gray-800">SIAKAD LPQ Al-Islam</h1>
                <p class="text-sm text-gray-500 mt-1">Sistem Informasi Akademik Al-Quran</p>
            </div>
            
            <form id="login-form" onsubmit="event.preventDefault(); auth.login();">
                <div class="mb-4">
                    <label class="block text-sm font-medium text-gray-700 mb-1">Username</label>
                    <div class="relative">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <i class="fas fa-user text-gray-400"></i>
                        </div>
                        <input type="text" id="login-username" class="pl-10 w-full px-4 py-2 border rounded-lg focus:ring-green-500 focus:border-green-500" placeholder="username" required>
                    </div>
                </div>
                <div class="mb-6">
                    <label class="block text-sm font-medium text-gray-700 mb-1">Password</label>
                    <div class="relative">
                        <div class="absolute inset-y-0 left-0 pl-3 flex items-center pointer-events-none">
                            <i class="fas fa-lock text-gray-400"></i>
                        </div>
                        <input type="password" id="login-password" class="pl-10 w-full px-4 py-2 border rounded-lg focus:ring-green-500 focus:border-green-500" placeholder="••••••••" required>
                    </div>
                </div>
                <button type="submit" class="w-full bg-green-600 hover:bg-green-700 text-white font-bold py-2 px-4 rounded-lg transition duration-200 shadow-md flex items-center justify-center">
                    <i class="fas fa-sign-in-alt mr-2"></i> Masuk
                </button>
            </form>
            
          
        </div>
    </div>

    <!-- SIDEBAR -->
    <aside id="sidebar" class="w-64 bg-white border-r shadow-sm flex-shrink-0 hidden md:flex flex-col transition-all duration-300">
        <div class="h-16 flex items-center px-6 border-b border-gray-100 bg-green-600 text-white">
            <i class="fas fa-book-open text-xl mr-3"></i>
            <span class="font-bold text-lg tracking-wide">LPQ Al-Islam</span>
        </div>
        
        <div class="flex-1 overflow-y-auto py-4">
            <nav class="px-3 space-y-1" id="nav-menu">
                <!-- Menu akan di-render dinamis berdasarkan role -->
            </nav>
        </div>
        
        <div class="p-4 border-t">
            <div class="flex items-center gap-3 mb-3">
                <div class="w-10 h-10 rounded-full bg-green-100 flex items-center justify-center text-green-700 font-bold" id="user-initial">A</div>
                <div class="overflow-hidden">
                    <p class="text-sm font-medium text-gray-800 truncate" id="user-name">Nama User</p>
                    <p class="text-xs text-gray-500 capitalize" id="user-role">Role</p>
                </div>
            </div>
            <button onclick="auth.logout()" class="w-full text-left px-3 py-2 text-sm text-red-600 hover:bg-red-50 rounded-md transition flex items-center">
                <i class="fas fa-sign-out-alt mr-2 w-5"></i> Keluar Sistem
            </button>
        </div>
    </aside>

    <!-- MAIN CONTENT AREA -->
    <div id="main-wrapper" class="flex-1 flex flex-col hidden h-full overflow-hidden">
        
        <!-- TOP HEADER -->
        <header class="h-16 bg-white border-b shadow-sm flex items-center justify-between px-4 lg:px-8 flex-shrink-0">
            <div class="flex items-center">
                <button onclick="ui.toggleSidebar()" class="md:hidden text-gray-500 hover:text-gray-700 mr-4">
                    <i class="fas fa-bars text-xl"></i>
                </button>
                <h2 id="page-title" class="text-xl font-semibold text-gray-800">Dashboard Utama</h2>
            </div>
            <div class="flex items-center gap-4">
                <div class="text-sm text-gray-500 hidden sm:block">
                    <i class="far fa-calendar-alt mr-1"></i> <span id="current-date"></span>
                </div>
            </div>
        </header>

        <!-- MAIN SCROLLABLE CONTENT -->
        <main id="content-area" class="flex-1 overflow-x-hidden overflow-y-auto bg-gray-50 p-4 lg:p-8">
            <!-- Konten dinamis akan dimuat ke sini -->
        </main>
    </div>

    <!-- TEMPLATES KONTEN (Disembunyikan, di-kloning via JS) -->
    <div id="templates" style="display: none;">
        
        <!-- TPL: PROFIL LEMBAGA -->
        <div id="tpl-profil">
            <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-6 max-w-3xl mx-auto mb-8">
                <div class="flex items-center mb-6 border-b pb-4">
                    <i class="fas fa-school text-2xl text-green-600 mr-3"></i>
                    <h3 class="text-xl font-bold text-gray-800">Profil Lembaga</h3>
                </div>
                <form id="form-profil" onsubmit="event.preventDefault(); modules.profil.save();">
                    <div class="flex flex-col md:flex-row gap-8 mb-6">
                        <div class="w-full md:w-1/3 flex flex-col items-center">
                            <div class="border-2 border-dashed border-gray-300 rounded-xl p-4 bg-gray-50 w-full flex flex-col items-center text-center">
                                <img id="profil-logo-preview" src="https://placehold.co/150x150/047857/ffffff?text=Logo" alt="Logo" class="w-32 h-32 object-cover rounded-full mb-4 shadow-sm border-4 border-white">
                                <label class="block text-sm font-medium text-gray-700 mb-1 w-full text-left">URL Logo (http://...)</label>
                                <input type="url" id="profil-logo" class="w-full px-3 py-2 border rounded-lg text-xs focus:ring-green-500" placeholder="https://link-gambar.com/logo.png" onchange="document.getElementById('profil-logo-preview').src = this.value || 'https://placehold.co/150x150/047857/ffffff?text=Logo'">
                            </div>
                        </div>
                        <div class="w-full md:w-2/3 space-y-4">
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Nama Lembaga <span class="text-red-500">*</span></label>
                                <input type="text" id="profil-nama" class="w-full px-4 py-2 border rounded-lg focus:ring-green-500" required>
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Alamat Lengkap <span class="text-red-500">*</span></label>
                                <textarea id="profil-alamat" class="w-full px-4 py-2 border rounded-lg focus:ring-green-500" rows="3" required></textarea>
                            </div>
                            <div>
                                <label class="block text-sm font-medium text-gray-700 mb-1">Website URL</label>
                                <input type="url" id="profil-website" class="w-full px-4 py-2 border rounded-lg focus:ring-green-500" placeholder="https://www.lpq-alislam.com">
                            </div>
                        </div>
                    </div>
                    <div class="flex justify-end pt-4 border-t border-gray-100">
                        <button type="submit" class="bg-green-600 hover:bg-green-700 text-white px-6 py-2 rounded-lg shadow-sm transition flex items-center">
                            <i class="fas fa-save mr-2"></i> Simpan Perubahan
                        </button>
                    </div>
                </form>
            </div>
        </div>

        <!-- TPL: DASHBOARD -->
        <div id="tpl-dashboard">
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
                <!-- Stats Cards -->
                <div class="bg-white rounded-xl shadow-sm p-6 border border-gray-100 border-l-4 border-l-blue-500">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-sm font-medium text-gray-500 mb-1">Total Santri Aktif</p>
                            <h3 class="text-3xl font-bold text-gray-800" id="dash-santri">-</h3>
                        </div>
                        <div class="p-3 bg-blue-50 rounded-lg text-blue-500"><i class="fas fa-users text-xl"></i></div>
                    </div>
                </div>
                <div class="bg-white rounded-xl shadow-sm p-6 border border-gray-100 border-l-4 border-l-green-500">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-sm font-medium text-gray-500 mb-1">Total Pengajar</p>
                            <h3 class="text-3xl font-bold text-gray-800" id="dash-guru">-</h3>
                        </div>
                        <div class="p-3 bg-green-50 rounded-lg text-green-500"><i class="fas fa-chalkboard-teacher text-xl"></i></div>
                    </div>
                </div>
                <div class="bg-white rounded-xl shadow-sm p-6 border border-gray-100 border-l-4 border-l-purple-500">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-sm font-medium text-gray-500 mb-1">Kehadiran Santri (Hari Ini)</p>
                            <h3 class="text-3xl font-bold text-gray-800" id="dash-absen-santri">-</h3>
                        </div>
                        <div class="p-3 bg-purple-50 rounded-lg text-purple-500"><i class="fas fa-user-check text-xl"></i></div>
                    </div>
                </div>
                <div class="bg-white rounded-xl shadow-sm p-6 border border-gray-100 border-l-4 border-l-orange-500">
                    <div class="flex justify-between items-start">
                        <div>
                            <p class="text-sm font-medium text-gray-500 mb-1">Total Rombel/Kelas</p>
                            <h3 class="text-3xl font-bold text-gray-800" id="dash-kelas">-</h3>
                        </div>
                        <div class="p-3 bg-orange-50 rounded-lg text-orange-500"><i class="fas fa-school text-xl"></i></div>
                    </div>
                </div>
            </div>

            <!-- Charts & Info -->
            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <div class="lg:col-span-2 bg-white rounded-xl shadow-sm border border-gray-100 p-6">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2">Grafik Pertumbuhan Hafalan (Ilustrasi)</h3>
                    <div class="h-64 relative w-full">
                        <canvas id="hafalanChart"></canvas>
                    </div>
                </div>
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-6">
                    <h3 class="text-lg font-semibold text-gray-800 mb-4 border-b pb-2">Informasi Lembaga</h3>
                    <div class="space-y-4" id="dash-profil-info">
                        <p class="text-gray-500 text-sm text-center">Memuat profil...</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- TPL: CRUD LAYOUT (Data Table Umum) -->
        <div id="tpl-crud">
            <div class="bg-white rounded-xl shadow-sm border border-gray-100">
                <div class="p-6 border-b border-gray-100 flex flex-col sm:flex-row justify-between items-center gap-4">
                    <div class="relative w-full sm:w-64">
                        <input type="text" id="dt-search" class="w-full pl-10 pr-4 py-2 border rounded-lg text-sm focus:ring-green-500" placeholder="Cari data...">
                        <i class="fas fa-search absolute left-3 top-2.5 text-gray-400"></i>
                    </div>
                    <div class="flex gap-2 w-full sm:w-auto" id="dt-actions">
                        <!-- Tombol Tambah, Export akan masuk sini -->
                    </div>
                </div>
                <div class="overflow-x-auto">
                    <table class="w-full text-left border-collapse" id="dt-table">
                        <thead>
                            <tr class="bg-gray-50 text-gray-600 text-sm border-b" id="dt-thead">
                                <!-- Headers -->
                            </tr>
                        </thead>
                        <tbody class="text-sm text-gray-700" id="dt-tbody">
                            <!-- Rows -->
                        </tbody>
                    </table>
                </div>
                <div class="p-4 border-t border-gray-100 text-sm text-gray-500 flex justify-between items-center">
                    <span id="dt-info">Menampilkan 0 data</span>
                </div>
            </div>
        </div>

        <!-- TPL: ABSENSI KELAS -->
        <div id="tpl-absensi">
            <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-6 mb-6">
                <div class="flex flex-wrap gap-4 items-end">
                    <div class="w-full sm:w-1/3">
                        <label class="block text-sm font-medium text-gray-700 mb-1">Tanggal</label>
                        <input type="date" id="absen-date" class="w-full px-3 py-2 border rounded-lg bg-gray-50" readonly>
                    </div>
                    <div class="w-full sm:w-1/3">
                        <label class="block text-sm font-medium text-gray-700 mb-1">Pilih Kelas / Rombel</label>
                        <select id="absen-kelas" class="w-full px-3 py-2 border rounded-lg focus:ring-green-500">
                            <option value="">-- Pilih Kelas --</option>
                        </select>
                    </div>
                    <div class="w-full sm:w-auto">
                        <button onclick="modules.absen.loadSiswa()" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg transition">Tampilkan Santri</button>
                    </div>
                </div>
            </div>

            <div id="absen-list-container" class="hidden">
                <div class="bg-white rounded-xl shadow-sm border border-gray-100 overflow-hidden">
                    <div class="p-4 bg-gray-50 border-b flex justify-between items-center">
                        <h3 class="font-semibold text-gray-800">Daftar Hadir</h3>
                        <div class="flex gap-2">
                            <button onclick="modules.absen.setAll('Hadir')" class="text-xs bg-green-100 text-green-700 px-2 py-1 rounded">Semua Hadir</button>
                        </div>
                    </div>
                    <form id="absen-form" onsubmit="event.preventDefault(); modules.absen.save();">
                        <div class="overflow-x-auto">
                            <table class="w-full text-left">
                                <thead class="bg-gray-50 text-xs text-gray-500 uppercase">
                                    <tr>
                                        <th class="px-6 py-3">NIS</th>
                                        <th class="px-6 py-3">Nama Santri</th>
                                        <th class="px-6 py-3">Status Kehadiran</th>
                                        <th class="px-6 py-3">Keterangan</th>
                                    </tr>
                                </thead>
                                <tbody id="absen-tbody" class="divide-y divide-gray-100">
                                    <!-- Dynamic rows -->
                                </tbody>
                            </table>
                        </div>
                        <div class="p-4 bg-gray-50 border-t flex justify-end">
                            <button type="submit" class="bg-green-600 text-white px-6 py-2 rounded-lg hover:bg-green-700 shadow flex items-center">
                                <i class="fas fa-save mr-2"></i> Simpan Absensi
                            </button>
                        </div>
                    </form>
                </div>
            </div>
        </div>
    </div> <!-- End Templates -->

    <!-- MODAL FORM UNIVERSAL -->
    <div id="form-modal" class="fixed inset-0 bg-black bg-opacity-50 z-50 flex items-center justify-center hidden opacity-0 transition-opacity duration-300">
        <div class="bg-white rounded-xl shadow-xl w-full max-w-lg mx-4 overflow-hidden transform scale-95 transition-transform duration-300" id="form-modal-content">
            <div class="px-6 py-4 border-b border-gray-100 flex justify-between items-center bg-gray-50">
                <h3 class="font-semibold text-lg text-gray-800" id="modal-title">Form Data</h3>
                <button onclick="ui.closeModal()" class="text-gray-400 hover:text-red-500 transition"><i class="fas fa-times text-xl"></i></button>
            </div>
            <div class="p-6 max-h-[70vh] overflow-y-auto">
                <form id="dynamic-form" onsubmit="event.preventDefault(); modules.crud.saveForm();">
                    <div id="form-fields" class="space-y-4">
                        <!-- Input dinamis di-render di sini -->
                    </div>
                    <div class="mt-6 flex justify-end gap-3 pt-4 border-t">
                        <button type="button" onclick="ui.closeModal()" class="px-4 py-2 border border-gray-300 rounded-lg text-gray-700 hover:bg-gray-50">Batal</button>
                        <button type="submit" class="px-4 py-2 bg-green-600 text-white rounded-lg hover:bg-green-700 shadow-sm">Simpan Data</button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- TOAST NOTIFICATION -->
    <div id="toast" class="fixed bottom-4 right-4 z-50 flex flex-col gap-2"></div>

    <script>
        // URL diabaikan dalam mode Pratinjau
        const API_URL = "https://script.google.com/macros/s/AKfycbwOjHMbJyItGRe8ZlIQLu8q0kflCLnFt_eE42ixELY9f_XmT0Bt8I1T7MUUOhP337sAjA/exec";
        
        // --- 1. STATE MANAGEMENT ---
        const state = {
            user: null, // {id_user, username, role, ...}
            currentMenu: 'dashboard',
            dataCache: {}, // Simpan data sementara mengurangi hit API
            activeModule: null // Referensi ke konfigurasi CRUD aktif
        };

        // Konfigurasi Menu Sidebar berdasarkan Role
        const MENU_CONFIG = [
            { id: 'dashboard', icon: 'fa-home', label: 'Dashboard', roles: ['admin', 'guru', 'wali'] },
            { id: 'profil', icon: 'fa-school', label: 'Profil Lembaga', roles: ['admin', 'guru',] },
            { id: 'guru', icon: 'fa-chalkboard-teacher', label: 'Data Pengajar', roles: ['admin'] },
            { id: 'kelas', icon: 'fa-school', label: 'Rombel/Kelas', roles: ['admin', 'guru'] },
            { id: 'santri', icon: 'fa-users', label: 'Data Santri', roles: ['admin', 'guru'] },
            { id: 'absen_santri', icon: 'fa-clipboard-check', label: 'Absensi Santri', roles: ['admin', 'guru'] },
            { id: 'nilai', icon: 'fa-star', label: 'Nilai Tilawati', roles: ['admin', 'guru', 'wali'] },
            { id: 'hafalan', icon: 'fa-brain', label: 'Buku Hafalan', roles: ['admin', 'guru', 'wali'] },
            { id: 'laporan', icon: 'fa-file-excel', label: 'Ekspor Laporan', roles: ['admin'] }
        ];

        // --- MOCK DATABASE (Untuk Mode Pratinjau Tanpa Google Sheets) ---
        const mockDB = {
            Profil: [
                { id: '1', nama_lembaga: 'LPQ Al-Islam', logo: 'https://placehold.co/150x150/047857/ffffff?text=LPQ', alamat: 'Gedung Pendidikan Islam, Lt 1, Surabaya', website: 'https://lpq-alislam.example.com' }
            ],
            Santri: [
                { id_santri: 'SNT-001', nis: '2024001', nama_santri: 'Ahmad Abdullah', jenis_kelamin: 'Laki-laki', id_kelas: 'KLS-001', status_aktif: 'Aktif' },
                { id_santri: 'SNT-002', nis: '2024002', nama_santri: 'Siti Aisyah', jenis_kelamin: 'Perempuan', id_kelas: 'KLS-002', status_aktif: 'Aktif' }
            ],
            Guru: [
                { id_guru: 'GRU-001', nip: '19850101', nama_guru: 'Ust. Fulan, S.Pd.I', no_hp: '081234567890', status_aktif: 'Aktif' },
                { id_guru: 'GRU-002', nip: '19900202', nama_guru: 'Usth. Fulanah, S.Ag', no_hp: '089876543210', status_aktif: 'Aktif' }
            ],
            Kelas: [
                { id_kelas: 'KLS-001', nama_kelas: 'Jilid 1 (Sore)', keterangan: 'Senin - Kamis, 16:00 WIB' },
                { id_kelas: 'KLS-002', nama_kelas: 'Al-Quran (Sore)', keterangan: 'Senin - Kamis, 16:00 WIB' }
            ],
            Nilai_Tilawati: [],
            Hafalan_Santri: []
        };

        // --- 2. API SERVICE (Disimulasikan untuk Pratinjau) ---
        const api = {
            async post(action, payload = {}) {
                // Simulasi jeda loading jaringan (network delay)
                await new Promise(resolve => setTimeout(resolve, 600));
                
                if (action === 'login') {
                    // Beri akses login dengan role Admin secara default untuk pratinjau
                    return { success: true, user: { id_user: 'USR-MOCK', username: payload.username, role: 'admin', nama_lengkap: payload.username === 'admin' ? 'Administrator' : payload.username } };
                }
                
                if (action === 'getDashboardStats') {
                    return { totalSantri: mockDB.Santri.length, totalGuru: mockDB.Guru.length, totalKelas: mockDB.Kelas.length, kehadiranSantri: 0 };
                }
                
                if (action === 'getData') {
                    return mockDB[payload.sheetName] || [];
                }
                
                if (action === 'saveData') {
                    const sheet = payload.sheetName;
                    const data = payload.data;
                    const idCol = payload.idColumnName;
                    
                    if (!mockDB[sheet]) mockDB[sheet] = [];
                    
                    if (data[idCol]) {
                        // Update Data
                        const index = mockDB[sheet].findIndex(item => item[idCol] === data[idCol]);
                        if (index > -1) mockDB[sheet][index] = { ...mockDB[sheet][index], ...data };
                    } else {
                        // Insert Data Baru
                        data[idCol] = 'ID-' + Math.random().toString(36).substr(2, 9).toUpperCase();
                        mockDB[sheet].push(data);
                    }
                    return { message: "Data tersimpan (Mock)" };
                }
                
                if (action === 'deleteData') {
                    const sheet = payload.sheetName;
                    if (mockDB[sheet]) {
                        mockDB[sheet] = mockDB[sheet].filter(item => item[payload.idColumnName] !== payload.id);
                    }
                    return { message: "Data dihapus (Mock)" };
                }

                if (action === 'recordAttendance') {
                    return { message: "Absensi tersimpan sementara di pratinjau" };
                }

                if (action === 'setupDatabase') {
                    return { message: "Fitur tidak diperlukan di mode pratinjau lokal", log: [] };
                }

                throw new Error("Aksi API tidak disimulasikan: " + action);
            }
        };

        // --- 3. AUTENTIKASI ---
        const auth = {
            init() {
                const savedSession = sessionStorage.getItem('lpq_session');
                if (savedSession) {
                    state.user = JSON.parse(savedSession);
                    this.showMainApp();
                } else {
                    document.getElementById('login-screen').classList.remove('hidden');
                }
                
                // Set Date Header
                const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
                document.getElementById('current-date').innerText = new Date().toLocaleDateString('id-ID', options);
            },
            async login() {
                const u = document.getElementById('login-username').value;
                const p = document.getElementById('login-password').value;
                if(!u || !p) return ui.toast("Isi username dan password", "warning");

                ui.showLoading("Memverifikasi Kredensial...");
                try {
                    const res = await api.post('login', { username: u, password: p });
                    if(res.success) {
                        state.user = res.user;
                        sessionStorage.setItem('lpq_session', JSON.stringify(res.user));
                        ui.toast(`Selamat Datang, ${state.user.nama_lengkap}!`, "success");
                        this.showMainApp();
                    }
                } catch(e) {
                    ui.toast(e.message, "error");
                } finally {
                    ui.hideLoading();
                }
            },
            logout() {
                sessionStorage.removeItem('lpq_session');
                state.user = null;
                document.getElementById('main-wrapper').classList.add('hidden');
                document.getElementById('sidebar').classList.add('hidden');
                document.getElementById('login-screen').classList.remove('hidden');
                document.getElementById('login-form').reset();
            },
            showMainApp() {
                document.getElementById('login-screen').classList.add('hidden');
                document.getElementById('main-wrapper').classList.remove('hidden');
                document.getElementById('sidebar').classList.remove('hidden');
                
                // Update Sidebar Info
                document.getElementById('user-name').innerText = state.user.nama_lengkap;
                document.getElementById('user-role').innerText = `Akses: ${state.user.role}`;
                document.getElementById('user-initial').innerText = state.user.nama_lengkap.charAt(0).toUpperCase();

                ui.renderMenu();
                app.loadModule('dashboard');
            }
        };

        // --- 4. UI HELPER ---
        const ui = {
            showLoading(text = "Memuat...") {
                document.getElementById('loader-text').innerText = text;
                document.getElementById('global-loader').classList.remove('hidden');
            },
            hideLoading() {
                document.getElementById('global-loader').classList.add('hidden');
            },
            toast(message, type = 'success') {
                const container = document.getElementById('toast');
                const t = document.createElement('div');
                const bg = type === 'success' ? 'bg-green-600' : (type === 'error' ? 'bg-red-600' : 'bg-yellow-500');
                t.className = `${bg} text-white px-4 py-3 rounded-lg shadow-lg text-sm flex items-center transition-all duration-300 translate-y-10 opacity-0`;
                t.innerHTML = `<i class="fas fa-${type === 'success' ? 'check-circle' : 'exclamation-circle'} mr-2"></i> ${message}`;
                container.appendChild(t);
                
                // Animate In
                setTimeout(() => { t.classList.remove('translate-y-10', 'opacity-0'); }, 10);
                // Remove
                setTimeout(() => {
                    t.classList.add('opacity-0');
                    setTimeout(() => t.remove(), 300);
                }, 3000);
            },
            toggleSidebar() {
                const sb = document.getElementById('sidebar');
                if(sb.classList.contains('hidden')) {
                    sb.classList.remove('hidden');
                    sb.classList.add('absolute', 'z-40', 'h-full');
                } else {
                    sb.classList.add('hidden');
                }
            },
            renderMenu() {
                const nav = document.getElementById('nav-menu');
                nav.innerHTML = '';
                MENU_CONFIG.forEach(item => {
                    if (item.roles.includes(state.user.role)) {
                        const a = document.createElement('a');
                        a.href = "#";
                        a.className = `sidebar-item flex items-center px-4 py-3 text-sm rounded-lg text-gray-600 hover:text-white font-medium mb-1 ${state.currentMenu === item.id ? 'active' : ''}`;
                        a.innerHTML = `<i class="fas ${item.icon} w-6 text-center mr-2"></i> <span>${item.label}</span>`;
                        a.onclick = (e) => {
                            e.preventDefault();
                            document.querySelectorAll('.sidebar-item').forEach(el => el.classList.remove('active'));
                            a.classList.add('active');
                            app.loadModule(item.id);
                            if(window.innerWidth < 768) this.toggleSidebar(); // Close sidebar on mobile after click
                        };
                        nav.appendChild(a);
                    }
                });
            },
            openModal(title) {
                document.getElementById('modal-title').innerText = title;
                const m = document.getElementById('form-modal');
                const mc = document.getElementById('form-modal-content');
                m.classList.remove('hidden');
                setTimeout(() => {
                    m.classList.remove('opacity-0');
                    mc.classList.remove('scale-95');
                }, 10);
            },
            closeModal() {
                const m = document.getElementById('form-modal');
                const mc = document.getElementById('form-modal-content');
                m.classList.add('opacity-0');
                mc.classList.add('scale-95');
                setTimeout(() => m.classList.add('hidden'), 300);
                document.getElementById('dynamic-form').reset();
            }
        };

        // --- 5. APP MODULES ---
        const app = {
            async setupDb() {
                if(!confirm("Proses ini akan membuat Sheet database di Google Drive Anda jika belum ada. Lanjutkan?")) return;
                ui.showLoading("Mempersiapkan Database...");
                try {
                    const res = await api.post('setupDatabase');
                    ui.toast(res.message);
                    console.log(res.log);
                } catch(e) {
                    ui.toast("Gagal Setup", "error");
                } finally {
                    ui.hideLoading();
                }
            },
            
            async loadModule(moduleId) {
                state.currentMenu = moduleId;
                const config = MENU_CONFIG.find(m => m.id === moduleId);
                document.getElementById('page-title').innerText = config.label;
                const container = document.getElementById('content-area');
                container.innerHTML = '';

                if (moduleId === 'dashboard') modules.dashboard.render(container);
                else if (moduleId === 'profil') modules.profil.render(container);
                else if (moduleId === 'absen_santri') modules.absen.render(container);
                else if (moduleId === 'laporan') modules.laporan.render(container);
                else {
                    // Cek di CRUD Config
                    const crudConfig = CRUD_CONFIG[moduleId];
                    if (crudConfig) {
                        state.activeModule = crudConfig;
                        modules.crud.render(container, crudConfig);
                    } else {
                        container.innerHTML = `<div class="p-8 text-center text-gray-500">Modul ${config.label} sedang dalam pengembangan.</div>`;
                    }
                }
            }
        };

        // Konfigurasi Spesifik untuk setiap halaman Master Data
        const CRUD_CONFIG = {
            santri: {
                sheet: 'Santri', idField: 'id_santri', title: 'Data Santri',
                columns: [
                    { key: 'nis', label: 'NIS' }, { key: 'nama_santri', label: 'Nama Lengkap' },
                    { key: 'jenis_kelamin', label: 'L/P' }, { key: 'id_kelas', label: 'Kelas/Rombel' },
                    { key: 'status_aktif', label: 'Status' }
                ],
                fields: [
                    { key: 'nis', label: 'NIS', type: 'text', required: true },
                    { key: 'nama_santri', label: 'Nama Lengkap', type: 'text', required: true },
                    { key: 'jenis_kelamin', label: 'Jenis Kelamin', type: 'select', options: ['Laki-laki', 'Perempuan'] },
                    { key: 'id_kelas', label: 'ID Kelas (Cth: KLS-001)', type: 'text' },
                    { key: 'nama_wali', label: 'Nama Wali', type: 'text' },
                    { key: 'no_hp_wali', label: 'No HP/WA Wali', type: 'text' },
                    { key: 'status_aktif', label: 'Status', type: 'select', options: ['Aktif', 'Lulus', 'Keluar'] }
                ]
            },
            guru: {
                sheet: 'Guru', idField: 'id_guru', title: 'Data Pengajar',
                columns: [
                    { key: 'nip', label: 'NIP/NIG' }, { key: 'nama_guru', label: 'Nama Pengajar' },
                    { key: 'no_hp', label: 'Kontak' }, { key: 'status_aktif', label: 'Status' }
                ],
                fields: [
                    { key: 'nip', label: 'Nomor Induk', type: 'text' },
                    { key: 'nama_guru', label: 'Nama Lengkap', type: 'text', required: true },
                    { key: 'no_hp', label: 'No HP / WA', type: 'text' },
                    { key: 'alamat', label: 'Alamat', type: 'textarea' },
                    { key: 'status_aktif', label: 'Status', type: 'select', options: ['Aktif', 'Non-Aktif'] }
                ]
            },
            kelas: {
                sheet: 'Kelas', idField: 'id_kelas', title: 'Data Rombel',
                columns: [{ key: 'nama_kelas', label: 'Nama Kelas' }, { key: 'keterangan', label: 'Keterangan' }],
                fields: [
                    { key: 'nama_kelas', label: 'Nama Kelas (Misal: Jilid 1A)', type: 'text', required: true },
                    { key: 'id_wali_kelas', label: 'ID Wali Kelas (ID Guru)', type: 'text' },
                    { key: 'keterangan', label: 'Keterangan Waktu', type: 'text' }
                ]
            },
            nilai: {
                sheet: 'Nilai_Tilawati', idField: 'id_nilai', title: 'Pencatatan Prestasi',
                columns: [
                    { key: 'tanggal', label: 'Tanggal' }, { key: 'id_santri', label: 'ID Santri' },
                    { key: 'jilid', label: 'Jilid/Buku' }, { key: 'halaman', label: 'Halaman' },
                    { key: 'keterangan', label: 'Ket.' }
                ],
                fields: [
                    { key: 'tanggal', label: 'Tanggal', type: 'date', required: true },
                    { key: 'id_santri', label: 'ID Santri', type: 'text', required: true },
                    { key: 'jilid', label: 'Jilid (Contoh: Jilid 3, Al-Quran)', type: 'text' },
                    { key: 'halaman', label: 'Halaman / Surah', type: 'text' },
                    { key: 'nilai_lancar', label: 'Kelancaran (A/B/C)', type: 'text' },
                    { key: 'nilai_fashohah', label: 'Fashohah (A/B/C)', type: 'text' },
                    { key: 'nilai_tajwid', label: 'Tajwid (A/B/C)', type: 'text' },
                    { key: 'keterangan', label: 'Catatan Guru', type: 'textarea' }
                ]
            },
            hafalan: {
                sheet: 'Hafalan_Santri', idField: 'id_hafalan', title: 'Buku Mutabaah Hafalan',
                columns: [
                    { key: 'tanggal', label: 'Tanggal' }, { key: 'id_santri', label: 'ID Santri' },
                    { key: 'surah', label: 'Surah' }, { key: 'kategori', label: 'Ziyadah/Murojaah' },
                    { key: 'predikat', label: 'Predikat' }
                ],
                fields: [
                    { key: 'tanggal', label: 'Tanggal', type: 'date', required: true },
                    { key: 'id_santri', label: 'ID Santri', type: 'text', required: true },
                    { key: 'surah', label: 'Nama Surah', type: 'text', required: true },
                    { key: 'ayat', label: 'Ayat Ke-', type: 'text' },
                    { key: 'kategori', label: 'Kategori', type: 'select', options: ['Ziyadah (Baru)', 'Murojaah (Ulang)'] },
                    { key: 'predikat', label: 'Predikat (Mumtaz/Jayyid/Maqbul)', type: 'select', options: ['Mumtaz', 'Jayyid Jiddan', 'Jayyid', 'Maqbul', 'Dhoif'] },
                    { key: 'keterangan', label: 'Catatan', type: 'text' }
                ]
            }
        };

        const modules = {
            // MODULE: DASHBOARD
            dashboard: {
                async render(container) {
                    const tpl = document.getElementById('tpl-dashboard').cloneNode(true);
                    tpl.style.display = 'block';
                    tpl.id = '';
                    container.appendChild(tpl);

                    ui.showLoading("Memuat data dashboard...");
                    try {
                        const stats = await api.post('getDashboardStats');
                        document.getElementById('dash-santri').innerText = stats.totalSantri;
                        document.getElementById('dash-guru').innerText = stats.totalGuru;
                        document.getElementById('dash-kelas').innerText = stats.totalKelas;
                        document.getElementById('dash-absen-santri').innerText = stats.kehadiranSantri;

                        const profilData = await api.post('getData', { sheetName: 'Profil' });
                        const p = profilData.length > 0 ? profilData[0] : { nama_lembaga: 'LPQ Al-Islam', alamat: '-', website: '-', logo: '' };
                        
                        document.getElementById('dash-profil-info').innerHTML = `
                            <div class="flex items-center text-sm mb-3"><i class="fas fa-building w-6 text-gray-400 text-center"></i> <span class="font-medium w-20">Lembaga:</span> <span>${p.nama_lembaga}</span></div>
                            <div class="flex items-center text-sm mb-3"><i class="fas fa-map-marker-alt w-6 text-gray-400 text-center"></i> <span class="font-medium w-20">Alamat:</span> <span>${p.alamat}</span></div>
                            <div class="flex items-center text-sm mb-3"><i class="fas fa-globe w-6 text-gray-400 text-center"></i> <span class="font-medium w-20">Website:</span> <span>${p.website ? `<a href="${p.website}" target="_blank" class="text-blue-500 hover:underline break-all">${p.website}</a>` : '-'}</span></div>
                        `;

                        // Render Chart Dummy
                        const ctx = document.getElementById('hafalanChart').getContext('2d');
                        new Chart(ctx, {
                            type: 'line',
                            data: {
                                labels: ['Jan', 'Feb', 'Mar', 'Apr', 'Mei', 'Jun'],
                                datasets: [{
                                    label: 'Rata-rata Hafalan Surah',
                                    data: [5, 8, 12, 15, 20, 25],
                                    borderColor: '#10b981',
                                    backgroundColor: 'rgba(16, 185, 129, 0.1)',
                                    fill: true, tension: 0.4
                                }]
                            },
                            options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { display: false } } }
                        });

                    } catch(e) {
                        ui.toast("Gagal memuat dashboard", "error");
                    } finally {
                        ui.hideLoading();
                    }
                }
            },

            // MODULE: PROFIL LEMBAGA
            profil: {
                async render(container) {
                    const tpl = document.getElementById('tpl-profil').cloneNode(true);
                    tpl.style.display = 'block';
                    tpl.id = '';
                    container.appendChild(tpl);

                    ui.showLoading("Memuat profil...");
                    try {
                        const data = await api.post('getData', { sheetName: 'Profil' });
                        if(data && data.length > 0) {
                            const p = data[0];
                            document.getElementById('profil-nama').value = p.nama_lembaga || '';
                            document.getElementById('profil-alamat').value = p.alamat || '';
                            document.getElementById('profil-website').value = p.website || '';
                            document.getElementById('profil-logo').value = p.logo || '';
                            if(p.logo) document.getElementById('profil-logo-preview').src = p.logo;
                        }
                    } catch(e) {
                        ui.toast("Gagal memuat profil", "error");
                    } finally {
                        ui.hideLoading();
                    }
                },
                async save() {
                    const payload = {
                        id: '1',
                        nama_lembaga: document.getElementById('profil-nama').value,
                        alamat: document.getElementById('profil-alamat').value,
                        website: document.getElementById('profil-website').value,
                        logo: document.getElementById('profil-logo').value
                    };

                    ui.showLoading("Menyimpan profil...");
                    try {
                        await api.post('saveData', { sheetName: 'Profil', data: payload, idColumnName: 'id' });
                        ui.toast("Profil berhasil diperbarui", "success");
                    } catch(e) {
                        ui.toast("Gagal menyimpan profil", "error");
                    } finally {
                        ui.hideLoading();
                    }
                }
            },

            // MODULE: GENERAL CRUD ENGINE
            crud: {
                currentData: [],
                async render(container, config) {
                    const tpl = document.getElementById('tpl-crud').cloneNode(true);
                    tpl.style.display = 'block';
                    tpl.id = '';
                    
                    // Setup Header Table
                    const thead = tpl.querySelector('#dt-thead');
                    config.columns.forEach(col => {
                        thead.innerHTML += `<th class="px-4 py-3 font-medium">${col.label}</th>`;
                    });
                    thead.innerHTML += `<th class="px-4 py-3 font-medium text-right">Aksi</th>`;

                    // Action Buttons (Hanya Admin/Guru yang bisa nambah)
                    const actions = tpl.querySelector('#dt-actions');
                    if(state.user.role === 'admin' || state.user.role === 'guru') {
                        actions.innerHTML = `
                            <button onclick="modules.crud.openForm()" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded-lg text-sm transition shadow-sm flex items-center">
                                <i class="fas fa-plus mr-2"></i> Tambah Data
                            </button>
                        `;
                    }

                    // Event Search
                    const searchInput = tpl.querySelector('#dt-search');
                    searchInput.addEventListener('keyup', (e) => this.filterTable(e.target.value, config));

                    container.appendChild(tpl);
                    await this.loadData(config);
                },

                async loadData(config) {
                    ui.showLoading(`Memuat data ${config.title}...`);
                    try {
                        const data = await api.post('getData', { sheetName: config.sheet });
                        
                        // Filtering data berdasarkan role
                        if(state.user.role === 'wali' && config.sheet === 'Santri') {
                           this.currentData = data.filter(d => d.id_santri === state.user.id_referensi);
                        } else {
                           this.currentData = data;
                        }
                        
                        this.renderTable(this.currentData, config);
                    } catch(e) {
                        ui.toast("Gagal memuat data", "error");
                    } finally {
                        ui.hideLoading();
                    }
                },

                renderTable(data, config) {
                    const tbody = document.getElementById('dt-tbody');
                    const info = document.getElementById('dt-info');
                    tbody.innerHTML = '';
                    
                    if(data.length === 0) {
                        tbody.innerHTML = `<tr><td colspan="${config.columns.length + 1}" class="px-4 py-8 text-center text-gray-500 italic">Tidak ada data ditemukan</td></tr>`;
                        info.innerText = "Menampilkan 0 data";
                        return;
                    }

                    data.forEach(row => {
                        let tr = document.createElement('tr');
                        tr.className = "border-b border-gray-50 hover:bg-gray-50 transition";
                        
                        config.columns.forEach(col => {
                            let val = row[col.key] || '-';
                            // Format badge status
                            if(col.key === 'status_aktif') {
                                val = `<span class="px-2 py-1 text-xs rounded-full ${val==='Aktif'?'bg-green-100 text-green-700':'bg-red-100 text-red-700'}">${val}</span>`;
                            }
                            tr.innerHTML += `<td class="px-4 py-3">${val}</td>`;
                        });

                        // Actions
                        let actionHtml = `<td class="px-4 py-3 text-right space-x-2">`;
                        if(state.user.role === 'admin' || state.user.role === 'guru') {
                            actionHtml += `
                                <button onclick="modules.crud.editData('${row[config.idField]}')" class="text-blue-500 hover:bg-blue-50 p-1.5 rounded" title="Edit"><i class="fas fa-edit"></i></button>
                                <button onclick="modules.crud.deleteData('${row[config.idField]}')" class="text-red-500 hover:bg-red-50 p-1.5 rounded" title="Hapus"><i class="fas fa-trash-alt"></i></button>
                            `;
                        } else {
                            actionHtml += `<span class="text-gray-400 text-xs italic">View Only</span>`;
                        }
                        actionHtml += `</td>`;
                        tr.innerHTML += actionHtml;
                        tbody.appendChild(tr);
                    });
                    
                    info.innerText = `Menampilkan ${data.length} data`;
                },

                filterTable(keyword, config) {
                    const kw = keyword.toLowerCase();
                    const filtered = this.currentData.filter(row => {
                        return Object.values(row).some(val => String(val).toLowerCase().includes(kw));
                    });
                    this.renderTable(filtered, config);
                },

                openForm(data = null) {
                    const config = state.activeModule;
                    const container = document.getElementById('form-fields');
                    container.innerHTML = '';
                    
                    // Hidden ID input untuk update
                    container.innerHTML += `<input type="hidden" id="form-id" value="${data ? data[config.idField] : ''}">`;

                    config.fields.forEach(field => {
                        let val = data ? (data[field.key] || '') : '';
                        // Default date ke hari ini
                        if(!data && field.type === 'date') val = new Date().toISOString().split('T')[0];

                        let html = `<div class="mb-3">
                            <label class="block text-sm font-medium text-gray-700 mb-1">${field.label} ${field.required ? '<span class="text-red-500">*</span>' : ''}</label>`;
                        
                        if (field.type === 'textarea') {
                            html += `<textarea id="form-${field.key}" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-green-500 text-sm" rows="3" ${field.required ? 'required' : ''}>${val}</textarea>`;
                        } else if (field.type === 'select') {
                            html += `<select id="form-${field.key}" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-green-500 text-sm" ${field.required ? 'required' : ''}>`;
                            html += `<option value="">-- Pilih --</option>`;
                            field.options.forEach(opt => {
                                html += `<option value="${opt}" ${val === opt ? 'selected' : ''}>${opt}</option>`;
                            });
                            html += `</select>`;
                        } else {
                            html += `<input type="${field.type}" id="form-${field.key}" value="${val}" class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:ring-green-500 text-sm" ${field.required ? 'required' : ''}>`;
                        }
                        
                        html += `</div>`;
                        container.innerHTML += html;
                    });

                    ui.openModal(data ? `Edit ${config.title}` : `Tambah ${config.title}`);
                },

                editData(id) {
                    const config = state.activeModule;
                    const data = this.currentData.find(d => d[config.idField] === id);
                    if(data) this.openForm(data);
                },

                async deleteData(id) {
                    const config = state.activeModule;
                    if(!confirm("Yakin ingin menghapus data ini secara permanen?")) return;
                    
                    ui.showLoading("Menghapus data...");
                    try {
                        await api.post('deleteData', { sheetName: config.sheet, id: id, idColumnName: config.idField });
                        ui.toast("Data dihapus");
                        this.loadData(config);
                    } catch(e) {
                        ui.toast("Gagal menghapus", "error");
                    } finally {
                        ui.hideLoading();
                    }
                },

                async saveForm() {
                    const config = state.activeModule;
                    const payloadObj = {};
                    
                    // Ambil ID jika mode edit
                    const formId = document.getElementById('form-id').value;
                    if(formId) payloadObj[config.idField] = formId;

                    // Ambil nilai field
                    config.fields.forEach(f => {
                        const el = document.getElementById(`form-${f.key}`);
                        if(el) payloadObj[f.key] = el.value;
                    });

                    ui.showLoading("Menyimpan data...");
                    try {
                        await api.post('saveData', { 
                            sheetName: config.sheet, 
                            data: payloadObj, 
                            idColumnName: config.idField 
                        });
                        ui.closeModal();
                        ui.toast("Data berhasil disimpan");
                        this.loadData(config);
                    } catch(e) {
                        ui.toast("Gagal menyimpan data", "error");
                    } finally {
                        ui.hideLoading();
                    }
                }
            },

            // MODULE: ABSENSI KELAS MASSAL
            absen: {
                siswaList: [],
                async render(container) {
                    const tpl = document.getElementById('tpl-absensi').cloneNode(true);
                    tpl.style.display = 'block';
                    tpl.id = '';
                    container.appendChild(tpl);

                    // Set Date Hari Ini
                    document.getElementById('absen-date').value = new Date().toISOString().split('T')[0];

                    // Load Kelas untuk dropdown
                    try {
                        const kelas = await api.post('getData', { sheetName: 'Kelas' });
                        const select = document.getElementById('absen-kelas');
                        kelas.forEach(k => {
                            select.innerHTML += `<option value="${k.id_kelas}">${k.nama_kelas}</option>`;
                        });
                    } catch(e) {
                        console.error("Gagal load kelas", e);
                    }
                },

                async loadSiswa() {
                    const idKelas = document.getElementById('absen-kelas').value;
                    if(!idKelas) return ui.toast("Pilih kelas terlebih dahulu", "warning");

                    ui.showLoading("Mencari data santri...");
                    try {
                        const santri = await api.post('getData', { sheetName: 'Santri' });
                        this.siswaList = santri.filter(s => s.id_kelas === idKelas && s.status_aktif === 'Aktif');
                        
                        document.getElementById('absen-list-container').classList.remove('hidden');
                        const tbody = document.getElementById('absen-tbody');
                        tbody.innerHTML = '';

                        if(this.siswaList.length === 0) {
                            tbody.innerHTML = `<tr><td colspan="4" class="px-6 py-4 text-center text-gray-500">Tidak ada santri aktif di kelas ini</td></tr>`;
                            return;
                        }

                        this.siswaList.forEach(s => {
                            tbody.innerHTML += `
                                <tr class="hover:bg-gray-50">
                                    <td class="px-6 py-3">${s.nis}</td>
                                    <td class="px-6 py-3 font-medium text-gray-800">${s.nama_santri}</td>
                                    <td class="px-6 py-3">
                                        <select class="absen-status px-2 py-1 border rounded text-sm w-full" data-id="${s.id_santri}">
                                            <option value="Hadir">Hadir</option>
                                            <option value="Izin">Izin</option>
                                            <option value="Sakit">Sakit</option>
                                            <option value="Alpa">Alpa</option>
                                        </select>
                                    </td>
                                    <td class="px-6 py-3">
                                        <input type="text" class="absen-ket w-full px-2 py-1 border rounded text-sm" data-id="${s.id_santri}" placeholder="Opsional">
                                    </td>
                                </tr>
                            `;
                        });
                    } catch(e) {
                        ui.toast("Gagal load data siswa", "error");
                    } finally {
                        ui.hideLoading();
                    }
                },

                setAll(status) {
                    document.querySelectorAll('.absen-status').forEach(sel => sel.value = status);
                },

                async save() {
                    const dataToSave = [];
                    this.siswaList.forEach(s => {
                        const status = document.querySelector(`.absen-status[data-id="${s.id_santri}"]`).value;
                        const ket = document.querySelector(`.absen-ket[data-id="${s.id_santri}"]`).value;
                        dataToSave.push({ id: s.id_santri, status: status, keterangan: ket });
                    });

                    ui.showLoading("Menyimpan Absensi...");
                    try {
                        const res = await api.post('recordAttendance', { type: 'SANTRI', data: dataToSave });
                        ui.toast(res.message);
                    } catch(e) {
                        ui.toast("Gagal menyimpan absensi", "error");
                    } finally {
                        ui.hideLoading();
                    }
                }
            },

            // MODULE: LAPORAN (SheetJS)
            laporan: {
                render(container) {
                    container.innerHTML = `
                        <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-8 max-w-2xl mx-auto mt-10 text-center">
                            <div class="inline-block bg-green-100 p-4 rounded-full mb-4 text-green-600">
                                <i class="fas fa-file-excel text-4xl"></i>
                            </div>
                            <h2 class="text-2xl font-bold text-gray-800 mb-2">Export Data Sistem</h2>
                            <p class="text-gray-500 mb-8">Pilih modul data yang ingin Anda unduh ke format Excel (.xlsx)</p>
                            
                            <div class="grid grid-cols-2 gap-4">
                                <button onclick="modules.laporan.export('Santri')" class="p-4 border rounded-xl hover:bg-gray-50 flex flex-col items-center gap-2 transition">
                                    <i class="fas fa-users text-blue-500 text-2xl"></i> <span class="font-medium">Data Santri</span>
                                </button>
                                <button onclick="modules.laporan.export('Guru')" class="p-4 border rounded-xl hover:bg-gray-50 flex flex-col items-center gap-2 transition">
                                    <i class="fas fa-chalkboard-teacher text-green-500 text-2xl"></i> <span class="font-medium">Data Pengajar</span>
                                </button>
                                <button onclick="modules.laporan.export('Nilai_Tilawati')" class="p-4 border rounded-xl hover:bg-gray-50 flex flex-col items-center gap-2 transition">
                                    <i class="fas fa-star text-yellow-500 text-2xl"></i> <span class="font-medium">Nilai Tilawati</span>
                                </button>
                                <button onclick="modules.laporan.export('Hafalan_Santri')" class="p-4 border rounded-xl hover:bg-gray-50 flex flex-col items-center gap-2 transition">
                                    <i class="fas fa-brain text-purple-500 text-2xl"></i> <span class="font-medium">Buku Hafalan</span>
                                </button>
                            </div>
                        </div>
                    `;
                },
                async export(sheetName) {
                    ui.showLoading(`Menyiapkan file ${sheetName}...`);
                    try {
                        const data = await api.post('getData', { sheetName: sheetName });
                        if(data.length === 0) return ui.toast("Data kosong", "warning");

                        // Gunakan library SheetJS (XLSX)
                        const ws = XLSX.utils.json_to_sheet(data);
                        const wb = XLSX.utils.book_new();
                        XLSX.utils.book_append_sheet(wb, ws, sheetName);
                        
                        // Generate dan download
                        const fileName = `Export_${sheetName}_${new Date().toISOString().split('T')[0]}.xlsx`;
                        XLSX.writeFile(wb, fileName);
                        ui.toast("File berhasil diunduh");

                    } catch(e) {
                        ui.toast("Gagal mengunduh file", "error");
                    } finally {
                        ui.hideLoading();
                    }
                }
            }
        };

        // --- 6. INIT APP ---
        window.onload = () => {
            auth.init();
        };

    </script>
</body>
</html>
