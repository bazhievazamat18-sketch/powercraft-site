# powercraft-site
Official PowerCraft website
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PowerCraft — сборка ПК и подбор комплектующих в Казахстане</title>
<meta name="description" content="PowerCraft — развивающийся проект по сборке ПК, подбору комплектующих и апгрейду компьютеров в Казахстане.">

<!-- Fonts: Space Grotesk (заголовки, техно-характер) + Inter (текст, читаемость) -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<link rel="stylesheet" href="style.css">
</head>
<body>

<!-- ================= ФОНОВЫЙ АНИМИРОВАННЫЙ СЛОЙ (на всю страницу) ================= -->
<canvas id="circuit-bg"></canvas>

<!-- ================= ШАПКА / НАВИГАЦИЯ ================= -->
<header class="site-header" id="siteHeader">
  <div class="container header-inner">
    <a href="#top" class="logo" aria-label="PowerCraft — на главную">
      <span class="logo-mark" aria-hidden="true">
        <svg viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
          <path class="logo-bracket logo-bracket-left" d="M15 8 L6 8 L6 32 L15 32" stroke="url(#logoGrad)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          <path class="logo-bracket logo-bracket-right" d="M25 8 L34 8 L34 32 L25 32" stroke="url(#logoGrad)" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"/>
          <circle class="logo-pulse" cx="20" cy="20" r="3.2" fill="url(#logoGrad)"/>
          <defs>
            <linearGradient id="logoGrad" x1="6" y1="8" x2="34" y2="32" gradientUnits="userSpaceOnUse">
              <stop stop-color="#4F7CFF"/>
              <stop offset="0.5" stop-color="#8B5CF6"/>
              <stop offset="1" stop-color="#22D3EE"/>
            </linearGradient>
          </defs>
        </svg>
      </span>
      <span class="logo-text">Power<span class="logo-text-accent">Craft</span></span>
    </a>

    <nav class="main-nav" id="mainNav">
      <a href="#about">О проекте</a>
      <a href="#services">Услуги</a>
      <a href="#why">Почему мы</a>
      <a href="#audience">Кому поможем</a>
      <a href="#future">Мастерская</a>
      <a href="#contacts">Контакты</a>
    </nav>

    <div class="header-cta">
      <a href="https://t.me/Powercraftj" target="_blank" rel="noopener" class="btn btn-ghost">Telegram</a>
      <a href="https://wa.me/77066418075" target="_blank" rel="noopener" class="btn btn-solid">Написать нам</a>
    </div>

    <button class="menu-toggle" id="menuToggle" aria-label="Открыть меню" aria-expanded="false">
      <span></span><span></span><span></span>
    </button>
  </div>
</header>

<main id="top">

  <!-- ================= HERO ================= -->
  <section class="hero" id="hero">
    <div class="container hero-inner">
      <p class="eyebrow reveal">Проект в разработке · Казахстан, Павлодар</p>
      <h1 class="hero-title reveal">
        <span class="hero-title-word">POWER</span><span class="hero-title-word hero-title-accent">CRAFT</span>
      </h1>
      <p class="hero-subtitle reveal">Компьютеры, которые подходят именно вам.</p>
      <p class="hero-text reveal">Подбор комплектующих, сборка ПК, апгрейд и помощь с компьютерным железом — без переплат и лишних слов.</p>
      <div class="hero-actions reveal">
        <a href="#contacts" class="btn btn-solid btn-lg">Связаться с нами</a>
        <a href="https://t.me/Powercraftj" target="_blank" rel="noopener" class="btn btn-outline btn-lg">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" aria-hidden="true"><path d="M21.9 4.3 18.5 20c-.2 1.1-1 1.4-1.9.9l-5.3-3.9-2.6 2.5c-.3.3-.5.5-1 .5l.4-5.4L18 6.7c.5-.4-.1-.6-.7-.2L7 13l-5.2-1.6c-1.1-.4-1.2-1.1.2-1.6L20.4 3c.9-.4 1.8.2 1.5 1.3Z" fill="currentColor"/></svg>
          Наш Telegram
        </a>
      </div>
    </div>
    <div class="hero-glow hero-glow-1" aria-hidden="true"></div>
    <div class="hero-glow hero-glow-2" aria-hidden="true"></div>
    <div class="scroll-cue reveal" aria-hidden="true"><span></span></div>
  </section>

  <!-- ================= О PROEKTE ================= -->
  <section class="section about" id="about">
    <div class="container about-grid">
      <div class="about-copy">
        <p class="eyebrow reveal">О PowerCraft</p>
        <h2 class="section-title reveal">Проект, который растёт вместе с сообществом</h2>
        <p class="reveal">PowerCraft — развивающийся проект о компьютерах и комплектующих. Мы хотим сделать подбор и сборку ПК понятнее, честнее и доступнее.</p>
        <p class="reveal">Сейчас мы на этапе развития: собираем сообщество, делимся знаниями о железе и помогаем людям подбирать конфигурации. В будущем планируем открыть собственную мастерскую полного цикла.</p>
      </div>
      <div class="about-visual reveal" aria-hidden="true">
        <div class="about-card-stack">
          <div class="mini-card mini-card-1">
            <span class="mini-card-dot"></span> Подбор комплектующих
          </div>
          <div class="mini-card mini-card-2">
            <span class="mini-card-dot"></span> Сборка под задачи
          </div>
          <div class="mini-card mini-card-3">
            <span class="mini-card-dot"></span> Честные рекомендации
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= УСЛУГИ ================= -->
  <section class="section services" id="services">
    <div class="container">
      <p class="eyebrow reveal center">Что мы делаем</p>
      <h2 class="section-title reveal center">Наши услуги</h2>
      <div class="cards-grid services-grid">

        <article class="service-card reveal">
          <div class="service-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><rect x="3" y="4" width="18" height="12" rx="1.5" stroke="currentColor" stroke-width="1.6"/><path d="M8 20h8M12 16v4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/><path d="M7 8h5M7 11h3" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
          </div>
          <h3>Сборка ПК</h3>
          <p>Собираем компьютер под ваши задачи и бюджет — от офисного до топового игрового.</p>
        </article>

        <article class="service-card reveal">
          <div class="service-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><circle cx="12" cy="12" r="8.5" stroke="currentColor" stroke-width="1.6"/><path d="M12 8v4l3 2" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </div>
          <h3>Подбор комплектующих</h3>
          <p>Помогаем выбрать сбалансированное железо без переплат за то, что вам не нужно.</p>
        </article>

        <article class="service-card reveal">
          <div class="service-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><path d="M4 12h4l2-6 4 12 2-6h4" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/></svg>
          </div>
          <h3>Апгрейд компьютера</h3>
          <p>Обновляем конфигурацию: видеокарту, процессор, память, накопители — быстро и по делу.</p>
        </article>

        <article class="service-card reveal">
          <div class="service-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><path d="M12 3c1 2-1 3-1 5a4 4 0 1 0 6 0c0-1.5-1-2-1-3.5" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"/><path d="M8 21h8" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
          </div>
          <h3>Чистка и обслуживание</h3>
          <p>Чистим от пыли, меняем термопасту, следим за температурами и стабильной работой.</p>
        </article>

        <article class="service-card reveal">
          <div class="service-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><path d="M12 2v4M12 18v4M4.9 4.9l2.8 2.8M16.3 16.3l2.8 2.8M2 12h4M18 12h4M4.9 19.1l2.8-2.8M16.3 7.7l2.8-2.8" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
          </div>
          <h3>Диагностика</h3>
          <p>Находим причину сбоев, перегрева и медленной работы компьютера.</p>
        </article>

        <article class="service-card reveal">
          <div class="service-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><path d="M8 10a4 4 0 1 1 5 3.9V16h-2v-2.1A4 4 0 0 1 8 10Z" stroke="currentColor" stroke-width="1.6"/><path d="M11 19h2" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
          </div>
          <h3>Консультация по комплектующим</h3>
          <p>Отвечаем на вопросы о совместимости, характеристиках и выборе железа перед покупкой.</p>
        </article>

      </div>
    </div>
  </section>

  <!-- ================= ПОЧЕМУ POWERCRAFT ================= -->
  <section class="section why" id="why">
    <div class="container">
      <p class="eyebrow reveal center">Наш подход</p>
      <h2 class="section-title reveal center">Почему PowerCraft</h2>
      <div class="why-grid">
        <div class="why-item reveal">
          <span class="why-num">01</span>
          <h3>Подбор под бюджет</h3>
          <p>Учитываем именно ваши финансовые рамки, а не навязываем максимум.</p>
        </div>
        <div class="why-item reveal">
          <span class="why-num">02</span>
          <h3>Сбалансированные комплектующие</h3>
          <p>Каждый компонент подобран так, чтобы система работала без узких мест.</p>
        </div>
        <div class="why-item reveal">
          <span class="why-num">03</span>
          <h3>Без ненужной переплаты</h3>
          <p>Рекомендуем то, что реально нужно для ваших задач — и не более того.</p>
        </div>
        <div class="why-item reveal">
          <span class="why-num">04</span>
          <h3>Понятные объяснения</h3>
          <p>Рассказываем простыми словами, почему выбор именно такой.</p>
        </div>
        <div class="why-item reveal">
          <span class="why-num">05</span>
          <h3>Реальные задачи клиента</h3>
          <p>Отталкиваемся от того, для чего вам действительно нужен компьютер.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ================= КОМУ МЫ ПОМОГАЕМ ================= -->
  <section class="section audience" id="audience">
    <div class="container">
      <p class="eyebrow reveal center">Кому мы помогаем</p>
      <h2 class="section-title reveal center">Для любых задач</h2>
      <div class="cards-grid audience-grid">
        <div class="audience-card reveal"><span class="audience-emoji">🎮</span><h3>Игрокам</h3></div>
        <div class="audience-card reveal"><span class="audience-emoji">💻</span><h3>Студентам</h3></div>
        <div class="audience-card reveal"><span class="audience-emoji">🎬</span><h3>Создателям контента</h3></div>
        <div class="audience-card reveal"><span class="audience-emoji">🧑‍💻</span><h3>Для работы</h3></div>
        <div class="audience-card reveal"><span class="audience-emoji">🏠</span><h3>Для дома</h3></div>
      </div>
    </div>
  </section>

  <!-- ================= БУДУЩАЯ МАСТЕРСКАЯ ================= -->
  <section class="section future" id="future">
    <div class="container future-inner">
      <div class="coming-soon-badge reveal">
        <span class="coming-soon-dot"></span> Coming soon
      </div>
      <h2 class="section-title reveal center">Это только начало.</h2>
      <p class="future-text reveal center">Сейчас PowerCraft находится на этапе развития. В будущем мы хотим открыть собственную мастерскую, где сможем собирать, обслуживать и модернизировать компьютеры.</p>
      <div class="future-progress reveal" aria-hidden="true">
        <div class="future-progress-track"><div class="future-progress-fill"></div></div>
        <div class="future-progress-labels"><span>Проект развивается</span><span>Мастерская — в планах</span></div>
      </div>
    </div>
  </section>

  <!-- ================= CTA ================= -->
  <section class="section cta-block" id="cta">
    <div class="container cta-inner reveal">
      <h2 class="section-title center">Есть идея для сборки?</h2>
      <p class="center">Расскажите, какой компьютер вам нужен — вместе подберём оптимальный вариант.</p>
      <a href="https://wa.me/77066418075" target="_blank" rel="noopener" class="btn btn-solid btn-lg">Написать нам</a>
    </div>
  </section>

  <!-- ================= КОНТАКТЫ ================= -->
  <section class="section contacts" id="contacts">
    <div class="container">
      <p class="eyebrow reveal center">На связи</p>
      <h2 class="section-title reveal center">Контакты</h2>
      <div class="contacts-grid">
        <a href="https://wa.me/77066418075" target="_blank" rel="noopener" class="contact-card reveal">
          <div class="contact-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><path d="M20 12a8 8 0 1 1-3.6-6.7L20 4l-1.1 3.7A7.9 7.9 0 0 1 20 12Z" stroke="currentColor" stroke-width="1.6"/><path d="M8.5 9.5c.3 2.5 2.5 4.7 5 5 .8.1 1.3-.7 1-1.4l-.5-1-1.6.4a4.6 4.6 0 0 1-2.4-2.4l.4-1.6-1-.5c-.7-.3-1.5.2-1.4 1Z" fill="currentColor"/></svg>
          </div>
          <h3>WhatsApp</h3>
          <p>+7 706 641 80 75</p>
        </a>
        <a href="https://t.me/Powercraftj" target="_blank" rel="noopener" class="contact-card reveal">
          <div class="contact-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none"><path d="M21.9 4.3 18.5 20c-.2 1.1-1 1.4-1.9.9l-5.3-3.9-2.6 2.5c-.3.3-.5.5-1 .5l.4-5.4L18 6.7c.5-.4-.1-.6-.7-.2L7 13l-5.2-1.6c-1.1-.4-1.2-1.1.2-1.6L20.4 3c.9-.4 1.8.2 1.5 1.3Z" fill="currentColor"/></svg>
          </div>
          <h3>Telegram</h3>
          <p>@Powercraftj</p>
        </a>
      </div>
    </div>
  </section>

</main>

<!-- ================= FOOTER ================= -->
<footer class="site-footer">
  <div class="container footer-inner">
    <div class="footer-brand">
      <span class="logo-text">Power<span class="logo-text-accent">Craft</span></span>
      <p>Собираем ПК с умом.</p>
    </div>
    <div class="footer-links">
      <a href="https://t.me/Powercraftj" target="_blank" rel="noopener">Telegram</a>
      <a href="https://wa.me/77066418075" target="_blank" rel="noopener">WhatsApp</a>
    </div>
  </div>
  <div class="container footer-bottom">
    <p>&copy; 2026 PowerCraft</p>
  </div>
</footer>

<a href="https://wa.me/77066418075" target="_blank" rel="noopener" class="float-cta" aria-label="Написать в WhatsApp">
  <svg viewBox="0 0 24 24" fill="none"><path d="M20 12a8 8 0 1 1-3.6-6.7L20 4l-1.1 3.7A7.9 7.9 0 0 1 20 12Z" stroke="currentColor" stroke-width="1.7"/><path d="M8.5 9.5c.3 2.5 2.5 4.7 5 5 .8.1 1.3-.7 1-1.4l-.5-1-1.6.4a4.6 4.6 0 0 1-2.4-2.4l.4-1.6-1-.5c-.7-.3-1.5.2-1.4 1Z" fill="currentColor"/></svg>
</a>

<script src="script.js"></script>
</body>
</html>
/* =========================================================
   POWERCRAFT — стили
   Токены дизайна собраны в :root — большинство правок
   (цвета, отступы, скругления) достаточно сделать здесь.
   ========================================================= */

:root {
  /* Цвета фона */
  --bg-deep: #0a0d18;
  --bg-panel: #131829;
  --bg-panel-2: #171e38;
  --border: rgba(255, 255, 255, 0.08);
  --border-strong: rgba(255, 255, 255, 0.16);

  /* Акценты (неон) */
  --blue: #4f7cff;
  --violet: #8b5cf6;
  --cyan: #22d3ee;
  --magenta: #e946ff;

  --grad-main: linear-gradient(135deg, var(--blue), var(--violet) 55%, var(--cyan));
  --grad-cta: linear-gradient(135deg, var(--violet), var(--magenta));

  /* Текст */
  --text-primary: #f2f4ff;
  --text-muted: #9aa3c7;
  --text-dim: #6b7394;

  /* Типографика */
  --font-display: "Space Grotesk", "Segoe UI", sans-serif;
  --font-body: "Inter", "Segoe UI", sans-serif;

  /* Прочее */
  --radius-lg: 20px;
  --radius-md: 14px;
  --radius-sm: 10px;
  --container-w: 1180px;
  --transition: 0.35s cubic-bezier(0.22, 1, 0.36, 1);
}

/* Уважаем настройку "уменьшить анимации" */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}

