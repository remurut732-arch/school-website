<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Школьный портал — Наша Школа</title>
  <link rel="stylesheet" href="styles.css" />
</head>
<body>
  <header class="topbar">
    <div class="container topbar-inner">
      <div class="brand">
        <span class="brand-badge">ШК</span>
        <div>
          <div class="brand-title">Школьный портал</div>
          <div class="brand-sub">Расписание • Жизнь школы • Кабинеты</div>
        </div>
      </div>

      <nav class="nav" id="nav">
        <button class="nav-btn active" data-tab="home">Главная</button>
        <button class="nav-btn" data-tab="schedule">Расписание</button>
        <button class="nav-btn" data-tab="honor">Лучшие ученики</button>
        <button class="nav-btn" data-tab="coordinators">Координаторы</button>
        <button class="nav-btn" data-tab="classes">Классы и чаты</button>
        <button class="nav-btn" data-tab="ideas">Идеи школе</button>
      </nav>

      <button class="btn btn-primary" id="openLoginBtn">Войти в кабинет</button>
    </div>
  </header>

  <main class="container main-content">
    <!-- ГЛАВНАЯ -->
    <section id="tab-home" class="tab-panel active">
      <div class="hero">
        <div>
          <span class="pill">Обновления и жизнь школы</span>
          <h1>Всё о нашей школе — в одном месте</h1>
          <p>Новости, мероприятия, фото и видео, интересные факты, расписание классов и личные кабинеты учеников, родителей, учителей и координаторов.</p>
          <div class="hero-actions">
            <button class="btn btn-primary" onclick="switchTab('schedule')">Смотреть расписание</button>
            <button class="btn btn-ghost" onclick="switchTab('ideas')">Предложить идею</button>
          </div>
        </div>
        <div class="card highlight-card">
          <h3>Администрация школы</h3>
          <p><strong>Директор:</strong> [ФИО директора — заполним]</p>
          <p><strong>Советник директора:</strong> [ФИО советника — заполним]</p>
          <p><strong>Учсовет / Координаторы:</strong> IT, Лидер будущего, Образование, Экология, Медиа, Культура</p>
        </div>
      </div>

      <h2 class="section-title">Новости, фото и видео</h2>
      <div class="grid-3" id="newsList"></div>

      <h2 class="section-title">Интересные факты о нашей школе</h2>
      <div class="grid-3" id="factsList"></div>
    </section>

    <!-- РАСПИСАНИЕ И УЧИТЕЛЯ -->
    <section id="tab-schedule" class="tab-panel">
      <div class="section-head">
        <h2>Расписание классов</h2>
        <select id="classSelect" class="input select-sm"></select>
      </div>
      <div class="card" id="scheduleBox"></div>

      <h2 class="section-title">Учителя школы</h2>
      <p class="muted" id="teacherPhoneNotice">Номера телефонов учителей скрыты для учеников и видны родителям, координаторам и администрации после входа.</p>
      <div class="grid-3" id="teachersList"></div>
    </section>

    <!-- ДОСКА ЛУЧШИХ -->
    <section id="tab-honor" class="tab-panel">
      <h2>Доска лучших учеников</h2>
      <p class="muted">Отличники, победители олимпиад и активисты классов и школы.</p>
      <div class="grid-3" id="honorList"></div>
    </section>

    <!-- КООРДИНАТОРЫ -->
    <section id="tab-coordinators" class="tab-panel">
      <h2>Учсовет и координаторы направлений</h2>
      <p class="muted">IT, Лидер будущего, Образование, Экология, Медиа, Культура и другие направления.</p>
      <div class="grid-3" id="coordinatorsList"></div>
    </section>

    <!-- КЛАССЫ, ЧАТЫ И РЕЙТИНГ -->
    <section id="tab-classes" class="tab-panel">
      <h2>Классы, групповые чаты и рейтинг</h2>
      <div class="grid-3" id="classesList"></div>
    </section>

    <!-- ИДЕИ ДЛЯ ШКОЛЫ -->
    <section id="tab-ideas" class="tab-panel">
      <h2>Предложить идею для школы или собрания</h2>
      <div class="card">
        <form id="ideaForm" class="form-grid">
          <input type="text" id="ideaAuthor" class="input" placeholder="Ваше имя, фамилия и класс / роль" required />
          <input type="text" id="ideaTopic" class="input" placeholder="Тема (например: собрание, спорт, экология, расписание)" required />
          <textarea id="ideaText" class="input textarea" placeholder="Опишите вашу идею или совет..." required></textarea>
          <button type="submit" class="btn btn-primary">Отправить идею</button>
        </form>
        <p class="muted small-note">Для реальной отправки на почту подключается форма/сервер (например, Formspree или собственный бэкенд), чтобы не светить личные данные в коде.</p>
      </div>
      <div class="grid-2" id="ideasList" style="margin-top: 16px;"></div>
    </section>

    <!-- ЛИЧНЫЙ КАБИНЕТ -->
    <section id="tab-cabinet" class="tab-panel">
      <div id="cabinetContent"></div>
    </section>
  </main>

  <!-- МОДАЛЬНОЕ ОКНО ВХОДА -->
  <div class="modal" id="loginModal" aria-hidden="true">
    <div class="modal-card">
      <div class="modal-head">
        <h3>Вход в личный кабинет</h3>
        <button class="icon-btn" id="closeLoginBtn">✕</button>
      </div>
      <p class="muted">Введите имя, фамилию и код/номер из базы администрации (или логин eMaktab в будущей интеграции).</p>
      <form id="loginForm" class="form-grid">
        <select id="loginRole" class="input">
          <option value="student">Ученик</option>
          <option value="parent">Родитель</option>
          <option value="teacher">Учитель</option>
          <option value="coordinator">Координатор / Учсовет / Советник</option>
          <option value="admin">Администрация / Админ сайта</option>
        </select>
        <input type="text" id="loginName" class="input" placeholder="Имя и Фамилия (например: Алишер Каримов)" required />
        <input type="text" id="loginCode" class="input" placeholder="Номер / ID из администрации (например: ST-101)" required />
        <button type="submit" class="btn btn-primary">Войти</button>
      </form>
      <div class="demo-hint">
        <strong>Демо-доступ для проверки:</strong><br/>
        Ученик: <code>Алишер Каримов</code> / <code>ST-101</code><br/>
        Родитель: <code>Мадина Каримова</code> / <code>PR-101</code><br/>
        Координатор: <code>Дилноза Рахимова</code> / <code>CD-IT</code><br/>
        Админ: <code>Администратор</code> / <code>ADM-01</code>
      </div>
    </div>
  </div>

  <script src="app.js"></script>
