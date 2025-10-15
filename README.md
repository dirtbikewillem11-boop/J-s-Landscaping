<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>J’s Landscaping | Anywhere, Anytime</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Poppins", sans-serif;
    }

    body {
      color: #333;
      background-color: #fff;
      scroll-behavior: smooth;
    }

    header {
      background: linear-gradient(90deg, #2e7d32, #66bb6a);
      color: white;
      text-align: center;
      padding: 80px 20px;
    }

    header h1 {
      font-size: 2.8em;
      letter-spacing: 1px;
    }

    header p {
      font-size: 1.2em;
      margin-top: 10px;
      opacity: 0.9;
    }

    nav {
      position: sticky;
      top: 0;
      background-color: white;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
      z-index: 10;
    }

    nav ul {
      list-style: none;
      display: flex;
      justify-content: center;
      gap: 30px;
      padding: 15px 0;
    }

    nav a {
      text-decoration: none;
      color: #2e7d32;
      font-weight: 600;
      transition: color 0.2s;
    }

    nav a:hover {
      color: #1b5e20;
    }

    section {
      padding: 70px 20px;
      max-width: 1000px;
      margin: auto;
      text-align: center;
    }

    h2 {
      color: #2e7d32;
      margin-bottom: 20px;
      font-size: 2em;
    }

    p {
      line-height: 1.6;
      color: #555;
      margin-bottom: 20px;
    }

    .services {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
      margin-top: 30px;
    }

    .service {
      background-color: #f9f9f9;
      border-radius: 8px;
      padding: 20px;
      box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
      transition: transform 0.2s, box-shadow 0.2s;
    }

    .service:hover {
      transform: translateY(-5px);
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    }

    .gallery img {
      width: 100%;
      max-width: 300px;
      border-radius: 8px;
      margin: 10px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }

    .gallery img:hover {
      transform: scale(1.05);
    }

    footer {
      background-color: #2e7d32;
      color: white;
      padding: 30px 20px;
      text-align: center;
      margin-top: 40px;
    }

    footer a {
      color: #a5d6a7;
      text-decoration: none;
    }

    footer a:hover {
      text-decoration: underline;
    }
  </style>
</head>
<body>

  <header>
    <h1>J’s Landscaping</h1>
    <p>Anywhere, Anytime</p>
  </header>

  <nav>
    <ul>
      <li><a href="#home">Home</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#gallery">Gallery</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>

  <section id="home">
    <h2>Welcome to J’s Landscaping</h2>
    <p>We bring your outdoor vision to life — whether it’s a perfectly manicured lawn, fresh garden design, or full property makeover. At J’s Landscaping, we take pride in every detail, delivering professional results <b>anywhere, anytime.</b></p>
  </section>

  <section id="services">
    <h2>Our Services</h2>
    <div class="services">
      <div class="service">
        <h3>Lawn Care</h3>
        <p>Regular mowing, edging, and cleanup to keep your yard looking fresh and healthy.</p>
      </div>
      <div class="service">
        <h3>Landscape Design</h3>
        <p>Custom garden and property layouts built to match your space and vision.</p>
      </div>
      <div class="service">
        <h3>Yard Cleanup</h3>
        <p>We’ll remove leaves, debris, and overgrowth to restore your property’s beauty.</p>
      </div>
    </div>
  </section>

  <section id="gallery">
    <h2>Gallery</h2>
    <p>Take a look at some of our recent work.</p>
    <div class="gallery">
      <img src="https://images.unsplash.com/photo-1590490360182-6634b1f9b7ba?auto=format&fit=crop&w=600&q=60" alt="Lawn">
      <img src="https://images.unsplash.com/photo-1600585154340-be6161a56a0c?auto=format&fit=crop&w=600&q=60" alt="Garden">
      <img src="https://images.unsplash.com/photo-1617137968427-85924b6b93b1?auto=format&fit=crop&w=600&q=60" alt="Landscaping">
    </div>
  </section>

  <section id="contact">
    <h2>Contact Us</h2>
    <p>Ready to transform your yard? Get in touch today!</p>
    <p><strong>Phone:</strong> (555) 123-4567<br>
       <strong>Email:</strong> info@jslandscaping.com</p>
  </section>

  <footer>
    <p>© 2025 J’s Landscaping | Anywhere, Anytime</p>
    <p><a href="#home">Back to top</a></p>
  </footer>

</body>
</html>