* { box-sizing: border-box; }

html {
  scroll-behavior: smooth;
  scroll-padding-top: 90px;
}

body {
  margin: 0;
  background: var(--bg-deep);
  color: var(--text-primary);
  font-family: var(--font-body);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
  overflow-x: hidden;
}

h1, h2, h3 {
  font-family: var(--font-display);
  font-weight: 600;
  line-height: 1.15;
  margin: 0 0 0.6em;
  letter-spacing: -0.01em;
}

p { margin: 0 0 1em; color: var(--text-muted); }

a { color: inherit; text-decoration: none; }

img, svg { display: block; max-width: 100%; }

.container {
  max-width: var(--container-w);
  margin: 0 auto;
  padding: 0 24px;
}

/* ============ ФОНОВЫЙ CANVAS (схема "плат") ============ */
#circuit-bg {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  opacity: 0.55;
  pointer-events: none;
}

/* ============ HEADER ============ */
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  backdrop-filter: blur(14px);
  background: rgba(10, 13, 24, 0.65);
  border-bottom: 1px solid transparent;
  transition: border-color var(--transition), background var(--transition);
}
.site-header.scrolled {
  border-bottom-color: var(--border);
  background: rgba(10, 13, 24, 0.85);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  height: 76px;
}

.logo {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}
.logo-mark { width: 34px; height: 34px; }
.logo-mark svg { width: 100%; height: 100%; }
.logo-bracket { animation: bracketPulse 4s ease-in-out infinite; transform-origin: center; }
.logo-bracket-right { animation-delay: 0.4s; }
.logo-pulse { animation: dotPulse 2.4s ease-in-out infinite; transform-origin: 20px 20px; }
@keyframes bracketPulse {
  0%, 100% { opacity: 0.75; }
  50% { opacity: 1; filter: drop-shadow(0 0 6px rgba(139, 92, 246, 0.6)); }
}
@keyframes dotPulse {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.5); opacity: 0.6; }
}

