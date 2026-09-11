<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>الملعب | بطولات FC & eFootball</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;900&family=Oswald:wght@500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --pitch:#0c1410;
    --pitch-2:#111c15;
    --line:#24352a;
    --lime:#c8ff4d;
    --amber:#ffb627;
    --text:#eef2ea;
    --text-dim:#9fb0a3;
    --danger:#ff6b6b;
    --card:#141f18;
  }
  *{box-sizing:border-box;margin:0;padding:0;}
  body{
    background:var(--pitch);
    color:var(--text);
    font-family:'Tajawal',sans-serif;
    min-height:100vh;
    background-image:
      radial-gradient(circle at 15% 10%, rgba(200,255,77,0.05), transparent 40%),
      radial-gradient(circle at 85% 90%, rgba(255,182,39,0.04), transparent 40%);
  }
  .heading{font-family:'Oswald',sans-serif;text-transform:uppercase;letter-spacing:0.5px;}

  header{
    display:flex;justify-content:space-between;align-items:center;
    padding:18px 28px;border-bottom:1px solid var(--line);
    position:sticky;top:0;background:rgba(12,20,16,0.92);backdrop-filter:blur(6px);
    z-index:50;
  }
  .logo{display:flex;align-items:center;gap:10px;}
  .logo-mark{
    width:34px;height:34px;border:2px solid var(--lime);border-radius:50%;
    display:flex;align-items:center;justify-content:center;font-weight:900;color:var(--lime);
    font-family:'Oswald',sans-serif;font-size:16px;
  }
  .logo-text{font-family:'Oswald',sans-serif;font-size:22px;font-weight:700;}
  nav{display:flex;gap:26px;align-items:center;}
  nav a{color:var(--text-dim);text-decoration:none;font-weight:500;cursor:pointer;transition:color .2s;font-size:15px;}
  nav a:hover, nav a.active{color:var(--lime);}
  .nav-actions{display:flex;gap:10px;}
  .btn{
    padding:10px 20px;border-radius:4px;border:none;cursor:pointer;
    font-family:'Tajawal',sans-serif;font-weight:700;font-size:14px;
    transition:transform .15s, box-shadow .15s;
  }
  .btn:active{transform:scale(0.97);}
  .btn-lime{background:var(--lime);color:#0c1410;}
  .btn-lime:hover{box-shadow:0 0 0 3px rgba(200,255,77,0.2);}
  .btn-ghost{background:transparent;color:var(--text);border:1px solid var(--line);}
  .btn-ghost:hover{border-color:var(--lime);color:var(--lime);}
  .btn-block{width:100%;padding:13px;font-size:15px;}

  main{max-width:1100px;margin:0 auto;padding:0 24px;}

  /* HERO */
  .hero{
    display:flex;align-items:center;justify-content:space-between;
    padding:70px 0 50px;gap:40px;border-bottom:1px solid var(--line);
  }
  .hero-left{flex:1.2;}
  .eyebrow-score{
    font-family:'Oswald',sans-serif;color:var(--amber);font-size:14px;letter-spacing:2px;
    display:flex;align-items:center;gap:10px;margin-bottom:18px;
  }
  .eyebrow-score::before{content:'';width:8px;height:8px;background:var(--amber);border-radius:50%;display:inline-block;animation:pulse 1.6s infinite;}
  @keyframes pulse{0%,100%{opacity:1;}50%{opacity:0.3;}}
  .hero h1{
    font-family:'Oswald',sans-serif;font-size:56px;line-height:1.05;font-weight:700;
    margin-bottom:20px;
  }
  .hero h1 span{color:var(--lime);}
  .hero p{color:var(--text-dim);font-size:17px;line-height:1.7;max-width:480px;margin-bottom:30px;}
  .hero-cta{display:flex;gap:14px;}

  .scoreboard{
    flex:1;background:var(--card);border:1px solid var(--line);border-radius:8px;
    padding:24px;min-width:280px;
  }
  .scoreboard-title{font-family:'Oswald',sans-serif;font-size:13px;color:var(--text-dim);
    letter-spacing:1.5px;margin-bottom:16px;display:flex;justify-content:space-between;}
  .match-row{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-top:1px solid var(--line);}
  .match-row:first-of-type{border-top:none;}
  .team{display:flex;align-items:center;gap:10px;font-weight:500;}
  .team-dot{width:8px;height:8px;border-radius:50%;background:var(--text-dim);}
  .score{font-family:'Oswald',sans-serif;font-size:20px;color:var(--lime);}

  /* SECTION generic */
  section{padding:60px 0;border-bottom:1px solid var(--line);}
  .section-head{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:30px;}
  .section-head h2{font-family:'Oswald',sans-serif;font-size:30px;}
  .section-head p{color:var(--text-dim);font-size:14px;}

  .grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;}
  @media(max-width:800px){.grid-3{grid-template-columns:1fr;}.hero{flex-direction:column;}.hero h1{font-size:38px;}}

  .t-card{background:var(--card);border:1px solid var(--line);border-radius:8px;padding:22px;}
  .t-card .game-tag{display:inline-block;font-size:12px;color:var(--pitch);background:var(--lime);
    padding:3px 10px;border-radius:3px;font-weight:700;margin-bottom:14px;}
  .t-card .game-tag.eF{background:var(--amber);}
  .t-card h3{font-family:'Oswald',sans-serif;font-size:19px;margin-bottom:8px;}
  .t-card .meta{color:var(--text-dim);font-size:13px;margin-bottom:16px;}
  .t-card .players{display:flex;justify-content:space-between;align-items:center;font-size:13px;color:var(--text-dim);}
  .bar{height:4px;background:var(--line);border-radius:2px;margin-top:8px;overflow:hidden;}
  .bar-fill{height:100%;background:var(--lime);}

  footer{padding:30px 24px;text-align:center;color:var(--text-dim);font-size:13px;}

  /* MODAL */
  .overlay{
    position:fixed;inset:0;background:rgba(4,8,6,0.75);display:none;
    align-items:center;justify-content:center;z-index:100;padding:20px;
  }
  .overlay.show{display:flex;}
  .modal{
    background:var(--pitch-2);border:1px solid var(--line);border-radius:10px;
    padding:34px;width:100%;max-width:400px;position:relative;
  }
  .modal-close{position:absolute;top:16px;left:16px;background:none;border:none;color:var(--text-dim);
    font-size:22px;cursor:pointer;line-height:1;}
  .modal-close:hover{color:var(--text);}
  .modal h2{font-family:'Oswald',sans-serif;font-size:24px;margin-bottom:6px;}
  .modal .sub{color:var(--text-dim);font-size:13px;margin-bottom:24px;}
  .field{margin-bottom:16px;}
  .field label{display:block;font-size:13px;color:var(--text-dim);margin-bottom:6px;}
  .field input{
    width:100%;padding:11px 13px;background:var(--card);border:1px solid var(--line);
    border-radius:5px;color:var(--text);font-family:'Tajawal',sans-serif;font-size:14px;
  }
  .field input:focus{outline:none;border-color:var(--lime);}
  .field .hint{font-size:12px;color:var(--text-dim);margin-top:5px;}
  .field .err{font-size:12px;color:var(--danger);margin-top:5px;display:none;}
  .switch-form{text-align:center;margin-top:18px;font-size:13px;color:var(--text-dim);}
  .switch-form a{color:var(--lime);cursor:pointer;text-decoration:none;font-weight:700;}
  .msg-box{padding:10px 14px;border-radius:5px;font-size:13px;margin-bottom:16px;display:none;}
  .msg-box.error{background:rgba(255,107,107,0.12);color:var(--danger);border:1px solid rgba(255,107,107,0.3);}
  .msg-box.success{background:rgba(200,255,77,0.1);color:var(--lime);border:1px solid rgba(200,255,77,0.3);}
  .code-inputs{display:flex;gap:8px;justify-content:center;margin-bottom:20px;direction:ltr;}
  .code-inputs input{
    width:44px;height:52px;text-align:center;font-size:20px;font-family:'Oswald',sans-serif;
    background:var(--card);border:1px solid var(--line);border-radius:5px;color:var(--text);
  }
  .code-inputs input:focus{outline:none;border-color:var(--lime);}
  .resend{text-align:center;font-size:12px;color:var(--text-dim);margin-top:4px;}
  .resend a{color:var(--amber);cursor:pointer;}
  .userbar{display:none;align-items:center;gap:10px;}
  .avatar{width:32px;height:32px;border-radius:50%;background:var(--lime);color:var(--pitch);
    display:flex;align-items:center;justify-content:center;font-weight:900;font-size:14px;}
  .spinner{width:16px;height:16px;border:2px solid rgba(0,0,0,0.2);border-top-color:var(--pitch);
    border-radius:50%;display:inline-block;animation:spin 0.7s linear infinite;vertical-align:middle;margin-left:8px;}
  @keyframes spin{to{transform:rotate(360deg);}}
