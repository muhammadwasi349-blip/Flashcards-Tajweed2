[tajweed_flashcards.html](https://github.com/user-attachments/files/29560139/tajweed_flashcards.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Tajweed Treasure Trail</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;600;700;800&family=Amiri:wght@400;700&display=swap" rel="stylesheet">
<style>
  :root{
    --cream:#FFF8EC;
    --ink:#3A2E4D;
    --card-back:#FFFFFF;
    --gold:#F5B942;
    --shadow: rgba(58,46,77,0.18);

    --izhar:#3FA9DC;      --izhar-l:#EAF7FF;
    --idgh1:#2FBF8F;      --idgh1-l:#E6FBF4;
    --idgh2:#1E9E6B;      --idgh2-l:#E4F8EE;
    --iqlab:#9B7CE8;      --iqlab-l:#F2ECFF;
    --ikhfa:#F0629A;      --ikhfa-l:#FEECF3;
    --qalq:#FB8C42;       --qalq-l:#FFF1E4;
    --ghun:#E0559E;       --ghun-l:#FDEBF5;
    --madd:#6C8CFF;       --madd-l:#ECEFFF;
    --laam:#E0A72E;       --laam-l:#FEF6E2;
    --meem:#F4735B;       --meem-l:#FFEEE9;
  }

  *{box-sizing:border-box;}
  body{
    margin:0;
    font-family:'Baloo 2', sans-serif;
    background:
      radial-gradient(circle at 10% 15%, #FFF3D6 0%, transparent 40%),
      radial-gradient(circle at 90% 10%, #E8F6FF 0%, transparent 45%),
      radial-gradient(circle at 50% 90%, #FDEAF4 0%, transparent 45%),
      var(--cream);
    color:var(--ink);
    min-height:100vh;
    padding:28px 16px 60px;
  }

  .wrap{max-width:1180px;margin:0 auto;}

  header{text-align:center;margin-bottom:8px;}
  .title{
    font-weight:800;
    font-size:clamp(30px,5vw,48px);
    margin:0;
    letter-spacing:0.5px;
  }
  .title span{
    background:linear-gradient(90deg,var(--izhar),var(--ikhfa),var(--laam));
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  .subtitle{
    font-size:clamp(15px,2.2vw,19px);
    font-weight:600;
    color:#7A6A93;
    margin:6px 0 4px;
  }
  .stars-counter{
    text-align:center;
    font-weight:700;
    font-size:16px;
    margin:10px 0 22px;
    color:var(--ink);
  }
  .stars-counter #starEmoji{font-size:20px; vertical-align:middle;}

  .filters{
    display:flex;
    flex-wrap:wrap;
    gap:8px;
    justify-content:center;
    margin-bottom:30px;
  }
  .chip{
    border:none;
    border-radius:999px;
    padding:9px 16px;
    font-family:inherit;
    font-weight:700;
    font-size:13.5px;
    cursor:pointer;
    color:#fff;
    box-shadow:0 3px 0 rgba(0,0,0,0.12);
    transition:transform .12s ease, box-shadow .12s ease;
    display:flex; align-items:center; gap:6px;
    opacity:0.55;
  }
  .chip.active{opacity:1; transform:translateY(-2px);}
  .chip:hover{transform:translateY(-2px);}
  .chip:active{transform:translateY(1px); box-shadow:0 1px 0 rgba(0,0,0,0.12);}

  .section-block{margin-bottom:34px;}
  .section-head{
    display:flex;
    align-items:center;
    gap:12px;
    margin:0 4px 14px;
    padding:10px 18px;
    border-radius:16px;
    color:#fff;
    font-weight:800;
    font-size:clamp(17px,2.4vw,21px);
    box-shadow:0 3px 0 rgba(0,0,0,0.1);
  }
  .section-head .mascot{font-size:26px;}
  .section-head .ar{
    font-family:'Amiri', serif;
    font-size:22px;
    opacity:0.9;
    margin-left:auto;
    direction:rtl;
  }
  .section-desc{
    font-size:14px;
    font-weight:600;
    color:#7A6A93;
    margin:-8px 4px 14px;
  }

  .cards-row{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
    gap:18px;
  }

  .card{
    perspective:1200px;
    height:280px;
    cursor:pointer;
  }
  .card-inner{
    position:relative;
    width:100%;height:100%;
    transition:transform .55s cubic-bezier(.4,.2,.2,1);
    transform-style:preserve-3d;
  }
  .card.flipped .card-inner{transform:rotateY(180deg);}

  .face{
    position:absolute; inset:0;
    border-radius:22px;
    backface-visibility:hidden;
    padding:18px;
    display:flex;
    flex-direction:column;
    box-shadow:0 8px 0 var(--shadow), 0 10px 18px rgba(0,0,0,0.08);
  }
  .front{
    color:#fff;
    justify-content:space-between;
    align-items:center;
    text-align:center;
  }
  .front .badge{
    align-self:flex-start;
    background:rgba(255,255,255,0.25);
    border-radius:999px;
    padding:4px 12px;
    font-size:12px;
    font-weight:700;
  }
  .front .mascot-big{font-size:44px; margin-top:-6px;}
  .front .arabic-word{
    font-family:'Amiri', serif;
    font-size:44px;
    direction:rtl;
    line-height:1.1;
  }
  .front .translit{
    font-weight:700;
    font-size:15px;
    opacity:0.95;
  }
  .front .tap-hint{
    font-size:11.5px;
    font-weight:600;
    opacity:0.8;
  }

  .back{
    background:var(--card-back);
    transform:rotateY(180deg);
    justify-content:flex-start;
    border:3px solid transparent;
  }
  .back .back-title{
    font-weight:800;
    font-size:15px;
    margin-bottom:6px;
    display:flex; align-items:center; gap:6px;
  }
  .back p{
    font-size:14.5px;
    line-height:1.45;
    margin:0 0 8px;
    color:#4A3E63;
  }
  .back .tip{
    margin-top:auto;
    font-size:13px;
    font-weight:700;
    padding:8px 10px;
    border-radius:12px;
    display:flex;
    gap:6px;
    align-items:flex-start;
  }

  footer{
    text-align:center;
    margin-top:20px;
    font-size:13px;
    color:#9A8CB0;
    font-weight:600;
  }

  @media (max-width:480px){
    .card{height:260px;}
    .front .arabic-word{font-size:36px;}
  }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1 class="title">🗺️ <span>Tajweed Treasure Trail</span> 🗺️</h1>
    <p class="subtitle">Tap a card to flip it and discover the secret! ✨</p>
  </header>

  <div class="stars-counter"><span id="starEmoji">⭐</span> <span id="starCount">0</span> / 20 cards explored!</div>

  <div class="filters" id="filters"></div>

  <div id="sections"></div>

  <footer>Made for little reciters 🌙 — tap every card to collect all the stars!</footer>
</div>

<script>
const topics = [
  {
    id:'izhar', name:'Izhar', arabic:'إِظْهَار', mascot:'👂', color:'var(--izhar)', colorL:'var(--izhar-l)',
    desc:'"Izhar" means CLEAR. Say the ن or tanween sound out loud and crisp — no hiding, no blending!',
    cards:[
      {word:'مَنْ آمَنَ', translit:'man āmana', tip:'The ن meets ء (a throat letter) — say it loud and clear, like a bell! 🔔'},
      {word:'يَنْهَوْنَ', translit:'yanhawna', tip:'The ن meets ه — keep it crisp, don\'t mix the sounds together.'}
    ]
  },
  {
    id:'idgh1', name:'Idgham +Ghunnah', arabic:'إِدْغَام بِغُنَّة', mascot:'🌊', color:'var(--idgh1)', colorL:'var(--idgh1-l)',
    desc:'"Idgham" means MERGE. When ن meets ي ن م و, the sounds melt together AND hum through the nose (ghunnah)!',
    cards:[
      {word:'مَنْ يَقُولُ', translit:'man yaqūlu (may-yaqūlu)', tip:'The ن disappears into ي and you hum for 2 counts through your nose 👃'},
      {word:'مِن مَّاءٍ', translit:'mim mā\'in', tip:'ن melts into م — feel the buzzy hum as you say it!'}
    ]
  },
  {
    id:'idgh2', name:'Idgham −Ghunnah', arabic:'إِدْغَام بِلَا غُنَّة', mascot:'💧', color:'var(--idgh2)', colorL:'var(--idgh2-l)',
    desc:'Same merging trick, but with ل and ر — this time NO humming, just a smooth slide!',
    cards:[
      {word:'مِنْ رَبِّهِمْ', translit:'mir-rabbihim', tip:'ن slides straight into ر — no nose hum this time, just a smooth blend.'},
      {word:'مِن لَّدُنْهُ', translit:'mil-ladunhu', tip:'ن melts into ل — quick and smooth, like a slide at the park! 🛝'}
    ]
  },
  {
    id:'iqlab', name:'Iqlab', arabic:'إِقْلَاب', mascot:'🔄', color:'var(--iqlab)', colorL:'var(--iqlab-l)',
    desc:'"Iqlab" means SWAP! Whenever ن meets ب, it magically turns into a little م sound.',
    cards:[
      {word:'مِنْ بَعْدِ', translit:'mim ba\'di', tip:'ن flips into م before ب — listen for the little "m" sound + hum!'},
      {word:'سَمِيعٌۢ بَصِيرٌ', translit:'samī\'um baṣīr', tip:'Tanween + ب = swap to م with a light hum through the nose.'}
    ]
  },
  {
    id:'ikhfa', name:'Ikhfa', arabic:'إِخْفَاء', mascot:'🫧', color:'var(--ikhfa)', colorL:'var(--ikhfa-l)',
    desc:'"Ikhfa" means HIDE. The ن sound goes soft and hides — not fully said, not fully gone, just a gentle nasal buzz.',
    cards:[
      {word:'مِنْ شَرِّ', translit:'min sharri', tip:'Don\'t say a full ن — let it hide softly before ش, humming lightly.'},
      {word:'أَنتُمْ', translit:'antum', tip:'The ن almost disappears before ت — just a hidden buzz remains.'}
    ]
  },
  {
    id:'qalq', name:'Qalqalah', arabic:'قَلْقَلَة', mascot:'⚡', color:'var(--qalq)', colorL:'var(--qalq-l)',
    desc:'"Qalqalah" means BOUNCE! The letters ق ط ب ج د give a little echoing bounce when they have no vowel.',
    cards:[
      {word:'يَخْلُقُ', translit:'yakh-LU-qu', tip:'The ق at the end bounces like a tiny echo — QU-uh! ⚡'},
      {word:'أَحَدٌ', translit:'aḥad', tip:'The د at the stop gives a springy little bounce, like a bouncy ball! 🏀'}
    ]
  },
  {
    id:'ghun', name:'Ghunnah', arabic:'غُنَّة', mascot:'👃', color:'var(--ghun)', colorL:'var(--ghun-l)',
    desc:'"Ghunnah" is the nasal HUM. Whenever ن or م has a shaddah (ّ) on it, hum through your nose for 2 counts!',
    cards:[
      {word:'إِنَّ', translit:'inna', tip:'Feel the buzz in your nose on that doubled ن — hummmm! 👃'},
      {word:'ثُمَّ', translit:'thumma', tip:'Same hum, but on م this time — close your lips and feel it buzz.'}
    ]
  },
  {
    id:'madd', name:'Madd', arabic:'مَدّ', mascot:'🎈', color:'var(--madd)', colorL:'var(--madd-l)',
    desc:'"Madd" means STRETCH! When ا و or ي follow a matching vowel, stretch the sound like a balloon — 2 counts.',
    cards:[
      {word:'قَالَ', translit:'qāā-la', tip:'Stretch the "aa" sound for 2 counts, like pulling a balloon! 🎈'},
      {word:'يَقُولُ', translit:'yaqūū-lu', tip:'Stretch the "oo" sound nice and long — 2 whole counts.'}
    ]
  },
  {
    id:'laam', name:'Laam of Allah', arabic:'لَام لَفْظ الْجَلَالَة', mascot:'⚖️', color:'var(--laam)', colorL:'var(--laam-l)',
    desc:'The ل in Allah\'s name changes weight! After a fatha/damma it sounds HEAVY & full; after a kasra it stays LIGHT.',
    cards:[
      {word:'اللّٰهُ أَكْبَرُ', translit:'Allāhu Akbar', tip:'Before this ل the sound is fatha (a) — say it heavy & full, like a deep echo.'},
      {word:'بِسْمِ اللّٰهِ', translit:'bismillāh', tip:'Before this ل there\'s a kasra (i) — keep the ل light and thin.'}
    ]
  },
  {
    id:'meem', name:'Meem Sakinah', arabic:'مِيم سَاكِنَة', mascot:'👄', color:'var(--meem)', colorL:'var(--meem-l)',
    desc:'A resting م (no vowel) has its own rules! Before ب it hides softly; when it meets another م it merges with a hum.',
    cards:[
      {word:'تَرْمِيهِم بِحِجَارَةٍ', translit:'tarmīhim-bi-ḥijārah', tip:'Ikhfa Shafawi: the م hides softly with lips gently closed before ب.'},
      {word:'لَهُم مَّا', translit:'lahum-mā', tip:'Idgham Shafawi: two م sounds merge into one long humming م!'}
    ]
  }
];

const sectionsEl = document.getElementById('sections');
const filtersEl = document.getElementById('filters');
let flippedSet = new Set();

function updateStars(){
  document.getElementById('starCount').textContent = flippedSet.size;
}

// Build filter chips
const allChip = document.createElement('button');
allChip.className = 'chip active';
allChip.style.background = '#B9A9D9';
allChip.textContent = '✨ All';
allChip.dataset.filter = 'all';
filtersEl.appendChild(allChip);

topics.forEach(t=>{
  const chip = document.createElement('button');
  chip.className = 'chip';
  chip.style.background = t.color;
  chip.textContent = t.mascot + ' ' + t.name;
  chip.dataset.filter = t.id;
  filtersEl.appendChild(chip);
});

filtersEl.addEventListener('click', e=>{
  const btn = e.target.closest('.chip');
  if(!btn) return;
  [...filtersEl.children].forEach(c=>c.classList.remove('active'));
  btn.classList.add('active');
  const f = btn.dataset.filter;
  document.querySelectorAll('.section-block').forEach(sec=>{
    sec.style.display = (f==='all' || sec.dataset.id===f) ? '' : 'none';
  });
});

// Build sections
topics.forEach(t=>{
  const section = document.createElement('div');
  section.className = 'section-block';
  section.dataset.id = t.id;

  const head = document.createElement('div');
  head.className = 'section-head';
  head.style.background = t.color;
  head.innerHTML = `<span class="mascot">${t.mascot}</span> ${t.name} <span class="ar">${t.arabic}</span>`;
  section.appendChild(head);

  const descEl = document.createElement('div');
  descEl.className = 'section-desc';
  descEl.textContent = t.desc;
  section.appendChild(descEl);

  const row = document.createElement('div');
  row.className = 'cards-row';

  t.cards.forEach((c, idx)=>{
    const cardId = t.id + '-' + idx;
    const card = document.createElement('div');
    card.className = 'card';
    card.dataset.id = cardId;

    card.innerHTML = `
      <div class="card-inner">
        <div class="face front" style="background:linear-gradient(160deg, ${t.color}, ${t.color}CC);">
          <span class="badge">${t.name}</span>
          <div class="mascot-big">${t.mascot}</div>
          <div class="arabic-word">${c.word}</div>
          <div class="translit">${c.translit}</div>
          <div class="tap-hint">👆 tap to flip</div>
        </div>
        <div class="face back" style="border-color:${t.color};">
          <div class="back-title" style="color:${t.color};">${t.mascot} ${t.name} — how it works</div>
          <p><b>${c.translit}</b></p>
          <p>${t.desc}</p>
          <div class="tip" style="background:${t.colorL}; color:${t.color};">💡 ${c.tip}</div>
        </div>
      </div>
    `;

    card.addEventListener('click', ()=>{
      card.classList.toggle('flipped');
      if(!flippedSet.has(cardId)){
        flippedSet.add(cardId);
        updateStars();
      }
    });

    row.appendChild(card);
  });

  section.appendChild(row);
  sectionsEl.appendChild(section);
});
</script>
</body>
</html>
