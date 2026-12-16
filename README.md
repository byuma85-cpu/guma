# Gumisiriza
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Micheal Gumisiriza | Refugee-Led Development & Systems Change</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<style>
:root{
    --midnight:#12312c;
    --forest:#1b4d43;
    --emerald:#2d7766;
    --gold:#d7ab5a;
    --terracotta:#c96e4a;
    --ivory:#faf7f2;
    --sand:#f2eadb;
    --mist:#eef5f1;
    --ink:#16211d;
    --muted:#66756e;
}
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}
html{
    scroll-behavior:smooth;
}
body{
    font-family: system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
    background:var(--ivory);
    color:var(--ink);
    line-height:1.7;
}
.container{
    width:min(1180px,92%);
    margin:auto;
}
h1,h2,h3{
    line-height:1.1;
    font-weight:700;
}
section{
    padding:100px 0;
}
/* NAVIGATION */
header{
    position:sticky;
    top:0;
    z-index:100;
    background:rgba(250,247,242,0.94);
    backdrop-filter:blur(16px);
    border-bottom:1px solid rgba(0,0,0,.06);
}
.nav{
    display:flex;
    justify-content:space-between;
    align-items:center;
    height:80px;
}
.logo{
    font-size:1.2rem;
    font-weight:800;
    letter-spacing:2px;
    color:var(--midnight);
}
.nav-links{
    display:flex;
    gap:2rem;
}
.nav-links a{
    text-decoration:none;
    color:var(--ink);
    font-weight:600;
}
.nav-btn{
    background:var(--midnight);
    color:white;
    padding:.85rem 1.25rem;
    border-radius:50px;
    text-decoration:none;
}
/* HERO */
.hero{
    background:
    linear-gradient(
      rgba(18,49,44,.85),
      rgba(18,49,44,.88)
    ),
    url("Micheal Gumisiriza_Photo.jpg") center/cover;
    color:white;
}
.hero-content{
    max-width:850px;
}
.eyebrow{
    text-transform:uppercase;
    letter-spacing:2px;
    color:var(--gold);
    margin-bottom:1rem;
    font-size:.85rem;
}
.hero h1{
    font-size:clamp(3rem,8vw,6.5rem);
    margin-bottom:1.6rem;
}
.hero p{
    font-size:1.3rem;
    max-width:720px;
    opacity:.9;
    margin-bottom:2rem;
}
.hero-buttons{
    display:flex;
    gap:1rem;
    flex-wrap:wrap;
}
.btn-primary{
    background:var(--gold);
    color:var(--midnight);
}
.btn-secondary{
    border:1px solid white;
    color:white;
}
.btn{
    padding:1rem 1.5rem;
    border-radius:60px;
    text-decoration:none;
    font-weight:700;
}
/* SOCIAL PROOF */
.proof-bar{
    background:white;
    padding:40px 0;
}
.logos{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:2rem;
    color:var(--muted);
    font-weight:700;
}
/* IMPACT */
.section-title{
    font-size:clamp(2.5rem,5vw,4rem);
    margin-bottom:1rem;
}
.section-intro{
    max-width:680px;
    color:var(--muted);
    margin-bottom:4rem;
}
.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:2rem;
}
.card{
    background:white;
    border-radius:24px;
    padding:2rem;
    box-shadow:0 15px 40px rgba(0,0,0,.05);
}
.card h3{
    margin-bottom:1rem;
    color:var(--forest);
}
/* WORK */
.work{
    background:var(--mist);
}
.work-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
    gap:2rem;
}
.work-card{
    background:white;
    border-radius:24px;
    padding:2rem;
}
.work-card h3{
    margin-bottom:1rem;
}
/* ABOUT */
.about-wrapper{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:5rem;
    align-items:center;
}
.about-image{
    background:#d9e6df;
    min-height:500px;
    border-radius:30px;
}
/* WRITING */
.articles{
    display:grid;
    gap:1.5rem;
}
.article{
    background:white;
    border-left:4px solid var(--gold);
    padding:2rem;
    border-radius:10px;
}
.article h3{
    margin-bottom:10px;
}
/* SPEAKING */
.speaking{
    background:linear-gradient(
    135deg,
    var(--midnight),
    var(--forest));
    color:white;
}
.topics{
    display:flex;
    flex-wrap:wrap;
    gap:1rem;
    margin-top:2rem;
}
.topic{
    border:1px solid rgba(255,255,255,.2);
    padding:.8rem 1.2rem;
    border-radius:40px;
}
/* TESTIMONIAL */
.quote{
    text-align:center;
    max-width:900px;
    margin:auto;
}
.quote blockquote{
    font-size:clamp(1.6rem,3vw,2.4rem);
    color:var(--forest);
    font-weight:300;
}
/* CONTACT */
.contact{
    background:var(--midnight);
    color:white;
    text-align:center;
}
.contact p{
    max-width:700px;
    margin:1rem auto 3rem;
}
footer{
    background:#0d221e;
    color:#a9b7b2;
    text-align:center;
    padding:30px;
}
@media(max-width:900px){
    .about-wrapper{
        grid-template-columns:1fr;
    }
    .nav-links{
        display:none;
    }
    section{
        padding:70px 0;
    }
    .hero p{
        font-size:1.1rem;
    }
}
</style>
</head>
<body>
<header>
<div class="container nav">
    <div class="logo">GUMISIRIZA</div>
    <nav class="nav-links">
        <a href="#about">About</a>
        <a href="#work">Work</a>
        <a href="#writing">Writing</a>
        <a href="#speaking">Speaking</a>
        <a href="#contact">Contact</a>
    </nav>
    <a href="#contact" class="nav-btn">Connect</a>
