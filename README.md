</html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<title>Nachtschicht Zombie Survival</title>

<style>
* {
  box-sizing: border-box;
  touch-action: none;
}

body {
  margin: 0;
  background: #080e10;
  color: white;
  font-family: Arial, sans-serif;
  overflow: hidden;
  user-select: none;
}

header {
  height: 65px;
  background: #101b1b;
  display: flex;
  justify-content: space-around;
  align-items: center;
  font-size: 13px;
  flex-wrap: wrap;
}

header b {
  color: #80ffae;
}

canvas {
  display: block;
  width: 100vw;
  height: calc(100dvh - 65px);
  background: #101b18;
}

#controls {
  position: fixed;
  bottom: 20px;
  left: 0;
  right: 0;
  display: flex;
  justify-content: space-between;
  padding: 0 25px;
  pointer-events: none;
}

.control {
  width: 105px;
  height: 105px;
  border-radius: 50%;
  border: 3px solid #80ffae;
  background: #173c2dcc;
  color: white;
  font-size: 17px;
  font-weight: bold;
  pointer-events: auto;
}

#fire {
  background: #6b2929dd;
  border-color: #ff7777;
}

#shop {
  position: fixed;
  top: 80px;
  right: 10px;
  background: #13251f;
  border: 2px solid #80ffae;
  border-radius: 12px;
  padding: 12px;
  width: 190px;
  z-index: 3;
}

#shop button, #overlay button {
  width: 100%;
  margin: 4px 0;
  padding: 10px;
  border: 0;
  border-radius: 7px;
  background: #80ffae;
  color: #08120b;
  font-weight: bold;
}

#shop button:disabled {
  opacity: .4;
}

#overlay {
  display: none;
  position: fixed;
  inset: 0;
  background: #000e;
  z-index: 5;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.panel {
  background: #14251d;
  border: 2px solid #80ffae;
  border-radius: 15px;
  padding: 25px;
  width: min(85%, 350px);
}

#message {
  font-size: 12px;
  color: #a5eebc;
}
</style>
</head>

<body>

<header>
  <span>🧟 NACHTSCHICHT</span>
  <span>Punkte: <b id="score">0</b></span>
  <span>🏆 Rekord: <b id="high">0</b></span>
  <span>🪙 <b id="coins">0</b></span>
  <span>❤️ <b id="health">100</b></span>
  <span>Welle: <b id="wave">1</b></span>
</header>

<canvas id="game"></canvas>

<div id="shop">
  <b>🛒 ÜBERLEBENDEN-SHOP</b>
  <button id="damage">Mehr Schaden – 50 🪙</button>
  <button id="speed">Mehr Tempo – 40 🪙</button>
  <button id="heal">Heilung – 30 🪙</button>
  <button id="rapid">Schnellfeuer – 60 🪙</button>
  <div id="message">Besiege Zombies für Taler!</div>
</div>

<div id="controls">
  <button class="control" id="move">Laufen</button>
  <button class="control" id="fire">FEUER</button>
</div>

<div id="overlay">
  <div class="panel">
    <h1>GAME OVER</h1>
    <h2 id="finalScore"></h2>
    <p id="finalWave"></p>
    <button onclick="restart()">NOCHMAL SPIELEN</button>
  </div>
</div>

<script>
const canvas = document.getElementById("game");
const ctx = canvas.getContext("2d");

let W, H;

function resize() {
  W = canvas.width = window.innerWidth;
  H = canvas.height = window.innerHeight - 65;
}

window.addEventListener("resize", resize);
resize();

let score = 0;
let coins = 0;
let wave = 1;
let high = Number(localStorage.getItem("nachtHigh") || 0);

let player = {};
let zombies = [];
let bullets = [];
let particles = [];

let running = true;
let last = 0;
let spawnTimer = 0;
let fireTimer = 0;
let damage = 1;
let speed = 190;
let fireRate = 0.22;

const $ = id => document.getElementById(id);

function start() {
  player = {
    x: W / 2,
    y: H / 2,
    hp: 100,
    radius: 15,
    invincible: 0
  };

  zombies = [];
  bullets = [];
  particles = [];

  score = 0;
  coins = 0;
  wave = 1;
  damage = 1;
  speed = 190;
  fireRate = 0.22;
  spawnTimer = 0;
  fireTimer = 0;
  running = true;

  $("overlay").style.display = "none";
  updateUI();
}

