<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aditya Singh Playlist</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,300;9..144,500;9..144,600&family=Work+Sans:wght@300;400;500&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0F1220;
    --bg-alt: #161A2C;
    --bg-card: #1B2036;
    --text: #EDEAE0;
    --text-dim: #8B8FA3;
    --accent: #E8A33D;
    --accent2: #C1443C;
    --line: #2A2F45;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    background:var(--bg);
    color:var(--text);
    font-family:'Work Sans',sans-serif;
    font-weight:300;
    overflow-x:hidden;
  }
  html{ background:var(--bg); }

  .bg-video{
    position:fixed; inset:0; width:100%; height:100%;
    object-fit:cover; z-index:-2; filter:brightness(.55) saturate(1.1);
  }
  .bg-overlay{
    position:fixed; inset:0; z-index:-1;
    background:linear-gradient(180deg, rgba(15,18,32,.55) 0%, rgba(15,18,32,.75) 55%, var(--bg) 100%);
  }
  ::selection{background:var(--accent); color:var(--bg);}

  a{color:inherit;text-decoration:none;}

  .noise{
    position:fixed; inset:0; pointer-events:none; z-index:1; opacity:.035; mix-blend-mode:overlay;
    background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='120' height='120'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='2' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  }

  header{
    position:fixed; top:0; left:0; right:0; z-index:50;
    display:flex; align-items:center; justify-content:space-between;
    padding:22px 5vw;
    background:linear-gradient(to bottom, rgba(15,18,32,.9), transparent);
  }
  .wordmark{
    font-family:'Fraunces', serif; font-size:1.15rem; font-weight:500; letter-spacing:.02em;
  }
  .wordmark span{color:var(--accent);}
  nav{display:flex; gap:2.2rem; font-size:.78rem; letter-spacing:.12em; text-transform:uppercase; color:var(--text-dim);}
  nav a:hover{color:var(--accent);}
  @media (max-width:720px){ nav{display:none;} }

  .hero{
    min-height:100svh;
    display:grid;
    grid-template-columns: 1.1fr 1fr;
    align-items:center;
    gap:2rem;
    padding:0 5vw;
    position:relative;
  }
  @media (max-width:900px){
    .hero{grid-template-columns:1fr; padding-top:120px; padding-bottom:60px; min-height:auto;}
  }

  .hero-copy .eyebrow{
    font-family:'IBM Plex Mono', monospace; font-size:.72rem; letter-spacing:.18em; color:var(--accent); text-transform:uppercase;
    display:flex; align-items:center; gap:.6rem; margin-bottom:1.4rem;
  }
  .eyebrow::before{
    content:''; width:7px; height:7px; border-radius:50%; background:var(--accent2);
    box-shadow:0 0 0 0 rgba(193,68,60,.6); animation:pulse 2.2s infinite;
  }
  @keyframes pulse{
    0%{box-shadow:0 0 0 0 rgba(193,68,60,.55);}
    70%{box-shadow:0 0 0 8px rgba(193,68,60,0);}
    100%{box-shadow:0 0 0 0 rgba(193,68,60,0);}
  }
  .hero-copy h1{
    font-family:'Fraunces', serif;
    font-weight:500;
    font-size:clamp(2.6rem, 6vw, 4.6rem);
    line-height:1.02;
    letter-spacing:-.01em;
  }
  .hero-copy h1 em{
    font-style:italic; font-weight:300; color:var(--accent);
  }
  .hero-copy p{
    margin-top:1.5rem; max-width:38ch; color:var(--text-dim); font-size:1.02rem; line-height:1.65;
  }
  .hero-actions{display:flex; gap:1rem; margin-top:2.4rem; align-items:center; flex-wrap:wrap;}
  .btn{
    font-family:'IBM Plex Mono', monospace; font-size:.75rem; letter-spacing:.1em; text-transform:uppercase;
    padding:.95rem 1.6rem; border-radius:999px; cursor:pointer; border:1px solid var(--line);
    background:transparent; color:var(--text); transition:all .25s ease;
  }
  .btn.primary{background:var(--accent); color:var(--bg); border-color:var(--accent); font-weight:500;}
  .btn.primary:hover{background:#f4b559;}
  .btn:not(.primary):hover{border-color:var(--accent); color:var(--accent);}

  .platter-wrap{
    position:relative; display:flex; align-items:center; justify-content:center; min-height:420px;
  }
  .platter{
    width:min(360px, 78vw); aspect-ratio:1/1; border-radius:50%;
    background:
      repeating-radial-gradient(circle at center, #111427 0 2px, #171b30 2px 4px);
    box-shadow: 0 40px 80px -20px rgba(0,0,0,.7), inset 0 0 0 1px rgba(255,255,255,.03);
    position:relative;
    animation: spin 9s linear infinite;
    animation-play-state: paused;
  }
  .platter.spinning{animation-play-state: running;}
  .platter::before{
    content:''; position:absolute; inset:38%; border-radius:50%;
    background: radial-gradient(circle at 35% 30%, #f2ba63, var(--accent) 55%, #a86e1e 100%);
    box-shadow: inset 0 0 0 1px rgba(0,0,0,.3);
  }
  .platter::after{
    content:''; position:absolute; inset:47.5%; border-radius:50%; background:var(--bg);
  }
  @keyframes spin{ to{ transform:rotate(360deg); } }
  .platter-label{
    position:absolute; z-index:2; font-family:'IBM Plex Mono', monospace; font-size:.6rem;
    color:var(--bg); top:50%; left:50%; width:80px; text-align:center; letter-spacing:.05em;
    transform:translate(-50%,-50%) rotate(0deg);
    animation: spin 9s linear infinite; animation-play-state: paused;
  }
  .platter.spinning + .platter-label, .platter-wrap.spinning .platter-label{animation-play-state:running;}

  .tonearm{
    position:absolute; top:6%; right:8%; width:120px; height:120px; z-index:3;
    transform-origin: 90% 10%; transform:rotate(-18deg); transition: transform .5s cubic-bezier(.4,0,.2,1);
  }
  .tonearm.active{ transform:rotate(4deg); }
  .tonearm svg{width:100%; height:100%; overflow:visible;}

  .marquee{
    border-top:1px solid var(--line); border-bottom:1px solid var(--line);
    padding:1rem 0; overflow:hidden; white-space:nowrap; background:var(--bg-alt);
  }
  .marquee div{
    display:inline-block; animation: scroll 26s linear infinite;
    font-family:'Fraunces', serif; font-style:italic; font-size:1.3rem; color:var(--text-dim);
  }
  .marquee span{margin:0 2.2rem; color:var(--accent); font-style:normal; font-family:'IBM Plex Mono',monospace; font-size:.9rem;}
  @keyframes scroll{ from{transform:translateX(0);} to{transform:translateX(-50%);} }

  section{padding:7rem 5vw;}
  .section-head{
    display:flex; justify-content:space-between; align-items:flex-end; margin-bottom:3rem; gap:2rem; flex-wrap:wrap;
  }
  .section-head h2{
    font-family:'Fraunces', serif; font-weight:500; font-size:clamp(1.8rem,3.4vw,2.6rem);
  }
  .section-head p{color:var(--text-dim); max-width:36ch; font-size:.92rem; line-height:1.6;}

  .player{
    background:var(--bg-card); border:1px solid var(--line); border-radius:20px; padding:1.4rem;
  }
  .track{
    display:grid; grid-template-columns: 34px 1fr auto 44px; align-items:center; gap:1.1rem;
    padding:1rem .8rem; border-radius:12px; cursor:pointer; transition:background .2s ease;
    border-bottom:1px solid var(--line);
  }
  .track:last-child{border-bottom:none;}
  .track:hover{background:rgba(232,163,61,.06);}
  .track.playing{background:rgba(232,163,61,.1);}
  .t-index{font-family:'IBM Plex Mono', monospace; color:var(--text-dim); font-size:.85rem;}
  .track.playing .t-index{color:var(--accent);}
  .t-info .t-title{font-size:1rem; font-weight:400;}
  .t-info .t-sub{font-size:.78rem; color:var(--text-dim); font-family:'IBM Plex Mono', monospace; margin-top:.2rem;}
  .t-time{font-family:'IBM Plex Mono', monospace; font-size:.78rem; color:var(--text-dim);}
  .t-wave{width:44px; height:26px; display:flex; align-items:flex-end; gap:2px;}
  .t-wave i{
    display:block; width:3px; background:var(--text-dim); border-radius:2px; height:20%;
  }
  .track.playing .t-wave i{background:var(--accent); animation: bar 1s ease-in-out infinite;}
  .t-wave i:nth-child(1){animation-delay:.0s;}
  .t-wave i:nth-child(2){animation-delay:.15s;}
  .t-wave i:nth-child(3){animation-delay:.3s;}
  .t-wave i:nth-child(4){animation-delay:.45s;}
  .t-wave i:nth-child(5){animation-delay:.6s;}
  @keyframes bar{
    0%,100%{height:20%;} 50%{height:90%;}
  }

  .now-playing{
    display:flex; align-items:center; gap:1rem; padding:1rem 1.4rem; margin-top:1rem;
    border-top:1px solid var(--line); flex-wrap:wrap;
  }
  .np-title{font-family:'Fraunces',serif; font-style:italic; font-size:1rem; flex:1; min-width:160px;}
  .np-progress{flex:2; min-width:180px; height:3px; background:var(--line); border-radius:2px; position:relative; overflow:hidden;}
  .np-progress i{position:absolute; left:0; top:0; bottom:0; width:0%; background:var(--accent); transition:width .2s linear;}
  .np-btn{
    width:38px; height:38px; border-radius:50%; border:1px solid var(--line); background:transparent; color:var(--text);
    cursor:pointer; display:flex; align-items:center; justify-content:center; transition:all .2s ease;
  }
  .np-btn:hover{border-color:var(--accent); color:var(--accent);}

  .roster{
    display:grid; grid-template-columns:repeat(auto-fit, minmax(230px,1fr)); gap:1.6px; background:var(--line);
    border:1px solid var(--line); border-radius:16px; overflow:hidden;
  }
  .artist{
    background:var(--bg-card); padding:2.4rem 1.8rem; position:relative; transition:background .3s ease;
  }
  .artist:hover{background:#20263f;}
  .artist .a-num{font-family:'IBM Plex Mono',monospace; font-size:.72rem; color:var(--accent);}
  .artist h3{font-family:'Fraunces',serif; font-size:1.5rem; font-weight:500; margin:.8rem 0 .4rem;}
  .artist p{color:var(--text-dim); font-size:.85rem; line-height:1.5;}

  .cta{
    text-align:center; padding:8rem 5vw; background:radial-gradient(ellipse at center, var(--bg-alt), var(--bg));
  }
  .cta h2{
    font-family:'Fraunces',serif; font-weight:500; font-size:clamp(2rem,5vw,3.4rem); max-width:16ch; margin:0 auto 2rem;
  }
  .cta h2 em{color:var(--accent); font-style:italic;}

  footer{
    border-top:1px solid var(--line); padding:2.4rem 5vw; display:flex; justify-content:space-between;
    color:var(--text-dim); font-size:.78rem; font-family:'IBM Plex Mono',monospace; flex-wrap:wrap; gap:1rem;
  }

  @media (prefers-reduced-motion: reduce){
    .platter, .platter-label, .marquee div, .eyebrow::before, .track.playing .t-wave i{animation:none !important;}
  }

  :focus-visible{outline:2px solid var(--accent); outline-offset:3px;}
</style>
</head>
<body>

<video class="bg-video" autoplay muted loop playsinline preload="auto">
  <source src="Bg.mobile.webm" type="video/webm">
</video>
<div class="bg-overlay"></div>

<div class="noise"></div>

<header>
  <div class="wordmark">ADITYA <span>SINGH</span></div>
  <nav>
    <a href="#tracks">Tracklist</a>
    <a href="#roster">Roster</a>
    <a href="#releases">Releases</a>
    <a href="#contact">Contact</a>
  </nav>
  <a href="#tracks" class="btn primary" style="padding:.6rem 1.2rem;">Listen</a>
</header>

<section class="hero">
  <div class="hero-copy">
    <div class="eyebrow">Now Playing — Aditya's Mix</div>
    <h1>The <em>playlist</em><br>on repeat.</h1>
    <p>A running collection of tracks I keep coming back to — good for late nights, long drives, and everything in between.</p>
    <div class="hero-actions">
      <button class="btn primary" id="hero-play">▶ Play the playlist</button>
      <a href="#tracks" class="btn">See the tracklist</a>
    </div>
  </div>
  <div class="platter-wrap" id="platter-wrap">
    <div class="tonearm" id="tonearm">
      <svg viewBox="0 0 120 120"><line x1="108" y1="12" x2="20" y2="70" stroke="#8B8FA3" stroke-width="4" stroke-linecap="round"/><circle cx="108" cy="12" r="8" fill="#2A2F45" stroke="#8B8FA3" stroke-width="2"/><circle cx="20" cy="70" r="4" fill="#E8A33D"/></svg>
    </div>
    <div class="platter" id="platter"></div>
    <div class="platter-label" id="platter-label">A. SINGH<br>MIX 01</div>
  </div>
</section>

<div class="marquee">
  <div>Aditya Singh Playlist <span>01</span> Corridor Light <span>02</span> Amber Static <span>03</span> Payphone Blue <span>04</span> Lowlight <span>05</span> Exit 12 <span>—</span> Aditya Singh Playlist <span>01</span> Corridor Light <span>02</span> Amber Static <span>03</span> Payphone Blue <span>04</span> Lowlight <span>05</span> Exit 12 <span>—</span></div>
</div>

<section id="tracks">
  <div class="section-head">
    <h2>The Playlist</h2>
    <p>Five tracks on repeat right now. Tap any track to play — this is a demo player with generated tones, not streamed audio.</p>
  </div>

  <div class="player">
    <div class="track playing" data-title="Corridor Light" data-sub="Aditya Singh — 3:42" data-freq="220">
      <span class="t-index">01</span>
      <div class="t-info"><div class="t-title">Corridor Light</div><div class="t-sub">Aditya Singh</div></div>
      <span class="t-time">3:42</span>
      <div class="t-wave"><i></i><i></i><i></i><i></i><i></i></div>
    </div>
    <div class="track" data-title="Amber Static" data-sub="Aditya Singh — 4:05" data-freq="196">
      <span class="t-index">02</span>
      <div class="t-info"><div class="t-title">Amber Static</div><div class="t-sub">Aditya Singh</div></div>
      <span class="t-time">4:05</span>
      <div class="t-wave"><i></i><i></i><i></i><i></i><i></i></div>
    </div>
    <div class="track" data-title="Payphone Blue" data-sub="feat. Marisol Vance — 3:18" data-freq="261">
      <span class="t-index">03</span>
      <div class="t-info"><div class="t-title">Payphone Blue</div><div class="t-sub">feat. Marisol Vance</div></div>
      <span class="t-time">3:18</span>
      <div class="t-wave"><i></i><i></i><i></i><i></i><i></i></div>
    </div>
    <div class="track" data-title="Lowlight (Reprise)" data-sub="Aditya Singh — 2:51" data-freq="174">
      <span class="t-index">04</span>
      <div class="t-info"><div class="t-title">Lowlight (Reprise)</div><div class="t-sub">Aditya Singh</div></div>
      <span class="t-time">2:51</span>
      <div class="t-wave"><i></i><i></i><i></i><i></i><i></i></div>
    </div>
    <div class="track" data-title="Exit 12" data-sub="Aditya Singh — 4:37" data-freq="147">
      <span class="t-index">05</span>
      <div class="t-info"><div class="t-title">Exit 12</div><div class="t-sub">Aditya Singh</div></div>
      <span class="t-time">4:37</span>
      <div class="t-wave"><i></i><i></i><i></i><i></i><i></i></div>
    </div>

    <div class="now-playing">
      <button class="np-btn" id="np-toggle" aria-label="Play or pause">▶</button>
      <div class="np-title" id="np-title">Corridor Light</div>
      <div class="np-progress"><i id="np-fill"></i></div>
      <span class="t-time" id="np-time">0:00</span>
    </div>
  </div>
</section>

<section id="roster">
  <div class="section-head">
    <h2>Featured Artists</h2>
    <p>The artists behind the tracks on this playlist.</p>
  </div>
  <div class="roster">
    <div class="artist"><div class="a-num">01</div><h3>Aditya Singh</h3><p>Curator of this playlist — hazy synths, tape hiss, tracks for empty highways.</p></div>
    <div class="artist"><div class="a-num">02</div><h3>Marisol Vance</h3><p>Vocalist and songwriter; brings the smoke-and-velvet feature verses across the catalog.</p></div>
    <div class="artist"><div class="a-num">03</div><h3>Corvid Low</h3><p>Production duo specializing in dub-inflected low end and long, patient builds.</p></div>
    <div class="artist"><div class="a-num">04</div><h3>Static Bloom</h3><p>Field-recording collagist turning parking garages and rainstorms into rhythm.</p></div>
  </div>
</section>

<section id="releases" class="cta">
  <h2>New tracks get added <em>often</em>. Check back for updates.</h2>
  <div class="hero-actions" style="justify-content:center;">
    <a href="#tracks" class="btn primary">Play the playlist</a>
  </div>
</section>

<footer id="contact">
  <span>© 2026 Aditya Singh Playlist</span>
  <span>Made for late nights and long drives</span>
</footer>

<script>
  const tracks = Array.from(document.querySelectorAll('.track'));
  const platter = document.getElementById('platter');
  const platterWrap = document.getElementById('platter-wrap');
  const tonearm = document.getElementById('tonearm');
  const npToggle = document.getElementById('np-toggle');
  const npTitle = document.getElementById('np-title');
  const npFill = document.getElementById('np-fill');
  const npTime = document.getElementById('np-time');
  const heroPlay = document.getElementById('hero-play');

  let audioCtx = null;
  let osc = null;
  let gain = null;
  let playing = false;
  let progressTimer = null;
  let elapsed = 0;
  const DURATION = 20;

  function ensureAudio(){
    if(!audioCtx){
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }
  }

  function stopTone(){
    if(osc){
      try{ osc.stop(); }catch(e){}
      osc.disconnect();
      osc = null;
    }
  }

  function startTone(freq){
    ensureAudio();
    stopTone();
    osc = audioCtx.createOscillator();
    gain = audioCtx.createGain();
    osc.type = 'sine';
    osc.frequency.value = freq;
    gain.gain.value = 0.0001;
    osc.connect(gain).connect(audioCtx.destination);
    osc.start();
    gain.gain.linearRampToValueAtTime(0.045, audioCtx.currentTime + 0.4);
  }

  function fadeOutTone(){
    if(gain && audioCtx){
      gain.gain.linearRampToValueAtTime(0.0001, audioCtx.currentTime + 0.3);
      setTimeout(stopTone, 320);
    }
  }

  function setPlayingTrack(track){
    tracks.forEach(t => t.classList.remove('playing'));
    track.classList.add('playing');
    npTitle.textContent = track.dataset.title;
  }

  function formatTime(sec){
    const m = Math.floor(sec/60);
    const s = Math.floor(sec%60).toString().padStart(2,'0');
    return `${m}:${s}`;
  }

  function tickProgress(){
    elapsed += 0.2;
    if(elapsed >= DURATION){
      elapsed = 0;
    }
    npFill.style.width = (elapsed/DURATION*100) + '%';
    npTime.textContent = formatTime(elapsed);
  }

  function play(track){
    playing = true;
    platter.classList.add('spinning');
    platterWrap.classList.add('spinning');
    tonearm.classList.add('active');
    npToggle.textContent = '❚❚';
    heroPlay.textContent = '❚❚ Now playing';
    setPlayingTrack(track);
    startTone(parseFloat(track.dataset.freq));
    clearInterval(progressTimer);
    progressTimer = setInterval(tickProgress, 200);
  }

  function pause(){
    playing = false;
    platter.classList.remove('spinning');
    platterWrap.classList.remove('spinning');
    tonearm.classList.remove('active');
    npToggle.textContent = '▶';
    heroPlay.textContent = '▶ Play the latest side';
    fadeOutTone();
    clearInterval(progressTimer);
  }

  tracks.forEach(track => {
    track.addEventListener('click', () => {
      const isCurrent = track.classList.contains('playing');
      if(isCurrent && playing){
        pause();
      } else {
        elapsed = 0;
        play(track);
      }
    });
  });

  npToggle.addEventListener('click', () => {
    const current = document.querySelector('.track.playing');
    if(playing){ pause(); }
    else if(current){ play(current); }
  });

  heroPlay.addEventListener('click', () => {
    const current = document.querySelector('.track.playing') || tracks[0];
    if(playing){ pause(); } else { play(current); }
  });
</script>

</body>
</html>
