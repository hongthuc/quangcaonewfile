<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
    <title>Quảng Cáo New File | Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng - quangcaonewfile.com</title>
    <meta name="description" content="CÔNG TY TNHH MỘT THÀNH VIÊN NEW FILE - Chuyên thiết kế, in ấn và thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, đèn LED, mặt dựng Alu tại 465 Nguyễn Lương Bằng, P. Liên Chiểu, TP Đà Nẵng. Hotline: 0862.555.301.">

    <!-- Ảnh Thumbnail (Logo công ty) khi chia sẻ đường link website lên Zalo, Facebook -->
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://quangcaonewfile.com/">
    <meta property="og:site_name" content="Quảng Cáo New File">
    <meta property="og:title" content="CÔNG TY TNHH MTV NEW FILE - Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng">
    <meta property="og:description" content="Chuyên bảng hiệu chữ nổi Mica - Inox - Alu, hộp đèn hút nổi, LED ma trận, Neon Sign, mặt dựng Alu tại Đà Nẵng. Địa chỉ: 465 Nguyễn Lương Bằng, Liên Chiểu. Hotline: 0862.555.301.">
    <meta property="og:image" content="https://lh3.googleusercontent.com/d/1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5=w1200">
    <meta property="og:image:width" content="1200">
    <meta property="og:image:height" content="630">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5=w1200">
    <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5=w128">

    <!-- Fonts & Icons -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">

    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        brand: {
                            primary: '#0E3A67',
                            dark: '#082647',
                            accent: '#D92027',
                            accentHover: '#B8181F',
                            gold: '#F59E0B',
                            soft: '#F4F7FB'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* =========================================================
           CẤU HÌNH CHUNG & CHỐNG TRÀN VIỀN / LỆCH PHẢI
           ========================================================= */
        :root {
            --nf-primary: #0E3A67;
            --nf-primary-dark: #082647;
            --nf-accent: #D92027;
            --nf-gold: #F59E0B;
            --nf-border: #E5E7EB;
        }

        *, *::before, *::after {
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            max-width: 100%;
            overflow-x: hidden;
            margin: 0;
            padding: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            color: #1F2937;
            background-color: #FFFFFF;
            scroll-behavior: smooth;
        }

        /* Khung bao chuẩn: Mobile 100%, Máy tính rộng 98% màn hình, căn giữa tuyệt đối */
        .nf-container {
            width: 100%;
            max-width: 100%;
            margin-left: auto;
            margin-right: auto;
            padding-left: 10px;
            padding-right: 10px;
        }

        @media (min-width: 1024px) {
            .nf-container {
                width: 98%;
                max-width: 98%;
                padding-left: 12px;
                padding-right: 12px;
            }
        }

        /* =========================================================
           MENU HÀNG DƯỚI CHUẨN FLATSOME - KHÔNG XUỐNG DÒNG TÊN MỤC
           ========================================================= */
        .desktop-nav-list {
            display: flex;
            flex-wrap: wrap;
            align-items: center;
            justify-content: center;
            gap: 2px;
            list-style: none;
            margin: 0;
            padding: 0;
        }

        .desktop-nav-item {
            position: relative;
            flex-shrink: 0;
        }

        .desktop-nav-link {
            display: inline-flex;
            align-items: center;
            gap: 5px;
            white-space: nowrap;
            font-size: 12px;
            font-weight: 700;
            letter-spacing: 0.02em;
            text-transform: uppercase;
            color: #FFFFFF;
            padding: 11px 11px;
            transition: background-color 0.2s ease, color 0.2s ease;
            border-radius: 6px;
        }

        @media (min-width: 1280px) {
            .desktop-nav-link {
                font-size: 12.5px;
                padding: 11px 15px;
            }
        }

        .desktop-nav-link:hover,
        .desktop-nav-link.active {
            background-color: rgba(255, 255, 255, 0.14);
            color: #FDE047;
        }

        /* Dropdown menu chuẩn Flatsome */
        .desktop-dropdown {
            opacity: 0;
            visibility: hidden;
            transform: translateY(8px);
            transition: all 0.2s ease;
            pointer-events: none;
        }

        .desktop-nav-item:hover > .desktop-dropdown,
        .desktop-nav-item:focus-within > .desktop-dropdown {
            opacity: 1;
            visibility: visible;
            transform: translateY(0);
            pointer-events: auto;
        }

        /* =========================================================
           HERO BANNER SLIDER:
           - Máy tính: tỷ lệ 1920 x 1000 px
           - Điện thoại: tỷ lệ 300 x 250 px
           - Chữ nổi bật, cách xa viền, tuyệt đối không bị cắt chữ
           ========================================================= */
        .hero-slider-wrapper {
            position: relative;
            width: 100%;
            overflow: hidden;
            border-radius: 10px;
            background-color: #082647;
            aspect-ratio: 300 / 250;
        }

        @media (min-width: 768px) {
            .hero-slider-wrapper {
                aspect-ratio: 1920 / 1000;
                border-radius: 12px;
            }
        }

        .hero-slide {
            position: absolute;
            inset: 0;
            width: 100%;
            height: 100%;
            opacity: 0;
            visibility: hidden;
            transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
            z-index: 1;
        }

        .hero-slide.is-active {
            opacity: 1;
            visibility: visible;
            z-index: 2;
        }

        /* Vùng an toàn chữ trong banner - luôn cách xa 4 viền trên mọi thiết bị */
        .hero-safe-area {
            position: relative;
            z-index: 10;
            width: 100%;
            height: 100%;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 24px 36px 32px 36px;
        }

        @media (min-width: 768px) {
            .hero-safe-area {
                padding: 44px 76px 52px 76px;
            }
        }

        @media (min-width: 1280px) {
            .hero-safe-area {
                padding: 64px 110px 72px 110px;
            }
        }

        /* =========================================================
           TIÊU ĐỀ DANH MỤC & THẺ SẢN PHẨM CHUẨN FLATSOME
           ========================================================= */
        .flatsome-section-header {
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 12px;
            border-bottom: 2px solid #E5E7EB;
            margin-bottom: 16px;
            padding-bottom: 8px;
        }

        .flatsome-section-title {
            position: relative;
            font-size: 14px;
            font-weight: 800;
            text-transform: uppercase;
            color: var(--nf-primary);
            letter-spacing: 0.02em;
            line-height: 1.3;
        }

        @media (min-width: 768px) {
            .flatsome-section-title {
                font-size: 16px;
            }
        }

        .flatsome-section-title::after {
            content: '';
            position: absolute;
            left: 0;
            bottom: -10px;
            width: 64px;
            height: 2px;
            background-color: var(--nf-accent);
        }

        .flatsome-product-card {
            background: #FFFFFF;
            border: 1px solid #E5E7EB;
            border-radius: 8px;
            overflow: hidden;
            transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
            display: flex;
            flex-direction: column;
            height: 100%;
        }

        .flatsome-product-card:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 20px rgba(14, 58, 103, 0.1);
            border-color: #CBD5E1;
        }

        /* Nhãn % giảm giá góc trái bên trên chuẩn Flatsome */
        .flatsome-sale-badge {
            position: absolute;
            top: 8px;
            left: 8px;
            z-index: 10;
            width: 38px;
            height: 38px;
            border-radius: 9999px;
            background-color: var(--nf-accent);
            color: #FFFFFF;
            font-size: 11px;
            font-weight: 700;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 6px rgba(217, 32, 39, 0.35);
            line-height: 1;
        }

        /* Tên sản phẩm chữ nhỏ chuẩn Flatsome, hiển thị trọn vẹn không bị cắt/tràn */
        .flatsome-product-name {
            font-size: 12.5px;
            line-height: 1.4;
            font-weight: 500;
            color: #1F2937;
            word-break: break-word;
            overflow-wrap: anywhere;
        }

        @media (min-width: 640px) {
            .flatsome-product-name {
                font-size: 13.5px;
            }
        }

        .flatsome-product-card:hover .flatsome-product-name {
            color: var(--nf-primary);
        }

        /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
        @keyframes pulseRing {
            0% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(217, 32, 39, 0.55); }
            70% { transform: scale(1); box-shadow: 0 0 0 10px rgba(217, 32, 39, 0); }
            100% { transform: scale(0.95); box-shadow: 0 0 0 0 rgba(217, 32, 39, 0); }
        }

        .hotline-pulse {
            animation: pulseRing 2s infinite;
        }

        /* Thanh cuộn ngang mượt cho thanh danh mục nhanh trên di động */
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
    </style>