</div>
</header>
<section class="hero">
<div class="container hero-content">
<div class="eyebrow">
UGANDA • REFUGEE-LED DEVELOPMENT • SYSTEMS CHANGE
</div>
<h1>
Helping communities move from recipients of change to architects of their own futures.
</h1>
<p>
I work alongside refugee leaders, grassroots organisations, philanthropists, and development practitioners to build pathways toward agency, local ownership, and lasting change.
</p>
<div class="hero-buttons">
<a href="#work" class="btn btn-primary">Explore My Work</a>
<a href="#writing" class="btn btn-secondary">Read My Writing</a>
</div>
</div>
</section>
<section class="proof-bar">
<div class="container">
<div class="logos">
<span>COHERE</span>
<span>OBAMA FOUNDATION</span>
<span>THE NEW HUMANITARIAN</span>
<span>FORCED MIGRATION REVIEW</span>
<span>MIGRATION POLICY INSTITUTE</span>
<span>RE-ALLIANCE</span>
</div>
</div>
</section>
<section>
<div class="container">
<h2 class="section-title">
Building trust, opportunity, and local leadership.
</h2>
<p class="section-intro">
What becomes possible when people closest to challenges are trusted to shape solutions?
</p>
<div class="cards">
<div class="card">
<h3>Refugee-Led Development</h3>
<p>
Supporting grassroots organisations to grow leadership,
sustainability and influence.
</p>
</div>
<div class="card">
<h3>Systems Change</h3>
<p>
Advancing locally-rooted approaches that shift power closer to communities.
</p>
</div>
<div class="card">
<h3>Trust-Based Philanthropy</h3>
<p>
Exploring how funding and partnerships unlock long-term impact.
</p>
</div>
<div class="card">
<h3>Thought Leadership</h3>
<p>
Writing and speaking about development, displacement and social change.
</p>
</div>
</div>
</div>
</section>
<section class="work" id="work">
<div class="container">
<h2 class="section-title">
Featured Work
</h2>
<div class="work-grid">
<div class="work-card">
<h3>Strengthening Refugee-Led Organizations</h3>
<p>
Building capacity, partnerships and sustainable growth pathways.
</p>
</div>
<div class="work-card">
<h3>Reimagining Localisation</h3>
<p>
Moving beyond aid dependency toward community-led systems.
</p>
</div>
<div class="work-card">
<h3>Building Networks For Learning</h3>
<p>
Connecting practitioners, innovators and local leaders.
</p>
</div>
</div>
</div>
</section>
<section id="about">
<div class="container about-wrapper">
<div class="about-image"></div>
<div>
<h2 class="section-title">
People are more than the circumstances that define them.
</h2>
<p>
Growing up in southwestern Uganda, I learned that opportunity
rarely arrives alone. It is built through relationships,
education, perseverance, and people willing to open doors.
</p>
<br>
<p>
Today I work alongside refugee leaders and grassroots
organisations helping shape a more locally-driven future
for development.
</p>
</div>
</div>
</section>
<section id="writing">
<div class="container">
<h2 class="section-title">
Featured Writing
</h2>
<div class="articles">
<div class="article">
<h3>What If We Stopped Aid Altogether?</h3>
<p>
A reflection on dependency, agency, and alternative possibilities.
</p>
</div>
<div class="article">
<h3>Rights, Not Rations</h3>
<p>
Exploring the power of dignity and relationships.
</p>
</div>
<div class="article">
<h3>Moving Beyond Victimhood</h3>
<p>
Rethinking narratives around displacement and resilience.
</p>
</div>
</div>
</div>
</section>
<section class="speaking" id="speaking">
<div class="container">
<h2 class="section-title">
Speaking & Conversations
</h2>
<div class="topics">
<div class="topic">Refugee-Led Development</div>
<div class="topic">Localisation</div>
<div class="topic">Systems Change</div>
<div class="topic">Trust-Based Philanthropy</div>
<div class="topic">Regenerative Development</div>
<div class="topic">Social Innovation</div>
</div>
</div>
</section>
<section>
<div class="container quote">
<blockquote>
"The future of development belongs to people who can bridge lived experience, systems thinking, and human relationships."
</blockquote>
</div>
</section>
<section class="contact" id="contact">
<div class="container">
<h2 class="section-title">
Let's Build Something Meaningful Together
</h2>
<p>
Whether you're exploring partnerships, speaking engagements,
research collaborations, or simply exchanging ideas,
I'd love to hear from you.
</p>
<a href="mailto:you@example.com" class="btn btn-primary">
Start A Conversation
</a>
</div>
</section>
<footer>
<p>
Building a future where communities lead their own development.
</p>
</footer>
</body>
</html>


