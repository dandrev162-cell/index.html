<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DIGITAL FISH MARKET MANAGEMENT SYSTEM (Direct QR + Cloud Sync)</title>
<style>
  * { box-sizing: border-box; }
  body {
    font-family: system-ui, -apple-system, Arial, sans-serif;
    background: #0f172a;
    color: #f8fafc;
    max-width: 1200px;
    margin: 0 auto;
    padding: 20px;
  }
  h1 { margin: 0; font-size: 24px; }
  h2 { margin: 0 0 10px; font-size: 15px; color: #7dd3fc; text-transform: uppercase; letter-spacing: 0.5px; }
  h3 { margin: 14px 0 8px; font-size: 13px; color: #cbd5e1; text-transform: uppercase; letter-spacing: 0.4px; }

  .topbar {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    margin-bottom: 18px;
  }
  .pill {
    background: #1e293b;
    border: 1px solid #475569;
    padding: 6px 12px;
    border-radius: 999px;
    font-size: 13px;
    color: #cbd5e1;
  }
  .pill-sync-ok { border-color: #22c55e; color: #86efac; }
  .pill-sync-warn { border-color: #f59e0b; color: #fde68a; }
  .pill-sync-err { border-color: #ef4444; color: #fca5a5; }

  .card {
    background: #1e293b;
    border: 1px solid #334155;
    border-radius: 8px;
    padding: 16px;
    margin-bottom: 16px;
  }
  .login-card {
    max-width: 420px;
    margin: 60px auto;
  }
  .row {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
  }
  input, select, button {
    padding: 8px 10px;
    border-radius: 6px;
    border: 1px solid #475569;
    font-size: 14px;
  }
  input, select {
    background: #0f172a;
    color: #f8fafc;
    flex: 1;
    min-width: 130px;
  }
  input::placeholder { color: #94a3b8; }

  button {
    background: #22c55e;
    color: #052e16;
    border: none;
    font-weight: 700;
    cursor: pointer;
    white-space: nowrap;
  }
  button:hover { background: #16a34a; color: #fff; }

  .btn-secondary {
    background: #3b82f6;
    color: #fff;
  }
  .btn-secondary:hover { background: #2563eb; }

  .btn-warn {
    background: #f59e0b;
    color: #1e1b04;
  }
  .btn-warn:hover { background: #d97706; color: #fff; }

  .btn-del {
    background: #ef4444;
    color: #fff;
    padding: 4px 8px;
    font-size: 12px;
  }
  .btn-del:hover { background: #dc2626; }

  .tags {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 10px;
  }
  .tag {
    background: #0f172a;
    border: 1px solid #334155;
    padding: 5px 8px;
    border-radius: 5px;
    font-size: 13px;
    display: inline-flex;
    align-items: center;
    gap: 6px;
  }

  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
  }
  th, td {
    border: 1px solid #334155;
    padding: 8px;
    text-align: center;
  }
  th { background: #0f172a; color: #cbd5e1; }
  tfoot td {
    background: #0f172a;
    font-weight: 700;
    color: #86efac;
  }
  tbody tr:hover { background: #33415566; cursor: pointer; }
  td[contenteditable="true"] { background: #020617; cursor: text; }
  td[contenteditable="true"]:focus { outline: 2px solid #22c55e; }

  .receipt-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 16px;
  }
  .receipt {
    background: #ffffff;
    color: #0f172a;
    padding: 14px;
    border-radius: 6px;
    line-height: 1.65;
    min-height: 180px;
    margin-bottom: 10px;
  }
  .muted { color: #94a3b8; font-size: 13px; }
  .error-text { color: #fca5a5; font-size: 13px; margin-top: 8px; }
  .badge {
    display: inline-block;
    padding: 2px 7px;
    border-radius: 4px;
    font-size: 12px;
    font-weight: 700;
  }
  .badge-paid { background: #14532d; color: #86efac; }
  .badge-debt { background: #7f1d1d; color: #fca5a5; }

  .collapsible {
    width: 100%;
    text-align: left;
    background: #0f172a;
    color: #7dd3fc;
    border: 1px solid #334155;
    padding: 10px 12px;
    font-size: 14px;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }
  .collapsible:hover { background: #162033; color: #bae6fd; }
  .collapse-body {
    display: none;
    margin-top: 12px;
    overflow-x: auto;
  }
  .collapse-body.open { display: block; }
  .hidden { display: none !important; }

  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(2, 6, 23, 0.78);
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
    z-index: 50;
  }
  .modal-card {
    background: #1e293b;
    border: 1px solid #475569;
    border-radius: 10px;
    padding: 20px;
    width: 100%;
    max-width: 440px;
    text-align: center;
  }
  .qr-box {
    background: #ffffff;
    padding: 12px;
    border-radius: 8px;
    display: inline-block;
    margin: 12px 0;
  }
  .qr-box img {
    display: block;
    width: 220px;
    height: 220px;
  }
</style>
</head>
<body>

<!-- LOGIN SCREEN -->
<div id="loginView" class="card login-card">
  <h2 style="margin-bottom:14px;">🔐 Fish Port Login</h2>
  <form onsubmit="handleLogin(event)">
    <div class="row" style="margin-bottom:10px;">
      <select id="loginRole" onchange="toggleEmployeeLoginSelect()">
        <option value="employee">Employee (Encode Data Only)</option>
        <option value="owner">Owner (Full Access + Spreadsheet Report)</option>
      </select>
    </div>
    <div id="employeeLoginRow" class="row" style="margin-bottom:10px;">
      <select id="loginEmployeeSelect" aria-label="Select Employee Account"></select>
    </div>
    <div class="row" style="margin-bottom:10px;">
      <input id="loginPin" type="password" placeholder="Enter PIN" required autocomplete="current-password">
      <button type="submit">Log In</button>
    </div>
  </form>
  <div id="loginError" class="error-text"></div>
</div>

<!-- QR MODAL -->
<div id="qrModal" class="modal-backdrop hidden" onclick="if(event.target===this)closeQrModal()">
  <div class="modal-card">
    <h2 style="margin-bottom:8px;">📱 Direct-Entry Ledger QR</h2>
    <p class="muted" style="margin:0 0 10px;">Scanning this QR code opens the ledger directly without asking for a PIN.</p>
    <div class="row" style="margin-bottom:8px;">
      <input id="qrUrlInput" type="text" placeholder="https://dandrev162-cell.github.io/index.html/" oninput="updateQrPreview()">
      <select id="qrDirectRole" onchange="toggleQrEmployeeSelect();updateQrPreview();" style="max-width:145px;">
        <option value="employee">Direct: Employee</option>
        <option value="owner">Direct: Owner</option>
      </select>
    </div>
    <div id="qrEmployeeRow" class="row" style="margin-bottom:8px;">
      <select id="qrEmployeeSelect" onchange="updateQrPreview()" aria-label="Select Employee for Direct QR"></select>
    </div>
    <div class="row" style="margin-bottom:8px;">
      <button type="button" class="btn-secondary" onclick="useCurrentPageUrl()">Use Current URL</button>
      <button type="button" class="btn-secondary" onclick="copyQrUrl()">Copy Direct Link</button>
    </div>
    <div class="qr-box">
      <img id="qrImage" alt="Direct Ledger QR Code">
    </div>
    <div id="qrWarning" class="muted" style="margin-bottom:12px;"></div>
    <div class="row" style="justify-content:center;">
      <button type="button" class="btn-warn" onclick="closeQrModal()">Close</button>
    </div>
  </div>
</div>

<!-- MAIN APP -->
<div id="appView" class="hidden">
  <div class="topbar">
    <h1>🐟 Digital Fish Market Management System</h1>
    <div class="row">
      <span id="syncStatusBadge" class="pill pill-sync-warn">Local Only</span>
      <button type="button" id="liveMonitorBtn" class="btn-secondary" onclick="toggleLiveMonitor()">📡 Live: ON</button>
      <button type="button" class="btn-secondary" onclick="manualSync()">🔄 Sync Now</button>
      <button type="button" onclick="openQrModal()">📱 Direct QR</button>
      <span id="activeRoleBadge" class="pill"></span>
      <button type="button" class="btn-warn" onclick="logout()">Log Out</button>
    </div>
  </div>

  <!-- 1. ARRIVING CATCH -->
  <div class="card">
    <h2>1. Log Arriving Fish Catch</h2>
    <div class="row">
      <input id="ownerInput" list="sellerSuggestions" placeholder="Seller / Boat owner name">
      <datalist id="sellerSuggestions"></datalist>
      <input id="fishInput" placeholder="Fish type (e.g. Bangus)">
      <input id="boxesInput" type="number" min="1" placeholder="Boxes">
      <input id="basePriceInput" type="number" min="0.01" step="0.01" placeholder="Ref. price / box (optional)">
      <button type="button" onclick="addCatch()">+ Add Catch</button>
      <button type="button" class="btn-warn" onclick="clearAllCatches()">Clear All</button>
    </div>
    <div id="catchList" class="tags"></div>
  </div>

  <!-- 2. RECORD SALE -->
  <div class="card">
    <h2>2. Record Sale at Port</h2>
    <div class="row">
      <select id="catchSelect" onchange="syncCatchDefaults()"></select>
      <input id="buyerInput" list="buyerSuggestions" placeholder="Buyer name">
      <datalist id="buyerSuggestions"></datalist>
      <input id="saleBoxesInput" type="number" min="1" placeholder="Boxes sold">
      <input id="salePriceInput" type="number" min="0.01" step="0.01" placeholder="Sale price / box">
      <input id="salePaidInput" type="number" min="0" step="0.01" placeholder="Paid now (0 if credit)">
      <input id="commRateInput" type="number" min="0" max="100" step="0.1" value="5" title="Commission %" style="max-width:95px;" placeholder="Comm %">
      <button type="button" onclick="recordSale()">Record Sale & Save Receipt</button>
    </div>
  </div>

  <!-- 3. SALES LEDGER -->
  <div class="card" style="overflow-x:auto;">
    <h2>3. Active Sales Ledger <span class="muted">(Click cells to edit • Click row to open receipt)</span></h2>
    <table>
      <thead>
        <tr>
          <th>Receipt #</th>
          <th>Sold By</th>
          <th>Seller / Owner</th>
          <th>Fish</th>
          <th>Buyer</th>
          <th>Boxes</th>
          <th>Price / Box</th>
          <th>Total</th>
          <th>Paid</th>
          <th>Balance</th>
          <th>Comm.</th>
          <th>Seller Net</th>
          <th>Stock Left</th>
          <th></th>
        </tr>
      </thead>
      <tbody id="ledgerBody"></tbody>
    </table>
  </div>

  <!-- 4. RECEIPT PREVIEW -->
  <div class="card">
    <h2>4. Receipt Viewer & Print</h2>
    <div class="receipt-grid">
      <div>
        <div id="buyerReceiptBox" class="receipt"><span style="color:#64748b;">Select a sale or receipt below to view Buyer Receipt.</span></div>
        <button type="button" onclick="printReceipt('buyer')">🖨 Print Buyer Receipt</button>
      </div>
      <div>
        <div id="ownerReceiptBox" class="receipt"><span style="color:#64748b;">Select a sale or receipt below to view Seller Receipt.</span></div>
        <button type="button" onclick="printReceipt('owner')">🖨 Print Seller Receipt</button>
      </div>
    </div>
  </div>

  <!-- 5. COLLAPSIBLE SELLER DATABASE -->
  <div class="card">
    <button type="button" class="collapsible" onclick="toggleSection('sellerDbBodyWrap', 'sellerArrow')">
      <span>5. Seller Database</span>
      <span id="sellerArrow">▸</span>
    </button>
    <div id="sellerDbBodyWrap" class="collapse-body">
      <div class="row" style="margin-bottom:10px;">
        <input id="newSellerNameInput" placeholder="New seller / owner name">
        <input id="newSellerBoatInput" placeholder="Boat name / phone (optional)">
        <input id="newSellerCommInput" type="number" min="0" max="100" step="0.1" value="5" style="max-width:120px;" placeholder="Default Comm %">
        <button type="button" onclick="addSellerRecord()">+ Save Seller</button>
      </div>
      <div class="row" style="margin-bottom:10px;">
        <input id="sellerSearchInput" placeholder="Search sellers by name or boat/contact..." oninput="renderSellerDB()">
        <button type="button" class="btn-secondary" onclick="exportSellersJSON()">⬇ Export Sellers</button>
        <button type="button" id="eraseSellerBtn" class="btn-warn" onclick="eraseSellerDB()">Erase Seller DB</button>
      </div>
      <table>
        <thead>
          <tr>
            <th>Seller ID</th>
            <th>Seller / Owner Name</th>
            <th>Boat / Contact</th>
            <th>Default Comm %</th>
            <th>Active Stock (Boxes)</th>
            <th>Boxes Sold</th>
            <th>Gross Sales</th>
            <th>Total Comm.</th>
            <th>Total Seller Net</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody id="sellerDbBody"></tbody>
      </table>
    </div>
  </div>

  <!-- 6. COLLAPSIBLE RECEIPT DATABASE -->
  <div class="card">
    <button type="button" class="collapsible" onclick="toggleSection('receiptDbBodyWrap', 'receiptArrow')">
      <span>6. Receipt Database</span>
      <span id="receiptArrow">▸</span>
    </button>
    <div id="receiptDbBodyWrap" class="collapse-body">
      <div class="row" style="margin-bottom:10px;">
        <input id="receiptSearchInput" placeholder="Search by Receipt #, Salesman, Seller, Buyer, or Fish..." oninput="renderReceiptDB()">
        <select id="receiptFilterSelect" onchange="renderReceiptDB()" style="max-width:170px;">
          <option value="all">All Receipts</option>
          <option value="unpaid">With Balance (Debt)</option>
          <option value="paid">Fully Paid</option>
        </select>
        <button type="button" class="btn-secondary" onclick="exportReceiptsJSON()">⬇ Export Receipts</button>
        <button type="button" id="eraseReceiptBtn" class="btn-warn" onclick="eraseReceiptDB()">Erase Receipt DB</button>
      </div>
      <table>
        <thead>
          <tr>
            <th>Receipt #</th>
            <th>Date & Time</th>
            <th>Sold By</th>
            <th>Seller / Owner</th>
            <th>Buyer</th>
            <th>Fish</th>
            <th>Boxes</th>
            <th>Price</th>
            <th>Total</th>
            <th>Paid</th>
            <th>Balance</th>
            <th>Status</th>
            <th>Actions</th>
          </tr>
        </thead>
        <tbody id="receiptDbBody"></tbody>
      </table>
    </div>
  </div>

  <!-- 7. OWNER-ONLY SPREADSHEET REPORT & SECURITY SETTINGS -->
  <div id="ownerOnlyPanel" class="hidden">
    <div class="card" style="overflow-x:auto;">
      <div class="row" style="justify-content:space-between;margin-bottom:10px;">
        <h2 style="margin:0;">7. Owner Live Spreadsheet Report <span class="muted">(Owner Only)</span></h2>
        <div class="row" style="margin:0;">
          <select id="reportSalesmanFilter" onchange="renderSpreadsheetReport()" style="max-width:190px;">
            <option value="all">All Salesmen</option>
          </select>
          <input id="reportDateInput" type="date" onchange="renderSpreadsheetReport()" style="max-width:170px;">
          <button type="button" class="btn-warn" onclick="clearReportFilters()">Reset Filters</button>
          <button type="button" class="btn-secondary" onclick="exportSpreadsheetCSV()">📊 Download CSV Spreadsheet</button>
        </div>
      </div>
      <table>
        <thead>
          <tr>
            <th>Receipt #</th>
            <th>Date</th>
            <th>Sold By</th>
            <th>Seller</th>
            <th>Buyer</th>
            <th>Fish</th>
            <th>Boxes</th>
            <th>Price / Box</th>
            <th>Gross Total</th>
            <th>Paid</th>
            <th>Balance</th>
            <th>Comm %</th>
            <th>Commission</th>
            <th>Seller Net</th>
          </tr>
        </thead>
        <tbody id="spreadsheetBody"></tbody>
        <tfoot id="spreadsheetFoot"></tfoot>
      </table>
    </div>

    <div class="card">
      <h2>8. Owner Security, Multi-Employee PINs & Settings <span class="muted">(Owner Only)</span></h2>

      <h3>Owner PIN</h3>
      <div class="row">
        <input id="newOwnerPinInput" type="password" placeholder="New Owner PIN (min 4 chars)">
        <button type="button" onclick="updateOwnerPin()">Save Owner PIN</button>
      </div>

      <h3>Add or Update Employee / Salesman PIN</h3>
      <div class="row" style="margin-bottom:10px;">
        <select id="manageEmployeeSelect" onchange="fillEmployeeEditFields()" style="max-width:220px;">
          <option value="">+ New Employee / Salesman</option>
        </select>
        <input id="empNameInput" type="text" placeholder="Salesman / Employee name (e.g. Carlo)">
        <input id="empPinInput" type="password" placeholder="Employee PIN (min 4 chars)">
        <button type="button" onclick="saveEmployeeAccount()">Save Employee PIN</button>
      </div>

      <div style="overflow-x:auto;">
        <table>
          <thead>
            <tr>
              <th>Employee ID</th>
              <th>Name / Label</th>
              <th>PIN Status</th>
              <th>Actions</th>
            </tr>
          </thead>
          <tbody id="employeeAccountsBody"></tbody>
        </table>
      </div>

      <div id="pinStatusMsg" class="muted" style="margin-top:8px;"></div>
    </div>
  </div>
</div>

<script>
const JSONBIN_BIN_ID = "6b11864675de94618d40a9e4";
const JSONBIN_API_KEY = "$2a$10$9e0k5EszoTs0.RY0wgw2deTLEPN.fQBs4S97LiHkXZGkoyAilbtsm";
const JSONBIN_BASE_URL = `https://api.jsonbin.io/v3/b/${JSONBIN_BIN_ID}`;

const STORAGE_KEY = "fishPortBroker_v15";
const SESSION_KEY = "fishPortBroker_session_v15";
const QR_URL_KEY = "fishPortBroker_qrUrl_v15";
const EMPTY_RECEIPT_MSG = `<span style="color:#64748b;">Select a sale or receipt below to view receipt.</span>`;
const LIVE_POLL_MS = 10000;

let state = {
  sellers: [],
  catches: [],
  transactions: [],
  employees: [],
  nextId: 1,
  nextSellerSeq: 1,
  nextReceiptSeq: 1,
  nextEmployeeSeq: 1,
  lastUpdated: 0,
  auth: {
    ownerHash: null,
    employeeHash: null
  }
};

let currentRole = null;
let currentEmployeeId = null;
let selectedReceiptNo = null;
let syncTimer = null;
let livePollTimer = null;
let liveMonitorEnabled = true;
let isSyncing = false;

function escHtml(str) {
  return String(str ?? "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#39;");
}

function escJs(str) {
  return String(str ?? "")
    .replace(/\\/g, "\\\\")
    .replace(/'/g, "\\'")
    .replace(/\n/g, " ");
}

try {
  const raw = localStorage.getItem(STORAGE_KEY);
  if (raw) {
    const parsed = JSON.parse(raw);
    if (parsed && typeof parsed === "object") {
      state = {
        ...state,
        ...parsed,
        sellers: Array.isArray(parsed.sellers) ? parsed.sellers : [],
        catches: Array.isArray(parsed.catches) ? parsed.catches : [],
        transactions: Array.isArray(parsed.transactions) ? parsed.transactions : [],
        employees: Array.isArray(parsed.employees) ? parsed.employees : [],
        auth: { ...state.auth, ...(parsed.auth || {}) }
      };
    }
  }
  const savedSession = sessionStorage.getItem(SESSION_KEY);
  if (savedSession) {
    try {
      const sessObj = JSON.parse(savedSession);
      currentRole = sessObj.role || null;
      currentEmployeeId = sessObj.employeeId || null;
    } catch (_) {
      currentRole = savedSession;
    }
  }
} catch (e) {}

function persistSession() {
  try {
    if (!currentRole) {
      sessionStorage.removeItem(SESSION_KEY);
    } else {
      sessionStorage.setItem(SESSION_KEY, JSON.stringify({
        role: currentRole,
        employeeId: currentEmployeeId
      }));
    }
  } catch (e) {}
}

function getEmployeeById(empId) {
  return state.employees.find(emp => emp.id === empId) || null;
}

function getEmployeeDisplayLabel(emp) {
  if (!emp) return "Employee";
  return emp.name ? `${emp.name} (${emp.code})` : emp.code;
}

function checkQuickQrLogin() {
  try {
    const params = new URLSearchParams(window.location.search);
    const quick = (params.get("quick") || "").toLowerCase();
    const empParam = (params.get("emp") || "").trim();
    if (quick === "owner") {
      currentRole = "owner";
      currentEmployeeId = null;
      persistSession();
    } else if (quick === "employee") {
      currentRole = "employee";
      if (empParam) {
        const matched = state.employees.find(
          e => e.code.toLowerCase() === empParam.toLowerCase() || e.id === empParam
        );
        currentEmployeeId = matched ? matched.id : null;
      } else {
        currentEmployeeId = null;
      }
      persistSession();
    }
  } catch (e) {}
}

const hasCloudUrl = () => Boolean(
  JSONBIN_BIN_ID &&
  JSONBIN_API_KEY &&
  !JSONBIN_API_KEY.includes("PASTE_YOUR_JSONBIN_API_KEY_HERE")
);

function cloudHeaders(includeJsonContentType = false) {
  const headers = {
    "X-Master-Key": JSONBIN_API_KEY
  };
  if (includeJsonContentType) {
    headers["Content-Type"] = "application/json";
  }
  return headers;
}

function setSyncStatus(text, tone = "warn") {
  const el = document.getElementById("syncStatusBadge");
  if (!el) return;
  el.textContent = text;
  el.className = `pill pill-sync-${tone}`;
}

function updateLiveMonitorButton() {
  const btn = document.getElementById("liveMonitorBtn");
  if (!btn) return;
  btn.textContent = liveMonitorEnabled ? "📡 Live: ON" : "📡 Live: OFF";
  btn.className = liveMonitorEnabled ? "btn-secondary" : "btn-warn";
}

function startLiveMonitor() {
  stopLiveMonitor();
  updateLiveMonitorButton();
  if (!liveMonitorEnabled || !currentRole || !hasCloudUrl()) return;
  livePollTimer = setInterval(() => {
    if (document.visibilityState === "visible" && !isSyncing) {
      loadFromCloud({ silent: true });
    }
  }, LIVE_POLL_MS);
}

function stopLiveMonitor() {
  if (livePollTimer) {
    clearInterval(livePollTimer);
    livePollTimer = null;
  }
}

function toggleLiveMonitor() {
  liveMonitorEnabled = !liveMonitorEnabled;
  updateLiveMonitorButton();
  if (liveMonitorEnabled) {
    startLiveMonitor();
    if (currentRole) loadFromCloud({ silent: false });
  } else {
    stopLiveMonitor();
  }
}

function buildDirectQrLink(baseUrl, role, employeeId = "") {
  const clean = (baseUrl || "").trim();
  if (!clean) return "";
  try {
    const u = new URL(clean);
    const roleVal = role === "owner" ? "owner" : "employee";
    u.searchParams.set("quick", roleVal);
    if (roleVal === "employee" && employeeId) {
      const emp = getEmployeeById(employeeId);
      u.searchParams.set("emp", emp ? emp.code : employeeId);
    } else {
      u.searchParams.delete("emp");
    }
    return u.toString();
  } catch (e) {
    const sep = clean.includes("?") ? "&" : "?";
    const roleVal = role === "owner" ? "owner" : "employee";
    const emp = roleVal === "employee" ? getEmployeeById(employeeId) : null;
    const empPart = emp ? `&emp=${encodeURIComponent(emp.code)}` : "";
    return `${clean}${sep}quick=${encodeURIComponent(roleVal)}${empPart}`;
  }
}

function populateQrEmployeeSelect() {
  const sel = document.getElementById("qrEmployeeSelect");
  if (!sel) return;
  const prev = sel.value;
  sel.innerHTML = `<option value="">Any Employee (General Link)</option>` +
    state.employees.map(emp => `<option value="${escHtml(emp.id)}">${escHtml(getEmployeeDisplayLabel(emp))}</option>`).join("");
  if (prev && [...sel.options].some(o => o.value === prev)) sel.value = prev;
}

function toggleQrEmployeeSelect() {
  const role = document.getElementById("qrDirectRole").value;
  document.getElementById("qrEmployeeRow").classList.toggle("hidden", role !== "employee");
}

function openQrModal() {
  const input = document.getElementById("qrUrlInput");
  let savedUrl = "";
  try { savedUrl = localStorage.getItem(QR_URL_KEY) || ""; } catch (e) {}
  if (!savedUrl && /^https?:\/\//i.test(window.location.href)) {
    try {
      const u = new URL(window.location.href);
      u.searchParams.delete("quick");
      u.searchParams.delete("emp");
      savedUrl = u.toString();
    } catch (e) {
      savedUrl = window.location.href;
    }
  }
  input.value = savedUrl;
  populateQrEmployeeSelect();
  toggleQrEmployeeSelect();
  updateQrPreview();
  document.getElementById("qrModal").classList.remove("hidden");
}

function closeQrModal() {
  document.getElementById("qrModal").classList.add("hidden");
}

function useCurrentPageUrl() {
  try {
    const u = new URL(window.location.href);
    u.searchParams.delete("quick");
    u.searchParams.delete("emp");
    document.getElementById("qrUrlInput").value = u.toString();
  } catch (e) {
    document.getElementById("qrUrlInput").value = window.location.href;
  }
  updateQrPreview();
}

function updateQrPreview() {
  const rawUrl = document.getElementById("qrUrlInput").value.trim();
  const role = document.getElementById("qrDirectRole").value;
  const empId = role === "employee" ? document.getElementById("qrEmployeeSelect").value : "";
  const img = document.getElementById("qrImage");
  const warn = document.getElementById("qrWarning");
  try { localStorage.setItem(QR_URL_KEY, rawUrl); } catch (e) {}

  if (!rawUrl) {
    img.removeAttribute("src");
    warn.textContent = "Enter your hosted https:// ledger link to generate a direct-entry QR code.";
    return;
  }

  const directUrl = buildDirectQrLink(rawUrl, role, empId);
  img.src = `https://api.qrserver.com/v1/create-qr-code/?size=220x220&data=${encodeURIComponent(directUrl)}`;

  if (/^file:\/\//i.test(directUrl)) {
    warn.textContent = "Note: file:// links only open on this computer. Host the HTML file online to scan from a phone.";
  } else {
    warn.textContent = `Direct link: ${directUrl}`;
  }
}

function copyQrUrl() {
  const rawUrl = document.getElementById("qrUrlInput").value.trim();
  const role = document.getElementById("qrDirectRole").value;
  const empId = role === "employee" ? document.getElementById("qrEmployeeSelect").value : "";
  const directUrl = buildDirectQrLink(rawUrl, role, empId);
  if (!directUrl) return alert("Enter a link first.");
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(directUrl).then(() => alert("Direct link copied!")).catch(() => alert(directUrl));
  } else {
    alert(directUrl);
  }
}

function saveLocalOnly() {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
}

async function syncToCloud() {
  if (!hasCloudUrl()) {
    setSyncStatus("Local Only (Set API Key)", "warn");
    return;
  }
  if (isSyncing) return;
  isSyncing = true;
  state.lastUpdated = Date.now();
  saveLocalOnly();
  setSyncStatus("Syncing...", "warn");
  try {
    const res = await fetch(JSONBIN_BASE_URL, {
      method: "PUT",
      headers: cloudHeaders(true),
      body: JSON.stringify(state)
    });
    if (!res.ok) throw new Error("HTTP " + res.status);
    setSyncStatus("Live Synced ✓", "ok");
  } catch (err) {
    console.warn("Cloud sync failed:", err);
    setSyncStatus("Offline / Retry Needed", "err");
  } finally {
    isSyncing = false;
  }
}

async function loadFromCloud({ silent = false } = {}) {
  if (!hasCloudUrl()) {
    setSyncStatus("Local Only (Set API Key)", "warn");
    return;
  }
  if (isSyncing) return;
  isSyncing = true;
  if (!silent) setSyncStatus("Loading Cloud...", "warn");
  try {
    const res = await fetch(`${JSONBIN_BASE_URL}/latest?t=${Date.now()}`, {
      method: "GET",
      headers: cloudHeaders(false),
      cache: "no-store"
    });
    if (!res.ok) throw new Error("HTTP " + res.status);
    const payload = await res.json();
    const remote = payload && payload.record && typeof payload.record === "object" ? payload.record : payload;
    if (remote && typeof remote === "object" && Array.isArray(remote.transactions)) {
      const remoteUpdated = Number(remote.lastUpdated || 0);
      const localUpdated = Number(state.lastUpdated || 0);
      const remoteSnapshot = JSON.stringify({
        sellers: remote.sellers || [],
        catches: remote.catches || [],
        transactions: remote.transactions || [],
        employees: remote.employees || []
      });
      const localSnapshot = JSON.stringify({
        sellers: state.sellers || [],
        catches: state.catches || [],
        transactions: state.transactions || [],
        employees: state.employees || []
      });

      if (remoteSnapshot !== localSnapshot && (remoteUpdated >= localUpdated || localUpdated === 0)) {
        state = {
          ...state,
          ...remote,
          sellers: Array.isArray(remote.sellers) ? remote.sellers : state.sellers,
          catches: Array.isArray(remote.catches) ? remote.catches : state.catches,
          transactions: remote.transactions,
          employees: Array.isArray(remote.employees) ? remote.employees : state.employees,
          auth: { ...state.auth, ...(remote.auth || {}) }
        };
        saveLocalOnly();
        populateLoginEmployees();
        render(false);
        syncCatchDefaults();
      }
    }
    setSyncStatus("Live Synced ✓", "ok");
  } catch (err) {
    console.warn("Cloud load failed:", err);
    setSyncStatus("Offline (Local Copy)", "err");
  } finally {
    isSyncing = false;
  }
}

async function manualSync() {
  await loadFromCloud({ silent: false });
  await syncToCloud();
}

function save(pushCloud = true) {
  state.lastUpdated = Date.now();
  saveLocalOnly();
  if (!pushCloud) return;
  if (!hasCloudUrl()) {
    setSyncStatus("Local Only (Set API Key)", "warn");
    return;
  }
  clearTimeout(syncTimer);
  syncTimer = setTimeout(() => { syncToCloud(); }, 400);
}

const val = id => document.getElementById(id).value.trim();
const num = id => parseFloat(document.getElementById(id).value);
const intVal = id => parseInt(document.getElementById(id).value, 10);
const money = n => Number(n || 0).toFixed(2);
const findCatch = id => state.catches.find(c => c.id === id);
const findSellerByName = name => state.sellers.find(s => s.name.toLowerCase() === name.trim().toLowerCase());
const findTxByReceipt = receiptNo => state.transactions.find(t => t.receiptNo === receiptNo);
const isOwner = () => currentRole === "owner";

function toLocalDateKey(dateValue) {
  const d = dateValue ? new Date(dateValue) : new Date();
  if (isNaN(d.getTime())) return "";
  const year = d.getFullYear();
  const month = String(d.getMonth() + 1).padStart(2, "0");
  const day = String(d.getDate()).padStart(2, "0");
  return `${year}-${month}-${day}`;
}

async function sha256(text) {
  const data = new TextEncoder().encode(text);
  const hashBuffer = await crypto.subtle.digest("SHA-256", data);
  return Array.from(new Uint8Array(hashBuffer))
    .map(b => b.toString(16).padStart(2, "0"))
    .join("");
}

async function ensureDefaultPins() {
  let changed = false;
  if (!state.auth.ownerHash) {
    state.auth.ownerHash = await sha256("1234");
    changed = true;
  }
  if (!state.auth.employeeHash) {
    state.auth.employeeHash = await sha256("0000");
    changed = true;
  }
  if (!Array.isArray(state.employees) || state.employees.length === 0) {
    const defaultEmpHash = state.auth.employeeHash;
    state.employees = [
      {
        id: "emp_" + (state.nextId++),
        code: "EMP-" + String(state.nextEmployeeSeq++).padStart(3, "0"),
        name: "Salesman 1",
        pinHash: defaultEmpHash
      }
    ];
    changed = true;
  }
  if (changed) saveLocalOnly();
}

function toggleEmployeeLoginSelect() {
  const role = document.getElementById("loginRole").value;
  document.getElementById("employeeLoginRow").classList.toggle("hidden", role !== "employee");
}

function populateLoginEmployees() {
  const sel = document.getElementById("loginEmployeeSelect");
  if (!sel) return;
  const prev = sel.value;
  sel.innerHTML = `<option value="">Any Employee PIN (Auto-Match)</option>` +
    state.employees.map(emp => `<option value="${escHtml(emp.id)}">${escHtml(getEmployeeDisplayLabel(emp))}</option>`).join("");
  if (prev && [...sel.options].some(o => o.value === prev)) sel.value = prev;
}

async function handleLogin(event) {
  event.preventDefault();
  await ensureDefaultPins();
  const role = document.getElementById("loginRole").value;
  const pin = document.getElementById("loginPin").value;
  const errEl = document.getElementById("loginError");
  errEl.textContent = "";

  const enteredHash = await sha256(pin);

  if (role === "owner") {
    if (enteredHash !== state.auth.ownerHash) {
      errEl.textContent = "Invalid PIN for Owner.";
      return;
    }
    currentRole = "owner";
    currentEmployeeId = null;
  } else {
    const selectedEmpId = document.getElementById("loginEmployeeSelect").value;
    if (selectedEmpId) {
      const emp = getEmployeeById(selectedEmpId);
      const validEmp = emp && emp.pinHash && enteredHash === emp.pinHash;
      const validLegacy = !emp?.pinHash && state.auth.employeeHash && enteredHash === state.auth.employeeHash;
      if (!validEmp && !validLegacy) {
        errEl.textContent = "Invalid PIN for selected employee.";
        return;
      }
      currentEmployeeId = emp.id;
    } else {
      const matchedEmp = state.employees.find(emp => emp.pinHash && enteredHash === emp.pinHash);
      const matchedLegacy = state.auth.employeeHash && enteredHash === state.auth.employeeHash;
      if (!matchedEmp && !matchedLegacy) {
        errEl.textContent = "Invalid Employee PIN.";
        return;
      }
      currentEmployeeId = matchedEmp ? matchedEmp.id : null;
    }
    currentRole = "employee";
  }

  persistSession();
  document.getElementById("loginPin").value = "";
  applyAuthView();
  render(false);
  syncCatchDefaults();
  await loadFromCloud({ silent: false });
  startLiveMonitor();
}

function logout() {
  stopLiveMonitor();
  currentRole = null;
  currentEmployeeId = null;
  persistSession();
  try {
    const u = new URL(window.location.href);
    if (u.searchParams.has("quick") || u.searchParams.has("emp")) {
      u.searchParams.delete("quick");
      u.searchParams.delete("emp");
      window.history.replaceState({}, "", u.toString());
    }
  } catch (e) {}
  applyAuthView();
}

async function updateOwnerPin() {
  if (!isOwner()) return alert("Only the Owner can update PINs.");
  const ownerPin = document.getElementById("newOwnerPinInput").value.trim();
  const statusEl = document.getElementById("pinStatusMsg");

  if (!ownerPin) {
    return alert("Enter a new Owner PIN.");
  }
  if (ownerPin.length < 4) {
    return alert("Owner PIN must be at least 4 characters.");
  }

  state.auth.ownerHash = await sha256(ownerPin);
  document.getElementById("newOwnerPinInput").value = "";
  save(true);
  statusEl.textContent = "Owner PIN updated and synced.";
}

function fillEmployeeEditFields() {
  const empId = document.getElementById("manageEmployeeSelect").value;
  const nameInput = document.getElementById("empNameInput");
  const pinInput = document.getElementById("empPinInput");
  if (!empId) {
    nameInput.value = "";
    pinInput.value = "";
    return;
  }
  const emp = getEmployeeById(empId);
  if (emp) {
    nameInput.value = emp.name || "";
    pinInput.value = "";
  }
}

function prepareEditEmployee(empId) {
  const sel = document.getElementById("manageEmployeeSelect");
  sel.value = empId;
  fillEmployeeEditFields();
  document.getElementById("empPinInput").focus();
}

async function saveEmployeeAccount() {
  if (!isOwner()) return alert("Only the Owner can manage employee PINs.");
  const selectedId = document.getElementById("manageEmployeeSelect").value;
  const name = val("empNameInput");
  const rawPin = document.getElementById("empPinInput").value.trim();
  const statusEl = document.getElementById("pinStatusMsg");

  if (!name) return alert("Enter a salesman / employee name or label.");

  if (selectedId) {
    const emp = getEmployeeById(selectedId);
    if (!emp) return alert("Employee account not found.");
    if (rawPin && rawPin.length < 4) {
      return alert("Employee PIN must be at least 4 characters.");
    }
    emp.name = name;
    if (rawPin) {
      emp.pinHash = await sha256(rawPin);
    }
    document.getElementById("empPinInput").value = "";
    populateLoginEmployees();
    populateQrEmployeeSelect();
    renderEmployeeAccountsTable();
    save(true);
    statusEl.textContent = `Updated ${getEmployeeDisplayLabel(emp)}${rawPin ? " (PIN changed)" : ""}.`;
    return;
  }

  if (!rawPin || rawPin.length < 4) {
    return alert("Enter a new Employee PIN (at least 4 characters).");
  }

  const newEmp = {
    id: "emp_" + (state.nextId++),
    code: "EMP-" + String(state.nextEmployeeSeq++).padStart(3, "0"),
    name,
    pinHash: await sha256(rawPin)
  };
  state.employees.push(newEmp);
  document.getElementById("manageEmployeeSelect").value = "";
  document.getElementById("empNameInput").value = "";
  document.getElementById("empPinInput").value = "";
  populateLoginEmployees();
  populateQrEmployeeSelect();
  renderEmployeeAccountsTable();
  save(true);
  statusEl.textContent = `Added ${getEmployeeDisplayLabel(newEmp)} and synced.`;
}

function deleteEmployeeAccount(empId) {
  if (!isOwner()) return alert("Only the Owner can remove employee accounts.");
  if (state.employees.length <= 1) {
    return alert("Keep at least one employee account in the list.");
  }
  const emp = getEmployeeById(empId);
  if (!emp) return;
  if (!confirm(`Remove ${getEmployeeDisplayLabel(emp)}?`)) return;
  state.employees = state.employees.filter(e => e.id !== empId);
  if (currentEmployeeId === empId) currentEmployeeId = null;
  if (document.getElementById("manageEmployeeSelect").value === empId) {
    document.getElementById("manageEmployeeSelect").value = "";
    fillEmployeeEditFields();
  }
  populateLoginEmployees();
  populateQrEmployeeSelect();
  renderEmployeeAccountsTable();
  save(true);
}

function renderEmployeeAccountsTable() {
  if (!isOwner()) return;
  const tbody = document.getElementById("employeeAccountsBody");
  const sel = document.getElementById("manageEmployeeSelect");
  const prevSel = sel.value;

  sel.innerHTML = `<option value="">+ New Employee / Salesman</option>` +
    state.employees.map(emp => `<option value="${escHtml(emp.id)}">${escHtml(getEmployeeDisplayLabel(emp))}</option>`).join("");
  if (prevSel && [...sel.options].some(o => o.value === prevSel)) sel.value = prevSel;

  if (!state.employees.length) {
    tbody.innerHTML = `<tr><td colspan="4" class="muted">No employee accounts configured.</td></tr>`;
    return;
  }

  tbody.innerHTML = state.employees.map(emp => `
    <tr>
      <td><b>${escHtml(emp.code)}</b></td>
      <td><b>${escHtml(emp.name || "-")}</b></td>
      <td>${emp.pinHash ? "PIN Set ✓" : "Default PIN"}</td>
      <td>
        <button type="button" class="btn-secondary" style="padding:4px 8px;font-size:12px;" onclick="prepareEditEmployee('${escJs(emp.id)}')">Edit / Reset PIN</button>
        ${state.employees.length > 1 ? `<button type="button" class="btn-del" onclick="deleteEmployeeAccount('${escJs(emp.id)}')">×</button>` : ""}
      </td>
    </tr>
  `).join("");
}

function applyAuthView() {
  const loginView = document.getElementById("loginView");
  const appView = document.getElementById("appView");
  const ownerPanel = document.getElementById("ownerOnlyPanel");
  const badge = document.getElementById("activeRoleBadge");
  const eraseSellerBtn = document.getElementById("eraseSellerBtn");
  const eraseReceiptBtn = document.getElementById("eraseReceiptBtn");

  if (!currentRole) {
    loginView.classList.remove("hidden");
    appView.classList.add("hidden");
    toggleEmployeeLoginSelect();
    return;
  }

  loginView.classList.add("hidden");
  appView.classList.remove("hidden");

  if (isOwner()) {
    badge.textContent = "Logged in: OWNER";
  } else {
    const activeEmp = currentEmployeeId ? getEmployeeById(currentEmployeeId) : null;
    badge.textContent = activeEmp
      ? `Logged in: ${getEmployeeDisplayLabel(activeEmp)}`
      : "Logged in: EMPLOYEE (Encode Only)";
  }

  ownerPanel.classList.toggle("hidden", !isOwner());
  eraseSellerBtn.classList.toggle("hidden", !isOwner());
  eraseReceiptBtn.classList.toggle("hidden", !isOwner());
  if (isOwner()) renderEmployeeAccountsTable();
}

function toggleSection(bodyId, arrowId) {
  const body = document.getElementById(bodyId);
  const arrow = document.getElementById(arrowId);
  const isOpen = body.classList.toggle("open");
  arrow.textContent = isOpen ? "▾" : "▸";
}

function ensureSellerExists(name, contact = "", defaultComm = 5) {
  const clean = name.trim();
  if (!clean) return null;
  let seller = findSellerByName(clean);
  if (!seller) {
    seller = {
      id: state.nextId++,
      code: "SLR-" + String(state.nextSellerSeq++).padStart(3, "0"),
      name: clean,
      contact: contact.trim(),
      defaultComm: isNaN(defaultComm) ? 5 : Math.max(0, defaultComm)
    };
    state.sellers.push(seller);
  }
  return seller;
}

function addSellerRecord() {
  const name = val("newSellerNameInput");
  const contact = val("newSellerBoatInput");
  const comm = isNaN(num("newSellerCommInput")) ? 5 : Math.max(0, num("newSellerCommInput"));

  if (!name) return alert("Enter seller / owner name.");
  const existing = findSellerByName(name);
  if (existing) {
    if (contact) existing.contact = contact;
    existing.defaultComm = comm;
  } else {
    ensureSellerExists(name, contact, comm);
  }

  document.getElementById("newSellerNameInput").value = "";
  document.getElementById("newSellerBoatInput").value = "";
  render();
}

function editSeller(id, field, rawText) {
  const seller = state.sellers.find(s => s.id === id);
  if (!seller) return;
  const text = rawText.trim();

  if (field === "contact") seller.contact = text;
  if (field === "defaultComm") {
    const rate = parseFloat(text);
    if (isNaN(rate) || rate < 0 || rate > 100) return render(false);
    seller.defaultComm = rate;
  }
  render();
  syncCatchDefaults();
}

function deleteSellerFromDB(id) {
  if (!isOwner()) return alert("Only the Owner can delete sellers.");
  const seller = state.sellers.find(s => s.id === id);
  if (!seller) return;
  const inUse =
    state.catches.some(c => c.owner.toLowerCase() === seller.name.toLowerCase()) ||
    state.transactions.some(t => t.owner.toLowerCase() === seller.name.toLowerCase());

  if (inUse) {
    return alert(`Cannot delete "${seller.name}" because they have arriving catch or receipt records.`);
  }
  if (!confirm(`Delete seller "${seller.name}" from Seller Database?`)) return;
  state.sellers = state.sellers.filter(s => s.id !== id);
  render();
}

function eraseSellerDB() {
  if (!isOwner()) return alert("Only the Owner can erase the Seller Database.");
  if (!state.sellers.length) return;
  if (!confirm("Erase all entries in Seller Database?")) return;
  state.sellers = [];
  state.nextSellerSeq = 1;
  render();
}

function eraseReceiptDB() {
  if (!isOwner()) return alert("Only the Owner can erase the Receipt Database.");
  if (!state.transactions.length) return;
  if (!confirm("Erase all saved receipts and ledger transactions?")) return;
  state.transactions = [];
  state.nextReceiptSeq = 1;
  selectedReceiptNo = null;
  document.getElementById("buyerReceiptBox").innerHTML = EMPTY_RECEIPT_MSG;
  document.getElementById("ownerReceiptBox").innerHTML = EMPTY_RECEIPT_MSG;
  render();
}

function cleanupSoldOutCatches() {
  state.catches = state.catches.filter(c => c.boxesLeft > 0);
}

function recalcTransaction(tx) {
  tx.total = tx.boxes * tx.price;
  tx.commission = tx.total * (tx.commRate / 100);
  tx.ownerNet = tx.total - tx.commission;
  tx.balance = Math.max(0, tx.total - tx.paid);
}

function addCatch() {
  const owner = val("ownerInput");
  const fish = val("fishInput");
  const boxes = intVal("boxesInput");
  const rawPrice = val("basePriceInput");
  const refPrice = rawPrice === "" ? null : parseFloat(rawPrice);

  if (!owner || !fish || isNaN(boxes) || boxes <= 0) {
    return alert("Enter seller / owner, fish type, and valid boxes.");
  }
  if (refPrice !== null && (isNaN(refPrice) || refPrice <= 0)) {
    return alert("Reference price must be greater than 0 if entered.");
  }

  const seller = ensureSellerExists(owner);

  const existing = state.catches.find(
    c => c.owner.toLowerCase() === seller.name.toLowerCase() && c.fish.toLowerCase() === fish.toLowerCase()
  );

  let targetId;
  if (existing) {
    existing.boxesLeft += boxes;
    if (refPrice !== null) existing.refPrice = refPrice;
    targetId = existing.id;
  } else {
    const created = {
      id: state.nextId++,
      owner: seller.name,
      fish,
      boxesLeft: boxes,
      refPrice: refPrice
    };
    state.catches.push(created);
    targetId = created.id;
  }

  ["ownerInput", "fishInput", "boxesInput", "basePriceInput"].forEach(id => {
    document.getElementById(id).value = "";
  });

  render();
  document.getElementById("catchSelect").value = String(targetId);
  syncCatchDefaults();
}

function deleteCatch(id) {
  if (state.transactions.some(t => t.catchId === id && !t.removedFromLedger)) {
    return alert("Cannot remove catch that has active sales in the ledger.");
  }
  state.catches = state.catches.filter(c => c.id !== id);
  render();
  syncCatchDefaults();
}

function clearAllCatches() {
  if (!state.catches.length) return;
  const deletable = state.catches.filter(
    c => !state.transactions.some(t => t.catchId === c.id && !t.removedFromLedger)
  );
  if (!deletable.length) {
    return alert("All arriving catches have active sales in the ledger.");
  }
  if (!confirm(`Clear ${deletable.length} arriving catch entry/entries?`)) return;
  const deletableIds = new Set(deletable.map(c => c.id));
  state.catches = state.catches.filter(c => !deletableIds.has(c.id));
  render();
  syncCatchDefaults();
}

function syncCatchDefaults() {
  const c = findCatch(intVal("catchSelect"));
  document.getElementById("salePriceInput").value = c && c.refPrice > 0 ? c.refPrice : "";
  if (c) {
    const seller = findSellerByName(c.owner);
    if (seller) document.getElementById("commRateInput").value = seller.defaultComm;
  }
}

function recordSale() {
  const c = findCatch(intVal("catchSelect"));
  const buyer = val("buyerInput");
  const boxes = intVal("saleBoxesInput");
  const price = num("salePriceInput");
  const paidRaw = val("salePaidInput");
  const paid = paidRaw === "" ? 0 : parseFloat(paidRaw);
  const commRate = isNaN(num("commRateInput")) ? 5 : Math.max(0, num("commRateInput"));

  if (!c) return alert("Add and select an arriving catch first.");
  if (!buyer) return alert("Enter buyer name.");
  if (isNaN(boxes) || boxes <= 0) return alert("Enter valid boxes sold.");
  if (boxes > c.boxesLeft) return alert(`Only ${c.boxesLeft} boxes left for ${c.fish}.`);
  if (isNaN(price) || price <= 0) return alert("Enter a valid sale price per box.");
  if (isNaN(paid) || paid < 0) return alert("Enter a valid paid amount.");

  ensureSellerExists(c.owner, "", commRate);

  c.boxesLeft -= boxes;
  const catchStillAvailable = c.boxesLeft > 0;
  const catchIdToKeep = c.id;
  const now = new Date();
  const activeEmp = currentEmployeeId ? getEmployeeById(currentEmployeeId) : null;

  const tx = {
    id: state.nextId++,
    receiptNo: "RCP-" + String(state.nextReceiptSeq++).padStart(4, "0"),
    date: now.toLocaleString(),
    dateKey: toLocalDateKey(now),
    catchId: c.id,
    owner: c.owner,
    fish: c.fish,
    buyer,
    boxes,
    price,
    paid,
    commRate,
    encodedBy: isOwner() ? "Owner" : (activeEmp ? getEmployeeDisplayLabel(activeEmp) : "Employee"),
    removedFromLedger: false
  };
  recalcTransaction(tx);
  state.transactions.unshift(tx);

  ["buyerInput", "saleBoxesInput", "salePaidInput"].forEach(id => {
    document.getElementById(id).value = "";
  });

  cleanupSoldOutCatches();
  render();
  if (catchStillAvailable) document.getElementById("catchSelect").value = String(catchIdToKeep);
  syncCatchDefaults();
  showReceipt(tx.receiptNo);
}

function editSale(id, field, rawText) {
  const tx = state.transactions.find(t => t.id === id);
  if (!tx) return;
  const text = rawText.trim();

  if (field === "buyer" && text) tx.buyer = text;
  if (field === "boxes") {
    const nextBoxes = parseInt(text, 10);
    if (isNaN(nextBoxes) || nextBoxes <= 0) return render(false);
    const diff = nextBoxes - tx.boxes;
    const c = findCatch(tx.catchId);
    if (c) {
      if (diff > c.boxesLeft) {
        alert(`Only ${c.boxesLeft} boxes left in stock.`);
        return render(false);
      }
      c.boxesLeft -= diff;
    } else if (diff > 0) {
      alert("This catch is already sold out.");
      return render(false);
    }
    tx.boxes = nextBoxes;
  }
  if (field === "price") {
    const nextPrice = parseFloat(text);
    if (isNaN(nextPrice) || nextPrice <= 0) return render(false);
    tx.price = nextPrice;
  }
  if (field === "paid") {
    const nextPaid = parseFloat(text);
    if (isNaN(nextPaid) || nextPaid < 0) return render(false);
    tx.paid = nextPaid;
  }

  recalcTransaction(tx);
  cleanupSoldOutCatches();
  render();
  if (selectedReceiptNo === tx.receiptNo) showReceipt(tx.receiptNo);
}

function editStock(catchId, rawText) {
  const c = findCatch(catchId);
  const nextStock = parseInt(rawText.trim(), 10);
  if (!c || isNaN(nextStock) || nextStock < 0) return render(false);
  c.boxesLeft = nextStock;
  cleanupSoldOutCatches();
  render();
}

function removeFromLedger(id) {
  if (!confirm("Remove from active ledger? (Receipt stays saved in Receipt Database)")) return;
  const tx = state.transactions.find(t => t.id === id);
  if (!tx) return;
  const c = findCatch(tx.catchId);
  if (c) {
    c.boxesLeft += tx.boxes;
  } else if (tx.boxes > 0) {
    state.catches.push({
      id: tx.catchId,
      owner: tx.owner,
      fish: tx.fish,
      boxesLeft: tx.boxes,
      refPrice: tx.price
    });
  }
  tx.removedFromLedger = true;
  render();
}

function deleteReceiptFromDB(receiptNo) {
  if (!isOwner()) return alert("Only the Owner can delete receipts.");
  if (!confirm(`Permanently delete ${receiptNo} from Receipt Database?`)) return;
  state.transactions = state.transactions.filter(t => t.receiptNo !== receiptNo);
  if (selectedReceiptNo === receiptNo) {
    selectedReceiptNo = null;
    document.getElementById("buyerReceiptBox").innerHTML = EMPTY_RECEIPT_MSG;
    document.getElementById("ownerReceiptBox").innerHTML = EMPTY_RECEIPT_MSG;
  }
  render();
}

function buildReceiptMarkup(tx, role) {
  const seller = findSellerByName(tx.owner);
  const boatNote = seller && seller.contact ? ` (${escHtml(seller.contact)})` : "";
  const soldByLine = tx.encodedBy ? `Sold By: <b>${escHtml(tx.encodedBy)}</b><br>` : "";
  const header = role === "buyer" ? "BUYER RECEIPT" : "SELLER RECEIPT";
  const partyLine = role === "buyer"
    ? `Buyer: <b>${escHtml(tx.buyer)}</b><br>Seller / Boat: ${escHtml(tx.owner)}${boatNote}`
    : `Seller / Boat: <b>${escHtml(tx.owner)}${boatNote}</b><br>Buyer: ${escHtml(tx.buyer)}`;
  const settlementLine = role === "buyer"
    ? `Total: <b>${money(tx.total)}</b><br>Paid: ${money(tx.paid)}<br>Balance: <b>${money(tx.balance)}</b>`
    : `Gross Sale: ${money(tx.total)}<br>Commission (${escHtml(tx.commRate)}%): -${money(tx.commission)}<br>Seller Net Payout: <b>${money(tx.ownerNet)}</b>`;

  return `
    <strong>${header} (${escHtml(tx.receiptNo)})</strong><br>
    <small>${escHtml(tx.date)}</small><hr>
    ${soldByLine}
    ${partyLine}<br>
    Fish: <b>${escHtml(tx.fish)}</b><br>
    Boxes: ${escHtml(tx.boxes)} × ${money(tx.price)}<br>
    ${settlementLine}
  `;
}

function showReceipt(receiptNo) {
  selectedReceiptNo = receiptNo;
  const tx = findTxByReceipt(receiptNo);
  if (!tx) return;
  document.getElementById("buyerReceiptBox").innerHTML = buildReceiptMarkup(tx, "buyer");
  document.getElementById("ownerReceiptBox").innerHTML = buildReceiptMarkup(tx, "owner");
}

function printReceipt(role) {
  const tx = selectedReceiptNo ? findTxByReceipt(selectedReceiptNo) : null;
  if (!tx) return alert("Select a sale or receipt first.");
  const win = window.open("", "", "width=380,height=520,noopener,noreferrer");
  if (!win) return alert("Pop-up blocked. Allow pop-ups to print receipts.");
  win.document.write(`<body style="font-family:Arial;padding:20px;line-height:1.6;">${buildReceiptMarkup(tx, role)}</body>`);
  win.document.close();
  win.print();
}

function downloadJSON(data, prefix) {
  const blob = new Blob([JSON.stringify(data, null, 2)], { type: "application/json" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = `${prefix}-${new Date().toISOString().slice(0, 10)}.json`;
  a.click();
  URL.revokeObjectURL(url);
}

function exportSellersJSON() { downloadJSON(state.sellers, "fish-port-sellers"); }
function exportReceiptsJSON() { downloadJSON(state.transactions, "fish-port-receipts"); }

function populateSalesmanFilter() {
  const sel = document.getElementById("reportSalesmanFilter");
  if (!sel) return;
  const prev = sel.value;
  const names = [...new Set([
    ...state.employees.map(e => getEmployeeDisplayLabel(e)),
    ...state.transactions.map(t => t.encodedBy).filter(Boolean)
  ])];
  sel.innerHTML = `<option value="all">All Salesmen</option>` +
    names.map(n => `<option value="${escHtml(n)}">${escHtml(n)}</option>`).join("");
  if (prev && [...sel.options].some(o => o.value === prev)) sel.value = prev;
}

function getFilteredReportTransactions() {
  const dateFilter = document.getElementById("reportDateInput")?.value || "";
  const salesmanFilter = document.getElementById("reportSalesmanFilter")?.value || "all";
  return state.transactions.filter(tx => {
    if (dateFilter && (tx.dateKey || toLocalDateKey(tx.date)) !== dateFilter) return false;
    if (salesmanFilter !== "all" && (tx.encodedBy || "Employee") !== salesmanFilter) return false;
    return true;
  });
}

function clearReportFilters() {
  const dateEl = document.getElementById("reportDateInput");
  const salesEl = document.getElementById("reportSalesmanFilter");
  if (dateEl) dateEl.value = "";
  if (salesEl) salesEl.value = "all";
  renderSpreadsheetReport();
}

function exportSpreadsheetCSV() {
  if (!isOwner()) return alert("Only the Owner can export the spreadsheet report.");
  const rowsToExport = getFilteredReportTransactions();
  const dateFilter = document.getElementById("reportDateInput")?.value || "all-dates";
  const headers = [
    "Receipt #", "Date", "Sold By", "Seller", "Buyer", "Fish", "Boxes",
    "Price / Box", "Gross Total", "Paid", "Balance", "Comm %", "Commission", "Seller Net"
  ];
  const escapeCsv = v => `"${String(v ?? "").replace(/"/g, '""')}"`;
  const rows = rowsToExport.map(tx => [
    tx.receiptNo, tx.date, tx.encodedBy || "Employee", tx.owner, tx.buyer, tx.fish, tx.boxes,
    money(tx.price), money(tx.total), money(tx.paid), money(tx.balance),
    tx.commRate, money(tx.commission), money(tx.ownerNet)
  ].map(escapeCsv).join(","));

  const csv = [headers.map(escapeCsv).join(","), ...rows].join("\n");
  const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = `owner-fish-port-report-${dateFilter}.csv`;
  a.click();
  URL.revokeObjectURL(url);
}

function renderSpreadsheetReport() {
  if (!isOwner()) return;
  populateSalesmanFilter();
  const body = document.getElementById("spreadsheetBody");
  const foot = document.getElementById("spreadsheetFoot");
  const list = getFilteredReportTransactions();

  if (!list.length) {
    body.innerHTML = `<tr><td colspan="14" class="muted">No transactions for the selected filter.</td></tr>`;
    foot.innerHTML = "";
    return;
  }

  let sumBoxes = 0, sumTotal = 0, sumPaid = 0, sumBal = 0, sumComm = 0, sumNet = 0;

  body.innerHTML = list.map(tx => {
    sumBoxes += Number(tx.boxes || 0);
    sumTotal += Number(tx.total || 0);
    sumPaid += Number(tx.paid || 0);
    sumBal += Number(tx.balance || 0);
    sumComm += Number(tx.commission || 0);
    sumNet += Number(tx.ownerNet || 0);

    return `
      <tr>
        <td>${escHtml(tx.receiptNo)}</td>
        <td>${escHtml(tx.date)}</td>
        <td><b>${escHtml(tx.encodedBy || "Employee")}</b></td>
        <td>${escHtml(tx.owner)}</td>
        <td>${escHtml(tx.buyer)}</td>
        <td>${escHtml(tx.fish)}</td>
        <td>${escHtml(tx.boxes)}</td>
        <td>${money(tx.price)}</td>
        <td>${money(tx.total)}</td>
        <td>${money(tx.paid)}</td>
        <td>${money(tx.balance)}</td>
        <td>${escHtml(tx.commRate)}%</td>
        <td>${money(tx.commission)}</td>
        <td>${money(tx.ownerNet)}</td>
      </tr>
    `;
  }).join("");

  foot.innerHTML = `
    <tr>
      <td colspan="6">TOTAL</td>
      <td>${sumBoxes}</td>
      <td>-</td>
      <td>${money(sumTotal)}</td>
      <td>${money(sumPaid)}</td>
      <td>${money(sumBal)}</td>
      <td>-</td>
      <td>${money(sumComm)}</td>
      <td>${money(sumNet)}</td>
    </tr>
  `;
}

function renderSellerDB() {
  const query = val("sellerSearchInput").toLowerCase();
  const tbody = document.getElementById("sellerDbBody");

  const filtered = state.sellers.filter(s => {
    if (!query) return true;
    return [s.code, s.name, s.contact || ""].some(f => f.toLowerCase().includes(query));
  });

  if (!filtered.length) {
    tbody.innerHTML = `<tr><td colspan="10" class="muted">No sellers in database yet.</td></tr>`;
    return;
  }

  tbody.innerHTML = filtered.map(s => {
    const activeBoxes = state.catches
      .filter(c => c.owner.toLowerCase() === s.name.toLowerCase())
      .reduce((sum, c) => sum + Number(c.boxesLeft || 0), 0);

    const sellerTxs = state.transactions.filter(t => t.owner.toLowerCase() === s.name.toLowerCase());
    const boxesSold = sellerTxs.reduce((sum, t) => sum + Number(t.boxes || 0), 0);
    const grossSales = sellerTxs.reduce((sum, t) => sum + Number(t.total || 0), 0);
    const totalComm = sellerTxs.reduce((sum, t) => sum + Number(t.commission || 0), 0);
    const totalNet = sellerTxs.reduce((sum, t) => sum + Number(t.ownerNet || 0), 0);

    return `
      <tr>
        <td><b>${escHtml(s.code)}</b></td>
        <td><b>${escHtml(s.name)}</b></td>
        <td contenteditable="true" onblur="editSeller(${Number(s.id)},'contact',this.innerText)">${escHtml(s.contact || "-")}</td>
        <td contenteditable="true" onblur="editSeller(${Number(s.id)},'defaultComm',this.innerText)">${escHtml(s.defaultComm)}</td>
        <td>${activeBoxes}</td>
        <td>${boxesSold}</td>
        <td>${money(grossSales)}</td>
        <td>${money(totalComm)}</td>
        <td><b>${money(totalNet)}</b></td>
        <td>
          <button type="button" class="btn-secondary" style="padding:4px 8px;font-size:12px;" onclick="document.getElementById('ownerInput').value='${escJs(s.name)}';document.getElementById('fishInput').focus();">Select</button>
          ${isOwner() ? `<button type="button" class="btn-del" onclick="deleteSellerFromDB(${Number(s.id)})">×</button>` : ""}
        </td>
      </tr>
    `;
  }).join("");
}

function renderReceiptDB() {
  const query = val("receiptSearchInput").toLowerCase();
  const filter = document.getElementById("receiptFilterSelect").value;
  const tbody = document.getElementById("receiptDbBody");

  const filtered = state.transactions.filter(tx => {
    if (filter === "unpaid" && tx.balance <= 0) return false;
    if (filter === "paid" && tx.balance > 0) return false;
    if (!query) return true;
    return [tx.receiptNo, tx.encodedBy || "", tx.owner, tx.buyer, tx.fish].some(field => field.toLowerCase().includes(query));
  });

  if (!filtered.length) {
    tbody.innerHTML = `<tr><td colspan="13" class="muted">No matching receipts in database.</td></tr>`;
    return;
  }

  tbody.innerHTML = filtered.map(tx => {
    const statusBadge = tx.balance > 0
      ? `<span class="badge badge-debt">Unpaid</span>`
      : `<span class="badge badge-paid">Paid</span>`;

    return `
      <tr onclick="showReceipt('${escJs(tx.receiptNo)}')">
        <td><b>${escHtml(tx.receiptNo)}</b></td>
        <td>${escHtml(tx.date)}</td>
        <td><b>${escHtml(tx.encodedBy || "Employee")}</b></td>
        <td>${escHtml(tx.owner)}</td>
        <td><b>${escHtml(tx.buyer)}</b></td>
        <td>${escHtml(tx.fish)}</td>
        <td>${escHtml(tx.boxes)}</td>
        <td>${money(tx.price)}</td>
        <td>${money(tx.total)}</td>
        <td>${money(tx.paid)}</td>
        <td>${money(tx.balance)}</td>
        <td>${statusBadge}</td>
        <td>
          <button type="button" class="btn-secondary" style="padding:4px 8px;font-size:12px;" onclick="event.stopPropagation();showReceipt('${escJs(tx.receiptNo)}');printReceipt('buyer')">Print</button>
          ${isOwner() ? `<button type="button" class="btn-del" onclick="event.stopPropagation();deleteReceiptFromDB('${escJs(tx.receiptNo)}')">×</button>` : ""}
        </td>
      </tr>
    `;
  }).join("");
}

function render(pushCloud = true) {
  cleanupSoldOutCatches();
  save(pushCloud);

  document.getElementById("catchList").innerHTML = state.catches.length
    ? state.catches.map(c => `
        <span class="tag">
          <b>${escHtml(c.owner)}</b> — ${escHtml(c.fish)} (${escHtml(c.boxesLeft)} boxes left${c.refPrice ? ` @ ${money(c.refPrice)}` : ""})
          <button type="button" class="btn-del" onclick="deleteCatch(${Number(c.id)})">×</button>
        </span>
      `).join("")
    : `<span class="muted">No arriving catch logged yet.</span>`;

  const sel = document.getElementById("catchSelect");
  const prevVal = sel.value;
  sel.innerHTML = state.catches.length
    ? state.catches.map(c => `<option value="${escHtml(c.id)}">${escHtml(c.owner)} — ${escHtml(c.fish)} (${escHtml(c.boxesLeft)} left)</option>`).join("")
    : `<option value="">-- No Catch Available --</option>`;
  if (prevVal && state.catches.some(c => String(c.id) === prevVal)) sel.value = prevVal;

  document.getElementById("sellerSuggestions").innerHTML = state.sellers
    .map(s => `<option value="${escHtml(s.name)}">`)
    .join("");

  const buyerNames = [...new Set(state.transactions.map(t => t.buyer))];
  document.getElementById("buyerSuggestions").innerHTML = buyerNames
    .map(name => `<option value="${escHtml(name)}">`)
    .join("");

  const activeSales = state.transactions.filter(t => !t.removedFromLedger);
  const body = document.getElementById("ledgerBody");

  if (!activeSales.length) {
    body.innerHTML = `<tr><td colspan="14" class="muted">No active sales recorded yet.</td></tr>`;
  } else {
    body.innerHTML = activeSales.map(tx => {
      const c = findCatch(tx.catchId);
      return `
        <tr onclick="showReceipt('${escJs(tx.receiptNo)}')">
          <td><b>${escHtml(tx.receiptNo)}</b></td>
          <td><b>${escHtml(tx.encodedBy || "Employee")}</b></td>
          <td>${escHtml(tx.owner)}</td>
          <td>${escHtml(tx.fish)}</td>
          <td contenteditable="true" onblur="editSale(${Number(tx.id)},'buyer',this.innerText)"><b>${escHtml(tx.buyer)}</b></td>
          <td contenteditable="true" onblur="editSale(${Number(tx.id)},'boxes',this.innerText)">${escHtml(tx.boxes)}</td>
          <td contenteditable="true" onblur="editSale(${Number(tx.id)},'price',this.innerText)">${money(tx.price)}</td>
          <td>${money(tx.total)}</td>
          <td contenteditable="true" onblur="editSale(${Number(tx.id)},'paid',this.innerText)">${money(tx.paid)}</td>
          <td>${money(tx.balance)}</td>
          <td>${money(tx.commission)}</td>
          <td>${money(tx.ownerNet)}</td>
          <td contenteditable="true" onblur="editStock(${Number(tx.catchId)},this.innerText)">${c ? escHtml(c.boxesLeft) : 0}</td>
          <td><button type="button" class="btn-del" onclick="event.stopPropagation();removeFromLedger(${Number(tx.id)})">×</button></td>
        </tr>
      `;
    }).join("");
  }

  renderSellerDB();
  renderReceiptDB();
  renderSpreadsheetReport();
  if (isOwner()) renderEmployeeAccountsTable();
}

document.addEventListener("keydown", e => {
  if (e.key === "Enter" && document.activeElement && document.activeElement.isContentEditable) {
    e.preventDefault();
    document.activeElement.blur();
  }
});

(async () => {
  await ensureDefaultPins();
  populateLoginEmployees();
  checkQuickQrLogin();
  applyAuthView();
  updateLiveMonitorButton();
  render(false);
  syncCatchDefaults();
  if (currentRole) {
    await loadFromCloud({ silent: false });
    startLiveMonitor();
  }
})();
</script>
</body>
</html>
