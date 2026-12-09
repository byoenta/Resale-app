# Resale-app
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Resale & Inventory Manager</title>
  <script src="https://tailwindcss.com"></script>
  <style>
    body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    .tab-active { border-bottom: 3px solid #2563eb; color: #2563eb; font-weight: 600; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 min-h-screen pb-16">

  <!-- Top Navigation -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-2">
        <span class="bg-blue-600 text-white font-bold px-2.5 py-1 rounded-lg text-sm">AI</span>
        <h1 class="text-lg font-bold text-slate-900">Resale & SKU Manager</h1>
      </div>

      <div class="flex items-center gap-2 flex-wrap">
        <!-- Currency Switcher -->
        <div class="flex items-center bg-slate-100 rounded-lg p-1 border border-slate-200">
          <button id="btn-cad" onclick="setCurrency('CAD')" class="px-2.5 py-1 text-xs font-semibold rounded-md bg-white shadow-sm text-blue-600">CAD ($)</button>
          <button id="btn-usd" onclick="setCurrency('USD')" class="px-2.5 py-1 text-xs font-semibold rounded-md text-slate-600">USD ($)</button>
        </div>

        <!-- CSV Export -->
        <button onclick="exportCSV()" class="bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-semibold px-3 py-2 rounded-lg shadow-sm transition">
          Export CSV
        </button>

        <!-- Settings Toggle -->
        <button onclick="toggleSettings()" class="bg-slate-800 hover:bg-slate-900 text-white text-xs font-semibold px-3 py-2 rounded-lg transition">
          API Key & Platforms
        </button>
      </div>
    </div>

    <!-- Navigation Tabs -->
    <nav class="max-w-6xl mx-auto px-4 flex gap-6 text-sm text-slate-600 overflow-x-auto">
      <button onclick="switchTab('create')" id="tab-create" class="py-3 tab-active whitespace-nowrap">+ New AI Listing</button>
      <button onclick="switchTab('inventory')" id="tab-inventory" class="py-3 whitespace-nowrap">Inventory & SKUs (<span id="count-total">0</span>)</button>
      <button onclick="switchTab('analytics')" id="tab-analytics" class="py-3 whitespace-nowrap">Monthly Analytics</button>
    </nav>
  </header>

  <!-- Settings Modal / Drawer -->
  <div id="settings-panel" class="hidden bg-slate-900 text-white border-b border-slate-700">
    <div class="max-w-6xl mx-auto px-4 py-5 grid md:grid-cols-2 gap-6">
      <div>
        <h2 class="text-sm font-bold uppercase tracking-wider text-blue-400 mb-2">1. Free Google Gemini API Key</h2>
        <p class="text-xs text-slate-300 mb-2">Stored locally in your browser only. Required for real photo grading and price analysis.</p>
        <div class="flex gap-2">
          <input type="password" id="gemini-key-input" placeholder="Paste AIza... key here" class="w-full px-3 py-2 rounded-lg text-slate-900 text-sm" />
          <button onclick="saveApiKey()" class="bg-blue-600 hover:bg-blue-500 px-4 py-2 rounded-lg text-sm font-semibold">Save</button>
        </div>
        <p id="key-status" class="text-xs text-emerald-400 mt-1.5"></p>
      </div>

      <div>
        <h2 class="text-sm font-bold uppercase tracking-wider text-blue-400 mb-2">2. Manage Selling Platforms</h2>
        <div class="flex gap-2 mb-3">
          <input type="text" id="new-platform-input" placeholder="Add platform (e.g., Mercari, Vinted)" class="w-full px-3 py-2 rounded-lg text-slate-900 text-sm" />
          <button onclick="addPlatform()" class="bg-emerald-600 hover:bg-emerald-500 px-4 py-2 rounded-lg text-sm font-semibold">Add</button>
        </div>
        <div id="platform-tags" class="flex flex-wrap gap-2"></div>
      </div>

      <div class="md:col-span-2 pt-3 border-t border-slate-800 flex flex-wrap justify-between items-center gap-3">
        <span class="text-xs text-slate-400">Next Auto-Assigned SKU: <strong id="next-sku-preview" class="text-white">000001</strong> (Never reused)</span>
        <div class="flex gap-2">
          <button onclick="exportBackupJSON()" class="bg-slate-700 hover:bg-slate-600 px-3 py-1.5 rounded text-xs">Backup Data (JSON)</button>
          <label class="bg-slate-700 hover:bg-slate-600 px-3 py-1.5 rounded text-xs cursor-pointer">
            Restore JSON <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
          </label>
        </div>
      </div>
    </div>
  </div>

  <!-- Main Container -->
  <main class="max-w-6xl mx-auto px-4 mt-6">

    <!-- TAB 1: CREATE / EDIT LISTING -->
    <section id="view-create" class="grid lg:grid-cols-12 gap-6">
      <!-- Left: Photo Upload & Gemini Analysis -->
      <div class="lg:col-span-5 bg-white p-5 rounded-xl border border-slate-200 shadow-sm space-y-4">
        <div class="flex justify-between items-center">
          <h2 class="font-bold text-slate-900">1. Item Photos</h2>
          <span id="form-sku-badge" class="bg-blue-50 text-blue-700 border border-blue-200 text-xs font-mono font-bold px-2.5 py-1 rounded">Next SKU: 000001</span>
        </div>

        <label class="block border-2 border-dashed border-slate-300 hover:border-blue-500 rounded-xl p-6 text-center cursor-pointer transition bg-slate-50">
          <input type="file" id="photo-input" accept="image/*" multiple capture="environment" onchange="handlePhotos(event)" class="hidden" />
          <div class="text-blue-600 font-semibold text-sm">Take Photo or Upload Pictures</div>
          <p class="text-xs text-slate-500 mt-1">Supports camera capture or multiple gallery images</p>
        </label>

        <!-- Photo Previews -->
        <div id="photo-preview-grid" class="grid grid-cols-3 gap-2"></div>

        <button id="btn-analyze" onclick="analyzeWithGemini()" class="w-full bg-blue-600 hover:bg-blue-700 text-white font-semibold py-2.5 px-4 rounded-lg shadow-sm transition flex items-center justify-center gap-2">
          <span>Analyze Photos with Gemini AI</span>
        </button>
        <p id="ai-status" class="text-xs text-center text-slate-500"></p>
      </div>

      <!-- Right: Review, Edit, Pricing & Cross-Posting -->
      <div class="lg:col-span-7 bg-white p-5 rounded-xl border border-slate-200 shadow-sm space-y-4">
        <div class="flex justify-between items-center border-b border-slate-100 pb-3">
          <h2 id="form-heading" class="font-bold text-slate-900">2. Review, Edit & Post Listing</h2>
          <button id="btn-cancel-edit" onclick="resetForm()" class="hidden text-xs text-red-600 hover:underline font-semibold">Cancel Edit (New Item)</button>
        </div>

        <div class="grid sm:grid-cols-2 gap-4">
          <div class="sm:col-span-2">
            <label class="block text-xs font-semibold text-slate-600 mb-1">Listing Title</label>
            <input type="text" id="item-title" placeholder="e.g., Vintage Nike Windbreaker Jacket Size L" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Condition Grade</label>
            <select id="item-condition" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm bg-white">
              <option value="New with Tags (NWT)">New with Tags (NWT)</option>
              <option value="Like New / Mint">Like New / Mint</option>
              <option value="Good - Pre-owned" selected>Good - Pre-owned</option>
              <option value="Fair - Visible Wear">Fair - Visible Wear</option>
              <option value="For Parts / Repair">For Parts / Repair</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-600 mb-1">Brand / Category / Specs</label>
            <input type="text" id="item-specs" placeholder="e.g., 100% Nylon, Blue/White, 90s" class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm" />
          </div>
        </div>

        <!-- AI Pricing Insights Box -->
        <div class="bg-slate-50 border border-slate-200 rounded-lg p-3 grid grid-cols-3 gap-3">
          <div>
            <label class="block text-[11px] font-semibold text-slate-500">Est. Resale Value (<span class="curr-label">CAD</span>)</label>
            <input type="number" step="0.01" id="price-est" placeholder="0.00" class="w-full mt-1 border border-slate-300 rounded px-2 py-1 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-[11px] font-semibold text-slate-500">Recent Sold Comp (<span class="curr-label">CAD</span>)</label>
            <input type="number" step="0.01" id="price-sold-comp" placeholder="0.00" class="w-full mt-1 border border-slate-300 rounded px-2 py-1 text-sm font-semibold" />
          </div>
          <div>
            <label class="block text-[11px] font-bold text-blue-700">Your List Price (<span class="curr-label">CAD</span>)</label>
            <input type="number" step="0.01" id="price-list" placeholder="0.00" class="w-full mt-1 border-2 border-blue-400 rounded px-2 py-1 text-sm font-bold text-blue-900" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-1">Listing Description (Editable)</label>
          <textarea id="item-description" rows="4" placeholder="AI-generated description will appear here..." class="w-full border border-slate-300 rounded-lg px-3 py-2 text-sm"></textarea>
        </div>

        <!-- Platform Checkboxes -->
        <div>
          <label class="block text-xs font-semibold text-slate-600 mb-2">3. Select Platforms to Post / Update</label>
          <div id="platform-checkboxes" class="flex flex-wrap gap-2"></div>
        </div>

