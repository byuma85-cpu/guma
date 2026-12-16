<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<meta name="description" content="Micheal Gumisiriza — I am continually learning about what it means to be human alongside others: how we show up for one another, build meaningful connections, organise ourselves and create change together.">

<title>Micheal Gumisiriza | People Shape the Future</title>

<style>
:root {
  --paper: #f6f3eb;
  --white: #fffefa;
  --green: #29483b;
  --ink: #26362f;
  --muted: #68736c;
  --ochre: #b99360;
  --line: #dedbd0;
  --serif: Georgia, "Times New Roman", serif;
  --sans: Arial, Helvetica, sans-serif;
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; }

body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: var(--sans);
  line-height: 1.7;
}

a {
  color: inherit;
  text-decoration: none;
}

a:hover { color: var(--ochre); }

img {
  display: block;
  width: 100%;
}

.wrap {
  width: min(1120px, calc(100% - 48px));
  margin: auto;
}

header {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba(246,243,235,.97);
  border-bottom: 1px solid var(--line);
}

.nav {
  min-height: 72px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}

.brand {
  font-family: var(--serif);
  font-size: 21px;
  font-weight: bold;
  letter-spacing: .12em;
}

.navlinks {
  display: flex;
  gap: 27px;
  align-items: center;
  font-size: 11px;
  text-transform: uppercase;
  letter-spacing: .09em;
  color: var(--muted);
}

.menu {
  display: none;
  padding: 9px 14px;
  border: 1px solid var(--line);
  background: transparent;
  color: var(--green);
  cursor: pointer;
}

/* HERO */

.hero {
  padding: 85px 0 90px;
  display: grid;
  grid-template-columns: 1.05fr .75fr;
  gap: 85px;
  align-items: center;
}

.eyebrow {
  color: var(--ochre);
  font-size: 11px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: .19em;
}

h1, h2, h3 {
  font-family: var(--serif);
  font-weight: 400;
  line-height: 1.12;
}

h1 {
  font-size: clamp(55px, 7vw, 88px);
  letter-spacing: -.045em;
  margin: 23px 0;
}

h1 em {
  color: #778b79;
  font-weight: 400;
}

.hero-intro {
  font-family: var(--serif);
  font-size: 23px;
  line-height: 1.45;
  color: var(--green);
  max-width: 570px;
}

.hero-copy {
  max-width: 560px;
  font-size: 15px;
  color: var(--muted);
  margin: 23px 0 29px;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.btn {
  display: inline-block;
  padding: 13px 20px;
  border: 1px solid var(--green);
  font-size: 11px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: .09em;
}

.btn.primary {
  background: var(--green);
  color: white;
}

.btn.secondary {
  color: var(--green);
}

.btn:hover {
  background: var(--ochre);
  color: white;
  border-color: var(--ochre);
}

/* DEDICATED PORTRAIT */

.portrait-area {
  position: relative;
  max-width: 440px;
  justify-self: end;
  width: 100%;
}

.portrait-frame {
  height: 510px;
  background: #dce3d9;
  overflow: hidden;
  border-radius: 2px;
}

.portrait-frame img {
  height: 100%;
  object-fit: cover;
  object-position: center 28%;
}

.portrait-caption {
  margin-top: 14px;
  font-size: 10px;
  letter-spacing: .15em;
  text-transform: uppercase;
  color: var(--muted);
}

.portrait-number {
  position: absolute;
  top: -22px;
  right: -22px;
  background: var(--ochre);
  color: white;
  width: 75px;
  height: 75px;
  display: grid;
  place-items: center;
  font-family: var(--serif);
  font-size: 25px;
}

/* GENERAL SECTIONS */

.section {
  padding: 85px 0;
  border-top: 1px solid var(--line);
}

.section-heading {
  max-width: 780px;
  margin-bottom: 43px;
}

.section-label {
  color: var(--ochre);
  font-size: 10px;
  font-weight: bold;
  letter-spacing: .17em;
  text-transform: uppercase;
  margin-bottom: 15px;
}

h2 {
  font-size: clamp(38px, 5vw, 59px);
  letter-spacing: -.035em;
  margin: 0;
}

.intro {
  font-family: var(--serif);
  font-size: 21px;
  color: #59665c;
  line-height: 1.5;
  margin-top: 19px;
}

/* PERSONAL STORY AND LAKE MUTANDA */

.story-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 55px;
  align-items: center;
}

