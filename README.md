<div id="dbz-premium-banner">
<style>
#dbz-premium-banner {
  --navy:#0F172A;
  --blue:#2563EB;
  --green:#10B981;
  --gold:#F59E0B;
  font-family:Inter,Arial,sans-serif;
  position:relative;
  z-index:999999;
}
#dbz-premium-banner * {box-sizing:border-box}

#dbz-premium-banner .dbz-float {
  position:fixed;
  top:12px;
  left:50%;
  transform:translateX(-50%);
  width:calc(100% - 24px);
  max-width:850px;
  min-height:66px;
  display:flex;
  align-items:center;
  gap:12px;
  padding:10px 13px;
  color:#fff;
  background:rgba(15,23,42,.94);
  border:1px solid rgba(255,255,255,.13);
  border-radius:17px;
  box-shadow:0 12px 38px rgba(0,0,0,.3);
  backdrop-filter:blur(18px);
  transition:.3s ease;
  animation:dbzEntrance .7s ease both;
}
@keyframes dbzEntrance {
  from {opacity:0;transform:translate(-50%,-25px)}
  to {opacity:1;transform:translate(-50%,0)}
}
#dbz-premium-banner .dbz-brand {
  width:43px;height:43px;flex-shrink:0;
  border-radius:13px;
  display:grid;place-items:center;
  font-size:19px;font-weight:900;
  background:linear-gradient(135deg,#2563EB,#10B981);
  box-shadow:0 0 18px #2563eb55;
}
#dbz-premium-banner .dbz-info {
  flex:1;min-width:0;
}
#dbz-premium-banner .dbz-heading {
  font-size:12px;font-weight:900;
  letter-spacing:1px;color:#fff;
  margin-bottom:4px;
}
#dbz-premium-banner .dbz-message-window {
  height:19px;overflow:hidden;
}
#dbz-premium-banner .dbz-messages {
  animation:dbzSlide 12s infinite;
}
#dbz-premium-banner .dbz-messages div {
  height:19px;
  line-height:19px;
  font-size:11px;
  color:#cbd5e1;
  white-space:nowrap;
  overflow:hidden;
  text-overflow:ellipsis;
}
@keyframes dbzSlide {
  0%,20%{transform:translateY(0)}
  25%,45%{transform:translateY(-19px)}
  50%,70%{transform:translateY(-38px)}
  75%,95%{transform:translateY(-57px)}
  100%{transform:translateY(0)}
}
#dbz-premium-banner .dbz-highlight {
  color:#10B981;font-weight:800;
}
#dbz-premium-banner .dbz-actions {
  display:flex;align-items:center;gap:7px;
}
#dbz-premium-banner .dbz-visit {
  border:0;border-radius:10px;
  background:linear-gradient(135deg,#2563EB,#10B981);
  color:white;padding:11px 15px;
  font-size:11px;font-weight:900;
  cursor:pointer;white-space:nowrap;
  transition:.25s;
}
#dbz-premium-banner .dbz-visit:hover {
  transform:translateY(-2px);
  box-shadow:0 5px 18px #2563eb66;
}
#dbz-premium-banner .dbz-close {
  background:transparent;border:0;
  color:#94a3b8;font-size:19px;
  cursor:pointer;padding:4px;
}
#dbz-premium-banner .dbz-expand {
  position:fixed;
  top:88px;left:50%;
  transform:translateX(-50%);
  width:calc(100% - 28px);
  max-width:650px;
  padding:23px;
  color:#fff;
  background:#111c30;
  border:1px solid #334155;
  border-radius:19px;
  box-shadow:0 20px 60px #0008;
  display:none;
  animation:dbzExpand .3s ease;
}
@keyframes dbzExpand {
  from{opacity:0;transform:translate(-50%,-10px)}
  to{opacity:1;transform:translate(-50%,0)}
}
#dbz-premium-banner .dbz-expand h3 {
  font-size:19px;margin:0 0 10px;
}
#dbz-premium-banner .dbz-expand p {
  font-size:13px;line-height:1.8;
  color:#cbd5e1;margin:0 0 16px;
}
#dbz-premium-banner .dbz-tags {
  display:flex;flex-wrap:wrap;gap:7px;
  margin:12px 0 18px;
}
#dbz-premium-banner .dbz-tag {
  padding:6px 10px;border-radius:20px;
  background:#1e293b;color:#93c5fd;
  font-size:10px;font-weight:700;
}
#dbz-premium-banner .dbz-launch {
  display:inline-block;
  padding:12px 18px;
  border-radius:10px;
  background:#10B981;color:#062719;
  font-weight:900;font-size:12px;
  text-decoration:none;
}
#dbz-premium-banner .dbz-mini {
  position:fixed;top:13px;right:13px;
  width:48px;height:48px;
  display:none;place-items:center;
  border:1px solid #ffffff44;
  border-radius:15px;
  background:#0F172A;color:white;
  font-size:19px;cursor:pointer;
  box-shadow:0 5px 20px #0006;
  animation:dbzPulse 2s infinite;
}
@keyframes dbzPulse {
  50%{box-shadow:0 0 0 8px #2563eb22}
}
@media(max-width:520px) {
  #dbz-premium-banner .dbz-float {
    min-height:58px;padding:8px;gap:8px;
  }
  #dbz-premium-banner .dbz-brand {
    width:36px;height:36px;font-size:15px;
  }
  #dbz-premium-banner .dbz-heading {font-size:10px}
  #dbz-premium-banner .dbz-messages div {font-size:9px}
  #dbz-premium-banner .dbz-visit {
    padding:9px 10px;font-size:9px;
  }
  #dbz-premium-banner .dbz-close {font-size:16px}
}
@media(prefers-reduced-motion:reduce) {
  #dbz-premium-banner * {
    animation:none!important;transition:none!important;
  }
}
</style>

