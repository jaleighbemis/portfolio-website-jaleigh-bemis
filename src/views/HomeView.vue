<template>
  <div>
    <section class="hero section-wrap">
      <div class="hero-copy">
        <p class="eyebrow"><span class="status-dot" aria-hidden="true"></span> IT PROFESSIONAL & DEVELOPER IN PROGRESS</p>
        <h1>Technology.<br><span class="heading-accent">Curiosity.</span><br>Forward.</h1>
        <p class="hero-lead">I'm Jaleigh, an EDI Implementation Analyst and Information Technology student who enjoys turning complicated problems into practical solutions.</p>
        <p class="hero-support">I'm building a foundation in web development, databases, and cybersecurity, one project and one challenge at a time.</p>
        <div class="actions">
          <RouterLink class="button button-primary" to="/portfolio">Explore my projects <span aria-hidden="true">↗</span></RouterLink>
          <RouterLink class="button button-secondary" to="/about">More about me <span aria-hidden="true">→</span></RouterLink>
        </div>
        <div class="hero-facts"><span>Based in Nebraska</span><span>Vue · JavaScript · SQL</span><span>Learning every day</span></div>
      </div>
      <div class="hero-visual">
        <div class="image-frame"><img src="../assets/jaleigh.jpg" alt="Jaleigh Bemis" /></div>
        <div class="hero-stamp"><span>HELLO, I'M</span><strong>JALEIGH<span>.</span></strong></div>
      </div>
    </section>
    <section class="section-wrap feature-section">
      <div class="section-heading"><div><p class="eyebrow">WHAT I BRING</p><h2>A practical approach to technology.</h2></div><RouterLink class="text-link" to="/about">My background <span aria-hidden="true">↗</span></RouterLink></div>
      <div class="feature-grid">
        <article class="feature-card"><span class="feature-index">01 /</span><h3>Problem solving</h3><p>Breaking down complex processes and finding clear, dependable ways forward.</p></article>
        <article class="feature-card"><span class="feature-index">02 /</span><h3>Building & learning</h3><p>Applying classroom concepts through real projects in Vue, JavaScript, Python, and SQL.</p></article>
        <article class="feature-card"><span class="feature-index">03 /</span><h3>Security mindset</h3><p>Exploring cybersecurity and investigative work with attention to detail and curiosity.</p></article>
      </div>
    </section>
    <section class="section-wrap next-section"><p class="eyebrow">SEE WHAT I'VE BUILT</p><h2>Projects are where the learning gets real.</h2><p>Browse the work I've shared publicly on GitHub, automatically pulled into this site.</p><RouterLink class="button button-primary" to="/portfolio">View my work <span aria-hidden="true">↗</span></RouterLink></section>
  </div>
</template>