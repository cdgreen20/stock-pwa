<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />  
  <meta name="apple-mobile-web-app-title" content="StockTracker" />  
  <meta name="theme-color" content="#0f172a" />  
  <title>Stock Tracker PWA</title>  
  <style>  
    :root {  
      --bg: #0f172a;  
      --card: #1e293b;  
      --text: #f8fafc;  
      --muted: #94a3b8;  
      --accent: #38bdf8;  
      --green: #4ade80;  
      --red: #f87171;  
      --border: #334155;  
    }  
    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }  
    body {  
      margin: 0;  
      padding: env(safe-area-inset-top, 20px) 16px env(safe-area-inset-bottom, 24px);  
      background: var(--bg);  
      color: var(--text);  
    }  
    header {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      margin-bottom: 16px;  
    }  
    h1 { font-size: 1.4rem; margin: 0; }  
    button {  
      background: var(--accent);  
      color: #0f172a;  
      border: none;  
      border-radius: 8px;  
      padding: 8px 14px;  
      font-weight: 600;  
      cursor: pointer;  
    }  
    button.secondary {  
      background: var(--border);  
      color: var(--text);  
      padding: 6px 10px;  
    }  
    .card {  
      background: var(--card);  
      border: 1px solid var(--border);  
      border-radius: 14px;  
      padding: 16px;  
      margin-bottom: 14px;  
    }  
    .label { color: var(--muted); font-size: 0.85rem; }  
    .big-num { font-size: 1.8rem; font-weight: 700; margin: 4px 0 10px; }  
    .row {  
      display: flex;  
      justify-content: space-between;  
      align-items: center;  
      padding: 10px 0;  
      border-bottom: 1px solid var(--border);  
    }  
    .row:last-child { border-bottom: none; }  
    .pos { color: var(--green); font-weight: 600; }  
    .neg { color: var(--red); font-weight: 600; }  
    input {  
      width: 100%;  
      padding: 10px;  
      border-radius: 8px;  
      border: 1px solid var(--border);  
      background: var(--bg);  
      color: var(--text);  
      margin-top: 6px;  
      margin-bottom: 10px;  
    }  
    .inline-controls { display: flex; gap: 8px; align-items: center; margin-top: 8px; }  
    .error { color: var(--red); font-size: 0.85rem; margin-top: 8px; }  
  </style>  
</head>  
<body>  
  <header>  
    <h1>Stock Tracker</h1>  
    <button onclick="fetchQuotes()">Refresh</button>  
  </header>  
  
  <!-- Monthly Contribution Plan -->  
  <div class="card">  
    <div class="label">Total Contributed ($20/mo plan)</div>  
    <div class="big-num" id="totalContributed">$20.00</div>  
    <div class="row">  
      <span>Months Invested: <strong id="monthsCount">1</strong></span>  
      <div class="inline-controls">  
        <button class="secondary" onclick="changeMonths(-1)">−</button>  
        <button class="secondary" onclick="changeMonths(1)">+</button>  
      </div>  
    </div>  
  </div>  
  
  <!-- Live Market Watchlist -->  
  <div class="card">  
    <div class="label" style="margin-bottom: 8px;">Live Market Quotes</div>  
    <div id="stockList">Loading watchlist…</div>  
    <div id="errorMsg" class="error"></div>  
  </div>  
  
  <!-- Add Ticker / API Key Settings -->  
  <div class="card">  
    <div class="label">Finnhub API Key (Free at finnhub.io)</div>  
    <input id="apiKeyInput" type="password" placeholder="Paste your Finnhub API key" />  
    <button onclick="saveApiKey()">Save Key & Load Prices</button>  
  
    <hr style="border: 0; border-top: 1px solid var(--border); margin: 16px 0;" />  
  
    <div class="label">Add Stock Symbol (e.g., NVDA, QQQ)</div>  
    <div class="inline-controls">  
      <input id="newSymbol" type="text" placeholder="Ticker symbol" style="margin:0; text-transform: uppercase;" />  
      <button onclick="addSymbol()">Add</button>  
    </div>  
  </div>  
  
  <script>  
    let apiKey = localStorage.getItem("finnhub_key") || "";  
    let months = parseInt(localStorage.getItem("months_invested") || "1", 10);  
    let symbols = JSON.parse(localStorage.getItem("watchlist") || '["VOO", "AAPL", "MSFT"]');  
    const MONTHLY_AMOUNT = 20;  
  
    document.getElementById("apiKeyInput").value = apiKey;  
  
    function updatePlanUI() {  
      document.getElementById("monthsCount").textContent = months;  
      document.getElementById("totalContributed").textContent =  
        `$${(months * MONTHLY_AMOUNT).toFixed(2)}`;  
      localStorage.setItem("months_invested", months);  
    }  
  
    function changeMonths(delta) {  
      months = Math.max(1, months + delta);  
      updatePlanUI();  
    }  
  
    function saveApiKey() {  
      apiKey = document.getElementById("apiKeyInput").value.trim();  
      localStorage.setItem("finnhub_key", apiKey);  
      fetchQuotes();  
    }  
  
    function addSymbol() {  
      const input = document.getElementById("newSymbol");  
      const sym = input.value.trim().toUpperCase();  
      if (sym && !symbols.includes(sym)) {  
        symbols.push(sym);  
        localStorage.setItem("watchlist", JSON.stringify(symbols));  
        input.value = "";  
        fetchQuotes();  
      }  
    }  
  
    async function fetchQuotes() {  
      const listEl = document.getElementById("stockList");  
      const errorEl = document.getElementById("errorMsg");  
      errorEl.textContent = "";  
  
      if (!apiKey) {  
        listEl.innerHTML = `<div class="label">Enter your free Finnhub API key below to load live prices.</div>`;  
        return;  
      }  
  
      listEl.innerHTML = `<div class="label">Fetching live prices…</div>`;  
      let html = "";  
  
      for (const symbol of symbols) {  
        try {  
          const res = await fetch(`https://finnhub.io/api/v1/quote?symbol=${symbol}&token=${apiKey}`);  
          const data = await res.json();  
          if (data.c && data.c > 0) {  
            const pct = data.dp ?? 0;  
            const cls = pct >= 0 ? "pos" : "neg";  
            const sign = pct >= 0 ? "+" : "";  
            html += `  
              <div class="row">  
                <strong>${symbol}</strong>  
                <div style="text-align:right">  
                  <div>$${data.c.toFixed(2)}</div>  
                  <div class="${cls}" style="font-size:0.85rem">${sign}${pct.toFixed(2)}%</div>  
                </div>  
              </div>`;  
          } else {  
            html += `<div class="row"><strong>${symbol}</strong><span class="label">No data</span></div>`;  
          }  
        } catch (err) {  
          errorEl.textContent = `Error loading ${symbol}: ${err.message}`;  
        }  
      }  
  
      listEl.innerHTML = html || `<div class="label">No symbols in watchlist.</div>`;  
    }  
  
    updatePlanUI();  
    fetchQuotes();  
  </script>  
</body>  
</html>  