<div class="dbz-float" id="dbzFloat">
  <div class="dbz-brand">AD</div>

  <div class="dbz-info">
    <div class="dbz-heading">
      DEBEATZGH <span style="color:#10B981">● ONLINE</span>
    </div>
    <div class="dbz-message-window">
      <div class="dbz-messages">
        <div>Discover innovative <b class="dbz-highlight">AI & Digital Tools</b></div>
        <div>Explore business ideas and startup resources</div>
        <div>Build your brand with modern digital solutions</div>
        <div>Welcome to the <b class="dbz-highlight">Digital Experience Hub</b></div>
      </div>
    </div>
  </div>

  <div class="dbz-actions">
    <button class="dbz-visit" id="dbzVisit">EXPLORE ↗</button>
    <button class="dbz-close" id="dbzClose" aria-label="Minimize banner">×</button>
  </div>
</div>

<div class="dbz-expand" id="dbzExpand">
  <h3>Welcome to Debeatzgh Digital Hub</h3>
  <p>
    Explore a growing collection of digital resources, AI-powered
    solutions, productivity tools, online business ideas,
    creative projects and technology guides.
    Discover practical resources to learn, create and grow.
  </p>

  <div class="dbz-tags">
    <span class="dbz-tag">✦ AI Solutions</span>
    <span class="dbz-tag">Business Tools</span>
    <span class="dbz-tag">Digital Marketing</span>
    <span class="dbz-tag">Web Development</span>
    <span class="dbz-tag">Creative Resources</span>
  </div>

  <a class="dbz-launch" id="dbzLaunch"
     href="[https://debeatzgh1.github.io/posts/](https://debeatzgh1.github.io/posts/)">
     Explore →
  </a>
</div>

<button class="dbz-mini" id="dbzMini"
        aria-label="Open Debeatzgh banner">✦</button>

