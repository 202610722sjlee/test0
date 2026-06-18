<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>빛의 반사와 45° 필름 허싱 현상 시뮬레이터</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Lucide Icons (웹용 아이콘 라이브러리) -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500&family=Noto+Sans+KR:wght@300;400;500;700&display=swap');
        body {
            font-family: 'Noto Sans KR', sans-serif;
        }
        .code-font {
            font-family: 'Fira Code', 'Courier New', Courier, monospace;
        }
        /* Custom input range styling */
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            appearance: none;
            width: 16px;
            height: 16px;
            border-radius: 50%;
            background: #6366f1;
            cursor: pointer;
            border: 2px solid #ffffff;
            transition: all 0.1s ease;
        }
        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.2);
            background: #4f46e5;
        }
    </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen flex flex-col selection:bg-indigo-500/30">

    <!-- Header -->
    <header class="border-b border-slate-800 bg-slate-900/60 backdrop-blur-md sticky top-0 z-50 px-4 py-3.5">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-3">
            <div class="flex items-center gap-3">
                <div class="bg-gradient-to-tr from-indigo-600 to-violet-500 p-2 rounded-xl text-white shadow-lg shadow-indigo-500/20">
                    <i data-lucide="sun" class="w-5 h-5 animate-pulse"></i>
                </div>
                <div>
                    <h1 class="text-lg font-bold tracking-tight text-white flex items-center gap-2">
                        빛의 반사 & 45° 필름 허싱(Halation) 시뮬레이터
                    </h1>
                    <p class="text-[11px] text-slate-400">물리적 광학 법칙과 이미지 센서 왜곡 고스트 현상 시각화 도구</p>
                </div>
            </div>
            <div class="flex items-center gap-2">
                <span class="px-2.5 py-1 text-xs font-medium bg-indigo-500/10 text-indigo-400 rounded-full border border-indigo-500/20 flex items-center gap-1">
                    <span class="w-1.5 h-1.5 rounded-full bg-indigo-400 animate-ping"></span> 실시간 물리 연산 적용
                </span>
            </div>
        </div>
    </header>

    <!-- Main Workspace -->
    <main class="flex-1 max-w-7xl w-full mx-auto p-4 lg:p-6 grid grid-cols-1 lg:grid-cols-12 gap-6">
        
        <!-- Left Column: Interactive Canvas & Control (8 Cols) -->
        <div class="lg:col-span-8 flex flex-col gap-5">
            
            <!-- Step Mode Switcher Tabs -->
            <div class="bg-slate-900 p-1 rounded-xl border border-slate-800/80 flex gap-1">
                <button id="tab-basic" onclick="changeMode('basic')" class="flex-1 py-2.5 px-4 rounded-lg font-semibold text-sm transition-all duration-300 flex items-center justify-center gap-2 bg-indigo-600 text-white shadow">
                    <i data-lucide="reflection" class="w-4 h-4 hidden"></i> <!-- Fallback if icon missing -->
                    <span class="w-2 h-2 rounded-full bg-white"></span>
                    1. 빛의 반사 법칙
                </button>
                <button id="tab-halation" onclick="changeMode('halation')" class="flex-1 py-2.5 px-4 rounded-lg font-semibold text-sm transition-all duration-300 flex items-center justify-center gap-2 text-slate-400 hover:text-slate-200 hover:bg-slate-800/50">
                    <span class="w-2 h-2 rounded-full bg-transparent border border-slate-500"></span>
                    2. 45° 필름과 허싱(Halation) 현상
                </button>
            </div>

            <!-- Simulation Canvas Card -->
            <div class="bg-slate-900 rounded-2xl border border-slate-800/80 overflow-hidden shadow-2xl flex flex-col relative">
                
                <!-- Canvas Title Banner -->
                <div class="px-5 py-3.5 border-b border-slate-800/80 bg-slate-900/50 flex justify-between items-center">
                    <div class="flex items-center gap-2">
                        <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                        <h2 class="text-sm font-semibold text-slate-200" id="canvas-title">기초 반사의 법칙 (정반사 실험실)</h2>
                    </div>
                    <button onclick="resetToDefaults()" class="text-xs text-slate-400 hover:text-white bg-slate-800 hover:bg-slate-700 px-2.5 py-1 rounded transition flex items-center gap-1">
                        <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i> 초기화
                    </button>
                </div>

                <!-- Simulation Canvas -->
                <div class="relative w-full aspect-[16/10] min-h-[320px] max-h-[480px] bg-slate-950 flex items-center justify-center">
                    <canvas id="opticsCanvas" class="w-full h-full block cursor-crosshair"></canvas>
                    
                    <!-- Drag Help Hint Overlay -->
                    <div class="absolute top-3 left-3 bg-slate-900/90 backdrop-blur-sm border border-slate-800 text-[11px] text-slate-400 px-2.5 py-1.5 rounded-lg pointer-events-none flex items-center gap-1.5 shadow-md">
                        <i data-lucide="mouse-pointer-click" class="w-3.5 h-3.5 text-indigo-400"></i>
                        <span>화면을 클릭하거나 드래그하여 빛의 입사각을 직관적으로 변경할 수 있습니다.</span>
                    </div>

                    <!-- Floating Equation / Information Display inside Canvas -->
                    <div class="absolute bottom-4 left-4 right-4 bg-slate-900/90 backdrop-blur-sm border border-slate-800 rounded-xl p-3 text-xs text-slate-300 pointer-events-none shadow-xl">
                        <p class="font-semibold text-indigo-400 mb-1" id="overlay-concept-title">💡 반사의 법칙 (Law of Reflection)</p>
                        <p class="text-slate-400 leading-relaxed text-[11px]" id="overlay-concept-desc">매끄러운 경계면에 도달한 빛의 입사각(θi)과 반사각(θr)은 항상 완벽히 동일한 물리적 성질을 가집니다.</p>
                    </div>
                </div>

                <!-- Control Sliders -->
                <div class="p-5 border-t border-slate-800/80 bg-slate-900/30 grid grid-cols-1 md:grid-cols-2 gap-5">
                    
                    <!-- Angle Control Slider (Shared) -->
                    <div class="bg-slate-950/40 p-3 rounded-xl border border-slate-800/50">
                        <div class="flex justify-between items-center mb-2">
                            <span class="text-xs font-semibold text-slate-300 flex items-center gap-1.5">
                                <i data-lucide="compass" class="w-4 h-4 text-indigo-400"></i>
                                빛 입사각 (Angle of Incidence)
                            </span>
                            <span class="text-xs font-mono bg-indigo-500/10 text-indigo-400 px-2 py-0.5 rounded border border-indigo-500/20" id="lbl-angle">45.0°</span>
                        </div>
                        <input type="range" id="input-angle" min="10" max="80" step="0.5" value="45" class="w-full h-1.5 bg-slate-800 rounded-lg appearance-none cursor-pointer">
                        <div class="flex justify-between text-[10px] text-slate-500 mt-1">
                            <span>10° (수직에 가까움)</span>
                            <span>45° (중간)</span>
                            <span>80° (수평에 가까움)</span>
                        </div>
                    </div>

                    <!-- Mode Specific Control Panel -->
                    <div class="bg-slate-950/40 p-3 rounded-xl border border-slate-800/50" id="dynamic-controls">
                        <!-- Dynamic Slider Content will change depending on Mode -->
                        <div id="ctrl-basic-only" class="block">
                            <div class="flex justify-between items-center mb-2">
                                <span class="text-xs font-semibold text-slate-300 flex items-center gap-1.5">
                                    <i data-lucide="palette" class="w-4 h-4 text-emerald-400"></i>
                                    빛의 종류 및 파장 (Wavelength)
                                </span>
                                <span class="text-xs font-mono bg-emerald-500/10 text-emerald-400 px-2 py-0.5 rounded border border-emerald-500/20" id="lbl-wavelength">Green Laser (532nm)</span>
                            </div>
                            <input type="range" id="input-wavelength" min="0" max="3" value="1" class="w-full h-1.5 bg-slate-800 rounded-lg appearance-none cursor-pointer">
                            <div class="flex justify-between text-[10px] text-slate-500 mt-1">
                                <span class="text-red-500 font-medium">적색</span>
                                <span class="text-emerald-500 font-medium">녹색</span>
                                <span class="text-sky-500 font-medium">청색</span>
                                <span class="text-fuchsia-500 font-medium">자색</span>
                            </div>
                        </div>

                        <div id="ctrl-halation-only" class="hidden">
                            <div class="flex justify-between items-center mb-2">
                                <span class="text-xs font-semibold text-slate-300 flex items-center gap-1.5">
                                    <i data-lucide="layers" class="w-4 h-4 text-amber-400"></i>
                                    필름 / 유리의 두께 (Thickness)
                                </span>
                                <span class="text-xs font-mono bg-amber-500/10 text-amber-400 px-2 py-0.5 rounded border border-amber-500/20" id="lbl-thickness">16 px</span>
                            </div>
                            <input type="range" id="input-thickness" min="8" max="40" step="1" value="16" class="w-full h-1.5 bg-slate-800 rounded-lg appearance-none cursor-pointer">
                            <div class="flex justify-between text-[10px] text-slate-500 mt-1">
                                <span>얇은 필터 (잔상 좁음)</span>
                                <span>두꺼운 하우징 (잔상 넓음)</span>
                            </div>
                        </div>
                    </div>

                </div>
            </div>

            <!-- Mathematical Numerical Telemetry -->
            <div class="bg-slate-900 rounded-2xl border border-slate-800/80 p-4 shadow-xl">
                <h3 class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-3 flex items-center gap-2">
                    <i data-lucide="cpu" class="w-4 h-4 text-indigo-400"></i>
                    실시간 광학 및 물리학 수치 분석
                </h3>
                <div class="grid grid-cols-2 sm:grid-cols-4 gap-3">
                    <div class="bg-slate-950 p-3 rounded-xl border border-slate-800/60 flex flex-col justify-between">
                        <span class="text-[10px] text-slate-500 font-medium">공기 중 입사각 (θ₁)</span>
                        <span class="text-base font-bold text-white code-font mt-1" id="tel-angle-in">45.00°</span>
                    </div>
                    <div class="bg-slate-950 p-3 rounded-xl border border-slate-800/60 flex flex-col justify-between">
                        <span class="text-[10px] text-slate-500 font-medium">표면 반사각 (θ₁')</span>
                        <span class="text-base font-bold text-indigo-400 code-font mt-1" id="tel-angle-re">45.00°</span>
                    </div>
                    <div class="bg-slate-950 p-3 rounded-xl border border-slate-800/60 flex flex-col justify-between">
                        <span class="text-[10px] text-slate-500 font-medium">매질 내 굴절각 (θ₂)</span>
                        <span class="text-base font-bold text-amber-400 code-font mt-1" id="tel-angle-ref">28.13°</span>
                    </div>
                    <div class="bg-slate-950 p-3 rounded-xl border border-slate-800/60 flex flex-col justify-between">
                        <span class="text-[10px] text-slate-500 font-medium">잔상(허싱) 이격 거리 (d)</span>
                        <span class="text-base font-bold text-rose-500 code-font mt-1" id="tel-ghost-offset">41.8 px</span>
                    </div>
                </div>
            </div>

        </div>

        <!-- Right Column: Educational Document Panel (4 Cols) -->
        <div class="lg:col-span-4 flex flex-col gap-5">
            
            <!-- Core Education Content Board -->
            <div class="bg-slate-900 rounded-2xl border border-slate-800/80 p-5 shadow-xl flex-1 flex flex-col justify-between gap-6">
                <div>
                    <div class="flex items-center gap-1.5 text-indigo-400 text-xs font-bold uppercase tracking-wider mb-2">
                        <i data-lucide="graduation-cap" class="w-4 h-4"></i>
                        <span id="edu-tag">기하 광학 이론</span>
                    </div>
                    <h3 class="text-base font-bold text-white mb-3 border-b border-slate-850 pb-2" id="edu-heading">빛의 정반사와 반사의 법칙</h3>
                    
                    <div class="text-xs text-slate-300 leading-relaxed space-y-3.5" id="edu-body">
                        <!-- Default interactive markdown-like styled text for basic mode -->
                        <p>
                            빛이 성질이 다른 두 매질의 평평한 경계면에 닿아 반대 방향으로 튀어나갈 때, 이를 <strong>정반사(Specular Reflection)</strong>라고 부릅니다.
                        </p>
                        <div class="bg-slate-950 p-3 rounded-xl border border-slate-800/80 code-font text-[11px] text-indigo-300 space-y-1">
                            <div class="flex justify-between"><span>• 경계면 법선(Normal):</span> <span>수직 가상선</span></div>
                            <div class="flex justify-between"><span>• 입사각(Angle of In):</span> <span>θi</span></div>
                            <div class="flex justify-between"><span>• 반사각(Angle of Re):</span> <span>θr</span></div>
                        </div>
                        <p>
                            아무리 각도를 비틀어도 <strong class="text-indigo-300">입사각과 반사각은 완전히 동일(θi = θr)</strong>한 값을 가집니다.
                        </p>
                        <p class="text-slate-400">
                            또한 들어오는 빛, 나가는 빛, 그리고 표면의 수직선은 언제나 같은 평면 위에 존재해야 합니다.
                        </p>
                    </div>
                </div>

                <!-- Guided Lab Instruction -->
                <div class="bg-slate-950 p-4 rounded-xl border border-indigo-950/40">
                    <h4 class="text-xs font-bold text-indigo-300 flex items-center gap-1.5 mb-2">
                        <i data-lucide="lightbulb" class="w-3.5 h-3.5"></i>
                        이렇게 해보세요!
                    </h4>
                    <p class="text-[11px] text-slate-400 leading-relaxed" id="edu-instruction">
                        입사각 슬라이더를 15도에서 75도까지 급격히 늘리거나 줄이면서 법선(중앙 점선) 기준 좌우 광선이 대칭 구조를 일정하게 유지하는 것을 시각적으로 확인해 보세요.
                    </p>
                </div>
            </div>

            <!-- Deep Dive: What is Hushing/Halation Card -->
            <div class="bg-slate-900 rounded-2xl border border-slate-800/80 p-5 shadow-lg">
                <h3 class="text-xs font-bold text-slate-300 mb-2 flex items-center gap-1.5">
                    <i data-lucide="help-circle" class="w-4 h-4 text-rose-400"></i>
                    허싱(Hushing/Halation)이란?
                </h3>
                <p class="text-[11px] text-slate-400 leading-relaxed">
                    필름이나 센서 앞 유리의 앞면에서 반사된 <span class="text-indigo-400">주광선</span>과, 유리를 뚫고 들어갔다가 뒷면에서 내부 반사된 후 탈출하는 <span class="text-rose-400">부광선(고스트)</span>이 겹쳐서 이미지가 뿌옇게 이중으로 번지는 왜곡 현상입니다. 
                    특히 <strong>45도로 설계된 반투명 거울(Half mirror)이나 필름</strong> 구조에서 광로 차이로 인한 허싱이 심해지므로 이를 방지하기 위한 AR(반사 방지) 코팅 설계가 필요합니다.
                </p>
            </div>

        </div>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-800 bg-slate-950/80 px-4 py-4 text-center text-[10px] text-slate-600">
        <div class="max-w-7xl mx-auto flex flex-col sm:flex-row justify-between items-center gap-2">
            <span>© 2026 Interactive Optical Physics Classroom. All rights reserved.</span>
            <div class="flex gap-3">
                <span>물리 엔진: Snell's Law & Specular Reflection Formula</span>
                <span>|</span>
                <span>디자인 데코레이션: Tailwind CSS</span>
            </div>
        </div>
    </footer>

    <!-- Interactive Logic Script -->
    <script>
        // Init Icons
        lucide.createIcons();

        // Canvas Setup
        const canvas = document.getElementById('opticsCanvas');
        const ctx = canvas.getContext('2d');

        // Application State
        let currentMode = 'basic'; // 'basic' or 'halation'
        let theta1Deg = 45; // Incidence Angle in Degrees
        let glassThickness = 16; // Simulated glass thickness in px
        let refractiveIndexAir = 1.0;
        let refractiveIndexGlass = 1.5; // Crown Glass Refractive Index
        
        // Active Light Properties
        const wavelengths = [
            { name: 'Red Laser (650nm)', color: '#ef4444', glow: 'rgba(239, 68, 68, 0.4)' },
            { name: 'Green Laser (532nm)', color: '#10b981', glow: 'rgba(16, 185, 129, 0.4)' },
            { name: 'Blue Laser (450nm)', color: '#3b82f6', glow: 'rgba(59, 130, 246, 0.4)' },
            { name: 'Purple Laser (405nm)', color: '#a855f7', glow: 'rgba(168, 85, 247, 0.4)' }
        ];
        let currentWavelengthIdx = 1; // Green as default

        // Mouse Drag States
        let isDrawingDrag = false;

        // Interactive UI Elements mapping
        const tabBasic = document.getElementById('tab-basic');
        const tabHalation = document.getElementById('tab-halation');
        const canvasTitle = document.getElementById('canvas-title');
        
        const sliderAngle = document.getElementById('input-angle');
        const sliderWavelength = document.getElementById('input-wavelength');
        const sliderThickness = document.getElementById('input-thickness');

        const lblAngle = document.getElementById('lbl-angle');
        const lblWavelength = document.getElementById('lbl-wavelength');
        const lblThickness = document.getElementById('lbl-thickness');

        const ctrlBasicOnly = document.getElementById('ctrl-basic-only');
        const ctrlHalationOnly = document.getElementById('ctrl-halation-only');

        // Telemetry Displays
        const telAngleIn = document.getElementById('tel-angle-in');
        const telAngleRe = document.getElementById('tel-angle-re');
        const telAngleRef = document.getElementById('tel-angle-ref');
        const telGhostOffset = document.getElementById('tel-ghost-offset');

        // Educational Contents Displays
        const eduTag = document.getElementById('edu-tag');
        const eduHeading = document.getElementById('edu-heading');
        const eduBody = document.getElementById('edu-body');
        const eduInstruction = document.getElementById('edu-instruction');

        const overlayConceptTitle = document.getElementById('overlay-concept-title');
        const overlayConceptDesc = document.getElementById('overlay-concept-desc');

        // Mode Navigation Handler
        function changeMode(mode) {
            currentMode = mode;
            if (mode === 'basic') {
                // UI Tabs update
                tabBasic.className = "flex-1 py-2.5 px-4 rounded-lg font-semibold text-sm transition-all duration-300 flex items-center justify-center gap-2 bg-indigo-600 text-white shadow";
                tabHalation.className = "flex-1 py-2.5 px-4 rounded-lg font-semibold text-sm transition-all duration-300 flex items-center justify-center gap-2 text-slate-400 hover:text-slate-200 hover:bg-slate-800/50";
                
                // Show/Hide controls
                ctrlBasicOnly.classList.replace('hidden', 'block');
                ctrlHalationOnly.classList.replace('block', 'hidden');

                // Canvas & Doc Header Update
                canvasTitle.innerText = "기초 반사의 법칙 (정반사 실험실)";
                eduTag.innerText = "기하 광학 이론";
                eduHeading.innerText = "빛의 정반사와 반사의 법칙";
                eduBody.innerHTML = `
                    <p>빛이 성질이 다른 두 매질의 매끄러운 표면에 닿을 때, 그 경계에서 원래 가던 매질로 완전히 되돌아가는 현상을 <strong>정반사</strong>라고 부릅니다.</p>
                    <div class="bg-slate-950 p-3 rounded-xl border border-slate-800/80 code-font text-[11px] text-indigo-300 space-y-1 my-2">
                        <div class="flex justify-between"><span>• 경계면 법선(Normal):</span> <span>수직 가상선</span></div>
                        <div class="flex justify-between"><span>• 입사각(θi):</span> <span>빛과 법선 사이 각</span></div>
                        <div class="flex justify-between"><span>• 반사각(θr):</span> <span>튕긴 빛과 법선 사이 각</span></div>
                    </div>
                    <p><strong>우주적인 자연 법칙:</strong> 입사각과 반사각은 언제나 동일한 값을 가집니다 (θi = θr). 어떤 각도로 빛을 발사하든 이 완벽한 대칭성은 깨지지 않습니다.</p>
                    <p class="text-slate-400">매질 내부로 침투하지 않고 겉표면에서 튕기는 반사이므로 주파수나 파장(색)은 동일하게 유지됩니다.</p>
                `;
                eduInstruction.innerText = "입사각 슬라이더를 15도에서 75도까지 자유롭게 슬라이딩해 보면서 빛과 반사선이 법선(수직 점선)을 축으로 정확히 반전되는 것을 확인해 보세요.";
                overlayConceptTitle.innerText = "💡 반사의 법칙 (Law of Reflection)";
                overlayConceptDesc.innerText = "매끄러운 경계면에 도달한 빛의 입사각(θi)과 반사각(θr)은 항상 완벽히 동일한 물리적 성질을 가집니다.";
            } else {
                // UI Tabs update
                tabHalation.className = "flex-1 py-2.5 px-4 rounded-lg font-semibold text-sm transition-all duration-300 flex items-center justify-center gap-2 bg-indigo-600 text-white shadow";
                tabBasic.className = "flex-1 py-2.5 px-4 rounded-lg font-semibold text-sm transition-all duration-300 flex items-center justify-center gap-2 text-slate-400 hover:text-slate-200 hover:bg-slate-800/50";
                
                // Show/Hide controls
                ctrlHalationOnly.classList.replace('hidden', 'block');
                ctrlBasicOnly.classList.replace('block', 'hidden');

                // Canvas & Doc Header Update
                canvasTitle.innerText = "45° 각도 필름 내의 이중반사 및 고스트 광학계";
                eduTag.innerText = "카메라 정밀 광학";
                eduHeading.innerText = "45° 필름에서 허싱(Halation)이 생기는 원리";
                eduBody.innerHTML = `
                    <p>카메라 필름이나 이미지 센서 하우징에 장착된 <strong>45도로 배치된 필터 및 하프 미러</strong>는 이중 반사 왜곡을 발생시키는 주요 원인입니다.</p>
                    <div class="space-y-2 mt-2">
                        <p class="border-l-2 border-indigo-500 pl-2"><strong>1단계 (표면 반사):</strong> 첫 번째 경계인 필름/유리 앞면에서 튕겨 나오는 <span class="text-amber-400 font-semibold">1차 정상상</span>이 맺힙니다.</p>
                        <p class="border-l-2 border-rose-500 pl-2"><strong>2단계 (매질 내 굴절):</strong> 유리를 뚫고 들어간 잔여 빛은 반사의 법칙과 스넬의 법칙에 의해 굴절되어 이동합니다.</p>
                        <p class="border-l-2 border-fuchsia-500 pl-2"><strong>3단계 (후면 반사 & 유출):</strong> 뒷면 유리 경계에서 다시 반사된 빛이 앞면을 탈출하며 1차 광선과 미세하게 격리된 나란한 <span class="text-rose-400 font-semibold">2차 유령 광선(고스트)</span>을 만듭니다.</p>
                    </div>
                    <p class="text-slate-400 mt-2">이 나란한 두 빛의 이격 간격(d) 만큼, 센서에는 실제 사물 외각에 흐릿한 테두리가 겹쳐 맺히는 <strong>허싱(Halation)</strong>이 발생하게 됩니다.</p>
                `;
                eduInstruction.innerText = "유리 두께 슬라이더를 최대로 크게 키워 보세요. 두께가 커질수록 굴절 경로가 깊어지기 때문에 센서에 도달하는 잔상 간격이 눈에 띄게 멀어지는 것을 입증할 수 있습니다.";
                overlayConceptTitle.innerText = "💡 45도 반사계와 고스트(Ghost) 광학 왜곡";
                overlayConceptDesc.innerText = "유리의 전면 반사(주광선)와 후면 내부 반사(부광선)의 공존으로 인해 발생하는 이중 상 생성 현상입니다.";
            }
            resizeCanvas();
        }

        // Setup Responsive Canvas Resolution
        function resizeCanvas() {
            const container = canvas.parentNode;
            canvas.width = container.clientWidth * window.devicePixelRatio;
            canvas.height = container.clientHeight * window.devicePixelRatio;
            ctx.scale(window.devicePixelRatio, window.devicePixelRatio);
            drawSimulation();
        }

        // Degrees to Radian
        function degToRad(deg) {
            return deg * Math.PI / 180;
        }

        // Radian to Degrees
        function radToDeg(rad) {
            return rad * 180 / Math.PI;
        }

        // Find intersection point between two line segments
        function checkIntersection(x1, y1, x2, y2, x3, y3, x4, y4) {
            const denominator = (y4 - y3) * (x2 - x1) - (x4 - x3) * (y2 - y1);
            if (denominator === 0) return null; // Parallel Lines

            const ua = ((x4 - x3) * (y1 - y3) - (y4 - y3) * (x1 - x3)) / denominator;
            const ub = ((x2 - x1) * (y1 - y3) - (y2 - y1) * (x1 - x3)) / denominator;

            if (ua >= 0 && ua <= 1 && ub >= 0 && ub <= 1) {
                return {
                    x: x1 + ua * (x2 - x1),
                    y: y1 + ua * (y2 - y1)
                };
            }
            return null;
        }

        // Custom Reset
        function resetToDefaults() {
            theta1Deg = 45;
            glassThickness = 16;
            currentWavelengthIdx = 1;

            sliderAngle.value = 45;
            sliderThickness.value = 16;
            sliderWavelength.value = 1;

            updateLabels();
            drawSimulation();
        }

        // Update Slider Numerical text displays
        function updateLabels() {
            lblAngle.innerText = `${parseFloat(theta1Deg).toFixed(1)}°`;
            lblThickness.innerText = `${glassThickness} px`;
            lblWavelength.innerText = wavelengths[currentWavelengthIdx].name;
        }

        // Interactive Sliders Event Binding
        sliderAngle.addEventListener('input', (e) => {
            theta1Deg = parseFloat(e.target.value);
            updateLabels();
            drawSimulation();
        });

        sliderWavelength.addEventListener('input', (e) => {
            currentWavelengthIdx = parseInt(e.target.value);
            updateLabels();
            drawSimulation();
        });

        sliderThickness.addEventListener('input', (e) => {
            glassThickness = parseInt(e.target.value);
            updateLabels();
            drawSimulation();
        });

        // Mouse Drag to Change Angle Logic
        function handlePointerInteractive(e) {
            const rect = canvas.getBoundingClientRect();
            const clientX = e.touches ? e.touches[0].clientX : e.clientX;
            const clientY = e.touches ? e.touches[0].clientY : e.clientY;

            const localX = clientX - rect.left;
            const localY = clientY - rect.top;

            const w = rect.width;
            const h = rect.height;

            let anchorX, anchorY;

            if (currentMode === 'basic') {
                anchorX = w / 2;
                anchorY = h / 2 + 30;
            } else {
                anchorX = w / 2 - 40;
                anchorY = h / 2;
            }

            const dx = localX - anchorX;
            const dy = localY - anchorY;

            // Only respond if drag originates or points above the mirror/film plane
            if (dy < 0) {
                const angleToHorizon = radToDeg(Math.atan2(-dy, -dx));
                // Convert angle from horizon to angle relative to normal
                let calculatedIncident = Math.abs(90 - angleToHorizon);
                
                // Keep inside comfortable limits
                if (calculatedIncident >= 10 && calculatedIncident <= 80) {
                    theta1Deg = Math.round(calculatedIncident * 2) / 2; // snap to nearest 0.5 deg
                    sliderAngle.value = theta1Deg;
                    updateLabels();
                    drawSimulation();
                }
            }
        }

        canvas.addEventListener('mousedown', (e) => {
            isDrawingDrag = true;
            handlePointerInteractive(e);
        });

        canvas.addEventListener('mousemove', (e) => {
            if (isDrawingDrag) handlePointerInteractive(e);
        });

        window.addEventListener('mouseup', () => {
            isDrawingDrag = false;
        });

        // Mobile Touch Support
        canvas.addEventListener('touchstart', (e) => {
            isDrawingDrag = true;
            handlePointerInteractive(e);
        }, { passive: true });

        canvas.addEventListener('touchmove', (e) => {
            if (isDrawingDrag) handlePointerInteractive(e);
        }, { passive: true });

        canvas.addEventListener('touchend', () => {
            isDrawingDrag = false;
        });


        // Core Render Engine
        function drawSimulation() {
            const w = canvas.width / window.devicePixelRatio;
            const h = canvas.height / window.devicePixelRatio;

            // Clear Scene
            ctx.clearRect(0, 0, w, h);

            // Fetch Current Laser Properties
            const activeColor = wavelengths[currentWavelengthIdx].color;
            const activeGlow = wavelengths[currentWavelengthIdx].glow;

            // Physics calculation variables
            const n1 = refractiveIndexAir;
            const n2 = refractiveIndexGlass;

            const theta1Rad = degToRad(theta1Deg);
            // Snell's Law: sin(theta2) = (n1/n2) * sin(theta1)
            const sinTheta2 = (n1 / n2) * Math.sin(theta1Rad);
            const theta2Rad = Math.asin(sinTheta2);
            const theta2Deg = radToDeg(theta2Rad);

            // Update Telemetry Panel
            telAngleIn.innerText = `${theta1Deg.toFixed(2)}°`;
            telAngleRe.innerText = `${theta1Deg.toFixed(2)}°`;

            if (currentMode === 'basic') {
                telAngleRef.innerText = "-";
                telGhostOffset.innerText = "-";
                renderBasicReflection(w, h, theta1Rad, activeColor, activeGlow);
            } else {
                telAngleRef.innerText = `${theta2Deg.toFixed(2)}°`;
                renderHalationSimulation(w, h, theta1Rad, theta2Rad, activeColor, activeGlow);
            }
        }

        // Render Mode 1: Pure Reflection
        function renderBasicReflection(w, h, theta1Rad, activeColor, activeGlow) {
            const centerX = w / 2;
            const centerY = h / 2 + 30;
            const surfaceY = centerY;

            // Draw Flat Mirror Surface
            const mirrorGradient = ctx.createLinearGradient(centerX - 160, surfaceY, centerX + 160, surfaceY + 14);
            mirrorGradient.addColorStop(0, '#1e293b');
            mirrorGradient.addColorStop(0.5, '#64748b');
            mirrorGradient.addColorStop(1, '#1e293b');
            ctx.fillStyle = mirrorGradient;
            ctx.fillRect(centerX - 180, surfaceY, 360, 14);

            // Highlight line
            ctx.strokeStyle = '#38bdf8';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(centerX - 180, surfaceY);
            ctx.lineTo(centerX + 180, surfaceY);
            ctx.stroke();

            // Normal Vertical Line
            ctx.strokeStyle = 'rgba(148, 163, 184, 0.4)';
            ctx.lineWidth = 1.5;
            ctx.setLineDash([4, 4]);
            ctx.beginPath();
            ctx.moveTo(centerX, surfaceY - 170);
            ctx.lineTo(centerX, surfaceY + 40);
            ctx.stroke();
            ctx.setLineDash([]);

            ctx.fillStyle = 'rgba(148, 163, 184, 0.8)';
            ctx.font = '10px sans-serif';
            ctx.fillText('법선(Normal)', centerX - 30, surfaceY - 180);

            // Draw Incident Ray
            const rayLen = 170;
            const incX = centerX - rayLen * Math.sin(theta1Rad);
            const incY = surfaceY - rayLen * Math.cos(theta1Rad);

            // Draw Reflected Ray
            const refX = centerX + rayLen * Math.sin(theta1Rad);
            const refY = surfaceY - rayLen * Math.cos(theta1Rad);

            // Beam Glow Effects
            ctx.shadowColor = activeColor;
            ctx.shadowBlur = 12;

            // Draw Incoming light path
            ctx.strokeStyle = activeColor;
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.moveTo(incX, incY);
            ctx.lineTo(centerX, surfaceY);
            ctx.stroke();

            // Draw Outgoing light path
            ctx.beginPath();
            ctx.moveTo(centerX, surfaceY);
            ctx.lineTo(refX, refY);
            ctx.stroke();
            ctx.shadowBlur = 0; // Disable blur immediately

            // Draw arrows on beams
            drawArrowHead(incX, incY, centerX, surfaceY, activeColor, 8);
            drawArrowHead(centerX, surfaceY, refX, refY, activeColor, 8);

            // Dot source indicators
            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.arc(centerX, surfaceY, 4.5, 0, Math.PI * 2);
            ctx.fill();

            // Reflection surface labeling
            ctx.fillStyle = '#475569';
            ctx.font = '11px sans-serif';
            ctx.fillText('거울 또는 반사 코팅면', centerX - 55, surfaceY + 28);

            // Arc Visualization for Angle θi and θr
            ctx.strokeStyle = 'rgba(255, 255, 255, 0.4)';
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.arc(centerX, surfaceY, 45, -Math.PI/2 - theta1Rad, -Math.PI/2);
            ctx.stroke();

            ctx.beginPath();
            ctx.arc(centerX, surfaceY, 45, -Math.PI/2, -Math.PI/2 + theta1Rad);
            ctx.stroke();

            ctx.fillStyle = 'rgba(226, 232, 240, 0.9)';
            ctx.font = '10px sans-serif';
            ctx.fillText(`θi = ${theta1Deg.toFixed(1)}°`, centerX - 42, surfaceY - 55);
            ctx.fillText(`θr = ${theta1Deg.toFixed(1)}°`, centerX + 18, surfaceY - 55);
        }

        // Render Mode 2: 45 Degree Glass Halation / Hushing Sim
        function renderHalationSimulation(w, h, theta1Rad, theta2Rad, activeColor, activeGlow) {
            // Anchor center of the film
            const centerX = w / 2 - 50;
            const centerY = h / 2 - 10;

            // 45 degrees inclination properties
            const filmAngle = degToRad(45);
            const filmLen = 220;

            // 1. Calculate boundaries of Front Surface of the glass
            const f1x = centerX - (filmLen / 2) * Math.cos(filmAngle);
            const f1y = centerY - (filmLen / 2) * Math.sin(filmAngle);
            const f2x = centerX + (filmLen / 2) * Math.cos(filmAngle);
            const f2y = centerY + (filmLen / 2) * Math.sin(filmAngle);

            // Normal Vector of the film plane (Perpendicular pointing bottom-leftwards inside)
            const filmNormalAngle = filmAngle - Math.PI / 2;

            // 2. Calculate boundaries of Back Surface based on Thickness
            const thicknessScale = glassThickness;
            const dx_thick = thicknessScale * Math.cos(filmNormalAngle);
            const dy_thick = thicknessScale * Math.sin(filmNormalAngle);

            const b1x = f1x + dx_thick;
            const b1y = f1y + dy_thick;
            const b2x = f2x + dx_thick;
            const b2y = f2y + dy_thick;

            // Draw Translucent Glass Body Block
            ctx.fillStyle = 'rgba(30, 41, 59, 0.4)'; // glass base fill
            ctx.beginPath();
            ctx.moveTo(f1x, f1y);
            ctx.lineTo(f2x, f2y);
            ctx.lineTo(b2x, b2y);
            ctx.lineTo(b1x, b1y);
            ctx.closePath();
            ctx.fill();

            // Glass boundary rendering (Front Face highlighted)
            ctx.strokeStyle = '#38bdf8';
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(f1x, f1y);
            ctx.lineTo(f2x, f2y);
            ctx.stroke();

            // Glass boundary rendering (Back Face)
            ctx.strokeStyle = '#0284c7';
            ctx.lineWidth = 1;
            ctx.beginPath();
            ctx.moveTo(b1x, b1y);
            ctx.lineTo(b2x, b2y);
            ctx.stroke();

            // Glass Material Text
            ctx.save();
            ctx.translate(centerX - 50, centerY + 28);
            ctx.rotate(filmAngle);
            ctx.fillStyle = '#64748b';
            ctx.font = '9px sans-serif';
            ctx.fillText(`45° 반투명 필름 유효면 (유리 n=1.5)`, 0, 0);
            ctx.restore();

            // Draw Local Normal Line for the 45-degree film plane
            // Normal points outwards (up-right) and inwards (down-left)
            const localNormal = filmAngle + Math.PI / 2;
            const normLength = 70;
            ctx.strokeStyle = 'rgba(148, 163, 184, 0.4)';
            ctx.lineWidth = 1;
            ctx.setLineDash([3, 3]);
            ctx.beginPath();
            ctx.moveTo(centerX - normLength * Math.cos(localNormal), centerY - normLength * Math.sin(localNormal));
            ctx.lineTo(centerX + normLength * Math.cos(localNormal), centerY + normLength * Math.sin(localNormal));
            ctx.stroke();
            ctx.setLineDash([]);

            // Incident beam calculation relative to the tilted normal vector
            // Ray incoming direction
            const rayInDir = localNormal - Math.PI + theta1Rad; 

            const rayInLen = 150;
            const laserX = centerX - rayInLen * Math.cos(rayInDir);
            const laserY = centerY - rayInLen * Math.sin(rayInDir);

            // Draw Incident beam (Primary Source)
            ctx.strokeStyle = activeColor;
            ctx.shadowColor = activeColor;
            ctx.shadowBlur = 8;
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.moveTo(laserX, laserY);
            ctx.lineTo(centerX, centerY);
            ctx.stroke();
            ctx.shadowBlur = 0;

            drawArrowHead(laserX, laserY, centerX, centerY, activeColor, 8);

            // Source pointer dot
            ctx.fillStyle = activeColor;
            ctx.beginPath();
            ctx.arc(laserX, laserY, 5, 0, Math.PI * 2);
            ctx.fill();

            // Primary Reflected Beam (First Surface reflection)
            // Law of reflection at 45 degree inclined surface
            const rayRef1Dir = localNormal - theta1Rad;
            const refBeamLength = 130;
            const ref1EndX = centerX + refBeamLength * Math.cos(rayRef1Dir);
            const ref1EndY = centerY + refBeamLength * Math.sin(rayRef1Dir);

            // Render Primary Reflection
            ctx.strokeStyle = '#f59e0b'; // Amber for primary
            ctx.shadowColor = '#f59e0b';
            ctx.shadowBlur = 10;
            ctx.lineWidth = 2.5;
            ctx.beginPath();
            ctx.moveTo(centerX, centerY);
            ctx.lineTo(ref1EndX, ref1EndY);
            ctx.stroke();
            ctx.shadowBlur = 0;

            drawArrowHead(centerX, centerY, ref1EndX, ref1EndY, '#f59e0b', 8);

            // Inside Glass Ray (Refracted Beam)
            // Refraction angle calculated using Snell's Law
            const refractedBeamDir = localNormal + Math.PI - theta2Rad;
            // Intercepting back side of film:
            // Distance = glass_thickness / cos(theta2)
            const lengthInsideGlass = thicknessScale / Math.cos(theta2Rad);
            const refractStartX = centerX;
            const refractStartY = centerY;
            const refractEndX = refractStartX + lengthInsideGlass * Math.cos(refractedBeamDir);
            const refractEndY = refractStartY + lengthInsideGlass * Math.sin(refractedBeamDir);

            // Draw inside beam
            ctx.strokeStyle = 'rgba(245, 158, 11, 0.55)'; // dimmed yellow inside glass
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(refractStartX, refractStartY);
            ctx.lineTo(refractEndX, refractEndY);
            ctx.stroke();

            // Internal Reflection inside Glass (from back interface to front interface)
            const internalReflectDir = localNormal + theta2Rad;
            const internalRefEndX = refractEndX + lengthInsideGlass * Math.cos(internalReflectDir);
            const internalRefEndY = refractEndY + lengthInsideGlass * Math.sin(internalReflectDir);

            ctx.strokeStyle = 'rgba(244, 63, 94, 0.45)'; // dim pink inside glass
            ctx.lineWidth = 1.5;
            ctx.beginPath();
            ctx.moveTo(refractEndX, refractEndY);
            ctx.lineTo(internalRefEndX, internalRefEndY);
            ctx.stroke();

            // Escape Ray - Secondary Reflection (Hushing/Ghosting Ray)
            // Emitted back to air parallel to the primary reflection ray
            const escapeRayDir = localNormal - theta1Rad;
            const ghostEndX = internalRefEndX + refBeamLength * Math.cos(escapeRayDir);
            const ghostEndY = internalRefEndY + refBeamLength * Math.sin(escapeRayDir);

            // Render Secondary Escape Ray (Causes Halation!)
            ctx.strokeStyle = '#f43f5e'; // Rose-red color
            ctx.shadowColor = '#f43f5e';
            ctx.shadowBlur = 12;
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.moveTo(internalRefEndX, internalRefEndY);
            ctx.lineTo(ghostEndX, ghostEndY);
            ctx.stroke();
            ctx.shadowBlur = 0;

            drawArrowHead(internalRefEndX, internalRefEndY, ghostEndX, ghostEndY, '#f43f5e', 7);

            // Representing Camera Image Sensor Plane
            // Placed perpendicularly to capture both output rays
            const sensorAngle = rayRef1Dir + Math.PI / 2;
            const sensorLength = 150;
            const sensorCenterDist = refBeamLength + 10;
            
            const sensorCenterX = centerX + sensorCenterDist * Math.cos(rayRef1Dir);
            const sensorCenterY = centerY + sensorCenterDist * Math.sin(rayRef1Dir);

            // Endpoints of the CMOS Image Sensor
            const s1x = sensorCenterX - (sensorLength / 2) * Math.cos(sensorAngle);
            const s1y = sensorCenterY - (sensorLength / 2) * Math.sin(sensorAngle);
            const s2x = sensorCenterX + (sensorLength / 2) * Math.cos(sensorAngle);
            const s2y = sensorCenterY + (sensorLength / 2) * Math.sin(sensorAngle);

            // Draw Silicon Sensor Plate
            ctx.strokeStyle = '#10b981'; // Green Sensor Board
            ctx.lineWidth = 4;
            ctx.beginPath();
            ctx.moveTo(s1x, s1y);
            ctx.lineTo(s2x, s2y);
            ctx.stroke();

            // Draw Sensor Pixel Lattice Overlay
            ctx.fillStyle = 'rgba(16, 185, 129, 0.15)';
            ctx.beginPath();
            ctx.moveTo(s1x, s1y);
            ctx.lineTo(s2x, s2y);
            ctx.lineTo(s2x + 7 * Math.cos(rayRef1Dir), s2y + 7 * Math.sin(rayRef1Dir));
            ctx.lineTo(s1x + 7 * Math.cos(rayRef1Dir), s1y + 7 * Math.sin(rayRef1Dir));
            ctx.closePath();
            ctx.fill();

            // Label Image Sensor
            ctx.fillStyle = '#10b981';
            ctx.font = '10px sans-serif';
            ctx.fillText('이미지 센서/필름면 (Sensor)', s1x - 10, s1y - 12);

            // Calculate precise intersection points of Both Rays with Image Sensor
            const spotPrimary = checkIntersection(centerX, centerY, ref1EndX, ref1EndY, s1x, s1y, s2x, s2y);
            const spotGhost = checkIntersection(internalRefEndX, internalReflectEndY, ghostEndX, ghostEndY, s1x, s1y, s2x, s2y);

            if (spotPrimary && spotGhost) {
                const distanceBetween = Math.sqrt(
                    Math.pow(spotGhost.x - spotPrimary.x, 2) + 
                    Math.pow(spotGhost.y - spotPrimary.y, 2)
                );

                // Update Telemetry
                telGhostOffset.innerText = `${distanceBetween.toFixed(1)} px`;

                // Draw Primary Image Beam Spot (Bright Amber)
                ctx.fillStyle = '#f59e0b';
                ctx.shadowColor = '#f59e0b';
                ctx.shadowBlur = 12;
                ctx.beginPath();
                ctx.arc(spotPrimary.x, spotPrimary.y, 5, 0, Math.PI * 2);
                ctx.fill();

                // Draw Ghost Image Beam Spot (Slightly Dimmer Red/Pink)
                ctx.fillStyle = '#f43f5e';
                ctx.shadowColor = '#f43f5e';
                ctx.shadowBlur = 8;
                ctx.beginPath();
                ctx.arc(spotGhost.x, spotGhost.y, 3.5, 0, Math.PI * 2);
                ctx.fill();
                ctx.shadowBlur = 0;

                // Spacing line indicator on Sensor
                ctx.strokeStyle = '#fda4af';
                ctx.lineWidth = 1;
                ctx.setLineDash([2, 2]);
                ctx.beginPath();
                ctx.moveTo(spotPrimary.x, spotPrimary.y);
                ctx.lineTo(spotGhost.x, spotGhost.y);
                ctx.stroke();
                ctx.setLineDash([]);

                // Spacing numeric tag on Sensor
                const tagX = (spotPrimary.x + spotGhost.x) / 2;
                const tagY = (spotPrimary.y + spotGhost.y) / 2;
                ctx.fillStyle = '#fda4af';
                ctx.font = '9px monospace';
                ctx.fillText(`오차 d = ${distanceBetween.toFixed(0)}px`, tagX + 10, tagY - 6);
            }

            // Beam Description Tags
            ctx.fillStyle = '#f59e0b';
            ctx.font = '9px sans-serif';
            ctx.fillText('1차 정상 상 (Primary)', ref1EndX + 10, ref1EndY - 10);

            ctx.fillStyle = '#f43f5e';
            ctx.font = '9px sans-serif';
            ctx.fillText('2차 유령 상 (Hushing)', ghostEndX + 10, ghostEndY + 12);
        }

        // Draw Helper: Arrowhead
        function drawArrowHead(fromX, fromY, toX, toY, color, size) {
            const angle = Math.atan2(toY - fromY, toX - fromX);
            const midX = fromX + (toX - fromX) * 0.5;
            const midY = fromY + (toY - fromY) * 0.5;

            ctx.fillStyle = color;
            ctx.beginPath();
            ctx.moveTo(midX, midY);
            ctx.lineTo(midX - size * Math.cos(angle - Math.PI / 6), midY - size * Math.sin(angle - Math.PI / 6));
            ctx.lineTo(midX - size * Math.cos(angle + Math.PI / 6), midY - size * Math.sin(angle + Math.PI / 6));
            ctx.closePath();
            ctx.fill();
        }

        // Window resize event hook
        window.addEventListener('resize', resizeCanvas);

        // Initial entry
        window.onload = function() {
            resizeCanvas();
            changeMode('basic');
        };
    </script>
</body>
</html>
