<html lang="vi" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>ĐÔNG NAM AUTO Service | Garage Sửa Chữa & Bảo Dưỡng Ô Tô Uy Tín Đà Nẵng</title>
  <meta name="description" content="ĐÔNG NAM AUTO Service - Trung tâm bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện điện lạnh ô tô và cứu hộ 24/7 tại 2 Bờ Quan 14, Ngũ Hành Sơn, Đà Nẵng. Hotline: 0905.647.659." />

  <!-- Open Graph / Thumbnail chia sẻ link trang web sử dụng Logo chính thức -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="ĐÔNG NAM AUTO Service" />
  <meta property="og:title" content="ĐÔNG NAM AUTO Service - Garage Sửa Chữa & Bảo Dưỡng Ô Tô Đà Nẵng" />
  <meta property="og:description" content="Bảo dưỡng định kỳ, sửa chữa động cơ - hộp số, gầm - lái - phanh, điện - điện lạnh & cứu hộ ô tô 24/7. Địa chỉ: 2 Bờ Quan 14, Ngũ Hành Sơn, Đà Nẵng." />
  <meta property="og:url" content="https://dongnamauto.com" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK=w800" />
  <meta property="og:image:alt" content="Logo ĐÔNG NAM AUTO Service" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK=w800" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK=w200" />

  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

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
              navy: '#0B2C59',
              blue: '#134385',
              dark: '#071D3D',
              red: '#D9232E',
              redDark: '#B31922',
              gold: '#F59E0B',
              light: '#F4F6F9',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chống tràn viền ngang tuyệt đối trên mọi thiết bị */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      max-width: 100%;
      overflow-x: hidden;
      margin: 0;
      padding: 0;
      font-family: 'Inter', sans-serif;
      background-color: #F4F6F9;
      color: #1E293B;
    }

    /* Chiều ngang chuẩn Flatsome 98% màn hình trên máy tính */
    .ux-container {
      width: 100%;
      max-width: 100%;
      padding-left: 12px;
      padding-right: 12px;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 768px) {
      .ux-container {
        width: 98%;
        max-width: 98%;
        padding-left: 16px;
        padding-right: 16px;
      }
    }

    /* Tỷ lệ khung hình Banner: Mobile 300x250 | Desktop 1920x1000 */
    .ux-banner-frame {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .ux-banner-frame {
        aspect-ratio: 1920 / 1000;
        max-height: 82vh;
      }
    }

    /* Hiệu ứng chuyển slide mượt mà */
    .banner-slide {
      position: absolute;
      inset: 0;
      opacity: 0;
      visibility: hidden;
      transition: opacity 0.65s ease-in-out, visibility 0.65s ease-in-out;
      z-index: 1;
    }
    .banner-slide.active {
      opacity: 1;
      visibility: visible;
      z-index: 2;
    }

    /* Thanh cuộn danh mục gọn gàng không hiện scrollbar thô */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Hiệu ứng sóng lan tỏa cho nút liên hệ nổi */
    @keyframes pulseRing {
      0% { transform: scale(0.95); opacity: 0.75; }
      70% { transform: scale(1.38); opacity: 0; }
      100% { transform: scale(1.38); opacity: 0; }
    }
    .floating-ring {
      animation: pulseRing 2s infinite;
    }
  </style>

  <!-- Script xử lý tự động dự phòng link ảnh Google Drive để luôn hiển thị ổn định -->
  <script>
    function handleDriveImgError(img, fileId, width, fallbackLabel) {
      const step = parseInt(img.dataset.errStep || '0', 10);
      if (step === 0) {
        img.dataset.errStep = '1';
        img.src = 'https://drive.google.com/thumbnail?id=' + fileId + '&sz=w' + width;
      } else if (step === 1) {
        img.dataset.errStep = '2';
        img.src = 'https://drive.google.com/uc?export=view&id=' + fileId;
      } else if (step === 2) {
        img.dataset.errStep = '3';
        img.onerror = null;
        img.src = 'https://placehold.co/' + width + 'x' + Math.round(width * 0.65) + '/0B2C59/FFFFFF?text=' + encodeURIComponent(fallbackLabel || 'DONG NAM AUTO');
      }
    }
  </script>
