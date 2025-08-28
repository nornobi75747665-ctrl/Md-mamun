<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Md Mamun – Personal Portfolio</title>
  <meta name="description" content="Personal website/portfolio of Md Mamun" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Noto+Sans+Bengali:wght@400;600;700&display=swap" rel="stylesheet">
  <style>
    /* (আগের স্টাইলগুলো একই রাখা হয়েছে) */
  </style>
</head>
<body>
  <!-- TOP NAV -->
  <nav class="nav">
    <div class="container nav-inner">
      <a href="#home" class="brand">Md Mamun<span class="dot">.</span></a>
      <div class="nav-links">
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#contact">Contact</a>
      </div>
      <a class="btn nav-cta" href="#contact">Hire Me</a>
    </div>
  </nav>

  <!-- HERO -->
  <header id="home" class="hero">
    <div class="container hero-grid">
      <div>
        <h1 class="headline">হাই, আমি <span class="gradient">Md Mamun</span> —
          <br />একজন <span class="gradient">Content Creator</span> & Frontend Learner</h1>
        <p class="sub">এটা আমার পার্সোনাল ওয়েবসাইট। এখানে আমার সম্পর্কে তথ্য, স্কিলস, কাজের নমুনা আর যোগাযোগের উপায় পাবেন। চাইলে এই ফাইলের ভেতরেই টেক্সট/ছবি বদলে নিলেই আপনার নিজের সাইট হয়ে যাবে।</p>
        <div class="cta">
          <a href="#projects" class="btn">See Projects</a>
          <a href="#contact" class="btn ghost">Contact</a>
        </div>
        <div class="socials" style="margin-top:1rem">
          <a class="chip" href="https://www.facebook.com/share/19WF3RFPrD/" target="_blank">Facebook</a>
          <a class="chip" href="https://wa.me/8801894392829" target="_blank">WhatsApp</a>
          <a class="chip" href="mailto:you@example.com">Email</a>
        </div>
      </div>
      <div class="avatar-wrap">
        <div class="glow"></div>
        <img class="avatar" src="https://images.unsplash.com/photo-1527980965255-d3b416303d12?q=80&w=1200&auto=format&fit=crop" alt="Md Mamun photo" />
      </div>
    </div>
  </header>

  <!-- ABOUT -->
  <section id="about">
    <div class="container">
      <h2 class="sec-title">About Me</h2>
      <div class="card">
        <p>আমি একজন কনটেন্ট ক্রিয়েটর/স্টুডেন্ট। ভিডিও এডিটিং, থাম্বনেইল ডিজাইন, আর সোশ্যাল মিডিয়া ম্যানেজমেন্টে আগ্রহী। নতুন কিছু শেখা এবং ছোট ছোট প্রোজেক্টে কাজ করতে ভালো লাগে।</p>
      </div>
    </div>
  </section>

  <!-- SKILLS -->
  <section id="skills">
    <div class="container">
      <h2 class="sec-title">Skills</h2>
      <div class="cards">
        <div class="card">
          <span class="tag">Video Editing</span>
          <h3>CapCut / Premiere Pro</h3>
          <div class="skillbar"><i style="width:75%"></i></div>
        </div>
        <div class="card">
          <span class="tag">Design</span>
          <h3>Canva / Photoshop (basic)</h3>
          <div class="skillbar"><i style="width:65%"></i></div>
        </div>
        <div class="card">
          <span class="tag">Web</span>
          <h3>HTML & CSS (learning)</h3>
          <div class="skillbar"><i style="width:45%"></i></div>
        </div>
      </div>
    </div>
  </section>

  <!-- PROJECTS -->
  <section id="projects">
    <div class="container">
      <h2 class="sec-title">Projects</h2>
      <div class="cards">
        <article class="card">
          <h3>Project Title One</h3>
          <p class="sub">ছোট্ট একটি বর্ণনা—প্রোজেক্টে কী করেছেন, কোন টুল ব্যবহার করেছেন, এবং লিংক।</p>
        </article>
      </div>
    </div>
  </section>

  <!-- CONTACT -->
  <section id="contact">
    <div class="container">
      <h2 class="sec-title">Contact</h2>
      <div class="card contact">
        <div style="opacity:.85">
          <p>অথবা সরাসরি মেসেজ করুন:</p>
          <div class="socials">
            <a class="chip" href="mailto:you@example.com">you@example.com</a>
            <a class="chip" href="https://wa.me/8801894392829" target="_blank">WhatsApp</a>
            <a class="chip" href="https://www.facebook.com/share/19WF3RFPrD/" target="_blank">Facebook</a>
          </div>
        </div>
      </div>
    </div>
  </section>

  <footer>
    <div class="container">
      <div style="display:flex; justify-content:space-between; gap:1rem; flex-wrap:wrap; align-items:center">
        <span>© <span id="year"></span> Md Mamun. All rights reserved.</span>
      </div>
    </div>
  </footer>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>

