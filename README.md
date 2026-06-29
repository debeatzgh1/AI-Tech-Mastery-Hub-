```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tech & AI Hub | Flashcards Learning Portal</title>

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
    height:220px;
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
    min-width:140px;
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
                    'https://docs.google.com/presentation/d/1qbzVn-V2perZlgAqqfZ4N9h7jiCIkm2k/preview',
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
                    'https://docs.google.com/presentation/d/193J0ARH2RRV0pGgujy4EUifdJ_9fZ0ueZ5_DW2El2Bo/preview',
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
                    'https://docs.google.com/presentation/d/1rJh0nWaCWphF8aIYFuQW1oFheQeagrjH/preview',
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

</body>
</html>
```