.logo-text {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: 1.25rem;
  letter-spacing: -0.02em;
}
.logo-text-accent {
  background: var(--grad-main);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.main-nav {
  display: flex;
  gap: 30px;
  margin-left: auto;
}
.main-nav a {
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--text-muted);
  position: relative;
  padding: 6px 0;
  transition: color var(--transition);
}
.main-nav a::after {
  content: "";
  position: absolute;
  left: 0; bottom: 0;
  width: 0; height: 2px;
  background: var(--grad-main);
  transition: width var(--transition);
  border-radius: 2px;
}
.main-nav a:hover { color: var(--text-primary); }
.main-nav a:hover::after { width: 100%; }

.header-cta { display: flex; gap: 12px; flex-shrink: 0; }

.menu-toggle {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 40px; height: 40px;
  background: none; border: none; cursor: pointer;
  flex-shrink: 0;
}
.menu-toggle span {
  width: 22px; height: 2px;
  background: var(--text-primary);
  border-radius: 2px;
  transition: transform var(--transition), opacity var(--transition);
}
.menu-toggle[aria-expanded="true"] span:nth-child(1) { transform: translateY(7px) rotate(45deg); }
.menu-toggle[aria-expanded="true"] span:nth-child(2) { opacity: 0; }
.menu-toggle[aria-expanded="true"] span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); }

