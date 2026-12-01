<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Сайт школы</title>
  <meta name="description" content="Официальный сайт школы: расписание уроков, учителя, координаторы, новости, рейтинг классов и личные кабинеты для учеников, родителей и учителей.">
  <meta name="theme-color" content="#3b5bfd">
  <meta property="og:title" content="Сайт школы">
  <meta property="og:description" content="Расписание, новости, учителя, рейтинг классов и личные кабинеты.">
  <meta property="og:type" content="website">
  <!-- Защита: браузер разрешит загружать код только с этого сайта и проверенных адресов -->
  <meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://*.supabase.co wss://*.supabase.co https://api.web3forms.com https://cdn.jsdelivr.net; frame-src https://www.youtube-nocookie.com; object-src 'none'; base-uri 'self'; form-action 'self'">
  <meta name="referrer" content="strict-origin-when-cross-origin">
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='16' fill='%233b5bfd'/%3E%3Cpath d='M32 14 10 25l22 11 22-11zM18 31v10c0 4 7 8 14 8s14-4 14-8V31l-14 7z' fill='white'/%3E%3C/svg%3E">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Manrope:wght@500;600;700;800&family=Inter:wght@400;500;600&display=swap">
  <link rel="stylesheet" href="style.css">
  <script type="module" src="app.js"></script>
</head>
<body>
  <main id="main" class="container" tabindex="-1">
    <noscript>Для работы сайта включите JavaScript в браузере.</noscript>
  </main>
</body>
</html>
/* ============================================================
   style.css — дизайн сайта. Цвета меняются в :root ниже.
   ============================================================ */
:root {
  --bg: #f6f7fb;
  --bg-2: #eef1fa;
  --surface: #ffffff;
  --surface-2: #f3f5fb;
  --text: #0f172a;
  --muted: #5b6478;
  --border: #e3e7f0;
  --primary: #3b5bfd;
  --primary-2: #7c3aed;
  --primary-soft: #e8edff;
  --accent: #f59e0b;
  --green: #16a34a; --green-soft: #dcfce7;
  --red: #dc2626; --red-soft: #fee2e2;
  --orange: #ea580c; --orange-soft: #ffedd5;
  --blue: #2563eb; --blue-soft: #dbeafe;
  --shadow: 0 1px 2px rgba(15, 23, 42, .05), 0 8px 24px rgba(15, 23, 42, .06);
  --shadow-lg: 0 20px 50px rgba(30, 41, 99, .14);
  --radius: 18px;
  --radius-sm: 12px;
  --glass: rgba(255, 255, 255, .72);
  --font: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, sans-serif;
  --font-head: 'Manrope', 'Inter', system-ui, sans-serif;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0b1020; --bg-2: #10172d; --surface: #131a2e; --surface-2: #1a2238; --text: #e8ecf7; --muted: #9aa4bd;
    --border: #253050; --primary: #6d8bff; --primary-2: #a78bfa; --primary-soft: #1c2650;
    --green-soft: #12301f; --red-soft: #3a1518; --orange-soft: #3a2210; --blue-soft: #14254a;
    --shadow: 0 1px 2px rgba(0, 0, 0, .3), 0 8px 24px rgba(0, 0, 0, .25); --shadow-lg: 0 20px 50px rgba(0, 0, 0, .45);
    --glass: rgba(19, 26, 46, .75); color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #0b1020; --bg-2: #10172d; --surface: #131a2e; --surface-2: #1a2238; --text: #e8ecf7; --muted: #9aa4bd;
  --border: #253050; --primary: #6d8bff; --primary-2: #a78bfa; --primary-soft: #1c2650;
  --green-soft: #12301f; --red-soft: #3a1518; --orange-soft: #3a2210; --blue-soft: #14254a;
  --shadow: 0 1px 2px rgba(0, 0, 0, .3), 0 8px 24px rgba(0, 0, 0, .25); --shadow-lg: 0 20px 50px rgba(0, 0, 0, .45);
  --glass: rgba(19, 26, 46, .75); color-scheme: dark;
}

