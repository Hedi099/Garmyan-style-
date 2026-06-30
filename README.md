<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Garmyan Style - Luxury Grooming</title>
    <!-- Tailwind CSS بۆ دیزاینێکی پێشکەوتوو -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;600;800&display=swap');
        body { 
            font-family: 'Vazirmatn', sans-serif; 
            background: radial-gradient(circle at top, #141517 0%, #0b0c0e 100%);
        }
        .gold-glow {
            box-shadow: 0 0 30px -5px rgba(197, 168, 128, 0.15);
        }
        .gold-gradient-text {
            background: linear-gradient(135deg, #f3e5d0 0%, #c5a880 50%, #a3855c 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
    </style>
</head>
<body class="text-gray-300 min-h-screen antialiased selection:bg-[#c5a880]/20 selection:text-[#c5a880]">

    <!-- هێدەر و ڕوکاری سەرەکی -->
    <header class="relative border-b border-gray-900 bg-[#0f1012]/80 backdrop-blur-md p-8 text-center shadow-2xl overflow-hidden">
        <div class="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(197,168,128,0.03)_0%,transparent_65%)]"></div>
        
        <h1 class="text-4xl font-extrabold tracking-wider gold-gradient-text uppercase mb-2">Garmyan Style</h1>
        <p class="text-gray-400 text-xs font-light tracking-wide flex items-center justify-center gap-2">
            <span class="w-1.5 h-1.5 rounded-full bg-[#c5a880] animate-pulse"></span>
            کاتی دەوام: ٤ی عەسڕ بۆ ١٢ی شەو
        </p>
        <p class="text-[11px] text-gray-500 mt-2 bg-gray-950/60 inline-block px-4 py-1.5 rounded-full border border-gray-900">
            📍 قەزای ڕزگاری - بەرامبەر قوتابخانەی کۆمار
        </p>
        
        <!-- دوگمەی ئەدمین -->
        <button onclick="openAdminModal()" class="absolute top-6 left-6 bg-gray-950/80 hover:bg-[#c5a880] hover:text-gray-950 text-[11px] px-3.5 py-1.5 rounded border border-gray-800 hover:border-[#c5a880] transition-all duration-300">
            ئەدمین
        </button>
    </header>

    <main class="max-w-4xl mx-auto p-4 sm:p-6 mt-6">
        <!-- بەشی گرتنی کات -->
        <section class="bg-[#0f1012]/60 backdrop-blur-md p-6 sm:p-8 rounded-xl shadow-2xl border border-gray-900 gold-glow mb-8">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1 h-5 bg-[#c5a880] rounded-full"></div>
                <h2 class="text-lg font-semibold text-white">تۆمارکردنی نۆرەی نوێ</h2>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <div>
                    <label class="block text-xs text-gray-400 mb-2 font-medium">ناوی تەواو</label>
                    <input type="text" id="customerName" placeholder="ناوەکەت بنووسە..." class="w-full bg-gray-950/80 border border-gray-900 rounded-lg p-3.5 text-white placeholder-gray-700 text-sm focus:outline-none focus:border-[#c5a880] transition-all">
                </div>
                <div>
                    <label class="block text-xs text-gray-400 mb-2 font-medium">ژمارەی مۆبایل</label>
                    <input type="tel" id="customerPhone" placeholder="0750XXXXXXX" class="w-full bg-gray-950/80 border border-gray-900 rounded-lg p-3.5 text-white placeholder-gray-700 text-sm text-left focus:outline-none focus:border-[#c5a880] transition-all" dir="ltr">
                </div>
            </div>
            <p class="text-[11px] text-amber-500/70 mt-3 font-light">* تێبینی: هەر بەکارهێنەرێک تەنها مافی گرتنی یەک نۆرەی هەیە لە ڕۆژێکدا.</p>
        </section>

        <!-- لیستی کاتەکان -->
        <section class="mb-12">
            <div class="flex items-center gap-3 mb-6">
                <div class="w-1 h-5 bg-[#c5a880] rounded-full"></div>
                <h2 class="text-lg font-semibold text-white">خشتەی کاتەکان</h2>
            </div>
            <div id="slotsContainer" class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-4">
                <!-- کاتەکان لێرە دروست دەبن -->
            </div>
        </section>
    </main>

    <!-- مۆداڵی ئەدمین -->
    <div id="adminModal" class="fixed inset-0 bg-black/60 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-[#0f1012] border border-gray-900 rounded-xl p-6 w-full max-w-sm shadow-2xl">
            <h3 class="text-sm font-bold text-[#c5a880] tracking-wider mb-2 uppercase">ADMIN ACCESS</h3>
            <input type="password" id="adminCode" placeholder="••••" class="w-full bg-gray-950 border border-gray-900 rounded-lg p-3 text-center text-white text-xl tracking-widest mb-4 focus:outline-none focus:border-[#c5a880]">
            <div class="flex gap-2">
                <button onclick="verifyAdmin()" class="w-full bg-[#c5a880] text-gray-950 font-bold p-2.5 rounded text-xs transition hover:bg-[#b3966e]">چوونەژوورەوە</button>
                <button onclick="closeAdminModal()" class="w-1/2 bg-gray-900 text-gray-400 p-2.5 rounded text-xs transition hover:bg-gray-800">داخستن</button>
            </div>
        </div>
    </div>

    <!-- مۆداڵی بەڕێوەبردن بۆ ئەدمین -->
    <div id="dashboardModal" class="fixed inset-0 bg-black/60 backdrop-blur-md hidden overflow-y-auto p-4 z-50">
        <div class="bg-[#0f1012] border border-gray-900 rounded-xl max-w-2xl mx-auto mt-12 p-6 shadow-2xl">
            <div class="flex justify-between items-center mb-6 border-b border-gray-900 pb-3">
                <h3 class="text-md font-bold text-[#c5a880]">کۆنتڕۆڵی ئەپۆینتمێنتەکان</h3>
                <button onclick="closeDashboard()" class="text-xs text-gray-400 hover:text-white bg-gray-900 px-3 py-1.5 rounded">داخستن</button>
            </div>
            <div id="adminList" class="space-y-2">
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
                    ? 'bg-red-950/10 border-red-900/40 text-red-400/60 cursor-not-allowed line-through' 
                    : 'bg-gray-950/40 hover:bg-gray-950 border-gray-900 hover:border-[#c5a880]/60 text-gray-200 shadow-md hover:-translate-y-0.5'
                }`;
                
                btn.disabled = isBooked ? true : false;
                btn.onclick = () => bookSlot(time);

                btn.innerHTML = `
                    <span class="font-semibold text-xs tracking-wide">${time}</span>
                    <span class="text-[10px] px-2 py-0.5 rounded font-medium ${isBooked ? 'bg-red-500/10 text-red-400' : 'bg-[#c5a880]/10 text-[#c5a880]'}">
                        ${isBooked ? 'گیراوە' : 'مایە'}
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

            // مەرجی نوێ: پشکنینی ئەوەی ئایا ئەم مۆبایلە یان ئەم مۆدێلە پێشتر کاتی گرتووە لەم ڕۆژەدا؟
            const hasBookedBefore = Object.values(appointments).some(app => app.phone === phone);
            const userAlreadyHasSlot = localStorage.getItem('garmyan_user_booked');

            if (hasBookedBefore || userAlreadyHasSlot) {
                alert('ببوورە! تۆ ناتوانیت لە یەک ڕۆژدا زیاتر لە یەک نۆرە تۆمار بکەیت.');
                return;
            }

            // پاشەکەوتکردنی داتا
            appointments[time] = { name, phone };
            localStorage.setItem('garmyan_style_slots', JSON.stringify(appointments));
            localStorage.setItem('garmyan_user_booked', 'true'); // مۆری گرتنی نۆرە بۆ ئەم بەکارهێنەرە
            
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
                    div.className = "flex justify-between items-center bg-gray-950 p-4 rounded-lg border border-gray-900";
                    div.innerHTML = `
                        <div>
                            <p class="text-[#c5a880] font-semibold text-xs tracking-wide">${time}</p>
                            <p class="font-medium text-white text-sm mt-0.5">${appointments[time].name}</p>
                            <p class="text-xs text-gray-500 mt-0.5" dir="ltr">${appointments[time].phone}</p>
                        </div>
                        <button onclick="cancelSlot('${time}')" class="bg-red-500/10 hover:bg-red-600 text-red-400 hover:text-white text-xs px-3 py-1.5 rounded transition">
                            سڕینەوە
                        </button>
                    `;
                    list.appendChild(div);
                }
            });

            if (!hasData) {
                list.innerHTML = `<p class="text-gray-600 text-center py-4 text-xs">هیچ کاتێک تۆمار نەکراوە بۆ ئەمڕۆ.</p>`;
            }
        }

        function cancelSlot(time) {
            if (confirm(`دڵنیای لە سڕینەوەی کاتی کاتژمێر ${time}?`)) {
                delete appointments[time];
                localStorage.setItem('garmyan_style_slots', JSON.stringify(appointments));
                localStorage.removeItem('garmyan_user_booked'); // لادانی مۆرەکە بۆ ئەوەی بەکارهێنەرەکە بتوانێت دووبارە کات بگرێتەوە ئەگەر پێویست بوو
                openDashboard();
                initSlots();
            }
        }

        function closeDashboard() { document.getElementById('dashboardModal').classList.add('hidden'); }

        initSlots();
    </script>
</body>
</html> 
