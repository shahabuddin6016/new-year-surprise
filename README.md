<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Happy New Year 2027 — A Surprise for Meem</title>
  <style>
    body {
      margin: 0;
      font-family: system-ui, -apple-system, sans-serif;
      background: #0f1021;
      color: #fff;
      display: grid;
      place-items: center;
      min-height: 100vh;
      padding: 16px;
    }
    .card {
      width: 100%;
      max-width: 440px;
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.16);
      border-radius: 20px;
      padding: 24px;
      text-align: center;
    }
    .step { display: none; }
    .step.active { display: block; }
    canvas {
      width: 100%;
      height: 220px;
      background: rgba(0, 0, 0, 0.25);
      border-radius: 14px;
      touch-action: none;
      margin: 12px 0;
    }
    button, input {
      width: 100%;
      box-sizing: border-box;
      padding: 12px 14px;
      border-radius: 12px;
      border: none;
      margin-top: 10px;
      font-size: 15px;
    }
    button {
      background: #ff4d8d;
      color: #fff;
      font-weight: 600;
      cursor: pointer;
    }
    button.secondary {
      background: rgba(255, 255, 255, 0.16);
    }
    .note {
      font-size: 12px;
      opacity: 0.75;
      margin-top: 8px;
    }
  </style>
</head>
<body>
  <div class="card">
    <!-- ধাপ ১: খাম -->
    <section class="step active" id="step-envelope">
      <p>✉️ তোমার জন্য একটি ছোট্ট সারপ্রাইজ এসেছে</p>
      <div style="font-size:48px;">💌</div>
      <h2>To: Morium Jannat Meem 🤍🪷</h2>
      <p>নতুন বছরের এই উপহারটা শুধু তোমার জন্য।</p>
      <button onclick="goTo('step-heart')">খাম খুলে দেখো ✨</button>
    </section>

    <!-- ধাপ ১: হার্ট আঁকা -->
    <section class="step" id="step-heart">
      <h3>ধাপ ১: দরজা খুলতে নিচে একটি হার্ট আঁকো ❤️</h3>
      <canvas id="heartCanvas" width="380" height="220"></canvas>
      <button class="secondary" onclick="clearCanvas()">আবার আঁকো</button>
      <button id="unlockBtn" onclick="goTo('step-moments')" disabled>
        হার্ট আঁকলে দরজা খুলবে 🔒
      </button>
    </section>

    <!-- ধাপ ২: মুহূর্ত -->
    <section class="step" id="step-moments">
      <h3>ধাপ ২: কিছু সুন্দর মুহূর্ত, শুধু তোমার জন্য</h3>
      <div style="font-size:44px;">🏮</div>
      <div id="photoGallery"></div>
      <button onclick="startCountdown()">নতুন বছর শুরু হোক ✨</button>
    </section>

    <!-- কাউন্টডাউন -->
    <section class="step" id="step-countdown">
      <p>তোমার জন্য কাউন্টডাউন...</p>
      <div id="countNum" style="font-size:56px;font-weight:700;margin:12px 0;">3</div>
      <p>একটা নতুন বছর, আরও অনেক সুন্দর মুহূর্ত ♥</p>
    </section>

    <!-- চূড়ান্ত শুভেচ্ছা -->
    <section class="step" id="step-final">
      <h2>🎉 Happy New Year 2027!</h2>
      <h3>Morium Jannat Meem 🤍🪷</h3>
      <p id="promiseText">
        নতুন বছরের প্রতিটি দিন তোমার হাসি, শান্তি আর সুন্দর মুহূর্তে ভরে উঠুক।
        তোমার স্বপ্নগুলোকে সম্মান করব, তোমার কথা মন দিয়ে শুনব, আর প্রতিদিন ছোট ছোট যত্ন দিয়ে আমাদের সম্পর্কটাকে সুন্দর রাখার চেষ্টা করব। ভালো-মন্দ—সব সময় একে অপরের পাশে থাকব, ইনশাআল্লাহ। 🤍
      </p>
      <input id="wishInput" type="text" placeholder="তোমার উত্তর বা নতুন বছরের ইচ্ছেটা লিখো..." />
      <button onclick="shareWhatsApp()">WhatsApp-এ শেয়ার করো</button>
      <p class="note">শেয়ার বাটনে চাপ দিলে WhatsApp খুলবে; কাকে পাঠাবে, তুমি নিজে বেছে নিতে পারবে।</p>
    </section>
  </div>

  <script>
    const photos = []; // এখানে আপনার ছবির URL বা base64 যোগ করতে পারেন

    function goTo(id) {
      document.querySelectorAll('.step').forEach(el => el.classList.remove('active'));
      document.getElementById(id).classList.add('active');
    }

    // Canvas drawing
    const canvas = document.getElementById('heartCanvas');
    const ctx = canvas.getContext('2d');
    let drawing = false, strokes = 0;
    const unlockBtn = document.getElementById('unlockBtn');

    function pos(e) {
      const r = canvas.getBoundingClientRect();
      const t = e.touches ? e.touches[0] : e;
      return {
        x: (t.clientX - r.left) * (canvas.width / r.width),
        y: (t.clientY - r.top) * (canvas.height / r.height)
      };
    }

    canvas.addEventListener('pointerdown', e => {
      drawing = true;
      const p = pos(e);
      ctx.beginPath();
      ctx.moveTo(p.x, p.y);
    });

    canvas.addEventListener('pointermove', e => {
      if (!drawing) return;
      const p = pos(e);
      ctx.lineWidth = 4;
      ctx.lineCap = 'round';
      ctx.strokeStyle = '#ff4d8d';
      ctx.lineTo(p.x, p.y);
      ctx.stroke();
      strokes++;
      if (strokes > 25) {
        unlockBtn.disabled = false;
        unlockBtn.textContent = 'দরজা খুলে গেছে 🔓';
      }
    });

    ['pointerup', 'pointerleave'].forEach(ev =>
      canvas.addEventListener(ev, () => (drawing = false))
    );

    function clearCanvas() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      strokes = 0;
      unlockBtn.disabled = true;
      unlockBtn.textContent = 'হার্ট আঁকলে দরজা খুলবে 🔒';
    }

    function startCountdown() {
      goTo('step-countdown');
      let n = 3;
      const el = document.getElementById('countNum');
      el.textContent = n;
      const timer = setInterval(() => {
        n--;
        if (n > 0) {
          el.textContent = n;
        } else {
          clearInterval(timer);
          goTo('step-final');
        }
      }, 900);
    }

    function shareWhatsApp() {
      const reply = document.getElementById('wishInput').value.trim();
      const base = document.getElementById('promiseText').innerText.trim();
      const msg = encodeURIComponent(
        `Happy New Year 2027! 🤍🪷\n\n${base}${reply ? `\n\nইচ্ছে/উত্তর: ${reply}` : ''}`
      );
      window.open(`https://wa.me/?text=${msg}`, '_blank', 'noopener');
    }
  </script>
</body>
</html>
