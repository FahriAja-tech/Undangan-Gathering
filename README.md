
<html lang="id">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Undangan Gathering Sahabat IRMA</title>

<!-- Google Fonts: Great Vibes & Poppins -->
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Poppins:wght@400;600;700&display=swap" rel="stylesheet" />

<style>
  /* Reset and base */
  * {
    box-sizing: border-box;
  }
  body {
    margin: 0;
    font-family: 'Poppins', sans-serif;
    background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
    color: #f0f0f0;
    overflow-x: hidden;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 2rem;
  }

  .container {
    background: rgba(20, 30, 45, 0.95);
    max-width: 700px;
    border-radius: 25px;
    padding: 3.5rem 4rem 4.5rem 4rem;
    box-shadow:
      0 0 20px rgba(255, 215, 0, 0.4),
      0 15px 40px rgba(0, 0, 0, 0.8);
    position: relative;
    animation: fadeSlideUp 1.8s ease forwards;
    z-index: 10;
  }

  /* Elegant script for heading */
  h1 {
    font-family: 'Great Vibes', cursive;
    font-size: 4.2rem;
    font-weight: 700;
    color: #ffd700;
    text-align: center;
    margin: 0 0 0.3rem 0;
    letter-spacing: 0.06em;
    text-shadow:
      0 0 10px #ffd700,
      0 0 25px #ffd700;
    animation: glowPulse 5s ease-in-out infinite;
  }

  h2 {
    font-weight: 600;
    font-size: 1.5rem;
    text-align: center;
    color: #eee;
    margin: 0 0 3rem 0;
    letter-spacing: 0.12em;
    text-transform: uppercase;
    opacity: 0.9;
  }

  p {
    font-size: 1.2rem;
    line-height: 1.75;
    margin-bottom: 2rem;
    color: #ddd;
  }

  p strong, .highlight {
    color: #ffd700;
    font-weight: 700;
  }

  a.location-link {
    color: #00d1ff;
    font-weight: 600;
    text-decoration: none;
    transition: color 0.3s ease;
  }
  a.location-link:hover,
  a.location-link:focus {
    color: #00f0ff;
    text-decoration: underline;
    outline: none;
  }

  .footer {
    text-align: center;
    font-size: 1rem;
    color: #aaa;
    margin-top: 3.5rem;
    font-style: italic;
  }

  /* Animations */
  @keyframes fadeSlideUp {
    0% {
      opacity: 0;
      transform: translateY(40px);
    }
    100% {
      opacity: 1;
      transform: translateY(0);
    }
  }

  @keyframes glowPulse {
    0%, 100% {
      text-shadow:
        0 0 10px #ffd700,
        0 0 25px #ffd700,
        0 0 40px #ffd700;
      color: #ffd700;
    }
    50% {
      text-shadow:
        0 0 20px #fffacd,
        0 0 40px #fffacd,
        0 0 60px #fffacd;
      color: #fffacd;
    }
  }

  /* Subtle floating sparkle animation on container edges */
  .sparkle {
    position: absolute;
    border-radius: 50%;
    background: #ffd700;
    opacity: 0.3;
    filter: drop-shadow(0 0 5px #ffd700);
    animation-timing-function: ease-in-out;
    animation-iteration-count: infinite;
  }
  .sparkle1 {
    width: 14px;
    height: 14px;
    top: 18px;
    left: 25px;
    animation-name: sparkleMove1;
    animation-duration: 6.5s;
  }
  .sparkle2 {
    width: 10px;
    height: 10px;
    bottom: 30px;
    right: 35px;
    animation-name: sparkleMove2;
    animation-duration: 8.5s;
  }
  .sparkle3 {
    width: 12px;
    height: 12px;
    top: 52%;
    right: 20px;
    animation-name: sparkleMove3;
    animation-duration: 7.5s;
  }

  @keyframes sparkleMove1 {
    0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.3; }
    50% { transform: translate(6px, 6px) scale(1.4); opacity: 0.65; }
  }
  @keyframes sparkleMove2 {
    0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.3; }
    50% { transform: translate(-7px, -5px) scale(1.5); opacity: 0.75; }
  }
  @keyframes sparkleMove3 {
    0%, 100% { transform: translate(0, 0) scale(1); opacity: 0.3; }
    50% { transform: translate(5px, -6px) scale(1.3); opacity: 0.55; }
  }

  /* Responsive */
  @media (max-width: 700px) {
    .container {
      padding: 2.5rem 3rem 3.5rem 3rem;
      max-width: 90vw;
    }
    h1 {
      font-size: 3.4rem;
    }
    h2 {
      font-size: 1.3rem;
    }
    p {
      font-size: 1.05rem;
    }
    .footer {
      font-size: 0.9rem;
    }
  }

  /* --- CONVETY STYLE & ANIMATION --- */
  #convety-overlay {
    position: fixed;
    inset: 0;
    background: linear-gradient(135deg, #ffd700cc, #ffb700cc);
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    z-index: 9999;
    opacity: 1;
    animation: convetyFadeOut 3.5s ease forwards;
    pointer-events: none;
  }
  #convety-overlay h1 {
    font-family: 'Great Vibes', cursive;
    font-size: 4.5rem;
    color: #1a1a1a;
    text-shadow:
      0 0 10px #fff8b3,
      0 0 25px #fff8b3;
    margin: 0;
    animation: convetyTextPop 1.5s ease forwards;
  }
  #convety-overlay p {
    font-family: 'Poppins', sans-serif;
    font-weight: 600;
    font-size: 1.3rem;
    color: #222;
    margin-top: 0.5rem;
    opacity: 0.85;
    animation: convetyTextFade 2s ease forwards 1.5s;
  }

  @keyframes convetyFadeOut {
    0% {opacity: 1;}
    80% {opacity: 1;}
    100% {opacity: 0; pointer-events: none;}
  }
  @keyframes convetyTextPop {
    0% {
      opacity: 0;
      transform: scale(0.7) rotate(-5deg);
    }
    60% {
      opacity: 1;
      transform: scale(1.1) rotate(3deg);
    }
    100% {
      opacity: 1;
      transform: scale(1) rotate(0deg);
    }
  }
  @keyframes convetyTextFade {
    0% {opacity: 0;}
    100% {opacity: 0.85;}
  }
