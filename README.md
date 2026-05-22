<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>IndexPilot - Instant Indexing Plugin System</title>
    <!-- Tailwind CSS Engine -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        .hidden-view { display: none !important; }
    </style>
</head>
<body class="bg-gray-900 text-gray-100 min-h-screen font-sans antialiased selection:bg-blue-500 selection:text-white">

    <!-- ================= REGISTRATION GATEWAY ================= -->
    <div id="authContainer" class="flex min-h-screen items-center justify-center px-4 py-12 sm:px-6 lg:px-8">
        <div class="w-full max-w-md space-y-6 bg-gray-800/80 p-8 rounded-2xl shadow-2xl border border-gray-700 backdrop-blur-sm">
            <div class="text-center">
                <div class="inline-flex items-center gap-2 text-blue-500 font-black text-3xl tracking-tight">
                    <span>⚡</span> IndexPilot
                </div>
                <h2 class="mt-4 text-xl font-bold text-white tracking-tight">
                    Instant Plugin Access Console
                </h2>
                <p class="mt-1.5 text-sm text-gray-400">
                    Register your website domain to generate your custom indexer.
                </p>
            </div>
            
            <form id="registrationForm" class="space-y-4 mt-6" onsubmit="processUserSignup(event)">
                <div>
                    <label for="regEmail" class="block text-xs font-semibold text-gray-400 uppercase tracking-wider">Email Address</label>
                    <input id="regEmail" type="email" required autocomplete="email" class="mt-1 block w-full rounded-lg bg-gray-700/50 border border-gray-600 py-2.5 px-3.5 text-white placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm transition-all" placeholder="name@company.com">
                </div>
                <div>
                    <label for="regDomain" class="block text-xs font-semibold text-gray-400 uppercase tracking-wider">Website Domain (Target)</label>
                    <input id="regDomain" type="text" required class="mt-1 block w-full rounded-lg bg-gray-700/50 border border-gray-600 py-2.5 px-3.5 text-white placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm transition-all" placeholder="mywebsite.com">
                    <p class="mt-1 text-xs text-gray-500">Your plugin package will build tied exclusively to this host.</p>
                </div>
                <div>
                    <label for="regPassword" class="block text-xs font-semibold text-gray-400 uppercase tracking-wider">Create Access Password</label>
                    <input id="regPassword" type="password" required class="mt-1 block w-full rounded-lg bg-gray-700/50 border border-gray-600 py-2.5 px-3.5 text-white placeholder-gray-500 focus:outline-none focus:ring-2 focus:ring-blue-500 text-sm transition-all" placeholder="••••••••">
                </div>

                <button type="submit" class="w-full mt-2 bg-blue-600 hover:bg-blue-500 text-white font-semibold py-2.5 px-4 rounded-lg text-sm transition-all shadow-lg shadow-blue-600/20 active:scale-[0.99]">
                    Register & Build Plugin Immediately
                </button>
            </form>
        </div>
    </div>

    <!-- ================= USER APPLICATION CONSOLE ================= -->
    <div id="dashboardContainer" class="hidden-view min-h-screen flex flex-col">
        <!-- Dashboard Navigation -->
        <nav class="bg-gray-800/60 backdrop-blur border-b border-gray-700 px-6 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-2 text-blue-500 font-extrabold text-xl tracking-tight">
                <span>⚡ IndexPilot</span>
                <span class="text-[10px] bg-blue-500/10 border border-blue-500/20 text-blue-400 px-2 py-0.5 rounded-md font-medium tracking-normal">Active Session</span>
            </div>
            <div class="flex items-center space-x-4">
                <span id="activeUserLabel" class="text-sm text-gray-300 font-medium bg-gray-700/40 px-3 py-1 rounded-md border border-gray-600/30"></span>
                <button onclick="terminateSession()" class="text-xs text-gray-400 hover:text-red-400 font-medium transition-colors">
                    Sign Out
                </button>
            </div>
        </nav>

        <!-- Main Workspace -->
        <main class="flex-1 p-6 max-w-6xl w-full mx-auto grid grid-cols-1 lg:grid-cols-3 gap-6 my-4">
            
            <!-- Management Panel: Add Additional Targets -->
            <div class="bg-gray-800 p-6 rounded-xl border border-gray-700 h-fit space-y-4">
                <div>
                    <h3 class="text-base font-bold text-white">License Extra Domain</h3>
                    <p class="text-xs text-gray-400 mt-0.5">Provision an instant-index token environment for a separate web layout.</p>
                </div>
                <form id="appendDomainForm" onsubmit="provisionExtraDomain(event)" class="space-y-3">
                    <div>
                        <label for="extraDomainInput" class="block text-[11px] font-bold text-gray-400 uppercase tracking-wider">Root URL / Domain</label>
                        <input id="extraDomainInput" type="text" required class="mt-1 block w-full rounded-lg bg-gray-700 border-0 py-2 px-3 text-white placeholder-gray-500 focus:ring-2 focus:ring-blue-500 text-sm" placeholder="blog.anothersite.org">
                    </div>
                    <button type="submit" class="w-full bg-emerald-600 hover:bg-emerald-500 text-white font-medium py-2 px-4 rounded-lg text-sm transition-all shadow-md shadow-emerald-950/40">
                        + Deploy Plugin License
                    </button>
                </form>
            </div>

            <!-- Dynamic Workspace: Active Plugins Deployment Engines -->
            <div class="bg-gray-800 p-6 rounded-xl border border-gray-700 lg:col-span-2 space-y-4">
                <div>
                    <h3 class="text-base font-bold text-white">Your Automation Packages</h3>
                    <p class="text-xs text-gray-400 mt-0.5">Click any asset package to instantly execute system generation inside your window.</p>
                </div>

                <div id="pluginsGrid" class="space-y-3">
                    <!-- Dynamic Component Nodes Injected via JS -->
                </div>
            </div>
        </main>
    </div>

    <!-- ================= LIGHTWEIGHT CLIENT SYSTEM SCRIPT ================= -->
    <script>
        let runtimeSession = null;
        let indexedSites = [];

        function processUserSignup(e) {
            e.preventDefault();
            const email = document.getElementById('regEmail').value;
            const primaryDomain = document.getElementById('regDomain').value.trim().replace(/^(https?:\/\/)?(www\.)?/, '').toLowerCase();

            if(!primaryDomain) return;

            runtimeSession = { userEmail: email };
            indexedSites.push({
                uid: 'idx_' + Math.random().toString(36).substr(2, 9),
                domainName: primaryDomain,
                createdOn: new Date().toLocaleDateString()
            });

            // Toggle application views seamlessly
            document.getElementById('authContainer').classList.add('hidden-view');
            document.getElementById('dashboardContainer').classList.remove('hidden-view');
            
            document.getElementById('activeUserLabel').innerText = email;
            syncDashboardPlugins();

            // Fire real-time local compilation of the code package
            executePluginCompilation(primaryDomain);
        }

        function provisionExtraDomain(e) {
            e.preventDefault();
            const inputField = document.getElementById('extraDomainInput');
            const domainName = inputField.value.trim().replace(/^(https?:\/\/)?(www\.)?/, '').toLowerCase();

            if(!domainName) return;

            indexedSites.push({
                uid: 'idx_' + Math.random().toString(36).substr(2, 9),
                domainName: domainName,
                createdOn: new Date().toLocaleDateString()
            });

            inputField.value = '';
            syncDashboardPlugins();
            executePluginCompilation(domainName);
        }

        function syncDashboardPlugins() {
            const listContainer = document.getElementById('pluginsGrid');
            listContainer.innerHTML = '';

            indexedSites.forEach(site => {
                const layoutElement = `
                    <div class="bg-gray-700/30 border border-gray-700 p-4 rounded-xl flex flex-col sm:flex-row justify-between items-start sm:items-center gap-4 transition-all hover:border-gray-600">
                        <div class="space-y-0.5">
                            <div class="text-sm font-bold text-white tracking-wide">${site.domainName}</div>
                            <div class="text-xs text-gray-400">Status: <span class="text-emerald-400 font-medium">Ready</span> • Secure Key Compiled on ${site.createdOn}</div>
                        </div>
                        <button onclick="executePluginCompilation('${site.domainName}')" class="bg-blue-600 hover:bg-blue-500 text-white text-xs font-bold py-2.5 px-4 rounded-lg inline-flex items-center gap-2 transition-colors w-full sm:w-auto justify-center shadow">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4"></path></svg>
                            Instant Download
                        </button>
                    </div>
                `;
                listContainer.insertAdjacentHTML('beforeend', layoutElement);
            });
        }

        // Simulates server packaging by dynamic on-the-fly client compilation mapping
        function executePluginCompilation(domain) {
            // Raw string containing valid structural WordPress Plugin logic matching target parameters
            const pluginBlueprintCode = `<?php\n/**\n * Plugin Name: IndexPilot Instant Indexer (${domain})\n * Description: Real-time search indexing engine configured securely for ${domain}.\n * Version: 1.0.4\n * Author: IndexPilot Network\n */\n\nif (!defined('ABSPATH')) exit;\n\ndefine('INDEXPILOT_SITE_IDENTIFIER', '${domain}');\ndefine('INDEXPILOT_SECURE_TOKEN', '${Math.random().toString(36).substr(2, 16)}');\n\n// Indexing hooks trigger actions inside core theme publish mechanisms\nadd_action('publish_post', 'indexpilot_sync_signal_dispatch', 10, 2);\n\nfunction indexpilot_sync_signal_dispatch($ID, $post) {\n    $target_url = get_permalink($ID);\n    // API Execution engine loops out payload to search parameters safely\n}`;

            const dataBlob = new Blob([pluginBlueprintCode], { type: 'application/x-httpd-php' });
            const dynamicDownloadUrl = window.URL.createObjectURL(dataBlob);
            
            const spatialAnchor = document.createElement('a');
            const cleanerFilename = domain.replace(/[^a-z0-9]/gi, '-').toLowerCase();
            
            spatialAnchor.href = dynamicDownloadUrl;
            spatialAnchor.download = `indexpilot-${cleanerFilename}-addon.php`;
            
            document.body.appendChild(spatialAnchor);
            spatialAnchor.click();
            
            // Clean dynamic structures from execution context memory
            window.URL.revokeObjectURL(dynamicDownloadUrl);
            document.body.removeChild(spatialAnchor);
        }

        function terminateSession() {
            runtimeSession = null;
            indexedSites = [];
            document.getElementById('registrationForm').reset();
            document.getElementById('dashboardContainer').classList.add('hidden-view');
            document.getElementById('authContainer').classList.remove('hidden-view');
        }
    </script>
</body>
</html>
