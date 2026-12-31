<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">
<meta name="theme-color" content="#070b1c">
<title>张三 · 个人主页</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
html{scroll-behavior:smooth}
body{
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  background:#070b1c;color:#e8ecf8;line-height:1.7;overflow-x:hidden;
}
canvas{position:fixed;inset:0;width:100%;height:100%;z-index:-1;display:block}
.wrap{max-width:860px;margin:0 auto;padding:0 22px}
.hero{min-height:100vh;min-height:100svh;display:flex;align-items:center;justify-content:center;text-align:center;position:relative}
.badge{display:inline-block;padding:6px 14px;margin-bottom:20px;border:1px solid rgba(255,255,255,.12);border-radius:999px;font-size:13px;color:#9aa3bd;background:rgba(255,255,255,.04)}
h1{font-size:clamp(34px,9vw,58px);line-height:1.15;margin-bottom:16px;font-weight:800;background:linear-gradient(135deg,#fff,#9db8ff,#a78bfa);-webkit-background-clip:text;background-clip:text;color:transparent}
.sub{color:#9aa3bd;font-size:clamp(15px,3.8vw,18px);margin-bottom:30px}
.btns{display:flex;gap:12px;justify-content:center;flex-wrap:wrap}
.btn{padding:12px 24px;border-radius:999px;text-decoration:none;font-size:15px;font-weight:600;transition:.2s}
.primary{background:linear-gradient(135deg,#6ea8fe,#a78bfa);color:#0a0e20}
.ghost{border:1px solid rgba(255,255,255,.15);color:#e8ecf8;background:rgba(255,255,255,.04)}
.btn:active{transform:scale(.97)}
section{padding:72px 0}
.label{font-size:12px;letter-spacing:2px;color:#6ea8fe;font-weight:700;margin-bottom:8px}
h2{font-size:clamp(24px,5vw,34px);margin-bottom:18px}
p.desc{color:#9aa3bd;margin-bottom:16px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px;margin-top:24px}
.card{background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.09);border-radius:16px;padding:20px}
.card h3{font-size:17px;margin:8px 0}
.card p{font-size:14px;color:#9aa3bd}
.icon{font-size:26px}
.contact a{display:flex;align-items:center;gap:14px;padding:16px 18px;margin-top:12px;border-radius:14px;background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.09);color:#e8ecf8;text-decoration:none}
.contact small{display:block;color:#9aa3bd;font-size:12px}
footer{border-top:1px solid rgba(255,255,255,.08);padding:28px 0;text-align:center;color:#8b93ad;font-size:13px}
</style>
</head>
<body>
<canvas id="sky"></canvas>

<header class="hero">
  <div class="wrap">
    <div class="badge">👋 欢迎来到我的个人主页</div>
    <h1>我是张三<br>全栈开发者</h1>
    <p class="sub">喜欢把想法变成能运行的东西。专注网页开发、自动化脚本与界面设计。</p>
    <div class="btns">
      <a class="btn primary" href="#projects">看看项目</a>
      <a class="btn ghost" href="#contact">联系我</a>
    </div>
  </div>
</header>

<section id="about">
  <div class="wrap">
    <div class="label">ABOUT</div>
    <h2>关于我</h2>
    <p class="desc">你好，我是张三，一名热爱技术与设计的开发者。平时喜欢折腾网页动效、小工具和自动化脚本。</p>
    <p class="desc">我相信好的产品既要能跑，也要好看。目前主要关注前端动画、自动化办公和轻量级全栈应用。</p>
    <div class="cards">
      <div class="card"><div class="icon">💻</div><h3>前端开发</h3><p>HTML / CSS / JavaScript / 响应式布局</p></div>
      <div class="card"><div class="icon">⚙️</div><h3>自动化</h3><p>Python 脚本、数据处理、批量任务</p></div>
      <div class="card"><div class="icon">🎨</div><h3>界面设计</h3><p>深色主题、动效、移动端体验</p></div>
    </div>
  </div>
</section>

<section id="projects">
  <div class="wrap">
    <div class="label">PROJECTS</div>
    <h2>项目</h2>
    <div class="cards">
      <div class="card"><div class="icon">🌌</div><h3>动态星空页</h3><p>Canvas 星空、视差、流星、手机触摸交互。</p></div>
      <div class="card"><div class="icon">📊</div><h3>Excel 自动统计</h3><p>Python 批量处理表格并生成报表。</p></div>
      <div class="card"><div class="icon">📝</div><h3>个人博客</h3><p>Markdown 静态博客，暗色主题。</p></div>
    </div>
  </div>
</section>

<section id="contact">
  <div class="wrap contact">
    <div class="label">CONTACT</div>
    <h2>联系我</h2>
    <a href="mailto:hello@example.com"><span>📧</span><div><strong>邮箱</strong><small>hello@example.com</small></div></a>
    <a href="https://github.com/AIO1966" target="_blank" rel="noopener"><span>🐙</span><div><strong>GitHub</strong><small>github.com/AIO1966</small></div></a>
    <a href="#"><span>💬</span><div><strong>微信</strong><small>your-wechat</small></div></a>
  </div>
</section>

<footer>© 2026 张三 · 用代码和热爱搭建</footer>

<script>
(() => {
  const canvas = document.getElementById('sky');
  const ctx = canvas.getContext('2d');
  let W, H, DPR, stars = [], meteors = [], bg;
  const sprites = [210, 200, 265, 45].map(hue => {
    const c = document.createElement('canvas');
    c.width = c.height = 64;
    const g = c.getContext('2d');
    const rg = g.createRadialGradient(32, 32, 0, 32, 32, 32);
    rg.addColorStop(0, `hsla(${hue},55%,96%,1)`);
    rg.addColorStop(.25, `hsla(${hue},55%,88%,.6)`);
    rg.addColorStop(1, `hsla(${hue},55%,70%,0)`);
    g.fillStyle = rg;
    g.fillRect(0, 0, 64, 64);
    return c;
  });

  function resize() {
    DPR = Math.min(devicePixelRatio || 1, 2);
    W = innerWidth;
    H = innerHeight;
    canvas.width = W * DPR;
    canvas.height = H * DPR;
    ctx.setTransform(DPR, 0, 0, DPR, 0, 0);
    bg = ctx.createLinearGradient(0, 0, 0, H);
    bg.addColorStop(0, '#070b1c');
    bg.addColorStop(.6, '#05070f');
    bg.addColorStop(1, '#0a0e20');
    const count = Math.floor(W * H / 2200);
    stars = Array.from({ length: count }, () => {
      const d = Math.random();
      return {
        x: Math.random() * W,
        y: Math.random() * H,
        r: .4 + d * 1.4,
        d,
        a: .25 + Math.random() * .75,
        s: .6 + Math.random() * 2.5,
        p: Math.random() * Math.PI * 2,
        img: sprites[Math.random() * 4 | 0]
      };
    });
  }

  function spawnMeteor() {
    const left = Math.random() < .5;
    const x = left ? -80 + Math.random() * W * .5 : W * .5 + Math.random() * W * .5;
    const y = -100 + Math.random() * H * .3;
    const sp = 500 + Math.random() * 350;
    const ang = left ? .5 + Math.random() * .3 : Math.PI - .5 - Math.random() * .3;
    meteors.push({
      x, y,
      vx: Math.cos(ang) * sp,
      vy: Math.sin(ang) * sp,
      len: 90 + Math.random() * 100,
      life: 0,
      max: .9 + Math.random() * .6
    });
  }

  let last = performance.now(), mt = 0, md = 2;

  function loop(now) {
    const dt = Math.min((now - last) / 1000, .05);
    last = now;
    const t = now / 1000;

    ctx.fillStyle = bg;
    ctx.fillRect(0, 0, W, H);

    for (const s of stars) {
      const a = s.a * (.55 + .45 * Math.sin(t * s.s + s.p));
      const size = s.r * 6;
      ctx.globalAlpha = a;
      ctx.drawImage(s.img, s.x - size / 2, s.y - size / 2, size, size);
    }
    ctx.globalAlpha = 1;

    mt += dt;
    if (mt > md) {
      mt = 0;
      md = 1.6 + Math.random() * 3;
      spawnMeteor();
    }

    for (let i = meteors.length - 1; i >= 0; i--) {
      const m = meteors[i];
      m.x += m.vx * dt;
      m.y += m.vy * dt;
      m.life += dt;

      if (m.life > m.max || m.x > W + 200 || m.y > H + 200) {
        meteors.splice(i, 1);
        continue;
      }

      const n = Math.hypot(m.vx, m.vy);
      const tx = m.x - m.vx / n * m.len;
      const ty = m.y - m.vy / n * m.len;
      const a = Math.sin(m.life / m.max * Math.PI);

      const g = ctx.createLinearGradient(m.x, m.y, tx, ty);
      g.addColorStop(0, `rgba(255,255,255,${a})`);
      g.addColorStop(1, 'rgba(190,225,255,0)');

      ctx.strokeStyle = g;
      ctx.lineWidth = 2;
      ctx.beginPath();
      ctx.moveTo(m.x, m.y);
      ctx.lineTo(tx, ty);
      ctx.stroke();
    }

    requestAnimationFrame(loop);
  }

  addEventListener('resize', resize);
  resize();
  requestAnimationFrame(loop);
})();
</script>
</body>
</html>#AIO1966.gith
