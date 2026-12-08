[index.html](https://github.com/user-attachments/files/36029765/index.html)
# cafeteria-inventory<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Cafeteria Inventory</title>
<style>
  :root { --bg:#f6f5f2; --card:#fff; --ink:#222; --muted:#777; --accent:#2f7d5b; --warn:#c2410c; --line:#e3e0d8; }
  * { box-sizing: border-box; }
  body { margin:0; font:15px/1.4 system-ui, sans-serif; background:var(--bg); color:var(--ink); }
  header { background:var(--accent); color:#fff; padding:14px 20px; font-size:20px; font-weight:600; }
  main { display:grid; grid-template-columns: 1fr 340px; gap:16px; padding:16px; max-width:1100px; margin:auto; }
  @media (max-width:800px){ main{grid-template-columns:1fr;} }
  section { background:var(--card); border:1px solid var(--line); border-radius:10px; padding:14px; }
  h2 { margin:0 0 10px; font-size:16px; }
  input, select, button { font:inherit; padding:8px 10px; border:1px solid var(--line); border-radius:6px; }
  input[type=search] { width:100%; margin-bottom:10px; }
  button { background:var(--accent); color:#fff; border:0; cursor:pointer; }
  button.ghost { background:#eee; color:var(--ink); }
  button:disabled { opacity:.4; cursor:default; }
  table { width:100%; border-collapse:collapse; }
  th, td { text-align:left; padding:8px 6px; border-bottom:1px solid var(--line); }
  th { font-size:12px; color:var(--muted); text-transform:uppercase; }
  .low { color:var(--warn); font-weight:600; }
  .tag { font-size:11px; background:#fde8dc; color:var(--warn); padding:2px 6px; border-radius:10px; margin-left:4px; }
  .row { display:flex; gap:6px; margin-bottom:8px; }
  .row input { flex:1; min-width:0; }
  .cart-item { display:flex; align-items:center; gap:6px; padding:6px 0; border-bottom:1px solid var(--line); }
  .cart-item span.n { flex:1; }
  .cart-item input { width:70px; } .cart-item select { padding:6px; }
  .chip { display:inline-flex; gap:6px; align-items:center; background:#eef5f1; padding:3px 8px; border-radius:12px; margin:0 4px 4px 0; font-size:13px; }
  .chip b { cursor:pointer; color:var(--warn); }
  .muted { color:var(--muted); font-size:13px; }
  .switch { display:inline-flex; background:rgba(0,0,0,.18); border-radius:8px; padding:3px; }
  .switch button { background:transparent; color:#fff; padding:6px 14px; font-size:14px; }
  .switch button.active { background:#fff; color:var(--accent); font-weight:600; }
  #msg { margin-top:8px; font-size:13px; color:var(--accent); }
</style>
</head>
<body>
<header style="display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px">
  <span>☕ Cafeteria Inventory</span>
  <span id="loc-switch" class="switch">
    <button data-loc="gurgaon">📍 Gurgaon</button><button data-loc="bangalore">📍 Bangalore</button>
  </span>
  <span id="user" style="display:none;font-size:13px;font-weight:400">
    <span id="user-email"></span> <button class="ghost" id="logout" style="margin-left:6px">Sign out</button>
  </span>
</header>
<div id="gate" style="max-width:420px;margin:60px auto;text-align:center">
  <section>
    <h2>Sign in required</h2>
    <p class="muted">Sign in with your Gmail account. Restock lists will be emailed from this account.</p>
    <button id="login" style="width:100%">Sign in with Google</button>
    <p id="gate-msg" class="low" style="font-size:13px"></p>
    <button class="ghost" id="skip" style="display:none">Skip for now (demo, no sending)</button>
  </section>
</div>
<script src="https://accounts.google.com/gsi/client" async defer></script>
<main id="app" style="display:none">
  <section>
    <h2 id="stock-title">Stock</h2>
    <input type="search" id="search" placeholder="Search any item — milk, cooking oil, spoons… (Enter adds)">
    <table>
      <thead><tr><th>Item</th><th>Category</th><th>In stock</th><th>Min</th><th></th></tr></thead>
      <tbody id="stock"></tbody>
    </table>
    <details style="margin-top:14px">
      <summary>Add / manage an item</summary>
      <div class="row" style="margin-top:10px">
        <input id="n-name" placeholder="Name">
        <input id="n-cat" placeholder="Category">
      </div>
      <div class="row">
        <input id="n-qty" type="number" min="0" placeholder="In stock">
        <input id="n-min" type="number" min="0" placeholder="Min level">
        <input id="n-unit" placeholder="Unit (kg, pcs)">
        <button id="n-add">Add</button>
      </div>
      <p class="muted">Click a stock number in the table to edit it.</p>
    </details>
  </section>

  <div>
    <section style="margin-bottom:16px">
      <h2>🛒 Needed items</h2>
      <div id="cart"><p class="muted">Nothing added yet.</p></div>
      <button class="ghost" id="addLow" style="margin-top:8px">Add all low-stock items</button>
    </section>

    <section>
      <h2>✉️ Send list</h2>
      <div class="row">
        <input id="r-email" type="email" placeholder="person@example.com">
        <button id="r-add">Add</button>
      </div>
      <div id="recipients" style="margin-bottom:8px"></div>
      <div class="row">
        <button id="send" style="flex:1">Email list</button>
        <button class="ghost" id="copy">Copy</button>
      </div>
      <div id="msg"></div>
    </section>
  </div>
</main>

<script>
// Storage that never crashes the page (falls back to memory if the browser blocks it)
function safeStore(name){
  try { const a = window[name]; a.setItem('_t','1'); a.removeItem('_t'); return a; }
  catch(e){ const m={}; return {getItem:k=>(k in m?m[k]:null),setItem:(k,v)=>{m[k]=String(v)},removeItem:k=>{delete m[k]}}; }
}
const LS = safeStore('localStorage'), SS = safeStore('sessionStorage');
const $ = id => document.getElementById(id);
// ----- Locations: each has its own stock, cart and recipients -----
const LOCS = {gurgaon: 'Gurgaon', bangalore: 'Bangalore'};
let loc = LS.getItem('loc'); if (!LOCS[loc]) loc = 'gurgaon';
const key = k => `${k}:${loc}`;
const load = (k, d) => {
  let v = LS.getItem(key(k));
  if (v === null && loc === 'gurgaon') v = LS.getItem(k);      // data saved before locations existed
  return v === null ? d : JSON.parse(v);
};
const save = (k, v) => LS.setItem(key(k), JSON.stringify(v));

const SEED = {
  gurgaon: [
    {id:1, name:'Milk', cat:'Dairy', qty:4, min:10, unit:'L'},
    {id:2, name:'Coffee beans', cat:'Beverages', qty:8, min:5, unit:'kg'},
    {id:3, name:'Sugar', cat:'Pantry', qty:2, min:5, unit:'kg'},
    {id:4, name:'Paper cups', cat:'Supplies', qty:150, min:200, unit:'pcs'},
    {id:5, name:'Tea bags', cat:'Beverages', qty:300, min:100, unit:'pcs'},
    {id:6, name:'Napkins', cat:'Supplies', qty:500, min:200, unit:'pcs'},
    {id:7, name:'Bread', cat:'Bakery', qty:6, min:10, unit:'loaves'},
  ],
  bangalore: [
    {id:1, name:'Milk', cat:'Dairy', qty:20, min:12, unit:'L'},
    {id:2, name:'Coffee beans', cat:'Beverages', qty:3, min:6, unit:'kg'},
    {id:3, name:'Sugar', cat:'Pantry', qty:9, min:5, unit:'kg'},
    {id:4, name:'Paper cups', cat:'Supplies', qty:400, min:300, unit:'pcs'},
    {id:5, name:'Tea bags', cat:'Beverages', qty:40, min:100, unit:'pcs'},
    {id:6, name:'Napkins', cat:'Supplies', qty:120, min:200, unit:'pcs'},
    {id:7, name:'Filter coffee powder', cat:'Beverages', qty:2, min:4, unit:'kg'},
    {id:8, name:'Idli batter', cat:'Pantry', qty:5, min:8, unit:'kg'},
  ],
};
let items = load('items', SEED[loc]);
const UNITS = ['L','mL','kg','g','pcs','packs','boxes','bottles','cans','loaves','dozen'];
// Wider catalog so you can search items that are not in your stock list yet
const CATALOG = [
  ['Milk (full cream)','Dairy','L'],['Almond milk','Dairy','L'],['Oat milk','Dairy','L'],['Cream','Dairy','L'],['Butter','Dairy','kg'],['Cheese slices','Dairy','packs'],['Yogurt','Dairy','kg'],
  ['Orange juice','Beverages','L'],['Apple juice','Beverages','L'],['Mineral water','Beverages','bottles'],['Soda / cola','Beverages','cans'],['Iced tea','Beverages','L'],['Coffee syrup','Beverages','bottles'],['Hot chocolate powder','Beverages','kg'],['Green tea bags','Beverages','pcs'],['Instant coffee','Beverages','kg'],
  ['Cooking oil','Pantry','L'],['Olive oil','Pantry','L'],['Vinegar','Pantry','L'],['Salt','Pantry','kg'],['Flour','Pantry','kg'],['Rice','Pantry','kg'],['Honey','Pantry','kg'],['Ketchup','Pantry','bottles'],['Mayonnaise','Pantry','kg'],['Brown sugar','Pantry','kg'],['Sweetener','Pantry','boxes'],
  ['Eggs','Bakery','dozen'],['Burger buns','Bakery','packs'],['Croissants','Bakery','pcs'],['Muffins','Bakery','pcs'],
  ['Plastic spoons','Supplies','packs'],['Forks','Supplies','packs'],['Stirrers','Supplies','packs'],['Lids','Supplies','pcs'],['Takeaway boxes','Supplies','pcs'],['Paper straws','Supplies','packs'],['Tissue paper','Supplies','boxes'],['Dish soap','Cleaning','L'],['Hand wash','Cleaning','L'],['Sanitizer','Cleaning','L'],['Floor cleaner','Cleaning','L'],['Garbage bags','Cleaning','packs'],['Gloves','Cleaning','boxes'],
];

let cart = load('cart', []).filter(c => c.name);   // [{name, qty, unit}] (old-format entries dropped)
let recipients = load('recipients', []);

const esc = s => String(s).replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const inCart = name => cart.some(c => c.name.toLowerCase() === name.toLowerCase());
const round = n => Math.round(n * 100) / 100;

// "Google-style" search: every word must match (partial words ok, small typos ok)
function lev(a, b) { // edit distance
  const d = Array.from({length: a.length + 1}, (_, i) => [i]);
  for (let j = 1; j <= b.length; j++) d[0][j] = j;
  for (let i = 1; i <= a.length; i++) for (let j = 1; j <= b.length; j++) {
    d[i][j] = Math.min(d[i-1][j] + 1, d[i][j-1] + 1, d[i-1][j-1] + (a[i-1] === b[j-1] ? 0 : 1));
    if (i > 1 && j > 1 && a[i-1] === b[j-2] && a[i-2] === b[j-1]) d[i][j] = Math.min(d[i][j], d[i-2][j-2] + 1); // swapped letters = 1 typo
  }
  return d[a.length][b.length];
}
function matches(text, q) {
  const t = text.toLowerCase(), words = t.split(/[^a-z0-9]+/).filter(Boolean);
  return q.toLowerCase().split(/\s+/).filter(Boolean).every(tok =>
    t.includes(tok) || (tok.length >= 4 && words.some(w => lev(w.slice(0, tok.length), tok) <= 1)));
}

function renderStock() {
  const q = $('search').value.trim();
  const mine = items.filter(i => !q || matches(i.name + ' ' + i.cat, q));
  const known = new Set(items.map(i => i.name.toLowerCase()));
  const more = q ? CATALOG.filter(([n, c]) => !known.has(n.toLowerCase()) && matches(n + ' ' + c, q)).slice(0, 12) : [];
  let html = mine.map(i => {
    const low = i.qty <= i.min;
    return `<tr>
      <td>${esc(i.name)}${low ? '<span class="tag">low</span>' : ''}</td>
      <td>${esc(i.cat)}</td>
      <td class="${low ? 'low' : ''}"><a href="#" data-edit="${i.id}">${i.qty}</a> ${esc(i.unit)}</td>
      <td>${i.min}</td>
      <td><button data-add-item="${i.id}" ${inCart(i.name) ? 'disabled' : ''}>Add to cart</button></td>
    </tr>`;
  }).join('');
  if (q && more.length) html += `<tr><td colspan="5" class="muted" style="background:#faf9f6">Not in your stock list yet</td></tr>` +
    more.map(([n, c, u], k) => `<tr><td>${esc(n)}</td><td>${esc(c)}</td><td class="muted">—</td><td class="muted">—</td>
      <td><button data-add-cat="${k}" ${inCart(n) ? 'disabled' : ''}>Add to cart</button></td></tr>`).join('');
  if (q && !mine.some(i => i.name.toLowerCase() === q.toLowerCase()) && !more.some(m => m[0].toLowerCase() === q.toLowerCase()))
    html += `<tr><td colspan="5"><button class="ghost" data-add-custom="1">＋ Add “${esc(q)}” as a new item</button></td></tr>`;
  $('stock').innerHTML = html || '<tr><td colspan="5" class="muted">No items.</td></tr>';
  $('stock')._more = more;
}

function renderCart() {
  $('cart').innerHTML = cart.length ? cart.map((c, n) =>
    `<div class="cart-item"><span class="n">${esc(c.name)}</span>
      <input type="number" min="0" step="0.5" value="${c.qty}" data-qty="${n}">
      <select data-unit="${n}">${UNITS.map(u => `<option${u === c.unit ? ' selected' : ''}>${u}</option>`).join('')}</select>
      <button class="ghost" data-rm="${n}">✕</button></div>`).join('')
    : '<p class="muted">Nothing added yet.</p>';
  save('cart', cart);
}

function renderRecipients() {
  $('recipients').innerHTML = recipients.map((r, n) =>
    `<span class="chip">${esc(r)} <b data-rr="${n}">×</b></span>`).join('') ||
    '<p class="muted">No recipients yet.</p>';
  save('recipients', recipients);
}

function buildText() {
  const lines = cart.map(c => `- ${c.name}: ${c.qty} ${c.unit}`);
  return `Cafeteria restock request - ${LOCS[loc]} (${new Date().toLocaleDateString()})\n\n${lines.join('\n')}\n`;
}

function switchLoc(l) {
  save('items', items);                       // keep the location we're leaving
  loc = l; LS.setItem('loc', l);
  items = load('items', SEED[loc]); cart = load('cart', []).filter(c => c.name); recipients = load('recipients', []);
  $('search').value = ''; $('msg').textContent = '';
  renderAll();
}
document.querySelectorAll('#loc-switch button').forEach(b => b.onclick = () => switchLoc(b.dataset.loc));

function renderAll() {
  $('stock-title').textContent = `Stock — ${LOCS[loc]}`;
  document.title = `Cafeteria Inventory · ${LOCS[loc]}`;
  document.querySelectorAll('#loc-switch button').forEach(b => b.classList.toggle('active', b.dataset.loc === loc));
  renderStock(); renderCart(); renderRecipients(); save('items', items); }
function addToCart(name, unit, qty) { if (!inCart(name)) cart.push({name, qty: round(qty), unit}); renderAll(); }
const suggest = i => Math.max(1, i.min * 2 - i.qty);

$('search').oninput = renderStock;
$('search').onkeydown = e => {          // Enter adds the first result, or the typed text as a new item
  if (e.key !== 'Enter') return;
  const b = $('stock').querySelector('button:not([disabled])'); if (b) b.click();
};

document.body.addEventListener('click', e => {
  const t = e.target.closest('[data-add-item],[data-add-cat],[data-add-custom],[data-rm],[data-rr],[data-edit]');
  if (!t) return;
  const d = t.dataset;
  if (d.addItem) { const i = items.find(x => x.id === +d.addItem); addToCart(i.name, i.unit, suggest(i)); }
  else if (d.addCat) { const [n, , u] = $('stock')._more[+d.addCat]; addToCart(n, u, 1); }
  else if (d.addCustom) { const n = $('search').value.trim(); addToCart(n, 'pcs', 1); $('search').value = ''; renderStock(); }
  else if (d.rm) { cart.splice(+d.rm, 1); renderAll(); }
  else if (d.rr) { recipients.splice(+d.rr, 1); renderRecipients(); }
  else if (d.edit) {
    e.preventDefault();
    const i = items.find(x => x.id === +d.edit);
    const v = prompt(`Stock for ${i.name}:`, i.qty);
    if (v !== null && !isNaN(+v) && v !== '') { i.qty = +v; renderAll(); }
  }
});

document.body.addEventListener('change', e => {
  const d = e.target.dataset;
  if (d.qty !== undefined) { cart[+d.qty].qty = Math.max(0, +e.target.value || 0); renderCart(); }
  if (d.unit !== undefined) { cart[+d.unit].unit = e.target.value; renderCart(); }
});

$('addLow').onclick = () => {
  items.filter(i => i.qty <= i.min && !inCart(i.name)).forEach(i => cart.push({name: i.name, unit: i.unit, qty: round(suggest(i))}));
  renderAll();
};

$('n-add').onclick = () => {
  const name = $('n-name').value.trim(); if (!name) return;
  items.push({id: Date.now(), name, cat: $('n-cat').value.trim() || 'General',
    qty: +$('n-qty').value || 0, min: +$('n-min').value || 0, unit: $('n-unit').value.trim() || 'pcs'});
  ['n-name','n-cat','n-qty','n-min','n-unit'].forEach(k => $(k).value = '');
  renderAll();
};

$('r-add').onclick = () => {
  const v = $('r-email').value.trim();
  if (/^\S+@\S+\.\S+$/.test(v) && !recipients.includes(v)) { recipients.push(v); $('r-email').value = ''; renderRecipients(); }
  else $('msg').textContent = 'Enter a valid, new email address.';
};

/* ---------- Sign in with Google; mail is sent from the signed-in Gmail account ----------
   The password is typed on Google's own page, never on this site. */
const GOOGLE_CLIENT_ID = 'YOUR_GOOGLE_CLIENT_ID.apps.googleusercontent.com';
const configured = !GOOGLE_CLIENT_ID.startsWith('YOUR_');
let gToken = null, gEmail = null, tokenClient = null;
const gateMsg = t => $('gate-msg').textContent = t;

function showApp() {
  $('gate').style.display = 'none'; $('app').style.display = '';
  $('user').style.display = gEmail ? '' : 'none'; $('user-email').textContent = gEmail || '';
  renderAll();
}

function login() {
  if (!configured) { gateMsg('Google sign-in is not set up yet (add your Client ID in index.html).'); return; }
  if (!window.google) { gateMsg('Could not load Google sign-in. Check your internet connection.'); return; }
  tokenClient = tokenClient || google.accounts.oauth2.initTokenClient({
    client_id: GOOGLE_CLIENT_ID,
    scope: 'https://www.googleapis.com/auth/gmail.send openid email',
    callback: async resp => {
      if (resp.error || !resp.access_token) { gateMsg('Sign-in failed: ' + (resp.error_description || resp.error || 'cancelled')); return; }
      gToken = resp.access_token;
      try {
        const u = await (await fetch('https://www.googleapis.com/oauth2/v3/userinfo', {headers: {Authorization: 'Bearer ' + gToken}})).json();
        gEmail = u.email;
      } catch (e) { gEmail = null; }
      showApp();
    },
  });
  tokenClient.requestAccessToken({prompt: 'select_account'});
}

function logout() {
  if (gToken && window.google) google.accounts.oauth2.revoke(gToken, () => {});
  gToken = gEmail = null;
  $('app').style.display = 'none'; $('user').style.display = 'none'; $('gate').style.display = '';
  gateMsg('');
}

const b64 = s => btoa(String.fromCharCode(...new TextEncoder().encode(s)));
const b64url = s => b64(s).replace(/\+/g, '-').replace(/\//g, '_').replace(/=+$/, '');

$('login').onclick = login;
$('logout').onclick = logout;
if (!configured) { $('skip').style.display = ''; $('skip').onclick = showApp; }

$('send').onclick = async () => {
  if (!cart.length) { $('msg').textContent = 'Add at least one item first.'; return; }
  if (!recipients.length) { $('msg').textContent = 'Add a recipient first.'; return; }
  const subject = 'Cafeteria restock list - ' + LOCS[loc];
  if (!gToken) {                                         // demo mode: not signed in with Google
    location.href = `mailto:${recipients.join(',')}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(buildText())}`;
    $('msg').textContent = 'Not signed in with Google, so your mail app was opened. Press Send there.';
    return;
  }
  const btn = $('send'); btn.disabled = true; $('msg').textContent = 'Sending…';
  try {
    const mime = [`From: ${gEmail}`, `To: ${recipients.join(', ')}`, `Subject: =?UTF-8?B?${b64(subject)}?=`,
      'MIME-Version: 1.0', 'Content-Type: text/plain; charset=UTF-8', 'Content-Transfer-Encoding: base64', '', b64(buildText())].join('\r\n');
    const r = await fetch('https://gmail.googleapis.com/gmail/v1/users/me/messages/send', {
      method: 'POST', headers: {Authorization: 'Bearer ' + gToken, 'Content-Type': 'application/json'},
      body: JSON.stringify({raw: b64url(mime)})
    });
    if (r.status === 401) { gToken = null; throw new Error('Your Google session expired. Sign out and sign in again.'); }
    if (!r.ok) throw new Error((await r.json()).error?.message || r.statusText);
    $('msg').textContent = `✓ Sent from ${gEmail} to ${recipients.join(', ')}`;
  } catch (e) {
    $('msg').textContent = 'Could not send: ' + e.message;
  }
  btn.disabled = false;
};

$('copy').onclick = async () => {
  if (!cart.length) return;
  await navigator.clipboard.writeText(buildText());
  $('msg').textContent = 'List copied to clipboard.';
};

renderAll();
</script>
</body>
</html>
