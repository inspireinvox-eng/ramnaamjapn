<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1, user-scalable=no">
<title>Naam Jap · दैनिक जप गणक</title>
<meta name="description" content="A peaceful daily Naam Jap counter with a Bhagavad Gita shloka of the day.">

<!-- Fonts: Poppins for clean UI text, Cormorant Garamond for elegant English display,
     Noto Serif Devanagari for authentic Sanskrit rendering -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&family=Cormorant+Garamond:ital,wght@0,500;0,600;1,500&family=Noto+Serif+Devanagari:wght@500;600;700&display=swap" rel="stylesheet">

<style>
  /* ============================= DESIGN TOKENS ============================= */
  :root{
    --saffron:      #FF9F45;
    --saffron-soft: #FFE3C2;
    --deep-orange:  #D9541F;
    --gold:         #C99A2E;
    --gold-soft:    #F1DFAE;
    --cream:        #FFF8ED;
    --white:        #FFFFFF;
    --maroon:       #5C2A18;
    --ink:          #4A2E1E;
    --ink-soft:     #8A6B57;
    --shadow:       0 10px 30px rgba(140, 70, 20, 0.14);
    --ring:         rgba(217,84,31,0.35);
  }

  *{ box-sizing: border-box; }

  html, body{
    margin:0;
    padding:0;
    min-height:100%;
    background:
      radial-gradient(circle at 50% -10%, var(--saffron-soft), transparent 55%),
      radial-gradient(circle at 100% 110%, var(--gold-soft), transparent 45%),
      var(--cream);
    color: var(--ink);
    font-family: 'Poppins', sans-serif;
    -webkit-tap-highlight-color: transparent;
    overflow-x: hidden;
  }

  /* subtle repeating mandala-dot texture across the whole page */
  body::before{
    content:"";
    position: fixed;
    inset:0;
    pointer-events:none;
    opacity:0.5;
    background-image: radial-gradient(circle, rgba(217,84,31,0.06) 1px, transparent 1.4px);
    background-size: 22px 22px;
    z-index:0;
  }

  .wrap{
    position: relative;
    z-index:1;
    max-width: 520px;
    margin: 0 auto;
    padding: 28px 18px 56px;
    display:flex;
    flex-direction: column;
    align-items:center;
  }

  /* ============================= HEADER ============================= */
  header{
    text-align:center;
    margin-bottom: 22px;
  }
  .om{
    font-family:'Noto Serif Devanagari', serif;
    font-size: 2.4rem;
    color: var(--deep-orange);
    line-height:1;
    text-shadow: 0 2px 10px rgba(217,84,31,0.25);
  }
  header h1{
    font-family: 'Cormorant Garamond', serif;
    font-weight:600;
    font-size: 2rem;
    margin: 6px 0 2px;
    color: var(--maroon);
    letter-spacing: 0.5px;
  }
  header p{
    margin:0;
    font-size: 0.82rem;
    color: var(--ink-soft);
    letter-spacing: 1.5px;
    text-transform: uppercase;
  }

  /* ============================= SHLOKA CARD ============================= */
  .shloka-card{
    width:100%;
    background: var(--white);
    border-radius: 20px;
    padding: 22px 20px 20px;
    box-shadow: var(--shadow);
    border: 1px solid rgba(217,84,31,0.10);
    text-align:center;
    position:relative;
    overflow:hidden;
    margin-bottom: 26px;
  }
  .shloka-card::before{
    content:"";
    position:absolute;
    top:-40px; right:-40px;
    width:120px; height:120px;
    border-radius:50%;
    background: radial-gradient(circle, var(--saffron-soft), transparent 70%);
  }
  .shloka-eyebrow{
    display:inline-block;
    font-size: 0.68rem;
    letter-spacing: 1.8px;
    text-transform: uppercase;
    color: var(--gold);
    background: var(--gold-soft);
    padding: 4px 12px;
    border-radius: 999px;
    margin-bottom: 12px;
    font-weight:600;
  }
  .shloka-sanskrit{
    font-family:'Noto Serif Devanagari', serif;
    font-size: 1.28rem;
    line-height: 1.9;
    color: var(--maroon);
    font-weight:600;
    margin: 0 0 14px;
    white-space: pre-line;
  }
  .shloka-translation{
    font-family:'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 1.15rem;
    line-height:1.55;
    color: var(--ink);
    margin: 0 0 10px;
  }
  .shloka-ref{
    font-size: 0.78rem;
    color: var(--ink-soft);
    letter-spacing: 0.4px;
  }

  /* ============================= DAILY RESET PROMPT ============================= */
  .daily-prompt{
    width:100%;
    background: linear-gradient(135deg, var(--saffron), var(--deep-orange));
    color: var(--white);
    border-radius: 16px;
    padding: 12px 16px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    gap: 10px;
    margin-bottom: 20px;
    box-shadow: 0 8px 22px rgba(217,84,31,0.3);
    animation: slideDown 0.35s ease;
  }
  .daily-prompt p{
    margin:0;
    font-size: 0.86rem;
    line-height:1.35;
  }
  .daily-prompt .actions{ display:flex; gap:8px; flex-shrink:0; }
  .daily-prompt button{
    border:none;
    border-radius:10px;
    padding: 7px 12px;
    font-size: 0.78rem;
    font-weight:600;
    cursor:pointer;
    font-family:'Poppins',sans-serif;
  }
  .daily-prompt .yes{ background: var(--white); color: var(--deep-orange); }
  .daily-prompt .no{ background: rgba(255,255,255,0.22); color: var(--white); }

  @keyframes slideDown{
    from{ opacity:0; transform: translateY(-10px); }
    to{ opacity:1; transform: translateY(0); }
  }

  /* ============================= COUNTER ============================= */
  .counter-zone{
    display:flex;
    flex-direction:column;
    align-items:center;
    margin: 8px 0 22px;
  }

  .tap-hint{
    font-size: 0.78rem;
    color: var(--ink-soft);
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-bottom: 16px;
  }

  .tap-circle{
    --size: min(62vw, 260px);
    width: var(--size);
    height: var(--size);
    border-radius:50%;
    position:relative;
    display:flex;
    align-items:center;
    justify-content:center;
    cursor:pointer;
    user-select:none;
    background:
      radial-gradient(circle at 30% 25%, #fff, var(--saffron-soft) 60%, var(--saffron) 100%);
    box-shadow:
      0 18px 40px rgba(217,84,31,0.28),
      inset 0 0 0 6px var(--white),
      inset 0 0 0 9px var(--gold-soft);
    border: 2px solid rgba(201,154,46,0.5);
    transition: transform 0.08s ease;
  }
  .tap-circle:active{ transform: scale(0.96); }

  /* petal ring decoration behind the circle */
  .tap-circle::before{
    content:"";
    position:absolute;
    inset: -18px;
    border-radius:50%;
    border: 2px dashed rgba(217,84,31,0.28);
    animation: slowSpin 40s linear infinite;
  }
  @keyframes slowSpin{
    from{ transform: rotate(0deg); }
    to{ transform: rotate(360deg); }
  }

  .count-number{
    font-family:'Cormorant Garamond', serif;
    font-weight:600;
    font-size: min(16vw, 4.2rem);
    color: var(--maroon);
    line-height:1;
  }
  .count-label{
    font-size: 0.7rem;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--deep-orange);
    margin-top: 4px;
    font-weight:600;
  }

  /* pop animation triggered on tap */
  .pop{
    animation: popPulse 0.28s ease;
  }
  @keyframes popPulse{
    0%   { transform: scale(1); }
    35%  { transform: scale(1.09); }
    100% { transform: scale(1); }
  }

  /* floating +1 feedback */
  .floater{
    position:absolute;
    top: 10%;
    font-family:'Cormorant Garamond', serif;
    font-weight:700;
    font-size: 1.3rem;
    color: var(--deep-orange);
    pointer-events:none;
    animation: floatUp 0.7s ease forwards;
  }
  @keyframes floatUp{
    0%{ opacity:1; transform: translateY(0); }
    100%{ opacity:0; transform: translateY(-38px); }
  }

  /* ============================= CONTROL BUTTONS ============================= */
  .controls{
    display:flex;
    gap: 14px;
    margin-top: 22px;
  }
  .btn{
    font-family:'Poppins', sans-serif;
    font-size: 0.85rem;
    font-weight:600;
    padding: 11px 22px;
    border-radius: 999px;
    border: none;
    cursor:pointer;
    letter-spacing: 0.3px;
    transition: transform 0.12s ease, box-shadow 0.12s ease;
  }
  .btn:active{ transform: scale(0.95); }

  .btn-decrease{
    background: var(--white);
    color: var(--deep-orange);
    border: 1.5px solid var(--saffron);
    box-shadow: 0 4px 12px rgba(217,84,31,0.12);
  }
  .btn-reset{
    background: transparent;
    color: var(--ink-soft);
    border: 1.5px solid rgba(140,107,87,0.35);
  }

  /* ============================= MALA TRACKER ============================= */
  .mala-card{
    width:100%;
    background: var(--white);
    border-radius: 18px;
    padding: 18px 20px;
    box-shadow: var(--shadow);
    border: 1px solid rgba(201,154,46,0.18);
    margin-top: 26px;
  }
  .mala-top{
    display:flex;
    align-items:baseline;
    justify-content:space-between;
    margin-bottom: 10px;
  }
  .mala-top .mala-count{
    font-family:'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight:600;
    color: var(--maroon);
  }
  .mala-top .mala-count span{
    font-size: 0.95rem;
    font-weight:400;
    color: var(--ink-soft);
  }
  .mala-top .beads-left{
    font-size: 0.75rem;
    color: var(--gold);
    font-weight:600;
  }
  .progress-track{
    width:100%;
    height: 10px;
    background: var(--gold-soft);
    border-radius: 999px;
    overflow:hidden;
  }
  .progress-fill{
    height:100%;
    background: linear-gradient(90deg, var(--saffron), var(--deep-orange));
    border-radius: 999px;
    transition: width 0.35s ease;
  }
  .mala-sub{
    margin-top: 8px;
    font-size: 0.72rem;
    color: var(--ink-soft);
    text-align:right;
  }

  footer{
    margin-top: 30px;
    text-align:center;
    font-size: 0.72rem;
    color: var(--ink-soft);
    letter-spacing: 0.3px;
  }

  /* respect reduced motion preferences */
  @media (prefers-reduced-motion: reduce){
    .tap-circle::before{ animation: none; }
    .pop, .floater, .daily-prompt{ animation: none !important; }
  }

  @media (max-width: 360px){
    header h1{ font-size: 1.6rem; }
    .shloka-sanskrit{ font-size: 1.1rem; }
  }