<script>
(function(){
  const root = document.getElementById('dbz-premium-banner');
  if(!root || root.dataset.initialized) return;
  root.dataset.initialized = 'true';

  // EDIT YOUR DESTINATION HERE
  const DESTINATION = 'https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/';

  const float = root.querySelector('#dbzFloat');
  const expand = root.querySelector('#dbzExpand');
  const mini = root.querySelector('#dbzMini');

  root.querySelector('#dbzLaunch').href = DESTINATION;

  function openPanel(){
    expand.style.display = 'block';
    float.style.display = 'flex';
    mini.style.display = 'none';
  }

  function minimize(){
    expand.style.display = 'none';
    float.style.display = 'none';
    mini.style.display = 'grid';
  }

  function togglePanel(){
    if(expand.style.display === 'block'){
      expand.style.display = 'none';
    }else{
      openPanel();
    }
  }

  root.querySelector('#dbzClose').addEventListener('click',minimize);
  mini.addEventListener('click',openPanel);

  root.querySelector('#dbzVisit').addEventListener('click',function(){
    window.location.assign(DESTINATION);
  });

  float.querySelector('.dbz-info').addEventListener('click',togglePanel);
  root.querySelector('#dbzLaunch').addEventListener('click',function(e){
    e.preventDefault();
    window.location.assign(DESTINATION);
  });

})();
</script>
</div>