</body>
</html>:root {
  --bg: #f4f7fb;
  --surface: #ffffff;
  --text: #0f172a;
  --muted: #64748b;
  --primary: #2563eb;
  --primary-hover: #1d4ed8;
  --border: #e2e8f0;
  --radius: 16px;
  --shadow: 0 10px 30px rgba(15, 23, 42, 0.06);
}

* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Inter, system-ui, -apple-system, Arial, sans-serif;
  background: var(--bg);
  color: var(--text);
  line-height: 1.5;
}

.container {
  max-width: 1160px;
  margin: 0 auto;
  padding: 0 20px;
}

.topbar {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--border);
}

.topbar-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 20px;
  flex-wrap: wrap;
}

.brand { display: flex; align-items: center; gap: 10px; }
.brand-badge {
  width: 40px; height: 40px; border-radius: 12px;
  background: linear-gradient(135deg, #2563eb, #06b6d4);
  color: #fff; font-weight: 700; display: grid; place-items: center;
}
.brand-title { font-weight: 700; font-size: 1rem; }
.brand-sub { font-size: 0.78rem; color: var(--muted); }

.nav { display: flex; gap: 6px; flex-wrap: wrap; }
.nav-btn {
  border: none; background: transparent; padding: 8px 12px;
  border-radius: 10px; cursor: pointer; font-weight: 500; color: var(--muted);
}
.nav-btn:hover { background: #eef2ff; color: var(--text); }
.nav-btn.active { background: var(--primary); color: #fff; }

.btn {
  border: none; border-radius: 12px; padding: 10px 16px;
  font-weight: 600; cursor: pointer; transition: 0.2s;
}
.btn-primary { background: var(--primary); color: #fff; }
.btn-primary:hover { background: var(--primary-hover); }
.btn-ghost { background: #e2e8f0; color: var(--text); }

.main-content { padding: 28px 20px 60px; }
.tab-panel { display: none; }
.tab-panel.active { display: block; }

.hero {
  display: grid; grid-template-columns: 1.5fr 1fr; gap: 20px;
  background: linear-gradient(135deg, #eff6ff, #ecfeff);
  border: 1px solid #dbeafe; border-radius: 24px; padding: 28px;
}
.hero h1 { margin: 10px 0; font-size: clamp(1.6rem, 3vw, 2.4rem); }
.hero-actions { display: flex; gap: 12px; margin-top: 18px; flex-wrap: wrap; }

.pill {
  display: inline-block; background: #dbeafe; color: #1d4ed8;
  padding: 4px 12px; border-radius: 999px; font-size: 0.8rem; font-weight: 600;
}

.section-title { margin: 28px 0 14px; font-size: 1.3rem; }
.section-head { display: flex; justify-content: space-between; align-items: center; gap: 12px; flex-wrap: wrap; }

.grid-3 { display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 16px; }
.grid-2 { display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 16px; }

.card {
  background: var(--surface); border: 1px solid var(--border);
  border-radius: var(--radius); padding: 18px; box-shadow: var(--shadow);
}

.media-box {
  height: 150px; border-radius: 12px; background: #e2e8f0;
  display: grid; place-items: center; color: var(--muted); font-weight: 600;
  margin-bottom: 12px; overflow: hidden;
}
.media-box img, .media-box video { width: 100%; height: 100%; object-fit: cover; }

.muted { color: var(--muted); }
.small-note { font-size: 0.82rem; margin-top: 10px; }

.input {
  width: 100%; padding: 10px 12px; border-radius: 10px;
  border: 1px solid var(--border); font-family: inherit; font-size: 0.95rem;
}
.select-sm { width: auto; min-width: 160px; }
.textarea { min-height: 96px; resize: vertical; }
.form-grid { display: grid; gap: 12px; }

table { width: 100%; border-collapse: collapse; margin-top: 10px; }
th, td { padding: 10px; border-bottom: 1px solid var(--border); text-align: left; }

.modal {
  position: fixed; inset: 0; background: rgba(15, 23, 42, 0.5);
  display: none; place-items: center; padding: 16px; z-index: 50;
}
.modal.open { display: grid; }
.modal-card {
  width: 100%; max-width: 440px; background: var(--surface);
  border-radius: 20px; padding: 22px; box-shadow: var(--shadow);
}
.modal-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; }
.icon-btn { border: none; background: #f1f5f9; border-radius: 8px; padding: 6px 10px; cursor: pointer; }
.demo-hint {
  margin-top: 14px; padding: 10px; border-radius: 10px;
  background: #f8fafc; border: 1px dashed #cbd5e1; font-size: 0.82rem;
}

@media (max-width: 820px) {
  .hero { grid-template-columns: 1fr; }
}// Временные данные для старта — позже заменим на данные вашей школы
const state = {
  currentUser: null,
  news: [
    { title: "Осенний школьный фестиваль", tag: "Мероприятие", desc: "Выступления классов, ярмарка и награждение победителей.", mediaLabel: "Фото / Видео мероприятия" },
    { title: "Открытие IT-клуба", tag: "Новости", desc: "Запускаем проектные команды для школьников.", mediaLabel: "Фото с открытия" },
    { title: "Эко-акция во дворе школы", tag: "Экология", desc: "Посадили деревья и организовали раздельный сбор.", mediaLabel: "Видеоотчёт" }
  ],
  facts: [
    "Наша школа проводит ежегодный турнир по робототехнике и олимпиады.",
    "У каждого класса есть свой координатор и страница в рейтинге активности.",
    "Лучшие идеи с собраний попадают в план работы учсовета."
  ],
  schedules: {
    "8 «Г»": [
      { day: "Понедельник", lessons: "Математика, Русский язык, История, Информатика, Физкультура" },
      { day: "Вторник", lessons: "Алгебра, Английский, Физика, Биология, Литература" }
    ],
    "9 «А»": [
      { day: "Понедельник", lessons: "Геометрия, Химия, Английский, История, Физкультура" },
      { day: "Вторник", lessons: "Алгебра, Информатика, Физика, География, Русский язык" }
    ]
  },
  teachers: [
    { name: "Елена Викторовна Соколова", subject: "Математика", phone: "+998 90 123-45-67" },
    { name: "Рустам Бахтиёрович Алимов", subject: "Информатика", phone: "+998 90 234-56-78" },
    { name: "Малика Каримовна Турсунова", subject: "Английский язык", phone: "+998 90 345-67-89" }
  ],
  honorStudents: [
    { name: "Алишер Каримов", cls: "8 «Г»", achievement: "1 место в олимпиаде по информатике" },
    { name: "Зарина Усманова", cls: "9 «А»", achievement: "Отличница, победитель конкурса эссе" },
    { name: "Тимур Абдуллаев", cls: "8 «Г»", achievement: "Лидер школьного эко-проекта" }
  ],
  coordinators: [
    { role: "Координатор IT", name: "Дилноза Рахимова", tg: "@dilnoza_it", email: "it@school.uz", photo: "Фото координатора" },
    { role: "Лидер будущего", name: "Сардор Назаров", tg: "@sardor_leader", email: "leader@school.uz", photo: "Фото координатора" },
    { role: "Экология и Медиа", name: "Камила Юсупова", tg: "@kamila_eco", email: "eco@school.uz", photo: "Фото координатора" }
  ],
  classesInfo: [
    { name: "8 «Г»", rank: "#1 в рейтинге", points: 940, chatUrl: "https://t.me/+example_8g", note: "Активный класс, сильная команда в конкурсах." },
    { name: "9 «А»", rank: "#2 в рейтинге", points: 910, chatUrl: "https://t.me/+example_9a", note: "Лидеры по успеваемости и олимпиадам." }
  ],
  ideas: [
    { author: "Алишер Каримов (8 «Г»)", topic: "Собрание", text: "Добавить доску объявлений о кружках прямо на главную." }
  ]
};

function switchTab(tabId) {
  document.querySelectorAll(".tab-panel").forEach(p => p.classList.remove("active"));
  document.querySelectorAll(".nav-btn").forEach(b => b.classList.remove("active"));
  document.getElementById(`tab-${tabId}`)?.classList.add("active");
  document.querySelector(`.nav-btn[data-tab="${tabId}"]`)?.classList.add("active");
  if (tabId === "cabinet") renderCabinet();
}

document.querySelectorAll(".nav-btn").forEach(btn => {
  btn.addEventListener("click", () => switchTab(btn.dataset.tab));
});

function renderHome() {
  document.getElementById("newsList").innerHTML = state.news.map(n => `
    <div class="card">
      <div class="media-box">${n.mediaLabel}</div>
      <span class="pill">${n.tag}</span>
      <h3 style="margin:8px 0 6px;">${n.title}</h3>
      <p class="muted">${n.desc}</p>
    </div>
  `).join("");

  document.getElementById("factsList").innerHTML = state.facts.map((f, i) => `
    <div class="card">
      <strong>Факт #${i + 1}</strong>
      <p style="margin-top:6px;">${f}</p>
    </div>
  `).join("");
}

function renderScheduleAndTeachers() {
  const select = document.getElementById("classSelect");
  const classes = Object.keys(state.schedules);
  select.innerHTML = classes.map(c => `<option value="${c}">${c}</option>`).join("");

  const drawSchedule = () => {
    const rows = state.schedules[select.value] || [];
    document.getElementById("scheduleBox").innerHTML = `
      <h3>Расписание: ${select.value}</h3>
      <table>
        <thead><tr><th>День</th><th>Уроки</th></tr></thead>
        <tbody>${rows.map(r => `<tr><td><strong>${r.day}</strong></td><td>${r.lessons}</td></tr>`).join("")}</tbody>
      </table>
    `;
  };

  select.onchange = drawSchedule;
  drawSchedule();

  // Номера учителей скрыты для гостей и учеников
  const canSeePhones = state.currentUser && ["parent", "teacher", "coordinator", "admin"].includes(state.currentUser.role);
  document.getElementById("teacherPhoneNotice").textContent = canSeePhones
    ? "Вам доступны контакты учителей согласно вашей роли."
    : "Ученикам и гостям номера учителей скрыты. Они доступны родителям, координаторам и администрации.";

  document.getElementById("teachersList").innerHTML = state.teachers.map(t => `
    <div class="card">
      <h3>${t.name}</h3>
      <p class="muted">Предмет: ${t.subject}</p>
      <p><strong>Телефон:</strong> ${canSeePhones ? t.phone : "Скрыто (доступно родителям и администрации)"}</p>
    </div>
  `).join("");
}

function renderHonor() {
  document.getElementById("honorList").innerHTML = state.honorStudents.map(s => `
    <div class="card">
      <span class="pill">${s.cls}</span>
      <h3 style="margin:8px 0 4px;">${s.name}</h3>
      <p class="muted">${s.achievement}</p>
    </div>
  `).join("");
}

function renderCoordinators() {
  document.getElementById("coordinatorsList").innerHTML = state.coordinators.map(c => `
    <div class="card">
      <div class="media-box">${c.photo}</div>
      <span class="pill">${c.role}</span>
      <h3 style="margin:8px 0 6px;">${c.name}</h3>
      <p>Telegram: <strong>${c.tg}</strong></p>
      <p>Почта: <strong>${c.email}</strong></p>
    </div>
  `).join("");
}

function renderClasses() {
  document.getElementById("classesList").innerHTML = state.classesInfo.map(cl => `
    <div class="card">
      <span class="pill">${cl.rank} • ${cl.points} баллов</span>
      <h3 style="margin:8px 0 6px;">Класс ${cl.name}</h3>
      <p class="muted">${cl.note}</p>
      <a href="${cl.chatUrl}" target="_blank" rel="noopener noreferrer" class="btn btn-primary" style="display:inline-block;text-decoration:none;margin-top:8px;">Открыть чат класса</a>
    </div>
  `).join("");
}

function renderIdeas() {
  document.getElementById("ideasList").innerHTML = state.ideas.map(i => `
    <div class="card">
      <span class="pill">${i.topic}</span>
      <p style="margin:8px 0;">${i.text}</p>
      <small class="muted">Автор: ${i.author}</small>
    </div>
  `).join("");
}

document.getElementById("ideaForm").addEventListener("submit", (e) => {
  e.preventDefault();
  const author = document.getElementById("ideaAuthor").value.trim();
  const topic = document.getElementById("ideaTopic").value.trim();
  const text = document.getElementById("ideaText").value.trim();
  state.ideas.unshift({ author, topic, text });
  renderIdeas();
  e.target.reset();
  alert("Идея добавлена в список (для отправки на вашу почту подключим форму/сервер).");
});

// Модалка входа
const modal = document.getElementById("loginModal");
document.getElementById("openLoginBtn").onclick = () => modal.classList.add("open");
document.getElementById("closeLoginBtn").onclick = () => modal.classList.remove("open");

document.getElementById("loginForm").addEventListener("submit", (e) => {
  e.preventDefault();
  state.currentUser = {
    role: document.getElementById("loginRole").value,
    name: document.getElementById("loginName").value.trim(),
    code: document.getElementById("loginCode").value.trim()
  };
  document.getElementById("openLoginBtn").textContent = `${state.currentUser.name} (Кабинет)`;
  modal.classList.remove("open");
  renderScheduleAndTeachers();
  switchTab("cabinet");
});

function renderCabinet() {
  const box = document.getElementById("cabinetContent");
  if (!state.currentUser) {
    box.innerHTML = `<div class="card"><h2>Личный кабинет</h2><p class="muted">Войдите по имени, фамилии и номеру из базы администрации.</p><button class="btn btn-primary" onclick="document.getElementById('loginModal').classList.add('open')">Войти</button></div>`;
    return;
  }

  const roleNames = {
    student: "Ученик",
    parent: "Родитель",
    teacher: "Учитель",
    coordinator: "Координатор / Учсовет / Советник",
    admin: "Администрация / Админ сайта"
  };

  const extraByRole = {
    student: "<p><strong>Ваш класс:</strong> 8 «Г» • <strong>Посещаемость и оценки:</strong> доступно в кабинете (после подключения базы/eMaktab).</p>",
    parent: "<p><strong>Кабинет родителя:</strong> расписание ребёнка, посещаемость уроков и контакты учителей открыты.</p>",
    teacher: "<p><strong>Кабинет учителя:</strong> ваши классы, расписание и контакты коллег.</p>",
    coordinator: "<p><strong>Кабинет координатора:</strong> доступ к спискам классов, контактам и предложениям учеников.</p>",
    admin: "<p><strong>Панель администратора:</strong> управление новостями, расписанием, пользователями и идеями.</p>"
  };

  box.innerHTML = `
    <div class="card">
      <span class="pill">${roleNames[state.currentUser.role]}</span>
      <h2 style="margin:8px 0;">Личный кабинет: ${state.currentUser.name}</h2>
      <p class="muted">Код / номер в системе: ${state.currentUser.code}</p>
      <hr style="border:none;border-top:1px solid var(--border);margin:14px 0;" />
      ${extraByRole[state.currentUser.role]}
    </div>
  `;
}

renderHome();
renderScheduleAndTeachers();
renderHonor();
renderCoordinators();
renderClasses();
renderIdeas();