.story-copy p {
  font-size: 15px;
  color: var(--muted);
  margin-bottom: 19px;
}

.story-image img {
  height: 390px;
  object-fit: cover;
}

.image-caption {
  color: var(--muted);
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: .12em;
  margin-top: 12px;
}

.pullquote {
  font-family: var(--serif);
  font-size: 30px;
  line-height: 1.3;
  color: var(--green);
  border-left: 2px solid var(--ochre);
  padding-left: 23px;
  margin: 30px 0;
}

/* JOURNEY */

.timeline {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1px;
  background: var(--line);
  border: 1px solid var(--line);
}

.milestone {
  background: var(--white);
  padding: 23px;
  min-height: 175px;
}

.year {
  color: var(--ochre);
  font-size: 10px;
  font-weight: bold;
  letter-spacing: .12em;
}

.milestone h3 {
  font-size: 23px;
  margin: 14px 0 9px;
}

.milestone p {
  font-size: 13px;
  color: var(--muted);
  margin: 0;
}

/* WORK AND GRASSROOTS PHOTOGRAPHS */

.work-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
}

.work-card {
  background: var(--white);
  padding: 27px;
  border: 1px solid var(--line);
  min-height: 245px;
}

.work-card .number {
  color: var(--ochre);
  font-size: 10px;
  letter-spacing: .14em;
  font-weight: bold;
}

.work-card h3 {
  font-size: 26px;
  margin: 24px 0 13px;
}

.work-card p {
  color: var(--muted);
  font-size: 14px;
}

.work-card a {
  font-size: 11px;
  font-weight: bold;
  text-transform: uppercase;
  letter-spacing: .08em;
  color: var(--green);
}

.fieldwork {
  margin-top: 48px;
  display: grid;
  grid-template-columns: 1.25fr .75fr;
  gap: 20px;
}

.fieldwork img {
  height: 340px;
  object-fit: cover;
}

.fieldwork-secondary img {
  height: 340px;
}

/* WRITING */

.publications {
  display: grid;
  grid-template-columns: 1fr 1fr;
  column-gap: 45px;
}

.publication {
  padding: 22px 0;
  border-top: 1px solid var(--line);
}

.publication-meta {
  color: #96774f;
  font-size: 10px;
  font-weight: bold;
  letter-spacing: .11em;
  text-transform: uppercase;
}

.publication h3 {
  font-size: 23px;
  margin: 10px 0;
  line-height: 1.25;
}

.publication p {
  color: var(--muted);
  font-size: 13px;
  margin: 0 0 13px;
}

.read-link {
  display: inline-block;
  color: var(--green);
  font-size: 10px;
  text-transform: uppercase;
  letter-spacing: .1em;
  font-weight: bold;
  border-bottom: 1px solid var(--ochre);
  padding-bottom: 3px;
}

/* LEADERSHIP */

.leadership-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 55px;
}

.leadership-list {
  list-style: none;
  margin: 0;
  padding: 0;
}

.leadership-list li {
  padding: 17px 0;
  border-bottom: 1px solid var(--line);
  display: flex;
  justify-content: space-between;
  gap: 15px;
  font-size: 13px;
}

.leadership-list span {
  text-align: right;
  color: var(--muted);
}

/* CONTACT */

.contact {
  background: var(--green);
  color: var(--paper);
  padding: 80px 0;
}

.contact h2 {
  max-width: 720px;
}

.contact p {
  max-width: 620px;
  color: #d9e0d7;
  font-size: 15px;
}

.contact-details {
  margin: 27px 0;
  display: flex;
  flex-wrap: wrap;
  gap: 28px;
  font-size: 14px;
}