<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Debeatzgh Digital Ecosystem</title>
    <style>
        :root {
            --bg: #0d1117;
            --card: #161b22;
            --accent: #FF1493; /* Deep Pink */
            --accent-glow: rgba(255, 20, 147, 0.3);
            --text-main: #e6edf3;
            --text-dim: #8b949e;
            --border: #30363d;
        }

        * { box-sizing: border-box; transition: all 0.3s ease; }

        body {
            margin: 0;
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
            background-color: var(--bg);
            color: var(--text-main);
            overflow-x: hidden;
        }

        /* --- SECTION 1: INTERACTIVE BANNER OVERLAYS --- */
        .banner-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
            gap: 20px;
            padding: 40px 5%;
            margin-top: 20px;
        }

        .banner-card {
            position: relative;
            height: 180px;
            background: linear-gradient(135deg, #1c2128 0%, #0d1117 100%);
            border: 1px solid var(--border);
            border-radius: 16px;
            overflow: hidden;
            cursor: pointer;
            display: flex;
            flex-direction: column;
            justify-content: center;
            padding: 25px;
        }

        .banner-card:hover {
            border-color: var(--accent);
            transform: translateY(-5px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .banner-card h3 {
            margin: 0;
            font-size: 1.2rem;
            color: var(--accent);
        }

        .banner-card p {
            font-size: 0.85rem;
            color: var(--text-dim);
            margin: 10px 0 0;
        }

        .banner-card::after {
            content: 'Launch Preview ↗';
            position: absolute;
            bottom: 15px;
            right: 15px;
            font-size: 0.7rem;
            font-weight: bold;
            opacity: 0.5;
        }

        /* --- SECTION 2: AUTO-SLIDE GLOBAL FEED --- */
        .marquee-section {
            background: #000;
            padding: 50px 0;
            border-top: 1px solid var(--border);
            overflow: hidden;
        }

        .marquee-container {
            display: flex;
            width: max-content;
            animation: scroll 60s linear infinite;
        }

        .marquee-item {
            display: flex;
            align-items: center;
            gap: 15px;
            padding: 15px 30px;
            background: var(--card);
            border: 1px solid var(--border);
            border-radius: 50px;
            margin-right: 20px;
            text-decoration: none;
            color: inherit;
            white-space: nowrap;
        }

        .marquee-item:hover {
            border-color: var(--accent);
            background: #21262d;
        }

        .badge {
            background: var(--accent);
            color: white;
            padding: 2px 8px;
            border-radius: 4px;
            font-size: 0.6rem;
            font-weight: bold;
            text-transform: uppercase;
        }

        .category-tag {
            color: var(--text-dim);
            font-size: 0.7rem;
            font-family: monospace;
        }

        /* --- IFRAME OVERLAY SYSTEM --- */
        #overlay-container {
            position: fixed;
            inset: 0;
            background: rgba(0,0,0,0.9);
            backdrop-filter: blur(10px);
            display: none;
            z-index: 10000;
            flex-direction: column;
        }

        .overlay-header {
            height: 60px;
            padding: 0 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            background: var(--card);
            border-bottom: 1px solid var(--border);
        }

        .close-trigger {
            background: var(--accent);
            color: white;
            border: none;
            padding: 8px 5px;
            border-radius: 8px;
            cursor: pointer;
            font-weight: bold;
        }

        #overlay-iframe {
            width: 100%;
            flex-grow: 1;
            border: none;
        }

        /* --- ANIMATIONS --- */
        @keyframes scroll {
            0% { transform: translateX(0); }
            100% { transform: translateX(-50%); }
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: scale(0.95); }
            to { opacity: 1; transform: scale(1); }
        }

        .section-title {
            padding: 0 5%;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--accent);
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <h2 class="section-title">01. Interactive Workspaces</h2>
    <div class="banner-grid" id="bannerGrid">
        </div>

    <h2 class="section-title">02. Global Resource Marquee</h2>
    <div class="marquee-section">
        <div class="marquee-container" id="marqueeTrack">
            </div>
    </div>

    <div id="overlay-container">
        <div class="overlay-header">
            <span id="overlay-title" style="font-weight: bold; color: var(--accent);">Resource Preview</span>
            <button class="close-trigger" onclick="closeOverlay()">▪️</button>
        </div>
        <iframe id="overlay-iframe" src=""></iframe>
    </div>

    <script>
        const resources = [
            { name: "", url: "https://debeatzgh1.github.io/1/", cat: "System", desc: "Core ecosystem dashboard" },
            { name: "", url: "https://debeatzgh1.github.io/ai-chat/", cat: "Intelligence", desc: "Next-gen LLM interface" },
            { name: "", url: "https://debeatzgh1.github.io/posts/", cat: "Social", desc: "Latest updates and threads" },
            { name: "Portfolio", url: "https://debeatzgh1.github.io/Personal-Portfolio-site-/", cat: "Personal", desc: "Showcase of expertise" },
            { name: "Hub", url: "https://debeatzgh1.github.io/Debeatzgh-Collaborators-Hub/", cat: "Growth", desc: "Network & Build together" },
            { name: "AI Kit", url: "https://debeatzgh1.github.io/Decode-AI-starter-kit-/", cat: "Tools", desc: "Beginner AI resource guide" },
            { name: "Side Hustle", url: "https://debeatzgh1.github.io/The-Ultimate-Guide-to-Side-Hustle/", cat: "Business", desc: "Monetize your skills" },
            { name: "Components", url: "https://debeatzgh1.github.io/firebase-front-end-components/", cat: "Dev", desc: "Reusable UI logic" },
            { name: "Sales Engine", url: "https://debeatzgh1.github.io/sales/", cat: "Business", desc: "Convert leads to customers" },
            { name: "Bio", url: "https://msha.ke/debeatzgh", cat: "Profile", desc: "Unified link management" },
            { name: "✅", url: "https://debeatzgh1.github.io/Modern-homepage-styling-with-TailwindCSS-/", cat: "Design", desc: "Modern utility CSS" },
            { name: "Popup Generator", url: "https://debeatzgh1.github.io/popup-html-page-generator-blogger/", cat: "Marketing", desc: "Custom lead capture" },
            { name: "Floating Dock", url: "https://debeatzgh1.github.io/-Floating-Dock-Smart-Iframe-Modal/#/", cat: "Utility", desc: "Smart navigation system" }
        ];

        // Load Section 1 (Banners)
        const grid = document.getElementById('bannerGrid');
        resources.forEach(res => {
            const div = document.createElement('div');
            div.className = 'banner-card';
            div.onclick = () => openOverlay(res.url, res.name);
            div.innerHTML = `
                <span class="category-tag">// ${res.cat}</span>
                <h3>${res.name}</h3>
                <p>${res.desc}</p>
            `;
            grid.appendChild(div);
        });

        // Load Section 2 (Marquee) - Doubled for infinite effect
        const track = document.getElementById('marqueeTrack');
        [...resources, ...resources].forEach(res => {
            const a = document.createElement('a');
            a.className = 'marquee-item';
            a.href = res.url;
            a.target = "_blank";
            a.innerHTML = `
                <span class="badge">${res.cat}</span>
                <strong>${res.name}</strong>
                <span class="category-tag">↗ New Tab</span>
            `;
            track.appendChild(a);
        });

        function openOverlay(url, name) {
            const overlay = document.getElementById('overlay-container');
            const iframe = document.getElementById('overlay-iframe');
            document.getElementById('overlay-title').innerText = name + " [tools]";
            
            iframe.src = url;
            overlay.style.display = 'flex';
            document.body.style.overflow = 'hidden';
        }

        function closeOverlay() {
            document.getElementById('overlay-container').style.display = 'none';
            document.getElementById('overlay-iframe').src = '';
            document.body.style.overflow = 'auto';
        }
    </script>
