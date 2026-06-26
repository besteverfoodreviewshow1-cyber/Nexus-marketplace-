<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NEXUS // Global B2B Hub</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&family=Space+Grotesk:wght@500;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; background-color: #070a13; }
        .tech-font { font-family: 'Space Grotesk', sans-serif; }
        .page-view { display: none; }
        .page-view.active { display: block; }
    </style>
</head>
<body class="text-slate-100 antialiased min-h-screen pb-24">

    <nav class="border-b border-slate-800/80 bg-[#070a13]/80 backdrop-blur-md sticky top-0 z-50 px-4 py-4">
        <div class="max-w-6xl mx-auto flex justify-between items-center">
            <div class="flex items-center space-x-2" onclick="navigateTo('home')">
                <div class="h-8 w-8 rounded-lg bg-gradient-to-tr from-teal-400 to-indigo-500 flex items-center justify-center font-bold text-slate-950 text-sm tech-font">N</div>
                <span class="tech-font font-bold text-base tracking-wider bg-clip-text text-transparent bg-gradient-to-r from-white to-slate-400 cursor-pointer">NEXUS</span>
            </div>
            <div class="flex space-x-1 sm:space-x-3 text-xs font-semibold uppercase tracking-wider tech-font">
                <button onclick="navigateTo('home')" id="nav-home" class="px-3 py-1.5 rounded-lg text-teal-400 bg-teal-500/10">Home</button>
                <button onclick="navigateTo('shop')" id="nav-shop" class="px-3 py-1.5 rounded-lg text-slate-400 hover:text-white">Buy</button>
                <button onclick="navigateTo('factory')" id="nav-factory" class="px-3 py-1.5 rounded-lg text-slate-400 hover:text-white">Manufacture</button>
                <button onclick="navigateTo('escrow')" id="nav-escrow" class="px-3 py-1.5 rounded-lg text-slate-400 hover:text-white relative">Escrow <span id="badge" class="absolute -top-1 -right-1 bg-teal-500 text-slate-950 text-[9px] h-3.5 w-3.5 rounded-full flex items-center justify-center font-bold">2</span></button>
            </div>
        </div>
    </nav>

    <div class="absolute top-0 left-1/4 w-72 h-72 bg-teal-500/5 rounded-full blur-3xl pointer-events-none"></div>

    <div class="max-w-6xl mx-auto px-4 mt-6">
        
        <div id="page-home" class="page-view active space-y-12 py-6">
            <div class="text-center max-w-2xl mx-auto space-y-4">
                <span class="text-xs font-bold tracking-widest text-teal-400 uppercase bg-teal-400/5 border border-teal-500/20 px-3 py-1 rounded-full tech-font">Next-Gen Industrial Logistics</span>
                <h1 class="text-3xl sm:text-5xl font-bold tracking-tight bg-clip-text text-transparent bg-gradient-to-b from-white via-slate-200 to-slate-500 tech-font leading-tight">
                    Global Trade, Protected by Escrow.
                </h1>
                <p class="text-sm sm:text-base text-slate-400">
                    Buy custom goods ready to ship, request heavy industrial manufacturing, and secure 100% of your funds until delivery clearance.
                </p>
                <div class="pt-4 flex justify-center space-x-4">
                    <button onclick="navigateTo('shop')" class="bg-gradient-to-r from-teal-500 to-emerald-500 text-slate-950 font-bold text-xs uppercase tracking-wider px-6 py-3.5 rounded-xl transition-all shadow-lg shadow-teal-500/10">Explore Marketplace</button>
                    <button onclick="navigateTo('factory')" class="bg-slate-900 border border-slate-800 text-white font-bold text-xs uppercase tracking-wider px-6 py-3.5 rounded-xl transition-all hover:bg-slate-800">Custom Manufacturing</button>
                </div>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 pt-6">
                <div class="bg-slate-900/30 border border-slate-800 p-6 rounded-2xl">
                    <div class="text-teal-400 text-xl font-bold mb-2">01 / Wholesale Buy & Sell</div>
                    <p class="text-xs text-slate-400">Instantly acquire pre-manufactured bulk parts, materials, and industrial equipment directly via certified global sellers.</p>
                </div>
                <div class="bg-slate-900/30 border border-slate-800 p-6 rounded-2xl">
                    <div class="text-indigo-400 text-xl font-bold mb-2">02 / Custom Sourcing</div>
                    <p class="text-xs text-slate-400">Submit engineering parameters, custom blue prints, and target volumes directly to certified fabrication factories.</p>
                </div>
                <div class="bg-slate-900/30 border border-slate-800 p-6 rounded-2xl">
                    <div class="text-amber-400 text-xl font-bold mb-2">03 / Capital Protection</div>
                    <p class="text-xs text-slate-400">Funds are held by automated smart escrow accounts. Payment is completely locked until inspection passes.</p>
                </div>
            </div>
        </div>

        <div id="page-shop" class="page-view space-y-6">
            <div>
                <h2 class="text-xl font-bold tech-font text-white">Wholesale Stock Marketplace</h2>
                <p class="text-xs text-slate-400">Verified inventory items ready for instant escrow deployment.</p>
            </div>
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6" id="shop-grid">
                <div class="bg-slate-900/40 border border-slate-800 rounded-2xl p-5 space-y-4">
                    <div class="h-36 w-full rounded-xl bg-slate-950 flex items-center justify-center font-bold text-slate-700 text-xs">IMAGE // BATCH HARDWARE</div>
                    <div class="space-y-1">
                        <h3 class="text-sm font-bold text-white">M6 Stainless Steel Hex Bolts (10,000 units)</h3>
                        <p class="text-xs text-slate-400">Grade 316 structural fastening industrial inventory.</p>
                    </div>
                    <div class="flex items-center justify-between pt-2">
                        <span class="text-sm font-bold text-teal-400 tech-font">$3,400 USD</span>
                        <button onclick="buyProduct('M6 Stainless Steel Hex Bolts (10,000 units)', 3400)" class="bg-teal-500 hover:bg-teal-400 text-slate-950 text-[10px] font-bold uppercase tracking-wider px-3 py-2 rounded-lg">Buy Via Escrow</button>
                    </div>
                </div>
                <div class="bg-slate-900/40 border border-slate-800 rounded-2xl p-5 space-y-4">
                    <div class="h-36 w-full rounded-xl bg-slate-950 flex items-center justify-center font-bold text-slate-700 text-xs">IMAGE // COMPONENTS</div>
                    <div class="space-y-1">
                        <h3 class="text-sm font-bold text-white">Brushless DC Motors 24V (50 units)</h3>
                        <p class="text-xs text-slate-400">High-torque precision robotic servos.</p>
                    </div>
                    <div class="flex items-center justify-between pt-2">
                        <span class="text-sm font-bold text-teal-400 tech-font">$1,850 USD</span>
                        <button onclick="buyProduct('Brushless DC Motors 24V (50 units)', 1850)" class="bg-teal-500 hover:bg-teal-400 text-slate-950 text-[10px] font-bold uppercase tracking-wider px-3 py-2 rounded-lg">Buy Via Escrow</button>
                    </div>
                </div>
            </div>
        </div>

        <div id="page-factory" class="page-view max-w-xl mx-auto">
            <div class="bg-slate-900/40 border border-slate-800 p-6 rounded-2xl space-y-4">
                <div>
                    <h2 class="text-base font-bold text-white tech-font">Request Factory Custom Fabrication</h2>
                    <p class="text-xs text-slate-400">Submit parameters to receive custom manufacturer contracts.</p>
                </div>
                <form id="factoryForm" class="space-y-4">
                    <div>
                        <label class="block text-[10px] uppercase tracking-widest font-semibold text-slate-400 mb-1 tech-font">Project Specification</label>
                        <input type="text" id="facName" class="w-full text-sm bg-slate-950 border border-slate-800 rounded-xl p-3 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-white placeholder:text-slate-700" placeholder="e.g., CNC Aluminum Housing Prototypes" required>
                    </div>
                    <div>
                        <label class="block text-[10px] uppercase tracking-widest font-semibold text-slate-400 mb-1 tech-font">Target Cost Target ($ USD)</label>
                        <input type="number" id="facAmount" class="w-full text-sm bg-slate-950 border border-slate-800 rounded-xl p-3 focus:outline-hidden focus:ring-2 focus:ring-teal-500 text-white placeholder:text-slate-700" placeholder="e.g., 15000" required>
                    </div>
                    <button type="submit" class="w-full bg-gradient-to-r from-teal-500 to-indigo-600 text-slate-950 font-bold text-xs uppercase tracking-wider py-3.5 rounded-xl shadow-md">Deploy Factory Spec Sheet</button>
                </form>
            </div>
        </div>

        <div id="page-escrow" class="page-view space-y-6">
            <div class="flex items-center justify-between border-b border-slate-800 pb-3">
                <div>
                    <h2 class="text-xl font-bold tech-font text-white">Escrow Financial Ledger</h2>
                    <p class="text-xs text-slate-400">Track and manage financial pipelines from lock-in to settlement.</p>
                </div>
                <button onclick="clearSystem()" class="text-xs text-slate-500 hover:text-red-400">Reset Ledger</button>
            </div>
            <div id="escrowList" class="space-y-4">
                </div>
        </div>

    </div>

    <script>
    # Nexus-marketplace-
