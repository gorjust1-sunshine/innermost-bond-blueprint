<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>The Innermost Bond Blueprint</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box;margin:0;padding:0}
:root{
  --plum:#5a1848;--teal:#5896a5;--violet:#b35dba;--white:#ffffff;
  --plum-deep:#3d1030;--teal-bg:#edf4f6;--violet-bg:#f7eef8;
  --off-white:#faf8fb;--border:#e2d8e8;--muted:#8a7090;--ink:#2a1030;
}
html,body{width:100%;min-height:100vh;background:var(--off-white)}
body{font-family:'DM Sans',sans-serif;color:var(--ink);display:flex;align-items:flex-start;justify-content:center;padding:40px 20px}
.app{width:100%;max-width:600px}

.screen{display:none;animation:fadeUp 0.5s ease forwards}
.screen.active{display:block}
@keyframes fadeUp{from{opacity:0;transform:translateY(14px)}to{opacity:1;transform:translateY(0)}}

/* ── INTRO ── */
.brand-mark{font-size:11px;letter-spacing:0.15em;text-transform:uppercase;color:var(--teal);margin-bottom:20px;font-weight:500}
.intro-title{font-family:'Playfair Display',serif;font-size:36px;line-height:1.22;margin-bottom:18px;font-weight:400;color:var(--plum)}
.intro-title em{font-style:italic;color:var(--violet)}
.intro-body{font-size:15px;line-height:1.9;color:var(--muted);margin-bottom:30px}
.intro-quote{font-size:14px;color:var(--plum);padding:16px 20px;border-left:2.5px solid var(--violet);background:var(--violet-bg);border-radius:0 10px 10px 0;margin-bottom:34px;font-family:'Playfair Display',serif;font-style:italic;line-height:1.8}
.btn-start{width:100%;padding:17px;background:var(--plum);color:var(--white);border:none;border-radius:12px;font-family:'DM Sans',sans-serif;font-size:16px;font-weight:500;cursor:pointer;letter-spacing:0.01em;transition:background 0.2s}
.btn-start:hover{background:var(--plum-deep)}