</body>
</html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tech & AI Hub | ppt Learning Portal</title>

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css"/>

<style>

:root{
    --bg:#07111f;
    --card:#0f172a;
    --card2:#111c33;
    --primary:#00e5ff;
    --secondary:#7c3aed;
    --text:#f8fafc;
    --muted:#94a3b8;
    --border:rgba(255,255,255,.08);
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:'Inter',sans-serif;
    background:
    linear-gradient(180deg,#040816,#07111f,#0c1730);
    color:var(--text);
    overflow-x:hidden;
}

/* =========================
HERO
========================= */

.hero{
    padding:120px 7% 90px;
    text-align:center;
    position:relative;
}

.hero::before{
    content:'';
    position:absolute;
    inset:0;
    background:
    radial-gradient(circle at top right,
    rgba(0,229,255,.15),
    transparent 40%);
    pointer-events:none;
}

.badge{
    display:inline-flex;
    align-items:center;
    gap:10px;
    padding:12px 22px;
    border-radius:999px;
    background:rgba(0,229,255,.08);
    border:1px solid rgba(0,229,255,.14);
    color:#a5f3fc;
    margin-bottom:28px;
    font-size:.85rem;
}

.hero h1{
    font-size:clamp(2.8rem,8vw,5.6rem);
    line-height:1.05;
    font-weight:900;
    margin-bottom:24px;
}

.hero h1 span{
    background:
    linear-gradient(90deg,var(--primary),#818cf8);
    -webkit-background-clip:text;
    -webkit-text-fill-color:transparent;
}

.hero p{
    max-width:820px;
    margin:auto;
    color:var(--muted);
    line-height:1.9;
    font-size:1.05rem;
}

/* =========================
TOP STATS
========================= */

.stats{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:22px;
    padding:0 7% 70px;
}

.stat-card{
    background:rgba(255,255,255,.03);
    border:1px solid rgba(255,255,255,.06);
    border-radius:28px;
    padding:30px;
}

.stat-card h3{
    font-size:2.4rem;
    margin-bottom:8px;
}

.stat-card p{
    color:var(--muted);
}

/* =========================
SECTION
========================= */

.section{
    padding:40px 7% 90px;
}

.section-title{
    margin-bottom:40px;
}

.section-title span{
    color:var(--primary);
    font-size:.8rem;
    text-transform:uppercase;
    letter-spacing:2px;
}

.section-title h2{
    font-size:2.4rem;
    margin-top:12px;
}

.section-title p{
    color:var(--muted);
    margin-top:14px;
    max-width:760px;
    line-height:1.8;
}

/* =========================
FLASHCARDS
========================= */

.flash-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
    gap:28px;
}

.flash-card{
    background:rgba(255,255,255,.03);
    border:1px solid rgba(255,255,255,.06);
    border-radius:30px;
    overflow:hidden;
    transition:.4s ease;
    position:relative;
}

.flash-card:hover{
    transform:translateY(-6px);
    border-color:rgba(0,229,255,.18);
}

.flash-image{
    position:relative;
    height:200px;
    overflow:hidden;
}

.flash-image img{
    width:100%;
    height:100%;
    object-fit:cover;
    transition:1s ease;
}

.flash-card:hover .flash-image img{
    transform:scale(1.06);
}

.flash-overlay{
    position:absolute;
    inset:0;
    background:
    linear-gradient(to top,
    rgba(0,0,0,.88),
    transparent);
}

.flash-content{
    padding:28px;
}

.flash-tag{
    display:inline-flex;
    align-items:center;
    gap:8px;
    background:rgba(0,229,255,.08);
    border:1px solid rgba(0,229,255,.12);
    color:#a5f3fc;
    padding:8px 14px;
    border-radius:999px;
    font-size:.75rem;
    margin-bottom:18px;
}

.flash-content h3{
    font-size:1.4rem;
    margin-bottom:12px;
}

.flash-content p{
    color:var(--muted);
    line-height:1.8;
    margin-bottom:24px;
}

/* =========================
BUTTONS
========================= */

.btn-group{
    display:flex;
    gap:14px;
    flex-wrap:wrap;
}

.btn{
    flex:1;
    min-width:100px;
    border:none;
    padding:15px 18px;
    border-radius:18px;
    font-weight:800;
    cursor:pointer;
    text-decoration:none;
    text-align:center;
    transition:.35s ease;
}

.btn-primary{
    background:
    linear-gradient(135deg,var(--primary),#818cf8);
    color:#00111a;
}

.btn-secondary{
    background:rgba(255,255,255,.06);
    color:#fff;
    border:1px solid rgba(255,255,255,.08);
}

.btn:hover{
    transform:translateY(-3px);
}

/* =========================
VIEWER
========================= */

.viewer-overlay{
    position:fixed;
    inset:0;
    background:rgba(0,0,0,.92);
    backdrop-filter:blur(16px);
    z-index:99999;
    display:none;
    flex-direction:column;
}

.viewer-overlay.active{
    display:flex;
    animation:fadeIn .5s ease;
}

.viewer-header{
    height:74px;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 25px;
    background:#0f172a;
    border-bottom:1px solid rgba(255,255,255,.06);
}

.viewer-header h3{
    font-size:1rem;
}

.viewer-actions{
    display:flex;
    gap:12px;
}

.viewer-btn{
    border:none;
    padding:12px 18px;
    border-radius:14px;
    cursor:pointer;
    font-weight:700;
}

.viewer-close{
    background:#ef4444;
    color:#fff;
}

.viewer-download{
    background:
    linear-gradient(135deg,var(--primary),#818cf8);
    color:#00111a;
}

#slideFrame{
    flex-grow:1;
    width:100%;
    border:none;
}

/* =========================
POPUP
========================= */

.popup{
    position:fixed;
    bottom:30px;
    left:50%;
    transform:translateX(-50%);
    width:min(92%,420px);
    background:#0f172a;
    border:1px solid rgba(255,255,255,.08);
    border-radius:28px;
    padding:24px;
    z-index:9999;
    opacity:0;
    visibility:hidden;
    transition:1s ease;
}

.popup.active{
    opacity:1;
    visibility:visible;
    bottom:50px;
}

.popup h3{
    margin-bottom:10px;
}

.popup p{
    color:var(--muted);
    line-height:1.8;
    margin-bottom:18px;
}

.popup button{
    width:100%;
    border:none;
    padding:15px;
    border-radius:16px;
    background:
    linear-gradient(135deg,var(--primary),#818cf8);
    color:#00111a;
    font-weight:800;
    cursor:pointer;
}

/* =========================
ANIMATIONS
========================= */

@keyframes fadeIn{
    from{
        opacity:0;
        transform:scale(.96);
    }
    to{
        opacity:1;
        transform:scale(1);
    }
}

/* =========================
RESPONSIVE
========================= */

@media(max-width:768px){

.hero{
    padding-top:100px;
}

.btn{
    width:100%;
}

.viewer-header{
    flex-direction:column;
    gap:12px;
    height:auto;
    padding:18px;
}

}

</style>
</head>

<body>

<!-- HERO -->
<section class="hero">

    <div class="badge">
        <i class="fas fa-graduation-cap"></i>
        AI + Digital Learning Experience
    </div>

    <h1>
        Tech &
        <span>AI Hub</span>
    </h1>

    <p>
        Professional flashcards learning portal designed for GitHub Pages,
        Blogger, online classrooms, students, creators,
        side hustlers, and AI beginners.
        Learn AI, Digital Marketing, SEO, Monetization,
        and Productivity through interactive slide decks.
    </p>

</section>

<!-- STATS -->
<section class="stats">

    <div class="stat-card">
        <h3>12+</h3>
        <p>Professional Learning Decks</p>
    </div>

    <div class="stat-card">
        <h3>AI</h3>
        <p>Beginner Friendly Learning</p>
    </div>

    <div class="stat-card">
        <h3>SEO</h3>
        <p>Digital Marketing Tutorials</p>
    </div>

    <div class="stat-card">
        <h3>24/7</h3>
        <p>Online Access Experience</p>
    </div>

</section>

<!-- AI SECTION -->
<section class="section">

    <div class="section-title">

        <span>Artificial Intelligence</span>

        <h2>Decoding AI Flashcards</h2>

        <p>
            Learn the fundamentals of AI,
            productivity tools, automation,
            digital careers, and future technologies.
        </p>

    </div>

    <div class="flash-grid">

        <!-- CARD -->
        <div class="flash-card lazy-card">

            <div class="flash-image">

                <img loading="lazy"
                src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/designacleanflat-layofalaptopshowingcodeoraidiagramspairedwithanotebookandcoffee-capturingproductivityanddigitalcreativity3607438369271002624.jpg">

                <div class="flash-overlay"></div>

            </div>

            <div class="flash-content">

                <div class="flash-tag">
                    <i class="fas fa-robot"></i>
                    AI Basics
                </div>

                <h3>AI Basics – Getting Started</h3>

                <p>
                    Discover AI fundamentals,
                    machine learning concepts,
                    and beginner-friendly AI tools.
                </p>

                <div class="btn-group">

                    <button class="btn btn-primary"
                    onclick="openViewer(
                    'AI Basics – Getting Started',
                    'https://github.com/debeatzgh1/Digital-Creator-s-Essential-Guides-Tools',
                    'https://docs.google.com/presentation/d/1qbzVn-V2perZlgAqqfZ4N9h7jiCIkm2k/export/pptx'
                    )">

                    Open Slides

                    </button>

                    <a class="btn btn-secondary"
                    href="https://docs.google.com/presentation/d/1qbzVn-V2perZlgAqqfZ4N9h7jiCIkm2k/export/pptx"
                    target="_blank">

                    Download PPT

                    </a>

                </div>

            </div>

        </div>

        <!-- CARD -->
        <div class="flash-card lazy-card">

            <div class="flash-image">

                <img loading="lazy"
                src="https://debeatzgh.wordpress.com/wp-content/uploads/2025/09/facebookposttemplateprompt-digitalmarketingthumbnailidea28attachimage29acleanmoderngraphicwithtextoverlaymasterdigitalmarketingiconsofinstagramanalyticstargetwebsiteemail2812944137932373.jpg">

                <div class="flash-overlay"></div>

            </div>

            <div class="flash-content">

                <div class="flash-tag">
                    <i class="fas fa-chart-line"></i>
                    Marketing
                </div>

                <h3>Digital Marketing Overview</h3>

                <p>
                    Learn social media growth,
                    SEO strategies,
                    online branding,
                    and monetization systems.
                </p>

                <div class="btn-group">

                    <button class="btn btn-primary"
                    onclick="openViewer(
                    'Digital Marketing Overview',
                    'https://github.com/debeatzgh1/TechAdapt-Solutions-Strategies-for-Modern-Startups-and-Individuals',
                    'https://docs.google.com/presentation/d/193J0ARH2RRV0pGgujy4EUifdJ_9fZ0ueZ5_DW2El2Bo/export/pptx'
                    )">

                    Open Slides

                    </button>

                    <a class="btn btn-secondary"
                    href="https://docs.google.com/presentation/d/193J0ARH2RRV0pGgujy4EUifdJ_9fZ0ueZ5_DW2El2Bo/export/pptx"
                    target="_blank">

                    Download PPT

                    </a>

                </div>

            </div>

        </div>

        <!-- CARD -->
        <div class="flash-card lazy-card">

            <div class="flash-image">

                <img loading="lazy"
                src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1200&auto=format&fit=crop">

                <div class="flash-overlay"></div>

            </div>

            <div class="flash-content">

                <div class="flash-tag">
                    <i class="fas fa-lightbulb"></i>
                    Productivity
                </div>

                <h3>AI Productivity Tools</h3>

                <p>
                    Explore automation apps,
                    AI assistants,
                    content generators,
                    and workflow systems.
                </p>

                <div class="btn-group">

                    <button class="btn btn-primary"
                    onclick="openViewer(
                    'AI Productivity Tools',
                    'https://github.com/debeatzgh1/Digital-Creator-s-Essential-Guides-Tools',
                    'https://docs.google.com/presentation/d/1rJh0nWaCWphF8aIYFuQW1oFheQeagrjH/export/pptx'
                    )">

                    Open Slides

                    </button>

                    <a class="btn btn-secondary"
                    href="https://docs.google.com/presentation/d/1rJh0nWaCWphF8aIYFuQW1oFheQeagrjH/export/pptx"
                    target="_blank">

                    Download PPT

                    </a>

                </div>

            </div>

        </div>

    </div>