/* ============ КНОПКИ ============ */
.btn {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 12px 22px;
  border-radius: 999px;
  font-family: var(--font-body);
  font-weight: 600;
  font-size: 0.95rem;
  cursor: pointer;
  border: 1px solid transparent;
  transition: transform var(--transition), box-shadow var(--transition), background var(--transition), border-color var(--transition);
  white-space: nowrap;
}
.btn-lg { padding: 15px 30px; font-size: 1rem; }

.btn-solid {
  background: var(--grad-main);
  color: #05060c;
  box-shadow: 0 0 0 rgba(79, 124, 255, 0);
}
.btn-solid:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 30px rgba(139, 92, 246, 0.45);
}

.btn-ghost {
  background: rgba(255, 255, 255, 0.04);
  color: var(--text-primary);
  border-color: var(--border-strong);
}
.btn-ghost:hover { background: rgba(255, 255, 255, 0.09); }

.btn-outline {
  background: transparent;
  color: var(--text-primary);
  border-color: var(--border-strong);
}
.btn-outline:hover {
  border-color: var(--cyan);
  color: var(--cyan);
  box-shadow: 0 0 20px rgba(34, 211, 238, 0.25);
}

/* ============ HERO ============ */
.hero {
  position: relative;
  min-height: 92vh;
  display: flex;
  align-items: center;
  padding: 140px 0 100px;
  overflow: hidden;
}
.hero-inner { position: relative; z-index: 2; max-width: 780px; }

