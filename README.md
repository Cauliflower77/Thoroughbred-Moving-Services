# Thoroughbred-Moving-Services
Moving Labor Marketplace
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>HT‑AIOS — Thoroughbred Moving Tech Composite v18.9</title>
  <meta name="theme-color" content="#0a102a" />
  <meta name="version" content="v18.9-composite" />
  <style>
    :root{
      --bg:#0a102a; --bg2:#0b1440; --card:#0f1a44; --panel:#0e183f; --ink:#0a0f2a;
      --text:#e7ecff; --muted:#9fb0ff99; --accent:#6ee7ff; --accent2:#74f7c5;
      --ok:#36d399; --warn:#fbbf24; --danger:#f87171; --border:#273261; --chip:#11225b;
      --shadow: 0 12px 40px rgba(0,0,0,.35); --radius:16px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;background:
      radial-gradient(1200px 600px at 10% -10%,#10215f,transparent),
      linear-gradient(180deg,var(--bg) 0%, #0a153a 100%);
      color:var(--text);font:15px/1.5 system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial, "Apple Color Emoji","Segoe UI Emoji"}
    header{position:sticky;top:0;z-index:30;background:rgba(10,16,42,.7);backdrop-filter: blur(10px); border-bottom:1px solid var(--border)}
    nav{max-width:1200px;margin:0 auto;display:flex;align-items:center;gap:16px;padding:12px 16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:36px;height:36px;border-radius:10px;background:conic-gradient(from 200deg at 50% 50%,var(--accent),#77a1ff 30%, #9e7bff 60%, var(--accent2));box-shadow: inset 0 0 18px #ffffff40, 0 6px 18px #0008}
    h1{font-size:18px;margin:0;letter-spacing:.2px}
    .badge{font-size:12px;color:#bcd3ff;background:#0f2558;padding:4px 8px;border:1px solid #28407b;border-radius:999px}
    .tabs{margin-left:auto;display:flex;gap:8px;flex-wrap:wrap}
    .tab{padding:8px 12px;border:1px solid var(--border);color:var(--text);border-radius:10px;background:#0b1440;cursor:pointer;user-select:none}
    .tab.active{background:linear-gradient(180deg,#10215f,#0b1440);box-shadow: inset 0 0 0 1px #2a3d85}

    main{max-width:1200px;margin:20px auto;padding:0 16px 80px}
    .grid{display:grid;grid-template-columns: 1.2fr .8fr;gap:16px}
    .card{background:linear-gradient(180deg,var(--card),#0e1b49);border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow)}
    .card h2{margin:0 0 8px;font-size:18px}
    .card .hd{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid var(--border)}
    .card .bd{padding:16px}
    .muted{color:var(--muted)}

    .row{display:grid;grid-template-columns: repeat(12,1fr);gap:12px}
    .f{display:flex;flex-direction:column;gap:6px}
    .f label{font-size:12px;color:#c7d7ff}
    input,select,textarea{width:100%;background:#0b1440;color:var(--text);border:1px solid #2a3974;border-radius:12px;padding:10px 12px}
    input[type="number"]{appearance:textfield}
    textarea{min-height:84px;resize:vertical}
    .chip{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:999px;border:1px solid #2a3974;background:var(--chip);font-size:12px}
    .btn{border:1px solid #2a3d85;background:linear-gradient(180deg,#16307b,#0f2558);color:#e7ecff;border-radius:12px;padding:10px 14px;cursor:pointer}
    .btn.secondary{background:linear-gradient(180deg,#0d1d52,#0b163d)}
    .btn.ghost{background:transparent}
    .btn:disabled{opacity:.6;cursor:not-allowed}
    .stack{display:flex;gap:8px;flex-wrap:wrap}
    .total{font-size:28px;font-weight:700}
    .kv{display:flex;justify-content:space-between;border-bottom:1px dashed #2a3974;padding:8px 0}

    .notice{background:#081138;border:1px solid #233a78;border-radius:12px;padding:10px 12px}
    .ok{color:var(--ok)} .warn{color:var(--warn)} .danger{color:var(--danger)}

    footer{position:fixed;bottom:0;left:0;right:0;background:rgba(10,16,42,.7);backdrop-filter: blur(8px);border-top:1px solid var(--border)}
    .foot{max-width:1200px;margin:0 auto;padding:10px 16px;display:flex;gap:10px;align-items:center;justify-content:space-between}

    .pill{background:#0d1d52;border:1px solid #2a3d85;border-radius:999px;padding:6px 10px;font-size:12px}
    .hl{background:linear-gradient(90deg, #8ee7ff40, transparent 60%);border-radius:8px}

    .two{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .three{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .four{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}

    .hidden{display:none}
    .small{font-size:12px}
    .center{display:flex;align-items:center;justify-content:center}
  </style>
</head>
<body>
  <header>
    <nav>
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <h1>Thoroughbred Moving Services</h1>
        <span class="badge" id="buildBadge">build v18.9 composite</span>
      </div>
      <div class="tabs" id="tabs">
        <div class="tab active" data-tab="home">Home</div>
        <div class="tab" data-tab="quote">Instant Quote</div>
        <div class="tab" data-tab="book">Book</div>
        <div class="tab" data-tab="provider">Provider</div>
        <div class="tab" data-tab="admin">Admin</div>
        <div class="tab" data-tab="debug">Debug</div>
      </div>
    </nav>
  </header>

  <main>
    <!-- HOME -->
    <section id="home" class="view">
      <div class="grid">
        <div class="card">
          <div class="hd">
            <div>
              <h2>Local pros who show up ready</h2>
              <div class="muted">Serving Dunnellon, Ocala, Gainesville, The Villages, and Central Florida</div>
            </div>
            <div class="stack">
              <span class="chip">Insured</span>
              <span class="chip">Careful and fast</span>
              <span class="chip">Same day when available</span>
            </div>
          </div>
          <div class="bd">
            <div class="two">
              <div>
                <p class="hl">We offer crews of 2, 3, or 4 for load and unload. Pack and unpack available. Cleaning available on request.</p>
                <div class="notice" style="margin-top:10px">
                  <b>Local in town special</b>
                  <div>$499 up to 4 hours labor with 2 men and truck. $150 depot down to reserve.</div>
                  <div class="small muted">Out of town starts at $999 contact for details.</div>
                </div>
                <div class="stack" style="margin-top:12px">
                  <button class="btn" data-goto="quote">Get an instant quote</button>
                  <button class="btn secondary" data-goto="book">Book now</button>
                </div>
              </div>
              <div>
                <div class="card" style="background:#0d1d52;border-color:#2a3d85">
                  <div class="hd"><h2>Today at a glance</h2></div>
                  <div class="bd" id="todayGlance">
                    <div class="kv"><span>Open jobs</span><b id="openJobs">0</b></div>
                    <div class="kv"><span>Crews on duty</span><b id="crewsOn">0</b></div>
                    <div class="kv"><span>Next start</span><b id="nextStart">None</b></div>
                    <div class="kv"><span>Coverage</span><b>GNV OCA DNL VIL</b></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Notes</h2><span class="muted small">Clear terms protect both sides</span></div>
          <div class="bd small">
            <ul>
              <li>Four hour minimum for local special then hourly.</li>
              <li>Depot down is applied to the bill. Non refundable if cancelled same day.</li>
              <li>Truck provided for the local special only. Standard hourly labor is labor only.</li>
              <li>Out of town starts at $999 which covers dispatch and first 50 miles. Contact for a custom quote.</li>
              <li>We do not list storage box services here. If you need storage delivery, ask and we will connect you to a preferred partner flow.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- QUOTE -->
    <section id="quote" class="view hidden">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2>Instant quote</h2><span class="muted small" id="pricingVersion">pricing v1</span></div>
          <div class="bd">
            <form id="qForm" onsubmit="event.preventDefault(); calcQuote();">
              <div class="row">
                <div class="f" style="grid-column: span 4">
                  <label>Service</label>
                  <select id="svc">
                    <option value="labor">Labor only load or unload</option>
                    <option value="pack">Pack or unpack</option>
                    <option value="clean">Cleaning</option>
                    <option value="localSpecial">Local in town special 2 men and truck</option>
                    <option value="out">Out of town trip</option>
                  </select>
                </div>
                <div class="f" style="grid-column: span 4">
                  <label>Crew size</label>
                  <select id="crew">
                    <option>2</option>
                    <option>3</option>
                    <option>4</option>
                  </select>
                </div>
                <div class="f" style="grid-column: span 4">
                  <label>Estimated hours</label>
                  <input type="number" id="hours" min="1" step="1" value="4" />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label>Estimated miles from Dunnellon depot</label>
                  <input type="number" id="miles" min="0" step="1" value="10" />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label>Stairs flights total</label>
                  <input type="number" id="stairs" min="0" step="1" value="0" />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label>Heavy items count</label>
                  <input type="number" id="heavy" min="0" step="1" value="0" />
                </div>
                <div class="f" style="grid-column: span 6">
                  <label>Date</label>
                  <input type="date" id="date" />
                </div>
                <div class="f" style="grid-column: span 6">
                  <label>Start window</label>
                  <select id="window">
                    <option>Morning</option>
                    <option>Midday</option>
                    <option>Afternoon</option>
                  </select>
                </div>
              </div>

              <div class="stack" style="margin:10px 0">
                <label class="chip"><input type="checkbox" id="sameDay"/> <span>Same day</span></label>
                <label class="chip"><input type="checkbox" id="weekend"/> <span>Weekend</span></label>
                <label class="chip"><input type="checkbox" id="needsStorage"/> <span>Also need storage delivery</span></label>
              </div>

              <div class="two">
                <div class="card">
                  <div class="hd"><h2>Estimate</h2></div>
                  <div class="bd" id="est"></div>
                </div>
                <div class="card">
                  <div class="hd"><h2>Next steps</h2></div>
                  <div class="bd">
                    <div class="notice" id="specialMsg" hidden></div>
                    <div class="stack">
                      <button class="btn" type="submit">Calculate</button>
                      <button class="btn secondary" type="button" onclick="copyQuote()">Copy quote</button>
                      <button class="btn ghost" type="button" onclick="window.print()">Print</button>
                    </div>
                  </div>
                </div>
              </div>

            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Policy guardrails</h2></div>
          <div class="bd small">
            <ul>
              <li>Payment due at completion except for depot down to reserve the local special.</li>
              <li>Time billed from arrival to completion. Travel billed when outside core zone.</li>
              <li>Heavy item fee for safes, pianos, gun safes, appliances over 250 lb.</li>
              <li>We can pause to avoid rain when safe. Weather delays do not reduce billable time.</li>
              <li>Customer should secure parking permits when required.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- BOOK -->
    <section id="book" class="view hidden">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2>Book your move</h2><span class="muted small">Fast secure intake</span></div>
          <div class="bd">
            <form id="bForm" onsubmit="event.preventDefault(); makeBooking();">
              <div class="row">
                <div class="f" style="grid-column: span 6"><label>Full name</label><input id="bName" required /></div>
                <div class="f" style="grid-column: span 6"><label>Phone</label><input id="bPhone" required /></div>
                <div class="f" style="grid-column: span 8"><label>Email</label><input id="bEmail" type="email" required /></div>
                <div class="f" style="grid-column: span 4"><label>Crew size</label>
                  <select id="bCrew"><option>2</option><option>3</option><option>4</option></select></div>
                <div class="f" style="grid-column: span 4"><label>Service</label>
                  <select id="bSvc"><option value="labor">Labor only</option><option value="pack">Pack or unpack</option><option value="clean">Cleaning</option><option value="localSpecial">Local in town special</option><option value="out">Out of town</option></select></div>
                <div class="f" style="grid-column: span 4"><label>Date</label><input id="bDate" type="date" required/></div>
                <div class="f" style="grid-column: span 4"><label>Start window</label>
                  <select id="bWin"><option>Morning</option><option>Midday</option><option>Afternoon</option></select></div>
                <div class="f" style="grid-column: span 4"><label>From address</label><input id="bFrom"/></div>
                <div class="f" style="grid-column: span 4"><label>To address</label><input id="bTo"/></div>
                <div class="f" style="grid-column: span 12"><label>Notes</label><textarea id="bNotes" placeholder="Stairs, elevators, heavy items, gate codes"></textarea></div>
              </div>
              <div class="stack" style="margin-top:10px">
                <button class="btn" type="submit">Reserve</button>
                <button class="btn secondary" type="button" onclick="prefillDeposit()">Send $150 depot down link</button>
              </div>
            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>What happens next</h2></div>
          <div class="bd small">
            <ol>
              <li>You receive a confirmation by email and text.</li>
              <li>We assign a 2, 3, or 4 person crew based on your selection.</li>
              <li>Day of service we text when en route with an ETA.</li>
            </ol>
            <div class="notice small">Need storage delivery as well? After you reserve, reply to your confirmation and we will route you to a preferred partner flow that handles that piece smoothly.</div>
          </div>
        </aside>
      </div>
    </section>

    <!-- PROVIDER -->
    <section id="provider" class="view hidden">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2>Provider console</h2><span class="muted small">For crew and dispatch</span></div>
          <div class="bd">
            <div class="two">
              <div>
                <div class="stack">
                  <span class="pill">Clock in <input type="time" id="pIn"> </span>
                  <span class="pill">Clock out <input type="time" id="pOut"> </span>
                  <button class="btn" onclick="logHours()">Log hours</button>
                </div>
                <div class="notice small" style="margin-top:10px" id="hoursLog">No entries</div>
                <h3>Open bookings</h3>
                <div id="pJobs" class="small"></div>
              </div>
              <div>
                <h3>Job note</h3>
                <textarea id="pNote" placeholder="Arrival, completion, issues, customer code"></textarea>
                <div class="stack" style="margin-top:8px">
                  <button class="btn" onclick="saveNote()">Save</button>
                  <button class="btn secondary" onclick="copyNote()">Copy</button>
                </div>
                <div class="small muted" style="margin-top:8px">Do not post customer codes publicly. Use this console only.</div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Reminders</h2></div>
          <div class="bd small">
            <ul>
              <li>Document start and finish time. Take doorway and floor protection photos when needed.</li>
              <li>Use blankets and wrap on wood and glass.</li>
              <li>Confirm owner approval on any items that will not fit or need disassembly.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- ADMIN -->
    <section id="admin" class="view hidden">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2>Admin pricing and policy</h2><span class="muted small">Local storage only in browser</span></div>
          <div class="bd">
            <form id="pForm" onsubmit="event.preventDefault(); savePricing();">
              <div class="three">
                <div class="f"><label>Base dispatch</label><input type="number" id="baseTrip" value="79"/></div>
                <div class="f"><label>Per mile outside core</label><input type="number" id="perMile" value="2"/></div>
                <div class="f"><label>Hourly per mover</label><input type="number" id="hourly" value="55"/></div>
                <div class="f"><label>Minimum hours</label><input type="number" id="minHours" value="2"/></div>
                <div class="f"><label>Stairs per flight</label><input type="number" id="stairsFee" value="20"/></div>
                <div class="f"><label>Heavy item fee</label><input type="number" id="heavyFee" value="45"/></div>
                <div class="f"><label>Same day fee</label><input type="number" id="sameDayFee" value="75"/></div>
                <div class="f"><label>Weekend fee</label><input type="number" id="weekendFee" value="40"/></div>
                <div class="f"><label>Discount percent</label><input type="number" id="discountPct" value="0" step=".01"/></div>
                <div class="f"><label>Tax percent</label><input type="number" id="taxPct" value="0" step=".01"/></div>
                <div class="f"><label>Local special flat</label><input type="number" id="localFlat" value="499"/></div>
                <div class="f"><label>Local special hours</label><input type="number" id="localHours" value="4"/></div>
                <div class="f"><label>Deposit down</label><input type="number" id="depositDown" value="150"/></div>
                <div class="f"><label>Out of town base</label><input type="number" id="outBase" value="999"/></div>
                <div class="f"><label>Out included miles</label><input type="number" id="outMiles" value="50"/></div>
              </div>
              <div class="stack" style="margin-top:10px">
                <button class="btn" type="submit">Save</button>
                <button class="btn secondary" type="button" onclick="resetPricing()">Reset defaults</button>
                <button class="btn ghost" type="button" onclick="exportSettings()">Export settings</button>
                <input type="file" id="importFile" accept="application/json" style="display:none"/>
                <button class="btn ghost" type="button" onclick="document.getElementById('importFile').click()">Import settings</button>
              </div>
            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Legal notes</h2></div>
          <div class="bd small">
            <ul>
              <li>This is an estimate engine. Final bill may adjust to actual time and travel.</li>
              <li>No scraping or automated access of partner portals from here. Links only.</li>
              <li>Customer data remains on device unless you export it.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- DEBUG -->
    <section id="debug" class="view hidden">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2>Debug and tools</h2><span class="muted small">For owner only</span></div>
          <div class="bd">
            <div class="two">
              <div>
                <h3>Data</h3>
                <div class="stack">
                  <button class="btn" onclick="downloadFile('bookings.json', JSON.stringify(state.bookings,null,2))">Download bookings</button>
                  <button class="btn secondary" onclick="downloadFile('pricing.json', localStorage.getItem('pricing')||'{}')">Download pricing</button>
                  <button class="btn ghost" onclick="localStorage.clear(); alert('Local storage cleared')">Clear storage</button>
                </div>
                <h3 style="margin-top:18px">Reveal partner hub</h3>
                <div class="stack"><button class="btn" onclick="revealPartners()">Open</button></div>
              </div>
              <div>
                <h3>Quiet boost</h3>
                <div class="small muted">This page tags your quote copies with UTM and job notes that make intake faster when you route to a partner flow. No external calls.</div>
                <div class="notice small" id="tagStatus">Tags ready</div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card" id="partners" style="display:none">
          <div class="hd"><h2>Preferred partner hub</h2><span class="muted small">Links open in a new tab</span></div>
          <div class="bd small">
            <p>When a customer needs storage delivery, send them here. These links carry tracking parameters and copyable intake blurbs. Replace placeholders with your actual profile links.</p>
            <div class="two">
              <div class="card">
                <div class="hd"><h2>Gainesville</h2></div>
                <div class="bd">
                  <a class="btn" target="_blank" id="mhGnv" href="#">Open Gainesville profile</a>
                  <textarea id="mhGnvNote" class="small" style="margin-top:8px" readonly></textarea>
                </div>
              </div>
              <div class="card">
                <div class="hd"><h2>Ocala</h2></div>
                <div class="bd">
                  <a class="btn" target="_blank" id="mhOca" href="#">Open Ocala profile</a>
                  <textarea id="mhOcaNote" class="small" style="margin-top:8px" readonly></textarea>
                </div>
              </div>
            </div>
            <div class="notice small" style="margin-top:8px">Set your real links in Admin Export file under key <code>mhLinks</code> or by calling <code>setMhLinks()</code> in console.</div>
          </div>
        </aside>
      </div>
    </section>

  </main>

  <footer>
    <div class="foot">
      <div class="stack small">
        <span class="muted">HT‑AIOS Composite</span>
        <span class="pill">v18.9</span>
        <span class="pill">Owner pro mode <input type="checkbox" id="proToggle"></span>
      </div>
      <div class="stack small">
        <a class="pill" href="#" onclick="window.scrollTo({top:0,behavior:'smooth'})">Top</a>
        <a class="pill" href="#" onclick="location.hash='quote'">Quote</a>
        <a class="pill" href="#" onclick="location.hash='book'">Book</a>
      </div>
    </div>
  </footer>

  <script>
    const $ = sel => document.querySelector(sel);
    const $$ = sel => Array.from(document.querySelectorAll(sel));

    const state = {
      bookings: JSON.parse(localStorage.getItem('bookings')||'[]'),
      pricing: loadPricing(),
    };

    function loadPricing(){
      const d = {
        baseTrip:79, perMile:2, hourlyPerMover:55, minHours:2,
        stairsPerFlight:20, heavyItem:45, sameDayFee:75, weekendFee:40,
        discountPct:0, taxPct:0,
        localFlat:499, localHours:4, depositDown:150,
        outBase:999, outMiles:50,
        mhLinks:{ gnv:"https://example.com/your-movinghelper-gainesville", oca:"https://example.com/your-movinghelper-ocala" }
      };
      try { return Object.assign(d, JSON.parse(localStorage.getItem('pricing')||'{}')); } catch(e){ return d; }
    }

    function savePricing(){
      const p = state.pricing;
      p.baseTrip = num('#baseTrip');
      p.perMile = num('#perMile');
      p.hourlyPerMover = num('#hourly');
      p.minHours = num('#minHours');
      p.stairsPerFlight = num('#stairsFee');
      p.heavyItem = num('#heavyFee');
      p.sameDayFee = num('#sameDayFee');
      p.weekendFee = num('#weekendFee');
      p.discountPct = num('#discountPct');
      p.taxPct = num('#taxPct');
      p.localFlat = num('#localFlat');
      p.localHours = num('#localHours');
      p.depositDown = num('#depositDown');
      p.outBase = num('#outBase');
      p.outMiles = num('#outMiles');
      localStorage.setItem('pricing', JSON.stringify(p));
      $('#pricingVersion').textContent = 'pricing saved ' + new Date().toLocaleString();
      alert('Saved');
      updateMhUi();
    }

    function resetPricing(){ localStorage.removeItem('pricing'); state.pricing = loadPricing(); fillAdmin(); alert('Defaults restored'); updateMhUi(); }

    function fillAdmin(){
      const p = state.pricing;
      set('#baseTrip', p.baseTrip); set('#perMile', p.perMile); set('#hourly', p.hourlyPerMover);
      set('#minHours', p.minHours); set('#stairsFee', p.stairsPerFlight); set('#heavyFee', p.heavyItem);
      set('#sameDayFee', p.sameDayFee); set('#weekendFee', p.weekendFee); set('#discountPct', p.discountPct); set('#taxPct', p.taxPct);
      set('#localFlat', p.localFlat); set('#localHours', p.localHours); set('#depositDown', p.depositDown);
      set('#outBase', p.outBase); set('#outMiles', p.outMiles);
    }

    function num(sel){ return Math.max(0, Number($(sel).value||0)); }
    function set(sel, v){ $(sel).value = v; }

    function clamp(x,min,max){ return Math.min(Math.max(x,min),max); }

    function money(n){ return '$' + (Math.round(n*100)/100).toFixed(2); }

    function ServiceLabel(code){
      return ({ labor:'Labor only', pack:'Pack or unpack', clean:'Cleaning', localSpecial:'Local in town special', out:'Out of town' })[code]||code;
    }

    function computeTotals(form, p){
      const svc = form.svc;
      const crew = form.crew;
      const hours = Math.max(p.minHours, form.hours);
      const travel = Math.max(0, form.miles) * p.perMile + p.baseTrip;
      const stairs = Math.max(0, form.stairs) * p.stairsPerFlight;
      const heavy = Math.max(0, form.heavy) * p.heavyItem;
      const flags = (form.sameDay? p.sameDayFee:0) + (form.weekend? p.weekendFee:0);

      let labor = crew * p.hourlyPerMover * hours;
      let special = 0;

      if(svc==='localSpecial'){
        special = p.localFlat; // covers truck and 2 movers up to localHours
        // If crew bigger than 2, add the extra mover hours at hourly rate beyond included two
        const includedMovers = 2; const extraMovers = Math.max(0, crew - includedMovers);
        const extraHours = Math.max(0, hours - p.localHours); // regular hourly for any time beyond included hours for all movers
        labor = 0; // included inside special flat for first two movers and included hours
        if(extraMovers>0){ labor += extraMovers * p.hourlyPerMover * hours; }
        if(extraHours>0){ labor += includedMovers * p.hourlyPerMover * extraHours + extraMovers * p.hourlyPerMover * extraHours; }
      }

      if(svc==='out'){
        // Out of town base covers dispatch and first outMiles
        const extraMiles = Math.max(0, form.miles - p.outMiles);
        const outTravel = p.outBase + extraMiles * p.perMile;
        return finalize(outTravel + labor + stairs + heavy + flags, p.discountPct, p.taxPct, {travel: outTravel, labor, stairs, heavy, flags, special:0});
      }

      return finalize(travel + labor + stairs + heavy + flags + special, p.discountPct, p.taxPct, {travel, labor, stairs, heavy, flags, special});
    }

    function finalize(sub, discPct, taxPct, parts){
      const discount = sub * clamp(discPct,0,1);
      const taxed = (sub - discount) * (1 + clamp(taxPct,0,1));
      const total = Math.round(taxed*100)/100;
      return { total, parts, discount, tax: taxed - (sub - discount), sub };
    }

    function calcQuote(){
      const p = state.pricing;
      const form = {
        svc: $('#svc').value,
        crew: Number($('#crew').value),
        hours: Number($('#hours').value||0),
        miles: Number($('#miles').value||0),
        stairs: Number($('#stairs').value||0),
        heavy: Number($('#heavy').value||0),
        sameDay: $('#sameDay').checked,
        weekend: $('#weekend').checked,
      };

      const res = computeTotals(form, p);
      const parts = res.parts;

      const rows = [
        ['Dispatch and travel', parts.travel],
        ['Labor', parts.labor],
        ['Stairs', parts.stairs],
        ['Heavy items', parts.heavy],
        ['Same day or weekend', parts.flags],
        ['Local special flat', parts.special]
      ]
      .filter(x=>x[1]>0)
      .map(([k,v])=>`<div class="kv"><span>${k}</span><b>${money(v)}</b></div>`)
      .join('');

      const svcLabel = ServiceLabel(form.svc);

      $('#est').innerHTML = `
        <div class="kv"><span class="muted">Service</span><b>${svcLabel} • Crew ${form.crew}</b></div>
        ${rows}
        <div class="kv"><span>Discount</span><b>${res.discount?('-'+money(res.discount)):'$0.00'}</b></div>
        <div class="kv"><span>Tax</span><b>${money(res.tax)}</b></div>
        <div class="kv" style="border-bottom:none"><span class="total">Total estimate</span><span class="total">${money(res.total)}</span></div>
      `;

      const specialMsg = $('#specialMsg');
      specialMsg.hidden = true;

      if($('#svc').value==='localSpecial'){
        specialMsg.hidden = false;
        specialMsg.innerHTML = `Reserve with a ${money(p.depositDown)} depot down. Includes ${p.localHours} hours with 2 movers and truck. Time beyond that is billed hourly.`;
      }

      const needsStorage = $('#needsStorage').checked;
      if(needsStorage){
        specialMsg.hidden = false;
        specialMsg.innerHTML = `You noted storage delivery. After you reserve we will route you to our preferred partner flow for storage delivery. This keeps things smooth.`;
      }

      // Tag last quote for partner routing speed
      localStorage.setItem('lastQuote', JSON.stringify({form, res, at:Date.now()}));
    }

    function copyQuote(){
      const t = document.createElement('textarea');
      const p = state.pricing;
      const last = JSON.parse(localStorage.getItem('lastQuote')||'null');
      if(!last){ alert('Calculate first'); return; }
      const f = last.form; const r = last.res;
      const tag = `utm_source=site&utm_medium=quote&utm_campaign=ht_${new Date().toISOString().slice(0,10)}`;
      t.value = [
        `Service: ${ServiceLabel(f.svc)} | Crew ${f.crew}`,
        `Hours: ${f.hours} | Miles: ${f.miles}`,
        `Stairs: ${f.stairs} | Heavy: ${f.heavy}`,
        `Same day: ${f.sameDay?'Yes':'No'} | Weekend: ${f.weekend?'Yes':'No'}`,
        `Estimate: ${money(r.total)}`,
        `Deposit to reserve local special: ${money(p.depositDown)}`,
        `Tag: ${tag}`
      ].join('\n');
      document.body.appendChild(t); t.select(); document.execCommand('copy'); t.remove();
      $('#tagStatus').textContent = 'Quote copied with tracking tag';
      alert('Copied');
    }

    function makeBooking(){
      const b = {
        name: $('#bName').value.trim(), phone: $('#bPhone').value.trim(), email: $('#bEmail').value.trim(),
        crew: Number($('#bCrew').value), svc: $('#bSvc').value, date: $('#bDate').value, window: $('#bWin').value,
        from: $('#bFrom').value.trim(), to: $('#bTo').value.trim(), notes: $('#bNotes').value.trim(),
        at: Date.now(), id: 'B' + Math.random().toString(36).slice(2,8).toUpperCase()
      };
      state.bookings.push(b);
      localStorage.setItem('bookings', JSON.stringify(state.bookings));
      alert('Reserved ' + b.id);
      renderProvider();
    }

    function prefillDeposit(){
      const p = state.pricing;
      const msg = `To reserve the local special, pay the depot down of ${money(p.depositDown)}. Reply DONE after payment.`;
      navigator.clipboard.writeText(msg).then(()=>alert('Deposit message copied')); 
    }

    function renderProvider(){
      const jobs = state.bookings.slice(-10).reverse().map(b=>{
        return `<div class="notice" style="margin-top:8px">
          <div><b>${b.name}</b> • ${ServiceLabel(b.svc)} • Crew ${b.crew}</div>
          <div class="small muted">${b.date||'TBD'} ${b.window||''} • ${b.from||''} → ${b.to||''}</div>
          <div class="small">Notes: ${b.notes||'None'}</div>
          <div class="small">Code: ${b.id}</div>
        </div>`
      }).join('') || '<div class="muted small">No bookings yet</div>';
      $('#pJobs').innerHTML = jobs;

      // Home glance
      $('#openJobs').textContent = state.bookings.length;
      $('#crewsOn').textContent = Math.min(state.bookings.length, 3);
      const next = state.bookings.at(-1);
      $('#nextStart').textContent = next? (next.date||'TBD') + ' ' + (next.window||''): 'None';
    }

    function logHours(){
      const i = $('#pIn').value || '08:00';
      const o = $('#pOut').value || '17:00';
      const txt = `Crew hours logged ${i} to ${o} on ${new Date().toLocaleDateString()}`;
      $('#hoursLog').textContent = txt;
      navigator.clipboard.writeText(txt);
    }

    function saveNote(){ const v = $('#pNote').value.trim(); if(!v) return; localStorage.setItem('lastNote', v); alert('Saved'); }
    function copyNote(){ const v = localStorage.getItem('lastNote')||''; if(!v) { alert('Save a note first'); return;} navigator.clipboard.writeText(v).then(()=>alert('Copied')); }

    function downloadFile(name, text){
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([text], {type:'application/json'}));
      a.download = name; a.click(); URL.revokeObjectURL(a.href);
    }

    // Import settings
    document.getElementById('importFile').addEventListener('change', (e)=>{
      const file = e.target.files[0]; if(!file) return;
      const fr = new FileReader();
      fr.onload = () => { try{ localStorage.setItem('pricing', fr.result); state.pricing = loadPricing(); fillAdmin(); updateMhUi(); alert('Imported'); } catch(err){ alert('Invalid file'); } };
      fr.readAsText(file);
    });

    function exportSettings(){ downloadFile('pricing.json', JSON.stringify(state.pricing,null,2)); }

    function revealPartners(){ $('#partners').style.display = 'block'; updateMhUi(); }

    function setMhLinks(obj){ state.pricing.mhLinks = Object.assign(state.pricing.mhLinks||{}, obj||{}); localStorage.setItem('pricing', JSON.stringify(state.pricing)); updateMhUi(); }

    function updateMhUi(){
      const {mhLinks} = state.pricing;
      const tag = '?utm_source=site&utm_medium=partner_hub&utm_campaign=ht_ref';
      const g = (mhLinks.gnv||'#') + tag; const o = (mhLinks.oca||'#') + tag;
      const last = JSON.parse(localStorage.getItem('lastQuote')||'null');
      const blurb = (city) => {
        const base = `Referral from Thoroughbred site for storage delivery in ${city}. We are handling labor and customer wants smooth storage handling. Please prioritize.`;
        const q = last? ` Quote ${ServiceLabel(last.form.svc)} crew ${last.form.crew} hours ${last.form.hours} miles ${last.form.miles} est ${money(last.res.total)}.`:'';
        const id = state.bookings.at(-1)?.id || 'N A';
        return base + q + ` Job code ${id}.`;
      };
      const gEl = $('#mhGnv'); if(gEl){ gEl.href = g; }
      const oEl = $('#mhOca'); if(oEl){ oEl.href = o; }
      const gn = $('#mhGnvNote'); if(gn){ gn.value = blurb('Gainesville'); }
      const on = $('#mhOcaNote'); if(on){ on.value = blurb('Ocala'); }
    }

    // Tab router
    function showTab(name){
      $$('.view').forEach(v=>v.classList.add('hidden'));
      $('#' + name).classList.remove('hidden');
      $$('#tabs .tab').forEach(t=>t.classList.toggle('active', t.dataset.tab===name));
      location.hash = name;
    }
    $$('#tabs .tab').forEach(t=> t.addEventListener('click', ()=> showTab(t.dataset.tab)));

    // hash routing and pro toggle
    window.addEventListener('hashchange', ()=>{ const h = location.hash.replace('#','')||'home'; if($('#'+h)) showTab(h); });
    $('#proToggle').addEventListener('change', (e)=>{ if(e.target.checked) revealPartners(); else $('#partners').style.display='none'; });

    // boot
    (function boot(){
      fillAdmin(); renderProvider(); updateMhUi();
      const h = location.hash.replace('#','')||'home'; showTab(h);
      // set default date two days out
      const d = new Date(); d.setDate(d.getDate()+2);
      const iso = d.toISOString().slice(0,10);
      if($('#date')) $('#date').value = iso; if($('#bDate')) $('#bDate').value = iso;

      // quick access to partner hub with ?pro=1
      const params = new URLSearchParams(location.search); if(params.get('pro')) { $('#proToggle').checked = true; revealPartners(); }
    })();
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Thoroughbred Moving — HT AIOS v19</title>
  <meta name="description" content="Instant quotes and booking for Thoroughbred Moving. Crews of 2, 3, or 4. Serving Dunnellon, Ocala, Gainesville, The Villages, and Central Florida." />
  <meta name="theme-color" content="#0a102a" />
  <meta name="version" content="v19.0" />
  <link rel="canonical" href="/" />
  <meta property="og:title" content="Thoroughbred Moving — Instant Quote" />
  <meta property="og:description" content="Fast quotes. Easy booking. Reliable local movers in Central Florida." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="/" />
  <meta property="og:image" content="/og.png" />
  <meta name="twitter:card" content="summary_large_image" />
  
  <style>
    :root{
      --bg:#0a102a; --bg2:#0b1440; --card:#0f1a44; --panel:#0e183f; --ink:#0a0f2a;
      --text:#e7ecff; --muted:#9fb0ff99; --accent:#6ee7ff; --accent2:#74f7c5;
      --ok:#36d399; --warn:#fbbf24; --danger:#f87171; --border:#273261; --chip:#11225b;
      --shadow: 0 12px 40px rgba(0,0,0,.35); --radius:16px; --focus:#7dd3fc;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;background:
      radial-gradient(1200px 600px at 10% -10%,#10215f,transparent),
      linear-gradient(180deg,var(--bg) 0%, #0a153a 100%);
      color:var(--text); font:15px/1.5 system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial, "Apple Color Emoji","Segoe UI Emoji"}
    a{color:inherit}
    
    /* Layout */
    header{position:sticky;top:0;z-index:50;background:rgba(10,16,42,.7);backdrop-filter: blur(10px); border-bottom:1px solid var(--border)}
    nav{max-width:1200px;margin:0 auto;display:flex;align-items:center;gap:16px;padding:12px 16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:36px;height:36px;border-radius:10px;background:conic-gradient(from 200deg at 50% 50%,var(--accent),#77a1ff 30%, #9e7bff 60%, var(--accent2));box-shadow: inset 0 0 18px #ffffff40, 0 6px 18px #0008}
    h1{font-size:18px;margin:0;letter-spacing:.2px}
    .badge{font-size:12px;color:#bcd3ff;background:#0f2558;padding:4px 8px;border:1px solid #28407b;border-radius:999px}
    .tabs{margin-left:auto;display:flex;gap:8px;flex-wrap:wrap}
    .tab{padding:8px 12px;border:1px solid var(--border);color:var(--text);border-radius:10px;background:#0b1440;cursor:pointer;user-select:none}
    .tab[aria-selected="true"], .tab.active{background:linear-gradient(180deg,#10215f,#0b1440);box-shadow: inset 0 0 0 1px #2a3d85}
    .tab:focus-visible{outline:2px solid var(--focus);outline-offset:2px}

    main{max-width:1200px;margin:20px auto;padding:0 16px 96px}
    .grid{display:grid;grid-template-columns: 1.2fr .8fr;gap:16px}
    .card{background:linear-gradient(180deg,var(--card),#0e1b49);border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow)}
    .card h2{margin:0 0 8px;font-size:18px}
    .card .hd{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid var(--border)}
    .card .bd{padding:16px}
    .muted{color:var(--muted)}

    .row{display:grid;grid-template-columns: repeat(12,1fr);gap:12px}
    .f{display:flex;flex-direction:column;gap:6px}
    .f label{font-size:12px;color:#c7d7ff}
    input,select,textarea{width:100%;background:#0b1440;color:var(--text);border:1px solid #2a3974;border-radius:12px;padding:10px 12px}
    input[type="number"]{appearance:textfield}
    textarea{min-height:84px;resize:vertical}
    .chip{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:999px;border:1px solid #2a3974;background:var(--chip);font-size:12px}
    .btn{border:1px solid #2a3d85;background:linear-gradient(180deg,#16307b,#0f2558);color:#e7ecff;border-radius:12px;padding:10px 14px;cursor:pointer}
    .btn.secondary{background:linear-gradient(180deg,#0d1d52,#0b163d)}
    .btn.ghost{background:transparent}
    .btn:disabled{opacity:.6;cursor:not-allowed}
    .stack{display:flex;gap:8px;flex-wrap:wrap}
    .total{font-size:28px;font-weight:700}
    .kv{display:flex;justify-content:space-between;border-bottom:1px dashed #2a3974;padding:8px 0}

    .notice{background:#081138;border:1px solid #233a78;border-radius:12px;padding:10px 12px}
    .ok{color:var(--ok)} .warn{color:var(--warn)} .danger{color:var(--danger)}

    footer{position:fixed;bottom:0;left:0;right:0;background:rgba(10,16,42,.7);backdrop-filter: blur(8px);border-top:1px solid var(--border)}
    .foot{max-width:1200px;margin:0 auto;padding:10px 16px;display:flex;gap:10px;align-items:center;justify-content:space-between}

    .pill{background:#0d1d52;border:1px solid #2a3d85;border-radius:999px;padding:6px 10px;font-size:12px}
    .hl{background:linear-gradient(90deg, #8ee7ff40, transparent 60%);border-radius:8px}

    .two{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .three{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .four{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}

    .hidden{display:none}
    .small{font-size:12px}
    .center{display:flex;align-items:center;justify-content:center}

    /* Responsive */
    @media (max-width: 980px){ .grid{grid-template-columns:1fr} .tabs{gap:6px} }
    @media (prefers-reduced-motion: reduce){ *{scroll-behavior:auto; animation:none; transition:none} }

    /* Print: keep quote clean */
    @media print{ header, footer, #provider, #admin, #debug, .tabs { display:none !important } body{background:#fff; color:#000} .card{box-shadow:none; border-color:#ccc} }
  </style>

  <!-- LocalBusiness schema for SEO -->
  <script type="application/ld+json" id="schema">
  {
    "@context": "https://schema.org",
    "@type": "MovingCompany",
    "name": "Thoroughbred Moving Services",
    "areaServed": ["Dunnellon","Ocala","Gainesville","The Villages","Central Florida"],
    "telephone": "+1-352-000-0000",
    "url": "https://example.com",
    "priceRange": "$$",
    "image": "/og.png",
    "address": {"@type":"PostalAddress","addressLocality":"Dunnellon","addressRegion":"FL"}
  }
  </script>
</head>
<body>
  <a href="#main" class="pill" style="position:absolute;left:-9999px" id="skip">Skip to content</a>
  <header>
    <nav role="navigation" aria-label="Main">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <h1>Thoroughbred Moving</h1>
        <span class="badge" id="buildBadge" aria-live="polite">build v19</span>
      </div>
      <div class="tabs" id="tabs" role="tablist">
        <button class="tab active" role="tab" aria-selected="true" data-tab="home">Home</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="quote">Instant Quote</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="book">Book</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="provider">Provider</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="admin">Admin</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="debug">Debug</button>
      </div>
    </nav>
  </header>

  <main id="main" tabindex="-1">
    <!-- HOME -->
    <section id="home" class="view" aria-labelledby="homeTitle">
      <div class="grid">
        <div class="card" aria-describedby="homeBlurb">
          <div class="hd">
            <div>
              <h2 id="homeTitle">Local pros who show up ready</h2>
              <div class="muted">Dunnellon, Ocala, Gainesville, The Villages, and Central Florida</div>
            </div>
            <div class="stack" aria-label="Trust markers">
              <span class="chip">Insured</span>
              <span class="chip">Careful and fast</span>
              <span class="chip">Same day when available</span>
            </div>
          </div>
          <div class="bd" id="homeBlurb">
            <div class="two">
              <div>
                <p class="hl">Crews of 2, 3, or 4 for load and unload. Pack and unpack offered. Cleaning on request.</p>
                <div class="notice" style="margin-top:10px">
                  <b>Local in town special</b>
                  <div>$499 up to 4 hours labor with 2 men and truck. $150 depot down to reserve.</div>
                  <div class="small muted">Out of town starts at $999. Ask for details.</div>
                </div>
                <div class="stack" style="margin-top:12px">
                  <button class="btn" data-goto="quote">Get an instant quote</button>
                  <button class="btn secondary" data-goto="book">Book now</button>
                </div>
              </div>
              <div>
                <div class="card" style="background:#0d1d52;border-color:#2a3d85">
                  <div class="hd"><h2>Today at a glance</h2></div>
                  <div class="bd" id="todayGlance">
                    <div class="kv"><span>Open jobs</span><b id="openJobs">0</b></div>
                    <div class="kv"><span>Crews on duty</span><b id="crewsOn">0</b></div>
                    <div class="kv"><span>Next start</span><b id="nextStart">None</b></div>
                    <div class="kv"><span>Coverage</span><b>GNV OCA DNL VIL</b></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card" aria-label="Notes">
          <div class="hd"><h2>Notes</h2><span class="muted small">Clear terms protect both sides</span></div>
          <div class="bd small">
            <ul>
              <li>Four hour minimum for local special then hourly.</li>
              <li>Depot down is applied to the bill. Non refundable if cancelled the same day.</li>
              <li>Truck included for the local special only. Standard hourly labor is labor only.</li>
              <li>Out of town starts at $999 which covers dispatch and first 50 miles. Ask for a custom quote.</li>
              <li>We do not list storage box services here. If you need storage delivery, ask and we will connect you to a preferred partner flow.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- QUOTE -->
    <section id="quote" class="view hidden" aria-labelledby="quoteTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="quoteTitle">Instant quote</h2><span class="muted small" id="pricingVersion">pricing v1</span></div>
          <div class="bd">
            <form id="qForm" onsubmit="event.preventDefault(); calcQuote();" novalidate>
              <div class="row">
                <div class="f" style="grid-column: span 4">
                  <label for="svc">Service</label>
                  <select id="svc" required>
                    <option value="labor">Labor only load or unload</option>
                    <option value="pack">Pack or unpack</option>
                    <option value="clean">Cleaning</option>
                    <option value="localSpecial">Local in town special 2 men and truck</option>
                    <option value="out">Out of town trip</option>
                  </select>
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="crew">Crew size</label>
                  <select id="crew" required>
                    <option>2</option>
                    <option>3</option>
                    <option>4</option>
                  </select>
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="hours">Estimated hours</label>
                  <input type="number" id="hours" min="1" step="1" value="4" required />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="miles">Estimated miles from Dunnellon depot</label>
                  <input type="number" id="miles" min="0" step="1" value="10" required />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="stairs">Stairs flights total</label>
                  <input type="number" id="stairs" min="0" step="1" value="0" />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="heavy">Heavy items count</label>
                  <input type="number" id="heavy" min="0" step="1" value="0" />
                </div>
                <div class="f" style="grid-column: span 6">
                  <label for="date">Date</label>
                  <input type="date" id="date" required />
                </div>
                <div class="f" style="grid-column: span 6">
                  <label for="window">Start window</label>
                  <select id="window" required>
                    <option>Morning</option>
                    <option>Midday</option>
                    <option>Afternoon</option>
                  </select>
                </div>
              </div>

              <div class="stack" style="margin:10px 0">
                <label class="chip"><input type="checkbox" id="sameDay"/> <span>Same day</span></label>
                <label class="chip"><input type="checkbox" id="weekend"/> <span>Weekend</span></label>
                <label class="chip"><input type="checkbox" id="needsStorage"/> <span>Also need storage delivery</span></label>
                <label class="chip"><span>Promo</span> <input id="promo" placeholder="code" style="width:110px"></label>
              </div>

              <div class="two">
                <div class="card" aria-live="polite">
                  <div class="hd"><h2>Estimate</h2></div>
                  <div class="bd" id="est"></div>
                </div>
                <div class="card">
                  <div class="hd"><h2>Next steps</h2></div>
                  <div class="bd">
                    <div class="notice" id="specialMsg" hidden></div>
                    <div class="stack">
                      <button class="btn" type="submit">Calculate</button>
                      <button class="btn secondary" type="button" id="copyBtn">Copy quote</button>
                      <button class="btn ghost" type="button" onclick="window.print()">Print</button>
                    </div>
                  </div>
                </div>
              </div>

            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Policy guardrails</h2></div>
          <div class="bd small">
            <ul>
              <li>Payment due at completion except for depot down to reserve the local special.</li>
              <li>Time billed from arrival to completion. Travel billed when outside core zone.</li>
              <li>Heavy item fee for safes, pianos, gun safes, appliances over 250 lb.</li>
              <li>We can pause to avoid rain when safe. Weather delays do not reduce billable time.</li>
              <li>Customer should secure parking permits when required.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- BOOK -->
    <section id="book" class="view hidden" aria-labelledby="bookTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="bookTitle">Book your move</h2><span class="muted small">Fast secure intake</span></div>
          <div class="bd">
            <form id="bForm" onsubmit="event.preventDefault(); makeBooking();" novalidate>
              <div class="row">
                <div class="f" style="grid-column: span 6"><label for="bName">Full name</label><input id="bName" autocomplete="name" required /></div>
                <div class="f" style="grid-column: span 6"><label for="bPhone">Phone</label><input id="bPhone" inputmode="tel" autocomplete="tel" placeholder="(555) 555 5555" required /></div>
                <div class="f" style="grid-column: span 8"><label for="bEmail">Email</label><input id="bEmail" type="email" autocomplete="email" required/></div>
                <div class="f" style="grid-column: span 4"><label for="bCrew">Crew size</label>
                  <select id="bCrew"><option>2</option><option>3</option><option>4</option></select></div>
                <div class="f" style="grid-column: span 4"><label for="bSvc">Service</label>
                  <select id="bSvc"><option value="labor">Labor only</option><option value="pack">Pack or unpack</option><option value="clean">Cleaning</option><option value="localSpecial">Local in town special</option><option value="out">Out of town</option></select></div>
                <div class="f" style="grid-column: span 4"><label for="bDate">Date</label><input id="bDate" type="date" required/></div>
                <div class="f" style="grid-column: span 4"><label for="bWin">Start window</label>
                  <select id="bWin"><option>Morning</option><option>Midday</option><option>Afternoon</option></select></div>
                <div class="f" style="grid-column: span 6"><label for="bFrom">From address</label><input id="bFrom" autocomplete="address-line1"/></div>
                <div class="f" style="grid-column: span 6"><label for="bTo">To address</label><input id="bTo" autocomplete="address-line1"/></div>
                <div class="f" style="grid-column: span 12"><label for="bNotes">Notes</label><textarea id="bNotes" placeholder="Stairs, elevators, heavy items, gate codes"></textarea></div>
              </div>
              <div class="stack" style="margin-top:10px">
                <button class="btn" type="submit">Reserve</button>
                <button class="btn secondary" type="button" id="depositBtn">Send $150 depot down link</button>
              </div>
              <p class="small muted" id="bookHint"></p>
            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>What happens next</h2></div>
          <div class="bd small">
            <ol>
              <li>You receive a confirmation by email and text.</li>
              <li>We assign a 2, 3, or 4 person crew based on your selection.</li>
              <li>Day of service we text when en route with an ETA.</li>
            </ol>
            <div class="notice small">Need storage delivery as well? After you reserve, reply to your confirmation and we will route you to a partner flow that handles that piece smoothly.</div>
          </div>
        </aside>
      </div>
    </section>

    <!-- PROVIDER -->
    <section id="provider" class="view hidden" aria-labelledby="provTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="provTitle">Provider console</h2><span class="muted small">For crew and dispatch</span></div>
          <div class="bd">
            <div class="two">
              <div>
                <div class="stack" aria-label="Clock">
                  <span class="pill">Clock in <input type="time" id="pIn"> </span>
                  <span class="pill">Clock out <input type="time" id="pOut"> </span>
                  <button class="btn" id="logBtn">Log hours</button>
                </div>
                <div class="notice small" style="margin-top:10px" id="hoursLog" aria-live="polite">No entries</div>
                <h3>Open bookings</h3>
                <div id="pJobs" class="small"></div>
              </div>
              <div>
                <h3>Job note</h3>
                <textarea id="pNote" placeholder="Arrival, completion, issues, customer code"></textarea>
                <div class="stack" style="margin-top:8px">
                  <button class="btn" id="saveNoteBtn">Save</button>
                  <button class="btn secondary" id="copyNoteBtn">Copy</button>
                </div>
                <div class="small muted" style="margin-top:8px">Do not post customer codes publicly. Use this console only.</div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Reminders</h2></div>
          <div class="bd small">
            <ul>
              <li>Document start and finish time. Take doorway and floor protection photos when needed.</li>
              <li>Use blankets and wrap on wood and glass.</li>
              <li>Confirm owner approval on any items that will not fit or need disassembly.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- ADMIN -->
    <section id="admin" class="view hidden" aria-labelledby="adminTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="adminTitle">Admin pricing and policy</h2><span class="muted small">Local storage only in browser</span></div>
          <div class="bd">
            <form id="pForm" onsubmit="event.preventDefault(); savePricing();">
              <div class="three">
                <div class="f"><label for="baseTrip">Base dispatch</label><input type="number" id="baseTrip" value="79"/></div>
                <div class="f"><label for="perMile">Per mile outside core</label><input type="number" id="perMile" value="2"/></div>
                <div class="f"><label for="hourly">Hourly per mover</label><input type="number" id="hourly" value="55"/></div>
                <div class="f"><label for="minHours">Minimum hours</label><input type="number" id="minHours" value="2"/></div>
                <div class="f"><label for="stairsFee">Stairs per flight</label><input type="number" id="stairsFee" value="20"/></div>
                <div class="f"><label for="heavyFee">Heavy item fee</label><input type="number" id="heavyFee" value="45"/></div>
                <div class="f"><label for="sameDayFee">Same day fee</label><input type="number" id="sameDayFee" value="75"/></div>
                <div class="f"><label for="weekendFee">Weekend fee</label><input type="number" id="weekendFee" value="40"/></div>
                <div class="f"><label for="discountPct">Discount percent</label><input type="number" id="discountPct" value="0" step=".01"/></div>
                <div class="f"><label for="taxPct">Tax percent</label><input type="number" id="taxPct" value="0" step=".01"/></div>
                <div class="f"><label for="localFlat">Local special flat</label><input type="number" id="localFlat" value="499"/></div>
                <div class="f"><label for="localHours">Local special hours</label><input type="number" id="localHours" value="4"/></div>
                <div class="f"><label for="depositDown">Deposit down</label><input type="number" id="depositDown" value="150"/></div>
                <div class="f"><label for="outBase">Out of town base</label><input type="number" id="outBase" value="999"/></div>
                <div class="f"><label for="outMiles">Out included miles</label><input type="number" id="outMiles" value="50"/></div>
              </div>
              <div class="stack" style="margin-top:10px">
                <button class="btn" type="submit">Save</button>
                <button class="btn secondary" type="button" id="resetBtn">Reset defaults</button>
                <button class="btn ghost" type="button" id="exportBtn">Export settings</button>
                <input type="file" id="importFile" accept="application/json" style="display:none"/>
                <button class="btn ghost" type="button" id="importBtn">Import settings</button>
              </div>
            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Legal notes</h2></div>
          <div class="bd small">
            <ul>
              <li>This is an estimate engine. Final bill may adjust to actual time and travel.</li>
              <li>No scraping or automated access of partner portals from here. Links only.</li>
              <li>Customer data remains on device unless you export it.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- DEBUG -->
    <section id="debug" class="view hidden" aria-labelledby="debugTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="debugTitle">Debug and tools</h2><span class="muted small">For owner only</span></div>
          <div class="bd">
            <div class="two">
              <div>
                <h3>Data</h3>
                <div class="stack">
                  <button class="btn" id="dlBookings">Download bookings</button>
                  <button class="btn secondary" id="dlPricing">Download pricing</button>
                  <button class="btn ghost" id="clearBtn">Clear storage</button>
                </div>
                <h3 style="margin-top:18px">Reveal partner hub</h3>
                <div class="stack"><button class="btn" id="revealBtn">Open</button></div>
              </div>
              <div>
                <h3>Quiet boost</h3>
                <div class="small muted">This page tags quote copies with UTM and job notes that make intake faster when you route to a partner flow. No external calls.</div>
                <div class="notice small" id="tagStatus">Tags ready</div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card" id="partners" style="display:none">
          <div class="hd"><h2>Preferred partner hub</h2><span class="muted small">Links open in new tab</span></div>
          <div class="bd small">
            <p>When a customer needs storage delivery, send them here. These links carry tracking parameters and copyable intake blurbs. Replace placeholders with your actual profile links.</p>
            <div class="two">
              <div class="card">
                <div class="hd"><h2>Gainesville</h2></div>
                <div class="bd">
                  <a class="btn" target="_blank" id="mhGnv" href="#">Open Gainesville profile</a>
                  <textarea id="mhGnvNote" class="small" style="margin-top:8px" readonly></textarea>
                </div>
              </div>
              <div class="card">
                <div class="hd"><h2>Ocala</h2></div>
                <div class="bd">
                  <a class="btn" target="_blank" id="mhOca" href="#">Open Ocala profile</a>
                  <textarea id="mhOcaNote" class="small" style="margin-top:8px" readonly></textarea>
                </div>
              </div>
            </div>
            <div class="notice small" style="margin-top:8px">Set real links in Admin Export file under key <code>mhLinks</code> or by calling <code>setMhLinks()</code> in console.</div>
          </div>
        </aside>
      </div>
    </section>
  </main>

  <footer>
    <div class="foot">
      <div class="stack small">
        <span class="muted">HT AIOS</span>
        <span class="pill">v19</span>
        <label class="pill">Owner pro mode <input type="checkbox" id="proToggle" aria-label="Owner pro mode"></label>
      </div>
      <div class="stack small">
        <a class="pill" href="#" onclick="window.scrollTo({top:0,behavior:'smooth'})">Top</a>
        <a class="pill" href="#" onclick="location.hash='quote'">Quote</a>
        <a class="pill" href="#" onclick="location.hash='book'">Book</a>
      </div>
    </div>
  </footer>

  <script>
    // Utility helpers
    const $ = s => document.querySelector(s);
    const $$ = s => Array.from(document.querySelectorAll(s));
    const clamp = (x,min,max)=> Math.min(Math.max(x,min),max);
    const money = n => '$' + (Math.round(n*100)/100).toFixed(2);
    const ServiceLabel = code => ({ labor:'Labor only', pack:'Pack or unpack', clean:'Cleaning', localSpecial:'Local in town special', out:'Out of town' })[code]||code;

    // State
    const state = {
      bookings: JSON.parse(localStorage.getItem('bookings')||'[]'),
      pricing: loadPricing(),
    };

    function loadPricing(){
      const d = {
        baseTrip:79, perMile:2, hourlyPerMover:55, minHours:2,
        stairsPerFlight:20, heavyItem:45, sameDayFee:75, weekendFee:40,
        discountPct:0, taxPct:0,
        localFlat:499, localHours:4, depositDown:150,
        outBase:999, outMiles:50,
        mhLinks:{ gnv:"https://example.com/your-movinghelper-gainesville", oca:"https://example.com/your-movinghelper-ocala" },
        promos:{ SUMMER10:0.10, LOCAL25:0.25 }
      };
      try { return Object.assign(d, JSON.parse(localStorage.getItem('pricing')||'{}')); } catch(e){ return d; }
    }

    // Pricing save and fill
    function savePricing(){
      const p = state.pricing;
      p.baseTrip = num('#baseTrip');
      p.perMile = num('#perMile');
      p.hourlyPerMover = num('#hourly');
      p.minHours = num('#minHours');
      p.stairsPerFlight = num('#stairsFee');
      p.heavyItem = num('#heavyFee');
      p.sameDayFee = num('#sameDayFee');
      p.weekendFee = num('#weekendFee');
      p.discountPct = num('#discountPct');
      p.taxPct = num('#taxPct');
      p.localFlat = num('#localFlat');
      p.localHours = num('#localHours');
      p.depositDown = num('#depositDown');
      p.outBase = num('#outBase');
      p.outMiles = num('#outMiles');
      localStorage.setItem('pricing', JSON.stringify(p));
      $('#pricingVersion').textContent = 'pricing saved ' + new Date().toLocaleString();
      toast('Pricing saved');
      updateMhUi();
    }
    function resetPricing(){ localStorage.removeItem('pricing'); state.pricing = loadPricing(); fillAdmin(); toast('Defaults restored'); updateMhUi(); }
    function fillAdmin(){ const p = state.pricing; set('#baseTrip', p.baseTrip); set('#perMile', p.perMile); set('#hourly', p.hourlyPerMover); set('#minHours', p.minHours); set('#stairsFee', p.stairsPerFlight); set('#heavyFee', p.heavyItem); set('#sameDayFee', p.sameDayFee); set('#weekendFee', p.weekendFee); set('#discountPct', p.discountPct); set('#taxPct', p.taxPct); set('#localFlat', p.localFlat); set('#localHours', p.localHours); set('#depositDown', p.depositDown); set('#outBase', p.outBase); set('#outMiles', p.outMiles); }

    function num(sel){ return Math.max(0, Number($(sel).value||0)); }
    function set(sel, v){ $(sel).value = v; }

    // Quote engine with promo code support
    function computeTotals(form, p){
      const svc = form.svc;
      const crew = form.crew;
      const hours = Math.max(p.minHours, form.hours);
      const travel = Math.max(0, form.miles) * p.perMile + p.baseTrip;
      const stairs = Math.max(0, form.stairs) * p.stairsPerFlight;
      const heavy = Math.max(0, form.heavy) * p.heavyItem;
      const flags = (form.sameDay? p.sameDayFee:0) + (form.weekend? p.weekendFee:0);

      let labor = crew * p.hourlyPerMover * hours;
      let special = 0;

      if(svc==='localSpecial'){
        special = p.localFlat; // covers truck and 2 movers up to localHours
        const includedMovers = 2; const extraMovers = Math.max(0, crew - includedMovers);
        const extraHours = Math.max(0, hours - p.localHours);
        labor = 0;
        if(extraMovers>0){ labor += extraMovers * p.hourlyPerMover * hours; }
        if(extraHours>0){ labor += includedMovers * p.hourlyPerMover * extraHours + extraMovers * p.hourlyPerMover * extraHours; }
      }

      if(svc==='out'){
        const extraMiles = Math.max(0, form.miles - p.outMiles);
        const outTravel = p.outBase + extraMiles * p.perMile;
        return finalize(outTravel + labor + stairs + heavy + flags, p, {travel: outTravel, labor, stairs, heavy, flags, special:0}, form.promo);
      }

      return finalize(travel + labor + stairs + heavy + flags + special, p, {travel, labor, stairs, heavy, flags, special}, form.promo);
    }

    function finalize(sub, p, parts, promo){
      let discount = sub * clamp(p.discountPct,0,1);
      if(promo && p.promos && p.promos[promo]){ discount += sub * clamp(p.promos[promo],0,1); }
      const taxed = (sub - discount) * (1 + clamp(p.taxPct,0,1));
      const total = Math.round(taxed*100)/100;
      return { total, parts, discount, tax: taxed - (sub - discount), sub };
    }

    function calcQuote(){
      if(!$('#qForm').checkValidity()){ $('#qForm').reportValidity(); return; }
      const p = state.pricing;
      const form = {
        svc: $('#svc').value,
        crew: Number($('#crew').value),
        hours: Number($('#hours').value||0),
        miles: Number($('#miles').value||0),
        stairs: Number($('#stairs').value||0),
        heavy: Number($('#heavy').value||0),
        sameDay: $('#sameDay').checked,
        weekend: $('#weekend').checked,
        promo: ($('#promo').value||'').trim().toUpperCase() || null,
      };
      const res = computeTotals(form, p);
      const parts = res.parts;
      const rows = [
        ['Dispatch and travel', parts.travel],
        ['Labor', parts.labor],
        ['Stairs', parts.stairs],
        ['Heavy items', parts.heavy],
        ['Same day or weekend', parts.flags],
        ['Local special flat', parts.special]
      ].filter(x=>x[1]>0).map(([k,v])=>`<div class="kv"><span>${k}</span><b>${money(v)}</b></div>`).join('');
      const svcLabel = ServiceLabel(form.svc);
      $('#est').innerHTML = `
        <div class="kv"><span class="muted">Service</span><b>${svcLabel} • Crew ${form.crew}</b></div>
        ${rows}
        <div class="kv"><span>Discount</span><b>${res.discount?('-'+money(res.discount)):'$0.00'}</b></div>
        <div class="kv"><span>Tax</span><b>${money(res.tax)}</b></div>
        <div class="kv" style="border-bottom:none"><span class="total">Total estimate</span><span class="total">${money(res.total)}</span></div>
      `;

      const specialMsg = $('#specialMsg');
      specialMsg.hidden = true;
      if($('#svc').value==='localSpecial'){
        specialMsg.hidden = false;
        specialMsg.innerHTML = `Reserve with a ${money(p.depositDown)} depot down. Includes ${p.localHours} hours with 2 movers and truck. Time beyond that is billed hourly.`;
      }
      if($('#needsStorage').checked){
        specialMsg.hidden = false;
        specialMsg.innerHTML = `You noted storage delivery. After you reserve we will route you to our preferred partner flow for storage delivery. This keeps things smooth.`;
      }
      // Tag last quote for partner routing speed
      localStorage.setItem('lastQuote', JSON.stringify({form, res, at:Date.now()}));
    }

    function copyQuote(){
      const p = state.pricing;
      const last = JSON.parse(localStorage.getItem('lastQuote')||'null');
      if(!last){ toast('Calculate first'); return; }
      const f = last.form; const r = last.res;
      const tag = `utm_source=site&utm_medium=quote&utm_campaign=ht_${new Date().toISOString().slice(0,10)}`;
      const text = [
        `Service: ${ServiceLabel(f.svc)} | Crew ${f.crew}`,
        `Hours: ${f.hours} | Miles: ${f.miles}`,
        `Stairs: ${f.stairs} | Heavy: ${f.heavy}`,
        `Same day: ${f.sameDay?'Yes':'No'} | Weekend: ${f.weekend?'Yes':'No'}`,
        `Estimate: ${money(r.total)}`,
        `Deposit to reserve local special: ${money(p.depositDown)}`,
        `Promo: ${f.promo || 'None'}`,
        `Tag: ${tag}`
      ].join('\n');
      navigator.clipboard.writeText(text).then(()=>{ $('#tagStatus').textContent = 'Quote copied with tracking tag'; toast('Quote copied'); });
    }

    function makeBooking(){
      if(!$('#bForm').checkValidity()){ $('#bForm').reportValidity(); return; }
      const b = {
        name: $('#bName').value.trim(), phone: cleanPhone($('#bPhone').value), email: $('#bEmail').value.trim(),
        crew: Number($('#bCrew').value), svc: $('#bSvc').value, date: $('#bDate').value, window: $('#bWin').value,
        from: $('#bFrom').value.trim(), to: $('#bTo').value.trim(), notes: $('#bNotes').value.trim(),
        at: Date.now(), id: 'B' + Math.random().toString(36).slice(2,8).toUpperCase()
      };
      if(!validEmail(b.email)){ toast('Enter a valid email'); return; }
      if(b.phone.length < 10){ toast('Enter a valid phone'); return; }
      state.bookings.push(b);
      localStorage.setItem('bookings', JSON.stringify(state.bookings));
      toast('Reserved ' + b.id);
      $('#bookHint').textContent = `Saved booking ${b.id}. You can export from Debug.`;
      renderProvider();
    }

    function prefillDeposit(){
      const p = state.pricing;
      const msg = `To reserve the local special, pay the depot down of ${money(p.depositDown)}. Reply DONE after payment.`;
      navigator.clipboard.writeText(msg).then(()=>toast('Deposit message copied'));
    }

    function renderProvider(){
      const jobs = state.bookings.slice(-10).reverse().map(b=>{
        return `<div class="notice" style="margin-top:8px">
          <div><b>${b.name}</b> • ${ServiceLabel(b.svc)} • Crew ${b.crew}</div>
          <div class="small muted">${b.date||'TBD'} ${b.window||''} • ${b.from||''} → ${b.to||''}</div>
          <div class="small">Notes: ${b.notes||'None'}</div>
          <div class="small">Code: ${b.id}</div>
        </div>`
      }).join('') || '<div class="muted small">No bookings yet</div>';
      $('#pJobs').innerHTML = jobs;
      // Home glance
      $('#openJobs').textContent = state.bookings.length;
      $('#crewsOn').textContent = Math.min(state.bookings.length, 3);
      const next = state.bookings.at(-1);
      $('#nextStart').textContent = next? (next.date||'TBD') + ' ' + (next.window||''): 'None';
    }

    function logHours(){
      const i = $('#pIn').value || '08:00';
      const o = $('#pOut').value || '17:00';
      const txt = `Crew hours logged ${i} to ${o} on ${new Date().toLocaleDateString()}`;
      $('#hoursLog').textContent = txt;
      navigator.clipboard.writeText(txt).then(()=>toast('Hours copied'));
    }

    function saveNote(){ const v = $('#pNote').value.trim(); if(!v) return; localStorage.setItem('lastNote', v); toast('Note saved'); }
    function copyNote(){ const v = localStorage.getItem('lastNote')||''; if(!v) { toast('Save a note first'); return;} navigator.clipboard.writeText(v).then(()=>toast('Note copied')); }

    function downloadFile(name, text){
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([text], {type:'application/json'}));
      a.download = name; a.click(); URL.revokeObjectURL(a.href);
    }

    function exportSettings(){ downloadFile('pricing.json', JSON.stringify(state.pricing,null,2)); }

    function revealPartners(){ $('#partners').style.display = 'block'; updateMhUi(); }

    function setMhLinks(obj){ state.pricing.mhLinks = Object.assign(state.pricing.mhLinks||{}, obj||{}); localStorage.setItem('pricing', JSON.stringify(state.pricing)); updateMhUi(); }

    function updateMhUi(){
      const {mhLinks} = state.pricing;
      const tag = '?utm_source=site&utm_medium=partner_hub&utm_campaign=ht_ref';
      const g = (mhLinks.gnv||'#') + tag; const o = (mhLinks.oca||'#') + tag;
      const last = JSON.parse(localStorage.getItem('lastQuote')||'null');
      const blurb = (city) => {
        const base = `Referral from Thoroughbred site for storage delivery in ${city}. We are handling labor and customer wants smooth storage handling. Please prioritize.`;
        const q = last? ` Quote ${ServiceLabel(last.form.svc)} crew ${last.form.crew} hours ${last.form.hours} miles ${last.form.miles} est ${money(last.res.total)}.`:'';
        const id = state.bookings.at(-1)?.id || 'N A';
        return base + q + ` Job code ${id}.`;
      };
      const gEl = $('#mhGnv'); if(gEl){ gEl.href = g; }
      const oEl = $('#mhOca'); if(oEl){ oEl.href = o; }
      const gn = $('#mhGnvNote'); if(gn){ gn.value = blurb('Gainesville'); }
      const on = $('#mhOcaNote'); if(on){ on.value = blurb('Ocala'); }
    }

    function cleanPhone(s){ return (s||'').replace(/\D/g,''); }
    function validEmail(s){ return /.+@.+\..+/.test(s||''); }

    // Small toast
    function toast(msg){
      let t = document.createElement('div');
      t.textContent = msg; t.style.position='fixed'; t.style.right='16px'; t.style.bottom='16px'; t.style.padding='10px 14px'; t.style.borderRadius='12px'; t.style.background='#0d1d52'; t.style.border='1px solid #2a3d85'; t.style.boxShadow='var(--shadow)'; t.style.zIndex=1000; document.body.appendChild(t);
      setTimeout(()=>{ t.remove(); }, 1600);
    }

    // Tab router
    function showTab(name){
      $$('.view').forEach(v=>v.classList.add('hidden'));
      $('#' + name).classList.remove('hidden');
      $$('#tabs .tab').forEach(t=>{
        const active = t.dataset.tab===name; t.classList.toggle('active', active); t.setAttribute('aria-selected', active ? 'true':'false');
      });
      location.hash = name;
      if(name==='provider') renderProvider();
    }
    $$('#tabs .tab').forEach(t=> t.addEventListener('click', ()=> showTab(t.dataset.tab)));

    // Global listeners
    $('#copyBtn').addEventListener('click', copyQuote);
    $('#depositBtn').addEventListener('click', prefillDeposit);
    $('#logBtn').addEventListener('click', logHours);
    $('#saveNoteBtn').addEventListener('click', saveNote);
    $('#copyNoteBtn').addEventListener('click', copyNote);
    $('#dlBookings').addEventListener('click', ()=> downloadFile('bookings.json', JSON.stringify(state.bookings,null,2)));
    $('#dlPricing').addEventListener('click', ()=> downloadFile('pricing.json', localStorage.getItem('pricing')||'{}'));
    $('#clearBtn').addEventListener('click', ()=>{ localStorage.clear(); toast('Local storage cleared'); });
    $('#revealBtn').addEventListener('click', revealPartners);
    $('#resetBtn').addEventListener('click', resetPricing);
    $('#exportBtn').addEventListener('click', exportSettings);
    $('#importBtn').addEventListener('click', ()=> document.getElementById('importFile').click());
    document.getElementById('importFile').addEventListener('change', (e)=>{
      const file = e.target.files[0]; if(!file) return;
      const fr = new FileReader();
      fr.onload = () => { try{ localStorage.setItem('pricing', fr.result); state.pricing = loadPricing(); fillAdmin(); updateMhUi(); toast('Imported'); } catch(err){ toast('Invalid file'); } };
      fr.readAsText(file);
    });

    // Hash routing and pro toggle
    window.addEventListener('hashchange', ()=>{ const h = location.hash.replace('#','')||'home'; if($('#'+h)) showTab(h); });
    $('#proToggle').addEventListener('change', (e)=>{ if(e.target.checked) revealPartners(); else $('#partners').style.display='none'; });

    // Accessibility: keyboard tabs
    $('#tabs').addEventListener('keydown', (e)=>{
      const tabs = $$('#tabs .tab'); const i = tabs.findIndex(x=>x.classList.contains('active'));
      if(['ArrowRight','ArrowLeft','Home','End'].includes(e.key)) e.preventDefault();
      if(e.key==='ArrowRight') tabs[(i+1)%tabs.length].click();
      if(e.key==='ArrowLeft') tabs[(i-1+tabs.length)%tabs.length].click();
      if(e.key==='Home') tabs[0].click();
      if(e.key==='End') tabs[tabs.length-1].click();
    });

    // Boot
    (function boot(){
      fillAdmin(); renderProvider(); updateMhUi();
      const h = location.hash.replace('#','')||'home'; showTab(h);
      const d = new Date(); d.setDate(d.getDate()+2); const iso = d.toISOString().slice(0,10);
      if($('#date')) $('#date').value = iso; if($('#bDate')) $('#bDate').value = iso;
      // Quick access to partner hub with ?pro=1
      const params = new URLSearchParams(location.search); if(params.get('pro')) { $('#proToggle').checked = true; revealPartners(); }
      // Persist schema phone if you set phone in Admin later
      const schema = JSON.parse($('#schema').textContent);
      if(localStorage.getItem('bizPhone')){ schema.telephone = localStorage.getItem('bizPhone'); $('#schema').textContent = JSON.stringify(schema); }
    })();
  </script>
</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Thoroughbred Moving — HT AIOS v19</title>
  <meta name="description" content="Instant quotes and booking for Thoroughbred Moving. Crews of 2, 3, or 4. Serving Dunnellon, Ocala, Gainesville, The Villages, and Central Florida." />
  <meta name="theme-color" content="#0a102a" />
  <meta name="version" content="v19.0" />
  <link rel="canonical" href="/" />
  <meta property="og:title" content="Thoroughbred Moving — Instant Quote" />
  <meta property="og:description" content="Fast quotes. Easy booking. Reliable local movers in Central Florida." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="/" />
  <meta property="og:image" content="/og.png" />
  <meta name="twitter:card" content="summary_large_image" />
  
  <style>
    :root{
      --bg:#0a102a; --bg2:#0b1440; --card:#0f1a44; --panel:#0e183f; --ink:#0a0f2a;
      --text:#e7ecff; --muted:#9fb0ff99; --accent:#6ee7ff; --accent2:#74f7c5;
      --ok:#36d399; --warn:#fbbf24; --danger:#f87171; --border:#273261; --chip:#11225b;
      --shadow: 0 12px 40px rgba(0,0,0,.35); --radius:16px; --focus:#7dd3fc;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;background:
      radial-gradient(1200px 600px at 10% -10%,#10215f,transparent),
      linear-gradient(180deg,var(--bg) 0%, #0a153a 100%);
      color:var(--text); font:15px/1.5 system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, Cantarell, Noto Sans, Arial, "Apple Color Emoji","Segoe UI Emoji"}
    a{color:inherit}
    
    /* Layout */
    header{position:sticky;top:0;z-index:50;background:rgba(10,16,42,.7);backdrop-filter: blur(10px); border-bottom:1px solid var(--border)}
    nav{max-width:1200px;margin:0 auto;display:flex;align-items:center;gap:16px;padding:12px 16px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:36px;height:36px;border-radius:10px;background:conic-gradient(from 200deg at 50% 50%,var(--accent),#77a1ff 30%, #9e7bff 60%, var(--accent2));box-shadow: inset 0 0 18px #ffffff40, 0 6px 18px #0008}
    h1{font-size:18px;margin:0;letter-spacing:.2px}
    .badge{font-size:12px;color:#bcd3ff;background:#0f2558;padding:4px 8px;border:1px solid #28407b;border-radius:999px}
    .tabs{margin-left:auto;display:flex;gap:8px;flex-wrap:wrap}
    .tab{padding:8px 12px;border:1px solid var(--border);color:var(--text);border-radius:10px;background:#0b1440;cursor:pointer;user-select:none}
    .tab[aria-selected="true"], .tab.active{background:linear-gradient(180deg,#10215f,#0b1440);box-shadow: inset 0 0 0 1px #2a3d85}
    .tab:focus-visible{outline:2px solid var(--focus);outline-offset:2px}

    main{max-width:1200px;margin:20px auto;padding:0 16px 96px}
    .grid{display:grid;grid-template-columns: 1.2fr .8fr;gap:16px}
    .card{background:linear-gradient(180deg,var(--card),#0e1b49);border:1px solid var(--border);border-radius:var(--radius);box-shadow:var(--shadow)}
    .card h2{margin:0 0 8px;font-size:18px}
    .card .hd{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid var(--border)}
    .card .bd{padding:16px}
    .muted{color:var(--muted)}

    .row{display:grid;grid-template-columns: repeat(12,1fr);gap:12px}
    .f{display:flex;flex-direction:column;gap:6px}
    .f label{font-size:12px;color:#c7d7ff}
    input,select,textarea{width:100%;background:#0b1440;color:var(--text);border:1px solid #2a3974;border-radius:12px;padding:10px 12px}
    input[type="number"]{appearance:textfield}
    textarea{min-height:84px;resize:vertical}
    .chip{display:inline-flex;align-items:center;gap:6px;padding:6px 10px;border-radius:999px;border:1px solid #2a3974;background:var(--chip);font-size:12px}
    .btn{border:1px solid #2a3d85;background:linear-gradient(180deg,#16307b,#0f2558);color:#e7ecff;border-radius:12px;padding:10px 14px;cursor:pointer}
    .btn.secondary{background:linear-gradient(180deg,#0d1d52,#0b163d)}
    .btn.ghost{background:transparent}
    .btn:disabled{opacity:.6;cursor:not-allowed}
    .stack{display:flex;gap:8px;flex-wrap:wrap}
    .total{font-size:28px;font-weight:700}
    .kv{display:flex;justify-content:space-between;border-bottom:1px dashed #2a3974;padding:8px 0}

    .notice{background:#081138;border:1px solid #233a78;border-radius:12px;padding:10px 12px}
    .ok{color:var(--ok)} .warn{color:var(--warn)} .danger{color:var(--danger)}

    footer{position:fixed;bottom:0;left:0;right:0;background:rgba(10,16,42,.7);backdrop-filter: blur(8px);border-top:1px solid var(--border)}
    .foot{max-width:1200px;margin:0 auto;padding:10px 16px;display:flex;gap:10px;align-items:center;justify-content:space-between}

    .pill{background:#0d1d52;border:1px solid #2a3d85;border-radius:999px;padding:6px 10px;font-size:12px}
    .hl{background:linear-gradient(90deg, #8ee7ff40, transparent 60%);border-radius:8px}

    .two{display:grid;grid-template-columns:1fr 1fr;gap:12px}
    .three{display:grid;grid-template-columns:repeat(3,1fr);gap:12px}
    .four{display:grid;grid-template-columns:repeat(4,1fr);gap:12px}

    .hidden{display:none}
    .small{font-size:12px}
    .center{display:flex;align-items:center;justify-content:center}

    /* Responsive */
    @media (max-width: 980px){ .grid{grid-template-columns:1fr} .tabs{gap:6px} }
    @media (prefers-reduced-motion: reduce){ *{scroll-behavior:auto; animation:none; transition:none} }

    /* Print: keep quote clean */
    @media print{ header, footer, #provider, #admin, #debug, .tabs { display:none !important } body{background:#fff; color:#000} .card{box-shadow:none; border-color:#ccc} }
  </style>

  <!-- LocalBusiness schema for SEO -->
  <script type="application/ld+json" id="schema">
  {
    "@context": "https://schema.org",
    "@type": "MovingCompany",
    "name": "Thoroughbred Moving Services",
    "areaServed": ["Dunnellon","Ocala","Gainesville","The Villages","Central Florida"],
    "telephone": "+1-352-000-0000",
    "url": "https://example.com",
    "priceRange": "$$",
    "image": "/og.png",
    "address": {"@type":"PostalAddress","addressLocality":"Dunnellon","addressRegion":"FL"}
  }
  </script>
</head>
<body>
  <a href="#main" class="pill" style="position:absolute;left:-9999px" id="skip">Skip to content</a>
  <header>
    <nav role="navigation" aria-label="Main">
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <h1>Thoroughbred Moving</h1>
        <span class="badge" id="buildBadge" aria-live="polite">build v19</span>
      </div>
      <div class="tabs" id="tabs" role="tablist">
        <button class="tab active" role="tab" aria-selected="true" data-tab="home">Home</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="quote">Instant Quote</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="book">Book</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="provider">Provider</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="admin">Admin</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="marketing">Marketing</button>
        <button class="tab" role="tab" aria-selected="false" data-tab="debug">Debug</button>
      </div>
    </nav>
  </header>

  <main id="main" tabindex="-1">
    <!-- HOME -->
    <section id="home" class="view" aria-labelledby="homeTitle">
      <div class="grid">
        <div class="card" aria-describedby="homeBlurb">
          <div class="hd">
            <div>
              <h2 id="homeTitle">Local pros who show up ready</h2>
              <div class="muted">Dunnellon, Ocala, Gainesville, The Villages, and Central Florida</div>
            </div>
            <div class="stack" aria-label="Trust markers">
              <span class="chip">Insured</span>
              <span class="chip">Careful and fast</span>
              <span class="chip">Same day when available</span>
            </div>
          </div>
          <div class="bd" id="homeBlurb">
            <div class="two">
              <div>
                <p class="hl">Crews of 2, 3, or 4 for load and unload. Pack and unpack offered. Cleaning on request.</p>
                <div class="notice" style="margin-top:10px">
                  <b>Local in town special</b>
                  <div>$499 up to 4 hours labor with 2 men and truck. $150 depot down to reserve.</div>
                  <div class="small muted">Out of town starts at $999. Ask for details.</div>
                </div>
                <div class="stack" style="margin-top:12px">
                  <button class="btn" data-goto="quote">Get an instant quote</button>
                  <button class="btn secondary" data-goto="book">Book now</button>
                </div>
              </div>
              <div>
                <div class="card" style="background:#0d1d52;border-color:#2a3d85">
                  <div class="hd"><h2>Today at a glance</h2></div>
                  <div class="bd" id="todayGlance">
                    <div class="kv"><span>Open jobs</span><b id="openJobs">0</b></div>
                    <div class="kv"><span>Crews on duty</span><b id="crewsOn">0</b></div>
                    <div class="kv"><span>Next start</span><b id="nextStart">None</b></div>
                    <div class="kv"><span>Coverage</span><b>GNV OCA DNL VIL</b></div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card" aria-label="Notes">
          <div class="hd"><h2>Notes</h2><span class="muted small">Clear terms protect both sides</span></div>
          <div class="bd small">
            <ul>
              <li>Four hour minimum for local special then hourly.</li>
              <li>Depot down is applied to the bill. Non refundable if cancelled the same day.</li>
              <li>Truck included for the local special only. Standard hourly labor is labor only.</li>
              <li>Out of town starts at $999 which covers dispatch and first 50 miles. Ask for a custom quote.</li>
              <li>We do not list storage box services here. If you need storage delivery, ask and we will connect you to a preferred partner flow.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- QUOTE -->
    <section id="quote" class="view hidden" aria-labelledby="quoteTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="quoteTitle">Instant quote</h2><span class="muted small" id="pricingVersion">pricing v1</span></div>
          <div class="bd">
            <form id="qForm" onsubmit="event.preventDefault(); calcQuote();" novalidate>
              <div class="row">
                <div class="f" style="grid-column: span 4">
                  <label for="svc">Service</label>
                  <select id="svc" required>
                    <option value="labor">Labor only load or unload</option>
                    <option value="pack">Pack or unpack</option>
                    <option value="clean">Cleaning</option>
                    <option value="localSpecial">Local in town special 2 men and truck</option>
                    <option value="out">Out of town trip</option>
                  </select>
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="crew">Crew size</label>
                  <select id="crew" required>
                    <option>2</option>
                    <option>3</option>
                    <option>4</option>
                  </select>
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="hours">Estimated hours</label>
                  <input type="number" id="hours" min="1" step="1" value="4" required />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="miles">Estimated miles from Dunnellon depot</label>
                  <input type="number" id="miles" min="0" step="1" value="10" required />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="stairs">Stairs flights total</label>
                  <input type="number" id="stairs" min="0" step="1" value="0" />
                </div>
                <div class="f" style="grid-column: span 4">
                  <label for="heavy">Heavy items count</label>
                  <input type="number" id="heavy" min="0" step="1" value="0" />
                </div>
                <div class="f" style="grid-column: span 6">
                  <label for="date">Date</label>
                  <input type="date" id="date" required />
                </div>
                <div class="f" style="grid-column: span 6">
                  <label for="window">Start window</label>
                  <select id="window" required>
                    <option>Morning</option>
                    <option>Midday</option>
                    <option>Afternoon</option>
                  </select>
                </div>
              </div>

              <div class="stack" style="margin:10px 0">
                <label class="chip"><input type="checkbox" id="sameDay"/> <span>Same day</span></label>
                <label class="chip"><input type="checkbox" id="weekend"/> <span>Weekend</span></label>
                <label class="chip"><input type="checkbox" id="needsStorage"/> <span>Also need storage delivery</span></label>
                <label class="chip"><span>Promo</span> <input id="promo" placeholder="code" style="width:110px"></label>
              </div>

              <div class="two">
                <div class="card" aria-live="polite">
                  <div class="hd"><h2>Estimate</h2></div>
                  <div class="bd" id="est"></div>
                </div>
                <div class="card">
                  <div class="hd"><h2>Next steps</h2></div>
                  <div class="bd">
                    <div class="notice" id="specialMsg" hidden></div>
                    <div class="stack">
                      <button class="btn" type="submit">Calculate</button>
                      <button class="btn secondary" type="button" id="copyBtn">Copy quote</button>
                      <button class="btn ghost" type="button" onclick="window.print()">Print</button>
                    </div>
                  </div>
                </div>
              </div>

            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Policy guardrails</h2></div>
          <div class="bd small">
            <ul>
              <li>Payment due at completion except for depot down to reserve the local special.</li>
              <li>Time billed from arrival to completion. Travel billed when outside core zone.</li>
              <li>Heavy item fee for safes, pianos, gun safes, appliances over 250 lb.</li>
              <li>We can pause to avoid rain when safe. Weather delays do not reduce billable time.</li>
              <li>Customer should secure parking permits when required.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- BOOK -->
    <section id="book" class="view hidden" aria-labelledby="bookTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="bookTitle">Book your move</h2><span class="muted small">Fast secure intake</span></div>
          <div class="bd">
            <form id="bForm" onsubmit="event.preventDefault(); makeBooking();" novalidate>
              <div class="row">
                <div class="f" style="grid-column: span 6"><label for="bName">Full name</label><input id="bName" autocomplete="name" required /></div>
                <div class="f" style="grid-column: span 6"><label for="bPhone">Phone</label><input id="bPhone" inputmode="tel" autocomplete="tel" placeholder="(555) 555 5555" required /></div>
                <div class="f" style="grid-column: span 8"><label for="bEmail">Email</label><input id="bEmail" type="email" autocomplete="email" required/></div>
                <div class="f" style="grid-column: span 4"><label for="bCrew">Crew size</label>
                  <select id="bCrew"><option>2</option><option>3</option><option>4</option></select></div>
                <div class="f" style="grid-column: span 4"><label for="bSvc">Service</label>
                  <select id="bSvc"><option value="labor">Labor only</option><option value="pack">Pack or unpack</option><option value="clean">Cleaning</option><option value="localSpecial">Local in town special</option><option value="out">Out of town</option></select></div>
                <div class="f" style="grid-column: span 4"><label for="bDate">Date</label><input id="bDate" type="date" required/></div>
                <div class="f" style="grid-column: span 4"><label for="bWin">Start window</label>
                  <select id="bWin"><option>Morning</option><option>Midday</option><option>Afternoon</option></select></div>
                <div class="f" style="grid-column: span 6"><label for="bFrom">From address</label><input id="bFrom" autocomplete="address-line1"/></div>
                <div class="f" style="grid-column: span 6"><label for="bTo">To address</label><input id="bTo" autocomplete="address-line1"/></div>
                <div class="f" style="grid-column: span 12"><label for="bNotes">Notes</label><textarea id="bNotes" placeholder="Stairs, elevators, heavy items, gate codes"></textarea></div>
              </div>
              <div class="stack" style="margin-top:10px">
                <button class="btn" type="submit">Reserve</button>
                <button class="btn secondary" type="button" id="depositBtn">Send $150 depot down link</button>
              </div>
              <p class="small muted" id="bookHint"></p>
            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>What happens next</h2></div>
          <div class="bd small">
            <ol>
              <li>You receive a confirmation by email and text.</li>
              <li>We assign a 2, 3, or 4 person crew based on your selection.</li>
              <li>Day of service we text when en route with an ETA.</li>
            </ol>
            <div class="notice small">Need storage delivery as well? After you reserve, reply to your confirmation and we will route you to a partner flow that handles that piece smoothly.</div>
          </div>
        </aside>
      </div>
    </section>

    <!-- PROVIDER -->
    <section id="provider" class="view hidden" aria-labelledby="provTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="provTitle">Provider console</h2><span class="muted small">For crew and dispatch</span></div>
          <div class="bd">
            <div class="two">
              <div>
                <div class="stack" aria-label="Clock">
                  <span class="pill">Clock in <input type="time" id="pIn"> </span>
                  <span class="pill">Clock out <input type="time" id="pOut"> </span>
                  <button class="btn" id="logBtn">Log hours</button>
                </div>
                <div class="notice small" style="margin-top:10px" id="hoursLog" aria-live="polite">No entries</div>
                <h3>Open bookings</h3>
                <div id="pJobs" class="small"></div>
              </div>
              <div>
                <h3>Job note</h3>
                <textarea id="pNote" placeholder="Arrival, completion, issues, customer code"></textarea>
                <div class="stack" style="margin-top:8px">
                  <button class="btn" id="saveNoteBtn">Save</button>
                  <button class="btn secondary" id="copyNoteBtn">Copy</button>
                </div>
                <div class="small muted" style="margin-top:8px">Do not post customer codes publicly. Use this console only.</div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Reminders</h2></div>
          <div class="bd small">
            <ul>
              <li>Document start and finish time. Take doorway and floor protection photos when needed.</li>
              <li>Use blankets and wrap on wood and glass.</li>
              <li>Confirm owner approval on any items that will not fit or need disassembly.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- ADMIN -->
    <section id="admin" class="view hidden" aria-labelledby="adminTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="adminTitle">Admin pricing and policy</h2><span class="muted small">Local storage only in browser</span></div>
          <div class="bd">
            <form id="pForm" onsubmit="event.preventDefault(); savePricing();">
              <div class="three">
                <div class="f"><label for="baseTrip">Base dispatch</label><input type="number" id="baseTrip" value="79"/></div>
                <div class="f"><label for="perMile">Per mile outside core</label><input type="number" id="perMile" value="2"/></div>
                <div class="f"><label for="hourly">Hourly per mover</label><input type="number" id="hourly" value="55"/></div>
                <div class="f"><label for="minHours">Minimum hours</label><input type="number" id="minHours" value="2"/></div>
                <div class="f"><label for="stairsFee">Stairs per flight</label><input type="number" id="stairsFee" value="20"/></div>
                <div class="f"><label for="heavyFee">Heavy item fee</label><input type="number" id="heavyFee" value="45"/></div>
                <div class="f"><label for="sameDayFee">Same day fee</label><input type="number" id="sameDayFee" value="75"/></div>
                <div class="f"><label for="weekendFee">Weekend fee</label><input type="number" id="weekendFee" value="40"/></div>
                <div class="f"><label for="discountPct">Discount percent</label><input type="number" id="discountPct" value="0" step=".01"/></div>
                <div class="f"><label for="taxPct">Tax percent</label><input type="number" id="taxPct" value="0" step=".01"/></div>
                <div class="f"><label for="localFlat">Local special flat</label><input type="number" id="localFlat" value="499"/></div>
                <div class="f"><label for="localHours">Local special hours</label><input type="number" id="localHours" value="4"/></div>
                <div class="f"><label for="depositDown">Deposit down</label><input type="number" id="depositDown" value="150"/></div>
                <div class="f"><label for="outBase">Out of town base</label><input type="number" id="outBase" value="999"/></div>
                <div class="f"><label for="outMiles">Out included miles</label><input type="number" id="outMiles" value="50"/></div>
              </div>
              <div class="stack" style="margin-top:10px">
                <button class="btn" type="submit">Save</button>
                <button class="btn secondary" type="button" id="resetBtn">Reset defaults</button>
                <button class="btn ghost" type="button" id="exportBtn">Export settings</button>
                <input type="file" id="importFile" accept="application/json" style="display:none"/>
                <button class="btn ghost" type="button" id="importBtn">Import settings</button>
              </div>
            </form>
          </div>
        </div>
        <aside class="card">
          <div class="hd"><h2>Legal notes</h2></div>
          <div class="bd small">
            <ul>
              <li>This is an estimate engine. Final bill may adjust to actual time and travel.</li>
              <li>No scraping or automated access of partner portals from here. Links only.</li>
              <li>Customer data remains on device unless you export it.</li>
            </ul>
          </div>
        </aside>
      </div>
    </section>

    <!-- MARKETING / CRM -->
    <section id="marketing" class="view hidden" aria-labelledby="marketingTitle">
      <div class="card">
        <div class="hd">
          <div><h2 id="marketingTitle">Marketing Command Center</h2><div class="muted small">Lead attribution • campaign spend • conversion • job contribution • owner-profit planning</div></div>
          <span class="pill">Owner view</span>
        </div>
        <div class="bd">
          <div class="notice small" style="margin-bottom:12px">
            Marketing records are stored in this browser using local storage. This version does not connect directly to Facebook, Craigslist, MovingHelp, or a shared database. Enter spend and leads as they occur; UTM parameters are captured on website bookings.
          </div>
          <div class="four" style="margin-bottom:14px">
            <div class="card"><div class="bd"><div class="muted small">Tracked leads</div><div class="total" id="mLeads">0</div></div></div>
            <div class="card"><div class="bd"><div class="muted small">Booked conversion</div><div class="total" id="mConversion">—</div></div></div>
            <div class="card"><div class="bd"><div class="muted small">Completed attributed revenue</div><div class="total" id="mRevenue">$0</div></div></div>
            <div class="card"><div class="bd"><div class="muted small">Recorded marketing spend</div><div class="total" id="mSpend">$0</div></div></div>
          </div>
          <div class="two">
            <div class="card">
              <div class="hd"><h2>Add a lead</h2></div>
              <div class="bd">
                <form id="mLeadForm">
                  <div class="row">
                    <div class="f" style="grid-column:span 6"><label for="mlName">Customer / lead name</label><input id="mlName" required /></div>
                    <div class="f" style="grid-column:span 6"><label for="mlPhone">Phone</label><input id="mlPhone" /></div>
                    <div class="f" style="grid-column:span 6"><label for="mlService">Service requested</label><select id="mlService"><option>Residential move</option><option>Apartment move</option><option>U-Box / container</option><option>Truck loading / unloading</option><option>Labor-only</option><option>Full-service move</option><option>Safe / piano</option><option>Long-distance</option><option>Other</option></select></div>
                    <div class="f" style="grid-column:span 6"><label for="mlSource">Lead source</label><select id="mlSource"><option>Facebook</option><option>Craigslist</option><option>MovingHelp</option><option>Google</option><option>Website / direct</option><option>Referral</option><option>Repeat customer</option><option>Other</option></select></div>
                    <div class="f" style="grid-column:span 6"><label for="mlCampaign">Campaign / listing</label><input id="mlCampaign" placeholder="e.g. Gainesville U-Box, Marketplace" /></div>
                    <div class="f" style="grid-column:span 6"><label for="mlStatus">Pipeline stage</label><select id="mlStatus"><option>New</option><option>Contacted</option><option>Quoted</option><option>Follow-up</option><option>Booked</option><option>Completed</option><option>Lost</option><option>Cancelled</option></select></div>
                    <div class="f" style="grid-column:span 6"><label for="mlQuote">Quoted value ($)</label><input id="mlQuote" type="number" min="0" step=".01" value="0" /></div>
                    <div class="f" style="grid-column:span 6"><label for="mlFollowup">Next follow-up</label><input id="mlFollowup" type="date" /></div>
                    <div class="f" style="grid-column:span 12"><label for="mlNotes">Notes / lost reason / next action</label><textarea id="mlNotes"></textarea></div>
                  </div>
                  <div class="stack" style="margin-top:10px"><button class="btn" type="submit">Save lead</button></div>
                </form>
              </div>
            </div>
            <div class="card">
              <div class="hd"><h2>Log marketing spend</h2></div>
              <div class="bd">
                <form id="mSpendForm">
                  <div class="row">
                    <div class="f" style="grid-column:span 6"><label for="msDate">Date</label><input id="msDate" type="date" required /></div>
                    <div class="f" style="grid-column:span 6"><label for="msChannel">Channel</label><select id="msChannel"><option>Facebook</option><option>Craigslist</option><option>Google</option><option>Print / flyer</option><option>Other</option></select></div>
                    <div class="f" style="grid-column:span 6"><label for="msCampaign">Campaign / listing</label><input id="msCampaign" placeholder="Campaign name" /></div>
                    <div class="f" style="grid-column:span 6"><label for="msAmount">Amount paid ($)</label><input id="msAmount" type="number" min="0" step=".01" required /></div>
                    <div class="f" style="grid-column:span 12"><label for="msNotes">Notes / billing period</label><input id="msNotes" /></div>
                  </div>
                  <div class="stack" style="margin-top:10px"><button class="btn" type="submit">Record spend</button><button class="btn secondary" type="button" id="mExportBtn">Export marketing data</button></div>
                </form>
                <div class="notice small" style="margin-top:12px">Current recorded paid spend is calculated from entries you add here. If spend is $0, ROI is shown as not applicable—not infinite.</div>
              </div>
            </div>
          </div>
          <div class="card" style="margin-top:14px">
            <div class="hd"><h2>$144K owner-profit growth planner</h2><span class="muted small">Scenario model — not a forecast</span></div>
            <div class="bd">
              <div class="three">
                <div class="f"><label for="mpOwnerGoal">Annual owner-profit target ($)</label><input id="mpOwnerGoal" type="number" min="0" step="1000" value="144000" /></div>
                <div class="f"><label for="mpMargin">Planning owner-profit margin (%)</label><input id="mpMargin" type="number" min="1" max="100" step="1" value="40" /></div>
                <div class="f"><label for="mpCpl">Target cost per lead ($)</label><input id="mpCpl" type="number" min="0" step=".50" placeholder="Enter measured / target CPL" /></div>
              </div>
              <div class="four" style="margin-top:12px">
                <div><div class="muted small">Required monthly revenue</div><div class="total" id="mpRevenueTarget">$30,000</div></div>
                <div><div class="muted small">Average completed ticket</div><div class="total" id="mpAvgTicket">—</div></div>
                <div><div class="muted small">Required completed jobs / month</div><div class="total" id="mpJobsNeeded">—</div></div>
                <div><div class="muted small">Required leads / month</div><div class="total" id="mpLeadsNeeded">—</div></div>
              </div>
              <div class="notice small" id="mpBudgetNote" style="margin-top:12px">Add completed jobs and a target cost per lead to calculate a defensible monthly acquisition budget. The 40% margin is an editable planning assumption, not your verified current margin.</div>
              <div class="stack" style="margin-top:10px"><button class="btn" type="button" id="mpRecalc">Recalculate plan</button></div>
            </div>
          </div>
          <div class="card" style="margin-top:14px">
            <div class="hd"><h2>Channel performance</h2><span class="muted small">Attributed completed job contribution less channel spend</span></div>
            <div class="bd" style="overflow-x:auto">
              <table style="width:100%;border-collapse:collapse;min-width:760px">
                <thead><tr class="small muted"><th align="left">Channel</th><th>Leads</th><th>Booked / completed</th><th>Completed revenue</th><th>Direct job costs</th><th>Ad spend</th><th>After-ad contribution</th><th>ROI</th></tr></thead>
                <tbody id="mChannelRows"><tr><td colspan="8" class="muted">No marketing records yet.</td></tr></tbody>
              </table>
            </div>
          </div>
          <div class="card" style="margin-top:14px">
            <div class="hd"><h2>Lead pipeline and job economics</h2><span class="muted small">Save cost and revenue fields as each job progresses</span></div>
            <div class="bd" style="overflow-x:auto">
              <table style="width:100%;border-collapse:collapse;min-width:1100px">
                <thead><tr class="small muted"><th align="left">Lead</th><th>Source / campaign</th><th>Stage</th><th>Booked $</th><th>Completed $</th><th>Labor $</th><th>Platform fees $</th><th>Other direct $</th><th>Contribution</th><th>Update</th></tr></thead>
                <tbody id="mLeadRows"><tr><td colspan="10" class="muted">No leads entered yet.</td></tr></tbody>
              </table>
            </div>
          </div>
          <div class="card" style="margin-top:14px">
            <div class="hd"><h2>Recent spend entries</h2></div>
            <div class="bd" id="mSpendRows"><div class="muted small">No spend recorded.</div></div>
          </div>
        </div>
      </div>
    </section>

    <!-- DEBUG -->
    <section id="debug" class="view hidden" aria-labelledby="debugTitle">
      <div class="grid">
        <div class="card">
          <div class="hd"><h2 id="debugTitle">Debug and tools</h2><span class="muted small">For owner only</span></div>
          <div class="bd">
            <div class="two">
              <div>
                <h3>Data</h3>
                <div class="stack">
                  <button class="btn" id="dlBookings">Download bookings</button>
                  <button class="btn secondary" id="dlPricing">Download pricing</button>
                  <button class="btn ghost" id="clearBtn">Clear storage</button>
                </div>
                <h3 style="margin-top:18px">Reveal partner hub</h3>
                <div class="stack"><button class="btn" id="revealBtn">Open</button></div>
              </div>
              <div>
                <h3>Quiet boost</h3>
                <div class="small muted">This page tags quote copies with UTM and job notes that make intake faster when you route to a partner flow. No external calls.</div>
                <div class="notice small" id="tagStatus">Tags ready</div>
              </div>
            </div>
          </div>
        </div>
        <aside class="card" id="partners" style="display:none">
          <div class="hd"><h2>Preferred partner hub</h2><span class="muted small">Links open in new tab</span></div>
          <div class="bd small">
            <p>When a customer needs storage delivery, send them here. These links carry tracking parameters and copyable intake blurbs. Replace placeholders with your actual profile links.</p>
            <div class="two">
              <div class="card">
                <div class="hd"><h2>Gainesville</h2></div>
                <div class="bd">
                  <a class="btn" target="_blank" id="mhGnv" href="#">Open Gainesville profile</a>
                  <textarea id="mhGnvNote" class="small" style="margin-top:8px" readonly></textarea>
                </div>
              </div>
              <div class="card">
                <div class="hd"><h2>Ocala</h2></div>
                <div class="bd">
                  <a class="btn" target="_blank" id="mhOca" href="#">Open Ocala profile</a>
                  <textarea id="mhOcaNote" class="small" style="margin-top:8px" readonly></textarea>
                </div>
              </div>
            </div>
            <div class="notice small" style="margin-top:8px">Set real links in Admin Export file under key <code>mhLinks</code> or by calling <code>setMhLinks()</code> in console.</div>
          </div>
        </aside>
      </div>
    </section>
  </main>

  <footer>
    <div class="foot">
      <div class="stack small">
        <span class="muted">HT AIOS</span>
        <span class="pill">v19</span>
        <label class="pill">Owner pro mode <input type="checkbox" id="proToggle" aria-label="Owner pro mode"></label>
      </div>
      <div class="stack small">
        <a class="pill" href="#" onclick="window.scrollTo({top:0,behavior:'smooth'})">Top</a>
        <a class="pill" href="#" onclick="location.hash='quote'">Quote</a>
        <a class="pill" href="#" onclick="location.hash='book'">Book</a>
      </div>
    </div>
  </footer>

  <script>
    // Utility helpers
    const $ = s => document.querySelector(s);
    const $$ = s => Array.from(document.querySelectorAll(s));
    const clamp = (x,min,max)=> Math.min(Math.max(x,min),max);
    const money = n => '$' + (Math.round(n*100)/100).toFixed(2);
    const ServiceLabel = code => ({ labor:'Labor only', pack:'Pack or unpack', clean:'Cleaning', localSpecial:'Local in town special', out:'Out of town' })[code]||code;

    // State
    const state = {
      bookings: JSON.parse(localStorage.getItem('bookings')||'[]'),
      pricing: loadPricing(),
      marketingLeads: JSON.parse(localStorage.getItem('marketingLeads')||'[]'),
      marketingSpend: JSON.parse(localStorage.getItem('marketingSpend')||'[]'),
    };

    function loadPricing(){
      const d = {
        baseTrip:79, perMile:2, hourlyPerMover:55, minHours:2,
        stairsPerFlight:20, heavyItem:45, sameDayFee:75, weekendFee:40,
        discountPct:0, taxPct:0,
        localFlat:499, localHours:4, depositDown:150,
        outBase:999, outMiles:50,
        mhLinks:{ gnv:"https://example.com/your-movinghelper-gainesville", oca:"https://example.com/your-movinghelper-ocala" },
        promos:{ SUMMER10:0.10, LOCAL25:0.25 }
      };
      try { return Object.assign(d, JSON.parse(localStorage.getItem('pricing')||'{}')); } catch(e){ return d; }
    }

    // Pricing save and fill
    function savePricing(){
      const p = state.pricing;
      p.baseTrip = num('#baseTrip');
      p.perMile = num('#perMile');
      p.hourlyPerMover = num('#hourly');
      p.minHours = num('#minHours');
      p.stairsPerFlight = num('#stairsFee');
      p.heavyItem = num('#heavyFee');
      p.sameDayFee = num('#sameDayFee');
      p.weekendFee = num('#weekendFee');
      p.discountPct = num('#discountPct');
      p.taxPct = num('#taxPct');
      p.localFlat = num('#localFlat');
      p.localHours = num('#localHours');
      p.depositDown = num('#depositDown');
      p.outBase = num('#outBase');
      p.outMiles = num('#outMiles');
      localStorage.setItem('pricing', JSON.stringify(p));
      $('#pricingVersion').textContent = 'pricing saved ' + new Date().toLocaleString();
      toast('Pricing saved');
      updateMhUi();
    }
    function resetPricing(){ localStorage.removeItem('pricing'); state.pricing = loadPricing(); fillAdmin(); toast('Defaults restored'); updateMhUi(); }
    function fillAdmin(){ const p = state.pricing; set('#baseTrip', p.baseTrip); set('#perMile', p.perMile); set('#hourly', p.hourlyPerMover); set('#minHours', p.minHours); set('#stairsFee', p.stairsPerFlight); set('#heavyFee', p.heavyItem); set('#sameDayFee', p.sameDayFee); set('#weekendFee', p.weekendFee); set('#discountPct', p.discountPct); set('#taxPct', p.taxPct); set('#localFlat', p.localFlat); set('#localHours', p.localHours); set('#depositDown', p.depositDown); set('#outBase', p.outBase); set('#outMiles', p.outMiles); }

    function num(sel){ return Math.max(0, Number($(sel).value||0)); }
    function set(sel, v){ $(sel).value = v; }

    // Quote engine with promo code support
    function computeTotals(form, p){
      const svc = form.svc;
      const crew = form.crew;
      const hours = Math.max(p.minHours, form.hours);
      const travel = Math.max(0, form.miles) * p.perMile + p.baseTrip;
      const stairs = Math.max(0, form.stairs) * p.stairsPerFlight;
      const heavy = Math.max(0, form.heavy) * p.heavyItem;
      const flags = (form.sameDay? p.sameDayFee:0) + (form.weekend? p.weekendFee:0);

      let labor = crew * p.hourlyPerMover * hours;
      let special = 0;

      if(svc==='localSpecial'){
        special = p.localFlat; // covers truck and 2 movers up to localHours
        const includedMovers = 2; const extraMovers = Math.max(0, crew - includedMovers);
        const extraHours = Math.max(0, hours - p.localHours);
        labor = 0;
        if(extraMovers>0){ labor += extraMovers * p.hourlyPerMover * hours; }
        if(extraHours>0){ labor += includedMovers * p.hourlyPerMover * extraHours + extraMovers * p.hourlyPerMover * extraHours; }
      }

      if(svc==='out'){
        const extraMiles = Math.max(0, form.miles - p.outMiles);
        const outTravel = p.outBase + extraMiles * p.perMile;
        return finalize(outTravel + labor + stairs + heavy + flags, p, {travel: outTravel, labor, stairs, heavy, flags, special:0}, form.promo);
      }

      return finalize(travel + labor + stairs + heavy + flags + special, p, {travel, labor, stairs, heavy, flags, special}, form.promo);
    }

    function finalize(sub, p, parts, promo){
      let discount = sub * clamp(p.discountPct,0,1);
      if(promo && p.promos && p.promos[promo]){ discount += sub * clamp(p.promos[promo],0,1); }
      const taxed = (sub - discount) * (1 + clamp(p.taxPct,0,1));
      const total = Math.round(taxed*100)/100;
      return { total, parts, discount, tax: taxed - (sub - discount), sub };
    }

    function calcQuote(){
      if(!$('#qForm').checkValidity()){ $('#qForm').reportValidity(); return; }
      const p = state.pricing;
      const form = {
        svc: $('#svc').value,
        crew: Number($('#crew').value),
        hours: Number($('#hours').value||0),
        miles: Number($('#miles').value||0),
        stairs: Number($('#stairs').value||0),
        heavy: Number($('#heavy').value||0),
        sameDay: $('#sameDay').checked,
        weekend: $('#weekend').checked,
        promo: ($('#promo').value||'').trim().toUpperCase() || null,
      };
      const res = computeTotals(form, p);
      const parts = res.parts;
      const rows = [
        ['Dispatch and travel', parts.travel],
        ['Labor', parts.labor],
        ['Stairs', parts.stairs],
        ['Heavy items', parts.heavy],
        ['Same day or weekend', parts.flags],
        ['Local special flat', parts.special]
      ].filter(x=>x[1]>0).map(([k,v])=>`<div class="kv"><span>${k}</span><b>${money(v)}</b></div>`).join('');
      const svcLabel = ServiceLabel(form.svc);
      $('#est').innerHTML = `
        <div class="kv"><span class="muted">Service</span><b>${svcLabel} • Crew ${form.crew}</b></div>
        ${rows}
        <div class="kv"><span>Discount</span><b>${res.discount?('-'+money(res.discount)):'$0.00'}</b></div>
        <div class="kv"><span>Tax</span><b>${money(res.tax)}</b></div>
        <div class="kv" style="border-bottom:none"><span class="total">Total estimate</span><span class="total">${money(res.total)}</span></div>
      `;

      const specialMsg = $('#specialMsg');
      specialMsg.hidden = true;
      if($('#svc').value==='localSpecial'){
        specialMsg.hidden = false;
        specialMsg.innerHTML = `Reserve with a ${money(p.depositDown)} depot down. Includes ${p.localHours} hours with 2 movers and truck. Time beyond that is billed hourly.`;
      }
      if($('#needsStorage').checked){
        specialMsg.hidden = false;
        specialMsg.innerHTML = `You noted storage delivery. After you reserve we will route you to our preferred partner flow for storage delivery. This keeps things smooth.`;
      }
      // Tag last quote for partner routing speed
      localStorage.setItem('lastQuote', JSON.stringify({form, res, at:Date.now()}));
    }

    function copyQuote(){
      const p = state.pricing;
      const last = JSON.parse(localStorage.getItem('lastQuote')||'null');
      if(!last){ toast('Calculate first'); return; }
      const f = last.form; const r = last.res;
      const tag = `utm_source=site&utm_medium=quote&utm_campaign=ht_${new Date().toISOString().slice(0,10)}`;
      const text = [
        `Service: ${ServiceLabel(f.svc)} | Crew ${f.crew}`,
        `Hours: ${f.hours} | Miles: ${f.miles}`,
        `Stairs: ${f.stairs} | Heavy: ${f.heavy}`,
        `Same day: ${f.sameDay?'Yes':'No'} | Weekend: ${f.weekend?'Yes':'No'}`,
        `Estimate: ${money(r.total)}`,
        `Deposit to reserve local special: ${money(p.depositDown)}`,
        `Promo: ${f.promo || 'None'}`,
        `Tag: ${tag}`
      ].join('\n');
      navigator.clipboard.writeText(text).then(()=>{ $('#tagStatus').textContent = 'Quote copied with tracking tag'; toast('Quote copied'); });
    }

    function makeBooking(){
      if(!$('#bForm').checkValidity()){ $('#bForm').reportValidity(); return; }
      const b = {
        name: $('#bName').value.trim(), phone: cleanPhone($('#bPhone').value), email: $('#bEmail').value.trim(),
        crew: Number($('#bCrew').value), svc: $('#bSvc').value, date: $('#bDate').value, window: $('#bWin').value,
        from: $('#bFrom').value.trim(), to: $('#bTo').value.trim(), notes: $('#bNotes').value.trim(),
        at: Date.now(), id: 'B' + Math.random().toString(36).slice(2,8).toUpperCase(),
        source: getMarketingAttribution().source, campaign: getMarketingAttribution().campaign,
        quotedValue: (JSON.parse(localStorage.getItem('lastQuote')||'null')||{}).res?.total || 0
      };
      if(!validEmail(b.email)){ toast('Enter a valid email'); return; }
      if(b.phone.length < 10){ toast('Enter a valid phone'); return; }
      state.bookings.push(b);
      localStorage.setItem('bookings', JSON.stringify(state.bookings));
      state.marketingLeads.push({
        id: 'L' + b.id, createdAt: new Date().toISOString(), name: b.name, phone: b.phone, service: ServiceLabel(b.svc),
        source: b.source, campaign: b.campaign, status: 'Booked', quoteValue: b.quotedValue || 0,
        bookedRevenue: b.quotedValue || 0, completedRevenue: 0, laborCost: 0, platformFees: 0, otherDirectCost: 0,
        followup: '', notes: 'Website booking ' + b.id, bookingId: b.id
      });
      localStorage.setItem('marketingLeads', JSON.stringify(state.marketingLeads));
      renderMarketing();
      toast('Reserved ' + b.id);
      $('#bookHint').textContent = `Saved booking ${b.id}. You can export from Debug.`;
      renderProvider();
    }

    function prefillDeposit(){
      const p = state.pricing;
      const msg = `To reserve the local special, pay the depot down of ${money(p.depositDown)}. Reply DONE after payment.`;
      navigator.clipboard.writeText(msg).then(()=>toast('Deposit message copied'));
    }

    function renderProvider(){
      const jobs = state.bookings.slice(-10).reverse().map(b=>{
        return `<div class="notice" style="margin-top:8px">
          <div><b>${b.name}</b> • ${ServiceLabel(b.svc)} • Crew ${b.crew}</div>
          <div class="small muted">${b.date||'TBD'} ${b.window||''} • ${b.from||''} → ${b.to||''}</div>
          <div class="small">Notes: ${b.notes||'None'}</div>
          <div class="small">Code: ${b.id}</div>
        </div>`
      }).join('') || '<div class="muted small">No bookings yet</div>';
      $('#pJobs').innerHTML = jobs;
      // Home glance
      $('#openJobs').textContent = state.bookings.length;
      $('#crewsOn').textContent = Math.min(state.bookings.length, 3);
      const next = state.bookings.at(-1);
      $('#nextStart').textContent = next? (next.date||'TBD') + ' ' + (next.window||''): 'None';
    }

    function logHours(){
      const i = $('#pIn').value || '08:00';
      const o = $('#pOut').value || '17:00';
      const txt = `Crew hours logged ${i} to ${o} on ${new Date().toLocaleDateString()}`;
      $('#hoursLog').textContent = txt;
      navigator.clipboard.writeText(txt).then(()=>toast('Hours copied'));
    }

    function saveNote(){ const v = $('#pNote').value.trim(); if(!v) return; localStorage.setItem('lastNote', v); toast('Note saved'); }
    function copyNote(){ const v = localStorage.getItem('lastNote')||''; if(!v) { toast('Save a note first'); return;} navigator.clipboard.writeText(v).then(()=>toast('Note copied')); }

    function downloadFile(name, text){
      const a = document.createElement('a');
      a.href = URL.createObjectURL(new Blob([text], {type:'application/json'}));
      a.download = name; a.click(); URL.revokeObjectURL(a.href);
    }

    function exportSettings(){ downloadFile('pricing.json', JSON.stringify(state.pricing,null,2)); }

    function revealPartners(){ $('#partners').style.display = 'block'; updateMhUi(); }

    function setMhLinks(obj){ state.pricing.mhLinks = Object.assign(state.pricing.mhLinks||{}, obj||{}); localStorage.setItem('pricing', JSON.stringify(state.pricing)); updateMhUi(); }

    function updateMhUi(){
      const {mhLinks} = state.pricing;
      const tag = '?utm_source=site&utm_medium=partner_hub&utm_campaign=ht_ref';
      const g = (mhLinks.gnv||'#') + tag; const o = (mhLinks.oca||'#') + tag;
      const last = JSON.parse(localStorage.getItem('lastQuote')||'null');
      const blurb = (city) => {
        const base = `Referral from Thoroughbred site for storage delivery in ${city}. We are handling labor and customer wants smooth storage handling. Please prioritize.`;
        const q = last? ` Quote ${ServiceLabel(last.form.svc)} crew ${last.form.crew} hours ${last.form.hours} miles ${last.form.miles} est ${money(last.res.total)}.`:'';
        const id = state.bookings.at(-1)?.id || 'N A';
        return base + q + ` Job code ${id}.`;
      };
      const gEl = $('#mhGnv'); if(gEl){ gEl.href = g; }
      const oEl = $('#mhOca'); if(oEl){ oEl.href = o; }
      const gn = $('#mhGnvNote'); if(gn){ gn.value = blurb('Gainesville'); }
      const on = $('#mhOcaNote'); if(on){ on.value = blurb('Ocala'); }
    }

    function cleanPhone(s){ return (s||'').replace(/\D/g,''); }
    function validEmail(s){ return /.+@.+\..+/.test(s||''); }

    // Small toast
    function toast(msg){
      let t = document.createElement('div');
      t.textContent = msg; t.style.position='fixed'; t.style.right='16px'; t.style.bottom='16px'; t.style.padding='10px 14px'; t.style.borderRadius='12px'; t.style.background='#0d1d52'; t.style.border='1px solid #2a3d85'; t.style.boxShadow='var(--shadow)'; t.style.zIndex=1000; document.body.appendChild(t);
      setTimeout(()=>{ t.remove(); }, 1600);
    }

    // MARKETING COMMAND CENTER — local browser ledger with UTM attribution
    const marketingChannels = ['Facebook','Craigslist','MovingHelp','Google','Website / direct','Referral','Repeat customer','Other'];
    const escapeMarketing = v => String(v==null?'':v).replace(/[&<>"']/g, c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
    function getMarketingAttribution(){
      const q = new URLSearchParams(location.search);
      const raw = (q.get('utm_source')||q.get('source')||'').toLowerCase();
      const campaign = q.get('utm_campaign')||q.get('campaign')||'';
      const map = {'facebook':'Facebook','fb':'Facebook','craigslist':'Craigslist','movinghelp':'MovingHelp','google':'Google','referral':'Referral'};
      return {source:map[raw]|| (raw ? 'Other' : 'Website / direct'), campaign};
    }
    function saveMarketingData(){
      localStorage.setItem('marketingLeads', JSON.stringify(state.marketingLeads));
      localStorage.setItem('marketingSpend', JSON.stringify(state.marketingSpend));
    }
    function addMarketingLead(e){
      e.preventDefault();
      const lead={
        id:'L'+Date.now().toString(36).toUpperCase(), createdAt:new Date().toISOString(),
        name:$('#mlName').value.trim(), phone:$('#mlPhone').value.trim(), service:$('#mlService').value,
        source:$('#mlSource').value, campaign:$('#mlCampaign').value.trim(), status:$('#mlStatus').value,
        quoteValue:Number($('#mlQuote').value||0), bookedRevenue:0, completedRevenue:0, laborCost:0,
        platformFees:0, otherDirectCost:0, followup:$('#mlFollowup').value, notes:$('#mlNotes').value.trim()
      };
      if(!lead.name){toast('Enter a lead name');return;}
      if(lead.status==='Booked') lead.bookedRevenue=lead.quoteValue;
      if(lead.status==='Completed'){lead.bookedRevenue=lead.quoteValue;lead.completedRevenue=lead.quoteValue;lead.completedAt=new Date().toISOString();}
      state.marketingLeads.unshift(lead); saveMarketingData(); $('#mLeadForm').reset(); renderMarketing(); toast('Lead saved');
    }
    function addMarketingSpend(e){
      e.preventDefault();
      const amount=Number($('#msAmount').value||0);
      if(!(amount>=0)){toast('Enter a valid spend amount');return;}
      const spend={id:'S'+Date.now().toString(36).toUpperCase(),date:$('#msDate').value,channel:$('#msChannel').value,campaign:$('#msCampaign').value.trim(),amount,notes:$('#msNotes').value.trim(),createdAt:new Date().toISOString()};
      state.marketingSpend.unshift(spend); saveMarketingData(); $('#mSpendForm').reset(); $('#msDate').value=new Date().toISOString().slice(0,10); renderMarketing(); toast('Spend recorded');
    }
    function saveMarketingLeadRow(id,button){
      const row=button.closest('tr'); const lead=state.marketingLeads.find(x=>x.id===id); if(!lead||!row)return;
      const val=name=>Number(row.querySelector('[data-field="'+name+'"]').value||0);
      const oldStatus=lead.status;
      lead.status=row.querySelector('[data-field="status"]').value;
      lead.bookedRevenue=val('bookedRevenue'); lead.completedRevenue=val('completedRevenue');
      lead.laborCost=val('laborCost'); lead.platformFees=val('platformFees'); lead.otherDirectCost=val('otherDirectCost');
      if(lead.status==='Completed' && oldStatus!=='Completed') lead.completedAt=new Date().toISOString();
      if(lead.status!=='Completed') lead.completedAt=lead.completedAt||'';
      saveMarketingData(); renderMarketing(); toast('Lead economics updated');
    }
    function renderMarketing(){
      if(!$('#mLeadRows'))return;
      const leads=state.marketingLeads||[], spends=state.marketingSpend||[];
      const totalSpend=spends.reduce((a,x)=>a+Number(x.amount||0),0);
      const completed=leads.filter(x=>x.status==='Completed');
      const booked=leads.filter(x=>['Booked','Completed'].includes(x.status));
      const revenue=completed.reduce((a,x)=>a+Number(x.completedRevenue||0),0);
      const costs=completed.reduce((a,x)=>a+Number(x.laborCost||0)+Number(x.platformFees||0)+Number(x.otherDirectCost||0),0);
      $('#mLeads').textContent=leads.length;
      $('#mConversion').textContent=leads.length?(booked.length/leads.length*100).toFixed(1)+'%':'—';
      $('#mRevenue').textContent=money(revenue); $('#mSpend').textContent=money(totalSpend);

      const channels=[...new Set([...marketingChannels,...leads.map(x=>x.source||'Other'),...spends.map(x=>x.channel||'Other')])];
      $('#mChannelRows').innerHTML=channels.map(ch=>{
        const ls=leads.filter(x=>(x.source||'Other')===ch), cs=ls.filter(x=>x.status==='Completed');
        const rev=cs.reduce((a,x)=>a+Number(x.completedRevenue||0),0);
        const direct=cs.reduce((a,x)=>a+Number(x.laborCost||0)+Number(x.platformFees||0)+Number(x.otherDirectCost||0),0);
        const ad=spends.filter(x=>x.channel===ch).reduce((a,x)=>a+Number(x.amount||0),0);
        const contribution=rev-direct, after=contribution-ad;
        const roi=ad>0?((after/ad)*100).toFixed(1)+'%':'N/A';
        return '<tr><td>'+escapeMarketing(ch)+'</td><td align="center">'+ls.length+'</td><td align="center">'+ls.filter(x=>['Booked','Completed'].includes(x.status)).length+'</td><td align="right">'+money(rev)+'</td><td align="right">'+money(direct)+'</td><td align="right">'+money(ad)+'</td><td align="right">'+money(after)+'</td><td align="right">'+roi+'</td></tr>';
      }).join('');

      const statusOptions=['New','Contacted','Quoted','Follow-up','Booked','Completed','Lost','Cancelled'];
      $('#mLeadRows').innerHTML=leads.length?leads.map(x=>{
        const contribution=Number(x.completedRevenue||0)-Number(x.laborCost||0)-Number(x.platformFees||0)-Number(x.otherDirectCost||0);
        return '<tr><td style="padding:8px 4px"><b>'+escapeMarketing(x.name)+'</b><div class="small muted">'+escapeMarketing(x.service)+' • '+escapeMarketing(x.phone||'')+'</div><div class="small muted">'+escapeMarketing(x.followup?'Follow-up: '+x.followup:'')+'</div></td>'+
          '<td>'+escapeMarketing(x.source)+'<div class="small muted">'+escapeMarketing(x.campaign||'')+'</div></td>'+
          '<td><select data-field="status">'+statusOptions.map(st=>'<option '+(x.status===st?'selected':'')+'>'+st+'</option>').join('')+'</select></td>'+
          '<td><input data-field="bookedRevenue" type="number" min="0" step=".01" style="width:95px" value="'+Number(x.bookedRevenue||0)+'"></td>'+
          '<td><input data-field="completedRevenue" type="number" min="0" step=".01" style="width:95px" value="'+Number(x.completedRevenue||0)+'"></td>'+
          '<td><input data-field="laborCost" type="number" min="0" step=".01" style="width:85px" value="'+Number(x.laborCost||0)+'"></td>'+
          '<td><input data-field="platformFees" type="number" min="0" step=".01" style="width:85px" value="'+Number(x.platformFees||0)+'"></td>'+
          '<td><input data-field="otherDirectCost" type="number" min="0" step=".01" style="width:85px" value="'+Number(x.otherDirectCost||0)+'"></td>'+
          '<td align="right">'+money(contribution)+'</td><td><button class="btn secondary" type="button" onclick="saveMarketingLeadRow(\''+x.id+'\',this)">Save</button></td></tr>';
      }).join(''):'<tr><td colspan="10" class="muted">No leads entered yet.</td></tr>';

      $('#mSpendRows').innerHTML=spends.length?spends.slice(0,12).map(x=>'<div class="kv"><span>'+escapeMarketing(x.date)+' • '+escapeMarketing(x.channel)+' • '+escapeMarketing(x.campaign||'')+'<div class="small muted">'+escapeMarketing(x.notes||'')+'</div></span><b>'+money(x.amount)+'</b></div>').join(''):'<div class="muted small">No spend recorded.</div>';
      updateMarketingPlan();
    }
    function updateMarketingPlan(){
      const goal=Number($('#mpOwnerGoal')?.value||144000), margin=clamp(Number($('#mpMargin')?.value||40)/100,.01,1);
      const targetRevenue=goal/margin/12;
      const done=(state.marketingLeads||[]).filter(x=>x.status==='Completed');
      const booked=(state.marketingLeads||[]).filter(x=>['Booked','Completed'].includes(x.status));
      const avg=done.length?done.reduce((a,x)=>a+Number(x.completedRevenue||0),0)/done.length:0;
      const conversion=state.marketingLeads.length?booked.length/state.marketingLeads.length:0;
      const jobs=avg>0?targetRevenue/avg:0, leads=conversion>0?jobs/conversion:0, cpl=Number($('#mpCpl')?.value||0);
      $('#mpRevenueTarget').textContent=money(targetRevenue);
      $('#mpAvgTicket').textContent=avg?money(avg):'—';
      $('#mpJobsNeeded').textContent=avg?Math.ceil(jobs).toString():'—';
      $('#mpLeadsNeeded').textContent=conversion?Math.ceil(leads).toString():'—';
      $('#mpBudgetNote').textContent=avg&&conversion&&cpl>0?
        'At the entered cost per lead, estimated monthly paid acquisition budget: '+money(leads*cpl)+'. Uses this Job Log’s observed lead-to-booking conversion and completed average ticket; it does not prove those rates will hold at higher volume.':
        'Required monthly revenue is '+money(targetRevenue)+'. Add completed job values, build a measured lead-to-booking conversion rate, and enter a target cost per lead to estimate a monthly acquisition budget. The margin is an editable planning assumption, not verified current profit.';
    }
    function exportMarketingData(){
      downloadFile('thoroughbred-marketing-ledger.json',JSON.stringify({exportedAt:new Date().toISOString(),leads:state.marketingLeads,spend:state.marketingSpend},null,2));
    }
    $('#mLeadForm').addEventListener('submit',addMarketingLead);
    $('#mSpendForm').addEventListener('submit',addMarketingSpend);
    $('#mExportBtn').addEventListener('click',exportMarketingData);
    $('#mpRecalc').addEventListener('click',updateMarketingPlan);
    $('#mpOwnerGoal').addEventListener('change',updateMarketingPlan);
    $('#mpMargin').addEventListener('change',updateMarketingPlan);
    $('#mpCpl').addEventListener('change',updateMarketingPlan);
    $('#msDate').value=new Date().toISOString().slice(0,10);

    // Tab router
    function showTab(name){
      $$('.view').forEach(v=>v.classList.add('hidden'));
      $('#' + name).classList.remove('hidden');
      $$('#tabs .tab').forEach(t=>{
        const active = t.dataset.tab===name; t.classList.toggle('active', active); t.setAttribute('aria-selected', active ? 'true':'false');
      });
      location.hash = name;
      if(name==='provider') renderProvider();
      if(name==='marketing') renderMarketing();
    }
    $$('#tabs .tab').forEach(t=> t.addEventListener('click', ()=> showTab(t.dataset.tab)));

    // Global listeners
    $('#copyBtn').addEventListener('click', copyQuote);
    $('#depositBtn').addEventListener('click', prefillDeposit);
    $('#logBtn').addEventListener('click', logHours);
    $('#saveNoteBtn').addEventListener('click', saveNote);
    $('#copyNoteBtn').addEventListener('click', copyNote);
    $('#dlBookings').addEventListener('click', ()=> downloadFile('bookings.json', JSON.stringify(state.bookings,null,2)));
    $('#dlPricing').addEventListener('click', ()=> downloadFile('pricing.json', localStorage.getItem('pricing')||'{}'));
    $('#clearBtn').addEventListener('click', ()=>{ localStorage.clear(); toast('Local storage cleared'); });
    $('#revealBtn').addEventListener('click', revealPartners);
    $('#resetBtn').addEventListener('click', resetPricing);
    $('#exportBtn').addEventListener('click', exportSettings);
    $('#importBtn').addEventListener('click', ()=> document.getElementById('importFile').click());
    document.getElementById('importFile').addEventListener('change', (e)=>{
      const file = e.target.files[0]; if(!file) return;
      const fr = new FileReader();
      fr.onload = () => { try{ localStorage.setItem('pricing', fr.result); state.pricing = loadPricing(); fillAdmin(); updateMhUi(); toast('Imported'); } catch(err){ toast('Invalid file'); } };
      fr.readAsText(file);
    });

    // Hash routing and pro toggle
    window.addEventListener('hashchange', ()=>{ const h = location.hash.replace('#','')||'home'; if($('#'+h)) showTab(h); });
    $('#proToggle').addEventListener('change', (e)=>{ if(e.target.checked) revealPartners(); else $('#partners').style.display='none'; });

    // Accessibility: keyboard tabs
    $('#tabs').addEventListener('keydown', (e)=>{
      const tabs = $$('#tabs .tab'); const i = tabs.findIndex(x=>x.classList.contains('active'));
      if(['ArrowRight','ArrowLeft','Home','End'].includes(e.key)) e.preventDefault();
      if(e.key==='ArrowRight') tabs[(i+1)%tabs.length].click();
      if(e.key==='ArrowLeft') tabs[(i-1+tabs.length)%tabs.length].click();
      if(e.key==='Home') tabs[0].click();
      if(e.key==='End') tabs[tabs.length-1].click();
    });

    // Boot
    (function boot(){
      fillAdmin(); renderProvider(); updateMhUi(); renderMarketing();
      const h = location.hash.replace('#','')||'home'; showTab(h);
      const d = new Date(); d.setDate(d.getDate()+2); const iso = d.toISOString().slice(0,10);
      if($('#date')) $('#date').value = iso; if($('#bDate')) $('#bDate').value = iso;
      // Quick access to partner hub with ?pro=1
      const params = new URLSearchParams(location.search); if(params.get('pro')) { $('#proToggle').checked = true; revealPartners(); }
      // Persist schema phone if you set phone in Admin later
      const schema = JSON.parse($('#schema').textContent);
      if(localStorage.getItem('bizPhone')){ schema.telephone = localStorage.getItem('bizPhone'); $('#schema').textContent = JSON.stringify(schema); }
    })();
  </script>
</body>
</html>
