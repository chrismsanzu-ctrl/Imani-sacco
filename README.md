
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#07552e">
<title>IMANI SACCO - Member Portal</title>

<style>
:root {
 --green:#08743d;
 --dark:#064526;
 --gold:#d6b447;
 --pale:#e3f5e8;
 --white:#ffffff;
 --text:#173c27;
}
* {box-sizing:border-box}
body {
 margin:0;
 font-family:Arial,sans-serif;
 background:#f4f8f4;
 color:var(--text);
}
button {font-family:inherit;cursor:pointer}
.topbar {
 background:white;
 padding:12px 17px;
 display:flex;
 justify-content:space-between;
 align-items:center;
 border-bottom:4px solid var(--gold);
}
.brand {
 display:flex;
 align-items:center;
 gap:9px;
}
.logo {width:53px;height:48px}
.brand h1 {
 margin:0;
 font-size:21px;
 color:var(--dark);
}
.brand h1 span {color:var(--green)}
.brand small {
 display:block;
 font-size:9px;
 color:#66796b;
 margin-top:3px;
}
.header-actions {
 display:flex;
 gap:15px;
}
.header-actions button {
 border:0;
 background:white;
 color:var(--dark);
 font-size:24px;
}
main {
 max-width:520px;
 margin:auto;
 padding:14px 15px 95px;
}
.page {display:none}
.page.active {display:block}