*, *::before, *::after { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0; font-family: var(--font); font-size: 16px; line-height: 1.55; color: var(--text);
  background:
    radial-gradient(1200px 600px at 100% -10%, color-mix(in srgb, var(--primary) 14%, transparent), transparent 60%),
    radial-gradient(900px 500px at -10% 10%, color-mix(in srgb, var(--primary-2) 10%, transparent), transparent 60%),
    var(--bg);
  background-attachment: fixed;
  min-height: 100vh; display: flex; flex-direction: column;
}
h1, h2, h3, h4 { font-family: var(--font-head); line-height: 1.2; margin: 0 0 .4em; letter-spacing: -.01em; }
h1 { font-size: clamp(1.8rem, 4vw, 2.6rem); font-weight: 800; }
h2 { font-size: clamp(1.3rem, 2.5vw, 1.7rem); font-weight: 800; }
h3 { font-size: 1.12rem; font-weight: 700; }
p { margin: 0 0 .8em; }
a { color: var(--primary); text-decoration: none; }
a:hover { text-decoration: underline; }
img { max-width: 100%; display: block; }
:focus-visible { outline: 3px solid color-mix(in srgb, var(--primary) 60%, transparent); outline-offset: 2px; border-radius: 6px; }
.container { width: 100%; max-width: 1200px; margin: 0 auto; padding: 0 16px; }
main { flex: 1; padding-top: 24px; padding-bottom: 64px; outline: none; }
section { margin-top: 48px; }
.muted { color: var(--muted); }
.small { font-size: .88rem; }
.hint { color: var(--muted); font-size: .86rem; margin-top: 10px; }
.skip-link { position: absolute; left: -999px; top: 8px; background: var(--primary); color: #fff; padding: 8px 14px; border-radius: 8px; z-index: 100; }
.skip-link:focus { left: 8px; }
.hp { position: absolute; left: -9999px; width: 1px; height: 1px; opacity: 0; }

/* ---------- Шапка ---------- */
.demo-banner { background: linear-gradient(90deg, var(--accent), #f97316); color: #1f1300; text-align: center; font-size: .85rem; font-weight: 600; padding: 6px 16px; }
.site-header { position: sticky; top: 0; z-index: 50; background: var(--glass); backdrop-filter: saturate(180%) blur(16px); -webkit-backdrop-filter: saturate(180%) blur(16px); border-bottom: 1px solid var(--border); }
.header-inner { display: flex; align-items: center; gap: 20px; height: 68px; }
.brand { display: flex; align-items: center; gap: 10px; font-family: var(--font-head); font-weight: 800; font-size: 1.1rem; color: var(--text); white-space: nowrap; }
.brand:hover { text-decoration: none; }
.logo { display: grid; place-items: center; width: 38px; height: 38px; border-radius: 12px; color: #fff; font-weight: 800; font-size: .95rem;
  background: linear-gradient(135deg, var(--primary), var(--primary-2)); box-shadow: 0 6px 16px color-mix(in srgb, var(--primary) 40%, transparent); }
.nav { display: flex; gap: 2px; margin-left: auto; }
.nav a { padding: 8px 12px; border-radius: 10px; color: var(--muted); font-weight: 600; font-size: .93rem; }
.nav a:hover { color: var(--text); background: var(--surface-2); text-decoration: none; }
.nav a.active { color: var(--primary); background: var(--primary-soft); }
.header-actions { display: flex; align-items: center; gap: 8px; }
.icon-btn.burger { display: none; }
@media (max-width: 1020px) {
  .icon-btn.burger { display: inline-grid; }
  .nav { position: fixed; inset: 68px 0 auto 0; flex-direction: column; background: var(--surface); border-bottom: 1px solid var(--border); padding: 10px 16px 16px; box-shadow: var(--shadow-lg);
    transform: translateY(calc(-100% - 90px)); visibility: hidden; transition: transform .25s ease, visibility .25s; margin: 0; }
  .nav a { padding: 12px; font-size: 1rem; }
  body.nav-open .nav { transform: none; visibility: visible; }
  .header-actions { margin-left: auto; }
}

/* ---------- Кнопки, чипы, бейджи ---------- */
.btn { display: inline-flex; align-items: center; justify-content: center; gap: 8px; padding: 11px 18px; border-radius: 12px; border: 1px solid var(--border);
  background: var(--surface); color: var(--text); font: 600 .95rem var(--font); cursor: pointer; transition: transform .12s, box-shadow .2s, background .2s; text-decoration: none !important; }
.btn:hover { transform: translateY(-1px); box-shadow: var(--shadow); }
.btn:disabled { opacity: .6; cursor: progress; transform: none; }
.btn-primary { background: linear-gradient(135deg, var(--primary), var(--primary-2)); color: #fff; border: 0; box-shadow: 0 8px 20px color-mix(in srgb, var(--primary) 35%, transparent); }
.btn-ghost { background: transparent; }
.btn-danger { color: var(--red); border-color: color-mix(in srgb, var(--red) 35%, var(--border)); background: transparent; }
.btn-sm { padding: 7px 12px; font-size: .86rem; border-radius: 10px; }
.btn-block { width: 100%; }
.icon-btn { display: inline-grid; place-items: center; width: 40px; height: 40px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface); color: var(--text); cursor: pointer; font-size: 1.05rem; }
.chips { display: flex; flex-wrap: wrap; gap: 8px; margin: 8px 0 24px; }
.chip { display: inline-flex; align-items: center; gap: 4px; padding: 7px 14px; border-radius: 999px; border: 1px solid var(--border); background: var(--surface); color: var(--text);
  font: 600 .88rem var(--font); cursor: pointer; text-decoration: none !important; transition: all .15s; }
.chip:hover { border-color: var(--primary); }
.chip.active { background: var(--primary); color: #fff; border-color: var(--primary); }
.chip-tg { background: #e6f4fd; border-color: #b9e1f8; color: #0b7ab8; }
:root[data-theme="dark"] .chip-tg { background: #0f2a3d; border-color: #1d4a68; color: #7cc8f3; }
.badge { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: .76rem; font-weight: 700; background: var(--primary-soft); color: var(--primary); white-space: nowrap; }
.badge-green { background: var(--green-soft); color: var(--green); }
.badge-red { background: var(--red-soft); color: var(--red); }
.badge-orange { background: var(--orange-soft); color: var(--orange); }
.badge-blue { background: var(--blue-soft); color: var(--blue); }
.badge-gray { background: var(--surface-2); color: var(--muted); }
.badge-video { background: #ffe4e6; color: #e11d48; }
.contacts { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 10px; }
.contacts .chip { font-size: .8rem; padding: 5px 10px; cursor: pointer; }

/* ---------- Карточки и сетки ---------- */
.card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 22px; box-shadow: var(--shadow); }
.glass { background: var(--glass); backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px); }
.grid { display: grid; gap: 18px; }
.grid-2 { grid-template-columns: repeat(auto-fill, minmax(min(100%, 300px), 1fr)); }
.grid-3 { grid-template-columns: repeat(auto-fill, minmax(min(100%, 300px), 1fr)); }
.grid-4 { grid-template-columns: repeat(auto-fill, minmax(min(100%, 220px), 1fr)); }
.span-2 { grid-column: 1 / -1; }
.two-col { display: grid; grid-template-columns: 1.1fr 1fr; gap: 28px; align-items: start; }
.two-col > section { margin-top: 0; }
@media (max-width: 900px) { .two-col { grid-template-columns: 1fr; } }
.stack { display: grid; gap: 12px; }
.section-head { display: flex; justify-content: space-between; align-items: end; gap: 16px; margin-bottom: 18px; flex-wrap: wrap; }
.section-head h2 { margin: 0; }
.section-head p { margin: 4px 0 0; }
.skeleton { min-height: 160px; background: linear-gradient(90deg, var(--surface) 0%, var(--surface-2) 50%, var(--surface) 100%); background-size: 200% 100%; animation: shimmer 1.2s infinite; }
@keyframes shimmer { to { background-position: -200% 0; } }
.empty { text-align: center; padding: 40px 16px; color: var(--muted); }
.empty-icon { font-size: 2.4rem; margin-bottom: 8px; }
.empty.big { padding: 80px 16px; }
.notice { padding: 12px 16px; border-radius: var(--radius-sm); background: var(--primary-soft); color: var(--text); margin-bottom: 16px; font-size: .93rem; }
.notice-ok { background: var(--green-soft); }
.page-enter { animation: fadeUp .35s ease both; }
@keyframes fadeUp { from { opacity: 0; transform: translateY(8px); } }
@media (prefers-reduced-motion: reduce) { *, *::before, *::after { animation: none !important; transition: none !important; } }

/* ---------- Аватарки ---------- */
.avatar { width: 44px; height: 44px; border-radius: 50%; object-fit: cover; flex: none; display: inline-grid; place-items: center; font-family: var(--font-head); font-weight: 800; color: #fff;
  background: linear-gradient(135deg, #3b5bfd, #7c3aed); font-size: .95rem; }
.avatar[data-hue="1"] { background: linear-gradient(135deg, #06b6d4, #3b82f6); }
.avatar[data-hue="2"] { background: linear-gradient(135deg, #f59e0b, #ef4444); }
.avatar[data-hue="3"] { background: linear-gradient(135deg, #10b981, #059669); }
.avatar[data-hue="4"] { background: linear-gradient(135deg, #ec4899, #8b5cf6); }
.avatar[data-hue="5"] { background: linear-gradient(135deg, #f97316, #eab308); }
.avatar.xs { width: 24px; height: 24px; font-size: .62rem; }
.avatar.lg { width: 64px; height: 64px; font-size: 1.25rem; }
.avatar.xl { width: 96px; height: 96px; font-size: 1.8rem; }

/* ---------- Главная ---------- */
.hero { display: grid; grid-template-columns: 1.15fr .85fr; gap: 36px; align-items: center; margin-top: 12px; }
@media (max-width: 900px) { .hero { grid-template-columns: 1fr; } }
.eyebrow { display: inline-block; font-size: .78rem; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; color: var(--primary); margin-bottom: 10px; }
.hero h1 { font-size: clamp(2rem, 5vw, 3.3rem); }
.grad { background: linear-gradient(135deg, var(--primary), var(--primary-2) 60%, #ec4899); -webkit-background-clip: text; background-clip: text; color: transparent; }
.hero-sub { font-weight: 600; margin-top: -4px; }
.lead { font-size: 1.15rem; color: var(--muted); max-width: 520px; }
.now-widget { display: flex; align-items: center; gap: 14px; flex-wrap: wrap; padding: 14px 18px; border-radius: var(--radius); background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow); max-width: 460px; margin: 18px 0; }
.now-widget > div { display: flex; flex-direction: column; }
.now-widget span:not(.pulse) { color: var(--muted); font-size: .9rem; }
.pulse { width: 12px; height: 12px; border-radius: 50%; background: var(--green); box-shadow: 0 0 0 0 color-mix(in srgb, var(--green) 60%, transparent); animation: pulse 2s infinite; }
@keyframes pulse { 70% { box-shadow: 0 0 0 10px transparent; } 100% { box-shadow: 0 0 0 0 transparent; } }
.now-bar { flex-basis: 100%; height: 6px; background: var(--surface-2); border-radius: 99px; overflow: hidden; }
.now-bar span { display: block; height: 100%; background: linear-gradient(90deg, var(--primary), var(--primary-2)); border-radius: 99px; }
.hero-stats { display: flex; gap: 28px; flex-wrap: wrap; }
.stat b { display: block; font-family: var(--font-head); font-size: 1.7rem; font-weight: 800; }
.stat span { color: var(--muted); font-size: .88rem; }
.login-card { border: 1px solid var(--border); border-radius: 24px; padding: 28px; box-shadow: var(--shadow-lg); }
.login-card h2 { margin-bottom: 4px; }
.welcome { display: flex; gap: 16px; align-items: center; margin-bottom: 20px; }
.welcome p { margin: 0; }
.tiles { display: grid; grid-template-columns: repeat(6, 1fr); gap: 14px; }
@media (max-width: 1020px) { .tiles { grid-template-columns: repeat(3, 1fr); } }
@media (max-width: 560px) { .tiles { grid-template-columns: repeat(2, 1fr); } }
.tile { display: flex; flex-direction: column; gap: 4px; padding: 18px; border-radius: var(--radius); background: var(--surface); border: 1px solid var(--border); color: var(--text); box-shadow: var(--shadow); transition: transform .15s, border-color .15s; }
.tile:hover { transform: translateY(-3px); border-color: var(--primary); text-decoration: none; }
.tile-icon { font-size: 1.7rem; margin-bottom: 4px; }
.tile .muted { font-size: .82rem; }
.news-card { padding: 0; overflow: hidden; cursor: pointer; transition: transform .15s, box-shadow .2s; display: flex; flex-direction: column; }
.news-card:hover { transform: translateY(-3px); box-shadow: var(--shadow-lg); }
.news-img { width: 100%; aspect-ratio: 16 / 9; object-fit: cover; }
.news-img.placeholder { display: grid; place-items: center; font-size: 3rem; background: linear-gradient(135deg, #c7d2fe, #e9d5ff); }
.cat-event { background: linear-gradient(135deg, #fde68a, #fca5a5) !important; }
.cat-meeting { background: linear-gradient(135deg, #a5f3fc, #bfdbfe) !important; }
.cat-achievement { background: linear-gradient(135deg, #bbf7d0, #fef08a) !important; }
.news-body { padding: 18px 20px 22px; }
.news-meta { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; margin-bottom: 10px; font-size: .84rem; }
.clamp { display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; color: var(--muted); margin: 0; }
.events { display: grid; gap: 12px; grid-template-columns: repeat(auto-fill, minmax(min(100%, 320px), 1fr)); }
.event { display: flex; gap: 16px; align-items: center; padding: 16px; border-radius: var(--radius); background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow); }
.event h4 { margin: 6px 0 2px; }
.event-date { flex: none; width: 64px; height: 64px; border-radius: 16px; background: var(--primary-soft); color: var(--primary); display: grid; place-items: center; align-content: center; font-size: .78rem; font-weight: 700; text-transform: uppercase; }
.event-date b { font-size: 1.5rem; line-height: 1; font-family: var(--font-head); }
.director-card { display: flex; gap: 28px; align-items: center; padding: 32px; background: linear-gradient(135deg, var(--surface), var(--primary-soft)); }
@media (max-width: 640px) { .director-card { flex-direction: column; text-align: center; } }
blockquote { margin: 8px 0 18px; padding-left: 16px; border-left: 4px solid var(--primary); font-size: 1.05rem; color: var(--muted); font-style: italic; }
@media (max-width: 640px) { blockquote { border-left: 0; padding: 0; } }
.best-card { display: flex; flex-direction: column; align-items: center; text-align: center; gap: 6px; }
.best-card p { margin: 4px 0 0; font-size: .88rem; }
.podium { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; align-items: end; }
.podium-item { display: flex; flex-direction: column; align-items: center; gap: 4px; padding: 20px; border-radius: var(--radius); background: var(--surface); border: 1px solid var(--border); color: var(--text); box-shadow: var(--shadow); }
.podium-item:hover { text-decoration: none; border-color: var(--primary); }
.podium-item.p1 { order: 2; padding: 32px 20px; background: linear-gradient(180deg, #fff7d6, var(--surface)); }
.podium-item.p2 { order: 1; }
.podium-item.p3 { order: 3; }
:root[data-theme="dark"] .podium-item.p1 { background: linear-gradient(180deg, #3a3110, var(--surface)); }
.podium-item strong { font-family: var(--font-head); font-size: 1.6rem; }
.podium-item span:last-child { color: var(--muted); font-size: .88rem; }
.medal { font-size: 2rem; }
.facts { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 260px), 1fr)); gap: 14px; }
.fact { padding: 22px; border-radius: var(--radius); background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow); }
.fact-num { display: block; font-family: var(--font-head); font-weight: 800; font-size: 1.6rem; color: var(--primary); opacity: .5; margin-bottom: 6px; }
.fact p { margin: 0; }

/* ---------- Внутренние страницы ---------- */
.page-hero { display: flex; gap: 18px; align-items: center; margin: 8px 0 24px; }
.page-hero h1 { margin: 0; }
.page-hero p { margin: 4px 0 0; color: var(--muted); }
.page-hero-icon { flex: none; display: grid; place-items: center; width: 64px; height: 64px; border-radius: 20px; font-size: 1.9rem; background: var(--surface); border: 1px solid var(--border); box-shadow: var(--shadow); }
.week { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 340px), 1fr)); gap: 16px; }
.day.today { border-color: var(--primary); box-shadow: 0 0 0 3px var(--primary-soft), var(--shadow); }
.day-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
.day-head h3 { margin: 0; }
.lessons { list-style: none; margin: 0; padding: 0; }
.lessons li { display: grid; grid-template-columns: 30px 1fr auto; gap: 12px; align-items: center; padding: 10px 0; border-top: 1px solid var(--border); }
.lessons li:first-child { border-top: 0; }
.lessons li > div { display: flex; flex-direction: column; min-width: 0; }
.lessons .muted { font-size: .84rem; }
.lesson-no { display: grid; place-items: center; width: 30px; height: 30px; border-radius: 10px; background: var(--primary-soft); color: var(--primary); font-weight: 800; font-size: .88rem; }
.lesson-time { font-size: .8rem; color: var(--muted); text-align: right; font-variant-numeric: tabular-nums; }
.person { display: flex; gap: 16px; align-items: flex-start; }
.person > div { display: flex; flex-direction: column; min-width: 0; }
.person p { margin: 8px 0 0; font-size: .9rem; }
.person-big { padding: 28px; margin-bottom: 8px; background: linear-gradient(135deg, var(--surface), var(--primary-soft)); }
.person-big strong { font-family: var(--font-head); font-size: 1.4rem; }
.search { flex: 1; min-width: 200px; max-width: 360px; }
.direction { margin-top: 32px; }
.direction-head { display: flex; gap: 16px; align-items: center; margin-bottom: 16px; }
.direction-head h2, .direction-head p { margin: 0; }
.direction-icon { display: grid; place-items: center; width: 56px; height: 56px; border-radius: 18px; font-size: 1.7rem; background: var(--primary-soft); }
.coord { display: flex; flex-direction: column; align-items: center; text-align: center; gap: 4px; }
.coord .avatar { margin-bottom: 8px; }
.coord .contacts { justify-content: center; }
.rating { padding: 10px 22px; }
.rating-row { display: grid; grid-template-columns: 36px 56px 1fr 56px; gap: 12px; align-items: center; padding: 10px 0; border-top: 1px solid var(--border); }
.rating-row:first-child { border-top: 0; }
.place { font-size: 1.2rem; text-align: center; font-weight: 800; color: var(--muted); }
.rating-class { font-family: var(--font-head); font-size: 1.1rem; }
.bar { height: 10px; border-radius: 99px; background: var(--surface-2); overflow: hidden; }
.bar span { display: block; height: 100%; border-radius: 99px; background: linear-gradient(90deg, var(--primary), var(--primary-2)); }
.points { text-align: right; font-weight: 700; font-variant-numeric: tabular-nums; }
.class-card { display: flex; flex-direction: column; }
.class-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
.class-badge { font-family: var(--font-head); font-weight: 800; font-size: 1.5rem; padding: 6px 14px; border-radius: 14px; background: linear-gradient(135deg, var(--primary), var(--primary-2)); color: #fff; }
.class-actions { display: flex; gap: 8px; flex-wrap: wrap; align-items: center; margin-top: auto; padding-top: 12px; }
.mini-best { font-size: .88rem; margin-bottom: 8px; }
.gallery { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 220px), 1fr)); gap: 12px; }
.gallery-item { position: relative; aspect-ratio: 4 / 3; border-radius: var(--radius-sm); overflow: hidden; border: 0; padding: 0; cursor: pointer; background: var(--surface-2); }
.gallery-item img { width: 100%; height: 100%; object-fit: cover; transition: transform .3s; }
.gallery-item:hover img { transform: scale(1.05); }
.gallery-play { display: grid; place-items: center; height: 100%; font-size: 2.5rem; color: var(--primary); }
.gallery-cap { position: absolute; left: 0; right: 0; bottom: 0; padding: 20px 10px 8px; color: #fff; font-size: .82rem; text-align: left; background: linear-gradient(transparent, rgba(0, 0, 0, .65)); }
.video { position: relative; aspect-ratio: 16 / 9; border-radius: var(--radius-sm); overflow: hidden; margin: 12px 0; background: #000; }
.video iframe { position: absolute; inset: 0; width: 100%; height: 100%; border: 0; }
.full-img { border-radius: var(--radius-sm); margin: 12px auto; max-height: 70vh; }
.steps { padding-left: 20px; margin: 0; }
.steps li { padding: 4px 0; }
.idea-head { display: flex; justify-content: space-between; gap: 12px; align-items: start; }
.idea p { margin: 6px 0 0; }
.reply { background: var(--surface-2); padding: 10px 14px; border-radius: 10px; }

/* ---------- Формы ---------- */
.form { display: grid; gap: 14px; }
.form h2, .form h3, .form h4 { margin: 0; }
.field { display: grid; gap: 6px; font-size: .9rem; font-weight: 600; }
.field > span { color: var(--muted); }
.field-check { display: flex; align-items: center; gap: 10px; }
input, select, textarea { width: 100%; padding: 11px 14px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface); color: var(--text); font: 400 1rem var(--font); transition: border-color .15s, box-shadow .15s; }
input[type="checkbox"] { width: 20px; height: 20px; accent-color: var(--primary); }
input[type="file"] { padding: 8px; font-size: .88rem; }
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--primary); box-shadow: 0 0 0 4px var(--primary-soft); }
textarea { resize: vertical; }
.code-input { font-family: ui-monospace, 'SFMono-Regular', Menlo, Consolas, monospace; letter-spacing: .12em; font-size: 1.1rem; text-transform: uppercase; }
.form-row-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
.form-row-3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 12px; }
@media (max-width: 560px) { .form-row-2, .form-row-3 { grid-template-columns: 1fr; } }
.login-form { display: grid; gap: 14px; margin-top: 18px; }
.form-error { color: var(--red); font-size: .9rem; margin: 0; min-height: 0; }
.form-error:empty { display: none; }
.demo-logins { display: flex; flex-wrap: wrap; gap: 6px; align-items: center; padding-top: 12px; border-top: 1px dashed var(--border); font-size: .85rem; }
.demo-logins .chip { font-size: .78rem; padding: 4px 10px; }
.login-page { max-width: 480px; margin: 24px auto; }
.filters { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 16px; }
.filters select { width: auto; }
.img-prev img { max-height: 120px; border-radius: 10px; margin-top: 6px; }

/* ---------- Кабинет ---------- */
.cab-head { display: flex; gap: 22px; align-items: center; flex-wrap: wrap; background: linear-gradient(135deg, var(--surface), var(--primary-soft)); }
.cab-who { flex: 1; min-width: 200px; }
.cab-who h1 { margin: 8px 0 2px; font-size: 1.8rem; }
.cab-who p { margin: 0; }
.cab-actions { display: flex; gap: 8px; flex-wrap: wrap; }
.tabs { display: flex; gap: 6px; overflow-x: auto; margin: 24px 0 18px; padding-bottom: 4px; }
.tabs button { flex: none; padding: 10px 16px; border-radius: 12px; border: 1px solid var(--border); background: var(--surface); color: var(--muted); font: 600 .92rem var(--font); cursor: pointer; }
.tabs button.active { background: var(--text); color: var(--bg); border-color: var(--text); }
.kv-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 240px), 1fr)); gap: 14px; }
.kv { display: flex; flex-direction: column; padding: 12px 14px; background: var(--surface-2); border-radius: 12px; }
.kv .muted { font-size: .8rem; }
.stats-row { margin-bottom: 18px; }
.stat-card { text-align: center; padding: 18px; }
.stat-card b { display: block; font-family: var(--font-head); font-size: 2rem; }
.stat-card span { color: var(--muted); font-size: .88rem; }
.journal-day { margin-bottom: 14px; overflow-x: auto; }
.journal-day h3 { text-transform: capitalize; }
.table-wrap { overflow-x: auto; }
.table { width: 100%; border-collapse: collapse; font-size: .92rem; }
.table th { text-align: left; color: var(--muted); font-weight: 600; font-size: .8rem; text-transform: uppercase; letter-spacing: .04em; padding: 8px 10px; border-bottom: 1px solid var(--border); white-space: nowrap; }
.table td { padding: 10px; border-bottom: 1px solid var(--border); vertical-align: top; }
.table tr:last-child td { border-bottom: 0; }
.table .contacts { margin: 0; }
.roster { display: grid; gap: 6px; grid-template-columns: repeat(auto-fill, minmax(min(100%, 320px), 1fr)); }
.roster-row { display: flex; justify-content: space-between; align-items: center; gap: 10px; padding: 8px 12px; border-radius: 10px; background: var(--surface-2); }
.roster-row select { width: auto; padding: 6px 10px; font-size: .88rem; }

/* ---------- Админ ---------- */
.admin { display: grid; grid-template-columns: 260px 1fr; gap: 20px; align-items: start; }
@media (max-width: 900px) { .admin { grid-template-columns: 1fr; } }
.admin-side { display: flex; flex-direction: column; gap: 2px; padding: 10px; position: sticky; top: 84px; }
@media (max-width: 900px) { .admin-side { position: static; flex-direction: row; overflow-x: auto; } .admin-side button { flex: none; } }
.admin-side button { text-align: left; padding: 10px 12px; border-radius: 10px; border: 0; background: transparent; color: var(--text); font: 600 .9rem var(--font); cursor: pointer; }
.admin-side button:hover { background: var(--surface-2); }
.admin-side button.active { background: var(--primary-soft); color: var(--primary); }
.admin-toolbar { display: flex; justify-content: space-between; align-items: baseline; gap: 12px; flex-wrap: wrap; }
.admin-rows { display: grid; gap: 8px; }
.admin-row { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 12px 14px; border-radius: 12px; background: var(--surface-2); flex-wrap: wrap; }
.admin-row-main { display: flex; gap: 10px; align-items: center; flex-wrap: wrap; min-width: 0; }
.admin-row-actions { display: flex; gap: 6px; }
.code-box { text-align: center; }
.big-code { font-family: ui-monospace, Menlo, Consolas, monospace; font-size: clamp(1.4rem, 5vw, 2.2rem); font-weight: 800; letter-spacing: .12em; padding: 18px; margin: 12px 0; border-radius: 14px; background: var(--primary-soft); color: var(--primary); user-select: all; }
pre { text-align: left; background: var(--surface-2); padding: 12px; border-radius: 10px; white-space: pre-wrap; }

/* ---------- Окна и уведомления ---------- */
.modal { width: min(560px, calc(100vw - 32px)); max-height: calc(100vh - 48px); padding: 0; border: 1px solid var(--border); border-radius: 20px; background: var(--surface); color: var(--text); box-shadow: var(--shadow-lg); }
.modal-wide { width: min(820px, calc(100vw - 32px)); }
.modal::backdrop { background: rgba(10, 14, 30, .55); backdrop-filter: blur(4px); }
.modal-head { display: flex; justify-content: space-between; align-items: center; gap: 12px; padding: 18px 22px; border-bottom: 1px solid var(--border); position: sticky; top: 0; background: var(--surface); z-index: 1; }
.modal-head h3 { margin: 0; }
.modal-body { padding: 22px; }
#toasts { position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%); z-index: 1000; display: grid; gap: 8px; width: min(420px, calc(100vw - 32px)); }
.toast { padding: 12px 18px; border-radius: 12px; background: var(--text); color: var(--bg); font-weight: 600; box-shadow: var(--shadow-lg); transition: opacity .4s, transform .4s; }
.toast-err { background: var(--red); color: #fff; }
.toast.out { opacity: 0; transform: translateY(10px); }

/* ---------- Подвал ---------- */
.site-footer { border-top: 1px solid var(--border); background: var(--surface); padding: 40px 0 24px; }
.footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr; gap: 24px; }
@media (max-width: 640px) { .footer-grid { grid-template-columns: 1fr 1fr; } .footer-grid > div:first-child { grid-column: 1 / -1; } }
.footer-grid h4 { font-size: .85rem; text-transform: uppercase; letter-spacing: .06em; color: var(--muted); }
.footer-grid a { display: block; color: var(--text); padding: 3px 0; font-size: .93rem; }
.footer-grid .brand { margin-bottom: 10px; }
.footer-bottom { margin-top: 24// ============================================================
//  НАСТРОЙКИ САЙТА — меняйте только этот файл
// ============================================================
//  Пока SUPABASE_URL пустой, сайт работает в ДЕМО-режиме:
//  всё показывается на примерах из data.js, вход по демо-аккаунтам.
//  Как подключить настоящую базу — см. README.md.
// ============================================================

export const CONFIG = {
  // Название школы (видно в шапке, в заголовках, в Google)
  SCHOOL_NAME: 'Школа №00',
  SCHOOL_FULL_NAME: 'Государственная общеобразовательная школа №00',
  CITY: 'Город',

  // Supabase (база данных + вход). Берётся в Supabase → Project Settings → API.
  // anon key — ПУБЛИЧНЫЙ ключ, его можно хранить в GitHub: данные защищены правилами RLS в базе.
  // НИКОГДА не вставляйте сюда service_role key!
  SUPABASE_URL: '',
  SUPABASE_ANON_KEY: '',

  // Web3Forms — пересылает идеи и обращения вам на почту. Ключ получите на web3forms.com (бесплатно).
  WEB3FORMS_KEY: '',

  // Технический домен для входа (никуда не отправляется, письма не приходят).
  // Должен совпадать с LOGIN_DOMAIN в supabase/functions/create-user/index.ts.
  LOGIN_DOMAIN: 'users.school.invalid',

  // Ссылка на eMaktab (показывается в кабинете). Пароль от eMaktab на сайте НИКОГДА не спрашиваем.
  EMAKTAB_URL: 'https://emaktab.uz',

  // Звонки (для виджета «Сейчас идёт урок» на главной)
  BELLS: [
    ['08:00', '08:45'], ['08:55', '09:40'], ['09:50', '10:35'], ['10:55', '11:40'],
    ['11:50', '12:35'], ['12:45', '13:30'], ['13:40', '14:25'],
  ],
};
px; padding-top: 16px; border-top: 1px solid var(--border); font-size: .85rem; }// ============================================================
//  ДЕМО-ДАННЫЕ (ПРИМЕРЫ). Используются, пока база не подключена.
//  Все имена и номера выдуманы. Реальные данные храните ТОЛЬКО в базе
//  Supabase, а не в этом файле: файлы на GitHub видны всем.
// ============================================================

const days = [1, 2, 3, 4, 5, 6];
const times = [
  ['08:00', '08:45'], ['08:55', '09:40'], ['09:50', '10:35'],
  ['10:55', '11:40'], ['11:50', '12:35'], ['12:45', '13:30'],
];
const subjects = [
  ['Математика', 'Ахмедова Н.', '201'], ['Русский язык', 'Иванова Е.', '105'],
  ['Английский язык', 'Каримов Б.', '310'], ['Физика', 'Юлдашев Р.', '214'],
  ['История', 'Садыкова Д.', '108'], ['Информатика', 'Ким А.', '302'],
  ['Биология', 'Мирзаева Л.', '210'], ['Физкультура', 'Турсунов О.', 'Спортзал'],
  ['Литература', 'Иванова Е.', '105'], ['Химия', 'Абдуллаева С.', '212'],
];

const classes = [
  { id: '5А', grade: 5, letter: 'А', class_teacher: 'Мирзаева Лола', rating_points: 812, description: 'Самый активный 5-й класс: победители «Весёлых стартов».', sort: 1 },
  { id: '6Б', grade: 6, letter: 'Б', class_teacher: 'Садыкова Дилноза', rating_points: 745, description: 'Любят театр и школьные концерты.', sort: 2 },
  { id: '7А', grade: 7, letter: 'А', class_teacher: 'Юлдашев Рустам', rating_points: 690, description: 'Команда робототехники.', sort: 3 },
  { id: '8Г', grade: 8, letter: 'Г', class_teacher: 'Ким Анна', rating_points: 903, description: 'Медиа-класс: снимают видео о школьной жизни.', sort: 4 },
  { id: '9А', grade: 9, letter: 'А', class_teacher: 'Ахмедова Нигора', rating_points: 768, description: 'Готовятся к экзаменам и олимпиадам по математике.', sort: 5 },
  { id: '10А', grade: 10, letter: 'А', class_teacher: 'Каримов Бахтиёр', rating_points: 655, description: 'Английский клуб и дебаты.', sort: 6 },
  { id: '11А', grade: 11, letter: 'А', class_teacher: 'Абдуллаева Саида', rating_points: 880, description: 'Выпускники 2027 года.', sort: 7 },
];

const schedule = [];
let n = 1;
classes.forEach((c, ci) => {
  days.forEach((d) => {
    const lessons = d === 6 ? 4 : 6;
    for (let i = 0; i < lessons; i++) {
      const s = subjects[(ci * 3 + d * 2 + i) % subjects.length];
      schedule.push({
        id: n++, class_id: c.id, weekday: d, lesson_no: i + 1,
        subject: s[0], teacher: s[1], room: s[2], time_from: times[i][0], time_to: times[i][1],
      });
    }
  });
});

export const DEMO = {
  school_info: [
    { key: 'director_name', value: 'Исмоилова Гульнора Ахмедовна' },
    { key: 'director_message', value: 'Дорогие ученики и родители! Наша школа — это место, где каждый может найти своё призвание. Делитесь идеями — мы их читаем.' },
    { key: 'director_photo', value: '' },
    { key: 'motto', value: 'Учимся. Создаём. Растём вместе.' },
    { key: 'address', value: 'ул. Примерная, 1' },
    { key: 'phone', value: '+998 00 000-00-00' },
    { key: 'email', value: 'school@example.com' },
    { key: 'founded', value: '1975' },
    { key: 'students_count', value: '1200' },
  ],

  staff: [
    { id: 1, full_name: 'Исмоилова Гульнора Ахмедовна', position: 'Директор', subject: '', category: 'director', photo_url: '', bio: 'Руководит школой с 2015 года.', sort: 1 },
    { id: 2, full_name: 'Рахимов Шерзод Алиевич', position: 'Заместитель директора по учебной работе', subject: '', category: 'administration', photo_url: '', bio: '', sort: 2 },
    { id: 3, full_name: 'Назарова Камола Рустамовна', position: 'Заместитель директора по воспитательной работе', subject: '', category: 'administration', photo_url: '', bio: '', sort: 3 },
    { id: 4, full_name: 'Хасанов Бобур Тимурович', position: 'Школьный советник', subject: '', category: 'advisor', photo_url: '', bio: 'Помогает ученикам с вопросами учёбы и общения.', sort: 4 },
    { id: 5, full_name: 'Усмонова Феруза', position: 'Психолог', subject: '', category: 'advisor', photo_url: '', bio: '', sort: 5 },
    { id: 6, full_name: 'Ахмедова Нигора', position: 'Учитель', subject: 'Математика', category: 'teacher', photo_url: '', bio: '', sort: 10 },
    { id: 7, full_name: 'Иванова Елена', position: 'Учитель', subject: 'Русский язык и литература', category: 'teacher', photo_url: '', bio: '', sort: 11 },
    { id: 8, full_name: 'Каримов Бахтиёр', position: 'Учитель', subject: 'Английский язык', category: 'teacher', photo_url: '', bio: '', sort: 12 },
    { id: 9, full_name: 'Юлдашев Рустам', position: 'Учитель', subject: 'Физика', category: 'teacher', photo_url: '', bio: '', sort: 13 },
    { id: 10, full_name: 'Садыкова Дилноза', position: 'Учитель', subject: 'История', category: 'teacher', photo_url: '', bio: '', sort: 14 },
    { id: 11, full_name: 'Ким Анна', position: 'Учитель', subject: 'Информатика', category: 'teacher', photo_url: '', bio: '', sort: 15 },
    { id: 12, full_name: 'Мирзаева Лола', position: 'Учитель', subject: 'Биология', category: 'teacher', photo_url: '', bio: '', sort: 16 },
    { id: 13, full_name: 'Турсунов Отабек', position: 'Учитель', subject: 'Физкультура', category: 'teacher', photo_url: '', bio: '', sort: 17 },
    { id: 14, full_name: 'Абдуллаева Саида', position: 'Учитель', subject: 'Химия', category: 'teacher', photo_url: '', bio: '', sort: 18 },
  ],

  // Телефоны учителей — видны только после входа
  staff_contacts: [
    { staff_id: 6, phone: '+998 90 000-00-06', email: '', telegram: '' },
    { staff_id: 7, phone: '+998 90 000-00-07', email: '', telegram: '' },
    { staff_id: 8, phone: '+998 90 000-00-08', email: '', telegram: '' },
    { staff_id: 11, phone: '+998 90 000-00-11', email: 'kim@example.com', telegram: 'example_kim' },
  ],

  directions: [
    { id: 'it', title: 'IT', icon: '💻', description: 'Программирование, робототехника, школьный сайт.', sort: 1 },
    { id: 'leader', title: 'Лидер будущего', icon: '🚀', description: 'Лидерство, проекты, самоуправление.', sort: 2 },
    { id: 'education', title: 'Образование', icon: '📚', description: 'Олимпиады, кружки, помощь в учёбе.', sort: 3 },
    { id: 'ecology', title: 'Экология', icon: '🌱', description: 'Субботники, озеленение, раздельный сбор.', sort: 4 },
    { id: 'media', title: 'Медиа', icon: '🎬', description: 'Фото, видео, соцсети школы.', sort: 5 },
    { id: 'culture', title: 'Культура', icon: '🎭', description: 'Концерты, театр, праздники.', sort: 6 },
    { id: 'sport', title: 'Спорт', icon: '⚽', description: 'Соревнования и спортивные секции.', sort: 7 },
  ],

  coordinators: [
    { id: 1, direction_id: 'it', full_name: 'Пример Имя Фамилия', role_title: 'Координатор IT', photo_url: '', telegram: 'example_it', email: 'it@example.com', phone: '', sort: 1 },
    { id: 2, direction_id: 'leader', full_name: 'Пример Имя Фамилия', role_title: 'Координатор «Лидер будущего»', photo_url: '', telegram: 'example_leader', email: '', phone: '', sort: 2 },
    { id: 3, direction_id: 'education', full_name: 'Пример Имя Фамилия', role_title: 'Координатор образования', photo_url: '', telegram: '', email: 'edu@example.com', phone: '', sort: 3 },
    { id: 4, direction_id: 'ecology', full_name: 'Пример Имя Фамилия', role_title: 'Координатор экологии', photo_url: '', telegram: 'example_eco', email: '', phone: '', sort: 4 },
    { id: 5, direction_id: 'media', full_name: 'Пример Имя Фамилия', role_title: 'Координатор медиа', photo_url: '', telegram: 'example_media', email: '', phone: '', sort: 5 },
    { id: 6, direction_id: 'culture', full_name: 'Пример Имя Фамилия', role_title: 'Координатор культуры', photo_url: '', telegram: '', email: 'culture@example.com', phone: '', sort: 6 },
    { id: 7, direction_id: 'leader', full_name: 'Пример Имя Фамилия', role_title: 'Председатель ученического совета', photo_url: '', telegram: 'example_council', email: '', phone: '', sort: 7 },
  ],

  classes,
  schedule,

  class_chats: [
    { class_id: '8Г', chat_url: 'https://t.me/+example8g', note: 'Telegram-группа класса' },
    { class_id: '9А', chat_url: 'https://t.me/+example9a', note: 'Telegram-группа класса' },
  ],

  news: [
    { id: 1, title: 'Школьная олимпиада по математике', body: 'Ученики 5–11 классов приглашаются на школьный этап. Регистрация у классных руководителей.', image_url: '', video_url: '', category: 'event', event_date: '2026-12-10', published_at: '2026-11-28T09:00:00Z', is_published: true },
    { id: 2, title: 'Собрание ученического совета', body: 'Обсуждаем новогодний концерт и ваши идеи по улучшению школы. Отправляйте предложения через раздел «Идеи».', image_url: '', video_url: '', category: 'meeting', event_date: '2026-12-05', published_at: '2026-11-27T09:00:00Z', is_published: true },
    { id: 3, title: '8 Г снял фильм о школе', body: 'Медиа-класс подготовил короткий фильм о жизни школы. Смотрите видео ниже!', image_url: '', video_url: '', category: 'achievement', event_date: null, published_at: '2026-11-20T09:00:00Z', is_published: true },
    { id: 4, title: 'Субботник «Зелёная школа»', body: 'Высадили 40 деревьев во дворе школы. Спасибо всем участникам!', image_url: '', video_url: '', category: 'news', event_date: null, published_at: '2026-11-15T09:00:00Z', is_published: true },
  ],

  gallery: [],

  facts: [
    { id: 1, text: 'Школе почти 50 лет — она открылась в 1975 году.', sort: 1 },
    { id: 2, text: 'В нашей библиотеке более 15 000 книг.', sort: 2 },
    { id: 3, text: 'Выпускники школы учатся в университетах 12 стран.', sort: 3 },
    { id: 4, text: 'Школьная команда робототехники — призёр городского турнира.', sort: 4 },
  ],

  best_students: [
    { id: 1, full_name: 'Пример Ученик 1', class_id: '11А', achievement: 'Победитель областной олимпиады по химии', photo_url: '', scope: 'school', sort: 1 },
    { id: 2, full_name: 'Пример Ученик 2', class_id: '9А', achievement: 'Лучший результат по математике', photo_url: '', scope: 'school', sort: 2 },
    { id: 3, full_name: 'Пример Ученик 3', class_id: '8Г', achievement: 'Автор школьного фильма', photo_url: '', scope: 'school', sort: 3 },
    { id: 4, full_name: 'Пример Ученик 4', class_id: '5А', achievement: 'Отличник', photo_url: '', scope: 'class', sort: 4 },
    { id: 5, full_name: 'Пример Ученик 5', class_id: '6Б', achievement: 'Отличник', photo_url: '', scope: 'class', sort: 5 },
    { id: 6, full_name: 'Пример Ученик 6', class_id: '7А', achievement: 'Капитан команды робототехники', photo_url: '', scope: 'class', sort: 6 },
    { id: 7, full_name: 'Пример Ученик 7', class_id: '8Г', achievement: 'Отличник', photo_url: '', scope: 'class', sort: 7 },
    { id: 8, full_name: 'Пример Ученик 8', class_id: '10А', achievement: 'Победитель дебатов', photo_url: '', scope: 'class', sort: 8 },
  ],

  // ---- Личные данные (в настоящей базе защищены правилами доступа RLS) ----
  profiles: [
    { id: 'p-admin', first_name: 'Админ', last_name: 'Демо', role: 'admin', class_id: null, position: 'Администратор сайта', phone: '+998 90 000-00-01', email: 'admin@example.com', telegram: '', emaktab_login: '', birth_date: null, notes: '' },
    { id: 'p-student', first_name: 'Азиз', last_name: 'Ученик', role: 'student', class_id: '8Г', position: '', phone: '+998 90 000-00-02', email: '', telegram: 'example_aziz', emaktab_login: 'aziz.demo', birth_date: '2012-04-15', notes: 'Член медиа-клуба' },
    { id: 'p-student2', first_name: 'Мадина', last_name: 'Ученица', role: 'student', class_id: '8Г', position: '', phone: '+998 90 000-00-05', email: '', telegram: '', emaktab_login: '', birth_date: '2012-09-02', notes: '' },
    { id: 'p-student3', first_name: 'Тимур', last_name: 'Ученик', role: 'student', class_id: '8Г', position: '', phone: '+998 90 000-00-09', email: '', telegram: '', emaktab_login: '', birth_date: '2012-01-20', notes: '' },
    { id: 'p-parent', first_name: 'Родитель', last_name: 'Демо', role: 'parent', class_id: null, position: '', phone: '+998 90 000-00-03', email: 'parent@example.com', telegram: '', emaktab_login: '', birth_date: null, notes: '' },
    { id: 'p-teacher', first_name: 'Анна', last_name: 'Ким', role: 'teacher', class_id: '8Г', position: 'Учитель информатики, классный руководитель 8 Г', phone: '+998 90 000-00-11', email: 'kim@example.com', telegram: '', emaktab_login: '', birth_date: null, notes: '' },
    { id: 'p-coord', first_name: 'Координатор', last_name: 'Демо', role: 'coordinator', class_id: null, position: 'Координатор IT (ученический совет)', phone: '+998 90 000-00-04', email: '', telegram: 'example_it', emaktab_login: '', birth_date: null, notes: '' },
    { id: 'p-advisor', first_name: 'Советник', last_name: 'Демо', role: 'advisor', class_id: null, position: 'Школьный советник', phone: '+998 90 000-00-08', email: '', telegram: '', emaktab_login: '', birth_date: null, notes: '' },
  ],
  family: [{ parent_id: 'p-parent', child_id: 'p-student' }],

  // Журнал: какие уроки прошли, тема и домашнее задание
  lessons: [
    { id: 1, class_id: '8Г', date: '2026-11-30', lesson_no: 1, subject: 'Математика', topic: 'Квадратные уравнения', homework: '№ 214–218', teacher: 'Ахмедова Н.' },
    { id: 2, class_id: '8Г', date: '2026-11-30', lesson_no: 2, subject: 'Информатика', topic: 'Циклы в Python', homework: 'Задача про таблицу умножения', teacher: 'Ким А.' },
    { id: 3, class_id: '8Г', date: '2026-11-30', lesson_no: 3, subject: 'История', topic: 'Великий шёлковый путь', homework: 'Параграф 12', teacher: 'Садыкова Д.' },
    { id: 4, class_id: '8Г', date: '2026-11-28', lesson_no: 1, subject: 'Физика', topic: 'Закон Ома', homework: 'Упр. 7', teacher: 'Юлдашев Р.' },
    { id: 5, class_id: '8Г', date: '2026-11-28', lesson_no: 2, subject: 'Английский язык', topic: 'Present Perfect', homework: 'Workbook p. 34', teacher: 'Каримов Б.' },
  ],
  // Посещаемость: записываются только пропуски/опоздания (нет записи = был на уроке)
  attendance: [
    { id: 1, student_id: 'p-student', lesson_id: 3, date: '2026-11-30', lesson_no: 3, subject: 'История', status: 'absent', comment: '' },
    { id: 2, student_id: 'p-student', lesson_id: 4, date: '2026-11-28', lesson_no: 1, subject: 'Физика', status: 'late', comment: 'Опоздал на 10 минут' },
  ],

  ideas: [
    { id: 1, author_id: 'p-student', author_name: 'Ученик Азиз', title: 'Кулер с водой на 3 этаже', body: 'На третьем этаже нет питьевой воды, приходится спускаться.', category: 'Здание и комфорт', meeting: '', status: 'review', admin_reply: 'Передали завхозу.', created_at: '2026-11-25T10:00:00Z' },
  ],

  // Личные коды демо-аккаунтов (работают ТОЛЬКО в демо-режиме)
  _demo_codes: {
    'DEMO-ADMN-0001': 'p-admin', 'DEMO-STUD-0001': 'p-student', 'DEMO-STUD-0002': 'p-student2',
    'DEMO-PRNT-0001': 'p-parent', 'DEMO-TCHR-0001': 'p-teacher', 'DEMO-COOR-0001': 'p-coord', 'DEMO-ADVS-0001': 'p-advisor',
  },
};
// core.js — общий код сайта (не нужно менять)
import { CONFIG } from './config.js';
import { DEMO } from './data.js';
// ============================================================
//  ui.js — безопасное построение страниц.
//  Правило безопасности: данные из базы НИКОГДА не вставляются через
//  innerHTML. Всё создаётся функцией h(), которая пишет текст как текст.
//  Это защищает от XSS (внедрения чужого кода через новости/идеи).
// ============================================================


/** Создать элемент: h('a', {href:'#', class:'btn'}, 'Текст', h('span')) */
export function h(tag, attrs = {}, ...children) {
  const el = document.createElement(tag);
  for (const [k, v] of Object.entries(attrs || {})) {
    if (v == null || v === false) continue;
    if (k === 'class') el.className = v;
    else if (k.startsWith('on') && typeof v === 'function') el.addEventListener(k.slice(2), v);
    else if (k === 'href' || k === 'src') el.setAttribute(k, safeUrl(v));
    else if (k === 'dataset') Object.assign(el.dataset, v);
    else if (k === 'text') el.textContent = v;
    else el.setAttribute(k, v === true ? '' : String(v));
  }
  for (const c of children.flat(Infinity)) {
    if (c == null || c === false || c === '') continue;
    el.append(c instanceof Node ? c : String(c));
  }
  return el;
}

/** Разрешаем только безопасные ссылки (запрещаем javascript: и подобное) */
export function safeUrl(u) {
  const s = String(u ?? '').trim();
  if (!s) return '#';
  if (/^[a-z][a-z0-9+.-]*:/i.test(s) && !/^(https?|mailto|tel):/i.test(s)) return '#';
  return s;
}

export const $ = (sel, root = document) => root.querySelector(sel);
export const clear = (el) => { while (el.firstChild) el.firstChild.remove(); return el; };
export const mount = (el, ...nodes) => { clear(el); el.append(...nodes.flat()); return el; };

export function initials(name = '') {
  return name.split(/\s+/).filter(Boolean).slice(0, 2).map((p) => p[0].toUpperCase()).join('') || '?';
}

export function avatar(name, url, size = '') {
  if (url) return h('img', { class: `avatar ${size}`, src: url, alt: name, loading: 'lazy' });
  // Цвет аватарки стабильно зависит от имени
  let hash = 0; for (const ch of name || '') hash = (hash * 31 + ch.charCodeAt(0)) >>> 0;
  const el = h('span', { class: `avatar ${size}`, 'aria-hidden': 'true' }, initials(name));
  el.dataset.hue = String(hash % 6);
  return el;
}

export function fmtDate(d, opts = { day: 'numeric', month: 'long', year: 'numeric' }) {
  if (!d) return '';
  const dt = new Date(d);
  return isNaN(dt) ? '' : dt.toLocaleDateString('ru-RU', opts);
}

export const WEEKDAYS = ['', 'Понедельник', 'Вторник', 'Среда', 'Четверг', 'Пятница', 'Суббота'];
export const WEEKDAYS_SHORT = ['', 'Пн', 'Вт', 'Ср', 'Чт', 'Пт', 'Сб'];

export const ROLE_NAMES = {
  student: 'Ученик', parent: 'Родитель', teacher: 'Учитель',
  coordinator: 'Координатор', advisor: 'Школьный советник', admin: 'Администратор',
};

export const NEWS_CATEGORIES = {
  news: 'Новость', event: 'Мероприятие', meeting: 'Собрание', achievement: 'Достижение',
};

/** YouTube-ссылка → безопасный embed (youtube-nocookie) */
export function youtubeEmbed(url) {
  const m = String(url || '').match(/(?:youtu\.be\/|v=|embed\/|shorts\/)([\w-]{11})/);
  return m ? `https://www.youtube-nocookie.com/embed/${m[1]}` : null;
}

export function telegramUrl(t) {
  const s = String(t || '').trim();
  if (!s) return null;
  if (/^https:\/\/t\.me\//i.test(s)) return s;
  const u = s.replace(/^@/, '');
  return /^[A-Za-z0-9_]{4,32}$/.test(u) ? `https://t.me/${u}` : null;
}

export function telUrl(p) {
  const d = String(p || '').replace(/[^\d+]/g, '');
  return d.length >= 5 ? `tel:${d}` : null;
}

/** Кнопки связи: Telegram / почта / телефон */
export function contactButtons({ telegram, email, phone }) {
  const tg = telegramUrl(telegram);
  const tel = telUrl(phone);
  const mail = email && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email) ? `mailto:${email}` : null;
  return h('div', { class: 'contacts' },
    tg && h('a', { class: 'chip chip-tg', href: tg, target: '_blank', rel: 'noopener noreferrer' }, '✈ Telegram'),
    mail && h('a', { class: 'chip', href: mail }, '✉ ', email),
    tel && h('a', { class: 'chip', href: tel }, '☎ ', phone),
  );
}

export function empty(text, icon = '🗂') {
  return h('div', { class: 'empty' }, h('div', { class: 'empty-icon' }, icon), h('p', {}, text));
}

export function skeleton(n = 3) {
  return h('div', { class: 'grid grid-3' }, Array.from({ length: n }, () => h('div', { class: 'card skeleton' })));
}

export function sectionHead(title, sub, action) {
  return h('div', { class: 'section-head' },
    h('div', {}, h('h2', {}, title), sub && h('p', { class: 'muted' }, sub)),
    action || null);
}

export function toast(text, type = 'ok') {
  let box = $('#toasts');
  if (!box) { box = h('div', { id: 'toasts', 'aria-live': 'polite' }); document.body.append(box); }
  const t = h('div', { class: `toast toast-${type}` }, text);
  box.append(t);
  setTimeout(() => t.classList.add('out'), 3500);
  setTimeout(() => t.remove(), 4000);
}

/** Окно (dialog) */
export function modal(title, body, { wide = false } = {}) {
  const dlg = h('dialog', { class: `modal ${wide ? 'modal-wide' : ''}` },
    h('div', { class: 'modal-head' },
      h('h3', {}, title),
      h('button', { class: 'icon-btn', type: 'button', 'aria-label': 'Закрыть', onclick: () => dlg.close() }, '✕')),
    h('div', { class: 'modal-body' }, body));
  dlg.addEventListener('close', () => dlg.remove());
  dlg.addEventListener('click', (e) => { if (e.target === dlg) dlg.close(); });
  document.body.append(dlg);
  dlg.showModal();
  return dlg;
}

// ---------------- Тема (светлая / тёмная) ----------------
function getTheme() { try { return localStorage.getItem('theme'); } catch { return null; } }
function setTheme(t) {
  document.documentElement.dataset.theme = t;
  try { localStorage.setItem('theme', t); } catch { /* приватный режим */ }
}
const savedTheme = getTheme();
if (savedTheme) document.documentElement.dataset.theme = savedTheme;

// ---------------- Шапка и подвал ----------------
const NAV = [
  ['#/', 'Главная'], ['#/schedule', 'Расписание'], ['#/teachers', 'Учителя'],
  ['#/coordinators', 'Координаторы'], ['#/classes', 'Классы'], ['#/news', 'Новости'], ['#/ideas', 'Идеи'],
];

function logoMark() {
  const num = CONFIG.SCHOOL_NAME.replace(/\D/g, '');
  return h('span', { class: 'logo', 'aria-hidden': 'true' }, num || '★');
}

export function currentRoute() {
  return (location.hash.replace(/^#\/?/, '').split('?')[0] || '');
}

function updateActiveNav() {
  const here = '#/' + currentRoute();
  document.querySelectorAll('#site-nav a').forEach((a) => {
    const on = a.getAttribute('href') === here;
    a.classList.toggle('active', on);
    if (on) a.setAttribute('aria-current', 'page'); else a.removeAttribute('aria-current');
  });
}

export function renderLayout({ user, demo }) {
  const nav = h('nav', { class: 'nav', id: 'site-nav', 'aria-label': 'Главное меню' },
    NAV.map(([href, label]) => h('a', { href }, label)));

  const themeBtn = h('button', {
    class: 'icon-btn', type: 'button', 'aria-label': 'Сменить тему', title: 'Светлая / тёмная тема',
    onclick: () => {
      const cur = document.documentElement.dataset.theme
        || (matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light');
      setTheme(cur === 'dark' ? 'light' : 'dark');
    },
  }, '🌓');

  const account = user
    ? h('a', { class: 'btn btn-sm', href: '#/cabinet' }, avatar(`${user.last_name} ${user.first_name}`, null, 'xs'), ' Кабинет')
    : h('a', { class: 'btn btn-sm btn-primary', href: '#/login' }, 'Войти');

  const burger = h('button', {
    class: 'icon-btn burger', type: 'button', 'aria-label': 'Меню', 'aria-controls': 'site-nav', 'aria-expanded': 'false',
    onclick: (e) => {
      const open = document.body.classList.toggle('nav-open');
      e.currentTarget.setAttribute('aria-expanded', String(open));
    },
  }, '☰');

  const header = h('header', { class: 'site-header' },
    h('div', { class: 'container header-inner' },
      h('a', { class: 'brand', href: '#/' },
        logoMark(),
        h('span', {}, CONFIG.SCHOOL_NAME)),
      nav,
      h('div', { class: 'header-actions' }, themeBtn, account, burger)));

  const banner = demo && h('div', { class: 'demo-banner' },
    'Демо-режим: показаны примеры. Подключите базу в файле config.js — инструкция в README.');

  const footer = h('footer', { class: 'site-footer' },
    h('div', { class: 'container footer-grid' },
      h('div', {},
        h('div', { class: 'brand' }, logoMark(), h('span', {}, CONFIG.SCHOOL_NAME)),
        h('p', { class: 'muted' }, CONFIG.SCHOOL_FULL_NAME, ', ', CONFIG.CITY)),
      h('div', {}, h('h4', {}, 'Разделы'), NAV.slice(1, 5).map(([href, l]) => h('a', { href }, l))),
      h('div', {}, h('h4', {}, 'Ещё'), NAV.slice(5).map(([href, l]) => h('a', { href }, l)), h('a', { href: '#/login' }, 'Личный кабинет'))),
    h('div', { class: 'container footer-bottom muted' }, `© ${new Date().getFullYear()} ${CONFIG.SCHOOL_NAME}. Сайт сделан учениками школы.`));

  const skip = h('a', { class: 'skip-link', href: '#/', onclick: (e) => { e.preventDefault(); document.getElementById('main')?.focus(); } }, 'Перейти к содержанию');
  document.body.prepend(skip, ...(banner ? [banner] : []), header);
  document.body.append(footer);
  document.querySelectorAll('#site-nav a').forEach((a) => a.addEventListener('click', () => document.body.classList.remove('nav-open')));
  window.addEventListener('hashchange', updateActiveNav);
  updateActiveNav();
}
// ============================================================
//  api.js — работа с данными и входом.
//  Настоящий режим: Supabase (база + вход). Доступ к данным решают
//  правила RLS в базе (supabase/schema.sql), а НЕ этот код — поэтому
//  даже если кто-то изменит JS в браузере, чужие данные он не получит.
//  Демо-режим: данные из data.js, правила доступа имитируются.
// ============================================================




export const DEMO_MODE = !(CONFIG.SUPABASE_URL && CONFIG.SUPABASE_ANON_KEY);
const SUPABASE_CDN = 'https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/+esm';

let client = null;
export async function sb() {
  if (DEMO_MODE) return null;
  if (!client) {
    const { createClient } = await import(SUPABASE_CDN);
    client = createClient(CONFIG.SUPABASE_URL, CONFIG.SUPABASE_ANON_KEY, {
      auth: { persistSession: true, autoRefreshToken: true, detectSessionInUrl: false },
    });
  }
  return client;
}

// ---------------- Текущий пользователь ----------------
const DEMO_KEY = 'demo-session';
const demoGet = () => { try { return sessionStorage.getItem(DEMO_KEY); } catch { return null; } };
const demoSet = (v) => { try { v ? sessionStorage.setItem(DEMO_KEY, v) : sessionStorage.removeItem(DEMO_KEY); } catch { /* */ } };

let profilePromise = null;
export function currentProfile() {
  if (!profilePromise) profilePromise = loadProfile();
  return profilePromise;
}
async function loadProfile() {
  if (DEMO_MODE) {
    const id = demoGet();
    return id ? DEMO.profiles.find((p) => p.id === id) ?? null : null;
  }
  const c = await sb();
  const { data: { session } } = await c.auth.getSession();
  if (!session) return null;
  const { data, error } = await c.from('profiles').select('*').eq('user_id', session.user.id).maybeSingle();
  if (error) { console.error(error); return null; }
  return data;
}

/** Запуск любой страницы: рисует шапку/подвал и возвращает пользователя */
export async function boot() {
  let user = null;
  try { user = await currentProfile(); } catch (e) { console.error(e); }
  renderLayout({ user, demo: DEMO_MODE });
  return { user, demo: DEMO_MODE };
}

// ---------------- Вход по Фамилии + Имени + личному коду ----------------
const CODE_ALPHABET = 'ABCDEFGHJKLMNPQRSTUVWXYZ23456789'; // без похожих 0/O, 1/I

export function normalizeCode(raw) {
  const s = String(raw || '').toUpperCase().replace(/[^A-Z0-9]/g, '');
  if (s.length !== 12) return null;
  return `${s.slice(0, 4)}-${s.slice(4, 8)}-${s.slice(8)}`;
}

export function generateCode() {
  const bytes = crypto.getRandomValues(new Uint8Array(12));
  const s = Array.from(bytes, (b) => CODE_ALPHABET[b % 32]).join('');
  return `${s.slice(0, 4)}-${s.slice(4, 8)}-${s.slice(8)}`;
}

/** Код → технический e-mail (SHA-256), чтобы сам код нигде не хранился открыто */
export async function codeToEmail(code) {
  const buf = await crypto.subtle.digest('SHA-256', new TextEncoder().encode(code));
  const hex = Array.from(new Uint8Array(buf), (b) => b.toString(16).padStart(2, '0')).join('');
  return `u${hex.slice(0, 32)}@${CONFIG.LOGIN_DOMAIN}`;
}

export const normName = (s) => String(s || '').toLowerCase().replace(/ё/g, 'е')
  .replace(/[ʻʼ‘’`´]/g, "'").replace(/\s+/g, ' ').trim();

const GENERIC_ERROR = 'Неверные данные. Проверьте фамилию, имя и личный код.';

export async function signIn({ lastName, firstName, code }) {
  const c12 = normalizeCode(code);
  if (!c12 || !normName(lastName) || !normName(firstName)) throw new Error(GENERIC_ERROR);

  let profile;
  if (DEMO_MODE) {
    const id = DEMO._demo_codes[c12];
    profile = DEMO.profiles.find((p) => p.id === id);
  } else {
    const c = await sb();
    const { error } = await c.auth.signInWithPassword({ email: await codeToEmail(c12), password: c12 });
    if (error) {
      if (error.status === 429) throw new Error('Слишком много попыток. Подождите несколько минут.');
      throw new Error(GENERIC_ERROR);
    }
    profilePromise = null;
    profile = await currentProfile();
  }
  // Второй фактор: фамилия и имя должны совпасть с профилем
  if (!profile || normName(profile.last_name) !== normName(lastName) || normName(profile.first_name) !== normName(firstName)) {
    await signOut(false);
    throw new Error(GENERIC_ERROR);
  }
  if (DEMO_MODE) demoSet(profile.id);
  profilePromise = Promise.resolve(profile);
  return profile;
}

export async function signOut(redirect = true) {
  profilePromise = null;
  if (DEMO_MODE) demoSet(null);
  else await (await sb()).auth.signOut();
  if (redirect) { location.hash = '#/'; location.reload(); }
}

// ---------------- Имитация правил доступа для демо ----------------
const SEE_ALL = ['coordinator', 'advisor', 'admin'];
function demoScope(me) {
  const childIds = DEMO.family.filter((f) => f.parent_id === me?.id).map((f) => f.child_id);
  const childClasses = DEMO.profiles.filter((p) => childIds.includes(p.id)).map((p) => p.class_id);
  return { childIds, myClasses: [me?.class_id, ...childClasses].filter(Boolean) };
}
function demoCanRead(table, row, me) {
  const role = me?.role;
  const all = SEE_ALL.includes(role);
  const { childIds, myClasses } = demoScope(me);
  switch (table) {
    case 'profiles':
      if (!me) return false;
      if (all || row.id === me.id || childIds.includes(row.id)) return true;
      if (role === 'teacher' && me.class_id) {
        if (row.role === 'student' && row.class_id === me.class_id) return true;
        if (row.role === 'parent') return DEMO.family.some((f) => f.parent_id === row.id
          && DEMO.profiles.find((p) => p.id === f.child_id)?.class_id === me.class_id);
      }
      return false;
    case 'family': return !!me && (all || role === 'teacher' || row.parent_id === me.id || row.child_id === me.id);
    case 'staff_contacts': return !!me && role !== 'student';
    case 'class_chats':
    case 'lessons': return !!me && (all || role === 'teacher' || myClasses.includes(row.class_id));
    case 'attendance': return !!me && (all || role === 'teacher' || row.student_id === me.id || childIds.includes(row.student_id));
    case 'ideas': return !!me && (all || row.author_id === me.id);
    case 'news': return row.is_published || role === 'admin';
    default: return true;
  }
}
function demoCanWrite(table, me) {
  if (!me) return false;
  if (me.role === 'admin') return true;
  if (table === 'ideas') return true;
  if (['lessons', 'attendance'].includes(table)) return me.role === 'teacher';
  return false;
}

// ---------------- Универсальный доступ к таблицам ----------------
function applyOrder(rows, order) {
  const keys = [].concat(order || []);
  return rows.sort((a, b) => {
    for (const k of keys) {
      const desc = k.startsWith('-'); const f = desc ? k.slice(1) : k;
      const av = a[f] ?? ''; const bv = b[f] ?? '';
      if (av < bv) return desc ? 1 : -1;
      if (av > bv) return desc ? -1 : 1;
    }
    return 0;
  });
}

export const db = {
  /** db.select('schedule', { eq: {class_id:'8Г'}, order: ['weekday','lesson_no'] })  ("-поле" = по убыванию) */
  async select(table, { eq = {}, inn = {}, order, limit } = {}) {
    if (DEMO_MODE) {
      const me = await currentProfile();
      let rows = (DEMO[table] || []).filter((r) => demoCanRead(table, r, me));
      rows = rows.filter((r) => Object.entries(eq).every(([k, v]) => r[k] === v));
      rows = rows.filter((r) => Object.entries(inn).every(([k, v]) => v.includes(r[k])));
      rows = applyOrder(rows, order);
      return structuredClone(limit ? rows.slice(0, limit) : rows);
    }
    const c = await sb();
    let q = c.from(table).select('*');
    for (const [k, v] of Object.entries(eq)) q = q.eq(k, v);
    for (const [k, v] of Object.entries(inn)) q = q.in(k, v);
    for (const k of [].concat(order || [])) q = q.order(k.replace(/^-/, ''), { ascending: !k.startsWith('-') });
    if (limit) q = q.limit(limit);
    const { data, error } = await q;
    if (error) throw error;
    return data;
  },

  async insert(table, row) {
    if (DEMO_MODE) {
      const me = await currentProfile();
      if (!demoCanWrite(table, me)) throw new Error('Нет прав');
      const arr = (DEMO[table] ||= []);
      const r = { ...row };
      if (!('id' in r) && !['school_info', 'class_chats', 'staff_contacts', 'family'].includes(table)) {
        r.id = Math.max(0, ...arr.map((x) => Number(x.id) || 0)) + 1;
      }
      if (table === 'ideas') Object.assign(r, { author_id: me.id, author_name: `${me.last_name} ${me.first_name}`, status: 'new', admin_reply: '', created_at: new Date().toISOString() });
      arr.push(r);
      return r;
    }
    const { data, error } = await (await sb()).from(table).insert(row).select().single();
    if (error) throw error;
    return data;
  },

  async update(table, match, patch) {
    if (DEMO_MODE) {
      if (!demoCanWrite(table, await currentProfile())) throw new Error('Нет прав');
      (DEMO[table] || []).filter((r) => Object.entries(match).every(([k, v]) => r[k] === v)).forEach((r) => Object.assign(r, patch));
      return;
    }
    const { error } = await (await sb()).from(table).update(patch).match(match);
    if (error) throw error;
  },

  async remove(table, match) {
    if (DEMO_MODE) {
      if (!demoCanWrite(table, await currentProfile())) throw new Error('Нет прав');
      DEMO[table] = (DEMO[table] || []).filter((r) => !Object.entries(match).every(([k, v]) => r[k] === v));
      return;
    }
    const { error } = await (await sb()).from(table).delete().match(match);
    if (error) throw error;
  },
};

/** Список учеников класса без личных данных (для журнала учителя) */
export async function getRoster(classId) {
  if (DEMO_MODE) {
    return DEMO.profiles.filter((p) => p.role === 'student' && p.class_id === classId)
      .map(({ id, first_name, last_name, class_id }) => ({ id, first_name, last_name, class_id }))
      .sort((a, b) => a.last_name.localeCompare(b.last_name, 'ru'));
  }
  const { data, error } = await (await sb()).rpc('get_roster', { p_class: classId });
  if (error) throw error;
  return data;
}

/** Информация о школе (таблица ключ → значение) */
export async function getSchoolInfo() {
  const rows = await db.select('school_info').catch(() => []);
  return Object.fromEntries(rows.map((r) => [r.key, r.value]));
}

/** Администратор: создать аккаунт или выдать новый код (через защищённую функцию на сервере) */
export async function adminAccount(action, payload) {
  if (DEMO_MODE) {
    const code = generateCode();
    if (action === 'create') {
      const id = `p-${Date.now()}`;
      DEMO.profiles.push({ id, ...payload });
      DEMO._demo_codes[code] = id;
    } else {
      for (const k of Object.keys(DEMO._demo_codes)) if (DEMO._demo_codes[k] === payload.profile_id) delete DEMO._demo_codes[k];
      DEMO._demo_codes[code] = payload.profile_id;
    }
    return { code };
  }
  const { data, error } = await (await sb()).functions.invoke('create-user', { body: { action, ...payload } });
  if (error) throw new Error(error.message || 'Ошибка сервера');
  if (data?.error) throw new Error(data.error);
  return data;
}

/** Отправка письма администратору через Web3Forms */
export async function sendEmail(subject, fields) {
  if (!CONFIG.WEB3FORMS_KEY) return false;
  const res = await fetch('https://api.web3forms.com/submit', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
    body: JSON.stringify({ access_key: CONFIG.WEB3FORMS_KEY, subject, from_name: CONFIG.SCHOOL_NAME, ...fields }),
  });
  const json = await res.json().catch(() => ({}));
  return !!json.success;
}
// ============================================================
//  app.js — все страницы сайта (одностраничное приложение).
//  Адреса страниц: #/  #/schedule  #/teachers  #/coordinators
//  #/classes  #/news  #/ideas  #/login  #/cabinet  #/admin
// ============================================================
import { CONFIG } from './config.js';
import {
  h, $, mount, avatar, fmtDate, WEEKDAYS, WEEKDAYS_SHORT, ROLE_NAMES, NEWS_CATEGORIES,
  youtubeEmbed, telUrl, contactButtons, empty, skeleton, sectionHead, toast, modal, currentRoute,
  boot, db, signIn, signOut, getRoster, getSchoolInfo, adminAccount, sendEmail, sb, DEMO_MODE, generateCode, codeToEmail,
} from './core.js';

const main = $('#main');
let USER = null;
const SEE_ALL = ['coordinator', 'advisor', 'admin'];
const CAN_SEE_TEACHER_PHONES = ['parent', 'teacher', 'coordinator', 'advisor', 'admin'];

// ---------------- Маршрутизатор ----------------
const ROUTES = {
  '': [pageHome, ''], schedule: [pageSchedule, 'Расписание'], teachers: [pageTeachers, 'Учителя и администрация'],
  coordinators: [pageCoordinators, 'Координаторы'], classes: [pageClasses, 'Классы и рейтинг'],
  news: [pageNews, 'Новости'], ideas: [pageIdeas, 'Идеи для школы'], login: [pageLogin, 'Вход'],
  cabinet: [pageCabinet, 'Личный кабинет'], admin: [pageAdmin, 'Админ-панель'], setup: [pageSetup, 'Первый администратор'],
};
let routeToken = 0;

async function router() {
  const token = ++routeToken;
  const [page, title] = ROUTES[currentRoute()] || [pageNotFound, 'Страница не найдена'];
  document.title = title ? `${title} — ${CONFIG.SCHOOL_NAME}` : `${CONFIG.SCHOOL_NAME} — официальный сайт`;
  mount(main, skeleton(3));
  window.scrollTo(0, 0);
  let nodes;
  try { nodes = await page(); } catch (e) {
    console.error(e);
    nodes = empty('Не удалось загрузить данные. Обновите страницу или попробуйте позже.', '⚠');
  }
  if (token === routeToken) mount(main, h('div', { class: 'page-enter' }, nodes));
}

const params = () => new URLSearchParams(location.hash.split('?')[1] || '');
const load = (table, opts) => db.select(table, opts).catch((e) => { console.error(table, e); return []; });

function pageHero(title, sub, icon) {
  return h('section', { class: 'page-hero' },
    h('div', { class: 'page-hero-icon', 'aria-hidden': 'true' }, icon),
    h('div', {}, h('h1', {}, title), sub && h('p', {}, sub)));
}

function chips(items, active, onPick) {
  const wrap = h('div', { class: 'chips', role: 'tablist' });
  const draw = (cur) => mount(wrap, items.map(([val, label]) => h('button', {
    class: `chip ${val === cur ? 'active' : ''}`, type: 'button', role: 'tab', 'aria-selected': String(val === cur),
    onclick: () => { draw(val); onPick(val); },
  }, label)));
  draw(active);
  return wrap;
}

function tabs(list) {
  const body = h('div', { class: 'tab-body' });
  const bar = h('div', { class: 'tabs', role: 'tablist' });
  const open = async (t) => {
    bar.querySelectorAll('button').forEach((b) => b.classList.toggle('active', b.dataset.id === t.id));
    mount(body, skeleton(2));
    try { mount(body, await t.render()); } catch (e) { console.error(e); mount(body, empty('Ошибка загрузки', '⚠')); }
  };
  list.forEach((t) => bar.append(h('button', { type: 'button', role: 'tab', dataset: { id: t.id }, onclick: () => open(t) }, t.label)));
  if (list[0]) open(list[0]);
  return h('div', {}, bar, body);
}

// ---------------- Виджет «Сейчас идёт урок» ----------------
function nowStatus() {
  const d = new Date();
  if (d.getDay() === 0) return { title: 'Сегодня выходной', sub: 'Хорошего отдыха!' };
  const mins = d.getHours() * 60 + d.getMinutes();
  const toM = (t) => { const [a, b] = t.split(':').map(Number); return a * 60 + b; };
  const B = CONFIG.BELLS;
  for (let i = 0; i < B.length; i++) {
    const f = toM(B[i][0]); const t = toM(B[i][1]);
    if (mins < f) return i === 0
      ? { title: 'Уроки ещё не начались', sub: `1-й урок в ${B[0][0]}` }
      : { title: 'Перемена', sub: `${i + 1}-й урок через ${f - mins} мин` };
    if (mins < t) return { title: `Идёт ${i + 1}-й урок`, sub: `До звонка ${t - mins} мин`, progress: (mins - f) / (t - f) };
  }
  return { title: 'Уроки закончились', sub: 'До завтра!' };
}
function nowWidget() {
  const box = h('div', { class: 'now-widget' });
  const draw = () => {
    const s = nowStatus();
    const bar = h('div', { class: 'now-bar' }, h('span'));
    bar.firstChild.style.width = `${Math.round((s.progress || 0) * 100)}%`;
    mount(box, h('span', { class: 'pulse', 'aria-hidden': 'true' }), h('div', {}, h('strong', {}, s.title), h('span', {}, s.sub)), s.progress != null && bar);
  };
  draw();
  const timer = setInterval(() => { if (!box.isConnected) clearInterval(timer); else draw(); }, 30000);
  return box;
}

// ---------------- Форма входа ----------------
function loginForm({ compact = false } = {}) {
  const err = h('p', { class: 'form-error', role: 'alert' });
  const codeInput = h('input', {
    name: 'code', required: true, autocomplete: 'off', spellcheck: 'false', inputmode: 'text',
    placeholder: 'XXXX-XXXX-XXXX', maxlength: 14, class: 'code-input',
  });
  codeInput.addEventListener('input', () => {
    const raw = codeInput.value.toUpperCase().replace(/[^A-Z0-9]/g, '').slice(0, 12);
    codeInput.value = raw.match(/.{1,4}/g)?.join('-') || '';
  });
  const btn = h('button', { class: 'btn btn-primary btn-block', type: 'submit' }, 'Войти в кабинет');

  const lockKey = 'login-lock';
  const getLock = () => { try { return JSON.parse(sessionStorage.getItem(lockKey)) || { n: 0, until: 0 }; } catch { return { n: 0, until: 0 }; } };
  const setLock = (v) => { try { sessionStorage.setItem(lockKey, JSON.stringify(v)); } catch { /* */ } };

  const form = h('form', {
    class: 'login-form', autocomplete: 'off',
    onsubmit: async (e) => {
      e.preventDefault();
      err.textContent = '';
      const lock = getLock();
      if (lock.until > Date.now()) { err.textContent = `Слишком много попыток. Подождите ${Math.ceil((lock.until - Date.now()) / 1000)} сек.`; return; }
      const f = new FormData(form);
      btn.disabled = true; btn.textContent = 'Проверяем…';
      try {
        await signIn({ lastName: f.get('last'), firstName: f.get('first'), code: f.get('code') });
        setLock({ n: 0, until: 0 });
        location.hash = '#/cabinet';
        location.reload();
      } catch (ex) {
        const n = lock.n + 1;
        setLock({ n, until: n >= 5 ? Date.now() + 60000 * (n - 4) : 0 });
        err.textContent = ex.message;
        btn.disabled = false; btn.textContent = 'Войти в кабинет';
      }
    },
  },
  h('div', { class: compact ? 'form-row-2' : '' },
    h('label', { class: 'field' }, h('span', {}, 'Фамилия'), h('input', { name: 'last', required: true, autocomplete: 'family-name', maxlength: 60 })),
    h('label', { class: 'field' }, h('span', {}, 'Имя'), h('input', { name: 'first', required: true, autocomplete: 'given-name', maxlength: 60 }))),
  h('label', { class: 'field' }, h('span', {}, 'Личный код от администрации'), codeInput),
  err, btn,
  h('p', { class: 'hint' }, '🔒 Код выдаёт администрация школы. Потеряли — обратитесь к классному руководителю. Пароль от eMaktab здесь вводить не нужно.'));

  if (DEMO_MODE) {
    const demo = [['Ученик', 'Ученик', 'Азиз', 'DEMO-STUD-0001'], ['Родитель', 'Демо', 'Родитель', 'DEMO-PRNT-0001'],
      ['Учитель', 'Ким', 'Анна', 'DEMO-TCHR-0001'], ['Координатор', 'Демо', 'Координатор', 'DEMO-COOR-0001'],
      ['Советник', 'Демо', 'Советник', 'DEMO-ADVS-0001'], ['Админ', 'Демо', 'Админ', 'DEMO-ADMN-0001']];
    form.append(h('div', { class: 'demo-logins' }, h('span', { class: 'muted' }, 'Демо-вход:'),
      demo.map(([label, last, first, code]) => h('button', {
        type: 'button', class: 'chip',
        onclick: () => { form.last.value = last; form.first.value = first; codeInput.value = code; },
      }, label))));
  }
  return form;
}

// ======================= ГЛАВНАЯ =======================
async function pageHome() {
  const [info, news, best, classes, facts] = await Promise.all([
    getSchoolInfo(), load('news', { order: '-published_at', limit: 6 }), load('best_students', { eq: { scope: 'school' }, order: 'sort' }),
    load('classes', { order: '-rating_points' }), load('facts', { order: 'sort' }),
  ]);
  const today = new Date().toISOString().slice(0, 10);
  const upcoming = news.filter((n) => n.event_date && n.event_date >= today).sort((a, b) => a.event_date.localeCompare(b.event_date)).slice(0, 3);

  const loginCard = USER
    ? h('div', { class: 'login-card glass' },
      h('div', { class: 'welcome' }, avatar(`${USER.last_name} ${USER.first_name}`, null, 'lg'),
        h('div', {}, h('p', { class: 'muted' }, 'С возвращением,'), h('h3', {}, `${USER.first_name} ${USER.last_name}`), h('span', { class: 'badge' }, ROLE_NAMES[USER.role]))),
      h('a', { class: 'btn btn-primary btn-block', href: '#/cabinet' }, 'Открыть личный кабинет →'))
    : h('div', { class: 'login-card glass', id: 'login' },
      h('h2', {}, 'Вход в личный кабинет'),
      h('p', { class: 'muted' }, 'Для учеников, родителей, учителей, координаторов и администрации'),
      loginForm({ compact: true }));

  const tiles = [
    ['#/schedule', '🗓', 'Расписание', 'Уроки всех классов'], ['#/teachers', '👩‍🏫', 'Учителя', 'Администрация и педагоги'],
    ['#/coordinators', '🧭', 'Координаторы', 'IT, медиа, экология…'], ['#/classes', '🏆', 'Классы', 'Рейтинг и чаты'],
    ['#/news', '📰', 'Новости', 'События, фото, видео'], ['#/ideas', '💡', 'Идеи', 'Предложи улучшение'],
  ];

  return [
    h('section', { class: 'hero' },
      h('div', { class: 'hero-text' },
        h('span', { class: 'eyebrow' }, 'Добро пожаловать · ', CONFIG.CITY),
        h('h1', {}, h('span', { class: 'grad' }, CONFIG.SCHOOL_NAME)),
        h('p', { class: 'hero-sub' }, CONFIG.SCHOOL_FULL_NAME),
        h('p', { class: 'lead' }, info.motto || 'Учимся. Создаём. Растём вместе.'),
        nowWidget(),
        h('div', { class: 'hero-stats' },
          stat(info.students_count || '—', 'учеников'), stat(classes.length || '—', 'классов'), stat(info.founded || '—', 'год основания'))),
      loginCard),

    h('section', { class: 'tiles' }, tiles.map(([href, icon, t, s]) =>
      h('a', { class: 'tile', href }, h('span', { class: 'tile-icon' }, icon), h('strong', {}, t), h('span', { class: 'muted' }, s)))),

    h('section', {},
      sectionHead('Новости школы', 'Последние события и объявления', h('a', { class: 'btn btn-ghost', href: '#/news' }, 'Все новости →')),
      news.length ? h('div', { class: 'grid grid-3' }, news.slice(0, 3).map(newsCard)) : empty('Новостей пока нет', '📰')),

    upcoming.length && h('section', {},
      sectionHead('Ближайшие события', 'Мероприятия и собрания'),
      h('div', { class: 'events' }, upcoming.map((n) => h('div', { class: 'event' },
        h('div', { class: 'event-date' }, h('b', {}, new Date(n.event_date).getDate()), fmtDate(n.event_date, { month: 'short' })),
        h('div', {}, h('span', { class: 'badge' }, NEWS_CATEGORIES[n.category] || ''), h('h4', {}, n.title),
          n.category === 'meeting' && h('a', { href: '#/ideas', class: 'link' }, 'Предложить идею к собранию →')))))),

    h('section', { class: 'director' },
      h('div', { class: 'director-card card' },
        avatar(info.director_name || 'Директор', info.director_photo, 'xl'),
        h('div', {},
          h('span', { class: 'eyebrow' }, 'Директор школы'),
          h('h2', {}, info.director_name || '—'),
          info.director_message && h('blockquote', {}, info.director_message),
          h('a', { class: 'btn btn-ghost', href: '#/teachers' }, 'Администрация и учителя →')))),

    best.length && h('section', {},
      sectionHead('Гордость школы', 'Лучшие ученики', h('a', { class: 'btn btn-ghost', href: '#/classes' }, 'Доска почёта →')),
      h('div', { class: 'grid grid-4' }, best.slice(0, 8).map(bestCard))),

    classes.length && h('section', {},
      sectionHead('Рейтинг классов', 'Топ-3 по баллам', h('a', { class: 'btn btn-ghost', href: '#/classes' }, 'Весь рейтинг →')),
      h('div', { class: 'podium' }, classes.slice(0, 3).map((c, i) => h('a', { class: `podium-item p${i + 1}`, href: '#/classes' },
        h('span', { class: 'medal' }, ['🥇', '🥈', '🥉'][i]), h('strong', {}, c.id), h('span', {}, `${c.rating_points} баллов`))))),

    facts.length && h('section', {},
      sectionHead('Интересные факты', 'О нашей школе'),
      h('div', { class: 'facts' }, facts.map((f, i) => h('div', { class: 'fact' }, h('span', { class: 'fact-num' }, String(i + 1).padStart(2, '0')), h('p', {}, f.text))))),
  ];
}
const stat = (n, l) => h('div', { class: 'stat' }, h('b', {}, n), h('span', {}, l));

function newsCard(n) {
  const yt = youtubeEmbed(n.video_url);
  const icon = { news: '📰', event: '🎉', meeting: '🗣', achievement: '🏅' }[n.category] || '📰';
  return h('article', { class: 'card news-card', tabindex: 0, role: 'button', onclick: () => openNews(n), onkeydown: (e) => { if (e.key === 'Enter') openNews(n); } },
    n.image_url ? h('img', { class: 'news-img', src: n.image_url, alt: '', loading: 'lazy' })
      : h('div', { class: `news-img placeholder cat-${n.category}` }, h('span', {}, icon)),
    h('div', { class: 'news-body' },
      h('div', { class: 'news-meta' }, h('span', { class: 'badge' }, NEWS_CATEGORIES[n.category] || 'Новость'), yt && h('span', { class: 'badge badge-video' }, '▶ Видео'),
        h('time', { class: 'muted' }, fmtDate(n.event_date || n.published_at))),
      h('h3', {}, n.title),
      h('p', { class: 'clamp' }, n.body)));
}
function openNews(n) {
  const yt = youtubeEmbed(n.video_url);
  modal(n.title, h('div', { class: 'news-full' },
    h('p', { class: 'muted' }, NEWS_CATEGORIES[n.category] || '', ' · ', fmtDate(n.event_date || n.published_at)),
    n.image_url && h('img', { src: n.image_url, alt: '', class: 'full-img' }),
    yt && h('div', { class: 'video' }, h('iframe', { src: yt, title: n.title, loading: 'lazy', allow: 'encrypted-media; picture-in-picture', allowfullscreen: true, referrerpolicy: 'strict-origin-when-cross-origin' })),
    ...String(n.body || '').split(/\n+/).map((p) => h('p', {}, p))), { wide: true });
}
function bestCard(b) {
  return h('div', { class: 'card best-card' }, avatar(b.full_name, b.photo_url, 'lg'),
    h('strong', {}, b.full_name), h('span', { class: 'badge' }, b.class_id), h('p', { class: 'muted' }, b.achievement));
}

// ======================= РАСПИСАНИЕ =======================
async function pageSchedule() {
  const classes = await load('classes', { order: ['grade', 'letter'] });
  const box = h('div');
  const initial = params().get('class') || USER?.class_id || classes[0]?.id;
  const show = async (cid) => {
    history.replaceState(null, '', `#/schedule?class=${encodeURIComponent(cid)}`);
    mount(box, skeleton(3));
    mount(box, await scheduleView(cid));
  };
  if (initial) show(initial);
  return [
    pageHero('Расписание уроков', 'Выберите класс, чтобы увидеть уроки на неделю', '🗓'),
    classes.length ? chips(classes.map((c) => [c.id, c.id]), initial, show) : empty('Классы ещё не добавлены'),
    box,
  ];
}
async function scheduleView(classId) {
  const rows = await load('schedule', { eq: { class_id: classId }, order: ['weekday', 'lesson_no'] });
  if (!rows.length) return empty(`Для ${classId} расписание пока не добавлено`, '🗓');
  const todayWd = new Date().getDay();
  return h('div', { class: 'week' }, [1, 2, 3, 4, 5, 6].map((d) => {
    const ls = rows.filter((r) => r.weekday === d);
    if (!ls.length) return null;
    return h('div', { class: `card day ${d === todayWd ? 'today' : ''}` },
      h('div', { class: 'day-head' }, h('h3', {}, WEEKDAYS[d]), d === todayWd && h('span', { class: 'badge' }, 'Сегодня')),
      h('ol', { class: 'lessons' }, ls.map((l) => h('li', {},
        h('span', { class: 'lesson-no' }, l.lesson_no),
        h('div', {}, h('strong', {}, l.subject), h('span', { class: 'muted' }, [l.teacher, l.room && `каб. ${l.room}`].filter(Boolean).join(' · '))),
        h('span', { class: 'lesson-time' }, l.time_from, h('br'), l.time_to)))));
  }));
}

// ======================= УЧИТЕЛЯ =======================
async function pageTeachers() {
  const [staff, contacts] = await Promise.all([load('staff', { order: 'sort' }), USER ? load('staff_contacts') : []]);
  const cmap = Object.fromEntries(contacts.map((c) => [c.staff_id, c]));
  const by = (cat) => staff.filter((s) => s.category === cat);
  const canPhones = USER && CAN_SEE_TEACHER_PHONES.includes(USER.role);

  const person = (s, big = false) => h('div', { class: `card person ${big ? 'person-big' : ''}` },
    avatar(s.full_name, s.photo_url, big ? 'xl' : 'lg'),
    h('div', {},
      h('strong', {}, s.full_name),
      h('span', { class: 'muted' }, [s.position, s.subject].filter(Boolean).join(' · ')),
      s.bio && h('p', {}, s.bio),
      cmap[s.id] && contactButtons(cmap[s.id])));

  const note = !USER ? h('div', { class: 'notice' }, '🔒 Телефоны учителей видны родителям, учителям, координаторам, школьному советнику и администрации после ', h('a', { href: '#/login' }, 'входа'), '.')
    : !canPhones ? h('div', { class: 'notice' }, 'Телефоны учителей ученикам не показываются. По вопросам пишите классному руководителю или ', h('a', { href: '#/coordinators' }, 'координаторам'), '.')
      : null;

  const teachers = by('teacher');
  const list = h('div', { class: 'grid grid-3' });
  const drawList = (q = '') => {
    const s = q.toLowerCase().trim();
    const f = teachers.filter((t) => `${t.full_name} ${t.subject}`.toLowerCase().includes(s));
    mount(list, f.length ? f.map((t) => person(t)) : [empty('Никого не найдено', '🔎')]);
  };
  drawList();

  return [
    pageHero('Учителя и администрация', 'Руководство школы, школьные советники и педагоги', '👩‍🏫'),
    by('director').map((s) => person(s, true)),
    by('administration').length && h('section', {}, sectionHead('Администрация'), h('div', { class: 'grid grid-3' }, by('administration').map((s) => person(s)))),
    by('advisor').length && h('section', {}, sectionHead('Школьные советники и психолог', 'К ним можно обратиться с любым вопросом'), h('div', { class: 'grid grid-3' }, by('advisor').map((s) => person(s)))),
    h('section', {},
      sectionHead('Учителя', `${teachers.length} педагогов`, h('input', { class: 'search', type: 'search', placeholder: 'Поиск по имени или предмету', 'aria-label': 'Поиск', oninput: (e) => drawList(e.target.value) })),
      note, list),
  ];
}

// ======================= КООРДИНАТОРЫ =======================
async function pageCoordinators() {
  const [dirs, coords] = await Promise.all([load('directions', { order: 'sort' }), load('coordinators', { order: 'sort' })]);
  const box = h('div');
  const draw = (dirId) => {
    const ds = dirId === 'all' ? dirs : dirs.filter((d) => d.id === dirId);
    mount(box, ds.map((d) => {
      const list = coords.filter((c) => c.direction_id === d.id);
      return h('section', { class: 'direction' },
        h('div', { class: 'direction-head' }, h('span', { class: 'direction-icon' }, d.icon || '⭐'),
          h('div', {}, h('h2', {}, d.title), h('p', { class: 'muted' }, d.description))),
        list.length ? h('div', { class: 'grid grid-3' }, list.map((c) => h('div', { class: 'card coord' },
          avatar(c.full_name, c.photo_url, 'xl'),
          h('strong', {}, c.full_name), h('span', { class: 'muted' }, c.role_title),
          contactButtons(c)))) : h('p', { class: 'muted' }, 'Координатор скоро появится.'));
    }));
  };
  draw('all');
  return [
    pageHero('Координаторы и ученический совет', 'Пишите напрямую в Telegram, на почту или звоните', '🧭'),
    chips([['all', 'Все'], ...dirs.map((d) => [d.id, `${d.icon || ''} ${d.title}`])], 'all', draw),
    box,
  ];
}

// ======================= КЛАССЫ =======================
async function pageClasses() {
  const [classes, chats, best] = await Promise.all([
    load('classes', { order: '-rating_points' }), USER ? load('class_chats') : [], load('best_students', { order: 'sort' }),
  ]);
  const chatMap = Object.fromEntries(chats.map((c) => [c.class_id, c]));
  const max = Math.max(1, ...classes.map((c) => c.rating_points || 0));

  const rating = h('div', { class: 'card rating' }, classes.map((c, i) => {
    const bar = h('div', { class: 'bar' }, h('span'));
    bar.firstChild.style.width = `${Math.round((c.rating_points / max) * 100)}%`;
    return h('div', { class: 'rating-row' },
      h('span', { class: 'place' }, ['🥇', '🥈', '🥉'][i] || i + 1),
      h('strong', { class: 'rating-class' }, c.id), bar, h('span', { class: 'points' }, c.rating_points));
  }));

  const cards = [...classes].sort((a, b) => a.grade - b.grade || a.letter.localeCompare(b.letter, 'ru')).map((c) => {
    const place = classes.indexOf(c) + 1;
    const chat = chatMap[c.id];
    const classBest = best.filter((b) => b.class_id === c.id);
    return h('div', { class: 'card class-card', id: `class-${c.id}` },
      h('div', { class: 'class-head' }, h('span', { class: 'class-badge' }, c.id), h('span', { class: 'badge' }, `${place} место`)),
      h('p', { class: 'muted' }, 'Классный руководитель: ', h('b', {}, c.class_teacher || '—')),
      c.description && h('p', {}, c.description),
      classBest.length && h('div', { class: 'mini-best' }, h('span', { class: 'muted' }, '⭐ Лучшие: '), classBest.map((b) => b.full_name).join(', ')),
      h('div', { class: 'class-actions' },
        h('a', { class: 'btn btn-ghost btn-sm', href: `#/schedule?class=${encodeURIComponent(c.id)}` }, '🗓 Расписание'),
        chat ? h('a', { class: 'btn btn-primary btn-sm', href: chat.chat_url, target: '_blank', rel: 'noopener noreferrer' }, '💬 Чат класса')
          : h('span', { class: 'hint' }, USER ? '🔒 Чат виден только своему классу' : '🔒 Войдите, чтобы увидеть чат')));
  });

  return [
    pageHero('Классы и рейтинг', 'Место в рейтинге, классные руководители и ссылки на групповые чаты', '🏆'),
    h('div', { class: 'two-col' },
      h('section', {}, sectionHead('Рейтинг классов'), rating),
      h('section', {}, sectionHead('Доска почёта', 'Лучшие ученики школы и классов'),
        best.length ? h('div', { class: 'grid grid-2' }, best.map(bestCard)) : empty('Скоро здесь появятся лучшие ученики', '⭐'))),
    h('section', {}, sectionHead('Все классы'), h('div', { class: 'grid grid-3' }, cards)),
  ];
}

// ======================= НОВОСТИ =======================
async function pageNews() {
  const [news, gallery] = await Promise.all([load('news', { order: '-published_at' }), load('gallery', { order: '-created_at' })]);
  const list = h('div', { class: 'grid grid-3' });
  const draw = (cat) => {
    const f = cat === 'all' ? news : cat === 'video' ? news.filter((n) => youtubeEmbed(n.video_url)) : news.filter((n) => n.category === cat);
    mount(list, f.length ? f.map(newsCard) : [empty('В этой категории пока пусто', '📰')]);
  };
  draw('all');
  return [
    pageHero('Новости и события', 'Мероприятия, собрания, достижения, фото и видео', '📰'),
    chips([['all', 'Все'], ...Object.entries(NEWS_CATEGORIES), ['video', '▶ Видео']], 'all', draw),
    list,
    gallery.length && h('section', {}, sectionHead('Фотогалерея'),
      h('div', { class: 'gallery' }, gallery.map((g) => {
        const yt = youtubeEmbed(g.video_url);
        return h('button', {
          type: 'button', class: 'gallery-item',
          onclick: () => modal(g.title || 'Фото', yt
            ? h('div', { class: 'video' }, h('iframe', { src: yt, title: g.title || 'Видео', allow: 'encrypted-media; picture-in-picture', allowfullscreen: true }))
            : h('img', { src: g.image_url, alt: g.title || '', class: 'full-img' }), { wide: true }),
        }, g.image_url ? h('img', { src: g.image_url, alt: g.title || '', loading: 'lazy' }) : h('span', { class: 'gallery-play' }, '▶'),
        g.title && h('span', { class: 'gallery-cap' }, g.title));
      }))),
  ];
}

// ======================= ИДЕИ =======================
const IDEA_CATEGORIES = ['Учёба', 'Мероприятия', 'Здание и комфорт', 'Питание', 'Спорт', 'IT и сайт', 'Экология', 'Другое'];
const IDEA_STATUS = { new: ['Новая', 'gray'], review: ['На рассмотрении', 'blue'], accepted: ['Принята', 'green'], rejected: ['Отклонена', 'red'], done: ['Сделано!', 'green'] };
const statusBadge = (s) => h('span', { class: `badge badge-${(IDEA_STATUS[s] || IDEA_STATUS.new)[1]}` }, (IDEA_STATUS[s] || IDEA_STATUS.new)[0]);

async function pageIdeas() {
  const news = await load('news', { eq: { category: 'meeting' }, order: '-event_date' });
  const msg = h('div', { role: 'status' });
  const canGuest = !USER && CONFIG.WEB3FORMS_KEY;

  const form = h('form', {
    class: 'card form', onsubmit: async (e) => {
      e.preventDefault();
      const f = new FormData(form);
      if (f.get('website')) return; // ловушка для ботов
      const idea = {
        title: String(f.get('title')).trim().slice(0, 120), body: String(f.get('body')).trim().slice(0, 2000),
        category: f.get('category'), meeting: f.get('meeting') || '',
      };
      if (idea.title.length < 3 || idea.body.length < 10) { toast('Опишите идею подробнее', 'err'); return; }
      const btn = form.querySelector('button[type=submit]'); btn.disabled = true;
      try {
        if (USER) await db.insert('ideas', idea);
        const author = USER ? `${USER.last_name} ${USER.first_name} (${ROLE_NAMES[USER.role]}${USER.class_id ? ', ' + USER.class_id : ''})` : `${f.get('name')} (гость)`;
        const mailed = await sendEmail(`Новая идея: ${idea.title}`, {
          'Автор': author, 'Контакт': f.get('contact') || '', 'Категория': idea.category, 'Собрание': idea.meeting || '—', message: idea.body,
        }).catch(() => false);
        form.reset();
        mount(msg, h('div', { class: 'notice notice-ok' }, '✅ Спасибо! Идея отправлена', mailed ? ' администрации.' : '.'));
        if (USER) mount(mine, await myIdeas());
      } catch (ex) { console.error(ex); toast(ex.message?.includes('limit') ? 'Не больше 5 идей в день' : 'Не удалось отправить', 'err'); }
      btn.disabled = false;
    },
  },
  h('h2', {}, 'Предложить идею'),
  !USER && canGuest && h('div', { class: 'form-row-2' },
    h('label', { class: 'field' }, h('span', {}, 'Ваше имя'), h('input', { name: 'name', required: true, maxlength: 60 })),
    h('label', { class: 'field' }, h('span', {}, 'Как с вами связаться (необязательно)'), h('input', { name: 'contact', maxlength: 80 }))),
  h('label', { class: 'field' }, h('span', {}, 'Коротко: что предлагаете?'), h('input', { name: 'title', required: true, maxlength: 120, placeholder: 'Например: кулер с водой на 3 этаже' })),
  h('div', { class: 'form-row-2' },
    h('label', { class: 'field' }, h('span', {}, 'Категория'), h('select', { name: 'category' }, IDEA_CATEGORIES.map((c) => h('option', {}, c)))),
    h('label', { class: 'field' }, h('span', {}, 'К собранию'), h('select', { name: 'meeting' }, h('option', { value: '' }, 'Без собрания'),
      news.map((n) => h('option', { value: `${n.title} (${fmtDate(n.event_date)})` }, `${n.title} — ${fmtDate(n.event_date)}`))))),
  h('label', { class: 'field' }, h('span', {}, 'Подробно'), h('textarea', { name: 'body', required: true, rows: 5, maxlength: 2000, placeholder: 'Опишите проблему и как её решить' })),
  h('input', { name: 'website', class: 'hp', tabindex: -1, autocomplete: 'off', 'aria-hidden': 'true' }),
  h('button', { class: 'btn btn-primary', type: 'submit' }, 'Отправить идею'), msg);

  const mine = h('div');
  if (USER) mount(mine, await myIdeas());

  return [
    pageHero('Идеи для улучшения школы', 'Каждая идея приходит администрации. Лучшие обсуждаются на собраниях.', '💡'),
    h('div', { class: 'two-col' },
      USER || canGuest ? form : h('div', { class: 'card form' }, h('h2', {}, 'Предложить идею'),
        h('p', {}, 'Чтобы отправить идею, войдите в личный кабинет — так мы защищаемся от спама.'),
        h('a', { class: 'btn btn-primary', href: '#/login' }, 'Войти')),
      h('div', {},
        h('div', { class: 'card' }, h('h3', {}, 'Как это работает'),
          h('ol', { class: 'steps' }, h('li', {}, 'Вы отправляете идею'), h('li', {}, 'Администрация и учсовет её рассматривают'),
            h('li', {}, 'Статус меняется в вашем кабинете'), h('li', {}, 'Лучшие идеи обсуждают на собрании'))),
        USER && h('section', {}, sectionHead('Мои идеи'), mine))),
  ];
}
async function myIdeas() {
  const rows = await load('ideas', { eq: { author_id: USER.id }, order: '-created_at' });
  return rows.length ? h('div', { class: 'stack' }, rows.map(ideaItem)) : empty('Вы ещё не отправляли идей', '💡');
}
const ideaItem = (i) => h('div', { class: 'card idea' },
  h('div', { class: 'idea-head' }, h('strong', {}, i.title), statusBadge(i.status)),
  h('p', { class: 'muted small' }, [i.author_name, i.category, fmtDate(i.created_at)].filter(Boolean).join(' · ')),
  h('p', {}, i.body),
  i.admin_reply && h('p', { class: 'reply' }, '💬 Ответ: ', i.admin_reply));

// ======================= ВХОД =======================
async function pageLogin() {
  if (USER) { location.hash = '#/cabinet'; return []; }
  return h('div', { class: 'login-page' },
    h('div', { class: 'login-card glass' }, h('h1', {}, 'Вход в личный кабинет'),
      h('p', { class: 'muted' }, 'Введите фамилию, имя и личный код, который выдала администрация школы.'),
      loginForm()));
}

// ======================= ЛИЧНЫЙ КАБИНЕТ =======================
async function pageCabinet() {
  if (!USER) return pageLogin();
  const u = USER;
  const head = h('section', { class: 'card cab-head' },
    avatar(`${u.last_name} ${u.first_name}`, null, 'xl'),
    h('div', { class: 'cab-who' },
      h('span', { class: 'badge' }, ROLE_NAMES[u.role]),
      h('h1', {}, `${u.last_name} ${u.first_name}`),
      h('p', { class: 'muted' }, [u.position, u.class_id && `Класс ${u.class_id}`].filter(Boolean).join(' · '))),
    h('div', { class: 'cab-actions' },
      u.role === 'admin' && h('a', { class: 'btn btn-primary', href: '#/admin' }, '⚙ Админ-панель'),
      h('a', { class: 'btn btn-ghost', href: CONFIG.EMAKTAB_URL, target: '_blank', rel: 'noopener noreferrer' }, 'eMaktab ↗'),
      h('button', { class: 'btn btn-ghost', type: 'button', onclick: () => signOut() }, 'Выйти')));

  const T = {
    profile: { id: 'profile', label: 'Мои данные', render: async () => profileCard(u) },
    ideas: { id: 'ideas', label: 'Мои идеи', render: myIdeas },
    phones: { id: 'phones', label: 'Телефоны учителей', render: teacherPhones },
    directory: { id: 'dir', label: 'Справочник', render: directory },
    allIdeas: { id: 'allideas', label: 'Все идеи', render: allIdeas },
  };
  let list;
  if (u.role === 'student') {
    list = [
      { id: 'today', label: 'Обзор', render: () => studentOverview(u) },
      { id: 'sched', label: 'Расписание', render: () => scheduleView(u.class_id) },
      { id: 'journal', label: 'Уроки и посещаемость', render: () => journalView(u) },
      T.profile, T.ideas,
    ];
  } else if (u.role === 'parent') {
    const links = await load('family', { eq: { parent_id: u.id } });
    const kids = links.length ? await load('profiles', { inn: { id: links.map((l) => l.child_id) } }) : [];
    list = [
      ...kids.flatMap((k) => [
        { id: `k-${k.id}`, label: `👦 ${k.first_name}`, render: () => studentOverview(k, true) },
        { id: `kj-${k.id}`, label: `Уроки и пропуски: ${k.first_name}`, render: () => journalView(k) },
      ]),
      T.phones, T.profile, T.ideas,
    ];
    if (!kids.length) list.unshift({ id: 'nokids', label: 'Дети', render: async () => empty('Дети ещё не привязаны к вашему аккаунту. Обратитесь к администрации.', '👨‍👩‍👧') });
  } else if (u.role === 'teacher') {
    list = [
      { id: 'mark', label: 'Журнал урока', render: teacherJournal },
      u.class_id && { id: 'myclass', label: `Мой класс ${u.class_id}`, render: () => directory(u.class_id) },
      T.phones, T.profile, T.ideas,
    ].filter(Boolean);
  } else {
    list = [T.directory, T.allIdeas, T.phones, T.profile];
    if (u.role === 'admin') list.unshift({ id: 'stats', label: 'Обзор', render: adminStats });
  }
  return [head, tabs(list)];
}

function profileCard(p) {
  const row = (l, v) => v ? h('div', { class: 'kv' }, h('span', { class: 'muted' }, l), h('b', {}, v)) : null;
  return h('div', { class: 'card' },
    h('div', { class: 'kv-list' },
      row('Фамилия', p.last_name), row('Имя', p.first_name), row('Роль', ROLE_NAMES[p.role]), row('Класс', p.class_id),
      row('Должность', p.position), row('Телефон', p.phone), row('E-mail', p.email), row('Telegram', p.telegram),
      row('Логин eMaktab', p.emaktab_login), row('Дата рождения', fmtDate(p.birth_date)), row('Заметки', p.notes)),
    h('p', { class: 'hint' }, 'Нашли ошибку в данных? Сообщите классному руководителю или администрации — изменить данные может только администратор.'));
}

async function studentOverview(p, forParent = false) {
  const wd = new Date().getDay();
  const [cls, chats, today] = await Promise.all([
    p.class_id ? load('classes', { eq: { id: p.class_id } }) : [], p.class_id ? load('class_chats', { eq: { class_id: p.class_id } }) : [],
    p.class_id ? load('schedule', { eq: { class_id: p.class_id, weekday: wd || 1 }, order: 'lesson_no' }) : [],
  ]);
  const allClasses = await load('classes', { order: '-rating_points' });
  const c = cls[0];
  const place = c ? allClasses.findIndex((x) => x.id === c.id) + 1 : null;
  return h('div', { class: 'grid grid-2' },
    h('div', { class: 'card' },
      h('h3', {}, forParent ? `${p.first_name} ${p.last_name}` : 'Мой класс'),
      c ? [h('div', { class: 'class-head' }, h('span', { class: 'class-badge' }, c.id), place && h('span', { class: 'badge' }, `${place} место в рейтинге`)),
        h('p', { class: 'muted' }, 'Классный руководитель: ', h('b', {}, c.class_teacher || '—')),
        chats[0] ? h('a', { class: 'btn btn-primary', href: chats[0].chat_url, target: '_blank', rel: 'noopener noreferrer' }, '💬 Групповой чат класса')
          : h('p', { class: 'hint' }, 'Ссылка на чат класса ещё не добавлена.')]
        : h('p', { class: 'muted' }, 'Класс не указан')),
    h('div', { class: 'card' },
      h('h3', {}, wd === 0 ? 'Уроки в понедельник' : 'Уроки сегодня'),
      today.length ? h('ol', { class: 'lessons' }, today.map((l) => h('li', {}, h('span', { class: 'lesson-no' }, l.lesson_no),
        h('div', {}, h('strong', {}, l.subject), h('span', { class: 'muted' }, [l.teacher, l.room && `каб. ${l.room}`].filter(Boolean).join(' · '))),
        h('span', { class: 'lesson-time' }, l.time_from)))) : h('p', { class: 'muted' }, 'Уроков нет')),
    forParent && h('div', { class: 'card span-2' }, h('h3', {}, 'Расписание на неделю'), await scheduleView(p.class_id)));
}

const ATT = { absent: ['Не был', 'red'], late: ['Опоздал', 'orange'], excused: ['Уважительная', 'blue'] };
async function journalView(p) {
  if (!p.class_id) return empty('Класс не указан');
  const [lessons, att] = await Promise.all([
    load('lessons', { eq: { class_id: p.class_id }, order: ['-date', 'lesson_no'], limit: 120 }),
    load('attendance', { eq: { student_id: p.id } }),
  ]);
  if (!lessons.length) return empty('Учителя ещё не заполнили журнал', '📒');
  const amap = Object.fromEntries(att.map((a) => [a.lesson_id, a]));
  const missed = att.filter((a) => a.status === 'absent').length;
  const late = att.filter((a) => a.status === 'late').length;
  const byDate = {};
  lessons.forEach((l) => (byDate[l.date] ||= []).push(l));
  return h('div', {},
    h('div', { class: 'grid grid-3 stats-row' },
      h('div', { class: 'card stat-card' }, h('b', {}, lessons.length), h('span', {}, 'уроков в журнале')),
      h('div', { class: 'card stat-card' }, h('b', {}, missed), h('span', {}, 'пропусков')),
      h('div', { class: 'card stat-card' }, h('b', {}, late), h('span', {}, 'опозданий'))),
    Object.entries(byDate).map(([date, ls]) => h('div', { class: 'card journal-day' },
      h('h3', {}, fmtDate(date, { weekday: 'long', day: 'numeric', month: 'long' })),
      h('table', { class: 'table' },
        h('thead', {}, h('tr', {}, ['№', 'Урок', 'Тема', 'Домашнее задание', 'Посещение'].map((t) => h('th', {}, t)))),
        h('tbody', {}, ls.map((l) => {
          const a = amap[l.id];
          return h('tr', {}, h('td', {}, l.lesson_no), h('td', {}, h('b', {}, l.subject)), h('td', {}, l.topic || '—'), h('td', {}, l.homework || '—'),
            h('td', {}, a ? h('span', { class: `badge badge-${ATT[a.status]?.[1]}` }, ATT[a.status]?.[0], a.comment ? ` · ${a.comment}` : '') : h('span', { class: 'badge badge-green' }, 'Был')));
        }))))));
}

async function teacherPhones() {
  const [staff, contacts] = await Promise.all([load('staff', { eq: { category: 'teacher' }, order: 'sort' }), load('staff_contacts')]);
  const cmap = Object.fromEntries(contacts.map((c) => [c.staff_id, c]));
  return h('div', { class: 'card' }, h('table', { class: 'table' },
    h('thead', {}, h('tr', {}, ['Учитель', 'Предмет', 'Телефон', 'Связь'].map((t) => h('th', {}, t)))),
    h('tbody', {}, staff.map((s) => {
      const c = cmap[s.id] || {};
      return h('tr', {}, h('td', {}, h('b', {}, s.full_name)), h('td', {}, s.subject),
        h('td', {}, telUrl(c.phone) ? h('a', { href: telUrl(c.phone) }, c.phone) : '—'), h('td', {}, contactButtons({ telegram: c.telegram, email: c.email })));
    }))));
}

/** Справочник учеников и родителей с телефонами. Что видно — решает база (RLS). */
async function directory(onlyClass) {
  const [people, family, classes] = await Promise.all([load('profiles', { order: ['class_id', 'last_name'] }), load('family'), load('classes', { order: ['grade', 'letter'] })]);
  const byId = Object.fromEntries(people.map((p) => [p.id, p]));
  const parentsOf = (id) => family.filter((f) => f.child_id === id).map((f) => byId[f.parent_id]).filter(Boolean);
  const childrenOf = (id) => family.filter((f) => f.parent_id === id).map((f) => byId[f.child_id]).filter(Boolean);
  const state = { q: '', cls: onlyClass || '', role: onlyClass ? 'student' : '' };
  const body = h('tbody');
  const draw = () => {
    const q = state.q.toLowerCase();
    const rows = people.filter((p) => (!state.role || p.role === state.role)
      && (!state.cls || p.class_id === state.cls || (p.role === 'parent' && childrenOf(p.id).some((k) => k.class_id === state.cls)))
      && `${p.last_name} ${p.first_name} ${p.phone || ''}`.toLowerCase().includes(q));
    mount(body, rows.length ? rows.map((p) => {
      const rel = p.role === 'student' ? parentsOf(p.id) : p.role === 'parent' ? childrenOf(p.id) : [];
      return h('tr', {},
        h('td', {}, h('b', {}, `${p.last_name} ${p.first_name}`)), h('td', {}, ROLE_NAMES[p.role]), h('td', {}, p.class_id || (p.role === 'parent' ? childrenOf(p.id).map((k) => k.class_id).join(', ') : '')),
        h('td', {}, telUrl(p.phone) ? h('a', { href: telUrl(p.phone) }, p.phone) : '—'),
        h('td', {}, rel.map((r) => h('div', { class: 'small' }, `${r.last_name} ${r.first_name}`, r.phone ? ' · ' : '', telUrl(r.phone) && h('a', { href: telUrl(r.phone) }, r.phone)))),
        h('td', {}, contactButtons({ telegram: p.telegram, email: p.email })));
    }) : [h('tr', {}, h('td', { colspan: 6 }, 'Никого не найдено'))]);
  };
  draw();
  return h('div', { class: 'card' },
    h('div', { class: 'filters' },
      h('input', { class: 'search', type: 'search', placeholder: 'Поиск по фамилии, имени, телефону', oninput: (e) => { state.q = e.target.value; draw(); } }),
      !onlyClass && h('select', { onchange: (e) => { state.cls = e.target.value; draw(); } }, h('option', { value: '' }, 'Все классы'), classes.map((c) => h('option', { value: c.id }, c.id))),
      h('select', { onchange: (e) => { state.role = e.target.value; draw(); } },
        [['', 'Все роли'], ['student', 'Ученики'], ['parent', 'Родители'], ['teacher', 'Учителя'], ['coordinator', 'Координаторы'], ['advisor', 'Советники'], ['admin', 'Админы']]
          .map(([v, l]) => h('option', { value: v, selected: v === state.role }, l)))),
    h('div', { class: 'table-wrap' }, h('table', { class: 'table' },
      h('thead', {}, h('tr', {}, ['ФИО', 'Роль', 'Класс', 'Телефон', 'Родители / дети', 'Связь'].map((t) => h('th', {}, t)))), body)),
    h('p', { class: 'hint' }, '🔒 Личные данные. Не пересылайте и не публикуйте их.'));
}

async function allIdeas() {
  const rows = await load('ideas', { order: '-created_at' });
  return rows.length ? h('div', { class: 'stack' }, rows.map(ideaItem)) : empty('Идей пока нет', '💡');
}

async function adminStats() {
  const [people, ideas, news, classes] = await Promise.all([load('profiles'), load('ideas'), load('news'), load('classes')]);
  const count = (r) => people.filter((p) => p.role === r).length;
  return h('div', {},
    h('div', { class: 'grid grid-4 stats-row' },
      [['Учеников', count('student')], ['Родителей', count('parent')], ['Учителей', count('teacher')], ['Классов', classes.length],
        ['Новых идей', ideas.filter((i) => i.status === 'new').length], ['Новостей', news.length], ['Координаторов', count('coordinator')], ['Админов', count('admin')]]
        .map(([l, n]) => h('div', { class: 'card stat-card' }, h('b', {}, n), h('span', {}, l)))),
    h('a', { class: 'btn btn-primary', href: '#/admin' }, '⚙ Открыть админ-панель'));
}

// ----- Учитель: заполнить журнал урока и отметить отсутствующих -----
async function teacherJournal() {
  const classes = await load('classes', { order: ['grade', 'letter'] });
  const rosterBox = h('div');
  const today = new Date().toISOString().slice(0, 10);
  const form = h('form', { class: 'card form' },
    h('h3', {}, 'Записать урок'),
    h('div', { class: 'form-row-3' },
      h('label', { class: 'field' }, h('span', {}, 'Класс'), h('select', { name: 'class_id', required: true, onchange: (e) => drawRoster(e.target.value) },
        classes.map((c) => h('option', { value: c.id, selected: c.id === USER.class_id }, c.id)))),
      h('label', { class: 'field' }, h('span', {}, 'Дата'), h('input', { type: 'date', name: 'date', value: today, required: true })),
      h('label', { class: 'field' }, h('span', {}, '№ урока'), h('input', { type: 'number', name: 'lesson_no', min: 1, max: 10, value: 1, required: true }))),
    h('div', { class: 'form-row-2' },
      h('label', { class: 'field' }, h('span', {}, 'Предмет'), h('input', { name: 'subject', required: true, maxlength: 80 })),
      h('label', { class: 'field' }, h('span', {}, 'Тема урока'), h('input', { name: 'topic', maxlength: 200 }))),
    h('label', { class: 'field' }, h('span', {}, 'Домашнее задание'), h('input', { name: 'homework', maxlength: 300 })),
    h('h4', {}, 'Отметьте отсутствующих и опоздавших (остальные — присутствовали)'),
    rosterBox,
    h('button', { class: 'btn btn-primary', type: 'submit' }, 'Сохранить урок'));

  async function drawRoster(cid) {
    const roster = await getRoster(cid).catch(() => []);
    mount(rosterBox, roster.length ? h('div', { class: 'roster' }, roster.map((s) => h('div', { class: 'roster-row' },
      h('span', {}, `${s.last_name} ${s.first_name}`),
      h('select', { name: `att_${s.id}`, 'aria-label': 'Посещение' },
        h('option', { value: '' }, '✓ Был'), h('option', { value: 'absent' }, '✗ Не был'), h('option', { value: 'late' }, '⏰ Опоздал'), h('option', { value: 'excused' }, '📄 Уважительная'))))) : h('p', { class: 'muted' }, 'В классе нет учеников'));
  }
  drawRoster(USER.class_id || classes[0]?.id);

  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const f = new FormData(form);
    try {
      const lesson = await db.insert('lessons', {
        class_id: f.get('class_id'), date: f.get('date'), lesson_no: Number(f.get('lesson_no')),
        subject: f.get('subject'), topic: f.get('topic'), homework: f.get('homework'), teacher: `${USER.last_name} ${USER.first_name[0]}.`,
      });
      for (const [k, v] of f.entries()) {
        if (k.startsWith('att_') && v) {
          await db.insert('attendance', { student_id: k.slice(4), lesson_id: lesson.id, date: lesson.date, lesson_no: lesson.lesson_no, subject: lesson.subject, status: v, comment: '' });
        }
      }
      toast('Урок сохранён ✅');
      form.querySelector('[name=topic]').value = ''; form.querySelector('[name=homework]').value = '';
      drawRoster(f.get('class_id'));
    } catch (ex) { console.error(ex); toast(String(ex.message).includes('duplicate') ? 'Этот урок уже записан' : 'Не удалось сохранить', 'err'); }
  });
  return form;
}

// ======================= АДМИН-ПАНЕЛЬ =======================
const opt = (o) => Object.entries(o);
const classOpts = async () => (await load('classes', { order: ['grade', 'letter'] })).map((c) => [c.id, c.id]);
const ADMIN_TABLES = {
  news: { title: '📰 Новости и события', order: '-published_at', show: (r) => [r.title, NEWS_CATEGORIES[r.category], fmtDate(r.event_date || r.published_at)], fields: [
    ['title', 'Заголовок', 'text', { req: 1 }], ['category', 'Тип', 'select', { opts: opt(NEWS_CATEGORIES) }], ['event_date', 'Дата события (для мероприятий и собраний)', 'date'],
    ['body', 'Текст', 'textarea'], ['image_url', 'Фото', 'image'], ['video_url', 'Видео (ссылка YouTube)', 'url'], ['is_published', 'Опубликовано', 'bool', { def: true }]] },
  gallery: { title: '🖼 Фотогалерея', order: '-created_at', show: (r) => [r.title, r.video_url ? 'видео' : 'фото'], fields: [
    ['title', 'Подпись', 'text'], ['image_url', 'Фото', 'image'], ['video_url', 'Или видео (YouTube)', 'url']] },
  school_info: { title: '🏫 О школе и директор', pk: ['key'], order: 'key', show: (r) => [r.key, r.value], fields: [
    ['key', 'Ключ (director_name, director_message, director_photo, motto, address, phone, email, founded, students_count)', 'text', { req: 1 }], ['value', 'Значение', 'textarea']] },
  staff: { title: '👩‍🏫 Учителя и администрация', order: 'sort', show: (r) => [r.full_name, r.position, r.subject], fields: [
    ['full_name', 'ФИО', 'text', { req: 1 }], ['category', 'Раздел', 'select', { opts: [['teacher', 'Учитель'], ['director', 'Директор'], ['administration', 'Администрация'], ['advisor', 'Советник / психолог']] }],
    ['position', 'Должность', 'text'], ['subject', 'Предмет', 'text'], ['photo_url', 'Фото', 'image'], ['bio', 'О себе', 'textarea'], ['sort', 'Порядок', 'number', { def: 100 }]] },
  staff_contacts: { title: '☎ Телефоны учителей (скрыты от учеников)', pk: ['staff_id'], show: (r) => [r._label || r.staff_id, r.phone], fields: [
    ['staff_id', 'Учитель', 'select', { req: 1, opts: async () => (await load('staff', { order: 'sort' })).map((s) => [s.id, s.full_name]), num: 1 }],
    ['phone', 'Телефон', 'text'], ['email', 'E-mail', 'text'], ['telegram', 'Telegram (без @)', 'text']] },
  directions: { title: '🧭 Направления', order: 'sort', show: (r) => [`${r.icon || ''} ${r.title}`, r.id], fields: [
    ['id', 'Код (латиницей, напр. media)', 'text', { req: 1 }], ['title', 'Название', 'text', { req: 1 }], ['icon', 'Эмодзи', 'text'], ['description', 'Описание', 'textarea'], ['sort', 'Порядок', 'number', { def: 10 }]] },
  coordinators: { title: '🧑‍🤝‍🧑 Координаторы', order: 'sort', show: (r) => [r.full_name, r.role_title, r.direction_id], fields: [
    ['full_name', 'ФИО', 'text', { req: 1 }], ['direction_id', 'Направление', 'select', { opts: async () => (await load('directions', { order: 'sort' })).map((d) => [d.id, d.title]) }],
    ['role_title', 'Роль (напр. Координатор медиа)', 'text'], ['photo_url', 'Фото', 'image'], ['telegram', 'Telegram (без @)', 'text'], ['email', 'E-mail', 'text'], ['phone', 'Телефон', 'text'], ['sort', 'Порядок', 'number', { def: 10 }]] },
  classes: { title: '🏆 Классы и рейтинг', order: ['grade', 'letter'], show: (r) => [r.id, r.class_teacher, `${r.rating_points} б.`], fields: [
    ['id', 'Класс (напр. 8Г)', 'text', { req: 1 }], ['grade', 'Параллель', 'number', { req: 1 }], ['letter', 'Буква', 'text', { req: 1 }],
    ['class_teacher', 'Классный руководитель', 'text'], ['rating_points', 'Баллы рейтинга', 'number', { def: 0 }], ['description', 'Описание', 'textarea']] },
  class_chats: { title: '💬 Чаты классов (видны только классу)', pk: ['class_id'], show: (r) => [r.class_id, r.chat_url], fields: [
    ['class_id', 'Класс', 'select', { req: 1, opts: classOpts }], ['chat_url', 'Ссылка на чат', 'url', { req: 1 }], ['note', 'Примечание', 'text']] },
  schedule: { title: '🗓 Расписание', order: ['class_id', 'weekday', 'lesson_no'], show: (r) => [r.class_id, WEEKDAYS_SHORT[r.weekday], `${r.lesson_no} урок`, r.subject], fields: [
    ['class_id', 'Класс', 'select', { req: 1, opts: classOpts }], ['weekday', 'День (1=Пн … 6=Сб)', 'number', { req: 1 }], ['lesson_no', '№ урока', 'number', { req: 1 }],
    ['subject', 'Предмет', 'text', { req: 1 }], ['teacher', 'Учитель', 'text'], ['room', 'Кабинет', 'text'], ['time_from', 'Начало (08:00)', 'text'], ['time_to', 'Конец (08:45)', 'text']] },
  best_students: { title: '⭐ Доска почёта', order: 'sort', show: (r) => [r.full_name, r.class_id, r.scope === 'school' ? 'школа' : 'класс'], fields: [
    ['full_name', 'ФИО', 'text', { req: 1 }], ['class_id', 'Класс', 'select', { opts: classOpts }], ['scope', 'Уровень', 'select', { opts: [['class', 'Лучший в классе'], ['school', 'Лучший в школе']] }],
    ['achievement', 'Достижение', 'text'], ['photo_url', 'Фото', 'image'], ['sort', 'Порядок', 'number', { def: 10 }]] },
  facts: { title: '✨ Интересные факты', order: 'sort', show: (r) => [r.text], fields: [['text', 'Факт', 'textarea', { req: 1 }], ['sort', 'Порядок', 'number', { def: 10 }]] },
  family: { title: '👨‍👩‍👧 Родители и дети', pk: ['parent_id', 'child_id'], show: (r) => [r._label || `${r.parent_id} → ${r.child_id}`], fields: [
    ['parent_id', 'Родитель', 'select', { req: 1, opts: async () => (await load('profiles', { eq: { role: 'parent' }, order: 'last_name' })).map((p) => [p.id, `${p.last_name} ${p.first_name}`]) }],
    ['child_id', 'Ребёнок', 'select', { req: 1, opts: async () => (await load('profiles', { eq: { role: 'student' }, order: 'last_name' })).map((p) => [p.id, `${p.last_name} ${p.first_name} (${p.class_id || '—'})`]) }]] },
  ideas: { title: '💡 Идеи (модерация)', order: '-created_at', noAdd: 1, show: (r) => [r.title, r.author_name, IDEA_STATUS[r.status]?.[0]], fields: [
    ['title', 'Идея', 'text', { ro: 1 }], ['body', 'Текст', 'textarea', { ro: 1 }], ['author_name', 'Автор', 'text', { ro: 1 }],
    ['status', 'Статус', 'select', { opts: Object.entries(IDEA_STATUS).map(([k, v]) => [k, v[0]]) }], ['admin_reply', 'Ответ автору', 'textarea']] },
};

async function pageAdmin() {
  if (!USER || USER.role !== 'admin') return [pageHero('Админ-панель', 'Доступ только для администраторов', '⛔'), h('a', { class: 'btn btn-primary', href: '#/login' }, 'Войти')];
  const content = h('div', { class: 'admin-content' });
  const side = h('nav', { class: 'admin-side card' });
  const items = [['accounts', '🔑 Аккаунты и коды'], ...Object.entries(ADMIN_TABLES).map(([k, t]) => [k, t.title])];
  const open = async (key) => {
    side.querySelectorAll('button').forEach((b) => b.classList.toggle('active', b.dataset.k === key));
    mount(content, skeleton(2));
    try { mount(content, key === 'accounts' ? await adminAccounts() : await adminTable(key)); } catch (e) { console.error(e); mount(content, empty('Ошибка загрузки', '⚠')); }
  };
  items.forEach(([k, l]) => side.append(h('button', { type: 'button', dataset: { k }, onclick: () => open(k) }, l)));
  open('accounts');
  return [pageHero('Админ-панель', 'Управление сайтом: аккаунты, новости, расписание, координаторы', '⚙'), h('div', { class: 'admin' }, side, content)];
}

// ----- Универсальный редактор таблиц -----
async function adminTable(key) {
  const cfg = ADMIN_TABLES[key];
  const pk = cfg.pk || ['id'];
  let rows = await load(key, { order: cfg.order });
  if (key === 'staff_contacts') {
    const staff = await load('staff'); const m = Object.fromEntries(staff.map((s) => [s.id, s.full_name]));
    rows.forEach((r) => { r._label = m[r.staff_id]; });
  }
  if (key === 'family') {
    const ppl = await load('profiles'); const m = Object.fromEntries(ppl.map((p) => [p.id, `${p.last_name} ${p.first_name}`]));
    rows.forEach((r) => { r._label = `${m[r.parent_id] || '?'} → ${m[r.child_id] || '?'}`; });
  }
  const box = h('div', { class: 'card' });
  const search = h('input', { class: 'search', type: 'search', placeholder: 'Поиск', oninput: () => drawRows() });
  const list = h('div', { class: 'admin-rows' });
  const drawRows = () => {
    const q = search.value.toLowerCase();
    const f = rows.filter((r) => cfg.show(r).join(' ').toLowerCase().includes(q));
    mount(list, f.length ? f.map((r) => h('div', { class: 'admin-row' },
      h('div', { class: 'admin-row-main' }, cfg.show(r).filter((x) => x != null && x !== '').map((x, i) => h(i ? 'span' : 'b', { class: i ? 'muted' : '' }, String(x).slice(0, 90)))),
      h('div', { class: 'admin-row-actions' },
        h('button', { class: 'btn btn-ghost btn-sm', type: 'button', onclick: () => editRow(key, r, reload) }, 'Изменить'),
        h('button', {
          class: 'btn btn-danger btn-sm', type: 'button', onclick: async () => {
            if (!confirm('Удалить запись? Это нельзя отменить.')) return;
            try { await db.remove(key, Object.fromEntries(pk.map((k) => [k, r[k]]))); toast('Удалено'); reload(); } catch (e) { toast(e.message, 'err'); }
          },
        }, 'Удалить')))) : [empty('Записей нет', '🗂')]);
  };
  const reload = async () => mount(content(), await adminTable(key));
  const content = () => box.parentElement;
  drawRows();
  mount(box,
    h('div', { class: 'admin-toolbar' }, h('h2', {}, cfg.title), h('span', { class: 'muted' }, `${rows.length} записей`)),
    h('div', { class: 'filters' }, search,
      !cfg.noAdd && h('button', { class: 'btn btn-primary', type: 'button', onclick: () => editRow(key, null, reload) }, '+ Добавить'),
      !cfg.noAdd && h('button', { class: 'btn btn-ghost', type: 'button', onclick: () => bulkImport(key, reload) }, '📋 Вставить из Excel')),
    list);
  return box;
}

async function fieldInput([k, label, type, o = {}], value) {
  const v = value ?? o.def ?? '';
  const common = { name: k, required: !!o.req, disabled: !!o.ro };
  let input;
  if (type === 'textarea') input = h('textarea', { ...common, rows: 4 }, v);
  else if (type === 'select') {
    const opts = typeof o.opts === 'function' ? await o.opts() : o.opts;
    input = h('select', common, !o.req && h('option', { value: '' }, '—'), opts.map(([val, l]) => h('option', { value: val, selected: String(val) === String(v) }, l)));
  } else if (type === 'bool') input = h('input', { ...common, type: 'checkbox', checked: v === true || v === 'true', required: false });
  else if (type === 'image') {
    const url = h('input', { ...common, type: 'url', value: v, placeholder: 'https://… или загрузите файл' });
    const prev = h('div', { class: 'img-prev' }, v && h('img', { src: v, alt: '' }));
    const file = h('input', {
      type: 'file', accept: 'image/png,image/jpeg,image/webp', onchange: async (e) => {
        const f = e.target.files[0]; if (!f) return;
        if (f.size > 5 * 1024 * 1024) { toast('Файл больше 5 МБ', 'err'); return; }
        try { url.value = await uploadImage(f); mount(prev, h('img', { src: url.value, alt: '' })); toast('Фото загружено'); } catch (ex) { toast(`Ошибка загрузки: ${ex.message}`, 'err'); }
      },
    });
    return h('div', { class: 'field' }, h('span', {}, label), url, file, prev);
  } else input = h('input', { ...common, type: type === 'number' ? 'number' : type === 'date' ? 'date' : type === 'url' ? 'url' : 'text', value: v ?? '' });
  return type === 'bool' ? h('label', { class: 'field field-check' }, input, h('span', {}, label)) : h('label', { class: 'field' }, h('span', {}, label), input);
}

function readForm(form, fields) {
  const out = {};
  for (const [k, , type, o = {}] of fields) {
    if (o.ro) continue;
    const el = form.elements[k];
    if (type === 'bool') out[k] = el.checked;
    else if (type === 'number' || o.num) out[k] = el.value === '' ? null : Number(el.value);
    else out[k] = el.value.trim() === '' ? null : el.value.trim();
  }
  return out;
}

async function editRow(key, row, done) {
  const cfg = ADMIN_TABLES[key]; const pk = cfg.pk || ['id'];
  const form = h('form', { class: 'form' }, await Promise.all(cfg.fields.map((f) => fieldInput(f, row?.[f[0]]))),
    h('button', { class: 'btn btn-primary', type: 'submit' }, row ? 'Сохранить' : 'Добавить'));
  const dlg = modal(row ? 'Изменить' : 'Добавить', form, { wide: true });
  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const data = readForm(form, cfg.fields);
    try {
      if (row) await db.update(key, Object.fromEntries(pk.map((k) => [k, row[k]])), data);
      else await db.insert(key, data);
      toast('Сохранено ✅'); dlg.close(); done();
    } catch (ex) { console.error(ex); toast(`Ошибка: ${ex.message}`, 'err'); }
  });
}

/** Вставка многих строк сразу: скопируйте строки из Excel/Google Таблиц (колонки в порядке полей) */
function bulkImport(key, done) {
  const cfg = ADMIN_TABLES[key];
  const fields = cfg.fields.filter((f) => !f[3]?.ro);
  const ta = h('textarea', { rows: 10, placeholder: fields.map((f) => f[0]).join('\t') });
  const form = h('form', { class: 'form' },
    h('p', {}, 'Скопируйте строки из Excel или Google Таблиц и вставьте сюда. Порядок колонок:'),
    h('ol', { class: 'small' }, fields.map((f) => h('li', {}, f[1]))),
    ta, h('button', { class: 'btn btn-primary', type: 'submit' }, 'Импортировать'));
  const dlg = modal('Вставить из Excel', form, { wide: true });
  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const lines = ta.value.split(/\r?\n/).filter((l) => l.trim());
    let ok = 0;
    for (const line of lines) {
      const cells = line.split(line.includes('\t') ? '\t' : ';');
      const row = {};
      fields.forEach(([k, , type, o = {}], i) => {
        const v = (cells[i] ?? '').trim();
        row[k] = type === 'bool' ? !/^(0|нет|false)$/i.test(v) : (type === 'number' || o.num) ? (v === '' ? null : Number(v)) : (v || null);
      });
      try { await db.insert(key, row); ok++; } catch (ex) { console.error(ex); }
    }
    toast(`Добавлено строк: ${ok} из ${lines.length}`, ok === lines.length ? 'ok' : 'err');
    dlg.close(); done();
  });
}

async function uploadImage(file) {
  if (!/^image\/(png|jpeg|webp)$/.test(file.type)) throw new Error('Только PNG, JPG или WEBP');
  if (DEMO_MODE) return new Promise((res) => { const r = new FileReader(); r.onload = () => res(r.result); r.readAsDataURL(file); });
  const c = await sb();
  const ext = file.type.split('/')[1].replace('jpeg', 'jpg');
  const path = `${new Date().toISOString().slice(0, 7)}/${crypto.randomUUID()}.${ext}`;
  const { error } = await c.storage.from('media').upload(path, file, { contentType: file.type, upsert: false });
  if (error) throw error;
  return c.storage.from('media').getPublicUrl(path).data.publicUrl;
}

// ----- Аккаунты: создание, новый код, редактирование -----
const PROFILE_FIELDS = [
  ['last_name', 'Фамилия', 'text', { req: 1 }], ['first_name', 'Имя', 'text', { req: 1 }],
  ['role', 'Роль', 'select', { req: 1, opts: opt(ROLE_NAMES) }], ['class_id', 'Класс (для ученика / классного руководителя)', 'select', { opts: classOpts }],
  ['position', 'Должность', 'text'], ['phone', 'Телефон', 'text'], ['email', 'E-mail', 'text'], ['telegram', 'Telegram', 'text'],
  ['emaktab_login', 'Логин eMaktab (для справки)', 'text'], ['birth_date', 'Дата рождения', 'date'], ['notes', 'Заметки', 'textarea'],
];

function showCode(p, code) {
  const text = `${CONFIG.SCHOOL_NAME}\nВход: сайт школы → «Войти»\nФамилия: ${p.last_name}\nИмя: ${p.first_name}\nЛичный код: ${code}`;
  modal('Личный код создан', h('div', { class: 'code-box' },
    h('p', {}, 'Передайте этот код лично человеку. ', h('b', {}, 'Код показывается только один раз'), ' — в базе он не хранится.'),
    h('div', { class: 'big-code' }, code),
    h('pre', { class: 'small' }, text),
    h('button', {
      class: 'btn btn-primary', type: 'button',
      onclick: async () => { try { await navigator.clipboard.writeText(text); toast('Скопировано'); } catch { toast('Скопируйте вручную', 'err'); } },
    }, '📋 Копировать')));
}

async function adminAccounts() {
  const box = h('div');
  const draw = async () => {
    const people = await load('profiles', { order: ['role', 'last_name'] });
    const list = h('div', { class: 'admin-rows' });
    const search = h('input', { class: 'search', type: 'search', placeholder: 'Поиск по фамилии, имени, классу' });
    const drawRows = () => {
      const q = search.value.toLowerCase();
      mount(list, people.filter((p) => `${p.last_name} ${p.first_name} ${p.class_id || ''} ${ROLE_NAMES[p.role]}`.toLowerCase().includes(q)).map((p) => h('div', { class: 'admin-row' },
        h('div', { class: 'admin-row-main' }, h('b', {}, `${p.last_name} ${p.first_name}`), h('span', { class: 'muted' }, ROLE_NAMES[p.role]), p.class_id && h('span', { class: 'badge' }, p.class_id)),
        h('div', { class: 'admin-row-actions' },
          h('button', { class: 'btn btn-ghost btn-sm', type: 'button', onclick: () => editProfile(p) }, 'Изменить'),
          h('button', {
            class: 'btn btn-ghost btn-sm', type: 'button', onclick: async () => {
              if (!confirm(`Выдать новый код для ${p.last_name} ${p.first_name}? Старый перестанет работать.`)) return;
              try { const { code } = await adminAccount('reset', { profile_id: p.id }); showCode(p, code); } catch (e) { toast(e.message, 'err'); }
            },
          }, '🔑 Новый код'),
          p.id !== USER.id && h('button', {
            class: 'btn btn-danger btn-sm', type: 'button', onclick: async () => {
              if (!confirm(`Удалить аккаунт ${p.last_name} ${p.first_name}?`)) return;
              try { if (DEMO_MODE) await db.remove('profiles', { id: p.id }); else await adminAccount('delete', { profile_id: p.id }); toast('Удалено'); draw(); } catch (e) { toast(e.message, 'err'); }
            },
          }, 'Удалить')))));
    };
    search.addEventListener('input', drawRows);
    drawRows();
    mount(box, h('div', { class: 'card' },
      h('div', { class: 'admin-toolbar' }, h('h2', {}, '🔑 Аккаунты и личные коды'), h('span', { class: 'muted' }, `${people.length} аккаунтов`)),
      h('p', { class: 'hint' }, 'Создайте аккаунт — сайт сгенерирует личный код. Человек входит по фамилии, имени и этому коду. Родителей привяжите к детям в разделе «Родители и дети».'),
      h('div', { class: 'filters' }, search, h('button', { class: 'btn btn-primary', type: 'button', onclick: createProfile }, '+ Новый аккаунт')),
      list));
  };
  async function createProfile() {
    const form = h('form', { class: 'form' }, await Promise.all(PROFILE_FIELDS.map((f) => fieldInput(f))), h('button', { class: 'btn btn-primary', type: 'submit' }, 'Создать и получить код'));
    const dlg = modal('Новый аккаунт', form, { wide: true });
    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      const data = readForm(form, PROFILE_FIELDS);
      try { const { code } = await adminAccount('create', data); dlg.close(); showCode(data, code); draw(); } catch (ex) { toast(`Ошибка: ${ex.message}`, 'err'); }
    });
  }
  async function editProfile(p) {
    const form = h('form', { class: 'form' }, await Promise.all(PROFILE_FIELDS.map((f) => fieldInput(f, p[f[0]]))), h('button', { class: 'btn btn-primary', type: 'submit' }, 'Сохранить'));
    const dlg = modal('Изменить аккаунт', form, { wide: true });
    form.addEventListener('submit', async (e) => {
      e.preventDefault();
      try { await db.update('profiles', { id: p.id }, readForm(form, PROFILE_FIELDS)); toast('Сохранено ✅'); dlg.close(); draw(); } catch (ex) { toast(`Ошибка: ${ex.message}`, 'err'); }
    });
  }
  await draw();
  return box;
}

// ======================= ПЕРВЫЙ АДМИНИСТРАТОР (один раз при установке) =======================
async function pageSetup() {
  const out = h('div');
  const form = h('form', {
    class: 'card form', onsubmit: async (e) => {
      e.preventDefault();
      const last = form.last.value.trim().replace(/'/g, "''"); const first = form.first.value.trim().replace(/'/g, "''");
      const code = generateCode(); const email = await codeToEmail(code);
      const sql = `insert into profiles (user_id, first_name, last_name, role)\nselect id, '${first}', '${last}', 'admin' from auth.users where email = '${email}';`;
      const copyRow = (label, val) => h('div', { class: 'field' }, h('span', {}, label),
        h('div', { class: 'filters' }, h('input', { value: val, readonly: true }),
          h('button', { class: 'btn btn-ghost btn-sm', type: 'button', onclick: async () => { try { await navigator.clipboard.writeText(val); toast('Скопировано'); } catch { toast('Скопируйте вручную', 'err'); } } }, '📋')));
      mount(out, h('div', { class: 'card form' },
        h('h3', {}, 'Шаг 1. Supabase → Authentication → Users → Add user → Create new user'),
        copyRow('Email address', email), copyRow('Password', code),
        h('p', { class: 'hint' }, 'Поставьте галочку «Auto Confirm User» и нажмите Create user.'),
        h('h3', {}, 'Шаг 2. Supabase → SQL Editor → вставьте и нажмите Run'),
        h('pre', {}, sql),
        h('button', { class: 'btn btn-ghost btn-sm', type: 'button', onclick: async () => { try { await navigator.clipboard.writeText(sql); toast('Скопировано'); } catch { toast('Скопируйте вручную', 'err'); } } }, '📋 Копировать SQL'),
        h('h3', {}, 'Шаг 3. Войдите на сайте'),
        h('p', {}, 'Фамилия, имя и личный код: ', h('b', { class: 'code-input' }, code), '. Сохраните код в надёжном месте!')));
    },
  },
  h('p', {}, 'Эта страница помогает создать самого первого администратора. Всех остальных вы создадите в админ-панели.'),
  h('div', { class: 'form-row-2' },
    h('label', { class: 'field' }, h('span', {}, 'Ваша фамилия'), h('input', { name: 'last', required: true })),
    h('label', { class: 'field' }, h('span', {}, 'Ваше имя'), h('input', { name: 'first', required: true }))),
  h('button', { class: 'btn btn-primary', type: 'submit' }, 'Сгенерировать данные'));
  return [pageHero('Первый администратор', 'Нужно сделать один раз после подключения базы', '🛠'), h('div', { class: 'two-col' }, form, out)];
}

// ======================= 404 =======================
async function pageNotFound() {
  return h('div', { class: 'empty big' }, h('div', { class: 'empty-icon' }, '🧭'), h('h1', {}, 'Страница не найдена'), h('a', { class: 'btn btn-primary', href: '#/' }, 'На главную'));
}

// ---------------- Старт ----------------
(async () => {
  ({ user: USER } = await boot());
  window.addEventListener('hashchange', router);
  router();
})();


@media print { .site-header, .site-footer, .demo-banner { display: none; } }
