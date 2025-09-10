# gpu-work
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>GPU Comparison Hub</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #1c1c1c;
      color: #e0e0e0;
    }
    header {
      background-color: #2a003f; /* dark purple */
      color: white;
      text-align: center;
      padding: 2rem;
    }
    nav {
      display: flex;
      justify-content: center;
      background-color: #333;
      padding: 0.5rem;
      position: sticky;
      top: 0;
      z-index: 100;
    }
    nav a {
      color: #ccc;
      text-decoration: none;
      margin: 0 1rem;
      transition: color 0.3s;
    }
    nav a:hover {
      color: #9a4dff;
    }
    section {
      padding: 3rem;
      max-width: 900px;
      margin: auto;
    }
    .gpu-card {
      background-color: #2e2e2e;
      padding: 1.5rem;
      margin: 1rem 0;
      border-radius: 8px;
      display: flex;
      align-items: center;
      gap: 1rem;
    }
    .gpu-card img {
      width: 120px;
      border-radius: 5px;
    }
    footer {
      background-color: #2a003f;
      text-align: center;
      padding: 1rem;
      color: #aaa;
      margin-top: 2rem;
    }
  </style>
</head>
<body>

  <header>
    <h1>GPU Comparison Hub</h1>
    <p>Find the right GPU for your needs — Gaming, Work, or Everyday Use</p>
  </header>

  <nav>
    <a href="#overview">Overview</a>
    <a href="#nvidia">NVIDIA</a>
    <a href="#amd">AMD</a>
    <a href="#conclusion">Conclusion</a>
  </nav>

  <section id="overview">
    <h2>Overview</h2>
    <p>
      Graphics Processing Units (GPUs) power everything from high-end gaming to 
      scientific research. The two major players are <strong>NVIDIA</strong> and 
      <strong>AMD</strong>, with Intel recently entering the scene. This page 
      compares their strengths and weaknesses so you can make an informed choice.
    </p>
  </section>

  <section id="nvidia">
    <h2>NVIDIA GPUs</h2>
    <div class="gpu-card">
      <img src="https://upload.wikimedia.org/wikipedia/commons/2/21/Nvidia_logo.svg" alt="NVIDIA logo">
      <div>
        <h3>Strengths</h3>
        <ul>
          <li>Excellent ray tracing performance</li>
          <li>Strong AI & machine learning support (CUDA cores)</li>
          <li>Top-end gaming GPUs (RTX 4090, etc.)</li>
        </ul>
        <h3>Weaknesses</h3>
        <ul>
          <li>Generally more expensive</li>
          <li>Less value in mid-range market</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="amd">
    <h2>AMD GPUs</h2>
    <div class="gpu-card">
      <img src="https://upload.wikimedia.org/wikipedia/commons/0/0c/AMD_Logo.svg" alt="AMD logo">
      <div>
        <h3>Strengths</h3>
        <ul>
          <li>Better price-to-performance ratio</li>
          <li>Good power efficiency with RDNA3 architecture</li>
          <li>Competitive in gaming and mid-range builds</li>
        </ul>
        <h3>Weaknesses</h3>
        <ul>
          <li>Ray tracing weaker than NVIDIA</li>
          <li>Less adoption in professional software</li>
        </ul>
      </div>
    </div>
  </section>

  <section id="conclusion">
    <h2>Conclusion</h2>
    <p>
      If you're a <strong>hardcore gamer</strong> or need GPUs for 
      <strong>machine learning & AI</strong>, NVIDIA is the best pick despite 
      higher prices.  
    </p>
    <p>
      If you want the <strong>best value</strong> for gaming and productivity 
      without breaking the bank, <strong>AMD GPUs</strong> are a great choice.  
    </p>
    <p>
      Ultimately, the right GPU depends on your <strong>budget</strong> and 
      <strong>purpose</strong>.
    </p>
  </section>

  <footer>
    <p>© 2025 GPU Comparison Hub | School Project</p>
  </footer>

</body>
</html>