/* ── PROGRESS ── */
.progress-wrap{margin-bottom:32px}
.progress-meta{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
.progress-step{font-size:12px;color:var(--muted)}
.progress-pct{font-size:12px;font-weight:500;color:var(--violet)}
.progress-track{height:3px;background:var(--border);border-radius:2px;overflow:hidden}
.progress-fill{height:100%;background:linear-gradient(90deg,var(--plum),var(--violet));border-radius:2px;transition:width 0.4s ease}

/* ── QUESTION ── */
.q-pillar{font-size:11px;letter-spacing:0.1em;text-transform:uppercase;font-weight:500;margin-bottom:12px}
.pillar-you,.pillar-mind{color:var(--teal)}
.pillar-body{color:var(--plum)}
.pillar-soul{color:var(--violet)}
.q-text{font-family:'Playfair Display',serif;font-size:24px;line-height:1.4;margin-bottom:10px;font-weight:400;color:var(--plum)}
.q-sub{font-size:13px;color:var(--muted);margin-bottom:24px;line-height:1.65}

.choices{display:flex;flex-direction:column;gap:9px;margin-bottom:24px}
.choice{padding:14px 18px;border:1px solid var(--border);border-radius:11px;cursor:pointer;font-size:14px;line-height:1.6;color:var(--ink);background:var(--white);transition:all 0.18s;text-align:left;font-family:'DM Sans',sans-serif;width:100%}
.choice:hover{border-color:var(--teal);background:var(--teal-bg)}
.choice.selected{border-color:var(--violet);background:var(--violet-bg);color:var(--plum)}

.open-textarea{width:100%;padding:14px 16px;border:1px solid var(--border);border-radius:11px;font-family:'DM Sans',sans-serif;font-size:14px;color:var(--ink);background:var(--white);resize:none;outline:none;line-height:1.65;transition:border 0.2s;margin-bottom:24px}
.open-textarea:focus{border-color:var(--teal)}
.open-textarea::placeholder{color:#c0b8ca}

.q-nav{display:flex;gap:10px}
.btn-back{padding:13px 22px;border:1px solid var(--border);border-radius:11px;background:transparent;font-size:14px;color:var(--muted);cursor:pointer;font-family:'DM Sans',sans-serif;transition:all 0.2s}
.btn-back:hover{border-color:var(--plum);color:var(--plum)}
.btn-next{flex:1;padding:14px;background:var(--plum);color:var(--white);border:none;border-radius:11px;font-size:15px;font-weight:500;cursor:pointer;font-family:'DM Sans',sans-serif;transition:background 0.2s}
.btn-next:hover{background:var(--plum-deep)}
.btn-next:disabled{opacity:0.28;cursor:not-allowed}

/* ── GENERATING ── */
.gen-wrap{text-align:center;padding:60px 0}
.gen-ring{width:60px;height:60px;border-radius:50%;border:2px solid var(--border);border-top-color:var(--violet);animation:spin 1s linear infinite;margin:0 auto 28px}
@keyframes spin{to{transform:rotate(360deg)}}
.gen-title{font-family:'Playfair Display',serif;font-size:24px;color:var(--plum);margin-bottom:12px}
.gen-sub{font-size:14px;color:var(--muted);line-height:1.8}
.dots span{animation:blink 1.4s infinite;display:inline-block}
.dots span:nth-child(2){animation-delay:.2s}
.dots span:nth-child(3){animation-delay:.4s}
@keyframes blink{0%,80%,100%{opacity:0}40%{opacity:1}}

/* ── RESULT ── */
.result-eyebrow{font-size:11px;letter-spacing:0.12em;text-transform:uppercase;color:var(--teal);margin-bottom:12px;font-weight:500}
.result-name{font-family:'Playfair Display',serif;font-size:30px;font-weight:400;line-height:1.3;margin-bottom:14px;color:var(--plum)}
.result-essence{font-size:14px;color:#5a4060;line-height:1.85;padding-bottom:22px;border-bottom:1px solid var(--border);margin-bottom:22px}

.bp-section{margin-bottom:10px;border:1px solid var(--border);border-radius:13px;overflow:hidden;background:var(--white)}
.bp-toggle{width:100%;padding:15px 18px;display:flex;align-items:center;justify-content:space-between;background:transparent;border:none;cursor:pointer;text-align:left;font-family:'DM Sans',sans-serif;transition:background 0.15s}
.bp-toggle:hover{background:var(--off-white)}
.bp-toggle-left{display:flex;align-items:center;gap:13px}
.bp-dot{width:10px;height:10px;border-radius:50%;flex-shrink:0}
.dot-mind{background:var(--teal)}
.dot-body{background:var(--plum)}
.dot-soul{background:var(--violet)}
.dot-daily{background:var(--teal)}
.bp-title{font-size:15px;font-weight:500;color:var(--ink)}
.bp-sub{font-size:12px;color:var(--muted);margin-top:2px}
.bp-arrow{font-size:11px;color:var(--muted);transition:transform 0.2s}
.bp-section.open .bp-arrow{transform:rotate(180deg)}
.bp-body{display:none;padding:0 18px 18px;border-top:1px solid var(--border)}
.bp-section.open .bp-body{display:block}
.bp-content{font-size:14px;line-height:1.9;color:#4a3555;padding-top:16px;white-space:pre-wrap}

.anchor-box{margin-top:18px;padding:22px 24px;background:var(--plum);border-radius:14px}
.anchor-label{font-size:10px;letter-spacing:0.12em;text-transform:uppercase;color:rgba(255,255,255,0.5);margin-bottom:12px;font-weight:500}
.anchor-text{font-family:'Playfair Display',serif;font-size:17px;font-style:italic;line-height:1.8;color:var(--white)}

.restart-btn{width:100%;margin-top:12px;padding:13px;background:transparent;border:1px solid var(--border);border-radius:11px;font-family:'DM Sans',sans-serif;font-size:13px;color:var(--muted);cursor:pointer;transition:all 0.2s}
.restart-btn:hover{border-color:var(--plum);color:var(--plum)}

.error-msg{font-size:13px;color:#9b2335;padding:14px 16px;background:#fdf0f2;border-radius:10px;margin-bottom:18px;line-height:1.65;border:1px solid #f5c0c8}
</style>
</head>
<body>
<div class="app">

  <!-- INTRO -->
  <div class="screen active" id="screen-intro">
    <div class="brand-mark">The Innermost Bond Blueprint</div>
    <h1 class="intro-title">Built around <em>you</em> —<br>not the other way around.</h1>
    <p class="intro-body">There's no box to fit into here. You'll answer a few honest questions about where you are, what you feel, and what you're ready for. Then your blueprint gets built — specifically, completely, only for you.</p>
    <div class="intro-quote">"Your mind, body + soul don't need to be fixed. They need to be heard. This is how we start."</div>
    <button class="btn-start" onclick="startJourney()">I'm ready — let's go →</button>
  </div>

  <!-- QUESTIONS -->
  <div class="screen" id="screen-questions">
    <div class="progress-wrap">
      <div class="progress-meta">
        <span class="progress-step" id="prog-step">Question 1 of 8</span>
        <span class="progress-pct" id="prog-pct">0%</span>
      </div>
      <div class="progress-track"><div class="progress-fill" id="prog-fill" style="width:0%"></div></div>
    </div>
    <div id="q-container"></div>
    <div class="q-nav">
      <button class="btn-back" id="btn-back" onclick="prevQ()">← Back</button>
      <button class="btn-next" id="btn-next" onclick="nextQ()" disabled>Continue →</button>
    </div>
  </div>

  <!-- GENERATING -->
  <div class="screen" id="screen-generating">
    <div class="gen-wrap">
      <div class="gen-ring"></div>
      <div class="gen-title">Building your blueprint</div>
      <div class="gen-sub">Listening to everything you shared<br>and crafting something made only for you<span class="dots"><span>.</span><span>.</span><span>.</span></span></div>
    </div>
  </div>

  <!-- RESULT -->
  <div class="screen" id="screen-result">
    <div class="result-eyebrow">Your Innermost Bond Blueprint</div>
    <div class="result-name" id="result-name"></div>
    <div class="result-essence" id="result-essence"></div>
    <div id="result-sections"></div>
    <div class="anchor-box">
      <div class="anchor-label">Your anchor truth</div>
      <div class="anchor-text" id="result-anchor"></div>
    </div>
    <button class="restart-btn" onclick="restart()">Start over — answer differently</button>
  </div>

</div>
<script>
const QUESTIONS = [
  {id:'feeling',pillar:'you',pillarLabel:'Starting with you',text:'When you close your eyes and imagine feeling completely free — what does that feel like in your body?',sub:'There\'s no wrong answer. Trust your first instinct.',type:'choice',choices:['Light. Like I can breathe without permission.','Grounded. Steady and rooted in myself.','Expansive. Like nothing is too big to dream.','Calm. Like the noise finally stops.','Alive. Fully present and lit up inside.']},
  {id:'external',pillar:'mind',pillarLabel:'The mind',text:'Where does seeking validation show up most in your life right now?',sub:'Be honest with yourself — this is just for you.',type:'choice',choices:['In relationships — I need people to approve of my choices.','At work or creatively — I hesitate until someone validates my ideas.','In how I look — my confidence depends on how others see me.','In my decisions — I second-guess myself until I get confirmation.','It\'s subtle — I don\'t always notice it happening.']},
  {id:'inner-voice',pillar:'mind',pillarLabel:'The mind',text:'What does the loudest voice in your head usually say when you\'re about to do something brave?',sub:'The one that tries to pull you back.',type:'open',placeholder:'Write what it actually says — even if it\'s harsh...'},
  {id:'body-relationship',pillar:'body',pillarLabel:'The body',text:'How would you describe your relationship with your body right now?',sub:'Not what you want it to be — what it actually is today.',type:'choice',choices:['We\'re in a battle. I push it and it pushes back.','We\'re strangers. I live in my head more than my body.','We\'re learning each other. Slowly coming back together.','We have a truce — I do the basics and ask for no trouble.','We\'re connected. I feel at home here.']},
  {id:'body-need',pillar:'body',pillarLabel:'The body',text:'What does your body ask for that you keep not giving it?',sub:'Rest, movement, nourishment, stillness, touch — what keeps getting pushed to last?',type:'open',placeholder:'Be specific if you can...'},
  {id:'soul-block',pillar:'soul',pillarLabel:'The soul',text:'What is the thing — the real thing — you\'ve been carrying that weighs the most?',sub:'You don\'t have to explain it. Just name it, even privately.',type:'open',placeholder:'It could be a feeling, a story, a fear, something you\'ve never said out loud...'},
  {id:'soul-want',pillar:'soul',pillarLabel:'The soul',text:'If no one was watching and no one could judge you — what would you let yourself want?',sub:'The version of your life that your soul actually craves.',type:'open',placeholder:'Write it without qualifying it...'},
  {id:'readiness',pillar:'you',pillarLabel:'Your readiness',text:'Where are you starting from right now — really?',sub:'This determines the pace and tone of your entire blueprint.',type:'choice',choices:['I\'m in the middle — some days I believe, some days I don\'t.','I\'m tired of the cycle but I don\'t know where to begin.','I\'m ready and I\'ve been waiting for something structured to hold onto.','I\'m scared but I\'m choosing to show up anyway.','I\'m just beginning to realize something needs to shift.']}
];

let current = 0, answers = {};

function startJourney(){ showScreen('screen-questions'); renderQ(); }
function showScreen(id){ document.querySelectorAll('.screen').forEach(s => s.classList.remove('active')); document.getElementById(id).classList.add('active'); }

function renderQ(){
  const q = QUESTIONS[current];
  const pct = Math.round((current / QUESTIONS.length) * 100);
  document.getElementById('prog-step').textContent = 'Question ' + (current + 1) + ' of ' + QUESTIONS.length;
  document.getElementById('prog-pct').textContent = pct + '%';
  document.getElementById('prog-fill').style.width = pct + '%';
  document.getElementById('btn-back').style.display = current === 0 ? 'none' : 'block';

  let html = '<div class="q-pillar pillar-' + q.pillar + '">' + q.pillarLabel + '</div>';
  html += '<div class="q-text">' + q.text + '</div>';
  html += '<div class="q-sub">' + q.sub + '</div>';

  if (q.type === 'choice') {
    html += '<div class="choices">';
    q.choices.forEach(c => {
      const sel = answers[q.id] === c ? ' selected' : '';
      html += '<button class="choice' + sel + '" onclick="selectChoice(this,\'' + q.id + '\')" data-val="' + encodeURIComponent(c) + '">' + c + '</button>';
    });
    html += '</div>';
  } else {
    const val = answers[q.id] || '';
    html += '<textarea class="open-textarea" rows="4" placeholder="' + q.placeholder + '" id="open-input" oninput="captureOpen(\'' + q.id + '\',this.value)">' + val + '</textarea>';
  }
  document.getElementById('q-container').innerHTML = html;
  updateNextBtn();
}

function selectChoice(el, qid){
  document.querySelectorAll('.choice').forEach(c => c.classList.remove('selected'));
  el.classList.add('selected');
  answers[qid] = decodeURIComponent(el.getAttribute('data-val'));
  updateNextBtn();
}
function captureOpen(qid, val){ answers[qid] = val; updateNextBtn(); }
function updateNextBtn(){
  const q = QUESTIONS[current];
  const filled = q.type === 'choice' ? !!answers[q.id] : (answers[q.id] || '').trim().length > 2;
  document.getElementById('btn-next').disabled = !filled;
  document.getElementById('btn-next').textContent = current === QUESTIONS.length - 1 ? 'Build my blueprint →' : 'Continue →';
}
function nextQ(){ if (current < QUESTIONS.length - 1){ current++; renderQ(); } else { generate(); } }
function prevQ(){ if (current > 0){ current--; renderQ(); } }

async function generate(){
  showScreen('screen-generating');
  const summary = QUESTIONS.map(q => q.pillarLabel + ' — ' + q.text + '\nAnswer: ' + (answers[q.id] || '(skipped)')).join('\n\n');

  try {
    const res = await fetch('/.netlify/functions/blueprint', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ answers: summary })
    });

    if (!res.ok) throw new Error('Status ' + res.status);
    const bp = await res.json();
    if (bp.error) throw new Error(bp.error);
    renderResult(bp);
  } catch(e) {
    showScreen('screen-questions');
    const old = document.getElementById('q-container').querySelector('.error-msg');
    if (old) old.remove();
    document.getElementById('q-container').insertAdjacentHTML('afterbegin',
      '<div class="error-msg">Something went wrong — ' + (e.message || 'please try again') + '.</div>'
    );
  }
}

function renderResult(bp){
  document.getElementById('result-name').textContent = bp.blueprintName;
  document.getElementById('result-essence').textContent = bp.essence;
  document.getElementById('result-anchor').textContent = '\u201C' + bp.anchorTruth + '\u201D';

  const sections = [
    {dot:'dot-mind', title:bp.mind.title,        sub:bp.mind.subtitle,        content:bp.mind.content},
    {dot:'dot-body', title:bp.body.title,        sub:bp.body.subtitle,        content:bp.body.content},
    {dot:'dot-soul', title:bp.soul.title,        sub:bp.soul.subtitle,        content:bp.soul.content},
    {dot:'dot-daily',title:bp.dailyRitual.title, sub:bp.dailyRitual.subtitle, content:bp.dailyRitual.content},
  ];

  let html = '';
  sections.forEach((s, i) => {
    html += '<div class="bp-section' + (i === 0 ? ' open' : '') + '" id="sec-' + i + '">' +
      '<button class="bp-toggle" onclick="toggleSection(' + i + ')">' +
        '<div class="bp-toggle-left">' +
          '<div class="bp-dot ' + s.dot + '"></div>' +
          '<div><div class="bp-title">' + s.title + '</div><div class="bp-sub">' + s.sub + '</div></div>' +
        '</div>' +
        '<div class="bp-arrow">▼</div>' +
      '</button>' +
      '<div class="bp-body"><div class="bp-content">' + s.content + '</div></div>' +
    '</div>';
  });
  document.getElementById('result-sections').innerHTML = html;
  showScreen('screen-result');
}

function toggleSection(i){ document.getElementById('sec-' + i).classList.toggle('open'); }
function restart(){ current = 0; answers = {}; showScreen('screen-intro'); }
</script>
</body>
</html>
