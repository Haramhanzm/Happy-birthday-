# Happy-birthday-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Happy Birthday Chaudhary Saab 💖</title>
<style>
  body {
    background-color: #ffd9e8;
    color: #333;
    font-family: "Poppins", sans-serif;
    text-align: center;
    overflow-x: hidden;
    margin: 0;
  }
  .sparkles {
    position: fixed;
    width: 100%;
    height: 100%;
    pointer-events: none;
    overflow: hidden;
    top: 0;
    left: 0;
  }
  .sparkle {
    position: absolute;
    width: 5px;
    height: 5px;
    background: white;
    border-radius: 50%;
    opacity: 0.8;
    animation: sparkleMove 6s linear infinite;
  }
  @keyframes sparkleMove {
    0% {
      transform: translateY(0) scale(1);
      opacity: 0.8;
    }
    100% {
      transform: translateY(-100vh) scale(0);
      opacity: 0;
    }
  }
  .banner {
    font-size: 2em;
    color: #ff5da2;
    margin-top: 20px;
  }
  .date {
    font-weight: bold;
    font-size: 1.2em;
    color: #ff7eb9;
    margin-top: 25px;
  }
  .message {
    background: #fff;
    border-radius: 20px;
    margin: 15px auto;
    padding: 15px;
    width: 90%;
    max-width: 450px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
  }
  .teddy {
    margin-top: 40px;
    font-size: 1.3em;
    color: #ff5da2;
  }
  .candle {
    position: relative;
    margin: 20px auto;
    width: 40px;
    height: 70px;
    background: #ffadc6;
    border-radius: 10px;
    cursor: pointer;
  }
  .flame {
    position: absolute;
    top: -20px;
    left: 50%;
    width: 20px;
    height: 30px;
    background: radial-gradient(ellipse at center, #ffce00 0%, #ff8b00 70%);
    border-radius: 50%;
    transform: translateX(-50%);
    animation: flicker 0.3s infinite alternate;
  }
  @keyframes flicker {
    from { transform: translateX(-50%) scale(1); opacity: 1; }
    to { transform: translateX(-50%) scale(1.1); opacity: 0.9; }
  }
</style>
</head>
<body>
<div class="sparkles"></div>
<div class="candle" onclick="blowCandle()">
  <div class="flame" id="flame"></div>
</div>
<div class="banner">🎀 Happy Birthday 🎀</div>
<div class="date">22 October 2025 — A Magical Day 💞</div>

<div class="message"><b>30 Jan 2025:</b><br>
I still remember the day we were sitting alone in the library, holding our feelings for each other — and then you confessed that you love me. That moment changed everything in my life. I saw someone for the first time as my partner. You were nervous, but I’m so glad you did.</div>

<div class="message"><b>4 Feb 2025:</b><br>
The day we committed to each other. I still have your words written on my register, and when you get old, I’ll show them to our grandkids so they know how much you loved me. I’m grateful for everything.</div>

<div class="message"><b>11 April 2025:</b><br>
The first time we met outside college. Maybe that was the first time we were so close to each other. You asked me how I knew I loved you — and I realized I could do anything for you. That was the day you kissed my hand for the very first time. A moment I can’t explain 💕</div>

<div class="message"><b>22 April 2025:</b><br>
The second time we met, we were together on the bike. The day was so special. I remember every detail — that day I heard your heartbeat 💞</div>

<div class="message"><b>30 April 2025:</b><br>
The third time we met, you were so happy and glowing. You kept saying you were happy — and I could feel it. You were my happiness that day.</div>

<div class="message"><b>19 May 2025:</b><br>
Ahhh this day — how could I ever forget it? The day we met in a way words can’t describe. Our first hug, our first kiss, and that beautiful feeling of being together 🥺❤️</div>

<div class="teddy">🧸 Here’s your cute white teddy, my Chaudhary Saab 🤍 I love you so much 💗</div>

<script>
function blowCandle() {
  const flame = document.getElementById('flame');
  flame.style.display = 'none';
  alert("💨 Candle blown out by Haram's love 💞");
}

function createSparkles() {
  const container = document.querySelector('.sparkles');
  for (let i = 0; i < 25; i++) {
    const sparkle = document.createElement('div');
    sparkle.classList.add('sparkle');
    sparkle.style.left = Math.random() * 100 + '%';
    sparkle.style.top = Math.random() * 100 + '%';
    sparkle.style.animationDelay = Math.random() * 6 + 's';
    container.appendChild(sparkle);
  }
}
createSparkles();
</script>
</body>
</html>
