<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Haydara Jabbour | معهد اللغة الألمانية الذكي</title>
  <style>
    :root {
      --gold: #f5c542;
      --gold-light: #ffe082;
      --gold-dark: #b8860b;
      --card: rgba(15, 23, 42, 0.92);
      --border: rgba(245, 197, 66, 0.45);
      --text: #f8fafc;
      --muted: #cbd5e1;
      --ok: #22c55e;
      --bad: #ef4444;
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', Tahoma, sans-serif; }

    body {
      margin: 0;
      min-height: 100vh;
      color: var(--text);
      background: linear-gradient(-45deg, #070b14, #1e1b4b, #0f172a, #3b0764, #042f2e);
      background-size: 400% 400%;
      animation: auroraBG 14s ease infinite;
      overflow-x: hidden;
    }

    @keyframes auroraBG {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    @keyframes pulseGlow {
      0%, 100% { box-shadow: 0 0 16px rgba(245, 197, 66, 0.28); }
      50% { box-shadow: 0 0 34px rgba(245, 197, 66, 0.72); }
    }

    .gold-text { color: var(--gold-light); text-shadow: 0 0 16px rgba(245, 197, 66, 0.55); }
    .container { max-width: 1020px; margin: 0 auto; padding: 18px; }
    .screen { display: none; animation: fadeIn 0.25s ease; }
    .screen.active { display: block; }

    #splash-screen.active {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 86vh;
      text-align: center;
      padding: 20px;
    }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: translateY(0); } }

    .card {
      background: var(--card);
      backdrop-filter: blur(12px);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.45);
    }

    .btn-gold {
      background: linear-gradient(135deg, var(--gold-dark), var(--gold), var(--gold-light));
      color: #0b1120;
      border: none;
      padding: 12px 22px;
      border-radius: 12px;
      font-weight: 800;
      font-size: 15px;
      cursor: pointer;
      animation: pulseGlow 3s infinite;
    }

    .btn-outline {
      background: transparent;
      color: var(--gold-light);
      border: 1px solid var(--gold);
      padding: 8px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-weight: 600;
      font-size: 13px;
    }

    .btn-danger {
      background: rgba(239, 68, 68, 0.18);
      color: #fca5a5;
      border: 1px solid #ef4444;
      padding: 8px 14px;
      border-radius: 10px;
      cursor: pointer;
      font-size: 13px;
    }

    .founder-badge {
      margin-top: 22px;
      padding: 10px 26px;
      border-radius: 999px;
      border: 1px solid var(--gold);
      background: rgba(245, 197, 66, 0.14);
      color: var(--gold-light);
      font-size: 1.12rem;
      font-weight: 800;
    }

    .kw-row { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; margin-top: 14px; }
    .kw { padding: 6px 12px; border-radius: 999px; border: 1px solid var(--border); background: rgba(255,255,255,0.05); font-size: 13px; color: var(--gold-light); }

    label { display: block; margin: 12px 0 6px; color: var(--gold-light); font-weight: 700; }
    select, input, textarea {
      width: 100%;
      padding: 11px;
      border-radius: 12px;
      border: 1px solid var(--border);
      background: rgba(7, 11, 20, 0.92);
      color: var(--text);
      font-size: 15px;
    }

    .top-bar { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 16px; }
    .nav-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; margin-bottom: 18px; }
    .nav-btn {
      background: var(--card);
      border: 1px solid var(--border);
      color: var(--gold-light);
      padding: 12px;
      border-radius: 12px;
      font-weight: 700;
      cursor: pointer;
    }
    .nav-btn.active, .nav-btn:hover {
      background: linear-gradient(135deg, rgba(245, 197, 66, 0.32), rgba(184, 134, 11, 0.22));
      border-color: var(--gold);
      color: #fff;
    }

    .day-card {
      border-right: 4px solid var(--gold);
      padding: 14px;
      margin-bottom: 12px;
      background: rgba(255, 255, 255, 0.04);
      border-radius: 12px;
    }
    .day-card.done { border-right-color: var(--ok); }

    .interlinear-box {
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      justify-content: space-between;
      gap: 14px;
      padding: 14px;
      border-radius: 14px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--border);
    }

    .gloss-words { display: flex; flex-wrap: wrap; gap: 10px; direction: ltr; }
    ruby { font-size: 1.18rem; font-weight: 700; padding: 4px 6px; border-radius: 8px; background: rgba(255,255,255,0.04); }
    ruby.bad-word { background: rgba(239, 68, 68, 0.25); border: 1px solid var(--bad); }
    ruby.ok-word { background: rgba(34, 197, 94, 0.18); border: 1px solid var(--ok); }
    rt { font-size: 0.78rem; color: var(--gold-light); font-weight: 600; }

    .sentence-ar {
      padding: 10px 14px;
      border-radius: 12px;
      background: rgba(245, 197, 66, 0.12);
      border: 1px solid var(--border);
      font-weight: 700;
      color: var(--gold-light);
    }

    .badge { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; background: rgba(245,197,66,0.2); color: var(--gold-light); }
    .badge.ok { background: rgba(34,197,94,0.22); color: #86efac; }
    .badge.lock { background: rgba(239,68,68,0.22); color: #fca5a5; }
    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
    .progress-wrap { background: rgba(255,255,255,0.1); border-radius: 999px; height: 12px; overflow: hidden; margin: 10px 0; }
    .progress-bar { height: 100%; background: linear-gradient(90deg, var(--gold-dark), var(--gold-light)); width: 0%; transition: width 0.35s; }
    .chat-log { max-height: 280px; overflow-y: auto; display: flex; flex-direction: column; gap: 8px; margin-bottom: 12px; }
    .msg { padding: 10px 12px; border-radius: 12px; font-size: 14px; line-height: 1.6; }
    .msg.user { background: rgba(245,197,66,0.18); border: 1px solid var(--border); align-self: flex-start; }
    .msg.ai { background: rgba(255,255,255,0.06); border: 1px solid rgba(255,255,255,0.12); }

    footer { text-align: center; padding: 20px 10px 28px; color: var(--muted); font-size: 13px; border-top: 1px solid rgba(245,197,66,0.2); margin-top: 24px; }
  </style>
</head>
<body>

<div class="container">
  <section id="splash-screen" class="screen active">
    <h1 class="gold-text" style="font-size: clamp(2rem, 5vw, 3.1rem); margin: 0 0 10px;">أهلاً بك في عالم الإتقان اللغوي</h1>
    <p style="font-size: 1.05rem; color: var(--muted); max-width: 640px; line-height: 1.8; margin: 0;">
      منصة تفاعلية لتعلّم الألمانية من التأسيس حتى C1 مع ترجمة فوق كل كلمة، تدريب نطق صوتي، ومساعد ذكي فوري.
    </p>
    <div class="kw-row">
      <span class="kw">A1 – C1</span>
      <span class="kw">خطة حسب مدتك</span>
      <span class="kw">ترجمة كلمة بكلمة</span>
      <span class="kw">مدقق نطق محادثة</span>
      <span class="kw">مساعد ذكي</span>
    </div>
    <div style="margin-top: 24px;">
      <button type="button" id="start-btn" class="btn-gold">ابدأ رحلتك الآن</button>
    </div>
    <div class="founder-badge">Haydara Jabbour</div>
  </section>

  <section id="setup-screen" class="screen">
    <div class="card">
      <h2 class="gold-text" style="margin-top:0">تحديد هدفك ووقتك</h2>
      <p style="color:var(--muted)">أنت من يحدد المسار والمدة — بدون فرض ساعات يومية عليك:</p>

      <label>1. مستواك الحالي</label>
      <select id="in-level">
        <option value="A1.1">A1.1</option>
        <option value="A1.2">A1.2</option>
        <option value="A2.1">A2.1</option>
        <option value="A2.2">A2.2</option>
        <option value="B1.1">B1.1</option>
        <option value="B1.2">B1.2</option>
        <option value="B2.1">B2.1</option>
        <option value="B2.2">B2.2</option>
        <option value="C1.1">C1.1</option>
        <option value="C1.2">C1.2</option>
      </select>

      <label>2. المستوى الذي تريد الوصول إليه</label>
      <select id="in-goal">
        <option value="A1.2">A1.2</option>
        <option value="A2.2">A2.2</option>
        <option value="B1.2">B1.2</option>
        <option value="B2.1">B2.1</option>
        <option value="B2.2">B2.2</option>
        <option value="C1.1">C1.1</option>
        <option value="C1.2">C1.2</option>
      </select>

      <div class="grid-2">
        <div>
          <label>3. عدد الأشهر</label>
          <input type="number" id="in-months" min="1" max="36" value="6" />
        </div>
        <div>
          <label>4. عدد أيام الدراسة بالأسبوع</label>
          <input type="number" id="in-days" min="1" max="7" value="5" />
        </div>
      </div>

      <div id="plan-preview" class="day-card" style="margin-top:14px; color:var(--gold-light); font-size:14px;"></div>

      <div style="margin-top:18px;">
        <button type="button" id="save-plan-btn" class="btn-gold">اعتماد الخطة والدخول</button>
      </div>
    </div>
  </section>

  <section id="app-screen" class="screen">
    <div class="top-bar">
      <div>
        <h2 style="margin:0" class="gold-text">معهد اللغة الألمانية الذكي</h2>
        <div id="plan-summary" style="color:var(--muted); font-size:13px;"></div>
      </div>
      <button type="button" id="reset-btn" class="btn-danger">مسح البيانات</button>
    </div>

    <div class="nav-grid">
      <button type="button" class="nav-btn active" data-tab="tab-plan">📅 الخطة</button>
      <button type="button" class="nav-btn" data-tab="tab-pron">🎤 مدقق النطق</button>
      <button type="button" class="nav-btn" data-tab="tab-words">🧩 مهندس الكلمات</button>
      <button type="button" class="nav-btn" data-tab="tab-ai">🤖 المساعد الذكي</button>
      <button type="button" class="nav-btn" data-tab="tab-exams">🔒 الامتحانات</button>
    </div>

    <div id="tab-plan" class="tab-content card">
      <h3 class="gold-text" style="margin-top:0">جدولك الدراسي</h3>
      <div id="overall-progress-text" style="font-size:14px; color:var(--muted);"></div>
      <div class="progress-wrap"><div id="overall-progress-bar" class="progress-bar"></div></div>
      <div id="plan-list"></div>
    </div>

    <div id="tab-pron" class="tab-content card" style="display:none;">
      <h3 class="gold-text" style="margin-top:0">مدقق النطق التفاعلي (جمل غير متكررة + تصحيح صوتي)</h3>
      <div id="pron-interlinear" class="interlinear-box"></div>
      <div style="display:flex; gap:10px; flex-wrap:wrap; margin-top:12px;">
        <button type="button" id="pron-listen-btn" class="btn-outline">🔊 نطق الجملة</button>
        <button type="button" id="pron-btn" class="btn-gold">🎙️ ابدأ التحدث</button>
        <button type="button" id="pron-retry-errors-btn" class="btn-outline">🔁 أعد نطق الأخطاء معي</button>
        <button type="button" id="next-phrase-btn" class="btn-outline">✨ جملة جديدة غير متكررة</button>
      </div>
      <div id="pron-feedback" class="day-card" style="margin-top:14px; color:var(--gold-light);"></div>
    </div>

    <div id="tab-words" class="tab-content card" style="display:none;">
      <h3 class="gold-text" style="margin-top:0">مهندس الكلمات والجمل (بحث حر + ترجمة فورية)</h3>
      <div style="display:flex; gap:8px; flex-wrap:wrap; margin-bottom:12px;">
        <input type="text" id="word-search" placeholder="اكتب أي كلمة أو جملة ألمانية (مثال: ich möchte einen Kaffee trinken)..." style="flex:1; min-width:240px;" />
        <button type="button" id="lookup-btn" class="btn-gold">🔍 ترجمة ونطق</button>
      </div>
      <div id="lookup-result"></div>
    </div>

    <div id="tab-ai" class="tab-content card" style="display:none;">
      <h3 class="gold-text" style="margin-top:0">المساعد الذكي الفوري</h3>
      <div id="ai-chat-log" class="chat-log"></div>
      <div style="display:flex; gap:8px; flex-wrap:wrap;">
        <input type="text" id="ai-input" placeholder="اطلب قاعدة، مثال، تصريف فعل، أو ترجمة..." style="flex:1; min-width:220px;" />
        <button type="button" id="ai-send-btn" class="btn-gold">إرسال</button>
      </div>
      <div style="margin-top:10px; font-size:12px; color:var(--muted);">
        لربط مفتاح AI خارجي مخصص من جهازك فقط (اختياري):
        <input type="password" id="ai-endpoint-key" placeholder="OpenAI-compatible API Key (اختياري - يُحفظ محلياً فقط)" style="margin-top:6px;" />
      </div>
    </div>

    <div id="tab-exams" class="tab-content card" style="display:none;">
      <h3 class="gold-text" style="margin-top:0">الامتحانات والترقية (3 امتحانات)</h3>
      <div id="exam-status" style="margin-bottom:12px;"></div>
      <div class="grid-2" id="exam-buttons"></div>
      <div id="exam-box" style="margin-top:14px;"></div>
    </div>
  </section>

  <footer>
    <span class="gold-text" style="font-weight:800;">Haydara Jabbour</span> — معهد اللغة الألمانية الذكي
  </footer>
</div>
<script>
  const STORAGE_KEY = 'haydara_deutsch_ai_v1';
  const SEEN_KEY = 'haydara_seen_sentences_v1';
  const dayNames = ['الأحد', 'الاثنين', 'الثلاثاء', 'الأربعاء', 'الخميس', 'الجمعة', 'السبت'];

  const baseLexicon = {
    ich: 'أنا', du: 'أنت', er: 'هو', sie: 'هي', wir: 'نحن', ihr: 'أنتم',
    habe: 'أملك', bin: 'أكون', lerne: 'أتعلّم', möchte: 'أريد', kann: 'أستطيع',
    muss: 'يجب عليّ', lese: 'أقرأ', schreibe: 'أكتب', spreche: 'أتحدّث', gehe: 'أذهب',
    deutsch: 'الألمانية', heute: 'اليوم', morgen: 'غداً', gerne: 'بكل سرور',
    ein: 'واحد', eine: 'واحدة', einen: 'واحداً', das: 'الـ', der: 'الـ', die: 'الـ',
    buch: 'كتاب', kaffee: 'قهوة', wasser: 'ماء', arbeit: 'عمل', zeit: 'وقت',
    projekt: 'مشروع', text: 'نص', ziel: 'هدف', sprache: 'لغة',
    in: 'في', mit: 'مع', für: 'لأجل', auf: 'على', zu: 'إلى', und: 'و', aber: 'لكن',
    weil: 'لأن', obwohl: 'رغم أن', täglich: 'يومياً', gut: 'جيد', wichtig: 'مهم',
    schnell: 'سريع', klar: 'واضح', neu: 'جديد', groß: 'كبير'
  };

  const subjects = [
    { de: 'Ich', ar: 'أنا', v: 'lerne', vAr: 'أتعلّم' },
    { de: 'Du', ar: 'أنت', v: 'lernst', vAr: 'تتعلّم' },
    { de: 'Er', ar: 'هو', v: 'lernt', vAr: 'يتعلّم' },
    { de: 'Wir', ar: 'نحن', v: 'lernen', vAr: 'نتعلّم' },
    { de: 'Sie', ar: 'هم/حضرتك', v: 'lernen', vAr: 'يتعلّمون' }
  ];
  const objects = [
    { de: 'Deutsch', ar: 'الألمانية' }, { de: 'neue Wörter', ar: 'كلمات جديدة' },
    { de: 'Grammatik', ar: 'قواعد' }, { de: 'im Büro', ar: 'في المكتب' },
    { de: 'zu Hause', ar: 'في المنزل' }, { de: 'ohne Pause', ar: 'بلا توقف' }
  ];
  const connectors = [
    { de: 'weil', ar: 'لأن', tailDe: 'das Ziel klar ist', tailAr: 'الهدف واضح' },
    { de: 'obwohl', ar: 'رغم أن', tailDe: 'es schwer klingt', tailAr: 'يبدو صعباً' },
    { de: 'damit', ar: 'لكي', tailDe: 'ich fließend spreche', tailAr: 'أتحدّث بطلاقة' },
    { de: 'und', ar: 'و', tailDe: 'ich übe täglich', tailAr: 'وأتدرّب يومياً' }
  ];

  let seenSentences = [];
  try { seenSentences = JSON.parse(localStorage.getItem(SEEN_KEY) || '[]'); } catch (e) { seenSentences = []; }

  let state = null;
  try { state = JSON.parse(localStorage.getItem(STORAGE_KEY) || 'null'); } catch (e) { state = null; }

  let currentPhrase = null;
  let lastWrongWords = [];

  function speak(text, lang = 'de-DE', onEnd = null) {
    if (!('speechSynthesis' in window)) {
      if (onEnd) onEnd();
      return;
    }
    window.speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(text);
    u.lang = lang;
    u.rate = lang === 'de-DE' ? 0.92 : 1.0;
    if (onEnd) u.onend = onEnd;
    window.speechSynthesis.speak(u);
  }

  function showScreen(id) {
    document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
    document.getElementById(id).classList.add('active');
  }

  function switchTab(tabId) {
    document.querySelectorAll('.tab-content').forEach(t => t.style.display = 'none');
    document.getElementById(tabId).style.display = 'block';
    document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.getAttribute('data-tab') === tabId));
  }

  function updatePlanPreview() {
    const level = document.getElementById('in-level').value;
    const goal = document.getElementById('in-goal').value;
    const months = Math.max(1, parseInt(document.getElementById('in-months').value, 10) || 6);
    const days = Math.max(1, Math.min(7, parseInt(document.getElementById('in-days').value, 10) || 5));
    document.getElementById('plan-preview').textContent =
      `مسارك: ${level} ← ${goal} | المدة: ${months} شهر | الإيقاع: ${days} أيام بالأسبوع (~${months * 4 * days} جلسة).`;
  }

  ['in-level', 'in-goal', 'in-months', 'in-days'].forEach(id => {
    document.getElementById(id).addEventListener('input', updatePlanPreview);
    document.getElementById(id).addEventListener('change', updatePlanPreview);
  });
  updatePlanPreview();

  function generateUniqueSentence() {
    for (let attempt = 0; attempt < 80; attempt++) {
      const s = subjects[Math.floor(Math.random() * subjects.length)];
      const o = objects[Math.floor(Math.random() * objects.length)];
      const c = connectors[Math.floor(Math.random() * connectors.length)];
      const de = `${s.de} ${s.v} ${o.de} ${c.de} ${c.tailDe}.`;
      if (!seenSentences.includes(de)) {
        seenSentences.push(de);
        if (seenSentences.length > 400) seenSentences.shift();
        try { localStorage.setItem(SEEN_KEY, JSON.stringify(seenSentences)); } catch (e) {}

        const wordMap = {
          [s.de.toLowerCase()]: s.ar,
          [s.v.toLowerCase()]: s.vAr,
          [c.de.toLowerCase()]: c.ar
        };
        o.de.split(' ').forEach(w => { wordMap[w.toLowerCase()] = baseLexicon[w.toLowerCase()] || 'مفردة'; });
        c.tailDe.split(' ').forEach(w => { wordMap[w.toLowerCase()] = baseLexicon[w.toLowerCase()] || 'عبارة'; });

        const arFull = `${s.ar} ${s.vAr} ${o.ar} ${c.ar} ${c.tailAr}.`;
        return { de, arFull, wordMap };
      }
    }
    return {
      de: 'Ich lerne jeden Tag ein neues Wort.',
      arFull: 'أنا أتعلّم كل يوم كلمة جديدة.',
      wordMap: { ich: 'أنا', lerne: 'أتعلّم', jeden: 'كل', tag: 'يوم', ein: 'واحد', neues: 'جديد', wort: 'كلمة' }
    };
  }

  function renderInterlinear(container, phrase, wrongList = []) {
    const cleanWords = phrase.de.replace(/[.,!?]/g, '').split(/\s+/);
    const wrongSet = new Set(wrongList.map(w => w.toLowerCase()));
    const rubyHtml = cleanWords.map(w => {
      const low = w.toLowerCase();
      const gloss = phrase.wordMap?.[low] || baseLexicon[low] || 'ترجمة';
      const cls = wrongSet.has(low) ? 'bad-word' : (wrongList.length ? 'ok-word' : '');
      return `<ruby class="${cls}">${w}<rt>${gloss}</rt></ruby>`;
    }).join('');

    container.innerHTML = `
      <div class="gloss-words">${rubyHtml}</div>
      <div class="sentence-ar">${phrase.arFull}</div>
    `;
  }

  function loadNextPhrase() {
    currentPhrase = generateUniqueSentence();
    lastWrongWords = [];
    renderInterlinear(document.getElementById('pron-interlinear'), currentPhrase, []);
    document.getElementById('pron-feedback').textContent = 'جاهز للتقييم الصوتي.';
  }

  document.getElementById('start-btn').addEventListener('click', () => {
    if (state && state.level) {
      renderApp();
      showScreen('app-screen');
      switchTab('tab-plan');
    } else {
      showScreen('setup-screen');
    }
  });

  document.getElementById('save-plan-btn').addEventListener('click', () => {
    const level = document.getElementById('in-level').value;
    const goal = document.getElementById('in-goal').value;
    const months = Math.max(1, parseInt(document.getElementById('in-months').value, 10) || 6);
    const daysPerWeek = Math.max(1, Math.min(7, parseInt(document.getElementById('in-days').value, 10) || 5));
    const totalDays = Math.min(months * 4 * daysPerWeek, 28);
    const schedule = [];
    const today = new Date();
    for (let i = 0; i < totalDays; i++) {
      const d = new Date(today);
      d.setDate(today.getDate() + i);
      schedule.push({ dayName: dayNames[d.getDay()], date: d.toLocaleDateString('ar-SY'), done: false });
    }
    state = { level, goal, months, daysPerWeek, schedule, examsPassed: [false, false, false] };
    try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
    renderApp();
    showScreen('app-screen');
    switchTab('tab-plan');
  });

  document.querySelectorAll('.nav-btn').forEach(btn => {
    btn.addEventListener('click', () => switchTab(btn.getAttribute('data-tab')));
  });

  function renderApp() {
    if (!state) return;
    document.getElementById('plan-summary').textContent =
      `المستوى: ${state.level} → ${state.goal} | ${state.months} شهر | ${state.daysPerWeek} أيام/أسبوع`;
    const done = state.schedule.filter(s => s.done).length;
    const pct = state.schedule.length ? Math.round((done / state.schedule.length) * 100) : 0;
    document.getElementById('overall-progress-text').textContent = `الإنجاز: ${done} من ${state.schedule.length} (${pct}%)`;
    document.getElementById('overall-progress-bar').style.width = pct + '%';

    const list = document.getElementById('plan-list');
    list.innerHTML = '';
    state.schedule.forEach((item, idx) => {
      const card = document.createElement('div');
      card.className = `day-card ${item.done ? 'done' : ''}`;
      card.innerHTML = `<div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap;">
        <div><strong>${item.dayName} - ${item.date}</strong> ${item.done ? '<span class="badge ok">تم ✓</span>' : ''}</div>
        <button type="button" class="btn-outline">${item.done ? 'إلغاء الإتمام' : 'تحديد كمنجز'}</button>
      </div>`;
      card.querySelector('button').addEventListener('click', () => {
        state.schedule[idx].done = !state.schedule[idx].done;
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
        renderApp();
      });
      list.appendChild(card);
    });

    if (!currentPhrase) loadNextPhrase();
    renderExams();
  }

  document.getElementById('pron-listen-btn').addEventListener('click', () => {
    if (currentPhrase) speak(currentPhrase.de, 'de-DE');
  });

  document.getElementById('next-phrase-btn').addEventListener('click', loadNextPhrase);

  function speakWrongWordsSequentially(words, index = 0) {
    if (!words.length) {
      speak('نطقك صحيح وممتاز جداً', 'ar-SA');
      return;
    }
    if (index >= words.length) {
      speak('أعد نطق هذه الكلمات معي الآن', 'ar-SA');
      return;
    }
    speak(words[index], 'de-DE', () => {
      setTimeout(() => speakWrongWordsSequentially(words, index + 1), 350);
    });
  }

  document.getElementById('pron-retry-errors-btn').addEventListener('click', () => {
    speakWrongWordsSequentially(lastWrongWords, 0);
  });

  document.getElementById('pron-btn').addEventListener('click', () => {
    const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
    const fb = document.getElementById('pron-feedback');
    if (!SR) {
      fb.textContent = 'المتصفح لا يدعم التعرف على الصوت.';
      return;
    }
    const rec = new SR();
    rec.lang = 'de-DE';
    fb.textContent = '🎙️ جارٍ الاستماع...';
    rec.onresult = (e) => {
      const spoken = e.results[0][0].transcript.toLowerCase();
      const targetWords = currentPhrase.de.toLowerCase().replace(/[.,!?]/g, '').split(/\s+/);
      lastWrongWords = targetWords.filter(w => !spoken.includes(w));
      renderInterlinear(document.getElementById('pron-interlinear'), currentPhrase, lastWrongWords);

      if (lastWrongWords.length === 0) {
        fb.textContent = 'نطقك صحيح بالكامل!';
        speak('نطقك صحيح وممتاز', 'ar-SA');
      } else {
        const msg = `عم تخربط بالكلمات: ${lastWrongWords.join(' ، ')} — رح أسمّعك ياها هلق.`;
        fb.textContent = msg;
        speak(`عم تخربط بالكلمات التالية`, 'ar-SA', () => {
          speakWrongWordsSequentially(lastWrongWords, 0);
        });
      }
    };
    rec.onerror = () => { fb.textContent = 'لم يتم التقاط الصوت بوضوح.'; };
    rec.start();
  });

  async function translateFree(query) {
    const url = `https://api.mymemory.translated.net/get?q=${encodeURIComponent(query)}&langpair=de|ar`;
    const res = await fetch(url);
    const data = await res.json();
    return data?.responseData?.translatedText || 'تعذر جلب الترجمة';
  }

  document.getElementById('lookup-btn').addEventListener('click', async () => {
    const q = document.getElementById('word-search').value.trim();
    if (!q) return;
    const box = document.getElementById('lookup-result');
    box.innerHTML = '<div style="color:var(--muted);">جارٍ البحث والترجمة...</div>';

    const words = q.replace(/[.,!?]/g, '').split(/\s+/);
    const wordMap = {};
    for (const w of words) {
      const low = w.toLowerCase();
      if (baseLexicon[low]) {
        wordMap[low] = baseLexicon[low];
      } else {
        try { wordMap[low] = await translateFree(w); } catch (e) { wordMap[low] = '—'; }
      }
    }

    let arFull = '';
    try { arFull = await translateFree(q); } catch (e) { arFull = Object.values(wordMap).join(' '); }

    const phraseObj = { de: q, arFull, wordMap };
    renderInterlinear(box, phraseObj, []);
    const btn = document.createElement('button');
    btn.type = 'button';
    btn.className = 'btn-outline';
    btn.style.marginTop = '10px';
    btn.textContent = '🔊 نطق الكلمة/الجملة';
    btn.addEventListener('click', () => speak(q, 'de-DE'));
    box.appendChild(btn);
  });

  function appendAiMsg(role, text) {
    const log = document.getElementById('ai-chat-log');
    const div = document.createElement('div');
    div.className = `msg ${role}`;
    div.textContent = text;
    log.appendChild(div);
    log.scrollTop = log.scrollHeight;
  }

  document.getElementById('ai-send-btn').addEventListener('click', async () => {
    const inp = document.getElementById('ai-input');
    const prompt = inp.value.trim();
    if (!prompt) return;
    inp.value = '';
    appendAiMsg('user', prompt);

    const key = document.getElementById('ai-endpoint-key').value.trim();
    if (key) {
      try {
        const res = await fetch('https://api.openai.com/v1/chat/completions', {
          method: 'POST',
          headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${key}` },
          body: JSON.stringify({
            model: 'gpt-4o-mini',
            messages: [
              { role: 'system', content: 'أنت معلم لغة ألمانية مختصر ودقيق بالعربية مع أمثلة ألمانية.' },
              { role: 'user', content: prompt }
            ]
          })
        });
        const data = await res.json();
        const reply = data?.choices?.[0]?.message?.content || 'لم يرد النموذج.';
        appendAiMsg('ai', reply);
        return;
      } catch (e) {
        appendAiMsg('ai', 'تعذر الاتصال المباشر بالمفتاح، تم التبديل للترجمة الفورية.');
      }
    }

    try {
      const tr = await translateFree(prompt);
      appendAiMsg('ai', `الترجمة الفورية: ${tr}`);
    } catch (e) {
      appendAiMsg('ai', 'تحقق من الاتصال بالإنترنت أو أدخل مفتاح API في الحقل الاختياري.');
    }
  });

  function renderExams() {
    if (!state) return;
    const passed = state.examsPassed.filter(Boolean).length;
    document.getElementById('exam-status').innerHTML = passed === 3
      ? '<span class="badge ok">تم فتح المستوى التالي!</span>'
      : `<span class="badge lock">مقفول (${passed}/3 امتحانات ناجحة)</span>`;
    const btns = document.getElementById('exam-buttons');
    btns.innerHTML = '';
    [0, 1, 2].forEach(i => {
      const b = document.createElement('button');
      b.type = 'button';
      b.className = state.examsPassed[i] ? 'btn-outline' : 'btn-gold';
      b.textContent = `الامتحان ${i + 1} ${state.examsPassed[i] ? '(ناجح ✓)' : '(ابدأ)'}`;
      b.addEventListener('click', () => runExam(i));
      btns.appendChild(b);
    });
  }

  function runExam(idx) {
    const qs = [
      { q: 'Ich ___ Deutsch.', opts: ['lerne', 'lernst', 'lernen'], c: 0 },
      { q: 'أداة "obwohl" تعني:', opts: ['رغم أن', 'لأن', 'أو'], c: 0 },
      { q: 'مقابل "الهدف":', opts: ['das Ziel', 'der Tisch', 'die Zeit'], c: 0 }
    ];
    const box = document.getElementById('exam-box');
    box.innerHTML = qs.map((q, qi) =>
      `<div class="day-card"><strong>${qi + 1}. ${q.q}</strong><br/>` +
      q.opts.map((o, oi) => `<label style="display:inline-block;margin-left:12px;"><input type="radio" name="ex${qi}" value="${oi}" style="width:auto;" /> ${o}</label>`).join('') +
      `</div>`
    ).join('') + '<button type="button" id="grade-ex" class="btn-gold">تصحيح</button>';

    document.getElementById('grade-ex').addEventListener('click', () => {
      let ok = 0;
      qs.forEach((q, qi) => {
        const s = document.querySelector(`input[name="ex${qi}"]:checked`);
        if (s && parseInt(s.value, 10) === q.c) ok++;
      });
      const pct = Math.round((ok / qs.length) * 100);
      if (pct >= 80) {
        state.examsPassed[idx] = true;
        try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) {}
        box.innerHTML = `<div class="day-card done">ناجح (${pct}%) — تم اعتماد الامتحان ${idx + 1}.</div>`;
      } else {
        box.innerHTML = `<div class="day-card" style="border-right-color:var(--bad);">النتيجة ${pct}% — مطلوب 80% على الأقل.</div>`;
      }
      renderExams();
    });
  }

  document.getElementById('reset-btn').addEventListener('click', () => {
    if (confirm('مسح كل البيانات؟')) {
      try { localStorage.removeItem(STORAGE_KEY); } catch (e) {}
      state = null;
      showScreen('setup-screen');
    }
  });
</script>
</body>
</html>