</style>
</head>
<body>

<header>
  <div class="logo">
    <div class="logo-mark">م</div>
    <div class="logo-text">الملعب</div>
  </div>
  <nav>
    <a class="active">الرئيسية</a>
    <a id="navTournaments">البطولات</a>
    <a id="navChat">الدردشة</a>
  </nav>
  <div class="nav-actions" id="loggedOutBar">
    <button class="btn btn-ghost" id="openLogin">تسجيل الدخول</button>
    <button class="btn btn-lime" id="openSignup">إنشاء حساب</button>
  </div>
  <div class="userbar" id="userBar">
    <div class="avatar" id="userAvatar">?</div>
    <span id="userName" style="font-weight:700;"></span>
    <button class="btn btn-ghost" id="logoutBtn" style="padding:6px 14px;font-size:13px;">خروج</button>
  </div>
</header>

<main>
  <section class="hero" style="border-bottom:1px solid var(--line);">
    <div class="hero-left">
      <div class="eyebrow-score">بث مباشر · موسم البطولات جارٍ الآن</div>
      <h1>ميدانك لبطولات<br><span>FC و eFootball</span></h1>
      <p>سجّل حسابك، انضم لبطولة، وتحدّى لاعبين من كل مكان. نتائج حقيقية، ترتيب مستمر، ودردشة مباشرة مع خصومك.</p>
      <div class="hero-cta">
        <button class="btn btn-lime" onclick="document.getElementById('openSignup').click()">ابدأ الآن</button>
        <button class="btn btn-ghost" id="heroTournamentsBtn">شاهد البطولات</button>
      </div>
    </div>
    <div class="scoreboard">
      <div class="scoreboard-title"><span>مباريات اليوم</span><span>FC 26</span></div>
      <div class="match-row">
        <div class="team"><span class="team-dot"></span>Team_Fahad</div>
        <span class="score">3 - 1</span>
        <div class="team">Nasser_X<span class="team-dot"></span></div>
      </div>
      <div class="match-row">
        <div class="team"><span class="team-dot" style="background:var(--amber);"></span>KhalidPro</div>
        <span class="score">2 - 2</span>
        <div class="team">SalemGG<span class="team-dot"></span></div>
      </div>
      <div class="match-row">
        <div class="team"><span class="team-dot"></span>Omar_10</div>
        <span class="score">0 - 0</span>
        <div class="team">The_Falcon<span class="team-dot"></span></div>
      </div>
    </div>
  </section>

  <section id="tournamentsSection">
    <div class="section-head">
      <h2>البطولات المفتوحة</h2>
      <p>سجّل قبل اكتمال العدد</p>
    </div>
    <div class="grid-3">
      <div class="t-card">
        <span class="game-tag">FC 26</span>
        <h3>كأس الملعب الأسبوعي</h3>
        <div class="meta">إقصاء مباشر · جولة واحدة</div>
        <div class="players"><span>24 / 32 لاعب</span><span>يبدأ الجمعة</span></div>
        <div class="bar"><div class="bar-fill" style="width:75%;"></div></div>
      </div>
      <div class="t-card">
        <span class="game-tag eF">eFootball</span>
        <h3>دوري النخبة</h3>
        <div class="meta">دوري + تصفيات</div>
        <div class="players"><span>18 / 20 لاعب</span><span>يبدأ السبت</span></div>
        <div class="bar"><div class="bar-fill" style="width:90%;"></div></div>
      </div>
      <div class="t-card">
        <span class="game-tag">FC 26</span>
        <h3>تحدي الفرق الوطنية</h3>
        <div class="meta">إقصاء مباشر</div>
        <div class="players"><span>9 / 16 لاعب</span><span>يبدأ الأحد</span></div>
        <div class="bar"><div class="bar-fill" style="width:55%;"></div></div>
      </div>
    </div>
  </section>

  <section id="chatSection" style="border-bottom:none;">
    <div class="section-head">
      <h2>دردشة اللاعبين</h2>
      <p>اختر لعبتك وابدأ الحديث</p>
    </div>
    <p style="color:var(--text-dim);font-size:14px;">أنشئ حسابًا وفعّل بريدك الإلكتروني للوصول إلى غرف الدردشة الخاصة بكل لعبة.</p>
  </section>
