[index.html](https://github.com/user-attachments/files/35963083/index.html)
# litzzyy<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>litzyyy — Libro en el Prado</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@700&family=Cormorant+Garamond:ital,wght@0,500;0,700;1,500&family=Quicksand:wght@500;600&display=swap" rel="stylesheet" />
  <style>
    :root {
      --sky-top: #4a90d9;
      --sky-mid: #8ec5fc;
      --sky-bottom: #e0f2fe;
      --grass-tint: brightness(1.04) saturate(1.1);
      --book-shadow: rgba(15, 35, 15, 0.55);
      --ambient-overlay: rgba(255, 244, 214, 0.12);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
    }

    body {
      width: 100vw;
      height: 100vh;
      overflow: hidden;
      font-family: 'Quicksand', sans-serif;
      background: #1a2e1a;
      position: relative;
    }

    /* Cielo dinámico */
    .sky {
      position: absolute;
      inset: 0;
      background: linear-gradient(180deg, var(--sky-top) 0%, var(--sky-mid) 52%, var(--sky-bottom) 100%);
      transition: background 2.2s ease, filter 2.2s ease;
      z-index: 1;
    }

    /* Sol */
    .sun-container {
      position: absolute;
      top: 8%;
      right: 14%;
      width: 140px;
      height: 140px;
      z-index: 2;
      opacity: 1;
      transition: opacity 2s ease, transform 2s ease;
      pointer-events: none;
    }

    .sun {
      width: 100%;
      height: 100%;
      border-radius: 50%;
      background: radial-gradient(circle, #fffef0 20%, #ffe680 55%, rgba(255, 215, 0, 0) 75%);
      box-shadow: 0 0 80px 30px rgba(255, 236, 153, 0.65);
      animation: pulseSun 6s ease-in-out infinite alternate;
    }

    @keyframes pulseSun {
      from { transform: scale(0.96); }
      to { transform: scale(1.06); }
    }

    /* Arcoíris */
    .rainbow {
      position: absolute;
      top: 10%;
      left: 50%;
      transform: translateX(-50%) scale(0.95);
      width: 115vw;
      max-width: 1400px;
      height: 75vh;
      border-radius: 50% 50% 0 0 / 100% 100% 0 0;
      background: radial-gradient(
        ellipse at 50% 100%,
        transparent 52%,
        rgba(148, 0, 211, 0.22) 55%,
        rgba(75, 0, 130, 0.24) 57.5%,
        rgba(0, 120, 255, 0.26) 60%,
        rgba(0, 210, 100, 0.26) 62.5%,
        rgba(255, 235, 59, 0.28) 65%,
        rgba(255, 152, 0, 0.28) 67.5%,
        rgba(244, 67, 54, 0.26) 70%,
        transparent 74%
      );
      filter: blur(8px);
      opacity: 0;
      z-index: 2;
      pointer-events: none;
      transition: opacity 2.5s ease, transform 2.5s ease;
    }

    /* Nubes */
    .clouds {
      position: absolute;
      inset: 0;
      z-index: 3;
      pointer-events: none;
      overflow: hidden;
    }

    .cloud {
      position: absolute;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 999px;
      filter: blur(10px);
      transition: background 2.2s ease, opacity 2.2s ease;
      animation: driftCloud linear infinite;
    }

    .cloud::before,
    .cloud::after {
      content: '';
      position: absolute;
      background: inherit;
      border-radius: 50%;
    }

    .cloud.c1 { width: 260px; height: 70px; top: 10%; left: -280px; animation-duration: 58s; }
    .cloud.c1::before { width: 110px; height: 110px; top: -45px; left: 35px; }
    .cloud.c1::after { width: 85px; height: 85px; top: -30px; left: 120px; }

    .cloud.c2 { width: 340px; height: 85px; top: 18%; left: -360px; animation-duration: 74s; animation-delay: -22s; }
    .cloud.c2::before { width: 140px; height: 140px; top: -60px; left: 50px; }
    .cloud.c2::after { width: 110px; height: 110px; top: -40px; left: 165px; }

    .cloud.c3 { width: 300px; height: 75px; top: 7%; left: -320px; animation-duration: 66s; animation-delay: -40s; }
    .cloud.c3::before { width: 120px; height: 120px; top: -50px; left: 45px; }
    .cloud.c3::after { width: 95px; height: 95px; top: -35px; left: 140px; }

    @keyframes driftCloud {
      from { transform: translateX(0); }
      to { transform: translateX(calc(100vw + 450px)); }
    }

    /* Colinas lejanas */
    .hills {
      position: absolute;
      bottom: 24%;
      left: -5%;
      width: 110%;
      height: 28%;
      z-index: 4;
      pointer-events: none;
      filter: var(--grass-tint);
      transition: filter 2.2s ease;
    }

    .hill-back {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 65%;
      height: 100%;
      background: linear-gradient(180deg, #5c8d45 0%, #3d682c 100%);
      border-radius: 60% 80% 0 0;
      filter: blur(2px);
    }

    .hill-front {
      position: absolute;
      bottom: -10px;
      right: 0;
      width: 72%;
      height: 92%;
      background: linear-gradient(180deg, #4e8037 0%, #2f5720 100%);
      border-radius: 85% 50% 0 0;
      filter: blur(1.5px);
    }

    /* Prado base */
    .meadow {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 36%;
      background: linear-gradient(180deg, #4b8333 0%, #2d5a1e 45%, #193810 100%);
      z-index: 5;
      filter: var(--grass-tint);
      transition: filter 2.2s ease;
    }

    #weatherCanvas {
      position: absolute;
      inset: 0;
      z-index: 9;
      pointer-events: none;
    }

    .atmosphere {
      position: absolute;
      inset: 0;
      background: var(--ambient-overlay);
      z-index: 8;
      pointer-events: none;
      transition: background 2.2s ease;
    }

    .stage {
      position: absolute;
      inset: 0;
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 6;
      perspective: 1600px;
      padding-bottom: 3vh;
    }

    .book-wrapper {
      position: relative;
      width: 280px;
      height: 380px;
      cursor: pointer;
      transform-style: preserve-3d;
      transition: transform 0.9s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .book-wrapper:hover {
      transform: translateY(-4px) scale(1.015);
    }

    .book-wrapper.open {
      transform: translateX(135px) scale(1.02);
    }

    .book-ground-shadow {
      position: absolute;
      bottom: -16px;
      left: -12%;
      width: 124%;
      height: 34px;
      background: radial-gradient(ellipse at center, var(--book-shadow) 0%, transparent 72%);
      border-radius: 50%;
      z-index: 1;
      transition: background 2s ease;
    }

    .book-inside {
      position: absolute;
      inset: 4px 4px 4px 12px;
      background: linear-gradient(90deg, #e7dcc8 0%, #fdf8ee 8%, #faf3e3 94%, #dfd2ba 100%);
      border-radius: 4px 12px 12px 4px;
      box-shadow: inset 0 0 25px rgba(120, 95, 60, 0.18), 0 18px 35px rgba(0, 0, 0, 0.45);
      padding: 28px 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      color: #4a353b;
      z-index: 2;
      border-right: 6px solid #e9dec9;
    }

    .page-header {
      font-family: 'Cinzel Decorative', serif;
      font-size: 0.95rem;
      color: #b4657a;
      text-align: center;
      border-bottom: 1px solid rgba(180, 101, 122, 0.3);
      padding-bottom: 8px;
      letter-spacing: 1px;
    }

    .page-content {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.25rem;
      line-height: 1.55;
      text-align: center;
      font-style: italic;
      margin: auto 0;
      color: #3d2b30;
    }

    .page-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.78rem;
      color: #8c6a73;
    }

    .page-btn {
      background: rgba(180, 101, 122, 0.14);
      border: 1px solid rgba(180, 101, 122, 0.35);
      color: #8a4356;
      padding: 4px 10px;
      border-radius: 12px;
      cursor: pointer;
      font-family: 'Quicksand', sans-serif;
      font-weight: 600;
      transition: background 0.2s;
    }

    .page-btn:hover {
      background: rgba(180, 101, 122, 0.28);
    }

    .book-cover {
      position: absolute;
      inset: 0;
      transform-origin: left center;
      transform-style: preserve-3d;
      transition: transform 1.1s cubic-bezier(0.25, 1, 0.35, 1);
      z-index: 4;
      border-radius: 5px 14px 14px 5px;
      background-color: #df9aa8;
      background-image:
        radial-gradient(rgba(255, 255, 255, 0.16) 1px, transparent 0),
        radial-gradient(rgba(120, 45, 65, 0.14) 1px, transparent 0),
        linear-gradient(135deg, #ebb0bc 0%, #dc92a2 48%, #c77889 100%);
      background-size: 6px 6px, 5px 5px, 100% 100%;
      background-position: 0 0, 2px 3px, 0 0;
      box-shadow:
        inset 14px 0 18px -6px rgba(95, 35, 50, 0.42),
        inset -2px 0 4px rgba(255, 235, 240, 0.45),
        inset 0 2px 4px rgba(255, 240, 245, 0.4),
        inset 0 -3px 6px rgba(100, 40, 55, 0.35),
        0 18px 34px rgba(10, 25, 10, 0.48);
    }

    .book-wrapper.open .book-cover {
      transform: rotateY(-158deg);
    }

    .book-spine {
      position: absolute;
      top: 0;
      bottom: 0;
      left: 0;
      width: 22px;
      border-radius: 5px 0 0 5px;
      background: linear-gradient(90deg, #b86779 0%, #e5a3b1 45%, #b56476 100%);
      border-right: 1px solid rgba(110, 45, 60, 0.35);
    }

    .spine-rib {
      position: absolute;
      left: 2px;
      right: 2px;
      height: 3px;
      background: linear-gradient(90deg, #9c742c, #f6dc88, #a87e32);
      border-radius: 2px;
      opacity: 0.75;
    }

    .gold-frame {
      position: absolute;
      top: 18px;
      bottom: 18px;
      left: 32px;
      right: 18px;
      border: 2px solid #d4af37;
      border-radius: 4px;
      box-shadow:
        inset 0 0 0 3px rgba(223, 154, 168, 0.85),
        inset 0 0 0 4.5px #c59b27,
        0 1px 1px rgba(255, 245, 200, 0.45);
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .corner {
      position: absolute;
      width: 34px;
      height: 34px;
      border: 2px solid #e5c158;
      opacity: 0.9;
    }

    .corner::after {
      content: '✦';
      position: absolute;
      color: #f3d576;
      font-size: 11px;
    }

    .corner.tl { top: 6px; left: 6px; border-right: none; border-bottom: none; }
    .corner.tl::after { top: 2px; left: 4px; }

    .corner.tr { top: 6px; right: 6px; border-left: none; border-bottom: none; }
    .corner.tr::after { top: 2px; right: 4px; }

    .corner.bl { bottom: 6px; left: 6px; border-right: none; border-top: none; }
    .corner.bl::after { bottom: 2px; left: 4px; }

    .corner.br { bottom: 6px; right: 6px; border-left: none; border-top: none; }
    .corner.br::after { bottom: 2px; right: 4px; }

    .book-title {
      font-family: 'Cormorant Garamond', serif;
      font-weight: 700;
      font-size: 3.15rem;
      letter-spacing: 0.5px;
      background: linear-gradient(180deg, #fff0b3 0%, #d9af3c 45%, #8f6814 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0px 1px 0px rgba(255, 248, 210, 0.55))
              drop-shadow(0px -1px 1px rgba(95, 45, 55, 0.65));
      z-index: 2;
      transform: translateY(-4px);
    }

    .cover-droplets {
      position: absolute;
      inset: 0;
      border-radius: 5px 14px 14px 5px;
      opacity: 0;
      transition: opacity 2s ease;
      pointer-events: none;
      z-index: 5;
      background-image:
        radial-gradient(circle at 22% 18%, rgba(255,255,255,0.65) 0 1.5px, rgba(90,40,55,0.28) 2px, transparent 3px),
        radial-gradient(circle at 68% 24%, rgba(255,255,255,0.7) 0 2px, rgba(90,40,55,0.3) 2.6px, transparent 3.5px),
        radial-gradient(circle at 42% 35%, rgba(255,255,255,0.6) 0 1.3px, rgba(90,40,55,0.25) 1.8px, transparent 2.8px),
        radial-gradient(circle at 80% 42%, rgba(255,255,255,0.65) 0 1.8px, rgba(90,40,55,0.3) 2.4px, transparent 3.2px),
        radial-gradient(circle at 30% 62%, rgba(255,255,255,0.7) 0 2px, rgba(90,40,55,0.3) 2.7px, transparent 3.6px),
        radial-gradient(circle at 74% 70%, rgba(255,255,255,0.6) 0 1.5px, rgba(90,40,55,0.25) 2.1px, transparent 3px),
        radial-gradient(circle at 52% 82%, rgba(255,255,255,0.68) 0 1.8px, rgba(90,40,55,0.28) 2.4px, transparent 3.3px),
        radial-gradient(circle at 18% 78%, rgba(255,255,255,0.6) 0 1.4px, rgba(90,40,55,0.25) 2px, transparent 2.8px);
    }

    .foreground-grass {
      position: absolute;
      bottom: 0;
      left: 0;
      width: 100%;
      height: 28%;
      z-index: 7;
      pointer-events: none;
      filter: var(--grass-tint);
      transition: filter 2.2s ease;
    }

    .hud-top {
      position: absolute;
      top: 18px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      display: flex;
      align-items: center;
      gap: 10px;
      background: rgba(20, 28, 22, 0.42);
      backdrop-filter: blur(10px);
      padding: 8px 16px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.22);
      color: #fff;
      font-size: 0.85rem;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.22);
      white-space: nowrap;
    }

    .weather-badge {
      display: flex;
      align-items: center;
      gap: 6px;
      font-weight: 600;
      padding-right: 6px;
    }

    .hud-btn {
      background: rgba(255, 255, 255, 0.16);
      border: 1px solid rgba(255, 255, 255, 0.28);
      color: #fff;
      padding: 5px 12px;
      border-radius: 999px;
      cursor: pointer;
      font-family: 'Quicksand', sans-serif;
      font-size: 0.8rem;
      font-weight: 600;
      transition: all 0.2s ease;
    }

    .hud-btn:hover {
      background: rgba(255, 255, 255, 0.3);
      transform: translateY(-1px);
    }

    .hud-btn.active {
      background: rgba(235, 176, 188, 0.85);
      color: #2c151b;
      border-color: #fff;
    }

    .hud-bottom {
      position: absolute;
      bottom: 18px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      display: flex;
      gap: 8px;
      background: rgba(20, 28, 22, 0.42);
      backdrop-filter: blur(10px);
      padding: 7px 12px;
      border-radius: 999px;
      border: 1px solid rgba(255, 255, 255, 0.2);
    }

    .hint-text {
      position: absolute;
      bottom: 66px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 20;
      color: rgba(255, 255, 255, 0.88);
      font-size: 0.78rem;
      text-shadow: 0 2px 6px rgba(0, 0, 0, 0.6);
      pointer-events: none;
      letter-spacing: 0.4px;
    }

    @media (max-width: 600px) {
      .book-wrapper { width: 230px; height: 315px; }
      .book-wrapper.open { transform: translateX(85px) scale(0.92); }
      .book-title { font-size: 2.5rem; }
      .hud-top { width: 92%; justify-content: center; flex-wrap: wrap; border-radius: 20px; }
      .hud-bottom { width: 92%; justify-content: center; flex-wrap: wrap; border-radius: 20px; }
    }
  </style>
</head>
<body>

  <div class="sky" id="sky"></div>
  <div class="sun-container" id="sun"><div class="sun"></div></div>
  <div class="rainbow" id="rainbow"></div>

  <div class="clouds" id="clouds">
    <div class="cloud c1"></div>
    <div class="cloud c2"></div>
    <div class="cloud c3"></div>
  </div>

  <div class="hills">
    <div class="hill-back"></div>
    <div class="hill-front"></div>
  </div>
  <div class="meadow"></div>

  <main class="stage">
    <div class="book-wrapper" id="bookWrapper" title="Haz clic para abrir o cerrar el libro">
      <div class="book-ground-shadow"></div>

      <div class="book-inside" id="bookInside">
        <div class="page-header" id="pageHeader">Josué 1:9 • Fortaleza</div>
        <div class="page-content" id="pageContent">
          “Un llamado a avanzar con valor y firmeza, sabiendo que hay compañía constante en cada camino.”
        </div>
        <div class="page-footer">
          <button class="page-btn" id="prevPage">← Anterior</button>
          <span id="pageNumber">1 / 6</span>
          <button class="page-btn" id="nextPage">Siguiente →</button>
        </div>
      </div>

      <div class="book-cover" id="bookCover">
        <div class="book-spine">
          <div class="spine-rib" style="top: 16%;"></div>
          <div class="spine-rib" style="top: 38%;"></div>
          <div class="spine-rib" style="top: 62%;"></div>
          <div class="spine-rib" style="top: 84%;"></div>
        </div>

        <div class="gold-frame">
          <div class="corner tl"></div>
          <div class="corner tr"></div>
          <div class="corner bl"></div>
          <div class="corner br"></div>
          <h1 class="book-title">litzyyy</h1>
        </div>

        <div class="cover-droplets" id="coverDroplets"></div>
      </div>
    </div>
  </main>

  <canvas class="foreground-grass" id="grassCanvas"></canvas>
  <div class="atmosphere"></div>
  <canvas id="weatherCanvas"></canvas>

  <div class="hud-top">
    <div class="weather-badge" id="weatherBadge">☀️ Soleado</div>
    <button class="hud-btn" id="randomNowBtn">🎲 Clima Aleatorio</button>
    <button class="hud-btn active" id="autoToggleBtn">Auto: ON</button>
  </div>

  <div class="hint-text" id="hintText">Toca el libro para abrirlo</div>

  <div class="hud-bottom">
    <button class="hud-btn weather-select" data-weather="sunny">☀️ Soleado</button>
    <button class="hud-btn weather-select" data-weather="rainy">🌧️ Lluvia</button>
    <button class="hud-btn weather-select" data-weather="rainbow">🌈 Arcoíris</button>
    <button class="hud-btn weather-select" data-weather="cloudy">☁️ Nublado</button>
  </div>

  <script>
    const WEATHERS = {
      sunny: {
        label: '☀️ Soleado',
        skyTop: '#3b82f6',
        skyMid: '#7dd3fc',
        skyBottom: '#e0f2fe',
        grassTint: 'brightness(1.06) saturate(1.15)',
        bookShadow: 'rgba(15, 35, 15, 0.55)',
        ambient: 'rgba(255, 244, 200, 0.12)',
        sunOpacity: '1',
        rainbowOpacity: '0',
        cloudColor: 'rgba(255, 255, 255, 0.88)',
        cloudOpacity: '0.85',
        dropletsOpacity: '0',
        particleMode: 'pollen'
      },
      rainy: {
        label: '🌧️ Lluvia',
        skyTop: '#2c3845',
        skyMid: '#4b5b6b',
        skyBottom: '#718291',
        grassTint: 'brightness(0.76) saturate(0.95)',
        bookShadow: 'rgba(10, 20, 12, 0.68)',
        ambient: 'rgba(30, 48, 68, 0.24)',
        sunOpacity: '0',
        rainbowOpacity: '0',
        cloudColor: 'rgba(72, 82, 94, 0.92)',
        cloudOpacity: '1',
        dropletsOpacity: '1',
        particleMode: 'rain'
      },
      rainbow: {
        label: '🌈 Arcoíris',
        skyTop: '#4f9cf9',
        skyMid: '#93c5fd',
        skyBottom: '#fef3c7',
        grassTint: 'brightness(1.08) saturate(1.22)',
        bookShadow: 'rgba(18, 40, 18, 0.5)',
        ambient: 'rgba(255, 235, 245, 0.1)',
        sunOpacity: '0.65',
        rainbowOpacity: '0.95',
        cloudColor: 'rgba(255, 252, 245, 0.85)',
        cloudOpacity: '0.75',
        dropletsOpacity: '0.35',
        particleMode: 'sparkles'
      },
      cloudy: {
        label: '☁️ Nublado',
        skyTop: '#64748b',
        skyMid: '#94a3b8',
        skyBottom: '#cbd5e1',
        grassTint: 'brightness(0.86) saturate(0.85)',
        bookShadow: 'rgba(15, 25, 15, 0.42)',
        ambient: 'rgba(148, 163, 184, 0.18)',
        sunOpacity: '0.12',
        rainbowOpacity: '0',
        cloudColor: 'rgba(215, 222, 230, 0.95)',
        cloudOpacity: '1',
        dropletsOpacity: '0',
        particleMode: 'mist'
      }
    };

    const weatherKeys = Object.keys(WEATHERS);
    let currentWeather = '';
    let autoWeather = true;
    let autoTimer = null;

    const root = document.documentElement;
    const sunEl = document.getElementById('sun');
    const rainbowEl = document.getElementById('rainbow');
    const dropletsEl = document.getElementById('coverDroplets');
    const badgeEl = document.getElementById('weatherBadge');
    const cloudEls = document.querySelectorAll('.cloud');
    const selectBtns = document.querySelectorAll('.weather-select');

    function applyWeather(key) {
      const cfg = WEATHERS[key];
      if (!cfg) return;
      currentWeather = key;

      root.style.setProperty('--sky-top', cfg.skyTop);
      root.style.setProperty('--sky-mid', cfg.skyMid);
      root.style.setProperty('--sky-bottom', cfg.skyBottom);
      root.style.setProperty('--grass-tint', cfg.grassTint);
      root.style.setProperty('--book-shadow', cfg.bookShadow);
      root.style.setProperty('--ambient-overlay', cfg.ambient);

      sunEl.style.opacity = cfg.sunOpacity;
      rainbowEl.style.opacity = cfg.rainbowOpacity;
      dropletsEl.style.opacity = cfg.dropletsOpacity;
      badgeEl.textContent = cfg.label;

      cloudEls.forEach(c => {
        c.style.background = cfg.cloudColor;
        c.style.opacity = cfg.cloudOpacity;
      });

      selectBtns.forEach(btn => {
        btn.classList.toggle('active', btn.dataset.weather === key);
      });

      initParticles(cfg.particleMode);
    }

    function setRandomWeather() {
      const candidates = weatherKeys.filter(k => k !== currentWeather);
      const next = candidates[Math.floor(Math.random() * candidates.length)];
      applyWeather(next);
    }

    function scheduleAutoWeather() {
      clearTimeout(autoTimer);
      if (!autoWeather) return;
      const delay = 11000 + Math.random() * 5000;
      autoTimer = setTimeout(() => {
        setRandomWeather();
        scheduleAutoWeather();
      }, delay);
    }

    document.getElementById('randomNowBtn').addEventListener('click', () => {
      setRandomWeather();
      scheduleAutoWeather();
    });

    const autoBtn = document.getElementById('autoToggleBtn');
    autoBtn.addEventListener('click', () => {
      autoWeather = !autoWeather;
      autoBtn.textContent = autoWeather ? 'Auto: ON' : 'Auto: OFF';
      autoBtn.classList.toggle('active', autoWeather);
      if (autoWeather) {
        scheduleAutoWeather();
      } else {
        clearTimeout(autoTimer);
      }
    });

    selectBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        applyWeather(btn.dataset.weather);
        scheduleAutoWeather();
      });
    });

    const bookWrapper = document.getElementById('bookWrapper');
    const hintText = document.getElementById('hintText');
    let isOpen = false;

    const pages = [
      {
        title: 'Josué 1:9 • Fortaleza',
        text: '“Mira que te mando que te esfuerces y seas valiente; no temas ni desmayes, porque Jehová tu Dios estará contigo en dondequiera que vayas.”'
      },
      {
        title: 'Salmos 23:1 • Cuidado y Paz',
        text: '“l Señor es mi pastor; nada me falta.”'
      },
      {
        title: 'Isaías 41:10 • Respaldo en la Duda',
        text: '“Así que no temas, porque yo estoy contigo; no desmayes, porque yo soy tu Dios y te fortaleceré; te ayudaré, te sostendré con mi diestra victoriosa.”'
      },
      {
        title: 'Filipenses 4:13 • Fuerza Interior',
        text: '“Todo lo puedo en Cristo que me fortalece.”'
      },
      {
        title: 'Jeremías 29:11 • Futuro y Esperanza',
        text: '“Porque yo sé los pensamientos que tengo acerca de vosotros, dice Jehová, pensamientos de paz, y no de mal, para daros el fin que esperáis.”'
      },
      {
        title: 'Salmos 46:5 • Ayuda al Amanecer',
        text: '“Dios está en medio de nosotros; él es nuestro refugio. Es nuestra ayuda, pronta en la batalla.”'
      }
    ];
    let currentPage = 0;

    function updatePage() {
      document.getElementById('pageHeader').textContent = pages[currentPage].title;
      document.getElementById('pageContent').textContent = pages[currentPage].text;
      document.getElementById('pageNumber').textContent = `${currentPage + 1} / ${pages.length}`;
    }

    bookWrapper.addEventListener('click', (e) => {
      if (e.target.closest('.page-btn')) return;
      isOpen = !isOpen;
      bookWrapper.classList.toggle('open', isOpen);
      hintText.textContent = isOpen ? 'Toca el libro para cerrarlo' : 'Toca el libro para abrirlo';
    });

    document.getElementById('prevPage').addEventListener('click', (e) => {
      e.stopPropagation();
      currentPage = (currentPage - 1 + pages.length) % pages.length;
      updatePage();
    });

    document.getElementById('nextPage').addEventListener('click', (e) => {
      e.stopPropagation();
      currentPage = (currentPage + 1) % pages.length;
      updatePage();
    });

    const grassCanvas = document.getElementById('grassCanvas');
    const gCtx = grassCanvas.getContext('2d');
    let blades = [];
    let flowers = [];

    function setupGrass() {
      grassCanvas.width = window.innerWidth;
      grassCanvas.height = grassCanvas.offsetHeight;
      blades = [];
      flowers = [];

      const count = Math.floor(grassCanvas.width / 3.2);
      for (let i = 0; i < count; i++) {
        blades.push({
          x: Math.random() * grassCanvas.width,
          height: 45 + Math.random() * 85,
          width: 2 + Math.random() * 2.5,
          lean: (Math.random() - 0.5) * 26,
          speed: 0.015 + Math.random() * 0.02,
          phase: Math.random() * Math.PI * 2,
          color: ['#2d5e1e', '#3a7526', '#4d8f34', '#234a16', '#5da140'][Math.floor(Math.random() * 5)]
        });
      }

      const flowerCount = Math.floor(grassCanvas.width / 42);
      for (let i = 0; i < flowerCount; i++) {
        flowers.push({
          x: Math.random() * grassCanvas.width,
          y: grassCanvas.height - (25 + Math.random() * 65),
          size: 3 + Math.random() * 3.5,
          phase: Math.random() * Math.PI * 2,
          pink: Math.random() > 0.72
        });
      }
    }

    function drawGrass(time) {
      gCtx.clearRect(0, 0, grassCanvas.width, grassCanvas.height);

      for (const b of blades) {
        const sway = Math.sin(time * b.speed + b.phase) * 9;
        gCtx.beginPath();
        gCtx.moveTo(b.x, grassCanvas.height);
        gCtx.quadraticCurveTo(
          b.x + b.lean * 0.5 + sway * 0.5,
          grassCanvas.height - b.height * 0.55,
          b.x + b.lean + sway,
          grassCanvas.height - b.height
        );
        gCtx.lineWidth = b.width;
        gCtx.strokeStyle = b.color;
        gCtx.lineCap = 'round';
        gCtx.stroke();
      }

      for (const f of flowers) {
        const sway = Math.sin(time * 0.02 + f.phase) * 5;
        const fx = f.x + sway;
        const fy = f.y;

        gCtx.fillStyle = f.pink ? '#f9c6d3' : '#fffdf7';
        for (let p = 0; p < 5; p++) {
          const angle = (p * Math.PI * 2) / 5;
          gCtx.beginPath();
          gCtx.arc(fx + Math.cos(angle) * f.size, fy + Math.sin(angle) * f.size, f.size * 0.65, 0, Math.PI * 2);
          gCtx.fill();
        }
        gCtx.fillStyle = '#eab308';
        gCtx.beginPath();
        gCtx.arc(fx, fy, f.size * 0.55, 0, Math.PI * 2);
        gCtx.fill();
      }
    }

    const weatherCanvas = document.getElementById('weatherCanvas');
    const wCtx = weatherCanvas.getContext('2d');
    let particles = [];
    let currentMode = 'pollen';

    function resizeCanvases() {
      weatherCanvas.width = window.innerWidth;
      weatherCanvas.height = window.innerHeight;
      setupGrass();
    }

    function initParticles(mode) {
      currentMode = mode;
      particles = [];
      const count = mode === 'rain' ? 220 : mode === 'sparkles' ? 55 : 35;

      for (let i = 0; i < count; i++) {
        particles.push({
          x: Math.random() * weatherCanvas.width,
          y: Math.random() * weatherCanvas.height,
          vx: mode === 'rain' ? -1.8 : (Math.random() - 0.5) * 0.6,
          vy: mode === 'rain' ? 13 + Math.random() * 7 : -0.2 - Math.random() * 0.4,
          size: mode === 'rain' ? 12 + Math.random() * 10 : 1.5 + Math.random() * 2.5,
          alpha: 0.25 + Math.random() * 0.6,
          phase: Math.random() * Math.PI * 2
        });
      }
    }

    function drawWeatherParticles(time) {
      wCtx.clearRect(0, 0, weatherCanvas.width, weatherCanvas.height);

      for (const p of particles) {
        p.x += p.vx;
        p.y += p.vy;

        if (currentMode === 'rain') {
          if (p.y > weatherCanvas.height) {
            p.y = -20;
            p.x = Math.random() * (weatherCanvas.width + 120);
          }
          wCtx.beginPath();
          wCtx.moveTo(p.x, p.y);
          wCtx.lineTo(p.x + p.vx * 1.4, p.y + p.size);
          wCtx.strokeStyle = `rgba(210, 230, 255, ${p.alpha * 0.65})`;
          wCtx.lineWidth = 1.2;
          wCtx.stroke();
        } else {
          if (p.y < -10) p.y = weatherCanvas.height + 10;
          if (p.x < -10) p.x = weatherCanvas.width + 10;
          if (p.x > weatherCanvas.width + 10) p.x = -10;

          const twinkle = 0.5 + 0.5 * Math.sin(time * 0.04 + p.phase);
          wCtx.beginPath();
          wCtx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
          wCtx.fillStyle = currentMode === 'sparkles'
            ? `rgba(255, 245, 190, ${p.alpha * twinkle})`
            : `rgba(255, 255, 240, ${p.alpha * 0.5 * twinkle})`;
          wCtx.fill();
        }
      }
    }

    let frame = 0;
    function animate() {
      frame++;
      drawGrass(frame);
      drawWeatherParticles(frame);
      requestAnimationFrame(animate);
    }

    window.addEventListener('resize', resizeCanvases);
    resizeCanvases();
    updatePage();
    setRandomWeather();
    scheduleAutoWeather();
    animate();
  </script>
</body>
</html>
