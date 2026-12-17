
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>IMANI SACCO</title>
<style>
:root {
  --green:#176b3a;
  --dark:#104c2a;
  --light:#eaf5ed;
  --gold:#c5a34b;
  --white:#ffffff;
  --text:#24352a;
}
* {box-sizing:border-box}
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:#f3f7f3;
  color:var(--text);
}
header {
  background:var(--green);
  color:white;
  padding:20px;
  display:flex;
  align-items:center;
  justify-content:space-between;
}
.brand {font-size:23px;font-weight:bold}
.brand span {color:#e6c66f}
header small {display:block;font-size:11px;margin-top:5px}
main {
  max-width:650px;
  margin:auto;
  padding:17px;
}
.card {
  background:white;
  border-radius:14px;
  padding:19px;
  margin-bottom:16px;
  box-shadow:0 2px 10px #0000000c;
}
h2 {color:var(--green);margin-top:0}
h3 {font-size:16px;color:var(--green)}
.hero {
  background:linear-gradient(135deg,#176b3a,#104c2a);
  color:white;
  padding:25px;
  border-radius:17px;
  margin-bottom:17px;
}
.hero h2 {color:white;font-size:25px}
.gold {color:#e6c66f}
.balance {font-size:28px;font-weight:bold;margin:12px 0}
input,select,textarea {
  width:100%;
  padding:13px;
  margin:7px 0 14px;
  border:1px solid #d6e0d8;
  border-radius:9px;
  font-size:15px;
  background:white;
}
label {font-size:13px;font-weight:bold}
button {
  background:var(--green);
  color:white;
  border:0;
  padding:13px 17px;
  border-radius:9px;
  font-size:14px;
  font-weight:bold;
  cursor:pointer;
}
button:active {opacity:.8}
button.secondary {background:#e8f2e9;color:var(--green)}
button.goldbtn {background:var(--gold);color:#17291d}
.full {width:100%}
.grid {
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:12px;
}
.stat {
  background:#eaf5ed;
  border-radius:12px;
  padding:16px;
}
.stat small {color:#536b59}
.stat strong {
  display:block;
  font-size:19px;
  color:var(--green);
  margin-top:9px;
}
nav {
  position:sticky;
  bottom:0;
  background:white;
  border-top:1px solid #ddd;
  display:flex;
  justify-content:space-around;
  padding:10px 2px;
  z-index:5;
}
nav button {
  background:white;
  color:#526457;
  padding:8px 5px;
  font-size:11px;
}
nav button.active {color:var(--green)}
nav span {display:block;font-size:19px;margin-bottom:4px}
.page {display:none}
.page.active {display:block}
.notice {
  background:#fff8e5;
  border-left:4px solid var(--gold);
  padding:12px;
  font-size:13px;
  margin-bottom:15px;
  border-radius:5px;
}
.item {
  border-bottom:1px solid #eee;
  padding:12px 0;
  font-size:14px;
}
.item:last-child {border:0}
.muted {color:#718074;font-size:12px}
.hidden {display:none!important}
footer {
  text-align:center;
  color:#7c897f;
  font-size:12px;
  padding:20px;
}
</style>
</head>

<body>

<header>
  <div>
    <div class="brand">IMANI <span>SACCO</span></div>
    <small>Save together. Grow together.</small>
  </div>
  <div style="font-size:28px">🌿</div>
</header>

<main>

<!-- WELCOME / LOGIN -->
<section id="welcome" class="page active">
  <div class="hero">
    <div class="gold">WELCOME TO</div>
    <h2>IMANI SACCO</h2>
    <p>Building financial strength through unity, savings and responsible lending.</p>
    <p class="gold">Save together. Grow together.</p>
  </div>

  <div class="card">
    <h2>Member Login</h2>
    <div class="notice">
      Demonstration version. Login details are stored locally on this device.
    </div>
    <label>Member number</label>
    <input id="loginId" placeholder="Enter member number">
    <label>Password</label>
    <input id="loginPass" type="password" placeholder="Enter password">
    <button class="full" onclick="login()">Login</button>
    <p style="text-align:center">Not registered yet?</p>
    <button class="secondary full" onclick="showPage('register')">Register as a member</button>
  </div>
</section>

<!-- REGISTRATION -->
<section id="register" class="page">
  <div class="card">
    <h2>Member Registration</h2>
    <p class="muted">Demonstration registration only.</p>

    <form onsubmit="registerMember(event)">
      <label>Full name</label>
      <input id="regName" required placeholder="Full name">

      <label>Phone number</label>
      <input id="regPhone" required placeholder="07XXXXXXXX">

      <label>Email address</label>
      <input id="regEmail" type="email" placeholder="Email address">

      <label>Member number</label>
      <input id="regId" required placeholder="Assigned member number">

      <label>Create password</label>
      <input id="regPass" type="password" required minlength="6" placeholder="Create password">

      <button class="full">Create Account</button>
    </form>
    <button class="secondary full" onclick="showPage('welcome')">Back to login</button>
  </div>
</section>

<!-- DASHBOARD -->
<section id="dashboard" class="page">
  <div class="hero">
    <small>WELCOME BACK</small>
    <h2 id="memberName">Member</h2>
    <p id="memberNumber">Member account</p>
    <div class="gold">My savings balance</div>
    <div class="balance" id="savings">KSh 0.00</div>
    <small>Demonstration balance</small>
  </div>

  <div class="grid">
    <div class="stat">
      <small>My contributions</small>
      <strong id="contributions">KSh 0</strong>
    </div>
    <div class="stat">
      <small>Outstanding loans</small>
      <strong id="loanBalance">KSh 0</strong>
    </div>
  </div>

  <div class="card" style="margin-top:16px">
    <h3>Quick Services</h3>
    <div class="grid">
      <button onclick="showPage('loan')">Apply for Loan</button>
      <button onclick="showPage('payment')">Record Payment</button>
      <button class="secondary" onclick="showPage('history')">Transactions</button>
      <button class="secondary" onclick="showPage('profile')">My Profile</button>
    </div>
  </div>

  <div class="card">
    <h3>Recent Activity</h3>
    <div id="recentActivity" class="muted">No transactions yet.</div>
  </div>
</section>

<!-- LOAN APPLICATION -->
<section id="loan" class="page">
  <div class="card">
    <h2>Loan Application</h2>
    <div class="notice">
      Loan applications in this prototype are for demonstration only. No money is disbursed.
    </div>
    <form onsubmit="applyLoan(event)">
      <label>Loan type</label>
      <select id="loanType">
        <option>Development Loan</option>
        <option>Emergency Loan</option>
        <option>Education Loan</option>
        <option>Business Loan</option>
      </select>

      <label>Loan amount (KSh)</label>
      <input type="number" id="loanAmount" min="1" required placeholder="Enter amount">

      <label>Repayment period</label>
      <select id="loanPeriod">
        <option value="3">3 months</option>
        <option value="6">6 months</option>
        <option value="12">12 months</option>
        <option value="18">18 months</option>
        <option value="24">24 months</option>
      </select>

      <label>Purpose of loan</label>
      <textarea id="loanPurpose" required placeholder="Explain why you need the loan"></textarea>

      <button class="full">Submit Loan Application</button>
    </form>
  </div>
</section>

<!-- PAYMENTS -->
<section id="payment" class="page">
  <div class="card">
    <h2>Member Contributions</h2>
    <div class="notice">
      This records a payment notification locally. It does not verify or transfer money.
    </div>

    <form onsubmit="recordPayment(event)">
      <label>Payment method</label>
      <select id="payMethod">
        <option>M-Pesa</option>
        <option>Bank Transfer</option>
      </select>

      <label>Payment category</label>
      <select id="payCategory">
        <option>Monthly Contribution</option>
        <option>Share Capital</option>
        <option>Loan Repayment</option>
        <option>Other Approved Payment</option>
      </select>

      <label>Amount (KSh)</label>
      <input id="payAmount" type="number" min="1" required placeholder="Enter amount">

      <label>Transaction reference</label>
      <input id="payReference" required placeholder="M-Pesa or bank reference">

      <button class="full">Submit Payment Record</button>
    </form>
  </div>
</section>

<!-- HISTORY -->
<section id="history" class="page">
  <div class="card">
    <h2>My Transactions</h2>
    <div id="historyList">No transactions recorded.</div>
  </div>
  <div class="card">
    <h2>My Loan Applications</h2>
    <div id="loanHistory">No loan applications yet.</div>
  </div>
</section>

<!-- PROFILE -->
<section id="profile" class="page">
  <div class="card">
    <h2>My Profile</h2>
    <div id="profileInfo"></div>
    <button class="secondary full" onclick="logout()">Logout</button>
  </div>
</section>

</main>

<nav id="navigation" class="hidden">
  <button class="active" onclick="showPage('dashboard',this)">
    <span>⌂</span>Home
  </button>
  <button onclick="showPage('loan',this)">
    <span>▤</span>Loans
  </button>
  <button onclick="showPage('payment',this)">
    <span>＋</span>Payments
  </button>
  <button onclick="showPage('history',this)">
    <span>◷</span>History
  </button>
  <button onclick="showPage('profile',this)">
    <span>●</span>Profile
  </button>
</nav>

<footer>
  IMANI SACCO © 2026<br>
  Save together. Grow together.
</footer>

<script>
const getData = (key, fallback) => {
  try {
    return JSON.parse(localStorage.getItem(key)) ?? fallback;
  } catch(e) {
    return fallback;
  }
};

let members = getData("imaniMembers",[]);
let payments = getData("imaniPayments",[]);
let loans = getData("imaniLoans",[]);
let current = localStorage.getItem("imaniCurrent");

function saveData() {
  localStorage.setItem("imaniMembers",JSON.stringify(members));
  localStorage.setItem("imaniPayments",JSON.stringify(payments));
  localStorage.setItem("imaniLoans",JSON.stringify(loans));
}

function money(n) {
  return "KSh "+Number(n).toLocaleString("en-KE");
}

function showPage(id,btn) {
  document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
  document.getElementById(id).classList.add("active");

  if(btn) {
    document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
    btn.classList.add("active");
  }

  if(current) refresh();
  window.scrollTo(0,0);
}

function registerMember(e) {
  e.preventDefault();

  const id=document.getElementById("regId").value.trim();

  if(members.some(m=>m.id===id)) {
    alert("This member number already exists.");
    return;
  }

  const member={
    name:document.getElementById("regName").value.trim(),
    phone:document.getElementById("regPhone").value.trim(),
    email:document.getElementById("regEmail").value.trim(),
    id:id,
    password:document.getElementById("regPass").value,
    contributions:0
  };

  members.push(member);
  saveData();

  alert("Demonstration account created. You can now log in.");
  e.target.reset();
  showPage("welcome");
}

function login() {
  const id=document.getElementById("loginId").value.trim();
  const pass=document.getElementById("loginPass").value;

  const member=members.find(m=>m.id===id && m.password===pass);

  if(!member) {
    alert("Member account not found. Please check your details or register.");
    return;
  }

  current=id;
  localStorage.setItem("imaniCurrent",current);
  document.getElementById("navigation").classList.remove("hidden");
  showPage("dashboard");
  refresh();
}

function logout() {
  current=null;
  localStorage.removeItem("imaniCurrent");
  document.getElementById("navigation").classList.add("hidden");
  showPage("welcome");
}

function activeMember() {
  return members.find(m=>m.id===current);
}

function applyLoan(e) {
  e.preventDefault();

  const amount=Number(document.getElementById("loanAmount").value);

  loans.push({
    member:current,
    type:document.getElementById("loanType").value,
    amount:amount,
    period:document.getElementById("loanPeriod").value,
    purpose:document.getElementById("loanPurpose").value,
    status:"Pending demonstration review",
    date:new Date().toLocaleDateString()
  });

  saveData();
  e.target.reset();
  alert("Demonstration loan application submitted.");
  refresh();
  showPage("history");
}

function recordPayment(e) {
  e.preventDefault();

  payments.push({
    member:current,
    method:document.getElementById("payMethod").value,
    category:document.getElementById("payCategory").value,
    amount:Number(document.getElementById("payAmount").value),
    reference:document.getElementById("payReference").value,
    status:"Awaiting official verification",
    date:new Date().toLocaleDateString()
  });

  saveData();
  e.target.reset();
  alert("Payment record submitted for demonstration. It has NOT been credited to your SACCO account.");
  refresh();
  showPage("history");
}

function refresh() {
  const m=activeMember();
  if(!m) return;

  const mine=payments.filter(p=>p.member===current);
  const myLoans=loans.filter(l=>l.member===current);

  const savings=mine
    .filter(p=>p.category==="Monthly Contribution" && p.status==="Verified")
    .reduce((s,p)=>s+p.amount,0);

  const loanTotal=myLoans
    .filter(l=>l.status==="Approved")
    .reduce((s,l)=>s+l.amount,0);

  document.getElementById("memberName").textContent=m.name;
  document.getElementById("memberNumber").textContent="Member No: "+m.id;
  document.getElementById("savings").textContent=money(savings);
  document.getElementById("contributions").textContent=money(savings);
  document.getElementById("loanBalance").textContent=money(loanTotal);

  document.getElementById("recentActivity").innerHTML=
    mine.slice(-3).reverse().map(p=>
      `<div class="item">${p.category}<br>
      ${money(p.amount)} · ${p.date}<br>
      <span class="muted">${p.status}</span></div>`
    ).join("") || "No transactions yet.";

  document.getElementById("historyList").innerHTML=
    mine.slice().reverse().map(p=>
      `<div class="item"><b>${p.category}</b><br>
      ${money(p.amount)} · ${p.method}<br>
      Reference: ${escapeText(p.reference)}<br>
      <span class="muted">${p.date} · ${p.status}</span></div>`
    ).join("") || "No transactions recorded.";

  document.getElementById("loanHistory").innerHTML=
    myLoans.slice().reverse().map(l=>
      `<div class="item"><b>${l.type}</b><br>
      ${money(l.amount)} · ${l.period} months<br>
      <span class="muted">${l.status} · ${l.date}</span></div>`
    ).join("") || "No loan applications yet.";

  document.getElementById("profileInfo").innerHTML=`
    <div class="item"><b>Full name</b><br>${escapeText(m.name)}</div>
    <div class="item"><b>Member number</b><br>${escapeText(m.id)}</div>
    <div class="item"><b>Phone</b><br>${escapeText(m.phone)}</div>
    <div class="item"><b>Email</b><br>${escapeText(m.email || "Not supplied")}</div>
  `;
}

function escapeText(value) {
  return String(value ?? "").replace(/[&<>"']/g,c=>({
    "&":"&amp;","<":"&lt;",">":"&gt;",
    '"':"&quot;","'":"&#39;"
  }[c]));
}

// Restore the demonstration session
if(current && members.some(m=>m.id===current)) {
  document.getElementById("navigation").classList.remove("hidden");
  showPage("dashboard");
  refresh();
} else {
  current=null;
  localStorage.removeItem("imaniCurrent");
}
</script>

</body>
</html>
# Imani-sacco