</main>

<footer>© 2026 الملعب — منصة بطولات FC و eFootball</footer>

<!-- SIGNUP MODAL -->
<div class="overlay" id="signupOverlay">
  <div class="modal">
    <button class="modal-close" data-close>&times;</button>
    <h2>إنشاء حساب جديد</h2>
    <div class="sub">انضم إلى الملعب وابدأ المنافسة</div>
    <div class="msg-box error" id="signupError"></div>
    <form id="signupForm">
      <div class="field">
        <label>اسم المستخدم</label>
        <input type="text" id="suUsername" placeholder="مثال: Fahad_Pro" required>
      </div>
      <div class="field">
        <label>البريد الإلكتروني</label>
        <input type="email" id="suEmail" placeholder="you@example.com" required>
      </div>
      <div class="field">
        <label>كلمة المرور</label>
        <input type="password" id="suPassword" placeholder="8 أحرف على الأقل" required>
      </div>
      <div class="field">
        <label>تأكيد كلمة المرور</label>
        <input type="password" id="suConfirm" placeholder="أعد كتابة كلمة المرور" required>
        <div class="err" id="confirmErr">كلمتا المرور غير متطابقتين</div>
      </div>
      <button type="submit" class="btn btn-lime btn-block" id="signupSubmitBtn">إنشاء الحساب وإرسال رمز التحقق</button>
    </form>
    <div class="switch-form">عندك حساب؟ <a data-switch="login">سجّل الدخول</a></div>
  </div>