</head>
<body class="antialiased selection:bg-brand-red selection:text-white">

  <!-- =====================================================================
       FLATSOME SECTION 1: HEADER (LOGO & TÌM KIẾM HÀNG TRÊN + MENU 1 HÀNG)
       - Không đặt nút "Gọi ngay" trên header để tránh tràn viền
       - Tên danh mục viết liền trên 1 hàng, chữ nhỏ gọn cân đối
  ====================================================================== -->
  <header id="site-header" class="sticky top-0 z-40 bg-white shadow-sm border-b border-slate-200 w-full">
    <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm -->
    <div class="ux-container py-2 md:py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Logo ĐÔNG NAM AUTO Service (chỉnh gọn nhỏ) -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none" title="ĐÔNG NAM AUTO Service">
          <div class="bg-white rounded-lg p-1 border border-slate-100 shadow-xs flex items-center justify-center">
            <img
              src="https://lh3.googleusercontent.com/d/1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK=w400"
              onerror="handleDriveImgError(this, '1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK', 400, 'DONG NAM AUTO')"
              alt="Logo ĐÔNG NAM AUTO Service"
              class="h-8 sm:h-10 md:h-11 w-auto max-w-[125px] sm:max-w-[155px] object-contain"
            />
          </div>
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-brand-navy font-extrabold text-sm md:text-base tracking-tight">ĐÔNG NAM AUTO</span>
            <span class="text-[11px] font-semibold text-brand-red tracking-wider uppercase">Service • Đà Nẵng</span>
          </div>
        </a>

        <!-- Ô tìm kiếm dịch vụ & phụ tùng -->
        <form id="header-search-form" onsubmit="handleSearchSubmit(event)" class="flex-1 max-w-md lg:max-w-lg mx-1">
          <div class="relative flex items-center w-full">
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm dịch vụ, nhớt, lọc gió, cứu hộ..."
              class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-100 border border-slate-200 rounded-full text-slate-800 placeholder-slate-400 focus:outline-none focus:bg-white focus:border-brand-navy transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-navy hover:bg-brand-red text-white flex items-center justify-center transition"
            >
              <svg class="w-3.5 h-3.5 md:w-4 md:h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <circle cx="11" cy="11" r="8"></circle>
                <path d="m21 21-4.3-4.3"></path>
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút mở Menu Mobile (chỉ hiện trên màn hình nhỏ) -->
        <button
          id="mobile-menu-btn"
          type="button"
          onclick="toggleMobileMenu()"
          aria-label="Mở danh mục"
          class="md:hidden inline-flex items-center justify-center p-2 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-100 shrink-0"
        >
          <svg id="mobile-menu-icon-open" class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
          <svg id="mobile-menu-icon-close" class="w-5 h-5 hidden" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>
    </div>

    <!-- Hàng dưới Desktop: Danh mục trang web viết liền trên 1 hàng duy nhất, chữ nhỏ gọn -->
    <nav aria-label="Danh mục chính" class="hidden md:block bg-brand-navy text-white border-t border-white/10">
      <div class="ux-container">
        <ul class="flex items-center justify-center lg:justify-start gap-4 lg:gap-7 h-10">
          <li class="shrink-0">
            <a href="#trang-chu" class="block whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              Trang chủ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              Giới thiệu
            </a>
          </li>
          <!-- Dropdown Dịch vụ sửa chữa -->
          <li class="relative group shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5 opacity-80 group-hover:rotate-180 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="m19 9-7 7-7-7" />
              </svg>
            </a>
            <!-- Submenu 5 dịch vụ -->
            <div class="absolute left-0 top-full pt-0.5 w-72 opacity-0 invisible group-hover:opacity-100 group-hover:visible transition-all duration-200 z-50">
              <div class="bg-white text-slate-800 rounded-xl shadow-xl border border-slate-200 py-1.5 overflow-hidden">
                <a href="#dich-vu" onclick="filterServiceHighlight('bao-duong')" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                  Bảo dưỡng định kỳ
                </a>
                <a href="#dich-vu" onclick="filterServiceHighlight('dong-co')" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                  Sửa chữa Động cơ – Hộp số
                </a>
                <a href="#dich-vu" onclick="filterServiceHighlight('gam-lai')" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                  Sửa chữa Hệ thống Gầm – Lái – Phanh
                </a>
                <a href="#dich-vu" onclick="filterServiceHighlight('dien-lanh')" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100 transition">
                  Điện – Điện lạnh ô tô
                </a>
                <a href="#dich-vu" onclick="filterServiceHighlight('cuu-ho')" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red transition">
                  Cứu hộ ô tô 24/7
                </a>
              </div>
            </div>
          </li>
          <li class="shrink-0">
            <a href="#phu-tung" class="block whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              Phụ tùng chính hãng
            </a>
          </li>
          <li class="shrink-0">
            <a href="#bang-gia" class="block whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              Bảng giá
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              Tin tức
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block whitespace-nowrap text-[13px] lg:text-[13.5px] font-semibold tracking-wide text-white hover:text-brand-gold transition py-2">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Menu Mobile gọn đẹp -->
    <div id="mobile-menu-panel" class="hidden md:hidden bg-white border-t border-slate-200 shadow-lg">
      <div class="px-4 py-3 space-y-1">
        <a href="#trang-chu" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-brand-navy hover:bg-slate-100">Trang chủ</a>
        <a href="#gioi-thieu" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-slate-700 hover:bg-slate-100">Giới thiệu</a>
        <div class="py-1">
          <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-brand-red bg-red-50/60">Dịch vụ sửa chữa</a>
          <div class="pl-4 mt-1 space-y-1 border-l-2 border-slate-200 ml-3">
            <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-1.5 px-2.5 text-xs font-medium text-slate-600 hover:text-brand-navy">• Bảo dưỡng định kỳ</a>
            <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-1.5 px-2.5 text-xs font-medium text-slate-600 hover:text-brand-navy">• Sửa chữa Động cơ – Hộp số</a>
            <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-1.5 px-2.5 text-xs font-medium text-slate-600 hover:text-brand-navy">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a>
            <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-1.5 px-2.5 text-xs font-medium text-slate-600 hover:text-brand-navy">• Điện – Điện lạnh ô tô</a>
            <a href="#dich-vu" onclick="closeMobileMenu()" class="block py-1.5 px-2.5 text-xs font-medium text-slate-600 hover:text-brand-navy">• Cứu hộ ô tô 24/7</a>
          </div>
        </div>
        <a href="#phu-tung" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-slate-700 hover:bg-slate-100">Phụ tùng chính hãng</a>
        <a href="#bang-gia" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-slate-700 hover:bg-slate-100">Bảng giá</a>
        <a href="#tin-tuc" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-slate-700 hover:bg-slate-100">Tin tức</a>
        <a href="#lien-he" onclick="closeMobileMenu()" class="block py-2 px-3 rounded-lg text-sm font-semibold text-slate-700 hover:bg-slate-100">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- =====================================================================
       FLATSOME SECTION 2: BANNER SLIDER TỰ TRƯỢT 3 GIÂY
       - 3 ảnh banner kích thước bằng nhau: Desktop 1920x1000 | Mobile 300x250
       - Vùng an toàn chữ cách xa viền ảnh banner, không bị thiếu chữ trên điện thoại & máy tính
  ====================================================================== -->
  <section id="trang-chu" class="w-full bg-brand-dark">
    <div id="hero-slider" class="ux-banner-frame select-none">
      <!-- Slide 1 -->
      <div class="banner-slide active" data-slide="0">
        <img
          src="907779157_5559914287567495_2325643443309126445_n.jpg"
          onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 1920, 'DONG NAM AUTO SERVICE')"
          alt="ĐÔNG NAM AUTO Service - Trung tâm sửa chữa bảo dưỡng ô tô Đà Nẵng"
          class="w-full h-full object-cover object-center"
        />
        <!-- Lớp phủ gradient đảm bảo chữ nổi bật rõ nét -->
        <div class="absolute inset-0 bg-gradient-to-r from-[#071D3D]/92 via-[#0B2C59]/80 to-[#0B2C59]/45"></div>

        <!-- Khung nội dung an toàn cách xa mép viền banner -->
        <div class="absolute inset-0 flex items-center">
          <div class="w-full px-7 sm:px-12 md:px-20 lg:px-28 py-4 sm:py-8">
            <div class="max-w-full md:max-w-2xl lg:max-w-3xl space-y-1.5 sm:space-y-3 md:space-y-4">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                ĐÔNG NAM AUTO SERVICE • ĐÀ NẴNG
              </p>
              <h1 class="text-white font-extrabold text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl md:leading-tight">
                CHĂM SÓC &amp; BẢO DƯỠNG Ô TÔ CHUYÊN SÂU CHUẨN HÃNG
              </h1>
              <p class="text-slate-200 text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg max-w-xl">
                Chẩn đoán chính xác – Báo giá minh bạch – Phụ tùng chính hãng tại 2 Bờ Quan 14, Ngũ Hành Sơn, Đà Nẵng.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#bao-gia-form" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-bold text-[11px] sm:text-xs md:text-sm transition shadow-md">
                  Đặt lịch &amp; Nhận báo giá
                </a>
                <a href="#dich-vu" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-[11px] sm:text-xs md:text-sm transition">
                  Xem dịch vụ
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Slide 2 -->
      <div class="banner-slide" data-slide="1">
        <img
          src="492115532_122125756874800539_8215986721880028841_n.jpg"
          onerror="handleDriveImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 1920, 'CUU HO O TO 24/7 DA NANG')"
          alt="Sửa chữa máy gầm điện lạnh và cứu hộ ô tô 24/7 Đà Nẵng"
          class="w-full h-full object-cover object-center"
        />
        <div class="absolute inset-0 bg-gradient-to-r from-[#071D3D]/92 via-[#0B2C59]/80 to-[#0B2C59]/45"></div>

        <!-- Khung nội dung an toàn cách xa mép viền banner -->
        <div class="absolute inset-0 flex items-center">
          <div class="w-full px-7 sm:px-12 md:px-20 lg:px-28 py-4 sm:py-8">
            <div class="max-w-full md:max-w-2xl lg:max-w-3xl space-y-1.5 sm:space-y-3 md:space-y-4">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                HỖ TRỢ KHẨN CẤP 24/7 • HOTLINE 0905.647.659
              </p>
              <h2 class="text-white font-extrabold text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl md:leading-tight">
                ĐẠI TU ĐỘNG CƠ – GẦM LÁI – ĐIỆN LẠNH &amp; CỨU HỘ 24/7
              </h2>
              <p class="text-slate-200 text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg max-w-xl">
                Đội ngũ kỹ thuật viên giàu kinh nghiệm, trang thiết bị hiện đại, kích bình &amp; cứu hộ nhanh chóng mọi tuyến đường.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="tel:0905647659" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-bold text-[11px] sm:text-xs md:text-sm transition shadow-md">
                  Cứu hộ 24/7: 0905.647.659
                </a>
                <a href="#bang-gia" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-[11px] sm:text-xs md:text-sm transition">
                  Bảng giá dịch vụ
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Slide 3 -->
      <div class="banner-slide" data-slide="2">
        <img
          src="485654837_122111841350800539_3833406617327135206_n.jpg"
          onerror="handleDriveImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 1920, 'DONG NAM AUTO SERVICE DA NANG')"
          alt="Xưởng dịch vụ ĐÔNG NAM AUTO Service Ngũ Hành Sơn Đà Nẵng"
          class="w-full h-full object-cover object-center"
        />
        <div class="absolute inset-0 bg-gradient-to-r from-[#071D3D]/92 via-[#0B2C59]/80 to-[#0B2C59]/45"></div>

        <!-- Khung nội dung an toàn cách xa mép viền banner -->
        <div class="absolute inset-0 flex items-center">
          <div class="w-full px-7 sm:px-12 md:px-20 lg:px-28 py-4 sm:py-8">
            <div class="max-w-full md:max-w-2xl lg:max-w-3xl space-y-1.5 sm:space-y-3 md:space-y-4">
              <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-brand-gold">
                UY TÍN – TẬN TÂM – BẢO HÀNH CHU ĐÁO
              </p>
              <h2 class="text-white font-extrabold text-[15px] leading-snug sm:text-2xl md:text-4xl lg:text-5xl md:leading-tight">
                XƯỞNG DỊCH VỤ Ô TÔ HIỆN ĐẠI TẠI NGŨ HÀNH SƠN
              </h2>
              <p class="text-slate-200 text-[11px] leading-relaxed sm:text-sm md:text-base lg:text-lg max-w-xl">
                Quy trình tiếp nhận minh bạch, kiểm tra kỹ lưỡng bằng máy đọc lỗi chuyên dụng và phụ tùng chính hãng 100%.
              </p>
              <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                <a href="#hinh-anh-gara" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-bold text-[11px] sm:text-xs md:text-sm transition shadow-md">
                  Xem hình ảnh xưởng
                </a>
                <a href="#lien-he" class="inline-flex items-center justify-center px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/30 font-semibold text-[11px] sm:text-xs md:text-sm transition">
                  Chỉ đường Google Map
                </a>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Nút điều hướng trái / phải gọn gàng -->
      <button
        type="button"
        onclick="prevSlide()"
        aria-label="Banner trước"
        class="absolute left-1.5 sm:left-3 md:left-5 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
      >
        <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
        </svg>
      </button>
      <button
        type="button"
        onclick="nextSlide()"
        aria-label="Banner tiếp theo"
        class="absolute right-1.5 sm:right-3 md:right-5 top-1/2 -translate-y-1/2 z-10 w-7 h-7 sm:w-9 sm:h-9 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-red text-white flex items-center justify-center transition"
      >
        <svg class="w-4 h-4 md:w-5 md:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
        </svg>
      </button>

      <!-- Chấm chỉ báo Slide -->
      <div class="absolute bottom-2 sm:bottom-4 left-1/2 -translate-x-1/2 z-10 flex items-center gap-2">
        <button type="button" onclick="goToSlide(0)" aria-label="Slide 1" class="slider-dot w-6 h-1.5 rounded-full bg-brand-red transition-all"></button>
        <button type="button" onclick="goToSlide(1)" aria-label="Slide 2" class="slider-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all"></button>
        <button type="button" onclick="goToSlide(2)" aria-label="Slide 3" class="slider-dot w-2.5 h-1.5 rounded-full bg-white/60 transition-all"></button>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 3: 4 CAM KẾT CHẤT LƯỢNG (PHONG CÁCH OTOBAOKHOA.COM)
  ====================================================================== -->
  <section class="py-5 md:py-7 bg-white border-b border-slate-200">
    <div class="ux-container">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
        <div class="flex items-center gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-100">
          <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-brand-red/10 text-brand-red flex items-center justify-center shrink-0">
            <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-navy truncate">CỨU HỘ 24/7</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 truncate">Hotline: 0905.647.659</p>
          </div>
        </div>

        <div class="flex items-center gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-100">
          <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
            <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-navy truncate">BẢO HÀNH CHU ĐÁO</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 truncate">Phụ tùng chính hãng 100%</p>
          </div>
        </div>

        <div class="flex items-center gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-100">
          <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-brand-red/10 text-brand-red flex items-center justify-center shrink-0">
            <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
              <circle cx="12" cy="12" r="3" />
            </svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-navy truncate">KỸ THUẬT VIÊN GIỎI</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 truncate">Chẩn đoán đúng bệnh</p>
          </div>
        </div>

        <div class="flex items-center gap-3 p-3 sm:p-4 rounded-xl bg-slate-50 border border-slate-100">
          <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-xl bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
            <svg class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
            </svg>
          </div>
          <div class="min-w-0">
            <h3 class="text-xs sm:text-sm font-bold text-brand-navy truncate">MINH BẠCH GIÁ CẢ</h3>
            <p class="text-[11px] sm:text-xs text-slate-600 truncate">Báo giá rõ trước khi làm</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 4: GIỚI THIỆU ĐÔNG NAM AUTO SERVICE
  ====================================================================== -->
  <section id="gioi-thieu" class="py-8 md:py-12">
    <div class="ux-container">
      <div class="bg-white rounded-2xl shadow-xs border border-slate-200/80 p-4 sm:p-6 md:p-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">
          <!-- Ảnh thực tế xưởng -->
          <div class="lg:col-span-6 space-y-3">
            <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
              <img
                src="907779157_5559914287567495_2325643443309126445_n.jpg"
                onerror="handleDriveImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 1200, 'XUONG DONG NAM AUTO')"
                alt="Xưởng sửa chữa ĐÔNG NAM AUTO Service Đà Nẵng"
                class="w-full h-full object-cover"
              />
            </div>
            <!-- 3 ảnh nổi bật trực tiếp trên trang chủ -->
            <div class="grid grid-cols-3 gap-2.5">
              <div onclick="openPhotoLightbox(0)" class="rounded-lg overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 cursor-pointer group">
                <img
                  src="907779157_5559914287567495_2325643443309126445_n.jpg"
                  onerror="handleDriveImgError(this, '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', 600, 'DONG NAM AUTO 1')"
                  alt="Hình ảnh thực tế ĐÔNG NAM AUTO Service 1"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                />
              </div>
              <div onclick="openPhotoLightbox(1)" class="rounded-lg overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 cursor-pointer group">
                <img
                  src="492115532_122125756874800539_8215986721880028841_n.jpg"
                  onerror="handleDriveImgError(this, '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', 600, 'DONG NAM AUTO 2')"
                  alt="Hình ảnh thực tế ĐÔNG NAM AUTO Service 2"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                />
              </div>
              <div onclick="openPhotoLightbox(2)" class="rounded-lg overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 cursor-pointer group">
                <img
                  src="485654837_122111841350800539_3833406617327135206_n.jpg"
                  onerror="handleDriveImgError(this, '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', 600, 'DONG NAM AUTO 3')"
                  alt="Hình ảnh thực tế ĐÔNG NAM AUTO Service 3"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                />
              </div>
            </div>
          </div>

          <!-- Nội dung giới thiệu -->
          <div class="lg:col-span-6 space-y-4">
            <div class="inline-block px-3 py-1 rounded-full bg-brand-navy/10 text-brand-navy text-xs font-bold uppercase tracking-wider">
              Về ĐÔNG NAM AUTO Service
            </div>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy leading-snug">
              Trung Tâm Sửa Chữa &amp; Bảo Dưỡng Ô Tô Toàn Diện Tại Đà Nẵng
            </h2>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
              Tọa lạc tại <strong>2 Bờ Quan 14, Phường Ngũ Hành Sơn, Thành phố Đà Nẵng</strong>, <strong>ĐÔNG NAM AUTO Service</strong> là địa chỉ tin cậy chuyên bảo dưỡng định kỳ, sửa chữa chuyên sâu Động cơ – Hộp số, Hệ thống Gầm – Lái – Phanh, Điện – Điện lạnh ô tô và Cứu hộ lưu động 24/7.
            </p>
            <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
              Chúng tôi đầu tư hệ thống cầu nâng tiêu chuẩn, máy chẩn đoán lỗi đa năng hiện đại cùng quy trình kiểm tra rõ ràng, gửi hình ảnh và bảng báo giá chi tiết để khách hàng duyệt trước khi tiến hành sửa chữa.
            </p>

            <div class="grid grid-cols-3 gap-3 pt-2">
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80 text-center">
                <div class="text-lg sm:text-2xl font-extrabold text-brand-red">100%</div>
                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Phụ tùng chính hãng</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80 text-center">
                <div class="text-lg sm:text-2xl font-extrabold text-brand-navy">24/7</div>
                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Cứu hộ khẩn cấp</div>
              </div>
              <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80 text-center">
                <div class="text-lg sm:text-2xl font-extrabold text-brand-red">99%</div>
                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Khách hàng hài lòng</div>
              </div>
            </div>

            <div class="pt-2 flex flex-wrap gap-3">
              <a href="#bao-gia-form" class="px-5 py-2.5 rounded-lg bg-brand-navy hover:bg-brand-blue text-white text-xs sm:text-sm font-bold transition">
                Đặt lịch bảo dưỡng
              </a>
              <a href="https://www.facebook.com/profile.php?id=61574016194288" target="_blank" rel="noopener noreferrer" class="px-5 py-2.5 rounded-lg border border-brand-navy text-brand-navy hover:bg-brand-navy hover:text-white text-xs sm:text-sm font-bold transition">
                Fanpage Facebook
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 5: DỊCH VỤ SỬA CHỮA (5 HẠNG MỤC CHÍNH & ẢNH DRIVE)
       - Thiết kế gọn đẹp, không gắn nhãn dán rối mắt trên trang chủ
       - Chữ danh mục nhỏ gọn, rõ ràng
  ====================================================================== -->
  <section id="dich-vu" class="py-8 md:py-12 bg-white border-y border-slate-200">
    <div class="ux-container">
      <div class="text-center max-w-2xl mx-auto mb-6 md:mb-8">
        <span class="text-xs font-bold uppercase tracking-widest text-brand-red">Giải pháp toàn diện cho xế yêu</span>
        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
          Dịch Vụ Sửa Chữa &amp; Bảo Dưỡng
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-2">
          Quy trình kỹ thuật chuẩn xác, đáp ứng đầy đủ các dòng xe du lịch, SUV, bán tải tại Đà Nẵng.
        </p>
      </div>

      <!-- Thanh danh mục dịch vụ nhỏ gọn nằm ngang -->
      <div class="flex items-center justify-start sm:justify-center gap-2 overflow-x-auto no-scrollbar pb-3 mb-5">
        <button type="button" onclick="filterServiceHighlight('all')" class="service-tab-btn active px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-brand-navy text-white transition">
          Tất cả dịch vụ (5)
        </button>
        <button type="button" onclick="filterServiceHighlight('bao-duong')" class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Bảo dưỡng định kỳ
        </button>
        <button type="button" onclick="filterServiceHighlight('dong-co')" class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Động cơ – Hộp số
        </button>
        <button type="button" onclick="filterServiceHighlight('gam-lai')" class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Gầm – Lái – Phanh
        </button>
        <button type="button" onclick="filterServiceHighlight('dien-lanh')" class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Điện – Điện lạnh
        </button>
        <button type="button" onclick="filterServiceHighlight('cuu-ho')" class="service-tab-btn px-3.5 py-1.5 rounded-full text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
          Cứu hộ 24/7
        </button>
      </div>

      <!-- Lưới 5 dịch vụ chính -->
      <div id="services-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-6">
        <!-- Dịch vụ 1: Bảo dưỡng định kỳ -->
        <article data-service-cat="bao-duong" class="service-card bg-slate-50 rounded-xl overflow-hidden border border-slate-200 flex flex-col hover:shadow-md transition">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1a3CRD0OD18IqYnifu1aszKoBytwDypd0=w900"
              onerror="handleDriveImgError(this, '1a3CRD0OD18IqYnifu1aszKoBytwDypd0', 900, 'BAO DUONG DINH KY')"
              alt="Bảo dưỡng định kỳ ô tô tại ĐÔNG NAM AUTO Service"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mb-2">
                Bảo dưỡng định kỳ
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...), kiểm tra tổng quát an toàn trước mỗi hành trình.
              </p>
            </div>
            <div class="pt-4 mt-4 border-t border-slate-200/80 flex items-center justify-between">
              <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ (5.000km - 40.000km)')" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition inline-flex items-center gap-1">
                <span>Yêu cầu báo giá</span>
                <span>→</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 2: Sửa chữa Động cơ – Hộp số -->
        <article data-service-cat="dong-co" class="service-card bg-slate-50 rounded-xl overflow-hidden border border-slate-200 flex flex-col hover:shadow-md transition">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX=w900"
              onerror="handleDriveImgError(this, '1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX', 900, 'SUA CHUA DONG CO HOP SO')"
              alt="Sửa chữa Động cơ - Hộp số ô tô"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mb-2">
                Sửa chữa Động cơ – Hộp số
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý triệt để tình trạng chảy nhớt, máy yếu, rung giật và hao xăng.
              </p>
            </div>
            <div class="pt-4 mt-4 border-t border-slate-200/80 flex items-center justify-between">
              <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition inline-flex items-center gap-1">
                <span>Yêu cầu báo giá</span>
                <span>→</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 3: Sửa chữa Hệ thống Gầm – Lái – Phanh -->
        <article data-service-cat="gam-lai" class="service-card bg-slate-50 rounded-xl overflow-hidden border border-slate-200 flex flex-col hover:shadow-md transition">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0=w900"
              onerror="handleDriveImgError(this, '1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0', 900, 'GAM LAI PHANH O TO')"
              alt="Sửa chữa Hệ thống Gầm - Lái - Phanh"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mb-2">
                Sửa chữa Hệ thống Gầm – Lái – Phanh
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn và xử lý tiếng kêu gầm xe.
              </p>
            </div>
            <div class="pt-4 mt-4 border-t border-slate-200/80 flex items-center justify-between">
              <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition inline-flex items-center gap-1">
                <span>Yêu cầu báo giá</span>
                <span>→</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 4: Điện – Điện lạnh ô tô -->
        <article data-service-cat="dien-lanh" class="service-card bg-slate-50 rounded-xl overflow-hidden border border-slate-200 flex flex-col hover:shadow-md transition">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ=w900"
              onerror="handleDriveImgError(this, '1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ', 900, 'DIEN DIEN LANH O TO')"
              alt="Điện - Điện lạnh ô tô"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mb-2">
                Điện – Điện lạnh ô tô
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa hệ thống khởi động/máy phát.
              </p>
            </div>
            <div class="pt-4 mt-4 border-t border-slate-200/80 flex items-center justify-between">
              <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition inline-flex items-center gap-1">
                <span>Yêu cầu báo giá</span>
                <span>→</span>
              </button>
            </div>
          </div>
        </article>

        <!-- Dịch vụ 5: Cứu hộ ô tô 24/7 -->
        <article data-service-cat="cuu-ho" class="service-card bg-slate-50 rounded-xl overflow-hidden border border-slate-200 flex flex-col hover:shadow-md transition">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514=w900"
              onerror="handleDriveImgError(this, '1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514', 900, 'CUU HO O TO 24/7')"
              alt="Cứu hộ ô tô 24/7 Đà Nẵng"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="text-base sm:text-lg font-bold text-brand-navy mb-2">
                Cứu hộ ô tô 24/7
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
                Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố nhanh chóng 24/7 tại Ngũ Hành Sơn và toàn khu vực Đà Nẵng.
              </p>
            </div>
            <div class="pt-4 mt-4 border-t border-slate-200/80 flex items-center justify-between">
              <a href="tel:0905647659" class="text-xs sm:text-sm font-bold text-brand-red hover:text-brand-navy transition inline-flex items-center gap-1">
                <span>Gọi cứu hộ: 0905.647.659</span>
                <span>→</span>
              </a>
            </div>
          </div>
        </article>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 6: PHỤ TÙNG & VẬT TƯ BẢO DƯỠNG CHÍNH HÃNG
       - Chia thành 2 cột trên điện thoại (grid-cols-2), 4 cột trên máy tính
       - Tên sản phẩm chuẩn thực tế, không tràn viền, không thiếu chữ, không nhãn dán
  ====================================================================== -->
  <section id="phu-tung" class="py-8 md:py-12">
    <div class="ux-container">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-3 mb-5">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-brand-red">Vật tư &amp; Linh kiện thay thế</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
            Phụ Tùng &amp; Dầu Nhớt Chính Hãng
          </h2>
        </div>

        <!-- Danh mục phụ tùng chữ nhỏ gọn 1 hàng -->
        <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-1">
          <button type="button" onclick="filterProducts('all', this)" class="prod-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-brand-navy text-white transition">
            Tất cả
          </button>
          <button type="button" onclick="filterProducts('dau-nhot', this)" class="prod-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-white border border-slate-200 text-slate-700 hover:border-brand-navy transition">
            Dầu nhớt
          </button>
          <button type="button" onclick="filterProducts('loc-xe', this)" class="prod-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-white border border-slate-200 text-slate-700 hover:border-brand-navy transition">
            Lọc nhớt &amp; Lọc gió
          </button>
          <button type="button" onclick="filterProducts('gam-phanh', this)" class="prod-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-white border border-slate-200 text-slate-700 hover:border-brand-navy transition">
            Phanh &amp; Giảm xóc
          </button>
          <button type="button" onclick="filterProducts('ac-quy', this)" class="prod-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-white border border-slate-200 text-slate-700 hover:border-brand-navy transition">
            Ắc quy &amp; Điện lạnh
          </button>
        </div>
      </div>

      <!-- Lưới sản phẩm: 2 cột trên điện thoại (grid-cols-2), 4 cột trên máy tính (lg:grid-cols-4) -->
      <div id="products-grid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4 md:gap-5">
        <!-- Sản phẩm được render từ JavaScript với tên sản phẩm thực tế chuẩn ngành ô tô -->
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 7: BẢNG GIÁ DỊCH VỤ THAM KHẢO
  ====================================================================== -->
  <section id="bang-gia" class="py-8 md:py-12 bg-white border-y border-slate-200">
    <div class="ux-container">
      <div class="text-center max-w-2xl mx-auto mb-6">
        <span class="text-xs font-bold uppercase tracking-widest text-brand-red">Minh bạch chi phí</span>
        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
          Bảng Giá Dịch Vụ Tham Khảo
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-1.5">
          Chi phí cụ thể phụ thuộc dòng xe và hạng mục thực tế. Gara luôn gửi báo giá chi tiết để khách duyệt trước khi làm.
        </p>
      </div>

      <div class="overflow-x-auto rounded-xl border border-slate-200 shadow-xs">
        <table class="w-full text-left border-collapse bg-white">
          <thead>
            <tr class="bg-brand-navy text-white text-xs sm:text-sm">
              <th class="py-3 px-3 sm:px-5 font-bold">Hạng mục dịch vụ</th>
              <th class="py-3 px-3 sm:px-5 font-bold hidden sm:table-cell">Chi tiết công việc</th>
              <th class="py-3 px-3 sm:px-5 font-bold whitespace-nowrap">Chi phí tham khảo</th>
              <th class="py-3 px-3 sm:px-5 font-bold text-right whitespace-nowrap">Đặt lịch</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-5 font-semibold text-brand-navy">Bảo dưỡng định kỳ cấp 5.000km – 10.000km</td>
              <td class="py-3 px-3 sm:px-5 text-slate-600 hidden sm:table-cell">Thay nhớt máy, lọc nhớt, vệ sinh lọc gió động cơ &amp; điều hòa, kiểm tra gầm phanh</td>
              <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 650.000đ</td>
              <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                <button type="button" onclick="selectQuoteService('Bảo dưỡng định kỳ cấp 5.000km - 10.000km')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">
                  Báo giá
                </button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-5 font-semibold text-brand-navy">Bảo dưỡng cấp lớn (40.000km – 80.000km)</td>
              <td class="py-3 px-3 sm:px-5 text-slate-600 hidden sm:table-cell">Thay dầu hộp số, dầu phanh, nước làm mát, bugi, vệ sinh kim phun &amp; họng ga</td>
              <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 2.450.000đ</td>
              <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                <button type="button" onclick="selectQuoteService('Bảo dưỡng cấp lớn 40.000km - 80.000km')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">
                  Báo giá
                </button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-5 font-semibold text-brand-navy">Chẩn đoán lỗi ECU &amp; Sửa chữa Động cơ – Hộp số</td>
              <td class="py-3 px-3 sm:px-5 text-slate-600 hidden sm:table-cell">Quét lỗi bằng máy chẩn đoán chuyên dụng, xử lý chảy nhớt, máy yếu, đại tu máy/số</td>
              <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Kiểm tra báo giá</td>
              <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                <button type="button" onclick="selectQuoteService('Sửa chữa Động cơ – Hộp số')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">
                  Báo giá
                </button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-5 font-semibold text-brand-navy">Bảo dưỡng phanh 4 bánh &amp; Cân chỉnh thước lái</td>
              <td class="py-3 px-3 sm:px-5 text-slate-600 hidden sm:table-cell">Vệ sinh bố thắng, bảo dưỡng ắc phanh, kiểm tra rô-tuyn, phuộc giảm xóc, cân lái</td>
              <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 450.000đ</td>
              <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                <button type="button" onclick="selectQuoteService('Sửa chữa Hệ thống Gầm – Lái – Phanh')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">
                  Báo giá
                </button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-5 font-semibold text-brand-navy">Vệ sinh dàn lạnh &amp; Bơm gas điều hòa R134a</td>
              <td class="py-3 px-3 sm:px-5 text-slate-600 hidden sm:table-cell">Kiểm tra áp suất lốc lạnh, vệ sinh dàn lạnh khử mùi, nạp gas lạnh tinh khiết</td>
              <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 550.000đ</td>
              <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                <button type="button" onclick="selectQuoteService('Điện – Điện lạnh ô tô')" class="px-3 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-xs font-semibold transition">
                  Báo giá
                </button>
              </td>
            </tr>
            <tr class="hover:bg-slate-50">
              <td class="py-3 px-3 sm:px-5 font-semibold text-brand-navy">Cứu hộ ô tô 24/7 (Kích bình, thay lốp, cẩu kéo)</td>
              <td class="py-3 px-3 sm:px-5 text-slate-600 hidden sm:table-cell">Hỗ trợ tận nơi 24/7 tại Ngũ Hành Sơn và toàn TP. Đà Nẵng</td>
              <td class="py-3 px-3 sm:px-5 font-bold text-brand-red whitespace-nowrap">Từ 200.000đ</td>
              <td class="py-3 px-3 sm:px-5 text-right whitespace-nowrap">
                <a href="tel:0905647659" class="inline-block px-3 py-1.5 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs font-semibold transition">
                  Gọi 24/7
                </a>
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 8: HÌNH ẢNH THỰC TẾ TẠI GARA (9 ẢNH DRIVE THỰC TẾ)
  ====================================================================== -->
  <section id="hinh-anh-gara" class="py-8 md:py-12">
    <div class="ux-container">
      <div class="text-center max-w-2xl mx-auto mb-6">
        <span class="text-xs font-bold uppercase tracking-widest text-brand-red">Cơ sở vật chất &amp; Hoạt động xưởng</span>
        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
          Hình Ảnh Thực Tế Tại Gara ĐÔNG NAM AUTO
        </h2>
        <p class="text-xs sm:text-sm text-slate-600 mt-1.5">
          Nhấn vào từng ảnh để xem kích thước lớn không gian xưởng dịch vụ tại 2 Bờ Quan 14, Ngũ Hành Sơn, Đà Nẵng.
        </p>
      </div>

      <div id="garage-gallery-grid" class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 sm:gap-4">
        <!-- 9 ảnh thực tế tại gara được render từ JS và hỗ trợ phóng to lightbox -->
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 9: DANH MỤC BÀI VIẾT & TIN TỨC TRANG CHỦ
       - Sử dụng 3 ảnh tin tức Google Drive chính xác bạn cung cấp
  ====================================================================== -->
  <section id="tin-tuc" class="py-8 md:py-12 bg-white border-y border-slate-200">
    <div class="ux-container">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-3 mb-6">
        <div>
          <span class="text-xs font-bold uppercase tracking-widest text-brand-red">Kiến thức chăm sóc xe</span>
          <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
            Tin Tức &amp; Cẩm Nang Bảo Dưỡng
          </h2>
        </div>

        <!-- Danh mục bài viết trang chủ gọn gàng -->
        <div class="flex items-center gap-1.5 sm:gap-2 overflow-x-auto no-scrollbar pb-1">
          <button type="button" onclick="filterArticles('all', this)" class="news-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-brand-navy text-white transition">
            Tất cả bài viết
          </button>
          <button type="button" onclick="filterArticles('bao-duong', this)" class="news-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            Kinh nghiệm bảo dưỡng
          </button>
          <button type="button" onclick="filterArticles('ky-thuat', this)" class="news-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            Sửa chữa kỹ thuật
          </button>
          <button type="button" onclick="filterArticles('an-toan', this)" class="news-cat-btn px-3 py-1.5 rounded-lg text-xs font-semibold whitespace-nowrap bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            Cẩm nang lái xe
          </button>
        </div>
      </div>

      <div id="articles-grid" class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6">
        <!-- 3 bài viết với 3 ảnh Google Drive được render từ JS -->
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 10: FORM YÊU CẦU BÁO GIÁ + FANPAGE + GOOGLE MAP TRANG CHỦ
       - Đưa trực tiếp Form yêu cầu & báo giá, Fanpage Facebook, và Google Map ra trang chủ
       - Xóa bỏ hoàn toàn nút xem thumbnail chia sẻ web
  ====================================================================== -->
  <section id="lien-he" class="py-8 md:py-12">
    <div class="ux-container">
      <div class="text-center max-w-2xl mx-auto mb-6 md:mb-8">
        <span class="text-xs font-bold uppercase tracking-widest text-brand-red">Kết nối trực tiếp 24/7</span>
        <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold text-brand-navy mt-1">
          Yêu Cầu Báo Giá – Fanpage – Bản Đồ Gara
        </h2>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 md:gap-6 items-stretch">
        <!-- Cột 1 (5 cột): Form yêu cầu & báo giá trang chủ -->
        <div id="bao-gia-form" class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 shadow-xs p-5 sm:p-6 flex flex-col justify-between">
          <div>
            <h3 class="text-lg sm:text-xl font-extrabold text-brand-navy">
              Gửi Yêu Cầu Tư Vấn &amp; Báo Giá
            </h3>
            <p class="text-xs sm:text-sm text-slate-600 mt-1 mb-4">
              Điền thông tin bên dưới, kỹ thuật viên ĐÔNG NAM AUTO Service sẽ gọi lại báo giá chi tiết trong 10 phút.
            </p>

            <form id="quote-request-form" onsubmit="handleQuoteSubmit(event)" class="space-y-3.5">
              <div>
                <label for="q-name" class="block text-xs font-bold text-slate-700 mb-1">Họ và tên khách hàng *</label>
                <input
                  id="q-name"
                  type="text"
                  required
                  placeholder="Nhập họ tên của bạn"
                  class="w-full h-10 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy"
                />
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="q-phone" class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input
                    id="q-phone"
                    type="tel"
                    required
                    placeholder="VD: 0905.647.659"
                    class="w-full h-10 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy"
                  />
                </div>
                <div>
                  <label for="q-car" class="block text-xs font-bold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                  <input
                    id="q-car"
                    type="text"
                    placeholder="VD: Mazda 3, Ford Ranger..."
                    class="w-full h-10 px-3.5 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy"
                  />
                </div>
              </div>

              <div>
                <label for="q-service" class="block text-xs font-bold text-slate-700 mb-1">Dịch vụ cần hỗ trợ</label>
                <select
                  id="q-service"
                  class="w-full h-10 px-3 text-sm rounded-lg border border-slate-300 bg-white focus:outline-none focus:border-brand-navy"
                >
                  <option value="Bảo dưỡng định kỳ (5.000km - 40.000km)">Bảo dưỡng định kỳ (5.000km - 40.000km)</option>
                  <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                  <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                  <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                  <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                  <option value="Tư vấn phụ tùng & vật tư">Tư vấn phụ tùng &amp; vật tư</option>
                </select>
              </div>

              <div>
                <label for="q-note" class="block text-xs font-bold text-slate-700 mb-1">Mô tả tình trạng xe hoặc phụ tùng cần báo giá</label>
                <textarea
                  id="q-note"
                  rows="3"
                  placeholder="Nhập tình trạng xe (ví dụ: xe đến mốc 10.000km, điều hòa mát yếu, kêu gầm...)"
                  class="w-full p-3 text-sm rounded-lg border border-slate-300 focus:outline-none focus:border-brand-navy"
                ></textarea>
              </div>

              <div class="pt-1 flex flex-col sm:flex-row gap-2.5">
                <button
                  type="submit"
                  class="flex-1 h-11 px-4 rounded-lg bg-brand-red hover:bg-brand-redDark text-white font-bold text-sm transition shadow-xs"
                >
                  Gửi yêu cầu báo giá
                </button>
                <a
                  href="https://zalo.me/0905647659"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="h-11 px-4 rounded-lg bg-[#0068FF] hover:bg-[#0054CC] text-white font-bold text-sm inline-flex items-center justify-center transition"
                >
                  Chat Zalo ngay
                </a>
              </div>
            </form>
          </div>
        </div>

        <!-- Cột 2 (3 cột): Fanpage Facebook ĐÔNG NAM AUTO Service ngoài trang chủ -->
        <div class="lg:col-span-3 bg-white rounded-2xl border border-slate-200 shadow-xs p-4 sm:p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-base sm:text-lg font-extrabold text-brand-navy">Fanpage Chính Thức</h3>
              <span class="text-xs font-semibold text-[#1877F2]">Facebook</span>
            </div>

            <!-- Thẻ nhận diện Fanpage ĐÔNG NAM AUTO Service -->
            <div class="rounded-xl overflow-hidden border border-slate-200 bg-slate-50 mb-3">
              <div class="relative h-28 w-full overflow-hidden bg-brand-navy">
                <img
                  src="https://lh3.googleusercontent.com/d/1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB=w700"
                  onerror="handleDriveImgError(this, '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', 700, 'DONG NAM AUTO FANPAGE')"
                  alt="Ảnh bìa Fanpage ĐÔNG NAM AUTO Service"
                  class="w-full h-full object-cover opacity-80"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                <div class="absolute bottom-2.5 left-3 right-3 flex items-center gap-2.5">
                  <img
                    src="https://lh3.googleusercontent.com/d/1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK=w200"
                    onerror="handleDriveImgError(this, '1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK', 200, 'LOGO')"
                    alt="Avatar Fanpage ĐÔNG NAM AUTO Service"
                    class="w-11 h-11 rounded-lg bg-white p-1 object-contain border border-white shadow-xs shrink-0"
                  />
                  <div class="min-w-0 text-white">
                    <div class="text-sm font-bold truncate">ĐÔNG NAM AUTO Service</div>
                    <div class="text-[11px] text-slate-200 truncate">Garage sửa chữa &amp; bảo dưỡng ô tô</div>
                  </div>
                </div>
              </div>

              <div class="p-3 space-y-2 text-xs text-slate-600">
                <p class="leading-relaxed">
                  Cập nhật hình ảnh sửa chữa thực tế hàng ngày, ưu đãi bảo dưỡng định kỳ và hỗ trợ cứu hộ 24/7 tại Đà Nẵng.
                </p>
                <div class="pt-1 flex items-center gap-2">
                  <a
                    href="https://www.facebook.com/profile.php?id=61574016194288"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex-1 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1464CC] text-white font-bold text-xs text-center transition"
                  >
                    Theo dõi Fanpage
                  </a>
                  <a
                    href="https://www.facebook.com/profile.php?id=61574016194288"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="py-2 px-3 rounded-lg bg-white border border-slate-300 hover:bg-slate-100 text-slate-700 font-semibold text-xs text-center transition"
                  >
                    Nhắn tin
                  </a>
                </div>
              </div>
            </div>

            <!-- Plugin nhúng trực tiếp Fanpage Facebook -->
            <div class="w-full overflow-hidden rounded-xl border border-slate-200 bg-slate-50">
              <iframe
                title="Fanpage ĐÔNG NAM AUTO Service"
                src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Fprofile.php%3Fid%3D61574016194288&tabs=timeline&width=340&height=210&small_header=true&adapt_container_width=true&hide_cover=false&show_facepile=false"
                width="100%"
                height="210"
                style="border:none;overflow:hidden;display:block;"
                scrolling="no"
                frameborder="0"
                allowfullscreen="true"
                allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
              ></iframe>
            </div>
          </div>
        </div>

        <!-- Cột 3 (4 cột): Bản đồ Google Map thực tế ngoài trang chủ -->
        <div class="lg:col-span-4 bg-white rounded-2xl border border-slate-200 shadow-xs p-4 sm:p-5 flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-3">
              <h3 class="text-base sm:text-lg font-extrabold text-brand-navy">Vị Trí Google Map</h3>
              <span class="text-xs font-semibold text-brand-red">Ngũ Hành Sơn</span>
            </div>

            <div class="rounded-xl overflow-hidden border border-slate-200 w-full h-64 sm:h-72 bg-slate-100">
              <iframe
                title="Bản đồ Google Map ĐÔNG NAM AUTO Service - 2 Bờ Quan 14, Ngũ Hành Sơn, Đà Nẵng"
                src="https://maps.google.com/maps?q=2%20B%E1%BB%9D%20Quan%2014%2C%20Ng%C5%A9%20H%C3%A0nh%20S%C6%A1n%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0;display:block;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>

            <div class="mt-3.5 space-y-2 text-xs sm:text-sm text-slate-700">
              <p class="font-semibold text-brand-navy">
                📍 Địa chỉ: <span class="font-normal text-slate-600">2 Bờ Quan 14, Phường Ngũ Hành Sơn, Thành phố Đà Nẵng</span>
              </p>
              <p class="font-semibold text-brand-navy">
                📞 Hotline / Zalo: <a href="tel:0905647659" class="text-brand-red font-bold hover:underline">0905.647.659</a>
              </p>
              <p class="font-semibold text-brand-navy">
                ⏰ Giờ mở cửa: <span class="font-normal text-slate-600">07:30 – 17:30 (Cứu hộ 24/7)</span>
              </p>
            </div>
          </div>

          <div class="pt-3 mt-3 border-t border-slate-100">
            <a
              href="https://www.google.com/maps/search/?api=1&query=2+B%E1%BB%9D+Quan+14%2C+Ng%C5%A9+H%C3%A0nh+S%C6%A1n%2C+%C4%90%C3%A0+N%E1%BA%B5ng"
              target="_blank"
              rel="noopener noreferrer"
              class="w-full py-2.5 px-4 rounded-lg bg-brand-navy hover:bg-brand-blue text-white font-bold text-xs sm:text-sm text-center block transition"
            >
              Mở chỉ đường trên Google Maps
            </a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- =====================================================================
       FLATSOME SECTION 11: FOOTER CHUẨN DOANH NGHIỆP
  ====================================================================== -->
  <footer class="bg-brand-dark text-slate-300 pt-10 pb-20 md:pb-10 border-t border-white/10">
    <div class="ux-container">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-8 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin Gara -->
        <div class="space-y-3">
          <div class="inline-flex items-center gap-2.5 bg-white rounded-xl px-3 py-1.5">
            <img
              src="https://lh3.googleusercontent.com/d/1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK=w400"
              onerror="handleDriveImgError(this, '1cXnh0KRcJgjK-tu7yuAf3k10X72dt6PK', 400, 'DONG NAM AUTO')"
              alt="Logo ĐÔNG NAM AUTO Service"
              class="h-9 w-auto max-w-[140px] object-contain"
            />
          </div>
          <h3 class="text-base font-extrabold text-white">GARAGE Ô TÔ ĐÔNG NAM AUTO SERVICE</h3>
          <p class="text-xs sm:text-sm text-slate-300 leading-relaxed">
            Chuyên bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh ô tô và cứu hộ giao thông 24/7 uy tín tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 text-xs sm:text-sm">
            <li>📍 Địa chỉ: 2 Bờ Quan 14, Phường Ngũ Hành Sơn, Thành phố Đà Nẵng</li>
            <li>📞 Hotline / Zalo: <a href="tel:0905647659" class="text-brand-gold font-bold hover:underline">0905.647.659</a></li>
            <li>🌐 Website: <span class="text-white font-medium">dongnamauto.com</span></li>
          </ul>
        </div>

        <!-- Cột 2: Danh mục dịch vụ -->
        <div>
          <h3 class="text-sm sm:text-base font-extrabold text-white uppercase tracking-wider mb-3">Dịch Vụ Sửa Chữa</h3>
          <ul class="space-y-2 text-xs sm:text-sm">
            <li><a href="#dich-vu" class="hover:text-brand-gold transition">• Bảo dưỡng định kỳ (5.000km – 40.000km)</a></li>
            <li><a href="#dich-vu" class="hover:text-brand-gold transition">• Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dich-vu" class="hover:text-brand-gold transition">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dich-vu" class="hover:text-brand-gold transition">• Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dich-vu" class="hover:text-brand-gold transition">• Cứu hộ ô tô 24/7 Đà Nẵng</a></li>
          </ul>
        </div>

        <!-- Cột 3: Liên kết nhanh -->
        <div>
          <h3 class="text-sm sm:text-base font-extrabold text-white uppercase tracking-wider mb-3">Liên Kết Nhanh</h3>
          <ul class="space-y-2 text-xs sm:text-sm">
            <li><a href="#trang-chu" class="hover:text-brand-gold transition">• Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-brand-gold transition">• Giới thiệu gara</a></li>
            <li><a href="#bang-gia" class="hover:text-brand-gold transition">• Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-gold transition">• Tin tức &amp; Cẩm nang xe</a></li>
            <li><a href="https://www.facebook.com/profile.php?id=61574016194288" target="_blank" rel="noopener noreferrer" class="hover:text-brand-gold transition">• Fanpage ĐÔNG NAM AUTO Service</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-slate-400 text-center sm:text-left">
        <p>© 2026 ĐÔNG NAM AUTO Service (dongnamauto.com). All rights reserved.</p>
        <p>2 Bờ Quan 14, Phường Ngũ Hành Sơn, Thành phố Đà Nẵng • Hotline: 0905.647.659</p>
      </div>
    </div>
  </footer>

  <!-- =====================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE
       - Tương thích mượt mà trên cả điện thoại và máy tính, không tràn viền
  ====================================================================== -->
  <div class="fixed right-3 bottom-3 sm:right-5 sm:bottom-5 z-50 flex flex-col items-end gap-2.5">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/profile.php?id=61574016194288"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook ĐÔNG NAM AUTO Service"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <svg class="w-5 h-5 shrink-0 fill-current" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
      </svg>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905647659"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.647.659"
      class="relative group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0054CC] text-white rounded-full shadow-lg p-2.5 sm:px-3.5 sm:py-2.5 transition"
    >
      <span class="absolute inset-0 rounded-full bg-[#0068FF] floating-ring -z-10"></span>
      <span class="w-5 h-5 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center shrink-0">Zalo</span>
      <span class="hidden sm:inline text-xs font-bold whitespace-nowrap">Zalo 0905.647.659</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0905647659"
      aria-label="Gọi Hotline 0905.647.659"
      class="relative group flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white rounded-full shadow-lg p-2.5 sm:px-4 sm:py-2.5 transition"
    >
      <span class="absolute inset-0 rounded-full bg-brand-red floating-ring -z-10"></span>
      <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="text-xs font-extrabold whitespace-nowrap">0905.647.659</span>
    </a>
  </div>

  <!-- =====================================================================
       MODAL THÔNG BÁO / XEM BÀI VIẾT / PHÓNG TO ẢNH (KHÔNG DÙNG ALERT)
  ====================================================================== -->
  <div id="custom-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/70 p-4" onclick="closeCustomModal(event)">
    <div class="bg-white rounded-2xl max-w-xl w-full overflow-hidden shadow-2xl border border-slate-200" onclick="event.stopPropagation()">
      <div class="flex items-center justify-between px-5 py-3.5 bg-brand-navy text-white">
        <h3 id="modal-title" class="text-sm sm:text-base font-bold truncate pr-3">Thông báo</h3>
        <button type="button" onclick="hideCustomModal()" class="w-8 h-8 rounded-full bg-white/15 hover:bg-brand-red text-white flex items-center justify-center transition">
          ✕
        </button>
      </div>
      <div id="modal-body" class="p-5 max-h-[75vh] overflow-y-auto text-sm text-slate-700 leading-relaxed">
      </div>
    </div>
  </div>

  <!-- =====================================================================
       JAVASCRIPT ĐIỀU KHIỂN SLIDER 3 GIÂY, DỮ LIỆU THỰC TẾ & TƯƠNG TÁC
  ====================================================================== -->
  <script>
    // 1. Dữ liệu Phụ tùng & Vật tư bảo dưỡng chính hãng (nghiên cứu chuẩn tên thực tế)
    const PRODUCTS_DATA = [
      {
        id: 1,
        cat: 'dau-nhot',
        name: 'Dầu nhớt Castrol Magnatec 5W-30 Full Synthetic (Can 4L)',
        spec: 'Bảo vệ động cơ ngay khi khởi động • Chu kỳ 10.000km',
        price: '780.000đ',
        svgType: 'oil'
      },
      {
        id: 2,
        cat: 'dau-nhot',
        name: 'Dầu nhớt Mobil 1 0W-40 Tổng Hợp Toàn Phần (Can 4L)',
        spec: 'Chuyên dụng xe Đức, Nhật, Hàn cao cấp • Chu kỳ 12.000km',
        price: '1.150.000đ',
        svgType: 'oil'
      },
      {
        id: 3,
        cat: 'loc-xe',
        name: 'Lọc nhớt động cơ Denso / Bosch chính hãng theo xe',
        spec: 'Màng lọc sợi tổng hợp giữ cặn mạt kim loại siêu mịn',
        price: '160.000đ',
        svgType: 'filter'
      },
      {
        id: 4,
        cat: 'loc-xe',
        name: 'Lọc gió điều hòa than hoạt tính Mann-Filter chính hãng',
        spec: 'Khử mùi, lọc bụi mịn PM2.5 bảo vệ dàn lạnh cabin',
        price: '290.000đ',
        svgType: 'airfilter'
      },
      {
        id: 5,
        cat: 'gam-phanh',
        name: 'Má phanh đĩa trước Bendix General CT chính hãng',
        spec: 'Êm ái, ít bụi phanh, chịu nhiệt cao chống mài mòn đĩa',
        price: '890.000đ',
        svgType: 'brake'
      },
      {
        id: 6,
        cat: 'gam-phanh',
        name: 'Phuộc giảm xóc KYB Excel-G nhập khẩu chính hãng',
        spec: 'Ổn định thân xe, triệt tiêu dao động trên đường xấu',
        price: '1.450.000đ',
        svgType: 'shock'
      },
      {
        id: 7,
        cat: 'ac-quy',
        name: 'Bình ắc quy khô miễn bảo dưỡng Varta / GS 12V-60Ah',
        spec: 'Khởi động mạnh mẽ, tuổi thọ cao • Hỗ trợ lắp tận nơi 24/7',
        price: '1.650.000đ',
        svgType: 'battery'
      },
      {
        id: 8,
        cat: 'ac-quy',
        name: 'Gas lạnh điều hòa ô tô DuPont R134a tinh khiết (Bình tiêu chuẩn)',
        spec: 'Làm lạnh sâu nhanh chóng, bảo vệ lốc lạnh & phớt kín',
        price: '450.000đ',
        svgType: 'gas'
      }
    ];

    // Hình minh họa SVG chuẩn kỹ thuật cho từng nhóm phụ tùng
    function getProductSvg(type) {
      const svgs = {
        oil: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                <rect x="28" y="24" width="44" height="62" rx="8" fill="#0B2C59"/>
                <rect x="38" y="12" width="16" height="12" rx="3" fill="#D9232E"/>
                <path d="M58 24H68C71 24 72 28 72 34V45H58V24Z" fill="#134385"/>
                <rect x="34" y="42" width="32" height="28" rx="4" fill="#FFFFFF"/>
                <circle cx="50" cy="54" r="6" fill="#D9232E"/>
                <rect x="38" y="63" width="24" height="3" rx="1.5" fill="#0B2C59"/>
              </svg>`,
        filter: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                  <rect x="26" y="22" width="48" height="58" rx="10" fill="#1E293B"/>
                  <ellipse cx="50" cy="22" rx="24" ry="7" fill="#94A3B8"/>
                  <circle cx="50" cy="22" r="7" fill="#0B2C59"/>
                  <rect x="32" y="40" width="36" height="20" rx="3" fill="#F59E0B"/>
                  <rect x="37" y="46" width="26" height="3" rx="1.5" fill="#0B2C59"/>
                  <rect x="37" y="52" width="18" height="3" rx="1.5" fill="#0B2C59"/>
                </svg>`,
        airfilter: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                     <rect x="18" y="28" width="64" height="44" rx="6" fill="#CBD5E1" stroke="#0B2C59" stroke-width="4"/>
                     <line x1="28" y1="30" x2="28" y2="70" stroke="#64748B" stroke-width="3"/>
                     <line x1="39" y1="30" x2="39" y2="70" stroke="#64748B" stroke-width="3"/>
                     <line x1="50" y1="30" x2="50" y2="70" stroke="#64748B" stroke-width="3"/>
                     <line x1="61" y1="30" x2="61" y2="70" stroke="#64748B" stroke-width="3"/>
                     <line x1="72" y1="30" x2="72" y2="70" stroke="#64748B" stroke-width="3"/>
                   </svg>`,
        brake: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                  <circle cx="50" cy="50" r="32" fill="#E2E8F0" stroke="#475569" stroke-width="4"/>
                  <circle cx="50" cy="50" r="12" fill="#0B2C59"/>
                  <path d="M62 24C74 30 80 42 78 56L64 52C65 44 61 37 54 33L62 24Z" fill="#D9232E"/>
                </svg>`,
        shock: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                  <rect x="44" y="14" width="12" height="36" rx="3" fill="#94A3B8"/>
                  <rect x="40" y="48" width="20" height="36" rx="4" fill="#0B2C59"/>
                  <path d="M35 28H65M35 36H65M35 44H65M35 52H65" stroke="#D9232E" stroke-width="4" stroke-linecap="round"/>
                  <circle cx="50" cy="86" r="5" fill="#1E293B"/>
                </svg>`,
        battery: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                    <rect x="18" y="30" width="64" height="46" rx="6" fill="#0B2C59"/>
                    <rect x="26" y="22" width="10" height="8" rx="2" fill="#D9232E"/>
                    <rect x="64" y="22" width="10" height="8" rx="2" fill="#94A3B8"/>
                    <path d="M53 40L43 54H51L47 66L57 52H49L53 40Z" fill="#F59E0B"/>
                  </svg>`,
        gas: `<svg class="w-20 h-20 sm:w-24 sm:h-24 mx-auto" viewBox="0 0 100 100" fill="none">
                <rect x="30" y="26" width="40" height="58" rx="12" fill="#0284C7"/>
                <rect x="44" y="14" width="12" height="12" rx="2" fill="#475569"/>
                <rect x="38" y="12" width="24" height="4" rx="2" fill="#D9232E"/>
                <rect x="36" y="44" width="28" height="20" rx="3" fill="#FFFFFF"/>
                <text x="50" y="57" text-anchor="middle" fill="#0B2C59" font-size="10" font-weight="bold">R134a</text>
              </svg>`
      };
      return svgs[type] || svgs.oil;
    }

    function renderProducts(filterCat = 'all', keyword = '') {
      const grid = document.getElementById('products-grid');
      if (!grid) return;

      const filtered = PRODUCTS_DATA.filter(item => {
        const matchCat = filterCat === 'all' || item.cat === filterCat;
        const matchKey = !keyword || item.name.toLowerCase().includes(keyword) || item.spec.toLowerCase().includes(keyword);
        return matchCat && matchKey;
      });

      if (filtered.length === 0) {
        grid.innerHTML = `<div class="col-span-2 md:col-span-4 text-center py-8 bg-white rounded-xl border border-slate-200 text-sm text-slate-500">Không tìm thấy phụ tùng phù hợp với từ khóa tìm kiếm.</div>`;
        return;
      }

      grid.innerHTML = filtered.map(item => `
        <div class="bg-white rounded-xl border border-slate-200 p-3 sm:p-4 flex flex-col justify-between hover:shadow-md transition">
          <div>
            <div class="bg-slate-50 rounded-lg py-4 px-2 mb-3 flex items-center justify-center border border-slate-100">
              ${getProductSvg(item.svgType)}
            </div>
            <h3 class="text-xs sm:text-sm font-bold text-brand-navy leading-snug break-words min-h-[2.6rem]">
              ${item.name}
            </h3>
            <p class="text-[11px] sm:text-xs text-slate-500 mt-1 leading-relaxed break-words">
              ${item.spec}
            </p>
          </div>
          <div class="pt-3 mt-3 border-t border-slate-100 flex items-center justify-between gap-1.5">
            <span class="text-xs sm:text-sm font-extrabold text-brand-red whitespace-nowrap">${item.price}</span>
            <button
              type="button"
              onclick="selectQuoteService('Đặt mua / Thay thế: ${item.name}')"
              class="px-2.5 py-1.5 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11px] sm:text-xs font-semibold whitespace-nowrap transition"
            >
              Đặt lịch thay
            </button>
          </div>
        </div>
      `).join('');
    }

    function filterProducts(cat, btnEl) {
      document.querySelectorAll('.prod-cat-btn').forEach(btn => {
        btn.classList.remove('bg-brand-navy', 'text-white');
        btn.classList.add('bg-white', 'border', 'border-slate-200', 'text-slate-700');
      });
      if (btnEl) {
        btnEl.classList.remove('bg-white', 'border', 'border-slate-200', 'text-slate-700');
        btnEl.classList.add('bg-brand-navy', 'text-white');
      }
      renderProducts(cat);
    }

    // 2. Dữ liệu 15 ảnh thực tế tại Gara ĐÔNG NAM AUTO Service (bao gồm 3 ảnh nổi bật mới thêm)
    const GARAGE_PHOTOS = [
      { localSrc: '907779157_5559914287567495_2325643443309126445_n.jpg', id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Hoạt động tiếp nhận & chăm sóc xe chuyên nghiệp tại ĐÔNG NAM AUTO Service' },
      { localSrc: '492115532_122125756874800539_8215986721880028841_n.jpg', id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Sửa chữa động cơ, gầm lái và bảo dưỡng định kỳ chuẩn kỹ thuật' },
      { localSrc: '485654837_122111841350800539_3833406617327135206_n.jpg', id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Không gian xưởng dịch vụ ĐÔNG NAM AUTO Service tại Ngũ Hành Sơn, Đà Nẵng' },
      { id: '1jExzF72wBtUtRnMLuPbChR_xIO2amiqy', caption: 'Khu vực tiếp nhận & bảo dưỡng xe tại ĐÔNG NAM AUTO Service' },
      { id: '1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu', caption: 'Hệ thống cầu nâng sửa chữa chuyên dụng tại xưởng' },
      { id: '19FKSSFk_7mhto7FhTzZSajWCLP2X7oby', caption: 'Không gian xưởng dịch vụ rộng rãi tại 2 Bờ Quan 14, Ngũ Hành Sơn' },
      { id: '1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB', caption: 'Kỹ thuật viên kiểm tra và bảo dưỡng hệ thống động cơ' },
      { id: '1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r', caption: 'Kiểm tra hệ thống gầm, lái và phanh an toàn cho khách hàng' },
      { id: '1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY', caption: 'Chẩn đoán lỗi điện tử và bảo dưỡng điều hòa ô tô' },
      { id: '1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr', caption: 'Thay nhớt, lọc nhớt và phụ tùng chính hãng theo quy trình' },
      { id: '1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN', caption: 'Đội ngũ thợ lành nghề tận tâm chăm sóc từng chi tiết xe' },
      { id: '1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z', caption: 'Bàn giao xe hoàn thiện sạch sẽ cho khách hàng tại Đà Nẵng' },
      { id: '1f93MBQMoJ_jFWjjI1pblzqNErw0eTQy-', caption: 'Hoạt động sửa chữa & bảo dưỡng thực tế tại ĐÔNG NAM AUTO Service' },
      { id: '1yuTzt7ur1hbgcSvlrWQakKmalmSTbNIY', caption: 'Trang thiết bị kiểm tra và chăm sóc xe chuyên nghiệp tại xưởng' },
      { id: '1Qa3d_8qJG7aEWPvRO41WNsfK7IqLbArp', caption: 'Không gian tiếp nhận và phục vụ khách hàng tận tâm tại Đà Nẵng' }
    ];

    function renderGarageGallery() {
      const grid = document.getElementById('garage-gallery-grid');
      if (!grid) return;

      grid.innerHTML = GARAGE_PHOTOS.map((photo, index) => {
        const imgSrc = photo.localSrc ? photo.localSrc : `https://lh3.googleusercontent.com/d/${photo.id}=w900`;
        return `
        <div
          onclick="openPhotoLightbox(${index})"
          class="group relative rounded-xl overflow-hidden border border-slate-200 bg-slate-100 aspect-[4/3] cursor-pointer shadow-xs"
        >
          <img
            src="${imgSrc}"
            onerror="handleDriveImgError(this, '${photo.id}', 900, 'HINH ANH THUC TE GARA')"
            alt="${photo.caption}"
            loading="lazy"
            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
          />
          <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/80 via-black/40 to-transparent p-2.5 sm:p-3">
            <p class="text-[11px] sm:text-xs font-medium text-white line-clamp-2">${photo.caption}</p>
          </div>
        </div>
      `;
      }).join('');
    }

    function openPhotoLightbox(index) {
      const photo = GARAGE_PHOTOS[index];
      if (!photo) return;
      const imgSrc = photo.localSrc ? photo.localSrc : `https://lh3.googleusercontent.com/d/${photo.id}=w1400`;
      showCustomModal(
        'Hình ảnh thực tế tại Gara ĐÔNG NAM AUTO Service',
        `<div class="space-y-3">
          <img
            src="${imgSrc}"
            onerror="handleDriveImgError(this, '${photo.id}', 1400, 'DONG NAM AUTO SERVICE')"
            alt="${photo.caption}"
            class="w-full h-auto rounded-xl border border-slate-200"
          />
          <p class="text-sm font-semibold text-brand-navy">${photo.caption}</p>
          <p class="text-xs text-slate-500">Địa chỉ: 2 Bờ Quan 14, Phường Ngũ Hành Sơn, Thành phố Đà Nẵng • Hotline: 0905.647.659</p>
        </div>`
      );
    }

    // 3. Dữ liệu 3 bài viết Tin tức với 3 ảnh Google Drive chính xác bạn cung cấp
    const ARTICLES_DATA = [
      {
        id: 1,
        cat: 'bao-duong',
        catLabel: 'Kinh nghiệm bảo dưỡng',
        date: '15/11/2026',
        imgId: '1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1',
        title: 'Lịch Bảo Dưỡng Ô Tô Định Kỳ 5.000km – 40.000km Chủ Xe Cần Nhớ',
        excerpt: 'Tuân thủ đúng các mốc thay nhớt máy, lọc nhớt, lọc gió và kiểm tra phanh gầm giúp động cơ bền bỉ, tiết kiệm nhiên liệu và tránh hư hỏng nặng.',
        content: `<p class="mb-3">Bảo dưỡng định kỳ đúng mốc kilomet là chìa khóa giúp chiếc xe của bạn vận hành êm ái và giữ giá trị lâu dài:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Mốc 5.000 km:</strong> Thay dầu nhớt động cơ, kiểm tra nước làm mát, nước rửa kính, áp suất lốp và hệ thống đèn chiếu sáng.</li>
            <li><strong>Mốc 10.000 km:</strong> Thay nhớt máy + lọc nhớt chính hãng, vệ sinh lọc gió động cơ, lọc gió điều hòa và đảo lốp.</li>
            <li><strong>Mốc 40.000 km:</strong> Thay lọc nhiên liệu, thay dầu phanh, dầu trợ lực lái, kiểm tra toàn diện hệ thống treo, rô-tuyn và bảo dưỡng phanh 4 bánh.</li>
          </ul>
          <p>Liên hệ <strong>ĐÔNG NAM AUTO Service (0905.647.659)</strong> tại 2 Bờ Quan 14, Ngũ Hành Sơn, Đà Nẵng để được kiểm tra miễn phí 19 hạng mục an toàn.</p>`
      },
      {
        id: 2,
        cat: 'ky-thuat',
        catLabel: 'Sửa chữa kỹ thuật',
        date: '02/11/2026',
        imgId: '1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1',
        title: 'Dấu Hiệu Nhận Biết Hệ Thống Điều Hòa Ô Tô Cần Vệ Sinh & Bơm Gas',
        excerpt: 'Điều hòa làm lạnh chậm, có mùi ẩm mốc hoặc lốc lạnh đóng ngắt liên tục là những cảnh báo cần kiểm tra dàn lạnh và nạp gas R134a kịp thời.',
        content: `<p class="mb-3">Thời tiết nắng nóng tại miền Trung khiến hệ thống điều hòa ô tô hoạt động với cường độ cao. Bạn nên đưa xe đi kiểm tra khi gặp các dấu hiệu sau:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li>Gió thổi ra yếu hoặc không mát sâu dù đã chỉnh nhiệt độ thấp nhất.</li>
            <li>Khoang nội thất xuất hiện mùi hôi khó chịu khi vừa bật điều hòa.</li>
            <li>Có tiếng kêu lạ từ khu vực lốc lạnh hoặc quạt dàn nóng.</li>
          </ul>
          <p>Tại <strong>ĐÔNG NAM AUTO Service</strong>, chúng tôi sử dụng máy chẩn đoán áp suất gas chuyên dụng, vệ sinh dàn lạnh sạch khuẩn và nạp gas tinh khiết đúng tiêu chuẩn nhà sản xuất.</p>`
      },
      {
        id: 3,
        cat: 'an-toan',
        catLabel: 'Cẩm nang lái xe',
        date: '20/10/2026',
        imgId: '1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI',
        title: 'Cách Xử Lý Nhanh Khi Ô Tô Hết Bình Ắc Quy Hoặc Gặp Sự Cố Dọc Đường',
        excerpt: 'Bình tĩnh bật đèn cảnh báo nguy hiểm, đặt biển báo từ xa và liên hệ ngay đội cứu hộ 24/7 ĐÔNG NAM AUTO để được kích bình, thay lốp tận nơi.',
        content: `<p class="mb-3">Khi xe đột ngột không đề nổ được do hết bình ắc quy hoặc xịt lốp giữa đường, bạn hãy thực hiện ngay 3 bước an toàn:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Bước 1:</strong> Đưa xe sát vào lề đường an toàn và bật ngay đèn cảnh báo nguy hiểm (Hazard).</li>
            <li><strong>Bước 2:</strong> Không cố gắng đề máy nhiều lần liên tục vì có thể làm hỏng củ đề hoặc hộp đen ECU.</li>
            <li><strong>Bước 3:</strong> Gọi ngay <strong>Hotline Cứu hộ 24/7 ĐÔNG NAM AUTO: 0905.647.659</strong> để kỹ thuật viên có mặt kích bình, thay lốp dự phòng hoặc cẩu kéo xe về xưởng nhanh nhất.</li>
          </ul>`
      }
    ];

    function renderArticles(cat = 'all') {
      const grid = document.getElementById('articles-grid');
      if (!grid) return;

      const list = ARTICLES_DATA.filter(a => cat === 'all' || a.cat === cat);

      grid.innerHTML = list.map(article => `
        <article class="bg-slate-50 rounded-xl overflow-hidden border border-slate-200 flex flex-col hover:shadow-md transition">
          <div class="aspect-[16/10] w-full overflow-hidden bg-slate-200">
            <img
              src="https://lh3.googleusercontent.com/d/${article.imgId}=w900"
              onerror="handleDriveImgError(this, '${article.imgId}', 900, 'TIN TUC DONG NAM AUTO')"
              alt="${article.title}"
              class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
            />
          </div>
          <div class="p-4 sm:p-5 flex-1 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] font-semibold text-slate-500 mb-2">
                <span class="text-brand-red">${article.catLabel}</span>
                <span>${article.date}</span>
              </div>
              <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug mb-2">
                ${article.title}
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed line-clamp-3">
                ${article.excerpt}
              </p>
            </div>
            <div class="pt-4 mt-4 border-t border-slate-200/80">
              <button type="button" onclick="openArticleModal(${article.id})" class="text-xs sm:text-sm font-bold text-brand-navy hover:text-brand-red transition">
                Đọc chi tiết →
              </button>
            </div>
          </div>
        </article>
      `).join('');
    }

    function filterArticles(cat, btnEl) {
      document.querySelectorAll('.news-cat-btn').forEach(btn => {
        btn.classList.remove('bg-brand-navy', 'text-white');
        btn.classList.add('bg-slate-100', 'text-slate-700');
      });
      if (btnEl) {
        btnEl.classList.remove('bg-slate-100', 'text-slate-700');
        btnEl.classList.add('bg-brand-navy', 'text-white');
      }
      renderArticles(cat);
    }

    function openArticleModal(id) {
      const article = ARTICLES_DATA.find(a => a.id === id);
      if (!article) return;
      showCustomModal(
        article.title,
        `<div class="space-y-3">
          <img
            src="https://lh3.googleusercontent.com/d/${article.imgId}=w1000"
            onerror="handleDriveImgError(this, '${article.imgId}', 1000, 'TIN TUC')"
            alt="${article.title}"
            class="w-full h-52 object-cover rounded-xl border border-slate-200"
          />
          <div class="text-xs font-semibold text-brand-red">${article.catLabel} • ${article.date}</div>
          <div class="text-sm text-slate-700 leading-relaxed">${article.content}</div>
        </div>`
      );
    }

    // 4. Điều khiển Banner Slider tự trượt 3 giây (3000ms) + hỗ trợ vuốt trên điện thoại
    let currentSlide = 0;
    let slideInterval = null;

    function getTotalSlides() {
      return document.querySelectorAll('.banner-slide').length || 3;
    }

    function updateSlideUI() {
      const slides = document.querySelectorAll('.banner-slide');
      const dots = document.querySelectorAll('.slider-dot');
      slides.forEach((slide, idx) => {
        slide.classList.toggle('active', idx === currentSlide);
      });
      dots.forEach((dot, idx) => {
        if (idx === currentSlide) {
          dot.classList.remove('w-2.5', 'bg-white/60');
          dot.classList.add('w-6', 'bg-brand-red');
        } else {
          dot.classList.remove('w-6', 'bg-brand-red');
          dot.classList.add('w-2.5', 'bg-white/60');
        }
      });
    }

    function nextSlide() {
      const total = getTotalSlides();
      currentSlide = (currentSlide + 1) % total;
      updateSlideUI();
      resetSlideTimer();
    }

    function prevSlide() {
      const total = getTotalSlides();
      currentSlide = (currentSlide - 1 + total) % total;
      updateSlideUI();
      resetSlideTimer();
    }

    function goToSlide(index) {
      const total = getTotalSlides();
      currentSlide = ((index % total) + total) % total;
      updateSlideUI();
      resetSlideTimer();
    }

    function resetSlideTimer() {
      if (slideInterval) clearInterval(slideInterval);
      slideInterval = setInterval(() => {
        const total = getTotalSlides();
        currentSlide = (currentSlide + 1) % total;
        updateSlideUI();
      }, 3000); // Tự động trượt mỗi 3 giây (3000ms)
    }

    // Vuốt cảm ứng trên điện thoại cho Banner
    function setupBannerTouch() {
      const slider = document.getElementById('hero-slider');
      if (!slider) return;
      let startX = 0;
      slider.addEventListener('touchstart', (e) => {
        startX = e.changedTouches[0].screenX;
      }, { passive: true });
      slider.addEventListener('touchend', (e) => {
        const endX = e.changedTouches[0].screenX;
        if (startX - endX > 40) nextSlide();
        if (endX - startX > 40) prevSlide();
      }, { passive: true });
    }

    // 5. Lọc dịch vụ & Tìm kiếm trên Header
    function filterServiceHighlight(cat) {
      document.querySelectorAll('.service-tab-btn').forEach(btn => {
        const isActive = (btn.getAttribute('onclick') || '').includes(`'${cat}'`);
        btn.classList.toggle('bg-brand-navy', isActive);
        btn.classList.toggle('text-white', isActive);
        btn.classList.toggle('bg-slate-100', !isActive);
        btn.classList.toggle('text-slate-700', !isActive);
      });
      const cards = document.querySelectorAll('.service-card');
      cards.forEach(card => {
        if (cat === 'all' || card.dataset.serviceCat === cat) {
          card.style.display = 'flex';
        } else {
          card.style.display = 'none';
        }
      });
    }

    function handleSearchSubmit(e) {
      e.preventDefault();
      const input = document.getElementById('header-search-input');
      const kw = (input ? input.value : '').trim().toLowerCase();
      renderProducts('all', kw);
      const target = document.getElementById('phu-tung');
      if (target) target.scrollIntoView({ behavior: 'smooth' });
    }

    // 6. Điền sẵn dịch vụ vào Form Báo Giá
    function selectQuoteService(serviceName) {
      const selectEl = document.getElementById('q-service');
      const noteEl = document.getElementById('q-note');
      if (selectEl) {
        let matched = false;
        for (let i = 0; i < selectEl.options.length; i++) {
          if (serviceName.includes(selectEl.options[i].value) || selectEl.options[i].value.includes(serviceName)) {
            selectEl.selectedIndex = i;
            matched = true;
            break;
          }
        }
        if (!matched && noteEl) {
          noteEl.value = 'Tôi cần tư vấn & báo giá: ' + serviceName;
        }
      }
      const formSection = document.getElementById('bao-gia-form');
      if (formSection) formSection.scrollIntoView({ behavior: 'smooth' });
    }

    // 7. Gửi Form Yêu Cầu Báo Giá (hiển thị hộp thoại xác nhận chuyên nghiệp, không dùng alert)
    function handleQuoteSubmit(e) {
      e.preventDefault();
      const name = document.getElementById('q-name').value.trim();
      const phone = document.getElementById('q-phone').value.trim();
      const car = document.getElementById('q-car').value.trim() || 'Chưa cung cấp';
      const service = document.getElementById('q-service').value;
      const note = document.getElementById('q-note').value.trim() || 'Không có ghi chú thêm';

      showCustomModal(
        'Gửi Yêu Cầu Báo Giá Thành Công!',
        `<div class="space-y-3">
          <div class="p-3.5 rounded-xl bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium">
            Cảm ơn <strong>${name}</strong> đã tin tưởng <strong>ĐÔNG NAM AUTO Service</strong>! Kỹ thuật viên của chúng tôi sẽ liên hệ lại số <strong>${phone}</strong> trong tối đa 10 phút.
          </div>
          <div class="bg-slate-50 p-3.5 rounded-xl border border-slate-200 text-xs sm:text-sm space-y-1.5">
            <p><strong>Dòng xe:</strong> ${car}</p>
            <p><strong>Dịch vụ:</strong> ${service}</p>
            <p><strong>Ghi chú:</strong> ${note}</p>
            <p><strong>Địa chỉ xưởng:</strong> 2 Bờ Quan 14, Phường Ngũ Hành Sơn, Đà Nẵng</p>
          </div>
          <div class="flex gap-2.5 pt-1">
            <a href="tel:0905647659" class="flex-1 py-2.5 rounded-lg bg-brand-red text-white font-bold text-xs sm:text-sm text-center">Gọi ngay 0905.647.659</a>
            <button type="button" onclick="hideCustomModal()" class="px-4 py-2.5 rounded-lg bg-slate-200 text-slate-800 font-semibold text-xs sm:text-sm">Đóng</button>
          </div>
        </div>`
      );
      e.target.reset();
    }

    // 8. Điều khiển Menu Mobile & Modal
    function toggleMobileMenu() {
      const panel = document.getElementById('mobile-menu-panel');
      const iconOpen = document.getElementById('mobile-menu-icon-open');
      const iconClose = document.getElementById('mobile-menu-icon-close');
      const isHidden = panel.classList.contains('hidden');
      panel.classList.toggle('hidden', !isHidden);
      iconOpen.classList.toggle('hidden', isHidden);
      iconClose.classList.toggle('hidden', !isHidden);
    }

    function closeMobileMenu() {
      const panel = document.getElementById('mobile-menu-panel');
      const iconOpen = document.getElementById('mobile-menu-icon-open');
      const iconClose = document.getElementById('mobile-menu-icon-close');
      panel.classList.add('hidden');
      iconOpen.classList.remove('hidden');
      iconClose.classList.add('hidden');
    }

    function showCustomModal(title, htmlContent) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-body').innerHTML = htmlContent;
      const modal = document.getElementById('custom-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function hideCustomModal() {
      const modal = document.getElementById('custom-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function closeCustomModal(e) {
      if (e.target && e.target.id === 'custom-modal') hideCustomModal();
    }

    // Khởi tạo toàn bộ giao diện khi tải trang
    function initPage() {
      renderProducts('all');
      renderGarageGallery();
      renderArticles('all');
      updateSlideUI();
      resetSlideTimer();
      setupBannerTouch();
    }

    if (document.readyState === 'loading') {
      window.addEventListener('DOMContentLoaded', initPage);
    } else {
      initPage();
    }
  </script>
</body>
</html>