.contact-details a {
  color: white;
  border-bottom: 1px solid #a6b4a7;
  padding-bottom: 4px;
}

.contact .btn {
  border-color: var(--paper);
  color: white;
  margin-top: 10px;
}

/* FOOTER */

footer {
  padding: 27px 0;
  font-size: 11px;
  color: var(--muted);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 15px;
}

/* RESPONSIVE */

@media(max-width: 850px) {
  .hero {
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    padding: 60px 0;
  }

  .portrait-frame { height: 410px; }

  .timeline { grid-template-columns: 1fr 1fr; }

  .work-grid { grid-template-columns: 1fr 1fr; }
}

@media(max-width: 600px) {
  .wrap { width: calc(100% - 34px); }

  .nav { min-height: 65px; }

  .menu { display: block; }

  .navlinks {
    display: none;
    position: absolute;
    top: 65px;
    left: 0;
    right: 0;
    background: var(--paper);
    padding: 22px;
    flex-direction: column;
    align-items: flex-start;
    border-bottom: 1px solid var(--line);
  }

  .navlinks.open { display: flex; }

  .hero {
    grid-template-columns: 1fr;
    padding: 54px 0;
    gap: 45px;
  }

  h1 { font-size: 57px; }

  .hero-intro { font-size: 20px; }

  .portrait-area {
    justify-self: center;
    max-width: 100%;
  }

  .portrait-frame { height: 410px; }

  .portrait-number { right: 0; }

  .section { padding: 62px 0; }

  .story-grid,
  .leadership-grid,
  .fieldwork,
  .publications {
    grid-template-columns: 1fr;
    gap: 25px;
  }

  .story-image img { height: 280px; }

  .fieldwork img,
  .fieldwork-secondary img { height: 260px; }

  .timeline,
  .work-grid { grid-template-columns: 1fr; }

  .milestone { min-height: auto; }

  .footer-inner { flex-direction: column; }
}
</style>
</head>

<body>

<header>
  <div class="wrap nav">
    <a class="brand" href="#home">GUMISIRIZA</a>

    <button class="menu" aria-label="Toggle navigation"
      onclick="document.querySelector('.navlinks').classList.toggle('open')">
      Menu ☰
    </button>

    <nav class="navlinks">
      <a href="#story">About</a>
      <a href="#journey">Journey</a>
      <a href="#work">Work</a>
      <a href="#writing">Writing</a>
      <a href="#contact">Connect</a>
    </nav>
  </div>
</header>

<main id="home">

<!-- HERO -->

<section class="wrap hero">

  <div>
    <div class="eyebrow">Micheal Gumisiriza · Uganda · East Africa</div>

    <h1>People shape<br>the <em>future.</em></h1>

    <div class="hero-intro">
      Working alongside people and organisations creating
      more locally rooted, inclusive and regenerative futures.
    </div>

    <p class="hero-copy">
      Working across refugee-led development, localisation and social innovation, I am interested in reimagining how we relate, organise and build more human, inclusive and regenerative futures.
    </p>

    <div class="actions">
      <a class="btn primary" href="#work">Explore my work</a>
      <a class="btn secondary" href="#writing">Read my writing</a>
    </div>
  </div>

  <div class="portrait-area">
    <div class="portrait-number">MG</div>

    <div class="portrait-frame">
      <img src="Micheal Gumisiriza_Photo.jpg"
           alt="Portrait of Micheal Gumisiriza">
    </div>

    <div class="portrait-caption">
      Micheal Gumisiriza · Programme Lead · Writer
    </div>
  </div>

</section>


<!-- ABOUT -->

