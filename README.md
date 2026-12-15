```html
<!DOCTYPE html>
<html lang="ur" dir="ltr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jilani Mart | جیلانی مارٹ - Online Store Pakistan</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Noto Sans Arabic / Noto Nastaliq Urdu -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Nastaliq+Urdu:wght@400;600;700&family=Noto+Sans+Arabic:wght@400;600;700&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        body {
            font-family: 'Inter', 'Noto Sans Arabic', sans-serif;
            background-color: #f4f6f9;
            scroll-behavior: smooth;
        }
        .urdu-text {
            font-family: 'Noto Sans Arabic', 'Inter', sans-serif;
            line-height: 1.75;
        }
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        ::-webkit-scrollbar-thumb {
            background: #059669;
            border-radius: 9999px;
        }
        .line-clamp-2 {
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
        }
    </style>
</head>
<body class="text-slate-800 antialiased pb-24">

    <!-- Top Trust Strip -->
    <div class="bg-slate-900 text-white text-xs sm:text-sm py-2 px-4 text-center font-medium">
        <span class="text-emerald-400 font-bold">🇵🇰 پورے پاکستان میں کیش آن ڈیلیوری (Cash on Delivery)</span> — معیاری پروڈکٹس، تیز ترین ڈیلیوری!
    </div>

    <!-- Sticky Daraz-Style Header -->
    <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm">
        <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- Brand Logo & Name -->
            <a href="#" onclick="switchMainView('home'); return false;" class="flex items-center gap-2.5 group">
                <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl bg-gradient-to-br from-emerald-600 to-teal-800 flex items-center justify-center text-white font-extrabold text-lg sm:text-xl shadow-md group-hover:scale-105 transition">
                    JM
                </div>
                <div>
                    <div class="flex items-center gap-2">
                        <h1 class="text-lg sm:text-2xl font-extrabold tracking-tight text-slate-900">Jilani <span class="text-emerald-600">Mart</span></h1>
                        <span class="bg-emerald-100 text-emerald-800 text-[11px] font-bold px-2 py-0.5 rounded-full urdu-text">جیلانی مارٹ</span>
                    </div>
                    <p id="headerTagline" class="text-[11px] text-slate-500 urdu-text">اعتماد اور معیار کا دوسرا نام</p>
                </div>
            </a>

            <!-- Search Bar (Desktop & Mobile adaptive) -->
            <div id="headerSearchWrapper" class="order-3 md:order-2 w-full md:w-auto md:flex-1 max-w-md">
                <div class="relative">
                    <input type="text" id="searchInput" oninput="filterProducts()" placeholder="پروڈکٹ تلاش کریں (Search in Jilani Mart)..." class="w-full pl-4 pr-10 py-2 rounded-xl bg-slate-100 border border-slate-200 focus:bg-white focus:border-emerald-600 focus:outline-none text-xs sm:text-sm transition">
                    <i class="fa-solid fa-magnifying-glass absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
                </div>
            </div>

            <!-- Quick Direct WhatsApp & Seller Panel Controls -->
            <div class="order-2 md:order-3 flex items-center gap-2">
                <a id="headerWhatsappBtn" href="https://wa.me/923004174811" target="_blank" class="px-3 py-2 rounded-xl bg-emerald-50 hover:bg-emerald-100 border border-emerald-200 text-emerald-800 text-xs font-extrabold flex items-center gap-1.5 transition">
                    <i class="fa-brands fa-whatsapp text-base text-emerald-600"></i>
                    <span id="headerWhatsappLabel" dir="ltr">0300-4174811</span>
                </a>
                <button onclick="openSellerAuth()" class="px-3 py-2 rounded-xl bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold flex items-center gap-1.5 transition" title="Seller Admin Panel">
                    <i class="fa-solid fa-gear text-emerald-400"></i>
                    <span class="hidden sm:inline">سیلر پینل</span>
                </button>
            </div>
        </div>
    </header>

    <!-- ========================================================= -->
    <!-- MAIN VIEW 1: HOME / STOREFRONT                            -->
    <!-- ========================================================= -->
    <div id="viewHome">
        <!-- Compact Storefront Banner -->
        <section class="bg-gradient-to-r from-slate-900 via-slate-800 to-emerald-950 text-white py-6 sm:py-8 px-4">
            <div class="max-w-6xl mx-auto flex flex-col md:flex-row items-center justify-between gap-5">
                <div class="space-y-2 text-center md:text-left max-w-2xl">
                    <span class="inline-flex items-center gap-1.5 bg-emerald-500/20 border border-emerald-400/30 text-emerald-300 px-3 py-1 rounded-full text-xs font-bold">
                        <i class="fa-solid fa-circle-check"></i> Verified Store — Cash on Delivery All Over Pakistan
                    </span>
                    <h2 class="text-2xl sm:text-3xl font-extrabold leading-snug">
                        خوش آمدید! <span class="text-emerald-400">Jilani Mart</span> سے بہترین گیجٹس گھر بیٹھے منگوائیں
                    </h2>
                    <p class="text-xs sm:text-sm text-slate-300 urdu-text">
                        اپنے شہر کا نام منتخب کریں اور ویب سائٹ پر یا سیدھا واٹس ایپ کے ذریعے فوری کیش آن ڈیلیوری آرڈر بک کروائیں۔
                    </p>
                </div>
                <div class="flex flex-col sm:flex-row items-center gap-3 bg-white/10 backdrop-blur-sm border border-white/15 rounded-2xl p-3.5 text-xs">
                    <div class="w-10 h-10 rounded-xl bg-emerald-500/20 text-emerald-300 flex items-center justify-center text-lg shrink-0">
                        <i class="fa-brands fa-whatsapp"></i>
                    </div>
                    <div class="text-center sm:text-left">
                        <p class="font-bold text-white">براہِ راست رابطہ / واٹس ایپ</p>
                        <a id="bannerWhatsappLink" href="https://wa.me/923004174811" target="_blank" dir="ltr" class="text-emerald-300 font-extrabold text-sm hover:underline">
                            0300-4174811
                        </a>
                    </div>
                </div>
            </div>
        </section>

        <!-- Main Products Grid Section (Daraz Style) -->
        <main class="max-w-6xl mx-auto px-4 py-7">
            <div class="flex items-center justify-between mb-5">
                <div>
                    <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">دستیاب پروڈکٹس (Store Catalog)</h3>
                    <p id="productCountLabel" class="text-xs text-slate-500 mt-0.5">کل دستیاب پروڈکٹس: 1</p>
                </div>
                <button onclick="switchMainView('messages')" class="text-xs font-bold text-emerald-700 bg-emerald-50 border border-emerald-200 px-3 py-1.5 rounded-xl hover:bg-emerald-100 flex items-center gap-1.5">
                    <i class="fa-solid fa-comments"></i>
                    <span>سوال پوچھیں (Chat)</span>
                </button>
            </div>

            <!-- Dynamic Products Container -->
            <div id="storeProductsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
                <!-- Cards injected via JavaScript -->
            </div>

            <!-- Empty Search State -->
            <div id="emptySearchState" class="hidden text-center py-14 bg-white rounded-3xl border border-slate-200">
                <i class="fa-solid fa-box-open text-4xl text-slate-300 mb-3"></i>
                <p class="font-bold text-slate-700">کوئی پروڈکٹ نہیں ملی</p>
                <p class="text-xs text-slate-500 mt-1">دوسرے الفاظ کے ساتھ تلاش کریں یا سرچ باکس صاف کریں۔</p>
            </div>
        </main>

        <!-- Trust Badges Footer -->
        <footer class="bg-white border-t border-slate-200 mt-6 py-8 px-4">
            <div class="max-w-6xl mx-auto grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6 text-center">
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
                    <i class="fa-solid fa-hand-holding-dollar text-emerald-600 text-xl mb-1.5"></i>
                    <h4 class="font-bold text-sm text-slate-900">کیش آن ڈیلیوری (COD)</h4>
                    <p class="text-xs text-slate-500 urdu-text">پاکستان کے تمام شہروں اور تحصیلوں میں ڈیلیوری</p>
                </div>
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
                    <i class="fa-solid fa-shield-halved text-emerald-600 text-xl mb-1.5"></i>
                    <h4 class="font-bold text-sm text-slate-900">100% چیک شدہ کوالٹی</h4>
                    <p class="text-xs text-slate-500 urdu-text">ہر آئٹم کو بھیجنے سے پہلے ٹیسٹ کیا جاتا ہے</p>
                </div>
                <div class="p-4 rounded-2xl bg-slate-50 border border-slate-100">
                    <i class="fa-brands fa-whatsapp text-emerald-600 text-xl mb-1.5"></i>
                    <h4 class="font-bold text-sm text-slate-900">واٹس ایپ اور ایپ سپورٹ</h4>
                    <p class="text-xs text-slate-500 urdu-text">رابطہ نمبر: <span id="footerWhatsappDisplay" dir="ltr" class="font-bold text-emerald-700">0300-4174811</span></p>
                </div>
            </div>
            <div class="text-center text-xs text-slate-500">
                <p class="font-bold text-slate-800 text-sm mb-1">Jilani Mart | جیلانی مارٹ</p>
                <p>© 2026 Jilani Mart Pakistan. All Rights Reserved.</p>
            </div>
        </footer>
    </div>

    <!-- ========================================================= -->
    <!-- MAIN VIEW 2: MESSAGES / IN-APP CHAT & DIRECT WHATSAPP     -->
    <!-- ========================================================= -->
    <div id="viewMessages" class="hidden max-w-3xl mx-auto px-4 py-6 space-y-5">
        <!-- Direct WhatsApp Contact Card (Clickable Number + Copy Button) -->
        <div class="bg-gradient-to-r from-emerald-600 to-teal-700 text-white rounded-3xl p-5 shadow-lg flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3.5 text-center sm:text-left">
                <div class="w-14 h-14 rounded-2xl bg-white/20 flex items-center justify-center text-3xl shrink-0">
                    <i class="fa-brands fa-whatsapp"></i>
                </div>
                <div>
                    <span class="text-[11px] uppercase tracking-wider bg-black/20 px-2.5 py-0.5 rounded-full font-bold">Direct WhatsApp & Call Support</span>
                    <h3 class="text-lg sm:text-xl font-extrabold mt-1">جیلانی مارٹ سے براہِ راست رابطہ کریں</h3>
                    <div class="flex items-center justify-center sm:justify-start gap-2 mt-1">
                        <p id="msgPageWhatsappDisplay" dir="ltr" class="text-emerald-100 font-mono font-extrabold text-base">0300-4174811</p>
                        <button type="button" onclick="copySellerPhone()" class="bg-white/20 hover:bg-white/30 text-white text-[11px] font-bold px-2.5 py-0.5 rounded-lg transition">
                            <i class="fa-regular fa-copy mr-1"></i>کاپی کریں
                        </button>
                    </div>
                </div>
            </div>
            <a id="msgPageWhatsappBtn" href="https://wa.me/923004174811" target="_blank" class="w-full sm:w-auto px-5 py-3 rounded-2xl bg-white text-emerald-800 hover:bg-emerald-50 font-extrabold text-sm shadow-md flex items-center justify-center gap-2 shrink-0 transition">
                <i class="fa-brands fa-whatsapp text-lg text-emerald-600"></i>
                <span>واٹس ایپ چیٹ کھولیں</span>
            </a>
        </div>

        <!-- Daraz-Style In-App Message Center -->
        <div class="bg-white rounded-3xl border border-slate-200 shadow-sm overflow-hidden flex flex-col">
            <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-headset text-emerald-400"></i>
                    <h4 class="font-extrabold text-sm sm:text-base">ویب سائٹ میسج باکس (Live Seller Chat)</h4>
                </div>
                <span class="text-[11px] text-emerald-400 font-bold">● آن لائن سپورٹ</span>
            </div>

            <!-- Chat History Feed -->
            <div id="customerChatFeed" class="p-4 space-y-3 max-h-96 overflow-y-auto bg-slate-50 min-h-[260px]">
                <!-- Messages injected by JS -->
            </div>

            <!-- Send Message Form -->
            <form onsubmit="sendCustomerMessage(event)" class="p-3.5 bg-white border-t border-slate-200 space-y-2.5">
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-2">
                    <input type="text" id="chatSenderName" required placeholder="آپ کا نام (مثلاً: کامران)" class="px-3 py-2 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 focus:outline-none">
                    <input type="tel" id="chatSenderPhone" required placeholder="آپ کا موبائل نمبر" class="px-3 py-2 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 focus:outline-none">
                </div>
                <div class="flex gap-2">
                    <input type="text" id="chatMessageInput" required placeholder="اپنا پیغام یا سوال یہاں لکھیں..." class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs sm:text-sm focus:border-emerald-600 focus:outline-none">
                    <button type="submit" class="px-5 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs sm:text-sm flex items-center gap-1.5 shrink-0">
                        <i class="fa-solid fa-paper-plane"></i>
                        <span>بھیجیں</span>
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- MAIN VIEW 3: CUSTOMER MY ORDERS TRACKING                  -->
    <!-- ========================================================= -->
    <div id="viewMyOrders" class="hidden max-w-3xl mx-auto px-4 py-6 space-y-4">
        <div class="flex flex-wrap items-center justify-between gap-2">
            <div>
                <h3 class="text-lg sm:text-xl font-extrabold text-slate-900">میرے آرڈرز (My Placed Orders)</h3>
                <p class="text-xs text-slate-500">آرڈر آئی ڈی یا موبائل نمبر لکھ کر تلاش کریں یا نیچے فہرست دیکھیں</p>
            </div>
            <button onclick="switchMainView('home')" class="px-3.5 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold">
                + نیا آرڈر کریں
            </button>
        </div>

        <!-- Order Filter / Track Input -->
        <div class="relative">
            <input type="text" id="orderTrackSearchInput" oninput="renderCustomerOrders()" placeholder="آرڈر آئی ڈی (مثلاً JM-1234) یا اپنا فون نمبر لکھ کر آرڈر ٹریک کریں..." class="w-full pl-4 pr-10 py-2.5 rounded-2xl bg-white border border-slate-300 focus:border-emerald-600 focus:outline-none text-xs sm:text-sm">
            <i class="fa-solid fa-magnifying-glass absolute right-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
        </div>

        <div id="customerOrdersList" class="space-y-3">
            <!-- Orders injected via JS -->
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- DARAZ-STYLE FIXED BOTTOM NAVIGATION BAR                   -->
    <!-- ========================================================= -->
    <nav class="fixed bottom-0 inset-x-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_15px_rgba(0,0,0,0.06)]">
        <div class="max-w-3xl mx-auto grid grid-cols-4 h-16">
            <!-- Tab 1: Home / Store -->
            <button onclick="switchMainView('home')" id="navBtnHome" class="flex flex-col items-center justify-center gap-1 text-emerald-600 font-extrabold transition">
                <i class="fa-solid fa-house text-lg"></i>
                <span class="text-[11px]">ہوم / سٹور</span>
            </button>

            <!-- Tab 2: Messages / Chat -->
            <button onclick="switchMainView('messages')" id="navBtnMessages" class="relative flex flex-col items-center justify-center gap-1 text-slate-500 hover:text-emerald-600 font-bold transition">
                <div class="relative">
                    <i class="fa-solid fa-comment-dots text-lg"></i>
                    <span id="navMsgBadge" class="hidden absolute -top-1.5 -right-2.5 bg-rose-600 text-white text-[9px] font-extrabold w-4 h-4 rounded-full flex items-center justify-center">0</span>
                </div>
                <span class="text-[11px]">میسجز / چیٹ</span>
            </button>

            <!-- Tab 3: My Orders -->
            <button onclick="switchMainView('orders')" id="navBtnOrders" class="relative flex flex-col items-center justify-center gap-1 text-slate-500 hover:text-emerald-600 font-bold transition">
                <div class="relative">
                    <i class="fa-solid fa-box text-lg"></i>
                    <span id="navOrderBadge" class="hidden absolute -top-1.5 -right-2.5 bg-emerald-600 text-white text-[9px] font-extrabold w-4 h-4 rounded-full flex items-center justify-center">0</span>
                </div>
                <span class="text-[11px]">میرے آرڈرز</span>
            </button>

            <!-- Tab 4: Seller Panel -->
            <button onclick="openSellerAuth()" id="navBtnSeller" class="relative flex flex-col items-center justify-center gap-1 text-slate-500 hover:text-slate-900 font-bold transition">
                <div class="relative">
                    <i class="fa-solid fa-store text-lg"></i>
                    <span id="navSellerAlertBadge" class="hidden absolute -top-1.5 -right-2.5 bg-amber-500 text-slate-950 text-[9px] font-extrabold w-4 h-4 rounded-full flex items-center justify-center">0</span>
                </div>
                <span class="text-[11px]">سیلر پینل</span>
            </button>
        </div>
    </nav>

    <!-- ========================================================= -->
    <!-- 1. CUSTOMER COD ORDER MODAL (All Pakistan Cities + Dual Submit) -->
    <!-- ========================================================= -->
    <div id="orderModal" class="fixed inset-0 bg-slate-900/70 backdrop-blur-xs z-50 hidden items-center justify-center p-3 sm:p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-lg w-full shadow-2xl overflow-hidden my-auto">
            <!-- Modal Header -->
            <div class="bg-slate-900 text-white px-5 py-4 flex items-center justify-between">
                <div class="flex items-center gap-2">
                    <i class="fa-solid fa-bag-shopping text-emerald-400"></i>
                    <h3 class="font-extrabold text-base sm:text-lg">کیش آن ڈیلیوری آرڈر (Order Form)</h3>
                </div>
                <button onclick="closeOrderModal()" class="w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 text-white flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <div class="p-4 sm:p-5 space-y-4 max-h-[85vh] overflow-y-auto">
                <!-- Selected Product Summary + Quantity Control -->
                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                        <div id="orderModalThumb" class="w-14 h-14 rounded-xl bg-slate-800 text-emerald-400 flex items-center justify-center shrink-0 overflow-hidden"></div>
                        <div class="min-w-0">
                            <h4 id="orderModalTitle" class="font-bold text-slate-900 text-sm truncate">Product Name</h4>
                            <p id="orderModalUnitPrice" class="text-xs font-extrabold text-emerald-700 mt-0.5">Rs. 699 / پیس</p>
                        </div>
                    </div>

                    <!-- Quantity Selector (+/-) -->
                    <div class="flex items-center gap-2 bg-white border border-slate-300 rounded-xl p-1 shrink-0">
                        <button type="button" onclick="updateOrderQty(-1)" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-900 font-extrabold text-sm">-</button>
                        <span id="orderQtyDisplay" class="w-7 text-center font-extrabold text-sm text-slate-900">1</span>
                        <button type="button" onclick="updateOrderQty(1)" class="w-8 h-8 rounded-lg bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm">+</button>
                    </div>
                </div>

                <!-- Live Bill Breakdown -->
                <div class="bg-emerald-50/80 border border-emerald-200 rounded-2xl p-3 text-xs sm:text-sm space-y-1">
                    <div class="flex justify-between text-slate-700">
                        <span>پروڈکٹ کی قیمت (<span id="billQtyLabel">1</span> پیس):</span>
                        <span id="billSubtotal" class="font-bold">Rs. 699</span>
                    </div>
                    <div class="flex justify-between text-slate-700">
                        <span>ڈیلیوری چارجز (Delivery Fee):</span>
                        <span id="billDelivery" class="font-bold text-emerald-700">FREE (مفت)</span>
                    </div>
                    <div class="border-t border-emerald-200 pt-1.5 flex justify-between text-base font-extrabold text-slate-900">
                        <span>کل قابلِ ادا رقم (COD Total):</span>
                        <span id="billGrandTotal" class="text-emerald-700">Rs. 699</span>
                    </div>
                </div>

                <!-- Customer Details Form -->
                <form id="codOrderForm" onsubmit="submitWebsiteOrder(event)" class="space-y-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">آپ کا پورا نام (Full Name) *</label>
                        <input type="text" id="custName" required placeholder="مثلاً: محمد علی" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-600 text-sm">
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">آپ کا موبائل / واٹس ایپ نمبر *</label>
                        <input type="tel" id="custPhone" required placeholder="اپنا موبائل نمبر درج کریں" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-600 text-sm">
                    </div>

                    <!-- Searchable & Scrollable All-Pakistan Cities Dropdown -->
                    <div class="relative">
                        <label class="block text-xs font-bold text-slate-700 mb-1">اپنا شہر منتخب کریں (All Pakistan Cities — نیچے سکرول کریں یا لکھ کر ڈھونڈیں) *</label>
                        <div class="relative">
                            <input type="text" id="citySearchInput" required autocomplete="off" onfocus="openCityDropdown()" oninput="filterCityDropdown()" placeholder="شہر تلاش کریں یا کلک کر کے نیچے سکرول کریں (مثلاً: Khushab, Lahore, Karachi)..." class="w-full pl-9 pr-3.5 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-600 text-sm bg-white">
                            <i class="fa-solid fa-chevron-down absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-xs pointer-events-none"></i>
                        </div>

                        <!-- Scrollable Dropdown List of All Pakistan Cities -->
                        <div id="cityDropdownList" class="hidden absolute z-30 left-0 right-0 mt-1 max-h-56 overflow-y-auto bg-white border border-slate-300 rounded-2xl shadow-xl divide-y divide-slate-100">
                            <!-- Cities injected dynamically -->
                        </div>
                    </div>

                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">مکمل پتہ (Complete Address) *</label>
                        <textarea id="custAddress" rows="2" required placeholder="مکان نمبر، گلی، محلہ یا قریبی مشہور جگہ" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-600 text-sm"></textarea>
                    </div>

                    <!-- Dual Order Action Buttons -->
                    <div class="space-y-2.5 pt-1">
                        <!-- Primary: Direct Website Order (Saves to Seller Orders + Email Notification) -->
                        <button type="submit" class="w-full py-3.5 rounded-2xl bg-slate-900 hover:bg-slate-800 active:scale-98 text-white font-extrabold text-sm shadow-lg transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-circle-check text-emerald-400 text-lg"></i>
                            <span>ویب سائٹ پر آرڈر بک کریں (Confirm Order)</span>
                        </button>

                        <!-- Secondary: Direct WhatsApp Order + Visible Seller WhatsApp Number -->
                        <button type="button" onclick="submitWhatsAppOrder()" class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 active:scale-98 text-white font-extrabold text-sm shadow-md transition flex items-center justify-center gap-2">
                            <i class="fa-brands fa-whatsapp text-xl"></i>
                            <span>واٹس ایپ پر آرڈر بھیجیں (<span id="modalWaBtnNumber" dir="ltr">0300-4174811</span>)</span>
                        </button>
                    </div>
                </form>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- 1B. ORDER CONFIRMATION RECEIPT & EMAIL ALERT MODAL        -->
    <!-- ========================================================= -->
    <div id="orderSuccessModal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl text-center space-y-4">
            <div class="w-16 h-16 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-3xl mx-auto">
                <i class="fa-solid fa-check"></i>
            </div>
            <div>
                <span id="receiptOrderIdBadge" class="bg-slate-900 text-emerald-400 text-xs font-mono font-extrabold px-3 py-1 rounded-full">Order ID: #JM-1001</span>
                <h3 class="text-xl font-extrabold text-slate-900 mt-2">آپ کا آرڈر کامیابی سے درج ہو گیا ہے!</h3>
                <p class="text-xs text-slate-600 mt-1 urdu-text">آپ کا آرڈر جیلانی مارٹ کے سسٹم میں محفوظ ہو چکا ہے۔ آپ نیچے دیے گئے بٹنوں سے ای میل یا واٹس ایپ (<span id="receiptWaText" dir="ltr" class="font-bold">0300-4174811</span>) پر بھی فوری اطلاع بھیج سکتے ہیں۔</p>
            </div>

            <div id="receiptSummaryBox" class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 text-left text-xs space-y-1">
                <!-- Receipt details injected by JS -->
            </div>

            <div class="space-y-2">
                <a id="receiptEmailBtn" href="#" class="w-full py-3 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-extrabold text-xs sm:text-sm flex items-center justify-center gap-2">
                    <i class="fa-solid fa-envelope"></i>
                    <span>سیلر کو ای میل الرٹ بھیجیں (Send Email Alert)</span>
                </a>
                <a id="receiptWhatsappBtn" href="https://wa.me/923004174811" target="_blank" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-xs sm:text-sm flex items-center justify-center gap-2">
                    <i class="fa-brands fa-whatsapp text-base"></i>
                    <span>واٹس ایپ پر بھی رسید بھیجیں (<span id="receiptWaBtnNum" dir="ltr">0300-4174811</span>)</span>
                </a>
                <button onclick="closeOrderSuccessModal()" class="w-full py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs">
                    بند کریں (Done)
                </button>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- 2. SELLER PIN LOGIN MODAL                                 -->
    <!-- ========================================================= -->
    <div id="sellerPinModal" class="fixed inset-0 bg-slate-900/75 backdrop-blur-xs z-50 hidden items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl space-y-4 text-center">
            <div class="w-14 h-14 rounded-2xl bg-slate-900 text-emerald-400 flex items-center justify-center text-2xl mx-auto">
                <i class="fa-solid fa-lock"></i>
            </div>
            <div>
                <h3 class="text-lg font-extrabold text-slate-900">سیلر ایڈمن لاگ ان (Jilani Admin)</h3>
                <p class="text-xs text-slate-500 mt-1 urdu-text">آرڈرز، میسجز اور پروڈکٹس دیکھنے کے لیے پِن کوڈ درج کریں۔</p>
                <p class="text-[11px] text-emerald-700 font-bold mt-1 bg-emerald-50 py-1 px-2 rounded-lg inline-block">ڈیفالٹ پِن کوڈ: 1234</p>
            </div>
            <input type="password" id="pinInputField" maxlength="8" placeholder="••••" class="w-full text-center tracking-widest text-xl font-extrabold py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:border-emerald-600">
            <div class="grid grid-cols-2 gap-2 pt-1">
                <button onclick="closePinModal()" class="py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs">بند کریں</button>
                <button onclick="verifySellerPin()" class="py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs">داخل ہوں (Unlock)</button>
            </div>
        </div>
    </div>

    <!-- ========================================================= -->
    <!-- 3. FULL SELLER CENTER / ADMIN PANEL (Daraz Style)         -->
    <!-- ========================================================= -->
    <div id="sellerDashboardModal" class="fixed inset-0 bg-slate-900/80 backdrop-blur-xs z-50 hidden items-center justify-center p-2 sm:p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-4xl w-full shadow-2xl overflow-hidden my-auto flex flex-col max-h-[92vh]">
            <!-- Top Admin Bar -->
            <div class="bg-slate-900 text-white px-5 py-4 flex items-center justify-between shrink-0">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-emerald-500 text-slate-950 font-extrabold flex items-center justify-center">
                        <i class="fa-solid fa-store"></i>
                    </div>
                    <div>
                        <h3 class="font-extrabold text-base sm:text-lg">Jilani Mart — Seller Center</h3>
                        <p class="text-[11px] text-slate-400">موصولہ آرڈرز، کسٹمر میسجز، پروڈکٹس اور سیٹنگز کنٹرول کریں</p>
                    </div>
                </div>
                <button onclick="closeSellerDashboard()" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 text-white flex items-center justify-center">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>

            <!-- Admin Navigation Tabs -->
            <div class="bg-slate-100 px-3 py-2.5 border-b border-slate-200 flex gap-2 overflow-x-auto shrink-0">
                <button onclick="switchAdminTab('orders')" id="tabBtnOrders" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-emerald-600 text-white shadow-xs transition whitespace-nowrap flex items-center gap-1.5">
                    <i class="fa-solid fa-truck-fast"></i>
                    <span>موصولہ آرڈرز (<span id="adminOrderCount">0</span>)</span>
                </button>
                <button onclick="switchAdminTab('messages')" id="tabBtnMessages" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-700 hover:bg-slate-200 transition whitespace-nowrap flex items-center gap-1.5">
                    <i class="fa-solid fa-comments"></i>
                    <span>کسٹمر میسجز (<span id="adminMsgCount">0</span>)</span>
                </button>
                <button onclick="switchAdminTab('manage')" id="tabBtnManage" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-700 hover:bg-slate-200 transition whitespace-nowrap flex items-center gap-1.5">
                    <i class="fa-solid fa-boxes-stacked"></i>
                    <span>پروڈکٹس اور قیمتیں</span>
                </button>
                <button onclick="switchAdminTab('add')" id="tabBtnAdd" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-700 hover:bg-slate-200 transition whitespace-nowrap flex items-center gap-1.5">
                    <i class="fa-solid fa-plus-circle text-emerald-600"></i>
                    <span>نئی پروڈکٹ لگائیں</span>
                </button>
                <button onclick="switchAdminTab('settings')" id="tabBtnSettings" class="px-3.5 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-700 hover:bg-slate-200 transition whitespace-nowrap flex items-center gap-1.5">
                    <i class="fa-solid fa-gear text-slate-600"></i>
                    <span>واٹس ایپ اور ای میل سیٹنگ</span>
                </button>
            </div>

            <!-- Admin Body Content -->
            <div class="p-4 sm:p-6 overflow-y-auto flex-1 space-y-6">

                <!-- ADMIN TAB 1: RECEIVED ORDERS INBOX -->
                <div id="adminTabOrders" class="space-y-4">
                    <div class="flex items-center justify-between">
                        <h4 class="font-extrabold text-slate-900 text-sm sm:text-base">موصول ہونے والے آرڈرز (Received Orders Inbox)</h4>
                        <span class="text-xs text-slate-500">آرڈر کا اسٹیٹس تبدیل کریں یا واٹس ایپ پر رابطہ کریں</span>
                    </div>
                    <div id="adminOrdersInboxList" class="space-y-3">
                        <!-- Orders injected via JS -->
                    </div>
                </div>

                <!-- ADMIN TAB 2: CUSTOMER MESSAGES INBOX -->
                <div id="adminTabMessages" class="hidden space-y-4">
                    <div class="flex items-center justify-between">
                        <h4 class="font-extrabold text-slate-900 text-sm sm:text-base">کسٹمرز کے پیغامات اور جوابات (Customer Inquiries)</h4>
                    </div>
                    <div id="adminMessagesInboxList" class="space-y-3">
                        <!-- Messages injected via JS -->
                    </div>
                </div>

                <!-- ADMIN TAB 3: MANAGE & EDIT EXISTING PRODUCTS -->
                <div id="adminTabManage" class="hidden space-y-4">
                    <div class="flex items-center justify-between">
                        <h4 class="font-extrabold text-slate-900 text-sm sm:text-base">سٹور میں لگی پروڈکٹس (کسی بھی وقت قیمت یا تفصیل بدلیں)</h4>
                        <button onclick="switchAdminTab('add')" class="px-3 py-1.5 rounded-xl bg-emerald-100 text-emerald-800 font-bold text-xs hover:bg-emerald-200">
                            + نئی پروڈکٹ
                        </button>
                    </div>
                    <div id="adminProductList" class="space-y-3">
                        <!-- Editable Product Rows Injected Here -->
                    </div>
                </div>

                <!-- ADMIN TAB 4: ADD / EDIT PRODUCT FORM -->
                <div id="adminTabAdd" class="hidden space-y-4">
                    <div class="flex items-center justify-between border-b border-slate-200 pb-2">
                        <h4 id="productFormHeading" class="font-extrabold text-slate-900 text-base">نئی پروڈکٹ شامل کریں (Add New Product)</h4>
                        <button type="button" onclick="resetProductForm()" class="text-xs text-slate-500 hover:text-slate-800 underline">فارم صاف کریں</button>
                    </div>

                    <form id="sellerProductForm" onsubmit="saveProductFromForm(event)" class="grid grid-cols-1 md:grid-cols-2 gap-4">
                        <input type="hidden" id="editProductId" value="">

                        <div class="md:col-span-2">
                            <label class="block text-xs font-bold text-slate-700 mb-1">پروڈکٹ کا نام (Product Title) *</label>
                            <input type="text" id="prodTitle" required placeholder="مثلاً: 365nm USB Rechargeable UV Currency Detector Torch" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:outline-none text-sm">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">ایک پیس کی قیمت (Single Price in Rs.) *</label>
                            <input type="number" id="prodPrice" required min="1" placeholder="699" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:outline-none text-sm font-bold">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">ڈیلیوری چارجز (Delivery Fee Rs. — مفت کے لیے 0 لکھیں)</label>
                            <input type="number" id="prodDelivery" min="0" value="0" placeholder="0" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:outline-none text-sm">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">بیج / ٹیگ (Badge - اختیاری)</label>
                            <input type="text" id="prodBadge" placeholder="مثلاً: نیا اسٹاک / بیسٹ سیلر" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:outline-none text-sm">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">تصویر منتخب کریں (موبائل گیلری سے اپلوڈ کریں)</label>
                            <input type="file" id="prodImageFile" accept="image/*" onchange="handleImageUpload(event)" class="w-full text-xs text-slate-600 file:mr-3 file:py-2 file:px-3 file:rounded-xl file:border-0 file:text-xs file:font-bold file:bg-emerald-50 file:text-emerald-700 hover:file:bg-emerald-100 border border-slate-300 rounded-xl p-1">
                        </div>

                        <div class="md:col-span-2">
                            <label class="block text-xs font-bold text-slate-700 mb-1">یا تصویر کا انٹرنیٹ لنک پیسٹ کریں (Image URL - اختیاری)</label>
                            <input type="url" id="prodImageUrl" oninput="previewImageUrlInput(this.value)" placeholder="https://example.com/image.jpg" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 focus:border-emerald-600 focus:outline-none text-xs">
                        </div>

                        <!-- Live Image Preview Box -->
                        <div id="imagePreviewWrapper" class="md:col-span-2 hidden items-center gap-3 bg-slate-50 p-3 rounded-2xl border border-slate-200">
                            <img id="prodImagePreview" src="" alt="Preview" class="w-16 h-16 object-cover rounded-xl border border-slate-300">
                            <div class="text-xs">
                                <p class="font-bold text-slate-800">تصویر منتخب ہو گئی ہے</p>
                                <button type="button" onclick="clearSelectedImage()" class="text-rose-600 font-bold hover:underline mt-0.5">تصویر ہٹائیں</button>
                            </div>
                        </div>

                        <div class="md:col-span-2">
                            <label class="block text-xs font-bold text-slate-700 mb-1">پروڈکٹ کی مختصر تفصیل اور خوبیاں (Description) *</label>
                            <textarea id="prodDesc" rows="3" required placeholder="مثلاً: اصلی 365nm یو وی لائٹ، Type-C چارجنگ، مضبوط ایلومینیم میٹل باڈی..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 focus:border-emerald-600 focus:outline-none text-sm"></textarea>
                        </div>

                        <div class="md:col-span-2 flex gap-3 pt-2">
                            <button type="submit" id="saveProductBtn" class="flex-1 py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow-md transition">
                                <i class="fa-solid fa-check-circle mr-1"></i> پروڈکٹ سٹور پر شائع کریں
                            </button>
                            <button type="button" onclick="switchAdminTab('manage')" class="px-5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-sm">
                                منسوخ کریں
                            </button>
                        </div>
                    </form>
                </div>

                <!-- ADMIN TAB 5: STORE, WHATSAPP & EMAIL SETTINGS -->
                <div id="adminTabSettings" class="hidden space-y-5">
                    <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 sm:p-5 space-y-4">
                        <h4 class="font-extrabold text-slate-900 text-base border-b border-slate-200 pb-2">واٹس ایپ، ای میل اور سٹور سیٹنگز</h4>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">آپ کا واٹس ایپ نمبر (موجودہ فعال نمبر: 03004174811) *</label>
                            <input type="text" id="settingWhatsapp" value="03004174811" placeholder="03004174811" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono font-bold">
                            <p class="text-[11px] text-slate-500 mt-1">یہ نمبر پوری ویب سائٹ پر کسٹمرز کو نظر آتا ہے اور واٹس ایپ آرڈرز اسی نمبر پر موصول ہوتے ہیں۔</p>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">آپ کا ای میل ایڈریس (آرڈر کی اطلاع موصول کرنے کے لیے) *</label>
                            <input type="email" id="settingEmail" placeholder="jilanimart@gmail.com" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono">
                            <p class="text-[11px] text-slate-500 mt-1">جب بھی کوئی آرڈر آئے گا تو کسٹمر ایک کلک پر اس ای میل پر مکمل تفصیل بھیج سکے گا۔</p>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">سٹور کی ٹیگ لائن (Store Tagline)</label>
                            <input type="text" id="settingTagline" placeholder="اعتماد اور معیار کا دوسرا نام" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-700 mb-1">سیلر پینل کا پِن کوڈ تبدیل کریں (Admin PIN)</label>
                            <input type="text" id="settingPin" maxlength="8" placeholder="1234" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-mono">
                        </div>

                        <button onclick="saveStoreSettings()" class="w-full py-3 rounded-2xl bg-emerald-600 hover:bg-emerald-700 text-white font-extrabold text-sm shadow">
                            سیٹنگز محفوظ کریں
                        </button>
                    </div>

                    <!-- Reset Store Option -->
                    <div class="bg-rose-50 border border-rose-200 rounded-2xl p-4 flex flex-col sm:flex-row items-center justify-between gap-3">
                        <div>
                            <h5 class="font-bold text-rose-900 text-xs sm:text-sm">ڈیفالٹ سیٹنگ پر واپس لائیں (Reset Store)</h5>
                            <p class="text-[11px] text-rose-700">اگر آپ سٹور کو شروع والی حالت پر لانا چاہتے ہیں تو یہاں کلک کریں۔</p>
                        </div>
                        <button onclick="resetToDefaultStore()" class="px-4 py-2 rounded-xl bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs shrink-0">
                            Reset Default
                        </button>
                    </div>
                </div>

            </div>
        </div>
    </div>

    <!-- Toast Notification -->
    <div id="toastBox" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 bg-slate-900 text-white px-5 py-3 rounded-2xl shadow-xl text-xs sm:text-sm font-bold flex items-center gap-2 opacity-0 pointer-events-none transition-opacity duration-300">
        <i class="fa-solid fa-circle-check text-emerald-400"></i>
        <span id="toastText">محفوظ ہو گیا!</span>
    </div>

    <!-- Application Logic -->
    <script>
        // Storage Keys (v4 enforces migration of old placeholder phone numbers to 03004174811)
        const STORAGE_PRODUCTS_KEY = 'jilani_mart_products_v4';
        const STORAGE_SETTINGS_KEY = 'jilani_mart_settings_v4';
        const STORAGE_ORDERS_KEY = 'jilani_mart_orders_v4';
        const STORAGE_MESSAGES_KEY = 'jilani_mart_messages_v4';

        // Comprehensive All-Pakistan Cities, Towns & Tehsils List (145+ Locations)
        const PAKISTAN_CITIES = [
            "Abbottabad (ایبٹ آباد)", "Abdul Hakim (عبدالحکیم)", "Ahmadpur East (احمد پور شرقیہ)", "Alipur (علی پور)",
            "Arifwala (عارف والا)", "Astor (استور)", "Attock (اٹک)", "Awaran (آواران)",
            "Badin (بدین)", "Bagh (باغ - آزاد کشمیر)", "Bahawalnagar (بہاولنگر)", "Bahawalpur (بہاولپور)",
            "Bajaur (باجوڑ)", "Bannu (بنوں)", "Barkhan (بارکھان)", "Battagram (بٹگرام)",
            "Bhakkar (بھکر)", "Bhalwal (بھلوال)", "Bhimber (بھمبر - آزاد کشمیر)", "Buner (بونیر)",
            "Burewala (بورے والا)", "Chagai (چاغی)", "Chakwal (چکوال)", "Chaman (چمن)",
            "Charsadda (چارسدہ)", "Chichawatni (چیچہ وطنی)", "Chilas (چلاس)", "Chiniot (چنیوٹ)",
            "Chishtian (چشتیاں)", "Chitral (چترال)", "Dadu (دادو)", "Daska (ڈسکہ)",
            "Dera Allah Yar (ڈیرہ اللہ یار)", "Dera Bugti (ڈیرہ بگٹی)", "Dera Ghazi Khan (ڈیرہ غازی خان)", "Dera Ismail Khan (ڈیرہ اسماعیل خان)",
            "Dera Murad Jamali (ڈیرہ مراد جمالی)", "Digri (ڈگری)", "Dina (دینہ)", "Dipalpur (دیپالپور)",
            "Dir Lower (لوئر دیر)", "Dir Upper (اپر دیر)", "Dukki (دکی)", "Dunyapur (دنیا پور)",
            "Faisalabad (فیصل آباد)", "Fateh Jang (فتح جنگ)", "Fort Abbas (فورٹ عباس)", "Ghotki (گھوٹکی)",
            "Gilgit (گلگت)", "Gojra (گوجرہ)", "Gujar Khan (گوجر خان)", "Gujranwala (گوجرانوالہ)",
            "Gujrat (گجرات)", "Gwadar (گوادر)", "Hafizabad (حافظ آباد)", "Hala (ہالا)",
            "Hangu (ہنگو)", "Haripur (ہری پور)", "Harnai (ہرنائی)", "Haroonabad (ہارون آباد)",
            "Hasilpur (حاصل پور)", "Hassan Abdal (حسن ابدال)", "Haveli Lakha (حویلی لکھا)", "Hub (حب چوکی)",
            "Hunza (ہنزہ)", "Hyderabad (حیدرآباد)", "Islamabad (اسلام آباد)", "Jacobabad (جیکب آباد)",
            "Jaffarabad (جعفرآباد)", "Jahanian (جہانیاں)", "Jalalpur Jattan (جلالپور جٹاں)", "Jampur (جام پور)",
            "Jamshoro (جامشورو)", "Jaranwala (جڑانوالہ)", "Jauharabad (جوہرآباد - خوشاب)", "Jhang (جھنگ)",
            "Jhelum (جہلم)", "Kabirwala (کبیروالا)", "Kahuta (کہوٹہ)", "Kalat (قلات)",
            "Kamalia (کمالیہ)", "Kamoke (کامونکی)", "Kandhkot (کندھ کوٹ)", "Karachi (کراچی)",
            "Karak (کرک)", "Kasur (قصور)", "Khairpur (خیرپور)", "Khanewal (خانیوال)",
            "Khanpur (خان پور)", "Kharan (خاران)", "Kharian (کھاریاں)", "Khushab (خوشاب)",
            "Khuzdar (خضدار)", "Khyber (خیبر)", "Kohat (کوہاٹ)", "Kohlu (کوہلو)",
            "Kot Addu (کوٹ ادو)", "Kotli (کوٹلی - آزاد کشمیر)", "Kotri (کوٹری)", "Kurram (کرم)",
            "Lahore (لاہور)", "Lakki Marwat (لکی مروت)", "Lalamusa (لالہ موسیٰ)", "Larkana (لاڑکانہ)",
            "Lasbela (لسبیلہ)", "Layyah (لیہ)", "Liaquatpur (لیاقت پور)", "Lodhran (لودھراں)",
            "Loralai (لورالائی)", "Mailsi (میلسی)", "Malakand (مالاکنڈ)", "Mandi Bahauddin (منڈی بہاؤالدین)",
            "Mansehra (مانسہرہ)", "Mardan (مردان)", "Mastung (مستونگ)", "Matiari (مٹیاری)",
            "Mian Channu (میاں چنوں)", "Mianwali (میانوالی)", "Mingora / Swat (مینگورہ / سوات)", "Mirpur (میرپور - آزاد کشمیر)",
            "Mirpur Mathelo (میرپور ماتھیلو)", "Mirpurkhas (میرپورخاص)", "Mithi / Tharparkar (مٹھی / تھرپارکر)", "Mohmand (مہمند)",
            "Moro (مورو)", "Multan (ملتان)", "Muridke (مریدکے)", "Murree (مری)",
            "Musakhel (موسیٰ خیل)", "Muzaffarabad (مظفرآباد - آزاد کشمیر)", "Muzaffargarh (مظفرگڑھ)", "Nankana Sahib (ننکانہ صاحب)",
            "Narowal (نارووال)", "Nasirabad (نصیرآباد)", "Naushera Soon Valley (نوشہرہ وادی سون)", "Nawabshah (نواب شاہ)",
            "Nowshera KPK (نوشہرہ کے پی کے)", "Nushki (نوشکی)", "Okara (اوکاڑہ)", "Orakzai (اورکزئی)",
            "Pakpattan (پاکپتن)", "Panjgur (پنجگور)", "Parachinar (پاڑا چنار)", "Pasrur (پسرور)",
            "Pattoki (پتوکی)", "Peshawar (پشاور)", "Phalia (پھالیہ)", "Pind Dadan Khan (پنڈ دادن خان)",
            "Pindi Bhattian (پنڈی بھٹیاں)", "Pishin (پشین)", "Quaidabad (قائدآباد - خوشاب)", "Quetta (کوئٹہ)",
            "Rahim Yar Khan (رحیم یار خان)", "Rajanpur (راجن پور)", "Rawalakot (راولاکوٹ - آزاد کشمیر)", "Rawalpindi (راولپنڈی)",
            "Renala Khurd (رینالہ خورد)", "Rohri (روہڑی)", "Sadiqabad (صادق آباد)", "Sahiwal (ساہیوال)",
            "Sambrial (سمبڑیال)", "Samundri (سمندری)", "Sanghar (سانگھڑ)", "Sangla Hill (سانگلہ ہل)",
            "Sargodha (سرگودھا)", "Sehwan (سیہون)", "Shahdadkot (شہدادکوٹ)", "Shahdadpur (شہدادپور)",
            "Shakargarh (شکرگڑھ)", "Shangla (شانگلہ)", "Sheikhupura (شیخوپورہ)", "Shikarpur (شکارپور)",
            "Shorkot (شورکوٹ)", "Shujabad (شجاع آباد)", "Sialkot (سیالکوٹ)", "Sibi (سبی)",
            "Skardu (سکردو)", "Sohawa (سوہاوہ)", "Sudhanoti (سدھنوتی - آزاد کشمیر)", "Sujawal (سجاول)",
            "Sukkur (سکھر)", "Swabi (صوابی)", "Talagang (تلہ گنگ)", "Tando Adam (ٹنڈو آدم)",
            "Tando Allahyar (ٹنڈو الہ یار)", "Tando Muhammad Khan (ٹنڈو محمد خان)", "Tank (ٹانک)", "Taunsa Sharif (تونسہ شریف)",
            "Taxila (ٹیکسلا)", "Thatta (ٹھٹھہ)", "Toba Tek Singh (ٹوبہ ٹیک سنگھ)", "Turbat (تربت)",
            "Umerkot (عمرکوٹ)", "Upper Kohistan (اپر کوہستان)", "Vehari (وہاڑی)", "Wah Cantt (واہ کینٹ)",
            "Wazirabad (وزیرآباد)", "Waziristan North (شمالی وزیرستان)", "Waziristan South (جنوبی وزیرستان)", "Yazman (یزمان)",
            "Zhob (ژوب)", "Ziarat (زیارت)"
        ];

        // Default Initial Product (Single clean price: Rs. 699)
        const defaultProducts = [
            {
                id: 'uv-torch-365',
                title: '365nm USB Rechargeable UV Currency Detector Torch',
                price: 699,
                delivery: 0,
                badge: 'بیسٹ سیلر 🔥',
                description: 'اصلی 365nm UV لائٹ جو 1000 اور 5000 کے نوٹ کے خفیہ نشانات دن کی روشنی میں بھی صاف دکھائے۔ مضبوط ایلومینیم میٹل باڈی اور Type-C چارجنگ کے ساتھ۔',
                image: ''
            }
        ];

        // Seller Default Settings strictly using 03004174811
        const defaultSettings = {
            whatsapp: '03004174811',
            email: 'jilanimart@gmail.com',
            tagline: 'اعتماد اور معیار کا دوسرا نام',
            pin: '1234'
        };

        // App State
        let products = [];
        let settings = {};
        let orders = [];
        let messages = [];
        let selectedProductForOrder = null;
        let currentOrderQty = 1;
        let currentUploadedImageBase64 = '';

        // Load Data on Startup
        window.onload = function() {
            loadStoreData();
            applyContactDetailsToUI();
            renderStorefront();
            renderCityDropdownList(PAKISTAN_CITIES);
            renderCustomerChat();
            renderCustomerOrders();
            updateNavigationBadges();
        };

        function loadStoreData() {
            // Migrate older localStorage entries if present
            try {
                const oldProds = localStorage.getItem('jilani_mart_products_v3');
                const savedProds = localStorage.getItem(STORAGE_PRODUCTS_KEY) || oldProds;
                products = savedProds ? JSON.parse(savedProds) : [...defaultProducts];
                if (!Array.isArray(products) || products.length === 0) products = [...defaultProducts];
                saveProductsToStorage();
            } catch (e) {
                products = [...defaultProducts];
            }

            try {
                const oldSettingsRaw = localStorage.getItem('jilani_mart_settings_v3');
                const savedSettingsRaw = localStorage.getItem(STORAGE_SETTINGS_KEY) || oldSettingsRaw;
                const parsed = savedSettingsRaw ? JSON.parse(savedSettingsRaw) : {};
                settings = { ...defaultSettings, ...parsed };

                // Strictly replace any legacy placeholder phone numbers with 03004174811
                const digitsOnly = (settings.whatsapp || '').replace(/[^0-9]/g, '');
                if (!digitsOnly || digitsOnly.includes('1234567') || digitsOnly.length < 10) {
                    settings.whatsapp = '03004174811';
                }
                saveSettingsToStorage();
            } catch (e) {
                settings = { ...defaultSettings };
            }

            try {
                const oldOrders = localStorage.getItem('jilani_mart_orders_v3');
                const savedOrders = localStorage.getItem(STORAGE_ORDERS_KEY) || oldOrders;
                orders = savedOrders ? JSON.parse(savedOrders) : [];
                saveOrdersToStorage();
            } catch (e) {
                orders = [];
            }

            try {
                const oldMsgs = localStorage.getItem('jilani_mart_messages_v3');
                const savedMsgs = localStorage.getItem(STORAGE_MESSAGES_KEY) || oldMsgs;
                messages = savedMsgs ? JSON.parse(savedMsgs) : [
                    {
                        id: 'welcome-msg',
                        senderName: 'Jilani Mart Support',
                        senderPhone: '0300-4174811',
                        text: 'السلام علیکم! جیلانی مارٹ میں خوش آمدید۔ اگر آپ کو کسی پروڈکٹ یا ڈیلیوری کے بارے میں کچھ پوچھنا ہو تو یہاں میسج کریں یا براہِ راست واٹس ایپ (0300-4174811) پر رابطہ کریں۔',
                        reply: '',
                        time: 'آج',
                        isSystem: true
                    }
                ];
                saveMessagesToStorage();
            } catch (e) {
                messages = [];
            }
        }

        function saveProductsToStorage() { localStorage.setItem(STORAGE_PRODUCTS_KEY, JSON.stringify(products)); }
        function saveSettingsToStorage() { localStorage.setItem(STORAGE_SETTINGS_KEY, JSON.stringify(settings)); }
        function saveOrdersToStorage() { localStorage.setItem(STORAGE_ORDERS_KEY, JSON.stringify(orders)); }
        function saveMessagesToStorage() { localStorage.setItem(STORAGE_MESSAGES_KEY, JSON.stringify(messages)); }

        // Normalize phone into International WhatsApp Link (923004174811) & Local Display (0300-4174811)
        function getWhatsAppInfo(rawPhone) {
            let digits = (rawPhone || '03004174811').replace(/[^0-9]/g, '');
            let waIntl = '923004174811';
            let displayLocal = '0300-4174811';

            if (digits.startsWith('03') && digits.length === 11) {
                waIntl = '92' + digits.slice(1);
                displayLocal = `${digits.slice(0, 4)}-${digits.slice(4)}`;
            } else if (digits.startsWith('923') && digits.length === 12) {
                waIntl = digits;
                const local = '0' + digits.slice(2);
                displayLocal = `${local.slice(0, 4)}-${local.slice(4)}`;
            } else if (digits.length >= 10) {
                waIntl = digits;
                displayLocal = digits;
            }
            return { waIntl, displayLocal, waUrl: `https://wa.me/${waIntl}` };
        }

        function applyContactDetailsToUI() {
            document.getElementById('headerTagline').textContent = settings.tagline;
            const { displayLocal, waUrl } = getWhatsAppInfo(settings.whatsapp);

            document.getElementById('headerWhatsappBtn').href = waUrl;
            document.getElementById('headerWhatsappLabel').textContent = displayLocal;
            document.getElementById('bannerWhatsappLink').href = waUrl;
            document.getElementById('bannerWhatsappLink').textContent = displayLocal;
            document.getElementById('footerWhatsappDisplay').textContent = displayLocal;
            document.getElementById('msgPageWhatsappDisplay').textContent = displayLocal;
            document.getElementById('msgPageWhatsappBtn').href = waUrl;
            document.getElementById('modalWaBtnNumber').textContent = displayLocal;
            document.getElementById('receiptWaText').textContent = displayLocal;
            document.getElementById('receiptWaBtnNum').textContent = displayLocal;
        }

        function copySellerPhone() {
            const { displayLocal } = getWhatsAppInfo(settings.whatsapp);
            const cleanNum = displayLocal.replace('-', '');
            const tempInput = document.createElement('input');
            tempInput.value = cleanNum;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast(`نمبر کاپی ہو گیا: ${cleanNum}`);
        }

        // Update Notification Badges on Bottom Bar & Admin
        function updateNavigationBadges() {
            const pendingOrdersCount = orders.filter(o => o.status === 'Pending').length;
            const unrepliedMsgsCount = messages.filter(m => !m.isSystem && !m.reply).length;

            const orderBadge = document.getElementById('navOrderBadge');
            if (orders.length > 0) {
                orderBadge.textContent = orders.length;
                orderBadge.classList.remove('hidden');
            } else {
                orderBadge.classList.add('hidden');
            }

            const msgBadge = document.getElementById('navMsgBadge');
            const totalUserMsgs = messages.filter(m => !m.isSystem).length;
            if (totalUserMsgs > 0) {
                msgBadge.textContent = totalUserMsgs;
                msgBadge.classList.remove('hidden');
            } else {
                msgBadge.classList.add('hidden');
            }

            const sellerAlertBadge = document.getElementById('navSellerAlertBadge');
            const totalAlerts = pendingOrdersCount + unrepliedMsgsCount;
            if (totalAlerts > 0) {
                sellerAlertBadge.textContent = totalAlerts;
                sellerAlertBadge.classList.remove('hidden');
            } else {
                sellerAlertBadge.classList.add('hidden');
            }

            document.getElementById('adminOrderCount').textContent = orders.length;
            document.getElementById('adminMsgCount').textContent = totalUserMsgs;
        }

        // Switch Daraz-Style Bottom Navigation Views
        function switchMainView(viewName) {
            const views = {
                home: document.getElementById('viewHome'),
                messages: document.getElementById('viewMessages'),
                orders: document.getElementById('viewMyOrders')
            };
            const btns = {
                home: document.getElementById('navBtnHome'),
                messages: document.getElementById('navBtnMessages'),
                orders: document.getElementById('navBtnOrders')
            };

            Object.keys(views).forEach(key => {
                if (key === viewName) {
                    views[key].classList.remove('hidden');
                    btns[key].className = 'relative flex flex-col items-center justify-center gap-1 text-emerald-600 font-extrabold transition';
                } else {
                    views[key].classList.add('hidden');
                    btns[key].className = 'relative flex flex-col items-center justify-center gap-1 text-slate-500 hover:text-emerald-600 font-bold transition';
                }
            });

            document.getElementById('headerSearchWrapper').style.display = viewName === 'home' ? 'block' : 'none';
            if (viewName === 'messages') renderCustomerChat();
            if (viewName === 'orders') renderCustomerOrders();
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        // Default UV Torch Vector Graphic
        function getProductMediaHTML(product, isSmall = false) {
            if (product.image && product.image.trim() !== '') {
                return `<img src="${product.image}" alt="${product.title}" onerror="this.style.display='none'" class="w-full h-full object-cover">`;
            }
            if (isSmall) {
                return `<i class="fa-solid fa-flashlight text-xl text-purple-400"></i>`;
            }
            return `
                <div class="w-full h-full bg-gradient-to-br from-slate-900 via-slate-800 to-purple-950 flex flex-col items-center justify-center p-4">
                    <svg viewBox="0 0 260 140" class="w-44 h-28" xmlns="http://www.w3.org/2000/svg">
                        <polygon points="90,45 235,15 235,125 90,75" fill="url(#uvBeamCard)" opacity="0.8"/>
                        <defs>
                            <linearGradient id="uvBeamCard" x1="0%" y1="50%" x2="100%" y2="50%">
                                <stop offset="0%" stop-color="#a855f7" stop-opacity="0.9"/>
                                <stop offset="100%" stop-color="#7e22ce" stop-opacity="0.05"/>
                            </linearGradient>
                        </defs>
                        <rect x="155" y="30" width="85" height="80" rx="8" fill="#1e293b" stroke="#c084fc" stroke-width="1.5" stroke-dasharray="3 2"/>
                        <line x1="182" y1="32" x2="182" y2="108" stroke="#d8b4fe" stroke-width="3"/>
                        <text x="192" y="68" fill="#f3e8ff" font-size="11" font-weight="bold" font-family="Inter">Rs. 5000</text>
                        <text x="192" y="84" fill="#4ade80" font-size="9" font-weight="bold" font-family="Inter">✓ UV CHECK</text>
                        <rect x="16" y="46" width="62" height="26" rx="5" fill="#334155" stroke="#94a3b8" stroke-width="1.2"/>
                        <rect x="74" y="42" width="18" height="34" rx="3" fill="#475569" stroke="#cbd5e1" stroke-width="1.2"/>
                        <circle cx="47" cy="59" r="5" fill="#10b981"/>
                    </svg>
                    <span class="text-[11px] font-bold text-purple-300 tracking-wide">365nm UV + Type-C</span>
                </div>
            `;
        }

        // Render Storefront Grid
        function renderStorefront(filteredList = null) {
            const list = filteredList || products;
            const grid = document.getElementById('storeProductsGrid');
            const emptyState = document.getElementById('emptySearchState');
            document.getElementById('productCountLabel').textContent = `کل دستیاب پروڈکٹس: ${list.length}`;

            if (list.length === 0) {
                grid.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            grid.innerHTML = list.map(prod => `
                <div class="bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs hover:shadow-lg transition flex flex-col justify-between group">
                    <div>
                        <div class="relative h-48 bg-slate-100 overflow-hidden">
                            ${getProductMediaHTML(prod, false)}
                            ${prod.badge ? `
                                <span class="absolute top-3 left-3 bg-emerald-600 text-white text-[11px] font-extrabold px-2.5 py-1 rounded-lg shadow">
                                    ${prod.badge}
                                </span>
                            ` : ''}
                            <span class="absolute bottom-2.5 right-2.5 bg-slate-900/80 backdrop-blur-xs text-white text-[10px] font-bold px-2 py-0.5 rounded-md">
                                ${Number(prod.delivery) === 0 ? 'فری ڈیلیوری (Free Delivery)' : `ڈیلیوری: Rs. ${prod.delivery}`}
                            </span>
                        </div>

                        <div class="p-4 space-y-2">
                            <h4 class="font-extrabold text-slate-900 text-base leading-snug group-hover:text-emerald-700 transition">
                                ${prod.title}
                            </h4>
                            <p class="text-xs text-slate-600 line-clamp-2 urdu-text">
                                ${prod.description}
                            </p>
                        </div>
                    </div>

                    <div class="px-4 pb-4 pt-2 border-t border-slate-100 mt-auto">
                        <div class="flex items-center justify-between mb-3">
                            <div>
                                <span class="text-[11px] text-slate-400 block">قیمت (Single Price)</span>
                                <span class="text-2xl font-extrabold text-emerald-700">Rs. ${Number(prod.price).toLocaleString()}</span>
                            </div>
                            <span class="text-[11px] font-bold text-slate-600 bg-slate-100 px-2.5 py-1 rounded-lg">
                                COD دستیاب
                            </span>
                        </div>

                        <button onclick="openOrderModal('${prod.id}')" class="w-full py-3 rounded-xl bg-emerald-600 hover:bg-emerald-700 active:scale-98 text-white font-extrabold text-sm shadow-sm transition flex items-center justify-center gap-2">
                            <i class="fa-solid fa-bag-shopping"></i>
                            <span>آرڈر کریں (Order Now)</span>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function filterProducts() {
            const query = document.getElementById('searchInput').value.trim().toLowerCase();
            if (!query) {
                renderStorefront();
                return;
            }
            const filtered = products.filter(p =>
                p.title.toLowerCase().includes(query) ||
                p.description.toLowerCase().includes(query) ||
                (p.badge && p.badge.toLowerCase().includes(query))
            );
            renderStorefront(filtered);
        }

        // ==========================================
        // SEARCHABLE ALL-PAKISTAN CITIES DROPDOWN
        // ==========================================
        function renderCityDropdownList(cityArray) {
            const container = document.getElementById('cityDropdownList');
            if (cityArray.length === 0) {
                container.innerHTML = `<div class="px-4 py-3 text-xs text-slate-500 text-center">کوئی شہر نہیں ملا — آپ خود اپنا شہر لکھ سکتے ہیں</div>`;
                return;
            }
            container.innerHTML = cityArray.map(city => `
                <button type="button" onclick="selectPakistanCity('${city.replace(/'/g, "\\'")}')" class="w-full text-left px-4 py-2.5 text-xs sm:text-sm hover:bg-emerald-50 text-slate-800 font-medium flex items-center justify-between transition">
                    <span>${city}</span>
                    <i class="fa-solid fa-location-dot text-emerald-600 text-xs"></i>
                </button>
            `).join('');
        }

        function openCityDropdown() {
            filterCityDropdown();
            document.getElementById('cityDropdownList').classList.remove('hidden');
        }

        function filterCityDropdown() {
            const val = document.getElementById('citySearchInput').value.trim().toLowerCase();
            const matches = val
                ? PAKISTAN_CITIES.filter(c => c.toLowerCase().includes(val))
                : PAKISTAN_CITIES;
            renderCityDropdownList(matches);
            document.getElementById('cityDropdownList').classList.remove('hidden');
        }

        function selectPakistanCity(cityName) {
            document.getElementById('citySearchInput').value = cityName;
            document.getElementById('cityDropdownList').classList.add('hidden');
        }

        document.addEventListener('click', function(e) {
            const input = document.getElementById('citySearchInput');
            const list = document.getElementById('cityDropdownList');
            if (input && list && !input.contains(e.target) && !list.contains(e.target)) {
                list.classList.add('hidden');
            }
        });

        // ==========================================
        // CUSTOMER ORDER MODAL & DUAL SUBMISSION
        // ==========================================
        function openOrderModal(productId) {
            const prod = products.find(p => p.id === productId);
            if (!prod) return;

            selectedProductForOrder = prod;
            currentOrderQty = 1;

            document.getElementById('orderModalThumb').innerHTML = getProductMediaHTML(prod, true);
            document.getElementById('orderModalTitle').textContent = prod.title;
            document.getElementById('orderModalUnitPrice').textContent = `Rs. ${Number(prod.price).toLocaleString()} / پیس`;

            recalculateOrderModal();

            const modal = document.getElementById('orderModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeOrderModal() {
            const modal = document.getElementById('orderModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function updateOrderQty(delta) {
            if (!selectedProductForOrder) return;
            currentOrderQty = Math.max(1, currentOrderQty + delta);
            recalculateOrderModal();
        }

        function recalculateOrderModal() {
            if (!selectedProductForOrder) return;
            const unitPrice = Number(selectedProductForOrder.price);
            const delivery = Number(selectedProductForOrder.delivery || 0);
            const subtotal = unitPrice * currentOrderQty;
            const total = subtotal + delivery;

            document.getElementById('orderQtyDisplay').textContent = currentOrderQty;
            document.getElementById('billQtyLabel').textContent = currentOrderQty;
            document.getElementById('billSubtotal').textContent = `Rs. ${subtotal.toLocaleString()}`;
            document.getElementById('billDelivery').textContent = delivery === 0 ? 'FREE (مفت)' : `Rs. ${delivery.toLocaleString()}`;
            document.getElementById('billGrandTotal').textContent = `Rs. ${total.toLocaleString()}`;
        }

        function getOrderFormValues() {
            const name = document.getElementById('custName').value.trim();
            const phone = document.getElementById('custPhone').value.trim();
            const city = document.getElementById('citySearchInput').value.trim();
            const address = document.getElementById('custAddress').value.trim();
            return { name, phone, city, address };
        }

        // Option A: Direct Website Order
        function submitWebsiteOrder(event) {
            event.preventDefault();
            if (!selectedProductForOrder) return;

            const { name, phone, city, address } = getOrderFormValues();
            if (!name || !phone || !city || !address) {
                showToast('براہِ کرم نام، نمبر، شہر اور پتہ مکمل پُر کریں!');
                return;
            }

            const unitPrice = Number(selectedProductForOrder.price);
            const delivery = Number(selectedProductForOrder.delivery || 0);
            const subtotal = unitPrice * currentOrderQty;
            const total = subtotal + delivery;
            const orderId = 'JM-' + Math.floor(1000 + Math.random() * 9000);
            const createdAt = new Date().toLocaleString('en-PK', { dateStyle: 'medium', timeStyle: 'short' });

            const newOrder = {
                id: orderId,
                productTitle: selectedProductForOrder.title,
                qty: currentOrderQty,
                unitPrice,
                delivery,
                total,
                customerName: name,
                customerPhone: phone,
                city,
                address,
                status: 'Pending',
                createdAt
            };

            orders.unshift(newOrder);
            saveOrdersToStorage();
            updateNavigationBadges();
            renderCustomerOrders();

            const sellerEmail = settings.email || 'jilanimart@gmail.com';
            const emailSubject = `New Order ${orderId} - ${selectedProductForOrder.title} (${city})`;
            const emailBody =
                `New Order Received on Jilani Mart!\n\n` +
                `Order ID: ${orderId}\n` +
                `Product: ${selectedProductForOrder.title}\n` +
                `Quantity: ${currentOrderQty}\n` +
                `Total COD Amount: Rs. ${total.toLocaleString()}\n\n` +
                `Customer Name: ${name}\n` +
                `Phone: ${phone}\n` +
                `City: ${city}\n` +
                `Address: ${address}\n` +
                `Time: ${createdAt}`;

            const mailtoUrl = `mailto:${encodeURIComponent(sellerEmail)}?subject=${encodeURIComponent(emailSubject)}&body=${encodeURIComponent(emailBody)}`;

            const waText =
                `*نیا آرڈر - Jilani Mart (جیلانی مارٹ)* 🛍️\n` +
                `*Order ID:* ${orderId}\n` +
                `📦 آئٹم: ${selectedProductForOrder.title}\n` +
                `🔢 تعداد: ${currentOrderQty}\n` +
                `💰 *کل رقم (COD): Rs. ${total.toLocaleString()}*\n` +
                `👤 نام: ${name}\n` +
                `📞 فون: ${phone}\n` +
                `🏙️ شہر: ${city}\n` +
                `📍 پتہ: ${address}`;
            const { waIntl } = getWhatsAppInfo(settings.whatsapp);
            const waUrl = `https://wa.me/${waIntl}?text=${encodeURIComponent(waText)}`;

            document.getElementById('receiptOrderIdBadge').textContent = `Order ID: #${orderId}`;
            document.getElementById('receiptSummaryBox').innerHTML = `
                <p><strong>پروڈکٹ:</strong> ${selectedProductForOrder.title} (x${currentOrderQty})</p>
                <p><strong>کل رقم (COD):</strong> <span class="text-emerald-700 font-extrabold">Rs. ${total.toLocaleString()}</span></p>
                <p><strong>کسٹمر:</strong> ${name} (${phone})</p>
                <p><strong>شہر و پتہ:</strong> ${city} — ${address}</p>
            `;
            document.getElementById('receiptEmailBtn').href = mailtoUrl;
            document.getElementById('receiptWhatsappBtn').href = waUrl;

            closeOrderModal();
            const successModal = document.getElementById('orderSuccessModal');
            successModal.classList.remove('hidden');
            successModal.classList.add('flex');
        }

        function closeOrderSuccessModal() {
            const modal = document.getElementById('orderSuccessModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        // Option B: Direct WhatsApp Order Button inside Modal
        function submitWhatsAppOrder() {
            if (!selectedProductForOrder) return;
            const { name, phone, city, address } = getOrderFormValues();
            if (!name || !phone || !city || !address) {
                showToast('واٹس ایپ پر آرڈر بھیجنے کے لیے نام، نمبر، شہر اور پتہ لکھیں!');
                return;
            }

            const unitPrice = Number(selectedProductForOrder.price);
            const delivery = Number(selectedProductForOrder.delivery || 0);
            const total = (unitPrice * currentOrderQty) + delivery;
            const orderId = 'JM-' + Math.floor(1000 + Math.random() * 9000);

            orders.unshift({
                id: orderId,
                productTitle: selectedProductForOrder.title,
                qty: currentOrderQty,
                unitPrice,
                delivery,
                total,
                customerName: name,
                customerPhone: phone,
                city,
                address,
                status: 'Pending',
                createdAt: new Date().toLocaleString('en-PK', { dateStyle: 'medium', timeStyle: 'short' })
            });
            saveOrdersToStorage();
            updateNavigationBadges();

            const whatsappText =
                `*نیا آرڈر - Jilani Mart (جیلانی مارٹ)* 🛍️\n` +
                `*Order ID:* ${orderId}\n\n` +
                `📦 آئٹم: ${selectedProductForOrder.title}\n` +
                `🔢 تعداد (Qty): ${currentOrderQty}\n` +
                `💵 فی پیس قیمت: Rs. ${unitPrice.toLocaleString()}\n` +
                `🚚 ڈیلیوری: ${delivery === 0 ? 'FREE' : 'Rs. ' + delivery}\n` +
                `💰 *کل قابلِ ادا رقم (COD): Rs. ${total.toLocaleString()}*\n\n` +
                `👤 نام: ${name}\n` +
                `📞 فون: ${phone}\n` +
                `🏙️ شہر: ${city}\n` +
                `📍 مکمل پتہ: ${address}`;

            const { waIntl } = getWhatsAppInfo(settings.whatsapp);
            const waUrl = `https://wa.me/${waIntl}?text=${encodeURIComponent(whatsappText)}`;

            closeOrderModal();
            showToast('واٹس ایپ کھل رہا ہے...');
            window.open(waUrl, '_blank');
        }

        // ==========================================
        // CUSTOMER IN-APP CHAT & MY ORDERS RENDERING
        // ==========================================
        function sendCustomerMessage(event) {
            event.preventDefault();
            const senderName = document.getElementById('chatSenderName').value.trim();
            const senderPhone = document.getElementById('chatSenderPhone').value.trim();
            const text = document.getElementById('chatMessageInput').value.trim();

            if (!senderName || !senderPhone || !text) return;

            messages.push({
                id: 'msg-' + Date.now(),
                senderName,
                senderPhone,
                text,
                reply: '',
                time: new Date().toLocaleTimeString('en-PK', { hour: '2-digit', minute: '2-digit' }),
                isSystem: false
            });

            saveMessagesToStorage();
            document.getElementById('chatMessageInput').value = '';
            renderCustomerChat();
            updateNavigationBadges();
            showToast('آپ کا پیغام جیلانی مارٹ کو موصول ہو گیا ہے!');
        }

        function renderCustomerChat() {
            const feed = document.getElementById('customerChatFeed');
            if (!feed) return;

            feed.innerHTML = messages.map(m => {
                if (m.isSystem) {
                    return `
                        <div class="bg-white border border-slate-200 rounded-2xl p-3 text-xs text-slate-700 max-w-md shadow-2xs">
                            <p class="font-extrabold text-emerald-700 mb-0.5">${m.senderName}</p>
                            <p class="urdu-text">${m.text}</p>
                        </div>
                    `;
                }
                return `
                    <div class="space-y-2">
                        <div class="bg-emerald-600 text-white rounded-2xl rounded-tr-none p-3 text-xs max-w-md ml-auto shadow-xs">
                            <div class="flex items-center justify-between gap-2 text-[10px] text-emerald-100 mb-1">
                                <span class="font-bold">${m.senderName} (${m.senderPhone})</span>
                                <span>${m.time}</span>
                            </div>
                            <p>${m.text}</p>
                        </div>
                        ${m.reply ? `
                            <div class="bg-white border border-emerald-200 rounded-2xl rounded-tl-none p-3 text-xs text-slate-800 max-w-md shadow-2xs">
                                <p class="font-extrabold text-emerald-700 text-[11px] mb-0.5"><i class="fa-solid fa-reply mr-1"></i> Jilani Mart کا جواب:</p>
                                <p>${m.reply}</p>
                            </div>
                        ` : `
                            <p class="text-[10px] text-slate-400 text-right">سیلر کے جواب کا انتظار ہے...</p>
                        `}
                    </div>
                `;
            }).join('');

            feed.scrollTop = feed.scrollHeight;
        }

        function renderCustomerOrders() {
            const container = document.getElementById('customerOrdersList');
            if (!container) return;

            const filterVal = (document.getElementById('orderTrackSearchInput')?.value || '').trim().toLowerCase();
            const displayOrders = filterVal
                ? orders.filter(o =>
                    o.id.toLowerCase().includes(filterVal) ||
                    (o.customerPhone || '').toLowerCase().includes(filterVal) ||
                    (o.customerName || '').toLowerCase().includes(filterVal)
                )
                : orders;

            if (displayOrders.length === 0) {
                container.innerHTML = `
                    <div class="bg-white border border-slate-200 rounded-3xl p-10 text-center space-y-2">
                        <i class="fa-solid fa-box-open text-4xl text-slate-300"></i>
                        <p class="font-bold text-slate-700">کوئی آرڈر نہیں ملا</p>
                        <p class="text-xs text-slate-500">ہوم پیج پر جا کر اپنی پسند کی پروڈکٹ آرڈر کریں۔</p>
                    </div>
                `;
                return;
            }

            const statusColors = {
                'Pending': 'bg-amber-100 text-amber-800',
                'Confirmed': 'bg-blue-100 text-blue-800',
                'Dispatched': 'bg-purple-100 text-purple-800',
                'Delivered': 'bg-emerald-100 text-emerald-800'
            };

            container.innerHTML = displayOrders.map(o => `
                <div class="bg-white border border-slate-200 rounded-2xl p-4 shadow-2xs space-y-2">
                    <div class="flex items-center justify-between border-b border-slate-100 pb-2">
                        <span class="font-mono font-extrabold text-xs text-slate-900">#${o.id}</span>
                        <span class="text-[11px] font-extrabold px-2.5 py-0.5 rounded-full ${statusColors[o.status] || 'bg-slate-100 text-slate-700'}">
                            ${o.status}
                        </span>
                    </div>
                    <div class="flex justify-between items-start gap-2">
                        <div>
                            <h4 class="font-extrabold text-sm text-slate-900">${o.productTitle} (x${o.qty})</h4>
                            <p class="text-xs text-slate-500 mt-0.5">${o.city} — ${o.address}</p>
                            <p class="text-[11px] text-slate-400 mt-0.5">${o.createdAt}</p>
                        </div>
                        <span class="font-extrabold text-emerald-700 text-sm shrink-0">Rs. ${Number(o.total).toLocaleString()}</span>
                    </div>
                </div>
            `).join('');
        }

        // ==========================================
        // SELLER AUTH & ADMIN DASHBOARD LOGIC
        // ==========================================
        function openSellerAuth() {
            document.getElementById('pinInputField').value = '';
            const modal = document.getElementById('sellerPinModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
            setTimeout(() => document.getElementById('pinInputField').focus(), 100);
        }

        function closePinModal() {
            const modal = document.getElementById('sellerPinModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function verifySellerPin() {
            const entered = document.getElementById('pinInputField').value.trim();
            if (entered === settings.pin) {
                closePinModal();
                openSellerDashboard();
            } else {
                showToast('غلط پِن کوڈ! ڈیفالٹ کوڈ 1234 ہے');
            }
        }

        document.getElementById('pinInputField').addEventListener('keypress', function(e) {
            if (e.key === 'Enter') verifySellerPin();
        });

        function openSellerDashboard() {
            renderAdminOrdersInbox();
            renderAdminMessagesInbox();
            renderAdminProductList();
            document.getElementById('settingWhatsapp').value = settings.whatsapp;
            document.getElementById('settingEmail').value = settings.email || '';
            document.getElementById('settingTagline').value = settings.tagline;
            document.getElementById('settingPin').value = settings.pin;
            switchAdminTab('orders');

            const modal = document.getElementById('sellerDashboardModal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeSellerDashboard() {
            const modal = document.getElementById('sellerDashboardModal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function switchAdminTab(tabName) {
            const tabs = ['orders', 'messages', 'manage', 'add', 'settings'];
            tabs.forEach(t => {
                const cap = t.charAt(0).toUpperCase() + t.slice(1);
                const section = document.getElementById(`adminTab${cap}`);
                const btn = document.getElementById(`tabBtn${cap}`);
                if (t === tabName) {
                    section.classList.remove('hidden');
                    btn.className = 'px-3.5 py-2 rounded-xl text-xs font-extrabold bg-emerald-600 text-white shadow-xs transition whitespace-nowrap flex items-center gap-1.5';
                } else {
                    section.classList.add('hidden');
                    btn.className = 'px-3.5 py-2 rounded-xl text-xs font-extrabold bg-white text-slate-700 hover:bg-slate-200 transition whitespace-nowrap flex items-center gap-1.5';
                }
            });

            if (tabName === 'add' && !document.getElementById('editProductId').value) {
                resetProductForm();
            }
        }

        // Admin Tab 1: Render Received Orders Inbox
        function renderAdminOrdersInbox() {
            const container = document.getElementById('adminOrdersInboxList');
            if (orders.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-500 py-10 bg-slate-50 rounded-2xl">ابھی تک کوئی آرڈر موصول نہیں ہوا۔</p>`;
                return;
            }

            container.innerHTML = orders.map(o => {
                const cleanCustPhone = (o.customerPhone || '').replace(/[^0-9]/g, '');
                const waCustPhone = cleanCustPhone.startsWith('0') ? '92' + cleanCustPhone.slice(1) : cleanCustPhone;
                const confirmMsg = encodeURIComponent(`السلام علیکم ${o.customerName}! Jilani Mart (0300-4174811) سے آپ کا آرڈر #${o.id} (${o.productTitle} x${o.qty} - کل رقم Rs. ${o.total}) کنفرم کر لیا گیا ہے۔ شکریہ!`);

                return `
                    <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-3">
                        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-200 pb-2">
                            <div>
                                <span class="font-mono font-extrabold text-xs bg-slate-900 text-emerald-400 px-2.5 py-0.5 rounded-md">#${o.id}</span>
                                <span class="text-[11px] text-slate-500 ml-2">${o.createdAt}</span>
                            </div>
                            <select onchange="updateOrderStatus('${o.id}', this.value)" class="text-xs font-extrabold px-2.5 py-1 rounded-lg border border-slate-300 bg-white">
                                <option value="Pending" ${o.status === 'Pending' ? 'selected' : ''}>Pending (زیرِ التواء)</option>
                                <option value="Confirmed" ${o.status === 'Confirmed' ? 'selected' : ''}>Confirmed (تصدیق شدہ)</option>
                                <option value="Dispatched" ${o.status === 'Dispatched' ? 'selected' : ''}>Dispatched (روانہ کر دیا گیا)</option>
                                <option value="Delivered" ${o.status === 'Delivered' ? 'selected' : ''}>Delivered (پہنچ گیا)</option>
                            </select>
                        </div>

                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs">
                            <div>
                                <p class="font-extrabold text-slate-900 text-sm">${o.productTitle} (تعداد: ${o.qty})</p>
                                <p class="font-extrabold text-emerald-700 mt-0.5">کل رقم (COD): Rs. ${Number(o.total).toLocaleString()}</p>
                            </div>
                            <div class="bg-white p-2.5 rounded-xl border border-slate-200">
                                <p class="font-bold text-slate-900">👤 ${o.customerName} — 📞 ${o.customerPhone}</p>
                                <p class="text-slate-600 mt-0.5">🏙️ <strong>${o.city}</strong>: ${o.address}</p>
                            </div>
                        </div>

                        <div class="flex flex-wrap gap-2 pt-1">
                            <a href="https://wa.me/${waCustPhone}?text=${confirmMsg}" target="_blank" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs flex items-center gap-1.5">
                                <i class="fa-brands fa-whatsapp"></i>
                                <span>کسٹمر کو واٹس ایپ پر کنفرم کریں</span>
                            </a>
                            <button onclick="deleteOrderRecord('${o.id}')" class="px-3 py-2 rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-700 font-bold text-xs">
                                <i class="fa-solid fa-trash"></i> حذف
                            </button>
                        </div>
                    </div>
                `;
            }).join('');
        }

        function updateOrderStatus(orderId, newStatus) {
            const idx = orders.findIndex(o => o.id === orderId);
            if (idx !== -1) {
                orders[idx].status = newStatus;
                saveOrdersToStorage();
                renderCustomerOrders();
                updateNavigationBadges();
                showToast(`آرڈر #${orderId} کا اسٹیٹس "${newStatus}" کر دیا گیا`);
            }
        }

        function deleteOrderRecord(orderId) {
            orders = orders.filter(o => o.id !== orderId);
            saveOrdersToStorage();
            renderAdminOrdersInbox();
            renderCustomerOrders();
            updateNavigationBadges();
            showToast('آرڈر ریکارڈ حذف کر دیا گیا');
        }

        // Admin Tab 2: Customer Messages Inbox & Reply
        function renderAdminMessagesInbox() {
            const container = document.getElementById('adminMessagesInboxList');
            const userMsgs = messages.filter(m => !m.isSystem);
            if (userMsgs.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-500 py-10 bg-slate-50 rounded-2xl">ابھی تک کسی کسٹمر کا میسج نہیں آیا۔</p>`;
                return;
            }

            container.innerHTML = userMsgs.map(m => `
                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-4 space-y-2.5">
                    <div class="flex items-center justify-between text-xs">
                        <span class="font-extrabold text-slate-900">👤 ${m.senderName} (${m.senderPhone})</span>
                        <span class="text-slate-400">${m.time}</span>
                    </div>
                    <p class="text-xs sm:text-sm bg-white p-3 rounded-xl border border-slate-200 text-slate-800">${m.text}</p>
                    <div class="flex gap-2">
                        <input type="text" id="replyInput-${m.id}" value="${m.reply || ''}" placeholder="کسٹمر کو یہاں جواب لکھیں..." class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 focus:outline-none">
                        <button onclick="saveAdminReply('${m.id}')" class="px-4 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs shrink-0">
                            جواب بھیجیں
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function saveAdminReply(msgId) {
            const input = document.getElementById(`replyInput-${msgId}`);
            if (!input) return;
            const replyText = input.value.trim();
            const idx = messages.findIndex(m => m.id === msgId);
            if (idx !== -1) {
                messages[idx].reply = replyText;
                saveMessagesToStorage();
                renderCustomerChat();
                updateNavigationBadges();
                showToast('کسٹمر کو جواب بھیج دیا گیا!');
            }
        }

        // Admin Tab 3: Manage Products
        function renderAdminProductList() {
            const container = document.getElementById('adminProductList');
            if (products.length === 0) {
                container.innerHTML = `<p class="text-center text-xs text-slate-500 py-8">ابھی سٹور میں کوئی پروڈکٹ نہیں ہے۔ "نئی پروڈکٹ لگائیں" پر کلک کریں۔</p>`;
                return;
            }

            container.innerHTML = products.map(prod => `
                <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                    <div class="flex items-center gap-3 min-w-0">
                        <div class="w-12 h-12 rounded-xl bg-slate-800 text-emerald-400 flex items-center justify-center shrink-0 overflow-hidden">
                            ${getProductMediaHTML(prod, true)}
                        </div>
                        <div class="min-w-0">
                            <h5 class="font-extrabold text-slate-900 text-sm truncate">${prod.title}</h5>
                            <div class="flex flex-wrap items-center gap-2 mt-0.5 text-xs">
                                <span class="font-extrabold text-emerald-700">قیمت: Rs. ${Number(prod.price).toLocaleString()}</span>
                                <span class="text-slate-400">|</span>
                                <span class="text-slate-600">ڈیلیوری: ${Number(prod.delivery) === 0 ? 'مفت' : 'Rs. ' + prod.delivery}</span>
                            </div>
                        </div>
                    </div>

                    <div class="flex items-center gap-2 shrink-0">
                        <button onclick="startEditProduct('${prod.id}')" class="px-3.5 py-2 rounded-xl bg-amber-100 hover:bg-amber-200 text-amber-900 font-bold text-xs flex items-center gap-1.5">
                            <i class="fa-solid fa-pen-to-square"></i>
                            <span>قیمت / تفصیل بدلیں</span>
                        </button>
                        <button onclick="deleteProduct('${prod.id}')" class="px-3 py-2 rounded-xl bg-rose-100 hover:bg-rose-200 text-rose-700 font-bold text-xs" title="حذف کریں">
                            <i class="fa-solid fa-trash"></i>
                        </button>
                    </div>
                </div>
            `).join('');
        }

        function handleImageUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = function(e) {
                currentUploadedImageBase64 = e.target.result;
                document.getElementById('prodImageUrl').value = '';
                showImagePreview(currentUploadedImageBase64);
            };
            reader.readAsDataURL(file);
        }

        function previewImageUrlInput(url) {
            if (url && url.trim().startsWith('http')) {
                currentUploadedImageBase64 = '';
                showImagePreview(url.trim());
            } else if (!currentUploadedImageBase64) {
                hideImagePreview();
            }
        }

        function showImagePreview(src) {
            const wrapper = document.getElementById('imagePreviewWrapper');
            document.getElementById('prodImagePreview').src = src;
            wrapper.classList.remove('hidden');
            wrapper.classList.add('flex');
        }

        function hideImagePreview() {
            const wrapper = document.getElementById('imagePreviewWrapper');
            wrapper.classList.add('hidden');
            wrapper.classList.remove('flex');
        }

        function clearSelectedImage() {
            currentUploadedImageBase64 = '';
            document.getElementById('prodImageFile').value = '';
            document.getElementById('prodImageUrl').value = '';
            hideImagePreview();
        }

        function startEditProduct(productId) {
            const prod = products.find(p => p.id === productId);
            if (!prod) return;

            switchAdminTab('add');
            document.getElementById('productFormHeading').textContent = 'پروڈکٹ اور قیمت میں ترمیم کریں (Edit Product)';
            document.getElementById('saveProductBtn').innerHTML = '<i class="fa-solid fa-floppy-disk mr-1"></i> تبدیلیاں محفوظ کریں';

            document.getElementById('editProductId').value = prod.id;
            document.getElementById('prodTitle').value = prod.title;
            document.getElementById('prodPrice').value = prod.price;
            document.getElementById('prodDelivery').value = prod.delivery || 0;
            document.getElementById('prodBadge').value = prod.badge || '';
            document.getElementById('prodDesc').value = prod.description;

            if (prod.image) {
                if (prod.image.startsWith('data:')) {
                    currentUploadedImageBase64 = prod.image;
                    document.getElementById('prodImageUrl').value = '';
                } else {