</style>
</head>
<body>

<div class="wrap">

  <header>
    <div class="om">ॐ</div>
    <h1>Naam Jap</h1>
    <p>Daily chant &amp; reflection</p>
  </header>

  <!-- Daily reset prompt: only shown when a new day has begun and a previous count exists -->
  <div class="daily-prompt" id="dailyPrompt" style="display:none;">
    <p>🌅 A new day has begun.<br>Reset yesterday's Jap count?</p>
    <div class="actions">
      <button class="yes" id="promptYes">Reset</button>
      <button class="no" id="promptNo">Keep</button>
    </div>
  </div>

  <!-- Shloka of the day -->
  <section class="shloka-card">
    <span class="shloka-eyebrow">Shloka of the Day</span>
    <p class="shloka-sanskrit" id="shlokaSanskrit"></p>
    <p class="shloka-translation" id="shlokaTranslation"></p>
    <p class="shloka-ref" id="shlokaRef"></p>
  </section>

  <!-- Counter -->
  <div class="counter-zone">
    <div class="tap-hint">Tap to chant</div>
    <div class="tap-circle" id="tapCircle">
      <div>
        <div class="count-number" id="countNumber">0</div>
        <div class="count-label">Jap Count</div>
      </div>
    </div>

    <div class="controls">
      <button class="btn btn-decrease" id="decreaseBtn">− Decrease</button>
      <button class="btn btn-reset" id="resetBtn">Reset</button>
    </div>
  </div>

  <!-- Mala tracker -->
  <div class="mala-card">
    <div class="mala-top">
      <div class="mala-count" id="malaCount">0 <span>Malas completed</span></div>
      <div class="beads-left" id="beadsLeft">108 to go</div>
    </div>
    <div class="progress-track">
      <div class="progress-fill" id="progressFill" style="width:0%;"></div>
    </div>
    <div class="mala-sub" id="progressSub">0 / 108 beads in this mala</div>
  </div>

  <footer>🙏 May your practice bring peace &amp; clarity 🙏</footer>

