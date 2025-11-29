[index.html](https://github.com/user-attachments/files/23832005/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Roy's Portfolio</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    /* General styles */
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      transition: background-color 0.3s, color 0.3s;
    }
    .dark-mode { background-color: #1e1e1e; color: white; }
    .light-mode { background-color: #f0f0f0; color: #333; }

    /* Navbar */
    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px;
      background-color: #4da6ff;
      color: white;
    }
    nav a {
      color: white;
      margin-left: 15px;
      text-decoration: none;
      font-weight: bold;
    }

    /* Hero section */
    .hero {
      text-align: center;
      padding: 60px 20px;
    }
    .hero img {
      border-radius: 50%;
      width: 200px;
      margin-bottom: 20px;
      transition: transform 0.3s;
    }
    .hero img:hover {
      transform: scale(1.1);
    }
    .hero h1 {
      font-size: 36px;
      margin: 10px 0;
    }
    .hero p {
      font-size: 18px;
      margin-bottom: 20px;
    }
    .hero a {
      display: inline-block;
      padding: 10px 20px;
      background-color: #4da6ff;
      color: white;
      border-radius: 8px;
      text-decoration: none;
      transition: background-color 0.3s;
    }
    .hero a:hover { background-color: #3385cc; }

    /* Sections */
    section { padding: 60px 20px; max-width: 800px; margin: 0 auto; }
    h2 { font-size: 28px; margin-bottom: 20px; text-align: center; }
    p { font-size: 18px; margin-bottom: 20px; text-align: center; }

    /* Dark/Light mode button */
    .mode-toggle {
      cursor: pointer;
      padding: 8px 15px;
      background: white;
      color: #4da6ff;
      border: none;
      border-radius: 8px;
      font-weight: bold;
      transition: background 0.3s, color 0.3s;
    }
    .mode-toggle:hover { background: #4da6ff; color: white; }

  </style>
</head>
<body class="dark-mode">

  <!-- Navbar -->
  <nav>
    <div>Roy's Portfolio</div>
    <div>
      <a href="#about">About</a>
      <a href="#goals">Goals</a>
      <a href="#contact">Contact</a>
      <button class="mode-toggle" onclick="toggleMode()">Toggle Mode</button>
    </div>
  </nav>

  <!-- Hero Section -->
  <div class="hero">
    <img src="https://picsum.photos/300" alt="Profile photo">
    <h1>Hello, I'm Roy!</h1>
    <p>I'm learning coding and aiming to earn $10k/month!</p>
    <a href="https://youtube.com" target="_blank"><i class="fa-brands fa-youtube"></i> My Favorite Site</a>
  </div>

  <!-- About Section -->
  <section id="about">
    <h2>About Me</h2>
    <p>I'm Roy, starting my coding journey. I love building websites, learning new tech, and solving problems creatively.</p>
  </section>

  <!-- Goals Section -->
  <section id="goals">
    <h2>My Goals</h2>
    <p>Learn full-stack development, become a professional freelancer, build projects, and earn $10k/month.</p>
  </section>

  <!-- Contact Section -->
  <section id="contact">
    <h2>Contact Me</h2>
    <p>Email: roy@example.com</p>
    <p>LinkedIn: <a href="#">linkedin.com/in/roy</a></p>
  </section>

  <!-- JS for dark/light mode -->
  <script>
    function toggleMode() {
      document.body.classList.toggle('dark-mode');
      document.body.classList.toggle('light-mode');
    }
  </script>

</body>
</html>