function updateUI() {
  $("score").textContent = score;
  $("coins").textContent = coins;
  $("health").textContent = Math.ceil(player.hp);
  $("wave").textContent = wave;
  $("high").textContent = high;

  $("damage").disabled = coins < 50;
  $("speed").disabled = coins < 40;
  $("heal").disabled = coins < 30 || player.hp >= 100;
  $("rapid").disabled = coins < 60;
}

function buy(price, action, text) {
  if (!running) return;

  if (coins < price) {
    $("message").textContent = "Nicht genug Taler!";
    return;
  }

  coins -= price;
  action();

  $("message").textContent = text;
  updateUI();
}

$("damage").onclick = () =>
  buy(50, () => damage++, "Schaden verbessert!");

$("speed").onclick = () =>
  buy(40, () => speed += 35, "Du bist schneller!");

$("heal").onclick = () =>
  buy(30, () => player.hp = Math.min(100, player.hp + 35),
      "Energie wiederhergestellt!");

$("rapid").onclick = () =>
  buy(60, () => fireRate = Math.max(0.07, fireRate - 0.04),
      "Schnellfeuer aktiviert!");

function spawnZombie() {
  let side = Math.floor(Math.random() * 4);
  let x, y;

  if (side === 0) { x = Math.random() * W; y = -25; }
  if (side === 1) { x = W + 25; y = Math.random() * H; }
  if (side === 2) { x = Math.random() * W; y = H + 25; }
  if (side === 3) { x = -25; y = Math.random() * H; }

  const boss = score > 0 && score % 250 < 10 &&
    Math.random() < 0.12;

  zombies.push({
    x, y,
    hp: boss ? 12 + wave * 2 : 2 + wave * 0.3,
    radius: boss ? 25 : 15,
    speed: boss ? 35 + wave : 45 + wave * 3,
    boss
  });
}

let moveX = 0;
let moveY = 0;
let firing = false;
let target = { x: W / 2, y: H / 2 };

const moveButton = $("move");
const fireButton = $("fire");

let movePointer = null;
let origin = null;

moveButton.addEventListener("pointerdown", e => {
  movePointer = e.pointerId;
  origin = { x: e.clientX, y: e.clientY };
  moveButton.setPointerCapture(e.pointerId);
});

moveButton.addEventListener("pointermove", e => {
  if (e.pointerId !== movePointer) return;

  let dx = e.clientX - origin.x;
  let dy = e.clientY - origin.y;
  let length = Math.hypot(dx, dy) || 1;

  moveX = dx / length * Math.min(1, length / 35);
  moveY = dy / length * Math.min(1, length / 35);
});

function stopMove() {
  moveX = 0;
  moveY = 0;
  movePointer = null;
}

moveButton.addEventListener("pointerup", stopMove);
moveButton.addEventListener("pointercancel", stopMove);

fireButton.addEventListener("pointerdown", e => {
  firing = true;
  fireButton.setPointerCapture(e.pointerId);
});

fireButton.addEventListener("pointerup", () => firing = false);
fireButton.addEventListener("pointercancel", () => firing = false);

canvas.addEventListener("pointerdown", e => {
  target.x = e.clientX;
  target.y = e.clientY - 65;
});

canvas.addEventListener("pointermove", e => {
  if (e.buttons) {
    target.x = e.clientX;
    target.y = e.clientY - 65;
  }
});

window.addEventListener("keydown", e => {
  keys[e.key.toLowerCase()] = true;
});

window.addEventListener("keyup", e => {
  keys[e.key.toLowerCase()] = false;
});

let keys = {};

function shoot() {
  if (zombies.length === 0) return;

  let nearest = zombies.reduce((a, b) =>
    Math.hypot(a.x-player.x,a.y-player.y) <
    Math.hypot(b.x-player.x,b.y-player.y) ? a : b
  );

  let angle = Math.atan2(
    nearest.y-player.y,
    nearest.x-player.x
  );

  bullets.push({
    x: player.x,
    y: player.y,
    vx: Math.cos(angle) * 520,
    vy: Math.sin(angle) * 520,
    life: 1,
    damage
  });
}

