
<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Ceramic Studio</title>

<style>
:root {
  --cream: #FFF9E8;
  --sand: #B49A70;
  --brown: #594633;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  background: var(--cream);
  color: var(--brown);
  font-family: Georgia, serif;
  overflow-x: hidden;
}

header {
  padding: 28px 7%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid var(--sand);
}

.logo {
  font-size: 25px;
  letter-spacing: 4px;
}

nav a {
  color: var(--brown);
  text-decoration: none;
  font-size: 13px;
  margin-left: 22px;
}

.hero {
  width: 100%;
  padding: 110px 1% 100px;
  text-align: center;
}

.eyebrow {
  font-family: Arial, sans-serif;
  font-size: 10px;
  letter-spacing: 4px;
  color: var(--sand);
  margin-bottom: 35px;
}

h1 {
  font-size: clamp(70px, 12vw, 170px);
  font-weight: normal;
  letter-spacing: -4px;
  line-height: 1.05;
  white-space: normal;
  margin: 30px 0;
}

.hero p:last-child {
  margin-top: 35px;
  color: var(--sand);
  font-size: 15px;
}

.collection {
  padding: 45px 8% 100px;
}

.section-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 35px;
  border-bottom: 1px solid var(--sand);
  padding-bottom: 18px;
}

.section-title h2 {
  font-size: 25px;
  font-weight: normal;
}

.section-title span {
  font-family: Arial, sans-serif;
  font-size: 11px;
  color: var(--sand);
}

.gallery {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 45px 25px;
}

.item {
  overflow: hidden;
}

.photo {
  width: 100%;
  aspect-ratio: 4 / 5;
  background: #F1E8D3;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
  transition: transform 0.5s;
}

.photo:hover img {
  transform: scale(1.04);
}

.caption {
  display: flex;
  justify-content: space-between;
  padding-top: 14px;
  font-size: 13px;
}

.number {
  letter-spacing: 2px;
}

.description {
  color: var(--sand);
  font-size: 11px;
  letter-spacing: 1px;
}

/* Седьмая фотография по центру */
.gallery .item:last-child {
  grid-column: 1 / -1;
  width: calc(50% - 12.5px);
  justify-self: center;
}

footer {
  border-top: 1px solid var(--sand);
  text-align: center;
  padding: 45px 20px;
  font-size: 12px;
  color: var(--sand);
  letter-spacing: 2px;
}

@media (max-width: 600px) {
  header {
    padding: 22px 5%;
  }

  .logo {
    font-size: 19px;
    letter-spacing: 2px;
  }

  .hero {
    padding: 90px 0 80px;
  }

  h1 {
    font-size: 18vw;
    letter-spacing: -0.07em;
  }

  .collection {
    padding: 35px 6% 70px;
  }

  .gallery {
    grid-template-columns: 1fr;
    gap: 35px;
  }

  .gallery .item:last-child {
    grid-column: auto;
    width: 100%;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">CERAMIC STUDIO</div>
  <nav>
    <a href="#home">Головна</a>
    <a href="#collection">Колекція</a>
  </nav>
</header>

<section class="hero" id="home">
  <p class="eyebrow">МИСТЕЦТВО · ФОРМА · ГЛИНА</p>
  <h1>Ceramic<br>Studio</h1>
  <p>Краса у простих формах.</p>
</section>

<section class="collection" id="collection">

  <div class="section-title">
    <h2>Колекція</h2>
    <span>01 — 07</span>
  </div>

  <div class="gallery">

    <div class="item">
      <div class="photo">
        <img src="1.jpg" alt="Кераміка 01">
      </div>
      <div class="caption">
        <span class="number">01</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

    <div class="item">
      <div class="photo">
        <img src="2.jpg" alt="Кераміка 02">
      </div>
      <div class="caption">
        <span class="number">02</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

    <div class="item">
      <div class="photo">
        <img src="3.jpg" alt="Кераміка 03">
      </div>
      <div class="caption">
        <span class="number">03</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

    <div class="item">
      <div class="photo">
        <img src="4.jpg" alt="Кераміка 04">
      </div>
      <div class="caption">
        <span class="number">04</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

    <div class="item">
      <div class="photo">
        <img src="5.jpg" alt="Кераміка 05">
      </div>
      <div class="caption">
        <span class="number">05</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

    <div class="item">
      <div class="photo">
        <img src="6.jpg" alt="Кераміка 06">
      </div>
      <div class="caption">
        <span class="number">06</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

    <div class="item">
      <div class="photo">
        <img src="7.jpg" alt="Кераміка 07">
      </div>
      <div class="caption">
        <span class="number">07</span>
        <span class="description">КЕРАМІКА</span>
      </div>
    </div>

  </div>
</section>

<footer>
  CERAMIC STUDIO · 2026
</footer>

</body>
</html>