</div>

<script>
/* =====================================================================
   FEATURE 1 — DAILY BHAGAVAD GITA SHLOKA ENGINE
   =====================================================================
   Add as many shlokas as you like to this array — the rotation logic
   below automatically loops back to the start using the modulo (%)
   operator once every shloka has been shown, so there's no limit.

   Each entry needs:
     sanskrit    -> the verse in Devanagari (use \n for line breaks)
     translation -> a concise English meaning
     ref         -> chapter.verse reference
   ===================================================================== */
const shlokas = [
  {
    sanskrit: "कर्मण्येवाधिकारस्ते मा फलेषु कदाचन।\nमा कर्मफलहेतुर्भूर्मा ते सङ्गोऽस्त्वकर्मणि॥",
    translation: "You have the right to perform your duties, but you are not entitled to the fruits of your actions. Never consider yourself the cause of the results, and never be attached to inaction.",
    ref: "Bhagavad Gita 2.47"
  },
  {
    sanskrit: "योगस्थः कुरु कर्माणि सङ्गं त्यक्त्वा धनञ्जय।\nसिद्ध्यसिद्ध्योः समो भूत्वा समत्वं योग उच्यते॥",
    translation: "Perform your duty equipoised, O Arjuna, abandoning all attachment to success or failure. Such equanimity of mind is called yoga.",
    ref: "Bhagavad Gita 2.48"
  },
  {
    sanskrit: "यदा यदा हि धर्मस्य ग्लानिर्भवति भारत।\nअभ्युत्थानमधर्मस्य तदात्मानं सृजाम्यहम्॥",
    translation: "Whenever righteousness declines and unrighteousness rises, O Bharata, at that time I manifest myself on earth.",
    ref: "Bhagavad Gita 4.7"
  },
  {
    sanskrit: "क्रोधाद्भवति सम्मोहः सम्मोहात्स्मृतिविभ्रमः।\nस्मृतिभ्रंशाद् बुद्धिनाशो बुद्धिनाशात्प्रणश्यति॥",
    translation: "From anger arises delusion, from delusion the loss of memory, from loss of memory the ruin of discrimination, and from the ruin of discrimination one perishes.",
    ref: "Bhagavad Gita 2.63"
  },
  {
    sanskrit: "श्रेयान्स्वधर्मो विगुणः परधर्मात्स्वनुष्ठितात्।\nस्वधर्मे निधनं श्रेयः परधर्मो भयावहः॥",
    translation: "It is better to perform one's own duty imperfectly than to master the duty of another. Death in one's own duty is better; another's duty invites danger.",
    ref: "Bhagavad Gita 3.35"
  },
  {
    sanskrit: "सर्वधर्मान्परित्यज्य मामेकं शरणं व्रज।\nअहं त्वा सर्वपापेभ्यो मोक्षयिष्यामि मा शुचः॥",
    translation: "Abandon all varieties of duty and simply surrender unto Me alone. I shall liberate you from all sinful reactions; do not fear.",
    ref: "Bhagavad Gita 18.66"
  },
  {
    sanskrit: "अनन्याश्चिन्तयन्तो मां ये जनाः पर्युपासते।\nतेषां नित्याभियुक्तानां योगक्षेमं वहाम्यहम्॥",
    translation: "For those who worship Me with undivided devotion, always united with Me, I carry what they lack and preserve what they have.",
    ref: "Bhagavad Gita 9.22"
  },
  {
    sanskrit: "नैनं छिन्दन्ति शस्त्राणि नैनं दहति पावकः।\nन चैनं क्लेदयन्त्यापो न शोषयति मारुतः॥",
    translation: "The soul can never be cut by weapons, burned by fire, moistened by water, or withered by the wind.",
    ref: "Bhagavad Gita 2.23"
  },
  {
    sanskrit: "उद्धरेदात्मनात्मानं नात्मानमवसादयेत्।\nआत्मैव ह्यात्मनो बन्धुरात्मैव रिपुरात्मनः॥",
    translation: "One must elevate, not degrade, oneself by one's own mind. The mind alone is the friend of the self, and the mind alone is its enemy.",
    ref: "Bhagavad Gita 6.5"
  },
  {
    sanskrit: "समदुःखसुखः स्वस्थः समलोष्टाश्मकाञ्चनः।\nतुल्यप्रियाप्रियो धीरस्तुल्यनिन्दात्मसंस्तुतिः॥",
    translation: "One who is steady in pleasure and pain, self-contented, and to whom a clod, a stone, and gold are the same, is said to be spiritually wise.",
    ref: "Bhagavad Gita 14.24"
  }
];

