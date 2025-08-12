<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>I Love You Sorry Na</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Pacifico&family=Quicksand:wght@500&display=swap');

    body {
      font-family: 'Quicksand', sans-serif;
      background: linear-gradient(145deg, #0f0f0f, #1a1a1a);
      color: white;
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      cursor: pointer;
      overflow: hidden; /* hide overflow for falling hearts */
      position: relative;
      z-index: 1;
    }

    #wrapper {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 20px;
      z-index: 10; /* on top of hearts */
      position: relative;
    }

    .line {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .line span {
      font-family: 'Pacifico', cursive;
      font-size: 64px;
      opacity: 0;
      display: inline-block;
      background: linear-gradient(to right, #ff6ec4, #7873f5);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 2px 2px 8px rgba(255, 110, 196, 0.3);
      transition: transform 0.3s ease;
      user-select: none;
    }

    .line span:hover {
      transform: scale(1.2);
    }

    /* Falling hearts container */
    #hearts-container {
      position: fixed;
      top: 0; left: 0;
      width: 100vw;
      height: 100vh;
      pointer-events: none;
      overflow: hidden;
      z-index: 0;
    }

    .heart {
      position: absolute;
      top: -50px;
      font-size: 24px;
      opacity: 0.8;
      user-select: none;
      animation-name: fall;
      animation-timing-function: linear;
      animation-iteration-count: infinite;
      will-change: transform, opacity;
    }

    @keyframes fall {
      to {
        transform: translateY(110vh);
        opacity: 0;
      }
    }
  </style>
</head>
<body>

  <div id="wrapper">
    <!-- First Line: I LOVE YOU -->
    <div class="line" id="line1">
      <span id="i">I</span>
      <span id="l">L</span>
      <span id="o1">O</span>
      <span id="v">V</span>
      <span id="e">E</span>
      <span id="y">Y</span>
      <span id="o2">O</span>
      <span id="u">U</span>
    </div>

    <!-- Second Line: SORRY NA -->
    <div class="line" id="line2">
      <span id="s">S</span>
      <span id="o3">O</span>
      <span id="r1">R</span>
      <span id="r2">R</span>
      <span id="y2">Y</span>
      <span id="n">N</span>
      <span id="a">A</span>
    </div>
  </div>

  <!-- Falling hearts container -->
  <div id="hearts-container"></div>

  <!-- Mo.js library -->
  <script src="https://cdn.jsdelivr.net/npm/@mojs/core"></script>

  <script>
    // Animation function
    const playAnimation = () => {
      const letters = Array.from(document.querySelectorAll(".line span"));

      // Reset opacity for looping
      letters.forEach((el) => {
        el.style.opacity = 0;
      });

      const timeline = new mojs.Timeline();

      // Animate each letter sliding in with opacity
      letters.forEach((el, index) => {
        timeline.add(
          new mojs.Html({
            el,
            x: { [-100 + index * 3]: 0 },
            opacity: { 0: 1 },
            duration: 600,
            delay: index * 100,
            easing: "sin.inOut",
          })
        );
      });

      // Heart emoji burst at the end (on last letter)
      const lastLetter = letters[letters.length - 1];
      const rect = lastLetter.getBoundingClientRect();

      const heartBurst = new mojs.Burst({
        left: 0,
        top: 0,
        x: rect.left + rect.width / 2,
        y: rect.top + rect.height / 2,
        radius: { 0: 100 },
        count: 10,
        children: {
          shape: "circle",
          fill: "transparent",
          radius: 20,
          angle: { 0: 360 },
          duration: 2000,
          isSwirl: true,
          swirlSize: 15,
          swirlFrequency: 2,
          childOptions: {
            radius: 20,
            render: function (el, i) {
              const span = document.createElement("span");
              span.innerHTML = "❤️";
              span.style.fontSize = "24px";
              el.appendChild(span);
            },
          }
        }
      });

      timeline.add(
        new mojs.Tween({
          delay: letters.length * 100 + 200,
          onStart: () => {
            heartBurst.replay();
          }
        })
      );

      timeline.play();
    };

    // Play on load and loop every 6 seconds
    playAnimation();
    setInterval(playAnimation, 6000);

    // Replay on click anywhere
    document.body.addEventListener("click", () => {
      playAnimation();
    });


    // Falling hearts effect
    const createHeart = () => {
      const heart = document.createElement('div');
      heart.classList.add('heart');
      heart.textContent = '❤️'; // Change emoji here if you want

      heart.style.left = Math.random() * 100 + 'vw';        // Random horizontal start
      heart.style.fontSize = (12 + Math.random() * 20) + 'px'; // Random size 12-32px
      heart.style.animationDuration = (5 + Math.random() * 5) + 's'; // Duration 5-10s
      heart.style.animationDelay = '0s';

      document.getElementById('hearts-container').appendChild(heart);

      // Remove heart after animation to avoid DOM overload
      setTimeout(() => {
        heart.remove();
      }, parseFloat(heart.style.animationDuration) * 1000);
    };

    // Spawn hearts every 300ms
    setInterval(createHeart, 300);
  </script>
</body>
</html>
