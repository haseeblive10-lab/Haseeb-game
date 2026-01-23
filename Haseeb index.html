<!DOCTYPE html>
<html>
<head>
  <title>Haseeb Shooting Game</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      background: black;
      color: white;
      font-family: Arial;
      text-align: center;
    }

    #startScreen {
      height: 100vh;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }

    h1 {
      color: gold;
      font-size: 42px;
    }

    button {
      padding: 15px 30px;
      font-size: 18px;
      cursor: pointer;
    }

    #score {
      position: absolute;
      top: 10px;
      left: 10px;
      font-size: 20px;
    }

    canvas {
      display: none;
      background: #111;
      touch-action: manipulation;
    }
  </style>
</head>
<body>

<div id="startScreen">
  <h1>Welcome Haseeb</h1>
  <p>Shoot the balls 🎯</p>
  <button onclick="startGame()">Start Game</button>
</div>

<div id="score">Score: 0</div>
<canvas id="gameCanvas" width="360" height="500"></canvas>

<script>
  const canvas = document.getElementById("gameCanvas");
  const ctx = canvas.getContext("2d");
  const scoreText = document.getElementById("score");

  let bullets = [];
  let balls = [];
  let powerUps = [];
  let score = 0;
  let doubleShot = false;

  // Sounds
  const shootSound = new Audio("https://www.soundjay.com/mechanical/sounds/button-16.mp3");
  const hitSound = new Audio("https://www.soundjay.com/button/sounds/button-09.mp3");

  function startGame() {
    document.getElementById("startScreen").style.display = "none";
    canvas.style.display = "block";
    scoreText.style.display = "block";
    setInterval(createBall, 1000);
    setInterval(createPowerUp, 8000);
    requestAnimationFrame(gameLoop);
  }

  function createBall() {
    balls.push({
      x: Math.random() * (canvas.width - 30) + 15,
      y: 0,
      r: 15
    });
  }

  function createPowerUp() {
    powerUps.push({
      x: Math.random() * (canvas.width - 20) + 10,
      y: 0,
      r: 10
    });
  }

  function shoot() {
    shootSound.play();
    bullets.push({ x: canvas.width / 2, y: canvas.height - 30 });
    if (doubleShot) {
      bullets.push({ x: canvas.width / 2 - 20, y: canvas.height - 30 });
      bullets.push({ x: canvas.width / 2 + 20, y: canvas.height - 30 });
    }
  }

  // Mobile tap + mouse click
  canvas.addEventListener("click", shoot);
  canvas.addEventListener("touchstart", (e) => {
    e.preventDefault();
    shoot();
  });

  function gameLoop() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Shooter
    ctx.fillStyle = "cyan";
    ctx.fillRect(canvas.width / 2 - 20, canvas.height - 20, 40, 10);

    // Bullets
    ctx.fillStyle = "yellow";
    bullets.forEach((b, i) => {
      b.y -= 6;
      ctx.fillRect(b.x, b.y, 4, 12);
      if (b.y < 0) bullets.splice(i, 1);
    });

    // Balls
    ctx.fillStyle = "red";
    balls.forEach((ball, bi) => {
      ball.y += 2;
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2);
      ctx.fill();

      bullets.forEach((bullet, ui) => {
        if (
          bullet.x > ball.x - ball.r &&
          bullet.x < ball.x + ball.r &&
          bullet.y < ball.y + ball.r
        ) {
          hitSound.play();
          balls.splice(bi, 1);
          bullets.splice(ui, 1);
          score += 10;
          scoreText.innerText = "Score: " + score;
        }
      });
    });

    // Power-ups
    ctx.fillStyle = "lime";
    powerUps.forEach((p, pi) => {
      p.y += 2;
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fill();

      if (p.y > canvas.height - 30) {
        doubleShot = true;
        setTimeout(() => doubleShot = false, 5000);
        powerUps.splice(pi, 1);
      }
    });

    requestAnimationFrame(gameLoop);
  }
</script>

</body>
</html>