<section class="section" id="story">
  <div class="wrap">

    <div class="section-heading">
      <div class="section-label">01 / The person</div>
      <h2>More than the work I do.</h2>

      <p class="intro">
        My name, Gumisiriza, means "persevere".
        I have come to understand it not simply as an
        instruction to endure, but as an invitation to keep
        learning and create more seats for others on my kitchen table.
      </p>
    </div>

    <div class="story-grid">

      <div class="story-copy">
        <p>
          I grew up in southwestern Uganda, where education,
          family, opportunity and perseverance shaped my
          early years. My journey has taken me through
          teaching, research, enterprise and development work.
        </p>

        <p>
          In 2021, I joined Cohere, formely Xavier Project,  in Rwamwanja.
          Working alongside refugee leaders and grassroots
          organisations changed how I understand development,
          power and the knowledge held within communities.
        </p>

        <p>
          Today, I am interested in how trust, relationships
          and locally grounded knowledge can help people
          exercise greater agency over their futures.
        </p>

        <div class="pullquote">
          "People are more than the circumstances that define them."
        </div>

        <a class="read-link"
           href="https://medium.com/@byuma85"
           target="_blank" rel="noopener">
          Follow my reflections on Medium
        </a>
      </div>

      <div class="story-image">
        <img src="lake-mutanda.jpg"
             alt="Lake Mutanda in southwestern Uganda">

        <div class="image-caption">
          Lake Mutanda · Southwestern Uganda · Home
        </div>
      </div>

    </div>
  </div>
</section>


<!-- JOURNEY -->

<section class="section" id="journey">
  <div class="wrap">

    <div class="section-heading">
      <div class="section-label">02 / The journey</div>
      <h2>A path shaped by learning and opportunity.</h2>
      <p class="intro">
        A few milestones across education, enterprise,
        research and community-led development.
      </p>
    </div>

    <div class="timeline">

      <article class="milestone">
        <div class="year">2005—2008</div>
        <h3>Learning</h3>
        <p>Bachelor of Arts with Education, Kyambogo University.</p>
      </article>

      <article class="milestone">
        <div class="year">2010—2015</div>
        <h3>Teaching</h3>
        <p>French teacher at Kigezi High School.</p>
      </article>

      <article class="milestone">
        <div class="year">2015—2017</div>
        <h3>New horizons</h3>
        <p>Erasmus Mundus Master's in Sustainable Territorial and Local Development across Europe.</p>
      </article>

      <article class="milestone">
        <div class="year">2018—2021</div>
        <h3>Building</h3>
        <p>Co-founded and helped lead Byoma Plumbers in Kabale.</p>
      </article>

      <article class="milestone">
        <div class="year">2021—2022</div>
        <h3>Entering the ecosystem</h3>
        <p>Joined Xavier Project/Cohere, working with refugee-led organisations.</p>
      </article>

      <article class="milestone">
        <div class="year">2023—PRESENT</div>
        <h3>Programme leadership</h3>
        <p>Partnerships, organisational development, learning and programme oversight at Cohere.</p>
      </article>

      <article class="milestone">
        <div class="year">2026—2027</div>
        <h3>Leadership learning</h3>
        <p>Obama Foundation Africa Leaders programme and board leadership learning.</p>
      </article>

      <article class="milestone">
        <div class="year">ONGOING</div>
        <h3>Still becoming</h3>
        <p>Exploring regenerative humanitarian response approaches, community finance and social enterprise especially in the refugee space.</p>
      </article>

    </div>
  </div>
</section>


<!-- WORK -->

<section class="section" id="work">
  <div class="wrap">

    <div class="section-heading">
      <div class="section-label">03 / The work</div>
      <h2>Working alongside people shaping their own futures.</h2>
      <p class="intro">
        My work focuses on relationships, resources and
        enabling conditions that help grassroots organisations
        and community-led initiatives flourish.
      </p>
    </div>

    <div class="work-grid">

      <article class="work-card">
        <div class="number">01 / PARTNERSHIPS</div>
        <h3>Refugee-led development</h3>
        <p>
          Partnership coordination, organisational strengthening
          and learning alongside refugee-led and community-based
          organisations.
        </p>
        <a href="https://www.wearecohere.org/"
           target="_blank" rel="noopener">Cohere ↗</a>
      </article>

      <article class="work-card">
        <div class="number">02 / ECOSYSTEMS</div>
        <h3>Connection and peer learning</h3>
        <p>
          Connecting grassroots innovators and practitioners
          through knowledge exchange, human relationships and
          ecosystem-building.
        </p>
        <a href="https://reframe.network/"
           target="_blank" rel="noopener">Reframe ↗</a>
      </article>

      <article class="work-card">
        <div class="number">03 / ENTERPRISE</div>
        <h3>Community-rooted enterprise</h3>
        <p>
          Exploring enterprise, agricultural value addition
          and community finance to strengthen local
          economic agency.
        </p>
        <a href="#contact">Explore collaboration</a>
      </article>

    </div>

    <!-- GRASSROOTS LEADERS PHOTO -->

    <div class="fieldwork">

      <div>
        <img src="grassroots-leaders.jpg"
             alt="Micheal interacting with grassroots leaders">
        <div class="image-caption">
          Learning and exchanging with grassroots leaders
        </div>
      </div>

      <!-- THIRD PHOTO SLOT -->

      <div class="fieldwork-secondary">
        <img src="community-work.jpg"
             alt="Community engagement and fieldwork">
        <div class="image-caption">
          Community engagement · Field reflections
        </div>
      </div>

    </div>

  </div>