/**
 * Returns a stable "day number" for a given Date, counted from a fixed
 * reference date (1 Jan 2024), normalized to local midnight.
 * Because this only depends on the calendar date (not the time),
 * the result is identical for every visit within the same day and
 * only changes once the local clock crosses midnight.
 */
function getLocalDayNumber(date = new Date()) {
  const reference = new Date(2024, 0, 1); // Jan 1, 2024, local midnight
  reference.setHours(0, 0, 0, 0);

  const today = new Date(date);
  today.setHours(0, 0, 0, 0);

  const msPerDay = 24 * 60 * 60 * 1000;
  return Math.floor((today - reference) / msPerDay);
}

/** Returns a YYYY-MM-DD string for the local date — used as a simple
 *  "which day is it" key for localStorage comparisons. */
function getLocalDateKey(date = new Date()) {
  const y = date.getFullYear();
  const m = String(date.getMonth() + 1).padStart(2, "0");
  const d = String(date.getDate()).padStart(2, "0");
  return `${y}-${m}-${d}`;
}

function renderTodaysShloka() {
  const dayNumber = getLocalDayNumber();
  // Modulo looping: once we pass the last shloka, we wrap back to index 0.
  // The extra "+ shlokas.length) % shlokas.length" guards against any
  // negative day numbers (e.g. if a user's clock is set before 2024).
  const index = ((dayNumber % shlokas.length) + shlokas.length) % shlokas.length;
  const todays = shlokas[index];

  document.getElementById("shlokaSanskrit").textContent = todays.sanskrit;
  document.getElementById("shlokaTranslation").textContent = `"${todays.translation}"`;
  document.getElementById("shlokaRef").textContent = todays.ref;
}