</head>
<body class="bg-white text-slate-800 antialiased">

    <!-- =========================================================
         HEADER 2 HÀNG CHUẨN FLATSOME:
         - Hàng trên: Logo gọn nhỏ, Tìm kiếm, Giỏ hàng (KHÔNG có nút Gọi ngay)
         - Hàng dưới: Danh mục website viết liền gọn gàng trên 1 hàng
         ========================================================= -->
    <header class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
        <!-- HÀNG TRÊN: LOGO + TÌM KIẾM + GIỎ HÀNG -->
        <div class="nf-container py-2.5 md:py-3">
            <div class="flex items-center justify-between gap-2 sm:gap-4">
                <!-- Nút mở menu trên điện thoại -->
                <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="lg:hidden inline-flex items-center justify-center w-9 h-9 rounded-lg border border-slate-200 text-brand-primary hover:bg-slate-50 flex-shrink-0">
                    <i class="fa-solid fa-bars text-base"></i>
                </button>

                <!-- Logo công ty chỉnh gọn nhỏ -->
                <a href="#trang-chu" class="flex items-center gap-2 flex-shrink-0 min-w-0">
                    <img
                        src="https://lh3.googleusercontent.com/d/1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5=w400"
                        data-drive-id="1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5"
                        alt="Logo Công ty TNHH MTV New File"
                        class="h-9 sm:h-10 md:h-11 w-auto max-w-[130px] sm:max-w-[165px] object-contain rounded"
                        onerror="handleDriveImgError(this, 'NEW FILE', 180, 60)"
                    >
                    <div class="hidden sm:flex flex-col leading-tight">
                        <span class="text-xs md:text-sm font-extrabold text-brand-primary tracking-tight">QUẢNG CÁO NEW FILE</span>
                        <span class="text-[10px] text-slate-500 font-medium">quangcaonewfile.com</span>
                    </div>
                </a>

                <!-- Ô tìm kiếm sản phẩm (giữa hàng trên) -->
                <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-4">
                    <div class="relative flex items-center w-full">
                        <input
                            id="headerSearchInput"
                            type="text"
                            placeholder="Tìm bảng hiệu, hộp đèn, chữ nổi..."
                            class="w-full h-9 md:h-10 pl-3 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary focus:bg-white transition"
                        >
                        <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 rounded-md bg-brand-primary text-white hover:bg-brand-dark flex items-center justify-center transition">
                            <i class="fa-solid fa-magnifying-glass text-xs"></i>
                        </button>
                    </div>
                </form>

                <!-- Nút Giỏ hàng chuẩn Flatsome -->
                <button id="cartOpenBtn" type="button" class="relative inline-flex items-center gap-2 px-2.5 sm:px-3.5 h-9 md:h-10 rounded-lg border border-slate-200 bg-slate-50 hover:border-brand-primary hover:bg-white text-brand-primary transition flex-shrink-0">
                    <i class="fa-solid fa-bag-shopping text-base"></i>
                    <span class="hidden md:inline text-xs font-bold uppercase">Giỏ hàng</span>
                    <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold rounded-full bg-brand-accent text-white">0</span>
                </button>
            </div>
        </div>

        <!-- HÀNG DƯỚI: THANH DANH MỤC TRÊN MÁY TÍNH (CHỮ NHỎ GỌN, VIẾT LIỀN TRÊN 1 HÀNG) -->
        <nav class="hidden lg:block bg-brand-primary w-full border-t border-brand-dark/20" aria-label="Danh mục chính">
            <div class="nf-container">
                <ul class="desktop-nav-list">
                    <li class="desktop-nav-item">
                        <a href="#trang-chu" class="desktop-nav-link active">TRANG CHỦ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#gioi-thieu" class="desktop-nav-link">GIỚI THIỆU</a>
                    </li>
                    <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
                    <li class="desktop-nav-item">
                        <a href="#dich-vu" class="desktop-nav-link">
                            <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="desktop-dropdown absolute left-1/2 -translate-x-1/2 top-full pt-1 w-[820px] max-w-[94vw] z-50">
                            <div class="bg-white rounded-xl shadow-xl border border-slate-200 p-5 grid grid-cols-3 gap-5 text-left">
                                <div>
                                    <a href="#cat-chu-noi" class="block text-xs font-extrabold uppercase text-brand-primary pb-1.5 mb-2 border-b border-slate-200 hover:text-brand-accent">Bảng hiệu chữ nổi</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-accent block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-accent block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-accent block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                                        <li><a href="#cat-chu-noi" class="hover:text-brand-accent block">Chữ nổi Alu</a></li>
                                    </ul>
                                    <a href="#cat-den-led" class="block text-xs font-extrabold uppercase text-brand-primary pb-1.5 mt-4 mb-2 border-b border-slate-200 hover:text-brand-accent">Bảng hiệu đèn LED & Điện tử</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-den-led" class="hover:text-brand-accent block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                                        <li><a href="#cat-den-led" class="hover:text-brand-accent block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                                        <li><a href="#cat-den-led" class="hover:text-brand-accent block">Màn hình LED quảng cáo</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-hop-den" class="block text-xs font-extrabold uppercase text-brand-primary pb-1.5 mb-2 border-b border-slate-200 hover:text-brand-accent">Bảng hiệu hộp đèn</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-hop-den" class="hover:text-brand-accent block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-accent block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-accent block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                                        <li><a href="#cat-hop-den" class="hover:text-brand-accent block">Hộp đèn LED vẫy</a></li>
                                    </ul>
                                    <a href="#cat-mat-dung" class="block text-xs font-extrabold uppercase text-brand-primary pb-1.5 mt-4 mb-2 border-b border-slate-200 hover:text-brand-accent">Mặt dựng & Trang trí nội ngoại thất</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-accent block">Ốp mặt dựng Alu (Aluminium)</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-accent block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                                        <li><a href="#cat-mat-dung" class="hover:text-brand-accent block">Tranh dán tường, decal kính văn phòng</a></li>
                                    </ul>
                                </div>
                                <div>
                                    <a href="#cat-nganh-nghe" class="block text-xs font-extrabold uppercase text-brand-primary pb-1.5 mb-2 border-b border-slate-200 hover:text-brand-accent">Dịch vụ theo ngành nghề</a>
                                    <ul class="space-y-1.5 text-xs text-slate-600">
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Shop thời trang / Showroom</a></li>
                                        <li><a href="#cat-nganh-nghe" class="hover:text-brand-accent block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                                    </ul>
                                </div>
                            </div>
                        </div>
                    </li>
                    <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
                    <li class="desktop-nav-item">
                        <a href="#du-an" class="desktop-nav-link">
                            <span>DỰ ÁN ĐÃ LÀM</span>
                            <i class="fa-solid fa-chevron-down text-[10px]"></i>
                        </a>
                        <div class="desktop-dropdown absolute left-0 top-full pt-1 w-64 z-50">
                            <div class="bg-white rounded-xl shadow-xl border border-slate-200 py-2 text-left">
                                <a href="#du-an" class="block px-4 py-2 text-xs font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-accent">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                                <a href="#du-an" class="block px-4 py-2 text-xs font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-accent">Hộp đèn / LED vẫy</a>
                                <a href="#du-an" class="block px-4 py-2 text-xs font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-accent">Backdrop lễ tân / Văn phòng</a>
                                <a href="#du-an" class="block px-4 py-2 text-xs font-medium text-slate-700 hover:bg-slate-50 hover:text-brand-accent">Chữ nổi nghệ thuật / Neon Sign</a>
                            </div>
                        </div>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#bang-gia" class="desktop-nav-link">BẢNG GIÁ</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#tin-tuc" class="desktop-nav-link">TIN TỨC</a>
                    </li>
                    <li class="desktop-nav-item">
                        <a href="#lien-he" class="desktop-nav-link">LIÊN HỆ</a>
                    </li>
                </ul>
            </div>
        </nav>

        <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (GỌN ĐẸP, CUỘN MƯỢT KHÔNG TRÀN TRANG) -->
        <div class="lg:hidden bg-brand-primary w-full border-t border-brand-dark/20">
            <div class="nf-container">
                <div class="flex items-center gap-1 overflow-x-auto no-scrollbar py-1.5">
                    <a href="#trang-chu" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Trang chủ</a>
                    <a href="#cat-chu-noi" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Chữ nổi</a>
                    <a href="#cat-hop-den" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Hộp đèn</a>
                    <a href="#cat-den-led" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Đèn LED</a>
                    <a href="#cat-mat-dung" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Mặt dựng</a>
                    <a href="#cat-nganh-nghe" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Ngành nghề</a>
                    <a href="#du-an" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Dự án</a>
                    <a href="#bang-gia" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Bảng giá</a>
                    <a href="#tin-tuc" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Tin tức</a>
                    <a href="#lien-he" class="whitespace-nowrap px-2.5 py-1 text-[11px] font-bold uppercase text-white rounded hover:bg-white/15">Liên hệ</a>
                </div>
            </div>
        </div>
    </header>

    <!-- =========================================================
         MENU DRAWER DI ĐỘNG (ĐẦY ĐỦ DANH MỤC CẤP 1 & CẤP 2)
         ========================================================= -->
    <div id="mobileMenuOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden opacity-0 transition-opacity duration-200">
        <div id="mobileMenuPanel" class="w-[84%] max-w-xs h-full bg-white shadow-2xl flex flex-col -translate-x-full transition-transform duration-200">
            <div class="flex items-center justify-between px-4 py-3 border-b border-slate-200 bg-brand-primary text-white">
                <span class="text-xs font-extrabold uppercase tracking-wide">Danh mục New File</span>
                <button id="mobileMenuClose" type="button" aria-label="Đóng menu" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div class="flex-1 overflow-y-auto p-3 space-y-1 text-sm">
                <a href="#trang-chu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-bold text-slate-800 hover:bg-slate-100">TRANG CHỦ</a>
                <a href="#gioi-thieu" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-bold text-slate-800 hover:bg-slate-100">GIỚI THIỆU</a>

                <!-- Nhóm Dịch vụ / Loại bảng hiệu -->
                <div class="border border-slate-100 rounded-lg overflow-hidden">
                    <button type="button" onclick="toggleMobileSub('sub-dichvu')" class="w-full flex items-center justify-between px-3 py-2.5 font-bold text-slate-800 bg-slate-50">
                        <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
                        <i class="fa-solid fa-chevron-down text-xs text-slate-500"></i>
                    </button>
                    <div id="sub-dichvu" class="px-3 py-2 space-y-1.5 bg-white text-xs text-slate-600">
                        <a href="#cat-chu-noi" class="mobile-nav-link block py-1 font-semibold text-brand-primary">• Bảng hiệu chữ nổi</a>
                        <a href="#cat-hop-den" class="mobile-nav-link block py-1 font-semibold text-brand-primary">• Bảng hiệu hộp đèn</a>
                        <a href="#cat-den-led" class="mobile-nav-link block py-1 font-semibold text-brand-primary">• Bảng hiệu đèn LED & Điện tử</a>
                        <a href="#cat-mat-dung" class="mobile-nav-link block py-1 font-semibold text-brand-primary">• Mặt dựng & Trang trí nội ngoại thất</a>
                        <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1 font-semibold text-brand-primary">• Dịch vụ theo ngành nghề</a>
                    </div>
                </div>

                <!-- Nhóm Dự án đã làm -->
                <div class="border border-slate-100 rounded-lg overflow-hidden">
                    <button type="button" onclick="toggleMobileSub('sub-duan')" class="w-full flex items-center justify-between px-3 py-2.5 font-bold text-slate-800 bg-slate-50">
                        <span>DỰ ÁN ĐÃ LÀM</span>
                        <i class="fa-solid fa-chevron-down text-xs text-slate-500"></i>
                    </button>
                    <div id="sub-duan" class="px-3 py-2 space-y-1.5 bg-white text-xs text-slate-600 hidden">
                        <a href="#du-an" class="mobile-nav-link block py-1">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
                        <a href="#du-an" class="mobile-nav-link block py-1">• Hộp đèn / LED vẫy</a>
                        <a href="#du-an" class="mobile-nav-link block py-1">• Backdrop lễ tân / Văn phòng</a>
                        <a href="#du-an" class="mobile-nav-link block py-1">• Chữ nổi nghệ thuật / Neon Sign</a>
                    </div>
                </div>

                <a href="#bang-gia" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-bold text-slate-800 hover:bg-slate-100">BẢNG GIÁ</a>
                <a href="#tin-tuc" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-bold text-slate-800 hover:bg-slate-100">TIN TỨC</a>
                <a href="#lien-he" class="mobile-nav-link block px-3 py-2.5 rounded-lg font-bold text-slate-800 hover:bg-slate-100">LIÊN HỆ</a>
            </div>
            <div class="p-3 border-t border-slate-200 bg-slate-50 text-xs text-slate-600">
                <p class="font-bold text-brand-primary">CÔNG TY TNHH MTV NEW FILE</p>
                <p class="mt-0.5">465 Nguyễn Lương Bằng, P. Liên Chiểu, Đà Nẵng</p>
                <p class="mt-0.5 font-semibold text-brand-accent">Hotline: 0862.555.301</p>
            </div>
        </div>
    </div>

    <!-- =========================================================
         NỘI DUNG CHÍNH TRANG CHỦ
         ========================================================= -->
    <main id="trang-chu" class="w-full">

        <!-- 1. BANNER TỰ TRƯỢT 2 ẢNH (3 GIÂY) - MÁY TÍNH 1920x1000 / ĐIỆN THOẠI 300x250 -->
        <section class="nf-container pt-3 pb-5 md:pt-4 md:pb-7">
            <div id="heroSlider" class="hero-slider-wrapper shadow-md">

                <!-- SLIDE 1 -->
                <div class="hero-slide is-active" data-slide="0">
                    <!-- Ảnh nền công trình thực tế với lớp phủ tương phản sâu -->
                    <img
                        src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut=w1600"
                        data-drive-id="1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                        alt="Thi công bảng hiệu chữ nổi quảng cáo New File"
                        class="absolute inset-0 w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'QUANG CAO NEW FILE', 1920, 1000)"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#061D38]/95 via-[#0B2D54]/85 to-[#0B2D54]/45"></div>

                    <!-- Nội dung chữ nằm hoàn toàn trong vùng an toàn, cách xa 4 viền banner -->
                    <div class="hero-safe-area">
                        <div class="w-full md:w-3/5 text-white space-y-2 sm:space-y-3 md:space-y-4">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                                CÔNG TY TNHH MỘT THÀNH VIÊN NEW FILE
                            </p>
                            <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow">
                                THIẾT KẾ & THI CÔNG BẢNG HIỆU CHỮ NỔI ĐÀ NẴNG
                            </h1>
                            <p class="text-[11px] sm:text-sm md:text-base text-slate-100 leading-relaxed max-w-xl">
                                Gia công trực tiếp tại xưởng: Chữ nổi Mica, Inox 304, Mặt dựng Alu bền đẹp, sáng nổi bật ngày đêm.
                            </p>
                            <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition">
                                    <span>Nhận báo giá ngay</span>
                                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                </a>
                                <a href="#dich-vu" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                    <span>Xem sản phẩm</span>
                                </a>
                            </div>
                        </div>

                        <!-- Khung ảnh minh họa bên phải (chỉ hiện trên máy tính/tablet để không chật màn hình 300x250) -->
                        <div class="hidden md:flex w-2/5 justify-end items-center pl-6">
                            <div class="w-full max-w-sm rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-white/10 backdrop-blur-sm p-2">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy=w800"
                                    data-drive-id="1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                                    alt="Chữ nổi inox vàng đồng 304"
                                    class="w-full aspect-[4/3] object-cover rounded-lg"
                                    onerror="handleDriveImgError(this, 'CHU NOI INOX 304', 600, 450)"
                                >
                            </div>
                        </div>
                    </div>
                </div>

                <!-- SLIDE 2 -->
                <div class="hero-slide" data-slide="1">
                    <img
                        src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z=w1600"
                        data-drive-id="1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                        alt="Hộp đèn LED vẫy và đèn Neon Sign nghệ thuật"
                        class="absolute inset-0 w-full h-full object-cover object-center"
                        onerror="handleDriveImgError(this, 'HOP DEN LED - NEON SIGN', 1920, 1000)"
                    >
                    <div class="absolute inset-0 bg-gradient-to-r from-[#2B0A0D]/95 via-[#0B2D54]/85 to-[#082647]/45"></div>

                    <div class="hero-safe-area">
                        <div class="w-full md:w-3/5 text-white space-y-2 sm:space-y-3 md:space-y-4">
                            <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                                QUANGCAONEWFILE.COM • 465 NGUYỄN LƯƠNG BẰNG
                            </p>
                            <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl font-extrabold leading-tight drop-shadow">
                                HỘP ĐÈN HÚT NỔI, LED MA TRẬN & NEON SIGN
                            </h2>
                            <p class="text-[11px] sm:text-sm md:text-base text-slate-100 leading-relaxed max-w-xl">
                                Thu hút khách hàng cho Spa, Quán Cafe, Shop thời trang, Showroom & Văn phòng với chi phí tối ưu.
                            </p>
                            <div class="pt-1 md:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                                <a href="#bang-gia" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-6 md:py-3 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition">
                                    <span>Xem bảng giá</span>
                                    <i class="fa-solid fa-arrow-right text-[10px]"></i>
                                </a>
                                <a href="#du-an" class="inline-flex items-center gap-1.5 px-3.5 py-2 md:px-5 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs md:text-sm font-semibold transition">
                                    <span>Dự án đã làm</span>
                                </a>
                            </div>
                        </div>

                        <div class="hidden md:flex w-2/5 justify-end items-center pl-6">
                            <div class="w-full max-w-sm rounded-xl overflow-hidden border-2 border-white/30 shadow-2xl bg-white/10 backdrop-blur-sm p-2">
                                <img
                                    src="https://lh3.googleusercontent.com/d/1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk=w800"
                                    data-drive-id="1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk"
                                    alt="Hộp đèn hút nổi mica chữ nhật"
                                    class="w-full aspect-[4/3] object-cover rounded-lg"
                                    onerror="handleDriveImgError(this, 'HOP DEN HUT NOI', 600, 450)"
                                >
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Nút điều hướng slider đặt sát mép ngoài, không che chữ -->
                <button id="prevSlideBtn" type="button" aria-label="Slide trước" class="absolute left-2 md:left-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
                </button>
                <button id="nextSlideBtn" type="button" aria-label="Slide tiếp theo" class="absolute right-2 md:right-3 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-black/60 text-white flex items-center justify-center transition">
                    <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
                </button>

                <!-- Chấm tròn chỉ báo 2 banner -->
                <div class="absolute bottom-2.5 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
                    <button type="button" class="hero-dot w-6 h-2 rounded-full bg-white transition-all" data-index="0" aria-label="Banner 1"></button>
                    <button type="button" class="hero-dot w-2 h-2 rounded-full bg-white/50 transition-all" data-index="1" aria-label="Banner 2"></button>
                </div>
            </div>
        </section>

        <!-- KẾT QUẢ TÌM KIẾM (CHỈ HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) -->
        <section id="searchResultsSection" class="nf-container pb-6 hidden">
            <div class="flatsome-section-header">
                <h2 id="searchResultsTitle" class="flatsome-section-title">Kết quả tìm kiếm</h2>
                <button id="clearSearchBtn" type="button" class="text-xs font-semibold text-brand-accent hover:underline">Xóa tìm kiếm</button>
            </div>
            <div id="searchResultsGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
        </section>

        <!-- =========================================================
             2. DỊCH VỤ / LOẠI BẢNG HIỆU (5 DANH MỤC CHUẨN FLATSOME)
             - Chia 2 cột trên điện thoại, 4 cột trên máy tính
             - Tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn/thiếu chữ
             - % giảm giá ở góc trái bên trên + giá gốc gạch ngang & giá sale
             ========================================================= -->
        <div id="dich-vu" class="nf-container space-y-8 md:space-y-10 pb-10">

            <!-- Danh mục 1: Bảng hiệu chữ nổi -->
            <section id="cat-chu-noi" class="scroll-mt-32">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Bảng hiệu chữ nổi</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap">Tư vấn ngay <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-chu-noi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- Danh mục 2: Bảng hiệu hộp đèn -->
            <section id="cat-hop-den" class="scroll-mt-32">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Bảng hiệu hộp đèn</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap">Tư vấn ngay <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-hop-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- Danh mục 3: Bảng hiệu đèn LED & Điện tử -->
            <section id="cat-den-led" class="scroll-mt-32">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Bảng hiệu đèn LED & Điện tử</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap">Tư vấn ngay <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-den-led" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- Danh mục 4: Mặt dựng & Trang trí nội ngoại thất -->
            <section id="cat-mat-dung" class="scroll-mt-32">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Mặt dựng & Trang trí nội ngoại thất</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap">Tư vấn ngay <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-mat-dung" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

            <!-- Danh mục 5: Dịch vụ theo ngành nghề -->
            <section id="cat-nganh-nghe" class="scroll-mt-32">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Dịch vụ theo ngành nghề</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-slate-500 hover:text-brand-primary whitespace-nowrap">Tư vấn ngay <i class="fa-solid fa-angle-right"></i></a>
                </div>
                <div id="grid-nganh-nghe" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </section>

        </div>

        <!-- =========================================================
             3. DỰ ÁN ĐÃ LÀM (4 CÔNG TRÌNH TIÊU BIỂU)
             ========================================================= -->
        <section id="du-an" class="bg-brand-soft py-8 md:py-10 border-y border-slate-200 scroll-mt-28">
            <div class="nf-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Dự án đã làm</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">Đặt thi công tương tự</a>
                </div>
                <div id="grid-du-an" class="grid grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
            </div>
        </section>

        <!-- =========================================================
             4. GIỚI THIỆU CÔNG TY TNHH MỘT THÀNH VIÊN NEW FILE
             ========================================================= -->
        <section id="gioi-thieu" class="py-8 md:py-10 scroll-mt-28">
            <div class="nf-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Giới thiệu Công ty TNHH MTV New File</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center bg-white border border-slate-200 rounded-xl p-4 sm:p-6">
                    <div class="lg:col-span-5">
                        <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50">
                            <img
                                src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc=w900"
                                data-drive-id="1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                                alt="Công trình thi công bởi Quảng Cáo New File Đà Nẵng"
                                class="w-full aspect-[4/3] object-cover"
                                onerror="handleDriveImgError(this, 'QUANG CAO NEW FILE', 800, 600)"
                            >
                        </div>
                    </div>
                    <div class="lg:col-span-7 space-y-3 text-sm text-slate-600 leading-relaxed">
                        <h3 class="text-base sm:text-lg font-extrabold text-brand-primary">
                            CÔNG TY TNHH MỘT THÀNH VIÊN NEW FILE (quangcaonewfile.com)
                        </h3>
                        <p>
                            Với nhiều năm kinh nghiệm trong lĩnh vực <strong>in ấn quảng cáo và thi công bảng hiệu</strong> tại Đà Nẵng, <strong>Quảng Cáo New File</strong> là đối tác tin cậy của hàng trăm cửa hàng, spa, quán cafe, showroom và doanh nghiệp khu vực Liên Chiểu cũng như toàn thành phố.
                        </p>
                        <p>
                            Chúng tôi trực tiếp tư vấn, khảo sát đo đạc, thiết kế 2D/3D, gia công chữ nổi Mica, Inox 304, hộp đèn hút nổi, LED ma trận, Neon Sign, ốp mặt dựng Alu và cắt khắc CNC laser ngay tại xưởng, đảm bảo tiến độ nhanh, thẩm mỹ sắc nét và chi phí hợp lý.
                        </p>
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-2 text-xs">
                            <div class="p-3 rounded-lg bg-brand-soft border border-slate-200">
                                <p class="font-bold text-brand-primary"><i class="fa-solid fa-building mr-1.5 text-brand-accent"></i>Mã số thuế</p>
                                <p class="mt-0.5 text-slate-700 font-medium">0402210550</p>
                            </div>
                            <div class="p-3 rounded-lg bg-brand-soft border border-slate-200">
                                <p class="font-bold text-brand-primary"><i class="fa-solid fa-location-dot mr-1.5 text-brand-accent"></i>Địa chỉ xưởng & văn phòng</p>
                                <p class="mt-0.5 text-slate-700 font-medium">465 Nguyễn Lương Bằng, P. Liên Chiểu, TP Đà Nẵng</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             5. BẢNG GIÁ THAM KHẢO THI CÔNG BẢNG HIỆU
             ========================================================= -->
        <section id="bang-gia" class="bg-brand-soft py-8 md:py-10 border-y border-slate-200 scroll-mt-28">
            <div class="nf-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Bảng giá thi công bảng hiệu tham khảo</h2>
                    <a href="#form-bao-gia" class="text-xs font-semibold text-brand-accent hover:underline whitespace-nowrap">Báo giá chi tiết</a>
                </div>
                <div class="bg-white rounded-xl border border-slate-200 overflow-x-auto">
                    <table class="w-full text-left border-collapse text-xs sm:text-sm">
                        <thead>
                            <tr class="bg-brand-primary text-white">
                                <th class="py-3 px-3 sm:px-4 font-bold">Hạng mục thi công</th>
                                <th class="py-3 px-3 sm:px-4 font-bold">Quy cách vật tư tiêu chuẩn</th>
                                <th class="py-3 px-3 sm:px-4 font-bold whitespace-nowrap">Đơn vị</th>
                                <th class="py-3 px-3 sm:px-4 font-bold whitespace-nowrap">Giá ưu đãi</th>
                                <th class="py-3 px-3 sm:px-4 font-bold text-right">Đăng ký</th>
                            </tr>
                        </thead>
                        <tbody class="divide-y divide-slate-200">
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Mica viền Inox vàng gương</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Mặt Mica Đài Loan 3mm, viền Inox 304, LED sáng mặt</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">2.650.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-right"><button type="button" onclick="selectQuoteService('Chữ nổi mica vàng, viền inox vàng gương')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Chữ nổi Inox vàng đồng 304</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Inox 304 chống gỉ, cắt laser sắc nét, uốn nổi 3-5cm</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">3.200.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-right"><button type="button" onclick="selectQuoteService('Chữ nổi inox vàng đồng 304')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Ốp mặt dựng tấm Alu (Aluminium)</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Khung sắt hộp mạ kẽm, tấm Alu Alcorest ngoài trời 3mm</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">m²</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">580.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-right"><button type="button" onclick="selectQuoteService('Thi công tấm Alu')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn hút nổi Mica 40cmx60cm</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Khung nhôm định hình, 2 mặt hút nổi, LED siêu sáng</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Bộ</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">950.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-right"><button type="button" onclick="selectQuoteService('Hộp đèn hút nổi mica chữ nhật 40cmx60cm')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Hộp đèn in bạt Hiflex / Hộp đèn LED vẫy</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Khung sắt kẽm, in bạt xuyên sáng hoặc LED ruồi 2 mặt</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">m² / Bộ</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">490.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-right"><button type="button" onclick="selectQuoteService('Hộp đèn in bạt Hiflex')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button></td>
                            </tr>
                            <tr class="hover:bg-slate-50">
                                <td class="py-3 px-3 sm:px-4 font-semibold text-slate-800">Biển LED ma trận / Đèn Neon Sign LED</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">Module P10 ngoài trời hoặc dây Neon Flex 12V tiết kiệm điện</td>
                                <td class="py-3 px-3 sm:px-4 text-slate-600">m² / Bộ</td>
                                <td class="py-3 px-3 sm:px-4 font-bold text-brand-accent whitespace-nowrap">1.450.000₫</td>
                                <td class="py-3 px-3 sm:px-4 text-right"><button type="button" onclick="selectQuoteService('Biển LED ma trận / Neon Sign LED')" class="px-2.5 py-1 rounded bg-brand-primary text-white text-xs font-semibold hover:bg-brand-dark whitespace-nowrap">Báo giá</button></td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                <p class="mt-2.5 text-xs text-slate-500">* Đơn giá trên mang tính chất tham khảo và có thể thay đổi theo kích thước thực tế, vị trí lắp đặt và yêu cầu thiết kế riêng.</p>
            </div>
        </section>

        <!-- =========================================================
             6. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ
             ========================================================= -->
        <section id="tin-tuc" class="py-8 md:py-10 scroll-mt-28">
            <div class="nf-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Tin tức & Kiến thức làm bảng hiệu</h2>
                </div>
                <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
            </div>
        </section>

        <!-- =========================================================
             7. FORM YÊU CẦU VÀ BÁO GIÁ TRANG CHỦ
             ========================================================= -->
        <section id="form-bao-gia" class="bg-brand-soft py-8 md:py-10 border-t border-slate-200 scroll-mt-28">
            <div class="nf-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Gửi yêu cầu & Nhận báo giá miễn phí</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
                    <!-- Cột thông tin liên hệ nhanh -->
                    <div class="lg:col-span-5 bg-brand-primary text-white rounded-xl p-5 sm:p-6 flex flex-col justify-between space-y-5">
                        <div class="space-y-3">
                            <h3 class="text-lg font-extrabold">Tư vấn & Khảo sát tận nơi tại Đà Nẵng</h3>
                            <p class="text-xs sm:text-sm text-slate-200 leading-relaxed">
                                Để lại thông tin nhu cầu thi công bảng hiệu, hộp đèn hoặc trang trí nội ngoại thất. Kỹ thuật viên của <strong>Quảng Cáo New File</strong> sẽ liên hệ tư vấn vật liệu phù hợp và gửi báo giá chi tiết trong vòng 15 phút.
                            </p>
                        </div>
                        <div class="space-y-3 text-xs sm:text-sm border-t border-white/15 pt-4">
                            <div class="flex items-start gap-3">
                                <i class="fa-solid fa-location-dot text-amber-300 mt-1"></i>
                                <span>465 Nguyễn Lương Bằng, Phường Liên Chiểu, TP Đà Nẵng</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <i class="fa-solid fa-phone text-amber-300"></i>
                                <a href="tel:0862555301" class="font-bold hover:underline">Hotline / Zalo: 0862.555.301</a>
                            </div>
                            <div class="flex items-center gap-3">
                                <i class="fa-solid fa-globe text-amber-300"></i>
                                <span>Website: quangcaonewfile.com</span>
                            </div>
                            <div class="flex items-center gap-3">
                                <i class="fa-solid fa-clock text-amber-300"></i>
                                <span>Giờ làm việc: 07:30 - 17:30 (Thứ 2 - Thứ 7)</span>
                            </div>
                        </div>
                    </div>

                    <!-- Cột Form yêu cầu báo giá -->
                    <div class="lg:col-span-7 bg-white rounded-xl border border-slate-200 p-5 sm:p-6">
                        <form id="quoteForm" class="space-y-3.5">
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qName" class="block text-xs font-bold text-slate-700 mb-1">Họ và tên *</label>
                                    <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                                <div>
                                    <label for="qPhone" class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                                    <input id="qPhone" type="tel" required placeholder="VD: 0862.555.301" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                                <div>
                                    <label for="qService" class="block text-xs font-bold text-slate-700 mb-1">Loại bảng hiệu / Dịch vụ quan tâm</label>
                                    <select id="qService" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                                        <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                                        <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                                        <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                                        <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường 3D</option>
                                        <option value="Bảng hiệu trọn gói theo ngành nghề (Spa, Cafe, Shop, Công ty)">Bảng hiệu trọn gói theo ngành nghề (Spa, Cafe, Shop, Công ty)</option>
                                    </select>
                                </div>
                                <div>
                                    <label for="qSize" class="block text-xs font-bold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                                    <input id="qSize" type="text" placeholder="VD: Ngang 4m x Cao 1.2m" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary">
                                </div>
                            </div>
                            <div>
                                <label for="qNote" class="block text-xs font-bold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                                <textarea id="qNote" rows="3" placeholder="Mô tả nội dung bảng hiệu, địa chỉ lắp đặt hoặc yêu cầu thêm..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
                            </div>
                            <div class="flex flex-wrap items-center justify-between gap-3 pt-1">
                                <button type="submit" class="w-full sm:w-auto px-6 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold shadow transition">
                                    <i class="fa-solid fa-paper-plane mr-1.5"></i>Gửi yêu cầu báo giá
                                </button>
                                <span class="text-xs text-slate-500">Hoặc gọi trực tiếp: <a href="tel:0862555301" class="font-bold text-brand-primary">0862.555.301</a></span>
                            </div>
                            <!-- Hộp thông báo sau khi gửi form -->
                            <div id="quoteFormMessage" class="hidden p-3 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
                        </form>
                    </div>
                </div>
            </div>
        </section>

        <!-- =========================================================
             8. FANPAGE FACEBOOK & BẢN ĐỒ GOOGLE MAP RA NGOÀI TRANG CHỦ
             ========================================================= -->
        <section id="lien-he" class="py-8 md:py-10 bg-white scroll-mt-28">
            <div class="nf-container">
                <div class="flatsome-section-header">
                    <h2 class="flatsome-section-title">Kết nối Fanpage & Bản đồ đường đi</h2>
                </div>
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">

                    <!-- Cột 1: Fanpage Facebook chính thức -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2">
                                <i class="fa-brands fa-facebook text-[#1877F2] text-lg"></i>
                                <span class="text-xs sm:text-sm font-bold text-slate-800">Fanpage Quảng Cáo New File</span>
                            </div>
                            <a href="https://www.facebook.com/profile.php?id=100064261262979" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-[#1877F2] hover:underline">Mở Facebook <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i></a>
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <!-- Khung nhúng Fanpage Facebook chuẩn -->
                            <div class="w-full overflow-hidden rounded-lg border border-slate-200 bg-slate-50 flex justify-center">
                                <iframe
                                    title="Fanpage Công ty TNHH MTV New File"
                                    src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D100064261262979&tabs=timeline&width=500&height=310&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                                    class="w-full max-w-[500px] h-[310px] border-0 overflow-hidden"
                                    scrolling="no"
                                    frameborder="0"
                                    allowfullscreen="true"
                                    allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                                ></iframe>
                            </div>
                            <!-- Thẻ truy cập nhanh Fanpage (hiển thị ổn định kể cả khi trình duyệt chặn cookie bên thứ 3) -->
                            <div class="flex flex-wrap items-center justify-between gap-3 p-3 rounded-lg bg-brand-soft border border-slate-200">
                                <div class="flex items-center gap-3 min-w-0">
                                    <img
                                        src="https://lh3.googleusercontent.com/d/1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5=w200"
                                        data-drive-id="1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5"
                                        alt="Avatar Fanpage New File"
                                        class="w-11 h-11 rounded-full object-contain bg-white border border-slate-200 p-0.5 flex-shrink-0"
                                        onerror="handleDriveImgError(this, 'NF', 64, 64)"
                                    >
                                    <div class="min-w-0">
                                        <p class="text-xs sm:text-sm font-bold text-slate-800 truncate">Quảng Cáo New File - Đà Nẵng</p>
                                        <p class="text-[11px] text-slate-500">Cập nhật mẫu bảng hiệu thực tế mỗi ngày</p>
                                    </div>
                                </div>
                                <a href="https://www.facebook.com/profile.php?id=100064261262979" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-lg bg-[#1877F2] hover:bg-[#1565C0] text-white text-xs font-bold transition">
                                    <i class="fa-brands fa-facebook-f"></i>
                                    <span>Theo dõi Fanpage</span>
                                </a>
                            </div>
                        </div>
                    </div>

                    <!-- Cột 2: Bản đồ Google Map 465 Nguyễn Lương Bằng, P. Liên Chiểu, TP Đà Nẵng -->
                    <div class="bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
                        <div class="px-4 py-3 bg-slate-50 border-b border-slate-200 flex items-center justify-between gap-2">
                            <div class="flex items-center gap-2 min-w-0">
                                <i class="fa-solid fa-map-location-dot text-brand-accent text-lg flex-shrink-0"></i>
                                <span class="text-xs sm:text-sm font-bold text-slate-800 truncate">465 Nguyễn Lương Bằng, P. Liên Chiểu, Đà Nẵng</span>
                            </div>
                            <a href="https://www.google.com/maps/search/?api=1&query=465+Nguy%E1%BB%85n+L%C6%B0%C6%A1ng+B%E1%BA%B1ng,+Li%C3%AAn+Chi%E1%BB%83u,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand-primary hover:underline flex-shrink-0">Chỉ đường <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i></a>
                        </div>
                        <div class="p-4 flex-1 flex flex-col justify-between gap-4">
                            <div class="w-full h-[310px] rounded-lg overflow-hidden border border-slate-200 bg-slate-100">
                                <iframe
                                    title="Bản đồ Google Map Công ty TNHH MTV New File - 465 Nguyễn Lương Bằng, Liên Chiểu, Đà Nẵng"
                                    src="https://maps.google.com/maps?q=465+Nguy%E1%BB%85n+L%C6%B0%C6%A1ng+B%E1%BA%B1ng,+Li%C3%AAn+Chi%E1%BB%83u,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                                    class="w-full h-full border-0"
                                    loading="lazy"
                                    referrerpolicy="no-referrer-when-downgrade"
                                ></iframe>
                            </div>
                            <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-lg bg-brand-soft border border-slate-200 text-xs">
                                <span class="text-slate-700 font-medium"><i class="fa-solid fa-location-dot text-brand-accent mr-1.5"></i>465 Nguyễn Lương Bằng, Phường Liên Chiểu, TP Đà Nẵng</span>
                                <a href="tel:0862555301" class="font-bold text-brand-primary hover:text-brand-accent"><i class="fa-solid fa-phone mr-1"></i>0862.555.301</a>
                            </div>
                        </div>
                    </div>

                </div>
            </div>
        </section>

    </main>

    <!-- =========================================================
         FOOTER CHUẨN FLATSOME
         ========================================================= -->
    <footer class="bg-brand-dark text-slate-200 pt-10 pb-6 border-t-4 border-brand-accent w-full">
        <div class="nf-container">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/15 text-xs sm:text-sm">
                <!-- Cột 1: Thông tin công ty -->
                <div class="space-y-3">
                    <div class="inline-flex items-center gap-2 bg-white px-2.5 py-1.5 rounded-lg">
                        <img
                            src="https://lh3.googleusercontent.com/d/1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5=w300"
                            data-drive-id="1Q4PG3DDkheB1kwIe5eu63D7PxywDRQS5"
                            alt="Logo New File"
                            class="h-8 w-auto object-contain"
                            onerror="handleDriveImgError(this, 'NEW FILE', 120, 40)"
                        >
                    </div>
                    <h3 class="text-sm font-extrabold text-white uppercase">CÔNG TY TNHH MỘT THÀNH VIÊN NEW FILE</h3>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Mã số thuế: 0402210550<br>
                        Địa chỉ: 465 Nguyễn Lương Bằng, Phường Liên Chiểu, TP Đà Nẵng<br>
                        Hotline / Zalo: <a href="tel:0862555301" class="text-amber-300 font-bold">0862.555.301</a><br>
                        Website: quangcaonewfile.com
                    </p>
                </div>

                <!-- Cột 2: Dịch vụ chính -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-white border-b border-white/20 pb-2">Loại bảng hiệu</h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><a href="#cat-chu-noi" class="hover:text-amber-300 transition">Bảng hiệu chữ nổi Mica - Inox - Alu</a></li>
                        <li><a href="#cat-hop-den" class="hover:text-amber-300 transition">Bảng hiệu hộp đèn Hiflex - Hút nổi</a></li>
                        <li><a href="#cat-den-led" class="hover:text-amber-300 transition">Bảng hiệu đèn LED ma trận - Neon Sign</a></li>
                        <li><a href="#cat-mat-dung" class="hover:text-amber-300 transition">Ốp mặt dựng Alu - Vách ngăn CNC</a></li>
                        <li><a href="#cat-nganh-nghe" class="hover:text-amber-300 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
                    </ul>
                </div>

                <!-- Cột 3: Danh mục nhanh -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-white border-b border-white/20 pb-2">Danh mục website</h4>
                    <ul class="space-y-1.5 text-xs text-slate-300">
                        <li><a href="#trang-chu" class="hover:text-amber-300 transition">Trang chủ</a></li>
                        <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">Giới thiệu công ty</a></li>
                        <li><a href="#du-an" class="hover:text-amber-300 transition">Dự án đã làm</a></li>
                        <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá thi công</a></li>
                        <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức & Kiến thức</a></li>
                    </ul>
                </div>

                <!-- Cột 4: Kết nối & Hỗ trợ -->
                <div class="space-y-2.5">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-white border-b border-white/20 pb-2">Hỗ trợ khách hàng</h4>
                    <p class="text-xs text-slate-300 leading-relaxed">
                        Khảo sát đo đạc tận nơi, lên phương án thiết kế và báo giá nhanh chóng tại TP Đà Nẵng.
                    </p>
                    <div class="flex items-center gap-2 pt-1">
                        <a href="https://zalo.me/0862555301" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-[#0068FF] hover:opacity-90 text-white text-xs font-bold">Zalo</a>
                        <a href="https://www.facebook.com/profile.php?id=100064261262979" target="_blank" rel="noopener noreferrer" class="px-3 py-1.5 rounded-lg bg-[#1877F2] hover:opacity-90 text-white text-xs font-bold">Facebook</a>
                        <a href="tel:0862555301" class="px-3 py-1.5 rounded-lg bg-brand-accent hover:opacity-90 text-white text-xs font-bold">0862.555.301</a>
                    </div>
                </div>
            </div>

            <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400">
                <p>© 2026 <strong>quangcaonewfile.com</strong> - CÔNG TY TNHH MỘT THÀNH VIÊN NEW FILE.</p>
                <p>Thiết kế chuẩn Flatsome • Tối ưu UX Builder</p>
            </div>
        </div>
    </footer>

    <!-- =========================================================
         CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
         (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI, KHÔNG TRÀN VIỀN)
         ========================================================= -->
    <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
        <!-- Nút Zalo -->
        <a href="https://zalo.me/0862555301" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo 0862.555.301" class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full shadow-lg p-1.5 sm:pr-3.5 transition">
            <span class="w-9 h-9 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center flex-shrink-0">Zalo</span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Chat Zalo</span>
        </a>

        <!-- Nút Facebook -->
        <a href="https://www.facebook.com/profile.php?id=100064261262979" target="_blank" rel="noopener noreferrer" aria-label="Fanpage Facebook New File" class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg p-1.5 sm:pr-3.5 transition">
            <span class="w-9 h-9 rounded-full bg-white text-[#1877F2] text-base flex items-center justify-center flex-shrink-0">
                <i class="fa-brands fa-facebook-f"></i>
            </span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
        </a>

        <!-- Nút Hotline -->
        <a href="tel:0862555301" aria-label="Gọi Hotline 0862.555.301" class="hotline-pulse flex items-center gap-2 bg-brand-accent hover:bg-brand-accentHover text-white rounded-full shadow-lg p-1.5 sm:pr-3.5 transition">
            <span class="w-9 h-9 rounded-full bg-white text-brand-accent text-base flex items-center justify-center flex-shrink-0">
                <i class="fa-solid fa-phone-volume"></i>
            </span>
            <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">0862.555.301</span>
        </a>
    </div>

    <!-- =========================================================
         DRAWER GIỎ HÀNG FLATSOME
         ========================================================= -->
    <div id="cartOverlay" class="fixed inset-0 bg-slate-900/60 z-50 hidden">
        <div class="w-full max-w-sm h-full bg-white ml-auto shadow-2xl flex flex-col">
            <div class="px-4 py-3.5 border-b border-slate-200 bg-brand-primary text-white flex items-center justify-between">
                <h3 class="text-sm font-bold uppercase">Giỏ hàng / Danh sách báo giá</h3>
                <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-lg hover:bg-white/15 flex items-center justify-center">
                    <i class="fa-solid fa-xmark text-lg"></i>
                </button>
            </div>
            <div id="cartItemsList" class="flex-1 overflow-y-auto p-4 space-y-3"></div>
            <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
                <div class="flex items-center justify-between text-sm">
                    <span class="font-semibold text-slate-600">Tạm tính:</span>
                    <span id="cartTotalText" class="font-extrabold text-brand-accent text-base">0₫</span>
                </div>
                <button id="cartCheckoutBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-sm font-bold transition">
                    Gửi yêu cầu báo giá các mục này
                </button>
            </div>
        </div>
    </div>

    <!-- =========================================================
         MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT
         ========================================================= -->
    <div id="detailModal" class="fixed inset-0 bg-slate-900/65 z-50 hidden items-center justify-center p-3 sm:p-5">
        <div class="bg-white rounded-xl shadow-2xl w-full max-w-2xl max-h-[90vh] overflow-y-auto relative">
            <button id="detailModalClose" type="button" aria-label="Đóng cửa sổ" class="sticky top-2 float-right mr-2 mt-2 z-20 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailModalBody" class="p-4 sm:p-6"></div>
        </div>
    </div>

    <!-- TOAST THÔNG BÁO NHẸ (KHÔNG DÙNG ALERT) -->
    <div id="toastBox" class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden bg-slate-900 text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-lg shadow-xl max-w-[92vw] text-center"></div>

    <!-- =========================================================
         JAVASCRIPT: DỮ LIỆU SẢN PHẨM, DỰ ÁN, TIN TỨC, SLIDER, GIỎ HÀNG
         ========================================================= -->
    <script>
        /**
         * Xử lý fallback ảnh Google Drive:
         * 1. Mặc định tải qua lh3.googleusercontent.com/d/{ID}=w800
         * 2. Nếu lỗi lần 1 -> thử qua drive.google.com/thumbnail?id={ID}&sz=w800
         * 3. Nếu lỗi lần 2 -> dùng ảnh placeholder rõ nét
         */
        function handleDriveImgError(imgEl, label, w = 600, h = 600) {
            const driveId = imgEl.getAttribute('data-drive-id');
            const retryStep = parseInt(imgEl.getAttribute('data-retry') || '0', 10);

            if (driveId && retryStep === 0) {
                imgEl.setAttribute('data-retry', '1');
                imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w' + Math.max(w, 800);
                return;
            }
            imgEl.onerror = null;
            const safeText = encodeURIComponent(label || 'Quang Cao New File');
            imgEl.src = 'https://placehold.co/' + w + 'x' + h + '/f1f5f9/0e3a67?text=' + safeText;
        }

        function getDriveUrl(id, width = 800) {
            return 'https://lh3.googleusercontent.com/d/' + id + '=w' + width;
        }

        function formatVND(number) {
            return number.toLocaleString('vi-VN') + '₫';
        }

        /* =========================================================
           DANH SÁCH SẢN PHẨM CHÍNH XÁC THEO DANH MỤC & ẢNH DRIVE
           ========================================================= */
        const PRODUCTS = [
            // 1. Bảng hiệu chữ nổi
            {
                id: 'sp-01',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Mica (có đèn / không đèn)',
                name: 'Chữ nổi mica vàng, viền inox vàng gương',
                driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
                regularPrice: 3100000,
                salePrice: 2650000,
                unit: '/m²',
                desc: 'Chữ nổi mặt Mica vàng Đài Loan xuyên sáng kết hợp viền Inox vàng gương 304 sang trọng, gắn đèn LED module siêu sáng tiết kiệm điện, độ bền ngoài trời cao.'
            },
            {
                id: 'sp-02',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
                name: 'Chữ nổi inox vàng đồng 304',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                regularPrice: 3800000,
                salePrice: 3200000,
                unit: '/m²',
                desc: 'Gia công từ tấm Inox 304 cao cấp chống oxy hóa, bề mặt vàng đồng đẳng cấp, phù hợp bảng hiệu công ty, showroom, khách sạn và mặt tiền thương hiệu lớn.'
            },
            {
                id: 'sp-03',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Tôn sơn tĩnh điện',
                name: 'Chữ Tôn Sơn Tĩnh Điện',
                driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
                regularPrice: 1850000,
                salePrice: 1550000,
                unit: '/m²',
                desc: 'Chữ nổi tôn mạ kẽm uốn nổi cứng cáp, phủ sơn tĩnh điện bền màu theo mã màu thương hiệu, thích hợp cho bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng.'
            },
            {
                id: 'sp-04',
                category: 'chu-noi',
                categoryLabel: 'Bảng hiệu chữ nổi',
                subType: 'Chữ nổi Alu',
                name: 'Chữ nổi Alu',
                driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
                regularPrice: 1450000,
                salePrice: 1190000,
                unit: '/m²',
                desc: 'Chữ nổi cắt CNC từ tấm Aluminium trọng lượng nhẹ, chịu nắng mưa tốt, đa dạng màu sắc và mức chi phí tiết kiệm cho cửa hàng kinh doanh.'
            },

            // 2. Bảng hiệu hộp đèn
            {
                id: 'sp-05',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn bạt Hiflex / bạt 3M',
                name: 'Hộp đèn in bạt Hiflex',
                driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
                regularPrice: 650000,
                salePrice: 520000,
                unit: '/m²',
                desc: 'Khung sắt hộp mạ kẽm chắc chắn, căng bạt Hiflex xuyên sáng in mực ngoài trời sắc nét, kết hợp hệ thống đèn LED tuýp chiếu sáng đều bên trong.'
            },
            {
                id: 'sp-06',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
                name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                regularPrice: 1200000,
                salePrice: 950000,
                unit: '/bộ',
                desc: 'Hộp đèn Mica hút nổi 2 mặt kích thước 40x60cm, khung nhôm định hình sơn tĩnh điện, in UV hoặc dán decal 3M sắc nét, chiếu sáng cực đẹp về đêm.'
            },
            {
                id: 'sp-07',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn siêu mỏng (tranh điện)',
                name: 'Hộp đèn siêu mỏng',
                driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
                regularPrice: 1650000,
                salePrice: 1350000,
                unit: '/bộ',
                desc: 'Tranh điện hộp đèn siêu mỏng khung nhôm nắp bật hoặc nắp hít nam châm, dễ dàng thay thế phim backlit, ánh sáng mịn đẹp cho menu quán, spa, showroom.'
            },
            {
                id: 'sp-08',
                category: 'hop-den',
                categoryLabel: 'Bảng hiệu hộp đèn',
                subType: 'Hộp đèn LED vẫy',
                name: 'Hộp Đèn LED Vẫy',
                driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
                regularPrice: 1950000,
                salePrice: 1590000,
                unit: '/bộ',
                desc: 'Biển LED vẫy 2 mặt chạy hiệu ứng nhấp nháy nổi bật, thu hút người đi đường từ hai chiều, tiết kiệm điện năng và chống nước tốt ngoài trời.'
            },

            // 3. Bảng hiệu đèn LED & Điện tử
            {
                id: 'sp-09',
                category: 'den-led',
                categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
                subType: 'Bảng hiệu LED ma trận (chạy chữ)',
                name: 'Biển LED ma trận',
                driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
                regularPrice: 6800000,
                salePrice: 5600000,
                unit: '/m²',
                desc: 'Biển LED ma trận chạy chữ P10 (1 màu, 3 màu hoặc full color), dễ dàng thay đổi nội dung khuyến mãi trực tiếp qua điện thoại WiFi.'
            },
            {
                id: 'sp-10',
                category: 'den-led',
                categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
                subType: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
                name: 'Thi công đèn Neon Sign LED',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                regularPrice: 1800000,
                salePrice: 1450000,
                unit: '/bộ',
                desc: 'Uốn chữ và logo nghệ thuật bằng dây LED Neon Flex silicon 12V an toàn, không tỏa nhiệt, gắn nền Mica trong suốt cực kỳ bắt mắt cho quán cafe, bar, shop.'
            },
            {
                id: 'sp-11',
                category: 'den-led',
                categoryLabel: 'Bảng hiệu đèn LED & Điện tử',
                subType: 'Màn hình LED quảng cáo',
                name: 'Màn hình LED quảng cáo',
                driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
                regularPrice: 16500000,
                salePrice: 13900000,
                unit: '/m²',
                desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sắc nét, độ sáng mạnh hiển thị rõ cả ban ngày.'
            },

            // 4. Mặt dựng & Trang trí nội ngoại thất
            {
                id: 'sp-12',
                category: 'mat-dung',
                categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
                subType: 'Ốp mặt dựng Alu (Aluminium)',
                name: 'Thi công tấm ALu',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                regularPrice: 720000,
                salePrice: 580000,
                unit: '/m²',
                desc: 'Thi công ốp mặt dựng Aluminium trọn gói cho mặt tiền tòa nhà, showroom, cửa hàng. Đường ron sắc nét, kết cấu khung sắt kẽm chịu gió bão miền Trung.'
            },
            {
                id: 'sp-13',
                category: 'mat-dung',
                categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
                subType: 'Vách ngăn CNC / Cắt khắc Laser',
                name: 'Vách ngăn CNC',
                driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
                regularPrice: 1350000,
                salePrice: 1090000,
                unit: '/m²',
                desc: 'Cắt CNC hoa văn trang trí trên tấm nhựa PVC Pima, MDF chống ẩm, Alu hoặc kim loại với đường cắt mịn đẹp cho spa, phòng khách, văn phòng.'
            },
            {
                id: 'sp-14',
                category: 'mat-dung',
                categoryLabel: 'Mặt dựng & Trang trí nội ngoại thất',
                subType: 'Tranh dán tường, decal kính văn phòng',
                name: 'Tranh Dán Tường 3D',
                driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
                regularPrice: 320000,
                salePrice: 250000,
                unit: '/m²',
                desc: 'In tranh dán tường 3D vải lụa cao cấp và dán decal mờ cắt logo kính văn phòng sắc nét, chống ẩm mốc, thi công nhanh gọn trong ngày.'
            },

            // 5. Dịch vụ theo ngành nghề
            {
                id: 'sp-15',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Spa / Thẩm mỹ viện',
                name: 'Bảng Quảng Cáo Spa',
                driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
                regularPrice: 12500000,
                salePrice: 9900000,
                unit: '/trọn gói',
                desc: 'Thiết kế và thi công trọn gói bảng hiệu mặt tiền Spa, thẩm mỹ viện phong cách tinh tế với mặt dựng Alu, lam sóng kết hợp chữ nổi Inox vàng gương hắt sáng.'
            },
            {
                id: 'sp-16',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
                name: 'Bảng hiệu Quán Cafe',
                driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
                regularPrice: 8900000,
                salePrice: 7200000,
                unit: '/trọn gói',
                desc: 'Thi công bảng hiệu quán Cafe, trà sữa, nhà hàng phong cách hiện đại, kết hợp chữ nổi LED, hộp đèn hút nổi và menu hộp đèn thu hút khách hàng.'
            },
            {
                id: 'sp-17',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Shop thời trang / Showroom',
                name: 'Bảng hiệu Shop thời trang',
                driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
                regularPrice: 10500000,
                salePrice: 8500000,
                unit: '/trọn gói',
                desc: 'Bảng hiệu Shop thời trang & Showroom tôn lên cá tính thương hiệu với chữ nổi Mica LED sáng mặt, nền Alu phẳng mịn và hệ thống đèn rọi điểm nổi bật.'
            },
            {
                id: 'sp-18',
                category: 'nganh-nghe',
                categoryLabel: 'Dịch vụ theo ngành nghề',
                subType: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
                name: 'Bảng hiệu Công ty',
                driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
                regularPrice: 7800000,
                salePrice: 6400000,
                unit: '/trọn gói',
                desc: 'Thi công bảng hiệu trụ sở công ty, văn phòng đại diện, bảng tên phòng ban và biển nhà xưởng chuyên nghiệp, chuẩn nhận diện doanh nghiệp.'
            }
        ];

        /* =========================================================
           DANH SÁCH 4 DỰ ÁN ĐÃ LÀM
           ========================================================= */
        const PROJECTS = [
            {
                id: 'da-01',
                group: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
                name: 'Quán sữa chua cô Tây',
                driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
                location: 'Đà Nẵng',
                summary: 'Thi công trọn gói mặt dựng Alu ngoài trời kết hợp bộ chữ nổi Mica sáng đèn nổi bật cho mặt tiền Quán sữa chua cô Tây.'
            },
            {
                id: 'da-02',
                group: 'Hộp đèn / LED vẫy',
                name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
                driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
                location: 'Đà Nẵng',
                summary: 'Thiết kế và lắp đặt hệ thống bảng hiệu hộp đèn, biển vẫy nhận diện thương hiệu chuẩn sắc nét cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
            },
            {
                id: 'da-03',
                group: 'Backdrop lễ tân / Văn phòng',
                name: 'Backdrop Quầy Lễ Tân',
                driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
                location: 'Đà Nẵng',
                summary: 'Thi công vách backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, tạo ấn tượng chuyên nghiệp ngay từ lối vào.'
            },
            {
                id: 'da-04',
                group: 'Chữ nổi nghệ thuật / Neon Sign',
                name: 'Chữ nổi nghệ thuật',
                driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
                location: 'Đà Nẵng',
                summary: 'Gia công bộ chữ nổi nghệ thuật kết hợp ánh sáng LED tinh tế, tăng điểm nhấn thẩm mỹ và không gian check-in ấn tượng.'
            }
        ];

        /* =========================================================
           DANH MỤC BÀI VIẾT / TIN TỨC TRANG CHỦ
           ========================================================= */
        const ARTICLES = [
            {
                id: 'tt-01',
                date: '20/12/2026',
                category: 'Kinh nghiệm chọn bảng hiệu',
                title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho mặt tiền ngoài trời?',
                driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
                excerpt: 'So sánh độ bền, hiệu ứng ánh sáng ban đêm và chi phí giữa chữ nổi Mica Đài Loan và chữ nổi Inox 304 khi lắp đặt tại khí hậu biển Đà Nẵng.',
                content: 'Tại khu vực ven biển như Đà Nẵng, gió biển mang hơi mặn dễ làm gỉ sét các vật liệu kim loại thường. Chữ nổi Inox 304 có khả năng chống ăn mòn vượt trội và mang lại vẻ sang trọng, đẳng cấp cho showroom, spa, công ty. Trong khi đó, chữ nổi Mica Đài Loan lại có ưu thế màu sắc đa dạng, xuyên sáng tốt về đêm và chi phí hợp lý hơn. Giải pháp tối ưu nhất hiện nay là kết hợp mặt Mica xuyên sáng với viền Inox 304 vàng gương để vừa bền chắc vừa rực rỡ vào buổi tối.'
            },
            {
                id: 'tt-02',
                date: '14/12/2026',
                category: 'Thi công hộp đèn',
                title: 'Top mẫu hộp đèn hút nổi Mica & LED vẫy hút khách nhất cho quán Cafe, Spa',
                driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
                excerpt: 'Hộp đèn hút nổi 2 mặt kích thước 40x60cm và biển LED vẫy giúp cửa hàng dễ dàng lọt vào tầm mắt người đi đường từ khoảng cách xa.',
                content: 'Đối với các tuyến phố đông đúc tại Đà Nẵng, bảng hiệu mặt tiền đôi khi bị che khuất bởi cây xanh hoặc xe cộ. Lắp đặt thêm hộp đèn hút nổi Mica 2 mặt (hình tròn, vuông, chữ nhật 40x60cm) hoặc hộp đèn LED vẫy vuông góc với mặt tiền sẽ tăng khả năng nhận diện thương hiệu lên gấp nhiều lần, đặc biệt vào khung giờ chiều tối.'
            },
            {
                id: 'tt-03',
                date: '05/12/2026',
                category: 'Mặt dựng Alu',
                title: 'Quy trình thi công mặt dựng Alu chuẩn kỹ thuật chịu gió bão tại Đà Nẵng',
                driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
                excerpt: 'Tìm hiểu tiêu chuẩn khung sắt hộp mạ kẽm, độ dày tấm Alu ngoài trời và kỹ thuật bơm keo chống thấm giúp bảng hiệu bền đẹp trên 7 năm.',
                content: 'Một mặt dựng Alu bền vững trước mùa mưa bão miền Trung đòi hỏi hệ khung sắt hộp mạ kẽm hàn liên kết chắc chắn vào kết cấu tường, sử dụng tấm Aluminium chuyên dụng ngoài trời (PVDF) dày tối thiểu 3mm và xử lý đường ron silicon chống thấm kỹ lưỡng. Tại Quảng Cáo New File, mọi công trình đều được khảo sát kỹ và bảo hành kết cấu rõ ràng.'
            },
            {
                id: 'tt-04',
                date: '28/11/2026',
                category: 'Trang trí nội thất',
                title: 'Xu hướng dùng đèn Neon Sign LED & vách ngăn CNC nâng tầm không gian shop',
                driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
                excerpt: 'Kết hợp tranh dán tường 3D, vách CNC hoa văn và đèn Neon Sign LED giúp cửa hàng sở hữu góc check-in nổi bật với ngân sách tối ưu.',
                content: 'Không chỉ dừng lại ở bảng hiệu ngoài trời, không gian bên trong cửa hàng đóng vai trò quyết định trải nghiệm khách hàng. Việc bố trí vách ngăn CNC phân tách khu vực tinh tế kết hợp chữ đèn Neon Sign LED 12V ánh sáng dịu mắt và backdrop quầy lễ tân đồng bộ sẽ giúp thương hiệu của bạn chuyên nghiệp và dễ ghi nhớ hơn.'
            }
        ];

        /* =========================================================
           HIỂN THỊ THẺ SẢN PHẨM CHUẨN FLATSOME
           ========================================================= */
        function createProductCardHTML(product) {
            const discountPercent = Math.round(((product.regularPrice - product.salePrice) / product.regularPrice) * 100);
            const imgUrl = getDriveUrl(product.driveId, 600);

            return `
                <article class="flatsome-product-card group">
                    <div class="relative aspect-square w-full overflow-hidden bg-slate-100 cursor-pointer" onclick="openProductModal('${product.id}')">
                        <span class="flatsome-sale-badge">-${discountPercent}%</span>
                        <img
                            src="${imgUrl}"
                            data-drive-id="${product.driveId}"
                            alt="${product.name}"
                            loading="lazy"
                            class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                            onerror="handleDriveImgError(this, '${product.name.replace(/'/g, '')}', 500, 500)"
                        >
                    </div>
                    <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
                        <div>
                            <p class="text-[10px] sm:text-[11px] text-slate-400 mb-0.5 leading-tight">${product.subType}</p>
                            <h3 class="flatsome-product-name cursor-pointer" onclick="openProductModal('${product.id}')">${product.name}</h3>
                        </div>
                        <div class="mt-2 pt-2 border-t border-slate-100">
                            <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                                <span class="text-[11px] text-slate-400 line-through">${formatVND(product.regularPrice)}</span>
                                <span class="text-xs sm:text-sm font-bold text-brand-accent">${formatVND(product.salePrice)}<span class="text-[10px] font-normal text-slate-500">${product.unit}</span></span>
                            </div>
                            <div class="mt-2 flex items-center gap-1.5">
                                <button type="button" onclick="addToCart('${product.id}')" class="flex-1 py-1.5 px-2 rounded-md bg-brand-primary hover:bg-brand-dark text-white text-[11px] font-semibold transition text-center">
                                    <i class="fa-solid fa-cart-plus mr-1"></i>Thêm giỏ
                                </button>
                                <button type="button" onclick="openProductModal('${product.id}')" class="py-1.5 px-2 rounded-md border border-slate-200 hover:border-brand-primary text-slate-600 hover:text-brand-primary text-[11px] font-semibold transition" aria-label="Xem nhanh">
                                    <i class="fa-regular fa-eye"></i>
                                </button>
                            </div>
                        </div>
                    </div>
                </article>
            `;
        }

        function renderAllSections() {
            const categoryMap = {
                'chu-noi': 'grid-chu-noi',
                'hop-den': 'grid-hop-den',
                'den-led': 'grid-den-led',
                'mat-dung': 'grid-mat-dung',
                'nganh-nghe': 'grid-nganh-nghe'
            };

            Object.keys(categoryMap).forEach(catKey => {
                const container = document.getElementById(categoryMap[catKey]);
                if (!container) return;
                const items = PRODUCTS.filter(p => p.category === catKey);
                container.innerHTML = items.map(createProductCardHTML).join('');
            });

            // Render Dự án đã làm
            const projectContainer = document.getElementById('grid-du-an');
            if (projectContainer) {
                projectContainer.innerHTML = PROJECTS.map(proj => `
                    <article class="bg-white rounded-lg border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col cursor-pointer group" onclick="openProjectModal('${proj.id}')">
                        <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
                            <img
                                src="${getDriveUrl(proj.driveId, 700)}"
                                data-drive-id="${proj.driveId}"
                                alt="${proj.name}"
                                loading="lazy"
                                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                                onerror="handleDriveImgError(this, '${proj.name.replace(/'/g, '')}', 600, 450)"
                            >
                        </div>
                        <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <p class="text-[10px] sm:text-[11px] font-semibold text-brand-accent leading-snug">${proj.group}</p>
                                <h3 class="mt-1 text-xs sm:text-sm font-bold text-slate-800 group-hover:text-brand-primary leading-snug break-words">${proj.name}</h3>
                            </div>
                            <p class="mt-2 text-[11px] text-slate-500"><i class="fa-solid fa-location-dot mr-1 text-brand-primary"></i>${proj.location}</p>
                        </div>
                    </article>
                `).join('');
            }

            // Render Tin tức / Bài viết trang chủ
            const newsContainer = document.getElementById('grid-tin-tuc');
            if (newsContainer) {
                newsContainer.innerHTML = ARTICLES.map(art => `
                    <article class="bg-white rounded-lg border border-slate-200 overflow-hidden hover:shadow-md transition flex flex-col cursor-pointer group" onclick="openArticleModal('${art.id}')">
                        <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
                            <img
                                src="${getDriveUrl(art.driveId, 600)}"
                                data-drive-id="${art.driveId}"
                                alt="${art.title}"
                                loading="lazy"
                                class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
                                onerror="handleDriveImgError(this, 'TIN TUC NEW FILE', 640, 400)"
                            >
                        </div>
                        <div class="p-3.5 flex-1 flex flex-col justify-between">
                            <div>
                                <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
                                    <span class="font-semibold text-brand-primary">${art.category}</span>
                                    <span>${art.date}</span>
                                </div>
                                <h3 class="text-xs sm:text-sm font-bold text-slate-800 group-hover:text-brand-primary leading-snug">${art.title}</h3>
                                <p class="mt-1.5 text-xs text-slate-500 leading-relaxed line-clamp-3">${art.excerpt}</p>
                            </div>
                            <span class="mt-3 inline-flex items-center gap-1 text-xs font-bold text-brand-accent">Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i></span>
                        </div>
                    </article>
                `).join('');
            }
        }

        /* =========================================================
           HERO BANNER SLIDER TỰ TRƯỢT 3 GIÂY
           ========================================================= */
        let currentSlide = 0;
        let slideInterval = null;
        const slides = document.querySelectorAll('.hero-slide');
        const dots = document.querySelectorAll('.hero-dot');

        function goToSlide(index) {
            currentSlide = (index + slides.length) % slides.length;
            slides.forEach((slide, i) => {
                slide.classList.toggle('is-active', i === currentSlide);
            });
            dots.forEach((dot, i) => {
                if (i === currentSlide) {
                    dot.classList.remove('w-2', 'bg-white/50');
                    dot.classList.add('w-6', 'bg-white');
                } else {
                    dot.classList.remove('w-6', 'bg-white');
                    dot.classList.add('w-2', 'bg-white/50');
                }
            });
        }

        function startSliderAuto() {
            clearInterval(slideInterval);
            slideInterval = setInterval(() => {
                goToSlide(currentSlide + 1);
            }, 3000);
        }

        document.getElementById('prevSlideBtn').addEventListener('click', () => {
            goToSlide(currentSlide - 1);
            startSliderAuto();
        });

        document.getElementById('nextSlideBtn').addEventListener('click', () => {
            goToSlide(currentSlide + 1);
            startSliderAuto();
        });

        dots.forEach(dot => {
            dot.addEventListener('click', () => {
                goToSlide(parseInt(dot.getAttribute('data-index'), 10));
                startSliderAuto();
            });
        });

        // Hỗ trợ vuốt cảm ứng trên điện thoại cho Banner
        let touchStartX = 0;
        const heroSliderEl = document.getElementById('heroSlider');
        heroSliderEl.addEventListener('touchstart', (e) => {
            touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        heroSliderEl.addEventListener('touchend', (e) => {
            const diff = e.changedTouches[0].screenX - touchStartX;
            if (Math.abs(diff) > 40) {
                goToSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
                startSliderAuto();
            }
        }, { passive: true });

        /* =========================================================
           GIỎ HÀNG & BÁO GIÁ
           ========================================================= */
        let cart = [];

        function showToast(msg) {
            const toast = document.getElementById('toastBox');
            toast.textContent = msg;
            toast.classList.remove('hidden');
            clearTimeout(toast._timer);
            toast._timer = setTimeout(() => {
                toast.classList.add('hidden');
            }, 2600);
        }

        function addToCart(productId) {
            const prod = PRODUCTS.find(p => p.id === productId);
            if (!prod) return;
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.qty += 1;
            } else {
                cart.push({ ...prod, qty: 1 });
            }
            updateCartUI();
            showToast('Đã thêm "' + prod.name + '" vào giỏ hàng.');
        }

        function updateCartQty(productId, delta) {
            const idx = cart.findIndex(item => item.id === productId);
            if (idx === -1) return;
            cart[idx].qty += delta;
            if (cart[idx].qty <= 0) {
                cart.splice(idx, 1);
            }
            updateCartUI();
        }

        function updateCartUI() {
            const badge = document.getElementById('cartCountBadge');
            const listEl = document.getElementById('cartItemsList');
            const totalEl = document.getElementById('cartTotalText');

            const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
            const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

            badge.textContent = totalQty;
            totalEl.textContent = formatVND(totalPrice);

            if (cart.length === 0) {
                listEl.innerHTML = '<div class="text-center py-10 text-xs text-slate-400">Chưa có sản phẩm nào trong giỏ hàng.</div>';
                return;
            }

            listEl.innerHTML = cart.map(item => `
                <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
                    <img src="${getDriveUrl(item.driveId, 200)}" data-drive-id="${item.driveId}" alt="${item.name}" class="w-14 h-14 rounded object-cover flex-shrink-0" onerror="handleDriveImgError(this, 'SP', 100, 100)">
                    <div class="flex-1 min-w-0">
                        <p class="text-xs font-semibold text-slate-800 leading-snug">${item.name}</p>
                        <p class="text-xs font-bold text-brand-accent mt-0.5">${formatVND(item.salePrice)} ${item.unit}</p>
                        <div class="flex items-center gap-2 mt-1.5">
                            <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
                            <span class="text-xs font-bold">${item.qty}</span>
                            <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        const cartOverlay = document.getElementById('cartOverlay');
        document.getElementById('cartOpenBtn').addEventListener('click', () => {
            updateCartUI();
            cartOverlay.classList.remove('hidden');
        });
        document.getElementById('cartCloseBtn').addEventListener('click', () => {
            cartOverlay.classList.add('hidden');
        });
        cartOverlay.addEventListener('click', (e) => {
            if (e.target === cartOverlay) cartOverlay.classList.add('hidden');
        });

        document.getElementById('cartCheckoutBtn').addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
                return;
            }
            const summaryText = cart.map(i => `${i.name} (SL: ${i.qty})`).join(', ');
            document.getElementById('qNote').value = 'Yêu cầu báo giá các mục đã chọn: ' + summaryText;
            cartOverlay.classList.add('hidden');
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            showToast('Đã điền danh sách sản phẩm vào form báo giá!');
        });

        function selectQuoteService(serviceName) {
            document.getElementById('qNote').value = 'Tôi cần tư vấn và báo giá chi tiết cho hạng mục: ' + serviceName;
            document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
            document.getElementById('qName').focus();
        }

        /* =========================================================
           MODAL XEM NHANH SẢN PHẨM / DỰ ÁN / BÀI VIẾT
           ========================================================= */
        const detailModal = document.getElementById('detailModal');
        const detailModalBody = document.getElementById('detailModalBody');

        function openModalWithHTML(html) {
            detailModalBody.innerHTML = html;
            detailModal.classList.remove('hidden');
            detailModal.classList.add('flex');
        }

        function closeDetailModal() {
            detailModal.classList.add('hidden');
            detailModal.classList.remove('flex');
        }

        document.getElementById('detailModalClose').addEventListener('click', closeDetailModal);
        detailModal.addEventListener('click', (e) => {
            if (e.target === detailModal) closeDetailModal();
        });

        function openProductModal(productId) {
            const p = PRODUCTS.find(item => item.id === productId);
            if (!p) return;
            const discount = Math.round(((p.regularPrice - p.salePrice) / p.regularPrice) * 100);
            openModalWithHTML(`
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
                    <div class="relative rounded-lg overflow-hidden border border-slate-200 bg-slate-50">
                        <span class="flatsome-sale-badge">-${discount}%</span>
                        <img src="${getDriveUrl(p.driveId, 800)}" data-drive-id="${p.driveId}" alt="${p.name}" class="w-full aspect-square object-cover" onerror="handleDriveImgError(this, '${p.name.replace(/'/g, '')}', 600, 600)">
                    </div>
                    <div class="space-y-3">
                        <p class="text-xs font-semibold text-brand-primary uppercase">${p.categoryLabel} • ${p.subType}</p>
                        <h3 class="text-base sm:text-lg font-extrabold text-slate-800">${p.name}</h3>
                        <div class="flex items-baseline gap-2.5">
                            <span class="text-sm text-slate-400 line-through">${formatVND(p.regularPrice)}</span>
                            <span class="text-xl font-extrabold text-brand-accent">${formatVND(p.salePrice)}<span class="text-xs font-normal text-slate-500"> ${p.unit}</span></span>
                        </div>
                        <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
                        <div class="pt-2 flex flex-col gap-2">
                            <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="w-full py-2.5 rounded-lg bg-brand-primary hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ hàng
                            </button>
                            <button type="button" onclick="closeDetailModal(); selectQuoteService('${p.name.replace(/'/g, '')}');" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-bold transition">
                                <i class="fa-solid fa-file-invoice-dollar mr-1.5"></i>Yêu cầu báo giá sản phẩm này
                            </button>
                        </div>
                    </div>
                </div>
            `);
        }

        function openProjectModal(projectId) {
            const proj = PROJECTS.find(item => item.id === projectId);
            if (!proj) return;
            openModalWithHTML(`
                <div class="space-y-3.5">
                    <img src="${getDriveUrl(proj.driveId, 1000)}" data-drive-id="${proj.driveId}" alt="${proj.name}" class="w-full max-h-[380px] object-cover rounded-lg border border-slate-200" onerror="handleDriveImgError(this, '${proj.name.replace(/'/g, '')}', 800, 500)">
                    <div>
                        <p class="text-xs font-bold text-brand-accent uppercase">${proj.group}</p>
                        <h3 class="text-lg font-extrabold text-brand-primary mt-1">${proj.name}</h3>
                        <p class="text-sm text-slate-600 mt-2 leading-relaxed">${proj.summary}</p>
                    </div>
                    <div class="pt-2">
                        <button type="button" onclick="closeDetailModal(); selectQuoteService('Thi công mẫu tương tự dự án: ${proj.name.replace(/'/g, '')}');" class="px-5 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white text-xs sm:text-sm font-bold transition">
                            Nhận báo giá công trình tương tự
                        </button>
                    </div>
                </div>
            `);
        }

        function openArticleModal(articleId) {
            const art = ARTICLES.find(item => item.id === articleId);
            if (!art) return;
            openModalWithHTML(`
                <div class="space-y-3.5">
                    <div class="text-xs text-slate-400 font-semibold">${art.category} • ${art.date}</div>
                    <h3 class="text-lg font-extrabold text-brand-primary leading-snug">${art.title}</h3>
                    <img src="${getDriveUrl(art.driveId, 900)}" data-drive-id="${art.driveId}" alt="${art.title}" class="w-full max-h-72 object-cover rounded-lg border border-slate-200" onerror="handleDriveImgError(this, 'TIN TUC NEW FILE', 800, 450)">
                    <p class="text-sm text-slate-700 leading-relaxed">${art.content}</p>
                    <div class="p-3 rounded-lg bg-brand-soft border border-slate-200 text-xs text-slate-700">
                        Liên hệ tư vấn trực tiếp tại <strong>CÔNG TY TNHH MTV NEW FILE</strong> – 465 Nguyễn Lương Bằng, P. Liên Chiểu, Đà Nẵng • Hotline/Zalo: <a href="tel:0862555301" class="font-bold text-brand-accent">0862.555.301</a>.
                    </div>
                </div>
            `);
        }

        /* =========================================================
           TÌM KIẾM SẢN PHẨM TRÊN HEADER
           ========================================================= */
        const searchForm = document.getElementById('headerSearchForm');
        const searchInput = document.getElementById('headerSearchInput');
        const searchSection = document.getElementById('searchResultsSection');
        const searchGrid = document.getElementById('searchResultsGrid');
        const searchTitle = document.getElementById('searchResultsTitle');

        function runSearch(keyword) {
            const q = keyword.trim().toLowerCase();
            if (!q) {
                searchSection.classList.add('hidden');
                return;
            }
            const matched = PRODUCTS.filter(p =>
                p.name.toLowerCase().includes(q) ||
                p.subType.toLowerCase().includes(q) ||
                p.categoryLabel.toLowerCase().includes(q)
            );
            searchTitle.textContent = `Kết quả tìm kiếm cho "${keyword.trim()}" (${matched.length})`;
            if (matched.length === 0) {
                searchGrid.innerHTML = '<div class="col-span-full py-6 text-center text-sm text-slate-500 bg-slate-50 rounded-lg border border-slate-200">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác như: mica, inox, hộp đèn, alu, led...</div>';
            } else {
                searchGrid.innerHTML = matched.map(createProductCardHTML).join('');
            }
            searchSection.classList.remove('hidden');
            searchSection.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }

        searchForm.addEventListener('submit', (e) => {
            e.preventDefault();
            runSearch(searchInput.value);
        });

        document.getElementById('clearSearchBtn').addEventListener('click', () => {
            searchInput.value = '';
            searchSection.classList.add('hidden');
        });

        /* =========================================================
           MENU DI ĐỘNG
           ========================================================= */
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const mobileMenuOverlay = document.getElementById('mobileMenuOverlay');
        const mobileMenuPanel = document.getElementById('mobileMenuPanel');
        const mobileMenuClose = document.getElementById('mobileMenuClose');

        function openMobileMenu() {
            mobileMenuOverlay.classList.remove('hidden');
            requestAnimationFrame(() => {
                mobileMenuOverlay.classList.remove('opacity-0');
                mobileMenuPanel.classList.remove('-translate-x-full');
            });
        }

        function closeMobileMenu() {
            mobileMenuOverlay.classList.add('opacity-0');
            mobileMenuPanel.classList.add('-translate-x-full');
            setTimeout(() => {
                mobileMenuOverlay.classList.add('hidden');
            }, 200);
        }

        mobileMenuBtn.addEventListener('click', openMobileMenu);
        mobileMenuClose.addEventListener('click', closeMobileMenu);
        mobileMenuOverlay.addEventListener('click', (e) => {
            if (e.target === mobileMenuOverlay) closeMobileMenu();
        });
        document.querySelectorAll('.mobile-nav-link').forEach(link => {
            link.addEventListener('click', closeMobileMenu);
        });

        function toggleMobileSub(id) {
            const el = document.getElementById(id);
            if (el) el.classList.toggle('hidden');
        }

        /* =========================================================
           XỬ LÝ FORM YÊU CẦU BÁO GIÁ (KHÔNG DÙNG ALERT)
           ========================================================= */
        document.getElementById('quoteForm').addEventListener('submit', function (e) {
            e.preventDefault();
            const name = document.getElementById('qName').value.trim();
            const phone = document.getElementById('qPhone').value.trim();
            const service = document.getElementById('qService').value;
            const msgBox = document.getElementById('quoteFormMessage');

            msgBox.innerHTML = `<i class="fa-solid fa-circle-check mr-1.5"></i>Cảm ơn <strong>${name}</strong>! Yêu cầu báo giá <strong>${service}</strong> (SĐT: ${phone}) đã được ghi nhận. Quảng Cáo New File sẽ liên hệ lại sớm nhất qua Hotline/Zalo <strong>0862.555.301</strong>.`;
            msgBox.classList.remove('hidden');
            showToast('Gửi yêu cầu báo giá thành công!');
            this.reset();
        });

        /* =========================================================
           KHỞI CHẠY KHI TẢI TRANG
           ========================================================= */
        window.addEventListener('DOMContentLoaded', () => {
            renderAllSections();
            updateCartUI();
            startSliderAuto();
        });
    </script>
</body>
</html>
