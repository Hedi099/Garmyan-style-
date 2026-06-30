<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Garmyan Style - دەلاکی</title>
    <!-- Tailwind CSS بۆ دیزاینێکی مۆدێرن -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;600;800&display=swap');
        body { 
            font-family: 'Vazirmatn', sans-serif; 
            background: radial-gradient(circle at top, #1a1c23 0%, #0f1015 100%);
        }
        /* کاریگەری درەوشانەوەی مۆدێرن */
        .glow-effect {
            box-shadow: 0 0 25px -5px rgba(245, 158, 11, 0.15);
        }
        .glow-text {
            text-shadow: 0 0 12px rgba(245, 158, 11, 0.3);
        }
    </style>
</head>
<body class="text-gray-100 min-h-screen selection:bg-amber-500/30 selection:text-amber-400">

    <!-- هێدەر و ناونیشان -->
    <header class="relative overflow-hidden border-b border-gray-800/60 backdrop-blur-md bg-gray-950/40 p-8 text-center shadow-2xl">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(245,158,11,0.04)_0%,transparent_70%)]"></div>
        
        <h1 class="text-4xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-amber-400 via-amber-200 to-amber-500 tracking-wider glow-text uppercase">
            Garmyan Style
        </h1>
        <p class="text-gray-400 text-sm mt-3 font-light tracking-wide flex items-center justify-center gap-2">
            <span class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></span>
            کاتی دەوام: ٤ی عەسڕ بۆ ١٢ی شەو
        </p>
        <p class="text-xs text-gray-500 mt-2 bg-gray-900/50 inline-block px-4 py-1.5 rounded-full border border-gray-800/80">
            📍 قەزای ڕزگاری - بەرامبەر قوتابخانەی کۆمار
        </p>
        
        <!-- دوگمەی ئەدمین -->
        <button onclick="openAdminModal()" class="absolute top-6 left-6 bg-gray-900/60 hover:bg-amber-500 hover:text-gray-950 text-xs px-4 py-2 rounded-xl border border-gray-800 hover:border-amber-400 transition-all duration-300 font-medium shadow-sm">
            ڕێکخستن
        </button>
    </header>

    <main class="max-w-4xl mx-auto p-5 mt-8">
        <!-- بەشی گرتنی کات -->
        <section class="bg-gray-900/60 backdrop-blur-lg p-7 rounded-2xl shadow-2xl border border-gray-800/80 glow-effect mb-10">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1.5 h-6 bg-amber-500 rounded-full"></div>
                <h2 class="text-xl font-semibold text-white">تۆمارکردنی نۆرە</h2>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <div class="relative group">
                    <label class="block text-xs font-medium text-gray-400 mb-2 transition-colors group-focus-within:text-amber-400">ناوی تەواو</label>
                    <input type="text" id="customerName" placeholder="ناو لێرە بنووسە..." class="w-full bg-gray-950/80 border border-gray-800 rounded-xl p-3.5 text-white placeholder-gray-600 focus:outline-none focus:border-amber-500/80 focus:ring-4 focus:ring-amber-500/10 transition-all duration-300">
                </div>
                <div class="relative group">
                    <label class="block text-xs font-medium text-gray-400 mb-2 transition-colors group-focus-within:text-amber-400">ژمارەی مۆبایل</label>
                    <input type="tel" id="customerPhone" placeholder="0750XXXXXXX" class="w-full bg-gray-950/80 border border-gray-800 rounded-xl p-3.5 text-white placeholder-gray-600 text-left focus:outline-none focus:border-amber-500/80 focus:ring-4 focus:ring-amber-500/10 transition-all duration-300" dir="ltr">
                </div>
            </div>
        </section>

        <!-- لیستی کاتەکان -->
        <section class="mb-12">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1.5 h-6 bg-amber-500 rounded-full"></div>
                <h2 class="text-xl font-semibold text-white">خشتەی کاتەکانی ئەمرۆ</h2>
            </div>
            <div id="slotsContainer" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4">
                <!-- کاتەکان لێرە دروست دەبن -->
            </div>
        </section>
    </main>

    <!-- مۆداڵی ئەدمین (پۆپ ئەپ) -->
    <div id="adminModal" class="fixed inset-0 bg-black/40 backdrop-blur-md hidden items-center justify-center p-4 z-50">
        <div class="bg-gray-900 border border-gray-800 rounded-2xl p-7 w-full max-w-sm shadow-2xl transition-all duration-300">
            <h3 class="text-lg font-semibold text-amber-400 mb-2">چوونەژووری ئەدمین</h3>
            <p class="text-xs text-gray-500 mb-5">تکایە بۆ گۆڕانکاری کۆدی تێپەڕبوون بنووسە.</p>
            <input type="password" id="adminCode" placeholder="••••" class="w-full bg-gray-950 border border-gray-800 rounded-xl p-3 text-center text-white text-xl tracking-widest mb-5 focus:outline-none focus:border-amber-500">
            <div class="flex gap-3">
                <button onclick="verifyAdmin()" class="w-full bg-gradient-to-r from-amber-500 to-amber-600 hover:from-amber-400 hover:to-amber-500 text-gray-950 font-bold p-3 rounded-xl transition-all duration-300 shadow-md shadow-amber-500/10">سەلماندن</button>
                <button onclick="closeAdminModal()" class="w-1/2 bg-gray-800 hover:bg-gray-700 p-3 rounded-xl transition text-sm text-gray-300">پاشگەزبوونەوە</button>
            </div>
        </div>
    </div>

    <!-- مۆداڵی بەڕێوەبردنی کاتەکان بۆ ئەدمین -->
    <div id="dashboardModal" class="fixed inset-0 bg-black/50 backdrop-blur-lg hidden overflow-y-auto p-4 z-50">
        <div class="bg-gray-900 border border-gray-800 rounded-2xl p-7 w-full max-w-2xl mx-auto mt-12 shadow-2xl">
            <div class="flex justify-between items-center mb-6 border-b border-gray-800 pb-4">
                <h3 class="text-xl font-bold text-amber-400 flex items-center gap-2">
                    <span>کۆنتڕۆڵی ئەپۆینتمێنتەکان</span>
                </h3>
                <button onclick="closeDashboard()" class="text-gray-400 hover:text-white bg-gray-800 hover:bg-gray-700 px-4 py-1.5 rounded-xl text-sm transition transition-all">داخستن</button>
            </div>
            <div id="adminList" class="space-y-3">
                <!-- لیستی ناوەکان بۆ سڕینەوە لێرە پیشان دەدرێت -->
            </div>
        </div>
    </div>

    <script>
        const workingHours = [
            "04:00 PM", "05:00 PM", "06:00 PM", "07:00 PM", 
            "08:00 PM", "09:00 PM", "10:00 PM", "11:00 PM"
        ];

        let appointments = JSON.parse(localStorage.getItem('garmyan_style_slots')) || {};

        function initSlots() {
            const container = document.getElementById('slotsContainer');
            container.innerHTML = '';

            workingHours.forEach(time => {
                const isBooked = appointments[time];
                const btn = document.createElement('button');
                
                btn.className = `p-4 rounded-xl text-center border transition-all duration-300 flex flex-col items-center justify-center gap-2 ${
                    isBooked 
                    ? 'bg-red-950/20 border-red-900/60 text-red-400 opacity-60 cursor-not-allowed line-through' 
                    : 'bg-gray-950/60 hover:bg-gray-900 border-gray-800/80 hover:border-amber-500/70 text-gray-200 shadow-md hover:-translate-y-0.5'
                }`;
                
                btn.disabled = isBooked ? true : false;
                btn.onclick = () => bookSlot(time);

                btn.innerHTML = `
                    <span class="font-semibold text-sm tracking-wide">${time}</span>
                    <span class="text-[11px] px-2.5 py-0.5 rounded-full font-medium uppercase ${isBooked ? 'bg-red-500/10 text-red-400' : 'bg-emerald-500/10 text-emerald-400'}">
                        ${isBooked ? 'گیراوە' : 'ئامادەیە'}
                    </span>
                `;
                container.appendChild(btn);
            });
        }

        function bookSlot(time) {
            const name = document.getElementById('customerName').value.trim();
            const phone = document.getElementById('customerPhone').value.trim();

            if (!name || !phone) {
                alert('تکایە ناو و ژمارەی مۆبایلەکەت بنووسە پێش هەڵبژاردنی کات.');
                return;
            }

            appointments[time] = { name, phone };
            localStorage.setItem('garmyan_style_slots', JSON.stringify(appointments));
            
            document.getElementById('customerName').value = '';
            document.getElementById('customerPhone').value = '';
            
            alert(`کاتەکەت بە سەرکەوتوویی تۆمارکرا لە کاتژمێر: ${time}`);
            initSlots();
        }

        function openAdminModal() { document.getElementById('adminModal').classList.replace('hidden', 'flex'); }
        function closeAdminModal() { document.getElementById('adminModal').classList.replace('flex', 'hidden'); }

        function verifyAdmin() {
            const code = document.getElementById('adminCode').value;
            if (code === '0202') {
                closeAdminModal();
                document.getElementById('adminCode').value = '';
                openDashboard();
            } else {
                alert('کۆدەکە هەڵەیە!');
            }
        }

        function openDashboard() {
            document.getElementById('dashboardModal').classList.remove('hidden');
            const list = document.getElementById('adminList');
            list.innerHTML = '';

            let hasData = false;
            workingHours.forEach(time => {
                if (appointments[time]) {
                    hasData = true;
                    const div = document.createElement('div');
                    div.className = "flex justify-between items-center bg-gray-950 p-4 rounded-xl border border-gray-800/80";
                    div.innerHTML = `
                        <div>
                            <p class="text-amber-400 font-semibold text-sm tracking-wide">${time}</p>
                            <p class="font-medium text-white mt-0.5">${appointments[time].name}</p>
                            <p class="text-xs text-gray-500 tracking-wider mt-0.5" dir="ltr">${appointments[time].phone}</p>
                        </div>
                        <button onclick="cancelSlot('${time}')" class="bg-red-500/10 hover:bg-red-600 border border-red-500/20 hover:border-red-600 text-red-400 hover:text-white text-xs px-4 py-2 rounded-xl transition-all duration-200">
                            سڕینەوە
                        </button>
                    `;
                    list.appendChild(div);
                }
            });

            if (!hasData) {
                list.innerHTML = `<p class="text-gray-500 text-center py-6 text-sm font-light">هیچ کاتێک تۆمار نەکراوە بۆ ئەمڕۆ.</p>`;
            }
        }

        function cancelSlot(time) {
            if (confirm(`دڵنیای لە سڕینەوەی کاتی کاتژمێر ${time}?`)) {
                delete appointments[time];
                localStorage.setItem('garmyan_style_slots', JSON.stringify(appointments));
                openDashboard();
                initSlots();
            }
        }

        function closeDashboard() { document.getElementById('dashboardModal').classList.add('hidden'); }

        initSlots();
    </script>
</body>
</html> 
