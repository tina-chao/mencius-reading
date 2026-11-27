<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>孟子選讀｜互動學習地圖與閱讀測驗</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Noto+Serif+TC:wght@500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'PingFang TC', 'Microsoft JhengHei', 'sans-serif'],
            serif: ['Noto Serif TC', 'PMingLiU', 'serif'],
          },
          colors: {
            paper: '#FAF8F5',
            ink: '#262B28',
            sage: {
              50: '#F2F7F5',
              100: '#E0ECE7',
              200: '#C2DCD2',
              600: '#3B6E5C',
              700: '#2E5749',
              800: '#24453A',
            },
            ochre: {
              50: '#FDF8EE',
              100: '#F9EDD2',
              200: '#F1D9A5',
              600: '#B4691E',
              700: '#8F5014',
            }
          }
        }
      }
    };
  </script>
  <style>
    html {
      scroll-behavior: smooth;
    }
    body {
      background-color: #FAF8F5;
      color: #262B28;
    }
    /* 可點擊注釋詞彙樣式 */
    .anno-word {
      cursor: pointer;
      border-bottom: 2px dashed #B4691E;
      background-color: rgba(253, 248, 238, 0.9);
      padding: 0 3px;
      margin: 0 1px;
      border-radius: 4px;
      transition: all 0.2s ease;
      font-weight: 600;
      color: #8F5014;
    }
    .anno-word:hover,
    .anno-word.active {
      background-color: #F9EDD2;
      border-bottom-style: solid;
      color: #6B390B;
      box-shadow: 0 2px 6px rgba(180, 105, 30, 0.18);
    }
    /* 典籍按鈕懸浮質感 */
    .codex-card {
      transition: transform 0.2s cubic-bezier(0.16, 1, 0.3, 1), box-shadow 0.2s ease, border-color 0.2s ease;
    }
    .codex-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px -6px rgba(38, 43, 40, 0.1);
    }
    /* 浮動注釋氣泡框動畫 */
    @keyframes popIn {
      0% {
        opacity: 0;
        transform: translateY(6px) scale(0.97);
      }
      100% {
        opacity: 1;
        transform: translateY(0) scale(1);
      }
    }
    .popover-animate {
      animation: popIn 0.18s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col antialiased selection:bg-ochre-100 selection:text-ochre-700">

  <!-- 頂部固定導覽列 -->
  <header class="sticky top-0 z-30 bg-white/95 backdrop-blur border-b border-stone-200/80 shadow-2xs">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between gap-3">
      <!-- 品牌與返回學習地圖入口 -->
      <button type="button" onclick="switchView('map')" class="flex items-center gap-2.5 min-w-0 text-left group cursor-pointer">
        <div class="w-9 h-9 rounded-xl bg-sage-600 group-hover:bg-sage-700 text-white flex items-center justify-center font-serif font-bold text-lg shrink-0 shadow-2xs transition">
          孟
        </div>
        <div class="truncate">
          <h1 class="font-serif font-bold text-base sm:text-lg text-ink group-hover:text-sage-700 truncate transition">孟子選讀學習地圖</h1>
          <p class="text-xs text-stone-500 hidden sm:block">《生於憂患死於安樂》延伸閱讀・自由探索練習</p>
        </div>
      </button>

      <!-- 視圖快速切換按鈕 -->
      <div class="flex items-center gap-2 sm:gap-3 shrink-0">
        <button
          type="button"
          id="nav-map-btn"
          onclick="switchView('map')"
          class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-sage-50 text-sage-700 border border-sage-200 transition cursor-pointer"
        >
          學習地圖
        </button>
        <button
          type="button"
          id="nav-report-btn"
          onclick="openReportView()"
          class="px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-stone-100 text-stone-700 border border-stone-200 transition cursor-pointer"
        >
          評量分析
        </button>

        <!-- 整體作答進度指示 -->
        <div class="hidden md:flex items-center gap-2.5 pl-2 border-l border-stone-200">
          <div class="text-right">
            <div class="text-[11px] text-stone-500">總作答進度</div>
            <div id="header-progress-text" class="text-xs font-bold text-sage-700">0 / 27 題</div>
          </div>
          <div class="w-20 h-2 bg-stone-200 rounded-full overflow-hidden">
            <div id="header-progress-bar" class="h-full bg-sage-600 rounded-full transition-all duration-300" style="width: 0%"></div>
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- 主要內容容器 -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

    <!-- =========================================================
         視圖一：學習地圖入口 (#view-map)
         ========================================================= -->
    <div id="view-map" class="space-y-8">

      <!-- 學生資料與整體閱讀進度儀表板 -->
      <section class="bg-white rounded-2xl border border-stone-200/90 shadow-2xs p-5 sm:p-7 space-y-6">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="space-y-1.5 max-w-xl">
            <div class="inline-flex items-center gap-2 px-2.5 py-0.5 rounded-full bg-ochre-50 text-ochre-700 border border-ochre-200/80 text-xs font-semibold">
              <span>自由探索・形成性學習模式</span>
            </div>
            <h2 class="text-xl sm:text-2xl font-serif font-bold text-ink">
              孟子九篇經典閱讀地圖
            </h2>
            <p class="text-sm text-stone-600 leading-relaxed">
              請自由點選下方任一典籍按鈕進入閱讀與練習。系統會即時記錄你的學習進度，你可隨時依據當下進度點擊地圖下方的<strong>「進行評量分析」</strong>檢視個人語文能力診斷。
            </p>
          </div>

          <!-- 學生基本資料輸入（非強制阻擋，方便報表具名） -->
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 w-full lg:w-auto lg:min-w-[440px]">
            <div>
              <label for="student-class" class="block text-xs font-semibold text-stone-600 mb-1">班級</label>
              <input type="text" id="student-class" placeholder="例：801" class="w-full px-3.5 py-2 rounded-xl border border-stone-300 bg-paper/50 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-sage-600/30 focus:border-sage-600 transition" />
            </div>
            <div>
              <label for="student-seat" class="block text-xs font-semibold text-stone-600 mb-1">座號</label>
              <input type="text" id="student-seat" placeholder="例：05" class="w-full px-3.5 py-2 rounded-xl border border-stone-300 bg-paper/50 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-sage-600/30 focus:border-sage-600 transition" />
            </div>
            <div>
              <label for="student-name" class="block text-xs font-semibold text-stone-600 mb-1">姓名</label>
              <input type="text" id="student-name" placeholder="請輸入姓名" class="w-full px-3.5 py-2 rounded-xl border border-stone-300 bg-paper/50 text-sm focus:bg-white focus:outline-none focus:ring-2 focus:ring-sage-600/30 focus:border-sage-600 transition" />
            </div>
          </div>
        </div>

        <!-- 學生即時閱讀進度條區 -->
        <div class="pt-5 border-t border-stone-200/80 grid grid-cols-1 md:grid-cols-12 gap-4 items-center">
          <div class="md:col-span-8 space-y-2">
            <div class="flex flex-wrap items-center justify-between gap-2 text-sm">
              <span class="font-bold text-ink flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-sage-600"></span>
                目前學習探索進度
              </span>
              <span id="map-progress-label" class="text-xs sm:text-sm font-semibold text-sage-700">
                已探索 0 / 9 篇典籍・已完成 0 / 27 題（0%）
              </span>
            </div>
            <div class="w-full h-3 bg-stone-100 rounded-full overflow-hidden border border-stone-200/70">
              <div id="map-progress-bar" class="h-full bg-gradient-to-r from-sage-600 to-emerald-500 rounded-full transition-all duration-500" style="width: 0%"></div>
            </div>
          </div>

          <div class="md:col-span-4 flex items-center justify-start md:justify-end gap-4 text-xs text-stone-500">
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-stone-300"></span>未開啟</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>練習中</span>
            <span class="inline-flex items-center gap-1.5"><span class="w-2.5 h-2.5 rounded-full bg-sage-600"></span>已完成</span>
          </div>
        </div>
      </section>

      <!-- 九篇典籍按鈕網格區 -->
      <section aria-label="孟子選讀典籍列表" class="space-y-4">
        <div class="flex items-center justify-between">
          <h3 class="text-base sm:text-lg font-bold text-ink flex items-center gap-2">
            <span class="w-1.5 h-5 bg-ochre-600 rounded-full inline-block"></span>
            請點選典籍開始閱讀與測驗
          </h3>
          <span class="text-xs text-stone-500">點擊卡片進入單篇「左文右題」模式</span>
        </div>

        <div id="codex-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4 sm:gap-5"></div>
      </section>

      <!-- 學習地圖下方：評量分析入口區 -->
      <section class="bg-white rounded-2xl border-2 border-sage-600/25 shadow-xs p-6 sm:p-8 flex flex-col md:flex-row items-center justify-between gap-6">
        <div class="space-y-1.5 text-center md:text-left">
          <h3 class="text-lg sm:text-xl font-bold text-ink">
            想了解目前的語文學習表現嗎？
          </h3>
          <p id="map-analysis-hint" class="text-sm text-stone-600">
            無論你目前完成了幾篇選文，都可以隨時依據當下進度產出「四維語文能力雷達圖」與加強建議報表。
          </p>
        </div>

        <div class="flex flex-wrap items-center justify-center gap-3 shrink-0">
          <button
            type="button"
            onclick="openResetModal()"
            class="px-4 py-3 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-600 text-sm font-medium transition cursor-pointer"
          >
            清除全部紀錄
          </button>
          <button
            type="button"
            onclick="openReportView()"
            class="inline-flex items-center gap-2.5 px-6 sm:px-8 py-3.5 rounded-xl bg-sage-600 hover:bg-sage-700 active:scale-[0.99] text-white font-semibold text-base shadow-sm transition cursor-pointer"
          >
            <svg xmlns="http://www.w3.org/2000/svg" class="w-5 h-5" viewBox="0 0 20 20" fill="currentColor">
              <path d="M2 11a1 1 0 011-1h2a1 1 0 011 1v5a1 1 0 01-1 1H3a1 1 0 01-1-1v-5zm6-4a1 1 0 011-1h2a1 1 0 011 1v9a1 1 0 01-1 1H9a1 1 0 01-1-1V7zm6-3a1 1 0 011-1h2a1 1 0 011 1v12a1 1 0 01-1 1h-2a1 1 0 01-1-1V4z" />
            </svg>
            <span>依據目前進度進行評量分析</span>
          </button>
        </div>
      </section>
    </div>

    <!-- =========================================================
         視圖二：單篇選文閱讀與測驗頁 (#view-passage)
         ========================================================= -->
    <div id="view-passage" class="hidden space-y-6">
      <!-- 頂部篇章導覽與返回列 -->
      <div class="bg-white rounded-2xl border border-stone-200/90 p-3.5 sm:p-4 flex flex-wrap items-center justify-between gap-3 shadow-2xs">
        <button
          type="button"
          onclick="switchView('map')"
          class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl bg-stone-100 hover:bg-stone-200 text-ink text-sm font-semibold transition cursor-pointer"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M9.707 16.707a1 1 0 01-1.414 0l-6-6a1 1 0 010-1.414l6-6a1 1 0 011.414 1.414L5.414 9H17a1 1 0 110 2H5.414l4.293 4.293a1 1 0 010 1.414z" clip-rule="evenodd" />
          </svg>
          <span>返回學習地圖</span>
        </button>

        <!-- 九篇快速切換小圓鈕 -->
        <div id="passage-pills" class="flex flex-wrap items-center justify-center gap-1.5"></div>

        <!-- 上一篇 / 下一篇按鈕 -->
        <div class="flex items-center gap-2">
          <button
            type="button"
            id="prev-passage-btn"
            onclick="navigatePassage(-1)"
            class="px-3 py-2 rounded-xl border border-stone-200 hover:bg-stone-50 disabled:opacity-40 disabled:pointer-events-none text-xs sm:text-sm font-medium text-stone-700 transition cursor-pointer"
          >
            ← 上一篇
          </button>
          <button
            type="button"
            id="next-passage-btn"
            onclick="navigatePassage(1)"
            class="px-3 py-2 rounded-xl border border-stone-200 hover:bg-stone-50 disabled:opacity-40 disabled:pointer-events-none text-xs sm:text-sm font-medium text-stone-700 transition cursor-pointer"
          >
            下一篇 →
          </button>
        </div>
      </div>

      <!-- 單篇「左文右題」主容器 -->
      <div id="active-passage-container"></div>
    </div>

    <!-- =========================================================
         視圖三：學習表現評量分析報表頁 (#view-report)
         ========================================================= -->
    <div id="view-report" class="hidden space-y-6">
      <!-- 報表頂部操作列 -->
      <div class="flex flex-wrap items-center justify-between gap-3">
        <button
          type="button"
          onclick="switchView('map')"
          class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white hover:bg-stone-100 text-ink border border-stone-200 text-sm font-semibold shadow-2xs transition cursor-pointer"
        >
          <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 20 20" fill="currentColor">
            <path fill-rule="evenodd" d="M9.707 16.707a1 1 0 01-1.414 0l-6-6a1 1 0 010-1.414l6-6a1 1 0 011.414 1.414L5.414 9H17a1 1 0 110 2H5.414l4.293 4.293a1 1 0 010 1.414z" clip-rule="evenodd" />
          </svg>
          <span>返回學習地圖繼續練習</span>
        </button>

        <button
          type="button"
          onclick="copyResultSummary()"
          class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-sage-600 hover:bg-sage-700 text-white text-sm font-semibold shadow-2xs transition cursor-pointer"
        >
          <span>複製學習分析報告</span>
        </button>
      </div>

      <!-- 一頁式學習診斷報表主卡片 -->
      <section class="bg-white rounded-2xl border-2 border-sage-600/25 shadow-sm p-6 sm:p-8 space-y-8">
        <!-- 報表標頭與整體探索數據（無計分） -->
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6 pb-6 border-b border-stone-200/80">
          <div class="space-y-2">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sage-50 text-sage-700 text-xs font-semibold">
              <span>✓ 形成性學習診斷報表（依目前作答進度即時分析）</span>
            </div>
            <h2 class="text-2xl sm:text-3xl font-bold text-ink">
              <span id="rep-student-info">自學同學</span> 的閱讀表現分析
            </h2>
            <p class="text-sm text-stone-600">
              本報表不採傳統分數排名，而是依據你目前已作答的題目，診斷四大語文閱讀能力的掌握度與待加強方向。
            </p>
          </div>

          <!-- 三項學習探索指標卡 -->
          <div class="grid grid-cols-3 gap-3 sm:gap-4 bg-paper px-5 py-4 rounded-2xl border border-stone-200/80 shrink-0">
            <div class="text-center">
              <div class="text-xs font-medium text-stone-500 mb-1">已練習篇章</div>
              <div class="text-xl sm:text-2xl font-bold text-ink"><span id="rep-passages">0</span> <span class="text-xs font-normal text-stone-500">/ 9 篇</span></div>
            </div>
            <div class="text-center border-x border-stone-200 px-3">
              <div class="text-xs font-medium text-stone-500 mb-1">已作答題數</div>
              <div class="text-xl sm:text-2xl font-bold text-sage-700"><span id="rep-answered">0</span> <span class="text-xs font-normal text-stone-500">/ 27 題</span></div>
            </div>
            <div class="text-center">
              <div class="text-xs font-medium text-stone-500 mb-1">作答正確率</div>
              <div class="text-xl sm:text-2xl font-bold text-ochre-700"><span id="rep-accuracy">0</span><span class="text-xs font-normal text-stone-500">%</span></div>
            </div>
          </div>
        </div>

        <!-- 四維語文能力雷達圖 + 面向明細 -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5 bg-paper/80 rounded-2xl border border-stone-200/80 p-5 flex flex-col items-center justify-center">
            <div class="text-xs font-bold text-stone-500 tracking-wider mb-1">語文閱讀能力四維雷達圖（達成率 %）</div>
            <div id="radar-chart-container" class="w-full max-w-[320px] aspect-square flex items-center justify-center"></div>
          </div>

          <div class="lg:col-span-7 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="text-base sm:text-lg font-bold text-ink flex items-center gap-2">
                <span class="w-1.5 h-4 bg-ochre-600 rounded-full inline-block"></span>
                四大語文測驗面向掌握度
              </h3>
              <span class="text-xs text-stone-500">依據目前各面向已作答題目計算</span>
            </div>

            <div id="dimension-cards" class="grid grid-cols-1 sm:grid-cols-2 gap-3.5"></div>
          </div>
        </div>

        <!-- 學習表現總結與「哪裡可以加強」具體建議 -->
        <div class="pt-6 border-t border-stone-200/80 space-y-5">
          <h3 class="text-base sm:text-lg font-bold text-ink flex items-center gap-2">
            <span class="w-1.5 h-5 bg-sage-600 rounded-full inline-block"></span>
            學習表現診斷與加強方向建議
          </h3>

          <div id="diagnostic-summary-cards" class="grid grid-cols-1 md:grid-cols-2 gap-4"></div>

          <!-- 錯題訂正與跳轉複習清單 -->
          <div id="wrong-questions-section" class="space-y-3"></div>
        </div>
      </section>
    </div>

  </main>

  <!-- 頁尾 -->
  <footer class="border-t border-stone-200/80 bg-white py-6 mt-12">
    <div class="max-w-7xl mx-auto px-4 text-center text-xs text-stone-400">
      國文科延伸閱讀互動學習地圖｜孟子選讀（離婁上、公孫丑上、盡心上、離婁下、告子上、盡心下）
    </div>
  </footer>

  <!-- 互動式浮動注釋氣泡框（點擊古文詞彙時顯示） -->
  <div id="annotation-popover" role="tooltip" class="hidden fixed z-50 max-w-xs sm:max-w-sm bg-ink text-white rounded-xl shadow-xl border border-stone-700 p-3.5 popover-animate">
    <div class="flex items-start justify-between gap-3 mb-1">
      <span id="popover-term" class="font-serif font-bold text-base text-amber-300">詞彙</span>
      <button type="button" onclick="hideAnnotation()" aria-label="關閉注釋" class="text-stone-400 hover:text-white p-0.5 rounded transition cursor-pointer">
        <svg xmlns="http://www.w3.org/2000/svg" class="w-4 h-4" viewBox="0 0 20 20" fill="currentColor">
          <path fill-rule="evenodd" d="M4.293 4.293a1 1 0 011.414 0L10 8.586l4.293-4.293a1 1 0 111.414 1.414L11.414 10l4.293 4.293a1 1 0 01-1.414 1.414L10 11.414l-4.293 4.293a1 1 0 01-1.414-1.414L8.586 10 4.293 5.707a1 1 0 010-1.414z" clip-rule="evenodd" />
        </svg>
      </button>
    </div>
    <p id="popover-desc" class="text-sm text-stone-100 leading-relaxed"></p>
  </div>

  <!-- 自訂訊息與確認對話框（取代原生 alert / confirm） -->
  <div id="custom-modal" class="hidden fixed inset-0 z-50 bg-stone-900/50 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl border border-stone-200 space-y-4 popover-animate">
      <div class="flex items-center gap-3">
        <div id="modal-icon" class="w-10 h-10 rounded-full bg-amber-100 text-amber-700 flex items-center justify-center shrink-0 font-bold text-lg">
          !
        </div>
        <h3 id="modal-title" class="text-lg font-bold text-ink">提示訊息</h3>
      </div>
      <p id="modal-message" class="text-sm text-stone-600 leading-relaxed"></p>
      <div id="modal-actions" class="flex justify-end gap-2.5 pt-2"></div>
    </div>
  </div>

  <!-- 輕量提示吐司（Toast） -->
  <div id="toast" class="hidden fixed bottom-6 left-1/2 -translate-x-1/2 z-50 bg-ink text-white text-sm px-4 py-2.5 rounded-xl shadow-lg"></div>

  <script>
    /**
     * 四大語文測驗面向設定（無計分制，以達成率與具體加強策略回饋為主）
     */
    const DIMENSION_META = {
      '擷取資訊': {
        desc: '直接從文本字面找出明確訊息與因果邏輯',
        advice: '作答時請回到原文逐句核對關鍵字詞（如因果連詞、人物行為與排序先後），避免憑印象推論。',
        badgeClass: 'bg-sky-50 text-sky-700 border-sky-200',
        barClass: 'bg-sky-600'
      },
      '文章主旨': {
        desc: '歸納段落核心思想與作者立論中心',
        advice: '建議特別留意段落開頭的「立論句」與結尾的「總結句」（如「故君子欲其自得之也」、「利與善之間也」），即可抓住孟子要傳達的核心道理。',
        badgeClass: 'bg-amber-50 text-amber-800 border-amber-200',
        barClass: 'bg-amber-600'
      },
      '文意理解': {
        desc: '推論深層意涵、文句比較與生活情境遷移',
        advice: '閱讀時請善用文內點擊注釋與下方「白話語譯」，先釐清字詞本義，再思考該句在生活中的延伸意涵或與其他儒家名言的共通點。',
        badgeClass: 'bg-emerald-50 text-emerald-700 border-emerald-200',
        barClass: 'bg-emerald-600'
      },
      '寫作手法': {
        desc: '分析對比襯托、寓言諷刺、譬喻排比等修辭技巧',
        advice: '孟子善用「生活寓言」、「正反對比」與「自然界譬喻」說理。建議多閱讀各篇的「名篇賞析」，觀察作者如何透過故事或類比來強化論點。',
        badgeClass: 'bg-purple-50 text-purple-700 border-purple-200',
        barClass: 'bg-purple-600'
      }
    };

    const DIMENSION_ORDER = ['擷取資訊', '文章主旨', '文意理解', '寫作手法'];

    /**
     * 測驗資料庫：九篇《孟子》選文、文內互動注釋、白話語譯、名篇賞析，以及 27 道選擇題（每篇 3 題，無計分）
     */
    const quizData = [
      {
        id: 'passage-1',
        number: '一',
        title: '左右逢源',
        source: '離婁上',
        summary: '強調治學須依循正確方法深入研究，並融會貫通、自然領悟於心。',
        paragraphs: [
          '孟子曰：「君子[[深造]]之以[[道]]，欲其[[自得]]之也。自得之，則居之[[安]]；居之安，則[[資]]之深；資之深，則取之[[左右]]逢其[[原]]，故君子欲其自得之也。」'
        ],
        annotations: {
          '深造': '深入研究。',
          '道': '正確的治學方法。',
          '自得': '融會貫通後自然領悟於心。',
          '安': '安定穩固。',
          '資': '憑藉。',
          '左右': '身之兩旁，指身邊各處。',
          '原': '通「源」，水的本源。'
        },
        translation: '孟子說：「君子做學問要造詣精深，必依一定的治學方法循序漸進，希望自己能夠默識心通，自然而然地領悟到其中的道理。能自然而然的領悟到其中的道理，那麼存在心中就能安定不失；存在心中而能安定不失，那麼就能依靠它來做事；能依靠它來做事，那麼取用起來，無論向左向右，隨處都能和它的本源相遇。所以君子希望自己能夠默識心通，自然而然地領悟到其中的道理。」',
        appreciation: '作者探究源自孟子語錄中的成語「左右逢源」，解釋孟子當時的說法，強調我們除了認真學習外，更重要的是要自己去領悟道理，自己領悟的道理才能如同源頭活水，啟發深刻，應用裕如，無論如何發揮，都能左右逢源。',
        questions: [
          {
            qId: 'q1_1',
            qNum: 1,
            dimension: '擷取資訊',
            prompt: '依據本文，下列圖示的推論邏輯，何者最適當？',
            options: [
              '自得之 → 居之安 → 資之深 → 左右逢其原',
              '深造之 → 居之安 → 取之左右 → 終獲自得',
              '居之安 → 左右逢源 → 深造以道 → 蓄積豐厚',
              '資之深 → 循序漸進 → 左右逢源 → 居之安'
            ],
            answer: 0,
            explanation: '依據原文「自得之，則居之安；居之安，則資之深；資之深，則取之左右逢其原」，正確的邏輯順序為「自得之 → 居之安 → 資之深 → 左右逢其原」，故選 (A)。'
          },
          {
            qId: 'q1_2',
            qNum: 2,
            dimension: '文章主旨',
            prompt: '根據本文內容，下列何者最適合作為孟子這段論述的主旨？',
            options: [
              '治學應廣結善緣，方能左右逢源',
              '學習應內化自得，方能運用自如',
              '專研應順應自然，無須刻意深造',
              '積累應仰賴天賦，方能安居內心'
            ],
            answer: 1,
            explanation: '孟子強調做學問除了依循正確方法深造外，核心在於將知識內化並自己領悟（「自得」），如此才能根基穩固、融會貫通、運用自如。'
          },
          {
            qId: 'q1_3',
            qNum: 3,
            dimension: '寫作手法',
            prompt: '孟子在本文中運用「層遞」與「譬喻」的寫作手法來說明治學之道，下列分析何者正確？',
            options: [
              '以「左右逢其原」的「源頭活水」比喻融會貫通後，知識取之不盡、用之不竭',
              '透過排比句型列舉多種不同的讀書方法，讓讀者自行挑選適合的途徑',
              '運用正反對比，將「自得之」與「半途而廢」的學習結果做強烈映襯',
              '以誇飾手法形容君子博覽群書、過目不忘的驚人天賦'
            ],
            answer: 0,
            explanation: '文中由「自得之」層層推進到「居之安」、「資之深」，最後以「左右逢其原」（水流處處遇到源頭）比喻學問融會貫通、運用自如的境界，故選 (A)。'
          }
        ]
      },
      {
        id: 'passage-2',
        number: '二',
        title: '人皆有不忍人之心',
        source: '公孫丑上',
        summary: '以乍見孺子將入於井為例，論證惻隱之心為人本性固有，進而推展仁政。',
        paragraphs: [
          '孟子曰：「人皆有不忍人之心。先王有不忍人之心，斯有不忍人之政矣。以不忍人之心，行不忍人之政，治天下可運之掌上。所以謂人皆有不忍人之心者，今人乍見孺子將入於井，皆有[[怵惕]][[惻隱]]之心。非所以[[內交]]於孺子之父母也，非所以[[要譽]]於[[鄉黨]]朋友也，非惡其聲而然也。」'
        ],
        annotations: {
          '怵惕': '音 ㄔㄨˋ ㄊㄧˋ，驚恐。',
          '惻隱': '見人遭遇不幸，而生不忍、同情之心。',
          '內交': '結交。內，通「納」。',
          '要譽': '求取名譽。要，音 ㄧㄠ，求取。',
          '鄉黨': '鄉里鄰居們。'
        },
        translation: '孟子說：「人都有不忍傷害別人的心。先王有不忍傷害人的心，才有不忍傷害人民的政策。用不忍傷害人的心，施行不忍傷害人民的政策，那麼治理天下就像在手中轉動它般容易。之所以說人都有不忍傷害人的心，比如說現在有人忽然看到一個小孩將掉到井裡，都會有驚恐同情之心。這不是為了和小孩的父母結交，也不是為了在鄉鄰朋友中求取名譽，更不是討厭那孩子驚恐的哭叫聲才這麼做的。」',
        appreciation: '人人都有「不忍人之心」，這是根源自孟子的「性善」思想，再由仁心推導至「不忍人之政」的仁政。因為「不忍人之心」是人本身所固有的良知，施行仁政也就成為天經地義的事。文中舉生活事例來說明「惻隱之心，人皆有之」，既自然真切又發人深省。',
        questions: [
          {
            qId: 'q2_1',
            qNum: 4,
            dimension: '文意理解',
            prompt: '「孺子將入於井」這段話最主要的意涵為何？',
            options: [
              '惻隱之心是解救孺子於危難中的勇氣',
              '惻隱之心是凡人對於鄉黨朋友所產生的感情',
              '惻隱之心是悲春傷秋、觸景生情之心',
              '惻隱之心是無關利益，人本性中的仁德之心'
            ],
            answer: 3,
            explanation: '孟子連用三個「非所以……」，說明人看見孩童將墜井時產生的驚恐同情，並非為了結交父母、博取名聲或厭惡哭聲，純粹是無關私利的善良本性，故選 (D)。'
          },
          {
            qId: 'q2_2',
            qNum: 5,
            dimension: '文章主旨',
            prompt: '下列哪一句話最符合本文的主旨？',
            options: [
              '虛懷若谷，謙沖自牧',
              '慈悲為懷，普渡眾生',
              '同情之心，人皆有之',
              '海納百川，有容乃大'
            ],
            answer: 2,
            explanation: '本文開宗明義點出「人皆有不忍人之心」，並以孺子將入於井為例，論證同情不忍之心是每個人與生俱來的本性。'
          },
          {
            qId: 'q2_3',
            qNum: 6,
            dimension: '寫作手法',
            prompt: '孟子在論證「人皆有不忍人之心」時，採取了什麼樣的說理策略？',
            options: [
              '舉出「孺子將入於井」的生活假設事例，並連用三個「非所以……」排除功利動機',
              '引用上古聖王的歷史典故，證明唯有賢明君主才具備同情心',
              '運用誇飾與擬人手法，描寫孩童跌入井中時驚慌失措的模樣',
              '透過正反對比，比較「鄉黨朋友」與「孺子父母」對生命的重視程度'
            ],
            answer: 0,
            explanation: '孟子先提出論點，再以人人都會面臨的「乍見孺子將入於井」生活情境為例，並連用三個「非所以……」排比句排除外在功利算計，有力證明惻隱之心發自天性。'
          }
        ]
      },
      {
        id: 'passage-3',
        number: '三',
        title: '拔一毛而利天下',
        source: '盡心上',
        summary: '評析楊朱為我、墨子兼愛與子莫執中之偏，闡明儒家通權達變的中庸之道。',
        paragraphs: [
          '孟子曰：「[[楊子]]取為我，拔一毛而利天下，不為也。[[墨子]]兼愛，[[摩頂放踵]]利天下，為之。[[子莫]]執中，執中為近之；執中無權，猶執一也。所惡執一者，為其賊道也，舉一而廢百也。」'
        ],
        annotations: {
          '楊子': '即楊朱，戰國時衛人，主張「為我」（貴己）。',
          '墨子': '即墨翟（音 ㄉㄧˊ），戰國時魯人，提倡兼愛、非攻、節用等學說，主張消弭戰爭，宣揚和平。',
          '摩頂放踵': '從頭頂到腳跟都受損傷。比喻捨身救世，不辭勞苦。踵，音 ㄓㄨㄥˇ，腳後跟。',
          '子莫': '戰國時魯國人，主張在楊朱與墨子之間取折衷之道。'
        },
        translation: '孟子說：「楊子主張『為我』，即使拔一根毛髮而對天下有利，他也不肯做。墨子主張『兼愛』，即使從頭頂到腳跟都受損傷，只要對天下有利，就去做。子莫執守楊墨兩家之間的中道，抱持中間的看法，似乎是最接近真理的了；但是執中如果不能通權達變的話，仍然是執守一面偏見。人之所以厭惡執守偏見的人，是因為他們傷害中正之道，顧到了這一方面卻廢棄了其他各方面。」',
        appreciation: '楊朱只為自己，墨子則是兼愛天下，二人都過於極端；唯有子莫執守楊子、墨子兩家之間的中道。但在孟子看來，執守中道還要能通權達變，才是真正符合儒家的中庸之道。楊子的「一毛不拔」是利己主義，墨子的兼愛又太過於理想化，孟子藉由這段文字來闡述儒家因時制宜、通權達變的中庸思想。',
        questions: [
          {
            qId: 'q3_1',
            qNum: 7,
            dimension: '文意理解',
            prompt: '下列何人最符合「摩頂放踵」這樣的精神？',
            options: [
              '潔身自愛的周敦頤',
              '淡泊名利的陶淵明',
              '周遊宣道的孔子',
              '足智多謀的諸葛亮'
            ],
            answer: 2,
            explanation: '「摩頂放踵」比喻捨身救世、不辭勞苦。孔子周遊列國，不辭辛勞地推廣自己的學說思想，希望改善各國的政治與社會，最符合此精神，故選 (C)。'
          },
          {
            qId: 'q3_2',
            qNum: 8,
            dimension: '寫作手法',
            prompt: '孟子為何在文中提到楊子跟墨子？',
            options: [
              '孟子喜歡跟他們辯論',
              '襯托出儒家的中庸思想',
              '稱讚墨子的兼愛思想',
              '楊子的思想跟孟子比較接近'
            ],
            answer: 1,
            explanation: '孟子列舉楊朱的極端利己（為我）與墨子的極端利他（兼愛），再指出子莫執中卻不知通權達變，藉此層層襯托出儒家因時制宜、通權達變的「中庸」思想，故選 (B)。'
          },
          {
            qId: 'q3_3',
            qNum: 9,
            dimension: '文意理解',
            prompt: '孟子在文中對墨子兼愛天下的思想採取何種觀點？',
            options: [
              '稱讚墨子為天下蒼生不辭辛苦地奔走',
              '批評墨子的兼愛天下是浪費時間',
              '認為墨子太過偏執，不符合儒家的中庸之道',
              '墨子的兼愛天下不如楊子的利己主義'
            ],
            answer: 2,
            explanation: '孟子認為楊子的為我與墨子的兼愛都屬於「執一」（只顧及單一面向而偏廢其他），過於極端偏執，不符合儒家通權達變的中庸之道，故選 (C)。'
          }
        ]
      },
      {
        id: 'passage-4',
        number: '四',
        title: '雞鳴而起',
        source: '盡心上',
        summary: '以舜與盜蹠為對比，指出君子與小人之分，關鍵在於勤勉向善或圖謀私利。',
        paragraphs: [
          '孟子曰：「雞鳴而起，[[孳孳]]為善者，[[舜]]之[[徒]]也；雞鳴而起，孳孳為利者，[[蹠]]之徒也。欲知舜與蹠之分，無他，利與善之間也。」'
        ],
        annotations: {
          '孳孳': '音 ㄗ ㄗ，通「孜孜」，勤勉不懈。',
          '舜': '上古的賢明君主，個性孝順、勤勉。',
          '徒': '同一類的人。',
          '蹠': '音 ㄓˊ，相傳春秋時期魯國人，是當時橫行天下的大盜。'
        },
        translation: '孟子說：「雞一叫就起床，隨時勤勉行善的，是舜這一類的人；雞一叫就起來，隨即勤於謀私利的，是盜蹠這一類的人。想要知道舜和蹠的分別，沒有別的，就只在於謀私利和行善之間罷了。」',
        appreciation: '舜是古代的賢君，代表君子；蹠則是古代惡名昭彰的大盜，代表小人。孟子以這二人做對比，說明人與人之間其實沒有太大分別，不同之處只在於勤勉追求的是向善或是圖謀私利而已。孟子知道富貴利祿皆為人之所欲，不反對人們去追求，卻反對不顧仁義的「孳孳為利」。',
        questions: [
          {
            qId: 'q4_1',
            qNum: 10,
            dimension: '擷取資訊',
            prompt: '根據本文，舜與蹠這兩類人最主要的差別為何？',
            options: [
              '成功與失敗',
              '行善與謀利',
              '大方與小氣',
              '公平與自私'
            ],
            answer: 1,
            explanation: '原文末句明確點出：「欲知舜與蹠之分，無他，利與善之間也」，可知兩者最主要的差別在於「行善」與「謀利」，故選 (B)。'
          },
          {
            qId: 'q4_2',
            qNum: 11,
            dimension: '文意理解',
            prompt: '依據上文，下列敘述何者正確？',
            options: [
              '「雞鳴而起」形容鄉野生活的情景',
              '「孳孳」比喻處事沉著鎮定不慌張',
              '「舜之徒」屬於利他主義的實踐者',
              '「蹠之徒」遭遇危難時能當仁不讓'
            ],
            answer: 2,
            explanation: '「舜之徒」指勤勉行善、造福他人的人，屬於利他主義的實踐者，故選 (C)。(A)「雞鳴而起」形容勤奮不懈；(B)「孳孳」指勤勉不懈；(D)「蹠之徒」指唯利是圖的小人。'
          },
          {
            qId: 'q4_3',
            qNum: 12,
            dimension: '文意理解',
            prompt: '從本文文意看來，下列哪句話展現出的思想和孟子不同？',
            options: [
              '不義而富且貴，於我如浮雲',
              '君子喻於義，小人喻於利',
              '後義而先利，不奪不饜',
              '富貴不能淫，貧賤不能移'
            ],
            answer: 2,
            explanation: '「後義而先利，不奪不饜」意指把道義擺在後面、把利益放在前面，不奪取別人的財物就不會滿足，這是孟子所批判的唯利是圖心態，與本文勉人重善輕利的思想不同，故選 (C)。'
          }
        ]
      },
      {
        id: 'passage-5',
        number: '五',
        title: '齊人有一妻一妾',
        source: '離婁下',
        summary: '敘述齊人至墳場乞討祭品卻向妻妾炫耀與達官貴人飲宴，諷刺鑽營名利者的寡廉鮮恥。',
        paragraphs: [
          '齊人有一妻一妾而[[處室]]者，其[[良人]]出，則必[[饜]]酒肉而後返。其妻問所與飲食者，則盡富貴也。其妻告其妾曰：「良人出，則必饜酒肉而後返。問其與飲食者，盡富貴也，而未嘗有顯者來。吾將[[瞷]]良人之所之也。」',
          '[[蚤]]起，[[施]]從良人之所之。遍[[國中]]無與立談者。[[卒]]之[[東郭墦間]]之祭者，乞其餘，不足，又顧而之他——此其為饜足之道也。',
          '其妻歸，告其妾曰：「良人者，所[[仰望]]而終身也。今若此！」與其妾[[訕]]其良人，而相泣於中庭。而良人未之知也，[[施施]]從外來，驕其妻妾。',
          '由君子觀之，則人之所以求富貴利達者，其妻妾不羞也，而不相泣者，[[幾希]]矣！'
        ],
        annotations: {
          '處室': '同居於一室之中。',
          '良人': '古代女子稱丈夫為良人。',
          '饜': '音 ㄧㄢˋ，飽、滿足。',
          '瞷': '音 ㄐㄧㄢˋ，窺視、暗中察看。',
          '蚤': '音 ㄗㄠˇ，通「早」。',
          '施': '音 ㄧˊ，斜曲而行，暗中跟隨。',
          '國中': '京城中。國，京城。',
          '卒': '最後。',
          '東郭墦間': '城外東郊墳場。墦，音 ㄈㄢˊ，墳墓。',
          '仰望': '仰賴寄望。',
          '訕': '音 ㄕㄢˋ，責罵。',
          '施施': '音 ㄧˊ ㄧˊ，喜悅自得的樣子。',
          '幾希': '很少。幾，音 ㄐㄧ；希，通「稀」。'
        },
        translation: '有個齊國人和一妻一妾住在一起，這位丈夫每次外出，一定酒足飯飽後才回家。他的妻子問他到底和哪些人一起吃喝，他回答都是達官貴人。他的妻子對妾說：「丈夫每次出門，就一定吃飽酒肉才回來。問他和什麼人一起吃喝，他說全是富貴之人，可是不曾有富貴顯達的人到家裡來。我要暗中察看他究竟去了哪裡。」\n次日一早起來，妻子就躲躲藏藏地暗中跟蹤丈夫。走遍整個京城，沒有任何人站著和他談話。最後他走到城外東郊墳場，向祭祀的人乞討剩下的祭品吃。吃不夠，又東張西望地走向另一處乞討——這就是他吃飽喝足的方法。\n妻子回家後就對妾說：「丈夫是我們仰賴寄望一輩子的人，現在竟然這樣沒出息！」便和妾責罵丈夫，並在庭中相對哭泣。可是那丈夫還不知情，洋洋得意地從外頭回來，向妻妾炫耀一番。\n由君子的觀點來看，那些以齊人的方法來乞求升官發財的人，他們的妻妾不感到羞恥而不相對哭泣的，實在很少了！',
        appreciation: '這是一篇寓言故事，敘述一名齊國男子乞討殘食又矇騙妻妾的故事。當妻妾得知真相後感到極度失望而哭泣，齊人竟然還不知道已經被拆穿，照樣驕傲地對待妻妾。孟子以此生動諷刺當時追求富貴名利者的卑鄙無恥行徑，含意深遠，耐人尋味。',
        questions: [
          {
            qId: 'q5_1',
            qNum: 13,
            dimension: '寫作手法',
            prompt: '本文藉齊人的故事來諷刺哪一種類型的人？',
            options: [
              '八面玲瓏',
              '妻妾成群',
              '寡廉鮮恥',
              '吃裡扒外'
            ],
            answer: 2,
            explanation: '「寡廉鮮恥」指不顧廉恥。孟子藉齊人至墳場乞討祭品卻向妻妾吹噓結交權貴的寓言，辛辣諷刺當時鑽營富貴利達而不顧廉恥之徒，故選 (C)。'
          },
          {
            qId: 'q5_2',
            qNum: 14,
            dimension: '擷取資訊',
            prompt: '關於本文，下列敘述何者正確？',
            options: [
              '齊人在墳場間的行徑可看出他左右逢源，人脈極廣',
              '齊人到城外東郊的墳場乞討酒食，是因為家境貧窮',
              '齊人妻妾責罵丈夫是因為齊人巧言令色、攀附權貴',
              '齊人之妻對丈夫產生懷疑的原因是「未嘗有顯者來」'
            ],
            answer: 3,
            explanation: '原文第一段明確指出妻子因為丈夫自稱飲食對象「盡富貴也」，家中卻「未嘗有顯者來」而起疑跟蹤。(A)文中「遍國中無與立談者」可見並無人脈；(B)是為了愛慕虛榮、向妻妾炫耀；(C)是因為他卑鄙乞食卻還自鳴得意。'
          },
          {
            qId: 'q5_3',
            qNum: 15,
            dimension: '文意理解',
            prompt: '文末「由君子觀之，則人之所以求富貴利達者，其妻妾不羞也，而不相泣者，幾希矣！」這段話的主要含意為何？',
            options: [
              '感嘆世上多數人為了追求名利不擇手段，其卑劣行徑與齊人無異',
              '勸戒世人應該多體諒妻妾的辛勞，切勿在外花天酒地、流連忘返',
              '讚美齊人之妻能夠明辨是非，及時勸阻丈夫不再前往墳場乞食',
              '說明追求富貴利達本就是人之常情，家人不應為此感到羞恥哭泣'
            ],
            answer: 0,
            explanation: '孟子在寓言結尾點出寓意：從君子的角度來看，當時那些用卑鄙無恥手段鑽營富貴利達的人，若讓妻妾知道真相而不感到羞恥哭泣的，實在少之又少（「幾希矣」）。'
          }
        ]
      },
      {
        id: 'passage-6',
        number: '六',
        title: '弈秋',
        source: '告子上',
        summary: '藉由弈秋同時教導兩名學生下棋的不同表現，闡明求學重在專心致志的道理。',
        paragraphs: [
          '今夫[[弈之為數]]，小數也，不專心致志，則不得也。[[弈秋]]，通國之善弈者也。使弈秋誨二人弈，其一人專心致志，惟弈秋之為聽；一人雖聽之，一心以為有[[鴻鵠]]將至，思[[援]][[弓繳]]而射之，雖與之俱學，弗若之矣。為是其智弗若與？曰：「非然也。」'
        ],
        annotations: {
          '弈之為數': '指下棋這門技藝。數，音 ㄕㄨˋ，技藝、技巧。',
          '弈秋': '名秋，因善於下圍棋，故人稱為「弈秋」。',
          '鴻鵠': '大鳥（天鵝）。鵠，音 ㄏㄨˊ。',
          '援': '引，有拉開的意思。',
          '弓繳': '弓箭。繳，音 ㄓㄨㄛˊ，繫在箭上的絲繩，在此指箭。'
        },
        translation: '下棋這門技藝，本來是個小技藝，但假使不能專心學習，就學不到它的精妙。弈秋是全國知名的棋手，讓他同時教兩個人下棋。一個人專心一志，只聽弈秋的教導；另一個人，雖然聽著，心中卻想著會不會有大鳥飛來，要拿起弓箭去射牠，雖然兩個人同時學圍棋，但他的成績也一定不如另一人。是他的聰明才智不如人嗎？「不是，只因為他沒有專心學習罷了。」',
        appreciation: '本文藉由弈秋指導兩位學生下棋的故事，傳達出求學重在「專心致志」的道理。本文中，孟子巧妙地以兩位學生所表現出的不同學習態度做為對比：一位專心聽從弈秋的指導，另一位則分心幻想著射獵天邊的大鳥，而最終也呈現出不同的學習成效；從中說明學習的成敗依靠的並不是天生而來的才智，而是專心一意的求學心態。',
        questions: [
          {
            qId: 'q6_1',
            qNum: 16,
            dimension: '文意理解',
            prompt: '下列選項，何者適合用來說明「一人雖聽之，一心以為有鴻鵠將至，思援弓繳而射之」？',
            options: [
              '心不在焉',
              '別具匠心',
              '白費心血',
              '包藏禍心'
            ],
            answer: 0,
            explanation: '「心不在焉」指心思不集中，符合文中學生聽課時分心想著射大鳥的狀態。(B)別具匠心：有另一種巧妙心思；(C)白費心血：花費心力卻一無所得；(D)包藏禍心：懷藏詭計，圖謀害人。'
          },
          {
            qId: 'q6_2',
            qNum: 17,
            dimension: '文章主旨',
            prompt: '此則故事說明人要學有所成，必須注意什麼事項？',
            options: [
              '多聽多看增廣見聞',
              '循序漸進不可急躁',
              '學習過程要專心一志',
              '一心二用才能節省時間'
            ],
            answer: 2,
            explanation: '文章開頭即點明「不專心致志，則不得也」，並透過兩人同師學弈卻成效迥異的結果，強調學習過程必須專心一志。'
          },
          {
            qId: 'q6_3',
            qNum: 18,
            dimension: '寫作手法',
            prompt: '有關本文的敘述，下列何者正確？',
            options: [
              '全文以實際的例子來闡述跟從名師的重要性',
              '本文旨在說明良性的競爭，可以提升學習效果',
              '文中二人學棋的成效不同，主要是因為資質差異',
              '本文藉由兩人的對比，提醒人們學習時應有的態度'
            ],
            answer: 3,
            explanation: '孟子運用對比手法，描寫兩位資質相當的學生跟隨同一位名師學棋，因學習態度（專心與分心）截然不同而導致成效懸殊，藉此提醒人們求學應專心致志，故選 (D)。'
          }
        ]
      },
      {
        id: 'passage-7',
        number: '七',
        title: '民之歸仁',
        source: '離婁上',
        summary: '以水就下、獸走壙及獺敺魚、鸇敺爵為喻，說明暴政驅民、仁政必得天下的道理。',
        paragraphs: [
          '孟子曰：「民之歸仁也，猶水之[[就下]]、獸之[[走壙]]也。故為淵[[敺]]魚者，[[獺]]也；為叢敺[[爵]]者，[[鸇]]也；為[[湯武]]敺民者，[[桀與紂]]也。今天下之君有好仁者，則諸侯皆為之敺矣。雖欲無王，不可得已。」'
        ],
        annotations: {
          '就下': '往低處流。就，趨向。',
          '走壙': '奔向曠野。走，奔跑；壙，音 ㄎㄨㄤˋ，原野、曠野。',
          '敺': '音 ㄑㄩ，同「驅」，驅趕。',
          '獺': '音 ㄊㄚˋ，水獺，以魚為食的動物。',
          '爵': '通「雀」，小鳥。',
          '鸇': '音 ㄓㄢ，猛禽，似鷹而小，喜歡捕食雀鳥。',
          '湯武': '商湯與周武王，皆為古代施行仁政的賢明君主。',
          '桀與紂': '夏桀與商紂，皆為歷史上著名的暴君。'
        },
        translation: '孟子說：「人民歸附仁君，就如同水往低處流、野獸往曠野奔跑一樣啊。所以替深水趕魚進去的是水獺；替叢林趕雀鳥進去的是鸇鳥；替商湯、周武王驅趕人民前往歸附的是夏桀和商紂啊！當今天下的國君如果有一位喜好仁政的，那麼各國諸侯都會替他把人民驅趕過來了。這樣一來，他即使不想統一天下稱王，也是辦不到的了。」',
        appreciation: '孟子善用自然界人人熟知的現象設喻說理：魚為了躲避水獺而游入深淵，雀鳥為了躲避鸇鳥而飛入叢林，正如百姓為了逃離暴君的虐政而歸附仁君。文中層層排比，氣勢磅礴，既深刻揭露暴政失民心的必然下場，也展現了孟子對「行仁政必能王天下」的堅定信念。',
        questions: [
          {
            qId: 'q7_1',
            qNum: 19,
            dimension: '文章主旨',
            prompt: '下列選項，何者是此段文句所要強調的主旨？',
            options: [
              '行仁政所具有的強大吸引力',
              '帝王血統純正與否的重要性',
              '能與大自然和平共存的原則',
              '生在世上卻受人驅趕的無奈'
            ],
            answer: 0,
            explanation: '孟子以「水之就下、獸之走壙」形容人民歸向仁政是自然而然的趨勢，說明只要國君喜好仁政，天下百姓便會自然歸附，強調行仁政所具有的強大吸引力，故選 (A)。'
          },
          {
            qId: 'q7_2',
            qNum: 20,
            dimension: '寫作手法',
            prompt: '關於本文所運用的修辭與寫作手法，下列分析何者正確？',
            options: [
              '運用「譬喻」與「排比」，以水就下、獸走壙及獺敺魚、鸇敺爵來比喻暴君為仁君驅民',
              '運用「誇飾」與「設問」，極力渲染水獺與鸇鳥在自然界中獵食的殘酷畫面',
              '運用「頂真」與「雙關」，藉水獺與鸇鳥暗示當時諸侯國君表面仁慈、實則貪婪',
              '運用「借代」與「倒反」，以夏桀與商紂暗諷當代國君看似暴虐卻深受百姓愛戴'
            ],
            answer: 0,
            explanation: '文中先以「水之就下、獸之走壙」為喻，接著連用「為淵敺魚者，獺也；為叢敺爵者，鸇也；為湯武敺民者，桀與紂也」三組結構相似的排比句進行類比，生動凸顯暴政反而促使人民歸向仁政的道理。'
          },
          {
            qId: 'q7_3',
            qNum: 21,
            dimension: '文意理解',
            prompt: '依據本文，為什麼暴君「桀與紂」反而會成為「湯武」的助力？',
            options: [
              '因為暴君施行虐政迫害百姓，反而把民心驅趕到施行仁政的湯、武那裡',
              '因為桀與紂主動將王位禪讓給湯與武，促成天下和平統一',
              '因為湯、武與桀、紂結為同盟，共同抵禦外敵入侵',
              '因為百姓在暴君統治下學會自力更生，不再依賴國君的仁政'
            ],
            answer: 0,
            explanation: '如同水獺把魚趕進深淵、鸇鳥把雀鳥趕進叢林，夏桀與商紂的暴政迫使百姓逃離，反而替施行仁政的商湯與周武王招攬了天下民心。'
          }
        ]
      },
      {
        id: 'passage-8',
        number: '八',
        title: '民貴君輕',
        source: '盡心下',
        summary: '提出「民為貴，社稷次之，君為輕」的民本思想，闡明得民心者得天下。',
        paragraphs: [
          '孟子曰：「民為貴，[[社稷]]次之，君為輕。是故得乎[[丘民]]而為天子，得乎天子為諸侯，得乎諸侯為大夫。諸侯危社稷，則[[變置]]；[[犧牲]]既成，[[粢盛]]既潔，祭祀以時，然而旱乾水溢，則變置社稷。」'
        ],
        annotations: {
          '社稷': '社為土神，稷為穀神，合稱社稷，古代用以代稱國家。',
          '丘民': '田野間的眾多百姓，指一般人民。',
          '變置': '撤換改立。',
          '犧牲': '古代祭祀時所宰殺的牛、羊、豬等牲畜。',
          '粢盛': '音 ㄘˊ ㄔㄥˊ，祭祀時將穀物放在祭器裡。'
        },
        translation: '孟子說：「人民最為尊貴，代表國家的社稷其次，國君最為輕微。因此，得到天下百姓擁戴的就能成為天子，得到天子信任的成為諸侯，得到諸侯信任的成為大夫。諸侯如果危害到國家社稷，就撤換改立；祭祀用的牲畜已經肥壯，祭器裡的穀物已經潔淨，並且按時舉行祭祀，然而還是發生旱災或水災，那就改立社稷之神。」',
        appreciation: '在君主專制的戰國時代，孟子大膽提出「民為貴，社稷次之，君為輕」的民本思想，打破了君權至上的觀念。孟子指出政權的合法性來自人民的擁戴，無論是諸侯或社稷，只要無法保障人民安居樂業，就應當「變置」，充分體現儒家「以民為本」的政治智慧與進步精神。',
        questions: [
          {
            qId: 'q8_1',
            qNum: 22,
            dimension: '文章主旨',
            prompt: '下列何者為本文的主旨？',
            options: [
              '國家應按照禮節舉行祭祀',
              '國家君主皆為民而立，不能盡其職，則當更置',
              '為政要得到民心，才能做高官',
              '人民與國家要互相信任，國家才能興盛'
            ],
            answer: 1,
            explanation: '本文開頭提出「民為貴，社稷次之，君為輕」，並指出無論諸侯危害社稷或社稷未能護民，皆應「變置」，說明國家與君主皆是為了人民而存在，若不能盡職便應更替，故選 (B)。'
          },
          {
            qId: 'q8_2',
            qNum: 23,
            dimension: '擷取資訊',
            prompt: '依據本文，下列敘述何者錯誤？',
            options: [
              '孟子認為在國家組成之中，人民的地位最為尊貴，國君次之，社稷最輕',
              '想要成為天下共主的天子，最根本的條件是獲得廣大百姓的擁戴',
              '若諸侯的作為危害到國家社稷的安危，則應該將他撤換改立',
              '即使祭品豐盛潔淨且按時祭祀，若仍頻頻發生水旱災禍，社稷也應改立'
            ],
            answer: 0,
            explanation: '原文開頭明確指出「民為貴，社稷次之，君為輕」，順序應為「人民最貴 → 社稷其次 → 國君最輕」，選項 (A) 將「國君」與「社稷」的順序顛倒了，故為錯誤敘述。'
          },
          {
            qId: 'q8_3',
            qNum: 24,
            dimension: '文意理解',
            prompt: '文中提到「犧牲既成，粢盛既潔，祭祀以時，然而旱乾水溢，則變置社稷」，孟子藉此想表達什麼政治理念？',
            options: [
              '任何政治制度或神祇的存在都以造福人民為目的，若無法盡職保護百姓便應更替',
              '祭祀社稷時只要準備最豐盛的牛羊與穀物，就一定能避免水災與旱災',
              '國君遭遇天災時應將責任完全推卸給神明，無須檢討自身的施政得失',
              '古代百姓迷信鬼神，認為定期更換祭祀的場所就能改變天候環境'
            ],
            answer: 0,
            explanation: '連代表國家的社稷之神，若在百姓誠心祭祀後仍無法庇佑風調雨順，都必須「變置」，更何況是不能愛民護民的國君！藉此凸顯「以民為本」的政治理念。'
          }
        ]
      },
      {
        id: 'passage-9',
        number: '九',
        title: '茅塞之心',
        source: '盡心下',
        summary: '以山間小徑經常行走成路、久不用則茅草堵塞為喻，勉勵為學貴有恆。',
        paragraphs: [
          '孟子謂[[高子]]曰：「[[山徑之蹊]]間，[[介然]]用之而成路；[[為間]]不用，則茅塞之矣。今茅塞子之心矣。」'
        ],
        annotations: {
          '高子': '齊國人，孟子的學生。',
          '山徑之蹊': '泛指很窄的山間小路。蹊，音 ㄒㄧ，小路。',
          '介然': '經常不斷。',
          '為間': '短時間，為時不久。'
        },
        translation: '孟子對高子說：「山坡間的小路，要是有人經常行走，就會變成一條大路；但是稍隔幾天不走，就又被茅草堵塞。現在你的心已被茅草堵住了。」',
        appreciation: '孟子善用生活周遭常見的景象設喻說理。山間小徑因為行人不斷踩踏而通行無阻，一旦荒廢不走便很快被雜草淹沒；人的心智與學問也是如此，唯有持之以恆地學習與省思，心思才能通達敏銳，若是半途而廢，心智就會像荒廢的小路般被「茅塞」。短小精悍，卻具有強烈的警醒力量。',
        questions: [
          {
            qId: 'q9_1',
            qNum: 25,
            dimension: '文章主旨',
            prompt: '下列何者最符合本文主旨？',
            options: [
              '為學貴在持之以恆，不可半途而廢',
              '選擇平坦的大路行走，才能避免迷失方向',
              '求學應該廣結良師益友，切忌閉門造車',
              '面對心中的困惑，應該順其自然無須強求'
            ],
            answer: 0,
            explanation: '孟子以山間小路「介然用之而成路；為間不用，則茅塞之」為喻，說明求學與修養必須持續不斷、持之以恆，一旦中斷荒廢，心智便會閉塞不通，故選 (A)。'
          },
          {
            qId: 'q9_2',
            qNum: 26,
            dimension: '寫作手法',
            prompt: '孟子在本文中主要運用了哪一種寫作手法來勸勉學生高子？',
            options: [
              '借事設喻，以山間小路久不用則長滿茅草，比喻心智荒廢',
              '誇飾渲染，極力描寫山坡小路雜草叢生、荒涼險峻的景象',
              '引用史實，列舉古代聖賢勤奮向學、終成大器的成功事蹟',
              '層層遞進，從個人修養逐步推論到治國平天下的政治理想'
            ],
            answer: 0,
            explanation: '文中並未直接枯燥說教，而是運用「借事設喻」（譬喻）的手法，將「學問與心智」比作「山徑之蹊」，以小路久不走則茅草堵塞，生動說明荒廢學習的後果。'
          },
          {
            qId: 'q9_3',
            qNum: 27,
            dimension: '文意理解',
            prompt: '下列名言所蘊含的道理，何者與本文孟子勸勉高子的意旨最相近？',
            options: [
              '一日暴之，十日寒之，未有能生者也',
              '人皆有不忍人之心，治天下可運之掌上',
              '拔一毛而利天下，不為也',
              '獨樂樂，與人樂樂，孰樂'
            ],
            answer: 0,
            explanation: '「一日暴之，十日寒之」（曬一天、凍十天）同樣出自《孟子》，比喻學習或做事缺乏恆心、時斷時續，與本文中「為間不用，則茅塞之」提醒為學貴有恆的道理最相近。'
          }
        ]
      }
    ];

    // 狀態管理
    const userAnswers = {};      // { qId: optionIndex }
    const visitedPassages = {};  // { passageIndex: true }
    const checkedPassages = {};  // { passageIndex: true } 單篇是否已點選「核對本篇答案與賞析」
    let currentView = 'map';     // 'map' | 'passage' | 'report'
    let currentPassageIndex = 0;
    let activeAnnoBtn = null;
    let latestReportSnapshot = null;

    // 總題數
    const totalQuestions = quizData.reduce((acc, p) => acc + p.questions.length, 0);

    /**
     * 切換主視圖：'map'（學習地圖）、'passage'（單篇閱讀測驗）、'report'（評量分析報表）
     */
    function switchView(viewName, passageIdx = null) {
      hideAnnotation();
      currentView = viewName;

      document.getElementById('view-map').classList.toggle('hidden', viewName !== 'map');
      document.getElementById('view-passage').classList.toggle('hidden', viewName !== 'passage');
      document.getElementById('view-report').classList.toggle('hidden', viewName !== 'report');

      // 更新頂部導覽按鈕樣式
      const mapBtn = document.getElementById('nav-map-btn');
      const repBtn = document.getElementById('nav-report-btn');
      if (viewName === 'map') {
        mapBtn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-sage-50 text-sage-700 border border-sage-200 transition cursor-pointer';
        repBtn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-stone-100 text-stone-700 border border-stone-200 transition cursor-pointer';
        renderLearningMap();
      } else if (viewName === 'passage') {
        mapBtn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-stone-100 text-stone-700 border border-stone-200 transition cursor-pointer';
        repBtn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-stone-100 text-stone-700 border border-stone-200 transition cursor-pointer';
        if (passageIdx !== null) {
          currentPassageIndex = passageIdx;
        }
        visitedPassages[currentPassageIndex] = true;
        renderSinglePassage(currentPassageIndex);
      } else if (viewName === 'report') {
        mapBtn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-white hover:bg-stone-100 text-stone-700 border border-stone-200 transition cursor-pointer';
        repBtn.className = 'px-3 py-1.5 rounded-xl text-xs sm:text-sm font-semibold bg-sage-50 text-sage-700 border border-sage-200 transition cursor-pointer';
      }

      updateGlobalProgress();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    /**
     * 渲染學習地圖（九篇典籍按鈕網格與進度狀態）
     */
    function renderLearningMap() {
      const grid = document.getElementById('codex-grid');
      grid.innerHTML = '';

      quizData.forEach((passage, idx) => {
        const qCount = passage.questions.length;
        const answeredInPassage = passage.questions.filter(q => userAnswers[q.qId] !== undefined).length;
        const isVisited = Boolean(visitedPassages[idx]);
        const isChecked = Boolean(checkedPassages[idx]);

        let statusBadge = '';
        let cardAccentClass = 'border-stone-200/90 bg-white';
        let spineClass = 'bg-stone-200 text-stone-700';

        if (answeredInPassage === qCount) {
          statusBadge = isChecked
            ? `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200">✓ 已完成並核對</span>`
            : `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-sage-50 text-sage-700 border border-sage-200">✓ 已完成作答（${answeredInPassage}/${qCount} 題）</span>`;
          cardAccentClass = 'border-sage-600/40 bg-white';
          spineClass = 'bg-sage-600 text-white';
        } else if (answeredInPassage > 0 || isVisited) {
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-semibold bg-ochre-50 text-ochre-700 border border-ochre-200">● 練習中（${answeredInPassage}/${qCount} 題）</span>`;
          cardAccentClass = 'border-ochre-300 bg-white';
          spineClass = 'bg-ochre-600 text-white';
        } else {
          statusBadge = `<span class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full text-xs font-medium bg-stone-100 text-stone-500">尚未閱讀</span>`;
        }

        const btn = document.createElement('button');
        btn.type = 'button';
        btn.onclick = () => switchView('passage', idx);
        btn.className = `codex-card group text-left rounded-2xl border ${cardAccentClass} shadow-2xs overflow-hidden flex items-stretch cursor-pointer focus:outline-none focus:ring-2 focus:ring-sage-600/40`;

        btn.innerHTML = `
          <!-- 左側書卷典籍脊條 -->
          <div class="w-12 sm:w-14 ${spineClass} flex flex-col items-center justify-center py-4 px-1 shrink-0 transition-colors">
            <span class="text-[11px] opacity-85 tracking-widest">選文</span>
            <span class="font-serif font-bold text-lg sm:text-xl mt-0.5">${passage.number}</span>
          </div>

          <!-- 右側典籍內容資訊 -->
          <div class="flex-1 p-4 sm:p-5 flex flex-col justify-between gap-3 min-w-0">
            <div class="space-y-1.5">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-medium text-stone-500">《孟子・${passage.source}》</span>
                <span class="text-[11px] text-stone-400 shrink-0">共 ${qCount} 題</span>
              </div>
              <h4 class="font-serif font-bold text-lg text-ink group-hover:text-sage-700 transition truncate">
                ${passage.title}
              </h4>
              <p class="text-xs text-stone-600 line-clamp-2 leading-relaxed">
                ${passage.summary}
              </p>
            </div>

            <div class="pt-2 border-t border-stone-100 flex items-center justify-between gap-2">
              ${statusBadge}
              <span class="text-xs font-semibold text-sage-700 group-hover:translate-x-0.5 transition-transform shrink-0">
                進入閱讀 →
              </span>
            </div>
          </div>
        `;

        grid.appendChild(btn);
      });
    }

    /**
     * 更新頂部與學習地圖的整體進度條
     */
    function updateGlobalProgress() {
      const answeredCount = Object.keys(userAnswers).length;
      const pct = totalQuestions > 0 ? Math.round((answeredCount / totalQuestions) * 100) : 0;

      // 計算已探索篇章數（已造訪或有作答）
      let exploredPassages = 0;
      quizData.forEach((p, idx) => {
        const hasAns = p.questions.some(q => userAnswers[q.qId] !== undefined);
        if (visitedPassages[idx] || hasAns) exploredPassages++;
      });

      const headerText = document.getElementById('header-progress-text');
      const headerBar = document.getElementById('header-progress-bar');
      if (headerText) headerText.textContent = `${answeredCount} / ${totalQuestions} 題`;
      if (headerBar) headerBar.style.width = `${pct}%`;

      const mapLabel = document.getElementById('map-progress-label');
      const mapBar = document.getElementById('map-progress-bar');
      if (mapLabel) {
        mapLabel.textContent = `已探索 ${exploredPassages} / ${quizData.length} 篇典籍・已完成 ${answeredCount} / ${totalQuestions} 題（${pct}%）`;
      }
      if (mapBar) {
        mapBar.style.width = `${pct}%`;
      }
    }

    /**
     * 將含有 [[詞彙]] 標記的古文轉換為可點擊的互動按鈕 HTML
     */
    function parseAnnotatedText(text, passageIndex) {
      return text.replace(/\[\[(.*?)\]\]/g, (match, term) => {
        const safeTerm = term.replace(/"/g, '&quot;');
        return `<button type="button" class="anno-word" data-passage="${passageIndex}" data-term="${safeTerm}" onclick="showAnnotation(event, ${passageIndex}, '${safeTerm}')">${term}</button>`;
      });
    }

    /**
     * 渲染單篇選文閱讀與測驗介面（左文右題）
     */
    function renderSinglePassage(pIdx) {
      const passage = quizData[pIdx];
      const isChecked = Boolean(checkedPassages[pIdx]);

      // 更新快速切換小圓鈕
      const pillsEl = document.getElementById('passage-pills');
      pillsEl.innerHTML = quizData.map((p, idx) => {
        const isCurrent = idx === pIdx;
        const allDone = p.questions.every(q => userAnswers[q.qId] !== undefined);
        let pillClass = 'w-8 h-8 rounded-lg text-xs font-serif font-bold transition cursor-pointer ';
        if (isCurrent) {
          pillClass += 'bg-sage-600 text-white shadow-2xs ring-2 ring-sage-600/30';
        } else if (allDone) {
          pillClass += 'bg-sage-50 text-sage-700 border border-sage-200 hover:bg-sage-100';
        } else {
          pillClass += 'bg-stone-100 text-stone-600 hover:bg-stone-200';
        }
        return `<button type="button" onclick="switchView('passage', ${idx})" title="選文${p.number}：${p.title}" class="${pillClass}">${p.number}</button>`;
      }).join('');

      // 更新上一篇 / 下一篇按鈕狀態
      document.getElementById('prev-passage-btn').disabled = pIdx === 0;
      document.getElementById('next-passage-btn').disabled = pIdx === quizData.length - 1;

      const paragraphsHtml = passage.paragraphs
        .map(p => `<p class="indent-8 mb-3 last:mb-0">${parseAnnotatedText(p, pIdx)}</p>`)
        .join('');

      const translationHtml = passage.translation
        .split('\n')
        .map(line => `<p class="indent-7 mb-2 last:mb-0">${line}</p>`)
        .join('');

      const optionLetters = ['A', 'B', 'C', 'D'];
      const questionsHtml = passage.questions.map((q, localIdx) => {
        const userChoice = userAnswers[q.qId];
        const isCorrect = userChoice === q.answer;
        const dimMeta = DIMENSION_META[q.dimension];

        const optionsList = q.options.map((opt, optIdx) => {
          let btnClass = 'option-btn w-full text-left p-3.5 rounded-xl border transition flex items-start gap-3 ';
          let badgeClass = 'w-7 h-7 rounded-lg font-bold text-xs flex items-center justify-center shrink-0 mt-0.5 transition ';
          let iconHtml = '';

          if (isChecked) {
            btnClass += 'cursor-default ';
            if (optIdx === q.answer) {
              btnClass += 'border-emerald-500 bg-emerald-50/80';
              badgeClass += 'bg-emerald-600 text-white';
              iconHtml = `<span class="text-xs font-bold text-emerald-700 bg-emerald-100 px-2 py-0.5 rounded">✓ 正解</span>`;
            } else if (optIdx === userChoice && !isCorrect) {
              btnClass += 'border-rose-400 bg-rose-50/80';
              badgeClass += 'bg-rose-600 text-white';
              iconHtml = `<span class="text-xs font-bold text-rose-700 bg-rose-100 px-2 py-0.5 rounded">✗ 你的選擇</span>`;
            } else {
              btnClass += 'border-stone-200 bg-white opacity-75';
              badgeClass += 'bg-stone-100 text-stone-600';
            }
          } else {
            btnClass += 'cursor-pointer group ';
            if (optIdx === userChoice) {
              btnClass += 'border-sage-600 bg-sage-50 ring-1 ring-sage-600';
              badgeClass += 'bg-sage-600 text-white';
            } else {
              btnClass += 'border-stone-200 bg-white hover:border-sage-600/60 hover:bg-sage-50/40';
              badgeClass += 'bg-stone-100 group-hover:bg-sage-100 text-stone-700 group-hover:text-sage-800';
            }
          }

          return `
            <button
              type="button"
              onclick="selectOption(${pIdx}, '${q.qId}', ${optIdx})"
              class="${btnClass}"
            >
              <span class="${badgeClass}">
                ${optionLetters[optIdx]}
              </span>
              <span class="text-sm sm:text-[15px] text-ink leading-relaxed flex-1">${opt}</span>
              <span class="shrink-0 mt-0.5">${iconHtml}</span>
            </button>
          `;
        }).join('');

        let explanationBlock = '';
        if (isChecked) {
          let statusLabel = '';
          let boxStyle = '';
          if (isCorrect) {
            statusLabel = `<span class="text-emerald-700">✓ 答對了</span>`;
            boxStyle = 'bg-emerald-50/50 border-emerald-200';
          } else if (userChoice === undefined) {
            statusLabel = `<span class="text-amber-700">尚未作答</span>`;
            boxStyle = 'bg-amber-50/60 border-amber-200';
          } else {
            statusLabel = `<span class="text-rose-700">✗ 再想一想</span>`;
            boxStyle = 'bg-rose-50/50 border-rose-200';
          }

          explanationBlock = `
            <div class="mt-3 p-3.5 rounded-xl border ${boxStyle} text-sm space-y-1.5">
              <div class="flex flex-wrap items-center justify-between gap-2 font-bold text-xs">
                <div class="flex items-center gap-2">
                  ${statusLabel}
                  <span class="text-stone-500">｜ 正確答案：(${optionLetters[q.answer]})</span>
                </div>
                <span class="px-2 py-0.5 rounded-md border text-[11px] font-semibold ${dimMeta.badgeClass}">
                  測驗面向：${q.dimension}
                </span>
              </div>
              <p class="text-stone-700 leading-relaxed pt-0.5">${q.explanation}</p>
            </div>
          `;
        }

        return `
          <div class="space-y-3 pb-6 border-b border-stone-100 last:border-b-0 last:pb-0">
            <div class="flex items-start gap-2.5">
              <span class="px-2.5 py-0.5 rounded-md bg-sage-50 text-sage-700 border border-sage-200 text-xs font-bold shrink-0 mt-0.5">
                第 ${localIdx + 1} 題
              </span>
              <h4 class="font-semibold text-base text-ink leading-snug">${q.prompt}</h4>
            </div>

            <div class="space-y-2.5 pt-1">
              ${optionsList}
            </div>

            ${explanationBlock}
          </div>
        `;
      }).join('');

      // 右側底部操作列（核對本篇解析 / 重新練習本篇 / 返回學習地圖）
      const rightFooterActions = isChecked
        ? `
          <div class="pt-5 mt-6 border-t border-stone-200/80 flex flex-wrap items-center justify-between gap-3">
            <button
              type="button"
              onclick="resetSinglePassage(${pIdx})"
              class="px-4 py-2.5 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-700 text-sm font-medium transition cursor-pointer"
            >
              重新練習本篇
            </button>
            <div class="flex flex-wrap items-center gap-2.5">
              <button
                type="button"
                onclick="switchView('map')"
                class="px-4 py-2.5 rounded-xl bg-sage-600 hover:bg-sage-700 text-white text-sm font-semibold transition cursor-pointer"
              >
                返回學習地圖
              </button>
            </div>
          </div>
        `
        : `
          <div class="pt-5 mt-6 border-t border-stone-200/80 flex flex-wrap items-center justify-between gap-3">
            <span class="text-xs text-stone-500">作答自動儲存，可隨時返回地圖</span>
            <div class="flex flex-wrap items-center gap-2.5">
              <button
                type="button"
                onclick="checkSinglePassage(${pIdx})"
                class="px-4 py-2.5 rounded-xl bg-ochre-600 hover:bg-ochre-700 text-white text-sm font-semibold shadow-2xs transition cursor-pointer"
              >
                核對本篇答案與賞析
              </button>
              <button
                type="button"
                onclick="switchView('map')"
                class="px-4 py-2.5 rounded-xl bg-sage-600 hover:bg-sage-700 text-white text-sm font-semibold transition cursor-pointer"
              >
                儲存並返回地圖
              </button>
            </div>
          </div>
        `;

      const container = document.getElementById('active-passage-container');
      container.innerHTML = `
        <section class="bg-white rounded-2xl border border-stone-200/90 shadow-2xs overflow-hidden">
          <!-- 篇章頂部標題列 -->
          <div class="px-5 sm:px-7 py-4 bg-stone-50/90 border-b border-stone-200/80 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-3">
              <span class="px-2.5 py-1 rounded-lg bg-sage-600 text-white text-xs font-bold tracking-wider">選文${passage.number}</span>
              <h3 class="font-serif font-bold text-lg sm:text-xl text-ink">${passage.title}</h3>
              <span class="text-xs font-medium px-2.5 py-0.5 rounded-full bg-stone-200/70 text-stone-600">《孟子・${passage.source}》</span>
            </div>
            <span class="text-xs text-ochre-700 bg-ochre-50 border border-ochre-100 px-2.5 py-1 rounded-lg">
              💡 點擊文中底線詞彙可查看注釋
            </span>
          </div>

          <!-- 左文右題雙欄內容 -->
          <div class="grid grid-cols-1 lg:grid-cols-12">
            <!-- 左側：古文 + 語譯 + （核對後解鎖的）名篇賞析 -->
            <div class="lg:col-span-6 p-5 sm:p-7 lg:border-r border-stone-200/80 flex flex-col justify-between space-y-6 bg-paper/35">
              <div class="space-y-6">
                <div>
                  <div class="flex items-center gap-2 text-xs font-bold text-stone-400 uppercase tracking-wider mb-3">
                    <span>原文閱讀</span>
                    <div class="h-px flex-1 bg-stone-200/80"></div>
                  </div>
                  <div class="font-serif text-lg sm:text-[19px] leading-[2.1] text-ink tracking-wide">
                    ${paragraphsHtml}
                  </div>
                </div>

                <div class="bg-white rounded-xl border border-stone-200/90 p-4 sm:p-5 shadow-2xs">
                  <div class="flex items-center gap-2 mb-2">
                    <span class="px-2 py-0.5 rounded bg-stone-100 text-stone-700 text-xs font-bold">白話語譯</span>
                  </div>
                  <div class="text-sm sm:text-[15px] text-stone-700 leading-relaxed">
                    ${translationHtml}
                  </div>
                </div>
              </div>

              <!-- 名篇賞析（核對本篇後解鎖） -->
              <div class="${isChecked ? '' : 'hidden'} bg-ochre-50/90 rounded-xl border border-ochre-200 p-4 sm:p-5 transition-all">
                <div class="flex items-center gap-2 mb-2">
                  <span class="px-2 py-0.5 rounded bg-ochre-600 text-white text-xs font-bold">名篇賞析</span>
                  <span class="text-xs text-ochre-700 font-medium">已解鎖</span>
                </div>
                <p class="text-sm sm:text-[15px] text-stone-800 leading-relaxed">
                  ${passage.appreciation}
                </p>
              </div>
            </div>

            <!-- 右側：牛刀小試題組 -->
            <div class="lg:col-span-6 p-5 sm:p-7 bg-white flex flex-col justify-between">
              <div class="space-y-6">
                <div class="flex items-center gap-2 text-xs font-bold text-stone-400 uppercase tracking-wider">
                  <span>牛刀小試（本篇共 ${passage.questions.length} 題）</span>
                  <div class="h-px flex-1 bg-stone-200/80"></div>
                </div>
                ${questionsHtml}
              </div>

              ${rightFooterActions}
            </div>
          </div>
        </section>
      `;
    }

    /**
     * 切換上一篇或下一篇典籍
     */
    function navigatePassage(delta) {
      const targetIdx = currentPassageIndex + delta;
      if (targetIdx >= 0 && targetIdx < quizData.length) {
        switchView('passage', targetIdx);
      }
    }

    /**
     * 學生點選題目選項（自動儲存並更新進度）
     */
    function selectOption(pIdx, qId, optIdx) {
      if (checkedPassages[pIdx]) return;
      userAnswers[qId] = optIdx;
      renderSinglePassage(pIdx);
      updateGlobalProgress();
    }

    /**
     * 核對單篇答案並解鎖該篇賞析與詳解
     */
    function checkSinglePassage(pIdx) {
      const passage = quizData[pIdx];
      const unanswered = passage.questions.filter(q => userAnswers[q.qId] === undefined).length;

      if (unanswered > 0) {
        showModal(
          '本篇尚有題目未作答',
          `這篇選文還有 ${unanswered} 題尚未選擇答案，確定要直接核對本篇解答與賞析嗎？`,
          [
            { label: '繼續作答', primary: false, onClick: closeModal },
            {
              label: '直接核對',
              primary: true,
              onClick: () => {
                closeModal();
                checkedPassages[pIdx] = true;
                renderSinglePassage(pIdx);
                showToast('已解鎖本篇「名篇賞析」與試題解析！');
              }
            }
          ]
        );
        return;
      }

      checkedPassages[pIdx] = true;
      renderSinglePassage(pIdx);
      showToast('已解鎖本篇「名篇賞析」與試題解析！');
    }

    /**
     * 重新練習單一篇文章
     */
    function resetSinglePassage(pIdx) {
      const passage = quizData[pIdx];
      passage.questions.forEach(q => {
        delete userAnswers[q.qId];
      });
      delete checkedPassages[pIdx];
      renderSinglePassage(pIdx);
      updateGlobalProgress();
      showToast(`已重置〈${passage.title}〉的作答紀錄`);
    }

    /**
     * 顯示文內點擊注釋氣泡框
     */
    function showAnnotation(event, passageIndex, term) {
      event.stopPropagation();
      const passage = quizData[passageIndex];
      const desc = passage && passage.annotations ? passage.annotations[term] : '';
      if (!desc) return;

      const popover = document.getElementById('annotation-popover');
      document.getElementById('popover-term').textContent = term;
      document.getElementById('popover-desc').textContent = desc;

      if (activeAnnoBtn) {
        activeAnnoBtn.classList.remove('active');
      }
      activeAnnoBtn = event.currentTarget;
      activeAnnoBtn.classList.add('active');

      popover.classList.remove('hidden');

      const rect = activeAnnoBtn.getBoundingClientRect();
      const popRect = popover.getBoundingClientRect();
      const padding = 12;

      let left = rect.left + rect.width / 2 - popRect.width / 2;
      left = Math.max(padding, Math.min(left, window.innerWidth - popRect.width - padding));

      let top = rect.bottom + 8;
      if (top + popRect.height > window.innerHeight - padding) {
        top = Math.max(padding, rect.top - popRect.height - 8);
      }

      popover.style.left = `${left}px`;
      popover.style.top = `${top}px`;
    }

    function hideAnnotation() {
      const popover = document.getElementById('annotation-popover');
      if (popover) popover.classList.add('hidden');
      if (activeAnnoBtn) {
        activeAnnoBtn.classList.remove('active');
        activeAnnoBtn = null;
      }
    }

    document.addEventListener('click', (e) => {
      const popover = document.getElementById('annotation-popover');
      if (popover && !popover.contains(e.target) && !e.target.classList.contains('anno-word')) {
        hideAnnotation();
      }
    });
    window.addEventListener('scroll', hideAnnotation, { passive: true });

    /**
     * 開啟「學習表現評量分析報表」（依據學生目前進度動態分析）
     */
    function openReportView() {
      const answeredCount = Object.keys(userAnswers).length;

      if (answeredCount === 0) {
        showModal(
          '尚無作答進度可分析',
          '你目前還沒有作答任何題目喔！請先從「學習地圖」點選任一篇典籍進行閱讀與測驗，完成後即可隨時查看你的語文能力分析報表。',
          [
            { label: '留在學習地圖', primary: false, onClick: closeModal },
            {
              label: '前往選文一試試看',
              primary: true,
              onClick: () => {
                closeModal();
                switchView('passage', 0);
              }
            }
          ]
        );
        return;
      }

      generateProgressReport();
      switchView('report');
    }

    /**
     * 依據目前進度產生一頁式學習表現報表（無計分，聚焦四大語文能力達成率與加強建議）
     */
    function generateProgressReport() {
      const sClass = document.getElementById('student-class').value.trim();
      const sSeat = document.getElementById('student-seat').value.trim();
      const sName = document.getElementById('student-name').value.trim();

      const studentDisplay = [sClass, sSeat ? `${sSeat}號` : '', sName].filter(Boolean).join(' ') || '自學同學';
      document.getElementById('rep-student-info').textContent = studentDisplay;

      // 統計目前作答數據
      let practicedPassagesCount = 0;
      let totalAnswered = 0;
      let totalCorrect = 0;
      const wrongItems = [];
      const unpracticedPassages = [];

      const dimStats = {};
      DIMENSION_ORDER.forEach(dim => {
        dimStats[dim] = {
          attempted: 0,
          correct: 0,
          totalInBank: 0
        };
      });

      quizData.forEach((passage, pIdx) => {
        let passageHasAnswer = false;

        passage.questions.forEach((q, localIdx) => {
          const stat = dimStats[q.dimension];
          stat.totalInBank += 1;

          const choice = userAnswers[q.qId];
          if (choice !== undefined) {
            passageHasAnswer = true;
            totalAnswered += 1;
            stat.attempted += 1;

            if (choice === q.answer) {
              totalCorrect += 1;
              stat.correct += 1;
            } else {
              wrongItems.push({
                passageIdx: pIdx,
                passageNumber: passage.number,
                passageTitle: passage.title,
                localNum: localIdx + 1,
                question: q,
                userChoice: choice
              });
            }
          }
        });

        if (passageHasAnswer) {
          practicedPassagesCount += 1;
        } else {
          unpracticedPassages.push({ idx: pIdx, number: passage.number, title: passage.title });
        }
      });

      const overallAccuracy = totalAnswered > 0 ? Math.round((totalCorrect / totalAnswered) * 100) : 0;

      document.getElementById('rep-passages').textContent = practicedPassagesCount;
      document.getElementById('rep-answered').textContent = totalAnswered;
      document.getElementById('rep-accuracy').textContent = overallAccuracy;

      latestReportSnapshot = {
        studentDisplay,
        practicedPassagesCount,
        totalAnswered,
        totalCorrect,
        overallAccuracy,
        dimStats
      };

      // 1. 繪製四維語文能力雷達圖（SVG）
      const ratios = DIMENSION_ORDER.map(dim => {
        const s = dimStats[dim];
        return s.attempted > 0 ? s.correct / s.attempted : 0;
      });

      const size = 320;
      const cx = size / 2;
      const cy = size / 2;
      const maxR = 90;
      const levels = [0.25, 0.5, 0.75, 1.0];
      const angles = [-Math.PI / 2, 0, Math.PI / 2, Math.PI];

      const gridPolygons = levels.map(lvl => {
        const pts = angles.map(ang => {
          const x = cx + maxR * lvl * Math.cos(ang);
          const y = cy + maxR * lvl * Math.sin(ang);
          return `${x.toFixed(1)},${y.toFixed(1)}`;
        }).join(' ');
        return `<polygon points="${pts}" fill="${lvl === 1 ? 'rgba(255,255,255,0.75)' : 'none'}" stroke="#D6D3D1" stroke-width="1" stroke-dasharray="${lvl === 1 ? 'none' : '3,3'}" />`;
      }).join('');

      const axisLines = angles.map(ang => {
        const x = cx + maxR * Math.cos(ang);
        const y = cy + maxR * Math.sin(ang);
        return `<line x1="${cx}" y1="${cy}" x2="${x.toFixed(1)}" y2="${y.toFixed(1)}" stroke="#D6D3D1" stroke-width="1" />`;
      }).join('');

      const dataCoords = ratios.map((r, idx) => {
        const effectiveR = Math.max(r, 0.04);
        const x = cx + maxR * effectiveR * Math.cos(angles[idx]);
        const y = cy + maxR * effectiveR * Math.sin(angles[idx]);
        return { x, y };
      });

      const dataPolygonPoints = dataCoords.map(pt => `${pt.x.toFixed(1)},${pt.y.toFixed(1)}`).join(' ');
      const dataDots = dataCoords.map(pt => `
        <circle cx="${pt.x.toFixed(1)}" cy="${pt.y.toFixed(1)}" r="4.5" fill="#3B6E5C" stroke="#FFFFFF" stroke-width="2" />
      `).join('');

      const labelConfigs = [
        { x: cx, y: 24, anchor: 'middle' },
        { x: size - 8, y: cy - 4, anchor: 'end' },
        { x: cx, y: size - 22, anchor: 'middle' },
        { x: 8, y: cy - 4, anchor: 'start' }
      ];

      const labelsSvg = DIMENSION_ORDER.map((dim, idx) => {
        const cfg = labelConfigs[idx];
        const stat = dimStats[dim];
        const statusText = stat.attempted > 0 ? `${Math.round(ratios[idx] * 100)}%` : '尚未作答';
        const statusColor = stat.attempted > 0 ? 'fill-sage-700' : 'fill-stone-400';
        return `
          <text x="${cfg.x}" y="${cfg.y}" text-anchor="${cfg.anchor}" class="fill-stone-800 font-bold text-[13px]">
            ${dim}
          </text>
          <text x="${cfg.x}" y="${cfg.y + 16}" text-anchor="${cfg.anchor}" class="${statusColor} font-bold text-[12px]">
            ${statusText}
          </text>
        `;
      }).join('');

      document.getElementById('radar-chart-container').innerHTML = `
        <svg viewBox="0 0 ${size} ${size}" class="w-full h-full overflow-visible select-none" role="img" aria-label="四大語文能力雷達圖">
          ${gridPolygons}
          ${axisLines}
          <polygon points="${dataPolygonPoints}" fill="rgba(59, 110, 92, 0.24)" stroke="#3B6E5C" stroke-width="2.5" stroke-linejoin="round" />
          ${dataDots}
          ${labelsSvg}
        </svg>
      `;

      // 2. 渲染四大語文面向明細卡片
      document.getElementById('dimension-cards').innerHTML = DIMENSION_ORDER.map(dim => {
        const s = dimStats[dim];
        const meta = DIMENSION_META[dim];
        const hasData = s.attempted > 0;
        const pct = hasData ? Math.round((s.correct / s.attempted) * 100) : 0;

        return `
          <div class="p-4 rounded-xl bg-paper/75 border border-stone-200/90 space-y-2">
            <div class="flex items-center justify-between gap-2">
              <span class="px-2.5 py-0.5 rounded-md border text-xs font-bold ${meta.badgeClass}">${dim}</span>
              <span class="text-sm font-bold text-ink">
                ${hasData ? `答對 ${s.correct} / ${s.attempted} 題（${pct}%）` : '<span class="text-xs font-normal text-stone-400">目前尚未練到此面向</span>'}
              </span>
            </div>
            <div class="w-full h-2 bg-stone-200 rounded-full overflow-hidden">
              <div class="h-full ${hasData ? meta.barClass : 'bg-stone-300'} rounded-full transition-all duration-500" style="width: ${pct}%"></div>
            </div>
            <p class="text-xs text-stone-500 leading-relaxed">${meta.desc}</p>
          </div>
        `;
      }).join('');

      // 3. 產生「學習表現與哪裡可以加強」具體診斷卡片
      const attemptedDims = DIMENSION_ORDER.filter(d => dimStats[d].attempted > 0);
      const unattemptedDims = DIMENSION_ORDER.filter(d => dimStats[d].attempted === 0);

      let strongDims = [];
      let weakDims = [];
      attemptedDims.forEach(d => {
        const rate = dimStats[d].correct / dimStats[d].attempted;
        if (rate >= 0.8) strongDims.push(d);
        else weakDims.push(d);
      });

      let strengthHtml = '';
      if (strongDims.length > 0) {
        strengthHtml = `
          <p class="text-sm text-stone-700 leading-relaxed">
            你在<strong class="text-sage-800">「${strongDims.join('、')}」</strong>面向的達成率達到 80% 以上，展現出穩健的文言文閱讀理解實力！
          </p>
        `;
      } else {
        strengthHtml = `
          <p class="text-sm text-stone-700 leading-relaxed">
            你已經跨出孟子經典探索的第一步！建議先對照各篇的白話語譯與文內點擊注釋，逐步建立閱讀信心。
          </p>
        `;
      }

      let improveListHtml = '';
      if (weakDims.length > 0) {
        improveListHtml = weakDims.map(d => {
          const rate = Math.round((dimStats[d].correct / dimStats[d].attempted) * 100);
          return `
            <li class="text-sm text-stone-700 leading-relaxed">
              <strong class="text-ochre-700">【${d}】（目前達成率 ${rate}%）：</strong>${DIMENSION_META[d].advice}
            </li>
          `;
        }).join('');
      } else {
        improveListHtml = `
          <li class="text-sm text-stone-700 leading-relaxed">
            目前已作答的題目表現非常優異！接下來可以繼續挑戰學習地圖上尚未閱讀的典籍，讓四個能力向度都累積更完整的練習紀錄。
          </li>
        `;
      }

      const unattemptedNote = unattemptedDims.length > 0
        ? `<div class="mt-3 pt-3 border-t border-ochre-200/70 text-xs text-ochre-800">💡 提醒：目前尚未練習到<strong>「${unattemptedDims.join('、')}」</strong>相關題型，建議繼續探索其他篇章以獲得更全面的能力分析。</div>`
        : '';

      document.getElementById('diagnostic-summary-cards').innerHTML = `
        <div class="p-5 rounded-2xl bg-sage-50/70 border border-sage-200/90 space-y-2.5">
          <div class="flex items-center gap-2 font-bold text-sage-800 text-sm">
            <span>🌟 目前表現亮點</span>
          </div>
          ${strengthHtml}
          <p class="text-xs text-stone-500 pt-1">
            目前已探索 ${practicedPassagesCount} 篇選文，尚有 ${unpracticedPassages.length} 篇典籍等待開啟。
          </p>
        </div>

        <div class="p-5 rounded-2xl bg-ochre-50/80 border border-ochre-200/90 space-y-2.5">
          <div class="flex items-center gap-2 font-bold text-ochre-800 text-sm">
            <span>🎯 接下來可以加強的地方</span>
          </div>
          <ul class="space-y-2 list-disc list-inside">
            ${improveListHtml}
          </ul>
          ${unattemptedNote}
        </div>
      `;

      // 4. 錯題訂正與一鍵跳轉複習清單
      const wrongSection = document.getElementById('wrong-questions-section');
      const optionLetters = ['A', 'B', 'C', 'D'];

      if (wrongItems.length === 0) {
        wrongSection.innerHTML = `
          <div class="p-4 rounded-xl bg-emerald-50/70 border border-emerald-200 text-sm text-emerald-800 flex items-center justify-between gap-3">
            <span>🎉 目前已作答的題目全數答對，沒有需要訂正的錯題！</span>
            ${unpracticedPassages.length > 0 ? `<button type="button" onclick="switchView('passage', ${unpracticedPassages[0].idx})" class="px-3.5 py-1.5 rounded-lg bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-semibold shrink-0 cursor-pointer">繼續挑戰〈${unpracticedPassages[0].title}〉→</button>` : ''}
          </div>
        `;
      } else {
        const itemsHtml = wrongItems.map(item => {
          const q = item.question;
          const dimMeta = DIMENSION_META[q.dimension];
          return `
            <div class="p-4 rounded-xl bg-white border border-rose-200/90 shadow-2xs flex flex-col sm:flex-row sm:items-center justify-between gap-4">
              <div class="space-y-1.5">
                <div class="flex flex-wrap items-center gap-2">
                  <span class="px-2 py-0.5 rounded bg-stone-100 text-stone-700 text-xs font-bold">選文${item.passageNumber}〈${item.passageTitle}〉第 ${item.localNum} 題</span>
                  <span class="px-2 py-0.5 rounded border text-[11px] font-semibold ${dimMeta.badgeClass}">${q.dimension}</span>
                </div>
                <p class="text-sm font-semibold text-ink">${q.prompt}</p>
                <p class="text-xs text-stone-600">
                  你的選擇：<span class="text-rose-600 font-bold">(${optionLetters[item.userChoice]}) ${q.options[item.userChoice]}</span>
                  <span class="mx-1.5 text-stone-300">|</span>
                  正確答案：<span class="text-emerald-700 font-bold">(${optionLetters[q.answer]}) ${q.options[q.answer]}</span>
                </p>
              </div>

              <button
                type="button"
                onclick="jumpToReviewPassage(${item.passageIdx})"
                class="px-3.5 py-2 rounded-xl bg-rose-50 hover:bg-rose-100 text-rose-700 border border-rose-200 text-xs font-bold shrink-0 transition cursor-pointer"
              >
                前往複習與看解析 →
              </button>
            </div>
          `;
        }).join('');

        wrongSection.innerHTML = `
          <div class="space-y-3 pt-2">
            <div class="flex items-center justify-between">
              <h4 class="text-sm font-bold text-rose-700">📌 待訂正題目清單（共 ${wrongItems.length} 題，點擊可直接跳轉該篇查看詳解與賞析）</h4>
            </div>
            <div class="space-y-2.5">
              ${itemsHtml}
            </div>
          </div>
        `;
      }
    }

    /**
     * 從報表直接跳轉至錯題所屬篇章，並自動開啟該篇的「名篇賞析」與解析方便複習
     */
    function jumpToReviewPassage(passageIdx) {
      checkedPassages[passageIdx] = true;
      switchView('passage', passageIdx);
    }

    /**
     * 複製學習表現分析報告至剪貼簿（無計分）
     */
    function copyResultSummary() {
      if (!latestReportSnapshot) return;
      const snap = latestReportSnapshot;

      const dimLines = DIMENSION_ORDER.map(dim => {
        const s = snap.dimStats[dim];
        if (s.attempted === 0) return `・${dim}：尚未練習`;
        const pct = Math.round((s.correct / s.attempted) * 100);
        return `・${dim}：答對 ${s.correct}/${s.attempted} 題（達成率 ${pct}%）`;
      }).join('\n');

      const text = `【孟子選讀學習地圖｜評量分析報告】\n學生：${snap.studentDisplay}\n閱讀進度：已練習 ${snap.practicedPassagesCount} / ${quizData.length} 篇典籍\n作答題數：${snap.totalAnswered} / ${totalQuestions} 題（正確率 ${snap.overallAccuracy}%）\n【四大語文能力分析】\n${dimLines}`;

      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      try {
        document.execCommand('copy');
        showToast('已複製學習分析報告，可直接貼上分享！');
      } catch (err) {
        showToast('複製失敗，請手動截圖報表畫面。');
      }
      document.body.removeChild(textarea);
    }

    /**
     * 開啟清除全部紀錄確認視窗
     */
    function openResetModal() {
      showModal(
        '清除所有練習紀錄',
        '確定要清除目前所有篇章的閱讀與作答紀錄，重新從學習地圖開始探索嗎？',
        [
          { label: '取消', primary: false, onClick: closeModal },
          {
            label: '確定清除',
            primary: true,
            onClick: () => {
              closeModal();
              for (const k in userAnswers) delete userAnswers[k];
              for (const k in visitedPassages) delete visitedPassages[k];
              for (const k in checkedPassages) delete checkedPassages[k];
              latestReportSnapshot = null;
              switchView('map');
              showToast('已清除全部學習紀錄！');
            }
          }
        ]
      );
    }

    /**
     * 自訂對話框控制
     */
    function showModal(title, message, buttons) {
      document.getElementById('modal-title').textContent = title;
      document.getElementById('modal-message').textContent = message;
      const actionsEl = document.getElementById('modal-actions');
      actionsEl.innerHTML = '';

      buttons.forEach(btnCfg => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.textContent = btnCfg.label;
        btn.className = btnCfg.primary
          ? 'px-4 py-2 rounded-xl bg-sage-600 hover:bg-sage-700 text-white text-sm font-semibold transition cursor-pointer'
          : 'px-4 py-2 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-700 text-sm font-medium transition cursor-pointer';
        btn.onclick = btnCfg.onClick;
        actionsEl.appendChild(btn);
      });

      document.getElementById('custom-modal').classList.remove('hidden');
    }

    function closeModal() {
      document.getElementById('custom-modal').classList.add('hidden');
    }

    /**
     * 底部輕量提示訊息
     */
    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2800);
    }

    // 初始化頁面：預設進入「學習地圖」視圖
    window.addEventListener('DOMContentLoaded', () => {
      switchView('map');
    });
  </script>
</body>
</html># mencius-reading