</div>

<!-- VERIFY MODAL -->
<div class="overlay" id="verifyOverlay">
  <div class="modal">
    <button class="modal-close" data-close>&times;</button>
    <h2>تأكيد البريد الإلكتروني</h2>
    <div class="sub" id="verifySub">أدخل رمز التحقق المرسل إلى بريدك</div>
    <div class="msg-box error" id="verifyError"></div>
    <div class="msg-box success" id="verifySuccess"></div>
    <form id="verifyForm">
      <div class="code-inputs">
        <input maxlength="1" inputmode="numeric">
        <input maxlength="1" inputmode="numeric">
        <input maxlength="1" inputmode="numeric">
        <input maxlength="1" inputmode="numeric">
        <input maxlength="1" inputmode="numeric">
        <input maxlength="1" inputmode="numeric">
      </div>
      <button type="submit" class="btn btn-lime btn-block">تأكيد وتفعيل الحساب</button>
    </form>
    <div class="resend">لم يصلك الرمز؟ <a id="resendCode">إعادة الإرسال</a></div>
  </div>
</div>

<!-- LOGIN MODAL -->
<div class="overlay" id="loginOverlay">
  <div class="modal">
    <button class="modal-close" data-close>&times;</button>
    <h2>تسجيل الدخول</h2>
    <div class="sub">أهلاً بعودتك إلى الملعب</div>
    <div class="msg-box error" id="loginError"></div>
    <form id="loginForm">
      <div class="field">
        <label>البريد الإلكتروني</label>
        <input type="email" id="liEmail" required>
      </div>
      <div class="field">
        <label>كلمة المرور</label>
        <input type="password" id="liPassword" required>
      </div>
      <button type="submit" class="btn btn-lime btn-block">دخول</button>
    </form>
    <div class="switch-form">ما عندك حساب؟ <a data-switch="signup">أنشئ واحد الآن</a></div>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/email.js/3.2.0/email.min.js"></script>
<script>
/* ================= EmailJS CONFIG =================
   ضع بياناتك هنا بعد إنشائها من https://www.emailjs.com
   - PUBLIC_KEY: موجود عندك مسبقًا
   - SERVICE_ID و TEMPLATE_ID: أرسلهم لي وبثبتهم بدلك، أو عدّلهم هنا بنفسك
   Template يحتاج متغيرين: {{to_email}} و {{verification_code}}
=================================================== */
const EMAILJS_PUBLIC_KEY = "zkUdqDWu9SeJLDNjM";
const EMAILJS_SERVICE_ID = "PUT_SERVICE_ID_HERE";
const EMAILJS_TEMPLATE_ID = "PUT_TEMPLATE_ID_HERE";
let emailjsReady = false;
try {
  emailjs.init({ publicKey: EMAILJS_PUBLIC_KEY });
  emailjsReady = true;
} catch(e) { console.warn("EmailJS init skipped:", e); }

