<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Garmyan Style - Classic Grooming</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;400;600;700;900&display=swap');
        body { 
            font-family: 'Vazirmatn', sans-serif; 
            background-color: #121315; /* ڕەشی ماتی ناو وێنەکە */
        }
        /* ڕەنگە زێڕینییە لوکسەکانی ناو وێنەکە */
        .gold-text { color: #c8a261; }
        .gold-border { border-color: #c8a261; }
        .gold-bg { background-color: #c8a261; }
        .gold-bg-hover:hover { background-color: #b08d4f; }
        
        /* چوارچێوە گەورە زێڕینییەکەی دەوری وێبسایتەکە وەک وێنەکە */
        .luxury-frame {
            border: 4px solid #c8a261;
            box-shadow: inset 0 0 40px rgba(0,0,0,0.8);
        }
    </style>
</head>
<body class="text-gray-300 min-h-screen p-2 sm:p-4 md:p-6 flex items-center justify-center">

    <div class="w-full max-w-7xl bg-[#161719] rounded-lg luxury-frame overflow-hidden shadow-2xl min-h-[90vh] flex flex-col justify-between">
        
        <header class="border-b border-gray-800/80 px-6 py-5 flex justify-between items-center bg-[#0e0f11]">
            <div class="flex items-center gap-6">
                <span class="text-2xl font-black tracking-wider text-white uppercase border-l-2 gold-border pl-3">GARMYAN STYLE</span>
                <div class="hidden lg:flex gap-6 text-[11px] text-gray-400 font-light tracking-wide">
                    <span>📍 ناونیشان: قەزای ڕزگاری - بەرامبەر قوتابخانەی کۆمار</span>
                    <span>•</span>
                    <span>🕒 کاتی دەوام: ٤ی عەسڕ بۆ ١٢ی شەو</span>
                </div>
            </div>
            <div>
                <button onclick="openAdminModal()" class="text-[11px] font-bold text-[#c8a261] border gold-border px-4 py-2 rounded uppercase tracking-wider hover:bg-[#c8a261] hover:text-black transition-all duration-300">
                    چوونەژووری ئەدمین
                </button>
            </div>
        </header>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 p-6 sm:p-10 items-center flex-grow">
            
            <div class="lg:col-span-5 space-y-6">
                <h3 class="text-xs font-bold tracking-widest text-[#c8a261] uppercase">THE PREMIUM EXPERIENCE</h3>
                <h2 class="text-4xl sm:text-6xl font-black text-white leading-tight uppercase tracking-tighter">
                    GARMYAN STYLE.<br>
                    <span class="text-gray-500 font-light">CLASSIC GROOMING.</span><br>
                    MODERN STYLE.
                </h2>
                <p class="text-gray-400 text-xs sm:text-sm font-light leading-relaxed max-w-md">
                    ئەزموونی باشترین و مۆدێرنترین ستایلەکانی قژ تاشین و ڕیش چاککردن لە قەزای ڕزگاری. نۆرەکەت ئێستا بە شێوازی ئۆنلاین دیاری بکە بۆ ئەوەی کاتەکەت بەفیڕۆ نەچێت.
                </p>
                <div class="pt-2">
                    <a href="#booking-section" class="inline-block gold-bg text-black font-black px-6 py-3.5 rounded text-xs uppercase tracking-wider gold-bg-hover transition shadow-lg">
                        ئێستا نۆرە بگرە &nbsp; →
                    </a>
                </div>
            </div>

            <div id="booking-section" class="lg:col-span-7 bg-white text-gray-900 rounded-lg p-6 sm:p-8 shadow-2xl border border-gray-100 max-w-xl w-full mx-auto">
                
                <div class="border-b border-gray-100 pb-6 mb-6">
                    <h3 class="text-xs font-black tracking-widest text-gray-400 uppercase text-center mb-4">OUR SERVICES & BOOKING</h3>
                    <h4 class="text-xl font-bold text-center text-gray-950 mb-6">تۆمارکردنی نۆرە</h4>
                    
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <div>
                            <label class="block text-xs font-bold text-gray-500 mb-1.5">ناوی تەواو</label>
                            <input type="text" id="customerName" placeholder="ناوەکەت بنووسە..." class="w-full bg-gray-50 border border-gray-200 rounded p-3 text-sm focus:outline-none focus:border-[#c8a261]">
                        </div>
                        <div>
                            <label class="block text-xs font-bold text-gray-500 mb-1.5">ژمارەی مۆبایل</label>
                            <input type="tel" id="customerPhone" placeholder="0750XXXXXXX" class="w-full bg-gray-50 border border-gray-200 rounded p-3 text-sm text-left focus:outline-none focus:border-[#c8a261]" dir="ltr">
                        </div>
                    </div>
                </div>

                <div>
                    <h4 class="text-xs font-black text-gray-400 tracking-wider text-center mb-4 uppercase">AVAILABLE TIMES</h4>
                    <div id="slotsContainer" class="grid grid-cols-2 sm:grid-cols-3 gap-3">
                        </div>
                </div>

                <p class="text-center text-[10px] text-amber-700 font-medium mt-5">* تێبینی: هەر بەکارهێنەرێک لە ڕۆژێکدا تەنها یەک نۆرەی بۆ هەیە.</p>
            </div>

        </div>

        <footer class="bg-[#0e0f11] border-t border-gray-800/80 py-4 text-center text-[10px] text-gray-500 uppercase tracking-widest">
            © 2026 GARMYAN STYLE. ALL RIGHTS RESERVED.
        </footer>
    </div>

    <div id="adminModal" class="fixed inset-0 bg-black/80 backdrop-blur-sm hidden items-center justify-center p-4 z-50">
        <div class="bg-[#161719] border-2 gold-border rounded-lg p-6 w-full max-w-sm shadow-2xl">
            <h3 class="text-xs font-black text-[#c8a261] tracking-wider mb-2 uppercase">ADMIN VERIFICATION</h3>
            <p class="text-xs text-gray-500 mb-4">کۆدی تایبەتی ئەدمین داخڵ بکە.</p>
            <input type="password" id="adminCode" placeholder="••••" class="w-full bg-black border border-gray-800 rounded p-3 text-center text-white text-xl tracking-widest mb-4 focus:outline-none focus:border-[#c8a261]">
            <div class="flex gap-2">
                <button onclick="verifyAdmin()" class="w-full gold-bg text-black font-bold p-2.5 rounded text-xs transition gold-bg-hover">پەسەندکردن</button>
                <button onclick="closeAdminModal()" class="w-1/2 bg-gray-800 text-gray-300 p-2.5 rounded text-xs transition hover:bg-gray-700">داخستن</button>
            </div>
        </div>
    </div>

    <div id="dashboardModal" class="fixed inset-0 bg-black/80 backdrop-blur-md hidden overflow-y-auto p-4 z-50">
        <div class="bg-[#161719] border-2 gold-border rounded-lg max-w-2xl mx-auto mt-12 p-6 shadow-2xl">
            <div class="flex justify-between items-center mb-6 border-b border-gray-800 pb-3">
                <h3 class="text-sm font-bold text-[#c8a261]">بەڕێوەبردنی نۆرەکانی ئەمرۆ</h3>
                <button onclick="closeDashboard()" class="text-xs text-gray-400 hover:text-white bg-gray-800 px-3 py-1.5 rounded">داخستن</button>
            </div>
            <div id="adminList" class="space-y-2">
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
                
                // ستایلی کاتەکان بە شێوازی کارتی خزمەتگوزاری سپی ناو وێنەکە
                btn.className = `p-3 rounded border text-center text-xs transition-all duration-200 ${
                    isBooked 
                    ? 'bg-red-50 border-red-200 text-red-400 line-through cursor-not-allowed' 
                    : 'bg-white hover:bg-gray-50 border-gray-200 text-gray-900 font-bold shadow-sm hover:border-[#c8a261]'
                }`;
                
                btn.disabled = isBooked ? true : false;
                btn.onclick = () => bookSlot(time);

                btn.innerHTML = `
                    <div class="tracking-wide">${time}</div>
                    <div class="text-[9px] mt-1 font-normal uppercase ${isBooked ? 'text-red-400' : 'text-emerald-600'}">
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
                alert('تکایە ناو و ژمارەی مۆبایلەکەت بنووسە.');
                return;
            }

            // مەرج: تەنها ١ جار نۆرەگرتن لە ڕۆژێکدا بۆ هەر مۆبایلێک
            const hasBookedBefore = Object.values(appointments).some(app => app.phone === phone);
            const limitCheck = localStorage.getItem('garmyan_user_blocked');

            if (hasBookedBefore || limitCheck) {
                alert('ببوورە، تۆ ناتوانیت لە یەک ڕۆژدا زیاتر لە یەک نۆرە تۆمار بکەیت!');
                return;
            }

            appointments[time] = { name, phone };
            localStorage.setItem('garmyan_style_slots', JSON.stringify(appointments));
            localStorage.setItem('garmyan_user_blocked', 'true'); 
            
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
                    div.className = "flex justify-between items-center bg-black p-4 rounded border border-gray-800";
                    div.innerHTML = `
                        <div>
                            <p class="text-[#c8a261] font-bold text-xs">${time}</p>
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
                list.innerHTML = `<p class="text-gray-500 text-center py-4 text-xs">هیچ نۆرەیەک تۆمار نەکراوە.</p>`;
            }
        }

        function cancelSlot(time) {
            if (confirm(`دڵنیای لە سڕینەوەی کاتی کاتژمێر ${time}?`)) {
                delete appointments[time];
                localStorage.setItem('garmyan_style_slots', JSON.stringify(appointments));
                localStorage.removeItem('garmyan_user_blocked'); 
                openDashboard();
                initSlots();
            }
        }

        function closeDashboard() { document.getElementById('dashboardModal').classList.add('hidden'); }

        initSlots();
    </script>
</body>
</html>
                          