.eyebrow {
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--cyan);
  margin-bottom: 18px;
}
.eyebrow.center { text-align: center; }

.hero-title {
  font-size: clamp(3rem, 9vw, 6rem);
  font-weight: 700;
  margin-bottom: 20px;
  display: flex;
  flex-wrap: wrap;
  gap: 0 0.28em;
}
.hero-title-word { color: var(--text-primary); }
.hero-title-accent {
  background: var(--grad-main);
  background-size: 200% 200%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: gradientShift 6s ease infinite;
}
@keyframes gradientShift {
  0%, 100% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
}

.hero-subtitle {
  font-family: var(--font-display);
  font-size: clamp(1.2rem, 2.6vw, 1.6rem);
  color: var(--text-primary);
  margin-bottom: 14px;
  font-weight: 500;
}
.hero-text {
  font-size: 1.08rem;
  max-width: 560px;
  margin-bottom: 34px;
}
.hero-actions { display: flex; gap: 16px; flex-wrap: wrap; }

.hero-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  z-index: 1;
  pointer-events: none;
}
.hero-glow-1 {
  width: 480px; height: 480px;
  background: radial-gradient(circle, rgba(139, 92, 246, 0.35), transparent 70%);
  top: -120px; right: -100px;
  animation: floatSlow 9s ease-in-out infinite;
}
.hero-glow-2 {
  width: 380px; height: 380px;
  background: radial-gradient(circle, rgba(34, 211, 238, 0.25), transparent 70%);
  bottom: -140px; left: -60px;
  animation: floatSlow 11s ease-in-out infinite reverse;
}
@keyframes floatSlow {
  0%, 100% { transform: translate(0, 0); }
  50% { transform: translate(30px, -20px); }
}

.scroll-cue {
  position: absolute;
  bottom: 28px; left: 50%;
  transform: translateX(-50%);
  z-index: 2;
}
.scroll-cue span {
  display: block;
  width: 22px; height: 36px;
  border: 2px solid var(--border-strong);
  border-radius: 20px;
  position: relative;
}
.scroll-cue span::before {
  content: "";
  position: absolute;
  top: 6px; left: 50%;
  width: 4px; height: 8px;
  margin-left: -2px;
  background: var(--cyan);
  border-radius: 2px;
  animation: scrollDot 1.8s ease infinite;
}
@keyframes scrollDot {
  0% { opacity: 1; transform: translateY(0); }
  70% { opacity: 0; transform: translateY(12px); }
  100% { opacity: 0; }
}

/* ============ SECTIONS общие ============ */
.section {
  position: relative;
  z-index: 2;
  padding: 110px 0;
}
.section-title {
  font-size: clamp(1.8rem, 4vw, 2.6rem);
}
.section-title.center, .center { text-align: center; }
.section > .container > p.center,
.future-text.center { max-width: 640px; margin-left: auto; margin-right: auto; }

/* ============ О ПРОЕКТЕ ============ */
.about-grid {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 60px;
  align-items: center;
}
.about-copy p { font-size: 1.05rem; }

