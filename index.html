<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For You</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=Outfit:wght@300;400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg-deep: #14241a;
    --bg-mid: #1c3325;
    --rose: #e7a6a1;
    --rose-soft: #f0bdb8;
    --peach: #f0c79e;
    --cream: #faf3e8;
    --gold: #d4af7a;
    --leaf: #3f5c44;
  }

  *{ box-sizing: border-box; margin:0; padding:0; }

  html, body{
    height:100%;
    background: radial-gradient(ellipse at 50% 20%, var(--bg-mid), var(--bg-deep) 70%);
    overflow-x:hidden;
    font-family: 'Outfit', sans-serif;
  }

  body{
    min-height:100svh;
    display:flex;
    align-items:center;
    justify-content:center;
    position:relative;
    padding: 32px 20px;
  }

  /* ambient floating petals */
  .ambient{
    position:fixed;
    inset:0;
    pointer-events:none;
    overflow:hidden;
    z-index:0;
  }
  .mote{
    position:absolute;
    width:4px; height:4px;
    border-radius:50%;
    background: var(--gold);
    opacity:0.35;
    animation: drift 14s ease-in-out infinite;
  }
  @keyframes drift{
    0%   { transform: translateY(0) translateX(0); opacity:0; }
    10%  { opacity:0.4; }
    50%  { transform: translateY(-40vh) translateX(20px); }
    90%  { opacity:0.2; }
    100% { transform: translateY(-85vh) translateX(-10px); opacity:0; }
  }

  .stage{
    position:relative;
    z-index:1;
    width:100%;
    max-width: 420px;
    display:flex;
    flex-direction:column;
    align-items:center;
    text-align:center;
  }

  .eyebrow{
    color: var(--gold);
    letter-spacing: 0.32em;
    font-size: 11px;
    text-transform:uppercase;
    font-weight:400;
    opacity:0;
    animation: fadeIn 1.2s ease 0.3s forwards;
    margin-bottom: 28px;
  }

  @keyframes fadeIn{ to{ opacity: 0.75; } }

  /* ---------- FLOWER ---------- */
  .flower-wrap{
    position:relative;
    width: 260px;
    height: 260px;
    cursor:pointer;
    -webkit-tap-highlight-color: transparent;
  }

  .stem{
    position:absolute;
    bottom:-70px;
    left:50%;
    transform: translateX(-50%);
    width: 4px;
    height: 90px;
    background: linear-gradient(var(--leaf), transparent);
    border-radius: 4px;
    opacity:0;
    animation: stemGrow 1s ease 0.2s forwards;
    transform-origin: bottom center;
  }
  @keyframes stemGrow{
    from{ opacity:0; height:0; }
    to{ opacity:1; height:90px; }
  }

  .leaf{
    position:absolute;
    bottom:-40px;
    width: 34px;
    height: 16px;
    background: var(--leaf);
    border-radius: 0 100% 0 100%;
    opacity:0;
    animation: leafIn 0.8s ease 0.9s forwards;
  }
  .leaf.left{ left: calc(50% - 32px); transform: rotate(20deg); }
  .leaf.right{ left: calc(50% - 2px); transform: rotate(-20deg) scaleX(-1); }
  @keyframes leafIn{ to{ opacity:0.9; } }

  svg.bloom{
    position:absolute;
    inset:0;
    overflow: visible;
  }

  .petal{
    transform-origin: 130px 130px;
    transform: rotate(var(--rot)) scale(0.2);
    opacity:0;
    animation: petalOpen 1.1s cubic-bezier(.2,.8,.2,1) forwards;
    animation-delay: var(--delay);
    transition: filter 0.4s ease;
  }
  @keyframes petalOpen{
    0%   { transform: rotate(var(--rot)) scale(0.15); opacity:0; }
    60%  { opacity:1; }
    100% { transform: rotate(var(--rot)) scale(1); opacity:1; }
  }

  .center{
    transform-origin: 130px 130px;
    opacity:0;
    animation: centerIn 0.8s ease 1.6s forwards;
  }
  @keyframes centerIn{ to{ opacity:1; } }

  .flower-wrap:hover .bloom, .flower-wrap.tapped .bloom{
    filter: drop-shadow(0 0 18px rgba(231,166,161,0.35));
  }

  .pulse-ring{
    position:absolute;
    inset:-14px;
    border-radius:50%;
    border: 1px solid rgba(212,175,122,0.35);
    opacity:0;
    animation: ringPulse 2.4s ease-in-out infinite;
    animation-delay: 2.6s;
  }
  @keyframes ringPulse{
    0%   { transform: scale(0.92); opacity:0; }
    40%  { opacity:0.6; }
    80%  { transform: scale(1.08); opacity:0; }
    100% { opacity:0; }
  }

  .hint{
    margin-top: 78px;
    font-size: 13px;
    letter-spacing: 0.08em;
    color: var(--rose-soft);
    opacity:0;
    animation: fadeIn 1s ease 2.4s forwards;
    font-weight:300;
  }

  /* ---------- NOTE CARD ---------- */
  .note-overlay{
    position:fixed;
    inset:0;
    z-index: 5;
    display:flex;
    align-items:center;
    justify-content:center;
    padding: 28px;
    background: rgba(20,36,26,0.55);
    backdrop-filter: blur(6px);
    opacity:0;
    pointer-events:none;
    transition: opacity 0.5s ease;
  }
  .note-overlay.show{
    opacity:1;
    pointer-events:auto;
  }

  .note-card{
    width:100%;
    max-width: 380px;
    background: linear-gradient(180deg, var(--cream), #f3ead9);
    border-radius: 18px;
    padding: 44px 34px 36px;
    position:relative;
    box-shadow: 0 30px 60px -15px rgba(0,0,0,0.5);
    transform: translateY(24px) scale(0.96);
    opacity:0;
    transition: all 0.6s cubic-bezier(.2,.8,.2,1);
  }
  .note-overlay.show .note-card{
    transform: translateY(0) scale(1);
    opacity:1;
  }

  .note-mark{
    width: 30px;
    height: 30px;
    margin: 0 auto 18px;
    opacity: 0.8;
  }

  .note-text{
    font-family: 'Cormorant Garamond', serif;
    font-style: italic;
    font-size: 21px;
    line-height: 1.65;
    color: #2b3b2f;
  }

  .note-text p{ margin-bottom: 18px; }
  .note-text p:last-child{ margin-bottom:0; }

  .note-sign{
    margin-top: 24px;
    font-family: 'Outfit', sans-serif;
    font-size: 12px;
    letter-spacing: 0.1em;
    text-transform:uppercase;
    color: #8a7456;
  }

  .close-note{
    position:absolute;
    top:14px;
    right:16px;
    background:none;
    border:none;
    font-size: 20px;
    color: #8a7456;
    cursor:pointer;
    line-height:1;
    padding:6px;
  }

  @media (max-width: 380px){
    .flower-wrap{ width: 220px; height: 220px; }
    .note-card{ padding: 36px 24px 28px; }
    .note-text{ font-size: 19px; }
  }

  @media (prefers-reduced-motion: reduce){
    *{ animation-duration: 0.01ms !important; animation-iteration-count: 1 !important; transition-duration: 0.01ms !important; }
  }
</style>
</head>
<body>

<div class="ambient" id="ambient"></div>

<div class="stage">
  <div class="eyebrow">a small garden, for you</div>

  <div class="flower-wrap" id="flowerWrap" role="button" tabindex="0" aria-label="Open your flower">
    <div class="pulse-ring"></div>
    <div class="leaf left"></div>
    <div class="leaf right"></div>
    <div class="stem"></div>

    <svg class="bloom" viewBox="0 0 260 260" width="260" height="260">
      <!-- back layer petals (peach) -->
      <g class="petal" style="--rot:0deg; --delay:0.2s;">
        <ellipse cx="130" cy="78" rx="26" ry="48" fill="var(--peach)"/>
      </g>
      <g class="petal" style="--rot:72deg; --delay:0.3s;">
        <ellipse cx="130" cy="78" rx="26" ry="48" fill="var(--peach)"/>
      </g>
      <g class="petal" style="--rot:144deg; --delay:0.4s;">
        <ellipse cx="130" cy="78" rx="26" ry="48" fill="var(--peach)"/>
      </g>
      <g class="petal" style="--rot:216deg; --delay:0.5s;">
        <ellipse cx="130" cy="78" rx="26" ry="48" fill="var(--peach)"/>
      </g>
      <g class="petal" style="--rot:288deg; --delay:0.6s;">
        <ellipse cx="130" cy="78" rx="26" ry="48" fill="var(--peach)"/>
      </g>

      <!-- front layer petals (rose) offset -->
      <g class="petal" style="--rot:36deg; --delay:0.75s;">
        <ellipse cx="130" cy="86" rx="22" ry="40" fill="var(--rose)"/>
      </g>
      <g class="petal" style="--rot:108deg; --delay:0.85s;">
        <ellipse cx="130" cy="86" rx="22" ry="40" fill="var(--rose)"/>
      </g>
      <g class="petal" style="--rot:180deg; --delay:0.95s;">
        <ellipse cx="130" cy="86" rx="22" ry="40" fill="var(--rose)"/>
      </g>
      <g class="petal" style="--rot:252deg; --delay:1.05s;">
        <ellipse cx="130" cy="86" rx="22" ry="40" fill="var(--rose)"/>
      </g>
      <g class="petal" style="--rot:324deg; --delay:1.15s;">
        <ellipse cx="130" cy="86" rx="22" ry="40" fill="var(--rose)"/>
      </g>

      <!-- center -->
      <g class="center">
        <circle cx="130" cy="130" r="20" fill="var(--gold)"/>
        <circle cx="130" cy="130" r="20" fill="none" stroke="#b9905a" stroke-width="1" opacity="0.6"/>
      </g>
    </svg>
  </div>

  <div class="hint">tap the flower</div>
</div>

<div class="note-overlay" id="noteOverlay">
  <div class="note-card" id="noteCard">
    <button class="close-note" id="closeNote" aria-label="Close">✕</button>
    <svg class="note-mark" viewBox="0 0 24 24" fill="none">
      <path d="M12 21s-7.5-4.6-10-9.3C0.3 7.8 2.4 4 6.2 4c2.1 0 3.7 1.2 5.8 3.5C14.1 5.2 15.7 4 17.8 4c3.8 0 5.9 3.8 4.2 7.7C19.5 16.4 12 21 12 21z" fill="#d4af7a" opacity="0.85"/>
    </svg>
    <div class="note-text">
      <p>If today had a color, it would be the one I picked for you.</p>
      <p>Some thoughts don't need a reason &mdash; they just arrive, quiet and certain, like this one did. You, on an ordinary afternoon, for no occasion at all.</p>
      <p>Here's a small garden, grown just for you. No reason needed &mdash; just you, today, on my mind.</p>
    </div>
    <div class="note-sign">thinking of you</div>
  </div>
</div>

<script>
  // ambient floating motes
  const ambient = document.getElementById('ambient');
  const moteCount = 14;
  for(let i=0; i<moteCount; i++){
    const m = document.createElement('div');
    m.className = 'mote';
    m.style.left = Math.random()*100 + 'vw';
    m.style.bottom = (Math.random()*20) + 'vh';
    m.style.animationDelay = (Math.random()*14) + 's';
    m.style.animationDuration = (10 + Math.random()*8) + 's';
    ambient.appendChild(m);
  }

  const flowerWrap = document.getElementById('flowerWrap');
  const overlay = document.getElementById('noteOverlay');
  const closeBtn = document.getElementById('closeNote');

  function openNote(){
    flowerWrap.classList.add('tapped');
    overlay.classList.add('show');
  }
  function closeNote(){
    overlay.classList.remove('show');
  }

  flowerWrap.addEventListener('click', openNote);
  flowerWrap.addEventListener('keydown', (e)=>{
    if(e.key === 'Enter' || e.key === ' '){ e.preventDefault(); openNote(); }
  });
  closeBtn.addEventListener('click', closeNote);
  overlay.addEventListener('click', (e)=>{
    if(e.target === overlay) closeNote();
  });
</script>

</body>
</html>
