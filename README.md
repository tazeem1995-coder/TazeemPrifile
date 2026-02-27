# TazeemPrifile
Thank You For Coming Here

html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My‑portfolio · Mohd Tazeem</title>
  <!-- Font Awesome 6 + Google Font Poppins -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    /* ---------- same beautiful glassmorphism styles ---------- */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Poppins', sans-serif;
    }

    body {
      min-height: 100vh;
      background: linear-gradient(145deg, #d4e0ff 0%, #f1e9ff 80%);
      padding: 2rem 1.5rem;
      position: relative;
      display: flex;
      justify-content: center;
    }

    /* floating glass orbs */
    body::before {
      content: '';
      position: fixed;
      width: 280px;
      height: 280px;
      background: rgba(255, 200, 240, 0.25);
      border-radius: 50%;
      top: 5%;
      left: -50px;
      filter: blur(70px);
      z-index: 0;
    }
    body::after {
      content: '';
      position: fixed;
      width: 350px;
      height: 350px;
      background: rgba(170, 210, 255, 0.35);
      border-radius: 50%;
      bottom: 0%;
      right: -30px;
      filter: blur(90px);
      z-index: 0;
    }

    .portfolio-wrapper {
      max-width: 1300px;
      width: 100%;
      position: relative;
      z-index: 10;
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.25);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.3);
      border-radius: 2rem;
      box-shadow: 0 20px 40px -12px rgba(0, 10, 30, 0.2);
      transition: all 0.2s ease;
    }

    .glass-card:hover {
      background: rgba(255, 255, 255, 0.3);
      border-color: rgba(255, 255, 255, 0.5);
    }

    /* navigation */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 1rem 2rem;
      margin-bottom: 2.5rem;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .logo {
      font-size: 1.8rem;
      font-weight: 600;
      letter-spacing: -0.5px;
      background: linear-gradient(130deg, #1e2b5e, #392f6b);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .logo i {
      background: none;
      -webkit-text-fill-color: #3a2f6b;
      margin-right: 4px;
    }

    .nav-links {
      display: flex;
      gap: 2rem;
      align-items: center;
      flex-wrap: wrap;
    }
    .nav-links a {
      text-decoration: none;
      color: #1e2b5e;
      font-weight: 500;
      font-size: 1.1rem;
      transition: 0.2s;
      border-bottom: 2px solid transparent;
      padding-bottom: 4px;
    }
    .nav-links a:hover {
      border-bottom-color: #5b4b9a;
      color: #1f1a3a;
    }
    .hire-nav-btn {
      background: rgba(255, 215, 140, 0.35);
      border: 1px solid rgba(255, 220, 150, 0.7);
      border-radius: 40px;
      padding: 0.5rem 1.5rem !important;
      font-weight: 600;
      backdrop-filter: blur(4px);
    }
    .hire-nav-btn i {
      margin-right: 6px;
    }

    /* hero */
    .hero {
      padding: 2.5rem 2.8rem;
      margin-bottom: 2.5rem;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
    }
    .hero-text h1 {
      font-size: 3.5rem;
      font-weight: 700;
      line-height: 1.2;
      background: linear-gradient(135deg, #141b3b, #312a5c);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .hero-text .tagline {
      font-size: 1.8rem;
      margin: 0.5rem 0 0.8rem;
      color: #23204b;
    }
    .hero-text .tagline i {
      color: #ff8a5c;
      margin-right: 8px;
    }
    .hero-buttons {
      display: flex;
      gap: 1.2rem;
      margin-top: 2rem;
      flex-wrap: wrap;
    }
    .btn {
      padding: 0.9rem 2.2rem;
      border-radius: 50px;
      border: none;
      font-weight: 500;
      font-size: 1.1rem;
      cursor: pointer;
      transition: 0.25s;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      background: rgba(255, 255, 255, 0.5);
      backdrop-filter: blur(6px);
      border: 1px solid rgba(255,255,255,0.7);
      box-shadow: 0 10px 18px -12px #1f1a3a;
      text-decoration: none;
      color: #1e1b38;
    }
    .btn-primary {
      background: rgba(65, 55, 118, 0.7);
      border: 1px solid rgba(255,255,255,0.4);
      color: white;
    }
    .btn-primary i {
      color: #ffd48a;
    }
    .btn:hover {
      transform: translateY(-5px);
      background: rgba(255, 255, 255, 0.75);
      border-color: #b5a7ff;
    }
    .btn-primary:hover {
      background: rgba(80, 65, 145, 0.85);
    }

    /* section headings */
    .section-title {
      font-size: 2.2rem;
      font-weight: 600;
      color: #1d1a3a;
      margin-bottom: 1.8rem;
      display: flex;
      align-items: center;
      gap: 12px;
      border-left: 6px solid #6c5bb5;
      padding-left: 1.2rem;
    }

    /* about */
    .about-text {
      padding: 2rem 2.5rem;
      font-size: 1.2rem;
      line-height: 1.7;
      color: #1d1b30;
      margin-bottom: 2.5rem;
      font-weight: 400;
    }

    /* skills grid */
    .skills-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 1.2rem;
      padding: 1rem 0 2rem 0;
    }
    .skill-item {
      background: rgba(245, 240, 255, 0.3);
      backdrop-filter: blur(4px);
      border: 1px solid rgba(255,255,255,0.3);
      border-radius: 60px;
      padding: 0.8rem 1.6rem;
      text-align: center;
      font-weight: 500;
      color: #1c1936;
      transition: 0.15s;
      box-shadow: 0 4px 10px rgba(0,0,0,0.05);
    }
    .skill-item i {
      margin-right: 8px;
      color: #5d4a9c;
    }

    /* experience / project cards */
    .exp-cards {
      display: flex;
      flex-direction: column;
      gap: 1.8rem;
      margin-bottom: 2.5rem;
    }
    .exp-card {
      padding: 1.8rem 2.2rem;
      background: rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(8px);
      border-radius: 2rem;
      border: 1px solid rgba(255,255,255,0.35);
    }
    .exp-header {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      align-items: baseline;
      margin-bottom: 0.8rem;
    }
    .exp-header h3 {
      font-size: 1.7rem;
      font-weight: 600;
      color: #221f44;
    }
    .exp-date {
      background: rgba(70, 60, 130, 0.2);
      padding: 0.3rem 1.2rem;
      border-radius: 40px;
      font-weight: 500;
      color: #25204b;
    }
    .exp-sub {
      font-weight: 600;
      color: #3a2f62;
      margin-bottom: 1rem;
      font-size: 1.2rem;
    }
    .exp-desc {
      list-style: none;
    }
    .exp-desc li {
      margin-bottom: 0.6rem;
      display: flex;
      gap: 12px;
      align-items: flex-start;
    }
    .exp-desc li i {
      color: #6d5ac9;
      margin-top: 4px;
    }

    /* education & projects */
    .edu-item {
      background: rgba(255,255,255,0.2);
      backdrop-filter: blur(6px);
      border-radius: 1.8rem;
      padding: 1.2rem 2rem;
      margin-bottom: 1rem;
      border: 1px solid rgba(255,255,255,0.3);
    }
    .project-list {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 1.5rem;
      margin: 2rem 0;
    }
    .project-card {
      padding: 1.8rem 1.5rem;
      background: rgba(250, 245, 255, 0.2);
      backdrop-filter: blur(6px);
      border-radius: 2rem;
      border: 1px solid rgba(255,255,255,0.4);
    }

    /* contact + feedback row */
    .contact-feedback {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
      margin: 2.5rem 0;
    }
    .contact-info {
      padding: 2rem;
      background: rgba(255, 255, 255, 0.2);
      backdrop-filter: blur(8px);
      border-radius: 2rem;
    }
    .contact-line {
      display: flex;
      align-items: center;
      gap: 1rem;
      font-size: 1.2rem;
      margin: 1.5rem 0;
    }
    .contact-line i {
      width: 40px;
      height: 40px;
      background: rgba(200, 190, 255, 0.4);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #342b5e;
    }

    /* feedback form */
    .feedback-form {
      padding: 2rem;
      background: rgba(255, 255, 255, 0.25);
      backdrop-filter: blur(8px);
      border-radius: 2rem;
      border: 1px solid rgba(255,255,255,0.4);
    }
    .form-group {
      margin-bottom: 1.4rem;
    }
    .form-group label {
      font-weight: 500;
      display: block;
      margin-bottom: 6px;
      color: #1f1c3a;
    }
    .form-group input, .form-group textarea {
      width: 100%;
      padding: 1rem 1.2rem;
      background: rgba(255, 255, 255, 0.5);
      border: 1px solid rgba(210, 200, 255, 0.7);
      border-radius: 40px;
      font-size: 1rem;
      outline: none;
      backdrop-filter: blur(2px);
    }
    .form-group textarea {
      border-radius: 30px;
      resize: vertical;
    }
    .submit-btn {
      background: rgba(80, 65, 145, 0.8);
      color: white;
      border: none;
      padding: 1rem 2.2rem;
      border-radius: 50px;
      font-size: 1.2rem;
      font-weight: 500;
      cursor: pointer;
      backdrop-filter: blur(4px);
      transition: 0.2s;
      display: flex;
      align-items: center;
      gap: 8px;
    }
    .submit-btn:hover {
      background: rgba(100, 80, 180, 1);
      transform: scale(1.02);
    }

    /* thank you cartoon */
    .thankyou-cartoon {
      text-align: center;
      padding: 2rem 1rem;
      display: none;
      animation: popIn 0.4s cubic-bezier(0.2, 0.9, 0.3, 1.2);
    }
    .cartoon-face {
      font-size: 6rem;
      line-height: 1;
      filter: drop-shadow(0 10px 10px rgba(156, 127, 255, 0.4));
      animation: bounce 2s infinite;
    }
    .speech-bubble {
      background: rgba(255, 255, 255, 0.6);
      backdrop-filter: blur(10px);
      border-radius: 50px 50px 50px 10px;
      padding: 1.2rem 2.2rem;
      display: inline-block;
      font-size: 2rem;
      font-weight: 500;
      margin-top: 1.5rem;
      border: 2px solid white;
    }

    @keyframes popIn {
      0% { opacity: 0; transform: scale(0.3); }
      100% { opacity: 1; transform: scale(1); }
    }
    @keyframes bounce {
      0%,100%{ transform: translateY(0); }
      50%{ transform: translateY(-15px); }
    }

    .footer {
      text-align: center;
      margin-top: 3.5rem;
      padding: 1.5rem;
      color: #332e55;
    }

    @media (max-width: 800px) {
      .contact-feedback { grid-template-columns: 1fr; }
      .hero-text h1 { font-size: 2.5rem; }
    }
  </style>
</head>
<body>
<div class="portfolio-wrapper">

  <!-- Navigation -->
  <nav class="navbar glass-card">
    <div class="logo"><i class="fas fa-cloud-sun"></i> TazeemTech</div>
    <div class="nav-links">
      <a href="#about">About</a>
      <a href="#skills">Skills</a>
      <a href="#contact">Contact</a>
      <a href="#feedback" class="hire-nav-btn"><i class="fas fa-fire"></i> Hire me</a>
    </div>
  </nav>

  <!-- Hero Section -->
  <div class="hero glass-card">
    <div class="hero-text">
      <h1>Mohd Tazeem</h1>
      <div class="tagline"><i class="fas fa-fire"></i> CI/CD Automation 🔥</div>
      <p style="color:#2d2852; max-width: 500px;">DevOps Engineer with 3+ years in cloud, containers, and production support.</p>
      <div class="hero-buttons">
        <a href="#feedback" class="btn btn-primary"><i class="fas fa-handshake"></i> Hire Me 🙌</a>
        <button class="btn" id="downloadResumeBtn"><i class="fas fa-download"></i> Download Resume</button>
      </div>
    </div>
    <div style="font-size: 5rem; opacity:0.5;">⚙️☁️</div>
  </div>

  <!-- About Section -->
  <section id="about">
    <h2 class="section-title"><i class="fas fa-user-astronaut"></i> About me</h2>
    <div class="about-text glass-card">
      <p><strong>DevOps Engineer</strong> with 3+ years of experience in cloud infrastructure, CI/CD automation, containerization, monitoring, and production support in banking and enterprise environments. Skilled in AWS, Docker, Kubernetes, Jenkins, Terraform, Linux administration, and scripting.</p>
    </div>
  </section>

  <!-- Skills Section -->
  <section id="skills">
    <h2 class="section-title"><i class="fas fa-cogs"></i> Technical Skills</h2>
    <div class="skills-grid">
      <!-- from resume -->
      <span class="skill-item"><i class="fab fa-aws"></i> AWS (EC2,S3,IAM,RDS,VPC,CloudWatch)</span>
      <span class="skill-item"><i class="fas fa-code-branch"></i> Jenkins · Git · GitHub</span>
      <span class="skill-item"><i class="fab fa-docker"></i> Docker · Kubernetes</span>
      <span class="skill-item"><i class="fas fa-terraform"></i> Terraform · Ansible</span>
      <span class="skill-item"><i class="fab fa-linux"></i> Linux (RHEL/Ubuntu) · Win Server</span>
      <span class="skill-item"><i class="fas fa-chart-line"></i> Grafana · Kibana · Nagios · AppDynamics</span>
      <span class="skill-item"><i class="fas fa-code"></i> Python · Shell · SQL</span>
      <span class="skill-item"><i class="fas fa-database"></i> Oracle · MySQL · SQL Server</span>
      <span class="skill-item"><i class="fas fa-server"></i> Apache Tomcat</span>
    </div>
  </section>

  <!-- Experience -->
  <section id="experience">
    <h2 class="section-title"><i class="fas fa-briefcase"></i> Experience</h2>
    <div class="exp-cards">
      <div class="exp-card glass-card">
        <div class="exp-header">
          <h3>GlobalLogic</h3>
          <span class="exp-date">June 2023 – Aug 2025</span>
        </div>
        <div class="exp-sub">DevOps Engineer (Production Support) · Gurugram</div>
        <ul class="exp-desc">
          <li><i class="fas fa-circle fa-2xs" style="font-size: 8px; align-self:center;"></i> Managed AWS cloud infrastructure and Linux production servers.</li>
          <li><i class="fas fa-circle fa-2xs" style="font-size: 8px;"></i> Containerized applications using Docker and deployed on Kubernetes clusters.</li>
          <li><i class="fas fa-circle fa-2xs"></i> Built and maintained CI/CD pipelines using Jenkins.</li>
          <li><i class="fas fa-circle fa-2xs"></i> Automated infrastructure provisioning using Terraform and Ansible.</li>
          <li><i class="fas fa-circle fa-2xs"></i> Monitored applications using CloudWatch, Grafana, and Nagios.</li>
          <li><i class="fas fa-circle fa-2xs"></i> Performed root cause analysis (RCA) for production incidents.</li>
        </ul>
      </div>
      <div class="exp-card glass-card">
        <div class="exp-header">
          <h3>MIK Infotech Pvt. Ltd</h3>
          <span class="exp-date">June 2022 – May 2023</span>
        </div>
        <div class="exp-sub">DevOps / Application Support Engineer · Noida</div>
        <ul class="exp-desc">
          <li><i class="fas fa-circle fa-2xs"></i> Supported application deployments using CI/CD pipelines.</li>
          <li><i class="fas fa-circle fa-2xs"></i> Managed Linux-based application servers (Apache Tomcat).</li>
          <li><i class="fas fa-circle fa-2xs"></i> Automated tasks using Python and Shell scripting.</li>
          <li><i class="fas fa-circle fa-2xs"></i> Handled incident and change management using JIRA.</li>
        </ul>
      </div>
    </div>
  </section>

  <!-- Projects & Education combined row (optional) -->
  <div style="display: grid; grid-template-columns: 2fr 1fr; gap: 2rem; margin-bottom: 2rem;">
    <div>
      <h2 class="section-title"><i class="fas fa-rocket"></i> DevOps Projects</h2>
      <div class="project-list">
        <div class="project-card glass-card"><i class="fas fa-docker" style="font-size:2rem; margin-bottom:0.5rem; display:block;"></i> Containerized banking app using Docker + Kubernetes</div>
        <div class="project-card glass-card"><i class="fas fa-jenkins" style="font-size:2rem; margin-bottom:0.5rem;"></i> CI/CD pipeline with Jenkins for automated deployments</div>
        <div class="project-card glass-card"><i class="fas fa-cloud" style="font-size:2rem; margin-bottom:0.5rem;"></i> Provisioned AWS infrastructure using Terraform</div>
        <div class="project-card glass-card"><i class="fas fa-eye" style="font-size:2rem; margin-bottom:0.5rem;"></i> Centralized monitoring & logging (Grafana, Kibana)</div>
      </div>
    </div>
    <div>
      <h2 class="section-title"><i class="fas fa-graduation-cap"></i> Education</h2>
      <div class="edu-item glass-card"><i class="fas fa-university"></i> <strong>M.Sc. Polymer Engineering</strong> · Aligarh Muslim University (2018–2020)</div>
      <div class="edu-item glass-card"><i class="fas fa-university"></i> <strong>B.Sc. Polymer Engineering</strong> · Aligarh Muslim University (2015–2018)</div>
    </div>
  </div>

  <!-- Contact + Feedback (side by side) -->
  <div class="contact-feedback" id="contact">
    <!-- left: contact info -->
    <div class="contact-info glass-card">
      <h2 style="font-size: 2rem; margin-bottom: 1rem;"><i class="fas fa-address-card"></i> Contact</h2>
      <div class="contact-line"><i class="fas fa-phone-alt"></i> +91 95207 12828</div>
      <div class="contact-line"><i class="fas fa-envelope"></i> tazeemmohd182@gmail.com</div>
      <div class="contact-line"><i class="fas fa-map-pin"></i> New Delhi, India</div>
      <div style="margin-top: 2rem;">
        <i class="fab fa-linkedin" style="font-size: 2rem; margin-right: 1rem;"></i>
        <i class="fab fa-github" style="font-size: 2rem;"></i>
      </div>
    </div>

    <!-- right: feedback form + cartoon -->
    <div class="feedback-form glass-card" id="feedback">
      <h2 style="font-size: 2rem; margin-bottom: 1.5rem;"><i class="fas fa-comment-dots"></i> Feedback</h2>
      <!-- form (no EmailJS, just mailto) -->
      <div id="formContainer">
        <form id="feedbackForm">
          <div class="form-group">
            <label><i class="far fa-user"></i> Name</label>
            <input type="text" id="nameInput" placeholder="Your name" required>
          </div>
          <div class="form-group">
            <label><i class="far fa-envelope"></i> Email</label>
            <input type="email" id="emailInput" placeholder="you@example.com" required>
          </div>
          <div class="form-group">
            <label><i class="far fa-comment"></i> Feedback</label>
            <textarea id="feedbackInput" rows="3" placeholder="I'd love to hear your feedback..." required></textarea>
          </div>
          <button type="submit" class="submit-btn"><i class="fas fa-paper-plane"></i> Submit</button>
        </form>
      </div>
      <!-- thank you cartoon (hidden initially) -->
      <div id="thankyouDiv" class="thankyou-cartoon">
        <div class="cartoon-face">
          <span>☁️😊✨</span>
        </div>
        <div class="speech-bubble">
          Thank you! 🙏💫
        </div>
        <p style="margin-top: 1rem; font-size: 1.2rem; opacity:0.8;">Your feedback made my day!</p>
      </div>
    </div>
  </div>

  <!-- footer -->
  <div class="footer glass-card" style="padding: 1.5rem;">
    © 2025 Mohd Tazeem – DevOps Engineer. Built with <i class="fas fa-heart" style="color:#d44c7a;"></i> for recruiters.
  </div>
</div>

<script>
  (function() {
    // ---------- DOWNLOAD RESUME (TXT) ----------
    document.getElementById('downloadResumeBtn').addEventListener('click', function() {
      const resumeText = `MOHD TAZEEM
Phone: +91 9520712828 | Email: tazeemmohd182@gmail.com | New Delhi, India