</section>


<!-- WRITING -->

<section class="section" id="writing">
  <div class="wrap">

    <div class="section-heading">
      <div class="section-label">04 / Ideas and writing</div>
      <h2>Questions worth staying with.</h2>
      <p class="intro">
        I write about the assumptions, relationships and
        systems that shape development — and what might
        become possible when we rethink them.
      </p>
    </div>

    <div class="publications">

      <article class="publication">
        <div class="publication-meta">
          The New Humanitarian · 13 May 2026
        </div>
        <h3>Beyond "Victimhood"</h3>
        <p>
          Moving beyond victimhood in the localisation debate.
        </p>
        <a class="read-link"
           href="https://www.thenewhumanitarian.org/opinion/2026/05/13/moving-beyond-victimhood-localisation-debate"
           target="_blank" rel="noopener">Read publication ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          Forced Migration Review · 15 November 2025
        </div>
        <h3>Climate Reality Check</h3>
        <p>
          When climate change blows off your roof and nobody comes.
        </p>
        <a class="read-link"
           href="https://www.fmreview.org/climate-choices/gumisiriza/"
           target="_blank" rel="noopener">Read publication ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          Inside Philanthropy · 22 October 2025
        </div>
        <h3>Open Call Grants</h3>
        <p>Reflections on open-call grants and philanthropy.</p>
        <a class="read-link"
           href="https://insidephilanthropy.com"
           target="_blank" rel="noopener">Visit Inside Philanthropy ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          The New Humanitarian · 11 July 2025
        </div>
        <h3>Rights, Not Rations</h3>
        <p>
          How human relationships can reshape refugee policy.
        </p>
        <a class="read-link"
           href="https://www.thenewhumanitarian.org/opinion/2025/07/11/rights-not-rations-how-human-relationships-can-reshape-refugee-policy"
           target="_blank" rel="noopener">Read publication ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          The New Humanitarian · 16 April 2025
        </div>
        <h3>Stopping Aid Altogether</h3>
        <p>
          What if we stopped aid altogether in Uganda?
        </p>
        <a class="read-link"
           href="https://www.thenewhumanitarian.org/opinion/2025/04/16/what-if-we-stopped-aid-altogether-refugee-uganda"
           target="_blank" rel="noopener">Read publication ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          We Are Cohere · 15 September 2026
        </div>
        <h3>What Refugees Could Build</h3>
        <p>
          Rethinking refugee capabilities, ideas and agency.
        </p>
        <a class="read-link"
           href="https://www.wearecohere.org/blogs"
           target="_blank" rel="noopener">Explore Cohere blogs ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          We Are Cohere Blogs · 5 February 2026
        </div>
        <h3>Listening from the Ground</h3>
        <p>
          Learning from conversations with refugee communities.
        </p>
        <a class="read-link"
           href="https://blogs.wearecohere.org/index.php/author/michael-gumisiriza/"
           target="_blank" rel="noopener">Visit author archive ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          We Are Cohere Blogs · 8 July 2025
        </div>
        <h3>Visibility vs. Value</h3>
        <p>
          When visibility replaces value in community engagement.
        </p>
        <a class="read-link"
           href="https://blogs.wearecohere.org/index.php/2025/07/08/voices-from-the-ground-when-visibility-replaces-value/"
           target="_blank" rel="noopener">Read article ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          We Are Cohere Blogs · 2 May 2025
        </div>
        <h3>Unrestricted Funding Lifeline</h3>
        <p>
          Why unrestricted funding is a lifeline, not a risk.
        </p>
        <a class="read-link"
           href="https://wearecohere.org"
           target="_blank" rel="noopener">Visit We Are Cohere ↗</a>
      </article>

      <article class="publication">
        <div class="publication-meta">
          We Are Cohere Blogs · 21 May 2024
        </div>
        <h3>Refugee-Led Response Lessons</h3>
        <p>
          Lessons learnt from putting refugee-led response
          at the centre of our work.
        </p>
        <a class="read-link"
           href="https://blogs.wearecohere.org/index.php/2024/05/21/lessons-learnt-from-putting-refugee-led-response-at-the-centre-of-our-work/"
           target="_blank" rel="noopener">Read article ↗</a>
      </article>

    </div>

  </div>
