
<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My little space</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #f3eee5;
      color: #514237;
      font-family: Georgia, serif;
    }

    header {
      padding: 30px 8%;
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid #ded3c5;
    }

    header a {
      color: #514237;
      text-decoration: none;
      font-size: 13px;
      margin-left: 25px;
    }

    .hero {
      min-height: 75vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 10%;
    }

    .small {
      text-transform: uppercase;
      letter-spacing: 4px;
      font-size: 11px;
      color: #a38c76;
      margin-bottom: 25px;
    }

    h1 {
      font-size: clamp(48px, 9vw, 100px);
      font-weight: normal;
      line-height: 1.05;
      max-width: 800px;
    }

    h1 span {
      color: #a38c76;
      font-style: italic;
    }

    .description {
      margin-top: 30px;
      font-size: 16px;
      line-height: 1.8;
      color: #867565;
      max-width: 400px;
    }

    .about {
      padding: 70px 10%;
      background: #e8dfd2;
    }

    h2 {
      font-size: 35px;
      font-weight: normal;
      margin-bottom: 20px;
    }

    footer {
      padding: 30px;
      text-align: center;
      font-size: 12px;
      color: #a38c76;
    }
  </style>
</head>
<body>

  <header>
    <div>MY LITTLE SPACE</div>
    <nav>
      <a href="#home">home</a>
      <a href="#about">about</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <p class="small">A little corner of the internet</p>
    <h1>Welcome to<br>my <span>little world.</span></h1>
    <p class="description">
      A space for thoughts, inspiration,
      little moments and everything in between.
    </p>
  </section>

  <section class="about" id="about">
    <p class="small">01 / About</p>
    <h2>A place to simply be.</h2>
    <p class="description">
      Collecting moments, ideas and things
      that make life a little more beautiful.
    </p>
  </section>

  <footer>
    Made with love · 2026
  </footer>

</body>
</html>
