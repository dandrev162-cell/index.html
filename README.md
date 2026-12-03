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
        <input id="receiptSearchInput" placeholder="Search by Receipt #, Seller, Buyer, or Fish..." oninput="renderReceiptDB()">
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
        <h2 style="margin:0;">7. Owner Spreadsheet Report <span class="muted">(Owner Only)</span></h2>
        <div class="row" style="margin:0;">
          <input id="reportDateInput" type="date" onchange="renderSpreadsheetReport()" style="max-width:170px;">
          <button type="button" class="btn-warn" onclick="clearReportDate()">All Dates</button>
          <button type="button" class="btn-secondary" onclick="exportSpreadsheetCSV()">📊 Download CSV Spreadsheet</button>
        </div>
      </div>
      <table>
        <thead>
          <tr>
            <th>Receipt #</th>
            <th>Date</th>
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
// Paste your deployed Google Apps Script Web App URL below to enable multi-device sync:
const SYNC_URL = "PASTE_YOUR_WEB_APP_URL_HERE";

const STORAGE_KEY = "fishPortBroker_v14";
const SESSION_KEY = "fishPortBroker_session_v14";
const QR_URL_KEY = "fishPortBroker_qrUrl_v14";
const EMPTY_RECEIPT_MSG = `<span style="color:#64748b;">Select a sale or receipt below to view receipt.</span>`;

let state = {
  sellers
