# salicylic-acid-simulation
A simulation
<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>水楊酸酒精溶解與重結晶互動模擬器</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Noto+Sans+TC:wght@300;400;500;700&display=swap');
        body {
            font-family: 'Noto Sans TC', sans-serif;
            background-color: #0f172a;
            color: #f1f5f9;
        }
        /* Custom scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #1e293b;
        }
        ::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 3px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-between overflow-x-hidden">

    <!-- Header -->
    <header class="border-b border-slate-800 bg-slate-900/80 backdrop-blur-md sticky top-0 z-50 px-6 py-4">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-4">
            <div class="flex items-center gap-3">
                <div class="p-2 bg-emerald-500/10 rounded-lg border border-emerald-500/30">
                    <i data-lucide="beaker" class="w-6 h-6 text-emerald-400"></i>
                </div>
                <div>
                    <h1 class="text-xl font-bold tracking-wide text-slate-100">水楊酸重結晶模擬實驗室</h1>
                    <p class="text-xs text-slate-400">Salicylic Acid Recrystallization Simulator</p>
                </div>
            </div>
            <div class="flex items-center gap-2 text-sm bg-slate-800 px-3 py-1.5 rounded-full border border-slate-700">
                <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                <span class="text-slate-300 font-medium">虛擬實驗環境運作中</span>
            </div>
        </div>
    </header>

    <!-- Main Content -->
    <main class="flex-grow max-w-7xl w-full mx-auto p-4 sm:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Left Panel: Controls & Info (5 cols) -->
        <div class="lg:col-span-5 flex flex-col gap-6">
            
            <!-- Step Navigation -->
            <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-4 backdrop-blur-sm">
                <h3 class="text-xs font-semibold uppercase tracking-wider text-slate-400 mb-3">實驗進度</h3>
                <div class="grid grid-cols-3 gap-2">
                    <button id="btn-step-1" onclick="switchStep(1)" class="py-2 px-3 rounded-lg text-xs font-medium border transition-all flex flex-col items-center gap-1 bg-emerald-500/10 border-emerald-500 text-emerald-400">
                        <span class="text-base font-bold">1</span>
                        <span>酒精溶解</span>
                    </button>
                    <button id="btn-step-2" onclick="switchStep(2)" class="py-2 px-3 rounded-lg text-xs font-medium border transition-all flex flex-col items-center gap-1 bg-slate-800/50 border-slate-700 text-slate-400 hover:bg-slate-800">
                        <span class="text-base font-bold">2</span>
                        <span>取樣滴加</span>
                    </button>
                    <button id="btn-step-3" onclick="switchStep(3)" class="py-2 px-3 rounded-lg text-xs font-medium border transition-all flex flex-col items-center gap-1 bg-slate-800/50 border-slate-700 text-slate-400 hover:bg-slate-800">
                        <span class="text-base font-bold">3</span>
                        <span>蒸發結晶</span>
                    </button>
                </div>
            </div>

            <!-- Contextual Controls Card -->
            <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-6 backdrop-blur-sm flex-grow flex flex-col justify-between min-h-[320px]">
                
                <!-- Dynamic Content Based on Step -->
                <div id="controls-container">
                    <!-- Step 1 Controls -->
                    <div id="controls-step-1" class="space-y-5">
                        <div class="flex items-center gap-2 text-emerald-400 font-bold text-lg">
                            <i data-lucide="beaker"></i>
                            <h2>步驟一：高濃度酒精溶解</h2>
                        </div>
                        <p class="text-sm text-slate-300 leading-relaxed">
                            水楊酸（Salicylic Acid）是脂溶性有機酸，在水中的溶解度極低，但能極好地溶解於<strong>乙醇（酒精）</strong>中。在這裡，我們將利用 95% 乙醇作為溶劑。
                        </p>
                        
                        <div class="p-4 bg-slate-800/40 rounded-xl border border-slate-700/50 space-y-4">
                            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider">實驗操作</h4>
                            
                            <!-- Powder Add Trigger -->
                            <div class="flex items-center justify-between gap-4">
                                <div>
                                    <p class="text-sm font-semibold text-slate-200">1. 加入水楊酸粉末</p>
                                    <p class="text-xs text-slate-400">加入 2.0g 晶體粉末</p>
                                </div>
                                <button id="btn-add-powder" onclick="addPowder()" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all shadow-md shadow-emerald-900/20 flex items-center gap-1">
                                    <i data-lucide="plus-circle" class="w-4 h-4"></i> 倒入粉末
                                </button>
                            </div>

                            <!-- Stirrer Slider -->
                            <div class="space-y-2">
                                <div class="flex justify-between text-xs">
                                    <span class="font-semibold text-slate-200">2. 磁力攪拌器轉速</span>
                                    <span id="stirrer-speed-label" class="text-emerald-400 font-mono">關閉 (0 RPM)</span>
                                </div>
                                <input id="stirrer-speed-input" type="range" min="0" max="1000" step="100" value="0" oninput="updateStirrerSpeed(this.value)" class="w-full accent-emerald-500 bg-slate-700 h-1.5 rounded-lg appearance-none cursor-pointer">
                            </div>

                            <!-- Dissolution Progress Bar -->
                            <div class="space-y-1.5">
                                <div class="flex justify-between text-xs">
                                    <span class="font-semibold text-slate-200">溶解進度</span>
                                    <span id="dissolve-progress-label" class="text-emerald-400 font-mono">0%</span>
                                </div>
                                <div class="w-full bg-slate-700/50 rounded-full h-2 overflow-hidden border border-slate-600/30">
                                    <div id="dissolve-progress-bar" class="bg-emerald-500 h-full w-0 transition-all duration-300"></div>
                                </div>
                            </div>
                        </div>
                    </div>

                    <!-- Step 2 Controls -->
                    <div id="controls-step-2" class="space-y-5 hidden">
                        <div class="flex items-center gap-2 text-sky-400 font-bold text-lg">
                            <i data-lucide="pipette"></i>
                            <h2>步驟二：微量移液管取樣</h2>
                        </div>
                        <p class="text-sm text-slate-300 leading-relaxed">
                            當水楊酸完全溶解後，我們需要使用微量移液管吸取定量溶液，並小心滴加到乾淨的<strong>玻璃載玻片</strong>上。
                        </p>

                        <div class="p-4 bg-slate-800/40 rounded-xl border border-slate-700/50 space-y-4">
                            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider">實驗操作</h4>
                            
                            <div class="space-y-3">
                                <button id="btn-pipette-draw" onclick="pipetteDraw()" class="w-full py-2.5 bg-sky-600 hover:bg-sky-500 disabled:opacity-50 disabled:hover:bg-sky-600 text-white rounded-lg text-xs font-medium transition-all shadow-md flex items-center justify-center gap-2">
                                    <i data-lucide="arrow-down-to-line" class="w-4 h-4"></i> <span>1. 吸取飽和溶液</span>
                                </button>
                                <button id="btn-pipette-drop" onclick="pipetteDrop()" disabled class="w-full py-2.5 bg-sky-600 hover:bg-sky-500 disabled:opacity-40 disabled:hover:bg-sky-600 text-white rounded-lg text-xs font-medium transition-all shadow-md flex items-center justify-center gap-2">
                                    <i data-lucide="arrow-up-from-line" class="w-4 h-4"></i> <span>2. 滴在載玻片中央</span>
                                </button>
                            </div>

                            <div class="text-xs bg-slate-800/80 p-3 rounded-lg border border-slate-700/50 text-slate-400 space-y-1">
                                <p class="font-semibold text-slate-300">狀態指示：</p>
                                <p id="pipette-status">請先在步驟一完成溶解，或點擊「吸取溶液」開始。</p>
                            </div>
                        </div>
                    </div>

                    <!-- Step 3 Controls -->
                    <div id="controls-step-3" class="space-y-5 hidden">
                        <div class="flex items-center gap-2 text-violet-400 font-bold text-lg">
                            <i data-lucide="sparkles"></i>
                            <h2>步驟三：蒸發結晶與偏光顯微鏡</h2>
                        </div>
                        <p class="text-sm text-slate-300 leading-relaxed">
                            酒精（乙醇）極易揮發。當酒精逸散時，水楊酸溶液達到<strong>過飽和狀態</strong>，晶體便會從邊緣（最薄、蒸發最快處）開始成核，迅速向內長出美麗的針狀晶體。
                        </p>

                        <div class="p-4 bg-slate-800/40 rounded-xl border border-slate-700/50 space-y-4">
                            <h4 class="text-xs font-bold text-slate-400 uppercase tracking-wider">晶體生長控制器</h4>
                            
                            <!-- Temperature Slider -->
                            <div class="space-y-2">
                                <div class="flex justify-between text-xs">
                                    <span class="font-semibold text-slate-200">實驗環境溫度 (熱源)</span>
                                    <span id="temp-label" class="text-violet-400 font-mono">25 °C</span>
                                </div>
                                <input id="temp-input" type="range" min="15" max="65" step="5" value="25" oninput="updateTemp(this.value)" class="w-full accent-violet-500 bg-slate-700 h-1.5 rounded-lg appearance-none cursor-pointer">
                                <p class="text-[10px] text-slate-400">※ 提高溫度會大幅加速乙醇蒸發與結晶速度。</p>
                            </div>

                            <!-- Polarized Toggle -->
                            <div class="flex items-center justify-between p-2.5 bg-slate-800/80 rounded-lg border border-slate-700">
                                <div class="flex items-center gap-2">
                                    <i data-lucide="eye" class="text-violet-400 w-4 h-4"></i>
                                    <div>
                                        <p class="text-xs font-bold text-slate-200">偏光顯微鏡模式</p>
                                        <p class="text-[10px] text-slate-400">利用雙折射展現晶體干涉色</p>
                                    </div>
                                </div>
                                <button id="btn-polar-toggle" onclick="togglePolarized()" class="relative inline-flex h-6 w-11 items-center rounded-full bg-slate-600 transition-all duration-300 focus:outline-none">
                                    <span class="sr-only">Toggle Polarized</span>
                                    <span id="polar-dot" class="inline-block h-4 w-4 transform rounded-full bg-white transition-all duration-300 translate-x-1"></span>
                                </button>
                            </div>

                            <!-- Reset Crystallization -->
                            <button onclick="resetCrystallization()" class="w-full py-2 bg-slate-800 hover:bg-slate-700 border border-slate-700 text-slate-300 rounded-lg text-xs font-medium transition-all flex items-center justify-center gap-1.5">
                                <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i> 重置結晶過程
                            </button>
                        </div>
                    </div>
                </div>

                <!-- Footer Navigation -->
                <div class="mt-6 pt-4 border-t border-slate-800 flex justify-between gap-4">
                    <button id="btn-prev" onclick="navigateStep(-1)" disabled class="px-4 py-2 bg-slate-800/40 hover:bg-slate-800 border border-slate-700 text-slate-400 disabled:opacity-30 disabled:hover:bg-slate-800/40 rounded-lg text-xs font-medium transition-all flex items-center gap-1">
                        <i data-lucide="arrow-left" class="w-3.5 h-3.5"></i> 上一步
                    </button>
                    <button id="btn-next" onclick="navigateStep(1)" class="px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all flex items-center gap-1">
                        下一步 <i data-lucide="arrow-right" class="w-3.5 h-3.5"></i>
                    </button>
                </div>
            </div>

            <!-- Scientific Explanation Card -->
            <div class="bg-slate-900/60 border border-slate-800 rounded-2xl p-5 backdrop-blur-sm">
                <div class="flex items-start gap-3">
                    <div class="p-1.5 bg-blue-500/10 rounded border border-blue-500/30 mt-0.5">
                        <i data-lucide="info" class="w-4 h-4 text-blue-400"></i>
                    </div>
                    <div>
                        <h4 class="text-xs font-bold text-slate-300 uppercase tracking-wider mb-1">科學原理解析</h4>
                        <p id="scientific-info" class="text-xs text-slate-400 leading-relaxed">
                            水楊酸具有特殊的針狀結晶構造。在乙醇溶液中，隨著乙醇分子迅速飛散到空氣中，溶液表面的局部的過飽和度驟增，觸發「晶核」的生成。
                        </p>
                    </div>
                </div>
            </div>

        </div>

        <!-- Right Panel: Immersive Simulation Canvas (7 cols) -->
        <div class="lg:col-span-7 flex flex-col gap-4">
            
            <!-- Canvas Container Frame -->
            <div class="bg-slate-950 border-2 border-slate-800 rounded-3xl overflow-hidden shadow-2xl relative flex-grow flex flex-col min-h-[480px]">
                
                <!-- Screen Glow Effect -->
                <div class="absolute inset-0 bg-radial-at-t from-slate-900 via-transparent to-transparent opacity-40 pointer-events-none"></div>

                <!-- Simulation Header -->
                <div class="bg-slate-900/90 border-b border-slate-800 px-5 py-3 flex justify-between items-center z-10">
                    <div class="flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-red-500 animate-pulse"></span>
                        <span class="text-xs font-bold tracking-wider text-slate-300 uppercase" id="canvas-title">實驗視角：酒精溶解過程</span>
                    </div>
                    <div class="flex gap-1.5">
                        <div class="w-2.5 h-2.5 rounded-full bg-slate-700"></div>
                        <div class="w-2.5 h-2.5 rounded-full bg-slate-700"></div>
                        <div class="w-2.5 h-2.5 rounded-full bg-slate-700"></div>
                    </div>
                </div>

                <!-- Active Viewport -->
                <div class="relative flex-grow flex items-center justify-center p-4">
                    
                    <!-- STEP 1 VIEWPORT: BEAKER -->
                    <div id="view-step-1" class="w-full h-full flex flex-col items-center justify-center gap-4">
                        <div class="relative w-72 h-80 flex items-center justify-center">
                            <!-- Beaker Graphic and Particles Container -->
                            <canvas id="beaker-canvas" width="280" height="320" class="relative z-10"></canvas>
                        </div>
                        <div class="text-center">
                            <span class="text-xs font-mono text-slate-400 bg-slate-900 px-3 py-1 rounded border border-slate-800/80">
                                乙醇含量: 95% ｜ 磁力攪拌轉速: <span id="current-rpm" class="text-emerald-400">0</span> RPM
                            </span>
                        </div>
                    </div>

                    <!-- STEP 2 VIEWPORT: PIPETTE & SLIDE -->
                    <div id="view-step-2" class="w-full h-full hidden flex-col items-center justify-center gap-6">
                        <div class="relative w-full max-w-[500px] h-80 bg-slate-900/40 rounded-2xl border border-slate-800/50 flex items-center justify-center overflow-hidden">
                            <!-- Pipette animation canvas -->
                            <canvas id="pipette-canvas" width="500" height="320" class="absolute inset-0 z-10 cursor-pointer"></canvas>
                            <div class="absolute bottom-4 text-xs text-slate-400 text-center pointer-events-none">
                                點擊畫面上任何地方，或點擊左側控制鈕進行操作
                            </div>
                        </div>
                        <div class="text-center">
                            <span id="pipette-readout" class="text-xs font-mono text-slate-400 bg-slate-900 px-3 py-1 rounded border border-slate-800/80">
                                玻璃載玻片：已就位
                            </span>
                        </div>
                    </div>

                    <!-- STEP 3 VIEWPORT: MICROSCOPE -->
                    <div id="view-step-3" class="w-full h-full hidden flex flex-col items-center justify-center gap-4">
                        <!-- Microscope circle viewfinder -->
                        <div class="relative w-80 h-80 md:w-96 md:h-96 rounded-full border-4 border-slate-800 overflow-hidden shadow-[0_0_50px_rgba(0,0,0,0.8)] bg-black flex items-center justify-center">
                            <!-- Polarized Rainbow Background Effect when turned on -->
                            <div id="microscope-bg" class="absolute inset-0 bg-slate-950 transition-all duration-700"></div>
                            
                            <!-- Microscope Crosshair -->
                            <div class="absolute inset-0 border-l border-t border-slate-800/40 pointer-events-none z-20 flex items-center justify-center">
                                <div class="w-24 h-24 rounded-full border border-slate-800/25"></div>
                            </div>
                            
                            <canvas id="crystal-canvas" width="400" height="400" class="absolute inset-0 z-10"></canvas>
                        </div>
                        
                        <!-- Progress indicator slider/bar under microscope -->
                        <div class="w-full max-w-sm space-y-2 px-4">
                            <div class="flex justify-between text-xs text-slate-400 font-mono">
                                <span>酒精殘留: <span id="alcohol-remaining">100</span>%</span>
                                <span class="text-violet-400 font-bold">結晶生成率: <span id="crystal-percent">0</span>%</span>
                            </div>
                            <div class="w-full bg-slate-900/80 border border-slate-800 rounded-full h-2.5 overflow-hidden">
                                <div id="crystal-progress-bar" class="bg-gradient-to-r from-violet-500 to-fuchsia-500 h-full w-0 transition-all duration-300"></div>
                            </div>
                        </div>
                    </div>

                </div>

                <!-- Simulation Controls Overlay -->
                <div class="bg-slate-900/50 border-t border-slate-800/60 px-5 py-2.5 flex justify-between items-center text-xs text-slate-400">
                    <div class="flex items-center gap-4">
                        <span id="status-bulb" class="flex h-2 w-2 relative">
                            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span>
                            <span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>
                        </span>
                        <span id="status-text">待命：請倒入粉末以配製溶液</span>
                    </div>
                    <button onclick="globalReset()" class="text-slate-500 hover:text-slate-300 transition-all flex items-center gap-1 font-medium">
                        <i data-lucide="refresh-cw" class="w-3.5 h-3.5"></i> 全系統重置
                    </button>
                </div>

            </div>

        </div>

    </main>

    <!-- Footer Info -->
    <footer class="border-t border-slate-900 bg-slate-950 py-3 text-center text-xs text-slate-500">
        <p>© 2026 虛擬化學重結晶實驗室 ｜ 基於物理性與偏光光學原理模擬</p>
    </footer>

    <!-- Interactive JS Application -->
    <script>
        // Init Lucide
        lucide.createIcons();

        // ----------------------------------------------------
        // STATE MANAGEMENT
        // ----------------------------------------------------
        let state = {
            step: 1,
            // Step 1: Dissolution
            powderLevel: 0,       // 0: none, 1: added, 2: partially dissolved, 3: fully dissolved
            stirrerSpeed: 0,     // 0 to 1000 RPM
            dissolutionPercent: 0, // 0 to 100
            powderParticles: [],  // Particle structures
            
            // Step 2: Sampling
            pipetteState: 'empty', // 'empty', 'filling', 'filled', 'dropping', 'dropped'
            pipetteProgress: 0,
            dropletX: 250,
            dropletY: 220,

            // Step 3: Crystallization
            evaporationPercent: 0, // 0 to 100
            temp: 25,              // Environment temp (15 - 65)
            isPolarized: false,
            crystalSeeds: [],      // Dynamic crystal branches
            evaporating: false     // Is crystallization simulation running
        };

        // ----------------------------------------------------
        // DOM ELEMENTS
        // ----------------------------------------------------
        const dom = {
            stepButtons: [
                document.getElementById('btn-step-1'),
                document.getElementById('btn-step-2'),
                document.getElementById('btn-step-3')
            ],
            stepControls: [
                document.getElementById('controls-step-1'),
                document.getElementById('controls-step-2'),
                document.getElementById('controls-step-3')
            ],
            stepViews: [
                document.getElementById('view-step-1'),
                document.getElementById('view-step-2'),
                document.getElementById('view-step-3')
            ],
            canvasTitle: document.getElementById('canvas-title'),
            statusText: document.getElementById('status-text'),
            statusBulb: document.getElementById('status-bulb'),
            
            // Nav
            btnPrev: document.getElementById('btn-prev'),
            btnNext: document.getElementById('btn-next'),

            // Step 1 DOMs
            btnAddPowder: document.getElementById('btn-add-powder'),
            stirrerSpeedLabel: document.getElementById('stirrer-speed-label'),
            stirrerSpeedInput: document.getElementById('stirrer-speed-input'),
            dissolveProgressLabel: document.getElementById('dissolve-progress-label'),
            dissolveProgressBar: document.getElementById('dissolve-progress-bar'),
            currentRpm: document.getElementById('current-rpm'),
            beakerCanvas: document.getElementById('beaker-canvas'),

            // Step 2 DOMs
            btnPipetteDraw: document.getElementById('btn-pipette-draw'),
            btnPipetteDrop: document.getElementById('btn-pipette-drop'),
            pipetteStatus: document.getElementById('pipette-status'),
            pipetteReadout: document.getElementById('pipette-readout'),
            pipetteCanvas: document.getElementById('pipette-canvas'),

            // Step 3 DOMs
            tempLabel: document.getElementById('temp-label'),
            tempInput: document.getElementById('temp-input'),
            btnPolarToggle: document.getElementById('btn-polar-toggle'),
            polarDot: document.getElementById('polar-dot'),
            microscopeBg: document.getElementById('microscope-bg'),
            alcoholRemaining: document.getElementById('alcohol-remaining'),
            crystalPercent: document.getElementById('crystal-percent'),
            crystalProgressBar: document.getElementById('crystal-progress-bar'),
            crystalCanvas: document.getElementById('crystal-canvas'),
            scientificInfo: document.getElementById('scientific-info')
        };

        // Canvas context pointers
        let beakerCtx = dom.beakerCanvas.getContext('2d');
        let pipetteCtx = dom.pipetteCanvas.getContext('2d');
        let crystalCtx = dom.crystalCanvas.getContext('2d');

        // Scientific explanations text database
        const infoDatabase = {
            1: "水楊酸含有羥基與羧基，屬於弱酸性物質，分子間有強烈的氫鍵結合。由於水楊酸是高度親脂性的，極性較低，因此在極性極大的水中難溶（常溫大約只有 0.2g/100mL），但能輕易溶解於乙醇（酒精）這類有機溶劑中。加熱或高速攪拌能打斷分子團簇，加速溶解速率。",
            2: "調配出的「水楊酸-乙醇溶液」是極佳的重結晶起點。用微量移液管將其滴到玻片上，會形成一個平坦的、半球形狀的透明液滴。因為乙醇表面張力極低（常溫約 22 mN/m，而水為 72 mN/m），液滴邊緣會與玻璃產生極小的接觸角，使邊緣處非常薄，這也是之後最先開始蒸發、結晶成核的區域。",
            3: "當酒精大量蒸發，邊緣處溶液率先進入「過飽和狀態」，並析出肉眼難辨的微小晶核。結晶放熱並沿著溶劑剩餘的方向向內推進，最終形成針狀羽毛晶體。在偏光顯微鏡下，由於水楊酸晶體的「雙折射率（Birefringence）」很大，當偏振光穿過晶體雙折射軸後會產生光程差，干涉出彩虹般的瑰麗光譜（高級干涉色）。"
        };

        // ----------------------------------------------------
        // ANIMATION LOOP / INITIALIZATIONS
        // ----------------------------------------------------
        let animationFrameId;
        let stirRotation = 0;

        window.onload = function() {
            initStep1Particles();
            initCrystalSeeds();
            animate();
            updateStepView();
        };

        function animate() {
            animationFrameId = requestAnimationFrame(animate);
            
            if (state.step === 1) {
                drawStep1Beaker();
            } else if (state.step === 2) {
                drawStep2Pipette();
            } else if (state.step === 3) {
                drawStep3Crystallization();
            }
        }

        // ----------------------------------------------------
        // STEP NAVIGATION
        // ----------------------------------------------------
        function switchStep(targetStep) {
            // Guard conditions for realistic progression
            if (targetStep === 2 && state.dissolutionPercent < 90) {
                showTemporaryMessage("❌ 必須先在步驟一將水楊酸完全溶解！", "red");
                return;
            }
            if (targetStep === 3 && state.pipetteState !== 'dropped') {
                showTemporaryMessage("❌ 必須先在步驟二將溶液滴在玻片上！", "sky");
                return;
            }

            state.step = targetStep;
            updateStepView();
        }

        function navigateStep(direction) {
            const target = state.step + direction;
            if (target >= 1 && target <= 3) {
                switchStep(target);
            }
        }

        function updateStepView() {
            // Update nav buttons
            dom.stepButtons.forEach((btn, idx) => {
                const btnStepNum = idx + 1;
                if (btnStepNum === state.step) {
                    btn.className = "py-2 px-3 rounded-lg text-xs font-medium border transition-all flex flex-col items-center gap-1 bg-emerald-500/10 border-emerald-500 text-emerald-400";
                } else if (
                    (btnStepNum === 2 && state.dissolutionPercent < 90) ||
                    (btnStepNum === 3 && state.pipetteState !== 'dropped')
                ) {
                    btn.className = "py-2 px-3 rounded-lg text-xs font-medium border transition-all flex flex-col items-center gap-1 bg-slate-900/10 border-slate-800/80 text-slate-600 cursor-not-allowed";
                } else {
                    btn.className = "py-2 px-3 rounded-lg text-xs font-medium border transition-all flex flex-col items-center gap-1 bg-slate-800/50 border-slate-700 text-slate-300 hover:bg-slate-800";
                }
            });

            // Update Control Card & View Panels visibility
            dom.stepControls.forEach((panel, idx) => {
                if (idx + 1 === state.step) panel.classList.remove('hidden');
                else panel.classList.add('hidden');
            });

            dom.stepViews.forEach((view, idx) => {
                if (idx + 1 === state.step) view.classList.remove('hidden');
                else view.classList.add('hidden');
            });

            // Update Header labels & scientific info
            dom.scientificInfo.innerText = infoDatabase[state.step];
            
            if (state.step === 1) {
                dom.canvasTitle.innerText = "實驗視角：高濃度酒精溶解";
                dom.btnPrev.disabled = true;
                dom.btnNext.disabled = (state.dissolutionPercent < 95);
                dom.btnNext.className = (state.dissolutionPercent >= 95)
                    ? "px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all flex items-center gap-1"
                    : "px-4 py-2 bg-slate-800 border border-slate-700 text-slate-500 rounded-lg text-xs font-medium cursor-not-allowed flex items-center gap-1";
                updateStatusIndicator("步驟一：請倒入水楊酸並開啟攪拌器使其溶解。");
            } else if (state.step === 2) {
                dom.canvasTitle.innerText = "實驗視角：移液管取樣與滴加";
                dom.btnPrev.disabled = false;
                dom.btnNext.disabled = (state.pipetteState !== 'dropped');
                dom.btnNext.className = (state.pipetteState === 'dropped')
                    ? "px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all flex items-center gap-1"
                    : "px-4 py-2 bg-slate-800 border border-slate-700 text-slate-500 rounded-lg text-xs font-medium cursor-not-allowed flex items-center gap-1";
                updateStatusIndicator("步驟二：吸取配置好的飽和水楊酸酒精溶液。");
            } else if (state.step === 3) {
                dom.canvasTitle.innerText = "實驗視角：100x 顯微鏡重結晶觀察";
                dom.btnPrev.disabled = false;
                dom.btnNext.disabled = true; // Last step
                dom.btnNext.className = "px-4 py-2 bg-slate-800 border border-slate-700 text-slate-500 rounded-lg text-xs font-medium cursor-not-allowed flex items-center gap-1";
                updateStatusIndicator("步驟三：調整溫度加速酒精揮發，開啟偏光鏡獲得更佳視覺！");
                
                // Automatically start evaporation simulation when entering Step 3
                if (!state.evaporating && state.evaporationPercent < 100) {
                    state.evaporating = true;
                }
            }
        }

        // Helper to update bottom status bar
        function updateStatusIndicator(msg, type = "normal") {
            dom.statusText.innerText = msg;
            if (type === "error" || msg.includes("❌")) {
                dom.statusBulb.className = "flex h-2 w-2 relative";
                dom.statusBulb.innerHTML = `<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-red-400 opacity-75"></span><span class="relative inline-flex rounded-full h-2 w-2 bg-red-500"></span>`;
            } else {
                dom.statusBulb.className = "flex h-2 w-2 relative";
                dom.statusBulb.innerHTML = `<span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-emerald-400 opacity-75"></span><span class="relative inline-flex rounded-full h-2 w-2 bg-emerald-500"></span>`;
            }
        }

        function showTemporaryMessage(msg, colorTheme) {
            updateStatusIndicator(msg, "error");
            setTimeout(() => {
                if (state.step === 1) updateStatusIndicator("步驟一：請倒入水楊酸並開啟攪拌器使其溶解。");
                if (state.step === 2) updateStatusIndicator("步驟二：吸取配置好的飽和水楊酸酒精溶液。");
                if (state.step === 3) updateStatusIndicator("步驟三：調整溫度加速酒精揮發，觀察針狀結晶！");
            }, 3000);
        }

        // ----------------------------------------------------
        // STEP 1: DISSOLUTION LOGIC
        // ----------------------------------------------------
        function initStep1Particles() {
            state.powderParticles = [];
            // Spawn some resting particles at beaker bottom
            for (let i = 0; i < 180; i++) {
                state.powderParticles.push({
                    x: 65 + Math.random() * 150,
                    y: 255 + Math.random() * 25,
                    vx: 0,
                    vy: 0,
                    size: 1 + Math.random() * 2,
                    dissolved: false,
                    angle: Math.random() * Math.PI * 2,
                    speed: 0.1 + Math.random() * 0.4
                });
            }
        }

        function addPowder() {
            if (state.powderLevel > 0) {
                showTemporaryMessage("⚠️ 水楊酸粉末已倒入燒杯中！請開啟攪拌器。", "emerald");
                return;
            }
            state.powderLevel = 1;
            dom.btnAddPowder.disabled = true;
            dom.btnAddPowder.className = "px-4 py-2 bg-slate-800 text-slate-500 border border-slate-700 rounded-lg text-xs font-medium cursor-not-allowed flex items-center gap-1";
            
            // Trigger particle pouring animation
            for (let i = 0; i < 300; i++) {
                setTimeout(() => {
                    if (state.powderParticles.length < 500) {
                        state.powderParticles.push({
                            x: 100 + Math.random() * 80,
                            y: 40 + Math.random() * 30,
                            vx: -1 + Math.random() * 2,
                            vy: 3 + Math.random() * 4,
                            size: 1 + Math.random() * 2,
                            dissolved: false,
                            angle: Math.random() * Math.PI * 2,
                            speed: 0.1 + Math.random() * 0.4
                        });
                    }
                }, i * 3);
            }
            updateStatusIndicator("水楊酸倒入成功。請向右滑動攪拌轉速滑桿。");
        }

        function updateStirrerSpeed(val) {
            state.stirrerSpeed = parseInt(val);
            if (state.stirrerSpeed > 0) {
                dom.stirrerSpeedLabel.innerText = `快速攪拌 (${state.stirrerSpeed} RPM)`;
                dom.currentRpm.innerText = state.stirrerSpeed;
                dom.currentRpm.className = "text-emerald-400 font-bold";
                if (state.powderLevel > 0 && state.dissolutionPercent < 100) {
                    updateStatusIndicator("攪拌器轉動中：液體劇烈流動，水楊酸固體正在迅速溶解...");
                }
            } else {
                dom.stirrerSpeedLabel.innerText = "已關閉 (0 RPM)";
                dom.currentRpm.innerText = "0";
                dom.currentRpm.className = "text-slate-500";
            }
        }

        function drawStep1Beaker() {
            let ctx = beakerCtx;
            ctx.clearRect(0, 0, 280, 320);

            // 1. Draw Liquid Background
            let liquidY = 120;
            let liquidHeight = 160;
            ctx.fillStyle = "rgba(14, 116, 144, 0.15)"; // Soft blue ethanol tint
            ctx.fillRect(50, liquidY, 180, liquidHeight);

            // Wave pattern when stirring
            if (state.stirrerSpeed > 0) {
                ctx.fillStyle = "rgba(14, 116, 144, 0.08)";
                ctx.beginPath();
                ctx.moveTo(50, liquidY);
                let time = Date.now() * 0.005;
                let waveHeight = state.stirrerSpeed / 120;
                for (let x = 50; x <= 230; x++) {
                    let y = liquidY + Math.sin((x / 20) + time) * waveHeight;
                    ctx.lineTo(x, y);
                }
                ctx.lineTo(230, liquidY + liquidHeight);
                ctx.lineTo(50, liquidY + liquidHeight);
                ctx.closePath();
                ctx.fill();
            }

            // 2. Dissolve logic for particles
            let activeStirFactor = state.stirrerSpeed / 1000;
            if (state.powderLevel > 0 && state.dissolutionPercent < 100 && activeStirFactor > 0) {
                // Increase dissolution rate based on speed and base temperature effect
                state.dissolutionPercent += activeStirFactor * 0.07;
                if (state.dissolutionPercent > 100) {
                    state.dissolutionPercent = 100;
                    dom.btnNext.disabled = false;
                    dom.btnNext.className = "px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all flex items-center gap-1";
                    updateStatusIndicator("✨ 溶解完成！水楊酸已完美溶入乙醇中，形成高濃度飽和溶液。請點選「下一步」。");
                    dom.pipetteStatus.innerText = "飽和酒精水楊酸溶液已就位！可按「吸取溶液」進行取樣。";
                }
                
                // Update UI Bars
                dom.dissolveProgressLabel.innerText = `${Math.floor(state.dissolutionPercent)}%`;
                dom.dissolveProgressBar.style.width = `${state.dissolutionPercent}%`;
            }

            // 3. Draw & Animate Particles
            state.powderParticles.forEach(p => {
                if (p.dissolved) return;

                // Physics update
                if (p.y < 250 && state.stirrerSpeed === 0 && p.vy > 0) {
                    // Falling state (initially poured)
                    p.x += p.vx;
                    p.y += p.vy;
                    p.vx *= 0.98;
                } else if (state.stirrerSpeed > 0) {
                    // Stirring orbit physics (centripetal motion)
                    let beakerCenterX = 140;
                    let beakerCenterY = 200;
                    let dx = p.x - beakerCenterX;
                    let dy = p.y - beakerCenterY;
                    let dist = Math.sqrt(dx*dx + dy*dy);
                    
                    // Stirring force speed
                    let radSpeed = (state.stirrerSpeed / 120) * p.speed;
                    p.angle += radSpeed * 0.1;

                    // Pull particles into vortex path
                    let orbitRadius = dist > 2 ? dist + Math.sin(p.angle)*2 : 10;
                    p.x = beakerCenterX + Math.cos(p.angle) * orbitRadius;
                    p.y = beakerCenterY + Math.sin(p.angle) * orbitRadius * 0.7; // Elongated circle

                    // Dissolution probability under stir
                    if (Math.random() * 12000 < state.stirrerSpeed) {
                        p.size -= 0.05;
                        if (p.size <= 0.2) {
                            p.dissolved = true;
                        }
                    }
                } else {
                    // Idle at bottom
                    p.vx = 0;
                    p.vy = 0;
                }

                // Hard boundaries
                if (p.x < 55) p.x = 55 + Math.random()*5;
                if (p.x > 225) p.x = 225 - Math.random()*5;
                if (p.y > 275) p.y = 275 - Math.random()*3;

                // Draw single crystal grain
                ctx.fillStyle = `rgba(255, 255, 255, ${0.4 + Math.random()*0.4})`;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                ctx.fill();
            });

            // 4. Draw Magnetic Stir Bar
            stirRotation += (state.stirrerSpeed / 100);
            ctx.save();
            ctx.translate(140, 270);
            ctx.rotate(stirRotation);
            
            // Stir bar shadow
            ctx.fillStyle = "rgba(0,0,0,0.2)";
            ctx.fillRect(-22, -4, 44, 8);
            
            // White magnetic bar
            ctx.fillStyle = "#ffffff";
            ctx.strokeStyle = "#94a3b8";
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.roundRect(-20, -5, 40, 10, 5);
            ctx.fill();
            ctx.stroke();
            ctx.restore();

            // 5. Draw Beaker Blueprint
            ctx.strokeStyle = "rgba(255, 255, 255, 0.4)";
            ctx.lineWidth = 3;
            ctx.lineCap = "round";
            
            // Glass path
            ctx.beginPath();
            ctx.moveTo(40, 70); // Rim lip
            ctx.lineTo(46, 80);
            ctx.lineTo(46, 280); // Left side
            ctx.arcTo(46, 286, 52, 286, 6); // Bottom left corner
            ctx.lineTo(228, 286); // Bottom flat
            ctx.arcTo(234, 286, 234, 280, 6); // Bottom right corner
            ctx.lineTo(234, 80); // Right side
            ctx.lineTo(240, 70); // Rim lip right
            ctx.stroke();

            // Beaker Markings (Volume lines)
            ctx.strokeStyle = "rgba(255, 255, 255, 0.25)";
            ctx.lineWidth = 1.5;
            ctx.font = "9px monospace";
            ctx.fillStyle = "rgba(255, 255, 255, 0.4)";
            
            let volumes = [200, 150, 100, 50];
            let yPositions = [120, 160, 200, 240];
            
            for (let i = 0; i < volumes.length; i++) {
                ctx.beginPath();
                ctx.moveTo(215, yPositions[i]);
                ctx.lineTo(230, yPositions[i]);
                ctx.stroke();
                ctx.fillText(`${volumes[i]}ml`, 180, yPositions[i] + 3);
            }
        }

        // ----------------------------------------------------
        // STEP 2: PIPETTE & SLIDE LOGIC
        // ----------------------------------------------------
        function pipetteDraw() {
            if (state.dissolutionPercent < 90) {
                showTemporaryMessage("❌ 溶液尚未完全溶解，此時吸取會吸到雜質結晶！", "red");
                return;
            }
            state.pipetteState = 'filling';
            dom.btnPipetteDraw.disabled = true;
            updateStatusIndicator("移液管下降中，開始抽取上清飽和液...");

            // Animate draw
            let interval = setInterval(() => {
                state.pipetteProgress += 2;
                if (state.pipetteProgress >= 100) {
                    state.pipetteProgress = 100;
                    clearInterval(interval);
                    state.pipetteState = 'filled';
                    dom.btnPipetteDrop.disabled = false;
                    dom.pipetteStatus.innerText = "吸取完畢！已吸取 20微升 (µL) 樣品溶液。現在請點擊「滴在載玻片中央」。";
                    updateStatusIndicator("樣品溶液已完全裝填於移液頭，等待滴加到玻片。");
                }
            }, 30);
        }

        function pipetteDrop() {
            state.pipetteState = 'dropping';
            dom.btnPipetteDrop.disabled = true;
            updateStatusIndicator("滴加中，精密移液頭吐出 20微升液滴...");

            // Animate drop
            let interval = setInterval(() => {
                state.pipetteProgress -= 4;
                if (state.pipetteProgress <= 0) {
                    state.pipetteProgress = 0;
                    clearInterval(interval);
                    state.pipetteState = 'dropped';
                    dom.pipetteStatus.innerText = "滴加完成！載玻片正中央已存在一圈清澈的乙醇水楊酸液滴。";
                    updateStatusIndicator("已成功將溶劑樣本滴在玻璃玻片！請點擊右下方「下一步」開啟顯微鏡觀察結晶。");
                    dom.btnNext.disabled = false;
                    dom.btnNext.className = "px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all flex items-center gap-1";
                }
            }, 40);
        }

        function drawStep2Pipette() {
            let ctx = pipetteCtx;
            ctx.clearRect(0, 0, 500, 320);

            // 1. Draw Slide (Fixed Backdrop)
            // Slide glass block
            ctx.fillStyle = "rgba(100, 116, 139, 0.15)";
            ctx.strokeStyle = "rgba(148, 163, 184, 0.35)";
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.roundRect(80, 200, 340, 50, 4);
            ctx.fill();
            ctx.stroke();

            // Label band on left
            ctx.fillStyle = "rgba(255, 255, 255, 0.45)";
            ctx.fillRect(82, 202, 60, 46);
            ctx.font = "9px system-ui";
            ctx.fillStyle = "#1e293b";
            ctx.fillText("SAMPLE", 92, 222);
            ctx.fillText("#01-SA", 95, 235);

            // 2. Liquid droplet on slide
            if (state.pipetteState === 'dropped' || state.pipetteState === 'dropping') {
                let currentRadius = 0;
                if (state.pipetteState === 'dropping') {
                    // Radius grows as pipette empties
                    currentRadius = ((100 - state.pipetteProgress) / 100) * 35;
                } else {
                    currentRadius = 35;
                }
                
                // Shiny dome gradient
                let radGrad = ctx.createRadialGradient(
                    state.dropletX - 10, state.dropletY - 10, 2,
                    state.dropletX, state.dropletY, currentRadius
                );
                radGrad.addColorStop(0, "rgba(224, 242, 254, 0.8)"); // Specular shine
                radGrad.addColorStop(0.3, "rgba(56, 189, 248, 0.4)"); // Sky-400 hint
                radGrad.addColorStop(1, "rgba(14, 116, 144, 0.15)"); // Outer edge drop shadow
                
                ctx.fillStyle = radGrad;
                ctx.beginPath();
                ctx.ellipse(state.dropletX, state.dropletY + 5, currentRadius, currentRadius * 0.4, 0, 0, Math.PI * 2);
                ctx.fill();
                
                // Droplet outline for thickness feel
                ctx.strokeStyle = "rgba(255,255,255,0.45)";
                ctx.lineWidth = 1;
                ctx.beginPath();
                ctx.ellipse(state.dropletX, state.dropletY + 5, currentRadius, currentRadius * 0.4, 0, 0, Math.PI * 2);
                ctx.stroke();
            }

            // 3. Draw Pipette Device
            let pipY = 0;
            // Pipette movement calculation
            if (state.pipetteState === 'empty') {
                pipY = 10; // High idle
            } else if (state.pipetteState === 'filling') {
                pipY = 60; // Lowered to draw
            } else if (state.pipetteState === 'filled') {
                pipY = 30; // Medium hover
            } else if (state.pipetteState === 'dropping') {
                pipY = 120; // Closest to drop
            } else if (state.pipetteState === 'dropped') {
                pipY = 10; // Rises back up
            }

            ctx.save();
            ctx.translate(state.dropletX, pipY);

            // Draw Pipette Shaft (Metallic Grey)
            ctx.fillStyle = "#64748b";
            ctx.fillRect(-10, -150, 20, 180);
            
            // Dynamic fluid column inside tip
            if (state.pipetteProgress > 0) {
                ctx.fillStyle = "rgba(56, 189, 248, 0.6)"; // Blue chemical tint
                ctx.fillRect(-4, -10 + (40 - (state.pipetteProgress * 0.4)), 8, state.pipetteProgress * 0.4);
            }

            // Plastic nozzle cone
            ctx.fillStyle = "rgba(255, 255, 255, 0.25)";
            ctx.strokeStyle = "rgba(255, 255, 255, 0.5)";
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(-12, 30);
            ctx.lineTo(-4, 70);
            ctx.lineTo(4, 70);
            ctx.lineTo(12, 30);
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            // Falling droplet if animating expulsion
            if (state.pipetteState === 'dropping' && state.pipetteProgress > 5) {
                ctx.fillStyle = "rgba(56, 189, 248, 0.7)";
                ctx.beginPath();
                ctx.arc(0, 95 + Math.sin(Date.now() * 0.05) * 5, 4, 0, Math.PI * 2);
                ctx.fill();
            }

            ctx.restore();
        }

        // ----------------------------------------------------
        // STEP 3: CRYSTALLIZATION LOGIC
        // ----------------------------------------------------
        function initCrystalSeeds() {
            state.crystalSeeds = [];
            // Seed count
            const numNuclei = 16;
            const radius = 175; // Matches droplet radius in step 3 canvas
            const centerX = 200;
            const centerY = 200;

            for (let i = 0; i < numNuclei; i++) {
                let angle = (i / numNuclei) * Math.PI * 2 + Math.random() * 0.15;
                
                // Nucleus base coordinates
                let nx = centerX + Math.cos(angle) * radius;
                let ny = centerY + Math.sin(angle) * radius;

                // Create a fan of needles growing inward
                let needles = [];
                let needleCount = 14 + Math.floor(Math.random() * 10);
                let centerSpreadAngle = angle + Math.PI; // Pointing directly to center

                for (let j = 0; j < needleCount; j++) {
                    // Random angular spread for natural fan look
                    let devAngle = centerSpreadAngle + (Math.random() - 0.5) * 1.35;
                    needles.push({
                        angle: devAngle,
                        length: 0,
                        maxLen: 80 + Math.random() * 110,
                        branchDelay: Math.random() * 15, // Delay before needle grows
                        width: 1 + Math.random() * 1.5,
                        opacity: 0.1 + Math.random() * 0.4
                    });
                }

                state.crystalSeeds.push({
                    x: nx,
                    y: ny,
                    angle: angle,
                    needles: needles
                });
            }
        }

        function updateTemp(val) {
            state.temp = parseInt(val);
            dom.tempLabel.innerText = `${state.temp} °C`;
        }

        function togglePolarized() {
            state.isPolarized = !state.isPolarized;
            if (state.isPolarized) {
                dom.polarDot.style.transform = 'translateX(20px)';
                dom.btnPolarToggle.className = "relative inline-flex h-6 w-11 items-center rounded-full bg-violet-600 transition-all duration-300 focus:outline-none";
                dom.microscopeBg.style.backgroundColor = '#050515';
            } else {
                dom.polarDot.style.transform = 'translateX(4px)';
                dom.btnPolarToggle.className = "relative inline-flex h-6 w-11 items-center rounded-full bg-slate-600 transition-all duration-300 focus:outline-none";
                dom.microscopeBg.style.backgroundColor = '#020617';
            }
        }

        function resetCrystallization() {
            state.evaporationPercent = 0;
            state.evaporating = true;
            initCrystalSeeds();
            updateStatusIndicator("重置成功。結晶重新由邊緣開始成核。");
        }

        function drawStep3Crystallization() {
            let ctx = crystalCtx;
            ctx.clearRect(0, 0, 400, 400);

            let centerX = 200;
            let centerY = 200;
            let initialDropRadius = 175;

            // 1. Calculate Evaporation Rate based on temp
            let evaporationRate = (0.015 + (state.temp - 15) * 0.001);
            if (state.evaporating && state.evaporationPercent < 100) {
                state.evaporationPercent += evaporationRate;
                if (state.evaporationPercent >= 100) {
                    state.evaporationPercent = 100;
                    state.evaporating = false;
                    updateStatusIndicator("💯 重結晶完成！無數晶體交錯生長，填滿了原本液滴的空間。");
                }
            }

            // Sync numerical displays
            let alcoholLeft = Math.max(0, 100 - Math.floor(state.evaporationPercent));
            dom.alcoholRemaining.innerText = alcoholLeft;
            dom.crystalPercent.innerText = Math.floor(state.evaporationPercent);
            dom.crystalProgressBar.style.width = `${state.evaporationPercent}%`;

            // 2. Render Shrinking Liquid Droplet
            let currentDropRad = initialDropRadius * (1 - (state.evaporationPercent / 100) * 0.85);
            if (state.evaporationPercent < 98) {
                ctx.save();
                ctx.fillStyle = "rgba(56, 189, 248, 0.08)";
                ctx.strokeStyle = "rgba(14, 116, 144, 0.25)";
                ctx.lineWidth = 1.5;
                ctx.beginPath();
                ctx.arc(centerX, centerY, currentDropRad, 0, Math.PI*2);
                ctx.fill();
                ctx.stroke();
                ctx.restore();
            }

            // 3. Render growing crystals
            state.crystalSeeds.forEach((seed, seedIdx) => {
                seed.needles.forEach(needle => {
                    // Crystals start growing based on delay and evaporation progress
                    let effectiveGrowthStart = (100 - needle.branchDelay);
                    let crystalGrowthPotential = (state.evaporationPercent / 100) * 1.5; // Scale speed

                    if (crystalGrowthPotential > needle.branchDelay / 100) {
                        let growthFactor = Math.min(1, (crystalGrowthPotential - (needle.branchDelay / 100)) * 2);
                        needle.length = needle.maxLen * growthFactor;
                    }

                    if (needle.length > 0) {
                        ctx.save();
                        ctx.translate(seed.x, seed.y);
                        
                        // Physics tip coordinate calculation
                        let tx = Math.cos(needle.angle) * needle.length;
                        let ty = Math.sin(needle.angle) * needle.length;

                        // Stylistic Render logic
                        if (state.isPolarized) {
                            // Under Polarized Light - Beautiful birefringence colors based on angle & length
                            let hue = Math.floor((needle.angle * 180 / Math.PI * 1.8 + (needle.length * 0.7)) % 360);
                            ctx.strokeStyle = `hsla(${hue}, 90%, 55%, ${needle.opacity + 0.3})`;
                            ctx.shadowColor = `hsla(${hue}, 90%, 50%, 0.3)`;
                            ctx.shadowBlur = 4;
                        } else {
                            // Normal light - translucent crystalline white
                            ctx.strokeStyle = `rgba(241, 245, 249, ${needle.opacity})`;
                        }

                        ctx.lineWidth = needle.width;
                        ctx.beginPath();
                        ctx.moveTo(0, 0);
                        
                        // Render with slight curvature for natural crystal fiber look
                        let ctrlX = Math.cos(needle.angle + 0.05) * (needle.length * 0.5);
                        let ctrlY = Math.sin(needle.angle + 0.05) * (needle.length * 0.5);
                        ctx.quadraticCurveTo(ctrlX, ctrlY, tx, ty);
                        ctx.stroke();

                        // Tiny secondary cross branches to make it look dendritic/feathery
                        if (needle.length > needle.maxLen * 0.4) {
                            let subBranchLen = needle.length * 0.25;
                            ctx.lineWidth = needle.width * 0.6;
                            
                            // Left wing
                            ctx.beginPath();
                            ctx.moveTo(tx * 0.5, ty * 0.5);
                            let la = needle.angle - 0.7;
                            ctx.lineTo(tx * 0.5 + Math.cos(la)*subBranchLen, ty * 0.5 + Math.sin(la)*subBranchLen);
                            ctx.stroke();

                            // Right wing
                            ctx.beginPath();
                            ctx.moveTo(tx * 0.7, ty * 0.7);
                            let ra = needle.angle + 0.7;
                            ctx.lineTo(tx * 0.7 + Math.cos(ra)*subBranchLen, ty * 0.7 + Math.sin(ra)*subBranchLen);
                            ctx.stroke();
                        }

                        ctx.restore();
                    }
                });
            });
        }

        // ----------------------------------------------------
        // SYSTEM RESET
        // ----------------------------------------------------
        function globalReset() {
            state.step = 1;
            state.powderLevel = 0;
            state.stirrerSpeed = 0;
            state.dissolutionPercent = 0;
            state.pipetteState = 'empty';
            state.pipetteProgress = 0;
            state.evaporationPercent = 0;
            state.evaporating = false;
            state.isPolarized = false;

            // Step 1 UI reset
            dom.btnAddPowder.disabled = false;
            dom.btnAddPowder.className = "px-4 py-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg text-xs font-medium transition-all shadow-md shadow-emerald-900/20 flex items-center gap-1";
            dom.stirrerSpeedInput.value = 0;
            dom.stirrerSpeedLabel.innerText = "已關閉 (0 RPM)";
            dom.currentRpm.innerText = "0";
            dom.currentRpm.className = "text-slate-500";
            dom.dissolveProgressLabel.innerText = "0%";
            dom.dissolveProgressBar.style.width = "0%";

            // Step 2 UI reset
            dom.btnPipetteDraw.disabled = false;
            dom.btnPipetteDrop.disabled = true;
            dom.pipetteStatus.innerText = "請先在步驟一完成溶解，或點擊「吸取溶液」開始。";

            // Step 3 UI reset
            dom.tempInput.value = 25;
            dom.tempLabel.innerText = "25 °C";
            dom.polarDot.style.transform = 'translateX(4px)';
            dom.btnPolarToggle.className = "relative inline-flex h-6 w-11 items-center rounded-full bg-slate-600 transition-all duration-300 focus:outline-none";
            dom.microscopeBg.style.backgroundColor = '#020617';

            initStep1Particles();
            initCrystalSeeds();
            updateStepView();
            updateStatusIndicator("系統已全數重置歸零。");
        }
    </script>
</body>
</html>