.welcome {
 background:linear-gradient(110deg,#08753e,#064526);
 color:white;
 border-radius:16px;
 padding:17px;
 display:flex;
 align-items:center;
 gap:13px;
 border-bottom:4px solid var(--gold);
 margin-bottom:13px;
}
.avatar {
 width:65px;
 height:65px;
 border-radius:50%;
 background:#e4f3e6;
 color:var(--green);
 display:grid;
 place-items:center;
 font-size:25px;
 font-weight:bold;
 border:3px solid var(--gold);
 flex-shrink:0;
}
.welcome h2 {font-size:17px;margin:0 0 7px}
.welcome p {font-size:12px;margin:0;color:#e1eee5}

.savings {
 background:linear-gradient(120deg,#08753e,#064526);
 color:white;
 border-radius:17px;
 padding:20px;
 display:flex;
 align-items:center;
 gap:18px;
 margin-bottom:13px;
 box-shadow:0 5px 15px #06452625;
}
.wallet {font-size:43px}
.savings small {font-size:15px}
.savings h2 {font-size:28px;margin:7px 0}
.savings p {font-size:10px;color:#d5e7d9;margin:0}

.grid {
 display:grid;
 grid-template-columns:1fr 1fr;
 gap:12px;
}
.stat {
 background:var(--pale);
 border:1px solid #c6e9ce;
 border-radius:15px;
 padding:15px 8px;
 text-align:center;
}
.stat .symbol {font-size:29px}
.stat small {display:block;margin-top:7px;font-size:12px}
.stat strong {display:block;font-size:17px;margin-top:6px}

.heading {
 font-size:19px;
 color:var(--dark);
 margin:19px 2px 12px;
}
.tile {
 background:var(--pale);
 border:1px solid #c6e9ce;
 border-radius:15px;
 min-height:116px;
 padding:12px 7px;
 color:var(--dark);
 display:flex;
 flex-direction:column;
 align-items:center;
 justify-content:center;
 gap:7px;
 font-weight:bold;
 font-size:13px;
 text-align:center;
}
.tile .symbol {font-size:33px;color:var(--green)}
.tile:active {background:#cdebd4}

.card {
 background:white;
 border-radius:15px;
 padding:18px;
 margin-top:15px;
 box-shadow:0 3px 12px #0000000b;
}
.card h3 {color:var(--green);margin-top:0}
.card p {font-size:13px;line-height:1.5}

.page-title {
 color:var(--dark);
 font-size:23px;
 margin:8px 0 17px;
}
label {
 display:block;
 font-size:12px;
 font-weight:bold;
 margin-top:12px;
}
input,select,textarea {
 width:100%;
 padding:13px;
 border:1px solid #d5e2d8;
 border-radius:9px;
 margin-top:7px;
 font-size:14px;
 background:white;
}
textarea {min-height:85px}
.btn {
 width:100%;
 background:var(--green);
 color:white;
 padding:14px;
 border:0;
 border-radius:9px;
 font-weight:bold;
 margin-top:14px;
}
.btn.gold {background:var(--gold);color:#193b26}
.btn.light {background:var(--pale);color:var(--dark)}
.notice {
 background:#fff8e6;
 border-left:4px solid var(--gold);
 padding:12px;
 font-size:12px;
 line-height:1.5;
 border-radius:5px;
 margin-bottom:14px;
}
.item {
 border-bottom:1px solid #e9eee9;
 padding:13px 0;
 font-size:13px;
}
.muted {font-size:12px;color:#788b7d}

.bottom {
 position:fixed;
 bottom:0;
 left:0;
 right:0;
 background:var(--dark);
 border-top:4px solid var(--gold);
 display:flex;
 justify-content:space-around;
 padding:8px 2px;
 z-index:10;
}
.bottom button {
 background:none;
 border:0;
 color:white;
 font-size:10px;
 min-width:20%;
 padding:3px;
}
.bottom button span {
 display:block;
 font-size:22px;
 margin-bottom:4px;
}
.bottom button.active {color:#ffdc62}

footer {
 text-align:center;
 color:#809084;
 font-size:10px;
 padding:20px;
}
@media(max-width:360px) {
 .brand h1 {font-size:18px}
 .savings h2 {font-size:24px}
 .welcome h2 {font-size:15px}
}
</style>
</head>

<body>

<header class="topbar">
 <div class="brand">
  <svg class="logo" viewBox="0 0 110 100">
   <circle cx="25" cy="19" r="11" fill="#08743d"/>
   <circle cx="55" cy="10" r="12" fill="#08743d"/>
   <circle cx="85" cy="19" r="11" fill="#08743d"/>
   <path d="M8 65 Q8 34 25 33 Q42 34 43 65Z" fill="#08743d"/>
   <path d="M34 64 Q35 24 55 23 Q75 24 76 64Z" fill="#08743d"/>
   <path d="M67 65 Q68 34 85 33 Q102 34 102 65Z" fill="#08743d"/>
   <path d="M7 75 Q30 61 55 78 Q80 61 103 75 L55 95Z" fill="#d6b447"/>
   <path d="M12 76 Q33 66 55 81 Q77 66 98 76 L55 89Z" fill="white"/>
   <path d="M55 79 L55 90" stroke="#08743d" stroke-width="2"/>
  </svg>
  <div>
   <h1>IMANI <span>SACCO</span></h1>
   <small>SAVE TOGETHER. GROW TOGETHER.</small>
  </div>
 </div>
 <div class="header-actions">
  <button onclick="openPage('notifications')">♧</button>
  <button onclick="alert('Menu coming soon')">☰</button>
 </div>
</header>

<main>

<!-- HOME DASHBOARD -->
<section id="home" class="page active">

 <div class="welcome">
  <div class="avatar">IM</div>
  <div>
   <h2>Welcome, IMANI Member</h2>
   <p>Member No: IMN00123</p>
   <p style="color:#f5d775;margin-top:6px">
    Your financial home
   </p>
  </div>
 </div>

 <div class="savings">
  <div class="wallet">👛</div>
  <div>
   <small>My Savings</small>
   <h2>KSh 25,000</h2>
   <p>SAMPLE BALANCE</p>
  </div>
 </div>

 <div class="grid">
  <div class="stat">
   <div class="symbol">🤲</div>
   <small>My Loans</small>
   <strong>KSh 10,000</strong>
  </div>
  <div class="stat">
   <div class="symbol">👥</div>
   <small>My Shares</small>
   <strong>KSh 5,000</strong>
  </div>
 </div>

 <h3 class="heading">Choose an Action</h3>

 <div class="grid">
  <button class="tile" onclick="openPage('loan')">
   <span class="symbol">▣</span>
   Apply<br>for Loan
  </button>
  <button class="tile" onclick="openPage('repay')">
   <span class="symbol">⟳</span>
   View<br>Repayments
  </button>
  <button class="tile" onclick="openPage('statement')">
   <span class="symbol">▤</span>
   Account<br>Statement
  </button>
  <button class="tile" onclick="openPage('account')">
   <span class="symbol">♙</span>
   My Account
  </button>
 </div>

 <div class="card">
  <h3>Recent Activity</h3>
  <p class="muted">Your latest verified transactions will appear here.</p>
 </div>

</section>

<!-- REPORTS -->
<section id="reports" class="page">
 <h2 class="page-title">Reports & Statements</h2>
 <div class="card">
  <h3>My Financial Summary</h3>
  <div class="item">Savings: KSh 25,000 (sample)</div>
  <div class="item">Loans: KSh 10,000 (sample)</div>
  <div class="item">Shares: KSh 5,000 (sample)</div>
  <p class="muted">Real account information will be connected to the secure SACCO database.</p>
 </div>
</section>

<!-- NOTIFICATIONS -->
<section id="notifications" class="page">
 <h2 class="page-title">Notifications</h2>
 <div class="card">
  <h3>Welcome to IMANI SACCO</h3>
  <p>Thank you for being part of our cooperative family.</p>
  <p class="muted">Payment reminders and account notifications will appear here.</p>
 </div>
</section>

<!-- SETTINGS -->
<section id="settings" class="page">
 <h2 class="page-title">Settings</h2>
 <div class="card">
  <h3>Application Settings</h3>
  <div class="item">Application: IMANI SACCO</div>
  <div class="item">Theme: Green and Gold</div>
  <div class="item">Account: Demonstration mode</div>
  <p class="muted">Security and personal settings will be added with member authentication.</p>
 </div>
</section>

<!-- LOAN APPLICATION -->
<section id="loan" class="page">
 <h2 class="page-title">Loan Application</h2>
 <div class="card">
  <div class="notice">
   Demonstration only. This form does not submit a real loan application.
  </div>
  <form onsubmit="demoSubmit(event,'Loan application recorded for demonstration.')">
   <label>Loan Type</label>
   <select required>
    <option>Development Loan</option>
    <option>Emergency Loan</option>
    <option>Education Loan</option>
    <option>Business Loan</option>
   </select>
   <label>Amount Requested (KSh)</label>
   <input type="number" min="1" required placeholder="Enter amount">
   <label>Repayment Period</label>
   <select>
    <option>3 Months</option>
    <option>6 Months</option>
    <option>12 Months</option>
    <option>18 Months</option>
    <option>24 Months</option>
   </select>
   <label>Loan Purpose</label>
   <textarea required placeholder="Explain your loan purpose"></textarea>
   <button class="btn">SUBMIT APPLICATION</button>
  </form>
 </div>
</section>

<!-- REPAYMENTS -->
<section id="repay" class="page">
 <h2 class="page-title">My Repayments</h2>
 <div class="card">
  <h3>Loan Repayment History</h3>
  <p class="muted">Your verified loan repayments will appear here.</p>
 </div>
</section>

<!-- STATEMENT -->
<section id="statement" class="page">
 <h2 class="page-title">Account Statement</h2>
 <div class="card">
  <h3>Member Statement</h3>
  <p class="muted">Your official savings, share capital, contributions and loan transactions will appear here.</p>
 </div>
</section>

<!-- ACCOUNT -->
<section id="account" class="page">
 <h2 class="page-title">My Account</h2>
 <div class="card">
  <div class="avatar">IM</div>
  <h3>Member Information</h3>
  <div class="item">Name: IMANI Member</div>
  <div class="item">Member Number: IMN00123</div>
  <div class="item">SACCO: IMANI SACCO</div>
  <p class="muted">Sample account details. Real member profiles will be securely connected later.</p>
 </div>
</section>

</main>

<!-- BOTTOM NAVIGATION -->
<nav class="bottom">
 <button class="active" onclick="openPage('home',this)">
  <span>⌂</span>Home
 </button>
 <button onclick="openPage('reports',this)">
  <span>▥</span>Reports
 </button>
 <button onclick="openPage('notifications',this)">
  <span>♧</span>Notifications
 </button>
 <button onclick="openPage('settings',this)">
  <span>⚙</span>Settings
 </button>
</nav>

<footer>
 IMANI SACCO © 2026<br>
 Save together. Grow together.
</footer>

<script>
function openPage(id,button) {
 document.querySelectorAll('.page').forEach(p=>{
  p.classList.remove('active');
 });
 document.getElementById(id).classList.add('active');

 document.querySelectorAll('.bottom button').forEach(b=>{
  b.classList.remove('active');
 });

 if(button) {
  button.classList.add('active');
 } else {
  document.querySelector('.bottom button').classList.add('active');
 }

 window.scrollTo(0,0);
}

function demoSubmit(event,message) {
 event.preventDefault();
 alert(message+' No real SACCO transaction has taken place.');
 event.target.reset();
 openPage('home');
}
</script>

</body>
</html>