</section>

<!-- VIEWER -->
<div class="viewer-overlay"
id="viewerOverlay">

    <div class="viewer-header">

        <h3 id="viewerTitle">
            Slides Viewer
        </h3>

        <div class="viewer-actions">

            <a id="downloadBtn"
            class="viewer-btn viewer-download"
            target="_blank">

            <i class="fas fa-download"></i>
            Download PPT

            </a>

            <button class="viewer-btn viewer-close"
            onclick="closeViewer()">

            <i class="fas fa-times"></i>
            Close

            </button>

        </div>

    </div>

    <iframe id="slideFrame"
    loading="lazy"
    allowfullscreen></iframe>

</div>

<!-- POPUP -->
<div class="popup"
id="welcomePopup">

    <h3>
        Welcome to Tech & AI Hub
    </h3>

    <p>
        Explore interactive AI and Digital Marketing
        flashcards with live slides viewer,
        downloadable PowerPoint decks,
        and professional learning experience.
    </p>

    <button onclick="closePopup()">
        Start Learning
    </button>

</div>

<script>

/* =========================
VIEWER
========================= */

function openViewer(title,url,download){

    document
    .getElementById('viewerOverlay')
    .classList
    .add('active');

    document
    .getElementById('slideFrame')
    .src=url;

    document
    .getElementById('viewerTitle')
    .innerText=title;

    document
    .getElementById('downloadBtn')
    .href=download;

}

function closeViewer(){

    document
    .getElementById('viewerOverlay')
    .classList
    .remove('active');

    document
    .getElementById('slideFrame')
    .src='';

}

/* =========================
POPUP
========================= */

setTimeout(()=>{

    document
    .getElementById('welcomePopup')
    .classList
    .add('active');

},3500);

function closePopup(){

    document
    .getElementById('welcomePopup')
    .classList
    .remove('active');

}

/* =========================
LAZY ANIMATION
========================= */

const cards =
document.querySelectorAll('.lazy-card');

const observer =
new IntersectionObserver((entries)=>{

entries.forEach(entry=>{

if(entry.isIntersecting){

entry.target.style.opacity='1';
entry.target.style.transform='translateY(0)';

}

});

});

cards.forEach(card=>{

card.style.opacity='0';
card.style.transform='translateY(40px)';
card.style.transition='1s ease';

observer.observe(card);

});

</script>
