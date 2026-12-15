<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<title>1945 콜세어 vs 제로센</title>
<style>
body{margin:0;background:#1c1917;display:flex;justify-content:center;align-items:center;height:100vh;color:#fef3c7;font-family:sans-serif}
canvas{background:#292524;border:2px solid #d97706}
</style>
</head>
<body>
<canvas id="c" width="420" height="560"></canvas>
<script>
const c = document.getElementById("c");
const ctx = c.getContext("2d");
const W = c.width;
const H = c.height;
const cols = ["#2563eb", "#0ea5e9", "#eab308", "#a855f7"];

let x = W / 2, y = H - 80, lv = 0, hp = 100, score = 0, over = false, t = 0;
let bullets = [], eBullets = [], enemies = [], mates = [];

c.addEventListener("mousemove", (e) => {
  const r = c.getBoundingClientRect();
  x = e.clientX - r.left;
  y = e.clientY - r.top;
});

c.addEventListener("mousedown", () => {
  if (over) {
    lv = 0; hp = 100; score = 0; over = false; t = 0;
    bullets = []; eBullets = []; enemies = []; mates = [];
  }
});

// 1945 아케이드 스타일 빈티지 전장 스크롤 배경
function drawVintage1945Bg() {
  const grad = ctx.createLinearGradient(0, 0, 0, H);
  grad.addColorStop(0, "#2b241d");
  grad.addColorStop(0.5, "#362d24");
  grad.addColorStop(1, "#23292e");
  ctx.fillStyle = grad;
  ctx.fillRect(0, 0, W, H);

  // 스크롤되는 전선 격자 라인 (1945 스트라이커즈 느낌)
  ctx.strokeStyle = "rgba(217, 119, 6, 0.11)";
  ctx.lineWidth = 1;
  const gridStep = 56;
  const offsetY = (t * 1.6) % gridStep;
  for (let gx = gridStep; gx < W; gx += gridStep) {
    ctx.beginPath();
    ctx.moveTo(gx, 0);
    ctx.lineTo(gx, H);
    ctx.stroke();
  }
  for (let gy = offsetY; gy < H; gy += gridStep) {
    ctx.beginPath();
    ctx.moveTo(0, gy);
    ctx.lineTo(W, gy);
    ctx.stroke();
  }

  // 스크롤되는 해안/육지 지형 실루엣
  ctx.fillStyle = "rgba(87, 74, 54, 0.24)";
  for (let i = 0; i < 4; i++) {
    const ly = ((t * 1.3 + i * 160) % (H + 120)) - 60;
    const lx = 45 + ((i * 97) % (W - 120));
    ctx.beginPath();
    ctx.moveTo(lx, ly);
    ctx.lineTo(lx + 75, ly - 18);
    ctx.lineTo(lx + 110, ly + 22);
    ctx.lineTo(lx + 55, ly + 52);
    ctx.lineTo(lx - 10, ly + 30);
    ctx.closePath();
    ctx.fill();
  }

  // 빈티지 상공 연기/구름
  ctx.fillStyle = "rgba(231, 229, 228, 0.08)";
  for (let i = 0; i < 6; i++) {
    const cy = ((t * 1.8 + i * 105) % (H + 80)) - 40;
    const cx = 40 + ((i * 83) % (W - 80));
    ctx.beginPath();
    ctx.ellipse(cx, cy, 62, 16, 0, 0, Math.PI * 2);
    ctx.ellipse(cx + 26, cy + 5, 40, 12, 0, 0, Math.PI * 2);
    ctx.fill();
  }

  // 빈티지 필름 비네팅 테두리
  const vig = ctx.createRadialGradient(W / 2, H / 2, W * 0.28, W / 2, H / 2, H * 0.72);
  vig.addColorStop(0, "rgba(0, 0, 0, 0)");
  vig.addColorStop(1, "rgba(12, 10, 9, 0.45)");
  ctx.fillStyle = vig;
  ctx.fillRect(0, 0, W, H);
}

// 회전하는 프로펠러 그리기
function drawPropeller(pyOffset, radius, spinAngle) {
  ctx.save();
  ctx.translate(0, pyOffset);

  // 프로펠러 회전 원판 잔상
  ctx.strokeStyle = "rgba(254, 243, 199, 0.25)";
  ctx.lineWidth = 1;
  ctx.beginPath();
  ctx.ellipse(0, 0, radius, radius * 0.22, 0, 0, Math.PI * 2);
  ctx.stroke();

  // 회전하는 양날 블레이드
  const bladeSpan = radius * Math.cos(spinAngle);
  ctx.strokeStyle = "#fef3c7";
  ctx.lineWidth = 2.4;
  ctx.beginPath();
  ctx.moveTo(-bladeSpan, 0);
  ctx.lineTo(bladeSpan, 0);
  ctx.stroke();

  ctx.restore();
}

// 1945년 F4U 콜세어 상단 실루엣
function drawCorsair(sx, sy, s, col) {
  ctx.save();
  ctx.translate(sx, sy);

  drawPropeller(-s * 1.05, s * 0.76, t * 0.75);

  // 주날개 (역갈매기익 꺾임 + 둥근 날개끝)
  ctx.fillStyle = col;
  ctx.beginPath();
  ctx.moveTo(-s * 0.24, -s * 0.28);
  ctx.lineTo(s * 0.24, -s * 0.28);
  ctx.lineTo(s * 1.24, s * 0.06);
  ctx.quadraticCurveTo(s * 1.32, s * 0.24, s * 1.16, s * 0.36);
  ctx.lineTo(s * 0.22, s * 0.14);
  ctx.lineTo(-s * 0.22, s * 0.14);
  ctx.lineTo(-s * 1.16, s * 0.36);
  ctx.quadraticCurveTo(-s * 1.32, s * 0.24, -s * 1.24, s * 0.06);
  ctx.closePath();
  ctx.fill();

  // 수평 꼬리날개
  ctx.beginPath();
  ctx.moveTo(-s * 0.16, s * 0.72);
  ctx.lineTo(s * 0.16, s * 0.72);
  ctx.lineTo(s * 0.62, s * 0.88);
  ctx.quadraticCurveTo(s * 0.66, s * 1.0, s * 0.54, s * 1.04);
  ctx.lineTo(-s * 0.54, s * 1.04);
  ctx.quadraticCurveTo(-s * 0.66, s * 1.0, -s * 0.62, s * 0.88);
  ctx.closePath();
  ctx.fill();

  // 동체
  ctx.fillStyle = "#1e3a8a";
  ctx.beginPath();
  ctx.moveTo(0, -s * 1.02);
  ctx.lineTo(s * 0.25, -s * 0.58);
  ctx.lineTo(s * 0.17, s * 0.96);
  ctx.lineTo(0, s * 1.1);
  ctx.lineTo(-s * 0.17, s * 0.96);
  ctx.lineTo(-s * 0.25, -s * 0.58);
  ctx.closePath();
  ctx.fill();

  // 수직 꼬리날개
  ctx.fillStyle = "#172554";
  ctx.beginPath();
  ctx.moveTo(0, s * 0.62);
  ctx.lineTo(s * 0.08, s * 1.06);
  ctx.lineTo(-s * 0.08, s * 1.06);
  ctx.closePath();
  ctx.fill();

  // 조종석 캐노피
  ctx.fillStyle = "#93c5fd";
  ctx.beginPath();
  ctx.ellipse(0, -s * 0.06, s * 0.1, s * 0.25, 0, 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

// 1945년 A6M 제로센 상단 실루엣
function drawZero(sx, sy, s, shooter) {
  ctx.save();
  ctx.translate(sx, sy);
  ctx.rotate(Math.PI);

  drawPropeller(-s * 1.03, s * 0.7, t * 0.68);

  // 주날개 (둥근 날개끝)
  ctx.fillStyle = shooter ? "#4d7c0f" : "#65a30d";
  ctx.beginPath();
  ctx.moveTo(-s * 0.2, -s * 0.22);
  ctx.lineTo(s * 0.2, -s * 0.22);
  ctx.quadraticCurveTo(s * 1.24, -s * 0.16, s * 1.26, s * 0.06);
  ctx.quadraticCurveTo(s * 1.24, s * 0.26, s * 0.2, s * 0.24);
  ctx.lineTo(-s * 0.2, s * 0.24);
  ctx.quadraticCurveTo(-s * 1.24, s * 0.26, -s * 1.26, s * 0.06);
  ctx.quadraticCurveTo(-s * 1.24, -s * 0.16, -s * 0.2, -s * 0.22);
  ctx.closePath();
  ctx.fill();

  // 수평 꼬리날개
  ctx.fillStyle = "#65a30d";
  ctx.beginPath();
  ctx.moveTo(-s * 0.14, s * 0.72);
  ctx.lineTo(s * 0.14, s * 0.72);
  ctx.lineTo(s * 0.58, s * 0.88);
  ctx.quadraticCurveTo(s * 0.62, s * 0.98, s * 0.5, s * 1.02);
  ctx.lineTo(-s * 0.5, s * 1.02);
  ctx.quadraticCurveTo(-s * 0.62, s * 0.98, -s * 0.58, s * 0.88);
  ctx.closePath();
  ctx.fill();

  // 동체
  ctx.fillStyle = "#5a8f0c";
  ctx.beginPath();
  ctx.moveTo(0, -s * 0.98);
  ctx.lineTo(s * 0.22, -s * 0.52);
  ctx.lineTo(s * 0.15, s * 0.94);
  ctx.lineTo(0, s * 1.08);
  ctx.lineTo(-s * 0.15, s * 0.94);
  ctx.lineTo(-s * 0.22, -s * 0.52);
  ctx.closePath();
  ctx.fill();

  // 수직 꼬리날개
  ctx.fillStyle = "#3f6212";
  ctx.beginPath();
  ctx.moveTo(0, s * 0.62);
  ctx.lineTo(s * 0.07, s * 1.04);
  ctx.lineTo(-s * 0.07, s * 1.04);
  ctx.closePath();
  ctx.fill();

  // 스피너 & 날개 붉은 마크
  ctx.fillStyle = shooter ? "#ff1e56" : "#dc2626";
  ctx.beginPath();
  ctx.arc(0, -s * 0.92, s * 0.15, 0, Math.PI * 2);
  ctx.fill();

  ctx.fillStyle = "#ef4444";
  ctx.beginPath();
  ctx.arc(s * 0.82, s * 0.03, s * 0.11, 0, Math.PI * 2);
  ctx.arc(-s * 0.82, s * 0.03, s * 0.11, 0, Math.PI * 2);
  ctx.fill();

  ctx.restore();
}

function loop() {
  drawVintage1945Bg();
  let spd = Math.min(2.5, 1 + t / 1800 + score / 800);

  if (!over) {
    t++;
    const shots = lv + 1;
    const fGap = Math.max(8, Math.floor(15 / spd));
    const eGap = Math.max(14, Math.floor(34 / spd));
    const mGap = Math.max(360, Math.floor(520 / spd));

    if (t % fGap === 0) {
      for (let i = 0; i < shots; i++) {
        const off = i - (shots - 1) / 2;
        bullets.push({ x: x + off * 12, y: y - 18, vx: off * 1.5, vy: -7.5 * spd, r: 6 + lv, b: 0 });
      }
    }

    if (t % eGap === 0) {
      const shooter = Math.random() < 0.35;
      enemies.push({ x: 28 + Math.random() * (W - 56), y: -20, vx: (Math.random() - 0.5) * 2 * spd, hp: shooter ? 30 : 20, shooter: shooter, cd: 50 });
    }

    if (t % mGap === 0 && Math.random() < 0.45) {
      mates.push({ x: 30 + Math.random() * (W - 60), y: -20, mLv: lv });
    }

    for (let i = bullets.length - 1; i >= 0; i--) {
      const b = bullets[i];
      b.x += b.vx;
      b.y += b.vy;
      let wall = false;
      if (b.x - b.r < 0) { b.x = b.r; b.vx = Math.abs(b.vx); wall = true; }
      else if (b.x + b.r > W) { b.x = W - b.r; b.vx = -Math.abs(b.vx); wall = true; }
      if (b.y - b.r < 0) { b.y = b.r; b.vy = Math.abs(b.vy); wall = true; }
      if (wall) { b.b++; if (b.b > 3) { bullets.splice(i, 1); continue; } }
      if (b.y > H + 20) { bullets.splice(i, 1); continue; }

      let hit = false;
      for (let j = enemies.length - 1; j >= 0; j--) {
        if (Math.hypot(b.x - enemies[j].x, b.y - enemies[j].y) < b.r + 17) {
          enemies[j].hp -= 15;
          bullets.splice(i, 1);
          hit = true;
          if (enemies[j].hp <= 0) { score += enemies[j].shooter ? 20 : 10; enemies.splice(j, 1); }
          break;
        }
      }
      if (hit) continue;
    }

    for (let i = enemies.length - 1; i >= 0; i--) {
      const e = enemies[i];
      e.x += e.vx;
      e.y += 2.1 * spd;
      if (e.x < 20 || e.x > W - 20) e.vx *= -1;
      if (e.shooter) {
        e.cd--;
        if (e.cd <= 0 && e.y > 20 && e.y < H - 140) {
          e.cd = Math.max(45, Math.floor(75 / spd));
          const dx = x - e.x, dy = y - e.y, d = Math.max(1, Math.hypot(dx, dy));
          eBullets.push({ x: e.x, y: e.y + 14, vx: (dx / d) * 3.2 * spd, vy: (dy / d) * 3.2 * spd, r: 6 });
        }
      }
      if (Math.hypot(x - e.x, y - e.y) < 28) {
        hp -= 20; enemies.splice(i, 1);
        if (hp <= 0) over = true;
      } else if (e.y > H + 20) enemies.splice(i, 1);
    }

    for (let i = eBullets.length - 1; i >= 0; i--) {
      const eb = eBullets[i];
      eb.x += eb.vx; eb.y += eb.vy;
      if (eb.x < -10 || eb.x > W + 10 || eb.y < -10 || eb.y > H + 20) { eBullets.splice(i, 1); continue; }
      if (Math.hypot(x - eb.x, y - eb.y) < 18 + eb.r) {
        hp -= 12; eBullets.splice(i, 1);
        if (hp <= 0) over = true;
      }
    }

    for (let i = mates.length - 1; i >= 0; i--) {
      mates[i].y += 1.7 * spd;
      if (Math.hypot(x - mates[i].x, y - mates[i].y) < 32) {
        if (mates[i].mLv === lv && lv < 1) lv++;
        score += 30; hp = Math.min(100, hp + 20);
        mates.splice(i, 1);
      } else if (mates[i].y > H + 20) mates.splice(i, 1);
    }
  }

  for (const b of bullets) {
    ctx.fillStyle = cols[lv]; ctx.beginPath(); ctx.arc(b.x, b.y, b.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = "#fde047"; ctx.stroke();
  }
  for (const eb of eBullets) {
    ctx.fillStyle = "#ff1e56"; ctx.beginPath(); ctx.arc(eb.x, eb.y, eb.r, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = "#ffb3c6"; ctx.lineWidth = 2; ctx.stroke();
  }
  for (const e of enemies) drawZero(e.x, e.y, 17, e.shooter);
  for (const m of mates) {
    drawCorsair(m.x, m.y, 16, cols[m.mLv]);
    ctx.strokeStyle = "#fde047"; ctx.beginPath(); ctx.arc(m.x, m.y, 22, 0, Math.PI * 2); ctx.stroke();
  }
  if (!over) drawCorsair(x, y, 18 + lv * 2, cols[lv]);

  ctx.fillStyle = "#fef3c7"; ctx.font = "14px sans-serif";
  ctx.fillText("점수:" + score + " HP:" + hp + " 단계:" + (lv + 1) + " 속도:" + spd.toFixed(1) + "x", 10, 24);

  if (over) {
    ctx.fillStyle = "rgba(0,0,0,0.7)"; ctx.fillRect(0, 0, W, H);
    ctx.fillStyle = "#fff"; ctx.font = "20px sans-serif"; ctx.textAlign = "center";
    ctx.fillText("GAME OVER (클릭 재시작)", W / 2, H / 2); ctx.textAlign = "left";
  }
  requestAnimationFrame(loop);
}
loop();
</script>
</body>
</html>