.about-card-stack {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.mini-card {
  background: linear-gradient(145deg, var(--bg-panel), var(--bg-panel-2));
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 18px 22px;
  font-family: var(--font-display);
  font-weight: 500;
  font-size: 1.02rem;
  display: flex;
  align-items: center;
  gap: 12px;
  transition: transform var(--transition), border-color var(--transition);
}
.mini-card:hover { transform: translateX(6px); border-color: var(--border-strong); }
.mini-card-dot {
  width: 9px; height: 9px; border-radius: 50%;
  background: var(--grad-main);
  flex-shrink: 0;
  box-shadow: 0 0 12px rgba(139, 92, 246, 0.7);
}
.mini-card-1 { margin-left: 0; }
.mini-card-2 { margin-left: 24px; }
.mini-card-3 { margin-left: 48px; }

/* ============ КАРТОЧКИ (общая сетка) ============ */
.cards-grid {
  display: grid;
  gap: 24px;
}
.services-grid { grid-template-columns: repeat(3, 1fr); margin-top: 50px; }
.audience-grid { grid-template-columns: repeat(5, 1fr); margin-top: 50px; }

.service-card {
  background: linear-gradient(160deg, var(--bg-panel), var(--bg-panel-2));
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 32px 28px;
  transition: transform var(--transition), border-color var(--transition), box-shadow var(--transition);
}
.service-card:hover {
  transform: translateY(-6px);
  border-color: rgba(139, 92, 246, 0.4);
  box-shadow: 0 16px 40px rgba(79, 124, 255, 0.15);
}
.service-icon {
  width: 48px; height: 48px;
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  background: rgba(79, 124, 255, 0.1);
  color: var(--cyan);
  margin-bottom: 18px;
  transition: background var(--transition), color var(--transition), transform var(--transition);
}
.service-icon svg { width: 24px; height: 24px; }
.service-card:hover .service-icon {
  background: var(--grad-main);
  color: #05060c;
  transform: rotate(-6deg) scale(1.05);
}
.service-card h3 { font-size: 1.15rem; margin-bottom: 8px; }
.service-card p { margin: 0; font-size: 0.95rem; }

/* ============ ПОЧЕМУ POWERCRAFT ============ */
.why-grid {
  margin-top: 50px;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 30px 40px;
}
.why-item {
  padding-top: 8px;
  border-top: 1px solid var(--border);
}
.why-num {
  display: block;
  font-family: var(--font-display);
  font-size: 0.95rem;
  font-weight: 600;
  background: var(--grad-main);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  margin-bottom: 12px;
}
.why-item h3 { font-size: 1.08rem; margin-bottom: 8px; }
.why-item p { font-size: 0.93rem; margin: 0; }

/* ============ КОМУ МЫ ПОМОГАЕМ ============ */
.audience-card {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  padding: 26px 16px;
  text-align: center;
  transition: transform var(--transition), background var(--transition), border-color var(--transition);
}
.audience-card:hover {
  transform: translateY(-4px);
  background: rgba(139, 92, 246, 0.08);
  border-color: rgba(139, 92, 246, 0.35);
}
.audience-emoji {
  font-size: 1.8rem;
  display: block;
  margin-bottom: 10px;
}
.audience-card h3 { font-size: 0.95rem; margin: 0; font-weight: 600; }

/* ============ БУДУЩАЯ МАСТЕРСКАЯ ============ */
.future {
  background: radial-gradient(ellipse at center, rgba(139, 92, 246, 0.09), transparent 65%);
}
.future-inner { max-width: 720px; margin: 0 auto; text-align: center; }

.coming-soon-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 18px;
  border-radius: 999px;
  border: 1px solid rgba(34, 211, 238, 0.35);
  background: rgba(34, 211, 238, 0.08);
  font-family: var(--font-display);
  font-size: 0.85rem;
  letter-spacing: 0.04em;
  color: var(--cyan);
  margin: 0 auto 24px;
}
.coming-soon-dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: var(--cyan);
  box-shadow: 0 0 10px var(--cyan);
  animation: dotPulse 1.6s ease-in-out infinite;
}
.future-text { font-size: 1.05rem; margin: 0 auto 40px; }

.future-progress-track {
  height: 6px;
  border-radius: 4px;
  background: rgba(255, 255, 255, 0.08);
  overflow: hidden;
  position: relative;
}
.future-progress-fill {
  position: absolute; inset: 0;
  width: 38%;
  background: var(--grad-main);
  border-radius: 4px;
  animation: progressGlow 3s ease-in-out infinite;
}
@keyframes progressGlow {
  0%, 100% { filter: brightness(1); }
  50% { filter: brightness(1.35); }
}
.future-progress-labels {
  display: flex;
  justify-content: space-between;
  margin-top: 12px;
  font-size: 0.82rem;
  color: var(--text-dim);
}

