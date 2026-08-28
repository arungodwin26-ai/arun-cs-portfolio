<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Arun C.S. | Infection Control Nurse Officer</title>
  <meta name="description" content="Professional portfolio of Arun C.S. - Infection Control Nurse Officer, B.Sc. Nursing, MBA Hospital Management." />
  
  <!-- Google Fonts & Font Awesome Icons -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <style>
    :root {
      --primary: #0284c7;       /* Medical Ocean Blue */
      --primary-dark: #0369a1;
      --secondary: #0d9488;     /* Clinical Teal */
      --accent: #10b981;        /* Safety Emerald */
      --bg: #f8fafc;
      --surface: #ffffff;
      --surface-glass: rgba(255, 255, 255, 0.88);
      --text: #0f172a;
      --text-muted: #64748b;
      --border: #e2e8f0;
      --card-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.05), 0 8px 10px -6px rgba(15, 23, 42, 0.03);
      --radius: 16px;
      --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }

    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      scroll-behavior: smooth;
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      overflow-x: hidden;
    }

    /* Scroll Animation Base */
    .reveal {
      opacity: 0;
      transform: translateY(30px);
      transition: all 0.7s cubic-bezier(0.2, 0.8, 0.2, 1);
    }

    .reveal.active {
      opacity: 1;
      transform: translateY(0);
    }

    /* Container */
    .container {
      max-width: 1140px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Header & Navigation */
    header {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 1000;
      background: var(--surface-glass);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(226, 232, 240, 0.8);
      transition: var(--transition);
    }

    .nav-container {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 72px;
    }

    .logo {
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--primary-dark);
      text-decoration: none;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .logo-badge {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #fff;
      padding: 5px 10px;
      border-radius: 8px;
      font-size: 0.85rem;
      box-shadow: 0 2px 8px rgba(2, 132, 199, 0.3);
    }

    .nav-links {
      display: flex;
      gap: 28px;
      list-style: none;
      align-items: center;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--text-muted);
      font-weight: 500;
      font-size: 0.95rem;
      transition: var(--transition);
      position: relative;
    }

    .nav-links a::after {
      content: '';
      position: absolute;
      width: 0;
      height: 2px;
      bottom: -4px;
      left: 0;
      background: var(--primary);
      transition: var(--transition);
    }

    .nav-links a:hover::after,
    .nav-links a.active::after {
      width: 100%;
    }

    .nav-links a:hover {
      color: var(--primary);
    }

    .btn-nav {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: white !important;
      padding: 9px 20px;
      border-radius: 30px;
      font-weight: 600;
      box-shadow: 0 4px 14px rgba(2, 132, 199, 0.25);
    }

    .btn-nav::after {
      display: none !important;
    }

    .btn-nav:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 20px rgba(2, 132, 199, 0.35);
    }

    .menu-btn {
      display: none;
      background: none;
      border: none;
      font-size: 1.4rem;
      color: var(--text);
      cursor: pointer;
    }

    /* Hero Section */
    .hero {
      padding: 140px 0 80px;
      background: radial-gradient(circle at 85% 20%, rgba(2, 132, 199, 0.1) 0%, transparent 50%),
                  radial-gradient(circle at 15% 80%, rgba(13, 148, 136, 0.1) 0%, transparent 50%);
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 48px;
      align-items: center;
    }

    .badge-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      background: rgba(2, 132, 199, 0.1);
      color: var(--primary-dark);
      padding: 6px 16px;
      border-radius: 30px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 20px;
      border: 1px solid rgba(2, 132, 199, 0.2);
    }

    .badge-pulse {
      width: 8px;
      height: 8px;
      background-color: var(--accent);
      border-radius: 50%;
      box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
      animation: pulse 1.8s infinite;
    }

    @keyframes pulse {
      0% {
        transform: scale(0.95);
        box-shadow: 0 0 0 0 rgba(16, 185, 129, 0.7);
      }
      70% {
        transform: scale(1);
        box-shadow: 0 0 0 8px rgba(16, 185, 129, 0);
      }
      100% {
        transform: scale(0.95);
        box-shadow: 0 0 0 0 rgba(16, 185, 129, 0);
      }
    }

    .hero-name {
      font-size: 3.2rem;
      font-weight: 800;
      line-height: 1.15;
      color: #0f172a;
      margin-bottom: 12px;
    }

    .hero-name span {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .dynamic-role {
      font-size: 1.35rem;
      font-weight: 600;
      color: var(--primary-dark);
      margin-bottom: 20px;
      min-height: 32px;
    }

    .typing-cursor {
      display: inline-block;
      width: 2px;
      height: 1.2rem;
      background-color: var(--primary);
      margin-left: 4px;
      animation: blink 0.8s infinite;
      vertical-align: middle;
    }

    @keyframes blink {
      0%, 100% { opacity: 1; }
      50% { opacity: 0; }
    }

    .hero-subtitle {
      font-size: 1.05rem;
      color: var(--text-muted);
      margin-bottom: 30px;
      max-width: 520px;
    }

    .hero-cta {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-bottom: 36px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 12px 24px;
      border-radius: 12px;
      font-weight: 600;
      text-decoration: none;
      transition: var(--transition);
      font-size: 0.95rem;
    }

    .btn-primary {
      background: var(--primary);
      color: #fff;
      box-shadow: 0 4px 14px rgba(2, 132, 199, 0.25);
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(2, 132, 199, 0.35);
    }

    .btn-outline {
      background: #fff;
      color: var(--text);
      border: 1px solid var(--border);
    }

    .btn-outline:hover {
      border-color: var(--primary);
      color: var(--primary);
      transform: translateY(-3px);
    }

    .btn-whatsapp {
      background: #25d366;
      color: #fff;
      box-shadow: 0 4px 14px rgba(37, 211, 102, 0.25);
    }

    .btn-whatsapp:hover {
      background: #20ba59;
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(37, 211, 102, 0.35);
    }

    .hero-image-wrapper {
      position: relative;
      display: flex;
      justify-content: center;
    }

    .hero-card-box {
      width: 100%;
      max-width: 350px;
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 20px;
      border-radius: 24px;
      box-shadow: var(--card-shadow);
      position: relative;
    }

    .avatar-img {
      width: 100%;
      height: 320px;
      object-fit: cover;
      border-radius: 18px;
      background: #e2e8f0;
      display: block;
      transition: transform 0.5s ease;
    }

    .hero-card-box:hover .avatar-img {
      transform: scale(1.02);
    }

    /* Floating Badges with gentle floating animation */
    .floating-badge {
      position: absolute;
      background: #fff;
      border: 1px solid var(--border);
      padding: 10px 16px;
      border-radius: 14px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.08);
      display: flex;
      align-items: center;
      gap: 12px;
      animation: float 4s ease-in-out infinite;
    }

    .floating-badge.b1 {
      top: -10px;
      right: -10px;
      animation-delay: 0s;
    }

    .floating-badge.b2 {
      bottom: -15px;
      left: -10px;
      animation-delay: 2s;
    }

    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }

    .floating-badge i {
      font-size: 1.3rem;
      color: var(--primary);
    }

    .floating-badge .title {
      font-size: 0.75rem;
      color: var(--text-muted);
      text-transform: uppercase;
      font-weight: 700;
    }

    .floating-badge .value {
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--text);
    }

    /* Section Headings */
    .section-header {
      text-align: center;
      max-width: 650px;
      margin: 0 auto 50px;
    }

    .section-tag {
      font-size: 0.85rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 1.5px;
      color: var(--primary);
      margin-bottom: 8px;
      display: inline-block;
    }

    .section-title {
      font-size: 2.2rem;
      font-weight: 800;
      color: #0f172a;
    }

    /* Stats Strip */
    .stats-strip {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 18px;
      margin-top: 45px;
    }

    .stat-card {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 22px;
      border-radius: var(--radius);
      box-shadow: var(--card-shadow);
      text-align: center;
      transition: var(--transition);
    }

    .stat-card:hover {
      transform: translateY(-4px);
      border-color: var(--primary);
    }

    .stat-card h3 {
      font-size: 1.8rem;
      color: var(--primary);
      font-weight: 800;
      margin-bottom: 4px;
    }

    .stat-card p {
      color: var(--text-muted);
      font-size: 0.9rem;
      font-weight: 500;
    }

    /* About Section */
    section {
      padding: 90px 0;
    }

    .about-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 40px;
      box-shadow: var(--card-shadow);
    }

    .about-text {
      font-size: 1.05rem;
      color: #334155;
      margin-bottom: 20px;
    }

    .highlights-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .highlight-card {
      background: #f8fafc;
      border: 1px solid var(--border);
      padding: 22px;
      border-radius: 12px;
      transition: var(--transition);
    }

    .highlight-card:hover {
      border-color: var(--primary);
      transform: translateY(-4px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.04);
    }

    .highlight-card i {
      font-size: 1.5rem;
      color: var(--primary);
      margin-bottom: 12px;
    }

    .highlight-card h4 {
      font-size: 1.1rem;
      margin-bottom: 6px;
    }

    .highlight-card p {
      font-size: 0.9rem;
      color: var(--text-muted);
    }

    /* Experience */
    .experience-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 36px;
      box-shadow: var(--card-shadow);
      margin-bottom: 30px;
    }

    .exp-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      margin-bottom: 24px;
      flex-wrap: wrap;
      gap: 12px;
    }

    .exp-title {
      font-size: 1.4rem;
      font-weight: 700;
    }

    .exp-badge {
      background: rgba(13, 148, 136, 0.1);
      color: var(--secondary);
      padding: 6px 14px;
      border-radius: 20px;
      font-size: 0.85rem;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .responsibilities-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 16px;
    }

    .resp-item {
      display: flex;
      align-items: flex-start;
      gap: 12px;
      background: #f8fafc;
      padding: 15px;
      border-radius: 10px;
      font-size: 0.95rem;
      color: #334155;
      border: 1px solid transparent;
      transition: var(--transition);
    }

    .resp-item:hover {
      border-color: var(--border);
      transform: translateX(4px);
    }

    .resp-item i {
      color: var(--accent);
      margin-top: 3px;
    }

    /* Two Column Sections */
    .two-column {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 30px;
    }

    .card-list {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .item-card {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 24px;
      border-radius: var(--radius);
      box-shadow: var(--card-shadow);
      transition: var(--transition);
    }

    .item-card:hover {
      border-color: var(--primary);
      transform: translateY(-3px);
    }

    .item-card h4 {
      font-size: 1.15rem;
      font-weight: 700;
      margin-bottom: 4px;
    }

    .item-card .subtitle {
      font-size: 0.9rem;
      color: var(--primary-dark);
      font-weight: 600;
      margin-bottom: 8px;
    }

    /* Skill Badges */
    .skills-wrapper {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 16px;
    }

    .skill-pill {
      background: var(--surface);
      border: 1px solid var(--border);
      padding: 10px 18px;
      border-radius: 30px;
      font-size: 0.95rem;
      font-weight: 600;
      color: #334155;
      display: flex;
      align-items: center;
      gap: 8px;
      box-shadow: 0 2px 4px rgba(0,0,0,0.02);
      transition: var(--transition);
      cursor: default;
    }

    .skill-pill:hover {
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #fff;
      border-color: transparent;
      transform: translateY(-3px);
      box-shadow: 0 6px 14px rgba(2, 132, 199, 0.25);
    }

    .skill-pill i {
      color: var(--secondary);
      transition: color 0.3s ease;
    }

    .skill-pill:hover i {
      color: #fff;
    }

    /* Contact Cards */
    .contact-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 20px;
    }

    .contact-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      padding: 28px 20px;
      text-align: center;
      box-shadow: var(--card-shadow);
      transition: var(--transition);
      text-decoration: none;
      color: inherit;
    }

    .contact-card:hover {
      border-color: var(--primary);
      transform: translateY(-6px);
      box-shadow: 0 12px 24px rgba(0,0,0,0.06);
    }

    .contact-card i {
      font-size: 2.2rem;
      color: var(--primary);
      margin-bottom: 14px;
      transition: transform 0.3s ease;
    }

    .contact-card:hover i {
      transform: scale(1.15);
    }

    .contact-card h4 {
      font-size: 1.1rem;
      margin-bottom: 6px;
    }

    .contact-card p {
      font-size: 0.9rem;
      color: var(--text-muted);
      word-break: break-word;
    }

    /* Footer */
    footer {
      background: #0f172a;
      color: #94a3b8;
      padding: 40px 0 30px;
      text-align: center;
      font-size: 0.9rem;
    }

    .footer-socials {
      display: flex;
      justify-content: center;
      gap: 16px;
      margin-bottom: 20px;
    }

    .footer-socials a {
      color: #fff;
      background: #1e293b;
      width: 44px;
      height: 44px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      text-decoration: none;
      transition: var(--transition);
    }

    .footer-socials a:hover {
      background: var(--primary);
      transform: translateY(-3px);
    }

    /* Mobile view adjustments */
    @media (max-width: 900px) {
      .hero-grid {
        grid-template-columns: 1fr;
        text-align: center;
      }
      .hero-subtitle {
        margin-left: auto;
        margin-right: auto;
      }
      .hero-cta {
        justify-content: center;
      }
      .stats-strip {
        grid-template-columns: repeat(2, 1fr);
      }
      .two-column {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 768px) {
      .nav-links {
        display: none;
        position: absolute;
        top: 72px;
        left: 0;
        width: 100%;
        background: #fff;
        flex-direction: column;
        padding: 24px;
        border-bottom: 1px solid var(--border);
      }
      .nav-links.show {
        display: flex;
      }
      .menu-btn {
        display: block;
      }
      .hero-name {
        font-size: 2.4rem;
      }
    }
  </style>
</head>
<body>

  <!-- Navigation -->
  <header>
    <div class="container nav-container">
      <a href="#home" class="logo">
        <span class="logo-badge">ICN</span> ARUN C.S.
      </a>
      <button class="menu-btn" id="menuToggle" aria-label="Toggle Menu">
        <i class="fa-solid fa-bars"></i>
      </button>
      <ul class="nav-links" id="navLinks">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#education">Education</a></li>
        <li><a href="#skills">Competencies</a></li>
        <li><a href="#contact" class="btn-nav">Contact Me</a></li>
      </ul>
    </div>
  </header>

  <!-- Hero Section -->
  <section class="hero" id="home">
    <div class="container">
      <div class="hero-grid">
        <div class="reveal">
          <div class="badge-pill">
            <span class="badge-pulse"></span> Infection Prevention & Patient Safety
          </div>
          <!-- Single clean header -->
          <h1 class="hero-name">ARUN C.S.</h1>
          
          <!-- Animated typing subtitle -->
          <div class="dynamic-role">
            <span id="typewriter"></span><span class="typing-cursor"></span>
          </div>

          <p class="hero-subtitle">
            B.Sc. Nursing | MBA Hospital Management (Pursuing). Committed to hospital infection surveillance, biomedical waste management, clinical audits, and healthcare quality standards.
          </p>

          <div class="hero-cta">
            <a href="#contact" class="btn btn-primary">
              <i class="fa-regular fa-envelope"></i> Get in Touch
            </a>
            <a href="https://wa.me/918525954967" target="_blank" class="btn btn-whatsapp">
              <i class="fa-brands fa-whatsapp"></i> WhatsApp
            </a>
            <a href="#experience" class="btn btn-outline">
              <i class="fa-solid fa-briefcase"></i> View Experience
            </a>
          </div>
        </div>

        <div class="hero-image-wrapper reveal">
          <div class="hero-card-box">
            <img src="assets/profile.jpg" onerror="this.src='https://images.unsplash.com/photo-1579684385127-1ef15d508118?w=600&auto=format&fit=crop&q=80'" alt="Arun C.S." class="avatar-img" />
            
            <div class="floating-badge b1">
              <i class="fa-solid fa-user-doctor"></i>
              <div>
                <div class="title">Current Role</div>
                <div class="value">ICN Officer</div>
              </div>
            </div>

            <div class="floating-badge b2">
              <i class="fa-solid fa-hand-holding-medical"></i>
              <div>
                <div class="title">Focus</div>
                <div class="value">Patient Safety</div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Quick Stats -->
      <div class="stats-strip reveal">
        <div class="stat-card">
          <h3>ICN</h3>
          <p>Clinical Officer</p>
        </div>
        <div class="stat-card">
          <h3>B.Sc.</h3>
          <p>Nursing</p>
        </div>
        <div class="stat-card">
          <h3>MBA</h3>
          <p>Hospital Management</p>
        </div>
        <div class="stat-card">
          <h3>100%</h3>
          <p>Audit & Safety</p>
        </div>
      </div>
    </div>
  </section>

  <!-- About Section -->
  <section id="about">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">About Me</span>
        <h2 class="section-title">Driving Clinical Standards & Safety</h2>
      </div>

      <div class="about-box reveal">
        <p class="about-text">
          I am a dedicated nursing professional currently working as an <strong>Infection Control Nurse (ICN)</strong>. I have completed my <strong>Bachelor of Science in Nursing (B.Sc. Nursing)</strong> and am pursuing an <strong>MBA in Hospital Management</strong> to integrate clinical safety protocols with strategic hospital operations and quality governance.
        </p>
        <p class="about-text">
          My primary focus includes hospital infection surveillance, Healthcare-Associated Infection (HAI) tracking, biomedical waste compliance audits, hand hygiene monitoring, staff clinical education, and patient safety initiatives.
        </p>

        <div class="highlights-grid">
          <div class="highlight-card">
            <i class="fa-solid fa-virus-slash"></i>
            <h4>Infection Prevention</h4>
            <p>Active surveillance, HAI tracking, and outbreak mitigation protocols across hospital units.</p>
          </div>
          <div class="highlight-card">
            <i class="fa-solid fa-hospital-user"></i>
            <h4>Patient Safety</h4>
            <p>Advocating universal precautions, surgical safety checklists, and safe clinical practices.</p>
          </div>
          <div class="highlight-card">
            <i class="fa-solid fa-clipboard-check"></i>
            <h4>Quality & Audits</h4>
            <p>Ensuring compliance with healthcare quality standards, audits, and documentation.</p>
          </div>
          <div class="highlight-card">
            <i class="fa-solid fa-chalkboard-user"></i>
            <h4>Staff Training</h4>
            <p>Conducting training modules on hand hygiene, biomedical waste segregation, and spill safety.</p>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Experience Section -->
  <section id="experience" style="background: #f1f5f9;">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Clinical Practice</span>
        <h2 class="section-title">Professional Experience</h2>
      </div>

      <div class="experience-card reveal">
        <div class="exp-header">
          <div>
            <h3 class="exp-title">Infection Control Nurse (ICN)</h3>
            <span style="color: var(--text-muted); font-weight: 500;">Hospital Infection Prevention & Control Team</span>
          </div>
          <span class="exp-badge"><i class="fa-solid fa-circle-check"></i> Active Role</span>
        </div>

        <div class="responsibilities-grid">
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Hospital-wide Healthcare-Associated Infection (HAI) Surveillance</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Hand Hygiene Compliance Monitoring & Observational Audits</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Biomedical Waste (BMW) Management & Segregation Audits</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Routine Infection Control Rounds across ICUs, OTs & Wards</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>CNE / Staff Clinical Education and Skill Workshops</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Spill Management Protocol & Emergency Kit Preparedness</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Clinical Documentation, Reporting & Audit Presentation</span>
          </div>
          <div class="resp-item">
            <i class="fa-solid fa-check"></i>
            <span>Continuous Quality Improvement & Patient Safety Advocacy</span>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Education & Certifications -->
  <section id="education">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Qualifications</span>
        <h2 class="section-title">Education & Certifications</h2>
      </div>

      <div class="two-column">
        <!-- Education -->
        <div class="reveal">
          <h3 style="margin-bottom: 20px; display: flex; align-items: center; gap: 10px;">
            <i class="fa-solid fa-graduation-cap" style="color: var(--primary);"></i> Academic Degrees
          </h3>
          <div class="card-list">
            <div class="item-card">
              <h4>MBA – Hospital Management</h4>
              <div class="subtitle">Postgraduate Degree (Pursuing)</div>
              <p style="color: var(--text-muted); font-size: 0.9rem;">
                Focusing on healthcare administration, hospital operations, quality management, and leadership.
              </p>
            </div>
            <div class="item-card">
              <h4>Bachelor of Science in Nursing (B.Sc. Nursing)</h4>
              <div class="subtitle">Completed Degree</div>
              <p style="color: var(--text-muted); font-size: 0.9rem;">
                Comprehensive clinical training in nursing practices, patient assessment, infection prevention, and acute care.
              </p>
            </div>
          </div>
        </div>

        <!-- Certifications -->
        <div class="reveal">
          <h3 style="margin-bottom: 20px; display: flex; align-items: center; gap: 10px;">
            <i class="fa-solid fa-certificate" style="color: var(--secondary);"></i> Credentials & Training
          </h3>
          <div class="card-list">
            <div class="item-card">
              <h4>Nursing Registration Certificate</h4>
              <div class="subtitle">State Nursing Council</div>
              <p style="color: var(--text-muted); font-size: 0.9rem;">Registered Nurse practitioner.</p>
            </div>
            <div class="item-card">
              <h4>Infection Control & Prevention Training</h4>
              <div class="subtitle">Specialized Certification</div>
              <p style="color: var(--text-muted); font-size: 0.9rem;">Advanced training in surveillance, hygiene monitoring, and aseptic technique.</p>
            </div>
            <div class="item-card">
              <h4>NABH & Quality Improvement Training</h4>
              <div class="subtitle">Accreditation Standards</div>
              <p style="color: var(--text-muted); font-size: 0.9rem;">Continuing Nursing Education (CNE) & Hospital Compliance Workshops.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- Skills & Technical Tools -->
  <section id="skills" style="background: #f8fafc;">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Competencies</span>
        <h2 class="section-title">Core Skills & Tools</h2>
      </div>

      <div style="margin-bottom: 40px;" class="reveal">
        <h3 style="margin-bottom: 16px; font-size: 1.2rem; color: #1e293b;">Clinical & Healthcare Expertise</h3>
        <div class="skills-wrapper">
          <div class="skill-pill"><i class="fa-solid fa-shield-halved"></i> Infection Prevention & Control</div>
          <div class="skill-pill"><i class="fa-solid fa-hands-bubbles"></i> Hand Hygiene Monitoring</div>
          <div class="skill-pill"><i class="fa-solid fa-trash-can"></i> Biomedical Waste Management</div>
          <div class="skill-pill"><i class="fa-solid fa-magnifying-glass-chart"></i> Clinical Surveillance</div>
          <div class="skill-pill"><i class="fa-solid fa-heart-pulse"></i> Patient Safety Protocols</div>
          <div class="skill-pill"><i class="fa-solid fa-clipboard-list"></i> Hospital Compliance Audits</div>
          <div class="skill-pill"><i class="fa-solid fa-file-medical"></i> Healthcare Documentation</div>
          <div class="skill-pill"><i class="fa-solid fa-chalkboard-user"></i> Clinical Staff Training</div>
          <div class="skill-pill"><i class="fa-solid fa-hospital"></i> Hospital Administration</div>
        </div>
      </div>

      <div class="reveal">
        <h3 style="margin-bottom: 16px; font-size: 1.2rem; color: #1e293b;">Digital & Office Tools</h3>
        <div class="skills-wrapper">
          <div class="skill-pill"><i class="fa-solid fa-file-word"></i> Microsoft Word</div>
          <div class="skill-pill"><i class="fa-solid fa-file-excel"></i> Microsoft Excel</div>
          <div class="skill-pill"><i class="fa-solid fa-file-powerpoint"></i> Microsoft PowerPoint</div>
          <div class="skill-pill"><i class="fa-solid fa-table"></i> Google Sheets & Forms</div>
          <div class="skill-pill"><i class="fa-solid fa-chart-pie"></i> Audit Reporting & Documentation</div>
        </div>
      </div>
    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" style="background: #f1f5f9;">
    <div class="container">
      <div class="section-header reveal">
        <span class="section-tag">Get in Touch</span>
        <h2 class="section-title">Connect With Me</h2>
      </div>

      <div class="contact-grid reveal">
        <a href="tel:+918525954967" class="contact-card">
          <i class="fa-solid fa-phone"></i>
          <h4>Call Me</h4>
          <p>+91 85259 54967</p>
        </a>

        <a href="https://wa.me/918525954967" target="_blank" class="contact-card">
          <i class="fa-brands fa-whatsapp"></i>
          <h4>WhatsApp</h4>
          <p>+91 85259 54967</p>
        </a>

        <a href="mailto:arungodwin26@gmail.com" class="contact-card">
          <i class="fa-regular fa-envelope"></i>
          <h4>Email</h4>
          <p>arungodwin26@gmail.com</p>
        </a>

        <a href="https://www.instagram.com/ms.arun.c.s" target="_blank" class="contact-card">
          <i class="fa-brands fa-instagram"></i>
          <h4>Instagram</h4>
          <p>@ms.arun.c.s</p>
        </a>

        <div class="contact-card">
          <i class="fa-solid fa-location-dot"></i>
          <h4>Location</h4>
          <p>Kanyakumari, Tamil Nadu, India</p>
        </div>
      </div>
    </div>
  </section>

  <!-- Footer -->
  <footer>
    <div class="container">
      <div class="footer-socials">
        <a href="https://wa.me/918525954967" target="_blank" aria-label="WhatsApp"><i class="fa-brands fa-whatsapp"></i></a>
        <a href="mailto:arungodwin26@gmail.com" aria-label="Email"><i class="fa-regular fa-envelope"></i></a>
        <a href="https://www.instagram.com/ms.arun.c.s" target="_blank" aria-label="Instagram"><i class="fa-brands fa-instagram"></i></a>
      </div>
      <p>© 2026 <strong>ARUN C.S.</strong> | Infection Control Nurse Officer | All rights reserved.</p>
    </div>
  </footer>

  <!-- Script for Animations & Interactivity -->
  <script>
    // 1. Mobile navigation toggle
    const menuToggle = document.getElementById('menuToggle');
    const navLinks = document.getElementById('navLinks');

    menuToggle.addEventListener('click', () => {
      navLinks.classList.toggle('show');
    });

    document.querySelectorAll('.nav-links a').forEach(link => {
      link.addEventListener('click', () => {
        navLinks.classList.remove('show');
      });
    });

    // 2. Typewriter Effect for Roles
    const roles = [
      "Infection Control Nurse (ICN)",
      "B.Sc. Nursing Professional",
      "MBA in Hospital Management",
      "Healthcare Quality & Audit Advocate"
    ];

    let roleIndex = 0;
    let charIndex = 0;
    let isDeleting = false;
    const typewriterElement = document.getElementById("typewriter");

    function typeEffect() {
      const currentRole = roles[roleIndex];
      
      if (isDeleting) {
        typewriterElement.textContent = currentRole.substring(0, charIndex - 1);
        charIndex--;
      } else {
        typewriterElement.textContent = currentRole.substring(0, charIndex + 1);
        charIndex++;
      }

      let typingSpeed = isDeleting ? 40 : 80;

      if (!isDeleting && charIndex === currentRole.length) {
        typingSpeed = 1800; // Pause at end of text
        isDeleting = true;
      } else if (isDeleting && charIndex === 0) {
        isDeleting = false;
        roleIndex = (roleIndex + 1) % roles.length;
        typingSpeed = 400; // Pause before typing new text
      }

      setTimeout(typeEffect, typingSpeed);
    }

    // Start typewriter
    document.addEventListener("DOMContentLoaded", typeEffect);

    // 3. Scroll Reveal Animation
    function revealOnScroll() {
      const reveals = document.querySelectorAll(".reveal");
      const windowHeight = window.innerHeight;
      const revealPoint = 100;

      reveals.forEach(element => {
        const revealTop = element.getBoundingClientRect().top;
        if (revealTop < windowHeight - revealPoint) {
          element.classList.add("active");
        }
      });
    }

    window.addEventListener("scroll", revealOnScroll);
    revealOnScroll(); // Trigger initial check
  </script>
</body>
</html>
