# my-web-page

<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Netflix-style Home — Demo</title>
  <style>
    :root{
      --bg:#0b0b0b;
      --card:#141414;
      --muted:#b3b3b3;
      --accent:#e50914;
      --glass: rgba(255,255,255,0.06);
      --smooth: 0.25s cubic-bezier(.2,.8,.2,1);
      --max-width:1200px;
      font-family: Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0; background: linear-gradient(180deg,#071018 0%, #0b0b0b 40%); color:#fff; -webkit-font-smoothing:antialiased; -moz-osx-font-smoothing:grayscale;
    }

    /* Header */
    .site-header{position:fixed;top:0;left:0;right:0;height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 24px;z-index:40;background:linear-gradient(180deg, rgba(11,11,11,0.9), rgba(11,11,11,0.6));backdrop-filter: blur(6px);}
    .branding{display:flex;gap:20px;align-items:center}
    .logo{font-weight:800;letter-spacing:2px;color:var(--accent);font-size:22px}
    .nav{display:flex;gap:14px;color:var(--muted);font-size:14px}
    .nav a{color:var(--muted);text-decoration:none}

    .actions{display:flex;gap:12px;align-items:center}
    .profile{width:34px;height:34px;border-radius:4px;background:linear-gradient(180deg,#2b2b2b,#111);display:flex;align-items:center;justify-content:center;color:var(--muted);font-weight:600}
    .search{background:transparent;border:1px solid rgba(255,255,255,0.06);padding:8px 10px;border-radius:4px;color:var(--muted)}

    /* Hero */
    .hero{height:68vh;max-height:680px;position:relative;margin-top:64px;overflow:hidden}
    .hero-bg{position:absolute;inset:0;background-image:linear-gradient(90deg, rgba(11,11,11,0.75), rgba(11,11,11,0.3)), url('https://picsum.photos/seed/hero/1600/900');background-size:cover;background-position:center;filter:contrast(1.05) saturate(1.05);}
    .hero-content{position:relative;z-index:2;max-width:var(--max-width);margin:0 auto;padding:80px 24px;display:flex;flex-direction:column;justify-content:flex-end;height:100%}
    .kicker{color:var(--accent);font-weight:700;letter-spacing:1.2px}
    .title{font-size:48px;margin:8px 0 6px}
    .desc{max-width:720px;color:#e6e6e6;opacity:0.9}
    .hero-cta{margin-top:18px;display:flex;gap:12px}
    .btn{padding:12px 18px;border-radius:6px;font-weight:700;border:none;cursor:pointer;transition:var(--smooth)}
    .btn.play{background:#fff;color:#000}
    .btn.info{background:transparent;border:1px solid rgba(255,255,255,0.18);color:#fff}

    /* Rows */
    .container{max-width:var(--max-width);margin:24px auto;padding:0 20px}
    .row{margin:18px 0}
    .row h3{margin:0 0 10px;font-size:18px}
    .slider{position:relative}
    .slider-track{display:flex;gap:10px;overflow-x:auto;padding:8px 4px;scroll-behavior:smooth}
    .slider-track::-webkit-scrollbar{height:10px}
    .slider-track::-webkit-scrollbar-thumb{background:rgba(255,255,255,0.08);border-radius:10px}
    .card{min-width:200px;height:114px;background:var(--card);border-radius:6px;overflow:hidden;flex:0 0 auto;position:relative;cursor:pointer;transition:transform .18s ease,box-shadow .18s ease}
    .card img{width:100%;height:100%;object-fit:cover;display:block}
    .card:hover{transform:translateY(-8px);box-shadow:0 12px 30px rgba(0,0,0,0.6)}
    .card .meta{position:absolute;left:8px;bottom:8px;right:8px;color:#fff;font-size:13px;text-shadow:0 2px 6px rgba(0,0,0,0.6)}

    .arrow{position:absolute;top:50%;transform:translateY(-50%);width:44px;height:44px;border-radius:50%;display:grid;place-items:center;background:rgba(11,11,11,0.6);border:1px solid rgba(255,255,255,0.04);cursor:pointer}
    .arrow.left{left:-6px}
    .arrow.right{right:-6px}

    /* Responsive */
    @media (max-width:900px){
      .title{font-size:34px}
      .card{min-width:140px;height:88px}
    }

    /* Modal */
    .modal{position:fixed;inset:0;background:rgba(0,0,0,0.8);display:none;align-items:center;justify-content:center;padding:24px;z-index:60}
    .modal.open{display:flex}
    .modal .inner{width:100%;max-width:980px;background:#000;border-radius:8px;overflow:hidden}
    .close{position:absolute;right:18px;top:14px;background:transparent;border:none;color:#fff;font-size:18px}

    footer{color:var(--muted);padding:36px 24px;text-align:center}
  </style>
</head>
<body>
  <header class="site-header">
    <div class="branding">
      <div class="logo">PLAYFLIX</div>
      <nav class="nav" aria-label="main">
        <a href="#">Home</a>
        <a href="#">TV Shows</a>
        <a href="#">Movies</a>
        <a href="#">Recently Added</a>
      </nav>
    </div>
    <div class="actions">
      <input class="search" placeholder="Search" aria-label="Search" />
      <div class="profile" title="Account">MG</div>
    </div>
  </header>

  <main>
    <section class="hero" aria-label="Featured">
      <div class="hero-bg" role="img" aria-hidden="true"></div>
      <div class="hero-content">
        <div class="kicker">NEW EPISODE</div>
        <h1 class="title">The Drift — Season 2</h1>
        <p class="desc">A high-octane thriller about hackers and a shadow-market heist. Fast cuts, darker stakes and new allies — streaming now.</p>
        <div class="hero-cta">
          <button class="btn play" id="playBtn">▶ Play</button>
          <button class="btn info" id="moreBtn">ℹ More Info</button>
        </div>
      </div>
    </section>

    <section class="container">
      <!-- Reusable row -->
      <div class="row">
        <h3>Trending Now</h3>
        <div class="slider" data-row="1">
          <button class="arrow left" aria-label="scroll left">❮</button>
          <div class="slider-track" id="row-1">
            <!-- cards generated by JS -->
          </div>
          <button class="arrow right" aria-label="scroll right">❯</button>
        </div>
      </div>

      <div class="row">
        <h3>Top Picks for You</h3>
        <div class="slider" data-row="2">
          <button class="arrow left">❮</button>
          <div class="slider-track" id="row-2"></div>
          <button class="arrow right">❯</button>
        </div>
      </div>

      <div class="row">
        <h3>Continue Watching</h3>
        <div class="slider" data-row="3">
          <button class="arrow left">❮</button>
          <div class="slider-track" id="row-3"></div>
          <button class="arrow right">❯</button>
        </div>
      </div>
    </section>

    <div class="modal" id="modal">
      <div class="inner">
        <button class="close" id="closeModal">✕</button>
        <div style="position:relative;padding-top:56.25%">
          <iframe id="player" src="" style="position:absolute;inset:0;border:0;width:100%;height:100%" title="Trailer" allowfullscreen></iframe>
        </div>
      </div>
    </div>

  </main>

  <footer>
    Demo Netflix-style page • Images from picsum.photos • This is a layout demo only.
  </footer>

  <script>
    // Small dataset for demo. In a real app you'd fetch from an API.
    const sample = Array.from({length:16}).map((_,i)=>({
      id:i+1,
      title:`Movie ${i+1}`,
      year:2020 + (i%5),
      img:`https://picsum.photos/seed/movie${i+1}/600/360`
    }));

    function makeCard(item){
      const div = document.createElement('div');
      div.className='card';
      div.tabIndex=0;
      div.innerHTML = `\n        <img src="${item.img}" alt="${item.title}" loading="lazy">\n        <div class="meta">${item.title} • ${item.year}</div>\n      `;
      div.addEventListener('click',()=>openModal(item));
      div.addEventListener('keypress',(e)=>{ if(e.key==='Enter') openModal(item) });
      return div;
    }

    // Populate rows
    document.querySelectorAll('.slider-track').forEach((track, idx)=>{
      const slice = sample.slice(idx*6, idx*6 + 8);
      slice.forEach(it=> track.appendChild(makeCard(it)));
    });

    // Arrow scroll buttons
    document.querySelectorAll('.slider').forEach(slider=>{
      const left = slider.querySelector('.arrow.left');
      const right = slider.querySelector('.arrow.right');
      const track = slider.querySelector('.slider-track');
      left.addEventListener('click', ()=> track.scrollBy({left:-520,behavior:'smooth'}));
      right.addEventListener('click', ()=> track.scrollBy({left:520,behavior:'smooth'}));
    });

    // Modal (simple) - opens with a mock youtube trailer url
    const modal = document.getElementById('modal');
    const player = document.getElementById('player');
    const close = document.getElementById('closeModal');
    function openModal(item){
      // using a placeholder vimeo youtube embed to simulate trailer
      player.src = 'https://www.youtube.com/embed/dQw4w9WgXcQ?autoplay=1&rel=0';
      modal.classList.add('open');
    }
    close.addEventListener('click', ()=>{ player.src=''; modal.classList.remove('open') });
    modal.addEventListener('click',(e)=>{ if(e.target===modal){ player.src=''; modal.classList.remove('open')}});

    // Play button scrolls to first row
    document.getElementById('playBtn').addEventListener('click',()=>{
      document.getElementById('row-1').firstElementChild?.click();
    });

    // Keyboard navigation (left right for focused track)
    document.addEventListener('keydown',(e)=>{
      if(e.key==='ArrowLeft' || e.key==='ArrowRight'){
        const el = document.activeElement;
        if(el && el.classList && el.classList.contains('card')){
          const track = el.closest('.slider-track');
          const step = el.clientWidth + 10;
          track.scrollBy({left: e.key==='ArrowRight' ? step : -step, behavior:'smooth'});
        }
      }
      if(e.key==='Escape'){
        player.src=''; modal.classList.remove('open');
      }
    });

    // Small UX: lazy load low quality placeholders (progressive enhancement)
    // (Already using loading="lazy" on images.)
  </script>
</body>
</html>
