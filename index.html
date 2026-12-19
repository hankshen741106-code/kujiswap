<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>酷吉一番賞玩家收購互助 - 交換刊登站</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Noto Sans TC & Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&family=Noto+Sans+TC:wght@400;500;700;900&display=swap" rel="stylesheet">
    <!-- Font Awesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans TC"', 'Inter', 'sans-serif'],
                    },
                    colors: {
                        cream: '#FFFBF5',
                        coral: '#FF6B4A',
                        coralhover: '#F05635',
                        amberwarm: '#F59E0B',
                        skyaccent: '#0EA5E9',
                        ink: '#1E293B',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            background-color: #FFFBF5;
            color: #1E293B;
            overflow-x: hidden;
        }
        .bg-pop-dots {
            background-image: radial-gradient(#E9E0D2 1.3px, transparent 1.3px);
            background-size: 22px 22px;
        }
        .kuji-card {
            transition: transform 0.2s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.2s ease;
        }
        .kuji-card:hover {
            transform: translateY(-4px);
            box-shadow: 0 14px 28px -10px rgba(30, 41, 59, 0.12);
        }
        .no-scrollbar::-webkit-scrollbar { display: none; }
        .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }
    </style>
</head>
<body class="bg-pop-dots min-h-screen flex flex-col">

    <!-- 頂部導覽列 -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-orange-100 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-3 flex flex-wrap items-center justify-between gap-3">
            <!-- 品牌 Logo 與副標 -->
            <div class="flex items-center gap-3 cursor-pointer" onclick="window.resetFilters()">
                <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-coral to-amber-400 text-white flex items-center justify-center shadow-md shadow-orange-200 shrink-0 -rotate-3">
                    <i class="fa-solid fa-ticket text-xl"></i>
                </div>
                <div>
                    <div class="flex flex-wrap items-center gap-2">
                        <h1 id="siteTitleText" class="text-base sm:text-lg font-black text-ink tracking-tight leading-tight">
                            酷吉一番賞玩家收購互助
                        </h1>
                        <!-- 即時連線狀態小徽章 -->
                        <span id="connectionBadge" class="inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-100 text-amber-800 border border-amber-200">
                            <span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>
                            尚未連接 Firebase / 示範模式
                        </span>
                    </div>
                    <p class="text-[11px] sm:text-xs text-slate-500 font-medium">
                        交換刊登站・想交換或割愛？直接私訊 LINE 告知管理員，免費幫您上架！
                    </p>
                </div>
            </div>

            <!-- 右側按鈕區 -->
            <div class="flex items-center gap-2 ml-auto">
                <button onclick="window.openLineModal()" class="bg-[#06C755] hover:bg-[#05b34c] text-white font-bold px-3.5 sm:px-4 py-2 rounded-full text-xs sm:text-sm shadow-md shadow-emerald-200/70 transition-all flex items-center gap-1.5 active:scale-95">
                    <i class="fa-brands fa-line text-base"></i>
                    <span class="hidden sm:inline">加管理員 LINE</span>
                    <span class="sm:hidden">LINE</span>
                </button>

                <!-- 管理員模式切換鎖頭 -->
                <button id="adminToggleBtn" onclick="window.handleAdminToggleClick()" title="管理員模式"
                    class="w-9 h-9 sm:w-auto sm:px-3.5 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold text-xs flex items-center justify-center gap-1.5 transition-all border border-slate-200">
                    <i id="adminToggleIcon" class="fa-solid fa-lock"></i>
                    <span id="adminToggleText" class="hidden sm:inline">管理員</span>
                </button>
            </div>
        </div>
    </header>

    <!-- 管理員專用工具列 (解鎖後顯示) -->
    <div id="adminToolbar" class="hidden sticky top-[69px] z-30 bg-ink text-white shadow-lg border-b border-slate-700">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-2.5 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-2 text-xs sm:text-sm font-bold text-amber-300">
                <i class="fa-solid fa-shield-halved"></i>
                <span>管理員模式已解鎖</span>
                <span id="adminSyncHint" class="hidden md:inline text-slate-400 font-normal text-xs ml-1"></span>
            </div>
            <div class="flex flex-wrap items-center gap-2">
                <button onclick="window.openItemModal()" class="bg-coral hover:bg-coralhover text-white font-bold px-3.5 py-1.5 rounded-xl text-xs transition-all flex items-center gap-1.5 shadow">
                    <i class="fa-solid fa-plus"></i> 快速新增交換單
                </button>
                <button onclick="window.openSettingsModal()" class="bg-slate-700 hover:bg-slate-600 text-white font-bold px-3 py-1.5 rounded-xl text-xs transition-all flex items-center gap-1.5">
                    <i class="fa-solid fa-gear"></i> 系統設定
                </button>
                <button onclick="window.exportDataJSON()" class="bg-slate-700 hover:bg-slate-600 text-white font-bold px-3 py-1.5 rounded-xl text-xs transition-all flex items-center gap-1.5">
                    <i class="fa-solid fa-download"></i> 匯出備份
                </button>
                <label class="bg-slate-700 hover:bg-slate-600 text-white font-bold px-3 py-1.5 rounded-xl text-xs transition-all flex items-center gap-1.5 cursor-pointer">
                    <i class="fa-solid fa-upload"></i> 匯入 JSON
                    <input type="file" accept=".json" onchange="window.importDataJSON(event)" class="hidden">
                </label>
                <button onclick="window.lockAdminMode()" class="bg-rose-500/20 hover:bg-rose-500/30 text-rose-300 border border-rose-500/30 font-bold px-3 py-1.5 rounded-xl text-xs transition-all flex items-center gap-1">
                    <i class="fa-solid fa-right-from-bracket"></i> 登出
                </button>
            </div>
        </div>
    </div>

    <!-- 主內容區 -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 w-full flex-1">

        <!-- 輕量數據條與使用提示 -->
        <div class="bg-gradient-to-r from-orange-50 via-amber-50 to-sky-50 border border-orange-200/70 rounded-3xl p-5 sm:p-6 mb-6 flex flex-col md:flex-row items-start md:items-center justify-between gap-4 shadow-sm">
            <div>
                <div class="inline-flex items-center gap-1.5 bg-white text-coral text-xs font-extrabold px-3 py-1 rounded-full shadow-sm border border-orange-100 mb-2">
                    <i class="fa-solid fa-bullhorn"></i> 免註冊・即時瀏覽・LINE 專人媒合
                </div>
                <h2 class="text-xl sm:text-2xl font-black text-ink">
                    瀏覽玩家最新釋出的一番賞交換清單
                </h2>
                <p class="text-xs sm:text-sm text-slate-600 mt-1">
                    看到有興趣的賞品，點開卡片一鍵複製 <span class="font-bold text-coral">#編號</span> 貼到管理員 LINE 即可聯繫安排！
                </p>
            </div>
            <div class="flex items-center gap-3 shrink-0 bg-white/90 px-4 py-3 rounded-2xl border border-orange-100 shadow-sm">
                <div class="text-center px-2">
                    <div id="statTotal" class="text-2xl font-black text-ink">0</div>
                    <div class="text-[11px] font-bold text-slate-500">總刊登數</div>
                </div>
                <div class="w-px h-8 bg-slate-200"></div>
                <div class="text-center px-2">
                    <div id="statOpen" class="text-2xl font-black text-emerald-600">0</div>
                    <div class="text-[11px] font-bold text-slate-500">交換中</div>
                </div>
                <div class="w-px h-8 bg-slate-200"></div>
                <div class="text-center px-2">
                    <div id="statDone" class="text-2xl font-black text-slate-400">0</div>
                    <div class="text-[11px] font-bold text-slate-500">已換出</div>
                </div>
            </div>
        </div>

        <!-- 多條件篩選列 -->
        <div class="bg-white rounded-2xl p-4 shadow-sm border border-slate-200/80 mb-6">
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-12 gap-3 items-center">
                <!-- 關鍵字搜尋 -->
                <div class="relative lg:col-span-4">
                    <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                    <input type="text" id="searchInput" oninput="window.renderCards()" placeholder="搜尋編號、品名、IP、賞項、暱稱..."
                        class="w-full pl-9 pr-4 py-2.5 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 focus:border-coral text-sm transition-all">
                </div>

                <!-- 作品/IP 篩選 -->
                <div class="lg:col-span-3">
                    <select id="filterIP" onchange="window.renderCards()"
                        class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm font-medium text-slate-700">
                        <option value="">全部作品 / IP</option>
                        <option value="航海王">航海王</option>
                        <option value="吉伊卡哇">吉伊卡哇</option>
                        <option value="葬送的芙莉蓮">葬送的芙莉蓮</option>
                        <option value="我的英雄學院">我的英雄學院</option>
                        <option value="寶可夢">寶可夢</option>
                        <option value="咒術迴戰">咒術迴戰</option>
                        <option value="鬼滅之刃">鬼滅之刃</option>
                        <option value="七龍珠">七龍珠</option>
                        <option value="其他">其他</option>
                    </select>
                </div>

                <!-- 賞項等級篩選 -->
                <div class="lg:col-span-2">
                    <select id="filterTier" onchange="window.renderCards()"
                        class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm font-medium text-slate-700">
                        <option value="">全部賞項</option>
                        <option value="A賞">A賞</option>
                        <option value="B賞">B賞</option>
                        <option value="C賞">C賞</option>
                        <option value="D賞">D賞</option>
                        <option value="最後賞">最後賞</option>
                        <option value="其他">其他</option>
                    </select>
                </div>

                <!-- 狀態切換 (全部 / 交換中 / 已換出) -->
                <div class="lg:col-span-3 flex items-center bg-slate-100 p-1 rounded-xl">
                    <button id="statusBtnAll" onclick="window.setStatusFilter('all')" class="flex-1 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-ink shadow-sm">
                        全部
                    </button>
                    <button id="statusBtnOpen" onclick="window.setStatusFilter('open')" class="flex-1 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-500 hover:text-ink">
                        交換中
                    </button>
                    <button id="statusBtnDone" onclick="window.setStatusFilter('done')" class="flex-1 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-500 hover:text-ink">
                        已換出
                    </button>
                </div>
            </div>
        </div>

        <!-- 交換卡片網格 -->
        <div id="cardsGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
            <!-- 由 JS 動態渲染 -->
        </div>

        <!-- 空狀態 -->
        <div id="emptyState" class="hidden text-center py-16 bg-white rounded-3xl border border-dashed border-slate-300 mt-4">
            <div class="w-16 h-16 bg-orange-50 rounded-full flex items-center justify-center mx-auto mb-4 text-coral text-2xl">
                <i class="fa-solid fa-box-open"></i>
            </div>
            <h3 class="text-lg font-bold text-ink mb-1">目前找不到符合條件的賞品</h3>
            <p class="text-sm text-slate-500 mb-4">試試看清除篩選條件，或直接聯繫管理員許願尋找！</p>
            <button onclick="window.resetFilters()" class="bg-ink hover:bg-slate-700 text-white font-bold px-5 py-2 rounded-full text-sm transition-all">
                顯示所有交換單
            </button>
        </div>
    </main>

    <!-- 頁尾 -->
    <footer class="bg-white border-t border-orange-100 py-6 text-center text-xs text-slate-500 mt-8">
        <div class="max-w-7xl mx-auto px-4 space-y-1">
            <p class="font-bold text-slate-700">酷吉一番賞玩家收購互助 - 交換刊登站</p>
            <p>溫馨提醒：所有交換資訊由管理員協助彙整上架。面交請約於人多明亮之公共場所；超商互寄建議雙方錄影開箱保障權益。</p>
        </div>
    </footer>

    <!-- ================= 彈窗：加管理員 LINE ================= -->
    <div id="lineModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/60 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-sm w-full p-6 shadow-2xl relative text-center">
            <button onclick="window.closeModal('lineModal')" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div class="w-16 h-16 rounded-2xl bg-[#06C755]/10 text-[#06C755] flex items-center justify-center mx-auto mb-3 text-4xl">
                <i class="fa-brands fa-line"></i>
            </div>
            <h3 class="text-xl font-black text-ink mb-1">加管理員 LINE 委託上架</h3>
            <p class="text-xs text-slate-500 mb-5 leading-relaxed">
                想免費刊登你的重複賞？或想詢問站上的交換單？<br>直接複製下方 LINE ID 私訊管理員即可！
            </p>
            <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 mb-4 flex items-center justify-between gap-2">
                <div class="text-left">
                    <div class="text-[10px] font-bold text-slate-400 uppercase tracking-wider">管理員 LINE ID</div>
                    <div id="displayLineId" class="text-base font-black text-ink">@kujiswap_tw</div>
                </div>
                <button onclick="window.copyAdminLineId()" class="bg-[#06C755] hover:bg-[#05b34c] text-white font-bold px-4 py-2 rounded-xl text-xs transition-all shrink-0">
                    <i class="fa-regular fa-copy mr-1"></i>複製
                </button>
            </div>
            <p class="text-[11px] text-slate-400">
                私訊時請提供：賞品照片、想換什麼、交易地區與您的暱稱。
            </p>
        </div>
    </div>

    <!-- ================= 彈窗：商品詳情 ================= -->
    <div id="detailModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/60 backdrop-blur-sm p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-2xl w-full shadow-2xl relative my-8 max-h-[90vh] overflow-y-auto">
            <button onclick="window.closeModal('detailModal')" class="sticky top-4 float-right mr-4 z-10 w-9 h-9 rounded-full bg-white/95 hover:bg-slate-100 shadow-md flex items-center justify-center text-slate-700">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div id="detailContent" class="p-6 sm:p-7"></div>
        </div>
    </div>

    <!-- ================= 彈窗：管理員密碼驗證 ================= -->
    <div id="pinModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/60 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-xs w-full p-6 shadow-2xl relative text-center">
            <button onclick="window.closeModal('pinModal')" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <div class="w-12 h-12 rounded-2xl bg-slate-100 text-ink flex items-center justify-center mx-auto mb-3 text-xl">
                <i class="fa-solid fa-lock"></i>
            </div>
            <h3 class="text-lg font-black text-ink mb-1">進入管理員模式</h3>
            <p class="text-xs text-slate-500 mb-4">請輸入管理員密碼以新增/管理交換單<br><span class="text-coral font-bold">(預設密碼：1234)</span></p>
            <form onsubmit="window.verifyAdminPin(event)" class="space-y-3">
                <input type="password" id="pinInput" required placeholder="輸入密碼" autofocus
                    class="w-full text-center tracking-widest text-lg font-bold px-4 py-2.5 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/40">
                <div id="pinError" class="hidden text-xs text-rose-500 font-bold">密碼錯誤，請重新輸入</div>
                <button type="submit" class="w-full bg-ink hover:bg-slate-700 text-white font-bold py-2.5 rounded-xl text-sm transition-all">
                    解鎖進入
                </button>
            </form>
        </div>
    </div>

    <!-- ================= 彈窗：管理員系統設定 (LINE / 密碼 / 標題 / Firebase 規則) ================= -->
    <div id="settingsModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/60 backdrop-blur-sm p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl relative my-8 max-h-[92vh] overflow-y-auto">
            <button onclick="window.closeModal('settingsModal')" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <h3 class="text-lg font-black text-ink mb-4 flex items-center gap-2">
                <i class="fa-solid fa-gear text-coral"></i> 系統設定與 Firebase 說明
            </h3>

            <form onsubmit="window.saveAdminSettings(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">網站標題</label>
                    <input type="text" id="settingSiteTitle" required placeholder="酷吉一番賞玩家收購互助"
                        class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                </div>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">管理員 LINE ID</label>
                        <input type="text" id="settingLineId" required placeholder="@kujiswap_tw"
                            class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">管理員密碼</label>
                        <input type="text" id="settingPin" required placeholder="1234"
                            class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                </div>
                <button type="submit" class="w-full bg-coral hover:bg-coralhover text-white font-bold py-2.5 rounded-xl text-sm transition-all shadow-md shadow-orange-200">
                    儲存設定並同步
                </button>
            </form>

            <!-- Firebase 連線說明與 Firestore 安全規則 -->
            <div class="mt-6 pt-5 border-t border-slate-200 space-y-3">
                <div class="flex items-center justify-between">
                    <h4 class="text-sm font-black text-ink flex items-center gap-1.5">
                        <i class="fa-solid fa-fire text-amber-500"></i> Firebase Firestore 連線設定
                    </h4>
                    <span id="settingsConnectionTag" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-800">
                        尚未連接
                    </span>
                </div>
                <p class="text-xs text-slate-500 leading-relaxed">
                    在 <code class="bg-slate-100 px-1.5 py-0.5 rounded text-coral font-bold">index.html</code> 程式碼最下方的 <code class="bg-slate-100 px-1.5 py-0.5 rounded text-ink font-bold">firebaseConfig</code> 區塊填入你的專案設定，即可自動啟用即時雲端同步。
                </p>
                <div class="bg-slate-900 rounded-2xl p-3.5 relative">
                    <div class="flex items-center justify-between mb-2">
                        <span class="text-[11px] font-bold text-slate-300">建議 Firestore 安全規則</span>
                        <button type="button" onclick="window.copyFirestoreRules()" class="text-[11px] font-bold bg-slate-700 hover:bg-slate-600 text-white px-2.5 py-1 rounded-lg transition-all">
                            <i class="fa-regular fa-copy mr-1"></i>複製規則
                        </button>
                    </div>
                    <pre id="firestoreRulesCode" class="text-[11px] text-emerald-300 font-mono overflow-x-auto leading-relaxed">rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /artifacts/{appId}/public/data/{col}/{docId} {
      allow read, write: if true;
    }
  }
}</pre>
                </div>
                <p class="text-[11px] text-slate-400">
                    ※ 以上規則方便快速測試，正式營運建議在 Firebase Console 進一步加入驗證限制。
                </p>
            </div>
        </div>
    </div>

    <!-- ================= 彈窗：快速新增 / 編輯交換單 ================= -->
    <div id="itemModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-ink/60 backdrop-blur-sm p-4 overflow-y-auto">
        <div class="bg-white rounded-3xl max-w-2xl w-full p-6 sm:p-7 shadow-2xl relative my-8 max-h-[92vh] overflow-y-auto">
            <button onclick="window.closeModal('itemModal')" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                <i class="fa-solid fa-xmark"></i>
            </button>
            <h3 id="itemModalTitle" class="text-xl font-black text-ink mb-1 flex items-center gap-2">
                <i class="fa-solid fa-plus-circle text-coral"></i> 快速新增交換單
            </h3>
            <p class="text-xs text-slate-500 mb-5">直接貼上玩家訊息即可；上傳圖片時會自動壓縮轉換為 Base64（符合 Firestore 單筆 1MB 限制）。</p>

            <form id="itemForm" onsubmit="window.handleItemSubmit(event)" class="space-y-4">
                <input type="hidden" id="editOriginalId">

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">編號 <span class="text-rose-500">*</span></label>
                        <input type="text" id="fieldCode" required placeholder="#K006"
                            class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 font-bold text-coral focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">作品 / IP <span class="text-rose-500">*</span></label>
                        <select id="fieldIP" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                            <option value="航海王">航海王</option>
                            <option value="吉伊卡哇">吉伊卡哇</option>
                            <option value="葬送的芙莉蓮">葬送的芙莉蓮</option>
                            <option value="我的英雄學院">我的英雄學院</option>
                            <option value="寶可夢">寶可夢</option>
                            <option value="咒術迴戰">咒術迴戰</option>
                            <option value="鬼滅之刃">鬼滅之刃</option>
                            <option value="七龍珠">七龍珠</option>
                            <option value="其他">其他</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">賞項等級 <span class="text-rose-500">*</span></label>
                        <select id="fieldTier" required class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                            <option value="A賞">A賞</option>
                            <option value="B賞">B賞</option>
                            <option value="C賞">C賞</option>
                            <option value="D賞">D賞</option>
                            <option value="最後賞">最後賞</option>
                            <option value="其他">其他</option>
                        </select>
                    </div>
                </div>

                <div class="bg-orange-50/70 p-4 rounded-2xl border border-orange-100 space-y-3">
                    <div>
                        <label class="block text-xs font-black text-coral mb-1">
                            <i class="fa-solid fa-gift mr-1"></i>賞品名稱 (Has) <span class="text-rose-500">*</span>
                        </label>
                        <input type="text" id="fieldHas" required placeholder="例如：航海王 新四皇 B賞 黑鬍子公仔"
                            class="w-full px-3.5 py-2 rounded-xl border border-orange-200 bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                    <div>
                        <label class="block text-xs font-black text-emerald-700 mb-1">
                            <i class="fa-solid fa-bullseye mr-1"></i>希望交換項目 / 收購目標 (Wants) <span class="text-rose-500">*</span>
                        </label>
                        <input type="text" id="fieldWant" required placeholder="例如：換 索隆A賞 或 直收 $1,200"
                            class="w-full px-3.5 py-2 rounded-xl border border-emerald-200 bg-white focus:outline-none focus:ring-2 focus:ring-emerald-400/30 text-sm">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">玩家暱稱 <span class="text-rose-500">*</span></label>
                        <input type="text" id="fieldOwner" required placeholder="例如：阿凱"
                            class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                    <div class="sm:col-span-2">
                        <label class="block text-xs font-bold text-slate-700 mb-1">交易地區 / 方式 <span class="text-rose-500">*</span></label>
                        <input type="text" id="fieldLocation" required placeholder="例如：台北萬華面交 / 7-11賣貨便"
                            class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">刊登狀態</label>
                        <select id="fieldStatus" class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm font-bold">
                            <option value="open">交換中</option>
                            <option value="done">已換出</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">圖片網址（或下方上傳自動壓縮）</label>
                        <input type="text" id="fieldImageUrl" oninput="window.previewImageInput()" placeholder="貼上圖片網址 https://..."
                            class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm">
                    </div>
                </div>

                <!-- 本機截圖上傳 (自動壓縮轉 Base64) -->
                <div class="flex flex-wrap items-center gap-3 bg-slate-50 p-3 rounded-xl border border-dashed border-slate-300">
                    <label class="bg-white hover:bg-slate-100 text-ink border border-slate-200 font-bold px-3.5 py-2 rounded-xl text-xs cursor-pointer transition-all shadow-sm flex items-center gap-1.5">
                        <i class="fa-solid fa-image text-skyaccent"></i> 上傳圖片（自動壓縮）
                        <input type="file" accept="image/*" onchange="window.handleLocalImageUpload(event)" class="hidden">
                    </label>
                    <button type="button" onclick="window.clearImageField()" class="text-xs text-slate-500 hover:text-rose-500 font-bold">
                        清除圖片
                    </button>
                    <span id="imgSizeHint" class="text-[11px] text-slate-400"></span>
                    <img id="formImagePreview" src="" alt="" class="hidden w-12 h-12 rounded-lg object-cover border border-slate-200 ml-auto">
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">盒況 / 備註說明</label>
                    <textarea id="fieldNotes" rows="2" placeholder="例如：全新未拆、代理版、八角良好，可微貼差價..."
                        class="w-full px-3.5 py-2 rounded-xl border border-slate-200 bg-slate-50 focus:bg-white focus:outline-none focus:ring-2 focus:ring-coral/30 text-sm resize-none"></textarea>
                </div>

                <div class="flex items-center justify-end gap-2 pt-2">
                    <button type="button" onclick="window.closeModal('itemModal')" class="px-5 py-2.5 rounded-xl text-sm font-bold text-slate-600 bg-slate-100 hover:bg-slate-200">
                        取消
                    </button>
                    <button type="submit" id="itemSubmitBtn" class="px-6 py-2.5 rounded-xl text-sm font-bold text-white bg-coral hover:bg-coralhover shadow-md shadow-orange-200">
                        立即上架
                    </button>
                </div>
            </form>
        </div>
    </div>

    <!-- 輕量級通知 Toast -->
    <div id="toast" class="fixed bottom-6 left-1/2 -translate-x-1/2 z-50 hidden bg-ink text-white px-5 py-2.5 rounded-full shadow-xl text-xs sm:text-sm font-bold flex items-center gap-2 transition-all">
        <i id="toastIcon" class="fa-solid fa-check-circle text-emerald-400"></i>
        <span id="toastMsg">操作成功</span>
    </div>

    <!-- ================= Firebase 與應用程式主邏輯 ================= -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import {
            getFirestore,
            collection,
            doc,
            setDoc,
            deleteDoc,
            onSnapshot
        } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

        // =========================================================================
        // 【請在此填入你的 Firebase 設定】
        // 填入真實 apiKey 與 projectId 後，網站將自動切換為 Firebase 即時雲端同步模式！
        // 若維持佔位符，將自動降級為本地示範模式 (localStorage)。
        // =========================================================================
        const firebaseConfig = {
            apiKey: "YOUR_API_KEY",
            authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
            projectId: "YOUR_PROJECT_ID",
            storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
            messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
            appId: "YOUR_APP_ID"
        };

        const APP_ID = typeof __app_id !== 'undefined' ? __app_id : 'kujiswap-lite';
        const STORAGE_KEY_ITEMS = 'kujiswap_lite_items_v2';
        const STORAGE_KEY_SETTINGS = 'kujiswap_lite_settings_v2';

        // 預設管理員設定
        const DEFAULT_SETTINGS = {
            siteTitle: '酷吉一番賞玩家收購互助',
            pin: '1234',
            lineId: '@kujiswap_tw'
        };

        // 預設 5 筆台灣一番賞示範資料
        const DEFAULT_ITEMS = [
            {
                id: '#K001',
                has: '航海王 艾爾巴夫 / B賞 索隆 公仔',
                ip: '航海王',
                tier: 'B賞',
                want: '換 A賞 魯夫（艾爾巴夫篇）或 直收 $1,350',
                owner: '阿凱',
                location: '台北萬華面交 / 7-11賣貨便',
                notes: '全新未拆，代理版，昨晚在西門抽到重複，八角刺人無損！',
                image: 'https://placehold.co/600x420/1E293B/FF6B4A?text=ONE+PIECE+ZORO+B',
                status: 'open',
                createdAt: '2026/12/19',
                updatedAt: 1734590005000
            },
            {
                id: '#K002',
                has: '吉伊卡哇 拉麵主題 / C賞 烏薩奇店員',
                ip: '吉伊卡哇',
                tier: 'C賞',
                want: '換 B賞 小八貓 或 A賞 吉伊卡哇（可微貼）',
                owner: '小芸',
                location: '台中面交 / 全家好賣+',
                notes: '全新含原盒未拆袋，誠心想換小八貓，可拍細圖給管理員轉傳確認。',
                image: 'https://placehold.co/600x420/FFF1F2/E11D48?text=CHIIKAWA+USAGI+C',
                status: 'open',
                createdAt: '2026/12/18',
                updatedAt: 1734590004000
            },
            {
                id: '#K003',
                has: '葬送的芙莉蓮 旅程的記憶 / A賞 芙莉蓮',
                ip: '葬送的芙莉蓮',
                tier: 'A賞',
                want: '換 最後賞 特別色芙莉蓮（我貼差價）',
                owner: '勇者欣梅爾',
                location: '台北車站面交 / 7-11賣貨便',
                notes: '日版金證空運剛到貨，全新未拆封，面交優先！',
                image: 'https://placehold.co/600x420/EEF2FF/4F46E5?text=FRIEREN+A+PRIZE',
                status: 'open',
                createdAt: '2026/12/17',
                updatedAt: 1734590003000
            },
            {
                id: '#K004',
                has: '我的英雄學院 連繫的心願 / 最後賞 爆豪勝己',
                ip: '我的英雄學院',
                tier: '最後賞',
                want: '換 C賞 轟焦凍 + D賞 綠谷出久',
                owner: '雄英班長',
                location: '新北板橋面交 / 超商互寄',
                notes: '已順利透過管理員媒合換出，感謝酷吉站長！',
                image: 'https://placehold.co/600x420/FEF3C7/D97706?text=MY+HERO+LAST+ONE',
                status: 'done',
                createdAt: '2026/12/15',
                updatedAt: 1734590002000
            },
            {
                id: '#K005',
                has: '寶可夢 Pikachu & Friends / B賞 伊布大玩偶',
                ip: '寶可夢',
                tier: 'B賞',
                want: '換 A賞 皮卡丘大玩偶 或 小賞餐盤一組',
                owner: '阿傑',
                location: '桃園面交 / 7-11賣貨便',
                notes: '原袋未拆封，無異味無髒污，可愛大隻！',
                image: 'https://placehold.co/600x420/ECFDF5/059669?text=POKEMON+EEVEE+B',
                status: 'open',
                createdAt: '2026/12/14',
                updatedAt: 1734590001000
            }
        ];

        // 狀態變數
        let db = null;
        let useFirebase = false;
        let items = [];
        let adminSettings = { ...DEFAULT_SETTINGS };
        let isAdminMode = false;
        let statusFilter = 'all'; // 'all' | 'open' | 'done'

        // 檢查是否已填入真實的 firebaseConfig
        function isFirebaseConfigured() {
            return (
                firebaseConfig.apiKey &&
                !firebaseConfig.apiKey.includes('YOUR_') &&
                firebaseConfig.projectId &&
                !firebaseConfig.projectId.includes('YOUR_')
            );
        }

        // Firestore 路徑輔助（遵守規範路徑 /artifacts/{appId}/public/data/...）
        function getItemsCol() {
            return collection(db, 'artifacts', APP_ID, 'public', 'data', 'items');
        }
        function getSettingsDoc() {
            return doc(db, 'artifacts', APP_ID, 'public', 'data', 'settings', 'config');
        }
        function toDocId(code) {
            return encodeURIComponent(code.trim().replace(/\//g, '_'));
        }

        // 更新頂部連線狀態徽章
        function updateConnectionBadge(connected, labelText) {
            const badge = document.getElementById('connectionBadge');
            const settingsTag = document.getElementById('settingsConnectionTag');
            const adminHint = document.getElementById('adminSyncHint');

            if (connected) {
                badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-100 text-emerald-800 border border-emerald-200';
                badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-500 animate-pulse"></span>${labelText || 'Firebase 即時同步中'}`;
                if (settingsTag) {
                    settingsTag.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800';
                    settingsTag.textContent = '已連線';
                }
                if (adminHint) adminHint.textContent = '（所有變更將即時同步至 Firebase 雲端）';
            } else {
                badge.className = 'inline-flex items-center gap-1 px-2 py-0.5 rounded-full text-[10px] font-bold bg-amber-100 text-amber-800 border border-amber-200';
                badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-amber-500"></span>${labelText || '尚未連接 Firebase / 示範模式'}`;
                if (settingsTag) {
                    settingsTag.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-amber-100 text-amber-800';
                    settingsTag.textContent = '本地示範模式';
                }
                if (adminHint) adminHint.textContent = '（目前為本地模式，僅儲存於此瀏覽器）';
            }
        }

        // 本地模式讀取與儲存
        function loadLocalData() {
            try {
                const s = localStorage.getItem(STORAGE_KEY_SETTINGS);
                adminSettings = s ? { ...DEFAULT_SETTINGS, ...JSON.parse(s) } : { ...DEFAULT_SETTINGS };
            } catch (e) {
                adminSettings = { ...DEFAULT_SETTINGS };
            }
            try {
                const i = localStorage.getItem(STORAGE_KEY_ITEMS);
                items = i ? JSON.parse(i) : [...DEFAULT_ITEMS];
                if (!i) localStorage.setItem(STORAGE_KEY_ITEMS, JSON.stringify(items));
            } catch (e) {
                items = [...DEFAULT_ITEMS];
            }
            applySettingsToUI();
            window.renderCards();
        }

        function saveLocalItems() {
            try {
                localStorage.setItem(STORAGE_KEY_ITEMS, JSON.stringify(items));
            } catch (e) {
                showToast('瀏覽器儲存空間已滿，建議改用圖片網址', true);
            }
        }

        function saveLocalSettings() {
            localStorage.setItem(STORAGE_KEY_SETTINGS, JSON.stringify(adminSettings));
        }

        function applySettingsToUI() {
            document.getElementById('siteTitleText').textContent = adminSettings.siteTitle || DEFAULT_SETTINGS.siteTitle;
            document.title = `${adminSettings.siteTitle || DEFAULT_SETTINGS.siteTitle} - 交換刊登站`;
            document.getElementById('displayLineId').textContent = adminSettings.lineId || DEFAULT_SETTINGS.lineId;
        }

        // 初始化應用程式
        async function initApp() {
            if (!isFirebaseConfigured()) {
                useFirebase = false;
                updateConnectionBadge(false, '尚未連接 Firebase / 示範模式');
                loadLocalData();
                return;
            }

            try {
                const app = initializeApp(firebaseConfig);
                db = getFirestore(app);
                useFirebase = true;
                updateConnectionBadge(true, 'Firebase 連線中...');

                // 監聽系統設定 settings/config
                onSnapshot(
                    getSettingsDoc(),
                    (snap) => {
                        if (snap.exists()) {
                            adminSettings = { ...DEFAULT_SETTINGS, ...snap.data() };
                        } else {
                            adminSettings = { ...DEFAULT_SETTINGS };
                        }
                        applySettingsToUI();
                    },
                    (err) => {
                        console.error('Firestore 設定讀取失敗:', err);
                    }
                );

                // 監聽交換單清單 items
                onSnapshot(
                    getItemsCol(),
                    (snapshot) => {
                        const list = [];
                        snapshot.forEach((d) => {
                            list.push(d.data());
                        });
                        // 依更新時間倒序排列
                        list.sort((a, b) => (b.updatedAt || 0) - (a.updatedAt || 0));
                        items = list;
                        updateConnectionBadge(true, 'Firebase 即時同步中');
                        window.renderCards();
                    },
                    (err) => {
                        console.error('Firestore 清單讀取失敗，降級為本地模式:', err);
                        useFirebase = false;
                        updateConnectionBadge(false, '連線失敗 / 已切換本地模式');
                        loadLocalData();
                        showToast('Firebase 連線失敗，已切換為本地示範模式', true);
                    }
                );
            } catch (e) {
                console.error('Firebase 初始化失敗:', e);
                useFirebase = false;
                updateConnectionBadge(false, '尚未連接 Firebase / 示範模式');
                loadLocalData();
            }
        }

        // Toast 提示
        function showToast(msg, isError = false) {
            const toast = document.getElementById('toast');
            const icon = document.getElementById('toastIcon');
            document.getElementById('toastMsg').textContent = msg;
            icon.className = isError ? 'fa-solid fa-circle-exclamation text-rose-400' : 'fa-solid fa-check-circle text-emerald-400';
            toast.classList.remove('hidden');
            clearTimeout(window._toastTimer);
            window._toastTimer = setTimeout(() => toast.classList.add('hidden'), 2600);
        }

        // 複製文字到剪貼簿 (相容 iframe)
        function copyText(text, successMsg = '已複製到剪貼簿！') {
            const ta = document.createElement('textarea');
            ta.value = text;
            ta.style.position = 'fixed';
            ta.style.left = '-9999px';
            document.body.appendChild(ta);
            ta.select();
            try {
                document.execCommand('copy');
                showToast(successMsg);
            } catch (e) {
                showToast('複製失敗，請手動選取複製', true);
            }
            document.body.removeChild(ta);
        }

        // 工具：賞項顏色樣式
        function getTierBadgeClass(tier) {
            if (tier === '最後賞') return 'bg-gradient-to-r from-amber-500 to-orange-500 text-white';
            if (tier === 'A賞') return 'bg-coral text-white';
            if (tier === 'B賞') return 'bg-rose-500 text-white';
            if (tier === 'C賞') return 'bg-skyaccent text-white';
            if (tier === 'D賞') return 'bg-emerald-600 text-white';
            return 'bg-slate-600 text-white';
        }

        // 工具：預設佔位圖 HTML
        function getPlaceholderHtml(ip, tier) {
            return `
                <div class="w-full h-full bg-gradient-to-br from-orange-100 via-amber-50 to-sky-100 flex flex-col items-center justify-center text-slate-500 p-4 text-center">
                    <i class="fa-solid fa-gift text-3xl text-coral/70 mb-2"></i>
                    <div class="text-xs font-black text-ink">${ip}</div>
                    <div class="text-[11px] font-bold text-slate-500">${tier}</div>
                </div>
            `;
        }

        // 彈窗開關
        window.openModal = (id) => {
            const el = document.getElementById(id);
            el.classList.remove('hidden');
            el.classList.add('flex');
        };
        window.closeModal = (id) => {
            const el = document.getElementById(id);
            el.classList.add('hidden');
            el.classList.remove('flex');
        };
        window.openLineModal = () => {
            document.getElementById('displayLineId').textContent = adminSettings.lineId || DEFAULT_SETTINGS.lineId;
            window.openModal('lineModal');
        };
        window.copyAdminLineId = () => {
            copyText(adminSettings.lineId || DEFAULT_SETTINGS.lineId, '已複製管理員 LINE ID！');
        };
        window.copyFirestoreRules = () => {
            const rules = document.getElementById('firestoreRulesCode').textContent;
            copyText(rules, '已複製 Firestore 安全規則！');
        };

        // 篩選控制
        window.setStatusFilter = (val) => {
            statusFilter = val;
            const inactive = 'flex-1 py-1.5 rounded-lg text-xs font-bold transition-all text-slate-500 hover:text-ink';
            document.getElementById('statusBtnAll').className = val === 'all' ? 'flex-1 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-ink shadow-sm' : inactive;
            document.getElementById('statusBtnOpen').className = val === 'open' ? 'flex-1 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-emerald-700 shadow-sm' : inactive;
            document.getElementById('statusBtnDone').className = val === 'done' ? 'flex-1 py-1.5 rounded-lg text-xs font-bold transition-all bg-white text-slate-700 shadow-sm' : inactive;
            window.renderCards();
        };

        window.resetFilters = () => {
            document.getElementById('searchInput').value = '';
            document.getElementById('filterIP').value = '';
            document.getElementById('filterTier').value = '';
            window.setStatusFilter('all');
        };

        // 渲染卡片網格
        window.renderCards = () => {
            const search = document.getElementById('searchInput').value.trim().toLowerCase();
            const ipFilter = document.getElementById('filterIP').value;
            const tierFilter = document.getElementById('filterTier').value;

            document.getElementById('statTotal').textContent = items.length;
            document.getElementById('statOpen').textContent = items.filter(i => i.status === 'open').length;
            document.getElementById('statDone').textContent = items.filter(i => i.status !== 'open').length;

            const filtered = items.filter(item => {
                if (statusFilter === 'open' && item.status !== 'open') return false;
                if (statusFilter === 'done' && item.status === 'open') return false;
                if (ipFilter && item.ip !== ipFilter) return false;
                if (tierFilter && item.tier !== tierFilter) return false;
                if (search) {
                    const text = `${item.id} ${item.has} ${item.want} ${item.ip} ${item.tier} ${item.owner} ${item.location} ${item.notes || ''}`.toLowerCase();
                    if (!text.includes(search)) return false;
                }
                return true;
            });

            const grid = document.getElementById('cardsGrid');
            const emptyState = document.getElementById('emptyState');

            if (filtered.length === 0) {
                grid.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }
            emptyState.classList.add('hidden');

            grid.innerHTML = filtered.map(item => {
                const isDone = item.status !== 'open';
                const safeId = item.id.replace(/'/g, "\\'");
                const imgSection = item.image
                    ? `<img src="${item.image}" alt="${item.has}" class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 ${isDone ? 'grayscale opacity-70' : ''}" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">
                       <div style="display:none;" class="w-full h-full">${getPlaceholderHtml(item.ip, item.tier)}</div>`
                    : getPlaceholderHtml(item.ip, item.tier);

                return `
                    <article onclick="window.openDetailModal('${safeId}')" class="kuji-card bg-white rounded-2xl border border-slate-200/80 overflow-hidden cursor-pointer flex flex-col group ${isDone ? 'opacity-85' : ''}">
                        <!-- 縮圖區 -->
                        <div class="relative aspect-[16/10] bg-slate-100 overflow-hidden">
                            ${imgSection}

                            <!-- 左上：賞項 + IP -->
                            <div class="absolute top-3 left-3 flex flex-wrap items-center gap-1.5">
                                <span class="px-2.5 py-1 rounded-lg text-[11px] font-black shadow-sm ${getTierBadgeClass(item.tier)}">${item.tier}</span>
                                <span class="px-2.5 py-1 rounded-lg text-[11px] font-bold bg-ink/80 backdrop-blur-sm text-white">${item.ip}</span>
                            </div>

                            <!-- 右上：狀態標籤 -->
                            <div class="absolute top-3 right-3">
                                ${isDone
                                    ? `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-slate-600/90 text-white shadow-sm">已換出</span>`
                                    : `<span class="px-2.5 py-1 rounded-full text-[11px] font-bold bg-emerald-500 text-white shadow-sm flex items-center gap-1"><span class="w-1.5 h-1.5 rounded-full bg-white animate-pulse"></span>交換中</span>`
                                }
                            </div>

                            <!-- 左下：編號標籤 -->
                            <div class="absolute bottom-2.5 left-3">
                                <span class="px-2 py-0.5 rounded-md text-[11px] font-black bg-white/95 text-ink shadow-sm">${item.id}</span>
                            </div>
                        </div>

                        <!-- 卡片文字區 -->
                        <div class="p-4 flex-1 flex flex-col gap-3">
                            <div>
                                <div class="text-[11px] font-bold text-coral mb-0.5">賞品名稱</div>
                                <h3 class="font-black text-ink text-base leading-snug line-clamp-2">${item.has}</h3>
                            </div>

                            <!-- 想換什麼 高亮框 -->
                            <div class="bg-emerald-50/80 border border-emerald-200/70 rounded-xl p-2.5 text-xs">
                                <div class="font-black text-emerald-700 mb-0.5 flex items-center gap-1">
                                    <i class="fa-solid fa-repeat"></i> 希望交換 / 目標
                                </div>
                                <div class="font-bold text-slate-800 line-clamp-2">${item.want}</div>
                            </div>

                            <!-- 玩家、地區與日期 -->
                            <div class="mt-auto pt-2.5 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">
                                <div class="flex items-center gap-1.5 font-bold text-slate-700">
                                    <i class="fa-regular fa-user text-coral"></i>
                                    <span>${item.owner}</span>
                                </div>
                                <span class="text-[11px]">${item.createdAt || ''}</span>
                            </div>
                            <div class="text-[11px] text-slate-500 truncate">
                                <i class="fa-solid fa-location-dot text-skyaccent mr-1"></i>${item.location}
                            </div>

                            <!-- 管理員模式快捷操作列 -->
                            ${isAdminMode ? `
                                <div onclick="event.stopPropagation()" class="pt-2.5 mt-1 border-t border-dashed border-slate-200 flex items-center gap-1.5">
                                    <button onclick="window.toggleItemStatus('${safeId}')" class="flex-1 py-1.5 rounded-lg text-[11px] font-bold transition-colors ${isDone ? 'bg-emerald-50 text-emerald-700 hover:bg-emerald-100' : 'bg-slate-100 text-slate-700 hover:bg-slate-200'}">
                                        <i class="fa-solid ${isDone ? 'fa-rotate-left' : 'fa-check'} mr-1"></i>${isDone ? '重新上架' : '標記已換出'}
                                    </button>
                                    <button onclick="window.openItemModal('${safeId}')" class="px-3 py-1.5 rounded-lg text-[11px] font-bold bg-sky-50 text-sky-700 hover:bg-sky-100">
                                        <i class="fa-solid fa-pen"></i> 編輯
                                    </button>
                                    <button onclick="window.deleteItem('${safeId}')" class="px-3 py-1.5 rounded-lg text-[11px] font-bold bg-rose-50 text-rose-600 hover:bg-rose-100">
                                        <i class="fa-solid fa-trash"></i>
                                    </button>
                                </div>
                            ` : ''}
                        </div>
                    </article>
                `;
            }).join('');
        };

        // 開啟詳情彈窗
        window.openDetailModal = (id) => {
            const item = items.find(i => i.id === id);
            if (!item) return;
            const isDone = item.status !== 'open';
            const copyPayload = `你好！我對 【${item.id}】${item.has} 有興趣，想詢問交換/收購！`;

            const imgHtml = item.image
                ? `<img src="${item.image}" class="w-full h-full object-contain bg-slate-900/5">`
                : getPlaceholderHtml(item.ip, item.tier);

            document.getElementById('detailContent').innerHTML = `
                <div class="space-y-5">
                    <div class="rounded-2xl overflow-hidden bg-slate-100 aspect-[16/10] border border-slate-200 relative">
                        ${imgHtml}
                        <div class="absolute top-3 left-3 flex gap-1.5">
                            <span class="px-2.5 py-1 rounded-lg text-xs font-black ${getTierBadgeClass(item.tier)}">${item.tier}</span>
                            <span class="px-2.5 py-1 rounded-lg text-xs font-bold bg-ink/85 text-white">${item.ip}</span>
                        </div>
                    </div>

                    <div>
                        <div class="flex items-center gap-2 mb-1.5">
                            <span class="text-sm font-black text-coral">${item.id}</span>
                            <span class="px-2.5 py-0.5 rounded-full text-xs font-bold ${isDone ? 'bg-slate-200 text-slate-600' : 'bg-emerald-100 text-emerald-700'}">
                                ${isDone ? '已換出' : '交換中'}
                            </span>
                            <span class="text-xs text-slate-400 ml-auto">刊登日期：${item.createdAt || '—'}</span>
                        </div>
                        <h2 class="text-xl sm:text-2xl font-black text-ink">${item.has}</h2>
                    </div>

                    <div class="bg-emerald-50 border border-emerald-200 rounded-2xl p-4">
                        <div class="text-xs font-black text-emerald-700 mb-1"><i class="fa-solid fa-repeat mr-1"></i>希望交換 / 目標</div>
                        <div class="text-base font-bold text-ink">${item.want}</div>
                    </div>

                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-sm bg-slate-50 p-4 rounded-2xl border border-slate-100">
                        <div><span class="text-slate-400 font-bold mr-2">玩家暱稱</span><strong class="text-ink">${item.owner}</strong></div>
                        <div><span class="text-slate-400 font-bold mr-2">地區與方式</span><strong class="text-ink">${item.location}</strong></div>
                    </div>

                    ${item.notes ? `
                        <div class="bg-amber-50/80 border border-amber-200/70 rounded-2xl p-4 text-sm text-slate-700 leading-relaxed">
                            <div class="text-xs font-black text-amber-700 mb-1"><i class="fa-regular fa-note-sticky mr-1"></i>盒況 / 備註說明</div>
                            ${item.notes}
                        </div>
                    ` : ''}

                    <div class="flex flex-col sm:flex-row gap-2.5 pt-2">
                        <button id="copyInquiryBtn"
                            class="flex-1 bg-coral hover:bg-coralhover text-white font-black py-3 px-4 rounded-2xl text-sm shadow-md shadow-orange-200 transition-all flex items-center justify-center gap-2">
                            <i class="fa-regular fa-copy"></i> 我有興趣！複製編號聯絡管理員
                        </button>
                        <button onclick="window.closeModal('detailModal'); window.openLineModal();"
                            class="bg-[#06C755] hover:bg-[#05b34c] text-white font-bold py-3 px-5 rounded-2xl text-sm transition-all flex items-center justify-center gap-1.5 shrink-0">
                            <i class="fa-brands fa-line text-lg"></i> 看 LINE ID
                        </button>
                    </div>
                </div>
            `;
            document.getElementById('copyInquiryBtn').onclick = () => {
                copyText(copyPayload, '已複製詢問訊息！快去貼給管理員 LINE 吧');
            };
            window.openModal('detailModal');
        };

        // ================= 管理員模式 =================
        window.handleAdminToggleClick = () => {
            if (isAdminMode) {
                window.lockAdminMode();
            } else {
                document.getElementById('pinInput').value = '';
                document.getElementById('pinError').classList.add('hidden');
                window.openModal('pinModal');
            }
        };

        window.verifyAdminPin = (e) => {
            e.preventDefault();
            const val = document.getElementById('pinInput').value.trim();
            if (val === (adminSettings.pin || '1234')) {
                isAdminMode = true;
                window.closeModal('pinModal');
                updateAdminUI();
                window.renderCards();
                showToast('已解鎖進入管理員模式！');
            } else {
                document.getElementById('pinError').classList.remove('hidden');
            }
        };

        window.lockAdminMode = () => {
            isAdminMode = false;
            updateAdminUI();
            window.renderCards();
            showToast('已登出管理員模式');
        };

        function updateAdminUI() {
            const toolbar = document.getElementById('adminToolbar');
            const btn = document.getElementById('adminToggleBtn');
            const icon = document.getElementById('adminToggleIcon');
            const text = document.getElementById('adminToggleText');

            if (isAdminMode) {
                toolbar.classList.remove('hidden');
                btn.className = 'w-9 h-9 sm:w-auto sm:px-3.5 rounded-full bg-amber-100 hover:bg-amber-200 text-amber-800 font-bold text-xs flex items-center justify-center gap-1.5 transition-all border border-amber-300';
                icon.className = 'fa-solid fa-lock-open';
                text.textContent = '管理中';
            } else {
                toolbar.classList.add('hidden');
                btn.className = 'w-9 h-9 sm:w-auto sm:px-3.5 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-600 font-bold text-xs flex items-center justify-center gap-1.5 transition-all border border-slate-200';
                icon.className = 'fa-solid fa-lock';
                text.textContent = '管理員';
            }
        }

        // 系統設定
        window.openSettingsModal = () => {
            document.getElementById('settingSiteTitle').value = adminSettings.siteTitle || DEFAULT_SETTINGS.siteTitle;
            document.getElementById('settingLineId').value = adminSettings.lineId || DEFAULT_SETTINGS.lineId;
            document.getElementById('settingPin').value = adminSettings.pin || DEFAULT_SETTINGS.pin;
            window.openModal('settingsModal');
        };

        window.saveAdminSettings = async (e) => {
            e.preventDefault();
            const newSettings = {
                siteTitle: document.getElementById('settingSiteTitle').value.trim(),
                lineId: document.getElementById('settingLineId').value.trim(),
                pin: document.getElementById('settingPin').value.trim()
            };
            adminSettings = newSettings;
            applySettingsToUI();

            if (useFirebase) {
                try {
                    await setDoc(getSettingsDoc(), newSettings);
                    showToast('系統設定已同步至 Firebase 雲端！');
                } catch (err) {
                    console.error(err);
                    showToast('同步至 Firebase 失敗，請檢查安全規則', true);
                }
            } else {
                saveLocalSettings();
                showToast('系統設定已儲存（本地模式）！');
            }
            window.closeModal('settingsModal');
        };

        // 自動產生下一個編號 (#K006...)
        function generateNextCode() {
            let maxNum = 0;
            items.forEach(item => {
                const match = (item.id || '').match(/\d+/);
                if (match) {
                    const n = parseInt(match[0], 10);
                    if (n > maxNum) maxNum = n;
                }
            });
            return `#K${String(maxNum + 1).padStart(3, '0')}`;
        }

        // 新增 / 編輯彈窗
        window.openItemModal = (editId = null) => {
            const form = document.getElementById('itemForm');
            form.reset();
            document.getElementById('editOriginalId').value = '';
            document.getElementById('formImagePreview').classList.add('hidden');
            document.getElementById('formImagePreview').src = '';
            document.getElementById('imgSizeHint').textContent = '';

            if (editId) {
                const item = items.find(i => i.id === editId);
                if (!item) return;
                document.getElementById('itemModalTitle').innerHTML = `<i class="fa-solid fa-pen-to-square text-coral"></i> 編輯交換單 ${item.id}`;
                document.getElementById('itemSubmitBtn').textContent = '儲存變更';
                document.getElementById('editOriginalId').value = item.id;
                document.getElementById('fieldCode').value = item.id;
                document.getElementById('fieldIP').value = item.ip;
                document.getElementById('fieldTier').value = item.tier;
                document.getElementById('fieldHas').value = item.has;
                document.getElementById('fieldWant').value = item.want;
                document.getElementById('fieldOwner').value = item.owner;
                document.getElementById('fieldLocation').value = item.location;
                document.getElementById('fieldStatus').value = item.status;
                document.getElementById('fieldImageUrl').value = item.image || '';
                document.getElementById('fieldNotes').value = item.notes || '';
                if (item.image) {
                    const p = document.getElementById('formImagePreview');
                    p.src = item.image;
                    p.classList.remove('hidden');
                }
            } else {
                document.getElementById('itemModalTitle').innerHTML = `<i class="fa-solid fa-plus-circle text-coral"></i> 快速新增交換單`;
                document.getElementById('itemSubmitBtn').textContent = '立即上架';
                document.getElementById('fieldCode').value = generateNextCode();
                document.getElementById('fieldStatus').value = 'open';
            }
            window.openModal('itemModal');
        };

        // 圖片上傳並自動壓縮轉為 Base64 (符合 Firestore 單筆 1MB 限制)
        window.handleLocalImageUpload = (e) => {
            const file = e.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = (ev) => {
                const img = new Image();
                img.onload = () => {
                    const canvas = document.createElement('canvas');
                    const maxDim = 900;
                    let { width, height } = img;
                    if (width > maxDim || height > maxDim) {
                        if (width > height) {
                            height = Math.round((height * maxDim) / width);
                            width = maxDim;
                        } else {
                            width = Math.round((width * maxDim) / height);
                            height = maxDim;
                        }
                    }
                    canvas.width = width;
                    canvas.height = height;
                    const ctx = canvas.getContext('2d');
                    ctx.drawImage(img, 0, 0, width, height);

                    // 嘗試以 JPEG 0.72 壓縮
                    let quality = 0.72;
                    let dataUrl = canvas.toDataURL('image/jpeg', quality);
                    while (dataUrl.length > 750000 && quality > 0.3) {
                        quality -= 0.1;
                        dataUrl = canvas.toDataURL('image/jpeg', quality);
                    }
                    const approxKB = Math.round((dataUrl.length * 0.75) / 1024);

                    if (approxKB > 900) {
                        showToast('圖片壓縮後仍超過 900KB，建議改貼圖片網址', true);
                        return;
                    }

                    document.getElementById('fieldImageUrl').value = dataUrl;
                    const p = document.getElementById('formImagePreview');
                    p.src = dataUrl;
                    p.classList.remove('hidden');
                    document.getElementById('imgSizeHint').textContent = `已壓縮約 ${approxKB} KB`;
                    showToast(`圖片已自動壓縮載入 (${approxKB} KB)`);
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        };

        window.previewImageInput = () => {
            const val = document.getElementById('fieldImageUrl').value.trim();
            const p = document.getElementById('formImagePreview');
            document.getElementById('imgSizeHint').textContent = '';
            if (val) {
                p.src = val;
                p.classList.remove('hidden');
            } else {
                p.classList.add('hidden');
            }
        };

        window.clearImageField = () => {
            document.getElementById('fieldImageUrl').value = '';
            document.getElementById('formImagePreview').classList.add('hidden');
            document.getElementById('formImagePreview').src = '';
            document.getElementById('imgSizeHint').textContent = '';
        };

        window.handleItemSubmit = async (e) => {
            e.preventDefault();
            const originalId = document.getElementById('editOriginalId').value;
            const today = new Date();
            const dateStr = `${today.getFullYear()}/${today.getMonth() + 1}/${today.getDate()}`;

            const newItem = {
                id: document.getElementById('fieldCode').value.trim() || generateNextCode(),
                ip: document.getElementById('fieldIP').value,
                tier: document.getElementById('fieldTier').value,
                has: document.getElementById('fieldHas').value.trim(),
                want: document.getElementById('fieldWant').value.trim(),
                owner: document.getElementById('fieldOwner').value.trim(),
                location: document.getElementById('fieldLocation').value.trim(),
                status: document.getElementById('fieldStatus').value,
                image: document.getElementById('fieldImageUrl').value.trim(),
                notes: document.getElementById('fieldNotes').value.trim(),
                createdAt: dateStr,
                updatedAt: Date.now()
            };

            if (originalId) {
                const prev = items.find(i => i.id === originalId);
                if (prev && prev.createdAt) newItem.createdAt = prev.createdAt;
            }

            if (useFirebase) {
                try {
                    if (originalId && originalId !== newItem.id) {
                        await deleteDoc(doc(getItemsCol(), toDocId(originalId)));
                    }
                    await setDoc(doc(getItemsCol(), toDocId(newItem.id)), newItem);
                    showToast(originalId ? `已更新並同步 ${newItem.id}` : `已成功上架並同步 ${newItem.id}！`);
                } catch (err) {
                    console.error(err);
                    showToast('寫入 Firebase 失敗（可能超過 1MB 或規則阻擋）', true);
                    return;
                }
            } else {
                if (originalId) {
                    const idx = items.findIndex(i => i.id === originalId);
                    if (idx !== -1) items[idx] = newItem;
                    showToast(`已更新交換單 ${newItem.id}`);
                } else {
                    items.unshift(newItem);
                    showToast(`已成功上架 ${newItem.id}！`);
                }
                saveLocalItems();
                window.renderCards();
            }

            window.closeModal('itemModal');
        };

        window.toggleItemStatus = async (id) => {
            const item = items.find(i => i.id === id);
            if (!item) return;
            const updated = {
                ...item,
                status: item.status === 'open' ? 'done' : 'open',
                updatedAt: Date.now()
            };
            if (useFirebase) {
                try {
                    await setDoc(doc(getItemsCol(), toDocId(id)), updated);
                    showToast(updated.status === 'done' ? `${id} 已標記為「已換出」` : `${id} 已重新上架`);
                } catch (err) {
                    console.error(err);
                    showToast('更新狀態失敗', true);
                }
            } else {
                item.status = updated.status;
                item.updatedAt = updated.updatedAt;
                saveLocalItems();
                window.renderCards();
                showToast(updated.status === 'done' ? `${id} 已標記為「已換出」` : `${id} 已重新上架`);
            }
        };

        window.deleteItem = async (id) => {
            if (useFirebase) {
                try {
                    await deleteDoc(doc(getItemsCol(), toDocId(id)));
                    showToast(`已從雲端刪除 ${id}`);
                } catch (err) {
                    console.error(err);
                    showToast('刪除失敗', true);
                }
            } else {
                items = items.filter(i => i.id !== id);
                saveLocalItems();
                window.renderCards();
                showToast(`已刪除交換單 ${id}`);
            }
        };

        // ================= 匯出 / 匯入 JSON 備份 =================
        window.exportDataJSON = () => {
            const dataStr = JSON.stringify(items, null, 2);
            const blob = new Blob([dataStr], { type: 'application/json' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            const today = new Date().toISOString().slice(0, 10);
            a.href = url;
            a.download = `kujiswap-backup-${today}.json`;
            a.click();
            URL.revokeObjectURL(url);
            showToast('已匯出 JSON 備份檔！');
        };

        window.importDataJSON = (e) => {
            const file = e.target.files?.[0];
            if (!file) return;
            const reader = new FileReader();
            reader.onload = async (ev) => {
                try {
                    const parsed = JSON.parse(ev.target.result);
                    if (!Array.isArray(parsed)) {
                        showToast('檔案格式不正確（需為陣列格式）', true);
                        return;
                    }
                    if (useFirebase) {
                        for (const item of parsed) {
                            if (item && item.id) {
                                await setDoc(doc(getItemsCol(), toDocId(item.id)), {
                                    ...item,
                                    updatedAt: item.updatedAt || Date.now()
                                });
                            }
                        }
                        showToast(`已匯入並同步 ${parsed.length} 筆資料至 Firebase！`);
                    } else {
                        items = parsed;
                        saveLocalItems();
                        window.renderCards();
                        showToast(`成功匯入 ${parsed.length} 筆交換資料！`);
                    }
                } catch (err) {
                    console.error(err);
                    showToast('讀取或匯入 JSON 失敗', true);
                }
            };
            reader.readAsText(file);
            e.target.value = '';
        };

        // 啟動
        initApp();
    </script>
</body>
</html>
