# My-site
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>10 G Del Pilar</title>
  <link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Orbitron:wght@700;900&family=Poppins:wght@300;600&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      background: #000814;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      overflow: hidden;
      position: relative;
      font-family: 'Poppins', sans-serif;
    }

    /* Animated gradient background */
    .bg {
      position: fixed;
      inset: 0;
      background: radial-gradient(ellipse at 50% 50%, #001f5c 0%, #000814 70%);
      z-index: 0;
    }

    /* Lightning flashes */
    .flash {
      position: fixed;
      inset: 0;
      background: rgba(0, 100, 255, 0.07);
      z-index: 1;
      pointer-events: none;
      animation: flashAnim 4s infinite;
    }
    @keyframes flashAnim {
      0%, 89%, 91%, 93%, 100% { opacity: 0; }
      90%, 92% { opacity: 1; }
    }

    /* Scanlines */
    .scanlines {
      position: fixed;
      inset: 0;
      background: repeating-linear-gradient(
        to bottom,
        transparent 0px,
        transparent 3px,
        rgba(0,80,255,0.03) 3px,
        rgba(0,80,255,0.03) 4px
      );
      z-index: 2;
      pointer-events: none;
    }

    /* Stars */
    canvas {
      position: fixed;
      inset: 0;
      z-index: 1;
    }

    /* Glowing orbs */
    .orb {
      position: fixed;
      border-radius: 50%;
      filter: blur(80px);
      pointer-events: none;
      z-index: 1;
      animation: orbFloat ease-in-out infinite alternate;
    }
    .orb1 { width: 400px; height: 400px; background: rgba(0,60,255,0.25); top: -100px; left: -100px; animation-duration: 8s; }
    .orb2 { width: 300px; height: 300px; background: rgba(0,200,255,0.15); bottom: -80px; right: -80px; animation-duration: 10s; }
    .orb3 { width: 200px; height: 200px; background: rgba(100,0,255,0.2); top: 40%; left: 60%; animation-duration: 7s; }
    @keyframes orbFloat {
      from { transform: translate(0,0) scale(1); }
      to   { transform: translate(30px, 20px) scale(1.1); }
    }

    /* Content */
    .content {
      position: relative;
      z-index: 10;
      text-align: center;
      padding: 2rem 1rem;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 1.2rem;
    }

    /* Top badge */
    .badge {
      font-family: 'Orbitron', sans-serif;
      font-size: 0.65rem;
      letter-spacing: 0.4em;
      color: #00aaff;
      text-transform: uppercase;
      border: 1px solid rgba(0,170,255,0.4);
      padding: 0.4rem 1.2rem;
      border-radius: 99px;
      background: rgba(0,100,255,0.08);
      animation: fadeInDown 1s ease both;
    }

    /* Main title */
    .title {
      font-family: 'Bebas Neue', sans-serif;
      font-size: clamp(4rem, 15vw, 9rem);
      line-height: 0.95;
      letter-spacing: 0.05em;
      color: #fff;
      text-shadow:
        0 0 20px rgba(0,150,255,0.9),
        0 0 60px rgba(0,100,255,0.6),
        0 0 120px rgba(0,60,255,0.4);
      animation: fadeInUp 1s ease 0.2s both, glowPulse 3s ease-in-out infinite 1.2s;
    }
    @keyframes glowPulse {
      0%, 100% {
        text-shadow: 0 0 20px rgba(0,150,255,0.9), 0 0 60px rgba(0,100,255,0.6), 0 0 120px rgba(0,60,255,0.4);
      }
      50% {
        text-shadow: 0 0 40px rgba(0,200,255,1), 0 0 100px rgba(0,150,255,0.8), 0 0 200px rgba(0,100,255,0.5);
      }
    }

    .title .num {
      color: #00ccff;
    }

    /* Divider */
    .divider {
      width: 160px;
      height: 2px;
      background: linear-gradient(90deg, transparent, #00aaff, #0044ff, #00aaff, transparent);
      border-radius: 99px;
      animation: fadeIn 1s ease 0.5s both, shimmer 2s linear infinite 1.5s;
      background-size: 200% 100%;
    }
    @keyframes shimmer {
      0% { background-position: -200% 0; }
      100% { background-position: 200% 0; }
    }

    /* Warning line */
    .warning {
      font-family: 'Orbitron', sans-serif;
      font-size: clamp(0.8rem, 3vw, 1.1rem);
      font-weight: 700;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: #ff3c3c;
      text-shadow: 0 0 10px rgba(255,50,50,0.8), 0 0 30px rgba(255,0,0,0.4);
      animation: fadeInUp 1s ease 0.6s both, warningFlicker 3s ease-in-out infinite 1.6s;
      border: 1px solid rgba(255,50,50,0.35);
      padding: 0.6rem 1.6rem;
      border-radius: 6px;
      background: rgba(255,0,0,0.06);
    }
    @keyframes warningFlicker {
      0%, 100% { opacity: 1; }
      92% { opacity: 1; }
      93% { opacity: 0.3; }
      94% { opacity: 1; }
      96% { opacity: 0.5; }
      97% { opacity: 1; }
    }

    /* Footer */
    footer {
      position: fixed;
      bottom: 1.5rem;
      left: 0; right: 0;
      text-align: center;
      z-index: 10;
      font-size: 0.78rem;
      letter-spacing: 0.15em;
      color: rgba(100,180,255,0.6);
      animation: fadeIn 1s ease 1s both;
    }
    footer span { color: #00aaff; font-weight: 600; }

    /* Entrance animations */
    @keyframes fadeInDown {
      from { opacity: 0; transform: translateY(-20px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(30px); }
      to   { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to   { opacity: 1; }
    }

    /* Particle sparks */
    .spark {
      position: fixed;
      width: 2px; height: 2px;
      border-radius: 50%;
      background: #00aaff;
      pointer-events: none;
      z-index: 3;
      animation: sparkFly linear forwards;
    }
    @keyframes sparkFly {
      0%   { opacity: 1; transform: translate(0,0) scale(1); }
      100% { opacity: 0; transform: translate(var(--dx), var(--dy)) scale(0); }
    }
  </style>
</head>
<body>

  <div class="bg"></div>
  <div class="flash"></div>
  <div class="scanlines"></div>
  <div class="orb orb1"></div>
  <div class="orb orb2"></div>
  <div class="orb orb3"></div>
  <canvas id="stars"></canvas>

  <div class="content">
    <div class="badge">&#9733; Section 10 &bull; Del Pilar &#9733;</div>
    <h1 class="title"><span class="num">10 G</span><br>DEL PILAR</h1>
    <div class="divider"></div>

  </div>

  <footer>Created by <span>XY</span></footer>

  <script>
    // --- Starfield ---
    const canvas = document.getElementById('stars');
    const ctx = canvas.getContext('2d');
    let W, H, stars = [];

    function resize() {
      W = canvas.width = window.innerWidth;
      H = canvas.height = window.innerHeight;
    }
    resize();
    window.addEventListener('resize', () => { resize(); initStars(); });

    function initStars() {
      stars = [];
      for (let i = 0; i < 180; i++) {
        stars.push({
          x: Math.random() * W,
          y: Math.random() * H,
          r: Math.random() * 1.5 + 0.3,
          speed: Math.random() * 0.4 + 0.1,
          alpha: Math.random(),
          da: (Math.random() - 0.5) * 0.02
        });
      }
    }
    initStars();

    function drawStars() {
      ctx.clearRect(0, 0, W, H);
      stars.forEach(s => {
        s.alpha += s.da;
        if (s.alpha <= 0 || s.alpha >= 1) s.da *= -1;
        s.y += s.speed;
        if (s.y > H) { s.y = 0; s.x = Math.random() * W; }
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fillStyle = `rgba(100,200,255,${s.alpha})`;
        ctx.fill();
      });
      requestAnimationFrame(drawStars);
    }
    drawStars();

    // --- Sparks on click/tap ---
    document.addEventListener('click', spawnSparks);
    document.addEventListener('touchstart', e => {
      [...e.touches].forEach(t => spawnSparks({ clientX: t.clientX, clientY: t.clientY }));
    });

    function spawnSparks(e) {
      for (let i = 0; i < 18; i++) {
        const spark = document.createElement('div');
        spark.className = 'spark';
        const angle = (Math.random() * 360) * Math.PI / 180;
        const dist = 40 + Math.random() * 80;
        spark.style.cssText = `
          left:${e.clientX}px; top:${e.clientY}px;
          --dx:${Math.cos(angle)*dist}px;
          --dy:${Math.sin(angle)*dist}px;
          background:${Math.random() > 0.5 ? '#00ccff' : '#ffffff'};
          animation-duration:${0.4 + Math.random()*0.5}s;
        `;
        document.body.appendChild(spark);
        spark.addEventListener('animationend', () => spark.remove());
      }
    }
  </script>
</body>
</html>