/* =====================================================================
   FEATURE 2 — NAAM JAP COUNTER (with localStorage persistence)
   ===================================================================== */
const STORAGE_KEYS = {
  count: "naamJap.count",
  lastVisitDate: "naamJap.lastVisitDate"
};

let count = parseInt(localStorage.getItem(STORAGE_KEYS.count), 10) || 0;

const countNumberEl = document.getElementById("countNumber");
const tapCircleEl = document.getElementById("tapCircle");
const malaCountEl = document.getElementById("malaCount");
const beadsLeftEl = document.getElementById("beadsLeft");
const progressFillEl = document.getElementById("progressFill");
const progressSubEl = document.getElementById("progressSub");

const MALA_SIZE = 108;

function saveCount() {
  localStorage.setItem(STORAGE_KEYS.count, String(count));
}

function updateDisplay() {
  countNumberEl.textContent = count.toLocaleString();

  // ---- Feature 3a: Mala tracker ----
  const malasCompleted = Math.floor(count / MALA_SIZE);
  const beadsInCurrentMala = count % MALA_SIZE;
  const beadsRemaining = MALA_SIZE - beadsInCurrentMala;
  const progressPercent = (beadsInCurrentMala / MALA_SIZE) * 100;

  malaCountEl.innerHTML = `${malasCompleted} <span>Mala${malasCompleted === 1 ? "" : "s"} completed</span>`;
  beadsLeftEl.textContent = beadsInCurrentMala === 0 && count > 0
    ? "Mala complete! 🌸"
    : `${beadsRemaining} to go`;
  progressFillEl.style.width = `${progressPercent}%`;
  progressSubEl.textContent = `${beadsInCurrentMala} / ${MALA_SIZE} beads in this mala`;
}

