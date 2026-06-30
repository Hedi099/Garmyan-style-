<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Garmyan Style - Classic Grooming</title>
    <!-- Tailwind CSS بۆ دیزاینی پێشکەوتوو -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;600;800&display=swap');
        body { 
            font-family: 'Vazirmatn', sans-serif; 
            background-color: #121316;
        }
        .gold-border { border-color: #c5a880; }
        .gold-text { color: #c5a880; }
        .gold-bg { background-color: #c5a880; }
        .gold-bg-hover:hover { background-color: #b3966e; }
    </style>
</head>
<body class="text-gray-300 min-h-screen">

    <!-- ناوبار / هێدەر بە ستایلی وێنەکە -->
    <nav class="border-b border-gray-800 bg-[#16171a] px-6 py-4 flex flex-wrap justify-between items-center shadow-md">
        <div class="flex items-center gap-6">
            <span class="text-2xl font-extrabold tracking-wider text-white uppercase border-l-2 border-[#c5a880] pl-3">GARMYAN STYLE</span>
            <div class="hidden md:flex gap-4 text-xs text-gray-400 font-light">
                <span>📍 قەزای ڕزگاری - بەرامبەر قوتابخانەی کۆمار</span>
                <span>•</span>
                <span>🕒 ٤ی عەسڕ بۆ ١٢ی شەو</span>
            </div>
        </div>
        <div>
            <button onclick="openAdminModal()" class="text-xs text-[#c5a880] border border-[#c5a880]/40 hover:border-[#c5a880] px-4 py-1.5 rounded transition">
                ڕێکخستنی ئەدمین
            </button>
        </div>
    </nav>

    <!-- بەشی سەرەکی لاپەڕەکە (دوو ستوونی وەک وێنەکە) -->
    <main class="max-w-7xl mx-auto px-4 py-10 grid grid-cols-1 lg:grid-cols-12 gap-8">
        
        <!-- لای چەپ / دەق و ناساندن بە ستایلی گەورە -->
        <section class="lg:col-span-5 flex flex-col justify-center space-y-6 py-6">
            <h2 class="text-xs tracking-widest text-[#c5a880] font-bold uppercase">Modern Barber Shop Website</h2>
            <h1 class="text-4xl sm:text-5xl font-extrabold text-white leading-tight uppercase tracking-tight">
                GARMYAN STYLE.<br>
                <span class="text-gray-400 font-light">CLASSIC GROOMING.</span><br>
                MODERN STYLE.
            </h1>
            <p class="text-gray-400 text-sm leading-relaxed max-w-md font-light">
                ئەزموونی باشترین و مۆدێرنترین ستایلەکانی قژ تاشین و ڕیش چاککردن لە قەزای ڕزگاری. نۆرەکەت ئێستا بە شێوازی ئۆنلاین دیاری بکە بۆ ئەوەی کاتەکەت بەفیڕۆ نەچێت.
            </p>
            <div class="pt-4">
                <a href="#booking-section" class="inline-block bg-[#c5a880] text-gray-950 font-bold px-6 py-3 rounded text-sm hover:bg-[#b3966e] transition shadow-lg">
                    ئێستا نۆرە بگرە ←
                </a>
            </div>
        </section>

        <!-- لای ڕاست / بەشی ناو تۆمارکردن و خشتەی کاتەکان (دیزاینی سپی و ڕەش) -->
        <section id="booking-section" class="lg:col-span-7 bg-white text-gray-900 rounded-lg shadow-2xl p-6 sm:p-8 border border-gray-200">
            
            <!-- فۆرمی ناو تۆمارکردن -->
            <div class="border-b border-gray-200 pb-6 mb-6">
                <h3 class="text-xs tracking-widest text-gray-400 font-bold uppercase mb-4 text-center">OUR SERVICES & BOOKING</h3>
                <h4 class="text-xl font-bold text-center text-gray-900 mb-6">زانیارییەکانت بنووسە</h4>
                
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                        <label class="block text-xs font-semibold text-gray-500 mb-1.5">ناوی تەواو</label>
                        <input type="text" id="customerName" placeholder="ناوەکەت لێرە بنووسە..." class="w-full bg-gray-50 border border-gray-200 rounded p-3 text-sm text-gray-900 focus:outline-none focus:border-[#c5a880]">
                    </div>
                    <div>
                        <label class="block text-xs font-semibold text-gray-500 mb-1.5">ژمارەی مۆبایل</label>
                        <input type="tel" id="customerPhone" placeholder="0750XXXXXXX" class="w-full bg-gray-50 border border-gray-200 rounded p-3 text-sm text-gray-900 text-left focus:outline-none focus:border-[#c5a880]" dir="ltr">
                    </div>
                </div>
            </div>

            <!-- کاتەکان -->
            <div>
                <h4 class="text-sm font-bold tracking-wider text-gray-400 uppercase text-center mb-4">AVAILABLE TIMES</h4>
                <div id="slotsContainer" class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                    <!-- کاتەکان لێرە دروست دەبن -->
                </div>
            </div>

        </section>
    </main>

    <!-- مۆداڵی ئەدمین (پۆپ ئەپ) -->
    <div id="adminModal" class="fixed inset-0 bg-black/70 hidden items-center justify-center p-4 z-50">
        <div class="bg-[#16171a] border border-gray-800 rounded p-6 w-full max-w-sm shadow-2xl">
            <h3 class="text-sm font-bold text-[#c5a880] tracking-wider mb-2 uppercase">ADMIN ACCESS</h3>
            <p class="text-xs text-gray-500 mb-4">کۆدی تایبەتی ئەدمین بنووسە.</p>
            <input type="password" id="adminCode" placeholder="••••" class="w-full bg-gray-950 border border-gray-800 rounded p-3 text-center text-white tracking-widest mb-4 focus:outline-none focus:border-[#c5a880]">
            <div class="flex gap-2">
                <button onclick="verifyAdmin()" class="w-full bg-[#c5a880] text-gray-950 font-bold p-2.5 rounded text-sm transition hover:bg-[#b3966e]">پەسەندکردن</button>
                <button onclick="closeAdminModal()" class="w-1/2 bg-gray-800 text-gray-300 p-2.5 rounded text-sm transition hover:bg-gray-700">داخستن</button>
            </div>
        </div>
    </div>

    <!-- مۆداڵی بەڕێوەبردنی کاتەکان بۆ ئەدمین -->
    <div id="dashboardModal" class="fixed inset-0 bg-black/70 hidden overflow-y-auto p-4 z-50">
        <div class="bg-[#16171a] border border-gray-800 rounded max-w-2xl mx-auto mt-12 p-6 shadow-2xl">
            <div class="flex justify-between items-center mb-6 border-b border-gray-800 pb-3">
                <h3 class="text-lg font-bold text-[#c5a880]">بەڕێوەبردنی نۆرەکان (ئەدمین)</h3>
                <button onclick="closeDashboard()" class="text-xs text-gray-400 hover:text-white bg-gray-800 px-3 py-1.5 rounded">داخستن</button>
            </div>
            <div id="adminList" class="space-y-2">
                <!-- لیستی ناوەکان بۆ سڕینەوە لێرە پیشان دەدرێت -->
            </div>
        </div>
    </div>

    <!-- فووتەری خوارەوە -->
    <footer class="bg-[#0f1012] border-t border-gray-900 py-6 text-center text-xs text-gray-600 mt-12">
        <p>© 2026 GARMYAN STYLE. All Rights Reserved.</p>
    </footer>

    <script>
        // کاتەکانی دەوام: ٤ی عەسڕ بۆ ١٢ی شەو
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
                
                // لێرەدا ستایلی کاتەکان گۆڕدراون بۆ ڕەش و سپی وەک ناوەوەی دیزاینی وێنەکە
                btn.className = `p-3 rounded text-center border text-xs transition-all ${
                    isBooked 
                    ? 'bg-red-50 border-red-200 text-red-400 line-through cursor-not-allowed' 
                    : 'bg-white hover:bg-gray-50 border-gray-200 text-gray-800 font-semibold shadow-sm hover:border-gray-400'
                }`;
                
                btn.disabled = isBooked ? true : false;
                btn.onclick = () => bookSlot(time);

                btn.innerHTML = `
                    <div class="font-bold">${time}</div>
                    <div class="text-[10px] mt-1 font-normal uppercase ${isBooked ? 'text-red-400' : 'text-emerald-600'}">
                        ${isBooked ? 'گیراوە' : 'مایە'}
                    </div>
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
            
            alert(`کاتەکەت بە سەرکەوتوویی تۆمارکرا بۆ کاتژمێر: ${time}`);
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
                    div.className = "flex justify-between items-center bg-gray-950 p-4 rounded border border-gray-800";
                    div.innerHTML = `
                        <div>
                            <p class="text-[#c5a880] font-bold text-xs">${time}</p>
                            <p class="text-sm text-white font-medium mt-0.5">${appointments[time].name}</p>
                            <p class="text-xs text-gray-500 mt-0.5" dir="ltr">${appointments[time].phone}</p>
                        </div>
                        <button onclick="cancelSlot('${time}')" class="bg-red-950/20 hover:bg-red-600 border border-red-900/60 text-red-400 hover:text-white text-xs px-3 py-1.5 rounded transition">
                            سڕینەوە
                        </button>
                    `;
                    list.appendChild(div);
                }
            });

            if (!hasData) {
                list.innerHTML = `<p class="text-gray-500 text-center py-4 text-xs">هیچ کاتێک تۆمار نەکراوە بۆ ئەمڕۆ.</p>`;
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
