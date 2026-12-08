
<!DOCTYPE html>
<html>
<head>
  <title>Dodge the Blocks</title>
  <style>
    body {
      background: #222;
      color: white;
      text-align: center;
      font-family: Arial;
    }

    canvas {
      background: #eee;
      border: 3px solid white;
    }

    button {
      padding: 12px;
      margin: 5px;
      font-size: 20px;
    }
  </style>
</head>
<body>

<h1>Dodge the Blocks</h1>
<p>Score: <span id="score">0</span></p>

<canvas id="game" width="300" height="400"></canvas>

<br>
<button onclick="move(-25)">⬅️</button>
<button onclick="move(25)">➡️</button>
<button onclick="restart()">Restart</button>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let player = {
  x: 130,
  y: 350,
  size: 30
};

let block = {
  x: Math.random() * 270,
  y: 0,
  size: 30,
  speed: 3
};

let score = 0;
let gameOver = false;

function move(amount) {
  if (!gameOver) {
    player.x += amount;
    player.x = Math.max(0, Math.min(270, player.x));
  }
}

function draw() {
  ctx.clearRect(0, 0, 300, 400);

  // Player
  ctx.fillStyle = "blue";
  ctx.fillRect(player.x, player.y, 30, 30);

  // Falling block
  ctx.fillStyle = "red";
  ctx.fillRect(block.x, block.y, 30, 30);

  block.y += block.speed;

  // Collision
  if (
    player.x < block.x + 30 &&
    player.x + 30 > block.x &&
    player.y < block.y + 30 &&
    player.y + 30 > block.y
  ) {
    gameOver = true;
  }

  // Block reaches bottom
  if (block.y > 400) {
    block.y = 0;
    block.x = Math.random() * 270;
    score++;
    document.getElementById("score").textContent = score;
  }

  if (!gameOver) {
    requestAnimationFrame(draw);
  } else {
    ctx.fillStyle = "black";
    ctx.font = "30px Arial";
    ctx.fillText("GAME OVER", 65, 200);
  }
}

function restart() {
  player.x = 130;
  block.y = 0;
  block.x = Math.random() * 270;
  score = 0;
  gameOver = false;
  document.getElementById("score").textContent = score;
  draw();
}

draw();
</script>

</body>
</html>