function incrementCount(e) {
  count++;
  saveCount();
  updateDisplay();
  playPopAnimation();
  showFloater(e);
}

function decrementCount() {
  if (count > 0) count--;
  saveCount();
  updateDisplay();
}

function resetCount() {
  count = 0;
  saveCount();
  updateDisplay();
}

/* ---- Feature 3b: pop animation on tap ---- */
function playPopAnimation() {
  tapCircleEl.classList.remove("pop");
  // force reflow so the animation can be retriggered on rapid taps
  void tapCircleEl.offsetWidth;
  tapCircleEl.classList.add("pop");
}

/* small floating "+1" feedback for a satisfying tactile feel */
function showFloater(e) {
  const floater = document.createElement("div");
  floater.className = "floater";
  floater.textContent = "+1";

  const rect = tapCircleEl.getBoundingClientRect();
  const x = (e && e.clientX ? e.clientX - rect.left : rect.width / 2);
  floater.style.left = `${x - 10}px`;

  tapCircleEl.style.position = "relative";
  tapCircleEl.appendChild(floater);
  setTimeout(() => floater.remove(), 700);
}

tapCircleEl.addEventListener("click", incrementCount);
document.getElementById("decreaseBtn").addEventListener("click", decrementCount);
document.getElementById("resetBtn").addEventListener("click", () => {
  if (confirm("Reset your Jap count to 0?")) resetCount();
});


/* =====================================================================
   FEATURE 3c — DAILY RESET PROMPT
   =====================================================================
   On load, we compare today's date to the last date the user visited.
   If it's a new day and there's an existing count, we show a gentle
   prompt asking whether to carry the count forward or start fresh.
   ===================================================================== */
function checkDailyPrompt() {
  const todayKey = getLocalDateKey();
  const lastVisitKey = localStorage.getItem(STORAGE_KEYS.lastVisitDate);

  const isNewDay = lastVisitKey !== null && lastVisitKey !== todayKey;

  if (isNewDay && count > 0) {
    document.getElementById("dailyPrompt").style.display = "flex";
  }

  // Record today's date as the latest visit, so the prompt only fires once.
  localStorage.setItem(STORAGE_KEYS.lastVisitDate, todayKey);
}

document.getElementById("promptYes").addEventListener("click", () => {
  resetCount();
  document.getElementById("dailyPrompt").style.display = "none";
});
document.getElementById("promptNo").addEventListener("click", () => {
  document.getElementById("dailyPrompt").style.display = "none";
});


/* =====================================================================
   INITIALIZE APP
   ===================================================================== */
renderTodaysShloka();
updateDisplay();
checkDailyPrompt();
</script>

</body>
</html>