/* ================= STORAGE HELPERS ================= */
async function getUsers() {
  try {
    const r = await window.storage.get('arena:users', true);
    return r ? JSON.parse(r.value) : {};
  } catch(e) { return {}; }
}
async function saveUsers(users) {
  await window.storage.set('arena:users', JSON.stringify(users), true);
}
async function setPendingSignup(email, data) {
  await window.storage.set('arena:pending:' + email, JSON.stringify(data), false);
}
async function getPendingSignup(email) {
  try {
    const r = await window.storage.get('arena:pending:' + email, false);
    return r ? JSON.parse(r.value) : null;
  } catch(e) { return null; }
}
async function getSession() {
  try {
    const r = await window.storage.get('arena:session', false);
    return r ? JSON.parse(r.value) : null;
  } catch(e) { return null; }
}
async function setSession(data) {
  await window.storage.set('arena:session', JSON.stringify(data), false);
}

/* ================= UI HELPERS ================= */
const $ = id => document.getElementById(id);
function showOverlay(id) {
  document.querySelectorAll('.overlay').forEach(o => o.classList.remove('show'));
  $(id).classList.add('show');
}
function hideOverlays() {
  document.querySelectorAll('.overlay').forEach(o => o.classList.remove('show'));
}
function showMsg(id, text) {
  const el = $(id);
  el.textContent = text;
  el.style.display = 'block';
}
function hideMsg(id) { $(id).style.display = 'none'; }

document.querySelectorAll('[data-close]').forEach(btn =>
  btn.addEventListener('click', hideOverlays)
);
document.querySelectorAll('.overlay').forEach(ov =>
  ov.addEventListener('click', e => { if (e.target === ov) hideOverlays(); })
);
document.querySelectorAll('[data-switch]').forEach(a =>
  a.addEventListener('click', () => showOverlay(a.dataset.switch === 'login' ? 'loginOverlay' : 'signupOverlay'))
);

$('openSignup').addEventListener('click', () => showOverlay('signupOverlay'));
$('openLogin').addEventListener('click', () => showOverlay('loginOverlay'));
$('heroTournamentsBtn').addEventListener('click', () =>
  document.getElementById('tournamentsSection').scrollIntoView({behavior:'smooth'})
);
$('navTournaments').addEventListener('click', () =>
  document.getElementById('tournamentsSection').scrollIntoView({behavior:'smooth'})
);
$('navChat').addEventListener('click', () =>
  document.getElementById('chatSection').scrollIntoView({behavior:'smooth'})
);

/* ================= SIGNUP FLOW ================= */
let currentSignupEmail = null;

function generateCode() {
  return String(Math.floor(100000 + Math.random() * 900000));
}

async function sendVerificationEmail(email, code) {
  if (!emailjsReady || EMAILJS_SERVICE_ID.startsWith("PUT_")) {
    console.log("EmailJS غير مُفعّل بعد. رمز التحقق (وضع تجريبي):", code);
    return { simulated: true };
  }
  await emailjs.send(EMAILJS_SERVICE_ID, EMAILJS_TEMPLATE_ID, {
    to_email: email,
    verification_code: code
  });
  return { simulated: false };
}

$('signupForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  hideMsg('signupError');
  $('confirmErr').style.display = 'none';

  const username = $('suUsername').value.trim();
  const email = $('suEmail').value.trim().toLowerCase();
  const password = $('suPassword').value;
  const confirm = $('suConfirm').value;
  const btn = $('signupSubmitBtn');

  if (password !== confirm) {
    $('confirmErr').style.display = 'block';
    return;
  }
  if (password.length < 8) {
    showMsg('signupError', 'كلمة المرور يجب أن تكون 8 أحرف على الأقل');
    return;
  }

  const users = await getUsers();
  if (users[email]) {
    showMsg('signupError', 'هذا البريد مسجّل مسبقًا. جرّب تسجيل الدخول.');
    return;
  }
  if (Object.values(users).some(u => u.username.toLowerCase() === username.toLowerCase())) {
    showMsg('signupError', 'اسم المستخدم هذا مستخدم من قبل. اختر اسمًا آخر.');
    return;
  }

  btn.disabled = true;
  btn.innerHTML = 'جارٍ الإرسال...<span class="spinner"></span>';

  const code = generateCode();
  try {
    await setPendingSignup(email, {
      username, password, code,
      expiresAt: Date.now() + 10 * 60 * 1000
    });
    const result = await sendVerificationEmail(email, code);
    currentSignupEmail = email;
    $('verifySub').textContent = result.simulated
      ? `وضع تجريبي: أدخل الرمز ${code} (لم يتم ضبط خدمة الإيميل بعد)`
      : `أرسلنا رمزًا مكوّنًا من 6 أرقام إلى ${email}`;
    hideMsg('verifyError'); hideMsg('verifySuccess');
    document.querySelectorAll('#verifyForm .code-inputs input').forEach(i => i.value = '');
    showOverlay('verifyOverlay');
    document.querySelector('#verifyForm .code-inputs input').focus();
  } catch (err) {
    showMsg('signupError', 'تعذّر إرسال رمز التحقق. حاول مرة أخرى.');
    console.error(err);
  } finally {
    btn.disabled = false;
    btn.textContent = 'إنشاء الحساب وإرسال رمز التحقق';
  }
});