</section>


<!-- LEADERSHIP -->

<section class="section" id="leadership">
  <div class="wrap">

    <div class="section-heading">
      <div class="section-label">05 / Leadership and engagement</div>
      <h2>Learning with others. Contributing beyond roles.</h2>
      <p class="intro">
        Leadership, for me, is less about arriving with
        answers and more about remaining open to challenge,
        building relationships and creating room for others.
      </p>
    </div>

    <div class="leadership-grid">

      <div class="pullquote">
        "I am not coming as someone who has arrived.
        I am coming as someone who is still becoming."
      </div>

      <ul class="leadership-list">
        <li>
          <strong>Obama Foundation</strong>
          <span>Africa Leaders · 2026–2027</span>
        </li>
        <li>
          <strong>Issroff Family Foundation</strong>
          <span>Board Leadership Training</span>
        </li>
        <li>
          <strong>Re-Alliance</strong>
          <span>Advisory Council</span>
        </li>
        <li>
          <strong>Languages</strong>
          <span>English · French</span>
        </li>
        <li>
          <strong>Education</strong>
          <span>Kyambogo · Erasmus Mundus</span>
        </li>
      </ul>

    </div>
  </div>
</section>


<!-- CONTACT -->

<section class="contact" id="contact">
  <div class="wrap">

    <div class="eyebrow">06 / Connect</div>

    <h2>Good work begins with good conversations.</h2>

    <p>
      For conversations, writing, speaking, partnerships
      and thoughtful collaborations, you are welcome
      to get in touch.
    </p>

    <div class="contact-details">
      <a href="mailto:byuma85@gmail.com">
        byuma85@gmail.com
      </a>

      <a href="tel:+256775264551">
        +256 775 264 551
      </a>
    </div>

    <div class="actions">
      <a class="btn"
         href="mailto:byuma85@gmail.com">
        Send me an email
      </a>

      <a class="btn"
         href="https://www.linkedin.com/in/micheal-gumisiriza-%F0%9F%87%BA%F0%9F%87%AC-21a28b116/"
         target="_blank" rel="noopener">
        LinkedIn ↗
      </a>

      <a class="btn"
         href="https://medium.com/@byuma85"
         target="_blank" rel="noopener">
        Medium ↗
      </a>
    </div>

  </div>
</section>

</main>

<footer>
  <div class="wrap footer-inner">
    <div>
      © <span id="year"></span> Micheal Gumisiriza
    </div>

    <div>
      A journey of becoming.
    </div>

    <div>
      gumisiriza.com
    </div>
  </div>
</footer>

<script>
document.getElementById("year").textContent =
  new Date().getFullYear();

document.querySelectorAll(".navlinks a").forEach(link => {
  link.addEventListener("click", () => {
    document.querySelector(".navlinks").classList.remove("open");
  });
});
</script>
</body>
</html>

</body>
</html>
