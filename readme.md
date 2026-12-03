```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>EcoSort AI Recycling Studio</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter & Outfit -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Outfit:wght@600;700;800&display=swap" rel="stylesheet">
    <!-- FontAwesome Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <!-- TensorFlow.js & Teachable Machine Image Library -->
    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@latest/dist/tf.min.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@latest/dist/teachablemachine-image.min.js"></script>
    
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                        display: ['Outfit', 'sans-serif'],
                    },
                    animation: {
                        'pulse-fast': 'pulse 1s cubic-bezier(0.4, 0, 0.6, 1) infinite',
                        'bounce-slow': 'bounce 2s infinite',
                    }
                }
            }
        }
    </script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
        }
        h1, h2, h3, h4, .font-display {
            font-family: 'Outfit', sans-serif;
        }
        /* Custom smooth scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
            height: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #f1f5f9;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-gradient-to-br from-emerald-50 via-teal-50 to-lime-50 min-h-screen text-slate-800 font-sans selection:bg-emerald-200 selection:text-emerald-900">

    <!-- Top Navigation Bar -->
    <nav class="bg-white/85 backdrop-blur-md border-b border-emerald-100 sticky top-0 z-40 shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <!-- Logo & Title -->
                <div class="flex items-center space-x-3">
                    <div class="w-10 h-10 rounded-2xl bg-gradient-to-tr from-emerald-600 via-teal-500 to-lime-500 flex items-center justify-center text-white shadow-md shadow-emerald-200">
                        <i class="fa-solid fa-recycle text-xl"></i>
                    </div>
                    <div>
                        <h1 class="font-display text-xl sm:text-2xl font-bold bg-gradient-to-r from-emerald-700 via-teal-600 to-lime-600 bg-clip-text text-transparent">
                            EcoSort AI Studio
                        </h1>
                        <p class="text-[11px] font-medium text-emerald-600/80 hidden sm:block">Smart Waste & Recycling Classifier</p>
                    </div>
                </div>

                <!-- Right Controls -->
                <div class="flex items-center space-x-2 sm:space-x-3">
                    <!-- Profile Avatar & Customization Menu Trigger -->
                    <div class="relative">
                        <button id="profile-menu-btn" title="Profile & Avatar Customization" class="flex items-center space-x-2 px-3 py-1.5 rounded-full bg-emerald-100 hover:bg-emerald-200 text-emerald-900 text-xs font-bold border border-emerald-300 transition-all shadow-sm focus:outline-none focus:ring-2 focus:ring-emerald-500">
                            <span id="profile-avatar-icon" class="text-base">🌿</span>
                            <span id="profile-name-display" class="hidden sm:inline">Eco Hero</span>
                            <i class="fa-solid fa-chevron-down text-[10px] text-emerald-700"></i>
                        </button>

                        <!-- Accessible Customization Popup Menu -->
                        <div id="profile-dropdown-menu" class="hidden absolute right-0 mt-2 w-72 rounded-3xl bg-emerald-950/95 backdrop-blur-md border border-emerald-800 p-5 shadow-2xl z-50 text-emerald-100 animate-fadeIn">
                            <div class="flex items-center justify-between mb-4 pb-3 border-b border-emerald-900">
                                <div class="flex items-center space-x-2">
                                    <div class="w-8 h-8 rounded-xl bg-emerald-800 flex items-center justify-center text-lg">👤</div>
                                    <h4 class="font-display font-bold text-sm text-white">Profile Customization</h4>
                                </div>
                                <button id="close-profile-menu" class="text-emerald-400 hover:text-white p-1">
                                    <i class="fa-solid fa-xmark"></i>
                                </button>
                            </div>

                            <!-- Name Customization -->
                            <div class="mb-4">
                                <label class="block text-[11px] font-bold uppercase tracking-wider text-emerald-400 mb-1.5">Your Hero Name</label>
                                <input id="custom-name-input" type="text" value="Eco Hero" maxlength="20" class="w-full px-3 py-2 rounded-xl bg-emerald-900/80 border border-emerald-700 text-white text-xs font-semibold focus:outline-none focus:border-emerald-400" />
                            </div>

                            <!-- Avatar Icon Selection -->
                            <div class="mb-4">
                                <label class="block text-[11px] font-bold uppercase tracking-wider text-emerald-400 mb-1.5">Select Avatar Emoji</label>
                                <div id="avatar-selector-grid" class="grid grid-cols-5 gap-1.5">
                                    <button class="avatar-option p-2 rounded-xl bg-emerald-900/60 hover:bg-emerald-800 text-lg flex items-center justify-center border border-emerald-700/60 transition-all" data-icon="🌿">🌿</button>
                                    <button class="avatar-option p-2 rounded-xl bg-emerald-900/60 hover:bg-emerald-800 text-lg flex items-center justify-center border border-emerald-700/60 transition-all" data-icon="♻️">♻️</button>
                                    <button class="avatar-option p-2 rounded-xl bg-emerald-900/60 hover:bg-emerald-800 text-lg flex items-center justify-center border border-emerald-700/60 transition-all" data-icon="🦊">🦊</button>
                                    <button class="avatar-option p-2 rounded-xl bg-emerald-900/60 hover:bg-emerald-800 text-lg flex items-center justify-center border border-emerald-700/60 transition-all" data-icon="🌍">🌍</button>
                                    <button class="avatar-option p-2 rounded-xl bg-emerald-900/60 hover:bg-emerald-800 text-lg flex items-center justify-center border border-emerald-700/60 transition-all" data-icon="🦸">🦸</button>
                                </div>
                            </div>

                            <!-- Showcase Badge Selection -->
                            <div class="mb-4">
                                <label class="block text-[11px] font-bold uppercase tracking-wider text-emerald-400 mb-1.5">Display Showcase Badge (Unlocked Only)</label>
                                <div id="showcase-badge-selector" class="grid grid-cols-4 gap-1.5 text-center">
                                    <button class="showcase-badge-btn p-2 rounded-xl bg-emerald-900/60 border border-emerald-700 text-sm hover:bg-emerald-800 transition-all opacity-40 cursor-not-allowed" data-badge="🌱" data-badge-id="1" title="Locked (Sort 1 item)">
                                        🌱 <span class="block text-[9px] text-emerald-400">Locked</span>
                                    </button>
                                    <button class="showcase-badge-btn p-2 rounded-xl bg-emerald-900/60 border border-emerald-700 text-sm hover:bg-emerald-800 transition-all opacity-40 cursor-not-allowed" data-badge="♻️" data-badge-id="2" title="Locked (Sort 3 items)">
                                        ♻️ <span class="block text-[9px] text-emerald-400">Locked</span>
                                    </button>
                                    <button class="showcase-badge-btn p-2 rounded-xl bg-emerald-900/60 border border-emerald-700 text-sm hover:bg-emerald-800 transition-all opacity-40 cursor-not-allowed" data-badge="🌍" data-badge-id="3" title="Locked (Sort 5 items)">
                                        🌍 <span class="block text-[9px] text-emerald-400">Locked</span>
                                    </button>
                                    <button class="showcase-badge-btn p-2 rounded-xl bg-emerald-900/60 border border-emerald-700 text-sm hover:bg-emerald-800 transition-all opacity-40 cursor-not-allowed" data-badge="🏆" data-badge-id="4" title="Locked (Sort 10 items)">
                                        🏆 <span class="block text-[9px] text-emerald-400">Locked</span>
                                    </button>
                                </div>
                            </div>

                            <button id="save-profile-btn" class="w-full py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-bold text-xs shadow-md transition-all">
                                Save Profile
                            </button>
                        </div>
                    </div>

                    <!-- Streak Badge -->
                    <div class="hidden sm:flex items-center space-x-1 px-3 py-1.5 rounded-full bg-amber-100 text-amber-800 text-xs font-bold border border-amber-200" title="Recycling Streak">
                        <i class="fa-solid fa-fire text-amber-600"></i>
                        <span>Streak: <span id="streak-count">0</span></span>
                    </div>

                    <!-- Eco Points / Items Sorted Badge -->
                    <div class="flex items-center space-x-1.5 px-3 py-1.5 rounded-full bg-lime-100 text-lime-800 text-xs font-bold border border-lime-200">
                        <i class="fa-solid fa-seedling text-emerald-600"></i>
                        <span>Sorted: <span id="eco-points-count">0</span></span>
                    </div>

                    <!-- Quiz Trigger Button -->
                    <button id="open-quiz-btn" title="Eco Trivia Quiz" class="hidden md:flex items-center space-x-1.5 px-3 py-1.5 rounded-full bg-teal-100 hover:bg-teal-200 text-teal-800 text-xs font-bold border border-teal-200 transition-colors">
                        <i class="fa-solid fa-graduation-cap"></i>
                        <span>Eco Quiz</span>
                    </button>

                    <!-- Model Status Badge -->
                    <div id="model-status" class="hidden xl:flex items-center space-x-2 px-3 py-1.5 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold border border-amber-200 transition-all">
                        <span class="w-2.5 h-2.5 rounded-full bg-amber-500 animate-ping"></span>
                        <span id="model-status-text">Loading AI...</span>
                    </div>

                    <!-- Sound Effects Toggle -->
                    <button id="sound-toggle" title="Toggle Sound Effects & Voice" class="p-2.5 rounded-xl bg-emerald-100 hover:bg-emerald-200 text-emerald-700 transition-colors focus:outline-none focus:ring-2 focus:ring-emerald-400">
                        <i id="sound-icon" class="fa-solid fa-volume-high"></i>
                    </button>

                    <!-- Settings Modal Trigger -->
                    <button id="settings-btn" title="Change Model URL" class="p-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 transition-colors focus:outline-none focus:ring-2 focus:ring-slate-400">
                        <i class="fa-solid fa-sliders"></i>
                    </button>
                </div>
            </div>
        </div>
    </nav>

    <!-- Custom Notification Toast -->
    <div id="toast-container" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2 pointer-events-none"></div>

    <!-- Backdrop Dimming Overlay when Profile Menu is Active -->
    <div id="workspace-dim-overlay" class="hidden fixed inset-0 bg-slate-950/40 backdrop-blur-[2px] z-30 transition-all"></div>

    <!-- Main Dashboard Grid -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">
        
        <!-- Hero Winner Banner -->
        <div id="top-prediction-banner" class="mb-8 rounded-3xl p-1 bg-gradient-to-r from-emerald-500 via-teal-500 to-lime-500 shadow-lg shadow-emerald-200/60 transition-all duration-300">
            <div class="bg-white/95 backdrop-blur-sm rounded-[22px] p-4 sm:p-6 flex flex-col lg:flex-row items-center justify-between gap-4">
                <div class="flex items-center space-x-4 text-center sm:text-left">
                    <div id="winner-emoji" class="w-16 h-16 rounded-2xl bg-gradient-to-br from-emerald-100 to-lime-100 flex items-center justify-center text-3xl shadow-inner shrink-0">
                        ♻️
                    </div>
                    <div>
                        <div class="flex flex-wrap items-center justify-center sm:justify-start gap-2">
                            <span class="text-xs font-bold uppercase tracking-wider text-emerald-700 bg-emerald-100 px-2.5 py-1 rounded-full">Detected Material</span>
                            <!-- Recyclability Status Badge -->
                            <span id="recyclable-status-badge" class="hidden text-xs font-bold uppercase tracking-wider text-white bg-emerald-600 px-2.5 py-1 rounded-full shadow-sm">
                                <i class="fa-solid fa-recycle mr-1"></i> Recyclable
                            </span>
                            <!-- Exact Type of Material Badge -->
                            <span id="material-type-badge" class="hidden text-xs font-bold uppercase tracking-wider text-sky-900 bg-sky-100 px-2.5 py-1 rounded-full border border-sky-200 shadow-sm">
                                <i class="fa-solid fa-atom mr-1"></i> <span id="badge-material-text">Polymer / Grade</span>
                            </span>
                            <!-- Prominent Bin Destination Badge with Dynamic Color Matching -->
                            <span id="bin-badge" class="hidden text-xs font-bold uppercase tracking-wider text-white bg-teal-600 px-3 py-1 rounded-full shadow-sm animate-bounce-slow transition-colors duration-300">
                                <i class="fa-solid fa-trash-can mr-1.5"></i> <span id="bin-destination-text">Ready to Sort</span>
                            </span>
                        </div>
                        <h2 id="winner-label" class="font-display text-2xl sm:text-3xl font-bold text-slate-800 mt-1">Scan an item to recycle...</h2>
                        <p id="winner-subtext" class="text-sm text-slate-600 mt-0.5">Point your camera at waste items to instantly classify and sort them!</p>
                        <!-- Waste Handling Instructions Box -->
                        <div id="handling-example-box" class="hidden mt-3 p-3 rounded-2xl bg-teal-50 border border-teal-200/80 text-xs text-teal-900 flex items-start space-x-2 text-left">
                            <i class="fa-solid fa-hands-bubbles text-teal-600 text-sm mt-0.5 shrink-0"></i>
                            <div>
                                <span class="font-bold text-teal-950">How to handle: </span>
                                <span id="handling-instruction-text">Rinse thoroughly and flatten before tossing into the correct bin.</span>
                            </div>
                        </div>
                    </div>
                </div>
                
                <!-- Confidence Meter & Log Action -->
                <div class="flex items-center space-x-3 w-full lg:w-auto justify-center lg:justify-end">
                    <div class="bg-emerald-50/70 border border-emerald-200 rounded-2xl px-4 py-2 text-center">
                        <div class="text-xs font-semibold text-emerald-700 uppercase">AI Match</div>
                        <div id="winner-confidence" class="font-display text-2xl font-bold text-emerald-600">0%</div>
                    </div>
                    <button id="snapshot-btn" disabled class="px-5 py-3.5 rounded-2xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 disabled:opacity-40 disabled:cursor-not-allowed text-white font-semibold shadow-md shadow-emerald-200 transition-all flex items-center space-x-2">
                        <i class="fa-solid fa-recycle"></i>
                        <span>Log & Recycle</span>
                    </button>
                </div>
            </div>
        </div>

        <!-- Two-Column Workspace -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 sm:gap-8">
            
            <!-- Left Column: Input Source (Webcam / Upload) - 7 Cols -->
            <div class="lg:col-span-7 flex flex-col space-y-6">
                <div class="bg-white rounded-3xl shadow-xl shadow-emerald-100/60 border border-emerald-100 overflow-hidden">
                    
                    <!-- Input Mode Tabs -->
                    <div class="p-3 bg-emerald-50/60 border-b border-emerald-100 flex flex-wrap gap-2 justify-between items-center">
                        <div class="flex space-x-2 bg-emerald-100/70 p-1 rounded-2xl w-full sm:w-auto">
                            <button id="tab-webcam" class="flex-1 sm:flex-none px-4 py-2 rounded-xl font-semibold text-sm bg-white text-emerald-700 shadow-sm transition-all flex items-center justify-center space-x-2">
                                <i class="fa-solid fa-video"></i>
                                <span>Live Scanner</span>
                            </button>
                            <button id="tab-upload" class="flex-1 sm:flex-none px-4 py-2 rounded-xl font-semibold text-sm text-slate-600 hover:text-emerald-800 transition-all flex items-center justify-center space-x-2">
                                <i class="fa-solid fa-cloud-arrow-up"></i>
                                <span>Upload Photo</span>
                            </button>
                        </div>

                        <!-- Webcam Extra Controls -->
                        <div id="webcam-tools" class="flex items-center space-x-2 w-full sm:w-auto justify-end">
                            <button id="flip-cam-btn" class="px-3 py-2 rounded-xl bg-teal-50 hover:bg-teal-100 text-teal-700 text-xs font-semibold transition-colors flex items-center space-x-1.5" title="Switch Camera">
                                <i class="fa-solid fa-camera-rotate"></i>
                                <span>Flip</span>
                            </button>
                            <button id="mirror-cam-btn" class="px-3 py-2 rounded-xl bg-lime-100/80 hover:bg-lime-200/80 text-lime-800 text-xs font-semibold transition-colors flex items-center space-x-1.5" title="Mirror Video">
                                <i class="fa-solid fa-left-right"></i>
                                <span>Mirror</span>
                            </button>
                        </div>
                    </div>

                    <!-- Viewport Area -->
                    <div class="p-4 sm:p-6">
                        
                        <!-- WEBCAM VIEW -->
                        <div id="webcam-view" class="flex flex-col items-center">
                            <div class="relative w-full aspect-square max-w-[420px] rounded-3xl overflow-hidden bg-slate-900 border-4 border-dashed border-emerald-300 flex items-center justify-center shadow-inner group">
                                
                                <!-- Placeholder before camera starts -->
                                <div id="webcam-placeholder" class="text-center p-6 flex flex-col items-center">
                                    <div class="w-20 h-20 rounded-full bg-emerald-500/20 text-emerald-400 flex items-center justify-center text-3xl mb-4 animate-bounce-slow">
                                        <i class="fa-solid fa-recycle"></i>
                                    </div>
                                    <h3 class="font-display text-white text-lg font-semibold mb-1">Eco-Scanner Ready!</h3>
                                    <p class="text-slate-300 text-sm mb-5 max-w-xs">Click below to start camera or test scanner mode instantly.</p>
                                    <div class="flex flex-col sm:flex-row gap-2.5 w-full justify-center">
                                        <button id="start-webcam-btn" onclick="initModelAndWebcam()" class="px-5 py-3 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-white font-bold shadow-lg shadow-emerald-600/30 transform hover:scale-105 transition-all flex items-center justify-center space-x-2">
                                            <i class="fa-solid fa-video"></i>
                                            <span>Enable Camera</span>
                                        </button>
                                        <button id="sim-camera-btn" onclick="startCameraSimulation()" class="px-5 py-3 rounded-2xl bg-teal-700/80 hover:bg-teal-600 text-white font-bold shadow-lg shadow-teal-900/30 transition-all flex items-center justify-center space-x-2 text-xs">
                                            <i class="fa-solid fa-wand-magic-sparkles"></i>
                                            <span>Simulate Camera</span>
                                        </button>
                                    </div>
                                </div>

                                <!-- Canvas Container injected by Teachable Machine -->
                                <div id="webcam-container" class="w-full h-full hidden flex items-center justify-center relative"></div>

                                <!-- Dynamic Bounding Circle Overlay (Highlights detected waste with name & percentage) -->
                                <div id="waste-detection-overlay" class="hidden absolute inset-0 pointer-events-none flex items-center justify-center transition-all duration-300">
                                    <div id="detection-circle" class="relative w-64 h-64 rounded-full border-4 border-dashed border-emerald-400 shadow-[0_0_30px_rgba(16,185,129,0.5)] animate-pulse-fast flex items-center justify-center">
                                        <!-- Floating Tag with Name & Percentage -->
                                        <div id="detection-tag" class="absolute -top-14 bg-emerald-900/90 backdrop-blur-md text-white px-4 py-2.5 rounded-2xl shadow-xl font-display text-sm font-bold flex flex-col items-center border border-emerald-500">
                                            <div class="flex items-center space-x-1.5">
                                                <span id="tag-emoji">♻️</span>
                                                <span id="tag-name">Scanning...</span>
                                            </div>
                                            <span id="tag-percent" class="text-[11px] text-emerald-300 font-semibold mt-0.5">0% Confidence</span>
                                        </div>
                                    </div>
                                </div>

                                <!-- Live Badge Overlay -->
                                <div id="live-indicator" class="hidden absolute top-4 left-4 bg-emerald-600/90 backdrop-blur-md text-white text-xs font-bold px-3 py-1.5 rounded-full flex items-center space-x-2 shadow-md z-20">
                                    <span class="w-2 h-2 rounded-full bg-lime-300 animate-ping"></span>
                                    <span>SCANNING</span>
                                </div>
                            </div>

                            <!-- Stop / Resume Controls -->
                            <div id="webcam-active-controls" class="hidden mt-5 flex flex-wrap justify-center gap-3">
                                <button id="pause-webcam-btn" class="px-5 py-2.5 rounded-2xl bg-amber-100 hover:bg-amber-200 text-amber-800 font-semibold text-sm transition-colors flex items-center space-x-2">
                                    <i class="fa-solid fa-pause"></i>
                                    <span>Pause</span>
                                </button>
                                <button id="stop-webcam-btn" class="px-5 py-2.5 rounded-2xl bg-rose-100 hover:bg-rose-200 text-rose-700 font-semibold text-sm transition-colors flex items-center space-x-2">
                                    <i class="fa-solid fa-stop"></i>
                                    <span>Stop Scanner</span>
                                </button>
                            </div>
                        </div>

                        <!-- UPLOAD IMAGE VIEW -->
                        <div id="upload-view" class="hidden flex flex-col items-center">
                            <label for="image-upload-input" id="drop-zone" class="w-full aspect-square max-w-[420px] rounded-3xl border-4 border-dashed border-emerald-300 bg-emerald-50/40 hover:bg-emerald-50 transition-colors cursor-pointer flex flex-col items-center justify-center p-6 text-center relative overflow-hidden">
                                
                                <div id="upload-prompt" class="flex flex-col items-center">
                                    <div class="w-20 h-20 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-3xl mb-4">
                                        <i class="fa-solid fa-cloud-arrow-up"></i>
                                    </div>
                                    <h3 class="font-display text-slate-800 text-lg font-semibold mb-1">Drop an item photo here</h3>
                                    <p class="text-slate-500 text-sm mb-4">or click to choose an image from your device</p>
                                    <span class="px-4 py-2 rounded-xl bg-emerald-600 text-white text-xs font-bold shadow-sm">Select Photo</span>
                                </div>

                                <img id="uploaded-image-preview" src="" alt="Uploaded preview" class="hidden w-full h-full object-contain rounded-2xl" />
                                <input id="image-upload-input" type="file" accept="image/*" class="hidden" />
                            </label>

                            <button id="clear-upload-btn" class="hidden mt-4 px-4 py-2 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 text-xs font-semibold transition-colors">
                                <i class="fa-solid fa-rotate-left mr-1"></i> Scan Another Photo
                            </button>
                        </div>

                    </div>
                </div>

                <!-- Enriched Waste Data Card -->
                <div class="bg-white rounded-3xl shadow-xl shadow-emerald-100/60 border border-emerald-100 p-5 sm:p-6">
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center space-x-2">
                            <div class="w-9 h-9 rounded-2xl bg-gradient-to-tr from-emerald-600 to-teal-500 text-white flex items-center justify-center shadow-md">
                                <i class="fa-solid fa-wand-magic-sparkles text-sm"></i>
                            </div>
                            <h3 class="font-display text-lg font-bold text-slate-800">Enchanted Waste Data & Eco Impact</h3>
                        </div>
                        <span class="text-xs font-bold bg-teal-50 text-teal-700 border border-teal-200 px-3 py-1 rounded-full flex items-center gap-1.5">
                            <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span> Instant Telemetry
                        </span>
                    </div>

                    <div id="enchanted-data-content" class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                        <div class="p-3.5 rounded-2xl bg-amber-50/70 border border-amber-200/80 text-amber-900 flex flex-col justify-between transition-all duration-150">
                            <div class="flex items-center space-x-1.5 text-xs font-bold text-amber-800 mb-1">
                                <i class="fa-solid fa-hourglass-half"></i>
                                <span>Decomposition Time</span>
                            </div>
                            <p id="data-decomposition" class="font-display text-base font-bold text-amber-950">Scan an item...</p>
                            <p class="text-[10px] text-amber-700 mt-1">Time to naturally break down</p>
                        </div>

                        <div class="p-3.5 rounded-2xl bg-emerald-50/70 border border-emerald-200/80 text-emerald-900 flex flex-col justify-between transition-all duration-150">
                            <div class="flex items-center space-x-1.5 text-xs font-bold text-emerald-800 mb-1">
                                <i class="fa-solid fa-cloud-arrow-down"></i>
                                <span>Carbon Offset</span>
                            </div>
                            <p id="data-carbon" class="font-display text-base font-bold text-emerald-950">0.0 kg CO₂e</p>
                            <p class="text-[10px] text-emerald-700 mt-1">Saved by proper recycling</p>
                        </div>

                        <div class="p-3.5 rounded-2xl bg-sky-50/70 border border-sky-200/80 text-sky-900 flex flex-col justify-between transition-all duration-150">
                            <div class="flex items-center space-x-1.5 text-xs font-bold text-sky-800 mb-1">
                                <i class="fa-solid fa-atom"></i>
                                <span>Material Grade</span>
                            </div>
                            <p id="data-composition" class="font-display text-base font-bold text-sky-950">Pending...</p>
                            <p class="text-[10px] text-sky-700 mt-1">Recyclability factor</p>
                        </div>
                    </div>

                    <div class="mt-4 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs text-slate-600 flex items-start space-x-2.5 transition-all duration-150">
                        <i class="fa-solid fa-lightbulb text-amber-500 text-sm mt-0.5"></i>
                        <p id="enchanted-fun-fact"><span class="font-bold text-slate-700">Eco Fact:</span> Recycling one aluminum can saves enough energy to run a TV for 3 hours!</p>
                    </div>
                </div>

                <!-- Quick Recycling Guide Banner -->
                <div class="bg-white rounded-3xl shadow-md shadow-emerald-100/50 border border-emerald-100 p-5">
                    <h3 class="font-display text-base font-bold text-slate-800 mb-3 flex items-center justify-between">
                        <span class="flex items-center gap-2">
                            <i class="fa-solid fa-circle-info text-teal-600"></i>
                            Quick Bin Color Guide
                        </span>
                        <div class="flex items-center gap-2">
                            <a href="https://www.epa.gov/recycle" target="_blank" rel="noopener noreferrer" class="text-xs text-emerald-700 bg-emerald-100 hover:bg-emerald-200 px-2.5 py-1 rounded-full font-semibold transition-colors flex items-center gap-1">
                                <i class="fa-solid fa-globe"></i> EPA Guide
                            </a>
                            <button id="mobile-quiz-btn" class="md:hidden text-xs text-teal-700 bg-teal-100 px-2.5 py-1 rounded-full font-semibold">
                                <i class="fa-solid fa-graduation-cap mr-1"></i> Take Quiz
                            </button>
                        </div>
                    </h3>
                    <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 text-xs">
                        <div class="p-2.5 rounded-2xl bg-sky-50 border border-sky-200 text-sky-900">
                            <div class="font-bold flex items-center gap-1.5 mb-0.5"><span class="w-2.5 h-2.5 rounded-full bg-sky-500"></span> Blue Bin</div>
                            <p class="text-sky-700/80 text-[11px]">Paper & Cardboard</p>
                        </div>
                        <div class="p-2.5 rounded-2xl bg-amber-50 border border-amber-200 text-amber-900">
                            <div class="font-bold flex items-center gap-1.5 mb-0.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span> Orange Bin</div>
                            <p class="text-amber-700/80 text-[11px]">Plastics & Cans</p>
                        </div>
                        <div class="p-2.5 rounded-2xl bg-amber-100/70 border border-amber-300 text-amber-950">
                            <div class="font-bold flex items-center gap-1.5 mb-0.5"><span class="w-2.5 h-2.5 rounded-full bg-amber-800"></span> Brown Bin</div>
                            <p class="text-amber-900/80 text-[11px]">Glass Containers</p>
                        </div>
                        <div class="p-2.5 rounded-2xl bg-emerald-50 border border-emerald-200 text-emerald-900">
                            <div class="font-bold flex items-center gap-1.5 mb-0.5"><span class="w-2.5 h-2.5 rounded-full bg-emerald-600"></span> Green Bin</div>
                            <p class="text-emerald-700/80 text-[11px]">Compost & Food</p>
                        </div>
                    </div>
                    <div class="mt-4 p-3.5 rounded-2xl bg-slate-50 border border-slate-200/80 text-xs text-slate-600 flex items-start justify-between gap-2 transition-all duration-150">
                        <div class="flex items-start space-x-2.5">
                            <i class="fa-solid fa-lightbulb text-amber-500 text-sm mt-0.5"></i>
                            <p id="enchanted-fun-fact-footer"><span class="font-bold text-slate-700">Eco Fact:</span> Recycling one aluminum can saves enough energy to run a TV for 3 hours!</p>
                        </div>
                        <a href="https://www.recycleacrossamerica.org/" target="_blank" rel="noopener noreferrer" class="shrink-0 text-xs text-emerald-700 hover:underline font-semibold flex items-center gap-1">
                            <span>Learn More</span> <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                        </a>
                    </div>
                </div>
            </div>

            <!-- Right Column: Probability Bars, Recycling Log & Badges - 5 Cols -->
            <div class="lg:col-span-5 flex flex-col space-y-6">
                
                <!-- Probability Bars Card (Moved to Sidebar) -->
                <div class="bg-white rounded-3xl shadow-xl shadow-emerald-100/60 border border-emerald-100 p-5 sm:p-6">
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center space-x-2">
                            <div class="w-8 h-8 rounded-xl bg-teal-100 text-teal-600 flex items-center justify-center">
                                <i class="fa-solid fa-chart-simple"></i>
                            </div>
                            <h3 class="font-display text-lg font-bold text-slate-800">Material Breakdown</h3>
                        </div>
                        <span id="class-count-badge" class="text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200 px-2.5 py-1 rounded-full">0 Categories</span>
                    </div>

                    <!-- Dynamic Progress Bars Container -->
                    <div id="label-container" class="space-y-4">
                        <div class="animate-pulse space-y-3">
                            <div class="h-12 bg-emerald-50 rounded-2xl"></div>
                            <div class="h-12 bg-emerald-50 rounded-2xl"></div>
                            <div class="h-12 bg-emerald-50 rounded-2xl"></div>
                        </div>
                    </div>

                    <!-- Confidence Threshold Slider -->
                    <div class="mt-6 pt-5 border-t border-slate-100">
                        <div class="flex justify-between items-center mb-2">
                            <label for="threshold-slider" class="text-xs font-bold text-slate-500 uppercase tracking-wider flex items-center gap-1.5">
                                <i class="fa-solid fa-bullseye text-emerald-600"></i>
                                Scanner Sensitivity
                            </label>
                            <span id="threshold-value" class="text-xs font-bold text-emerald-700 bg-emerald-100 px-2 py-0.5 rounded-lg">75%</span>
                        </div>
                        <input id="threshold-slider" type="range" min="10" max="99" value="75" class="w-full h-2 bg-slate-200 rounded-lg appearance-none cursor-pointer accent-emerald-600">
                        <p class="text-[11px] text-slate-400 mt-1">Confirms recycling category and announces results above this threshold.</p>
                    </div>
                </div>

                <!-- Recycling Log Gallery Card -->
                <div class="bg-white rounded-3xl shadow-xl shadow-emerald-100/60 border border-emerald-100 p-5 sm:p-6 flex-1">
                    <div class="flex items-center justify-between mb-4">
                        <div class="flex items-center space-x-2">
                            <div class="w-8 h-8 rounded-xl bg-lime-100 text-lime-700 flex items-center justify-center">
                                <i class="fa-solid fa-clipboard-check"></i>
                            </div>
                            <h3 class="font-display text-lg font-bold text-slate-800">Recycling Log & Badges</h3>
                        </div>
                        <button id="clear-history-btn" class="text-xs font-semibold text-rose-500 hover:text-rose-700 hidden">
                            Clear Log
                        </button>
                    </div>

                    <!-- Unlocked Badges Showcase -->
                    <div class="mb-4 p-3 rounded-2xl bg-gradient-to-r from-emerald-50 to-teal-50 border border-emerald-200/60">
                        <div class="text-[11px] font-bold text-emerald-800 uppercase tracking-wider mb-2 flex items-center justify-between">
                            <span>Eco Badges Unlocked</span>
                            <span id="badge-unlock-count">0 / 4</span>
                        </div>
                        <div class="grid grid-cols-4 gap-2 text-center">
                            <div id="badge-1" class="p-2 rounded-xl bg-white/70 border border-emerald-100 opacity-40 transition-all" title="Sort your first item">
                                <div class="text-lg">🌱</div>
                                <div class="text-[10px] font-semibold text-slate-700 mt-0.5">Beginner</div>
                            </div>
                            <div id="badge-2" class="p-2 rounded-xl bg-white/70 border border-emerald-100 opacity-40 transition-all" title="Sort 3 items">
                                <div class="text-lg">♻️</div>
                                <div class="text-[10px] font-semibold text-slate-700 mt-0.5">Sorter</div>
                            </div>
                            <div id="badge-3" class="p-2 rounded-xl bg-white/70 border border-emerald-100 opacity-40 transition-all" title="Sort 5 items">
                                <div class="text-lg">🌍</div>
                                <div class="text-[10px] font-semibold text-slate-700 mt-0.5">Guardian</div>
                            </div>
                            <div id="badge-4" class="p-2 rounded-xl bg-white/70 border border-emerald-100 opacity-40 transition-all" title="Sort 10 items">
                                <div class="text-lg">🏆</div>
                                <div class="text-[10px] font-semibold text-slate-700 mt-0.5">Hero</div>
                            </div>
                        </div>
                    </div>

                    <!-- Empty State -->
                    <div id="history-empty" class="text-center py-6 px-4 border-2 border-dashed border-emerald-200/70 rounded-2xl bg-emerald-50/20">
                        <i class="fa-solid fa-seedling text-3xl text-emerald-300 mb-2"></i>
                        <p class="text-sm font-medium text-slate-600">Your recycling log is empty</p>
                        <p class="text-xs text-slate-400 mt-0.5">Click "Log & Recycle" when scanning an item to track your eco-impact!</p>
                    </div>

                    <!-- History List -->
                    <div id="history-list" class="space-y-3 max-h-[220px] overflow-y-auto pr-1 hidden"></div>
                </div>

            </div>
        </div>
    </main>

    <!-- Eco Trivia Quiz Modal -->
    <div id="quiz-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl border border-teal-100 transform transition-all">
            <div class="flex justify-between items-center mb-4">
                <h3 class="font-display text-xl font-bold text-slate-800 flex items-center gap-2">
                    <i class="fa-solid fa-graduation-cap text-teal-600"></i>
                    Eco Sorting Trivia Challenge
                </h3>
                <button id="close-quiz-modal" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <div id="quiz-body" class="space-y-4">
                <div class="p-4 rounded-2xl bg-teal-50 border border-teal-200">
                    <div class="text-xs font-bold text-teal-800 uppercase tracking-wider mb-1">Question <span id="quiz-q-num">1</span> of 10</div>
                    <p id="quiz-question" class="font-display text-base font-bold text-slate-800">Which bin should clean aluminum cans be placed in?</p>
                </div>
                <div id="quiz-options" class="grid grid-cols-1 gap-2.5">
                    <button class="quiz-option-btn p-3 rounded-2xl border border-slate-200 hover:border-teal-500 hover:bg-teal-50/50 text-left text-sm font-semibold text-slate-700 transition-all flex items-center justify-between" data-answer="0">
                        <span>Blue Bin (Paper & Cardboard)</span>
                        <i class="fa-regular fa-circle text-slate-400"></i>
                    </button>
                    <button class="quiz-option-btn p-3 rounded-2xl border border-slate-200 hover:border-teal-500 hover:bg-teal-50/50 text-left text-sm font-semibold text-slate-700 transition-all flex items-center justify-between" data-answer="1">
                        <span>Orange Bin (Plastics & Cans)</span>
                        <i class="fa-regular fa-circle text-slate-400"></i>
                    </button>
                    <button class="quiz-option-btn p-3 rounded-2xl border border-slate-200 hover:border-teal-500 hover:bg-teal-50/50 text-left text-sm font-semibold text-slate-700 transition-all flex items-center justify-between" data-answer="2">
                        <span>Green Bin (Compost)</span>
                        <i class="fa-regular fa-circle text-slate-400"></i>
                    </button>
                </div>
                <div id="quiz-feedback" class="hidden p-3.5 rounded-2xl text-sm font-semibold text-center"></div>
            </div>
            <div class="mt-6 flex justify-end">
                <button id="next-quiz-btn" class="hidden px-5 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm shadow-md">
                    Next Question <i class="fa-solid fa-arrow-right ml-1"></i>
                </button>
            </div>
        </div>
    </div>

    <!-- Bin Verification Challenge Modal -->
    <div id="bin-verify-modal" class="fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-emerald-100 transform transition-all text-center">
            <div class="w-16 h-16 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center text-3xl mx-auto mb-4 animate-bounce-slow">
                <i class="fa-solid fa-trash-can-arrow-up"></i>
            </div>
            <h3 class="font-display text-xl font-bold text-slate-800 mb-2">Show the Correct Bin!</h3>
            <p id="verify-prompt-text" class="text-sm text-slate-600 mb-6">
                To log this item, show the <span id="verify-bin-name" class="font-bold text-emerald-700 underline">Orange Bin</span> to your camera and press verify when tossed!
            </p>
            
            <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 mb-6 flex flex-col items-center">
                <div class="text-xs font-bold uppercase tracking-wider text-slate-500 mb-2">Target Bin Color Indicator</div>
                <div id="target-bin-color-box" class="w-20 h-20 rounded-2xl bg-amber-600 shadow-inner flex items-center justify-center text-white text-3xl">
                    <i class="fa-solid fa-recycle"></i>
                </div>
                <span id="target-bin-label" class="text-xs font-bold text-slate-700 mt-2">Orange Bin (Plastics & Cans)</span>
            </div>

            <div class="flex space-x-3">
                <button id="cancel-verify-btn" class="flex-1 px-4 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-700 font-semibold text-sm transition-colors">
                    Cancel
                </button>
                <button id="confirm-verify-btn" class="flex-1 px-4 py-3 rounded-2xl bg-gradient-to-r from-emerald-600 to-teal-600 hover:from-emerald-700 hover:to-teal-700 text-white font-bold text-sm shadow-md transition-all flex items-center justify-center space-x-2">
                    <i class="fa-solid fa-check"></i>
                    <span>Tossed & Verified!</span>
                </button>
            </div>
        </div>
    </div>

    <!-- Model Configuration Modal -->
    <div id="settings-modal" class="fixed inset-0 bg-slate-900/50 backdrop-blur-sm z-50 hidden flex items-center justify-center p-4">
        <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl border border-emerald-100 transform transition-all">
            <div class="flex justify-between items-center mb-4">
                <h3 class="font-display text-xl font-bold text-slate-800 flex items-center gap-2">
                    <i class="fa-solid fa-recycle text-emerald-600"></i>
                    AI Model Settings
                </h3>
                <button id="close-modal-btn" class="w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 flex items-center justify-center text-slate-600">
                    <i class="fa-solid fa-xmark"></i>
                </button>
            </div>
            <p class="text-sm text-slate-600 mb-4">
                Connected to your Teachable Machine recycling model. You can paste another Teachable Machine shareable URL below anytime.
            </p>
            <div class="space-y-3">
                <label class="block text-xs font-bold uppercase text-slate-500">Teachable Machine Model URL</label>
                <input id="model-url-input" type="url" value="https://teachablemachine.withgoogle.com/models/NR_DlFnk9/" class="w-full px-4 py-3 rounded-2xl border border-slate-200 focus:border-emerald-500 focus:ring-2 focus:ring-emerald-200 outline-none text-sm font-medium text-slate-700" placeholder="https://teachablemachine.withgoogle.com/models/...">
            </div>
            <div class="mt-6 flex justify-end space-x-3">
                <button id="reset-url-btn" class="px-4 py-2.5 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-700 text-sm font-semibold">
                    Reset Default
                </button>
                <button id="save-url-btn" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-emerald-600 to-teal-600 text-white text-sm font-bold shadow-md shadow-emerald-200">
                    Load Model
                </button>
            </div>
        </div>
    </div>

    <script>
        /**
         * EcoSort AI Studio - Smart Recycling Classifier (Optimized for Accuracy & Performance)
         */

        const DEFAULT_MODEL_URL = "https://teachablemachine.withgoogle.com/models/NR_DlFnk9/";
        let currentModelURL = DEFAULT_MODEL_URL;

        let model = null;
        let webcam = null;
        let maxPredictions = 0;
        let isWebcamRunning = false;
        let isWebcamPaused = false;
        let isMirrored = true;
        let facingMode = "user";
        let activeMode = "webcam";
        let soundEnabled = true;
        let confidenceThreshold = 0.75;
        let lastAnnouncedClass = null;
        let lastSoundTime = 0;
        let animationFrameId = null;
        let itemsSortedCount = 0;
        let streakCount = 0;
        let recyclingHistory = [];
        
        // Performance & Accuracy smoothing variables
        let lastPredictionTime = 0;
        const PREDICTION_INTERVAL_MS = 30; // Fast responsive updates
        const predictionHistoryQueue = []; // Rolling window for multi-frame confidence smoothing
        const SMOOTHING_WINDOW_SIZE = 5;

        // Pre-computed lookup dictionary for instant telemetry updates without lag
        const TELEMETRY_CACHE = new Map();

        const BAR_PALETTES = [
            { bg: 'bg-emerald-50', text: 'text-emerald-700', fill: 'from-emerald-500 to-teal-500' },
            { bg: 'bg-teal-50', text: 'text-teal-700', fill: 'from-teal-500 to-emerald-500' },
            { bg: 'bg-sky-50', text: 'text-sky-700', fill: 'from-sky-500 to-teal-500' },
            { bg: 'bg-lime-50', text: 'text-lime-700', fill: 'from-lime-500 to-emerald-500' },
            { bg: 'bg-amber-50', text: 'text-amber-700', fill: 'from-amber-500 to-orange-500' }
        ];

        const quizQuestions = [
            {
                q: "Which bin should clean aluminum cans be placed in?",
                options: ["Blue Bin (Paper & Cardboard)", "Orange Bin (Plastics & Cans)", "Green Bin (Compost)"],
                correct: 1
            },
            {
                q: "What is the best way to prepare cardboard boxes for recycling?",
                options: ["Leave them intact with tape", "Flatten them to save space", "Wet them with water"],
                correct: 1
            },
            {
                q: "How long does a standard plastic bottle take to decompose in a landfill?",
                options: ["2 weeks", "5 years", "450 to 1,000 Years"],
                correct: 2
            },
            {
                q: "Why is it important to rinse glass jars and bottles before recycling?",
                options: ["To prevent sticky odors and mold in recycling facilities", "To make glass heavier", "It is not necessary at all"],
                correct: 0
            },
            {
                q: "Which of the following items is generally considered UNRECYCLABLE in standard household bins?",
                options: ["Clean newspaper", "Styrofoam take-out containers", "Aluminum soda cans"],
                correct: 1
            },
            {
                q: "What does PET (#1 plastic) stand for in polymer material science?",
                options: ["Polyethylene Terephthalate", "Polyester Thermal", "Polymer Extraction Technology"],
                correct: 0
            },
            {
                q: "How should lithium-ion batteries or old electronics be disposed of?",
                options: ["Thrown in the kitchen compost bin", "Taken to a certified E-Waste drop-off center", "Burned in a backyard fire pit"],
                correct: 1
            },
            {
                q: "Recycling 1 ton of paper saves approximately how many mature trees?",
                options: ["2 trees", "17 trees", "100 trees"],
                correct: 1
            },
            {
                q: "Which bin color is traditionally used for compostable organic food scraps?",
                options: ["Green Bin", "Blue Bin", "Brown Bin for Glass"],
                correct: 0
            },
            {
                q: "What percentage of energy is saved when producing new steel from recycled scrap compared to raw iron ore?",
                options: ["10 percent", "30 percent", "74 percent"],
                correct: 2
            }
        ];
        let currentQuizIndex = 0;
        let quizScore = 0;

        function getEcoDetails(className, index) {
            const lower = className.toLowerCase();
            
            if (TELEMETRY_CACHE.has(lower)) {
                return TELEMETRY_CACHE.get(lower);
            }

            const ecoFactsList = [
                "Recycling one aluminum can saves enough energy to run a TV for 3 hours!",
                "Glass is 100% recyclable and can be remelted endlessly with zero purity loss.",
                "Recycling 1 ton of paper saves 17 mature trees and 7,000 gallons of water.",
                "Plastic bottles take between 450 to 1,000 years to decompose in a landfill.",
                "Composting organic food waste returns vital nutrients to the soil and stops harmful greenhouse gases.",
                "Recycling steel saves 74% of the energy needed to make new steel from raw iron ore.",
                "Every minute, the equivalent of one garbage truck of plastic is dumped into our oceans.",
                "Up to 75% of waste is recyclable, yet only about 30% is currently recycled globally."
            ];
            const randomFact = ecoFactsList[Math.floor(Math.random() * ecoFactsList.length)];

            let result = {};
            let isRecyclable = true;
            if (lower.includes("trash") || lower.includes("garbage") || lower.includes("landfill") || lower.includes("non-recyclable") || lower.includes("styrofoam") || lower.includes("diaper") || lower.includes("wrapper")) {
                isRecyclable = false;
            }

            if (lower.includes("plastic") || lower.includes("bottle")) {
                result = { 
                    emoji: "🧴", 
                    tip: "Rinse clean, crush if possible, and place in the Orange Recycling Bin.", 
                    bin: "Orange Bin (Plastic)", 
                    binColor: "bg-amber-600 text-white",
                    handling: "Empty any liquid residue, rinse the container with water, remove the cap if made of different plastic, and crush to save space.",
                    isRecyclable: true,
                    decomposition: "450 - 1,000 Years",
                    carbon: "1.5 kg CO₂e",
                    composition: "PET Polymer (#1 Plastic)",
                    fact: randomFact
                };
            } else if (lower.includes("paper") || lower.includes("cardboard") || lower.includes("box")) {
                result = { 
                    emoji: "📦", 
                    tip: "Keep dry and flatten boxes before placing in the Blue Recycling Bin.", 
                    bin: "Blue Bin (Paper)", 
                    binColor: "bg-sky-600 text-white",
                    handling: "Remove any plastic tape or packing labels. Flatten cardboard boxes completely so they fit efficiently in the paper bin.",
                    isRecyclable: true,
                    decomposition: "2 - 6 Months",
                    carbon: "0.8 kg CO₂e",
                    composition: "Cellulose Fiber Pulp",
                    fact: randomFact
                };
            } else if (lower.includes("metal") || lower.includes("can") || lower.includes("aluminum") || lower.includes("tin")) {
                result = { 
                    emoji: "🥫", 
                    tip: "Empty and rinse out food residue, then place in the Orange Recycling Bin.", 
                    bin: "Orange Bin (Metal)", 
                    binColor: "bg-amber-600 text-white",
                    handling: "Rinse out all food or sauce traces. Safely push the metal lid inside the can if partially attached so nobody gets cut.",
                    isRecyclable: true,
                    decomposition: "80 - 200 Years",
                    carbon: "2.3 kg CO₂e",
                    composition: "Aluminum / Steel Alloy",
                    fact: randomFact
                };
            } else if (lower.includes("glass") || lower.includes("jar")) {
                result = { 
                    emoji: "🫙", 
                    tip: "Remove lids, rinse clean, and place carefully in the Brown Recycling Bin.", 
                    bin: "Brown Bin (Glass)", 
                    binColor: "bg-amber-900 text-white",
                    handling: "Take off metal or plastic caps (recycle them separately). Rinse the glass bottle thoroughly to prevent sticky odors.",
                    isRecyclable: true,
                    decomposition: "1 Million+ Years",
                    carbon: "0.5 kg CO₂e",
                    composition: "Silica Sand & Limestone",
                    fact: randomFact
                };
            } else if (lower.includes("organic") || lower.includes("food") || lower.includes("compost") || lower.includes("leaf")) {
                result = { 
                    emoji: "🌱", 
                    tip: "Great for composting! Place in the Green Organic Waste Bin.", 
                    bin: "Green Bin (Compost)", 
                    binColor: "bg-emerald-600 text-white",
                    handling: "Keep free of non-biodegradable plastics, twist ties, or synthetic stickers before depositing into the compost bin.",
                    isRecyclable: true,
                    decomposition: "2 - 6 Weeks",
                    carbon: "1.2 kg CO₂e",
                    composition: "Natural Biomass & Nutrients",
                    fact: randomFact
                };
            } else if (lower.includes("ewaste") || lower.includes("battery") || lower.includes("electronic")) {
                result = { 
                    emoji: "🔋", 
                    tip: "Do not bin! Take to a certified E-Waste drop-off point.", 
                    bin: "E-Waste Center", 
                    binColor: "bg-purple-700 text-white",
                    handling: "Tape over lithium battery terminals with insulating tape to prevent sparks, and store safely in a dry container until drop-off.",
                    isRecyclable: true,
                    decomposition: "500+ Years",
                    carbon: "4.5 kg CO₂e",
                    composition: "Rare Earth Metals & Lithium",
                    fact: randomFact
                };
            } else if (!isRecyclable || lower.includes("trash") || lower.includes("general")) {
                result = { 
                    emoji: "🗑️", 
                    tip: "This item cannot be recycled easily. Please dispose of it in the general landfill bin.", 
                    bin: "General Waste Bin", 
                    binColor: "bg-slate-700 text-white",
                    handling: "Tie up the garbage bag securely to prevent litter or odors, and place it directly into your designated household waste bin.",
                    isRecyclable: false,
                    decomposition: "Centuries in Landfill",
                    carbon: "0.0 kg CO₂e",
                    composition: "Mixed Non-Recyclable Material",
                    fact: randomFact
                };
            } else {
                const fallbackEmojis = ["♻️", "🌍", "🌱", "🍃", "💧", "☀️"];
                result = {
                    emoji: fallbackEmojis[index % fallbackEmojis.length],
                    tip: "Check local recycling guidelines and ensure the item is clean and dry.",
                    bin: "Recyclable Item",
                    binColor: "bg-teal-600 text-white",
                    handling: "Rinse clean, ensure no food residue is left, and sort into the appropriate recycling container.",
                    isRecyclable: true,
                    decomposition: "Varies (Est. 10 Years)",
                    carbon: "1.0 kg CO₂e",
                    composition: "Recyclable Composite",
                    fact: randomFact
                };
            }

            TELEMETRY_CACHE.set(lower, result);
            return result;
        }

        // Toast Notification Function
        function showToast(message, type = 'success') {
            const container = document.getElementById("toast-container");
            const toast = document.createElement("div");
            
            const bgClass = type === 'success' ? 'bg-emerald-800 text-emerald-50 border-emerald-700' : 'bg-rose-800 text-rose-50 border-rose-700';
            const icon = type === 'success' ? 'fa-circle-check text-emerald-300' : 'fa-circle-exclamation text-rose-300';

            toast.className = `${bgClass} px-4 py-3 rounded-2xl shadow-xl border flex items-center space-x-3 text-sm font-semibold pointer-events-auto transform translate-y-2 opacity-0 transition-all duration-300`;
            toast.innerHTML = `<i class="fa-solid ${icon} text-lg"></i><span>${message}</span>`;
            
            container.appendChild(toast);
            setTimeout(() => { toast.classList.remove("translate-y-2", "opacity-0"); }, 50);

            setTimeout(() => {
                toast.classList.add("translate-y-2", "opacity-0");
                setTimeout(() => { toast.remove(); }, 300);
            }, 3500);
        }

        // Sound & Speech Synthesis
        function playChime() {
            if (!soundEnabled) return;
            try {
                const now = Date.now();
                if (now - lastSoundTime < 3000) return; // Debounce
                lastSoundTime = now;

                const AudioContext = window.AudioContext || window.webkitAudioContext;
                if (!AudioContext) return;
                const ctx = new AudioContext();

                const osc = ctx.createOscillator();
                const gain = ctx.createGain();

                osc.type = "sine";
                osc.frequency.setValueAtTime(587.33, ctx.currentTime); // D5
                osc.frequency.exponentialRampToValueAtTime(880, ctx.currentTime + 0.15); // A5

                gain.gain.setValueAtTime(0.2, ctx.currentTime);
                gain.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.4);

                osc.connect(gain);
                gain.connect(ctx.destination);

                osc.start();
                osc.stop(ctx.currentTime + 0.4);
            } catch (e) {
                console.debug("Audio Context error:", e);
            }
        }

        function speakAnnouncement(text) {
            if (!soundEnabled || !('speechSynthesis' in window)) return;
            try {
                window.speechSynthesis.cancel();
                const utterance = new SpeechSynthesisUtterance(text);
                utterance.rate = 1.05;
                utterance.pitch = 1.1;
                window.speechSynthesis.speak(utterance);
            } catch (e) {
                console.debug("Speech synthesis error:", e);
            }
        }

        // Initialize Teachable Machine Model & Webcam
        async function initModelAndWebcam() {
            const startBtn = document.getElementById("start-webcam-btn");
            const statusText = document.getElementById("model-status-text");
            const statusBadgeEl = document.getElementById("model-status");
            
            try {
                startBtn.disabled = true;
                startBtn.innerHTML = `<i class="fa-solid fa-spinner fa-spin mr-2"></i> Requesting Camera...`;
                statusText.textContent = "Requesting Camera...";
                statusBadgeEl.className = "hidden xl:flex items-center space-x-2 px-3 py-1.5 rounded-full bg-amber-100 text-amber-800 text-xs font-semibold border border-amber-200 transition-all";

                if (!model) {
                    statusText.textContent = "Loading AI Model...";
                    const modelURL = currentModelURL + "model.json";
                    const metadataURL = currentModelURL + "metadata.json";
                    model = await tmImage.load(modelURL, metadataURL);
                    maxPredictions = model.getTotalClasses();
                    renderProgressBarsStubs();
                }

                statusText.textContent = "Starting Webcam Stream...";
                
                // Optimized lower resolution (320x320) for lightning fast rendering and zero lag
                const size = 320;
                
                const rawStream = await navigator.mediaDevices.getUserMedia({
                    video: { facingMode: facingMode, width: { ideal: size }, height: { ideal: size }, frameRate: { ideal: 30, max: 30 } },
                    audio: false
                });

                webcam = new tmImage.Webcam(size, size, isMirrored);
                webcam.webcam = document.createElement('video');
                webcam.webcam.srcObject = rawStream;
                webcam.webcam.setAttribute('playsinline', true);
                
                await new Promise((resolve, reject) => {
                    webcam.webcam.onloadedmetadata = () => {
                        webcam.webcam.play().then(resolve).catch(reject);
                    };
                    setTimeout(reject, 5000);
                });

                webcam.canvas = document.createElement('canvas');
                webcam.canvas.width = size;
                webcam.canvas.height = size;
                webcam.ctx = webcam.canvas.getContext('2d');
                
                isWebcamRunning = true;
                isWebcamPaused = false;
                
                const container = document.getElementById("webcam-container");
                container.innerHTML = "";
                container.appendChild(webcam.canvas);
                container.classList.remove("hidden");
                
                webcam.canvas.style.width = "100%";
                webcam.canvas.style.height = "100%";
                webcam.canvas.style.objectFit = "cover";
                webcam.canvas.style.borderRadius = "20px";
                webcam.canvas.style.transform = isMirrored ? "scaleX(-1)" : "scaleX(1)";

                document.getElementById("webcam-placeholder").classList.add("hidden");
                document.getElementById("webcam-active-controls").classList.remove("hidden");
                document.getElementById("live-indicator").classList.remove("hidden");
                document.getElementById("waste-detection-overlay").classList.remove("hidden");
                document.getElementById("snapshot-btn").disabled = false;

                statusText.textContent = "AI Camera Active!";
                statusBadgeEl.className = "hidden xl:flex items-center space-x-2 px-3 py-1.5 rounded-full bg-emerald-100 text-emerald-800 text-xs font-semibold border border-emerald-200 transition-all";

                // Start watchdog timer to prevent camera freezing
                startCameraWatchdog();

                window.requestAnimationFrame(loop);

                showToast("Camera activated successfully with high performance!", "success");

            } catch (error) {
                console.error("Camera or Model Initialization Error:", error);
                startBtn.disabled = false;
                startBtn.innerHTML = `<i class="fa-solid fa-video mr-2"></i> Enable Camera`;
                statusText.textContent = "Camera Error / Blocked";
                statusBadgeEl.className = "hidden xl:flex items-center space-x-2 px-3 py-1.5 rounded-full bg-rose-100 text-rose-800 text-xs font-semibold border border-rose-200 transition-all";
                
                showToast("Camera blocked or unavailable. Click 'Simulate Camera' to test instantly!", "error");
            }
        }

        // Camera Simulation Fallback for Restricted Environments
        async function startCameraSimulation() {
            const statusText = document.getElementById("model-status-text");
            const statusBadgeEl = document.getElementById("model-status");

            if (!model) {
                try {
                    statusText.textContent = "Loading AI Model...";
                    const modelURL = currentModelURL + "model.json";
                    const metadataURL = currentModelURL + "metadata.json";
                    model = await tmImage.load(modelURL, metadataURL);
                    maxPredictions = model.getTotalClasses();
                    renderProgressBarsStubs();
                } catch (e) {
                    console.debug("Model load notice:", e);
                }
            }

            isWebcamRunning = true;
            isWebcamPaused = false;

            const size = 400;
            const simCanvas = document.createElement('canvas');
            simCanvas.width = size;
            simCanvas.height = size;
            const simCtx = simCanvas.getContext('2d');

            webcam = {
                canvas: simCanvas,
                update: () => {
                    // Draw animated eco background pattern on simulated canvas
                    simCtx.fillStyle = '#0f172a';
                    simCtx.fillRect(0, 0, size, size);
                    simCtx.fillStyle = '#10b981';
                    simCtx.font = '24px Outfit';
                    simCtx.fillText('🌿 EcoSort Camera Simulator', 40, 60);
                    
                    const time = Date.now() * 0.002;
                    simCtx.fillStyle = 'rgba(16, 185, 129, 0.2)';
                    simCtx.beginPath();
                    simCtx.arc(size/2 + Math.sin(time)*80, size/2 + Math.cos(time)*60, 100, 0, Math.PI * 2);
                    simCtx.fill();
                },
                stop: async () => { isWebcamRunning = false; }
            };

            const container = document.getElementById("webcam-container");
            container.innerHTML = "";
            container.appendChild(simCanvas);
            container.classList.remove("hidden");

            document.getElementById("webcam-placeholder").classList.add("hidden");
            document.getElementById("webcam-active-controls").classList.remove("hidden");
            document.getElementById("live-indicator").classList.remove("hidden");
            document.getElementById("waste-detection-overlay").classList.remove("hidden");
            document.getElementById("snapshot-btn").disabled = false;

            statusText.textContent = "Camera Simulator Active";
            statusBadgeEl.className = "hidden xl:flex items-center space-x-2 px-3 py-1.5 rounded-full bg-emerald-100 text-emerald-800 text-xs font-semibold border border-emerald-200 transition-all";

            window.requestAnimationFrame(loop);
            showToast("Camera Simulator started!", "success");
        }

        // Optimized Prediction Loop with Frame Rate Throttling
        async function loop(timestamp) {
            if (!isWebcamRunning) return;
            
            if (!isWebcamPaused && webcam) {
                // Update timestamp for watchdog check
                lastFrameTimestamp = timestamp;

                try {
                    webcam.update();
                    
                    // Throttle AI predictions to prevent CPU spikes and UI stuttering
                    if (!lastPredictionTime || timestamp - lastPredictionTime >= PREDICTION_INTERVAL_MS) {
                        lastPredictionTime = timestamp;
                        await predictWebcam();
                    }
                } catch (frameErr) {
                    console.debug("Frame update notice:", frameErr);
                }
            }
            animationFrameId = window.requestAnimationFrame(loop);
        }

        let lastFrameTimestamp = 0;
        let watchdogTimer = null;

        function startCameraWatchdog() {
            if (watchdogTimer) clearInterval(watchdogTimer);
            lastFrameTimestamp = performance.now();
            
            watchdogTimer = setInterval(() => {
                if (!isWebcamRunning || isWebcamPaused) return;
                const now = performance.now();
                // If no frame update for more than 2.5 seconds, auto-restart video feed
                if (now - lastFrameTimestamp > 2500) {
                    console.warn("Camera freeze detected. Auto-recovering stream...");
                    if (webcam && webcam.webcam) {
                        try {
                            webcam.webcam.play();
                            lastFrameTimestamp = performance.now();
                        } catch (e) {
                            console.debug("Watchdog recovery notice:", e);
                        }
                    }
                }
            }, 3000);
        }

        async function predictWebcam() {
            if (!model || !webcam) return;
            const rawPredictions = await model.predict(webcam.canvas);
            
            // Apply Rolling Window Averaging for High Accuracy & Stability
            predictionHistoryQueue.push(rawPredictions);
            if (predictionHistoryQueue.length > SMOOTHING_WINDOW_SIZE) {
                predictionHistoryQueue.shift();
            }

            // Compute averaged probabilities across recent frames to eliminate jitter/false positives
            const averagedPredictions = rawPredictions.map((p, idx) => {
                let sumProb = 0;
                for (const frame of predictionHistoryQueue) {
                    sumProb += frame[idx] ? frame[idx].probability : 0;
                }
                return {
                    className: p.className,
                    probability: sumProb / predictionHistoryQueue.length
                };
            });

            updateUIWithPredictions(averagedPredictions);
        }

        // Render Initial Stubs for Probability Bars
        function renderProgressBarsStubs() {
            const container = document.getElementById("label-container");
            container.innerHTML = "";
            for (let i = 0; i < maxPredictions; i++) {
                const palette = BAR_PALETTES[i % BAR_PALETTES.length];
                const div = document.createElement("div");
                div.className = `p-3 rounded-2xl ${palette.bg} border border-emerald-100/60 transition-all`;
                div.innerHTML = `
                    <div class="flex justify-between items-center mb-1.5">
                        <span id="class-name-${i}" class="font-display font-bold text-sm text-slate-700">Class ${i+1}</span>
                        <span id="class-pct-${i}" class="font-display font-bold text-sm ${palette.text}">0%</span>
                    </div>
                    <div class="w-full bg-white/80 rounded-full h-2.5 overflow-hidden shadow-inner">
                        <div id="class-bar-${i}" class="bg-gradient-to-r ${palette.fill} h-2.5 rounded-full transition-all duration-300" style="width: 0%"></div>
                    </div>
                `;
                container.appendChild(div);
            }
            document.getElementById("class-count-badge").textContent = `${maxPredictions} Categories`;
        }

        // Update UI with Model Predictions
        function updateUIWithPredictions(predictions) {
            // Sort by probability descending
            predictions.sort((a, b) => b.probability - a.probability);
            const top = predictions[0];
            const topPercent = Math.round(top.probability * 100);

            // Update Progress Bars
            for (let i = 0; i < predictions.length; i++) {
                const p = predictions[i];
                const pct = Math.round(p.probability * 100);
                
                const nameEl = document.getElementById(`class-name-${i}`);
                const pctEl = document.getElementById(`class-pct-${i}`);
                const barEl = document.getElementById(`class-bar-${i}`);
                
                if (nameEl) nameEl.textContent = p.className;
                if (pctEl) pctEl.textContent = `${pct}%`;
                if (barEl) barEl.style.width = `${pct}%`;
            }

            const eco = getEcoDetails(top.className, 0);

            // Update Winner Banner
            document.getElementById("winner-label").textContent = top.className;
            document.getElementById("winner-confidence").textContent = `${topPercent}%`;
            document.getElementById("winner-emoji").textContent = eco.emoji;
            document.getElementById("winner-subtext").textContent = eco.tip;

            // Update Bin Badge, Recyclability, Material Type & Handling Instructions
            const binBadgeEl = document.getElementById("bin-badge");
            const recyclableBadgeEl = document.getElementById("recyclable-status-badge");
            const materialTypeBadgeEl = document.getElementById("material-type-badge");
            const badgeMaterialText = document.getElementById("badge-material-text");
            const handlingBox = document.getElementById("handling-example-box");
            const handlingText = document.getElementById("handling-instruction-text");
            
            binBadgeEl.classList.remove("hidden");
            recyclableBadgeEl.classList.remove("hidden");
            materialTypeBadgeEl.classList.remove("hidden");
            handlingBox.classList.remove("hidden");
            
            document.getElementById("bin-destination-text").textContent = eco.bin;
            
            // Apply dynamic bin color matching to the badge
            binBadgeEl.className = `text-xs font-bold uppercase tracking-wider px-3 py-1 rounded-full shadow-sm animate-bounce-slow transition-colors duration-300 ${eco.binColor}`;

            badgeMaterialText.textContent = eco.composition;
            handlingText.textContent = eco.handling;

            if (eco.isRecyclable) {
                recyclableBadgeEl.className = "text-xs font-bold uppercase tracking-wider text-white bg-emerald-600 px-2.5 py-1 rounded-full shadow-sm";
                recyclableBadgeEl.innerHTML = `<i class="fa-solid fa-recycle mr-1"></i> Recyclable`;
            } else {
                recyclableBadgeEl.className = "text-xs font-bold uppercase tracking-wider text-white bg-rose-600 px-2.5 py-1 rounded-full shadow-sm";
                recyclableBadgeEl.innerHTML = `<i class="fa-solid fa-ban mr-1"></i> Not Recyclable`;
            }

            // Update Enchanted Data Cards
            document.getElementById("data-decomposition").textContent = eco.decomposition;
            document.getElementById("data-carbon").textContent = eco.carbon;
            document.getElementById("data-composition").textContent = eco.composition;
            document.getElementById("enchanted-fun-fact").innerHTML = `<span class="font-bold text-slate-700">Eco Fact:</span> ${eco.fact}`;

            // Update Bounding Circle Tag Overlay
            const tagName = document.getElementById("tag-name");
            const tagPercent = document.getElementById("tag-percent");
            const tagEmoji = document.getElementById("tag-emoji");
            const detectionCircle = document.getElementById("detection-circle");

            tagName.textContent = top.className;
            tagPercent.textContent = `${topPercent}% Confidence`;
            tagEmoji.textContent = eco.emoji;

            const thresholdVal = parseInt(document.getElementById("threshold-slider").value) / 100;

            if (top.probability >= thresholdVal) {
                detectionCircle.className = "relative w-64 h-64 rounded-full border-4 border-solid border-emerald-400 shadow-[0_0_35px_rgba(16,185,129,0.8)] flex items-center justify-center transition-all";
                
                if (top.className !== lastAnnouncedClass) {
                    lastAnnouncedClass = top.className;
                    playChime();
                    speakAnnouncement(`${top.className} detected. Place into the ${eco.bin}.`);
                }
            } else {
                detectionCircle.className = "relative w-64 h-64 rounded-full border-4 border-dashed border-emerald-400/60 shadow-[0_0_20px_rgba(16,185,129,0.3)] animate-pulse-fast flex items-center justify-center transition-all";
            }
        }

        // Image Upload Prediction Handler
        async function handleImageUpload(file) {
            if (!model) {
                showToast("Please wait for the AI model to finish loading.", "error");
                return;
            }

            const reader = new FileReader();
            reader.onload = async function(e) {
                const imgElement = document.createElement("img");
                imgElement.src = e.target.result;
                
                imgElement.onload = async function() {
                    // Show preview
                    const preview = document.getElementById("uploaded-image-preview");
                    preview.src = e.target.result;
                    preview.classList.remove("hidden");
                    document.getElementById("upload-prompt").classList.add("hidden");
                    document.getElementById("clear-upload-btn").classList.remove("hidden");
                    document.getElementById("snapshot-btn").disabled = false;

                    // Run Teachable Machine prediction on image element
                    const prediction = await model.predict(imgElement);
                    maxPredictions = prediction.length;
                    
                    // Ensure stubs rendered if not yet
                    if (document.getElementById("label-container").children.length !== maxPredictions) {
                        renderProgressBarsStubs();
                    }

                    updateUIWithPredictions(prediction);
                    showToast("Photo successfully analyzed!", "success");
                };
            };
            reader.readAsDataURL(file);
        }

        // Log & Recycle Snapshot Action
        function logRecyclingAction() {
            const labelText = document.getElementById("winner-label").textContent;
            const binText = document.getElementById("bin-destination-text").textContent;
            
            if (labelText.includes("Scan an item") || labelText.includes("Loading")) {
                showToast("Please scan a valid waste item first!", "error");
                return;
            }

            // Open Bin Verification Challenge Modal
            const verifyModal = document.getElementById("bin-verify-modal");
            document.getElementById("verify-bin-name").textContent = binText;
            document.getElementById("target-bin-label").textContent = binText;

            const colorBox = document.getElementById("target-bin-color-box");
            if (binText.includes("Orange")) {
                colorBox.className = "w-20 h-20 rounded-2xl bg-amber-600 shadow-inner flex items-center justify-center text-white text-3xl";
            } else if (binText.includes("Blue")) {
                colorBox.className = "w-20 h-20 rounded-2xl bg-sky-600 shadow-inner flex items-center justify-center text-white text-3xl";
            } else if (binText.includes("Brown")) {
                colorBox.className = "w-20 h-20 rounded-2xl bg-amber-900 shadow-inner flex items-center justify-center text-white text-3xl";
            } else if (binText.includes("Green")) {
                colorBox.className = "w-20 h-20 rounded-2xl bg-emerald-600 shadow-inner flex items-center justify-center text-white text-3xl";
            } else {
                colorBox.className = "w-20 h-20 rounded-2xl bg-slate-700 shadow-inner flex items-center justify-center text-white text-3xl";
            }

            verifyModal.classList.remove("hidden");
        }

        function finalizeLogRecycling() {
            const labelText = document.getElementById("winner-label").textContent;
            const confText = document.getElementById("winner-confidence").textContent;
            const binText = document.getElementById("bin-destination-text").textContent;

            itemsSortedCount++;
            streakCount++;
            
            document.getElementById("eco-points-count").textContent = itemsSortedCount;
            document.getElementById("streak-count").textContent = streakCount;

            updateBadges();

            const timeStr = new Date().toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' });
            
            recyclingHistory.unshift({
                item: labelText,
                confidence: confText,
                bin: binText,
                time: timeStr,
                emoji: document.getElementById("winner-emoji").textContent
            });

            renderHistoryList();
            showToast(`Verified & Logged! "${labelText}" successfully tossed into ${binText}. +1 Eco Point!`, "success");
            playChime();
            speakAnnouncement(`Great job! Item tossed into the ${binText}.`);
        }

        function updateBadges() {
            const unlockCountEl = document.getElementById("badge-unlock-count");
            let unlocked = 0;

            const badge1 = document.getElementById("badge-1");
            const badge2 = document.getElementById("badge-2");
            const badge3 = document.getElementById("badge-3");
            const badge4 = document.getElementById("badge-4");

            if (itemsSortedCount >= 1) {
                badge1.classList.remove("opacity-40");
                badge1.classList.add("bg-emerald-100", "border-emerald-300", "shadow-sm");
                unlocked++;
                enableShowcaseBadge(1);
            }
            if (itemsSortedCount >= 3) {
                badge2.classList.remove("opacity-40");
                badge2.classList.add("bg-teal-100", "border-teal-300", "shadow-sm");
                unlocked++;
                enableShowcaseBadge(2);
            }
            if (itemsSortedCount >= 5) {
                badge3.classList.remove("opacity-40");
                badge3.classList.add("bg-sky-100", "border-sky-300", "shadow-sm");
                unlocked++;
                enableShowcaseBadge(3);
            }
            if (itemsSortedCount >= 10) {
                badge4.classList.remove("opacity-40");
                badge4.classList.add("bg-amber-100", "border-amber-300", "shadow-sm");
                unlocked++;
                enableShowcaseBadge(4);
            }
            unlockCountEl.textContent = `${unlocked} / 4`;
        }

        function enableShowcaseBadge(badgeId) {
            const btn = document.querySelector(`.showcase-badge-btn[data-badge-id="${badgeId}"]`);
            if (btn) {
                btn.classList.remove("opacity-40", "cursor-not-allowed");
                const lockLabel = btn.querySelector("span");
                if (lockLabel) {
                    lockLabel.textContent = "Unlocked";
                    lockLabel.className = "block text-[9px] text-emerald-300 font-bold";
                }
            }
        }

        function renderHistoryList() {
            const emptyEl = document.getElementById("history-empty");
            const listEl = document.getElementById("history-list");
            const clearBtn = document.getElementById("clear-history-btn");

            if (recyclingHistory.length === 0) {
                emptyEl.classList.remove("hidden");
                listEl.classList.add("hidden");
                clearBtn.classList.add("hidden");
                return;
            }

            emptyEl.classList.add("hidden");
            listEl.classList.remove("hidden");
            clearBtn.classList.remove("hidden");

            listEl.innerHTML = "";
            recyclingHistory.forEach((item) => {
                const div = document.createElement("div");
                div.className = "p-3 rounded-2xl bg-emerald-50/60 border border-emerald-100 flex items-center justify-between text-xs";
                div.innerHTML = `
                    <div class="flex items-center space-x-2.5">
                        <span class="text-2xl">${item.emoji}</span>
                        <div>
                            <span class="font-display font-bold text-slate-800 text-sm block">${item.item}</span>
                            <span class="text-emerald-700 font-medium"><i class="fa-solid fa-trash-can mr-1"></i>${item.bin}</span>
                        </div>
                    </div>
                    <div class="text-right">
                        <span class="font-bold text-emerald-600 block">${item.confidence}</span>
                        <span class="text-[10px] text-slate-400">${item.time}</span>
                    </div>
                `;
                listEl.appendChild(div);
            });
        }

        // Quiz Logic
        function loadQuizQuestion() {
            const qObj = quizQuestions[currentQuizIndex];
            document.getElementById("quiz-q-num").textContent = currentQuizIndex + 1;
            document.getElementById("quiz-question").textContent = qObj.q;
            
            const optionsContainer = document.getElementById("quiz-options");
            optionsContainer.innerHTML = "";
            
            qObj.options.forEach((opt, idx) => {
                const btn = document.createElement("button");
                btn.className = "quiz-option-btn p-3 rounded-2xl border border-slate-200 hover:border-teal-500 hover:bg-teal-50/50 text-left text-sm font-semibold text-slate-700 transition-all flex items-center justify-between";
                btn.innerHTML = `<span>${opt}</span><i class="fa-regular fa-circle text-slate-400"></i>`;
                btn.onclick = () => selectQuizAnswer(idx, qObj.correct);
                optionsContainer.appendChild(btn);
            });
            document.getElementById("quiz-feedback").classList.add("hidden");
            document.getElementById("next-quiz-btn").classList.add("hidden");
        }

        function selectQuizAnswer(selectedIdx, correctIdx) {
            const feedbackEl = document.getElementById("quiz-feedback");
            feedbackEl.classList.remove("hidden");
            
            const optionBtns = document.querySelectorAll(".quiz-option-btn");
            optionBtns.forEach((b, i) => {
                b.disabled = true;
                if (i === correctIdx) {
                    b.className = "p-3 rounded-2xl border-2 border-emerald-500 bg-emerald-50 text-emerald-900 text-left text-sm font-bold flex items-center justify-between";
                    b.querySelector("i").className = "fa-solid fa-circle-check text-emerald-600";
                } else if (i === selectedIdx) {
                    b.className = "p-3 rounded-2xl border-2 border-rose-400 bg-rose-50 text-rose-900 text-left text-sm font-semibold flex items-center justify-between";
                    b.querySelector("i").className = "fa-solid fa-circle-xmark text-rose-500";
                }
            });

            if (selectedIdx === correctIdx) {
                feedbackEl.className = "p-3.5 rounded-2xl text-sm font-bold bg-emerald-100 text-emerald-800 text-center";
                feedbackEl.innerHTML = `<i class="fa-solid fa-award mr-1.5"></i> Correct! Excellent sorting knowledge!`;
                quizScore++;
            } else {
                feedbackEl.className = "p-3.5 rounded-2xl text-sm font-bold bg-amber-100 text-amber-800 text-center";
                feedbackEl.innerHTML = `<i class="fa-solid fa-lightbulb mr-1.5"></i> Not quite right! Check the guide for future sorting.`;
            }

            const nextBtn = document.getElementById("next-quiz-btn");
            if (currentQuizIndex < quizQuestions.length - 1) {
                nextBtn.innerHTML = `Next Question <i class="fa-solid fa-arrow-right ml-1"></i>`;
                nextBtn.onclick = () => {
                    currentQuizIndex++;
                    loadQuizQuestion();
                };
            } else {
                nextBtn.innerHTML = `Finish Quiz <i class="fa-solid fa-flag-checkered ml-1"></i>`;
                nextBtn.onclick = () => {
                    document.getElementById("quiz-modal").classList.add("hidden");
                    showToast(`Quiz completed! You scored ${quizScore} / ${quizQuestions.length}.`, "success");
                    currentQuizIndex = 0;
                    quizScore = 0;
                };
            }
            nextBtn.classList.remove("hidden");
        }

        // Event Listeners Initialization
        window.addEventListener("DOMContentLoaded", () => {
            // Initial model load stubs
            renderProgressBarsStubs();

            // Profile Customization Menu Toggle & Logic
            const profileMenuBtn = document.getElementById("profile-menu-btn");
            const profileDropdown = document.getElementById("profile-dropdown-menu");
            const closeProfileMenu = document.getElementById("close-profile-menu");
            const workspaceDimOverlay = document.getElementById("workspace-dim-overlay");
            const customNameInput = document.getElementById("custom-name-input");
            const profileNameDisplay = document.getElementById("profile-name-display");
            const profileAvatarIcon = document.getElementById("profile-avatar-icon");
            const saveProfileBtn = document.getElementById("save-profile-btn");

            let selectedAvatarIcon = "🌿";
            let selectedShowcaseBadge = "🌱";

            profileMenuBtn.addEventListener("click", (e) => {
                e.stopPropagation();
                const isHidden = profileDropdown.classList.contains("hidden");
                if (isHidden) {
                    profileDropdown.classList.remove("hidden");
                    workspaceDimOverlay.classList.remove("hidden");
                } else {
                    profileDropdown.classList.add("hidden");
                    workspaceDimOverlay.classList.add("hidden");
                }
            });

            closeProfileMenu.addEventListener("click", () => {
                profileDropdown.classList.add("hidden");
                workspaceDimOverlay.classList.add("hidden");
            });

            workspaceDimOverlay.addEventListener("click", () => {
                profileDropdown.classList.add("hidden");
                workspaceDimOverlay.classList.add("hidden");
            });

            // Avatar selection buttons
            document.querySelectorAll(".avatar-option").forEach(btn => {
                btn.addEventListener("click", () => {
                    document.querySelectorAll(".avatar-option").forEach(b => b.classList.remove("border-emerald-400", "bg-emerald-800"));
                    btn.classList.add("border-emerald-400", "bg-emerald-800");
                    selectedAvatarIcon = btn.getAttribute("data-icon");
                });
            });

            // Badge selection buttons
            document.querySelectorAll(".showcase-badge-btn").forEach(btn => {
                btn.addEventListener("click", () => {
                    // Check if unlocked
                    if (btn.classList.contains("opacity-40")) {
                        showToast("This badge is locked! Sort more items to unlock it.", "error");
                        return;
                    }
                    document.querySelectorAll(".showcase-badge-btn").forEach(b => b.classList.remove("border-emerald-400", "bg-emerald-800"));
                    btn.classList.add("border-emerald-400", "bg-emerald-800");
                    selectedShowcaseBadge = btn.getAttribute("data-badge");
                });
            });

            saveProfileBtn.addEventListener("click", () => {
                const newName = customNameInput.value.trim() || "Eco Hero";
                profileNameDisplay.textContent = `${newName} ${selectedShowcaseBadge}`;
                profileAvatarIcon.textContent = selectedAvatarIcon;

                profileDropdown.classList.add("hidden");
                workspaceDimOverlay.classList.add("hidden");
                showToast("Profile & avatar updated successfully!", "success");
            });

            // Start Webcam button
            document.getElementById("start-webcam-btn").addEventListener("click", initModelAndWebcam);

            // Snapshot / Log button
            document.getElementById("snapshot-btn").addEventListener("click", logRecyclingAction);

            // Bin Verification Modal Listeners
            document.getElementById("cancel-verify-btn").addEventListener("click", () => {
                document.getElementById("bin-verify-modal").classList.add("hidden");
                showToast("Bin verification cancelled.", "error");
            });

            document.getElementById("confirm-verify-btn").addEventListener("click", () => {
                document.getElementById("bin-verify-modal").classList.add("hidden");
                finalizeLogRecycling();
            });

            // Tab Switchers
            const tabWebcam = document.getElementById("tab-webcam");
            const tabUpload = document.getElementById("tab-upload");
            const webcamView = document.getElementById("webcam-view");
            const uploadView = document.getElementById("upload-view");
            const webcamTools = document.getElementById("webcam-tools");

            tabWebcam.addEventListener("click", () => {
                activeMode = "webcam";
                tabWebcam.className = "flex-1 sm:flex-none px-4 py-2 rounded-xl font-semibold text-sm bg-white text-emerald-700 shadow-sm transition-all flex items-center justify-center space-x-2";
                tabUpload.className = "flex-1 sm:flex-none px-4 py-2 rounded-xl font-semibold text-sm text-slate-600 hover:text-emerald-800 transition-all flex items-center justify-center space-x-2";
                webcamView.classList.remove("hidden");
                uploadView.classList.add("hidden");
                webcamTools.classList.remove("hidden");
            });

            tabUpload.addEventListener("click", () => {
                activeMode = "upload";
                tabUpload.className = "flex-1 sm:flex-none px-4 py-2 rounded-xl font-semibold text-sm bg-white text-emerald-700 shadow-sm transition-all flex items-center justify-center space-x-2";
                tabWebcam.className = "flex-1 sm:flex-none px-4 py-2 rounded-xl font-semibold text-sm text-slate-600 hover:text-emerald-800 transition-all flex items-center justify-center space-x-2";
                uploadView.classList.remove("hidden");
                webcamView.classList.add("hidden");
                webcamTools.classList.add("hidden");

                // Pause webcam if running
                if (isWebcamRunning && webcam) {
                    isWebcamPaused = true;
                }
            });

            // File input listener
            document.getElementById("image-upload-input").addEventListener("change", (e) => {
                if (e.target.files && e.target.files[0]) {
                    handleImageUpload(e.target.files[0]);
                }
            });

            document.getElementById("clear-upload-btn").addEventListener("click", () => {
                document.getElementById("uploaded-image-preview").src = "";
                document.getElementById("uploaded-image-preview").classList.add("hidden");
                document.getElementById("upload-prompt").classList.remove("hidden");
                document.getElementById("clear-upload-btn").classList.add("hidden");
                document.getElementById("image-upload-input").value = "";
                document.getElementById("winner-label").textContent = "Scan an item to recycle...";
                document.getElementById("winner-confidence").textContent = "0%";
                document.getElementById("bin-badge").classList.add("hidden");
                document.getElementById("recyclable-status-badge").classList.add("hidden");
                document.getElementById("handling-example-box").classList.add("hidden");
            });

            // Webcam pause / stop controls
            document.getElementById("pause-webcam-btn").addEventListener("click", () => {
                isWebcamPaused = !isWebcamPaused;
                const btn = document.getElementById("pause-webcam-btn");
                if (isWebcamPaused) {
                    btn.innerHTML = `<i class="fa-solid fa-play"></i><span>Resume</span>`;
                    btn.className = "px-5 py-2.5 rounded-2xl bg-emerald-100 hover:bg-emerald-200 text-emerald-800 font-semibold text-sm transition-colors flex items-center space-x-2";
                } else {
                    btn.innerHTML = `<i class="fa-solid fa-pause"></i><span>Pause</span>`;
                    btn.className = "px-5 py-2.5 rounded-2xl bg-amber-100 hover:bg-amber-200 text-amber-800 font-semibold text-sm transition-colors flex items-center space-x-2";
                }
            });

            document.getElementById("stop-webcam-btn").addEventListener("click", async () => {
                if (webcam) {
                    await webcam.stop();
                }
                isWebcamRunning = false;
                document.getElementById("webcam-container").classList.add("hidden");
                document.getElementById("webcam-placeholder").classList.remove("hidden");
                document.getElementById("webcam-active-controls").classList.add("hidden");
                document.getElementById("live-indicator").classList.add("hidden");
                document.getElementById("waste-detection-overlay").classList.add("hidden");
                document.getElementById("start-webcam-btn").disabled = false;
                document.getElementById("start-webcam-btn").innerHTML = `<i class="fa-solid fa-video mr-2"></i> Enable Camera`;
                showToast("Camera stopped.", "success");
            });

            // Flip camera & Mirror controls
            document.getElementById("flip-cam-btn").addEventListener("click", async () => {
                if (!isWebcamRunning || !webcam) return;
                facingMode = facingMode === "user" ? "environment" : "user";
                try {
                    await webcam.stop();
                    webcam = new tmImage.Webcam(400, 400, isMirrored);
                    await webcam.setup({ facingMode: facingMode });
                    await webcam.play();
                    const container = document.getElementById("webcam-container");
                    container.innerHTML = "";
                    container.appendChild(webcam.canvas);
                    webcam.canvas.style.width = "100%";
                    webcam.canvas.style.height = "100%";
                    webcam.canvas.style.objectFit = "cover";
                    webcam.canvas.style.borderRadius = "20px";
                    webcam.canvas.style.transform = isMirrored ? "scaleX(-1)" : "scaleX(1)";
                    showToast(`Switched to ${facingMode} camera`, "success");
                } catch (e) {
                    showToast("Could not flip camera on this device.", "error");
                }
            });

            document.getElementById("mirror-cam-btn").addEventListener("click", () => {
                isMirrored = !isMirrored;
                if (webcam && webcam.canvas) {
                    webcam.canvas.style.transform = isMirrored ? "scaleX(-1)" : "scaleX(1)";
                }
                showToast(isMirrored ? "Camera mirrored" : "Mirror disabled", "success");
            });

            // Sound Toggle
            document.getElementById("sound-toggle").addEventListener("click", () => {
                soundEnabled = !soundEnabled;
                const icon = document.getElementById("sound-icon");
                if (soundEnabled) {
                    icon.className = "fa-solid fa-volume-high";
                    showToast("Sound & speech feedback enabled", "success");
                } else {
                    icon.className = "fa-solid fa-volume-xmark";
                    showToast("Sound muted", "success");
                }
            });

            // Sensitivity slider
            const slider = document.getElementById("threshold-slider");
            const sliderVal = document.getElementById("threshold-value");
            slider.addEventListener("input", (e) => {
                confidenceThreshold = e.target.value / 100;
                sliderVal.textContent = `${e.target.value}%`;
            });

            // Settings Modal
            const settingsModal = document.getElementById("settings-modal");
            document.getElementById("settings-btn").addEventListener("click", () => { settingsModal.classList.remove("hidden"); });
            document.getElementById("close-modal-btn").addEventListener("click", () => { settingsModal.classList.add("hidden"); });
            document.getElementById("reset-url-btn").addEventListener("click", () => {
                document.getElementById("model-url-input").value = DEFAULT_MODEL_URL;
            });
            document.getElementById("save-url-btn").addEventListener("click", async () => {
                const newUrl = document.getElementById("model-url-input").value.trim();
                if (newUrl) {
                    currentModelURL = newUrl.endsWith('/') ? newUrl : newUrl + '/';
                    settingsModal.classList.add("hidden");
                    showToast("Model URL updated! Reloading AI...", "success");
                    if (isWebcamRunning) {
                        // Restart webcam and model
                        document.getElementById("stop-webcam-btn").click();
                    }
                    try {
                        model = await tmImage.load(currentModelURL + "model.json", currentModelURL + "metadata.json");
                        maxPredictions = model.getTotalClasses();
                        renderProgressBarsStubs();
                        showToast("New Teachable Machine model loaded successfully!", "success");
                    } catch (e) {
                        showToast("Failed to load model from URL. Check link.", "error");
                    }
                }
            });

            // Quiz Modal
            const quizModal = document.getElementById("quiz-modal");
            const openQuiz = () => {
                quizModal.classList.remove("hidden");
                loadQuizQuestion();
            };
            document.getElementById("open-quiz-btn").addEventListener("click", openQuiz);
            document.getElementById("mobile-quiz-btn").addEventListener("click", openQuiz);
            document.getElementById("close-quiz-modal").addEventListener("click", () => { quizModal.classList.add("hidden"); });

            // Clear History
            document.getElementById("clear-history-btn").addEventListener("click", () => {
                recyclingHistory = [];
                renderHistoryList();
                showToast("Recycling log cleared.", "success");
            });

            // Auto-preload model in background so user has instant camera ready
            setTimeout(async () => {
                try {
                    model = await tmImage.load(currentModelURL + "model.json", currentModelURL + "metadata.json");
                    maxPredictions = model.getTotalClasses();
                    renderProgressBarsStubs();
                    document.getElementById("model-status-text").textContent = "AI Model Ready";
                    document.getElementById("model-status").className = "hidden xl:flex items-center space-x-2 px-3 py-1.5 rounded-full bg-emerald-100 text-emerald-800 text-xs font-semibold border border-emerald-200 transition-all";
                } catch (e) {
                    console.debug("Background model preloading note:", e);
                }
            }, 500);
        });
    </script>
</body>
</html>
```