/* code input auto-advance */
const codeInputs = document.querySelectorAll('#verifyForm .code-inputs input');
codeInputs.forEach((input, idx) => {
  input.addEventListener('input', () => {
    input.value = input.value.replace(/[^0-9]/g, '');
    if (input.value && idx < codeInputs.length - 1) codeInputs[idx + 1].focus();
  });
  input.addEventListener('keydown', (e) => {
    if (e.key === 'Backspace' && !input.value && idx > 0) codeInputs[idx - 1].focus();
  });
});

$('verifyForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  hideMsg('verifyError');
  const enteredCode = Array.from(codeInputs).map(i => i.value).join('');
  if (enteredCode.length < 6) {
    showMsg('verifyError', 'أدخل الرمز كاملًا (6 أرقام)');
    return;
  }
  const pending = await getPendingSignup(currentSignupEmail);
  if (!pending) {
    showMsg('verifyError', 'انتهت صلاحية الطلب. سجّل من جديد.');
    return;
  }
  if (Date.now() > pending.expiresAt) {
    showMsg('verifyError', 'انتهت صلاحية الرمز. اطلب رمزًا جديدًا.');
    return;
  }
  if (enteredCode !== pending.code) {
    showMsg('verifyError', 'الرمز غير صحيح. حاول مرة أخرى.');
    return;
  }

  const users = await getUsers();
  users[currentSignupEmail] = {
    username: pending.username,
    password: pending.password,
    verified: true
  };
  await saveUsers(users);
  showMsg('verifySuccess', 'تم تفعيل حسابك بنجاح!');
  setTimeout(async () => {
    await setSession({ email: currentSignupEmail, username: pending.username });
    hideOverlays();
    applySession({ email: currentSignupEmail, username: pending.username });
  }, 900);
});

$('resendCode').addEventListener('click', async () => {
  if (!currentSignupEmail) return;
  const pending = await getPendingSignup(currentSignupEmail);
  if (!pending) return;
  const newCode = generateCode();
  pending.code = newCode;
  pending.expiresAt = Date.now() + 10 * 60 * 1000;
  await setPendingSignup(currentSignupEmail, pending);
  const result = await sendVerificationEmail(currentSignupEmail, newCode);
  $('verifySub').textContent = result.simulated
    ? `وضع تجريبي: أدخل الرمز ${newCode}`
    : `تم إرسال رمز جديد إلى ${currentSignupEmail}`;
});

/* ================= LOGIN FLOW ================= */
$('loginForm').addEventListener('submit', async (e) => {
  e.preventDefault();
  hideMsg('loginError');
  const email = $('liEmail').value.trim().toLowerCase();
  const password = $('liPassword').value;
  const users = await getUsers();
  const user = users[email];
  if (!user || user.password !== password) {
    showMsg('loginError', 'البريد أو كلمة المرور غير صحيحة');
    return;
  }
  await setSession({ email, username: user.username });
  hideOverlays();
  applySession({ email, username: user.username });
});

/* ================= SESSION ================= */
function applySession(session) {
  if (session) {
    $('loggedOutBar').style.display = 'none';
    $('userBar').style.display = 'flex';
    $('userName').textContent = session.username;
    $('userAvatar').textContent = session.username.charAt(0).toUpperCase();
  } else {
    $('loggedOutBar').style.display = 'flex';
    $('userBar').style.display = 'none';
  }
}
$('logoutBtn').addEventListener('click', async () => {
  await window.storage.delete('arena:session', false).catch(()=>{});
  applySession(null);
});

(async function init() {
  const session = await getSession();
  applySession(session);
})();
</script>
</body>
</html>