function update(dt) {
  if (!running) return;

  let dx = moveX;
  let dy = moveY;

  if (keys.w || keys.arrowup) dy -= 1;
  if (keys.s || keys.arrowdown) dy += 1;
  if (keys.a || keys.arrowleft) dx -= 1;
  if (keys.d || keys.arrowright) dx += 1;

  let length = Math.hypot(dx, dy) || 1;

  player.x += dx / length * speed * dt;
  player.y += dy / length * speed * dt;

  player.x = Math.max(15, Math.min(W-15, player.x));
  player.y = Math.max(15, Math.min(H-15, player.y));

  player.invincible = Math.max(0, player.invincible-dt);

  fireTimer -= dt;

  if ((firing || keys[" "]) && fireTimer <= 0) {
    shoot();
    fireTimer = fireRate;
  }

  spawnTimer -= dt;

  if (spawnTimer <= 0) {
    spawnZombie();
    spawnTimer = Math.max(0.25, 1.1 - wave * 0.05);
  }

  if (score >= wave * 150) wave++;

  for (let z of zombies) {
    let a = Math.atan2(player.y-z.y, player.x-z.x);

    z.x += Math.cos(a) * z.speed * dt;
    z.y += Math.sin(a) * z.speed * dt;

    if (Math.hypot(z.x-player.x,z.y-player.y) <
        z.radius+player.radius && player.invincible <= 0) {

      player.hp -= z.boss ? 18 : 10;
      player.invincible = 0.7;

      if (player.hp <= 0) endGame();
    }
  }

  for (let b of bullets) {
    b.x += b.vx * dt;
    b.y += b.vy * dt;
    b.life -= dt;

    for (let z of zombies) {
      if (!b.dead && Math.hypot(b.x-z.x,b.y-z.y) <
          z.radius+5) {

        b.dead = true;
        z.hp -= b.damage;

        if (z.hp <= 0) {
          z.dead = true;
          score += z.boss ? 50 : 10;
          coins += z.boss ? 50 : 10;

          if (score > high) {
            high = score;
            localStorage.setItem("nachtHigh", high);
          }
        }
      }
    }
  }

  bullets = bullets.filter(b =>
    !b.dead && b.life > 0
  );

  zombies = zombies.filter(z => !z.dead);

  updateUI();
}

function draw() {
  ctx.clearRect(0,0,W,H);

  ctx.fillStyle = "#101b18";
  ctx.fillRect(0,0,W,H);

  ctx.strokeStyle = "#1a3028";

  for (let x=0; x<W; x+=45) {
    ctx.beginPath();
    ctx.moveTo(x,0);
    ctx.lineTo(x,H);
    ctx.stroke();
  }

  for (let y=0; y<H; y+=45) {
    ctx.beginPath();
    ctx.moveTo(0,y);
    ctx.lineTo(W,y);
    ctx.stroke();
  }

  // Player
  ctx.fillStyle = "#a8ffbf";
  ctx.beginPath();
  ctx.arc(player.x,player.y,player.radius,0,Math.PI*2);
  ctx.fill();

  ctx.fillStyle = "#55bb80";
  ctx.fillRect(player.x,player.y-5,20,10);

  // Zombies
  for (let z of zombies) {
    ctx.fillStyle = z.boss ? "#ad74d5" : "#579d6b";

    ctx.beginPath();
    ctx.arc(z.x,z.y,z.radius,0,Math.PI*2);
    ctx.fill();

    ctx.fillStyle = "#16251b";
    ctx.fillRect(z.x-6,z.y-4,4,4);
    ctx.fillRect(z.x+4,z.y-4,4,4);

    if (z.boss) {
      ctx.strokeStyle = "#e4c3ff";
      ctx.lineWidth = 3;
      ctx.stroke();
    }
  }

  // Energy shots
  ctx.fillStyle = "#d4ffe3";

  for (let b of bullets) {
    ctx.beginPath();
    ctx.arc(b.x,b.y,5,0,Math.PI*2);
    ctx.fill();
  }
}

function endGame() {
  running = false;

  $("finalScore").textContent = "Punkte: " + score;
  $("finalWave").textContent = "Erreichte Welle: " + wave;
  $("overlay").style.display = "flex";
}

function restart() {
  start();
}

function loop(time) {
  let dt = Math.min((time-last)/1000 || 0, 0.04);
  last = time;

  update(dt);
  draw();

  requestAnimationFrame(loop);
}

start();
requestAnimationFrame(loop);

</script>
</body>
</html>
