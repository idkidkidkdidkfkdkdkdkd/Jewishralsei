<!DOCTYPE html>
<html>
<head>
  <title>Your Special Birthday Present</title>
  <style>
    body { text-align: center; font-family: 'Comic Sans MS', cursive, sans-serif; background: #ffffff; color: #333; padding: 50px; }
    .paper { background: #fff8e1; color: #222; padding: 30px; max-width: 500px; margin: 20px auto; border-radius: 8px; box-shadow: 0 0 20px rgba(0,0,0,0.1); display: none; }
    #countdown { font-size: 28px; color: #ff69b4; }
    img { max-width: 100%; border-radius: 8px; }
  </style>
</head>
<body>
  <h1>Happy Birthday!</h1>
  <div id="countdown"></div>
  <div class="paper" id="giftPaper">
    <img src="poem.jpg" alt="Your poem image">
  </div>
  <script>
    const target = new Date('2026-12-25T00:00:00+02:00');
    const countdownEl = document.getElementById('countdown');
    const paperEl = document.getElementById('giftPaper');
    const tickSound = new Audio('https://www.soundjay.com/mechanical/sounds/clock-tick-1.mp3');
    const song = new Audio('https://cdn.pixabay.com/download/audio/2022/03/15/audio_8e7f9b7a2e.mp3?filename=dreams-of-love-and-literature-114371.mp3');
    song.loop = true;
    function updateCountdown() {
      const now = new Date();
      const diff = target - now;
      if (diff <= 0) {
        countdownEl.style.display = 'none';
        paperEl.style.display = 'block';
        song.pause();
        return;
      }
      tickSound.play();
      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
      const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
      const seconds = Math.floor((diff % (1000 * 60)) / 1000);
      countdownEl.textContent = `${days}d ${hours}h ${minutes}m ${seconds}s until gift opens!`;
    }
    updateCountdown();
    setInterval(updateCountdown, 1000);
    song.play();
  </script>
</body>
</html>