/* ============ CTA ============ */
.cta-block {
  padding: 90px 0;
}
.cta-inner {
  max-width: 640px;
  margin: 0 auto;
  text-align: center;
  padding: 60px 40px;
  border-radius: var(--radius-lg);
  background: linear-gradient(150deg, rgba(79, 124, 255, 0.12), rgba(233, 70, 255, 0.08));
  border: 1px solid var(--border-strong);
}
.cta-inner .btn { margin-top: 10px; }

/* ============ КОНТАКТЫ ============ */
.contacts-grid {
  margin-top: 50px;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 24px;
  max-width: 640px;
  margin-left: auto;
  margin-right: auto;
}
.contact-card {
  background: linear-gradient(160deg, var(--bg-panel), var(--bg-panel-2));
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 30px;
  text-align: center;
  transition: transform var(--transition), border-color var(--transition), box-shadow var(--transition);
}
.contact-card:hover {
  transform: translateY(-6px);
  border-color: rgba(34, 211, 238, 0.4);
  box-shadow: 0 16px 40px rgba(34, 211, 238, 0.15);
}
.contact-icon {
  width: 46px; height: 46px;
  margin: 0 auto 14px;
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  background: rgba(34, 211, 238, 0.1);
  color: var(--cyan);
}
.contact-icon svg { width: 22px; height: 22px; }
.contact-card h3 { margin-bottom: 4px; font-size: 1.05rem; }
.contact-card p { margin: 0; color: var(--text-primary); font-weight: 500; }

/* ============ FOOTER ============ */
.site-footer {
  position: relative;
  z-index: 2;
  border-top: 1px solid var(--border);
  padding-top: 50px;
}
.footer-inner {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  flex-wrap: wrap;
  gap: 24px;
  padding-bottom: 30px;
}
.footer-brand p { margin: 6px 0 0; font-size: 0.9rem; }
.footer-links { display: flex; gap: 22px; }
.footer-links a { color: var(--text-muted); font-size: 0.92rem; transition: color var(--transition); }
.footer-links a:hover { color: var(--cyan); }
.footer-bottom {
  border-top: 1px solid var(--border);
  padding: 20px 24px;
  text-align: center;
}
.footer-bottom p { margin: 0; font-size: 0.85rem; color: var(--text-dim); }

/* ============ ПЛАВАЮЩАЯ КНОПКА WHATSAPP (моб.) ============ */
.float-cta {
  display: none;
  position: fixed;
  bottom: 20px; right: 20px;
  width: 54px; height: 54px;
  border-radius: 50%;
  background: var(--grad-main);
  align-items: center; justify-content: center;
  box-shadow: 0 8px 24px rgba(139, 92, 246, 0.45);
  z-index: 90;
}
.float-cta svg { width: 26px; height: 26px; color: #05060c; }

/* ============ SCROLL REVEAL ============ */
.reveal {
  opacity: 0;
  transform: translateY(24px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}
.reveal.is-visible {
  opacity: 1;
  transform: translateY(0);
}

/* ============ АДАПТИВНОСТЬ ============ */
@media (max-width: 980px) {
  .services-grid { grid-template-columns: repeat(2, 1fr); }
  .audience-grid { grid-template-columns: repeat(3, 1fr); }
  .about-grid { grid-template-columns: 1fr; gap: 40px; }
}

@media (max-width: 760px) {
  .main-nav, .header-cta { display: none; }
  .menu-toggle { display: flex; }

  .main-nav.open {
    display: flex;
    flex-direction: column;
    position: absolute;
    top: 76px; left: 0; right: 0;
    background: rgba(10, 13, 24, 0.97);
    border-bottom: 1px solid var(--border);
    padding: 20px 24px 28px;
    gap: 18px;
  }
  .header-cta.open {
    display: flex;
    position: absolute;
    top: calc(76px + 230px);
    left: 0; right: 0;
    background: rgba(10, 13, 24, 0.97);
    padding: 0 24px 24px;
    gap: 12px;
  }
  .header-cta.open .btn { flex: 1; justify-content: center; }

  .hero { padding: 120px 0 80px; min-height: unset; }
  .section { padding: 70px 0; }

  .services-grid { grid-template-columns: 1fr; }
  .audience-grid { grid-template-columns: repeat(2, 1fr); }
  .contacts-grid { grid-template-columns: 1fr; }

  .float-cta { display: flex; }
  .cta-inner { padding: 44px 24px; }
}

@media (max-width: 480px) {
  .audience-grid { grid-template-columns: repeat(2, 1fr); }
  .hero-actions { flex-direction: column; align-items: stretch; }
  .hero-actions .btn { justify-content: center; }
}
/* =========================================================
   POWERCRAFT — скрипты
   1) Хедер: тень/фон при прокрутке
   2) Мобильное меню
   3) Плавное появление блоков при скролле (reveal)
   4) Анимированный фон "печатная плата" на canvas
   ========================================================= */

document.addEventListener("DOMContentLoaded", () => {
  initHeaderScroll();
  initMobileMenu();
  initScrollReveal();
  initCircuitBackground();
});

/* ---------- 1) Хедер при прокрутке ---------- */
function initHeaderScroll() {
  const header = document.getElementById("siteHeader");
  if (!header) return;

  const onScroll = () => {
    header.classList.toggle("scrolled", window.scrollY > 12);
  };
  onScroll();
  window.addEventListener("scroll", onScroll, { passive: true });
}

/* ---------- 2) Мобильное меню ---------- */
function initMobileMenu() {
  const toggle = document.getElementById("menuToggle");
  const nav = document.getElementById("mainNav");
  const headerCta = document.querySelector(".header-cta");
  if (!toggle || !nav) return;

  toggle.addEventListener("click", () => {
    const isOpen = nav.classList.toggle("open");
    if (headerCta) headerCta.classList.toggle("open", isOpen);
    toggle.setAttribute("aria-expanded", String(isOpen));
  });

  // закрываем меню при клике на ссылку
  nav.querySelectorAll("a").forEach((link) => {
    link.addEventListener("click", () => {
      nav.classList.remove("open");
      if (headerCta) headerCta.classList.remove("open");
      toggle.setAttribute("aria-expanded", "false");
    });
  });
}

/* ---------- 3) Появление элементов при скролле ---------- */
function initScrollReveal() {
  const items = document.querySelectorAll(".reveal");
  if (!items.length) return;

  if (!("IntersectionObserver" in window)) {
    items.forEach((el) => el.classList.add("is-visible"));
    return;
  }

  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry, index) => {
        if (entry.isIntersecting) {
          // небольшая ступенчатая задержка для соседних карточек
          const delay = (index % 6) * 60;
          setTimeout(() => entry.target.classList.add("is-visible"), delay);
          observer.unobserve(entry.target);
        }
      });
    },
    { threshold: 0.15, rootMargin: "0px 0px -40px 0px" }
  );

  items.forEach((el) => observer.observe(el));
}