</style>
</head>
<body>

<!-- Convety Intro Overlay -->
<div id="convety-overlay" role="dialog" aria-modal="true" aria-label="Selamat Datang di Undangan Gathering Sahabat IRMA">
  <h1>Selamat Datang!</h1>
  <p>Undangan Gathering Sahabat IRMA</p>
</div>

<div class="container" role="main" aria-label="Undangan Gathering Sahabat IRMA">
  <div class="sparkle sparkle1" aria-hidden="true"></div>
  <div class="sparkle sparkle2" aria-hidden="true"></div>
  <div class="sparkle sparkle3" aria-hidden="true"></div>

  <h1>Gathering &amp; Outbound</h1>
  <h2>Sahabat IRMA</h2>

  <p>Assalamu’alaikum Warahmatullahi Wabarakatuh,</p>

  <p>Dengan penuh semangat dan kebersamaan, Panitia Gathering Masjid Darul Iman mengundang Sahabat IRMA untuk hadir dalam acara <strong>Gathering &amp; Outbound</strong> yang akan menjadi momen berharga untuk mempererat tali silaturahmi dan menikmati suasana alam yang menyegarkan.</p>

  <p><span class="highlight">Dresscode:</span> Atasan hitam kaos, bawahan hitam celana panjang. Jangan lupa membawa baju dan celana cadangan agar tetap nyaman selama kegiatan berlangsung.</p>

  <p><span class="highlight">Waktu &amp; Tanggal:</span> Pukul 08:00 - 15:00, <time datetime="2025-09-14">14 September 2025</time></p>

  <p><span class="highlight">Lokasi:</span> <a href="https://maps.app.goo.gl/t7p2FZ4JPdKgNfyLA?g_st=aw" target="_blank" rel="noopener" class="location-link" aria-label="Lokasi Gathering di Google Maps">Binalatung Beach, Tarakan Timur, Tarakan City</a></p>

  <p>Kami sangat menantikan kehadiran Sahabat IRMA untuk bersama-sama menciptakan kenangan indah dan memperkuat ukhuwah.</p>

  <p>Wassalamu’alaikum Warahmatullahi Wabarakatuh,<br />Panitia Gathering Masjid Darul Iman</p>

  <div class="footer" aria-hidden="true">"Bersama kita kuat, bersama kita bahagia."</div>
</div>

<!-- Audio with volume control and fallback -->
<audio id="bg-music" autoplay loop preload="auto" volume="0.15" aria-label="Lagu latar gathering">
  <source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_1a1a7a7a7a.mp3?filename=chill-out-ambient-11043.mp3" type="audio/mpeg" />
  Your browser does not support the audio element.
</audio>

<script>
  // Set volume gently after page load for better UX
  window.addEventListener('load', () => {
    const audio = document.getElementById('bg-music');
    if(audio) {
      audio.volume = 0.15; // 15% volume for clear but non-intrusive sound
      audio.play().catch(() => {
        // Autoplay might be blocked, user interaction needed
        console.log('Autoplay prevented, user interaction required to play audio.');
      });
    }

    // Remove convety overlay after animation ends (3.5s)
    const convety = document.getElementById('convety-overlay');
    if(convety) {
      setTimeout(() => {
        convety.style.display = 'none';
      }, 3500);
    }
  });
</script>

</body>
</html>