/* ---------- 4) Фон "печатная плата" ---------- */
function initCircuitBackground() {
  const canvas = document.getElementById("circuit-bg");
  if (!canvas) return;

  const prefersReducedMotion = window.matchMedia(
    "(prefers-reduced-motion: reduce)"
  ).matches;

  const ctx = canvas.getContext("2d");
  let width, height, points, animationId;

  const COLORS = ["#4F7CFF", "#8B5CF6", "#22D3EE", "#E946FF"];

  function resize() {
    width = canvas.width = window.innerWidth;
    height = canvas.height = window.innerHeight;
    buildPoints();
  }

  function buildPoints() {
    // Плотность узлов зависит от площади экрана — на телефоне их меньше
    const area = width * height;
    const count = Math.max(18, Math.min(50, Math.floor(area / 34000)));
    points = new Array(count).fill(0).map(() => ({
      x: Math.random() * width,
      y: Math.random() * height,
      vx: (Math.random() - 0.5) * 0.25,
      vy: (Math.random() - 0.5) * 0.25,
      color: COLORS[Math.floor(Math.random() * COLORS.length)],
      r: Math.random() * 1.6 + 1,
    }));
  }

  function step() {
    ctx.clearRect(0, 0, width, height);

    // обновляем позиции узлов
    points.forEach((p) => {
      p.x += p.vx;
      p.y += p.vy;
      if (p.x < 0 || p.x > width) p.vx *= -1;
      if (p.y < 0 || p.y > height) p.vy *= -1;
    });

    // линии между близкими узлами (эффект "платы")
    const maxDist = Math.min(180, width / 5);
    for (let i = 0; i < points.length; i++) {
      for (let j = i + 1; j < points.length; j++) {
        const a = points[i];
        const b = points[j];
        const dx = a.x - b.x;
        const dy = a.y - b.y;
        const dist = Math.sqrt(dx * dx + dy * dy);
        if (dist < maxDist) {
          const opacity = (1 - dist / maxDist) * 0.18;
          ctx.strokeStyle = `rgba(139, 124, 255, ${opacity})`;
          ctx.lineWidth = 1;
          ctx.beginPath();
          ctx.moveTo(a.x, a.y);
          ctx.lineTo(b.x, b.y);
          ctx.stroke();
        }
      }
    }

    // сами узлы
    points.forEach((p) => {
      ctx.beginPath();
      ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
      ctx.fillStyle = p.color;
      ctx.globalAlpha = 0.55;
      ctx.fill();
      ctx.globalAlpha = 1;
    });

    animationId = requestAnimationFrame(step);
  }

  resize();
  window.addEventListener("resize", resize);

  if (prefersReducedMotion) {
    // рисуем один статичный кадр и не запускаем цикл анимации
    step();
    cancelAnimationFrame(animationId);
  } else {
    step();
  }
}
